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

## Discover active hosts on the local subnet
<img width="925" height="187" alt="nmap sn" src="https://github.com/user-attachments/assets/ee6126c0-d7be-4377-9b7b-203e97d060ba" />
-sn  will perform host discovery without a port scan. Nmap determines which of the hosts in the network are active. This scan discovered the target to be 192.168.56.104.

## Identify services and versions
<img width="850" height="193" alt="nmap sv" src="https://github.com/user-attachments/assets/e5718598-7304-4f71-9c5c-2554b5208e36" />
The -sV option probes open ports to identify the services and, where possible, their versions. 
- FTP — port 21
- SSH — port 22
- HTTP — port 80
These are the potential ways to perform an assessment. FTP may give away files or credentials, SSH can allow for remote login, and HTTP can reveal pages or directories. Just because a service is open does not necessarily mean it is vulnerable, it needs further investigation

## 2. Web Enumeration
## Browse the HTTP service
<img width="1273" height="543" alt="Screenshot 2026-12-05 184702" src="https://github.com/user-attachments/assets/4fe3c743-6d85-46c0-8f1b-66fab00ec3a1" />
The first page showed a welcome/game-based webpage but it did not show any useful information directly from there. This is because manual surfing alone is just one step in enumeration; links/directories/other sources may be present even if they are not available in the homepage.

## Enumerate directories with Gobuster
<img width="835" height="328" alt="gobuster" src="https://github.com/user-attachments/assets/6aaccda0-31f7-49b1-a360-3ed4b83b5963" />
Gobuster sends request packets for paths generated from the wordlist and provides paths that provide significant HTTP responses. The dir mode is used for directory/file probing, -u represents the website URL, and -w is used for the list of names.
<img width="858" height="450" alt="maintance" src="https://github.com/user-attachments/assets/a98a0d26-4763-4e79-bc60-24a515e9b0ff" />
The scan discovered hidden_text. Visiting that directory showed a maintenance-style page and a hidden link leading to a QR-code image. This is a useful finding because unlinked or poorly protected web content can expose information that the homepage does not show.

## 3. QR Code Analysis and FTP Credentials
<img width="733" height="445" alt="qr code" src="https://github.com/user-attachments/assets/99048ab5-46f9-46c6-873e-b4a746daea66" />
<img width="726" height="526" alt="decode" src="https://github.com/user-attachments/assets/48cc6607-d77a-48e2-be7e-dedc14a32c80" />
The QR code image was then decoded using the online tool called ZXing Decoder. The content of the decoded message had a Bash script along with an FTP connection information and a command used to connect to the host through it.
- Username: userftp
- Password: ftpp@ssword
The QR code acted as an information disclosure channel. A QR code is not inherently secure or encrypted; anyone who obtains the image may decode its contents.

## 4. FTP Access and File Enumeration
## Connect to FTP
<img width="850" height="177" alt="ftp" src="https://github.com/user-attachments/assets/b77b9635-2088-4329-a2c4-72f4154bf962" />
When prompted, enter the credentials recovered from the QR code. The successful login confirmed that the FTP service accepted them.
<img width="850" height="286" alt="ftp ls" src="https://github.com/user-attachments/assets/271caba1-b394-4e7e-abc1-289e142dee75" />
The directory listing revealed two files:
- information.txt
- p_lists.txt

  ## Download the files
  <img width="846" height="111" alt="cat" src="https://github.com/user-attachments/assets/a06ec5ed-1664-4bc9-89d4-80fffab8e10f" />
The FTP get command transfers a remote file to the local machine. Downloading files allows them to be examined without modifying the remote copy.
<img width="757" height="700" alt="cat 1" src="https://github.com/user-attachments/assets/c1caf3cc-0db1-4e4c-8f30-c60dab97abe6" />
cat prints file contents in the terminal. The note in information.txt hinted at a password weakness and a password list. p_lists.txt contained approximately 30 candidate passwords apparently intended for the account robin.

This stage demonstrated how exposed FTP access and downloadable files can disclose usernames, password candidates, or operational hints.

## 5. SSH Password Audit and Initial User Access
<img width="1180" height="223" alt="hydra" src="https://github.com/user-attachments/assets/5bb110f3-e468-4150-a5d3-bb74a648488a" />
-l specifies one username, while -P supplies a file of candidate passwords. Hydra attempts authentication using those candidates and reports a match if one is accepted.
Identified a password for robin. This result indicates that the account's password was present in the supplied candidate list and therefore was vulnerable to a password-guessing attack in this environment.

## Connect over SSH
<img width="1038" height="556" alt="Screenshot 2026-12-05 185931" src="https://github.com/user-attachments/assets/1269e37e-19c3-4df2-807b-7d07dfacc430" />
SSH provides an encrypted remote shell. After logging in, I checked the current account and files:
<img width="843" height="466" alt="robin" src="https://github.com/user-attachments/assets/3d41c443-74aa-4aa2-b2b0-818ba64b43c5" />
- whoami confirms which account is active.
- ls -al lists files, including hidden entries, with detailed permissions and ownership.
- cat user1.txt reads the lab's first proof/flag file.
The first user flag confirmed successful access as robin:
## Fl4g{u5er1r34ch3d5ucc355fully}

## 6. Review Sudo Permissions and Escalate to Jerry
<img width="961" height="439" alt="robin project" src="https://github.com/user-attachments/assets/70a83f8b-0c3e-40d9-82cf-b5bc1626775b" />
checked robin's permitted sudo commands. The configuration allowed robin to run a particular script as the user jerry without entering a password.
<img width="964" height="678" alt="jerry" src="https://github.com/user-attachments/assets/90047584-5381-46bf-82ee-917c427f3088" />
The script needed the name and feedback, after which it processed the provided feedback in such a way that it would be understood by the shell. The primary security threat here involves the unsecure handling of user-supplied input in a script run with different credentials. It can lead to the execution of arbitrary commands if the input is not validated safely.

The second flag was then found in Jerry's home directory:
## Fl4g{Y0ur34ch3du53r25uc355ful1y}

## 7. Shell Upgrade and Docker Group Review
<img width="967" height="174" alt="alpine" src="https://github.com/user-attachments/assets/44a6542c-804c-4327-a903-ff3eb918893b" />
Upgraded the session to a more interactive shell and checked Jerry's identity and group membership. The output showed that jerry belonged to the docker group. It also checked locally available images and found alpine:latest

## 8. Privilege Escalation to Root
<img width="972" height="600" alt="cat root" src="https://github.com/user-attachments/assets/f9d81c0e-880b-4cb8-bce6-3b14e348edd8" />
Used the available Alpine image and Docker privileges to access the host's root filesystem from a container. This resulted in a root context on the underlying host, where I found the final flag:
## Fl4g{r00t-H4ckTh3P14n3t0nc34g41n}

## Flags Captured
- User 1: Fl4g{u5er1r34ch3d5ucc355fully}
- User 2: Fl4g{Y0ur34ch3du53r25uc355ful1y}
- Root: Fl4g{r00t-H4ckTh3P14n3t0nc34g41n}

Key Takeaways / Lessons
-  Exposure of Information via Web Content: The directory search revealed a concealed directory and QR code with FTP details. Never expose sensitive information to any web-based assets.
- Weak password practices: A candidate password list successfully identified an SSH password. Weak/predictable passwords are still exploitable with basic wordlist attacks.
- Unsafe privileged scripts: A sudo-allowed script accepted user input and enabled unintended execution as another account. Scripts that take user input and execute it as a shell command are a serious vulnerability.
- Membership in the docker group is equivalent to root access on the host.

