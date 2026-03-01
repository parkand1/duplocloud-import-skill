# DuploCloud Import Operations Reference

Detailed CLI commands, Terraform resources, and API endpoints for converting migrated EC2 instances to AMIs and importing them into DuploCloud.

---

## AMI CLI Commands

### create-image

Create an AMI from a running or stopped EC2 instance.

```bash
aws ec2 create-image \
  --instance-id i-0abc123def456789 \
  --name "migrated-vm-name-YYYY-MM-DD" \
  --description "AMI created from VMware-migrated EC2 instance" \
  --no-reboot \
  --tag-specifications 'ResourceType=image,Tags=[{Key=migration-source,Value=vmware},{Key=managed-by,Value=duplocloud-import}]'
```

**Key parameters:**
- `--instance-id`: Required. The EC2 instance to image.
- `--name`: Required. Must be unique within the account/region. Use a naming convention like `migrated-{workload}-{date}`.
- `--no-reboot`: Optional. Prevents the instance from rebooting during image creation. Data consistency is not guaranteed without a reboot; use only if downtime is not acceptable.
- `--block-device-mappings`: Optional. Override volume configuration for the AMI.
- `--tag-specifications`: Optional. Apply tags at creation time.

**Output:**
```json
{
  "ImageId": "ami-0fedcba987654321"
}
```

### describe-images

Query AMI details, state, and metadata.

```bash
# Describe a specific AMI
aws ec2 describe-images \
  --image-ids ami-0fedcba987654321

# Find all migration AMIs by tag
aws ec2 describe-images \
  --owners self \
  --filters \
    "Name=tag:migration-source,Values=vmware" \
    "Name=tag:managed-by,Values=duplocloud-import" \
  --query 'Images[*].{ID:ImageId,Name:Name,State:State,Created:CreationDate}' \
  --output table

# Check AMI state
aws ec2 describe-images \
  --image-ids ami-0fedcba987654321 \
  --query 'Images[0].State' \
  --output text
```

**AMI States:**
- `pending`: Image is being created.
- `available`: Image is ready for use.
- `invalid`: Image creation failed.
- `deregistered`: Image has been deregistered.
- `transient`: Temporary state during processing.
- `failed`: Image creation failed.
- `error`: An error occurred.

### copy-image

Copy an AMI to another region or re-encrypt it.

```bash
# Cross-region copy
aws ec2 copy-image \
  --source-image-id ami-0fedcba987654321 \
  --source-region us-east-1 \
  --region us-west-2 \
  --name "migrated-vm-name-us-west-2" \
  --description "Cross-region copy for DR"

# Copy with encryption
aws ec2 copy-image \
  --source-image-id ami-0fedcba987654321 \
  --source-region us-east-1 \
  --region us-east-1 \
  --name "migrated-vm-name-encrypted" \
  --encrypted \
  --kms-key-id arn:aws:kms:us-east-1:123456789012:key/abcd1234-ab12-cd34-ef56-abcdef123456
```

**Notes:**
- Cross-region copy creates a new AMI ID in the destination region.
- Encryption can only be added during copy; it cannot be removed.
- The source AMI must be in the `available` state.
- Copy operation is asynchronous; use `wait image-available` on the new AMI ID.

### deregister-image

Remove an AMI registration. Does NOT delete associated snapshots.

```bash
# Step 1: Record snapshot IDs before deregistering
aws ec2 describe-images \
  --image-ids ami-0fedcba987654321 \
  --query 'Images[0].BlockDeviceMappings[*].Ebs.SnapshotId' \
  --output text

# Step 2: Deregister the AMI
aws ec2 deregister-image --image-id ami-0fedcba987654321

# Step 3: Delete associated snapshots (each one individually)
aws ec2 delete-snapshot --snapshot-id snap-0abc123def456789
aws ec2 delete-snapshot --snapshot-id snap-0def456789abc123
```

**Warning:** Always record snapshot IDs before deregistering. Once the AMI is deregistered, you cannot query its block device mappings. Orphaned snapshots incur storage costs.

### modify-image-attribute

Share an AMI with another AWS account.

```bash
# Share with a single account
aws ec2 modify-image-attribute \
  --image-id ami-0fedcba987654321 \
  --launch-permission "Add=[{UserId=123456789012}]"

# Remove sharing
aws ec2 modify-image-attribute \
  --image-id ami-0fedcba987654321 \
  --launch-permission "Remove=[{UserId=123456789012}]"

# Make AMI public (NOT recommended for migration AMIs)
aws ec2 modify-image-attribute \
  --image-id ami-0fedcba987654321 \
  --launch-permission "Add=[{Group=all}]"

# Verify sharing permissions
aws ec2 describe-image-attribute \
  --image-id ami-0fedcba987654321 \
  --attribute launchPermission
```

### wait image-available

