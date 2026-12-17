[Project overview](../README.md) · [Security implementation](security-implementation.md) · [Detection validation](detection-validation.md) · [Security assessment](security-assessment.md)

# Infrastructure and network security

The lab paired four Ubuntu EC2 instances with one Ubuntu VM in VMware Workstation. The sensor needed a copy of traffic at two points, the cloud workload and the VPN gateway.

![AWS subnet, two traffic mirror sources and the WireGuard path to VMware](../assets/diagrams/hybrid-cloud-architecture.svg)

## Hosts and routing

| Host | Private IPv4 | Function |
|---|---|---|
| `compromised-client` | `10.0.1.142` | Internal test client |
| `cloud-victim` | `10.0.1.101` | AWS workload and first mirror source |
| `wazuh-server` | `10.0.1.41` | Wazuh services, VPN router and second mirror source |
| `suricata-sensor` | `10.0.1.83` | Destination for both mirror sessions |
| `onprem-victim` | `192.168.138.129` | Local workload and WireGuard peer |

All EC2 instances shared the public subnet `10.0.1.0/24`. The associated route table determined which traffic reached the gateway.

| Destination | Route target | Effect |
|---|---|---|
| `10.0.0.0/16` | Local | Traffic between AWS workloads stayed within the VPC. |
| `10.200.0.0/24` | Wazuh network interface | Forwarded traffic addressed to the tunnel network. |
| `192.168.138.0/24` | Same interface | Directed requests for the VMware network to the VPN router. |
| `0.0.0.0/0` | Internet gateway | Provided the default external route. |

![Four active AWS routes with the same interface target for both hybrid prefixes](../assets/screenshots/infrastructure/aws-routes.png)

A request from the test client to `10.0.1.101` used the local route. For `192.168.138.129`, the more specific VMware route took precedence over the default route. The gateway received that packet before WireGuard encrypted it for transit.

## WireGuard connectivity

The gateway used `10.200.0.1/24` on `wg0` and listened on UDP 51820. The VM used `10.200.0.2/24`. The client status showed the AWS subnet and the tunnel network assigned to its peer.

![Client peer prefixes, recent handshake, bidirectional transfer counters and keepalive](../assets/screenshots/infrastructure/wireguard-client-status.png)

The handshake and counters show that the peers exchanged data. The [SYN alert for the VMware address](../assets/screenshots/detection-validation/onprem-syn-alert.png) separately confirms that the sensor observed a TCP probe addressed to the remote host. The alert alone cannot establish that the destination service accepted a connection.

The server peer also listed `192.168.100.0/24`. Its purpose was undocumented, so the topology shows only the verified workload network. The original Linux forwarding settings, NAT policy and EC2 source/destination check state are unavailable.

## Network access controls

The test client and AWS workload shared a security group. The gateway and sensor each had a dedicated group. The table shows **initial inbound permissions**. I changed the client rules during validation and did not retain the final rule set.

| Security group | Recorded inbound permissions |
|---|---|
| Wazuh server | All traffic from `10.0.1.0/24`, TCP 22 and 443 from an administrator /32, TCP 1514/1515 plus UDP 1514/51820 from any IPv4 address |
| Client machines | TCP 1514 and 1515 from the AWS subnet, all traffic and a separate ICMP rule from the tunnel network, SSH from an administrator /32 |
| Suricata sensor | UDP 4789 from `10.0.0.0/8`, TCP 1514 and 1515 from the AWS subnet, SSH from an administrator /32 |

![Sensor inbound rules with the administrator address masked](../assets/screenshots/infrastructure/sensor-inbound-rules.png)

The initial client rules do not explain the later SSH and HTTP traffic between EC2 instances. The test records show that the services were reachable, but they do not establish which final rules permitted the traffic. The [security assessment](security-assessment.md) evaluates the broad grants separately.

## Traffic mirroring

Both sessions used the sensor interface as their target. The filter accepted eligible IPv4 traffic in both directions. AWS delivered packet copies over VXLAN on UDP 4789.

![Inbound and outbound IPv4 accept rules in the mirror filter](../assets/screenshots/infrastructure/mirror-filter.png)

<details>
<summary>Compare the two session forms</summary>

**Cloud workload.** The first source was the interface of the monitored EC2 workload.

![Cloud mirror session source and target](../assets/screenshots/infrastructure/cloud-mirror-session.png)

**VPN gateway.** The second source was the gateway interface. Its ENI identifier matches the hybrid route target above.

![Gateway mirror session source and target](../assets/screenshots/infrastructure/gateway-mirror-session.png)

These forms document configuration choices. The [paired event records](security-implementation.md#packet-to-dashboard-validation) provide evidence of packet delivery.

</details>

The gateway handled WireGuard encryption. Suricata inspected copies of packets on the AWS side without having to decrypt the tunnel. Traffic confined to VMware bypassed both sources. AWS also [excludes ARP from Traffic Mirroring](https://docs.aws.amazon.com/vpc/latest/mirroring/traffic-mirroring-network-limitations.html). That limitation alone cannot explain the result of a routed discovery test.
