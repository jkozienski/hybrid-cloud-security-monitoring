[Project overview](../README.md) · [Infrastructure](infrastructure.md) · [Detection validation](detection-validation.md) · [Security assessment](security-assessment.md)

# Security technology implementation

The lab collected two independent types of evidence. Suricata inspected mirrored packets. Wazuh agents collected operating system events. Both reached one dashboard, so identifying the originating agent was essential when interpreting an alert.

## Passive network detection

Suricata 7.0.3 ran on a dedicated Ubuntu instance. Event records identify `ens5` as the capture interface. AWS sent packet copies to the sensor, leaving the original traffic outside its control. This deployment could raise alerts but could not block the original connection inline.

I enabled Emerging Threats Open and added local signatures to cover selected test behaviors. The following excerpt reproduces the visible settings in `suricata.yaml`.

```yaml
default-rule-path: /var/lib/suricata/rules
rule-files:
  - suricata.rules
  - local.rules
```

![Suricata configuration listing both rule files](../assets/screenshots/security-implementation/suricata-rule-files.png)

| Local SID | Behavior | Evidence |
|---|---|---|
| `9000001` | TCP SYN scan | Detailed events for both targets |
| `9000002` | Repeated SSH connections | [AWS alert](../assets/screenshots/detection-validation/cloud-ssh-alert.png) and [VMware alert](../assets/screenshots/detection-validation/onprem-ssh-alert.png) |
| `9000005` | ICMP discovery | Project notes only, no matching alert established |
| `9000010` | HTTP command parameter | SID from project notes, signature name in dashboard |
| `9000012` | Specific command pattern in HTTP | [VMware event details](../assets/screenshots/detection-validation/onprem-http-detail.png) |

The rule bodies were unavailable after decommissioning. Exact thresholds and matching conditions remain unverified. I added local rules proactively. The records contain no controlled comparison with ET Open alone.

## Endpoint monitoring

I used the all-in-one installer for the Wazuh 4.14.5 server. The manager analyzed incoming events, Filebeat forwarded alerts to the indexer, and the dashboard queried the indexed data. Four Linux agents ran version 4.14.0.

![Four active agents and their private addresses in Wazuh](../assets/screenshots/security-implementation/wazuh-active-agents.png)

| Agent | Host | Role in the investigation |
|---|---|---|
| 001 | `cloud-victim-ec2` | AWS target shown as `cloud-victim` in the diagram |
| 002 | `suricata-sensor` | Suricata EVE records from both network paths |
| 003 | `onprem-victim` | Local VM events forwarded through the VPN |
| 004 | `compromised-client` | Host monitoring on the test client |

Agent enrollment and ongoing event delivery served different purposes. The lab allowed TCP 1515 for enrollment and TCP 1514 for event forwarding. A separate UDP 1514 permission was visible, but its use was not established.

## Event collection

On the sensor, I configured the Wazuh agent to read the Suricata EVE file as JSON. This is the relevant `ossec.conf` excerpt.

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

![Wazuh localfile configuration for Suricata JSON events](../assets/screenshots/security-implementation/wazuh-eve-input.png)

The [Wazuh integration guide](https://documentation.wazuh.com/current/proof-of-concept-guide/network-ids-integration.html) describes this collection method. I checked the indexed fields to verify that collection and parsing preserved the signature and destination.

## Packet-to-dashboard validation

I compared a [cloud SYN alert](../assets/screenshots/detection-validation/cloud-syn-alert.png) with an [on-premises SYN alert](../assets/screenshots/detection-validation/onprem-syn-alert.png).

| Field | Observation | Interpretation |
|---|---|---|
| `agent.name` | `suricata-sensor` | The sensor forwarded both events. |
| `data.dest_ip` | `10.0.1.101` or `192.168.138.129` | Each event retained its original target. |
| `data.pkt_src` | `vxlan encapsulation` | Suricata decoded mirrored traffic. |
| `data.alert.signature_id` | `9000001` | The same local signature matched both flows. |

Wazuh rule `86601` appears on Suricata alerts in the dashboard. Counting that entry again as an endpoint detection would inflate coverage.

For SSH, I manually compared the [network alert](../assets/screenshots/detection-validation/onprem-ssh-alert.png) with [authentication failures](../assets/screenshots/detection-validation/onprem-authentication.png) on the destination. The network record identified repeated connections. The host supplied evidence of failed authentication. This comparison did not rely on an automated cross-source rule.
