# Cyber Security Labs

Four practical labs from my second-year Cyber Security module at APIIT Sri Lanka. They follow one case study about MediSecure, a fictional healthcare company recovering from ransomware.

I ran everything on practice machines and training data that I was allowed to test. No real company or patient data was used.

| Lab | Tools |
| --- | --- |
| [1. Vulnerability assessment](#1-vulnerability-assessment) | Kali Linux, Nmap, SearchSploit, Metasploit |
| [2. Network traffic investigation](#2-network-traffic-investigation) | Wireshark, MITRE ATT&CK |
| [3. Digital forensics](#3-digital-forensics) | Autopsy |
| [4. Cryptography](#4-cryptography) | Python |

## 1. Vulnerability assessment

**Target:** Metasploitable2, a virtual machine made insecure on purpose for practice.

**Steps:** find the machine, scan its ports, identify service versions, look up known vulnerabilities, then check the firewall on the target.

![Nmap service scan](nmap-service-scan.jpg)

| Finding | Evidence | Risk | Fix |
| --- | --- | --- | --- |
| vsftpd 2.3.4, a version linked to a known backdoor (CVE-2011-2523) | Nmap, SearchSploit, Metasploit module details | Critical | Remove or upgrade it |
| Port 1524, which Nmap identified as an open root shell | Nmap | Critical | Close it and investigate |
| 23 open TCP ports, including Telnet and VNC | Nmap | High | Turn off services that are not needed |
| UFW firewall not loaded | `ufw status` on the target | High | Block incoming traffic by default |
| Old OpenSSH and Samba versions | Nmap | High, needs checking | Patch and limit access |

![SearchSploit results for vsftpd 2.3.4](searchsploit-vsftpd.jpg)

I matched the versions to known vulnerabilities. I did not run the exploit, so these results show likely weaknesses, not a proven break-in.

## 2. Network traffic investigation

**Data:** one capture of 10,393 packets. The capture is not published because it shows other people's device names.

| Possible attack | What I found | MITRE ATT&CK |
| --- | --- | --- |
| Command and control | Two external addresses to check, explained below | T1071 |
| Lateral movement over SMB | No SMB2 traffic in this capture | T1021.002 |
| Kerberos brute forcing | No Kerberos traffic in this capture | T1110 |
| DNS tunnelling | Long names were local device discovery (mDNS) | T1071.004 |

![TLS server name in Wireshark](wireshark-server-name.jpg)

- **First address:** the TLS server name was `self.events.data.microsoft.com`, a Microsoft diagnostic data service. I marked it as harmless.
- **Second address:** it had a few short bursts of traffic, but nothing that showed what it was. I left it as unresolved instead of calling it an attack.

## 3. Digital forensics

**Data:** the M57-Jean disk image, a public training case from [Digital Corpora](https://digitalcorpora.org/corpora/scenarios/).

![Email found in Autopsy](autopsy-email.jpg)

1. An email that seemed to come from a colleague asked Jean for staff names, salaries and social security numbers.
2. The address behind the name was an outside Gmail account.
3. Jean replied with a spreadsheet attached.
4. The spreadsheet, `m57biz.xls`, contained exactly that information.

**Conclusion:** the data was disclosed through social engineering. A rule to confirm such requests by phone could have stopped it.

## 4. Cryptography

I used Python on made-up patient records to show what each method protects.

| Method | What it showed |
| --- | --- |
| Symmetric encryption (Fernet, built on AES) | The file could be read again only with the key |
| RSA with OAEP padding | A message encrypted with the public key was decrypted with the private key |
| SHA-256 | Changing the file changed its hash |
| RSA digital signature | The signature was valid for the original file and failed after a change |

![The hash changes when the file changes](hash-changed.jpg)

## What I learned

- A version match is a lead. It still has to be confirmed.
- "Unresolved" is an honest result when the evidence is not strong enough.
- One convincing email can be enough to leak sensitive data.
