# Pacifique Ntwali

**IT Support Associate II at Amazon · B.S. in Computer Engineering, UTSA · [LinkedIn](https://www.linkedin.com/in/pacifiquentwali1/)**

I troubleshoot endpoint and network issues at Amazon. I’m pursuing a SOC analyst role, and I use security labs to practice investigating alerts, tracing activity across systems and documenting what the evidence supports.

## Featured investigations

### [MySQL extortion and Defender tampering in an Azure honeypot](https://github.com/PacifiqueNtwali/Windows-MySQL-Incident-Response)

**Could I verify the attacker’s claim that they copied the database?** MySQL logged 31 full-table read requests and four commands to drop databases. Azure recorded 4.6 MB of return traffic to the same client IP. The ransom note confirmed extortion, but the flow logs couldn’t show which records, if any, reached the client.

I also used KQL to trace changes to Microsoft Defender settings after a remote Windows login. I verified device isolation, locked the remote MySQL root account and checked row counts after reloading the lab data.

[Incident report](https://github.com/PacifiqueNtwali/Windows-MySQL-Incident-Response/blob/main/Reports/Incident-Report.md) · [22 KQL queries](https://github.com/PacifiqueNtwali/Windows-MySQL-Incident-Response/blob/main/KQL-Queries/README.md) · [Host forensics](https://github.com/PacifiqueNtwali/Windows-MySQL-Incident-Response/blob/main/Reports/Forensic-Analysis.md) · [Screenshots](https://github.com/PacifiqueNtwali/Windows-MySQL-Incident-Response/blob/main/Screenshots/README.md)

### [Tracing credential theft with Wireshark](https://github.com/PacifiqueNtwali/Wireshark-Credential-Theft-Investigation)

**Did credentials leave the workstation?** In a Unit 42 training capture, the largest transfer was a download. I found eight login records in a much smaller outbound email.

I reconstructed the SMTP conversation and verified that the mail server returned `250 OK` after receiving the message, about 31 seconds after the first suspicious DNS lookup. That confirmed delivery to the server. Whether anyone opened the email remains unknown.

[View the timeline and redacted packet evidence →](https://github.com/PacifiqueNtwali/Wireshark-Credential-Theft-Investigation#readme)

## Security and cloud projects

| Project | What I investigated or built |
|---|---|
| [Active Directory attack detection](https://github.com/PacifiqueNtwali/Active-Directory-Project) | Used Splunk and Sysmon to check which Windows events captured simulated attacks in a test domain. |
| [AWS honeypot](https://github.com/PacifiqueNtwali/Cloud-Based-SOC-Honeypot-on-AWS) | Tracked failed remote logins on a Windows host using CloudWatch, Lambda and OpenSearch dashboards. |
| [Azure network hardening](https://github.com/PacifiqueNtwali/Windows-Firewall-Azure-NSG-Hardening-Lab) | Restricted inbound access to a Windows VM with Azure network security groups and Windows Defender Firewall. |
| [Printer anomaly detection](https://github.com/PacifiqueNtwali/AWS-IoT-Printer-Anomaly-Detection-System) | Built a serverless monitor that checks printer telemetry, tracks device health in DynamoDB and sends SNS alerts. |

## Certifications

[CompTIA Security+](https://www.credly.com/badges/7b4e7a58-d0a0-40bc-9432-c2683c961a9a) · [CompTIA Network+](https://www.credly.com/badges/f72ee59a-e62e-4534-82aa-5d91972dc046) · [AWS Certified Solutions Architect – Associate](https://www.credly.com/badges/3401010e-249f-4bf3-a97d-b56a397d9afc) · [AWS Certified Cloud Practitioner](https://www.credly.com/badges/73c3425c-8944-43c1-8a03-9e5d28fff14f)

## Engineering background

My computer engineering work includes [tracking table tennis ball speed with YOLO and OpenCV](https://github.com/PacifiqueNtwali/TableTennisSpeedTracker) and [running handwritten digit recognition on an MSP430 microcontroller](https://github.com/PacifiqueNtwali/MNIST-MSP430-Implementation). I also earned a certificate in artificial intelligence at UTSA.
