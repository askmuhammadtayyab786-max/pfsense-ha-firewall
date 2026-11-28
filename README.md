# pfsense-ha-firewall

A dual-firewall **pfSense High Availability** build: two pfSense instances synced with **CARP** virtual IPs, **XMLRPC** configuration sync and **pfsync** state sync, so an active-firewall failure doesn't drop existing sessions. Paired with VLAN-based network segmentation and an alias-driven, default-deny rule set.

> pfSense keeps its configuration as internal XML state rather than portable plain-text files the way Linux services do, so this repo documents the build (architecture, HA mechanics, verification steps) rather than shipping exported config files.

## What it does

- **CARP (Common Address Redundancy Protocol)** — both firewalls share virtual IPs on WAN and LAN; the backup firewall takes over the virtual IP automatically if the primary goes down, with no client-side reconfiguration.
- **XMLRPC configuration sync** — rule, alias and interface changes made on the primary are pushed to the secondary automatically, so both firewalls stay configuration-identical.
- **pfsync state sync** — active connection states replicate to the secondary over a dedicated sync link, so a failover doesn't reset in-flight sessions.
- **VLAN-segmented LAN** — users and servers are split onto separate network segments (LAN for users, a tagged VLAN/OPT1 for servers), so a compromised user endpoint can't directly reach server-tier systems.
- **Alias-based, default-deny rule set** — firewall rules reference reusable aliases (host/network/port groups) instead of hard-coded addresses, and the baseline policy is deny-all with explicit allow rules layered on top.
- **Mixed-host HA topology** — the two firewalls run on physically separate hypervisor hosts, so a single hardware failure can't take down both sides of the HA pair.

## Architecture

```
                         Internet
                             │
                    ┌────────┴────────┐
                    │   WAN (CARP VIP) │
                    │                  │
            ┌───────┴──────┐   ┌───────┴──────┐
            │  pfSense-1    │◄─►│  pfSense-2    │
            │  (primary)    │   │  (secondary)  │
            │  physical ESXi│   │  nested ESXi  │
            └───────┬───────┘   └───────┬──────┘
                    │   XMLRPC sync +   │
                    │   pfsync (state)  │
                    └─────────┬──────────┘
                    ┌──────────┴──────────┐
                    │   LAN (CARP VIP)     │
            ┌───────┴───────┐     ┌────────┴────────┐
            │  LAN — users   │     │ OPT1/VLAN 20 —  │
            │  workstations  │     │ servers         │
            └────────────────┘     └─────────────────┘
```

- **pfSense-1** runs on a physical ESXi host.
- **pfSense-2** runs as a nested hypervisor instance (VMware Workstation running its own virtualized ESXi), so the pair spans genuinely separate hardware without extra physical cabling.
- A jump server sits on the segmented network for controlled administrative access rather than exposing management interfaces directly.

## Build notes

1. **Base interfaces** — each pfSense instance gets WAN + LAN interfaces; the secondary is built out identically before HA sync is enabled so XMLRPC has a matching baseline to replicate onto.
2. **CARP VIPs** — a virtual IP is created on each interface (WAN and LAN) shared between the two firewalls, with the primary holding the higher CARP priority.
3. **State sync link** — a dedicated interface/link carries pfsync traffic between the two firewalls, isolated from user traffic.
4. **XMLRPC sync** — the secondary is registered as a sync target on the primary; rules, aliases, NAT and interface config changes replicate automatically.
5. **Network segmentation** — a second VLAN (OPT1 / VLAN 20) is carved out for servers, kept on a separate broadcast domain from the general LAN/user segment.
6. **Rule design** — default-deny on every interface, with explicit allow rules built from aliases (so a list of trusted hosts, admin subnets, or allowed services can be updated in one place instead of across every rule that references it).
7. **Verification** — confirm sync logs are clean (no XMLRPC errors), pull down the primary and confirm the secondary assumes the CARP VIPs and traffic continues, then confirm rules changed on the primary appear automatically on the secondary.

## Common issue: XMLRPC sync errors

A frequent early snag in pfSense HA builds is an XMLRPC sync failure between the two nodes (usually a connectivity, certificate-trust, or sync-user permission mismatch between the primary and secondary). Diagnosing it means checking the sync log on the primary, confirming the secondary's webConfigurator is reachable over the sync interface, and re-confirming the sync credentials — after which sync logs should show clean, successful pushes on every subsequent config change.

## Security notes

- Firewall policy is default-deny: nothing is permitted unless an explicit allow rule (built from an alias) exists for it.
- Server-tier systems sit on their own VLAN, separated from general user traffic.
- HA failover is transparent to clients — CARP VIPs and pfsync state mean no reconnection is required when the active node changes.

## Tech stack

pfSense · CARP · XMLRPC · pfsync · VLAN segmentation · VMware ESXi (physical + nested)

## Related project

Part of a larger end-to-end build: [secure-infra-from-scratch](https://github.com/askmuhammadtayyab786-max/secure-infra-from-scratch), which also covers network edge design, vSphere, DNS, threat modeling, secure edge (HAProxy/Nginx) and container security.
