<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Hack The Box – Funnel Walkthrough</h1><blockquote><p><strong>Category:</strong> Starting Point<br><strong>Difficulty:</strong> Easy<br><strong>Operating System:</strong> Linux (Ubuntu 20.04)<br><strong>Focus Areas:</strong> Enumeration, Credential Discovery, SSH, Port Forwarding, PostgreSQL</p></blockquote><hr><h1>Executive Summary</h1><p>This walkthrough demonstrates how multiple low-risk issues can be chained together to gain access to sensitive information.</p><p>The attack began with anonymous FTP access, which exposed internal onboarding documents. Those documents revealed employee usernames and a default password used during account creation. By validating these credentials against SSH, an initial foothold was obtained.</p><p>After gaining shell access, local enumeration revealed a PostgreSQL database listening only on the localhost interface (<code inline="">127.0.0.1:5432</code>). Since this service was inaccessible externally, SSH Local Port Forwarding was used to securely access it from the attacker's machine. Database enumeration then revealed a database containing sensitive information.</p><p>This machine highlights how seemingly minor security weaknesses can combine into a complete compromise.</p><hr><h1>Learning Objectives</h1><p>After completing this machine, I gained practical experience in:</p><ul><li><p>Network reconnaissance</p></li><li><p>FTP enumeration</p></li><li><p>Information disclosure analysis</p></li><li><p>Credential discovery</p></li><li><p>Password auditing</p></li><li><p>SSH authentication</p></li><li><p>Linux enumeration</p></li><li><p>SSH Local Port Forwarding</p></li><li><p>PostgreSQL enumeration</p></li><li><p>Attack chain analysis</p></li></ul><hr><h1>Attack Chain</h1><pre><code class="language-text">Nmap Scan
      │
      ▼
Anonymous FTP Login
      │
      ▼
Download Internal Documents
      │
      ▼
Extract Usernames
      │
      ▼
Discover Default Password
      │
      ▼
SSH Credential Validation
      │
      ▼
Initial Shell Access
      │
      ▼
Linux Enumeration
      │
      ▼
Discover Local PostgreSQL
      │
      ▼
SSH Local Port Forwarding
      │
      ▼
Database Enumeration
      │
      ▼
Sensitive Data Retrieved
</code></pre><hr><h1>Step 1 – Network Enumeration</h1><h2>Objective</h2><p>Identify all exposed services.</p><h2>Command</h2><pre><code class="language-bash">nmap -sC -sV &lt;TARGET_IP&gt;
</code></pre><h2>Findings</h2>
Port | Service | Observation
-- | -- | --
21 | FTP | Anonymous login enabled
22 | SSH | Remote administration service

<hr><h1>Detection Opportunities</h1><p>Security teams could detect this attack by monitoring:</p><ul><li><p>Anonymous FTP downloads</p></li><li><p>Multiple failed SSH login attempts</p></li><li><p>Successful logins using newly created accounts</p></li><li><p>SSH port forwarding activity</p></li><li><p>PostgreSQL authentication logs</p></li><li><p>Database queries executed from unusual users</p></li></ul><hr><h1>Lessons Learned</h1><p>This machine demonstrates that successful attacks rarely rely on a single critical vulnerability.</p><p>Instead, attackers combine multiple weaknesses:</p><ul><li><p>Information disclosure</p></li><li><p>Weak password practices</p></li><li><p>Valid credentials</p></li><li><p>Local service enumeration</p></li><li><p>Secure tunneling</p></li><li><p>Database enumeration</p></li></ul><p>Understanding how to chain these findings together is a key penetration testing skill.</p><hr><h1>Skills Demonstrated</h1><ul><li><p>Network Enumeration</p></li><li><p>Linux Enumeration</p></li><li><p>FTP Security Assessment</p></li><li><p>Credential Discovery</p></li><li><p>Password Auditing</p></li><li><p>SSH Authentication</p></li><li><p>SSH Local Port Forwarding</p></li><li><p>PostgreSQL Enumeration</p></li><li><p>Attack Chain Analysis</p></li><li><p>Security Reporting</p></li></ul><hr><h1>References</h1><ul><li><p>Nmap Documentation</p></li><li><p>OpenSSH Documentation</p></li><li><p>PostgreSQL Documentation</p></li><li><p>MITRE ATT&amp;CK Framework</p></li><li><p>OWASP Testing Guide</p></li></ul><hr><blockquote><p><strong>Note:</strong> This walkthrough is intended for educational purposes using an authorized Hack The Box lab environment. No flags or sensitive challenge answers are included.</p></blockquote></body></html><!--EndFragment-->
</body>
</html>