# SSM Session Manager with VPC interface endpoints

A root shell on an EC2 instance with **no internet, no SSH key, no public IP and no
inbound security group rules**. The agent dials out over PrivateLink; nothing dials in.

`ap-southeast-2` · 15 resources · ~$1/day while running.

![architecture](docs/architecture.png)

Source: [`docs/architecture.excalidraw`](docs/architecture.excalidraw) — re-export to PNG after editing.

## Run it

```bash
terraform init && terraform apply     # ~2 min, endpoints are the slow part
```

`running` in EC2 is not the same as reachable. Wait for the agent to register:

```bash
aws ssm describe-instance-information --region ap-southeast-2 --output table
```

`PingStatus: Online` means go — expect ~4 minutes. Empty before then means wait, not broken.

```bash
$(terraform output -raw start_session)
```

Inside, prove the isolation:

```bash
ping -c2 8.8.8.8                       # 100% packet loss
sudo grep "opened websocket" /var/log/amazon/ssm/amazon-ssm-agent.log
```

That last line should show **`10.0.253.x:443`** — the `ssmmessages` ENI in your own
subnet. A public IP there means private DNS didn't take.

```bash
terraform destroy
```

![terraform apply and session](docs/terraform-apply-and-session.png)

## Gotchas

- **`vpc_endpoint_type = "Interface"` is required.** Omitted it defaults to `Gateway`, which rejects `subnet_ids` and `security_group_ids`. `validate` and `plan` both pass; `apply` fails.
- **A role is not an instance profile.** EC2 attaches a *profile*. The console creates it invisibly; Terraform needs `aws_iam_instance_profile` wired up with `.name`. Miss it and the instance applies cleanly and never registers.
- **Both VPC DNS flags on**, or `private_dns_enabled` silently does nothing.
- **Terraform starts security groups empty.** The console starts them with allow-all egress and you delete it. Opposite directions, same destination.
- **Drop `ssmmessages` and the instance registers but `start-session` hangs.** That endpoint is the session tunnel.

## Files

`main.tf` VPC, subnet, route table, IAM, 2 SGs, 3 endpoints, 1 instance ·
`data.tf` Ubuntu 22.04 AMI · `variables.tf` · `outputs.tf` start-session command

Ubuntu 22.04 ships the SSM agent as a snap, so no `user_data` is needed.

## Related

- `../ssm-without-vpcendpoint` — same lab via NAT gateway
- S3 gateway endpoint variant — Packer AMI with the agent stripped, bootstraps from S3

Based on the `hellocloud.io` Session Manager lab.
