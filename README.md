# Terraform Drift Detection

Compare Terraform state files against live cloud infrastructure to detect configuration drift — without running `terraform plan` or `apply`.

```
Terraform State → State Reader → Extractor → Expected Model ─┐
                                                              ├→ Drift Engine → Report
Cloud APIs      → Cloud Fetcher → Extractor → Actual Model  ─┘
```

## Features

- **State ingestion** from local files or `s3://` URIs
- **AWS provider** with support for:
  - `aws_instance`
  - `aws_s3_bucket`
  - `aws_security_group`
  - `aws_vpc`
  - `aws_subnet`
- **Drift detection** for missing, extra, modified, and tag changes
- **CLI output** (Rich console tables) and **JSON reports**
- **Configurable ignore rules** per attribute and resource type
- **Cloud-agnostic plugin interface** for future Azure/GCP providers

## Quick Start

### Install

```bash
cd terraform-drift
pip install -e ".[dev]"
```

### Run a scan

```bash
# Using CLI flags
drift scan --state ./terraform.tfstate --provider aws --region us-east-1

# JSON output
drift scan --state ./terraform.tfstate --output json --json-file report.json

# Using config file
drift scan --config configs/drift.example.yaml
```

### List supported providers

```bash
drift providers
```

## Configuration

Copy `configs/drift.example.yaml` and customize:

```yaml
state:
  path: s3://my-bucket/terraform.tfstate

provider:
  name: aws
  region: us-east-1
  profile: default

scan:
  ignore_attributes:
    - created_at
  ignore_by_type:
    aws_instance:
      - public_ip

output:
  format: console
  json_file: drift-report.json
```

## Architecture

| Component | Description |
|-----------|-------------|
| `StateReader` | Loads `.tfstate` from local disk or S3 |
| `StateExtractor` | Normalizes Terraform resources into `ResourceModel` |
| `AWSProvider` | Fetches live resources via AWS SDK (only types present in state) |
| `DriftEngine` | Matches and diffs expected vs actual |
| `ReportGenerator` | Console and JSON output |

## Exit Codes

- `0` — no drift detected
- `1` — drift detected or error

## Development

```bash
pytest
python -m drift scan --state tests/fixtures/sample.tfstate --provider aws --region us-east-1
```

> Note: A live scan requires AWS credentials and resources that exist in both state and the cloud.

## Roadmap

- [ ] REST API + scan history storage
- [ ] Scheduled scans
- [ ] Web dashboard
- [ ] Azure and GCP providers
- [ ] CI/CD GitHub Action
