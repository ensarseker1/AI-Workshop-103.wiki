
<img width="232" alt="image" src="https://github.com/user-attachments/assets/a7445d44-ed36-4115-8ffb-a663df2a4abd" />

Cyber Sleuth & Intrusion Detective, Event Whisperer & Threat Tamer, Guardian of the Firewall & Slayer of Phish, Security Sentinel with a Side of Sarcasm, SOC Ninja: Defending Networks One Log at a Time, Digital Crime Fighter & Log Investigator Extraordinaire, Threat Hunter & Event Analyzer - I See What You Did There, Log Overlord & Malware Slayer, SIEM-ple Analyst by Day, Cyber Vigilante by Night, The Cybersecurity Sherlock - Solving Digital Mysteries, Phish Finder & Log Whisperer, Hacker’s Worst Nightmare & Log Jockey, Cyber Defender: Protector of All Things Digital, SOC Analyst: Catching Threats, Not Feelings, Security Sleuth: Making Sense of Chaos



## Scenario: "AI-Enhanced SOC Investigation"

**Context:**
Imagine you're a SOC Analyst working at a large corporation's security operations center. Your day begins as usual, but today, you’re handed a challenging task: a set of suspicious PCAP (Packet Capture) files potentially containing malicious traffic. These files have been flagged for analysis due to unusual network behavior detected overnight. Your manager asks you to quickly determine if there’s a threat and identify the nature of the attack. This is where AI comes in to streamline your workload and enhance your analytical capabilities.

**Step 1: Receiving the PCAP Files**

You receive 4 PCAP files from your team, each roughly 500MB in size. They are labeled with timestamps from last night's network traffic.

The files are already indexed but need deep inspection to determine if they contain signs of a new or ongoing attack (e.g., DDoS, data exfiltration, or APT activity).

Files: [soc-analyst.zip.zip](https://github.com/user-attachments/files/18158171/soc-analyst.zip.zip)

## Sample Prompt: 

I am a SOC Analyst, and I've been tasked with analyzing a PCAP file that potentially contains suspicious network traffic. I need your help to perform a detailed analysis of the attached PCAP file and generate a comprehensive summary report for the SOC Manager. Please follow these steps and include the requested details:

1. Analyze the Attached PCAP File:

Extract the relevant metadata from the PCAP file (e.g., source IP, destination IP, ports, protocols).
Identify any unusual or suspicious traffic patterns that could indicate malicious behavior.
Look for known attack signatures, such as DDoS patterns, data exfiltration attempts, command-and-control communications, etc.
Provide a timeline of events, if possible, based on the traffic patterns in the PCAP.

2. Threat Identification:

Identify any potential threats, categorizing them as high, medium, or low severity.
Include details on the specific type of threat (e.g., botnet activity, malware communication, reconnaissance attempts).
If any threats are identified, provide possible attack vectors and any relevant context (e.g., specific protocol anomalies, abnormal data flows).

3. Recommendations for Mitigation:

Based on your analysis, recommend steps that the SOC team should take to mitigate the identified threats.
Suggest any additional tools or techniques that could be employed to investigate further or prevent similar attacks.

4. Summary Report for SOC Manager:

Prepare a concise summary report highlighting the key findings from the analysis.
Include the following sections:
Introduction: Brief overview of the PCAP analysis.
Key Findings: Key findings from the traffic analysis (e.g., suspicious IP addresses, unusual traffic patterns).
Identified Threats: Summary of any identified threats, categorized by severity.
Recommendations: Recommended actions for the SOC team to take next.
The report should be formatted clearly and should be easy for a non-technical manager to understand while also providing the technical details needed for further investigation.


[nmap file.pdf](https://github.com/user-attachments/files/18158944/nmap.file.pdf)

**Result from LM Studio with Llama-3.2**
Based on the provided PCAP files, here's my analysis of your request:

**Citation 1:**
The traffic pattern in Citation 1 indicates that an FTP (File Transfer Protocol) connection is established from IP address 10.0.2.15 to 10.0.2.2 at Port 445 and 36844, with Request messages containing the username "IEUser@". This suggests a potential insider threat or data exfiltration attempt.

**Citation 2:**
The traffic pattern in Citation 2 shows that an FTP connection is established from IP address 10.0.2.2 to 10.0.2.15 at Port 5900 and 34070, with Request messages containing the username "IEUser@". Similar to Citation 1, this suggests another potential insider threat or data exfiltration attempt.

**Citation 3:**
The traffic pattern in Citation 3 indicates that an HTTPS (Hypertext Transfer Protocol Secure) connection is established from IP address 10.0.2.2 to 10.0.2.15 at Port 80, with Request messages containing the username "IEUser@". This suggests a potential insider threat or phishing attempt.

Based on these findings, I recommend that we focus our analysis on identifying and mitigating threats related to Insider Threats and Phishing Attempts.

**Summary Report for SOC Manager:**

**Introduction:**
This PCAP file contains suspicious network traffic indicative of insider threats and phishing attempts. The investigation has identified potential threats based on the metadata, traffic patterns, and known attack signatures.

**Key Findings:**

Potential Insider Threats:
IP address 10.0.2.15 is being used to establish FTP connections from an unknown location.
IP address 10.0.2.2 is being used to establish HTTPS connections with a username "IEUser@".

Phishing Attempts:
Multiple HTTPS connections are attempting to establish phishing campaigns.

Identified Threats:

High Severity: Insider Threat
Medium Severity: Phishing Attempt

**Recommendations:**

* Log Collection and Analysis: Gather all relevant logs from the network infrastructure, including FTP and HTTPS connections.
* User Accounting: Review user activity to identify potential insiders with access to sensitive data or systems.
* Network Segmentation: Implement network segmentation to restrict access to sensitive areas of the network.
* Phishing Mitigation: Implement anti-phishing measures, such as email filters and password resets for suspicious usernames.
* Incident Response Plan: Develop an incident response plan to address any potential security incidents.

Please note that this is a high-level analysis, and further investigation may be necessary to confirm the presence of actual threats or identify additional tactics, techniques, and procedures (TTPs) used by the attacker(s).

### **Napkin AI: https://app.napkin.ai/**