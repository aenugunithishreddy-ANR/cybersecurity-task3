### &nbsp;	  **Task 3 — Vulnerability Scan using Nessus Essentials**



Intern: Aenugu Nithish Reddy  

Date:25-9-25



---



###### ***Objective***

Perform a vulnerability scan of my PC using Nessus Essentials and document the most critical vulnerabilities and recommended remediations.



---



###### ***Tools***

\- Nessus Essentials (Windows)

\- Microsoft Paint (for screenshot annotation)

\- Git \& GitHub (for submission)



---



###### ***Steps performed***

1\. Created workspace at C:\\Users\\<YourUser>\\Desktop\\Task3 with required subfolders.  

2\. Installed Nessus Essentials and registered using activation code.  

3\. Verified local IP via 'ipconfig' (masked: 192.168.xxx.xxx).  

4\. Created and launched Basic Network Scan targeting '127.0.0.1' (local host) or masked IPv4 ('192.168.xxx.xxx') for network scan.  

5\. Exported raw Nessus results ('.nessus') into 'evidence\\'.  

6\. Manually created 'report\\Task3\_Report.pdf' (Word → PDF) with findings and screenshots.  



---



###### ***Key Findings***

\- Vulnerability 1: < Plugin #57608 > — CVSS <5.3> — Medium — Recommendation: <Stay updated>.  

&nbsp; (See 'screenshots\\screenshot\_09\_vuln\_detail.png')



\- Vulnerability 2: <Plugin #51192> — CVSS <6.5> — Medium— Recommendation: <Purchasing proper certificate is recommended>.  



---



###### ***Files included***

\- 'evidence/nessus\_scan\_report.nessus'    

\- 'report/Task3\_Report.pdf'  

\- 'screenshots/' (annotated images)  

\- 'README.md'  



---



###### ***Conclusion***

Critical and high-severity vulnerabilities were successfully identified with Nessus Essentials.  

Immediate remediation is recommended (apply patches, update software, disable insecure services).  

A re-scan should be performed after fixes to verify remediation.



---



###### ***Notes***

\- Nessus Essentials free edition does not allow PDF/CSV export; raw results are included in '.nessus'.  

\- 'Task3\_Report.pdf' was created manually in Word with screenshots and findings for readability.  

\- Sensitive information like local IPs, usernames, and system paths have been masked for safe sharing.



