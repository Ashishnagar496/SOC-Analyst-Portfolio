# Azure Honeypot Threat Monitoring with Microsoft Sentinel

An Azure-based cloud honeypot lab that exposes a Windows VM to the internet, collects Windows Security Event logs (`SecurityEvent`) in Microsoft Sentinel via Azure Monitor Agent (AMA), maps attacker IPs geographically using a Sentinel Watchlist and Workbook, detects authentication attacks with KQL analytics rules, and automates IP reputation enrichment using AbuseIPDB and Azure Logic Apps.

## Architecture

```text
Internet Traffic
      │
      ▼
Windows 10 Honeypot VM (Open NSG + Firewall Disabled)
      │
      ▼
Azure Monitor Agent (AMA) / Data Collection Rule
      │
      ▼
Log Analytics Workspace (SecurityEvent table)
      │
      ▼
Microsoft Sentinel
 ├── Watchlist + Workbook Map (GeoIP lookup via ipv4_lookup)
 ├── Scheduled KQL Analytics Rules (Event ID 4625)
 └── Logic App Playbook ──► AbuseIPDB API v2 ──► Incident Comment
```

## Components

- **Azure Virtual Network & Resource Group** – Isolated lab environment.
- **Windows 10 Enterprise VM (`Standard_B2ats_v2`)** – Honeypot with an allow-all inbound NSG rule and Windows Defender Firewall disabled across Domain, Private, and Public profiles.
- **Azure Monitor Agent (AMA)** – Ingests `SecurityEvent` logs through the **Windows Security Events via AMA** Data Collection Rule.
- **Log Analytics Workspace & Microsoft Sentinel** – Central SIEM for querying, alerting, and incident management.
- **Sentinel Watchlist & Workbook** – Enriches failed logon IPs (`EventID == 4625`) with city, country, latitude, and longitude using `geoip-sentinel-watchlist.csv` and visualizes them in `map.json`.
- **Azure Logic Apps + AbuseIPDB API v2** – Automates IP reputation lookups and posts an HTML summary table back to the Sentinel incident as a comment.

## Lab Setup Summary

1. Create a Resource Group and Virtual Network in Azure.
2. Deploy a Windows 10 Enterprise VM (22H2, `Standard_B2ats_v2`).
3. Configure the VM's Network Security Group (NSG) to allow inbound traffic for honeypot exposure.
4. Connect over RDP and disable Windows Defender Firewall (Domain, Private, Public profiles).
5. Create a Log Analytics Workspace and enable Microsoft Sentinel on it.
6. Install the **Windows Security Events** solution from the Content hub and configure the **Windows Security Events via AMA** data connector.
7. Upload `geoip-sentinel-watchlist.csv` as a Sentinel Watchlist (`SearchKey`: `network`) and import `map.json` into a Sentinel Workbook using the Advanced Editor.
8. Create scheduled KQL analytics rules (see below) with `IP` → `Address` → `IpAddress` entity mapping and incident creation enabled.
9. Create an AbuseIPDB account and API key, then deploy a Logic App playbook triggered on Sentinel incidents to query `https://api.abuseipdb.com/api/v2/check` (`maxAgeInDays=90`) and post the parsed results back as an incident comment.
10. Grant Logic Apps playbook permissions on the resource group and verify end-to-end execution from an incident's run history.

## KQL Detection Rules (Event ID `4625`)

All rules run on a **2-minute** schedule with a **1-day** lookback and map `IpAddress` to the `IP` entity (`Address`).

### 1. Brute Force Detection
Detects repeated failed logins against the same account from a single IP within 5 minutes.
```kql
SecurityEvent
| where EventID == 4625
| summarize FailedAttempts = count() by IpAddress, TargetAccount, Computer, bin(TimeGenerated, 5m)
| where FailedAttempts >= 10
```

### 2. Password Spraying
Detects a single IP targeting 5 or more distinct accounts within 10 minutes.
```kql
SecurityEvent
| where EventID == 4625
| summarize TargetedAccounts = dcount(TargetAccount), AccountList = make_set(TargetAccount, 20) by IpAddress, bin(TimeGenerated, 10m)
| where TargetedAccounts >= 5
```

### 3. Distributed Brute Force
Detects 5 or more unique source IPs targeting the same account within 15 minutes.
```kql
SecurityEvent
| where EventID == 4625
| summarize UniqueIPs = dcount(IpAddress), SourceIPs = make_set(IpAddress, 20) by TargetAccount, bin(TimeGenerated, 15m)
| where UniqueIPs >= 5
```

## Geolocation Workbook (`map.json`)

The workbook uses `ipv4_lookup()` against the uploaded GeoIP watchlist (`16,119` CIDR blocks in `geoip-sentinel-watchlist.csv`) to plot failed login attempts (`EventID == 4625`) on a `greenRed` heatmap using `LatLong` coordinates.

> **Note:** `map.json` references `_GetWatchlist("geolocation")`. Set your Sentinel Watchlist alias to `geolocation` and `SearchKey` to `network`.

## Observed Lab Results (24 Hours)

- **33.1k+** failed logon / security events collected
- **1.79k** unique source IP addresses
- **62** countries represented

> **Analytical Note:** Geolocation and IP reputation scores are indicators, not proof of intent. Hosting/cloud provider IPs or low/unknown AbuseIPDB scores should be correlated with event volume, targeted accounts, and behavior before classifying an IP as malicious.

## Repository Files

- `sentinel_project_final.pdf` – Full step-by-step lab documentation.
- `map.json` – Microsoft Sentinel Workbook visualization definition (KQL map tile).
- `geoip-sentinel-watchlist.csv` – Summarized IPv4 CIDR-to-location dataset (`network,countryname,cityname,latitude,longitude`).

## Disclaimer

This project is strictly for educational and defensive security learning in an isolated Azure lab environment. Never expose production systems or real credentials to the internet. Keep all API keys and personal identifiers out of public repositories.
