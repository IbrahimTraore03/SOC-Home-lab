# SOC-hemmalabb – Wazuh, Sysmon & Kali

## Sammanfattning
Ett eget mini-SOC där jag tränar på det en SOC-analytiker gör: Kali angriper en Windows-maskin, loggarna samlas i Wazuh (SIEM) och attackerna upptäcks, utreds och dokumenteras.

**Det här har jag gjort hittills**
- Byggt ett isolerat labb i VMware med en Wazuh-server, en Windows 11-klient med Sysmon och en Kali-maskin som angripare.
- Portskannat Windows-maskinen med Nmap (MITRE ATT&CK T1046). Attacken syntes inte alls från början. Jag felsökte hela kedjan, från Windows loggning via Wazuh-agentens filter till sökningen i Wazuh, tills händelserna kom fram.
- Skrivit en egen detektionsregel, [100100](detections/100100-portscan.xml), som gör om över 2 000 brandväggshändelser till ett enda larm på nivå 10.
- Dokumenterat allt med tidslinje, felsökning och lärdomar i [scenariorapporten](scenarios/01-portskanning/README.md).

![Larm från egen regel 100100](scenarios/01-portskanning/larm-100100.png)

## Arkitektur
Tre VM:ar i ett isolerat host-only-nät (VMnet2, 10.10.10.0/24) i VMware Workstation Pro.

| Maskin | Roll | IP |
|---|---|---|
| Värddator | Webbläsare till dashboarden | 10.10.10.1 |
| wazuh-server | SIEM (Ubuntu 24.04 + Wazuh 4.14) | 10.10.10.10 |
| Windows 11 | Offer (Sysmon + Wazuh-agent) | 10.10.10.20 |
| Kali | Angripare | 10.10.10.30 |

## Verktyg
VMware Workstation Pro, Wazuh, Sysmon, Kali Linux, Nmap, Atomic Red Team.

## Status
- [x] Fas 1 – Förberedelser
- [x] Fas 2 – SIEM-servern ([setup/01-wazuh-server.md](setup/01-wazuh-server.md))
- [x] Fas 3 – Windows-maskinen ([setup/02-windows-sysmon-agent.md](setup/02-windows-sysmon-agent.md))
- [x] Fas 4 – Kali ([setup/03-kali.md](setup/03-kali.md))
- [ ] Fas 5 – Attackera och upptäck
  - [x] Scenario 1 – Portskanning ([rapport](scenarios/01-portskanning/README.md), egen regel [100100](detections/100100-portscan.xml))
  - [ ] Scenario 2 – Brute force mot inloggningen (nästa)
- [ ] Fas 6 – Dokumentation

## Anteckningar för nästa körning

Starta labbet i ordningen wazuh-server, Windows11-victim, Kali-attacker och vänta ett par minuter efter servern. Utgångslägen är windows-baseline-v3 och wazuh-rule-portscan.

Wazuh-servern har visat varningar om att processorn inte fick CPU-tid (rcu_preempt stalls) när alla tre VM:ar körs samtidigt. Om det händer igen stänger jag av side channel mitigations för servern.
