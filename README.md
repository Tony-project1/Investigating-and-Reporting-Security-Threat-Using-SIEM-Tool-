# Investigating-and-Reporting-Security-Threat-Using-SIEM-Tool-
Using snort as an IDPS and Wazuh as a siem tool to detect and mitigate an unauthorized access   
\# SOC Incident Investigation: Brute Force Attack and Unauthorised Access

This project documents an end-to-end Security Operations Center (SOC) incident investigation involving a brute-force attack and suspected lateral movement from an untrusted network segment into an internal LAN. The investigation uses **Wazuh SIEM, Snort IDPS, pfSense Firewall, and Wireshark** to detect malicious activity, analyse security events, investigate indicators of compromise, and implement network containment measures.

## **Table of Contents**

- Project Overview
- Network Topology
- Tools and Technologies
- Configuration Steps
- Results and Findings
- Author

## **Project Overview**

The project simulates a real-world cybersecurity incident at **NorthBridge Fintech**, following the transition from an unsegmented network architecture to a segmented environment with public-facing servers isolated within a Demilitarized Zone (DMZ).

The primary objective was to investigate suspicious activities originating from an untrusted network segment and determine whether an attacker was attempting to gain unauthorised access to internal infrastructure.

The investigation focused on:

- Detecting brute-force attacks and repeated authentication failures.
- Identifying suspicious network reconnaissance and HTTP probing activities.
- Analysing raw network traffic using Wireshark.
- Investigating firewall logs and Intrusion Detection and Prevention System (IDPS) alerts.
- Correlating security events through Wazuh SIEM.
- Identifying Indicators of Compromise (IOCs).
- Reconstructing the incident timeline.
- Implementing firewall rules to contain the threat and restrict unauthorised network access.
- Recommending remediation and security-hardening measures.

**Incident Classification:** Brute-force attack and unauthorised access.

**Overall Severity:** Critical.

**Incident Status:** Resolved / Closed.

## **Network Topology**

The investigation was conducted in a virtualised network environment consisting of Kali Linux, Ubuntu, and pfSense, with Wazuh and Snort providing security monitoring and detection capabilities.

### **Network Devices and IP Addresses**

| Device       | IP Address           | Role                                         |
| ------------ | -------------------- | -------------------------------------------- |
| Kali Linux   | `192.168.1.101`      | Security testing and attack simulation       |
| Ubuntu 22.04 | `192.168.2.100`      | Target host and security monitoring endpoint |
| pfSense      | Network gateway      | Firewall and network traffic control         |
| Wazuh        | Management interface | SIEM and security event monitoring           |
| Snort        | pfSense integration  | Network intrusion detection                  |

### **Network Architecture**

- **Kali Linux:** Used to perform network reconnaissance, connectivity testing, and simulated intrusion activities.
- **Ubuntu 22.04:** Served as the target system for monitoring authentication attempts and investigating suspicious activities.
- **pfSense Firewall:** Controlled network traffic and enforced access restrictions between network segments.
- **DMZ:** Represented the untrusted network segment from which suspicious activities originated.
- **Internal LAN:** Represented the protected internal network containing critical infrastructure.
- **Wazuh SIEM:** Collected and analysed security events, including authentication failures and brute-force alerts.
- **Snort IDPS:** Monitored network traffic and generated alerts associated with suspicious reconnaissance and intrusion attempts.

The investigation examined communication between untrusted network segments and internal infrastructure to identify potential lateral movement.

## **Tools and Technologies**

The following tools and technologies were used during the investigation:

- **Kali Linux:** Security testing, network reconnaissance, and simulated attack activities.
- **Ubuntu 22.04:** Target operating system and Wazuh deployment environment.
- **pfSense Firewall:** Network segmentation, traffic filtering, and incident containment.
- **Snort IDPS:** Network intrusion detection and monitoring.
- **Wazuh SIEM:** Security event collection, correlation, alerting, and incident investigation.
- **Wireshark:** Network packet capture and traffic analysis.
- **Nmap:** Network reconnaissance and host discovery.
- **VMware:** Virtualisation platform for deploying the laboratory environment.
- **HTTP:** Protocol investigated during suspicious web-server probing.
- **SSH:** Protocol associated with authentication attempts and brute-force detection.

