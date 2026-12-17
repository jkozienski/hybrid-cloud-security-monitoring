# Hybrid Cloud Security Monitoring

<p align="left">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/Suricata-EF3B2D?style=for-the-badge" alt="Suricata">
  <img src="https://img.shields.io/badge/Wazuh-005571?style=for-the-badge" alt="Wazuh">
  <img src="https://img.shields.io/badge/WireGuard-88171A?style=for-the-badge&logo=wireguard&logoColor=white" alt="WireGuard">
  <img src="https://img.shields.io/badge/Linux-333333?style=for-the-badge&logo=linux&logoColor=white" alt="Linux">
</p>

**Network and host-based intrusion detection across AWS and an on-premises network**

I designed and deployed an academic lab that combined **Suricata** network monitoring with **Wazuh** endpoint monitoring across AWS and VMware. I used two AWS Traffic Mirroring sessions to feed one passive sensor and tested six scenarios against two targets.

The two sources answered different questions. Suricata flagged TCP SYN scans against both targets, while Wazuh agents recorded local account creation. During the SSH tests, the sensor flagged repeated connections and the host logs confirmed failed authentication.

[Architecture](#architecture) · [Technology stack](#technology-stack) · [Detection results](#detection-results) · [Technical documentation](#technical-documentation)

## Architecture

![AWS and VMware topology showing two mirror sources and the WireGuard gateway](assets/diagrams/hybrid-cloud-architecture.svg)

[Editable diagram](assets/diagrams/hybrid-cloud-architecture.drawio) · [Full-size PNG](assets/diagrams/hybrid-cloud-architecture.png)

Four Ubuntu EC2 instances shared one public subnet. The Wazuh server also routed traffic to a VMware guest over WireGuard.

I mirrored the cloud workload’s network interface and the VPN gateway’s interface. That placement exposed the routed traffic on the AWS side of the tunnel to Suricata. Traffic confined to VMware bypassed both observation points.

I verified packet delivery by checking the original destination addresses and the value `vxlan encapsulation` in the Suricata event field `data.pkt_src`.

<details>
<summary>View the VXLAN alert for the on-premises VM</summary>

![Suricata SYN scan alert for 192.168.138.129 with VXLAN packet source](assets/screenshots/detection-validation/onprem-syn-alert.png)

*The sensor recorded a SYN scan targeting the local VM (192.168.138.129). The packet source field shows VXLAN encapsulation.*

</details>

## Technology stack

| Category | Technologies |
|---|---|
| Cloud infrastructure | Amazon EC2, Amazon VPC, Security Groups |
| Networking | TCP/IP, WireGuard VPN, VXLAN |
| Traffic monitoring | AWS Traffic Mirroring |
| Intrusion detection | Suricata, Emerging Threats Open, custom signatures |
| Security monitoring | Wazuh (HIDS/SIEM) |
| Operating system | Ubuntu Linux |
| Virtualization | VMware Workstation |

## Security implementation

I configured Suricata with Emerging Threats Open and custom signatures for selected test scenarios. A Wazuh agent on the sensor read JSON events from `/var/log/suricata/eve.json`. Three more agents monitored the two targets and the test client.

![Suricata and three endpoint agents send events to Wazuh Manager. Filebeat forwards alerts to the indexer for review in the dashboard.](assets/diagrams/security-event-flow.svg)

[Full-size PNG](assets/diagrams/security-event-flow.png)

I manually compared alerts in the Wazuh dashboard using the reporting agent, destination IP and test window.

![Wazuh lists four active agents on the sensor, test client and both monitored targets](assets/screenshots/security-implementation/wazuh-active-agents.png)

*The dashboard shows all four agents connected, including the on-premises VM.*

## Detection results

[Review all six scenarios and their evidence](docs/detection-validation.md)

The network columns count Suricata signatures, including those displayed in Wazuh. The host columns count events from the target agents. **None observed** means the reviewed records contained no matching alert.

| Scenario | AWS network | AWS host | On-premises network | On-premises host |
|---|---|---|---|---|
| TCP SYN scan | Detected | None observed | Detected | None observed |
| Host discovery | Inconclusive | None observed | Inconclusive | None observed |
| SSH brute force | Detected | Detected | Detected | Detected |
| Account creation and sudo use | None observed | Detected | None observed | Detected |
| Reverse shell | None observed | Indirect | None observed | Indirect |
| PHP web shell | Detected | None observed | Detected | Inconclusive |

**Indirect** means the agents recorded related activity such as crontab changes. Neither layer identified the reverse shell session itself.

**Inconclusive** marks two evidence gaps. The host discovery tests differed in scope and network path. The available timestamps also failed to establish a link between an AppArmor denial and the on-premises web request.

## Security review

Combining the VPN gateway and Wazuh services on one instance reduced the lab footprint. A failure there would interrupt both hybrid connectivity and centralized monitoring. My first changes for a production design would be to separate those roles, isolate management services and restrict agent access to trusted sources.

## Technical documentation

| Guide | What it covers |
|---|---|
| [Infrastructure](docs/infrastructure.md) | Routing, access controls, WireGuard and the two traffic mirror sources |
| [Security implementation](docs/security-implementation.md) | Suricata signatures, Wazuh agents and event validation |
| [Detection validation](docs/detection-validation.md) | Six scenarios, event records and limits of the findings |
| [Security assessment](docs/security-assessment.md) | Exposure, failure modes and proposed improvements |

## Project background

I independently completed the end-to-end technical implementation, from network design and deployment through integration, testing and analysis. The original report was a joint submission for the Cloud Computing Security course at Cracow University of Technology. I prepared this technical case study from the lab records.

All tests took place in an authorized educational lab. The infrastructure has since been decommissioned. Screenshots are cropped excerpts from the lab. Credentials and private keys are excluded. The screenshots retain private lab addresses and AWS resource IDs for comparison across views.
