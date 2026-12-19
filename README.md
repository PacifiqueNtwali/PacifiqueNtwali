# Pacifique Ntwali

**IT Support Associate II at Amazon · B.S. in Computer Engineering, UTSA · [LinkedIn](https://www.linkedin.com/in/pacifiquentwali1/)**

I troubleshoot endpoint and network issues at Amazon and build security labs to prepare for a SOC analyst role. I’m especially interested in how packet captures and Windows logs can help explain what happened on a workstation.

## Featured investigation

### [Tracing credential theft with Wireshark](https://github.com/PacifiqueNtwali/Wireshark-Credential-Theft-Investigation)

**Did any sensitive data leave the workstation?** In a Unit 42 training capture, the largest transfer was a download. The evidence I needed was in a much smaller outbound email.

I reconstructed the SMTP conversation and found eight login records in the message body. The mail server returned `250 OK` after receiving the message, about 31 seconds after the first suspicious DNS lookup. That confirmed the server accepted the data. Whether anyone opened the email remains unknown.

[Read the incident timeline, redacted evidence and response recommendations →](https://github.com/PacifiqueNtwali/Wireshark-Credential-Theft-Investigation#readme)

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
