# Brain's Write up

---

## Metadata

* **Machine Name**: Brains
* **Link**:https://tryhackme.com/room/brains   
* **IP / Host**:
* **Date**: 2025-10-28
* **Author**: R0b1
* **Difficulty Level**: Easy
* **Goal**: B2R

---

## 1) Executive Summary

>Welcome to the Brains challenge, part of TryHackMe’s Hackathon!
> All brains gathered to build an engineering marvel; however, it seems strangers had found away to get in

In this write up il will explain how I managed to get the flag of this machine.

---

## 2) Environment & Tools

* Host OS: Linux-6.16.8+kali-amd64-x86_64-with-glibc2.41
* Tools used: nmap  


---

## 3) Initial Reconnaissance (Scanning)

### Commands executed
I start by a first reconnaissance scan with nmap
```bash
nmap -sC -sV -oN nmap_initial.txt <IP>
```

### Ports / Services Summary

| Port | Service | Version     | Notes                    |
| ---- | ------- | ----------- | ------------------------ |
| 22   | ssh     | OpenSSH 8.2 | password login disabled? |
| 80   | http    | Apache 2.4.41  | HTTP Title : Maitenance    |
| 50000   | http    | Tomcat 2.x  | Team city services    |
---

## 4) Enumeration

First I started by look trought a web browser the web processes :  
* For the port 80  
![](screenshots/REPORT_20251028152939475.png)
* For the port 50000
![](screenshots/REPORT_20251028153133124.png)  
The build version is **2023.11.3 (build 147512)** it could be usefull later  


### HTTP
This version of team city seems to be vulnerable to a Bypass auth (*CWE-288*) with this CVE Identifier : [CVE-2024-23917](https://nvd.nist.gov/vuln/detail/CVE-2024-23917)  
By using this [PoC](https://github.com/Chocapikk/CVE-2024-27198) I managed to create an admin account and logged in, also I got the name of a user acount : *administrator*  
With administrator acces I tried two ways of getting a reverse :  
* Use command shell step in a build 
	- I first tried to start a reverse by creating a new project, adding a step to the build to start a command line and then create a reverse; but I havent achieved to connect the user agent, so I could not run the build.  
* Upload a plugin
	- Then I thinked about creating a TeamCity malicious plugin: to do that, I have created a java class simply starting a reverse. But because i didn't know how TeamCity was using plugins I could not manage to make it work.
	
So rather thinking about my own solution, I have found on github this [PoC](https://github.com/W01fh4cker/CVE-2024-27198-RCE) wich was using the plugin technic and creating a shell.  

![](screenshots/REPORT_20251028170135659.png)

---

## 5) Final Results / Flags

* `flag.txt`: `8f3fe93e6e3cc91ff72aea9c93ae505b6e4e490538d758cfe1a909534184299d` (sha256) 

---

## 6) Lessons Learned & Notes

* Look PoC on github first

---

## 7) References

### docs
* https://blog.jetbrains.com/teamcity/2024/02/critical-security-issue-affecting-teamcity-on-premises-cve-2024-23917/

### Used PoC
* https://github.com/Chocapikk/CVE-2024-27198
* https://github.com/W01fh4cker/CVE-2024-27198-RCE

---

