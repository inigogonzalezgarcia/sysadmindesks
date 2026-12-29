<p align="center">
  <a href="https://sysadmindesks.com"><img src="img/banner-en.webp" alt="SysAdmin Desks: learn IT support by fixing things. 193 tickets, 11 career levels, free in the browser" width="100%"></a>
</p>

<h1 align="center">SysAdmin Desks</h1>

<p align="center">
  <b>The free help desk simulator where you fix the ticket, prove it works and write it up.</b>
</p>

<p align="center">
  <a href="https://sysadmindesks.com/?lang=en#/desk/ad-lockout"><img src="https://img.shields.io/badge/▶_Play_the_first_ticket-no_account_needed-43c08f?style=flat-square&labelColor=0e1714" alt="Play the first ticket, no account needed"></a>
  <a href="https://sysadmindesks.com/tickets/?lang=en"><img src="https://img.shields.io/badge/tickets-193-43c08f?style=flat-square&labelColor=0e1714" alt="193 tickets"></a>
  <img src="https://img.shields.io/badge/price-free-43c08f?style=flat-square&labelColor=0e1714" alt="Free">
  <img src="https://img.shields.io/badge/languages-EN_·_ES-43c08f?style=flat-square&labelColor=0e1714" alt="English and Spanish">
  <img src="https://img.shields.io/badge/install-none-43c08f?style=flat-square&labelColor=0e1714" alt="Nothing to install">
</p>

<p align="center">
  <a href="https://sysadmindesks.com/?lang=en"><b>Website</b></a> ·
  <a href="https://sysadmindesks.com/tickets/?lang=en"><b>All tickets</b></a> ·
  <a href="https://sysadmindesks.com/help?lang=en"><b>Help</b></a> ·
  <a href="https://sysadmindesks.com/equipos?lang=en"><b>For teams</b></a> ·
  <a href="README.es.md"><b>Español</b></a>
</p>

---

Courses explain the theory. The job is a user who cannot work, a clock that keeps running, and a fix that looks right but isn't. **SysAdmin Desks puts you at that desk**, inside a fictional company called Contoso, with nothing real to break.

<p align="center">
  <img src="img/demo-en.gif" alt="A ticket being worked: the account is unlocked and locks again a minute later" width="900">
</p>
<p align="center"><sub>The obvious fix is to unlock the account. A minute later it is locked again. Now find out why.</sub></p>

## How a ticket works

```mermaid
flowchart LR
  A["Take it<br/>the SLA starts"] --> B["Investigate<br/>console, directory, user"]
  B --> C["Fix the cause<br/>not the symptom"]
  C --> D["Prove it works"]
  D --> E["Close it with<br/>a work note"]
  E --> F["Get your score<br/>and the reasons"]
  C -. "tempting fix" .-> B
```

- **Checked against the system, not a template.** The simulator looks at the state you left behind. Hiding the symptom is not enough.
- **A real SLA.** 20 minutes for a P1, 30 for a P2, 45 for a P3, and it only pauses with a reason.
- **People, not just machines.** You ask the requester questions and write the note they will read, in words they understand.

## Step inside

<table>
<tr><td width="50%" valign="top"><img src="img/queue-en.webp" alt="The ticket queue"><br><b>The ticket queue</b><br>Priorities, SLA, status and owner, as on a real desk.</td><td width="50%" valign="top"><img src="img/user-desk-en.webp" alt="The user's own PC"><br><b>The user's own PC</b><br>Sit at their desk and see what they see.</td></tr>
<tr><td width="50%" valign="top"><img src="img/network-room-en.webp" alt="The network room"><br><b>The network room</b><br>Racks, switches and firewalls with a working CLI.</td><td width="50%" valign="top"><img src="img/office-map-en.webp" alt="The office map"><br><b>The office map</b><br>Every site, floor by floor, with the people who open the tickets.</td></tr>
<tr><td width="50%" valign="top"><img src="img/career-en.webp" alt="Your career"><br><b>Your career</b><br>Points, stars and badges on the way from intern to CIO.</td><td width="50%" valign="top"><img src="img/catalogue-en.webp" alt="The catalogue"><br><b>The catalogue</b><br>Search by error, product or symptom.</td></tr>
</table>

## From intern to CIO

193 tickets across eleven roles. From the architect up there is no console: you get a case file, ask the people involved, choose between options with a cost and a risk, and defend your decision in writing.

