# Reaching private-subnet CDP services from a Mac

The `semi-private` env keeps CDW/Trino, Hue and the DataLake master on private subnets (`10.10.0.0/16`). Their public DNS names resolve to private IPs, so they are unreachable from outside the VPC. I run a small EC2 bastion inside the VPC and an SSH SOCKS proxy through it. That gives the Mac browser a path to all of them at their own hostnames, with TLS/SNI and Knox redirects intact.

The bastion's `10.10.x` source IP is in-VPC, so the private NLB already has a return route to it and the path works without any other change.

## Use

```bash
./bastion-up.sh                 # create/start the bastion (idempotent), prints public IP
./bastion-connect.sh <pub-ip>   # ssh -D 1080 SOCKS proxy; leave running
# Browser -> SOCKS5 127.0.0.1:1080, remote DNS ON:
#   Firefox: about:config network.proxy.socks_remote_dns = true
#   FoxyProxy: SOCKS5 127.0.0.1:1080, "send DNS through proxy" on
# Then open:
#   https://<trino-vw-host>/ui/
#   https://hue-<trino-vw-host>/
./bastion-up.sh --stop          # stop compute billing when idle
```

## Finding the Trino VW host

The Trino virtual warehouse host is specific to your tenant and environment. Copy it from the virtual warehouse in the CDW UI, or ask the CLI:

```bash
cdp dw list-clusters                                  # note the cluster id for this env
cdp dw list-vws --cluster-id <cluster-id>             # note the vw id of the Trino VW
cdp dw describe-vw --cluster-id <cluster-id> --vw-id <vw-id>
```

Hue lives at the same host with `hue-` in front.

## Notes

- Scripts resolve the VPC and subnet by `Name` tag, not by ID, so they survive the weekly rebuild's new resource IDs. Re-run `bastion-up.sh` after a reaper cycle if the instance was taken.
- The bastion reuses the env key pair `srm-iceberg-keypair`. The private key lives at `../../cdp-tf-quickstarts/aws/srm-iceberg-ssh-key.pem` (gitignored, not committed).
- The security group `srm-iceberg-bastion-sg` opens tcp/22 to the current Mac public IP `/32` only. `bastion-up.sh` refreshes it on each run.
- A `t3.small` costs about $0.02/hr, so run `--stop` when idle.
