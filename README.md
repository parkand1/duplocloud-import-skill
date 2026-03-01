# duplocloud-import-skill

Skill package for converting migrated EC2 instances to AMIs and importing them into DuploCloud as native managed workloads. This is the final step in a VMware-to-AWS migration workflow.

## Package URL

```
git@github.com:parkand1/duplocloud-import-skill.git
```

HTTPS:

```
https://github.com/parkand1/duplocloud-import-skill.git
```

## Skill Path

```
skills/duplocloud-import
```

## Contents

```
skills/duplocloud-import/
  SKILL.md                          # Main skill document
  references/
    operations.md                   # Detailed CLI commands, Terraform resources, and API reference
    official-links.md               # Links to official documentation
  agents/
    openai.yaml                     # Agent interface configuration
```

## What This Skill Covers

- EC2 instance to AMI conversion (`create-image`, `wait image-available`, tagging)
- AMI cross-account sharing and encrypted AMI handling
- DuploCloud Terraform provider configuration
- DuploCloud tenant creation and selection
- Launching migrated workloads as DuploCloud native hosts (`duplocloud_aws_host`)
- DuploCloud service and load balancer configuration
- Post-migration validation checklist (networking, DNS, application health, monitoring)
- Rollback procedures (host termination, AMI deregistration)

## Adjacent Skills

| Skill | Purpose |
|-------|---------|
| `$aws-transform` | Terraform infrastructure provisioning (VPC, subnets, security groups) |
| `$aws-mgn-operations` | AWS MGN agent installation, replication, test/cutover |
| `$aws` | General AWS CLI and service operations |

## Migration Workflow

```
$aws-transform --> $aws-mgn-operations --> $duplocloud-import
   (infra)          (replication)           (AMI + DuploCloud)
```
