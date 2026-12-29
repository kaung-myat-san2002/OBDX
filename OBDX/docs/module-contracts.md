# Proposed interface contracts (agree before implementation)

All names below are design contracts, not implemented declarations. Stable instance keys: `db`, `app`, `web` in SIT, but modules must accept any key. Root configuration owns names, tags and mapping; child modules must not hardcode `obdx` or `sit`.

## Root to EC2 module (Engineer 1)
Inputs: `name` (string), `ami_id` (string), `architecture` (string), `instance_type` (string), `subnet_id` (string), `security_group_ids` (list(string)), `private_ip` (optional string), `associate_public_ip_address` (bool, SIT false), `key_name` (optional string), `instance_profile_name` (optional string), `root_volume` (object: size, type, encrypted, optional iops/throughput/kms_key_id, delete_on_termination), `additional_volumes` (map of device/volume settings), `tags` (map), `monitoring` (bool), `termination_protection` (bool), `user_data` (optional, never secrets). IMDSv2 required for SIT. Outputs: `instance_id`, `private_ip`, `subnet_id`, `availability_zone`, `additional_volume_ids`.

## Network + security group (Engineer 2)
Root looks up subnet by explicit per-instance ID, derives VPC and AZ; optional expected VPC and input account verify; no single global VPC assumption. Inputs to SG module: `name`, `vpc_id`, `description`, `tags`, `ingress_rules`, `egress_rules` (explicit map keyed by stable rule name with protocol, ports/type/code as needed, source/destination CIDR or permitted SG reference; validate exactly one source kind). Output: `security_group_id`. No fallback allow-all rules. If using generated SG-to-SG references, split creation from rule association at root to avoid cycles; check connectivity support between VPCs.

## IAM role module (Engineer 2)
Inputs: `name`, `managed_policy_arns` (set(string)), `tags`. Outputs: `role_arn`, `instance_profile_name`. Optional existing instance profile reference at root if owner manages access; never create duplicates. Use existing key name or externally generated public key via an approved workflow, not private key generation/storage in state.

## Root and state (Engineer 3)
Inputs: `project_name`, `env_name`, `aws_region`, `expected_account_id`, `instances` (map(object) containing settings above plus optional expected VPC ID), approved SG/rule configuration, IAM settings, and common tags. Derive naming `${project_name}-${env_name}-${key}-server`. Root calls EC2 and SG modules by stable instance keys (one SG per component) and a shared IAM profile if approved. Avoid module cycles. Output keyed instance IDs/IPs/SG IDs/volumes/subnet/VPC mapping and profile name.

Backend configuration: partial S3 configuration, native lockfile, encryption, per-target bucket/key; do not put credentials in backend config. Generate and commit provider lockfile, use a Terraform CLI version that supports native S3 locking. Author a deployment checklist including account guard, backend separation, state protection and review gates.