## **Configuration Steps**

1\. **Establish the Virtual Network Environment**

- Deploy Kali Linux and Ubuntu 22.04 virtual machines using VMware.
- Configure pfSense as the network firewall.
- Establish communication between the virtual machines.
- Identify the IP addresses of the participating systems.

2\. **Configure Network Connectivity**

- Test connectivity between Kali Linux and Ubuntu using the `ping` command.
- Verify network communication and identify the participating hosts.
- Establish the network environment for security monitoring and testing.

3\. **Install and Configure Snort IDPS**

- Configure Snort within pfSense.
- Enable the relevant intrusion detection rules and Emerging Threat (ET) signatures.
- Monitor network traffic for reconnaissance and suspicious HTTP activities.
- Review generated alerts through the Snort interface.

4\. **Install and Configure Wazuh SIEM**

- Deploy the Wazuh manager and agent components.
- Configure the Ubuntu endpoint to communicate with Wazuh.
- Verify agent connectivity through the Wazuh dashboard.
- Monitor authentication logs and security events.

5\. **Perform Network Traffic Analysis**

- Capture network traffic using Wireshark.
- Apply the display filter `ip.src == 192.168.1.102 && http` to investigate HTTP traffic originating from the specified source address.
- Examine HTTP requests and responses for suspicious probing activities.
- Investigate repeated HTTP requests and unsuccessful resource-access attempts.

6\. **Investigate Intrusion Detection Alerts**

- Review Snort alerts generated during network reconnaissance.
- Identify the triggered Emerging Threat signatures.
- Investigate the `ET SCAN` alerts associated with Nmap reconnaissance.
- Correlate network detection events with SIEM alerts.

7\. **Investigate Brute-Force Activity**

- Examine Wazuh authentication logs for repeated SSH and FTP authentication failures.
- Identify the brute-force detection event associated with Wazuh Rule ID `5763`.
- Investigate the subsequent successful authentication event.
- Review related Wazuh Rule IDs, including `40112`.
- Correlate timestamps to reconstruct the incident timeline.

8\. **Analyse Firewall Logs**

- Inspect pfSense firewall logs for suspicious connection attempts.
- Identify traffic associated with the suspected intrusion.
- Investigate traffic crossing the untrusted network and internal LAN boundaries.
- Correlate firewall events with Snort and Wazuh alerts.

9\. **Implement Incident Containment**

- Apply emergency firewall drop rules in pfSense.
- Block unauthorised communication from the offending network segment.
- Restrict access from the untrusted segment to the internal LAN.
- Conduct subsequent connectivity tests to verify that the blocking rules were effective.

10\. **Verify Containment and Document Findings**

- Repeat network connectivity tests following firewall rule implementation.
- Verify that previously accessible internal resources could no longer be reached from the blocked host.
- Document the investigation timeline, detection events, affected assets, and containment measures.
- Compile supporting screenshots from the security monitoring and network analysis tools.

## **Results and Findings**

The investigation successfully identified suspicious reconnaissance activities, repeated authentication failures, and a successful authentication event associated with the suspected brute-force incident.

### **1. Network Reconnaissance Detected**

Snort generated `ET SCAN` alerts associated with Nmap reconnaissance originating from Kali Linux.

The alerts indicated suspicious scanning activity directed towards the target environment.

### **2. Suspicious HTTP Activities Identified**

Wireshark packet analysis revealed repeated HTTP requests directed at the target web server.

The investigation identified multiple unsuccessful HTTP responses, including `404 Not Found`, indicating requests for unavailable resources.

### **3. Brute-Force Activity Detected**

Wazuh identified multiple authentication failures and generated brute-force-related alerts.

Important detection events included:

