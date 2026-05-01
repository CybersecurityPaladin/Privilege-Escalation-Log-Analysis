# **Investigation Report**

❗️Before starting, please ensure that you have read the [README.MD](README.md)

### **OVERVIEW**
Initial access was obtained through a `.phtml` file upload, and privilege escalation to root was achieved via a misconfigured SUID Python binary.

### **ACTIVITY HISTORY**
1. Web shell uploaded via vulnerable upload form  
3. Navigation to web application directory  
4. Directory content enumeration  
5. Basic system identification commands executed  
6. Interactive shell obtained via Python  
7. System reconnaissance and privilege escalation research performed  
8. SUID Python binary discovered  
9. SUID Python exploited to gain root access  
10. Access to sensitive system data  
11. Web shell removed  

### **INITIAL ACCESS**
The attacker bypassed the file upload filtering using the `.phtml` extension, which is interpreted by the server as PHP. 
![alt text](<screenshots/Bypass Evidence.png>)

This indicates that a malicious file has been uploaded and later removed. The filtering mechanism was ineffective because it relied on extension blocking rather than a strict allowlist and execution prevention.

### **EXECUTION CONTEXT**
The attacker upgraded the shell:
![alt text](<screenshots/Import pty.png>)  

This shows that Python was available and used to obtain an interactive shell.

### **TOOLING**
The Linux Exploit Suggester tool was downloaded to identify potential vulnerabilities:
![alt text](screenshots/LES.png)  

(LES tool is designed to assist in detecting security deficiencies for a given Linux kernel/Linux-based machine)  
The attacker also attempted to use a network analysis tool: `tcpdump`  
This indicates intent for deeper system and network analysis.

### **PRIVILEGE ESCALATION**
Search for root-owned SUID binaries and exploitation:
![alt text](<screenshots/Privilege Escalation.png>)  

This demonstrates the use of a Python binary with the SUID bit set. The `-p` flag preserves privileges, resulting in a root shell.  
**Conclusion:** privilege escalation occurred due to incorrect SUID configuration on Python.

### **RECOMMENDATIONS**
➣ Implement strict allowlisting for file uploads and MIME validation  
➣ Disable execution in upload directories  
➣ Remove SUID from interpreters (Python, etc.)  
➣ Audit all SUID binaries  
➣ Restrict outbound network connections  
➣ Enable centralized logging and monitoring  
➣ Apply the principle of least privilege