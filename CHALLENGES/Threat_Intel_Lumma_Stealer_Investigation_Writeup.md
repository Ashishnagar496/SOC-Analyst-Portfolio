# Gathering Threat Intel to Support Incident Response — LummaStealer Investigation

## Scenario

On your first shift, you was greeted by an internal alert on the SOC dashboard titled **"Unusual VPN login of susan.martin@probablyfine.thm from 37.19.201.132 (Singapore)."**

The SOC handover notes did mention that Susan from Marketing is in Singapore, attending a security vendor conference — so it's probably just fine. But SOC procedure requires verifying each IP in the threat intel platform **TryDetectThis** before closing out an alert.

---

## Section 1: Unusual Login

### Q1: What is the ASN number related to the IP?

For this, I copied the IP given in the introduction, `37.19.201.132`, and then pasted it in for checking the IP reputation in the static site lab.

I got the ASN number related to the IP `37.19.201.132`.

### Q2: Which service is offered from this IP?

I got this answer from the introduction text — this IP is used for providing the VPN service.

### Security Check Tool

Here the scenario shifts: your teammates reached out to Susan, and she confirmed she did **not** log in to the company VPN. She also mentioned that while using a public Wi-Fi hotspot at a cafe, she was suddenly prompted to install a "security check" tool, which she did. Host telemetry then revealed a suspicious binary with the hash:

```
b8e02f2bc0ffb42e8cf28e37a26d8d825f639079bf6d948f8debab6440ee5630
```

### Q3: What is the filename of the file related to the hash?

For this, I just copied the hash given in the introduction and pasted it into the file analysis field, then clicked **Analyze the file**.

This hash is flagged by **57 out of 76** vendors as malicious, and we also got the filename in the second line: `zY9sqWs.exe`.

### Q4: What is the threat signature that Microsoft assigned to the file?

In the file analysis result, under the vendor analysis section in the last part of the analysis result, we get a vendor analysis list with detection names corresponding to each vendor. For the Microsoft vendor, the detection name is:

```
Trojan:Win32/LummaStealer.PM!MTB
```

---

## Section 2: Further Analysis

### Q5: One of the contacted domains is part of a large malicious infrastructure cluster. Based on its HTTPS certificate, how many domains are linked to the same campaign?

In the same file analysis result, under the **File Communication Behavior → Contacted Domains** section, there were three domains flagged as malicious by 16, 17, and 13 vendors out of 93:

```
gadgethgfub.icu      16/93
hardswarehub.today   17/93
joyfulhezart.tech    13/93
```

Of these, `hardswarehub.today` had the most vendor detections, so I checked it first in the IP/URL lookup section by typing `hardswarehub.today`. However, that domain's HTTPS certificate did not return alternative names of significance.

I then inspected the second domain, `gadgethgfub.icu`, and this time, under its **HTTPS Certificate → Alternative Names** section, I got a long list of related domains, including entries like:

```
raterevelance.cyou
realitydefenyb.cyou
rehfreshingdrinks.cyou
...
gadgethgfub.icu
...
3xc1aimbl0w.sbs
3xp3cts1aim.sbs
...
wrigglesight.sbs
```

*(Full list of alternative names retrieved from the certificate — see raw notes.)*

These came out to a total of **151** alternate name domains. To count them, I pasted the list into Notepad and used the numbered list option — pasting into ChatGPT for a count would also work.

**Answer:** `151` domains.

### Q6: The file matches one of the YARA rules made by "kevoreilly." What line is present in the rule's "condition" field?

For this, I went back to the malicious file analysis section, and in the **Detection and Reports → YARA Rules** section, there was a link to the rule file. Opening it, the condition field contained:

```
uint16(0) == 0x5a4d and any of them
```

For the next set of questions, we have to reference the report named: **"Behind the Curtain: How Lumma Affiliates Operate."**

### Q7: Which team did the author of the malware start collaborating with in early 2024?

For this, I went to the link of the report given in the report section, and found this line:

> "Of note, in early 2024, Lumma began collaborating with the GhostSocks team, a residential proxy plugin, enabling affiliates to create SOCKS5 proxies from infected bots, as announced via Lumma's official channel."

**Answer:** They began collaborating with the **GhostSocks** team.

### Q8: A Mexican-based affiliate related to the malware family also uses other infostealers. Which mentioned infostealer targets Android systems?

To find this in the report, I searched for "Android" and found:

> "Windows-based infostealer, along with medium-confidence evidence suggesting the use of CraxsRAT, an Android-based RAT, based on Telegram profile images likely tied to the affiliate."

The stealer mentioned that targets Android systems is **CraxsRAT**.

**Answer:** `CraxsRAT`

### Q9: The report states that the affiliates behind the malware use the services of AnonRDP. Which MITRE ATT&CK sub-technique does this align with?

This is the text I found in the report mentioning AnonRDP:

> "Hosting Providers — While Lumma supplies core C2 infrastructure through its MaaS offering, its affiliates rely on separate hosting providers likely aimed at supporting phishing efforts, payload deployment, and other malicious activity. Many of the hosting providers linked to the analyzed Lumma affiliates appear legitimate, but some stood out for seemingly catering directly to cybercriminals and enabling malicious activity, including **AnonRDP**, Bulletproof Hosting, and Hostcay, which have been used by the Lumma affiliate linked to the build ID re0gvc."

I searched for what AnonRDP actually is:

> "AnonRDP is a hosting provider that sells anonymous Remote Desktop Protocol (RDP) servers, Virtual Private Servers (VPS), dedicated servers, and bulletproof web hosting."

In Appendix C of the report, under attack techniques, the use of AnonRDP is listed as:

| MITRE ATT&CK Technique | ID |
|---|---|
| **Resource Development:** Acquire Infrastructure: Virtual Private Server | `T1583.003` |

**Answer:** `T1583.003`

---

## Summary

| # | Finding |
|---|---------|
| Suspicious VPN login IP | `37.19.201.132` (Singapore, VPN service provider) |
| Confirmed status | Login not performed by Susan — compromise via fake "security check" tool |
| Malicious binary | `zY9sqWs.exe` (hash flagged by 57/76 vendors) |
| Microsoft detection | `Trojan:Win32/LummaStealer.PM!MTB` |
| Infrastructure cluster size (via HTTPS cert SANs) | 151 linked domains |
| YARA rule (kevoreilly) condition | `uint16(0) == 0x5a4d and any of them` |
| Malware family | LummaStealer (Malware-as-a-Service) |
| New 2024 collaboration | GhostSocks team (residential proxy / SOCKS5) |
| Secondary infostealer (Android) | CraxsRAT |
| Hosting provider used by affiliate | AnonRDP → MITRE `T1583.003` (Acquire Infrastructure: VPS) |
