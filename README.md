# pfSense VMware Windows Lab

This repository documents a local, authorized pfSense lab built on VMware with Windows-based client and administrative systems. The goal is to create a repeatable firewall, routing, NAT, VPN, logging, and validation environment for security engineering, blue-team testing, and controlled purple-team exercises.

## Scope

This lab is intended for systems you own or are explicitly authorized to test.

Default lab boundaries:

| Zone | Purpose | Example Network |
|---|---|---|
| WAN | Upstream internet or NAT path through VMware | DHCP from VMware NAT or bridged network |
| LAN | Trusted internal Windows systems | `192.168.10.0/24` |
| DMZ | Isolated service network for test servers | `192.168.20.0/24` |
| OPT/VPN | Optional remote-access or test segment | `192.168.30.0/24` |

Do not connect real production networks, client assets, or third-party targets unless the authorization, rules of engagement, test window, and stop conditions are documented.

## Documentation

- [pfSense VMware Windows Lab Guide](docs/pfsense-vmware-windows-lab-guide.md)

## Recommended Lab Outcomes

- Build a working pfSense firewall VM in VMware.
- Segment Windows clients from test services with LAN and DMZ interfaces.
- Configure NAT, DHCP, DNS forwarding/resolution, and baseline firewall policy.
- Capture evidence for each control: screenshots, firewall logs, packet captures, and validation output.
- Practice detection and response using safe, non-destructive traffic.
- Maintain a change log so firewall rules and risk decisions are auditable.

## Safety Rules

- Keep testing inside the lab CIDR ranges unless written authorization says otherwise.
- Prefer passive review and safe connectivity checks before scans.
- Avoid destructive testing, credential attacks, persistence, stealth, malware, or data exfiltration.
- Stop testing if traffic reaches an unintended network, service instability appears, or ownership is unclear.
- Record findings as risks with affected assets, likelihood, impact, owner, remediation, and residual risk.

