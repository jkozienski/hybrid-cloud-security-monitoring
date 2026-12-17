[Project overview](../README.md) · [Infrastructure](infrastructure.md) · [Security implementation](security-implementation.md) · [Detection validation](detection-validation.md)

# Security assessment and lessons learned

The design met a narrow objective. One passive sensor captured selected flows to both targets, and endpoint agents supplied context about authentication and local changes. The main operational risk was concentrating connectivity and monitoring on one server.

This review covers the decommissioned lab. The priorities below reflect the potential impact of carrying these design choices into a larger deployment. The retained records contain no failover, load or recovery measurements.

## Controls and boundaries

| Implemented control | Evidence | Boundary |
|---|---|---|
| WireGuard between AWS and VMware | [Peer status](../assets/screenshots/infrastructure/wireguard-client-status.png) | Encryption covered the tunnel segment. Application security still depends on the services at each end. |
| Two traffic mirror sources | [Network paths](infrastructure.md#traffic-mirroring) | Traffic confined to the local network bypassed the cloud sensor. |
| Central event collection | [Four connected agents](../assets/screenshots/security-implementation/wazuh-active-agents.png) | An active connection alone cannot establish that every log source is healthy. |
| Custom and managed signatures | [Rule configuration](../assets/screenshots/security-implementation/suricata-rule-files.png) | Matches demonstrate specific behaviors. False-positive rates remain unknown. |

## Recommended changes in priority order

These are proposed changes for a future deployment.

### 1. Restrict access to the management server

The initial Wazuh group allowed agent services from any IPv4 address. SSH and HTTPS had administrator-specific grants, but a separate all-traffic rule also admitted the entire AWS subnet, including the simulated compromised client. The sensor also accepted UDP 4789 from the entire `10.0.0.0/8` range. These permissions describe allowed traffic. They do not prove that every permitted service was listening.

Move management services to a private subnet. Allow event forwarding only from enrolled endpoint networks, restrict enrollment to provisioning periods and remove unused UDP permissions. Limit VXLAN delivery to verified mirror sources. Validate the changes by checking agent connectivity, mirror delivery and denial of unauthorized management access.

### 2. Separate routing from security monitoring

Loss of the Wazuh instance would interrupt the VPN path and centralized analysis together. The independent sensor could still inspect eligible cloud traffic, although its alerts would lose their central destination. The available evidence does not establish how many events would be recoverable after an outage.

Use a dedicated VPN gateway, define recovery objectives and test restoration of configuration and indexed alerts. After a gateway replacement, check both the route targets and mirror sources. Restoring connectivity alone could leave monitoring incomplete.

### 3. Measure collection health and improve detection

Monitor sensor packet drops, EVE file freshness, agent disconnects, forwarding queues and indexing delays. Establish a normal traffic baseline before sizing additional sensors. The original lab provides no throughput or capacity measurements.

Neither layer identified the reverse shell session directly. A [crontab change](../assets/screenshots/detection-validation/cloud-crontab.png) supported investigation but did not identify which process opened a connection. Add process execution and network connection telemetry, then compare the results with ordinary administrative activity.

### 4. Make changes reproducible

Version sanitized network policies and detection rules. Record the precise test window, time zone, rule revision and expected evidence for each target. Keep secrets outside the repository. Repeat tests with managed rules alone and then with local rules enabled to isolate their contribution.

## Decision

For a repeat lab, I would retain the two observation points and capture final configuration snapshots. Before adapting the design to a shared environment, I would first narrow management access and separate the VPN gateway from the monitoring server.
