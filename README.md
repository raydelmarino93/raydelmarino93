# Hi, I'm Raydel 👋

IT student at **Keiser University** (Cybersecurity and Networking double concentration, graduating April 2029). I learn by building: I design, attack and defend infrastructure in a home lab and document it the way it would be documented at work.

🌎 Bilingual: English and Spanish

## 🔭 Featured project: [Bayside Enterprise Lab](https://github.com/raydelmarino93/bayside-enterprise-lab)

A fictional small-business network that I designed, built, attacked and defended on one Hyper-V host, then connected to Microsoft Azure.

| Phase | What it covers | Status |
|---|---|---|
| 1 · Network and identity | OPNsense firewall, one VLAN per role, Active Directory, DNS, DHCP relay, Group Policy, backups | ✅ |
| 3 · Detection and response | Wazuh + Sysmon, Suricata, Security Onion, an 11-technique attack campaign mapped to MITRE ATT&CK | ✅ |
| 4 · Hybrid cloud | Microsoft Entra ID, Entra Cloud Sync, Azure Arc, Microsoft Sentinel | ✅ |
| 2 · Automation | Rebuilding parts of the lab from scripts | ⏸ planned |

Highlights:
- Ran 11 attack techniques from an isolated Kali VM and measured what each layer saw: endpoint, network and cloud. → [attack coverage](https://github.com/raydelmarino93/bayside-enterprise-lab/blob/main/projects/attack-coverage.md)
- Addressed 8 detection gaps with new Wazuh and Sentinel rules, each re-tested with the attack and a negative control. For example, a decoy service account turns Kerberoasting into one high-severity alert. → [sample rules](https://github.com/raydelmarino93/bayside-enterprise-lab/blob/main/projects/03-detection-and-response.md#sample-detection-logic)
- Documented 63 real problems with root cause and fix. For example, an "isolated" VLAN was receiving my home network's device inventory through the gateway's mDNS proxy; I found it with a packet capture and fixed it.

## 🧰 Tools I've used hands-on

- **Networking:** VLANs (802.1Q) · OPNsense · UniFi · DHCP relay · DNS · WireGuard · packet capture
- **Systems and identity:** Windows Server · Active Directory · Group Policy · Hyper-V · Windows 11 · Ubuntu Linux
- **Security operations:** Wazuh · Sysmon · Microsoft Defender · Suricata · Security Onion (Zeek) · Microsoft Sentinel (KQL) · Atomic Red Team · MITRE ATT&CK · gitleaks
- **Cloud:** Microsoft Entra ID · Entra Cloud Sync · Azure Arc · Azure Monitor Agent
- **Scripting:** PowerShell · Bash

## 📫 Contact

Open to **internships and entry-level roles** in security operations (SOC), systems and network administration, and security engineering.
[LinkedIn](https://www.linkedin.com/in/raydel-marino-abb8521a1)
