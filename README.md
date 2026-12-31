# Cowrie Honeypot + Wazuh SIEM Integration (SOC & Detection Engineering)

A **Blue Team, SOC, and Detection Engineering** project integrating a Dockerized SSH/Telnet Honeypot (**Cowrie**) with **Wazuh SIEM**. This lab captures real-time intrusion attempts, collects attacker TTPs (*Tactics, Techniques, and Procedures*) in JSON format, and translates raw telemetry into structured security alerts mapped to the **MITRE ATT&CK** framework.

---

## Lab Architecture

```text
[Attacker / Simulation] ──(SSH / Port 2222)──▶ [Cowrie Honeypot Container]
                                                          │
                                             (writes cowrie.json in real time)
                                                          ▼
[Wazuh Dashboard] ◀──(XML Rules + MITRE)── [Wazuh Manager & Indexer]
```

* **Deception Layer (Cowrie):** Simulated Linux server (`srv-empresa-01`) configured with strict authentication (`userdb.txt`) and decoy credential artifacts (`senhas_banco.txt`).
* **Log Ingestion (`logcollector`):** Continuous real-time ingestion of `cowrie.json` mounted in read-only mode (`:ro`) for log integrity.
* **Detection Engineering (`local_rules.xml`):** Custom parent-child XML ruleset (IDs `100100`–`100103`) with severity escalation and MITRE ATT&CK correlation.

---

## Detection Engineering Ruleset

Rules were designed using a **Parent-Child hierarchy** (`<if_sid>`) to optimize `wazuh-analysisd` processing and classify each stage of the **Cyber Kill Chain**:

| Rule ID | Level | Monitored Event | MITRE ATT&CK Tactic & Technique | Description |
| :--- | :---: | :--- | :--- | :--- |
| **100100** | 3 | `cowrie.*` | — | Parent rule for grouping and JSON decoding of Cowrie telemetry |
| **100101** | 7 | `cowrie.login.failed` | **Credential Access** — `T1110` (*Brute Force*) | Detects failed authentication attempts and extracts tested usernames/passwords |
| **100102** | 10 | `cowrie.login.success` | **Initial Access / Persistence** — `T1078` (*Valid Accounts*) | Critical alert triggered when an attacker authenticates into the decoy host |
| **100103** | 12 | `cowrie.command.input` | **Execution** — `T1059` (*Command & Scripting Interpreter*) | Captures and alerts in real time on every post-exploitation command executed |

---

## Purple Team Validation & Evidence

### 1. Kill Chain Attack Simulation
Simulated brute-force attempts followed by successful authentication and enumeration of decoy sensitive files (`cat senhas_banco.txt`, `whoami`, `pwd`) inside the honeypot:

![SSH Attack Simulation](images/simulacao-ataque-ssh.png)

### 2. Real-Time Detection in Wazuh (Threat Hunting)
Custom alerts (`100101`, `100102`, and `100103`) triggered within seconds of terminal execution, displaying extracted dynamic fields:

![Threat Hunting Events](images/threat-hunting-events.png)

### 3. MITRE ATT&CK Framework Correlation
Automated mapping of attacker tactics (*Execution*, *Credential Access*, *Initial Access*) and techniques observed during the intrusion:

![MITRE ATT&CK Dashboard](images/mitre-dashboard.png)

![MITRE ATT&CK Framework](images/mitre-framework.png)

![MITRE ATT&CK Events](images/mitre-events.png)

---

## Repository Structure

* `local_rules.xml`: Custom XML detection rules with dynamic JSON field extraction and MITRE ATT&CK tags.
* `wazuh_manager.conf`: Manager `logcollector` configuration (`<localfile>`) for JSON log ingestion.
* `docker-compose.yml`: Wazuh Single-Node deployment with read-only log volume mounts.
* `images/`: Visual evidence from intrusion simulation and SIEM detection dashboards.

## How to Reproduce

1. Ensure the base [Cowrie Honeypot Lab](https://github.com) is running and writing JSON logs to `C:/honeypot-cowrie/var/log/cowrie/cowrie.json`.
2. Configure the WSL 2 virtual memory requirement for OpenSearch:
   ```powershell
   wsl -d docker-desktop sysctl -w vm.max_map_count=262144
   ```
3. Place `docker-compose.yml`, `local_rules.xml`, and `wazuh_manager.conf` into your Wazuh `single-node` deployment directory and launch the stack with `docker compose up -d`.