Block until an AMI reaches the `available` state.

```bash
aws ec2 wait image-available --image-ids ami-0fedcba987654321
```

**Behavior:**
- Polls `describe-images` every 15 seconds.
- Times out after 40 attempts (approximately 10 minutes).
- Exits with code 0 on success, non-zero on timeout or failure.

---

## AMI Encryption and Sharing Considerations

### Encryption at Rest
- AMIs backed by encrypted EBS snapshots can only be shared if the encryption key is also shared.
- Default AWS-managed keys (`aws/ebs`) cannot be shared cross-account. Use a customer-managed KMS key instead.
- When copying an AMI cross-account, re-encrypt with the destination account's KMS key.

### Cross-Account Sharing Workflow
1. Source account creates AMI.
2. Source account shares AMI with destination account via `modify-image-attribute`.
3. If encrypted with CMK, source account grants `kms:Decrypt` and `kms:CreateGrant` to the destination account on the key.
4. Destination account copies the AMI into its own account (creating a local, independent copy).
5. Destination account can optionally re-encrypt with its own KMS key during copy.

### Key Policy for Cross-Account Encrypted AMI Sharing

```json
{
  "Sid": "AllowCrossAccountAMIDecrypt",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::123456789012:root"
  },
  "Action": [
    "kms:Decrypt",
    "kms:DescribeKey",
    "kms:CreateGrant",
    "kms:ReEncryptFrom"
  ],
  "Resource": "*"
}
```

---

## Instance Metadata Preservation During AMI Creation

When creating an AMI from a migrated EC2 instance, the following metadata is preserved:

| Item | Preserved | Notes |
|------|-----------|-------|
| Root volume data | Yes | Full block-level copy |
| Additional EBS volumes | Yes (if included) | Must be attached at AMI creation time |
| Instance tags | No | AMI gets its own tags; instance tags are not copied |
| IAM instance profile | No | Must be set on the new instance |
| Security groups | No | Determined by DuploCloud tenant |
| Elastic IP | No | Must be reassigned |
| Network interfaces | No | New ENIs are created |
| User data | No | Must be set on the new instance |
| Instance metadata options (IMDSv2) | Yes | AMI inherits the metadata options |

---

## DuploCloud Terraform Provider Resource Reference

### duplocloud_tenant

Creates or manages a DuploCloud tenant (isolated environment within a plan).

```hcl
resource "duplocloud_tenant" "migration_target" {
  account_name = "migration-workloads"
  plan_id      = var.plan_id

  # Optional settings
  tags {
    key   = "purpose"
    value = "vmware-migration"
  }
}
```

**Key attributes:**
- `account_name` (Required): Unique name for the tenant.
- `plan_id` (Required): The DuploCloud plan to create the tenant under.
- `tenant_id` (Computed): The generated tenant ID, used by all child resources.

**Tenant-to-AWS mapping:**
- Each tenant gets its own IAM role with a trust policy to the DuploCloud master account.
- Each tenant gets dedicated security groups within the plan's VPC.
- Tenant name becomes a prefix for many AWS resource names.

### duplocloud_aws_host

Launches an EC2 instance managed by DuploCloud.

```hcl
resource "duplocloud_aws_host" "migrated_vm" {
  tenant_id     = duplocloud_tenant.migration_target.tenant_id
  friendly_name = "migrated-linux-webserver"
  image_id      = "ami-0fedcba987654321"
  capacity      = "t3.medium"
  zone          = 0
  agent_platform = 0  # 0 = Linux, 1 = Windows

  # Optional
  allocated_public_ip = false
  encrypt_disk        = true
  user_data           = base64encode(file("scripts/bootstrap.sh"))

  metadata {
    key   = "OsDiskSize"
    value = "100"
  }

  minion_tags {
    key   = "migration-source"
    value = "vmware"
  }

  minion_tags {
    key   = "workload-name"
    value = "linux-webserver"
  }
}
```

