# **Scenario: Analyzing Honeypot Logs for Suspicious Activity**

**Objective:**
A Threat Hunter must identify malicious IP addresses, attack patterns, and trends from honeypot logs to understand adversarial behavior.

**Prompt:**

You are a Threat Hunting AI Assistant with expertise in analyzing honeypot logs for cybersecurity insights. I have uploaded honeypot logs in CSV format that include data like IP addresses, timestamps, geo-locations, event types (e.g., failed logins, protocol types), and attack-related information.

Objective:
* Analyze the provided honeypot logs and generate a detailed report. Include the following sections:

Summary:
* A high-level overview of the findings.
* Total number of events, unique IP addresses, and common attack types.

Key Findings:
* Top 10 malicious IP addresses, sorted by the frequency of events.
* Geo-locations of the most active attackers.
* Breakdown of attack types (e.g., SSH brute force, HTTP requests, etc.).
* Identification of repeated patterns (e.g., same IP hitting multiple ports).

Time-Based Analysis:
* Peak attack times (e.g., by hour of the day or day of the week).
* Any observed trends in the attack frequency over time.

Tactics, Techniques, and Procedures (TTPs):
* Hypothesize attacker motives or methods based on observed behavior.
* Map findings to the MITRE ATT&CK framework, where applicable.

Recommendations:
* Steps to mitigate similar attacks in the future (e.g., geo-IP blocking, rate limiting, improved monitoring).

Visuals:
If possible, summarize findings with relevant data visualizations such as:
* Top attacking IPs.
* Geo-location map of attackers.
* Event distribution by protocol type.


**Honeypot Logs:** 
[AWS_Honeypot_marx-geo.csv.zip](https://github.com/user-attachments/files/18159053/AWS_Honeypot_marx-geo.csv.zip)

Results from Local LLM:

<img width="685" alt="image" src="https://github.com/user-attachments/assets/3ffad897-1ee7-442b-98bd-9ff02c0e1e23" />

**Understanding the Data**

The dataset has the following key columns:

`datetime`: Timestamp of the event.
`srcstr`: Source IP address in a string format.
`cc`: Country code.
`country`: Country of origin.
`proto`: Protocol used (TCP/UDP).
`spt`: Source port.
`dpt`: Destination port.
`latitude and longitude`: Geographical coordinates of attackers.
`type`: Type of event (currently has many missing values).

<img width="688" alt="image" src="https://github.com/user-attachments/assets/e9a00e45-cc10-456f-a0e3-471a724c4bcd" />



![output](https://github.com/user-attachments/assets/0e69fe93-1871-4006-8fd5-c27ec884c924)


# Summary of Honeypot Analysis

## High-Level Findings
- **Total Events**: 451,581  
- **Unique IP Addresses**: 69,602  
- **Top Protocols**: TCP, UDP, and ICMP.  

### Top 5 Geo-Locations:
1. China (42%)  
2. United States (20%)  
3. Japan, Iran, and Taiwan.  

---

## Key Observations

### Top 10 Malicious IPs:
- The most active IP, `175.146.199.252`, generated **18,472 events**.  
- Most IPs are concentrated in **China**, the **U.S.**, and **Iran**.  

### Top Ports Targeted:
- **Port 1433** (MS SQL Server): 109,425 events.  
- **Port 445** (SMB): High frequency indicates **SMB scanning/brute-force** attempts.  
- **Port 3389** (RDP): Often exploited for unauthorized access.  

### Attack Times:
- **Peak Activity** occurs during early morning hours (UTC).  
- Trends suggest continuous **automated scanning**.  

---

## TTPs Analysis

### Attack Motives:
Likely **automated tools** scanning for exposed services such as SQL, RDP, and SMB.

### MITRE ATT&CK Mapping:
- **Initial Access**: T1078 (Valid Accounts), T1133 (Exploiting Public-Facing Applications)  
- **Discovery**: T1046 (Network Service Scanning)  
- **Lateral Movement**: T1021 (Remote Services)  

---

## Recommendations

1. **Geo-IP Blocking**:  
   Restrict traffic from high-frequency attacker regions (e.g., China and Iran).  

2. **Port Restrictions**:  
   - Block unused ports like **1433 (SQL)**, **3389 (RDP)**, and **445 (SMB)**.  

3. **Rate Limiting**:  
   Deploy rate-limiting policies to slow down brute-force attacks.  

4. **Monitoring and Alerts**:  
   Implement alerts for repeated hits on critical ports.  




