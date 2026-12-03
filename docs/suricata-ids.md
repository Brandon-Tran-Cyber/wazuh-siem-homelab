# Suricata IDS

Author: Brandon Tran

Part of a collaborative Mini SOC coursework project with Michal, April 2026.

## Environment
Suricata 7.0.3 on Ubuntu (UBUNTU-ENDPOINT), Kali test host (TEST-HOST), Wazuh manager (MANAGER). VMware host-only VMnet1 and NAT VMnet8.

## Original custom rules
The following rules are transcribed from the SOC Word report, page 4.

```suricata
alert tcp any any -> any any (msg:"TCP SYN Scan Detected"; flags:S; flow:stateless; threshold:type both, track by_src, count 10, seconds 5; sid:1000001; rev:1;)
alert tcp any any -> any 22 (msg:"SSH Login Attempt Detected"; flow:to_server,established; sid:1000002; rev:1;)
alert tcp any any -> any 21 (msg:"FTP Login Attempt Detected"; flow:to_server,established; sid:1000003; rev:1;)
```

DNS SID 1000004 is listed in the report, but its full rule text is unavailable.

## Validation
| Test | Evidence | Result |
|---|---|---|
| Installation | Version output, report p.4 | Confirmed |
| SYN scan | Nmap output, report p.5; Wazuh build report records SYN alerts | Confirmed |
| SSH traffic | fast.log screenshot, report p.5 | Confirmed |
| FTP traffic | Final presentation slide 10 reports eventual alert | Reported successful |
| DNS traffic | fast.log and nslookup screenshots, report p.6 | Confirmed |

## Analysis and limitations
The SSH and FTP rules match established TCP traffic to service ports, not authentication outcomes. The SYN threshold is a heuristic, not proof of malicious intent. DNS alert semantics cannot be fully assessed without the rule body. The presentation records initial FTP detection difficulties and eventual FTP and DNS alerts. The Wazuh build report documents JSON ingestion from eve.json; forwarding of every individual custom alert is not independently established.

## Sources
- SOC Word document, pp. 4–6 (coursework, April 2026).
- SOC Final Project presentation, slides 5 and 10 (collaborative coursework).
- Wazuh lab build report, April 2026.

Original screenshots remain unpublished. All testing was performed in the authorized lab.

Original lab addresses are replaced with role labels for public documentation. Prior Git commits may retain earlier values.

## Recommended rule validation
Validate configuration syntax before restart, generate authorized test traffic, compare fast.log with eve.json, and correlate matching SID and timestamp in Wazuh. These are proposed repeatability checks, not additional observed results.
