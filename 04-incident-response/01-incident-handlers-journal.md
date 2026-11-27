# Incident Handler's Journal

## Objective

Document security incident investigations using the **5 W's** framework and log hands-on experience using core detection, packet analysis, threat intelligence, and SIEM tools throughout the incident response lifecycle.

---

## Journal Entries

### Entry #1 — Documenting a Cybersecurity Incident
**Date:** November 15, 2026

| Field | Details |
| :--- | :--- |
| **Description** | **Documenting a cybersecurity incident**<br><br>This incident occurred across two NIST incident response phases:<br>• **Detection and Analysis:** The scenario outlines how the organization first detected the ransomware incident and contacted external specialists for technical assistance.<br>• **Containment, Eradication, and Recovery:** The organization contained the incident by shutting down affected computer systems and partnered with external organizations to support eradication and recovery. |
| **Tool(s) Used** | None |
| **The 5 W's** | • **Who:** An organized group of unethical hackers<br>• **What:** A ransomware security incident<br>• **Where:** At a healthcare company<br>• **When:** Tuesday at 9:00 a.m.<br>• **Why:** Threat actors gained initial access via a phishing attack and deployed ransomware to encrypt critical files, demanding a large financial ransom in exchange for the decryption key. |
| **Additional Notes** | • How could the healthcare company prevent an incident like this from occurring again?<br>• Should the company pay the ransom to retrieve the decryption key? |

---

### Entry #2 — Analyzing a Packet Capture File
**Date:** November 18, 2026

| Field | Details |
| :--- | :--- |
| **Description** | Analyzing a packet capture (`.pcap`) file |
| **Tool(s) Used** | **Wireshark** — A network protocol analyzer with a graphical user interface (GUI). Wireshark allows security analysts to capture and inspect packet-level network traffic, helping detect and investigate suspicious or malicious network activity. |
| **The 5 W's** | • **Who:** N/A<br>• **What:** N/A<br>• **Where:** N/A<br>• **When:** N/A<br>• **Why:** N/A |
| **Additional Notes** | First hands-on experience using Wireshark to analyze a packet capture file. Although the interface initially felt dense, filtering protocols and inspecting packet headers demonstrated why it is such an effective tool for investigating network traffic. |

---

### Entry #3 — Capturing My First Packet
**Date:** November 19, 2026

| Field | Details |
| :--- | :--- |
| **Description** | Capturing and filtering live network traffic from the command line |
| **Tool(s) Used** | **`tcpdump`** — A command-line network protocol analyzer. Similar to Wireshark, `tcpdump` enables security analysts to capture, filter, and inspect network packets directly within a terminal environment. |
| **The 5 W's** | • **Who:** N/A<br>• **What:** N/A<br>• **Where:** N/A<br>• **When:** N/A<br>• **Why:** N/A |
| **Additional Notes** | Practicing `tcpdump` syntax in the command-line interface presented an initial learning curve with interface flags and filters, but carefully reviewing command options and re-running captures reinforced how CLI packet capture works in headless Linux environments. |

---

### Entry #4 — Investigating a Suspicious File Hash
**Date:** November 21, 2026

| Field | Details |
| :--- | :--- |
| **Description** | **Investigate a suspicious file hash**<br><br>This investigation took place during the **Detection and Analysis** phase from the perspective of a SOC analyst verifying whether an Intrusion Detection System (IDS) alert represented a true positive threat. |
| **Tool(s) Used** | **VirusTotal** — A threat intelligence platform that analyzes files, hashes, and URLs against multiple antivirus engines and community indicators to identify viruses, worms, trojans, and other malware. Used to verify a flagged SHA-256 file hash as malicious. |
| **The 5 W's** | • **Who:** An unknown malicious actor<br>• **What:** An email sent to an employee contained a malicious file attachment with the SHA-256 hash `54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b`<br>• **Where:** An employee's workstation at a financial services company<br>• **When:** At 1:20 p.m., when the IDS triggered an alert to the organization's SOC<br>• **Why:** An employee downloaded and executed a malicious email attachment, triggering automated threat detection. |
| **Additional Notes** | • How can this incident be prevented in the future?<br>• Should the organization strengthen security awareness training so employees verify unexpected attachments before opening them? |

---

### Entry #5 — Exploring Signatures and Logs with Suricata
**Date:** November 25, 2026

| Field | Details |
| :--- | :--- |
| **Description** | Explore signatures and logs with Suricata |
| **Tool(s) Used** | **Suricata** — An open-source Intrusion Detection System (IDS) and Intrusion Prevention System (IPS) that inspects network traffic against custom or predefined rule sets and writes structured alert records to `fast.log` and `eve.json`. |
| **The 5 W's** | • **Who:** N/A<br>• **What:** N/A<br>• **Where:** N/A<br>• **When:** N/A<br>• **Why:** N/A |
| **Additional Notes** | Examining how Suricata rule headers (action, protocol, source/destination IPs and ports, direction) and rule options (`msg`, `sid`, `rev`) map directly to entries in `fast.log` and `eve.json` clarified how raw packet patterns become actionable SOC alerts. |

---

### Entry #6 — Performing a Query with Splunk
**Date:** November 26, 2026

| Field | Details |
| :--- | :--- |
| **Description** | Perform a query with Splunk |
| **Tool(s) Used** | **Splunk** — A Security Information and Event Management (SIEM) platform that collects, indexes, and correlates log data from multiple sources, enabling analysts to investigate events using Search Processing Language (SPL) without altering original source logs. |
| **The 5 W's** | • **Who:** N/A<br>• **What:** N/A<br>• **Where:** N/A<br>• **When:** N/A<br>• **Why:** N/A |
| **Additional Notes** | Using the pipe operator (`|`) in Splunk SPL to pass filtered log searches into statistical commands like `stats` and `chart` demonstrated how quickly an analyst can aggregate event counts and spot anomalies across hosts and source IP addresses. |

---

### Entry #7 — Performing a Query with Google SecOps (Chronicle)
**Date:** November 26, 2026

| Field | Details |
| :--- | :--- |
| **Description** | Perform a query with Google SecOps (Chronicle) |
| **Tool(s) Used** | **Google SecOps (formerly Chronicle)** — A cloud-native SIEM platform that ingests, normalizes, and indexes enterprise telemetry into a Unified Data Model (UDM) for rapid cross-platform threat hunting and investigation. |
| **The 5 W's** | • **Who:** N/A<br>• **What:** N/A<br>• **Where:** N/A<br>• **When:** N/A<br>• **Why:** N/A |
| **Additional Notes** | Comparing UDM Search against Raw Log Search highlighted the operational value of log normalization: querying standardized UDM entities and event metadata returned faster results without requiring vendor-specific field syntax. |

---

## Course Reflections

**Were there any specific activities that were challenging for you? Why or why not?**  
I found the `tcpdump` packet capture activity the most challenging initially because learning command-line flags and filter syntax required precision. When my initial commands did not return the expected output, I stepped back, reviewed the documentation carefully, and re-ran the capture steps systematically until I got clean results.

**Has your understanding of incident detection and response changed after taking this course?**  
Yes. Before this course, I had a high-level view of detection and response, but working through structured playbooks, packet captures, IDS signatures, and SIEM queries showed how people, processes, and tooling fit together across every phase of the NIST incident response lifecycle.

**Was there a specific tool or concept that you enjoyed the most? Why?**  
I particularly enjoyed network traffic analysis using Wireshark, `tcpdump`, and Suricata. Seeing how raw packets on the wire map to protocol headers and intrusion detection alerts made threat detection concrete and practical.