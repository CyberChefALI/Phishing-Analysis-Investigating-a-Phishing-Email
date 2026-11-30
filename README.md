# Phishing-Analysis-Investigating-a-Phishing-Email

## OBJECTIVE 

Conduct a manual forensic investigation of a live phishing sample without relying on automated tools. Key tasks include analyzing email header metadata, authenticating sender legitimacy, assessing domain and IP threat reputation, and extracting actionable Indicators of Compromise (IOCs).

## LAB SETUP

Step 1: Export the sample email as an .eml file.

Recommended Toolkit:

* Email Header Analyzer (MX Toolbox): Trace where the message actually came from.

* EML Analyzer: Inspect the raw contents and components of the email file.

* IP Lookup Tools (VirusTotal, AbuseIPDB, Cisco Talos): See if the sender's IP address has a bad track record.

* WHOIS Tools (DomainTools): Check domain age and ownership records.

* Link & Domain Checkers (urlscan.io, VirusTotal): Test suspicious domains and URLs for threats.


## Lab Task: Analyze the Suspicious Email

## SCENIRIO 

The Hook: A message impersonating Banco do Bradesco Livelo (banco.bradesco@atendimento.com.br) attempts to create urgency by claiming that 92,990 credit card loyalty points are set to expire before the end of the day.

Investigate and answer the following:

## TASK - 1 ( Initialize EML Analyzer & upload sample .eml file for further investigation. )
<img width="1920" height="1020" alt="EML Analyzer _ Sublime Security - Personal - Microsoft​ Edge 30_11_2026 11_30_36" src="https://github.com/user-attachments/assets/72c9851d-b18f-4fbd-af24-17b8f23c1203" />
<img width="1920" height="1020" alt="EML Analyzer _ Sublime Security - Personal - Microsoft​ Edge 30_11_2026 11_31_24" src="https://github.com/user-attachments/assets/5835b25b-1d8a-44b6-a3e5-307f25b4e323" />

## TASK - 2 ( What is the full email address of the sender? )
<img width="1920" height="1020" alt="EML Analyzer _ Sublime Security - Personal - Microsoft​ Edge 30_11_2026 11_35_31" src="https://github.com/user-attachments/assets/da1891c5-38c2-4a85-9dea-95c313f9f337" />

## TASK - 3 ( What domain is used to send this email? (Check Return-Path or From)  )
<img width="1920" height="1020" alt="EML Analyzer _ Sublime Security - Personal - Microsoft​ Edge 30_11_2026 11_38_47" src="https://github.com/user-attachments/assets/e5aa0faa-94e0-4bcc-a72c-65ae5aacea78" />

## TASK - 4 ( What is the sender’s IP address from the header? )
<img width="1920" height="1020" alt="Editing Phishing-Analysis-Investigating-a-Phishing-Email_README md at main · CyberChefALI_Phishing-Analysis-Investigating-a-Phishing-Email and 4 more pages - Personal - Microsoft​ Edge 30_11_2026 11_40_27" src="https://github.com/user-attachments/assets/56c89992-a54c-4b3d-b8bc-f41b9f7aa557" />

## TASK - 5 ( Is the sender IP blacklisted? (Check using AbuseIPDB or VirusTotal – Answer Yes/No)  ) 
       YES

       <img width="1920" height="1020" alt="1" src="https://github.com/user-attachments/assets/1df3c7f6-15ea-43ce-8965-185dfb15170d" />

## TASK - 6 ( What is the result of SPF authentication? (Pass / Fail / Neutral) )
FAIL 

<img width="1920" height="1020" alt="Editing Phishing-Analysis-Investigating-a-Phishing-Email_README md at main · CyberChefALI_Phishing-Analysis-Investigating-a-Phishing-Email and 5 more pages - Personal - Microsoft​ Edge 30_11_2026 11_56_22" src="https://github.com/user-attachments/assets/5b24bf14-faa9-48f8-b155-5db9964f6a12" />

## TASK - 7 ( What is one suspicious URL or link found in the email body? )
<img width="1920" height="1020" alt="Photos 30_11_2026 11_59_47" src="https://github.com/user-attachments/assets/1dac168d-dd51-48af-9794-17aaf475d03d" />

## What You Will Learn



* Find out where an email actually came from

* Check whether domains and IP addresses are trustworthy

* Spot how attackers fake sender details (spoofing)

* Catch phishing emails by examining both the hidden headers and visible message content


Project Created By
## CYBERCHEFALI
