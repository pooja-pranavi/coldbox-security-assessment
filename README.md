ColdBox Web Application Security Assessment

Overview
This project focuses on performing security testing on a web application using reconnaissance techniques, vulnerability analysis, and responsible disclosure. The assessment identified vulnerabilities such as Improper Access Control and Cross-Site Scripting (XSS).

Objectives
- Identify exposed sensitive directories  
- Detect XSS vulnerabilities  
- Analyze access control issues  
- Perform responsible disclosure  

Tools Used
- Google Dorking  
- Exploit Database (GHDB)  
- Web Browser  
- OpenBugBounty  

Methodology

1. Using GHDB
Used Google Hacking Database to identify dorks for sensitive directories.

2. Identifying Dorks
Analyzed multiple dorks to find exposed admin directories.

3. Selecting Specific Dork
Selected dork:  
intitle:"index of" inurl:admin/download

4. Google Dorking
Executed the selected dork in Google search to find exposed directories.

5. Identifying Sensitive Directories
Opened the search result showing directory listing without authentication.

6. Finding XSS Targets
Used dorks to identify XSS vulnerable endpoints.

![XSS Dorks](ss1.png)

7. XSS Payload Injection
Injected payload:  
<script>alert('XSS')</script>

![Payload](ss2.png)

8. XSS Reflection
Observed payload reflected in the response.

![Reflection](ss3.png)

9. Error / Response Behavior
Observed abnormal behavior indicating weak validation.

![Error](ss4.png)

10. Vulnerability Reporting (XSS)
Reported XSS vulnerability via OpenBugBounty.

![XSS Report](ss5.png)

11. Vulnerability Reporting (Access Control)
Reported improper access control vulnerability.

![Access Control](ss6.png)

12. Submission Tracking
Tracked submission under pending section.

![Pending](ss7.png)

13. Submission Confirmation
Submission received successfully.

![Success](ss8.png)

Findings
- Improper Access Control  
- Cross-Site Scripting (XSS)  
- Exposure of sensitive directories  

Impact
- Unauthorized access  
- Data leakage  
- Client-side attacks  
- Session hijacking risks  

Mitigation
- Implement authentication  
- Disable directory listing  
- Validate and sanitize inputs  
- Use security headers  

Conclusion
This project demonstrates practical web application security testing and vulnerability reporting using real-world techniques.

Disclaimer
This project was conducted for educational purposes only.