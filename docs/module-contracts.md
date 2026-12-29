# Proposed interfaces - confirm before implementation

Each root environment owns `aws_region`, `expected_account_id`, backend configuration and its environment-specific values. It calls `../../modules/ec2_stack`. The stack is the authoritative typed workload interface: `project_name`, `env_name`, `tags`, `instances`, `security_groups`, `iam`, `key_name`. Keep thin root declarations and forwarding consistent; do not duplicate resource logic. Child modules inherit the environment AWS provider; no child backend or credential configuration.

## Instances (stable map keys, arbitrary count)
Target EC2 module inputs: name, instance_type, architecture, ami_id, subnet_id, security_group_ids, private_ip (optional), associate_public_ip_address (default false), key_name, instance_profile_name, root_volume, additional_volumes, monitoring, termination_protection, user_data (no secrets), tags. An instance entry also identifies `security_group_keys` (list of logical keys) and optional expected VPC ID. Each SG can be shared by compatible instances in the same approved VPC or dedicated. Choose keys before deployment; changing keys can change resource addresses.

## Security groups
Independent map keyed by logical group name, not necessarily one group per instance. Each group has explicit target VPC ID, description, ingress/egress rule maps and tags. Read existing VPC/subnet metadata; validate SG VPC matches target instance subnet's VPC unless a separately approved supported VPC association is implemented. Validate every instance's security_group_keys references known configured groups. Each rule supports exactly one approved source/destination (IPv4/IPv6 CIDR, prefix list or authorized existing SG reference), protocol and applicable ports. Do not auto-copy DEV CIDRs or default to open ingress/egress. If new peer SG references are needed, separate SG creation and dependent rule resources to avoid dependency cycles, and verify cross-VPC support and actual routing.

## IAM
Optional shared EC2 instance profile per environment: create approved role/policy attachments or reference an existing profile; support explicit no-profile choice if approved. Common or per-instance existing key name; never generate/store private keys in Terraform state. EC2 module receives assigned security_group_ids and instance_profile_name.

## State
Separate state-bucket bootstrap root per environment. Shared state_bucket module implements protected S3 storage. Workload root has partial S3 backend; set encrypt and use_lockfile, target bucket/key/region/account guard through reviewed config. Do not assume target and state owner accounts are identical without confirmation. Keep bootstrap state secure and independent; do not migrate it into the workload state.