| Level | Role | Tickets | Try this one |
|:---:|---|:---:|---|
| 0 | **IT support intern** | 6 | [Monday: the new starter's account is not ready](https://sysadmindesks.com/tickets/starter-desk-ready?lang=en) |
| 1 | **Helpdesk Tier 1** | 14 | [The reception printer queue that will not empty](https://sysadmindesks.com/en/tickets/print-queue) |
| 2 | **Helpdesk Lead / Tier 2** | 21 | [Abroad and locked out of Microsoft 365](https://sysadmindesks.com/tickets/ca-blocked?lang=en) |
| 3 | **Sysadmin Jr.** | 40 | [Floor 3: the new laptops get no IP address](https://sysadmindesks.com/tickets/dhcp-scope-full?lang=en) |
| 4 | **SysAdmin** | 51 | [ESXi host 'not responding' in vCenter](https://sysadmindesks.com/en/tickets/esxi-not-responding) |
| 5 | **Infra / Cloud engineer** | 25 | [The Azure bill has shot up this month](https://sysadmindesks.com/tickets/azure-bill-spike?lang=en) |
| 6 | **DevOps / SRE** | 7 | [The pod is in CrashLoopBackOff after the release](https://sysadmindesks.com/tickets/k8s-crashloop?lang=en) |
| 7 | **Architect** | 11 | [ERP with a 4 h RTO and a 15 min RPO: design the recovery](https://sysadmindesks.com/tickets/dr-erp-rto?lang=en) |
| 8 | **IT manager** | 7 | [Mail is down: you lead the major incident](https://sysadmindesks.com/tickets/major-incident-mail?lang=en) |
| 9 | **IT director** | 6 | [A 15 % cut in the IT budget](https://sysadmindesks.com/tickets/budget-cut-15?lang=en) |
| 10 | **CIO** | 5 | [Ransomware at a site: the decision and what the Board is told](https://sysadmindesks.com/tickets/ransomware-board?lang=en) |

## What you can practise

| Technology | Includes | Tickets |
|---|---|:---:|
| [Active Directory](https://sysadmindesks.com/tickets/active-directory?lang=en) | Lockouts, replication, Kerberos, Entra Connect | 10 |
| [Windows and Windows Server](https://sysadmindesks.com/tickets/windows-server?lang=en) | DNS, DHCP, GPO, NTFS, IIS, PowerShell | 30 |
| [Microsoft 365 and Entra ID](https://sysadmindesks.com/tickets/microsoft-365?lang=en) | Exchange Online, Teams, Conditional Access, SSO, PIM | 18 |
| [Intune and endpoint security](https://sysadmindesks.com/tickets/intune-endpoint?lang=en) | BitLocker, MECM, Jamf, EPM, Android and iPhone, Defender | 14 |
| [Linux and DevOps](https://sysadmindesks.com/tickets/linux-devops?lang=en) | RHEL, Ubuntu, Nginx, Docker, Kubernetes, Terraform, Ansible | 24 |
| [Virtualisation, backup and databases](https://sysadmindesks.com/tickets/virtualisation-backup-databases?lang=en) | VMware, Hyper-V, Citrix, Veeam, SQL Server, MySQL | 18 |
| [Networking and monitoring](https://sysadmindesks.com/tickets/networking?lang=en) | Cisco, Aruba, FortiGate, pfSense, MikroTik, Zabbix, Grafana | 33 |
| [Hardware, servers and RMA](https://sysadmindesks.com/tickets/hardware-servers?lang=en) | iDRAC, UPS, tape, RMA, asset intake | 17 |
| [Architecture and decision cases](https://sysadmindesks.com/tickets/architecture?lang=en) | DR, high availability, cloud or on-premises | 11 |
| [IT and service management](https://sysadmindesks.com/tickets/management?lang=en) | SLAs, contracts, major incidents, changes | 7 |
| [IT leadership and CIO](https://sysadmindesks.com/tickets/leadership?lang=en) | Budget, ISO 27001, ERP, ransomware at Board level | 11 |

Consoles: PowerShell and cmd, Bash, Cisco IOS, HP ProCurve, MikroTik RouterOS, Dell racadm and IBM i.

## Questions

<details>
<summary><b>Is it really free?</b></summary>
<br>

Yes. The first ticket needs no account; the rest need a free one, with email or Google. No paid plans and no advertising.
</details>

<details>
<summary><b>Do I need to install anything or build a lab?</b></summary>
<br>

No. It runs in the browser, on a computer, tablet or phone. Devices, users and data are simulated.
</details>

<details>
<summary><b>Does it count as work experience?</b></summary>
<br>

No, and we say so. It is practice: a safe place to make the mistakes before a real user is waiting.
</details>

<details>
<summary><b>Can my team use it?</b></summary>
<br>

Yes. There are custom tickets and an onboarding path by role, priced to fit. See [SysAdmin Desks for IT teams](https://sysadmindesks.com/equipos?lang=en).
</details>

<details>
<summary><b>Where is the source code?</b></summary>
<br>

It is private. This repository only presents the project.
</details>

## Watch and follow

Many tickets are also on video: the problem first and the solution later, so you can try it before you see it.

[YouTube (English)](https://www.youtube.com/@sysadmindesks_en) · [YouTube (Español)](https://www.youtube.com/@sysadmindesks) · [TikTok](https://www.tiktok.com/@sysadmindesks) · [LinkedIn](https://www.linkedin.com/in/igonzalez93)

---

<p align="center">
  <b>Your first ticket is waiting: an account that locks every morning.</b><br><br>
  <a href="https://sysadmindesks.com/?lang=en#/desk/ad-lockout"><img src="https://img.shields.io/badge/Start_now-sysadmindesks.com-43c08f?style=for-the-badge&labelColor=0e1714" alt="Start now at sysadmindesks.com"></a>
</p>

<p align="center"><sub>© 2026 Iñigo González García. All rights reserved. <a href="https://sysadmindesks.com/legal?lang=en">Legal notice</a> · <a href="https://sysadmindesks.com/privacy?lang=en">Privacy</a></sub></p>
<p align="center"><sub>Contoso, its people and its data are fictional. An independent project: product names belong to their owners.</sub></p>
