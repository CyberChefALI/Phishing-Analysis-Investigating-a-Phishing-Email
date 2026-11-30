# Phishing-Analysis-Investigating-a-Phishing-Email

## OBJECTIVE 

Conduct a manual forensic investigation of a live phishing sample without relying on automated tools. Key tasks include analyzing email header metadata, authenticating sender legitimacy, assessing domain and IP threat reputation, and extracting actionable Indicators of Compromise (IOCs).

## LAB SETUP

Step 1: Export the sample email as an .eml file.

Recommended Toolkit:

Email Header Analyzer (MX Toolbox): Trace where the message actually came from.

EML Analyzer: Inspect the raw contents and components of the email file.

IP Lookup Tools (VirusTotal, AbuseIPDB, Cisco Talos): See if the sender's IP address has a bad track record.

WHOIS Tools (DomainTools): Check domain age and ownership records.

Link & Domain Checkers (urlscan.io, VirusTotal): Test suspicious domains and URLs for threats.


## Lab Task: Analyze the Suspicious Email

## SCENIRIO 

The Hook: A message impersonating Banco do Bradesco Livelo (banco.bradesco@atendimento.com.br) attempts to create urgency by claiming that 92,990 credit card loyalty points are set to expire before the end of the day.

Investigate and answer the following:

## TASK - 1 ( Initialize EML Analyzer & upload sample .eml file for further investigation. )
<img width="1920" height="1020" alt="EML Analyzer _ Sublime Security - Personal - Microsoft​ Edge 30_11_2026 11_30_36" src="https://github.com/user-attachments/assets/72c9851d-b18f-4fbd-af24-17b8f23c1203" />
<img width="1920" height="1020" alt="EML Analyzer _ Sublime Security - Personal - Microsoft​ Edge 30_11_2026 11_31_24" src="https://github.com/user-attachments/assets/5835b25b-1d8a-44b6-a3e5-307f25b4e323" />

