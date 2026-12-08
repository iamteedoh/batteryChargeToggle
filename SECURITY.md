# Security Policy

## Reporting a vulnerability

**Do not report security vulnerabilities through public GitHub issues,
discussions, or pull requests.**

Use GitHub's private vulnerability reporting instead:

1. Open the repository's **Security** tab or go directly to
   [Report a vulnerability](https://github.com/iamteedoh/batteryChargeToggle/security/advisories/new).
2. Provide the details requested below.

If private reporting is unavailable, contact the maintainer through the
[iamteedoh GitHub profile](https://github.com/iamteedoh).

## Triage expectations

This is a solo-maintained open-source project handled on a **best-effort**
basis. Valid security reports are prioritized as time permits. There is no paid
bug bounty program.

## What to include

- A clear description of the vulnerability and its potential impact
- Reproduction steps or a minimal proof of concept
- The affected release tag, commit SHA, OS/platform, and component
- A suggested remediation, if known

Never include live bearer tokens, passwords, SSH keys, kubeconfigs, private
hostnames, or unredacted personal data in a report.

## Security-sensitive areas

batteryChargeToggle runs with root privileges and writes to kernel interfaces,
so the most sensitive surfaces are:

- The automatic privilege escalation (`exec sudo "$0" "$@"`) and any argument
  handling around it
- Writes to sysfs charge threshold files under `/sys/class/power_supply/`
- The `BAT` path construction and files read from sysfs
- Battery values read from sysfs and interpolated into `awk` expressions
- CI and release automation workflows

## Supported versions

Security fixes land on `main` and ship in the next tagged release. Please test
against the latest release or `main` before reporting a vulnerability.
