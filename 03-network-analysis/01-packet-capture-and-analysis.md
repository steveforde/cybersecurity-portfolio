# Network Traffic Analysis: Packet Capture & Protocol Inspection

## Objective

Use packet capture and network protocol analysis tools (**Wireshark** and **`tcpdump`**) to inspect network traffic, filter suspicious connections, analyze protocol headers, and identify indicators of compromise (IoCs) during security investigations.

---

## Scenario

Network-based attacks—such as port scans, cleartext credential interception, malware command-and-control (C2) beaconing, and unauthorized data exfiltration—leave observable traces on the wire. Security analysts must be able to capture live traffic from the command line on headless servers using `tcpdump` and perform deep packet inspection in Wireshark to isolate malicious flows and verify incident scope.

---

## Tool & Command Reference

### 1. Command-Line Packet Capture (`tcpdump`)

| Command / Flag | Purpose | Security Context |
| :--- | :--- | :--- |
| `sudo tcpdump -D` | Lists all available network interfaces | Identifies the active interface (e.g., `eth0`, `ens33`) before starting a capture |
| `sudo tcpdump -i eth0 -nn` | Captures traffic on `eth0` without DNS or port name resolution | Prevents slow DNS lookups and avoids tipping off an attacker's name server during an investigation |
| `sudo tcpdump -i eth0 -c 50` | Captures exactly 50 packets and exits | Prevents runaway capture files from filling disk space on production hosts |
| `sudo tcpdump -i eth0 -w capture.pcap` | Writes raw packet data to a `.pcap` file | Preserves forensic evidence for deeper offline inspection in Wireshark |
| `tcpdump -r capture.pcap -nn` | Reads and displays packets from an existing `.pcap` file | Allows offline triage of captured traffic without touching live interfaces |
| `tcpdump -r capture.pcap 'host 192.168.1.50 and port 443'` | Filters packets matching a specific IP address and port using BPF syntax | Isolates traffic tied to a suspected compromised host or C2 endpoint |

---

### 2. Wireshark Display Filters

| Display Filter | Purpose | Security Context |
| :--- | :--- | :--- |
| `ip.addr == 203.0.113.45` | Shows all traffic where the source or destination IP matches `203.0.113.45` | Traces all inbound and outbound communication involving an external IoC |
| `tcp.port == 22 \|\| tcp.port == 3389` | Filters SSH (port 22) or RDP (port 3389) sessions | Investigates potential brute-force login attempts or unauthorized remote access |
| `http.request` | Displays only HTTP request packets (`GET`, `POST`) | Surfaces cleartext web requests, suspicious user-agents, or payload downloads |
| `dns.qry.name contains "suspicious"` | Filters DNS queries containing a specific domain string | Detects DNS tunneling or connections to known malicious domains |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Isolates initial TCP `SYN` packets without `ACK` | Identifies high-volume port scanning activity (SYN scans) |
| `tcp.stream eq 0` | Reconstructs a single complete TCP conversation | Allows the analyst to use **Follow > TCP Stream** to read full session payloads |

---

## High-Risk Ports & Protocols Reference

| Port | Protocol | Encryption | Primary Security Risk |
| :--- | :--- | :--- | :--- |
| **20 / 21** | FTP | None (Cleartext) | Credentials and transferred files can be sniffed directly from packet payloads |
| **22** | SSH | Encrypted | Target for credential stuffing, brute-force attacks, and unauthorized key usage |
| **23** | Telnet | None (Cleartext) | Transmits usernames, passwords, and commands in plain text; should be disabled |
| **53** | DNS | Usually Unencrypted | Used for domain resolution; abused for DNS tunneling and C2 communication |
| **80** | HTTP | None (Cleartext) | Unencrypted web traffic vulnerable to sniffing and man-in-the-middle (MitM) tampering |
| **443** | HTTPS | Encrypted (TLS) | Encrypted web traffic; commonly abused by malware to blend C2 traffic with normal browsing |
| **445** | SMB | Optional | Frequently targeted for lateral movement, credential relay, and ransomware propagation |
| **3389** | RDP | Encrypted | High-value target for external brute-force attacks and initial network compromise |

---

## Key Security Takeaways

* **Preserve Evidence Before Filtering:** Always capture full traffic to a `.pcap` file (`-w`) first when investigating an active incident, then apply display filters on a copy so critical context is never permanently dropped.
* **Use `-nn` in `tcpdump`:** Disabling host and port resolution speeds up packet capture and avoids generating outbound reverse-DNS queries during live incident triage.
* **Correlate Layers:** Combine network indicators (IPs, ports, DNS queries, HTTP user-agents) with endpoint logs and SIEM alerts to confirm whether suspicious traffic resulted in actual host compromise.