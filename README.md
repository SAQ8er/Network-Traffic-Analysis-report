# **Network Traffic Analysis Report**

## **1. Introduction**

Network Traffic Analysis (NTA) is a critical component of cybersecurity that involves monitoring, capturing, and analyzing network data to detect suspicious activities and potential threats. This report focuses on analyzing packet capture (PCAP) files using specialized tools to identify malicious behavior within a network.

---

## **2. Objectives**

The main objectives of this analysis are:

* To examine network traffic for malicious signatures
* To detect unauthorized access attempts
* To identify transmission of sensitive data in clear text
* To understand TCP/IP communication patterns

---

## **3. Tools Used**

* **Wireshark**: A widely used network protocol analyzer for capturing and inspecting packets in real time
* PCAP Files: Recorded network traffic data used for offline analysis

---

## **4. Methodology**

### **4.1 Packet Capture Analysis**

PCAP files were loaded into Wireshark to inspect network traffic at a granular level. Filters were applied to isolate specific protocols such as HTTP, TCP, and DNS.

### **4.2 Protocol Inspection (TCP/IP)**

The TCP/IP model was used to analyze communication behavior:

* **IP Layer**: Source and destination addresses examined
* **TCP Layer**: Ports, flags, and session establishment reviewed
* **Application Layer**: Protocols such as HTTP and FTP analyzed

### **4.3 Detection Techniques**

* **Signature-Based Detection**: Identifying known malicious patterns
* **Behavioral Analysis**: Detecting unusual traffic patterns
* **Credential Inspection**: Searching for unencrypted usernames and passwords

---

## **5. Findings**

### **5.1 Malicious Signatures**

Suspicious packets matching known attack patterns were detected, indicating potential threats such as scanning or exploitation attempts.

### **5.2 Unauthorized Access Attempts**

Multiple connection attempts to restricted ports were observed, suggesting brute-force or probing activities.

### **5.3 Clear-Text Credentials**

Sensitive information, including login credentials, was found transmitted without encryption in certain protocols (e.g., HTTP, FTP), posing a security risk.

---

## **6. Analysis**

The presence of clear-text data highlights the lack of encryption mechanisms, making the network vulnerable to interception attacks such as sniffing. Unauthorized access attempts indicate weak access controls or exposed services. Malicious signatures confirm the need for improved intrusion detection systems.

---

## **7. Recommendations**

* Implement encryption protocols such as HTTPS and SSH
* Use strong authentication mechanisms
* Deploy Intrusion Detection/Prevention Systems (IDS/IPS)
* Regularly monitor and analyze network traffic
* Restrict access to sensitive ports and services

---

## **8. Conclusion**

Network traffic analysis using PCAP files and Wireshark is an effective method for identifying security vulnerabilities and potential threats. The findings emphasize the importance of encryption, proper access control, and continuous monitoring to ensure network security.