- **Rule ID&#x20;**`5763`**:** SSH brute-force activity.
- **Rule ID&#x20;**`5760`**:** SSH authentication failures.
- **Rule ID&#x20;**`40112`**:** Multiple authentication failures followed by a successful authentication.
- **Rule ID&#x20;**`5501`**:** PAM login session opened.
- **Rule ID&#x20;**`5502`**:** PAM login session closed.

The investigation also identified a successful authentication event following the repeated failures, increasing the severity of the incident.

### **4. Incident Timeline Reconstructed**

The following timeline was established from the investigation records:

| Timestamp (UTC) | Event                                                                                   |
| --------------- | --------------------------------------------------------------------------------------- |
| 10:20:57        | Initial reconnaissance detected by Snort through Nmap-related scanning activity.        |
| 11:33:17        | Intrusion attempt detected through Snort Rule ID `1:2024364` and Wazuh Rule ID `40112`. |
| 11:33:19        | Authentication failure spike detected through Wazuh SSH/FTP brute-force monitoring.     |
| 12:00:35        | Incident contained through emergency pfSense firewall drop rules.                       |

### **5. Firewall Containment Successfully Implemented**

Emergency firewall restrictions were applied to block unauthorised communication from the untrusted network segment to the internal LAN.

Subsequent connectivity testing demonstrated that Kali Linux could no longer reach the previously accessible target network resource.

This confirmed that the implemented firewall restrictions were effective in preventing the tested communication.

### **6. Indicators of Compromise (IOCs)**

The following indicators were identified during the investigation:

- **Source IP:** `192.168.1.101` (Kali Linux).
- **Target IP:** `192.168.2.100` (Ubuntu 22.04).
- **Detection technology:** Wazuh SIEM and Snort IDPS.
- **Snort Rule ID:** `1:2024364`.
- **Wazuh Rule IDs:** `5763`, `5760`, and `40112`.
- **Observed activities:** Network reconnaissance, repeated HTTP requests, authentication failures, and subsequent successful authentication.
- **Relevant protocols:** HTTP, SSH, and FTP.

### **7. Impact Assessment**

The investigation identified suspicious authentication activity and a successful login event.

According to the incident report, company data was not exposed to unauthorised parties while the threat was being isolated and neutralised.

**Final Incident Status:** Resolved and Closed.

### **8. Remediation and Security Recommendations**

**Immediate Remediation Measures**

- Block suspicious source IP addresses through pfSense firewall rules.
- Restrict unnecessary communication between the DMZ and internal LAN.
- Review authentication logs for additional suspicious login activities.
- Investigate the successful authentication event and verify whether the account was compromised.
- Reset potentially compromised credentials and revoke unauthorised sessions where necessary.
- Preserve relevant packet captures, firewall logs, and SIEM alerts for forensic investigation.

**Long-Term Security Recommendations**

- Implement strict network segmentation between the DMZ and internal LAN.
- Apply a default-deny firewall policy for unnecessary inter-network communication.
- Implement Multi-Factor Authentication (MFA) for administrative and remote-access accounts.
- Configure account lockout policies and authentication rate limiting.
- Regularly update and patch operating systems, applications, and network devices.
- Maintain continuous monitoring through Wazuh SIEM and Snort IDPS.
- Review and update intrusion detection signatures regularly.
- Establish centralised security logging and alert correlation.
- Conduct regular vulnerability assessments and penetration testing.
- Develop and maintain an incident response and disaster recovery plan.

## **Author**

**Anthony Aleke**

- **Location:** Port Harcourt, Rivers State, Nigeria.
- **Professional Focus:** Cybersecurity Analysis, Security Operations Center (SOC) Analysis, Incident Response, Network Security, and Threat Detection.
- **Technical Interests:** SIEM, IDPS, Network Traffic Analysis, Threat Hunting, and Information Security.

**GitHub:** [Http://github/tony-project1]

**LinkedIn:** [Http://https://www.linkedin.com/in/anthony-aleke-758027188/]

**Email:** [louisanthony128@gmail.com]
