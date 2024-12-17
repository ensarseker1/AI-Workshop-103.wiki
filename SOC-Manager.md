# Scenario: SOC Manager Actions – Two Critical Reports on Your Desk

As the SOC Manager, you walk into the office and find two critical reports on your desk:

Honeypot Analysis Report (focusing on malicious scans and automated attack patterns)​: [honeypot_analysis_with_visuals-merged.pdf](https://github.com/user-attachments/files/18159660/honeypot_analysis_with_visuals-merged.pdf)
 

Ransomware Incident Report (active ransomware on Finance-SRV01, isolated but triggered via phishing): [soc_ransomware_incident_report.pdf](https://github.com/user-attachments/files/18159678/soc_ransomware_incident_report.pdf)

**_What actions do you need to take as a SOC Manager?_**

**LLMs Response**

# Step-by-Step Actions You Need to Take

## 1. Review and Prioritize the Incidents

### Ransomware Incident
- **Priority**: High  
- Immediate action is critical since it has already impacted a production server and represents a tangible threat.

### Honeypot Findings
- **Priority**: Medium-High  
- These findings highlight **continuous scanning trends** and potential **future threats** that could lead to similar ransomware incidents if left unaddressed.

---

## 2. Immediate Actions for the Ransomware Incident

**Objective**: Contain, Eradicate, and Recover.

### Verify Isolation
- Confirm `Finance-SRV01` remains isolated.

### Ensure Threat Eradication
- Validate that all malicious processes (`encryptor.exe`) are fully removed.  
- Re-run **endpoint scans** using EDR tools to confirm no additional indicators of compromise (IOCs).

### Forensic Analysis
- Assign an analyst to extract IOCs (e.g., file hashes, IP `192.168.1.55`) for use in threat hunting.  
- Cross-reference the IP with recent honeypot findings for correlations.

### User Investigation
- Temporarily disable `john.doe`'s account.  
- Analyze email logs for malicious attachments and other recipients.

### Communicate with Leadership
- Send an immediate update to leadership about containment status, impact, and next steps.  
- Use findings to emphasize the need for better phishing prevention measures.

---

## 3. Actions for the Honeypot Analysis Report

**Objective**: Proactively Mitigate Future Threats.

### Block High-Risk Traffic
- Implement **geo-IP blocking** for top attacking regions (e.g., China, Iran).  
- Verify firewall rules are updated to block **Ports 1433 (SQL), 445 (SMB), and 3389 (RDP)** if not in use.

### Rate Limiting
- Deploy **rate-limiting policies** to prevent automated brute-force attempts on critical ports.

### IOC Cross-Check
- Compare the **top 10 malicious IPs** identified in the honeypot report with the ransomware incident logs.  
- If matches are found, add them to the **blocklist** and update **threat intelligence platforms**.

### Update Threat Hunting Tasks
- Assign the threat hunting team to analyze logs for similar scanning patterns in the production environment.  
- Focus on **early detection** of brute-force or lateral movement attempts.

---

## 4. Post-Incident Management

### Incident Report Presentation
- Summarize both incidents and provide a **consolidated action plan** for leadership.  
- Highlight findings from the ransomware incident and link them to insights from the honeypot report to strengthen the argument for enhanced security controls.

### Initiate Awareness Training
- Roll out **phishing awareness training** immediately for all employees, focusing on recognizing malicious emails.

### Long-Term Recommendations
- Deploy **advanced phishing filters**.  
- Enhance **log monitoring** to detect anomalies earlier.  
- Schedule regular **vulnerability scans** for exposed ports and services.

---

## 5. Cross-Reporting Observations to Improve Security

- Create a **correlation analysis** to connect findings from both reports:  
   - **Example**: If attacking IP `175.146.199.252` (from the honeypot) shows up in Splunk logs during the ransomware incident, escalate to **block the IP immediately**.
- Update **threat intelligence feeds** and alert thresholds based on the observed behaviors (e.g., high traffic to critical ports).
