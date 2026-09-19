<html>
<body>
<!--StartFragment--><h1><span>Hack The Box – Funnel Walkthrough</span></h1><blockquote><p class="isSelectedEnd"><strong><span>Category:</span></strong><span> Starting Point</span><br><strong><span>Difficulty:</span></strong><span> Easy</span><br><strong><span>Operating System:</span></strong><span> Linux (Ubuntu 20.04)</span><br><strong><span>Focus Areas:</span></strong><span> Enumeration, Credential Discovery, SSH, Port Forwarding, PostgreSQL</span></p></blockquote><div contenteditable="false"><hr></div><h1><span>Executive Summary</span></h1><p class="isSelectedEnd"><span>This walkthrough demonstrates how multiple low-risk issues can be chained together to gain access to sensitive information.</span></p><p class="isSelectedEnd"><span>The attack began with anonymous FTP access, which exposed internal onboarding documents. Those documents revealed employee usernames and a default password used during account creation. By validating these credentials against SSH, an initial foothold was obtained.</span></p><p class="isSelectedEnd"><span>After gaining shell access, local enumeration revealed a PostgreSQL database listening only on the localhost interface (</span><code dir="ltr"><span>127.0.0.1:5432</span></code><span>). Since this service was inaccessible externally, SSH Local Port Forwarding was used to securely access it from the attacker's machine. Database enumeration then revealed a database containing sensitive information.</span></p><p class="isSelectedEnd"><span>This machine highlights how seemingly minor security weaknesses can combine into a complete compromise.</span></p><div contenteditable="false"><hr></div><h1><span>Learning Objectives</span></h1><p class="isSelectedEnd"><span>After completing this machine, I gained practical experience in:</span></p><ul data-spread="false"><li><span>Network reconnaissance</span></li><li><span>FTP enumeration</span></li><li><span>Information disclosure analysis</span></li><li><span>Credential discovery</span></li><li><span>Password auditing</span></li><li><span>SSH authentication</span></li><li><span>Linux enumeration</span></li><li><span>SSH Local Port Forwarding</span></li><li><span>PostgreSQL enumeration</span></li><li><span>Attack chain analysis</span></li></ul><div contenteditable="false"><hr></div><h1><span>Attack Chain</span></h1><pre dir="ltr"><code dir="ltr"><span>Nmap Scan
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
Sensitive Data Retrieved</span></code></pre><div contenteditable="false"><hr></div><h1><span>Step 1 – Network Enumeration</span></h1><h2><span>Objective</span></h2><p class="isSelectedEnd"><span>Identify all exposed services.</span></p><h2><span>Command</span></h2><pre dir="ltr"><code dir="ltr"><span>nmap -sC -sV &lt;TARGET_IP&gt;</span></code></pre><h2><span>Findings</span></h2>
Port | Service | Observation
-- | -- | --
21 | FTP | Anonymous login enabled
22 | SSH | Remote administration service

<div contenteditable="false"><hr></div><h1><span>Detection Opportunities</span></h1><p class="isSelectedEnd"><span>Security teams could detect this attack by monitoring:</span></p><ul data-spread="false"><li><span>Anonymous FTP downloads</span></li><li><span>Multiple failed SSH login attempts</span></li><li><span>Successful logins using newly created accounts</span></li><li><span>SSH port forwarding activity</span></li><li><span>PostgreSQL authentication logs</span></li><li><span>Database queries executed from unusual users</span></li></ul><div contenteditable="false"><hr></div><h1><span>Lessons Learned</span></h1><p class="isSelectedEnd"><span>This machine demonstrates that successful attacks rarely rely on a single critical vulnerability.</span></p><p class="isSelectedEnd"><span>Instead, attackers combine multiple weaknesses:</span></p><ul data-spread="false"><li><span>Information disclosure</span></li><li><span>Weak password practices</span></li><li><span>Valid credentials</span></li><li><span>Local service enumeration</span></li><li><span>Secure tunneling</span></li><li><span>Database enumeration</span></li></ul><p class="isSelectedEnd"><span>Understanding how to chain these findings together is a key penetration testing skill.</span></p><div contenteditable="false"><hr></div><h1><span>Skills Demonstrated</span></h1><ul data-spread="false"><li><span>Network Enumeration</span></li><li><span>Linux Enumeration</span></li><li><span>FTP Security Assessment</span></li><li><span>Credential Discovery</span></li><li><span>Password Auditing</span></li><li><span>SSH Authentication</span></li><li><span>SSH Local Port Forwarding</span></li><li><span>PostgreSQL Enumeration</span></li><li><span>Attack Chain Analysis</span></li><li><span>Security Reporting</span></li></ul><div contenteditable="false"><hr></div><h1><span>References</span></h1><ul data-spread="false"><li><span>Nmap Documentation</span></li><li><span>OpenSSH Documentation</span></li><li><span>PostgreSQL Documentation</span></li><li><span>MITRE ATT&amp;CK Framework</span></li><li><span>OWASP Testing Guide</span></li></ul><div contenteditable="false"><hr></div><blockquote><p><strong><span>Note:</span></strong><span> This walkthrough is intended for educational purposes using an authorized Hack The Box lab environment. No flags or sensitive challenge answers are included.</span></p></blockquote><!--EndFragment-->
</body>
</html>