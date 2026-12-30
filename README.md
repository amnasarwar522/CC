# Assignment 02: Multi-Tier Web Stack with Terraform and Nginx

## Architecture overview

```
                        Internet
                           |
                  Internet Gateway
                           |
  VPC 10.0.0.0/16 (root main.tf), ap-southeast-1
  +------------------------------------------------------+
  | Public subnet 10.0.10.0/24 (ap-southeast-1a)         |
  | Main route table: 0.0.0.0/0 -> Internet Gateway      |
  |                                                      |
  |            nginx-proxy (HTTPS, cache, rate limit)    |
  |            /              |              \           |
  |        web-1           web-2           web-3         |
  |       (primary)       (primary)       (backup)       |
  +------------------------------------------------------+
```

## Prerequisites

- AWS lab account with permission to create and delete the stack
- AWS CLI, Terraform, OpenSSH, curl and jq
- SSH key pair at `~/.ssh/id_ed25519`
- Environment: GitHub Codespace at first, then Ubuntu on WSL after the free Codespace limit ran out

## Deployment

```bash
cd Assignments/Assignment02/project
cp terraform.tfvars.example terraform.tfvars   # set a unique env_prefix
terraform init
terraform fmt -recursive
terraform validate
terraform plan -out=assignment02.tfplan
terraform apply assignment02.tfplan
terraform output
```

## VPC and routing

The VPC `aws_vpc.myapp_vpc` is created in the root `main.tf` with DNS support and DNS hostnames. Its `id` is passed to the networking module as `vpc_id`, and its `default_route_table_id` is passed as `default_route_table_id`. The module creates the public subnet and Internet Gateway, and manages the VPC main route table with `aws_default_route_table`, adding `0.0.0.0/0` to the Internet Gateway. The public subnet uses this main route table, so its internet traffic goes through the gateway.

## Modules

| Module | Inputs | Outputs |
|---|---|---|
| networking | vpc_id, default_route_table_id, subnet_cidr_block, availability_zone, env_prefix | vpc_id, subnet_id, igw_id, route_table_id |
| security | vpc_id, env_prefix, my_ip | nginx_sg_id, backend_sg_id |
| webserver | env_prefix, instance_name, instance_type, ami_id, availability_zone, subnet_id, security_group_id, public_key, script_path, instance_suffix, common_tags | instance_id, public_ip, private_ip |

The webserver module is used once for Nginx and with `for_each` for web-1, web-2 and web-3. IMDSv2 is required on all instances.

## Security group rules

| Group | SSH 22 | Web | Outbound |
|---|---|---|---|
| Nginx | deployment machine public IP /32 | 80 and 443 from 0.0.0.0/0 | all |
| Backends | deployment machine public IP /32 | 80 from the Nginx security group only | all |

If the public IP of the deployment machine changes, run `terraform apply` again.

## Backend configuration

The upstream block in `/etc/nginx/nginx.conf` uses the backend private IPs on port 80 with `max_fails=1 fail_timeout=5s`. Only web-3 has the `backup` flag.

Task 6 settings are applied to the running server with `scripts/task6.sed`:

- custom 404, 502 and 503 pages with `proxy_intercept_errors on`
- `limit_req_zone` at 5 requests per second, burst 5, status 429

`scripts/health-check.sh` runs on the Nginx instance, checks each backend every 30 seconds, logs the status to `~/health.log` and prints an ALERT on failure. The backend private IPs are written in the script and must be updated after a new deployment.

## Tests

| Test | Method | Expected result |
|---|---|---|
| HTTPS | `curl --cacert <cert> https://<nginx-ip>/health` | Nginx is healthy |
| Load balancing | repeat `/backend-check` | web-1 and web-2 only |
| Cache | request the same new URL on `/` twice | MISS, then HIT |
| Failover | stop httpd on web-1 and web-2 | web-3 responds |
| Redirect | `curl -D - http://<nginx-ip>/` | 301 to HTTPS |
| Rate limit | 30 parallel requests | some HTTP 429 |
| Error pages | missing URL, then all backends stopped | custom 404 and 502 |
| Health check | stop and start web-2 | DOWN, then UP |

## Log locations

- Nginx access log: `/var/log/nginx/access.log`
- Nginx error log: `/var/log/nginx/error.log`
- Bootstrap log: `/var/log/cloud-init-output.log`
- Health log: `~/health.log` on the Nginx instance

## What the backup test proves, and limitations

The test shows that web-3 receives traffic only when both primary backends are unavailable, so the service survives the failure of the primaries. It does not give full high availability: there is only one Nginx proxy and one Availability Zone, so both are single points of failure. The certificate is self-signed and only suitable for a lab.

## Troubleshooting

- 502 error: run `sudo nginx -t`, check upstream private IPs and confirm httpd is active.
- SSH timeout: the public IP may have changed, so run `terraform apply` again.
- Certificate error: copy the certificate again after an instance is replaced.
- Cache not showing HIT: keep the URL and query string identical.

## Cleanup

```bash
terraform destroy
terraform state list
```

## References

- AWS documentation: security groups, route tables, IMDSv2
- HashiCorp documentation: modules, templatefile, state
- Nginx documentation: upstream, proxy cache, rate limiting
