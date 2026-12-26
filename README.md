# Cloud Wasten

`wasten` is a command-line tool that finds wasted spend in your AWS account and
tells you how to remove it. It only reads: it never changes anything.

This repository holds the downloads. The source code is not public.

## Install

**macOS (Apple Silicon)**

```sh
brew install abdelrahman-a-ibrahim/tap/wasten
```

**Linux (x86-64)**

```sh
curl -fsSL https://github.com/abdelrahman-a-ibrahim/cloud-wasten-dist/releases/latest/download/install.sh | sh
```

The script checks the SHA-256 checksum and installs to `~/.local/bin`. It needs
no root access and also works on macOS.

Not supported yet: Windows, Intel Macs and Linux on Arm. Linux needs glibc 2.28
or newer (Ubuntu 20.04, Debian 10, RHEL 8, Amazon Linux 2023 and later).

## Use

```sh
wasten demo                      # sample report, no AWS account needed
wasten iam-policy                # the read-only permissions a scan needs
wasten scan                      # scan every enabled region
wasten scan -o report.html       # write a report you can share
```

`wasten scan` uses your existing AWS credentials (`AWS_PROFILE`, `aws configure`
or `aws sso login`).

## The beta

- Free. It covers EC2, EBS, Elastic IP, load balancers and NAT gateways, for one
  AWS account across all regions.
- No telemetry. The tool talks only to AWS, and your credentials and results stay
  on your machine.
- Savings are estimates based on list prices. Review each finding before you
  delete anything.

## Feedback

Open an [issue](https://github.com/abdelrahman-a-ibrahim/cloud-wasten-dist/issues).
Issues are public, so remove account IDs, resource names and credentials first.

## Uninstall

`brew uninstall wasten`, or for the script:
`rm -rf ~/.local/lib/wasten ~/.local/bin/wasten`

## License

Proprietary. Free to use under the terms in [LICENSE](LICENSE). Notices for the
open-source components are in `THIRD_PARTY_LICENSES.txt` inside each download.
