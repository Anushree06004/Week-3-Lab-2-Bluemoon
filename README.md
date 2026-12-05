## Bluemoon: 2021 — Vulnhub Machine Walkthrough
Procedure to perform step-by-step reconnaissance and exploitation process on bluemoon. 
The aim was to find the target, enumerate the services, gather information from the web and FTP services, 
gain a user shell, and perform privilege escalation to gain more privileged accounts.

Machine: Bluemoon: 2021
Platform: Vulnhub
Attacker OS: Kali Linux
Goal: Capture user1.txt, user2.txt, and root.txt

## 1. Reconnaissance
## Identify the Kali machine's IP address
<img width="852" height="361" alt="ifconfig" src="https://github.com/user-attachments/assets/13036b7b-ddc4-4aa7-8efa-3dbbaac557d1" />
Ifconfig shows the network interfaces and the IP address assigned to each one. According to the images below, the IP address 
assigned to Kali's interface is 192.168.56.103.

