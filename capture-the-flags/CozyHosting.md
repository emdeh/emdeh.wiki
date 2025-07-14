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

1. Authentication: Implement strong authentication mechanisms like OAuth, API keys, or JWT tokens to ensure only authorized users can access the API.
2. Authorization: Use role-based access control (RBAC) to restrict access to API endpoints based on the user's role and permissions.
3. Input Validation: Validate all inputs to the API to prevent injection attacks and ensure that only valid data is processed.
4. Rate Limiting: Implement rate limiting to prevent API abuse by limiting the number of requests a user can make in a given timeframe.
5. Encryption: Use HTTPS to encrypt data transmitted between clients and the API server to protect against man-in-the-middle attacks.

## Session hijacking
Session hijacking occurs when a threat actor takes over a valid session by stealing or predicting a session token. This allows the attacker to impersonate the victim and access their data and actions.

* HTTPS: Ensure all communications use HTTPS to encrypt data and protect session tokens from being intercepted.
* Secure Cookies: Use secure attributes for cookies (e.g., Secure, HttpOnly, SameSite) to protect session cookies from being accessed or modified by unauthorized users.
* Session Timeouts: Implement short session expiration times and automatically log out users after periods of inactivity.
* Token Rotation: Regularly rotate session tokens to reduce the risk of token reuse.
* User-Agent and IP Binding: Bind sessions to specific IP addresses and user-agent strings to make session hijacking more difficult.

## Insecure coding - unsanitised input
Unsanitised input occurs when user inputs are not properly validated or sanitised before being processed by the application. This can lead to vulnerabilities like SQL injection, cross-site scripting (XSS), and, in this case, command injection.

**Mitigation Strategies:**

* * Input Validation: Validate all user inputs against a whitelist of acceptable values to ensure only valid data is processed.
* * Sanitisation: Sanitise user inputs to remove or escape any potentially dangerous characters or code.
* * Parameterised Queries: Use parameterised queries or prepared statements to prevent SQL injection attacks.
* * Output Encoding: Encode data before outputting it to the browser to prevent XSS attacks.
* * Security Libraries: Use well-established security libraries and frameworks for input validation and sanitisation.

## Hardcoded credentials
Hardcoded credentials refer to embedding usernames, passwords, API keys, or other sensitive information directly into the source code. This practice makes it easy for a threat actor to access sensitive systems or move laterally within a compromised system.

**Mitigation Strategies:**

* Environment Variables: Store sensitive information in environment variables rather than hardcoding them in the source code.
* Configuration Files: Use configuration files that are excluded from version control to store sensitive information.
* Secret Management Tools: Use secret management tools to securely manage and access secrets.
* Access Controls: Implement strict access controls to limit who can access sensitive configuration files and environment variables.
* Code Reviews: Conduct regular code reviews to ensure sensitive information is not hardcoded in the source code.

## Misconfigured sudo permissions
When sudo permissions are improperly configured, users can perform actions with elevated privileges they shouldn't be able to. In this case, allowing the user josh to run ssh with sudo and permitting local command execution (PermitLocalCommand) is a significant misconfiguration.

**Mitigation Strategies:**

* Restrict Sudo Permissions: Limit the commands that can be executed with sudo. Avoid allowing broad permissions like ALL and instead, specify exact commands without options that can lead to privilege escalation.
* Disable PermitLocalCommand: Ensure that PermitLocalCommand is set to no in the SSH configuration to prevent the execution of local commands.
* Use Role-Based Access Control (RBAC): Implement RBAC to enforce the principle of least privilege, ensuring users only have the access necessary for their roles.
* Regular Audits: Regularly audit sudoers configurations and SSH settings to identify and rectify potential security risks.