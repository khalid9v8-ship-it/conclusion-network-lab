# Conclusion Project: Multi-Service Network Lab

Course project for **COS370 Network Simulation**, King Saud University, Fall 2026.

A routed network built in **GNS3** and **VMware**: four Cisco c7200 routers run **OSPF** in a single area over a `189.9.0.0/16` address plan split into `/20` subnets. Nine virtual machines connect to the four LANs through GNS3 cloud nodes: four Windows 7 clients and five servers providing **DNS, web, mail, FTP and VoIP**.

![Network topology](images/topology.png)

## At a glance

| Item | Details |
|---|---|
| Simulator | GNS3 + VMware (each VM on its own host-only VMnet, attached through a GNS3 Cloud node) |
| Routers | 4 × Cisco c7200, IOS 15.2(4)S5 |
| Switches | 4 × GNS3 built-in Ethernet switch (all ports access VLAN 1) |
| Routing | OSPF process 1, area 0, per-interface `ip ospf cost` |
| Default route | R2 runs `default-information originate always` |
| Address plan | `189.9.0.0/16`, every subnet `/20` (mask `255.255.240.0`) |

## Address plan

### LANs

| LAN | Subnet | Router (gateway) | Hosts |
|---|---|---|---|
| N1 | 189.9.32.0/20 | R1 f0/0 – 189.9.32.1 | client1 .2, DNS server .3 |
| N2 | 189.9.64.0/20 | R2 f0/0 – 189.9.64.1 | client2 .2, web server .3 |
| N3 | 189.9.16.0/20 | R3 f0/0 – 189.9.16.1 | client3 .2, mail server .3 |
| N4 | 189.9.48.0/20 | R4 f0/0 – 189.9.48.1 | client4 .2, VoIP server .3, FTP server .4 |

### Router-to-router links

| Link | Subnet | Ends | OSPF cost |
|---|---|---|---|
| R1–R2 | 189.9.80.0/20 | R1 f0/1 .80.1 – R2 f0/1 .80.2 | 1 |
| R1–R3 | 189.9.96.0/20 | R1 f1/0 .96.1 – R3 f0/1 .96.2 | 2 |
| R1–R4 | 189.9.112.0/20 | R1 f2/0 .112.1 – R4 f0/1 .112.2 | 2 |
| R2–R3 | 189.9.128.0/20 | R2 f1/0 .128.1 – R3 f1/0 .128.2 | 5 |
| R2–R4 | 189.9.144.0/20 | R2 f2/0 .144.1 – R4 f1/0 .144.2 | 7 |
| R3–R4 | 189.9.160.0/20 | R3 f2/0 .160.1 – R4 f2/0 .160.2 | 3 |

OSPF router IDs: R1 `189.9.112.1`, R2 `189.9.144.1`, R3 `189.9.160.1`, R4 `189.9.160.2`.

## Servers and clients

| Role | OS | IP | Main settings |
|---|---|---|---|
| DNS | Windows Server 2012 R2 | 189.9.32.3 | Zone `khalid.com` (A records for every server and client, MX → `mail.khalid.com`), reverse zone `9.189.in-addr.arpa` |
| Web | Windows Server 2012 R2 | 189.9.64.3 | IIS, `http://www.khalid.com` |
| Mail | Windows Server 2012 R2 | 189.9.16.3 | hMailServer 5.6.7 – SMTP 25, POP3 110, IMAP 143; accounts `client1-4@khalid.com` |
| FTP | Windows Server 2012 R2 | 189.9.48.4 | IIS FTP on port 21; anonymous read + one user account |
| VoIP | AsteriskNOW (Asterisk 1.4.5) | 189.9.48.3 | SIP extensions 6000–6003, dial plan `_600X → Dial(SIP/${EXTEN})` |
| Clients 1–4 | Windows 7 Pro SP1 | .2 in each LAN | Thunderbird 60.8 (mail), MicroSIP (extensions 6000–6003), Internet Explorer, `ftp.exe` |

All hosts use DNS server `189.9.32.3` and their LAN's `.1` as the gateway.

## Repository contents

| Path | Contents |
|---|---|
| [`configs/`](configs) | Startup configuration of R1–R4, exported from the GNS3 project |
| [`docs/Conclusion_Configuration.pdf`](docs/Conclusion_Configuration.pdf) | Expected routing table for each router, router configurations, switch and host settings, and `show ip route` output for R1–R4 |
| [`images/topology.png`](images/topology.png) | Topology diagram from GNS3 |

## Tools

GNS3 · Cisco IOS · OSPF · VMware · Windows Server 2012 R2 (DNS, IIS, FTP) · hMailServer · Asterisk · Windows 7
