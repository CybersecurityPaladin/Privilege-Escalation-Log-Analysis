# PRIVILEGE ESCALATION 

### **DISCLAIMER**
<img src="screenshots/DISCLAIMER.png" width="200">

### **OVERVIEW**
This report analyzes how a Linux web server was escalated to full root access. The goal is to highlight the underlying security issues that made the escalation possible.

### **SCENARIO**
A server with sensitive data was accessed by an attacker and the files were posted on an underground forum. This data was only available to a privileged user, in this case the ‘root’ account. Responders say ‘www-data’ would be the logged in user if the server was remotely accessed, and this user doesn’t have access to the data. The developer stated that the server is hosting a PHP-based website and that proper filtering is in place to prevent php file uploads to gain malicious code execution.



### **TOOLS**

![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Wikipedia](https://img.shields.io/badge/Wikipedia-000000?style=for-the-badge&logo=wikipedia&logoColor=white)
![Google](https://img.shields.io/badge/Google-4285F4?style=for-the-badge&logo=google&logoColor=white)

### **ANALYSIS APPROACH**
- Scenario analysis.  
- Bash history analysis.   
- Identification of relevant commands.    
- Construction of the attack chain.   
- Separation of facts from assumptions.   
---
**Enjoy your reading!**  
[Click to read <Investigation-Report.md>](Investigation-Report.md)