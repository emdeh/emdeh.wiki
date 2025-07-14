<p align="center">
<img src="https://github.com/user-attachments/assets/b146eb0d-c3b7-4bfe-bdc3-58b009890187" alt="Screenshot" width="400" />
</p>

# Introduction
CozyHosting is rated as easy. It begins by enumerating a hosting service’s website and identifying an exposed API endpoint. This leads to hijacking a user’s session to bypass authentication to an admin dashboard. Unsanitised input on a web form is exploited to obtain a reverse shell on the target.

From there, the system is enumerated, and hardcoded credentials are found that allow for dumping a user table in a database containing hashed passwords. The password for a second user is cracked, and sudo rights on a binary are exploited to achieve privilege escalation.

# Vulnerabilities explored
## Exposed API endpoints
Exposed API endpoints refer to API interfaces that are accessible without proper authentication or authorisation, potentially exposing sensitive data or allowing unauthorised actions.

**Mitigation Strategies:**

- **Authentication:** Implement strong authentication mechanisms like OAuth, API keys, or JWT tokens to ensure only authorized users can access the API
- **Authorization:** Use role-based access control (RBAC) to restrict access to API endpoints based on the user's role and permissions.
- **Input Validation:** Validate all inputs to the API to prevent injection attacks and ensure that only valid data is processed.
- **Rate Limiting:** Implement rate limiting to prevent API abuse by limiting the number of requests a user can make in a given timeframe.
- **Encryption:** Use HTTPS to encrypt data transmitted between clients and the API server to protect against man-in-the-middle attacks.

## Session hijacking
Session hijacking occurs when a threat actor takes over a valid session by stealing or predicting a session token. This allows the attacker to impersonate the victim and access their data and actions.

- **HTTPS:** Ensure all communications use HTTPS to encrypt data and protect session tokens from being intercepted.
- **Secure Cookies:** Use secure attributes for cookies (e.g., Secure, HttpOnly, SameSite) to protect session cookies from being accessed or modified by unauthorized users.
- **Session Timeouts:** Implement short session expiration times and automatically log out users after periods of inactivity.
- **Token Rotation:** Regularly rotate session tokens to reduce the risk of token reuse.
- **User-Agent and IP Binding:** Bind sessions to specific IP addresses and user-agent strings to make session hijacking more difficult.

## Insecure coding - unsanitised input
Unsanitised input occurs when user inputs are not properly validated or sanitised before being processed by the application. This can lead to vulnerabilities like SQL injection, cross-site scripting (XSS), and, in this case, command injection.

**Mitigation Strategies:**

- **Input Validation:** Validate all user inputs against a whitelist of acceptable values to ensure only valid data is processed.
- **Sanitisation:** Sanitise user inputs to remove or escape any potentially dangerous characters or code.
- **Parameterised Queries:** Use parameterised queries or prepared statements to prevent SQL injection attacks.
- **Output Encoding:** Encode data before outputting it to the browser to prevent XSS attacks.
- **Security Libraries:** Use well-established security libraries and frameworks for input validation and sanitisation.

## Hardcoded credentials
Hardcoded credentials refer to embedding usernames, passwords, API keys, or other sensitive information directly into the source code. This practice makes it easy for a threat actor to access sensitive systems or move laterally within a compromised system.

**Mitigation Strategies:**

- **Environment Variables:** Store sensitive information in environment variables rather than hardcoding them in the source code.
- **Configuration Files:** Use configuration files that are excluded from version control to store sensitive information.
- **Secret Management Tools:** Use secret management tools to securely manage and access secrets.
- **Access Controls:** Implement strict access controls to limit who can access sensitive configuration files and environment variables.
- **Code Reviews:** Conduct regular code reviews to ensure sensitive information is not hardcoded in the source code.

## Misconfigured sudo permissions
When sudo permissions are improperly configured, users can perform actions with elevated privileges they shouldn't be able to. In this case, allowing the user josh to run ssh with sudo and permitting local command execution (PermitLocalCommand) is a significant misconfiguration.

**Mitigation Strategies:**

- **Restrict Sudo Permissions:** Limit the commands that can be executed with sudo. Avoid allowing broad permissions like ALL and instead, specify exact commands without options that can lead to privilege escalation.
- **Disable PermitLocalCommand:** Ensure that PermitLocalCommand is set to no in the SSH configuration to prevent the execution of local commands.
- **use Role-Based Access Control (RBAC):** Implement RBAC to enforce the principle of least privilege, ensuring users only have the access necessary for their roles.
- **Regular Audits:** Regularly audit sudoers configurations and SSH settings to identify and rectify potential security risks.

## Tactics, Tools and Techniques
### Enumeration
Nmap and Burpsuite were used to perform initial enumeration on the target. Unfamiliar error messages were researched, which led to an understanding of how to perform more tailored enumeration. Ultimately, this led to finding an exposed API endpoint that revealed active sessions.

### Initial access
An active session under the user “kanderson” was hijacked to bypass authentication and gain access to the /admin dashboard. Unsanitised input was exploited on the form to obtain a reverse shell.

### Lateral Movement
Enumerating the system identified hardcoded credentials for a Postgres database. Further hashed credentials were dumped, and Hashcat was used to obtain a password for the user “Josh”.

### Privilege escalation
Sudo privileges were then abused in the context of Josh’s account to achieve privilege escalation.

# Enumeration
## Network scanning
As always, Nmap is run to scan the target.

```bash
┌──(emdeh㉿kali)-[~/Documents/htb-machines/cozyhosting/scans]
└─$ nmap -A 10.129.229.88 | tee nmap-scan-1.txt

Starting Nmap 7.94SVN ( https://nmap.org ) at 2024-06-09 23:08 EDT
Nmap scan report for 10.129.229.88
Host is up (0.32s latency).
Not shown: 998 closed tcp ports (conn-refused)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.3 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
|   256 43:56:bc:a7:f2:ec:46:dd:c1:0f:83:30:4c:2c:aa:a8 (ECDSA)
|_  256 6f:7a:6c:3f:a6:8d:e2:75:95:d4:7b:71:ac:4f:7e:42 (ED25519)
80/tcp open  http    nginx 1.18.0 (Ubuntu)
|_http-server-header: nginx/1.18.0 (Ubuntu)
|_http-title: Did not follow redirect to http://cozyhosting.htb
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
```

Two ports identified:
- Port 80
- Port 22

The domain `cozyhosting.htb` is identified and added to hosts.

```bash
──(emdeh㉿kali)-[~]
└─$ echo "10.129.229.88 cozyhosting.htb" | sudo tee -a /etc/hosts
10.129.229.88 cozyhosting.htb
```

## Port 80 enumeration
A website offering hosting services is found.

<p align="center">
<img src="https://github.com/user-attachments/assets/f14a2956-64b4-45b0-bd56-1586c7b6b1eb" alt="Screenshot" width="400" />
</p>

There is a simple login page at http://cozyhosting.htb/login designed by BootstrapMade.

Gobuster was used to enumerate pages. An /admin page giving a 401 Unauthorised response was identified.

```bash
┌──(emdeh㉿kali)-[~/Documents/htb-machines/cozyhosting]
└─$ gobuster dir -u http://cozyhosting.htb -w /usr/share/wordlists/SecLists/Discovery/Web-Content/directory-list-lowercase-2.3-medium.txt  -t 100 -o gobuster-scan.txt
```

