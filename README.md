# Ibaad Shams

### Networks & Cybersecurity · Computer Science student at EPITA Paris

Final-year Computer Science student at **EPITA** (graduating 2027), working across networks and security.

- **Networks:** I built a two-AS Cisco IOS network by hand (VLSM, multi-area OSPF, eBGP, PPP/CHAP, ACLs, static NAT and PAT) and reviewed its design and security afterwards. In my detection lab I run an **OPNsense** firewall with a **Suricata** IDS, and routed a remote teammate in through a Tailscale subnet router so all of their traffic crosses the IDS.
- **Security:** I build labs end to end: attack them, detect the attack, handle the incident, and assess the risk. That covers a Splunk SIEM on AWS, network intrusion detection, phishing analysis, identity and access management, and ISO 27001 / EBIOS RM risk assessment.

**Looking for a 6-month internship (stage de fin d'études) in Paris from February or March 2027: network engineering, network/systems administration, network security, SOC or GRC.**

---

## Projects

### [Cloud SIEM Detection Lab: Splunk on AWS](https://github.com/ibby212/cloud-splunk-detection-lab)
A small SOC on AWS: Windows and Linux servers send Sysmon and auth logs to a **Splunk** SIEM through the Universal Forwarder. I wrote **three SPL detections** (encoded PowerShell, SSH brute force, shell spawned by WMI), tested them against **Atomic Red Team** and hydra with a Python scoring script (6 of 6 attacks caught, no false positives), and wrote a Tier-1 runbook for each.

`Splunk` `SPL` `Sysmon` `AWS` `Atomic Red Team` `Python` `MITRE ATT&CK`

### [Network Attack & Detection Lab: OPNsense + Suricata IDS](https://github.com/ibby212/suricata-opnsense-detection-lab)
The defender side of a two-person lab: I ran OPNsense, a vulnerable DVWA target and the **Suricata** sensor while a teammate attacked it live. I wrote **five custom rules** for command injection, web shell, file inclusion, bind shell and DNS tunnelling, mapped them to **MITRE ATT&CK**, tuned false positives to zero, and rebuilt the full attack timeline from `eve.json`.

`Suricata` `OPNsense` `Network IDS` `Detection rules` `MITRE ATT&CK`

### [Phishing Triage Lab](https://github.com/ibby212/phishing-triage-lab)
SOC-style triage of **four real phishing emails** (three malicious, one false positive): SPF, DKIM and DMARC header analysis, link and attachment analysis, sandbox detonation in **ANY.RUN**, and IOC enrichment with VirusTotal, URLhaus and AbuseIPDB. Each case ends with an incident report in **English and French** with containment steps for management.

`Email security` `ANY.RUN` `IOC enrichment` `Threat intelligence` `Incident reporting`

### [Risk Assessment: ISO 27001 + EBIOS RM](https://github.com/ibby212/iso27001-ebios-risk-assessment)
A risk analysis for a fictional 15-person accounting firm whose IT is modelled on my labs. I ran the five **EBIOS RM** workshops, scored 6 risk scenarios before and after treatment, and wrote an **ISO 27001:2022 Statement of Applicability** covering all 93 Annex A controls, each linked to evidence from my other projects.

`ISO 27001` `EBIOS RM` `Risk assessment` `GRC` `Compliance`

### [IAM Labs: Keycloak, midPoint, LDAP, Entra ID](https://github.com/ibby212/iam-keycloak-midpoint-labs)
Seven identity and access management labs: MFA and brute-force lockout, HR-driven joiner/mover/leaver provisioning, Segregation of Duties, access certification, and OIDC single sign-on with Google and **Microsoft Entra ID**. Each lab ends with an **attacker view / defender view** mapped to MITRE ATT&CK and the signals a SOC should alert on.

`Keycloak` `midPoint` `OpenLDAP` `OIDC` `Entra ID` `MITRE ATT&CK`

### [OSPF, BGP & NAT Network Lab](https://github.com/ibby212/ospf-bgp-nat-network-lab)
A two-autonomous-system network built by hand in Cisco Packet Tracer: VLSM addressing, multi-area OSPF, eBGP peering, PPP with CHAP, ACLs, and static NAT and PAT. I then reviewed it as if I were responsible for it, and documented **5 security and design findings** with a fix for each, such as a private IP leaked in public DNS.

`Cisco IOS` `OSPF` `BGP` `NAT` `ACLs` `Network security`

---

## Tools & skills

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat&logo=splunk&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Suricata](https://img.shields.io/badge/Suricata-EF6C00?style=flat)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=flat&logo=keycloak&logoColor=white)
![Cisco](https://img.shields.io/badge/Cisco_IOS-1BA0D7?style=flat&logo=cisco&logoColor=white)

**Security domains:** `SOC / alert triage` `SIEM` `Network IDS` `Detection rules` `Phishing analysis` `Identity & Access Management` `ISO 27001 / EBIOS RM` `Routing & network security` `MITRE ATT&CK`

---

## Certifications

- Fortinet **NSE 1 Certified in Cybersecurity** 
- Fortinet **NSE 2 Certified in Cybersecurity** 
- CNIL **L'atelier RGPD**: all 6 modules passed (2026)
- Forage job simulations (2026): **Tata** Cybersecurity Analyst · **Mastercard** Cybersecurity · **Deloitte** Cyber

---

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ibaad-shams/)

🇬🇧 English (C1) · 🇫🇷 French (B2) · 🇮🇳 Hindi (Native) · Urdu (Native)
