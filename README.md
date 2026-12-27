# RebTechAcadmey_Task_4

OWASP Top 10 – Web Application Vulnerability Assessment

Internship Task – Task 4 | RabTech Academy

Project Overview

This project documents a practical web application vulnerability assessment conducted using OWASP Juice Shop in an authorized local laboratory environment.

The assessment focused on identifying, testing, documenting, and recommending remediation for selected web application security vulnerabilities.

Objectives

- Understand common web application security vulnerabilities.
- Perform controlled SQL Injection testing.
- Investigate DOM-Based, Stored, and Reflected XSS.
- Assess Broken Object Level Authorization (BOLA/IDOR).
- Analyze security impact and recommend remediation techniques.

Testing Environment

Component| Details
Target Application| OWASP Juice Shop
Operating System| Kali Linux
Virtualization| VMware Workstation
Browser| Mozilla Firefox
Browser Tools| Firefox Developer Tools
Target URL| http://127.0.0.1:3000

Vulnerabilities Assessed

Vulnerability| Result
SQL Injection| Authentication bypass behaviour observed
DOM-Based XSS| JavaScript alert executed; scoreboard challenge incomplete
Stored XSS| Not confirmed in tested review field
Reflected XSS| Not confirmed in tested search input
BOLA / IDOR| Unauthorized access to another controlled test account's basket confirmed

Tools Used

- Kali Linux
- OWASP Juice Shop
- Firefox Developer Tools
- VMware Workstation

Repository Structure

OWASP-Top-10-Vulnerability-Assessment/
│
├── OWASP_Top_10_Vulnerability_Assessment_Task_4.pdf
│
├── Screenshots/
│   ├── 03_SQLi_Login_Bypass.png
│   ├── 04_SQLi_Admin_Profile.png
│   ├── 06_DOM_XSS_Proof.png
│   ├── 07_DOM_Mutation_InnerHTML.png
│   ├── 08_Stored_XSS_Review_Rendering.png
│   └── 09_BOLA_IDOR_Unauthorized_Basket_Access.png
│
└── README.md

Key Learning Outcomes

- Practical understanding of web application vulnerability testing.
- HTTP request and response inspection.
- Browser-side DOM inspection and XSS testing.
- Understanding object-level authorization weaknesses.
- Secure coding and vulnerability remediation practices.
- Professional security report preparation.

Assessment Report

The complete assessment report, including testing methodology, observations, remediation recommendations, and proof-of-concept screenshots, is available in this repository.

Report: "OWASP_Top_10_Vulnerability_Assessment_Task_4.pdf"

Authorization & Disclaimer

All security testing was performed against a locally hosted OWASP Juice Shop instance in an authorized laboratory environment using controlled test accounts.

No external systems were targeted.

This project is intended for educational and cybersecurity learning purposes only.

Author

Abdul Kashif Ali VM

Cybersecurity Student | Aspiring Security Professional
