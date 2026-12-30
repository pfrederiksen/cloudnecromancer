![cloudnecromancer](docs/images/header.png)

# CloudNecromancer

[![CI](https://github.com/pfrederiksen/cloudnecromancer/actions/workflows/ci.yml/badge.svg)](https://github.com/pfrederiksen/cloudnecromancer/actions/workflows/ci.yml)
[![Go](https://img.shields.io/badge/Go-1.25+-00ADD8?logo=go&logoColor=white)](go.mod)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/pfrederiksen/cloudnecromancer)](https://github.com/pfrederiksen/cloudnecromancer/releases)

Reconstruct point-in-time AWS infrastructure snapshots by replaying CloudTrail events.

Given any historical timestamp, CloudNecromancer resurrects every resource that existed at that moment — EC2 instances, IAM roles, S3 buckets, Lambda functions, security groups, VPCs, RDS databases, and more — from create/modify/delete event chains stored in CloudTrail. Events are fetched from the CloudTrail API (last 90 days) or from a Splunk index (retention-limited only by your data), cached in a local DuckDB database, replayed into an in-memory resource map, and exported as JSON, Terraform, CloudFormation, CDK, Pulumi, OCSF, or CSV.

```
 ░░░░░░░░░░░░░░░░░░░░░░░░░░
 ░  ☠  CloudNecromancer  ☠  ░
 ░░░░░░░░░░░░░░░░░░░░░░░░░░
 Raising the dead since 2026
```

## Use Cases

- **Incident response** — "What was running at 3am before the breach?"
- **Compliance audits** — Point-in-time inventory for any past date
- **Post-incident timelines** — Full infrastructure state reconstruction
- **Drift analysis** — Compare two timestamps to see what changed

## Install

### Homebrew (macOS / Linux)

Pre-built bottles are published to the [`pfrederiksen/tap`](https://github.com/pfrederiksen/homebrew-tap) Homebrew tap on each release (macOS Intel/Apple Silicon, Linux amd64):

```bash
brew tap pfrederiksen/tap
brew install cloudnecromancer
```

### Release binaries

Download a pre-built archive from the [Releases](https://github.com/pfrederiksen/cloudnecromancer/releases) page:

| Platform | Archive pattern |
|----------|-----------------|
| macOS Intel | `cloudnecromancer_v*_darwin_amd64.tar.gz` |
| macOS Apple Silicon | `cloudnecromancer_v*_darwin_arm64.tar.gz` |
| Linux amd64 | `cloudnecromancer_v*_linux_amd64.tar.gz` |

```bash
tar xzf cloudnecromancer_vX.Y.Z_darwin_arm64.tar.gz
sudo mv cloudnecromancer /usr/local/bin/
```

Checksums for every release are published in `checksums.txt` alongside the archives.

### From source (`go install`)

Requires [Go](https://go.dev/dl/) 1.25+, a C compiler, and CGO (DuckDB is linked via CGO):

```bash
CGO_ENABLED=1 go install github.com/pfrederiksen/cloudnecromancer@latest
```

### Build from a clone

```bash
git clone https://github.com/pfrederiksen/cloudnecromancer.git
cd cloudnecromancer
make build   # writes ./bin/cloudnecromancer
```

## Quick Start

```bash
# 1. Fetch CloudTrail events into a local DuckDB database
cloudnecromancer fetch \
  --account-id 123456789012 \
  --regions us-east-1,us-west-2 \
  --start 2026-01-01T00:00:00Z \
  --end 2026-03-01T00:00:00Z

# 2. Inspect what was stored
cloudnecromancer info

# 3. Resurrect infrastructure at a specific point in time
cloudnecromancer resurrect --at 2026-02-15T03:00:00Z

# 4. Compare two points in time
cloudnecromancer diff \
  --from 2026-01-01T00:00:00Z \
  --to 2026-02-15T03:00:00Z

# 5. Export as Terraform HCL
cloudnecromancer resurrect \
  --at 2026-02-15T03:00:00Z \
  --format terraform \
  --output snapshot.tf
```

AWS credentials are resolved through the standard AWS SDK v2 default chain (environment variables, shared config/credentials, SSO, or instance role). Pass `--profile` to select a named profile. See [AWS_PERMISSIONS.md](AWS_PERMISSIONS.md) for the minimal IAM policy.

## Data Sources

### CloudTrail API (default)

Queries the `LookupEvents` API directly. Simple to set up, but limited to the last 90 days of management events available via that API.

```bash
cloudnecromancer fetch \
  --source cloudtrail \
  --account-id 123456789012 \
  --regions us-east-1,us-west-2 \
  --start 2026-01-01T00:00:00Z \
  --end 2026-03-01T00:00:00Z \
  [--profile my-aws-profile]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--account-id` | *(required for `cloudtrail`)* | 12-digit AWS account ID |
| `--region` | `us-east-1` | Single region to fetch from |
| `--regions` | *(empty)* | Comma-separated regions; overrides `--region` |
| `--start` | *(required)* | Start time (RFC3339); must be before `--end` |
| `--end` | *(required)* | End time (RFC3339) |
| `--source` | `cloudtrail` | Event source: `cloudtrail` or `splunk` |

Multi-region fetches run concurrently and deduplicate events by event ID.

### Splunk

Queries CloudTrail events from a Splunk index. No CloudTrail API 90-day limit — go as far back as your retention allows.

```bash
export SPLUNK_TOKEN=...   # preferred over --splunk-token (avoids process-list exposure)
cloudnecromancer fetch \
  --source splunk \
  --splunk-url https://splunk.example.com:8089 \
  --account-id 123456789012 \
  --regions us-east-1,us-west-2 \
  --start 2024-01-01T00:00:00Z \
  --end 2026-03-01T00:00:00Z
```

| Flag | Default | Description |
|------|---------|-------------|
| `--splunk-url` | *(or `SPLUNK_URL` env)* | Splunk REST API base URL (HTTPS required unless `--splunk-insecure`) |
| `--splunk-token` | *(or `SPLUNK_TOKEN` env)* | Splunk bearer token (`SPLUNK_TOKEN` preferred) |
| `--splunk-index` | `aws_cloudtrail` | Splunk index containing CloudTrail events |
| `--splunk-sourcetype` | `aws:cloudtrail` | Splunk sourcetype |
| `--splunk-query` | *(auto-generated)* | Override the generated SPL query entirely |
| `--splunk-insecure` | `false` | Skip TLS certificate verification; also allows HTTP URLs |

`--account-id` is optional for Splunk (events are stored under `unknown` when omitted) but, when provided, must be a 12-digit account ID and is used to filter the auto-generated SPL.

The auto-generated SPL query searches the configured index/sourcetype and filters by account ID and regions. Use `--splunk-query` to provide your own SPL if your CloudTrail data uses a non-standard schema (when set, index/sourcetype/account/region filters are ignored).

## Commands

| Command | Description |
|---------|-------------|
| `fetch` | Pull CloudTrail events from CloudTrail API or Splunk into local DuckDB |
| `resurrect` | Reconstruct infrastructure state at a point in time |
| `diff` | Compare infrastructure between two timestamps |
| `export` | Re-export an existing snapshot JSON in a different format |
| `info` | Show database statistics (event count, date range, services) |

### `resurrect`

```bash
cloudnecromancer resurrect \
  --at 2026-02-15T03:00:00Z \
  [--services ec2,iam,s3] \
  [--region us-east-1] \
  [--format json|terraform|cloudformation|cdk|pulumi|ocsf|csv] \
  [--output ./snapshot.json] \
  [--include-dead] \
  [--ritual]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--at` | *(required)* | Point-in-time timestamp (RFC3339) |
| `--services` | *(all)* | Comma-separated service filter (e.g. `ec2,iam,s3`) |
| `--region` | *(all)* | Region filter (comma-separated values allowed) |
| `--format` | `json` | Output format (see [Output Formats](#output-formats)) |
| `--output` | stdout | Output file path |
| `--include-dead` | `false` | Include terminated/deleted resources |
| `--ritual` | `false` | Show animated resurrection ritual on stderr |

### `diff`

Replays snapshots at two timestamps and reports added, removed, and modified resources.

```bash
cloudnecromancer diff \
  --from 2026-01-01T00:00:00Z \
  --to 2026-02-15T03:00:00Z \
  [--format table|json]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--from` | *(required)* | Start timestamp (RFC3339) |
| `--to` | *(required)* | End timestamp (RFC3339) |
| `--format` | `table` | `table` (colored stderr summary) or `json` (stdout) |

### `export`

Re-serializes a previously written JSON snapshot (from `resurrect --format json`) into another format:

```bash
cloudnecromancer export \
  --input ./snapshot.json \
  --format terraform \
  --output ./snapshot.tf
```

| Flag | Default | Description |
|------|---------|-------------|
| `--input` | *(required)* | Input snapshot JSON file |
| `--format` | `json` | Target format (same set as `resurrect`) |
| `--output` | stdout | Output file path |

### `info`

```bash
cloudnecromancer info [--db ./necromancer.db]
```

Prints database path, event count, covered date range, and distinct event sources. Exits cleanly with a message on stderr if the store is empty.

## Output Formats

| Format | Flag | Description |
|--------|------|-------------|
| JSON | `--format json` | Full snapshot with nested resource attributes (default) |
| Terraform | `--format terraform` | HCL with `import` + `resource` blocks (aliases: `hcl`, `tf`) |
| CloudFormation | `--format cloudformation` | CloudFormation JSON template (alias: `cfn`) |
| CDK | `--format cdk` | AWS CDK TypeScript stack using L1 constructs |
| Pulumi | `--format pulumi` | Pulumi TypeScript program using `@pulumi/aws` |
| OCSF | `--format ocsf` | OCSF Inventory Info events (`class_uid` 5001), NDJSON |
| CSV | `--format csv` | Splunk lookup table format |

<details>
<summary>Output format examples</summary>

**JSON** (`--format json`):

```json
{
  "timestamp": "2026-02-15T03:00:00Z",
  "account_id": "123456789012",
  "resources": {
    "ec2:instance": [
      {
        "resource_id": "i-0abc123def456789",
        "state": "running",
        "attributes": {
          "instance_type": "t3.medium",
          "image_id": "ami-0abcdef1234567890"
        }
      }
    ]
  }
}
```

**Terraform HCL** (`--format terraform`):

```hcl
import {
  to = aws_instance.i_0abc123def456789
  id = "i-0abc123def456789"
}

resource "aws_instance" "i_0abc123def456789" {
  instance_type = "t3.medium"
  ami           = "ami-0abcdef1234567890"
  subnet_id     = "subnet-0123456789abcdef0"
}
```

**CDK** (`--format cdk`):

```typescript
new ec2.CfnInstance(this, "i-0abc123def456789", {
  instanceType: "t3.medium",
  imageId: "ami-0abcdef1234567890",
  subnetId: "subnet-0123456789abcdef0",
});
```

**Pulumi** (`--format pulumi`):

```typescript
const i_0abc123def456789 = new aws.ec2.Instance("i-0abc123def456789", {
    instanceType: "t3.medium",
    ami: "ami-0abcdef1234567890",
    subnetId: "subnet-0123456789abcdef0",
});
```

**CSV** (`--format csv`) — for use as a Splunk lookup table:

```spl
| inputlookup cloudnecromancer_lookup.csv
| join resource_id [search index=cloudtrail earliest=-30d]
```

</details>

## Configuration

### Global flags

| Flag | Default | Description |
|------|---------|-------------|
| `--db` | `./necromancer.db` | Path to DuckDB database file |
| `--profile` | *(SDK default chain)* | AWS shared-config profile name |
| `--quiet` | `false` | Suppress banner and non-essential output |
| `--verbose` | `false` | Enable verbose logging |

Global flags apply to every subcommand (for example `cloudnecromancer --db /var/lib/necromancer.db info`).

### Environment variables

| Variable | Used by | Description |
|----------|---------|-------------|
| `SPLUNK_URL` | `fetch --source splunk` | Splunk REST API base URL when `--splunk-url` is omitted |
| `SPLUNK_TOKEN` | `fetch --source splunk` | Splunk bearer token when `--splunk-token` is omitted (preferred) |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` / `AWS_SESSION_TOKEN` | CloudTrail fetch | Standard AWS SDK credentials |
| `AWS_PROFILE` / `AWS_REGION` / `AWS_DEFAULT_REGION` | CloudTrail fetch | Standard AWS SDK config (also selectable via `--profile`) |

There is no separate config file; behavior is controlled by flags, environment variables, and the local DuckDB store at `--db`.

### Local database

Fetched events are stored in DuckDB at `--db` (default `./necromancer.db`). Newly created database files are chmod'd to `0600`. The file may contain sensitive resource metadata — treat it like any other CloudTrail export.

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Error (invalid flags, AWS/Splunk failure, I/O error, unknown export format, etc.) |

## Supported Services (23)

| Service | Resources tracked |
|---------|-------------------|
| EC2 | instances, VPCs, subnets, security groups, internet gateways |
| IAM | roles, users, policies |
| S3 | buckets (including policy, versioning, and public-access updates) |
| Lambda | functions |
| RDS | DB instances, DB clusters |
| ELB | load balancers, target groups, listeners |
| ECS | clusters, services, task definitions |
| EKS | clusters, nodegroups |
| KMS | keys, aliases (including rotation enable/disable) |
| Secrets Manager | secrets (including rotation and restore) |
| CloudWatch Logs | log groups, log streams (including retention) |
| DynamoDB | tables, global tables |
| SNS | topics, subscriptions |
| SQS | queues (including attribute updates) |
| API Gateway | REST APIs, HTTP APIs, stages |
| Route 53 | hosted zones (including record-set change events) |
| ECR | repositories (including lifecycle policy and scanning config) |
| ElastiCache | cache clusters, replication groups |
| WAF v2 | web ACLs, rule groups |
| GuardDuty | detectors, filters, IP sets |
| CloudFront | distributions, origin access controls |
| EBS | volumes, snapshots |
| SSM | documents, parameters, maintenance windows |

All services support create, update, and delete event tracking (**133** registered CloudTrail event names).

## How It Works

1. **Fetch** — Pull CloudTrail events from the CloudTrail API or Splunk and store them in an embedded DuckDB database. Multi-region CloudTrail fetches run concurrently and deduplicate by event ID.

2. **Parse** — Each event is routed through a service-specific parser that extracts a `ResourceDelta`: the action (create/update/delete), resource ID, and relevant attributes.

3. **Replay** — To reconstruct state at time T, the engine queries all stored events at or before T (ordered chronologically) and applies each delta to an in-memory resource map. Use `--include-dead` to keep deleted resources in the snapshot.

4. **Export** — The final snapshot is serialized in the requested format (JSON by default; IaC and security formats available).

## Development

Requires Go **1.25+** (see `go.mod`) and a C toolchain with CGO enabled for DuckDB.

```bash
make build     # Build binary to ./bin/cloudnecromancer
make test      # go test ./...
make lint      # golangci-lint run (see .golangci.yml)
make snapshot  # goreleaser release --snapshot --clean (local dry-run artifacts)
make release   # goreleaser release --clean (publish; normally done by CI on tags)
```

CI (`.github/workflows/ci.yml`) runs `go vet`, `go test -race` with coverage, a release build, and `golangci-lint` on pushes and pull requests to `main`.

### Release process

1. Tag a version matching `v*` (for example `v1.2.3`) and push the tag.
2. `.github/workflows/release.yml` builds CGO-enabled binaries on Ubuntu runners for `linux/amd64`, `darwin/amd64`, and `darwin/arm64` (the macOS binaries are cross-compiled with Zig), uploads archives plus `checksums.txt` to the GitHub Release, and updates `Formula/cloudnecromancer.rb` in `pfrederiksen/homebrew-tap`.

### Adding a new service parser

1. Create `internal/parser/services/myservice.go`
2. Implement the `Parser` interface (`Service`, `SupportedEvents`, `Parse`)
3. Register in `init()` with `parser.Register(&MyServiceParser{})`
4. Add test fixtures to `testdata/`
5. Add table-driven tests in `internal/parser/services/myservice_test.go`

Parsers are blank-imported from `internal/engine` so registration runs automatically.

### Adding a new exporter

1. Create `internal/export/myformat.go`
2. Implement the `Exporter` interface (`Export(snapshot, writer) error`)
3. Register it in `GetExporter()` in `internal/export/exporter.go`
4. Add tests in `internal/export/export_test.go`

## License

[MIT](LICENSE) — Copyright (c) 2026 Paul Frederiksen
