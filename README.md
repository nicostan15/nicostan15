# Nicholas Stanescu

Third-year Applied Computer Science student at HOGENT, specializing in network and system administration. Incoming intern at Deloitte. I like breaking things to understand how they work, which is basically how I ended up in cybersecurity.

**[Portfolio](https://nicostan15.github.io)** · [LinkedIn](https://www.linkedin.com/in/nicholas-c-stanescu/) · [Email](mailto:nicholas.c.stanescu@gmail.com)

## Projects

### Infrastructure Automation with Ansible, Jenkins, Docker and Kubernetes
*Sep 2026 – present · individual*

A virtual network built with Vagrant and configured with Ansible: a VyOS router, DNS, an HTTPS web server, a database and a Jenkins server. Jenkins runs in Docker and builds, tests and deploys a web application over SSH. In a later lab I deployed applications on a Kubernetes cluster.

Private repository because of school rules. Happy to walk you through it.

### [Proxmox Homelab](https://github.com/nicostan15/homelab)
*Jun 2026 – present · personal*

My home server turned security lab: Wazuh SIEM on every machine, a honeypot posing as a NAS, automatic IP blocking, weekly vulnerability scans and daily backups. My own scanner once registered itself in my SIEM, so that's fixed now.

### [Automated Windows Server Infrastructure with SQL Server High Availability](https://github.com/nicostan15/Windows-Server-II-portofolio)
*Sep 2026 – Dec 2026*

One `vagrant up` builds a Windows Server 2025 domain with Active Directory, DNS, DHCP and a certificate authority. On top of it runs a two-node SQL Server Always On cluster that kept working, without losing data, when I shut down one server at a time.

### DevOps Infrastructure as Code with Ansible, Jenkins and Monitoring
*Sep 2026 – Dec 2026 · team of four*

Automated test and cloud environments for a .NET application, with Jenkins for building, testing and deploying. I worked mainly on the Ansible roles, the monitoring with Prometheus, Grafana and Loki, and the security of the setup.

Private repository because of school rules. Happy to walk you through it.

### Cybersecurity & Exploitation: HoGent NPE
*Apr 2026 – Jun 2026 · with a classmate*

Two critical remote code execution vulnerabilities, reproduced in an isolated lab: [Langflow (CVE-2026-33017)](https://github.com/Jorrit-VM/CVE-2026-33017) and [Cacti (CVE-2022-46169)](https://github.com/nicostan15/CVE-2022-46169). Both include the steps to reproduce and how to defend against it.

### [System Engineering Project](https://github.com/nicostan15/system-engineering-project)
*Sep 2025 – Dec 2025 · group project*

A full IT infrastructure from the ground up: a segmented Cisco network with VLANs and least-privilege access lists, redundant Active Directory with DHCP failover, NetBox filled through its API, and WordPress on Docker behind a reverse proxy.

### Alhambra Dice Game
*Feb 2025 – Jun 2025 · group project*

A digital version of the board game in Java, with separate layers for the interface, game logic and data, a MySQL database and JUnit tests.

## What I work with

- **Systems and networking:** Linux, Windows Server, Active Directory, Cisco IOS, Proxmox
- **Automation:** Ansible, Vagrant, Docker, Kubernetes, Jenkins, Bash, PowerShell
- **Security:** Wazuh, Burp Suite, Wireshark, Nmap, Kali Linux
- **Code:** Python, Java, JavaScript, SQL
