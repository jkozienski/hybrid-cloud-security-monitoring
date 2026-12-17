[Project overview](../README.md) · [Infrastructure](infrastructure.md) · [Security implementation](security-implementation.md) · [Security assessment](security-assessment.md)

# Detection validation

**What did a second source of evidence add?** For SSH, the network sensor identified a pattern of connections and the endpoints confirmed authentication failures. For the reverse shell, both layers missed the session itself. The host logs preserved a later change worth investigating.

## Method and scope

I ran six authorized lab scenarios involving an EC2 workload (`10.0.1.101`) and a VMware guest (`192.168.138.129`). Suricata inspected mirrored traffic at the AWS workload and the VPN gateway. Wazuh collected endpoint events from both targets. I manually compared agent names, destination addresses, event descriptions and test windows.

I counted each alert by its origin. A Suricata signature displayed under Wazuh rule `86601` counts once in the network column. Host columns cover the target agents only. I assessed each case separately. The records do not show that the SSH attempts provided access for later exercises.

## Detection coverage

| Scenario | AWS network | AWS host | On-premises network | On-premises host |
|---|---|---|---|---|
| TCP SYN scan | Detected | None observed | Detected | None observed |
| Host discovery | Inconclusive | None observed | Inconclusive | None observed |
| SSH brute force | Detected | Detected | Detected | Detected |
| Account creation and sudo use | None observed | Detected | None observed | Detected |
| Reverse shell | None observed | Indirect | None observed | Indirect |
| PHP web shell | Detected | None observed | Detected | Inconclusive |

| Status | Interpretation |
|---|---|
| **Detected** | A matching alert identified the behavior being tested at that layer. |
| **Indirect** | Related activity was visible, but the session itself was unidentified. |
| **None observed** | I found no matching alert in the reviewed test window. |
| **Inconclusive** | The test conditions or the available records prevent a reliable attribution. |

The screenshots are selected excerpts. Some flow timestamps include an explicit UTC offset while dashboard rows show display times. The comparison is by test window and target, without claiming an exact match for each connection. Negative findings rely on the original test observations. The lab has been decommissioned, so the complete event history cannot be queried again.

## 1. TCP SYN scan

**Could the sensor distinguish traffic to the two targets after VXLAN delivery?**

Both records show the test client `10.0.1.142`, the signature `LOCAL Nmap SYN Scan Detected` (SID `9000001`) and `vxlan encapsulation`. The destination changes from the AWS workload to the VMware guest. This is the strongest evidence that one sensor received traffic for both targets.

I found no corresponding alert from either target agent. The selected host logs offered little context for these connection attempts.

<details>
<summary>Compare the two VXLAN event records</summary>

**AWS target — SYN signature and original destination**

![AWS target — SYN signature and original destination](../assets/screenshots/detection-validation/cloud-syn-alert.png)

**VMware target — same signature, different destination**

![VMware target — same signature, different destination](../assets/screenshots/detection-validation/onprem-syn-alert.png)

</details>

## 2. Host discovery

**Could the same detection rule assess discovery on both network paths?**

The retained record shows a single address on the directly connected AWS subnet and a full routed VMware subnet. The two trials also used different privilege levels. No matching alert was observed, but those differences prevent a controlled comparison.

The project notes describe an ICMP rule (SID `9000005`). The record does not establish which probes reached the sensor. [AWS excludes ARP from Traffic Mirroring](https://docs.aws.amazon.com/vpc/latest/mirroring/traffic-mirroring-network-limitations.html), and the routed VPN does not extend the local Ethernet segment. The cause of the remote result remains unresolved.

## 3. SSH brute force

**Did the connection pattern coincide with authentication failures?**

The lab recorded `LOCAL SSH Brute Force Attempt` (SID `9000002`) for both targets. The network alerts identify TCP port 22, and the two host views show repeated password failures under Wazuh rule `2502`. The local VM also recorded SSH authentication failures under `5760`.

The findings support repeated unsuccessful attempts. The sensor’s `allowed` action describes packet handling and says nothing about whether credentials were accepted.

<details>
<summary>Compare network and authentication evidence for each target</summary>

**AWS target — SSH traffic reported by the sensor**

![Suricata SID 9000002 for the AWS workload on TCP 22](../assets/screenshots/detection-validation/cloud-ssh-alert.png)

**AWS target — repeated password failures**

![AWS target — repeated password failures](../assets/screenshots/detection-validation/cloud-authentication.png)

**VMware target — SSH traffic reported by the sensor**

![VMware target — SSH traffic reported by the sensor](../assets/screenshots/detection-validation/onprem-ssh-alert.png)

**VMware target — password and SSH authentication failures**

![VMware target — password and SSH authentication failures](../assets/screenshots/detection-validation/onprem-authentication.png)

</details>

## 4. Post-exploitation activity

**Which changes could an analyst verify from the target logs?**

Both agents recorded new accounts (`5902`), successful use of sudo as root (`5402`) and first use of sudo (`5403`). No corresponding Suricata signature appeared. The host records establish administrative activity. Determining whether it was authorized would require account ownership and change records.

<details>
<summary>Inspect account creation and sudo events</summary>

**AWS target — account creation and sudo activity**

![AWS target — account creation and sudo activity](../assets/screenshots/detection-validation/cloud-account-events.png)

**VMware target — account creation and sudo activity**

![VMware target — account creation and sudo activity](../assets/screenshots/detection-validation/onprem-account-events.png)

</details>

## 5. Reverse shell

**Could either layer identify the interactive session directly?**

Neither layer raised a direct session alert. Both target agents reported a crontab change (`2832`). This gives an analyst a time and host to investigate, but the alert alone cannot establish what ran or which process initiated the connection.

A follow-up validation would compare process ancestry and outbound connection records against the same time window. Those records were unavailable here.

<details>
<summary>Inspect the two crontab changes</summary>

**AWS target — crontab change under rule 2832**

![AWS target — crontab change under rule 2832](../assets/screenshots/detection-validation/cloud-crontab.png)

**VMware target — crontab change under rule 2832**

![VMware target — crontab change under rule 2832](../assets/screenshots/detection-validation/onprem-crontab.png)

</details>

## 6. PHP web shell

**Could the sensor recognize suspicious HTTP requests on both paths?**

The cloud window shows a local parameter signature alongside Emerging Threats Open signatures. The VMware event details confirm SID `9000012` and destination `192.168.138.129`. The dashboard lists show the parameter signature by name. Its SID (`9000010`) comes from the original report.

The network results establish recognition of request patterns. No corresponding AWS host alert was observed. On the local VM, an AppArmor denial (`52002`) appeared around 16:44, roughly seven minutes before the displayed HTTP alerts at 16:51. The available record lacks a process or request identifier tying the events together. I therefore left the local host result inconclusive.

<details>
<summary>Compare HTTP signatures in the two test windows</summary>

**AWS test window — local and Emerging Threats HTTP alerts**

![AWS test window — local and Emerging Threats HTTP alerts](../assets/screenshots/detection-validation/cloud-http-alerts.png)

**VMware test window — local parameter and command alerts**

![VMware test window — local parameter and command alerts](../assets/screenshots/detection-validation/onprem-http-alerts.png)

![VMware HTTP event showing SID 9000012 and destination port 80](../assets/screenshots/detection-validation/onprem-http-detail.png)

</details>

## Limits of the comparison

The scenarios differ in scope and evidence quality. A single percentage would combine direct detections, secondary activity and unresolved observations. The lab also lacked a controlled comparison of managed rules alone against managed and custom rules together. The [security assessment](security-assessment.md) describes how to improve repeatability.