**Key attributes:**
- `tenant_id` (Required): The DuploCloud tenant to launch into.
- `friendly_name` (Required): Human-readable name for the host.
- `image_id` (Required): AMI ID to launch from.
- `capacity` (Required): EC2 instance type (e.g., `t3.medium`, `m5.xlarge`).
- `zone` (Required): Availability zone index (0, 1, 2, etc., mapped to the plan's configured AZs).
- `agent_platform` (Optional): 0 for Linux (default), 1 for Windows.
- `allocated_public_ip` (Optional): Whether to assign a public IP.
- `encrypt_disk` (Optional): Whether to encrypt the root EBS volume.
- `user_data` (Optional): Base64-encoded user data script.
- `minion_tags` (Optional): Key-value tags applied to the instance.
- `metadata` (Optional): DuploCloud metadata key-value pairs (e.g., `OsDiskSize`).

**Computed attributes:**
- `instance_id`: The AWS EC2 instance ID.
- `private_ip_address`: The private IP assigned to the instance.
- `status`: Current host status in DuploCloud.
- `identity_role`: The IAM role ARN assigned by DuploCloud.

### duplocloud_infrastructure

Manages DuploCloud infrastructure (maps to a VPC and associated networking).

```hcl
resource "duplocloud_infrastructure" "migration_infra" {
  infra_name        = "migration-vpc"
  cloud             = 0  # AWS
  region            = "us-east-1"
  azcount           = 2
  enable_k8_cluster = false
  address_prefix    = "10.100.0.0/16"
  subnet_cidr       = 24
}
```

**Key attributes:**
- `infra_name` (Required): Unique infrastructure name.
- `cloud` (Required): Cloud provider (0 = AWS).
- `region` (Required): AWS region.
- `azcount` (Required): Number of availability zones.
- `address_prefix` (Required): VPC CIDR block.
- `subnet_cidr` (Required): Subnet mask length.

---

## DuploCloud Tenant Networking

Understanding how DuploCloud tenants map to AWS networking is critical for migrated workloads:

### VPC Mapping
- A DuploCloud **plan** maps to a single AWS VPC.
- A DuploCloud **infrastructure** creates the VPC, subnets, route tables, and internet/NAT gateways.
- Multiple **tenants** share the same VPC but are isolated via security groups.

### Security Group Isolation
- Each tenant gets a dedicated security group.
- Intra-tenant traffic is allowed by default.
- Cross-tenant traffic must be explicitly allowed via DuploCloud rules or security group references.

### Subnet Selection
- The `zone` parameter on `duplocloud_aws_host` selects the AZ (and corresponding subnet).
- Zone 0 = first AZ in the plan, Zone 1 = second AZ, etc.

### DNS
- DuploCloud creates internal DNS entries for hosts using the format: `{friendly_name}.{tenant_name}.internal`.
- External DNS can be managed via DuploCloud's DNS configuration or directly via Route 53.

---

## DuploCloud API Endpoints for Programmatic Access

Base URL: `https://{duplo_host}/`

All API calls require the header: `Authorization: Bearer {DUPLO_TOKEN}`

### Tenant Operations

```bash
# List all tenants
curl -s "https://${DUPLO_HOST}/adminproxy/GetTenantNames" \
  -H "Authorization: Bearer ${DUPLO_TOKEN}"

# Get tenant details
curl -s "https://${DUPLO_HOST}/subscriptions/${TENANT_ID}/GetTenantByIdV3" \
  -H "Authorization: Bearer ${DUPLO_TOKEN}"
```

### Host Operations

```bash
# List hosts in a tenant
curl -s "https://${DUPLO_HOST}/subscriptions/${TENANT_ID}/GetNativeHosts" \
  -H "Authorization: Bearer ${DUPLO_TOKEN}"

# Launch a native host
curl -s -X POST "https://${DUPLO_HOST}/subscriptions/${TENANT_ID}/CreateNativeHost" \
  -H "Authorization: Bearer ${DUPLO_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "FriendlyName": "migrated-linux-webserver",
    "ImageId": "ami-0fedcba987654321",
    "Capacity": "t3.medium",
    "Zone": 0,
    "AgentPlatform": 0,
    "MinionTags": [
      {"Key": "migration-source", "Value": "vmware"}
    ]
  }'

# Delete a native host
curl -s -X DELETE \
  "https://${DUPLO_HOST}/subscriptions/${TENANT_ID}/DeleteNativeHost/${HOST_ID}" \
  -H "Authorization: Bearer ${DUPLO_TOKEN}"

# Get host status
curl -s "https://${DUPLO_HOST}/subscriptions/${TENANT_ID}/GetNativeHostByFriendlyName/${FRIENDLY_NAME}" \
  -H "Authorization: Bearer ${DUPLO_TOKEN}"
```

### Service Operations

```bash
# List services in a tenant
curl -s "https://${DUPLO_HOST}/subscriptions/${TENANT_ID}/GetReplicationControllers" \
  -H "Authorization: Bearer ${DUPLO_TOKEN}"

# Get service details
curl -s "https://${DUPLO_HOST}/subscriptions/${TENANT_ID}/GetReplicationControllerByName/${SERVICE_NAME}" \
  -H "Authorization: Bearer ${DUPLO_TOKEN}"
```

### Infrastructure Operations

```bash
# List all infrastructures
curl -s "https://${DUPLO_HOST}/adminproxy/GetInfrastructureConfigs" \
  -H "Authorization: Bearer ${DUPLO_TOKEN}"

# Get infrastructure details
curl -s "https://${DUPLO_HOST}/adminproxy/GetInfrastructureConfig/${INFRA_NAME}" \
  -H "Authorization: Bearer ${DUPLO_TOKEN}"
```
