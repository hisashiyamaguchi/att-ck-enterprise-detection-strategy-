# MITRE ATT&CK v19.2 — Enterprise Detection Strategy Descriptions

Copy-paste source for Anomali Security Data Lake **AI Prompt → Generate AQL**.

Every Enterprise technique and sub-technique in ATT&CK v19.2, with its Detection Strategy (`DET####`) and each analytic (`AN####`) description reproduced verbatim from attack.mitre.org.

- **Techniques / sub-techniques:** 697
- **Analytic descriptions:** 1745
- **Tactics:** 15 (note: TA0005 was renamed *Defense Evasion → Stealth*, and **TA0112 Defense Impairment** is new in v19)
- **Retrieved:** 18 August 2026, ATT&CK content v19.2

Each technique is listed once, under the first tactic it appears in. The `Also in:` line shows its other tactics. Paste the contents of a `text` block straight into the AI Prompt field.

---

## Contents

- **Reconnaissance** (TA0043) — 46 techniques, 46 analytics
- **Resource Development** (TA0042) — 50 techniques, 50 analytics
- **Initial Access** (TA0001) — 22 techniques, 86 analytics
- **Execution** (TA0002) — 64 techniques, 125 analytics
- **Persistence** (TA0003) — 100 techniques, 213 analytics
- **Privilege Escalation** (TA0004) — 31 techniques, 49 analytics
- **Stealth (formerly Defense Evasion)** (TA0005) — 101 techniques, 262 analytics
- **Defense Impairment** (TA0112) — 38 techniques, 70 analytics
- **Credential Access** (TA0006) — 57 techniques, 172 analytics
- **Discovery** (TA0007) — 43 techniques, 155 analytics
- **Lateral Movement** (TA0008) — 21 techniques, 61 analytics
- **Collection** (TA0009) — 31 techniques, 86 analytics
- **Command and Control** (TA0011) — 41 techniques, 170 analytics
- **Exfiltration** (TA0010) — 19 techniques, 70 analytics
- **Impact** (TA0040) — 33 techniques, 130 analytics

---


# Reconnaissance (TA0043)

### T1589 — Gather Victim Identity Information
`DET0841 / AN1973` · Platforms: PRE · Log sources: Network Traffic Content (DC0085)

```text
Monitor for suspicious network traffic that could be indicative of probing for user information, such as large/iterative quantities of authentication requests originating from a single source (especially if the source is known to be associated with an adversary/botnet). Analyzing web metadata may also reveal artifacts that can be attributed to potentially malicious activity, such as referer or user-agent string HTTP/S fields.
```

### T1589.001 — Credentials
`DET0813 / AN1945` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1589.002 — Email Addresses
`DET0814 / AN1946` · Platforms: PRE · Log sources: Network Traffic Content (DC0085)

```text
Monitor for suspicious network traffic that could be indicative of probing for email addresses and/or usernames, such as large/iterative quantities of authentication requests originating from a single source (especially if the source is known to be associated with an adversary/botnet). Analyzing web metadata may also reveal artifacts that can be attributed to potentially malicious activity, such as referer or user-agent string HTTP/S fields.
```

### T1589.003 — Employee Names
`DET0857 / AN1989` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1590 — Gather Victim Network Information
`DET0869 / AN2001` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1590.001 — Domain Properties
`DET0847 / AN1979` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1590.002 — DNS
`DET0843 / AN1975` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1590.003 — Network Trust Dependencies
`DET0828 / AN1960` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1590.004 — Network Topology
`DET0819 / AN1951` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1590.005 — IP Addresses
`DET0815 / AN1947` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1590.006 — Network Security Appliances
`DET0889 / AN2021` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1591 — Gather Victim Org Information
`DET0890 / AN2022` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1591.001 — Determine Physical Locations
`DET0806 / AN1938` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1591.002 — Business Relationships
`DET0855 / AN1987` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1591.003 — Identify Business Tempo
`DET0849 / AN1981` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1591.004 — Identify Roles
`DET0807 / AN1939` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1592 — Gather Victim Host Information
`DET0826 / AN1958` · Platforms: PRE · Log sources: Response Content (DC0104)

```text
Internet scanners may be used to look for patterns associated with malicious content designed to collect host information from visitors.
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1592.001 — Hardware
`DET0887 / AN2019` · Platforms: PRE · Log sources: Response Content (DC0104)

```text
Internet scanners may be used to look for patterns associated with malicious content designed to collect host hardware information from visitors.
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1592.002 — Software
`DET0888 / AN2020` · Platforms: PRE · Log sources: Response Content (DC0104)

```text
Internet scanners may be used to look for patterns associated with malicious content designed to collect host software information from visitors.
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1592.003 — Firmware
`DET0818 / AN1950` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1592.004 — Client Configurations
`DET0820 / AN1952` · Platforms: PRE · Log sources: Response Content (DC0104)

```text
Internet scanners may be used to look for patterns associated with malicious content designed to collect client configuration information from visitors.
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1593 — Search Open Websites/Domains
`DET0856 / AN1988` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1593.001 — Social Media
`DET0812 / AN1944` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1593.002 — Search Engines
`DET0811 / AN1943` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1593.003 — Code Repositories
`DET0805 / AN1937` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1594 — Search Victim-Owned Websites
`DET0810 / AN1942` · Platforms: PRE · Log sources: Application Log Content (DC0038)

```text
Monitor for suspicious network traffic that could be indicative of adversary reconnaissance, such as rapid successions of requests indicative of web crawling and/or large quantities of requests originating from a single source (especially if the source is known to be associated with an adversary). Analyzing web metadata may also reveal artifacts that can be attributed to potentially malicious activity, such as referer or user-agent string HTTP/S fields.
```

### T1595 — Active Scanning
`DET0830 / AN1962` · Platforms: PRE · Log sources: Network Traffic Flow (DC0078), Network Traffic Content (DC0085)

```text
Monitor network data for uncommon data flows. Processes utilizing the network that do not normally have network communication or have never been seen before are suspicious.
Monitor and analyze traffic patterns and packet inspection associated to protocol(s) that do not follow the expected protocol standards and traffic flows (e.g extraneous packets that do not belong to established flows, gratuitous or anomalous traffic patterns, anomalous syntax, or structure). Consider correlation with process monitoring and command line to detect anomalous processes execution and command line arguments associated to traffic patterns (e.g. monitor anomalies in use of files that do not normally initiate connections for respective protocol(s)).
```

### T1595.001 — Scanning IP Blocks
`DET0817 / AN1949` · Platforms: PRE · Log sources: Network Traffic Content (DC0085), Network Traffic Flow (DC0078)

```text
Monitoring the content of network traffic can help detect patterns associated with active scanning activities. This can include identifying repeated connection attempts, unusual scanning behaviors, or probing activity targeting multiple IP addresses across a network.
Monitor network data for uncommon data flows. Processes utilizing the network that do not normally have network communication or have never been seen before are suspicious.
```

### T1595.002 — Vulnerability Scanning
`DET0867 / AN1999` · Platforms: PRE · Log sources: Network Traffic Content (DC0085), Network Traffic Flow (DC0078)

```text
Monitor and analyze traffic patterns and packet inspection associated to protocol(s) that do not follow the expected protocol standards and traffic flows (e.g extraneous packets that do not belong to established flows, gratuitous or anomalous traffic patterns, anomalous syntax, or structure). Consider correlation with process monitoring and command line to detect anomalous processes execution and command line arguments associated to traffic patterns (e.g. monitor anomalies in use of files that do not normally initiate connections for respective protocol(s)).
Monitor network data for uncommon data flows. Processes utilizing the network that do not normally have network communication or have never been seen before are suspicious.
```

### T1595.003 — Wordlist Scanning
`DET0868 / AN2000` · Platforms: PRE · Log sources: Network Traffic Content (DC0085)

```text
Monitor for suspicious network traffic that could be indicative of scanning, such as large quantities originating from a single source (especially if the source is known to be associated with an adversary/botnet).
```

### T1596 — Search Open Technical Databases
`DET0860 / AN1992` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1596.001 — DNS/Passive DNS
`DET0877 / AN2009` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1596.002 — WHOIS
`DET0832 / AN1964` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1596.003 — Digital Certificates
`DET0831 / AN1963` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1596.004 — CDNs
`DET0809 / AN1941` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1596.005 — Scan Databases
`DET0858 / AN1990` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1597 — Search Closed Sources
`DET0822 / AN1954` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1597.001 — Threat Intel Vendors
`DET0816 / AN1948` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1597.002 — Purchase Technical Data
`DET0880 / AN2012` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1598 — Phishing for Information
`DET0823 / AN1955` · Platforms: PRE · Log sources: Network Traffic Content (DC0085), Application Log Content (DC0038), Network Traffic Flow (DC0078)

```text
Monitor and analyze traffic patterns and packet inspection associated to protocol(s) that do not follow the expected protocol standards and traffic flows (e.g extraneous packets that do not belong to established flows, gratuitous or anomalous traffic patterns, anomalous syntax, or structure). Consider correlation with process monitoring and command line to detect anomalous processes execution and command line arguments associated to traffic patterns (e.g. monitor anomalies in use of files that do not normally initiate connections for respective protocol(s)).
Depending on the specific method of phishing, the detections can vary. Monitor for suspicious email activity, such as numerous accounts receiving messages from a single unusual/unknown sender. Filtering based on DKIM+SPF or header analysis can help detect when the email sender is spoofed.[1][2]
When it comes to following links, monitor for references to uncategorized or known-bad sites. URL inspection within email (including expanding shortened links) can also help detect links leading to known malicious sites.
Monitor social media traffic for suspicious activity, including messages requesting information as well as abnormal file or data transfers (especially those involving unknown, or otherwise suspicious accounts).

Monitor call logs from corporate devices to identify patterns of potential voice phishing, such as calls to/from known malicious phone numbers.
Monitor network data for uncommon data flows. Processes utilizing the network that do not normally have network communication or have never been seen before are suspicious.
```

### T1598.001 — Spearphishing Service
`DET0821 / AN1953` · Platforms: PRE · Log sources: Application Log Content (DC0038), Network Traffic Flow (DC0078), Network Traffic Content (DC0085)

```text
Monitor social media traffic for suspicious activity, including messages requesting information as well as abnormal file or data transfers (especially those involving unknown, or otherwise suspicious accounts).
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.
Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
Monitor network data for uncommon data flows. Processes utilizing the network that do not normally have network communication or have never been seen before are suspicious.
Monitor and analyze traffic patterns and packet inspection associated to protocol(s) that do not follow the expected protocol standards and traffic flows (e.g extraneous packets that do not belong to established flows, gratuitous or anomalous traffic patterns, anomalous syntax, or structure). Consider correlation with process monitoring and command line to detect anomalous processes execution and command line arguments associated to traffic patterns (e.g. monitor anomalies in use of files that do not normally initiate connections for respective protocol(s)).
```

### T1598.002 — Spearphishing Attachment
`DET0865 / AN1997` · Platforms: PRE · Log sources: Network Traffic Flow (DC0078), Application Log Content (DC0038), Network Traffic Content (DC0085)

```text
Monitor network data for uncommon data flows. Processes utilizing the network that do not normally have network communication or have never been seen before are suspicious.
Monitor for suspicious email activity, such as numerous accounts receiving messages from a single unusual/unknown sender. Filtering based on DKIM+SPF or header analysis can help detect when the email sender is spoofed.[1][2]
Monitor and analyze traffic patterns and packet inspection associated to protocol(s) that do not follow the expected protocol standards and traffic flows (e.g extraneous packets that do not belong to established flows, gratuitous or anomalous traffic patterns, anomalous syntax, or structure). Consider correlation with process monitoring and command line to detect anomalous processes execution and command line arguments associated to traffic patterns (e.g. monitor anomalies in use of files that do not normally initiate connections for respective protocol(s)).
```

### T1598.003 — Spearphishing Link
`DET0878 / AN2010` · Platforms: PRE · Log sources: Application Log Content (DC0038), Network Traffic Flow (DC0078), Network Traffic Content (DC0085)

```text
Monitor for suspicious email activity, such as numerous accounts receiving messages from a single unusual/unknown sender. Filtering based on DKIM+SPF or header analysis can help detect when the email sender is spoofed.[1][2] Monitor for references to uncategorized or known-bad sites. URL inspection within email (including expanding shortened links and identifying obfuscated URLs) can also help detect links leading to known malicious sites.[3]

Furthermore, monitor browser logs for homographs in ASCII and in internationalized domain names abusing different character sets (e.g. Cyrillic vs Latin versions of trusted sites).
Monitor network data for uncommon data flows. Processes utilizing the network that do not normally have network communication or have never been seen before are suspicious.
Monitor and analyze traffic patterns and packet inspection associated to protocol(s), leveraging SSL/TLS inspection for encrypted traffic, that do not follow the expected protocol standards and traffic flows (e.g extraneous packets that do not belong to established flows, gratuitous or anomalous traffic patterns, anomalous syntax, or structure). Consider correlation with process monitoring and command line to detect anomalous processes execution and command line arguments associated to traffic patterns (e.g. monitor anomalies in use of files that do not normally initiate connections for respective protocol(s)).

Furthermore, monitor network traffic for homographs via the use of internationalized domain names abusing different character sets (e.g. Cyrillic vs Latin versions of trusted sites). Also monitor and analyze traffic patterns and packet inspection for indicators of cloned websites. For example, if adversaries use HTTrack to clone websites, ` Mirrored from (victim URL)` may be visible in the HTML section of packets.
```

### T1598.004 — Spearphishing Voice
`DET0886 / AN2018` · Platforms: PRE · Log sources: Application Log Content (DC0038)

```text
Monitor call logs from corporate devices to identify patterns of potential voice phishing, such as calls to/from known malicious phone numbers.
```

### T1681 — Search Threat Vendor Data
`DET0866 / AN1998` · Platforms: PRE · Log sources: none listed

```text
Much of this activity may have a very high occurrence and associated false positive rate, as well as potentially taking place outside the visibility of the target organization, making detection difficult for defenders.
```

### T1682 — Query Public AI Services
`DET0919 / AN2062` · Platforms: PRE · Log sources: none listed

```text
Much of this takes place outside the visibility of the target organization, making detection difficult for defenders.

Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```


# Resource Development (TA0042)

### T1583 — Acquire Infrastructure
`DET0895 / AN2027` · Platforms: PRE

```text
Monitor for contextual data about an Internet-facing resource gathered from a scan, such as running services or ports that may buy, lease, or rent infrastructure that can be used during targeting. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.   Once adversaries have provisioned infrastructure (ex: a server for use in command and control), internet scans may help proactively discover adversary acquired infrastructure. Consider looking for identifiable patterns such as services listening, certificates in use, SSL/TLS negotiation features, or other response artifacts associated with adversary C2 software. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.   Monitor for queried domain name system (DNS) registry data that may buy, lease, or rent infrastructure that can be used during targeting. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.   Monitor for logged domain name system (DNS) data that may buy, lease, or rent infrastructure that can be used during targeting. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.   Consider use of services that may aid in tracking of newly acquired infrastructure, such as WHOIS databases for domain registration information. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.
```

### T1583.001 — Domains
`DET0892 / AN2024` · Platforms: PRE

```text
Monitor logged domain name system (DNS) data for purchased domains that can be used during targeting. Reputation/category-based detection may be difficult until the categorization is updated. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access and Command and Control.    Domain registration information is, by design, captured in public registration logs. Consider use of services that may aid in tracking of newly acquired domains, such as WHOIS databases and/or passive DNS. In some cases it may be possible to pivot on known pieces of domain registration information to uncover other infrastructure purchased by the adversary. Consider monitoring for domains created with a similar structure to your own, including under a different TLD. Though various tools and services exist to track, query, and monitor domain name registration information, tracking across multiple DNS infrastructures can require multiple tools/services or more advanced analytics. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access and Command and Control.   Monitor queried domain name system (DNS) registry data for purchased domains that can be used during targeting. Reputation/category-based detection may be difficult until the categorization is updated. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access and Command and Control.
```

### T1583.002 — DNS Server
`DET0862 / AN1994` · Platforms: PRE

```text
Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.
```

### T1583.003 — Virtual Private Server
`DET0838 / AN1970` · Platforms: PRE

```text
Once adversaries have provisioned a VPS (ex: for use as a command and control server), internet scans may reveal servers that adversaries have acquired. Consider looking for identifiable patterns such as services listening, certificates in use, SSL/TLS negotiation features, or other response artifacts associated with adversary C2 software. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.   Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.
```

### T1583.004 — Server
`DET0871 / AN2003` · Platforms: PRE

```text
Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.   Once adversaries have provisioned a server (ex: for use as a command and control server), internet scans may reveal servers that adversaries have acquired. Consider looking for identifiable patterns such as services listening, certificates in use, SSL/TLS negotiation features, or other response artifacts associated with adversary C2 software.
```

### T1583.005 — Botnet
`DET0837 / AN1969` · Platforms: PRE

```text
Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Phishing, Endpoint Denial of Service, or Network Denial of Service.
```

### T1583.006 — Web Services
`DET0896 / AN2028` · Platforms: PRE

```text
Once adversaries leverage the web service as infrastructure (ex: for command and control), it may be possible to look for unique characteristics associated with adversary software, if known. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control (Web Service) or Exfiltration Over Web Service.
```

### T1583.007 — Serverless
`DET0829 / AN1961` · Platforms: PRE

```text
Once adversaries leverage serverless functions as infrastructure (ex: for command and control), it may be possible to look for unique characteristics associated with adversary software, if known. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle.
```

### T1583.008 — Malvertising
`DET0836 / AN1968` · Platforms: PRE

```text
If infrastructure or patterns in the malicious web content related to malvertising have been previously identified, internet scanning may uncover when an adversary has staged malicious web content. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on other phases of the adversary lifecycle, such as Drive-by Compromise or Exploitation for Client Execution.
```

### T1584 — Compromise Infrastructure
`DET0885 / AN2017` · Platforms: PRE

```text
Once adversaries have provisioned compromised infrastructure (ex: a server for use in command and control), internet scans may help proactively discover compromised infrastructure. Consider looking for identifiable patterns such as services listening, certificates in use, SSL/TLS negotiation features, or other response artifacts associated with adversary C2 software.   Consider monitoring for anomalous changes to domain registrant information and/or domain resolution information that may indicate the compromise of a domain. Efforts may need to be tailored to specific domains of interest as benign registration and resolution changes are a common occurrence on the internet.   Monitor for queried domain name system (DNS) registry data that may compromise third-party infrastructure that can be used during targeting. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.   Monitor for logged domain name system (DNS) data that may compromise third-party infrastructure that can be used during targeting. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.   Monitor for contextual data about an Internet-facing resource gathered from a scan, such as running services or ports that may compromise third-party infrastructure that can be used during targeting. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.
```

### T1584.001 — Domains
`DET0863 / AN1995` · Platforms: PRE

```text
Monitor for logged domain name system (DNS) registry data that may hijack domains and/or subdomains that can be used during targeting. In some cases, abnormal subdomain IP addresses (such as those originating in a different country from the root domain) may indicate a malicious subdomain. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.   Consider monitoring for anomalous changes to domain registrant information and/or domain resolution information that may indicate the compromise of a domain. Efforts may need to be tailored to specific domains of interest as benign registration and resolution changes are a common occurrence on the internet.   Monitor for queried domain name system (DNS) registry data that may hijack domains and/or subdomains that can be used during targeting. In some cases, abnormal subdomain IP addresses (such as those originating in a different country from the root domain) may indicate a malicious subdomain. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.
```

### T1584.002 — DNS Server
`DET0891 / AN2023` · Platforms: PRE

```text
Monitor for queried domain name system (DNS) registry data that may compromise third-party DNS servers that can be used during targeting. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.   Monitor for logged domain name system (DNS) registry data that may compromise third-party DNS servers that can be used during targeting. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.
```

### T1584.003 — Virtual Private Server
`DET0854 / AN1986` · Platforms: PRE

```text
Once adversaries have provisioned software on a compromised VPS (ex: for use as a command and control server), internet scans may reveal VPSs that adversaries have compromised. Consider looking for identifiable patterns such as services listening, certificates in use, SSL/TLS negotiation features, or other response artifacts associated with adversary C2 software.
Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.
```

### T1584.004 — Server
`DET0874 / AN2006` · Platforms: PRE

```text
Once adversaries have provisioned software on a compromised server (ex: for use as a command and control server), internet scans may reveal servers that adversaries have compromised. Consider looking for identifiable patterns such as services listening, certificates in use, SSL/TLS negotiation features, or other response artifacts associated with adversary C2 software.   Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control.
```

### T1584.005 — Botnet
`DET0883 / AN2015` · Platforms: PRE

```text
Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Phishing, Endpoint Denial of Service, or Network Denial of Service.
```

### T1584.006 — Web Services
`DET0882 / AN2014` · Platforms: PRE

```text
Once adversaries leverage the abused web service as infrastructure (ex: for command and control), it may be possible to look for unique characteristics associated with adversary software, if known.   Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Command and Control Web Service or Exfiltration Over Web Service .
```

### T1584.007 — Serverless
`DET0864 / AN1996` · Platforms: PRE

```text
Once adversaries leverage serverless functions as infrastructure (ex: for command and control), it may be possible to look for unique characteristics associated with adversary software, if known. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle.
```

### T1584.008 — Network Devices
`DET0859 / AN1991` · Platforms: PRE

```text
Once adversaries leverage compromised network devices as infrastructure (ex: for command and control), it may be possible to look for unique characteristics associated with adversary software, if known. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle.
```

### T1585 — Establish Accounts
`DET0873 / AN2005` · Platforms: PRE

```text
Monitor and analyze traffic patterns and packet inspection associated to protocol(s) that do not follow the expected protocol standards and traffic flows (e.g extraneous packets that do not belong to established flows, gratuitous or anomalous traffic patterns, anomalous syntax, or structure). Consider correlation with process monitoring and command line to detect anomalous processes execution and command line arguments associated to traffic patterns (e.g. monitor anomalies in use of files that do not normally initiate connections for respective protocol(s)).   Consider monitoring social media activity related to your organization. Suspicious activity may include personas claiming to work for your organization or recently created/modified accounts making numerous connection requests to accounts affiliated with your organization.   Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access (ex: Phishing).
```

### T1585.001 — Social Media Accounts
`DET0851 / AN1983` · Platforms: PRE

```text
Monitor and analyze traffic patterns and packet inspection associated to protocol(s) that do not follow the expected protocol standards and traffic flows (e.g extraneous packets that do not belong to established flows, gratuitous or anomalous traffic patterns, anomalous syntax, or structure). Consider correlation with process monitoring and command line to detect anomalous processes execution and command line arguments associated to traffic patterns (e.g. monitor anomalies in use of files that do not normally initiate connections for respective protocol(s)).   Consider monitoring social media activity related to your organization. Suspicious activity may include personas claiming to work for your organization or recently created/modified accounts making numerous connection requests to accounts affiliated with your organization.   Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access (ex: Spearphishing via Service).
```

### T1585.002 — Email Accounts
`DET0835 / AN1967` · Platforms: PRE

```text
Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access (ex: Phishing).
```

### T1585.003 — Cloud Accounts
`DET0846 / AN1978` · Platforms: PRE

```text
Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during exfiltration (ex: Transfer Data to Cloud Account).
```

### T1586 — Compromise Accounts
`DET0876 / AN2008` · Platforms: PRE

```text
Consider monitoring social media activity related to your organization. Suspicious activity may include personas claiming to work for your organization or recently modified accounts making numerous connection requests to accounts affiliated with your organization.   Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access (ex: Phishing).   Monitor and analyze traffic patterns and packet inspection associated to protocol(s) that do not follow the expected protocol standards and traffic flows (e.g extraneous packets that do not belong to established flows, gratuitous or anomalous traffic patterns, anomalous syntax, or structure). Consider correlation with process monitoring and command line to detect anomalous processes execution and command line arguments associated to traffic patterns (e.g. monitor anomalies in use of files that do not normally initiate connections for respective protocol(s)).
```

### T1586.001 — Social Media Accounts
`DET0870 / AN2002` · Platforms: PRE

```text
Consider monitoring social media activity related to your organization. Suspicious activity may include personas claiming to work for your organization or recently modified accounts making numerous connection requests to accounts affiliated with your organization.   Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access (ex: Spearphishing via Service).   Monitor and analyze traffic patterns and packet inspection associated to protocol(s), leveraging SSL/TLS inspection for encrypted traffic, that do not follow the expected protocol standards and traffic flows (e.g extraneous packets that do not belong to established flows, gratuitous or anomalous traffic patterns, anomalous syntax, or structure). Consider correlation with process monitoring and command line to detect anomalous processes execution and command line arguments associated to traffic patterns (e.g. monitor anomalies in use of files that do not normally initiate connections for respective protocol(s)).
```

### T1586.002 — Email Accounts
`DET0861 / AN1993` · Platforms: PRE

```text
Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access (ex: Phishing).
```

### T1586.003 — Cloud Accounts
`DET0879 / AN2011` · Platforms: PRE

```text
Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during exfiltration (ex: Transfer Data to Cloud Account).
```

### T1587 — Develop Capabilities
`DET0853 / AN1985` · Platforms: PRE

```text
Consider analyzing malware for features that may be associated with the adversary and/or their developers, such as compiler used, debugging artifacts, or code similarities. Malware repositories can also be used to identify additional samples associated with the adversary and identify development patterns over time. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Defense Evasion or Command and Control.   Monitor for contextual data about a malicious payload, such as compilation times, file hashes, as well as watermarks or other identifiable configuration information. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Defense Evasion or Command and Control.   Consider use of services that may aid in the tracking of capabilities, such as certificates, in use on sites across the Internet. In some cases it may be possible to pivot on known pieces of information to uncover other adversary infrastructure. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Defense Evasion or Command and Control.
```

### T1587.001 — Malware
`DET0872 / AN2004` · Platforms: PRE

```text
Consider analyzing malware for features that may be associated with the adversary and/or their developers, such as compiler used, debugging artifacts, or code similarities. Malware repositories can also be used to identify additional samples associated with the adversary and identify development patterns over time.   Monitor for contextual data about a malicious payload, such as compilation times, file hashes, as well as watermarks or other identifiable configuration information. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on post-compromise phases of the adversary lifecycle.
```

### T1587.002 — Code Signing Certificates
`DET0833 / AN1965` · Platforms: PRE

```text
Consider analyzing self-signed code signing certificates for features that may be associated with the adversary and/or their developers, such as the thumbprint, algorithm used, validity period, and common name. Malware repositories can also be used to identify additional samples associated with the adversary and identify patterns an adversary has used in crafting self-signed code signing certificates.   Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related follow-on behavior, such as Code Signing or Install Root Certificate.
```

### T1587.003 — Digital Certificates
`DET0844 / AN1976` · Platforms: PRE

```text
Consider use of services that may aid in the tracking of certificates in use on sites across the Internet. In some cases it may be possible to pivot on known pieces of certificate information to uncover other adversary infrastructure.   Detection efforts may be focused on related behaviors, such as Web Protocols , Asymmetric Cryptography , and/or Install Root Certificate .
```

### T1587.004 — Exploits
`DET0894 / AN2026` · Platforms: PRE

```text
Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on behaviors relating to the use of exploits (i.e. Exploit Public-Facing Application, Exploitation for Client Execution, Exploitation for Privilege Escalation, Exploitation for Stealth, Exploitation for Credential Access, Exploitation of Remote Services, and Application or System Exploitation).
```

### T1588 — Obtain Capabilities
`DET0850 / AN1982` · Platforms: PRE

```text
Consider use of services that may aid in the tracking of newly issued certificates and/or certificates in use on sites across the Internet. In some cases it may be possible to pivot on known pieces of certificate information to uncover other adversary infrastructure. Some server-side components of adversary tools may have default values set for SSL/TLS certificates. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Defense Evasion or Command and Control.   Monitor for contextual data about a malicious payload, such as compilation times, file hashes, as well as watermarks or other identifiable configuration information. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Defense Evasion or Command and Control.   Monitor for logged network traffic in response to a scan showing both protocol header and body values that may buy and/or steal capabilities that can be used during targeting. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as during Defense Evasion or Command and Control.   Consider analyzing malware for features that may be associated with malware providers, such as compiler used, debugging artifacts, code similarities, or even group identifiers associated with specific Malware-as-a-Service (MaaS) offerings. Malware repositories can also be used to identify additional samples associated with the developers and the adversary utilizing their services. Identifying overlaps in malware use by different adversaries may indicate malware was obtained by the adversary rather than developed by them. In some cases, identifying overlapping characteristics in malware used by different adversaries may point to a shared quartermaster. Malware repositories can also be used to identify features of tool use associated with an adversary, such as watermarks in Cobalt Strike payloads.
```

### T1588.001 — Malware
`DET0845 / AN1977` · Platforms: PRE

```text
Monitor for contextual data about a malicious payload, such as compilation times, file hashes, as well as watermarks or other identifiable configuration information. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on post-compromise phases of the adversary lifecycle.   Consider analyzing malware for features that may be associated with malware providers, such as compiler used, debugging artifacts, code similarities, or even group identifiers associated with specific MaaS offerings. Malware repositories can also be used to identify additional samples associated with the developers and the adversary utilizing their services. Identifying overlaps in malware use by different adversaries may indicate malware was obtained by the adversary rather than developed by them. In some cases, identifying overlapping characteristics in malware used by different adversaries may point to a shared quartermaster.
```

### T1588.002 — Tool
`DET0852 / AN1984` · Platforms: PRE

```text
Monitor for contextual data about a malicious payload, such as compilation times, file hashes, as well as watermarks or other identifiable configuration information. In some cases, malware repositories can also be used to identify features of tool use associated with an adversary, such as watermarks in Cobalt Strike payloads.   Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on post-compromise phases of the adversary lifecycle.
```

### T1588.003 — Code Signing Certificates
`DET0875 / AN2007` · Platforms: PRE

```text
Consider analyzing code signing certificates for features that may be associated with the adversary and/or their developers, such as the thumbprint, algorithm used, validity period, common name, and certificate authority. Malware repositories can also be used to identify additional samples associated with the adversary and identify patterns an adversary has used in procuring code signing certificates.   Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related follow-on behavior, such as Code Signing or Install Root Certificate.
```

### T1588.004 — Digital Certificates
`DET0848 / AN1980` · Platforms: PRE

```text
Consider use of services that may aid in the tracking of newly issued certificates and/or certificates in use on sites across the Internet. In some cases it may be possible to pivot on known pieces of certificate information to uncover other adversary infrastructure. Some server-side components of adversary tools may have default values set for SSL/TLS certificates.   Monitor for logged network traffic in response to a scan showing both protocol header and body values that may buy and/or steal SSL/TLS certificates that can be used during targeting. Detection efforts may be focused on related behaviors, such as Web Protocols, Asymmetric Cryptography, and/or Install Root Certificate.
```

### T1588.005 — Exploits
`DET0827 / AN1959` · Platforms: PRE

```text
Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on behaviors relating to the use of exploits (i.e. Exploit Public-Facing Application, Exploitation for Client Execution, Exploitation for Privilege Escalation, Exploitation for Stealth, Exploitation for Credential Access, Exploitation of Remote Services, and Application or System Exploitation).
```

### T1588.006 — Vulnerabilities
`DET0808 / AN1940` · Platforms: PRE

```text
Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on behaviors relating to the potential use of exploits for vulnerabilities (i.e. Exploit Public-Facing Application, Exploitation for Client Execution, Exploitation for Privilege Escalation, Exploitation for Stealth, Exploitation for Credential Access, Exploitation of Remote Services, and Application or System Exploitation).
```

### T1588.007 — Artificial Intelligence
`DET0842 / AN1974` · Platforms: PRE

```text
Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on behaviors relating to the potential use of generative artificial intelligence (i.e. Phishing, Phishing for Information).
```

### T1608 — Stage Capabilities
`DET0839 / AN1971` · Platforms: PRE

```text
If infrastructure or patterns in malware, tooling, certificates, or malicious web content have been previously identified, internet scanning may uncover when an adversary has staged their capabilities.   Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on related stages of the adversary lifecycle, such as initial access and post-compromise behaviors.
```

### T1608.001 — Upload Malware
`DET0824 / AN1956` · Platforms: PRE

```text
If infrastructure or patterns in malware have been previously identified, internet scanning may uncover when an adversary has staged malware to make it accessible for targeting.   Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on post-compromise phases of the adversary lifecycle, such as User Execution or Ingress Tool Transfer .
```

### T1608.002 — Upload Tool
`DET0834 / AN1966` · Platforms: PRE

```text
If infrastructure or patterns in tooling have been previously identified, internet scanning may uncover when an adversary has staged tools to make them accessible for targeting.   Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on post-compromise phases of the adversary lifecycle, such as Ingress Tool Transfer.
```

### T1608.003 — Install Digital Certificate
`DET0840 / AN1972` · Platforms: PRE

```text
Consider use of services that may aid in the tracking of certificates in use on sites across the Internet. In some cases it may be possible to pivot on known pieces of certificate information to uncover other adversary infrastructure.   Detection efforts may be focused on related behaviors, such as Web Protocols or Asymmetric Cryptography.
```

### T1608.004 — Drive-by Target
`DET0825 / AN1957` · Platforms: PRE

```text
If infrastructure or patterns in the malicious web content utilized to deliver a Drive-by Compromise have been previously identified, internet scanning may uncover when an adversary has staged web content for use in a strategic web compromise.   Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on other phases of the adversary lifecycle, such as Drive-by Compromise or Exploitation for Client Execution.
```

### T1608.005 — Link Target
`DET0893 / AN2025` · Platforms: PRE

```text
If infrastructure or patterns in malicious web content have been previously identified, internet scanning may uncover when an adversary has staged web content to make it accessible for targeting.   Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on other phases of the adversary lifecycle, such as during Spearphishing Link , Spearphishing Link , or Malicious Link .
```

### T1608.006 — SEO Poisoning
`DET0881 / AN2013` · Platforms: PRE

```text
If infrastructure or patterns in the malicious web content related to SEO poisoning or Drive-by Target have been previously identified, internet scanning may uncover when an adversary has staged web content supporting a strategic web compromise. Much of this activity will take place outside the visibility of the target organization, making detection of this behavior difficult. Detection efforts may be focused on other phases of the adversary lifecycle, such as Drive-by Compromise or Exploitation for Client Execution.
```

### T1650 — Acquire Access
`DET0884 / AN2016` · Platforms: PRE

```text
Much of this takes place outside the visibility of the target organization, making detection difficult for defenders.
Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1683 — Generate Content
`DET0916 / AN2059` · Platforms: PRE

```text
Much of this takes place outside the visibility of the target organization, making detection difficult for defenders.
Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1683.001 — Written Content
`DET0917 / AN2060` · Platforms: PRE

```text
Much of this takes place outside the visibility of the target organization, making detection difficult for defenders.
Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```

### T1683.002 — Audio-Visual Content
`DET0918 / AN2061` · Platforms: PRE

```text
Much of this takes place outside the visibility of the target organization, making detection difficult for defenders.
Detection efforts may be focused on related stages of the adversary lifecycle, such as during Initial Access.
```


# Initial Access (TA0001)

### T1078 — Valid Accounts
_Also in: Persistence (TA0003), Privilege Escalation (TA0004), Stealth (formerly Defense Evasion) (TA0005)_

`DET0560 / AN1543` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Logon Session Creation (DC0067), User Account Authentication (DC0002), Process Creation (DC0032)

```text
Detection of compromised or misused valid accounts via anomalous logon patterns, abnormal logon types, and inconsistent geographic or time-based activity across Windows endpoints.
```

`DET0560 / AN1544` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032), User Account Authentication (DC0002)

```text
Detection of valid account misuse through SSH logins, sudo/su abuse, and service account anomalies outside expected patterns.
```

`DET0560 / AN1545` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Logon Session Metadata (DC0088), Process Creation (DC0032)

```text
Detection of interactive and remote logins by service accounts or users at unusual times, with unexpected child process activity.
```

`DET0560 / AN1546` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Detection of valid account abuse in IdP logs via geographic anomalies, impossible travel, risky sign-ins, and multiple MFA attempts or failures.
```

`DET0560 / AN1547` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Detection of containerized service accounts or compromised kubeconfigs being used for cluster access from unexpected nodes or IPs.
```

### T1078.001 — Valid Accounts: Default Accounts
_Also in: Persistence (TA0003), Privilege Escalation (TA0004), Stealth (formerly Defense Evasion) (TA0005)_

`DET0465 / AN1283` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Logon Session Creation (DC0067)

```text
Detection of default account usage such as Guest or Administrator performing interactive or remote logons on systems outside of installation or maintenance windows.
```

`DET0465 / AN1284` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Logon Session Metadata (DC0088)

```text
Monitoring for SSH logins from default accounts such as 'root', especially when login is via password and not key-based authentication.
```

`DET0465 / AN1285` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Use of known default service accounts or root-level cloud accounts performing authentication or changes to IAM policy.
```

`DET0465 / AN1286` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Abuse of system-generated or default privileged accounts such as 'root' or 'vpxuser' logging into ESXi hosts.
```

`DET0465 / AN1287` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Login activity from default admin credentials (e.g., 'admin', 'cisco') on routers, firewalls, and switches.
```

### T1078.002 — Valid Accounts: Domain Accounts
_Also in: Persistence (TA0003), Privilege Escalation (TA0004), Stealth (formerly Defense Evasion) (TA0005)_

`DET0210 / AN0590` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Logon Session Metadata (DC0088), Process Creation (DC0032), Network Connection Creation (DC0082)

```text
Detection of suspicious logon behavior using valid domain accounts across multiple hosts, off-hours, or simultaneous sessions from geographically distant locations.
```

`DET0210 / AN0591` · Platforms: ESXi, Linux, Windows, macOS · Log sources: User Account Authentication (DC0002), Logon Session Metadata (DC0088)

```text
Use of domain accounts via sssd or winbind for logon activity outside of typical patterns, especially on sensitive systems or with lateral movement tools.
```

`DET0210 / AN0592` · Platforms: ESXi, Linux, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Domain logins using network accounts or mobile accounts via Open Directory or Active Directory plugins, especially outside business hours or on atypical endpoints.
```

`DET0210 / AN0593` · Platforms: ESXi, Linux, Windows, macOS · Log sources: User Account Authentication (DC0002), Logon Session Metadata (DC0088)

```text
Login to vSphere or ESXi hosts using domain accounts, especially those associated with vpxuser or unexpected group memberships.
```

### T1078.003 — Valid Accounts: Local Accounts
_Also in: Persistence (TA0003), Privilege Escalation (TA0004), Stealth (formerly Defense Evasion) (TA0005)_

`DET0407 / AN1137` · Platforms: Containers, ESXi, Linux, Network Devices, Windows, macOS · Log sources: Logon Session Creation (DC0067), Logon Session Metadata (DC0088)

```text
Detects anomalous usage of local accounts to log into a system, especially accounts not typically used interactively or outside business hours.
```

`DET0407 / AN1138` · Platforms: Containers, ESXi, Linux, Network Devices, Windows, macOS · Log sources: Logon Session Metadata (DC0088), User Account Authentication (DC0002)

```text
Detects interactive or service logins from local accounts outside expected operational context or at anomalous times.
```

`DET0407 / AN1139` · Platforms: Containers, ESXi, Linux, Network Devices, Windows, macOS · Log sources: Logon Session Metadata (DC0088)

```text
Detects abnormal or rare logins via local accounts through system or remote mechanisms such as SSH.
```

### T1078.004 — Valid Accounts: Cloud Accounts
_Also in: Persistence (TA0003), Privilege Escalation (TA0004), Stealth (formerly Defense Evasion) (TA0005)_

`DET0546 / AN1503` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: User Account Authentication (DC0002), Logon Session Metadata (DC0088)

```text
Detects anomalous authentication activity such as sign-ins from impossible geolocations or legacy protocols from high-privileged accounts.
```

`DET0546 / AN1504` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: User Account Authentication (DC0002), Logon Session Creation (DC0067)

```text
Detects cloud account use for API calls that exceed normal scope, such as IAM changes or access to services never used before.
```

`DET0546 / AN1505` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Logon Session Metadata (DC0088), User Account Authentication (DC0002)

```text
Detects unexpected access or usage of cloud productivity tools (e.g., downloading large numbers of files, creating external shares) by internal users.
```

`DET0546 / AN1506` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Logon Session Metadata (DC0088), User Account Authentication (DC0002)

```text
Detects login and usage patterns deviating from typical Microsoft 365 or Google Workspace user profiles.
```

### T1091 — Replication Through Removable Media
_Also in: Lateral Movement (TA0008)_

`DET0301 / AN0841` · Platforms: Windows · Log sources: Drive Creation (DC0042), File Creation (DC0039), Process Creation (DC0032), File Access (DC0055)

```text
Execution of files originating from removable media after drive mount, with correlation to file write activity, autorun usage, or lateral spread via staged tools.
```

### T1133 — External Remote Services
_Also in: Persistence (TA0003)_

`DET0354 / AN1004` · Platforms: Containers, Linux, Windows, macOS · Log sources: User Account Authentication (DC0002), Application Log Content (DC0038), Network Connection Creation (DC0082)

```text
Unusual or unauthorized external remote access attempts (e.g., RDP, VPN, Citrix) → repeated failed logins followed by a successful session from uncommon geolocations or outside business hours → subsequent internal lateral movement or data exfiltration activities.
```

`DET0354 / AN1005` · Platforms: Containers, Linux, Windows, macOS · Log sources: Logon Session Metadata (DC0088), Application Log Content (DC0038), Network Connection Creation (DC0082)

```text
Repeated SSH, VPN, or RDP gateway authentication attempts from external IPs → subsequent successful logon → remote shell or lateral movement activity (e.g., scp/sftp).
```

`DET0354 / AN1006` · Platforms: Containers, Linux, Windows, macOS · Log sources: Logon Session Metadata (DC0088), Network Connection Creation (DC0082), Network Traffic Flow (DC0078)

```text
Unexpected inbound or outbound VNC/SSH/Screen Sharing connections from external sources → repeated failed logins followed by success → remote interactive sessions or abnormal file transfers.
```

`DET0354 / AN1007` · Platforms: Containers, Linux, Windows, macOS · Log sources: Application Log Content (DC0038), Logon Session Metadata (DC0088), Network Connection Creation (DC0082)

```text
Connections to exposed container services (e.g., Docker API, Kubernetes API server) from unauthorized external IPs → abnormal container creation/start → lateral activity within cluster nodes.
```

### T1189 — Drive-by Compromise
`DET0176 / AN0498` · Platforms: Identity Provider, Linux, Windows, macOS · Log sources: Logon Session Creation (DC0067), Process Creation (DC0032), Network Connection Creation (DC0082), Application Log Content (DC0038), Process Modification (DC0020), File Creation (DC0039), Network Traffic Content (DC0085)

```text
Correlated evidence of anomalous browser/network behavior (suspicious external resource fetches and script injection patterns) followed by atypical child processes, ephemeral execution contexts, memory modification or process injection, and unexpected file drops. Defender sees network requests to previously unseen/suspicious domains or resources + browser process spawning unusual children or loading unsigned modules + file writes or registry changes shortly after those requests.
```

`DET0176 / AN0499` · Platforms: Identity Provider, Linux, Windows, macOS · Log sources: Process Creation (DC0032), Application Log Content (DC0038), Network Traffic Content (DC0085), File Creation (DC0039), Network Connection Creation (DC0082)

```text
Correlated evidence of browser or webview fetches to uncommon domains or mutated JS resources (proxy/NGFW logs + Zeek/HTTP logs) followed by unexpected interpreters or script engines executing (python, ruby, sh) spawned from browser processes or user sessions, rapid on-disk staging in /tmp, and outbound connections that deviate from baseline. Defender sees: uncommon resource fetch → short-lived child process executions from user browser context → file writes in temp directories → anomalous outbound C2-like connections.
```

`DET0176 / AN0500` · Platforms: Identity Provider, Linux, Windows, macOS · Log sources: Application Log Content (DC0038), Process Creation (DC0032), File Creation (DC0039), Network Traffic Content (DC0085), Process Modification (DC0020)

```text
Correlated evidence where Safari/Chrome/WebKit-based processes issue network requests for uncommon or obfuscated JS resources followed by spawning of script interpreters, launchd or ad-hoc binaries, unusual child processes, or dynamic library loads into browser processes. Defender sees: proxy/HTTP logs with suspicious resource content + unifiedlogs/ASL showing browser/plugin crashes or extension loads + process events indicating child process creation and file writes to /var/folders or /tmp shortly after the fetch.
```

`DET0176 / AN0501` · Platforms: Identity Provider, Linux, Windows, macOS · Log sources: User Account Authentication (DC0002), Application Log Content (DC0038), User Account Metadata (DC0013), Logon Session Creation (DC0067)

```text
Post-compromise identity & session anomalies that follow a drive-by compromise: token reuse from new/unfamiliar IPs, anomalous sign-in patterns for previously inactive users, unexpected consent/grant events, or provisioning changes. Defender sees an endpoint/browser compromise (network + endpoint signals) followed by unusual IdP events: new refresh token issuance, consent/consent-grant events, odd MFA bypass patterns, or unusual OAuth client registrations.
```

### T1190 — Exploit Public-Facing Application
`DET0080 / AN0219` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Application Log Content (DC0038), Process Creation (DC0032), Module Load (DC0016), Network Connection Creation (DC0082)

```text
Adversary sends crafted HTTP/S (or other service) input to an Internet-facing app (IIS/ASP.NET, API, device portal). Chain: (1) abnormal request patterns to public endpoint → (2) elevated 4xx/5xx or unusual methods/paths → (3) server process (w3wp.exe/other service) spawns shell/LOLbins or loads non-standard modules → (4) optional outbound callback from the host/container.
```

`DET0080 / AN0220` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Application Log Content (DC0038), Process Creation (DC0032), Network Traffic Content (DC0085)

```text
Adversary exploits Apache/Nginx/app servers. Chain: (1) suspicious requests in access logs → (2) spike of 5xx or WAF blocks → (3) web server or interpreter (apache2/nginx/php-fpm/node/python) spawns /bin/sh, curl, wget, socat, or writes webshell → (4) outbound callback.
```

`DET0080 / AN0221` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Application Log Content (DC0038), Process Creation (DC0032), Network Traffic Content (DC0085)

```text
Adversary targets macOS-hosted public services (e.g., nginx, node). Chain: suspicious inbound request → service crash/5xx → service spawns shell or writes file → new outbound connection.
```

`DET0080 / AN0222` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Application Log Content (DC0038), Process Creation (DC0032), Network Traffic Content (DC0085)

```text
Adversary exploits containerized app via ingress or service. Chain: (1) suspicious request in ingress/app logs → (2) container process spawns a shell/exec/sidecar (kubectl exec/docker exec) → (3) egress to Internet or metadata service (169.254.169.254).
```

`DET0080 / AN0223` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085), Network Traffic Flow (DC0078)

```text
Adversary targets cloud-hosted public endpoints. Chain: (1) ALB/ELB/Cloud LB logs show exploit-like inputs or error spikes → (2) workload spawns shell or reaches metadata API → (3) egress to new external hosts.
```

`DET0080 / AN0224` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Application Log Content (DC0038), Network Traffic Content (DC0085)

```text
Adversary exploits exposed OpenSLP on ESXi or vCenter public endpoints. Chain: inbound request pattern to mgmt service → hostd/vpxd error/crash/restart → unexpected process behavior or datastore access → outbound callback.
```

`DET0080 / AN0225` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Application Log Content (DC0038), Network Traffic Content (DC0085)

```text
Adversary exploits public admin services on routers/firewalls/switches. Chain: anomalous HTTP/SNMP/SmartInstall inputs → device syslog errors/restarts → config changes/CLI spawn → egress to attacker C2.
```

### T1195 — Supply Chain Compromise
`DET0537 / AN1480` · Platforms: Linux, SaaS, Windows, macOS · Log sources: Process Creation (DC0032), Module Load (DC0016), File Creation (DC0039), File Metadata (DC0059), Network Traffic Flow (DC0078)

```text
1) New or updated software is delivered/installed from atypical sources or with signature/hash mismatches; 2) installer/updater writes binaries to unexpected paths or replaces existing signed files; 3) first run causes unsigned/abnormally signed modules to load or child processes to execute, optionally followed by network egress to new destinations.
```

`DET0537 / AN1481` · Platforms: Linux, SaaS, Windows, macOS · Log sources: Process Creation (DC0032), Process Modification (DC0020), File Metadata (DC0059), Network Traffic Flow (DC0078)

```text
1) Package manager or curl/wget installs/upgrades from non-approved repos or unsigned packages; 2) new ELF written into PATH directories or replacement of existing binaries/libraries; 3) first run leads to unexpected child processes or outbound connections.
```

`DET0537 / AN1482` · Platforms: Linux, SaaS, Windows, macOS · Log sources: File Metadata (DC0059), Process Creation (DC0032), File Modification (DC0061), Network Traffic Flow (DC0078)

```text
1) pkg/notarization installs from atypical sources or with Gatekeeper/AMFI warnings; 2) new Mach-O written into /Applications or ~/Library paths or substitution of signed components; 3) first run from installer spawns unsigned children or exfil.
```

### T1195.001 — Supply Chain Compromise: Compromise Software Dependencies and Development Tools
`DET0009 / AN0021` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Module Load (DC0016), File Creation (DC0039), Windows Registry Key Modification (DC0063), File Metadata (DC0059), Network Traffic Flow (DC0078)

```text
Adversary manipulates dependencies/dev tools used by developers or CI: a package manager (npm/yarn/pnpm, pip/pipenv, nuget/dotnet, chocolatey/winget, maven/gradle) or a compiler/IDE downloads or restores content; files are written under project paths and execution paths (node_modules, packages, .nuget, .gradle, .m2, %AppData%\npm, %UserProfile%.cargo\bin, temp build dirs). First run of newly written components triggers scripts (preinstall/postinstall), shell/PowerShell spawning, or loader DLLs, followed by network egress to non-approved registries/CDNs.
```

`DET0009 / AN0022` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Process Modification (DC0020), File Metadata (DC0059), Network Traffic Flow (DC0078)

```text
Developer or CI invokes package managers/compilers (apt/yum + build-essential, npm/yarn/pnpm, pip/pip3, gem, cargo, go, maven/gradle). These write executable or script files into PATH or project dirs and immediately execute embedded lifecycle hooks (preinstall/postinstall, setup.py, npm scripts) that spawn shells or curl/wget, followed by egress to unfamiliar registries or domains.
```

`DET0009 / AN0023` · Platforms: Linux, Windows, macOS · Log sources: File Metadata (DC0059), Process Creation (DC0032), Network Traffic Flow (DC0078)

```text
Developer tools (Homebrew, pip, npm/yarn, Xcode builds) install or update dependencies; new Mach-O or scripts appear under /usr/local, /opt/homebrew, ~/Library/Application Support, project dirs (node_modules/.bin, venv/bin). First run spawns sh/zsh/osascript/curl and new outbound flows; Gatekeeper/AMFI may flag unsigned components.
```

### T1195.002 — Supply Chain Compromise: Compromise Software Supply Chain
`DET0309 / AN0862` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Driver Load (DC0079), Module Load (DC0016), File Creation (DC0039), Windows Registry Key Modification (DC0063), Network Connection Creation (DC0082), File Metadata (DC0059), Network Traffic Flow (DC0078)

```text
Adversary ships a tampered application or update: an updater/installer (msiexec/setup/update.exe/vendor service) writes or replaces binaries; on first run it spawns scripts/shells or unsigned DLLs and beacons to non-approved update CDNs/hosts. Detection correlates: (1) process creation of installer/updater → (2) file metadata changes in program paths → (3) first-run children and module/signature anomalies → (4) outbound connections to unexpected hosts within a short window.
```

`DET0309 / AN0863` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Metadata (DC0059), Network Traffic Flow (DC0078)

```text
A compromised package/update (deb/rpm/tarball/AppImage/vendor updater) is installed, writing/overwriting files in /usr/local/bin, /usr/bin, /opt, or ~/.local; first run executes unexpected shells/curl/wget and connects to unapproved hosts. Correlate package/updater execution → file writes/replace → first-run child processes → egress.
```

`DET0309 / AN0864` · Platforms: Linux, Windows, macOS · Log sources: File Metadata (DC0059), Process Creation (DC0032), Network Traffic Flow (DC0078)

```text
A tampered app/pkg/notarized update is installed via installer, softwareupdated, Homebrew, or vendor updater; new Mach-O or bundle contents appear in /Applications, /Library, /usr/local or /opt/homebrew; first run spawns sh/zsh/osascript/curl and makes egress to unfamiliar domains; AMFI/Gatekeeper may log signature/notarization problems.
```

### T1195.003 — Supply Chain Compromise: Compromise Hardware Supply Chain
`DET0368 / AN1035` · Platforms: Linux, Windows, macOS · Log sources: Host Status (DC0018), File Metadata (DC0059), Driver Load (DC0079), Module Load (DC0016), Process Access (DC0035)

```text
Detects tampered hardware or firmware via anomalous host status telemetry. Behavioral chain: (1) Pre-OS or firmware components exhibit unexpected version changes, signature failures, or modified boot paths; (2) System management/firmware tools log hardware inventory drift; (3) Sensor health telemetry or boot attestation events fail baseline checks; (4) Follow-on process execution from altered firmware or unknown drivers after boot.
```

`DET0368 / AN1036` · Platforms: Linux, Windows, macOS · Log sources: Host Status (DC0018), File Metadata (DC0059)

```text
Monitors for hardware or firmware tampering by correlating system boot logs, hardware inventory changes, and secure boot/firmware verification failures. Behavioral chain: (1) UEFI/BIOS version drift; (2) secure boot disabled or signature verification errors; (3) unexpected modules or hardware devices enumerated at boot; (4) new device firmware images loaded from non-approved sources.
```

`DET0368 / AN1037` · Platforms: Linux, Windows, macOS · Log sources: Host Status (DC0018), File Metadata (DC0059)

```text
Detects tampered Mac hardware/firmware by analyzing unified logs, EndpointSecurity events, and Apple Mobile File Integrity (AMFI) checks. Behavioral chain: (1) Boot process reports firmware signature mismatch; (2) Secure Boot policy altered; (3) new EFI drivers or hardware devices appear in inventory; (4) system extension loads from unapproved developer IDs post-boot.
```

### T1199 — Trusted Relationship
`DET0488 / AN1344` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Logon Session Creation (DC0067), Logon Session Metadata (DC0088), Network Connection Creation (DC0082), Application Log Content (DC0038)

```text
Behavioral chain: (1) a login from a third-party account or untrusted source network establishes an interactive/remote session; (2) the session acquires elevated privileges or accesses sensitive resources atypical for that account; (3) subsequent lateral movement or data access occurs from the same session/device. Correlate Windows logon events, token elevation/privileged use, and resource access with third-party context.
```

`DET0488 / AN1345` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Logon Session Metadata (DC0088), Logon Session Creation (DC0067), Network Traffic Content (DC0085)

```text
Behavioral chain: (1) sshd or federated SSO logins from third-party networks or identities; (2) rapid sudo/su privilege elevation; (3) access to sensitive paths or east-west SSH. Correlate auth logs, process execution, and network flows.
```

`DET0488 / AN1346` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Logon Session Creation (DC0067), Logon Session Metadata (DC0088), Network Traffic Content (DC0085)

```text
Behavioral chain: (1) third-party interactive login or mobileconfig-based device enrollment; (2) privilege use or admin group change; (3) lateral movement mounts/ssh. Correlate unified logs and network telemetry.
```

`DET0488 / AN1347` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Logon Session Creation (DC0067), Logon Session Metadata (DC0088), Application Log Content (DC0038)

```text
Behavioral chain: (1) delegated admin or external identity establishes session (e.g., partner/reseller DAP, B2B guest, SAML/OAuth trust); (2) role elevation or app consent/permission grant; (3) downstream privileged actions in the tenant. Correlate IdP sign-in, admin/role assignment, and consent/admin-on-behalf events.
```

`DET0488 / AN1348` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Logon Session Creation (DC0067), Application Log Content (DC0038), Logon Session Metadata (DC0088)

```text
Behavioral chain: (1) cross-account or third-party principal assumes a role into the tenant/subscription/project; (2) privileged API calls are made in short succession; (3) access originates from unfamiliar networks or geos. Correlate assume-role/federation events with sensitive API usage.
```

`DET0488 / AN1349` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038), Logon Session Metadata (DC0088)

```text
Behavioral chain: (1) third-party app or admin connects via OAuth/marketplace install; (2) high-privilege scopes granted; (3) anomalous actions (mass read/exports, admin changes).
```

`DET0488 / AN1350` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038), Logon Session Creation (DC0067)

```text
Behavioral chain: (1) delegated administration offers/relationships created or modified by partner tenants; (2) mailbox delegation/impersonation enabled; (3) follow-on access from partner IPs.
```

### T1200 — Hardware Additions
`DET0069 / AN0185` · Platforms: Linux, Windows, macOS · Log sources: Application Log Content (DC0038), Process Creation (DC0032), Driver Load (DC0079), Module Load (DC0016), File Creation (DC0039), Network Connection Creation (DC0082), Drive Creation (DC0042), Network Traffic Flow (DC0078)

```text
Chain: (1) a new external device is recognized by Windows (USB/Thunderbolt/PCIe) or a new block device appears; (2) within a short window, the same user/session spawns processes or the OS mounts a new volume; (3) optional follow-on activity such as HID keystroke injection, DMA driver load, or new network interface MAC on DHCP. Correlate Security EID 6416 / Kernel-PnP with sysmon and DHCP/network metadata.
```

`DET0069 / AN0186` · Platforms: Linux, Windows, macOS · Log sources: Drive Creation (DC0042), Application Log Content (DC0038), Network Traffic Flow (DC0078)

```text
Chain: (1) udev / kernel logs show hot-plug (USB/Thunderbolt/PCIe); (2) block device created by udisks/diskarbitration; (3) optional: new network interface or DHCP lease observed. Correlate /var/log/messages|syslog, auditd SYSCALL open/creat on /dev, and DHCP/Zeek.
```

`DET0069 / AN0187` · Platforms: Linux, Windows, macOS · Log sources: Application Log Content (DC0038), Drive Creation (DC0042), Network Traffic Flow (DC0078)

```text
Chain: (1) unified logs report IOUSBHost/IOThunderbolt device arrival; (2) diskarbitrationd attaches a new volume; (3) optional: config profile manipulation or new network interface MAC obtains a lease. Correlate unifiedlogs (subsystems: IOUSBHost, IOKit, diskarbitrationd), FSEvents, and DHCP/Zeek.
```

### T1566 — Phishing
`DET0070 / AN0188` · Platforms: Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038), File Creation (DC0039), Process Creation (DC0032)

```text
Unusual inbound email activity where attachments or embedded URLs are delivered to users followed by execution of new processes or suspicious document behavior. Detection involves correlating email metadata, file creation, and network activity after a phishing message is received.
```

`DET0070 / AN0189` · Platforms: Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038), Process Creation (DC0032)

```text
Monitor for malicious payload delivery through phishing where attachments or URLs in email clients (e.g., Thunderbird, mutt) result in unusual file creation or outbound network connections. Focus on correlation between mail logs, file writes, and execution activity.
```

`DET0070 / AN0190` · Platforms: Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038), Process Creation (DC0032)

```text
Detection of phishing through anomalous Mail app activity, such as attachments saved to disk and immediately executed, or Safari/Preview launching URLs and files linked from email messages. Correlate UnifiedLogs events with subsequent process execution.
```

`DET0070 / AN0191` · Platforms: Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038), Process Creation (DC0032)

```text
Phishing via Office documents containing embedded macros or links that spawn processes. Detection relies on correlating Office application logs with suspicious child process execution and outbound network connections.
```

`DET0070 / AN0192` · Platforms: Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Logon Session Creation (DC0067)

```text
Phishing attempts targeting IdPs often manifest as anomalous login attempts from suspicious email invitations or fake SSO prompts. Detection correlates login flows, MFA bypass attempts, and anomalous geographic patterns following phishing email delivery.
```

`DET0070 / AN0193` · Platforms: Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Phishing delivered via SaaS services (chat, collaboration platforms) where messages contain malicious URLs or attachments. Detect anomalous link clicks, suspicious file uploads, or token misuse after SaaS-based phishing attempts.
```

### T1566.001 — Phishing: Spearphishing Attachment
`DET0236 / AN0655` · Platforms: Linux, Windows, macOS · Log sources: Application Log Content (DC0038), File Creation (DC0039), Process Creation (DC0032), Network Connection Creation (DC0082)

```text
Detection of spearphishing attachments by correlating suspicious email delivery with subsequent file creation and abnormal process execution (e.g., Office spawning PowerShell or CMD). Behavior chain includes inbound email metadata → attachment stored on disk → process execution → outbound network activity.
```

`DET0236 / AN0656` · Platforms: Linux, Windows, macOS · Log sources: Application Log Content (DC0038), Process Creation (DC0032), Network Traffic Flow (DC0078)

```text
Phishing attachments executed on Linux systems are detected by linking email logs to file creation in mail directories and subsequent suspicious process execution. Look for unexpected binaries or scripts spawned from user mail directories and anomalous outbound network activity.
```

`DET0236 / AN0657` · Platforms: Linux, Windows, macOS · Log sources: Application Log Content (DC0038), Process Creation (DC0032), File Creation (DC0039)

```text
Phishing attachment detection on macOS through correlation of Mail app logs, file creation in user directories, and abnormal process execution (e.g., Preview.app or Mail.app spawning Terminal or scripting binaries). Network traffic after attachment interaction is also monitored.
```

### T1566.002 — Phishing: Spearphishing Link
`DET0107 / AN0298` · Platforms: Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038), Process Creation (DC0032), Network Connection Creation (DC0082)

```text
Correlation of inbound emails with embedded links followed by user-driven browser navigation to suspicious or obfuscated domains. Detection chain includes malicious URL in email → user click recorded in Office logs → browser process spawning unusual child processes (e.g., PowerShell, cmd) or download activity.
```

`DET0107 / AN0299` · Platforms: Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038), Process Creation (DC0032), Network Traffic Flow (DC0078)

```text
Detection of spearphishing links through mail logs and browser activity. Behavior includes email with suspicious URLs → user click recorded in mail/web proxy logs → shell or interpreter launched from browser process.
```

`DET0107 / AN0300` · Platforms: Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038), Process Creation (DC0032), Network Traffic Content (DC0085)

```text
Correlation of Mail.app logs with Safari/Chrome activity. Suspicious behavior includes email links → Safari/Chrome accessing newly registered or lookalike domains → osascript or Terminal spawned unexpectedly.
```

`DET0107 / AN0301` · Platforms: Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Detection of OAuth consent phishing or malicious login attempts initiated through spearphishing links. Behavior chain includes inbound email with OAuth URL → consent page visited → unusual token grants logged in IdP logs.
```

### T1566.003 — Phishing: Spearphishing via Service
`DET0115 / AN0320` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Creation (DC0039), Network Connection Creation (DC0082)

```text
Inbound spearphishing attempts delivered via third-party services (e.g., Gmail, LinkedIn messages) leading to malicious file downloads or browser-initiated script execution. Defender view includes correlation of external service logins, unexpected file write operations, and suspicious descendant processes spawned from productivity or browser applications.
```

`DET0115 / AN0321` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Application Log Content (DC0038), Network Traffic Flow (DC0078)

```text
Use of non-enterprise email or messaging services in Thunderbird, Evolution, or browsers leading to suspicious file downloads and subsequent execution. Defender view includes browser-initiated downloads of unexpected content and shell or interpreter processes launched post-download.
```

`DET0115 / AN0322` · Platforms: Linux, Windows, macOS · Log sources: Application Log Content (DC0038), Process Creation (DC0032), Network Traffic Content (DC0085)

```text
Phishing attempts via iCloud Mail, Gmail, or social media apps accessed on macOS systems. Defender view includes Mail.app or Safari downloads of files followed by osascript, Terminal, or abnormal child process execution.
```

### T1566.004 — Phishing: Spearphishing Voice
`DET0245 / AN0683` · Platforms: Identity Provider, Linux, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Monitor call log records from corporate devices for unusual or unauthorized numbers, especially repeated calls to/from known malicious phone numbers. Correlate with subsequent system events (e.g., browser navigation, remote management tool execution).
```

`DET0245 / AN0684` · Platforms: Identity Provider, Linux, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Audit VoIP/SIP logs for suspicious outbound calls or call setup messages to unusual endpoints. Correlate with user activity such as browser execution or package installation following the call.
```

`DET0245 / AN0685` · Platforms: Identity Provider, Linux, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Monitor Facetime, iMessage, or SIP client logs for anomalous voice call attempts. Link to subsequent user execution events (downloads, RMM installs) triggered post-call.
```

`DET0245 / AN0686` · Platforms: Identity Provider, Linux, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Correlate MFA push fatigue or unusual consent grant attempts with call activity where adversaries may have socially engineered the user over voice.
```

### T1659 — Content Injection
_Also in: Command and Control (TA0011)_

`DET0349 / AN0992` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Creation (DC0039), Network Traffic Content (DC0085)

```text
Detect suspicious file creations and process executions triggered by browser activity (e.g., injected payloads written to %AppData% or Temp directories, then executed). Correlate network anomalies with subsequent local process creation or script execution.
```

`DET0349 / AN0993` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064), File Creation (DC0039), Network Traffic Content (DC0085)

```text
Detect curl/wget commands saving executable/script payloads to /tmp or /var/tmp followed by execution. Monitor packet captures or IDS/IPS alerts for injected responses or mismatched content types.
```

`DET0349 / AN0994` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Creation (DC0039), Network Traffic Content (DC0085)

```text
Monitor unified logs for processes spawned from Safari or other browsers that immediately load scripts or executables. Detect file drops in ~/Library/Caches or ~/Downloads that execute shortly after being written.
```

### T1669 — Wi-Fi Networks
`DET0536 / AN1476` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082), User Account Authentication (DC0002)

```text
Detects anomalous wireless connections such as unexpected SSID associations, failed or repeated authentication attempts, and connections outside of known geofenced networks. Defenders should monitor wireless connection logs and event codes for network discovery, authentication, and association events.
```

`DET0536 / AN1477` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082), Network Traffic Flow (DC0078)

```text
Detects unauthorized wireless associations by monitoring wpa_supplicant logs, NetworkManager events, and system calls related to interface state changes. Anomalies include repeated association failures, new SSIDs outside baselined values, and rogue AP connections.
```

`DET0536 / AN1478` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082), Network Traffic Flow (DC0078)

```text
Detects unauthorized Wi-Fi associations and SSID scanning activity using unified logs and airport command telemetry. Anomalies include rapid SSID switching, connections to unapproved SSIDs, or repeated authentication failures.
```

`DET0536 / AN1479` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Firewall Rule Modification (DC0051), Network Traffic Content (DC0085)

```text
Detects rogue or suspicious wireless access attempts by monitoring firewall, WIDS/WIPS, and controller logs. Focus is on firewall rule changes, rogue AP detection, and anomalous MAC addresses connecting to access points.
```


# Execution (TA0002)

### T1047 — Windows Management Instrumentation
`DET0364 / AN1031` · Platforms: Windows · Log sources: Process Creation (DC0032), Network Connection Creation (DC0082), WMI Creation (DC0008)

```text
Detects adversarial abuse of WMI to execute local or remote commands via WMIC, PowerShell, or COM API through a multi-event chain: process creation, command execution, and corresponding network connection if remote.
```

### T1053 — Scheduled Task/Job
_Also in: Persistence (TA0003), Privilege Escalation (TA0004)_

`DET0094 / AN0258` · Platforms: Containers, ESXi, Linux, Network Devices, Windows, macOS · Log sources: Scheduled Job Creation (DC0001), Process Creation (DC0032), File Modification (DC0061)

```text
Detects creation or modification of scheduled tasks using schtasks.exe, at.exe, or COM objects followed by execution of outlier processes tied to the scheduled job.
```

`DET0094 / AN0259` · Platforms: Containers, ESXi, Linux, Network Devices, Windows, macOS · Log sources: File Modification (DC0061), Process Creation (DC0032), Scheduled Job Creation (DC0001)

```text
Detects creation or modification of cron jobs via crontab, /etc/cron.* directories, or systemd timer units with execution by unusual users or non-standard intervals.
```

`DET0094 / AN0260` · Platforms: Containers, ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032), File Creation (DC0039), Scheduled Job Creation (DC0001)

```text
Detects creation or alteration of LaunchAgents or LaunchDaemons with corresponding plist modification followed by execution of associated binaries.
```

`DET0094 / AN0261` · Platforms: Containers, ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032), File Modification (DC0061)

```text
Detects unusual use of `cron` or `sleep` loops inside containers executing unfamiliar scripts or binaries repeatedly.
```

`DET0094 / AN0262` · Platforms: Containers, ESXi, Linux, Network Devices, Windows, macOS · Log sources: Scheduled Job Creation (DC0001), Command Execution (DC0064), File Modification (DC0061)

```text
Detects modification of ESXi cron jobs, local.sh scripts, or scheduled API calls to persist custom binaries or shell scripts.
```

### T1053.002 — Scheduled Task/Job: At
_Also in: Persistence (TA0003), Privilege Escalation (TA0004)_

`DET0333 / AN0943` · Platforms: Linux, Windows, macOS · Log sources: Scheduled Job Creation (DC0001), Process Creation (DC0032)

```text
Detects creation of scheduled tasks via `at.exe` or WMI `Win32_ScheduledJob` class, followed by execution of anomalous processes by svchost.exe or taskeng.exe.
```

`DET0333 / AN0944` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Modification (DC0061)

```text
Detects usage of `at` command to schedule jobs, followed by job execution and modification of job files under /var/spool/cron/atjobs.
```

`DET0333 / AN0945` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064), File Modification (DC0061), Process Creation (DC0032)

```text
Detects user or root invocation of `at` command to schedule a job, followed by job execution using LaunchServices and activity in /usr/lib/cron/at.
```

### T1053.003 — Scheduled Task/Job: Cron
_Also in: Persistence (TA0003), Privilege Escalation (TA0004)_

`DET0290 / AN0805` · Platforms: ESXi, Linux, macOS · Log sources: File Modification (DC0061), Process Creation (DC0032)

```text
Detects creation or modification of crontab entries by non-root users or from abnormal parent processes, followed by the execution of uncommon binaries at scheduled intervals.
```

`DET0290 / AN0806` · Platforms: ESXi, Linux, macOS · Log sources: Scheduled Job Creation (DC0001), File Modification (DC0061)

```text
Detects crontab job additions or modifications via `crontab` utility or direct edits, especially those created by interactive users executing hidden or renamed scripts.
```

`DET0290 / AN0807` · Platforms: ESXi, Linux, macOS · Log sources: File Modification (DC0061), Scheduled Job Creation (DC0001), Process Creation (DC0032)

```text
Detects direct modification of crontab entries in /var/spool/cron/crontabs/root or /etc/rc.local.d/local.sh followed by execution of scripts linked to lateral movement or malware persistence.
```

### T1053.005 — Scheduled Task/Job: Scheduled Task
_Also in: Persistence (TA0003), Privilege Escalation (TA0004)_

`DET0441 / AN1221` · Platforms: Windows · Log sources: Scheduled Job Creation (DC0001), Scheduled Job Modification (DC0012), Process Creation (DC0032), File Creation (DC0039), Windows Registry Key Modification (DC0063)

```text
Detects the creation, modification, or deletion of scheduled tasks through Task Scheduler, WMI, PowerShell, or API-based methods followed by execution from svchost.exe or taskeng.exe. Includes detection of hidden or anomalous scheduled tasks, especially those created under SYSTEM or suspicious user contexts.
```

### T1053.006 — Scheduled Task/Job: Systemd Timers
_Also in: Persistence (TA0003), Privilege Escalation (TA0004)_

`DET0231 / AN0645` · Platforms: Linux · Log sources: File Creation (DC0039), Process Creation (DC0032), Scheduled Job Creation (DC0001)

```text
Detects adversarial abuse of systemd timers by correlating file creation/modification of .timer and .service units in system directories with the execution of abnormal child processes launched by 'systemd' (PID 1), especially as root.
```

### T1053.007 — Scheduled Task/Job: Container Orchestration Job
_Also in: Persistence (TA0003), Privilege Escalation (TA0004)_

`DET0206 / AN0582` · Platforms: Containers · Log sources: Scheduled Job Creation (DC0001), Container Creation (DC0072), Network Traffic Content (DC0085)

```text
Detects abuse of container orchestration platforms (e.g., Kubernetes) where adversaries create CronJobs to maintain persistence or execute malicious Jobs across the cluster.
```

### T1059 — Command and Scripting Interpreter
`DET0516 / AN1428` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Detects the execution of scripting or command interpreters (e.g., powershell.exe, cmd.exe, wscript.exe) outside expected administrative time windows or from abnormal user contexts, often followed by encoded/obfuscated arguments or secondary execution events.
```

`DET0516 / AN1429` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Detects use of shell interpreters (e.g., bash, sh, python, perl) initiated by users or processes not normally executing them, especially when chaining suspicious utilities like netcat, curl, or ssh.
```

`DET0516 / AN1430` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Detects launch of command-line interpreters via Terminal, Automator, or hidden `osascript`, especially when parent process lineage deviates from user-initiated applications.
```

`DET0516 / AN1431` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Detects use of 'esxcli system' or direct interpreter commands (e.g., busybox shell) invoked from SSH or host terminal unexpectedly.
```

`DET0516 / AN1432` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Command Execution (DC0064), User Account Authentication (DC0002)

```text
Identifies CLI interpreter access (e.g., Cisco IOS, Juniper JUNOS) via `enable` mode or scripting-capable sessions used by uncommon accounts or from unknown IPs.
```

### T1059.001 — Command and Scripting Interpreter: PowerShell
`DET0455 / AN1252` · Platforms: Windows · Log sources: Process Creation (DC0032), Command Execution (DC0064), Process Metadata (DC0034), Module Load (DC0016)

```text
Detects behavioral chains where PowerShell is launched with encoded commands, unusual parent processes, or suspicious modules loaded, potentially followed by network connections or child process spawning. Supports detection of both direct (powershell.exe) and indirect (.NET automation) invocations.
```

### T1059.002 — Command and Scripting Interpreter: AppleScript
`DET0414 / AN1164` · Platforms: macOS · Log sources: Process Creation (DC0032)

```text
Detects AppleScript execution via 'osascript', NSAppleScript/OSAScript APIs, and abnormal application control events across user sessions. Focuses on causal chains such as osascript spawning child processes, script-induced keystrokes, or API-backed dialog spoofing.
```

### T1059.003 — Command and Scripting Interpreter: Windows Command Shell
`DET0202 / AN0578` · Platforms: Windows · Log sources: Process Creation (DC0032), Module Load (DC0016), Script Execution (DC0029)

```text
Detects interactive or scripted abuse of cmd.exe, batch files, or shell invocation chains. Focuses on parent-child relationships (e.g., cmd.exe launched from unusual parents), anomalous command-line parameters, and chaining with discovery, credential access, or lateral movement behaviors.
```

### T1059.004 — Command and Scripting Interpreter: Unix Shell
`DET0384 / AN1081` · Platforms: ESXi, Linux, Network Devices, macOS · Log sources: Process Creation (DC0032), Network Traffic Flow (DC0078), Logon Session Creation (DC0067)

```text
Detects bash, sh, zsh, or BusyBox shell execution initiated via remote sessions, unauthorized users, or embedded within secondary script interpreters. Focus is on chained behavior: shell > suspicious commands > network discovery or persistence indicators.
```

`DET0384 / AN1082` · Platforms: ESXi, Linux, Network Devices, macOS · Log sources: Process Creation (DC0032), Command Execution (DC0064), Script Execution (DC0029)

```text
Identifies use of sh/bash/zsh in suspicious context, such as user scripts launched from non-standard apps (e.g., Preview.app), embedded in LaunchDaemons, or executed outside Terminal.app. Looks for misuse in Automator, LaunchAgents, or NSAppleScript-executed shell.
```

`DET0384 / AN1083` · Platforms: ESXi, Linux, Network Devices, macOS · Log sources: Command Execution (DC0064), Logon Session Creation (DC0067)

```text
Detects BusyBox or Ash shell execution from unauthorized logins or remote connections. Focus is on rare shell invocations from DCUI, SSH sessions, or remote management paths. Also watches for payload droppers or persistence artifacts using shell.
```

`DET0384 / AN1084` · Platforms: ESXi, Linux, Network Devices, macOS · Log sources: Command Execution (DC0064), Network Connection Creation (DC0082)

```text
Detects Unix shell usage on network appliances (e.g., routers, firewalls, embedded Linux) through rare console commands, CLI interfaces, or script injection via exposed APIs or SSH.
```

### T1059.005 — Command and Scripting Interpreter: Visual Basic
`DET0076 / AN0209` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Module Load (DC0016)

```text
Detects execution of VB-based scripts or macros (VBS/VBA/VBScript) through cscript.exe/wscript.exe, Office-based process chains, or HTA usage. Focuses on chained behavior: Office or HTML container spawns script host > script host spawns PowerShell, network connections, or process injection.
```

`DET0076 / AN0210` · Platforms: Linux, Windows, macOS · Log sources: Script Execution (DC0029), Process Creation (DC0032), Command Execution (DC0064)

```text
Detects embedded or emulated VBScript/VBA execution via Wine-based apps, Office for Mac abusing cross-platform .NET features, or macros dropped and invoked via AppleScript or third-party automation tools.
```

`DET0076 / AN0211` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Script Execution (DC0029)

```text
Detects abuse of Mono/.NET Core environments to execute VB-like scripts, often in environments with Office emulation or WINE. Focus is on rare invocations of scripting hosts like mono.exe or .NET shells, often seen in spam filtering or forensic labs with Office support.
```

### T1059.006 — Command and Scripting Interpreter: Python
`DET0063 / AN0172` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032), Network Traffic Content (DC0085)

```text
Detects Python execution via python.exe or py.exe with anomalous parent lineage (e.g., Office macros, LOLBAS), execution from unusual directories, or chained network/PowerShell/system-level activity.
```

`DET0063 / AN0173` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Script Execution (DC0029), Process Creation (DC0032), Command Execution (DC0064)

```text
Detects native Python or framework-based execution from Terminal, embedded apps, or launchd jobs. Flags network calls, persistence writes, or system enumeration after Python launch.
```

`DET0063 / AN0174` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032), Script Execution (DC0029)

```text
Detects Python execution from non-standard user contexts or cron jobs that invoke outbound traffic, access sensitive files, or perform process injection (e.g., ptrace or /proc memory maps).
```

`DET0063 / AN0175` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032), Command Execution (DC0064)

```text
Detects Python script or interpreter execution on ESXi hosts via embedded BusyBox shells, nested installations, or dropped files via SSH or datastore mount. Flags unusual scripting or post-compromise enumeration behavior.
```

### T1059.007 — Command and Scripting Interpreter: JavaScript
`DET0264 / AN0733` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Script Execution (DC0029), Module Load (DC0016)

```text
Detects JavaScript execution through WSH (wscript.exe, cscript.exe) or HTA (mshta.exe), particularly when spawned from Office macros, web browsers, or abnormal user paths. Correlates script execution with outbound network activity or system modification.
```

`DET0264 / AN0734` · Platforms: Linux, Windows, macOS · Log sources: Script Execution (DC0029), Process Creation (DC0032), Command Execution (DC0064)

```text
Detects JavaScript for Automation (JXA) via osascript or compiled scripts using OSAKit APIs. Flags execution involving system modification, inter-process scripting, or browser abuse.
```

`DET0264 / AN0735` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Script Execution (DC0029)

```text
Detects Node.js or JavaScript interpreter execution from web shells, cron jobs, or local users. Correlates execution with reverse shell behavior, file modifications, or abnormal outbound connections.
```

### T1059.008 — Command and Scripting Interpreter: Network Device CLI
`DET0142 / AN0399` · Platforms: Network Devices · Log sources: Command Execution (DC0064), Network Traffic Content (DC0085), User Account Authentication (DC0002)

```text
Detects unauthorized or anomalous use of command-line interfaces (CLI) on network devices. Focuses on remote access sessions (e.g., SSH/Telnet), privilege escalation within CLI sessions, execution of high-risk commands (e.g., config replace, terminal monitor, no logging), and configuration changes outside of approved windows.
```

### T1059.009 — Command and Scripting Interpreter: Cloud API
`DET0078 / AN0215` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Command Execution (DC0064), Cloud Service Modification (DC0069), User Account Authentication (DC0002)

```text
Detects adversarial use of cloud APIs for command execution, resource control, or reconnaissance. Focuses on CLI/SDK/scripting language abuse via stolen credentials or in-browser Cloud Shells. Monitors for anomalous API calls chained with authentication context shifts (e.g., stolen token -> privileged action) and cross-service impacts.
```

### T1059.010 — Command and Scripting Interpreter: AutoHotKey & AutoIT
`DET0332 / AN0942` · Platforms: Windows · Log sources: Process Creation (DC0032), File Creation (DC0039), Process Access (DC0035)

```text
Detects execution of AutoHotKey or AutoIT interpreters or compiled scripts used for unauthorized automation, command execution, or payload delivery, correlated with anomalous process lineage, command-line arguments, or script creation events.
```

### T1059.011 — Command and Scripting Interpreter: Lua
`DET0101 / AN0278` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032), File Creation (DC0039)

```text
Detects execution of Lua interpreters or scripts (.lua), especially when correlated with suspicious parent processes or file drop events, indicating malicious use of embedded scripting.
```

`DET0101 / AN0279` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032), File Metadata (DC0059)

```text
Detects invocation of lua or luajit interpreters by users or services outside of expected packages, chained with script drop or memory artifacts.
```

`DET0101 / AN0280` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Detects Lua script execution via native or 3rd party interpreters, chained with unsigned binaries or unexpected parent lineage.
```

`DET0101 / AN0281` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Script Execution (DC0029)

```text
Detects embedded Lua interpreter execution or script injection on devices supporting Lua scripting (e.g., routers, firewalls), often seen in modified firmware or abused APIs.
```

### T1059.012 — Command and Scripting Interpreter: Hypervisor CLI
`DET0558 / AN1537` · Platforms: ESXi · Log sources: Command Execution (DC0064), User Account Authentication (DC0002)

```text
Detects suspicious use of ESXi native CLI tools like esxcli and vim-cmd by unauthorized users or outside expected maintenance windows. Focus is on actions such as stopping VMs, reconfiguring network/firewall settings, and enabling SSH or logging.
```

### T1059.013 — Command and Scripting Interpreter: Container CLI/API
`DET0083 / AN0233` · Platforms: Containers · Log sources: Process Creation (DC0032), Container Start (DC0077), Container Creation (DC0072), Pod Creation (DC0019), Command Execution (DC0064)

```text
Execution of container orchestration commands (e.g., `docker exec`, `kubectl exec`) or API-driven interactions with running containers from unauthorized hosts or non-standard user contexts. Defender sees programmatic or interactive command execution within containers outside expected CI/CD tools or automation frameworks, often followed by file writes, privilege escalation, or lateral discovery.
```

### T1072 — Software Deployment Tools
_Also in: Lateral Movement (TA0008)_

`DET0223 / AN0623` · Platforms: Linux, Network Devices, SaaS, Windows, macOS · Log sources: Process Creation (DC0032), Application Log Content (DC0038)

```text
Detects SCCM, Intune, or remote push execution spawning scripts or binaries from SYSTEM context or unusual consoles (e.g., cmtrace.exe launching PowerShell or cmd.exe).
```

`DET0223 / AN0624` · Platforms: Linux, Network Devices, SaaS, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Detects remote scripts or binaries deployed via Puppet, Chef, Ansible, or shell scripts from orchestration servers executing outside maintenance windows or in unmanaged nodes.
```

`DET0223 / AN0625` · Platforms: Linux, Network Devices, SaaS, Windows, macOS · Log sources: Process Creation (DC0032), Application Log Content (DC0038)

```text
Detects script or binary execution initiated via JAMF, Munki, or custom MDM agents outside of baseline, or JAMF launching new Terminal or osascript processes from remote command payloads.
```

`DET0223 / AN0626` · Platforms: Linux, Network Devices, SaaS, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Detects cloud-native software deployment or management (e.g., SSM Run Command, Intune) initiating script execution on endpoints outside expected org IDs, admin groups, or maintenance windows.
```

`DET0223 / AN0627` · Platforms: Linux, Network Devices, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038), Network Traffic Flow (DC0078)

```text
Detects central router or switch config management tools (e.g., FortiManager, Cisco Prime) triggering device reboots or config pushes using abnormal accounts or IPs.
```

### T1106 — Native API
`DET0529 / AN1465` · Platforms: Linux, Windows, macOS · Log sources: Module Load (DC0016), Process Access (DC0035), Process Creation (DC0032)

```text
Unusual or suspicious processes loading critical native API DLLs (e.g., ntdll.dll, kernel32.dll) followed by direct syscall behavior, memory manipulation, or hollowing.
```

`DET0529 / AN1466` · Platforms: Linux, Windows, macOS · Log sources: Process Access (DC0035), Module Load (DC0016)

```text
Userland processes invoking syscall-heavy libraries (libc, glibc) followed by fork, mmap, or ptrace behavior commonly associated with code injection or memory manipulation.
```

`DET0529 / AN1467` · Platforms: Linux, Windows, macOS · Log sources: Module Load (DC0016), Process Creation (DC0032)

```text
Execution of processes that link to CoreServices or Foundation APIs followed by creation of memory regions, code execution, or abnormal library injection.
```

### T1127 — Trusted Developer Utilities Proxy Execution
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0172 / AN0488` · Platforms: Windows · Log sources: Process Creation (DC0032), Module Load (DC0016), File Creation (DC0039), Network Connection Creation (DC0082), Process Metadata (DC0034)

```text
A trusted/signed developer utility (parent) is executed in a non-developer context and (a) spawns suspicious children (e.g., powershell.exe, cmd.exe, rundll32.exe, regsvr32.exe, wscript.exe), (b) loads unsigned/user-writable DLLs, (c) writes and then runs a new PE from user-writable paths, and/or (d) immediately makes outbound network connections.
```

### T1127.001 — Trusted Developer Utilities Proxy Execution: MSBuild
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0556 / AN1535` · Platforms: Windows · Log sources: Process Creation (DC0032), Module Load (DC0016), File Creation (DC0039), Network Connection Creation (DC0082), Process Modification (DC0020), Process Access (DC0035), Process Metadata (DC0034), Script Execution (DC0029)

```text
MSBuild.exe is invoked outside expected developer/build contexts or with anomalous arguments (e.g., non-canonical paths, remote shares, Base64/obfuscated property values). Within a short window, it (a) spawns high-risk LOLBins/script interpreters, (b) writes new PE/DLL/script artifacts into user-writable paths and executes them, (c) loads unsigned/user-writable modules, (d) performs memory injection/thread creation into other processes, and/or (e) initiates outbound network connections.
```

### T1127.002 — Trusted Developer Utilities Proxy Execution: ClickOnce
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0191 / AN0550` · Platforms: Windows · Log sources: Process Creation (DC0032), Module Load (DC0016), Process Metadata (DC0034)

```text
Abuse of ClickOnce applications where rundll32.exe invokes dfshim.dll with ShOpenVerbApplication or dfsvc.exe spawns unexpected child processes or loads unsigned modules.
```

### T1127.003 — Trusted Developer Utilities Proxy Execution: JamPlus
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0585 / AN1610` · Platforms: Windows · Log sources: Process Creation (DC0032), File Creation (DC0039), Network Connection Creation (DC0082), Process Metadata (DC0034)

```text
Abuse of JamPlus.exe to launch malicious payloads via crafted .jam files, resulting in abnormal process creation, command execution, or artifact generation outside of standard development workflows.
```

### T1129 — Shared Modules
`DET0018 / AN0052` · Platforms: Linux, Windows, macOS · Log sources: Module Load (DC0016), File Creation (DC0039), Process Creation (DC0032), Network Connection Creation (DC0082), Process Metadata (DC0034)

```text
A process (often LOLBin or user-launched program) loads a DLL from a user-writable/UNC/Temp path or unsigned/invalid signer. Within a short window the DLL is (a) newly written to disk, (b) spawned as follow-on execution (rundll32/regsvr32), or (c) establishes outbound C2.
```

`DET0018 / AN0053` · Platforms: Linux, Windows, macOS · Log sources: Module Load (DC0016), Process Creation (DC0032), Process Metadata (DC0034), Network Traffic Content (DC0085)

```text
A process loads a shared object (.so) via dlopen/LD_PRELOAD/open from non-standard or temporary locations (e.g., /tmp, /dev/shm), especially shortly after that .so is written or fetched, or linked via manipulated environment variables (LD_PRELOAD/LD_LIBRARY_PATH).
```

`DET0018 / AN0054` · Platforms: Linux, Windows, macOS · Log sources: Module Load (DC0016), Process Creation (DC0032), File Access (DC0055)

```text
A process loads a non-system .dylib/.so via dyld (dlopen/dlsym) from user-writable locations (~/Library, /tmp) or after the library was recently created/downloaded, often followed by network egress or persistence.
```

### T1197 — BITS Jobs
_Also in: Persistence (TA0003), Stealth (formerly Defense Evasion) (TA0005)_

`DET0098 / AN0274` · Platforms: Windows · Log sources: Process Creation (DC0032), Network Connection Creation (DC0082), Command Execution (DC0064), Service Creation (DC0060)

```text
Behavioral chain: (1) An actor creates or modifies a BITS job via bitsadmin.exe, PowerShell BITS cmdlets, or COM; (2) the job performs HTTP(S)/SMB network transfers while the owning user is logged on; (3) upon job completion/error, BITS launches a notify command (SetNotifyCmdLine) from svchost.exe -k netsvcs -s BITS, often establishing persistence by keeping long-lived jobs. The strategy correlates process creation, command/script telemetry, BITS-Client operational events, and network connections initiated by BITS.
```

### T1203 — Exploitation for Client Execution
`DET0287 / AN0797` · Platforms: Linux, Windows, macOS · Log sources: Application Log Content (DC0038), File Creation (DC0039), Process Creation (DC0032), Network Connection Creation (DC0082)

```text
Cause→effect chain: (1) A client app (browser, Office, PDF/Flash/reader) experiences a crash/abnormal exit or loads from an unusual location, then (2) drops or modifies a file in user-writable paths, and/or (3) spawns an unexpected child (e.g., powershell/cmd/mshta/rundll32/wscript/installer), and (4) establishes outbound C2-like connections shortly after. Correlate application logs, file writes, process lineage, and network egress within a short window.
```

`DET0287 / AN0798` · Platforms: Linux, Windows, macOS · Log sources: Application Log Content (DC0038), File Access (DC0055), File Creation (DC0039), File Modification (DC0061), Process Creation (DC0032), Network Traffic Flow (DC0078)

```text
Cause→effect chain: (1) Browser/Office/reader process logs crash/segfault or abnormal sandbox message, (2) new executable/script/write occurs in $HOME (Downloads, ~/.cache, /tmp), (3) unexpected child like curl/wget/bash/python opens network connections soon after.
```

`DET0287 / AN0799` · Platforms: Linux, Windows, macOS · Log sources: Application Log Content (DC0038), File Modification (DC0061), Process Creation (DC0032), Network Traffic Flow (DC0078)

```text
Cause→effect chain: (1) App crash/abnormal termination in unified logs for Safari/Chrome/Office/Preview, (2) new files/scripts in ~/Library, ~/Downloads, /private/var/folders/*, (3) unexpected child (osascript, zsh, bash, curl) spawned by those apps, (4) new outbound connections.
```

### T1204 — User Execution
`DET0478 / AN1314` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Application Log Content (DC0038), File Creation (DC0039), Process Creation (DC0032), Network Connection Creation (DC0082)

```text
Cause→effect chain: (1) User-facing app (Office/PDF/archiver/browser) records an open/click or abnormal event, then (2) a downloaded file is created in a user-writable path and/or decompressed, (3) the parent user app spawns a living-off-the-land binary (e.g., powershell/cmd/mshta/rundll32/msiexec/wscript/expand/zip) or installer, and (4) immediate outbound HTTP(S)/DNS/SMB from the same lineage.
```

`DET0478 / AN1315` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Application Log Content (DC0038), File Access (DC0055), File Creation (DC0039), File Modification (DC0061), Process Creation (DC0032), Network Connection Creation (DC0082)

```text
Cause→effect chain: (1) User app/browser/archiver logs an open/click or abnormal exit, (2) new executable/script/archive extracted into $HOME/Downloads, /tmp, or ~/.cache, (3) parent app spawns shell/interpreter (bash/sh/python/node/curl/wget) or desktop file, and (4) new outbound connection(s) from the child lineage.
```

`DET0478 / AN1316` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Application Log Content (DC0038), File Creation (DC0039), Process Creation (DC0032), Network Connection Creation (DC0082)

```text
Cause→effect chain: (1) unified logs show application open/click or crash for Safari/Chrome/Office/Preview/archiver, (2) file write/extraction into ~/Downloads, /private/var/folders/* or ~/Library, (3) parent app spawns osascript/bash/zsh/curl/python or opens a quarantined app with Gatekeeper prompts, (4) network egress from child.
```

`DET0478 / AN1317` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Container Creation (DC0072), Container Start (DC0077), Network Traffic Content (DC0085)

```text
Cause→effect chain in CI/dev desktops: (1) user triggers container run/pull after opening a doc/link/script, (2) newly created image/container uses unexpected external registry or entrypoint, (3) container starts and immediately egresses to suspicious destinations.
```

`DET0478 / AN1318` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Instance Creation (DC0076), Instance Start (DC0080), Network Traffic Content (DC0085)

```text
Cause→effect chain in cloud consoles: (1) user clicks link then invokes instance/image creation via API, (2) instance/image originates from external AMI or unknown image, (3) instance immediately egresses or retrieves payloads.
```

### T1204.001 — User Execution: Malicious Link
`DET0066 / AN0178` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Network Connection Creation (DC0082), File Creation (DC0039), Network Traffic Content (DC0085)

```text
Behavioral chain: (1) a user-facing app (browser/Office/email client) launches a URL or handles a link, then (2) the same process lineage makes an outbound connection to an untrusted domain/IP, (3) a file is downloaded or unpacked to a user-writable location shortly after the click. Optional enrichment: subsequent child execution by LOLBINs.
```

`DET0066 / AN0179` · Platforms: Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082), File Creation (DC0039), Network Traffic Content (DC0085)

```text
Behavioral chain: (1) browser/office/GUI mail client opens a URL, (2) outbound connection to untrusted domain, (3) a new file is saved in $HOME/Downloads, /tmp, or cache immediately after.
```

`DET0066 / AN0180` · Platforms: Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085), Network Connection Creation (DC0082), File Creation (DC0039)

```text
Behavioral chain: (1) Safari/Chrome/Firefox/Office handles a URL; unified logs show open/click or LSQuarantine assignment, (2) outbound connection to untrusted domain, (3) a new file appears in ~/Downloads or /private/var/folders/* with quarantine flag.
```

### T1204.002 — User Execution: Malicious File
`DET0294 / AN0819` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039), Process Creation (DC0032), File Metadata (DC0059)

```text
User opens a file delivered by email, web, chat, or share. The handler application (Word/PDF reader/archiver) creates a file in user-controlled paths (Downloads, Temp, Desktop) and then spawns a new or unusual child process (e.g., powershell.exe, wscript.exe, cmd.exe, regsvr32.exe, rundll32.exe, msiexec.exe). Optional precursors include FileStreamCreated (URL/UNC) and Office → system32 batch writes.
```

`DET0294 / AN0820` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Creation (DC0039)

```text
User opens a downloaded document/installer leading to EndpointSecurity file create in ~/Downloads or ~/Library paths then an exec of a suspicious utility (osascript, bash/zsh, curl, chmod, open with -a Terminal). Correlates File Creation with subsequent process exec and, optionally, quarantine/LSQuarantine events.
```

`DET0294 / AN0821` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039), Process Creation (DC0032)

```text
User or desktop application writes a new file to ~/Downloads, /tmp, or mounted removable media followed by execve of a risky interpreter/loader (bash, sh, python, perl, php, node, curl|wget piping to sh, ld.so, rdesktop, xdg-open - with unusual args). Uses auditd PATH+SYSCALL (open/creat/write/rename) with execve event linking.
```

### T1204.003 — User Execution: Malicious Image
`DET0248 / AN0691` · Platforms: Containers, IaaS · Log sources: Image Creation (DC0015), Container Creation (DC0072), Container Start (DC0077), Command Execution (DC0064), Network Traffic Content (DC0085)

```text
CONTAINERS (Docker/K8s/containerd): A user pulls an untrusted image from a public/unknown registry and then creates/starts a container from that image. Shortly after start, the container spawns unexpected utilities (e.g., curl/wget/bash/python), or makes outbound network connections atypical for the namespace/workload. The analytic correlates Image Creation/Download → Container Creation → Container Start → Command Execution/Network activity within a short window and with a consistent image digest.
```

`DET0248 / AN0692` · Platforms: Containers, IaaS · Log sources: Instance Start (DC0080), Instance Creation (DC0076), Process Creation (DC0032), Network Traffic Content (DC0085)

```text
IAAS (Cloud images/VMs): A new VM/instance is launched from a non-approved or newly-seen image (AMI/GCP Image/Azure Image). On first boot, cloud-init/user-data or embedded agents download code, spawn system utilities, or open outbound C2/mining traffic. The analytic correlates Instance/Image Creation → Instance Start → in-guest Process/Command Execution and/or anomalous network traffic.
```

### T1204.004 — User Execution: Malicious Copy and Paste
`DET0340 / AN0962` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Command Execution (DC0064), File Creation (DC0039), Network Connection Creation (DC0082), Network Traffic Content (DC0085)

```text
A user is socially engineered (web page, email, document) to open Run/PowerShell/CMD and paste an obfuscated one-liner. The chain is: (1) user context active in a browser/email/office app → (2) process creation of a command interpreter with suspicious arguments (base64/Invoke-Expression/web download/pipeline to shell) → (3) optional file drop in %TEMP% or %APPDATA% → (4) outbound network connection to an external domain. Events are correlated within a short window and with consistent user/session.
```

`DET0340 / AN0963` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Creation (DC0039), Network Connection Creation (DC0082)

```text
User pastes a multi-line or one-liner into a terminal (bash/zsh) that downloads/decodes and executes content. Chain: terminal exec of curl/wget/bash/sh with pipe to interpreter or base64-decode → transient file under /tmp|~/.cache → immediate outbound egress.
```

`DET0340 / AN0964` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Command Execution (DC0064), File Creation (DC0039), Network Traffic Content (DC0085)

```text
User pastes an obfuscated command into Terminal.app/iTerm2 that decodes or downloads code and executes. Detects Terminal/iTerm2 spawning bash/zsh/python with suspicious pipeline/base64 patterns followed by file writes in ~/Library or /tmp and outbound network connections.
```

### T1204.005 — User Execution: Malicious Library
`DET0252 / AN0698` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Creation (DC0039), Network Traffic Content (DC0085)

```text
User-initiated installation of Python (pip), NodeJS (npm), or other language libraries, followed by unexpected network connections, credential access, or startup file modifications. Defender sees `pip install` or `npm install` commands run by a non-root user, followed shortly by new `.py`, `.sh`, or `.js` files in hidden directories, or interpreter-based execution during boot/login.
```

`DET0252 / AN0699` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Creation (DC0039)

```text
Execution of `pip.exe`, `npm.cmd`, or MSI installers within user context, followed by script interpreter startup (e.g., python.exe) or PowerShell with unusual child processes or file writes in `%APPDATA%`, `%TEMP%`, or `%LOCALAPPDATA%`. Defender correlates command-line install tools with Sysmon and Event Logs to trace downstream behavior.
```

`DET0252 / AN0700` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Metadata (DC0059), Network Connection Creation (DC0082)

```text
Execution of Homebrew, pip3, npm, or manually downloaded PKGs from Terminal or shell, followed by the creation of startup agents, interpreter spawns, or outbound connections to unfamiliar domains. Defender links Terminal commands to plist creation, unsigned binary launches, and `python3` or `node` processes connecting to remote endpoints.
```

### T1559 — Inter-Process Communication
`DET0493 / AN1357` · Platforms: Linux, Windows, macOS · Log sources: Process Access (DC0035), Named Pipe Metadata (DC0048)

```text
Detects anomalous use of COM, DDE, or named pipes for execution. Correlates creation or access of IPC mechanisms (e.g., named pipes, COM objects) with unusual parent-child process relationships or code injection patterns (e.g., Office spawning cmd.exe via DDE).
```

`DET0493 / AN1358` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Access (DC0055)

```text
Detects abuse of UNIX domain sockets, pipes, or message queues for unauthorized code execution. Correlates unexpected socket creation with suspicious binaries, abnormal shell pipelines, or injected processes establishing IPC channels.
```

`DET0493 / AN1359` · Platforms: Linux, Windows, macOS · Log sources: Process Access (DC0035), Script Execution (DC0029)

```text
Detects anomalous use of Mach ports, Apple Events, or XPC services for inter-process execution or code injection. Focuses on unexpected processes attempting to send privileged Apple Events (e.g., automation scripts injecting into security-sensitive apps).
```

### T1559.001 — Inter-Process Communication: Component Object Model
`DET0224 / AN0628` · Platforms: Windows · Log sources: Process Creation (DC0032), Module Load (DC0016), Windows Registry Key Access (DC0050)

```text
Detects anomalous use of COM objects for execution, such as Office applications spawning scripting engines, enumeration of COM interfaces via registry queries, or processes loading atypical DLLs through COM activation. Correlates process creation, module loads, and registry queries to flag suspicious COM-based code execution or persistence.
```

### T1559.002 — Inter-Process Communication: Dynamic Data Exchange
`DET0504 / AN1393` · Platforms: Windows · Log sources: Process Creation (DC0032), Module Load (DC0016), Windows Registry Key Access (DC0050)

```text
Detects anomalous use of Dynamic Data Exchange (DDE) for code execution, such as Office applications (WINWORD.EXE, EXCEL.EXE) spawning command interpreters, or loading unusual modules through DDEAUTO/DDE formulas. Correlates suspicious parent-child process relationships, registry keys enabling DDE, and module loads inconsistent with normal Office usage.
```

### T1559.003 — Inter-Process Communication: XPC Services
`DET0335 / AN0948` · Platforms: macOS · Log sources: Process Access (DC0035), Process Creation (DC0032), Named Pipe Metadata (DC0048)

```text
Detects anomalous use of macOS XPC services for code execution. Monitors for processes invoking privileged XPC daemons with abnormal parameters, unexpected binaries communicating over NSXPCConnection, or helper tools executing code outside of their expected parent process lineage. Correlates process access attempts to system-level daemons, privilege escalations via XPC misconfigurations, and injection of malicious payloads through inter-process communication.
```

### T1569 — System Services
`DET0279 / AN0778` · Platforms: Linux, Windows, macOS · Log sources: Service Creation (DC0060), Process Creation (DC0032), Windows Registry Key Modification (DC0063)

```text
Monitor for abnormal creation or modification of Windows services (e.g., via sc.exe, PowerShell, or API calls) that load non-standard executables. Correlate registry changes in service keys with service creation events and process execution to detect service abuse for persistence or execution.
```

`DET0279 / AN0779` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Service Creation (DC0060), File Modification (DC0061)

```text
Detect unusual invocations of systemctl, service, or init scripts creating or modifying daemons. Monitor audit logs for execution of binaries from unexpected paths linked to service start/stop activity.
```

`DET0279 / AN0780` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Modification (DC0061)

```text
Monitor launchd service definitions and property list (.plist) modifications for non-standard executables. Detect unauthorized processes registered as launch daemons or agents.
```

### T1569.001 — System Services: Launchctl
`DET0265 / AN0736` · Platforms: macOS · Log sources: Command Execution (DC0064), File Modification (DC0061), Process Creation (DC0032), Service Creation (DC0060)

```text
Abuse of launchctl to execute or manage Launch Agents and Daemons. Defender perspective: correlation of suspicious plist file creation or modification in LaunchAgents/LaunchDaemons directories with subsequent execution of the launchctl command. Abnormal executable paths (e.g., /tmp, /Shared) or launchctl activity followed by network connections are highly suspicious.
```

### T1569.002 — System Services: Service Execution
`DET0421 / AN1185` · Platforms: Windows · Log sources: Service Creation (DC0060), Process Creation (DC0032), Windows Registry Key Modification (DC0063), Network Connection Creation (DC0082)

```text
Detection focuses on abnormal service executions initiated via service control manager APIs, sc.exe, net.exe, or PsExec creating temporary services. Defenders observe process creation of services.exe spawning non-standard binaries, registry changes in service keys followed by rapid execution, and network connections originating from processes tied to transient services. Correlation across process lineage, registry activity, and service logs provides strong signals of malicious service execution.
```

### T1569.003 — System Services: Systemctl
`DET0073 / AN0200` · Platforms: Linux · Log sources: Command Execution (DC0064), File Modification (DC0061), Process Creation (DC0032), Service Creation (DC0060)

```text
Abuse of systemctl to execute commands or manage systemd services. Defender perspective: correlate suspicious service creation or modification with execution of systemctl subcommands such as start, enable, or status. Detect cases where systemctl is used to load services from unusual locations (e.g., /tmp, /dev/shm) or where new service units are created outside of expected administrative workflows.
```

### T1574 — Hijack Execution Flow
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0218 / AN0609` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Module Load (DC0016), Windows Registry Key Modification (DC0063), File Creation (DC0039)

```text
Unusual modifications to service binary paths, registry keys, or DLL load paths resulting in alternate execution flow. Defender observes registry key modifications, suspicious file writes into system directories, and processes loading libraries from abnormal paths.
```

`DET0218 / AN0610` · Platforms: Linux, Windows, macOS · Log sources: File Modification (DC0061), Service Metadata (DC0041), Process Creation (DC0032)

```text
Adversary manipulation of shared library paths, environment variables, or replacement of service binaries. Defender observes suspicious modifications in /etc/ld.so.preload, service config changes, or file writes replacing existing executables.
```

`DET0218 / AN0611` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Modification (DC0061), Module Load (DC0016)

```text
Abuse of DYLD_INSERT_LIBRARIES or hijacking framework paths for malicious libraries. Defender observes processes invoking abnormal dylibs, modified plist files, or persistence entries pointing to altered binaries.
```

### T1574.001 — Hijack Execution Flow: DLL
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0201 / AN0577` · Platforms: Windows · Log sources: File Creation (DC0039), File Metadata (DC0059), Module Load (DC0016), Windows Registry Key Modification (DC0063), Process Creation (DC0032)

```text
DLL hijacking behaviors including unexpected DLL loads from non-standard directories, replacement of DLLs, phantom DLL insertion, redirection file creation, and substitution of legitimate DLLs. Defender correlates file system modifications, registry changes, and module load telemetry to detect abnormal DLL behavior in trusted processes.
```

### T1574.004 — Hijack Execution Flow: Dylib Hijacking
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0152 / AN0435` · Platforms: macOS · Log sources: Module Load (DC0016), File Creation (DC0039), File Modification (DC0061)

```text
Detection focuses on adversaries placing or modifying malicious dylibs in locations searched by legitimate applications. From the defender’s perspective, observable patterns include unexpected creation or modification of dylib files in application bundle paths, unusual module loads by processes compared to historical baselines, and execution of applications loading dylibs from suspicious directories (e.g., /tmp, user-controlled paths). Correlation across file system changes, process execution, and module loads provides high-fidelity detection.
```

### T1574.005 — Hijack Execution Flow: Executable Installer File Permissions Weakness
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0038 / AN0108` · Platforms: Windows · Log sources: File Creation (DC0039), File Metadata (DC0059), Process Creation (DC0032), Module Load (DC0016)

```text
Executables written or modified in installer directories (e.g., %TEMP% subdirectories or Program Files installer paths) followed by execution under elevated context. Defender observes abnormal file replacement activity, process creation by installer processes pointing to attacker-supplied binaries, and unexpected module loads in elevated processes.
```

### T1574.006 — Hijack Execution Flow: Dynamic Linker Hijacking
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0435 / AN1209` · Platforms: Linux, macOS · Log sources: Process Creation (DC0032), File Creation (DC0039), Process Metadata (DC0034)

```text
Detection focuses on identifying abuse of LD_PRELOAD and related linker variables. Defender perspective: monitor unexpected setting or modification of LD_PRELOAD in shell initialization scripts or environment exports, file creation of suspicious shared libraries, and correlation of these modifications with anomalous process execution. Key signals include execve events with LD_PRELOAD defined, newly created .so files in user directories, and processes hooking libc functions exhibiting abnormal behavior.
```

`DET0435 / AN1210` · Platforms: Linux, macOS · Log sources: Process Creation (DC0032), File Modification (DC0061), Module Load (DC0016)

```text
Detection centers on DYLD_INSERT_LIBRARIES and DYLD_LIBRARY_PATH abuse. Defender perspective: monitor for modification of these environment variables in shell or plist files, file creation of dylibs in user-controlled paths, and correlation of environment variable usage with unexpected module loads by user applications. Suspicious indicators include processes with DYLD_INSERT_LIBRARIES set, execution of applications loading untrusted dylibs, and anomalies in module load history.
```

### T1574.007 — Hijack Execution Flow: Path Interception by PATH Environment Variable
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0004 / AN0009` · Platforms: Linux, Windows, macOS · Log sources: Windows Registry Key Modification (DC0063), File Creation (DC0039), Process Creation (DC0032)

```text
Abnormal modification of the PATH environment variable or registry keys controlling system paths, combined with execution of binaries named after legitimate system tools from user-writable directories. Defender correlates registry modifications, file creation of suspicious binaries, and process execution paths inconsistent with baseline system directories.
```

`DET0004 / AN0010` · Platforms: Linux, Windows, macOS · Log sources: File Modification (DC0061), Process Creation (DC0032)

```text
User modification of the $PATH environment variable in shell configuration files or direct runtime PATH changes, followed by execution of binaries from user-controlled directories. Defender observes file edits to ~/.bashrc, ~/.profile, or /etc/paths.d and process execution resolving to unexpected binary locations.
```

`DET0004 / AN0011` · Platforms: Linux, Windows, macOS · Log sources: File Modification (DC0061), Process Creation (DC0032)

```text
Modification of PATH or HOME environment variables through shell config files, launchctl, or /etc/paths.d entries, combined with process execution from attacker-controlled directories. Defender correlates file changes in /etc/paths.d with process execution resolving to malicious binaries.
```

### T1574.008 — Hijack Execution Flow: Path Interception by Search Order Hijacking
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0564 / AN1560` · Platforms: Windows · Log sources: File Creation (DC0039), File Metadata (DC0059), Process Creation (DC0032)

```text
Processes executing binaries named after legitimate system utilities (e.g., net.exe, findstr.exe, python.exe) from non-standard or application-specific directories, combined with file creation or modification events for such binaries. Defender correlates file writes in vulnerable directories, process execution paths inconsistent with baseline system paths, and abnormal parent-child relationships in process lineage.
```

### T1574.009 — Hijack Execution Flow: Path Interception by Unquoted Path
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0064 / AN0176` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063), File Creation (DC0039), Process Creation (DC0032), File Metadata (DC0059)

```text
Unquoted service or shortcut paths that contain spaces and allow path interception by higher-level executables. Defender observes registry service configurations with unquoted paths, file creation of executables in parent directories of unquoted paths, and subsequent process execution from unexpected locations.
```

### T1574.010 — Hijack Execution Flow: Services File Permissions Weakness
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0436 / AN1211` · Platforms: Windows · Log sources: File Creation (DC0039), File Metadata (DC0059), Service Creation (DC0060), Process Creation (DC0032)

```text
Modification or replacement of service executables due to weak file or directory permissions. Defender observes file writes to service binary paths, unexpected modifications of executables associated with registered services, and subsequent service execution of attacker-supplied binaries under elevated permissions.
```

### T1574.011 — Hijack Execution Flow: Services Registry Permissions Weakness
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0427 / AN1195` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063), Service Modification (DC0065), Process Creation (DC0032)

```text
Unauthorized modification of service-related registry keys such as ImagePath, FailureCommand, ServiceDll, or Performance/Parameters keys. Defender correlates registry modifications, anomalous service metadata changes, and subsequent service process executions that deviate from baseline configurations.
```

### T1574.012 — Hijack Execution Flow: COR_PROFILER
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0479 / AN1319` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063), Process Creation (DC0032), Module Load (DC0016), File Creation (DC0039)

```text
Modification of COR_PROFILER-related environment variables or Registry keys (COR_ENABLE_PROFILING, COR_PROFILER, COR_PROFILER_PATH), combined with anomalous .NET process creation or unmanaged DLL loads. Defender observes registry modifications, suspicious process creation with altered environment variables, and profiler DLLs loaded unexpectedly into .NET CLR processes.
```

### T1574.013 — Hijack Execution Flow: KernelCallbackTable
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0577 / AN1593` · Platforms: Windows · Log sources: Process Access (DC0035), Process Creation (DC0032), OS API Execution (DC0021)

```text
Unexpected modification of the KernelCallbackTable in a process’s PEB followed by invocation of modified callback functions (e.g., fnCOPYDATA) through Windows messages. Defender observes suspicious API call chains such as NtQueryInformationProcess → WriteProcessMemory → abnormal GUI callback execution, often correlating to anomalous process behavior such as network activity or code injection.
```

### T1574.014 — Hijack Execution Flow: AppDomainManager
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0517 / AN1433` · Platforms: Windows · Log sources: Process Creation (DC0032), File Creation (DC0039), Module Load (DC0016)

```text
Detection focuses on unauthorized manipulation of .NET AppDomainManager behavior. Defenders may observe suspicious creation of new AppDomains within trusted processes, anomalous loading of assemblies via non-standard configuration files, or registry/environment variable changes redirecting AppDomainManager to malicious assemblies. Correlated events include config file tampering, new process creation of .NET host processes (e.g., w3wp.exe, powershell.exe) with modified runtime parameters, and module loads of unusual or unsigned .NET DLLs.
```

### T1609 — Container Administration Command
`DET0065 / AN0177` · Platforms: Containers · Log sources: Command Execution (DC0064), Process Creation (DC0032)

```text
Defenders may detect abuse of container administration commands by observing anomalous use of management utilities (`docker exec`, `kubectl exec`, or API calls to kubelet) correlated with unexpected process creation inside containers. Behavioral chains include unauthorized API requests followed by command execution within running pods or containers, often originating from unusual user accounts, automation scripts, or IP addresses outside the expected cluster management plane.
```

### T1610 — Deploy Container
`DET0249 / AN0693` · Platforms: Containers · Log sources: Application Log Content (DC0038), Container Start (DC0077), Process Creation (DC0032), Network Traffic Content (DC0085)

```text
Remote/API driven creation **and** start of a container whose image is not on an allow‑list (or is tagged `latest`), executed by a non-admin principal, and/or started with risky runtime attributes (e.g., `--privileged`, host PID/NET namespaces, sensitive host path mounts, capability adds). Correlates *create* ➜ *start* ➜ first network/process actions from that container within a short time window.
```

### T1648 — Serverless Execution
`DET0374 / AN1053` · Platforms: IaaS, Office Suite, SaaS · Log sources: Cloud Service Modification (DC0069), Application Log Content (DC0038)

```text
Correlate creation or modification of serverless functions (e.g., AWS Lambda, GCP Cloud Functions, Azure Functions) with anomalous IAM role assignments or permissions escalation events. Detect subsequent executions of newly created functions that perform unexpected actions such as spawning outbound network connections, accessing sensitive resources, or creating additional credentials.
```

`DET0374 / AN1054` · Platforms: IaaS, Office Suite, SaaS · Log sources: Cloud Service Modification (DC0069), Application Log Content (DC0038)

```text
Monitor for creation of new Power Automate flows or equivalent automation scripts that trigger on user or file events. Detect anomalous actions performed by these automations, such as email forwarding, anonymous link creation, or unexpected API calls to external endpoints.
```

`DET0374 / AN1055` · Platforms: IaaS, Office Suite, SaaS · Log sources: Cloud Service Modification (DC0069), Application Log Content (DC0038)

```text
Track creation or update of SaaS automation scripts (e.g., Google Workspace Apps Script). Detect when these scripts are bound to user events such as file opens or account modifications, and correlate with subsequent abnormal API calls that exfiltrate or modify user data.
```

### T1651 — Cloud Administration Command
`DET0545 / AN1502` · Platforms: IaaS · Log sources: Command Execution (DC0064), Script Execution (DC0029), Process Creation (DC0032)

```text
Monitor for suspicious use of cloud-native administrative command services (e.g., AWS Systems Manager Run Command, Azure RunCommand, GCP OS Config) to execute code inside VMs. Detect anomalies such as commands/scripts executed by unexpected users, execution outside of maintenance windows, or commands initiated by service accounts not normally tied to administration. Correlate cloud control-plane activity logs with host-level execution (process creation, script execution) to validate if commands materialized inside the guest OS.
```

### T1674 — Input Injection
`DET0568 / AN1567` · Platforms: Linux, Windows, macOS · Log sources: Drive Creation (DC0042), Process Creation (DC0032), Command Execution (DC0064)

```text
Detects suspicious USB HID device enumeration and keystroke injection patterns, such as rapid sequences of input with no user context, scripts executed through simulated keystrokes, or rogue devices presenting themselves as keyboards.
```

`DET0568 / AN1568` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Drive Creation (DC0042)

```text
Detects USB HID device enumeration under `/sys/bus/usb/devices/` and rapid keystroke injection resulting in command execution such as bash or Python scripts launched without interactive user activity.
```

`DET0568 / AN1569` · Platforms: Linux, Windows, macOS · Log sources: Drive Creation (DC0042), Script Execution (DC0029)

```text
Detects abnormal HID device enumeration via I/O Registry (ioreg -p IOUSB) and keystroke injection targeting AppleScript, osascript, or PowerShell equivalents. Defender correlates new USB device connections with rapid script execution.
```

### T1675 — ESXi Administration Command
`DET0232 / AN0646` · Platforms: ESXi · Log sources: Application Log Content (DC0038)

```text
Detects anomalous usage of ESXi Guest Operations APIs such as StartProgramInGuest, ListProcessesInGuest, ListFileInGuest, or InitiateFileTransferFromGuest. Defender perspective focuses on unusual frequency of guest API calls, invocation from unexpected management accounts, or execution outside of business hours. These correlated signals indicate adversarial abuse of ESXi administrative services to run commands on guest VMs.
```

### T1677 — Poisoned Pipeline Execution
`DET0533 / AN1473` · Platforms: SaaS · Log sources: Cloud Service Modification (DC0069), Cloud Service Metadata (DC0070), Cloud Storage Access (DC0025), File Metadata (DC0059), Command Execution (DC0064)

```text
Detects anomalous CI/CD workflow execution originating from forked repositories, with pull request (PR) metadata or commit messages containing suspicious patterns (e.g., encoded payloads), coupled with the use of insecure pipeline triggers like `pull_request_target` or excessive API usage of CI/CD secrets. Correlation with unusual artifact generation or secret exfiltration via encoded or external network destination URLs confirms suspicious behavior.
```


# Persistence (TA0003)

### T1037 — Boot or Logon Initialization Scripts
_Also in: Privilege Escalation (TA0004)_

`DET0112 / AN0311` · Platforms: Windows · Log sources: Process Creation (DC0032); Windows Registry Key Modification (DC0063); Scheduled Job Creation (DC0001)

```text
Monitoring modification and execution of user or system logon scripts such as in registry Run keys or startup folders.
```

`DET0112 / AN0312` · Platforms: Linux · Log sources: Process Creation (DC0032); File Metadata (DC0059); File Modification (DC0061)

```text
Detection of changes or execution of shell initialization scripts like .bashrc, .profile, or /etc/profile for persistence.
```

`DET0112 / AN0313` · Platforms: macOS · Log sources: Script Execution (DC0029); File Access (DC0055); Service Metadata (DC0041)

```text
Monitoring for modification and execution of login hook scripts or LaunchAgents/LaunchDaemons used for persistence.
```

`DET0112 / AN0314` · Platforms: ESXi · Log sources: Script Execution (DC0029); File Modification (DC0061)

```text
Detection of modification to ESXi rc.local.d or rc scripts that are used to execute on boot.
```

`DET0112 / AN0315` · Platforms: Network Devices · Log sources: File Modification (DC0061)

```text
Detection of changes to device startup-config files that include boot scripts or scheduled execution routines.
```

### T1037.001 — Boot or Logon Initialization Scripts: Logon Script (Windows)
_Also in: Privilege Escalation (TA0004)_

`DET0072 / AN0199` · Platforms: Windows · Log sources: File Access (DC0055); Script Execution (DC0029); Logon Session Creation (DC0067); Process Creation (DC0032)

```text
Detects adversary use of logon script configuration via Group Policy or user object attributes, followed by script execution post-authentication. Behavior includes modification of script path or file, then process execution under user logon context.
```

### T1037.002 — Boot or Logon Initialization Scripts: Login Hook
_Also in: Privilege Escalation (TA0004)_

`DET0244 / AN0682` · Platforms: macOS · Log sources: Process Creation (DC0032); File Modification (DC0061)

```text
Detection of persistent login hooks configured via defaults or plist modifications that result in execution of scripts or binaries at user login, breaking expected parent-child process lineage.
```

### T1037.003 — Boot or Logon Initialization Scripts: Network Logon Script
_Also in: Privilege Escalation (TA0004)_

`DET0367 / AN1034` · Platforms: Windows · Log sources: Network Share Access (DC0102); Process Creation (DC0032); Script Execution (DC0029)

```text
Correlates Group Policy updates that configure network logon scripts with subsequent remote file execution behaviors triggered by user logons to identify potential persistence or execution chains tied to adversarial manipulation of logon scripts.
```

### T1037.004 — Boot or Logon Initialization Scripts: RC Scripts
_Also in: Privilege Escalation (TA0004)_

`DET0237 / AN0658` · Platforms: Linux · Log sources: Process Creation (DC0032); Script Execution (DC0029)

```text
Detection of modified or newly created /etc/rc.local or /etc/init.d scripts followed by suspicious execution during system startup.
```

`DET0237 / AN0659` · Platforms: macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Detection of edits or additions to /etc/rc.common, /Library/StartupItems, or /System/Library/StartupItems and associated script execution during login or reboot.
```

`DET0237 / AN0660` · Platforms: ESXi · Log sources: Command Execution (DC0064); File Modification (DC0061)

```text
Detection of changes to /etc/rc.local.d/local.sh or rc.local during post-boot script execution with abnormal commands or additions.
```

`DET0237 / AN0661` · Platforms: Network Devices · Log sources: File Modification (DC0061); Command Execution (DC0064)

```text
Detection of modified boot-time configuration scripts that persist malicious CLI commands across reboots.
```

### T1037.005 — Boot or Logon Initialization Scripts: Startup Items
_Also in: Privilege Escalation (TA0004)_

`DET0429 / AN1197` · Platforms: macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Detects the modification or addition of Launch Agents or Startup Items to establish persistence. Adversaries may write plist or executable files to ~/Library/LaunchAgents/, /Library/StartupItems/, or similar directories and configure them to run at user or system boot. Detection requires correlating file creation or modification events with subsequent user logon or boot-time process execution.
```

### T1098 — Account Manipulation
_Also in: Privilege Escalation (TA0004)_

`DET0096 / AN0265` · Platforms: Windows · Log sources: User Account Modification (DC0010); Process Creation (DC0032)

```text
Account attribute changes (e.g., password set, group membership, servicePrincipalName, logon hours) correlated with unusual process lineage or timing, indicating privilege escalation or persistence via valid accounts.
```

`DET0096 / AN0266` · Platforms: Linux · Log sources: User Account Modification (DC0010); File Modification (DC0061)

```text
Use of native tools or scripting (e.g., `usermod`, `passwd`, `groupmod`) to escalate permissions or persist access on existing users, correlated with login or process events.
```

`DET0096 / AN0267` · Platforms: macOS · Log sources: User Account Modification (DC0010)

```text
Modifications to user accounts via `dscl`, `pwpolicy`, or System Preferences CLI (`sysadminctl`) that alter user groups, enable root, or bypass MDM restrictions.
```

`DET0096 / AN0268` · Platforms: Identity Provider · Log sources: User Account Modification (DC0010)

```text
Modifications to SSO/SAML user attributes (e.g., `isAdmin`, `role`, MFA bypass, App assignments) often through CLI, API, or rogue IdP apps.
```

`DET0096 / AN0269` · Platforms: ESXi · Log sources: Active Directory Object Modification (DC0066)

```text
Addition of new users or changes to role permissions (e.g., ReadOnly -> Admin) via API or vSphere Client, particularly from non-jumpbox IPs.
```

`DET0096 / AN0270` · Platforms: SaaS · Log sources: User Account Modification (DC0010)

```text
Role escalation (e.g., Editor → Owner) in cloud collaboration tools (Google Workspace, O365) or file sharing apps to maintain elevated access.
```

### T1098.001 — Account Manipulation: Additional Cloud Credentials
_Also in: Privilege Escalation (TA0004)_

`DET0531 / AN1469` · Platforms: Identity Provider · Log sources: User Account Modification (DC0010)

```text
Addition of credentials (keys, app passwords, x.509 certs) to existing cloud accounts, service principals, or OAuth apps via portal or API by non-standard identities or IP ranges.
```

`DET0531 / AN1470` · Platforms: IaaS · Log sources: Active Directory Object Creation (DC0087); User Account Modification (DC0010)

```text
Cloud API usage to create/import SSH keys or generate new access keys (CreateAccessKey, ImportKeyPair, CreateLoginProfile) from non-console access or unusual principals.
```

`DET0531 / AN1471` · Platforms: SaaS · Log sources: User Account Modification (DC0010); Active Directory Object Modification (DC0066)

```text
Credential-related configuration changes in productivity apps, such as API key creation in Google Workspace, app tokens in Slack, or user-level OAuth credentials in M365.
```

### T1098.002 — Account Manipulation: Additional Email Delegate Permissions
_Also in: Privilege Escalation (TA0004)_

`DET0373 / AN1051` · Platforms: Office Suite · Log sources: User Account Modification (DC0010)

```text
Detection of anomalous or unauthorized mailbox delegation activity (e.g., Add-MailboxPermission, Default/Anonymous mailbox permissions, Gmail delegation setup).
```

`DET0373 / AN1052` · Platforms: Windows · Log sources: Process Creation (DC0032); Application Log Content (DC0038)

```text
Execution of PowerShell commands that modify mailbox permissions using Exchange cmdlets (e.g., Add-MailboxPermission), often tied to BEC or post-compromise persistence.
```

### T1098.003 — Account Manipulation: Additional Cloud Roles
_Also in: Privilege Escalation (TA0004)_

`DET0277 / AN0771` · Platforms: IaaS · Log sources: User Account Modification (DC0010)

```text
Detection of new IAM roles or policies attached to a user/service in AWS/GCP/Azure outside normal patterns or hours, often following account compromise.
```

`DET0277 / AN0772` · Platforms: Identity Provider · Log sources: User Account Modification (DC0010)

```text
Behavioral chain of a user being granted elevated privileges or roles in Entra ID or Okta following suspicious login or account creation activity.
```

`DET0277 / AN0773` · Platforms: Office Suite · Log sources: User Account Modification (DC0010)

```text
Detection of new admin or role assignment actions within Microsoft 365/O365 environments to elevate access for persistence or lateral movement.
```

### T1098.004 — Account Manipulation: SSH Authorized Keys
_Also in: Privilege Escalation (TA0004)_

`DET0126 / AN0350` · Platforms: Linux · Log sources: File Modification (DC0061); Process Creation (DC0032)

```text
Adversary attempts to gain persistence by modifying ~/.ssh/authorized_keys via shell, text editor, echo or redirected output.
```

`DET0126 / AN0351` · Platforms: macOS · Log sources: Process Creation (DC0032); File Modification (DC0061)

```text
Insertion of public keys into authorized_keys using bash/zsh or editor tools, correlated with suspicious process ancestry.
```

`DET0126 / AN0352` · Platforms: IaaS · Log sources: File Modification (DC0061)

```text
Abuse of cloud metadata APIs or CLI to push SSH public keys to authorized_keys of virtual machines.
```

`DET0126 / AN0353` · Platforms: ESXi · Log sources: File Modification (DC0061)

```text
Direct modification of /etc/ssh/keys-/authorized_keys or enabling SSH in sshd_config to support public key auth.
```

`DET0126 / AN0354` · Platforms: Network Devices · Log sources: Command Execution (DC0064)

```text
Use of command-line like `ip ssh pubkey-chain` to bind SSH keys to privileged accounts on routers or switches.
```

### T1098.005 — Account Manipulation: Device Registration
_Also in: Privilege Escalation (TA0004)_

`DET0036 / AN0103` · Platforms: Identity Provider · Log sources: User Account Modification (DC0010); Application Log Content (DC0038); Active Directory Object Creation (DC0087)

```text
Adversary registers new devices to compromised user accounts to bypass MFA or conditional access policies via Azure Entra ID, Okta, or Duo self-enrollment portals.
```

`DET0036 / AN0104` · Platforms: Windows · Log sources: Active Directory Object Creation (DC0087); Application Log Content (DC0038)

```text
Adversary registers a Windows device to Entra ID or bypasses conditional access by adding device via Intune registration pipeline using stolen credentials.
```

### T1098.006 — Account Manipulation: Additional Container Cluster Roles
_Also in: Privilege Escalation (TA0004)_

`DET0572 / AN1579` · Platforms: Containers · Log sources: User Account Modification (DC0010)

```text
Detects assignment of high-privilege roles to user or service accounts via Kubernetes RoleBinding or ClusterRoleBinding objects, especially outside of CI/CD automation or from unknown IPs.
```

### T1098.007 — Account Manipulation: Additional Local or Domain Groups
_Also in: Privilege Escalation (TA0004)_

`DET0310 / AN0865` · Platforms: Windows · Log sources: User Account Modification (DC0010)

```text
Detects unauthorized additions of users or machine accounts to privileged local or domain groups (e.g., Administrators, Remote Desktop Users).
```

`DET0310 / AN0866` · Platforms: Linux · Log sources: User Account Modification (DC0010)

```text
Detects unexpected use of usermod, gpasswd, or direct modification of /etc/group to elevate user group membership.
```

`DET0310 / AN0867` · Platforms: macOS · Log sources: User Account Modification (DC0010)

```text
Detects use of `dseditgroup` or `dscl` to add users to privileged macOS groups (e.g., admin).
```

### T1112 — Modify Registry
_Also in: Stealth (formerly Defense Evasion) (TA0005), Defense Impairment (TA0112)_

`DET0280 / AN0781` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); Process Creation (DC0032)

```text
Behavior chain involving abnormal registry modifications via CLI, PowerShell, WMI, or direct API calls, especially targeting persistence, privilege escalation, or defense evasion keys, potentially followed by service restart or process execution. Such as editing Notify/Userinit/Startup keys, or disabling SafeDllSearchMode.
```

### T1136 — Create Account
`DET0583 / AN1604` · Platforms: Windows · Log sources: User Account Creation (DC0014); Process Creation (DC0032)

```text
Adversary uses built-in OS tools or API calls to create local or domain accounts for persistence or lateral movement. Tools such as 'net user', PowerShell, or MMC snap-ins may be used. Detection focuses on Event ID 4720 paired with process lineage and user context.
```

`DET0583 / AN1605` · Platforms: Linux · Log sources: User Account Creation (DC0014); File Modification (DC0061)

```text
Adversary invokes 'useradd', 'adduser', or equivalent system commands or scripts to create local users. Detection focuses on command execution and audit trail of passwd/shadow file modifications.
```

`DET0583 / AN1606` · Platforms: macOS · Log sources: Command Execution (DC0064); File Modification (DC0061)

```text
Adversary creates new users using 'dscl' commands, GUI tools, or by modifying user plist files. Detection includes monitoring dscl invocation and user-related plist changes.
```

`DET0583 / AN1607` · Platforms: Identity Provider · Log sources: User Account Creation (DC0014)

```text
Adversary creates users via IAM/IdP API or portal (e.g., Azure AD, Okta). Detection involves monitoring API calls, admin action logs, and correlation with role assignments.
```

`DET0583 / AN1608` · Platforms: IaaS · Log sources: User Account Creation (DC0014); User Account Modification (DC0010)

```text
Account creation via cloud service APIs or CLI, often associated with key generation. Monitored via CloudTrail or equivalent audit logs.
```

### T1136.001 — Create Account: Local Account
`DET0447 / AN1235` · Platforms: Windows · Log sources: User Account Creation (DC0014); Process Creation (DC0032)

```text
Adversary uses built-in tools like 'net user /add', PowerShell, or WMI to create a local user. Sequence: Account creation event (4720) follows process creation of a suspicious executable (e.g., powershell.exe or net.exe).
```

`DET0447 / AN1236` · Platforms: Linux · Log sources: User Account Creation (DC0014); File Modification (DC0061)

```text
Local user accounts are created via binaries like 'useradd', 'adduser', or by editing passwd/shadow. Behavior chain includes execution of user management binaries or modification of user database files.
```

`DET0447 / AN1237` · Platforms: macOS · Log sources: Command Execution (DC0064); File Modification (DC0061)

```text
Account creation using 'dscl -create' or via GUI tools. Detection involves command execution and file changes to the local directory services database.
```

`DET0447 / AN1238` · Platforms: ESXi · Log sources: Command Execution (DC0064)

```text
Account created using esxcli commands. Sequence includes esxcli execution and successful modification to account DB.
```

`DET0447 / AN1239` · Platforms: Containers · Log sources: Command Execution (DC0064)

```text
Account created in a running container (e.g., via 'useradd' or by modifying /etc/passwd directly). Detectable via runtime telemetry (e.g., Falco or eBPF hooks).
```

`DET0447 / AN1240` · Platforms: Network Devices · Log sources: User Account Creation (DC0014)

```text
Account created via CLI using 'username' command or REST API. Detectable through AAA logging or CLI history telemetry.
```

### T1136.002 — Create Account: Domain Account
`DET0003 / AN0006` · Platforms: Windows · Log sources: User Account Creation (DC0014); Process Creation (DC0032)

```text
Adversary uses built-in tools such as 'net user /add /domain' or PowerShell to create a domain user account. The behavior chain includes: (1) suspicious process execution on a domain controller followed by (2) user account creation event (Event ID 4720) on the same host.
```

`DET0003 / AN0007` · Platforms: Linux · Log sources: Command Execution (DC0064); User Account Authentication (DC0002)

```text
Adversary with access to domain management tools (e.g., `realmd`, `samba-tool`, `ldapmodify`) creates a new domain user via command-line utilities. Behavior chain: LDAP command or script triggers → user entry added in AD via Kerberos/LDAP traffic.
```

`DET0003 / AN0008` · Platforms: macOS · Log sources: Command Execution (DC0064); Logon Session Creation (DC0067)

```text
macOS clients joined to AD via LDAP may script account provisioning via `dsconfigad`, `dscl`, or LDAP scripts. Detection occurs when such tools run on a domain-joined system, followed by authentication attempts by a previously unseen account.
```

### T1136.003 — Create Account: Cloud Account
`DET0319 / AN0899` · Platforms: Identity Provider · Log sources: User Account Creation (DC0014); User Account Modification (DC0010); User Account Authentication (DC0002)

```text
Adversaries create user accounts via identity provider APIs or admin portals (e.g., Azure AD, Okta). These accounts may be assigned elevated privileges or used in chained authentication. Detection monitors Add User activity from suspicious IPs or automation sources, followed by role/permission escalation.
```

`DET0319 / AN0900` · Platforms: IaaS · Log sources: User Account Creation (DC0014); User Account Modification (DC0010)

```text
Adversaries use cloud API, CLI, or console to create IAM users or roles. Initial CreateUser is followed by policy/role attachment. Detection monitors temporal chains involving IAM:CreateUser, AttachUserPolicy, and credential generation, especially from automation or foreign IP ranges.
```

`DET0319 / AN0901` · Platforms: SaaS · Log sources: User Account Creation (DC0014)

```text
Adversaries create SaaS accounts via admin dashboards or integrations (e.g., Zoom, Salesforce, Slack). Monitor lifecycle.create or account provisioning events from non-standard sources or times.
```

`DET0319 / AN0902` · Platforms: Office Suite · Log sources: User Account Creation (DC0014); Group Modification (DC0094)

```text
Adversaries leverage M365 or Google Workspace APIs to create users, service accounts, or guest accounts. Follow-on behaviors include login activity, role escalation, or service principal token generation.
```

### T1137 — Office Application Startup
`DET0398 / AN1116` · Platforms: Windows · Log sources: Process Creation (DC0032); File Creation (DC0039); Windows Registry Key Modification (DC0063); Application Log Content (DC0038)

```text
Office-based persistence via Office template macros, Outlook forms/rules/homepage, or registry-persistent scripts. Adversary modifies registry keys or Office application directories to load malicious scripts at startup.
```

`DET0398 / AN1117` · Platforms: Office Suite · Log sources: User Account Modification (DC0010); Application Log Content (DC0038)

```text
Startup-based persistence mechanisms within Microsoft Office Suite like template macros and home page redirects being configured through internal automation or client-side settings.
```

### T1137.001 — Office Application Startup: Office Template Macros
`DET0519 / AN1436` · Platforms: Windows · Log sources: File Creation (DC0039); File Metadata (DC0059); Process Creation (DC0032); Windows Registry Key Modification (DC0063); Command Execution (DC0064)

```text
Adversaries inject VBA macros into Office templates such as Normal.dotm or Personal.xlsb or redirect Office template load path via registry key (GlobalDotName) to gain persistence. Template macros trigger execution of malicious code on application startup.
```

`DET0519 / AN1437` · Platforms: Office Suite · Log sources: Command Execution (DC0064)

```text
Malicious VBA macros embedded in base templates like Normal.dotm or Personal.xlsb are automatically loaded and executed at startup. Template path may be hijacked to load a remote or attacker-controlled template via GlobalDotName registry setting.
```

### T1137.002 — Office Application Startup: Office Test
`DET0315 / AN0880` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); Process Creation (DC0032); Module Load (DC0016); File Creation (DC0039); Command Execution (DC0064)

```text
Adversaries create the 'Office Test\Special\Perf' registry key and specify a malicious DLL path that is auto-loaded when an Office application starts. This DLL is injected into the Office process memory space and can provide persistent execution without requiring macro enablement.
```

`DET0315 / AN0881` · Platforms: Office Suite · Log sources: Module Load (DC0016); Command Execution (DC0064)

```text
Office application auto-loads a non-standard DLL during startup triggered via Office Test Registry key, often without macro warning banners. DLL persistence mechanism circumvents traditional macro defenses.
```

### T1137.003 — Office Application Startup: Outlook Forms
`DET0029 / AN0085` · Platforms: Windows · Log sources: Process Creation (DC0032); Module Load (DC0016); Application Log Content (DC0038); Command Execution (DC0064)

```text
Adversary uses a tool like Ruler to insert a malicious custom form into the user's Outlook mailbox. The form is designed to auto-execute on Outlook startup or on receipt of a specially crafted email. This results in child processes launched from outlook.exe and possibly network connections or payload loading.
```

`DET0029 / AN0086` · Platforms: Office Suite · Log sources: Application Log Content (DC0038); Command Execution (DC0064)

```text
Outlook form execution upon message receipt or client launch results in automated code execution within user session. Form definitions deviate from standard templates and include script logic or COM object calls embedded in form fields.
```

### T1137.004 — Office Application Startup: Outlook Home Page
`DET0177 / AN0502` · Platforms: Windows · Log sources: Process Creation (DC0032); Module Load (DC0016); Application Log Content (DC0038); Command Execution (DC0064)

```text
Adversary uses a tool like Ruler to configure a malicious Outlook folder Home Page that loads a remote or embedded HTML payload upon folder interaction. Execution chain begins with Outlook launching, a specific folder being accessed, and a suspicious child process being spawned or COM-based execution invoked.
```

`DET0177 / AN0503` · Platforms: Office Suite · Log sources: Application Log Content (DC0038); Command Execution (DC0064)

```text
Malicious HTML or script is rendered as a Home Page for a specific Outlook folder. Outlook accesses that folder, loads remote content, and executes embedded JavaScript or ActiveX/COM logic resulting in unauthorized actions or local execution.
```

### T1137.005 — Office Application Startup: Outlook Rules
`DET0095 / AN0263` · Platforms: Windows · Log sources: Process Creation (DC0032); Module Load (DC0016); Application Log Content (DC0038); Command Execution (DC0064)

```text
Adversary uses a tool like Ruler or MFCMapi to create a malicious Outlook rule that triggers execution upon receipt of a crafted email. On email delivery, Outlook executes the rule, resulting in code execution (e.g., launching mshta.exe or PowerShell). Outlook spawns a non-standard child process, often unsanctioned, without user interaction.
```

`DET0095 / AN0264` · Platforms: Office Suite · Log sources: Application Log Content (DC0038); Command Execution (DC0064)

```text
Adversary adds a new Outlook rule with modified or obfuscated PR_RULE_MSG_NAME and PR_RULE_MSG_PROVIDER attributes using MFCMapi or Ruler. Rule is triggered when email arrives, executing embedded or external code. Mailbox audit logs or Unified Audit Log shows automated rule-triggered action without user interaction.
```

### T1137.006 — Office Application Startup: Add-ins
`DET0050 / AN0137` · Platforms: Windows · Log sources: Process Creation (DC0032); File Creation (DC0039); File Modification (DC0061); Windows Registry Key Modification (DC0063)

```text
An adversary writes or drops a malicious Office Add-in (e.g., WLL, XLL, COM) to a trusted directory or modifies registry keys to load malicious add-ins on Office application launch. Upon user opening Word or Excel, the add-in is automatically loaded, triggering execution of the payload, often spawning scripting engines or anomalous child processes.
```

`DET0050 / AN0138` · Platforms: Office Suite · Log sources: Application Log Content (DC0038); Command Execution (DC0064)

```text
Malicious Office add-ins loaded via VSTO, COM, or VBA auto-load paths. Upon launch of Word/Excel/Outlook, the add-in executes code without user action. Add-in resides in trusted directory or registered via Office COM/VBE subsystem. Behavior includes unsigned add-in execution, anomalous load context, or add-in spawning interpreter process.
```

### T1176 — Software Extensions
`DET0092 / AN0251` · Platforms: Windows · Log sources: Process Creation (DC0032); File Creation (DC0039); Windows Registry Key Modification (DC0063); Network Connection Creation (DC0082)

```text
Installation or execution of a malicious browser or IDE extension, followed by abnormal registry entries or outbound network connections from the host application
```

`DET0092 / AN0252` · Platforms: macOS · Log sources: Command Execution (DC0064); File Creation (DC0039); Network Traffic Flow (DC0078)

```text
Installation of configuration profiles or plist entries associated with malicious or unauthorized browser extensions
```

`DET0092 / AN0253` · Platforms: Linux · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Traffic Flow (DC0078)

```text
Manual or script-based installation of extension-like modules into browser config directories or IDE plugin paths, followed by suspicious network activity
```

### T1176.001 — Software Extensions: Browser Extensions
`DET0044 / AN0123` · Platforms: Windows · Log sources: File Creation (DC0039); Process Creation (DC0032); Network Connection Creation (DC0082); Windows Registry Key Modification (DC0063)

```text
Installation of a new browser extension followed by suspicious file writes or outbound network connections to untrusted domains by the browser process.
```

`DET0044 / AN0124` · Platforms: macOS · Log sources: Command Execution (DC0064); File Creation (DC0039); Process Creation (DC0032)

```text
Installation of malicious .mobileconfig profiles or browser extension plist entries followed by abnormal browser child process activity.
```

`DET0044 / AN0125` · Platforms: Linux · Log sources: File Access (DC0055); Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Manual or scripted installation of Chrome extensions using user scripts or config files, followed by unexpected network connections from browser processes.
```

### T1176.002 — Software Extensions: IDE Extensions
`DET0561 / AN1548` · Platforms: Windows · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); File Creation (DC0039)

```text
Adversary installs or side-loads an IDE extension (VS Code, IntelliJ/JetBrains, Eclipse) or enables IDE tunneling. Chain: (1) IDE binary starts on a non-developer endpoint or server, often with install/force/tunnel flags → (2) extension files/registrations appear under user profile → (3) browser/IDE initiates outbound connections to extension marketplaces, update endpoints, or IDE remote/tunnel services → (4) optional child tools (ssh, node, powershell) execute under the IDE context.
```

`DET0561 / AN1549` · Platforms: Linux · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Traffic Flow (DC0078)

```text
Adversary installs or abuses IDE extensions via CLI or direct write to profile directories and then communicates with marketplaces or remote tunnel services. Chain: auditd execve (code/idea/eclipse) with install/update flags or writes under ~/.vscode/extensions, ~/.config/JetBrains → outbound flows to *.visualstudio.com, marketplace.visualstudio.com,* .jetbrains.com, githubusercontent.com, or SSH/WebSocket tunnel endpoints → optional ssh/node processes spawned by IDE.
```

`DET0561 / AN1550` · Platforms: macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Traffic Flow (DC0078)

```text
Adversary adds IDE extensions or plugins (VS Code, JetBrains Toolbox/EAP, Eclipse) via GUI or CLI, possibly via managed profiles. Chain: process start with install/update flags → plist/extension folder changes under ~/Library/Application Support/Code or ~/Library/Application Support/JetBrains → outbound connections to marketplaces/tunnel services → optional helper (ssh/node) spawned.
```

### T1205 — Traffic Signaling
_Also in: Stealth (formerly Defense Evasion) (TA0005), Command and Control (TA0011)_

`DET0524 / AN1448` · Platforms: Windows · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); Network Traffic Flow (DC0078); Command Execution (DC0064)

```text
A remote host sends a short sequence of failed connection attempts (RST/ICMP unreachable) to a set of closed ports. Within a brief window the endpoint (a) adds/enables a firewall rule or (b) a sniffer-backed process begins listening or opens a new socket, after which a successful connection occurs. Also detects Wake-on-LAN magic packets seen on local segment.
```

`DET0524 / AN1449` · Platforms: Linux · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
Closed-port knock sequence from a remote IP followed by on-host firewall change (iptables/nftables) or daemon starts listening (socket open) and a successful TCP/UDP connect. Optional detection of libpcap/raw-socket sniffers spawning to watch for secret values.
```

`DET0524 / AN1450` · Platforms: macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078); Network Connection Creation (DC0082)

```text
Remote knock sequence followed by PF/socketfilterfw rule update or a background process listening on a new port; then a successful TCP session. Also flags WoL magic packets on local segment.
```

`DET0524 / AN1451` · Platforms: Network Devices · Log sources: Network Traffic Flow (DC0078); Network Connection Creation (DC0082)

```text
Crafted ‘synful knock’ patterns toward routers/switches (same src hits interface/broadcast/network address on same port in short order) followed by ACL/telnet/SSH enablement or module change. Detect device image/ACL updates then a new mgmt session.
```

### T1205.001 — Traffic Signaling: Port Knocking
_Also in: Stealth (formerly Defense Evasion) (TA0005), Command and Control (TA0011)_

`DET0302 / AN0842` · Platforms: Windows · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); Network Traffic Flow (DC0078)

```text
A remote source rapidly touches a short sequence of closed ports (SYN→RST/S0) on a Windows host. Within a short window the host changes firewall state (WFP rule added/modified or service starts listening) and then the same source completes the first successful handshake to the newly opened port.
```

`DET0302 / AN0843` · Platforms: Linux · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); Network Traffic Flow (DC0078)

```text
A source performs a short closed-port sequence; the host then modifies iptables/nftables/ufw rules or starts a daemon binding a new socket, followed by a successful connection from the same source.
```

`DET0302 / AN0844` · Platforms: macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078); Network Connection Creation (DC0082)

```text
A source performs a closed-port sequence; the endpoint enables a PF/socketfilterfw rule or a background process binds a port; then a successful connection completes from the same source.
```

`DET0302 / AN0845` · Platforms: Network Devices · Log sources: Network Traffic Flow (DC0078); Network Connection Creation (DC0082)

```text
Router/switch receives a knock pattern (same src touches device unicast, broadcast, and network-address on same or stepped ports) followed by ACL/line-vty/service enable and the first mgmt session success.
```

### T1205.002 — Traffic Signaling: Socket Filters
_Also in: Stealth (formerly Defense Evasion) (TA0005), Command and Control (TA0011)_

`DET0162 / AN0462` · Platforms: Windows · Log sources: Service Creation (DC0060); Process Creation (DC0032); Network Connection Creation (DC0082); Driver Load (DC0079); Module Load (DC0016); Network Traffic Content (DC0085)

```text
Adversary installs/uses packet-capture or raw-socket capability (WinPcap/Npcap, wpcap/packet DLLs or raw socket attach) and sets a filter. A crafted inbound packet is observed; within a short window the host process that loaded capture libraries initiates an outbound connection (e.g., reverse shell) to the packet origin.
```

`DET0162 / AN0463` · Platforms: Linux · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Process creates a raw/packet socket and attaches a (e)BPF filter (setsockopt SO_ATTACH_FILTER/ATTACH_BPF or bpf(BPF_PROG_LOAD)). Immediately after a matching inbound packet, the same process binds/connects outward to a remote host (reverse shell or beacon).
```

`DET0162 / AN0464` · Platforms: macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Process opens /dev/bpf* (libpcap) or loads NetworkExtension filter, then after a crafted inbound packet the same process initiates an outbound connection to the trigger origin.
```

### T1505 — Server Software Component
`DET0547 / AN1507` · Platforms: Windows · Log sources: Scheduled Job Creation (DC0001); Process Creation (DC0032); Application Log Content (DC0038)

```text
Installation of malicious IIS/Apache/SQL server modules that later execute command-line interpreters or establish outbound connections.
```

`DET0547 / AN1508` · Platforms: Linux · Log sources: Process Creation (DC0032); Application Log Content (DC0038); Network Traffic Flow (DC0078)

```text
Abuse of extensible server modules (e.g., Apache, Nginx, Tomcat) to load rogue plugins that initiate bash, connect to C2, or spawn reverse shells.
```

`DET0547 / AN1509` · Platforms: macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Malicious use of webserver plugins (e.g., for nginx, PHP, Node.js) that execute AppleScript or open network sockets.
```

`DET0547 / AN1510` · Platforms: ESXi · Log sources: Application Log Content (DC0038); Command Execution (DC0064)

```text
Use of ESXi web interface plugins or vSphere extensions to embed persistent malicious scripts or services.
```

### T1505.001 — Server Software Component: SQL Stored Procedures
`DET0181 / AN0511` · Platforms: Windows · Log sources: Script Execution (DC0029); Process Creation (DC0032); Module Load (DC0016)

```text
Creation or modification of stored procedures invoking xp_cmdshell or CLR assemblies for command execution and persistence.
```

`DET0181 / AN0512` · Platforms: Linux · Log sources: Process Creation (DC0032); Script Execution (DC0029)

```text
SQL stored procedures that invoke OS-level commands via `xp_cmdshell` equivalent or via UDF (User-Defined Functions) mechanisms.
```

### T1505.002 — Server Software Component: Transport Agent
`DET0166 / AN0472` · Platforms: Windows · Log sources: Process Creation (DC0032); Command Execution (DC0064); Module Load (DC0016); Application Log Content (DC0038); File Creation (DC0039)

```text
Adversary registers a malicious Microsoft Exchange transport agent DLL (.NET assembly), configures it via PowerShell or Exchange Management Shell, and persists code execution by manipulating email processing logic based on rules or headers.
```

`DET0166 / AN0473` · Platforms: Linux · Log sources: File Modification (DC0061); Application Log Content (DC0038); Process Creation (DC0032); File Creation (DC0039); Module Load (DC0016)

```text
Adversary installs or modifies email content filters or transport scripts (e.g., Postfix milter, Sendmail milter, Exim filters) using shell access or configuration manipulation.
```

### T1505.003 — Server Software Component: Web Shell
`DET0394 / AN1108` · Platforms: Windows · Log sources: File Creation (DC0039); Process Creation (DC0032); Logon Session Creation (DC0067); Network Traffic Content (DC0085)

```text
Unexpected file creation in web directories followed by web server processes (e.g., w3wp.exe) spawning command shells or script interpreters (e.g., cmd.exe, powershell.exe)
```

`DET0394 / AN1109` · Platforms: Linux · Log sources: File Creation (DC0039); Process Creation (DC0032); Network Traffic Content (DC0085)

```text
File creation of unauthorized script (e.g., .php, .sh) in /var/www/html followed by execution of unexpected system utilities (e.g., curl, bash, nc) by apache/nginx
```

`DET0394 / AN1110` · Platforms: macOS · Log sources: Process Creation (DC0032); File Modification (DC0061)

```text
Web servers (e.g., httpd) spawning abnormal processes post file upload into /Library/WebServer/Documents or /usr/local/var/www
```

### T1505.004 — Server Software Component: IIS Components
`DET0068 / AN0184` · Platforms: Windows · Log sources: File Modification (DC0061); File Creation (DC0039); Module Load (DC0016); Process Creation (DC0032); Application Log Content (DC0038); Service Modification (DC0065)

```text
Adversary installs or modifies IIS components (ISAPI filters, extensions, or modules) using DLL files registered via configuration changes or administrative tools like AppCmd.exe. These components intercept or manipulate HTTP requests/responses for persistence or C2.
```

### T1505.005 — Server Software Component: Terminal Services DLL
`DET0212 / AN0595` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); File Creation (DC0039); Module Load (DC0016); Process Creation (DC0032)

```text
Adversary modifies or replaces the Terminal Services DLL (`termsrv.dll`) or changes the associated `ServiceDll` Registry value to load an arbitrary or patched DLL that enables persistent and enhanced RDP access. This may include binary replacement, registry tampering, and unexpected module loads by the `svchost.exe -k termsvcs` process.
```

### T1505.006 — Server Software Component: vSphere Installation Bundles
`DET0535 / AN1475` · Platforms: ESXi · Log sources: Application Log Content (DC0038); Command Execution (DC0064); File Modification (DC0061)

```text
Malicious VIB installation for persistence via `esxcli software vib install` using `--force` or `--no-sig-check`, enabling custom startup scripts or firewall rules. Behavior chain: (1) unsigned/suspicious VIB installation → (2) startup script or binary placed in persistent boot path → (3) persistence across reboot via /etc/rc.local.d or other boot hook).
```

### T1525 — Implant Internal Image
`DET0334 / AN0946` · Platforms: Containers · Log sources: Image Creation (DC0015); Image Modification (DC0036)

```text
Implantation of malicious code into container images followed by registry push and use in new deployments.
```

`DET0334 / AN0947` · Platforms: IaaS · Log sources: Image Creation (DC0015); Image Modification (DC0036); Instance Start (DC0080)

```text
Creation or modification of cloud virtual machine images (AMIs, custom images) with persistence mechanisms, followed by infrastructure provisioning that uses these implanted images.
```

### T1542 — Pre-OS Boot
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0278 / AN0774` · Platforms: Windows · Log sources: Process Creation (DC0032); File Creation (DC0039); Drive Access (DC0054)

```text
Unusual modification of boot records (MBR, VBR) or EFI partitions not associated with legitimate patch cycles or OS upgrades. Registry or WMI events associated with firmware update tools executed from unexpected parent processes. API calls (e.g., DeviceIoControl) writing directly to raw disk sectors. Subsequent abnormal boot configuration changes followed by unsigned driver loads.
```

`DET0278 / AN0775` · Platforms: Linux · Log sources: File Modification (DC0061); Command Execution (DC0064)

```text
Detection of writes to /boot or EFI directories outside of expected package manager updates. Monitoring kernel log and auditd events for attempts to overwrite bootloader binaries (e.g., grub, shim). Unexpected execution of efibootmgr or dd writing to /dev/sdX devices followed by boot parameter changes.
```

`DET0278 / AN0776` · Platforms: macOS · Log sources: Process Creation (DC0032); File Modification (DC0061)

```text
Abnormal modification of EFI firmware binaries in /System/Library/CoreServices/ or NVRAM parameters not associated with OS updates. Unified logs capturing calls to bless or nvram commands executed from untrusted parent processes. Sudden unsigned kext loads after EFI variable tampering.
```

`DET0278 / AN0777` · Platforms: Network Devices · Log sources: Firmware Modification (DC0004); Drive Modification (DC0046)

```text
Unexpected firmware image uploads via TFTP/FTP/SCP. Configuration changes modifying boot image pointers. Logs showing boot variable redirection to non-standard images. Anomalous reboots immediately following firmware changes not tied to patch schedules.
```

### T1542.001 — Pre-OS Boot: System Firmware
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0099 / AN0275` · Platforms: Windows · Log sources: Process Creation (DC0032); Drive Access (DC0054); File Creation (DC0039)

```text
Unexpected write operations to BIOS/UEFI firmware regions or EFI boot partitions that do not correlate with legitimate vendor firmware updates. API calls or utilities such as fwupdate.exe or vendor flash tools executed from non-administrative or non-IT management accounts. Suspicious raw disk writes targeting System Firmware GUID partitions followed by abnormal reboot sequences.
```

`DET0099 / AN0276` · Platforms: Network Devices · Log sources: Firmware Modification (DC0004); Drive Modification (DC0046)

```text
Unauthorized firmware uploads to routers, switches, or firewalls via TFTP/FTP/SCP. Logs showing boot variable or startup image path changes redirecting to non-standard firmware images. Abnormal reboots or firmware rollback attempts following configuration modification events.
```

### T1542.002 — Pre-OS Boot: Component Firmware
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0323 / AN0916` · Platforms: Windows · Log sources: Driver Load (DC0079); Firmware Modification (DC0004)

```text
Detection of anomalous driver and firmware interactions, including unsigned or unexpected firmware updates, driver loads linked to hardware components, and suspicious use of privileged APIs to read/write firmware or controller memory.
```

`DET0323 / AN0917` · Platforms: Linux · Log sources: Firmware Modification (DC0004); Driver Load (DC0079)

```text
Detection of suspicious use of ioctl/sysfs calls to access device firmware, unexpected flashing tools execution, and anomalous firmware checksums logged by SMART or kernel audit mechanisms.
```

`DET0323 / AN0918` · Platforms: macOS · Log sources: Firmware Modification (DC0004)

```text
Detection of EFI/firmware manipulation attempts via abnormal driver loads, unsigned kexts, or tampered NVRAM variables associated with component firmware configuration.
```

### T1542.003 — Pre-OS Boot: Bootkit
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0150 / AN0428` · Platforms: Windows · Log sources: Drive Access (DC0054); File Creation (DC0039)

```text
Detection of raw access to physical drives, modification of boot records (MBR/VBR), and suspicious file creation or alteration within the EFI System Partition (ESP). Correlates privileged process execution with low-level disk modification and unexpected driver or firmware interactions.
```

`DET0150 / AN0429` · Platforms: Linux · Log sources: File Modification (DC0061); Drive Modification (DC0046)

```text
Detection of suspicious write operations to block devices, modifications of bootloader files (GRUB, initrd, vmlinuz), and unexpected changes within the EFI System Partition. Monitors privileged execution of utilities like dd, grub-install, or efibootmgr that modify boot sectors or loader entries.
```

### T1542.004 — Pre-OS Boot: ROMMONkit
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0175 / AN0497` · Platforms: Network Devices · Log sources: Firmware Modification (DC0004); OS API Execution (DC0021); Network Connection Creation (DC0082)

```text
Detection of anomalous ROMMON image changes or upgrades, unexpected reboots following firmware updates, and unauthorized use of firmware upgrade commands or TFTP transfers. Correlation of config modification, privilege escalation, and boot cycle anomalies provides visibility into ROMMON tampering attempts.
```

### T1542.005 — Pre-OS Boot: TFTP Boot
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0582 / AN1603` · Platforms: Network Devices · Log sources: Command Execution (DC0064); Firmware Modification (DC0004); Network Connection Creation (DC0082)

```text
Detection of unauthorized changes to boot configurations pointing to TFTP servers, unusual firmware loads during netbooting, or suspicious TFTP traffic. Correlation of boot config modifications, command history logs, and unexpected system image hashes provides detection coverage for adversaries attempting to persist via malicious TFTP boot images.
```

### T1543 — Create or Modify System Process
_Also in: Privilege Escalation (TA0004)_

`DET0571 / AN1575` · Platforms: Windows · Log sources: Service Creation (DC0060); Process Creation (DC0032); Windows Registry Key Modification (DC0063)

```text
Detects command-line or API-based creation/modification of Windows Services via `sc.exe`, `powershell.exe`, `services.exe`, or `ChangeServiceConfig`. Looks for creation/modification of autostart services via registry changes, file drops to `System32\services`, and anomalous parent-child process trees.
```

`DET0571 / AN1576` · Platforms: Linux · Log sources: File Modification (DC0061); Command Execution (DC0064)

```text
Detects creation or modification of `systemd` service units, addition of cron jobs that invoke binaries on boot, or suspicious writes to `/etc/init.d/`. Monitors `chmod +x` and `systemctl` execution paths, especially from non-root parent processes.
```

`DET0571 / AN1577` · Platforms: macOS · Log sources: Command Execution (DC0064); File Modification (DC0061)

```text
Detects creation or modification of `LaunchDaemon` or `LaunchAgent` plist files under `/Library/LaunchDaemons/`, `~/Library/LaunchAgents/`, or similar. Monitors execution of `launchctl`, property list edits, and file permission changes.
```

`DET0571 / AN1578` · Platforms: Containers · Log sources: Container Creation (DC0072); File Modification (DC0061)

```text
Detects creation of new container system processes via `docker run --restart`, `kubectl exec` to init containers, or modification of container init specs. Flags container images that override entrypoints to embed persistence behaviors.
```

### T1543.001 — Create or Modify System Process: Launch Agent
_Also in: Privilege Escalation (TA0004)_

`DET0434 / AN1208` · Platforms: macOS · Log sources: Command Execution (DC0064); File Creation (DC0039); File Modification (DC0061); Service Creation (DC0060)

```text
Detects creation or modification of user-level Launch Agents in monitored directories using `.plist` files with suspicious `ProgramArguments` or `RunAtLoad` keys. Correlates file write activity with execution of `launchctl` or unsigned binaries invoked at login.
```

### T1543.002 — Create or Modify System Process: Systemd Service
_Also in: Privilege Escalation (TA0004)_

`DET0253 / AN0701` · Platforms: Linux · Log sources: File Creation (DC0039); File Modification (DC0061); Command Execution (DC0064); Process Creation (DC0032); Service Creation (DC0060)

```text
Detects the creation or modification of `.service` unit files in system/user-level directories, combined with execution of `systemctl`, `service`, or dynamically created drop-ins via systemd generators. Detects persistence by analyzing the `ExecStart` path, file entropy, and symlink usage, especially when paired with execution from `/tmp`, `/dev/shm`, or unmounted volumes.
```

### T1543.003 — Create or Modify System Process: Windows Service
_Also in: Privilege Escalation (TA0004)_

`DET0552 / AN1527` · Platforms: Windows · Log sources: Service Creation (DC0060); Process Creation (DC0032); Windows Registry Key Modification (DC0063); Driver Load (DC0079)

```text
Detects creation or modification of Windows Services through command-line tools (e.g., `sc.exe`, `powershell.exe`), Registry key changes under `HKLM\System\CurrentControlSet\Services`, and service execution under SYSTEM with unsigned or anomalous binary paths. Detects privilege escalation via driver installation or `CreateServiceW` usage. Correlates parent-child lineage, startup behavior, and rare service names.
```

### T1543.004 — Create or Modify System Process: Launch Daemon
_Also in: Privilege Escalation (TA0004)_

`DET0401 / AN1126` · Platforms: macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); File Modification (DC0061); Service Creation (DC0060)

```text
Creation or modification of `.plist` files in /Library/LaunchDaemons/, especially those with suspicious Program or ProgramArguments paths, combined with execution activity under launchd with elevated privileges. Detectable through correlated Unified Logs, file monitoring, and process telemetry.
```

### T1543.005 — Create or Modify System Process: Container Service
_Also in: Privilege Escalation (TA0004)_

`DET0473 / AN1304` · Platforms: Containers · Log sources: Process Creation (DC0032); Container Creation (DC0072); Pod Creation (DC0019); Service Creation (DC0060)

```text
Correlate the creation or modification of containers using restart policies (e.g., 'always') or DaemonSets with elevated host access, service account misuse, or privileged container contexts. Watch for manipulation of systemd units involving containers or pod scheduling targeting specific nodes or namespaces.
```

### T1546 — Event Triggered Execution
_Also in: Privilege Escalation (TA0004)_

`DET0010 / AN0024` · Platforms: Windows · Log sources: Scheduled Job Creation (DC0001); WMI Creation (DC0008); Windows Registry Key Modification (DC0063); Process Creation (DC0032)

```text
Correlates unexpected modifications to WMI event filters, scheduled task triggers, or registry autorun keys with subsequent execution of non-standard binaries by SYSTEM-level processes.
```

`DET0010 / AN0025` · Platforms: Linux · Log sources: File Metadata (DC0059); Scheduled Job Creation (DC0001); Command Execution (DC0064)

```text
Detects inotify or auditd configuration changes that monitor system files coupled with execution of script interpreters or binaries by cron or systemd timers.
```

`DET0010 / AN0026` · Platforms: macOS · Log sources: File Modification (DC0061); Process Creation (DC0032)

```text
Correlates launchd plist modifications with subsequent unauthorized script execution or anomalous parent-child process trees involving user agents.
```

`DET0010 / AN0027` · Platforms: IaaS · Log sources: Cloud Service Modification (DC0069); Command Execution (DC0064)

```text
Monitors cloud function creation triggered by specific audit log events (e.g., IAM changes, object creation), followed by anomalous behavior from new service accounts.
```

`DET0010 / AN0028` · Platforms: SaaS · Log sources: Cloud Service Modification (DC0069); Command Execution (DC0064)

```text
Correlates Power Automate or similar logic app workflows triggered by SaaS file uploads or email rules with data forwarding or anomalous access patterns.
```

`DET0010 / AN0029` · Platforms: Office Suite · Log sources: Script Execution (DC0029); Network Traffic Content (DC0085)

```text
Detects macros or VBA triggers set to execute on document open or close events, often correlating with embedded payloads or C2 traffic shortly after execution.
```

### T1546.001 — Event Triggered Execution: Change Default File Association
_Also in: Privilege Escalation (TA0004)_

`DET0061 / AN0170` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); Process Creation (DC0032); Logon Session Metadata (DC0088)

```text
Detects modification of registry keys used for default file handlers, followed by anomalous process execution from user-initiated file opens. This includes tracking changes under HKCU and HKCR for file extension mappings, and correlating them with new or suspicious handler paths launching unusual child processes (e.g., PowerShell, cmd, wscript).
```

### T1546.002 — Event Triggered Execution: Screensaver
_Also in: Privilege Escalation (TA0004)_

`DET0154 / AN0441` · Platforms: Windows · Log sources: Process Creation (DC0032); Windows Registry Key Modification (DC0063)

```text
Unusual screensaver (.scr) executions correlated with recent registry modifications to HKCU\Control Panel\Desktop values such as SCRNSAVE.exe, ScreenSaveTimeout, and ScreenSaveActive. Detection focuses on PE image paths not consistent with known legitimate screensavers and triggered after user inactivity timeout.
```

### T1546.003 — Event Triggered Execution: Windows Management Instrumentation Event Subscription
_Also in: Privilege Escalation (TA0004)_

`DET0086 / AN0236` · Platforms: Windows · Log sources: WMI Creation (DC0008); Process Creation (DC0032); Module Load (DC0016)

```text
Monitor for creation of WMI EventFilter, EventConsumer, and FilterToConsumerBinding objects through WMI or MOF file execution. Detect command-line execution of `mofcomp.exe`, usage of `Register-WmiEvent` via PowerShell, and anomalous child processes of `WmiPrvSE.exe` that indicate triggered execution. Look for lateral anomalies in process lineage and WMI logging channels.
```

### T1546.004 — Event Triggered Execution: Unix Shell Configuration Modification
_Also in: Privilege Escalation (TA0004)_

`DET0020 / AN0059` · Platforms: Linux · Log sources: File Modification (DC0061); Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Detects modification of shell startup/logout scripts such as ~/.bashrc, ~/.bash_profile, or /etc/profile, followed by anomalous process execution or network connections upon interactive or remote shell login.
```

`DET0020 / AN0060` · Platforms: macOS · Log sources: Process Creation (DC0032); File Modification (DC0061)

```text
Correlates zsh shell configuration file changes (e.g., ~/.zshrc, ~/.zlogin, /etc/zprofile) with execution of unauthorized binaries or unexpected network activity triggered on Terminal.app launch.
```

### T1546.005 — Event Triggered Execution: Trap
_Also in: Privilege Escalation (TA0004)_

`DET0369 / AN1038` · Platforms: Linux · Log sources: Process Creation (DC0032); File Modification (DC0061); File Access (DC0055)

```text
Correlate file modifications in shell startup scripts (e.g., .bashrc, .profile) with embedded `trap` commands and observe if those changes are followed by the unexpected execution of child processes when terminal signals (e.g., SIGINT) are triggered. Use contextual linking with user session activity to detect privilege misuse.
```

`DET0369 / AN1039` · Platforms: macOS · Log sources: Process Creation (DC0032); File Modification (DC0061)

```text
Detect unauthorized `trap` command registrations in shell startup files (e.g., .zprofile, .bash_profile, .zshrc) followed by execution chains during user terminal interaction. Use Unified Logs and EDR telemetry to correlate shell command parsing and process tree anomalies.
```

### T1546.006 — Event Triggered Execution: LC_LOAD_DYLIB Addition
_Also in: Privilege Escalation (TA0004)_

`DET0216 / AN0607` · Platforms: macOS · Log sources: Module Load (DC0016); File Modification (DC0061); File Metadata (DC0059)

```text
Detection focuses on unauthorized modification of Mach-O binaries to include LC_LOAD_DYLIB headers pointing to malicious dylibs. Behavior is identified via a chain of file metadata changes, removal of code signatures, and subsequent anomalous dylib loads at runtime. Correlation of file changes with lack of authorized updates and process memory mapping of unrecognized or unsigned libraries is crucial.
```

### T1546.007 — Event Triggered Execution: Netsh Helper DLL
_Also in: Privilege Escalation (TA0004)_

`DET0575 / AN1588` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); Process Creation (DC0032); Module Load (DC0016)

```text
Detection focuses on monitoring registry modifications under HKLM\SOFTWARE\Microsoft\Netsh that indicate the addition of helper DLLs, followed by anomalous child process activity or module load behavior initiated by netsh.exe. These behaviors are rarely legitimate and may represent an adversary establishing persistence.
```

### T1546.008 — Event Triggered Execution: Accessibility Features
_Also in: Privilege Escalation (TA0004)_

`DET0033 / AN0094` · Platforms: Windows · Log sources: File Creation (DC0039); Process Creation (DC0032); Windows Registry Key Modification (DC0063); File Metadata (DC0059)

```text
Defenders can observe suspicious replacement or tampering of system accessibility binaries (e.g., utilman.exe, sethc.exe, osk.exe) and anomalous modifications to registry keys used to redirect accessibility programs (such as IFEO keys). Additionally, execution of cmd.exe or other suspicious binaries triggered from the login screen by SYSTEM can be correlated as part of a behavior chain.
```

### T1546.009 — Event Triggered Execution: AppCert DLLs
_Also in: Privilege Escalation (TA0004)_

`DET0362 / AN1029` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); Process Creation (DC0032); Module Load (DC0016)

```text
Detection of AppCert DLL abuse involves correlating registry modifications to the AppCertDLLs key with subsequent unexpected DLL load behavior during process creation events. Specifically, defenders can observe abnormal DLLs being loaded into standard Windows processes after changes to the 'AppCertDLLs' registry value. Monitoring CreateProcess-family API executions with injected DLLs and linking those DLLs back to recent registry edits is key to identifying misuse. This is often accompanied by elevated privileges and potential lateral movement or discovery behavior.
```

### T1546.010 — Event Triggered Execution: AppInit DLLs
_Also in: Privilege Escalation (TA0004)_

`DET0557 / AN1536` · Platforms: Windows · Log sources: Process Creation (DC0032); Module Load (DC0016); Windows Registry Key Modification (DC0063)

```text
Registry key modification to AppInit_DLLs value followed by anomalous DLL loading by processes importing user32.dll, especially unsigned or uncommon DLLs, suggesting unauthorized AppInit persistence or privilege escalation.
```

### T1546.011 — Event Triggered Execution: Application Shimming
_Also in: Privilege Escalation (TA0004)_

`DET0017 / AN0051` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); Process Creation (DC0032); Module Load (DC0016); File Creation (DC0039)

```text
Correlated modification of AppCompat registry keys and execution of sdbinst.exe to install custom shim databases. Followed by DLL injection via shim behavior into target application processes.
```

### T1546.012 — Event Triggered Execution: Image File Execution Options Injection
_Also in: Privilege Escalation (TA0004)_

`DET0422 / AN1186` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); Process Creation (DC0032); Process Access (DC0035); Windows Registry Key Creation (DC0056)

```text
Registry key modifications under IFEO paths (e.g., Debugger value set under Image File Execution Options), especially for security-related or accessibility binaries, followed by anomalous process execution with debugger flags or SYSTEM-level access at login. Detectable by correlating registry modifications, process creation, and parent-child anomalies with unusual command-line usage or access tokens.
```

### T1546.013 — Event Triggered Execution: PowerShell Profile
_Also in: Privilege Escalation (TA0004)_

`DET0451 / AN1245` · Platforms: Windows · Log sources: File Creation (DC0039); File Modification (DC0061); Process Creation (DC0032); Command Execution (DC0064)

```text
Defenders can identify PowerShell profile-based persistence by correlating file creation or modification in known profile locations with subsequent PowerShell process launches that do not use the `-NoProfile` flag. Profile scripts loading unusual modules or launching external programs, particularly under elevated contexts, are suspicious and may represent adversary persistence or privilege escalation.
```

### T1546.014 — Event Triggered Execution: Emond
_Also in: Privilege Escalation (TA0004)_

`DET0555 / AN1534` · Platforms: macOS · Log sources: File Creation (DC0039); Process Creation (DC0032); File Modification (DC0061); Command Execution (DC0064)

```text
Detection focuses on identifying unauthorized file creation or modification within `/etc/emond.d/rules/` or `/private/var/db/emondClients`, which indicate attempts to register a malicious emond rule. Correlate with process execution of `/sbin/emond` and any launched commands it invokes, especially during boot or login events. Anomalies may include rules created by non-root users or unexpected shell commands executed by emond.
```

### T1546.015 — Event Triggered Execution: Component Object Model Hijacking
_Also in: Privilege Escalation (TA0004)_

`DET0481 / AN1323` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); Process Creation (DC0032); Module Load (DC0016)

```text
Correlate suspicious registry modifications to known COM object CLSIDs with subsequent DLL loads or unexpected binary execution paths. Detect placement of COM CLSID entries under HKEY_CURRENT_USER\Software\Classes\CLSID\ overriding default HKLM paths. Flag anomalous DLL loads traced back to hijacked COM registry changes.
```

### T1546.016 — Event Triggered Execution: Installer Packages
_Also in: Privilege Escalation (TA0004)_

`DET0330 / AN0938` · Platforms: macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Correlation of package install event with execution of postinstall scripts containing unknown binaries or abnormal CLI usage. Look for `/usr/sbin/installer` execution followed by child processes originating from postinstall script.
```

`DET0330 / AN0939` · Platforms: Linux · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Detection of maintainer scripts (e.g., postinst, preinst) being modified or executed during dpkg or rpm operations. Watch for script content that spawns additional processes or writes outside package scope.
```

`DET0330 / AN0940` · Platforms: Windows · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Detection of msiexec.exe running installer packages that result in anomalous process creation. Look for unexpected binaries executed by msiexec or custom action DLLs in the temp directory.
```

### T1546.017 — Event Triggered Execution: Udev Rules
_Also in: Privilege Escalation (TA0004)_

`DET0375 / AN1056` · Platforms: Linux · Log sources: File Modification (DC0061); Process Creation (DC0032); Command Execution (DC0064)

```text
Monitor for creation or modification of udev rules files in key directories (/etc/udev/rules.d/, /lib/udev/rules.d/, /usr/lib/udev/rules.d/). Look for RUN+= or IMPORT keys invoking suspicious binaries or scripts. Correlate this with process execution from systemd-udevd context, and file writes near udev reload/restart events. Combine this with unexpected background process spawning from udevd-related forks.
```

### T1546.018 — Event Triggered Execution: Python Startup Hooks
_Also in: Privilege Escalation (TA0004)_

`DET0258 / AN0713` · Platforms: Linux · Log sources: Process Creation (DC0032); File Modification (DC0061); File Metadata (DC0059); Network Traffic Content (DC0085)

```text
Defender observes unauthorized modification or creation of Python hook files such as `.pth`, `sitecustomize.py`, or `usercustomize.py` in Python `site-packages`, `dist-packages`, or user paths. This is often correlated with subsequent unexpected interpreter execution (e.g., python3 running without user interaction), changes in interpreter behavior (e.g., malicious imports), and outbound connections initiated from Python. Defender links write/modify actions on hook files with execve of python process and/or anomalous child process or network activity.
```

### T1547 — Boot or Logon Autostart Execution
_Also in: Privilege Escalation (TA0004)_

`DET0274 / AN0764` · Platforms: Windows · Log sources: Process Creation (DC0032); Windows Registry Key Modification (DC0063)

```text
Correlation of registry key modification for Run/RunOnce with abnormal parent-child process relationships and outlier execution at user logon or system startup
```

`DET0274 / AN0765` · Platforms: Linux · Log sources: File Creation (DC0039); File Modification (DC0061); Process Creation (DC0032)

```text
Correlates creation/modification of systemd service files or /etc/init.d scripts with outlier process behavior during boot
```

`DET0274 / AN0766` · Platforms: macOS · Log sources: Service Metadata (DC0041); File Modification (DC0061); Process Creation (DC0032)

```text
Observes creation or modification of LaunchAgent/LaunchDaemon property list files combined with anomalous plist payload execution after user logon
```

### T1547.001 — Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder
_Also in: Privilege Escalation (TA0004)_

`DET0365 / AN1032` · Platforms: Windows · Log sources: Process Creation (DC0032); Windows Registry Key Modification (DC0063); File Creation (DC0039)

```text
Correlation of Registry key creation/modification events under known Run/Startup keys with new or unusual binary paths or script-based payloads. Multi-event detection includes registry modification followed by process execution from non-standard directories or abnormal parent-child process relationships.
```

### T1547.002 — Boot or Logon Autostart Execution: Authentication Package
_Also in: Privilege Escalation (TA0004)_

`DET0207 / AN0583` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); Module Load (DC0016)

```text
Registry modification of the LSA Authentication Packages key followed by LSASS loading a non-standard or unsigned DLL. This includes unusual write access to `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`, especially during non-installation timeframes. Correlated with `lsass.exe` loading DLLs not present in baseline or lacking valid signatures.
```

### T1547.003 — Boot or Logon Autostart Execution: Time Providers
_Also in: Privilege Escalation (TA0004)_

`DET0122 / AN0341` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); File Creation (DC0039); Module Load (DC0016); Process Creation (DC0032)

```text
Behavioral correlation of privileged registry key creation under the W32Time TimeProviders path combined with a new DLL written to disk and potential process activity by LocalService. Indicates abuse of Time Providers for persistence.
```

### T1547.004 — Boot or Logon Autostart Execution: Winlogon Helper DLL
_Also in: Privilege Escalation (TA0004)_

`DET0404 / AN1133` · Platforms: Windows · Log sources: Module Load (DC0016); Process Creation (DC0032); Windows Registry Key Modification (DC0063); Windows Registry Key Access (DC0050)

```text
Monitor Windows Registry modifications to Winlogon keys (Shell, Userinit, Notify) that introduce new executable or DLL paths. Correlate these changes with subsequent DLL loading, image loads, or process creation originating from winlogon.exe or userinit.exe. Abnormal child process lineage or unauthorized binaries in C:\Windows\System32 may indicate abuse.
```

### T1547.005 — Boot or Logon Autostart Execution: Security Support Provider
_Also in: Privilege Escalation (TA0004)_

`DET0542 / AN1495` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); Module Load (DC0016); Process Creation (DC0032)

```text
Monitor registry modifications to `HKLM\SYSTEM\CurrentControlSet\Control\Lsa\Security Packages` or `...\OSConfig\Security Packages`, especially insertions of new DLL entries. Correlate this with subsequent DLL module loads into `lsass.exe`. Track unsigned or anomalous DLLs loading into LSASS using image load auditing. LSASS loads unsigned DLL due to AuditLevel=8 registry configuration or System reboot followed by DLL load into lsass.exe
```

### T1547.006 — Boot or Logon Autostart Execution: Kernel Modules and Extensions
_Also in: Privilege Escalation (TA0004)_

`DET0450 / AN1243` · Platforms: Linux · Log sources: Command Execution (DC0064); File Creation (DC0039); File Modification (DC0061)

```text
Monitor kernel module load/unload activity via modprobe, insmod, rmmod, or direct manipulation of /lib/modules. Correlate with installation of kernel headers, compilation commands, or downloads of .ko files. Detect anomalies in unsigned module loading or repeated module load attempts under non-root users.
```

`DET0450 / AN1244` · Platforms: macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032); Kernel Module Load (DC0031); File Modification (DC0061)

```text
Detect user-initiated kextload commands or modifications to /Library/Extensions. Correlate with changes to KextPolicy database or unauthorized developer signing identities. Alert on attempts to disable SIP or load legacy extensions from unsigned sources.
```

### T1547.007 — Boot or Logon Autostart Execution: Re-opened Applications
_Also in: Privilege Escalation (TA0004)_

`DET0125 / AN0349` · Platforms: macOS · Log sources: Process Creation (DC0032); File Modification (DC0061); Logon Session Metadata (DC0088); File Metadata (DC0059)

```text
Unusual modification or creation of loginwindow-related plist files in '~/Library/Preferences/ByHost' correlated with unauthorized application paths and execution upon login.
```

### T1547.008 — Boot or Logon Autostart Execution: LSASS Driver
_Also in: Privilege Escalation (TA0004)_

`DET0225 / AN0629` · Platforms: Windows · Log sources: Module Load (DC0016); Driver Load (DC0079); File Creation (DC0039); File Modification (DC0061); Windows Registry Key Creation (DC0056); Windows Registry Key Modification (DC0063)

```text
Unauthorized creation or modification of DLLs loaded by LSASS, abnormal registry values under LSA extensions, and anomalous DLL load activity into the lsass.exe process context—correlated during boot or logon events.
```

### T1547.009 — Boot or Logon Autostart Execution: Shortcut Modification
_Also in: Privilege Escalation (TA0004)_

`DET0180 / AN0510` · Platforms: Windows · Log sources: File Creation (DC0039); File Modification (DC0061); Process Creation (DC0032); File Metadata (DC0059)

```text
Detection correlates file creation or modification of `.lnk` (shortcut) files in autostart locations with anomalous parent-child process lineage or unsigned binaries. Defenders should watch for LNK creation/modification events outside of known software installations, patch events, or OS updates. Flag shortcut targets pointing to suspicious locations or unknown binaries, particularly those written by script interpreters or spawned from phishing delivery chains.
```

### T1547.010 — Boot or Logon Autostart Execution: Port Monitors
_Also in: Privilege Escalation (TA0004)_

`DET0204 / AN0580` · Platforms: Windows · Log sources: Process Creation (DC0032); Module Load (DC0016); Windows Registry Key Modification (DC0063); File Creation (DC0039); OS API Execution (DC0021)

```text
Detects suspicious registry modifications under `HKLM\SYSTEM\CurrentControlSet\Control\Print\Monitors\*\Driver`, DLL loads by `spoolsv.exe` of non-standard or unsigned modules, and abnormal usage of the `AddMonitor` API by non-installation processes. This pattern often indicates an attempt to persist a malicious DLL via the print monitor mechanism, particularly when correlated with creation of files in `C:\Windows\System32` not tied to known patches or installations.
```

### T1547.012 — Boot or Logon Autostart Execution: Print Processors
_Also in: Privilege Escalation (TA0004)_

`DET0026 / AN0074` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); File Creation (DC0039); Module Load (DC0016); Process Access (DC0035)

```text
Correlated registry modifications under Print Processors path, followed by DLL file creation within the system print processor directory, and DLL load by spoolsv.exe. Malicious execution often occurs during service restart or system boot, with SYSTEM-level privileges.
```

### T1547.013 — Boot or Logon Autostart Execution: XDG Autostart Entries
_Also in: Privilege Escalation (TA0004)_

`DET0390 / AN1096` · Platforms: Linux · Log sources: File Creation (DC0039); File Access (DC0055); Process Creation (DC0032); File Metadata (DC0059); Logon Session Creation (DC0067)

```text
Correlation of file creation/modification of `.desktop` files within XDG autostart directories, followed by execution of processes at user login initiated by the desktop environment. Malicious entries typically include suspicious Exec paths or anomalous names and are not associated with installed packages.
```

### T1547.014 — Boot or Logon Autostart Execution: Active Setup
_Also in: Privilege Escalation (TA0004)_

`DET0312 / AN0871` · Platforms: Windows · Log sources: Logon Session Metadata (DC0088); Process Creation (DC0032); Windows Registry Key Modification (DC0063); Windows Registry Key Creation (DC0056)

```text
Multi-event correlation of Registry creation under Active Setup with anomalous execution of processes at user logon. Behavioral patterns include creation/modification of HKLM Active Setup keys with non-standard StubPath values, followed by process execution from uncommon paths, unsigned binaries, or unusual parent-child lineage post-user login.
```

### T1547.015 — Boot or Logon Autostart Execution: Login Items
_Also in: Privilege Escalation (TA0004)_

`DET0121 / AN0340` · Platforms: macOS · Log sources: Process Creation (DC0032); File Modification (DC0061); OS API Execution (DC0021); Script Execution (DC0029)

```text
Creation or modification of Login Items using AppleScript or Service Management Framework. Detection focuses on file creation/modification of `backgrounditems.btm`, new executables in `Contents/Library/LoginItems/`, use of `SMLoginItemSetEnabled` API, or suspicious processes triggered post-login without user interaction. Behavioral pivot includes anomalous AppleEvents, suspicious parent-child process pairs, and login-triggered execution chains.
```

### T1554 — Compromise Host Software Binary
`DET0336 / AN0949` · Platforms: Windows · Log sources: File Creation (DC0039); File Modification (DC0061); Process Creation (DC0032)

```text
Monitors for unexpected modifications of system or application binaries, particularly signed executables. Correlates file write events with subsequent unsigned or anomalously signed process execution, and checks for tampered binaries outside normal patch cycles.
```

`DET0336 / AN0950` · Platforms: Linux · Log sources: File Modification (DC0061); Process Creation (DC0032)

```text
Detects modification of system or application binaries by monitoring /usr/bin, /bin, and other privileged directories. Correlates file integrity monitoring (FIM) events with unexpected process executions or service restarts.
```

`DET0336 / AN0951` · Platforms: macOS · Log sources: File Modification (DC0061); Process Creation (DC0032)

```text
Monitors binary modification in /Applications and system library paths. Detects unsigned or improperly signed binaries executed after modification. Tracks Gatekeeper or notarization bypass attempts tied to modified binaries.
```

`DET0336 / AN0952` · Platforms: ESXi · Log sources: File Modification (DC0061); Module Load (DC0016)

```text
Detects unauthorized modification of host binaries, modules, or services within ESXi. Correlates tampered files with subsequent unexpected service behavior or malicious module load attempts.
```

### T1556 — Modify Authentication Process
_Also in: Defense Impairment (TA0112), Credential Access (TA0006)_

`DET0104 / AN0287` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); Process Access (DC0035); Module Load (DC0016)

```text
Detects modification of LSASS and authentication DLLs, suspicious registry changes to password filter packages, and abnormal process access to lsass.exe. Correlates registry modifications, DLL loads, and process handle access events.
```

`DET0104 / AN0288` · Platforms: Linux · Log sources: File Modification (DC0061); Process Creation (DC0032)

```text
Detects modification of PAM configuration files, unauthorized new PAM modules, and suspicious process execution accessing PAM-related binaries. Correlates file modification events in /etc/pam.d/ with process execution of unauthorized binaries.
```

`DET0104 / AN0289` · Platforms: macOS · Log sources: File Modification (DC0061); Process Access (DC0035)

```text
Detects unauthorized additions or changes to /Library/Security/SecurityAgentPlugins and suspicious process activity attempting to hook authentication APIs. Correlates file modifications with abnormal plugin loads in authentication flows.
```

`DET0104 / AN0290` · Platforms: Identity Provider · Log sources: Cloud Service Modification (DC0069); User Account Modification (DC0010)

```text
Detects suspicious configuration changes in IdP authentication flows such as enabling reversible password encryption, MFA bypass, or policy weakening. Correlates policy modification events with unusual administrative activity.
```

`DET0104 / AN0291` · Platforms: IaaS · Log sources: User Account Modification (DC0010); Cloud Service Modification (DC0069)

```text
Detects unauthorized changes to IAM authentication configurations such as disabling MFA, creating backdoor access keys, or altering trust policies. Correlates identity policy updates with unusual login behavior.
```

### T1556.001 — Modify Authentication Process: Domain Controller Authentication
_Also in: Defense Impairment (TA0112), Credential Access (TA0006)_

`DET0271 / AN0757` · Platforms: Windows · Log sources: Process Access (DC0035); Module Load (DC0016); Logon Session Creation (DC0067); File Modification (DC0061)

```text
Detects anomalous process access to LSASS on domain controllers, suspicious module loads of authentication DLLs, and registry or file modifications indicative of Skeleton Key–style patching. Correlates LSASS access attempts with subsequent abnormal logon activity patterns.
```

### T1556.002 — Modify Authentication Process: Password Filter DLL
_Also in: Defense Impairment (TA0112), Credential Access (TA0006)_

`DET0472 / AN1303` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); File Creation (DC0039); Module Load (DC0016)

```text
Detects suspicious registration of new password filter DLLs into the authentication process. Correlates registry modifications to LSASS Notification Packages with subsequent DLL creation and loading events. Observes anomalous file placement of DLLs in system directories followed by LSASS loading the new filter during logon/password change activity.
```

### T1556.003 — Modify Authentication Process: Pluggable Authentication Modules
_Also in: Defense Impairment (TA0112), Credential Access (TA0006)_

`DET0454 / AN1250` · Platforms: Linux · Log sources: File Modification (DC0061); Process Creation (DC0032); Logon Session Creation (DC0067)

```text
Detects unauthorized modifications to PAM configuration files or shared object modules. Correlates file modification events under /etc/pam.d/ or /lib/security/ with unusual authentication activity such as multiple simultaneous logins, off-hours logins, or logons without corresponding physical/VPN access.
```

`DET0454 / AN1251` · Platforms: macOS · Log sources: Logon Session Creation (DC0067); File Modification (DC0061)

```text
Detects suspicious changes to macOS authorization and PAM plugin files. Correlates file modifications under /etc/pam.d/ or /Library/Security/SecurityAgentPlugins with unexpected authentication attempts or anomalous account usage.
```

### T1556.004 — Modify Authentication Process: Network Device Authentication
_Also in: Defense Impairment (TA0112), Credential Access (TA0006)_

`DET0272 / AN0758` · Platforms: Network Devices · Log sources: File Modification (DC0061); User Account Authentication (DC0002)

```text
Detects unauthorized modification of network device authentication by correlating OS image file changes, checksum mismatches, or memory verification failures with anomalous authentication events. Focus is on behaviors where patched images introduce hardcoded passwords or bypass native authentication.
```

### T1556.005 — Modify Authentication Process: Reversible Encryption
_Also in: Defense Impairment (TA0112), Credential Access (TA0006)_

`DET0589 / AN1621` · Platforms: Windows · Log sources: Active Directory Object Modification (DC0066); Process Creation (DC0032); Command Execution (DC0064)

```text
Detects enabling of reversible password encryption in Active Directory or Group Policy, suspicious PowerShell commands modifying AD user properties, and unusual account configuration changes correlated with policy modifications. Multi-event correlation links Group Policy edits, PowerShell command execution, and user account property changes to identify tampering with authentication encryption settings.
```

### T1556.006 — Modify Authentication Process: Multi-Factor Authentication
_Also in: Defense Impairment (TA0112), Credential Access (TA0006)_

`DET0190 / AN0543` · Platforms: Windows · Log sources: Active Directory Object Modification (DC0066); Script Execution (DC0029)

```text
Detects registry and Group Policy modifications that disable or weaken MFA, suspicious PowerShell usage modifying MFA-related attributes, and anomalous login sessions succeeding without expected MFA challenge.
```

`DET0190 / AN0544` · Platforms: Identity Provider · Log sources: Application Log Content (DC0038); User Account Modification (DC0010)

```text
Detects conditional access policy changes, exclusion of accounts from MFA enforcement, or registration of new MFA factors by non-admin or anomalous users.
```

`DET0190 / AN0545` · Platforms: IaaS · Log sources: Cloud Service Modification (DC0069)

```text
Detects API calls to cloud secrets/MFA configurations where MFA enforcement policies are disabled or bypassed.
```

`DET0190 / AN0546` · Platforms: Linux · Log sources: File Modification (DC0061); User Account Authentication (DC0002)

```text
Detects PAM module modifications or removal of MFA hooks in /etc/pam.d/ configurations, correlated with successful authentications lacking MFA prompts.
```

`DET0190 / AN0547` · Platforms: macOS · Log sources: File Modification (DC0061); User Account Authentication (DC0002)

```text
Detects modifications to authorization plugins responsible for MFA enforcement and correlates with suspicious login sessions missing MFA prompts.
```

`DET0190 / AN0548` · Platforms: SaaS · Log sources: User Account Modification (DC0010)

```text
Detects suspicious MFA method changes, such as registration of weaker factors (e.g., SMS), or removal of MFA requirements for specific accounts or groups.
```

`DET0190 / AN0549` · Platforms: Office Suite · Log sources: Application Log Content (DC0038)

```text
Detects MFA bypass attempts by modifying tenant-wide authentication policies or excluding high-value accounts from MFA enforcement.
```

### T1556.007 — Modify Authentication Process: Hybrid Identity
_Also in: Defense Impairment (TA0112), Credential Access (TA0006)_

`DET0293 / AN0814` · Platforms: Windows · Log sources: Module Load (DC0016); Active Directory Object Modification (DC0066); Logon Session Creation (DC0067)

```text
Detects injection or tampering of DLLs in hybrid identity agents (e.g., AzureADConnectAuthenticationAgentService), registry or configuration changes tied to PTA/AD FS, and anomalous LSASS or AD FS module loads correlated with authentication anomalies.
```

`DET0293 / AN0815` · Platforms: Identity Provider · Log sources: Application Log Content (DC0038); User Account Modification (DC0010)

```text
Detects registration of new PTA agents, conditional access changes disabling hybrid MFA enforcement, or suspicious updates to AD FS token-signing configurations.
```

`DET0293 / AN0816` · Platforms: IaaS · Log sources: Cloud Service Modification (DC0069)

```text
Detects API calls registering or updating hybrid identity connectors, modification of cloud-to-on-premises federation trust, and unusual token issuance logs.
```

`DET0293 / AN0817` · Platforms: Office Suite · Log sources: Application Log Content (DC0038)

```text
Detects tenant-wide authentication or conditional access changes that weaken hybrid identity enforcement, including disabling AD FS or bypassing hybrid MFA policies.
```

`DET0293 / AN0818` · Platforms: SaaS · Log sources: Application Log Content (DC0038)

```text
Detects suspicious changes to SAML/OAuth federation configurations, such as new signing certificates, altered endpoints, or claims issuance rules granting elevated privileges.
```

### T1556.008 — Modify Authentication Process: Network Provider DLL
_Also in: Defense Impairment (TA0112), Credential Access (TA0006)_

`DET0580 / AN1598` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); File Creation (DC0039); Process Access (DC0035); Module Load (DC0016)

```text
Detects registration of new or modified network provider DLLs via registry changes, anomalous file creation of DLLs in system directories, and suspicious process activity (mpnotify.exe interacting with non-standard DLLs). Multi-event correlation ties registry modification events to subsequent DLL loads during user logon activity.
```

### T1556.009 — Modify Authentication Process: Conditional Access Policies
_Also in: Defense Impairment (TA0112), Credential Access (TA0006)_

`DET0030 / AN0087` · Platforms: IaaS · Log sources: Cloud Service Modification (DC0069)

```text
Detects modifications to IAM conditions or policies that alter authentication behavior, such as adding permissive trusted IPs, removing MFA requirements, or changing regional access restrictions. Behavioral detection focuses on anomalous policy updates tied to privileged accounts and subsequent suspicious logon activity from previously blocked regions or devices.
```

`DET0030 / AN0088` · Platforms: Identity Provider · Log sources: Active Directory Object Modification (DC0066); Application Log Content (DC0038)

```text
Detects suspicious updates to conditional access or MFA enforcement policies in identity providers such as Entra ID, Okta, or JumpCloud. Focus is on removal of policy blocks, addition of broad exclusions, or registration of adversary-controlled MFA methods, followed by anomalous login activity that takes advantage of the modified policies.
```

### T1653 — Power Settings
`DET0417 / AN1174` · Platforms: Windows · Log sources: Process Creation (DC0032)

```text
Monitor command execution of powercfg.exe with arguments modifying sleep, hibernate, or display timeouts. Abnormal or repeated modifications to power settings outside administrative baselines may indicate persistence attempts. Correlate process creation with registry and system configuration changes to build behavioral chains.
```

`DET0417 / AN1175` · Platforms: Linux · Log sources: Command Execution (DC0064); File Modification (DC0061)

```text
Detect execution of system utilities (systemctl, systemd-inhibit, systemdsleep) modifying sleep or hibernate behavior. Abnormal edits to system configuration files (e.g., /etc/systemd/sleep.conf) should be correlated with process execution to identify persistence techniques.
```

`DET0417 / AN1176` · Platforms: macOS · Log sources: Process Creation (DC0032); File Modification (DC0061)

```text
Monitor pmset command executions altering sleep/hibernate/standby parameters. Unexpected modifications to /Library/Preferences/SystemConfiguration/com.apple.PowerManagement.plist or similar files should be correlated with process activity.
```

### T1668 — Exclusive Control
`DET0015 / AN0045` · Platforms: Windows · Log sources: Process Creation (DC0032); Process Termination (DC0033)

```text
Detects unusual command executions and service modifications that indicate self-patching or disabling of vulnerable services post-compromise. Defenders should monitor for service stop commands, suspicious process termination, and execution of binaries or scripts aligned with known patching or service management tools outside of expected admin contexts.
```

`DET0015 / AN0046` · Platforms: Linux · Log sources: Command Execution (DC0064); Process Termination (DC0033)

```text
Detects adversary attempts to monopolize control of compromised systems by issuing service stop commands, unloading vulnerable modules, or forcefully killing competing processes. Defenders should monitor audit logs and syslog for administrative utilities (systemctl, service, kill) being invoked outside of normal change management.
```

`DET0015 / AN0047` · Platforms: macOS · Log sources: Command Execution (DC0064); Process Termination (DC0033)

```text
Detects unauthorized termination of system daemons or commands issued through launchctl or kill to stop competing services or malware processes. Defenders should monitor unified logs and EDR telemetry for unusual service modifications or terminations.
```

### T1671 — Cloud Application Integration
`DET0539 / AN1487` · Platforms: Office Suite · Log sources: Active Directory Object Modification (DC0066); Cloud Service Modification (DC0069)

```text
Detects suspicious OAuth application integrations within Office 365 or Google Workspace environments, such as new app registrations, unexpected consent grants, or privilege assignments. Defenders should correlate between application creation/modification events and associated user or service principal activity to identify persistence via app integrations.
```

`DET0539 / AN1488` · Platforms: SaaS · Log sources: Cloud Service Modification (DC0069); Application Log Content (DC0038)

```text
Detects anomalous SaaS application integration activity across environments such as Slack, Salesforce, or other enterprise SaaS services. Focus is on unauthorized app additions, unusual permission grants, and persistence through service principal tokens.
```


# Privilege Escalation (TA0004)

### T1055 — Process Injection
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0508 / AN1399` · Platforms: Linux, Windows, macOS · Log sources: Process Access (DC0035); Process Creation (DC0032); Module Load (DC0016); OS API Execution (DC0021)

```text
Detects process injection by correlating memory manipulation API calls (e.g., VirtualAllocEx, WriteProcessMemory), suspicious thread creation (e.g., CreateRemoteThread), and unusual DLL loads within another process's context.
```

`DET0508 / AN1400` · Platforms: Linux, Windows, macOS · Log sources: OS API Execution (DC0021); File Access (DC0055); Process Modification (DC0020)

```text
Detects ptrace- or memfd-based process injection through audit logs capturing system calls (e.g., ptrace, mmap) targeting running processes along with suspicious file descriptors or memory writes.
```

`DET0508 / AN1401` · Platforms: Linux, Windows, macOS · Log sources: Process Access (DC0035); Process Metadata (DC0034); Module Load (DC0016)

```text
Detects memory-based injection by monitoring `task_for_pid`, `mach_vm_write`, and dylib injection patterns through `DYLD_INSERT_LIBRARIES` or manual memory mapping.
```

### T1055.001 — Process Injection: Dynamic-link Library Injection
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0389 / AN1095` · Platforms: Windows · Log sources: Process Access (DC0035); Process Creation (DC0032); Module Load (DC0016); Named Pipe Metadata (DC0048)

```text
Detects DLL injection through correlation of memory allocation and writing to remote process memory (e.g., VirtualAllocEx, WriteProcessMemory), followed by remote thread creation (e.g., CreateRemoteThread) that loads a suspicious or unsigned DLL using LoadLibrary or reflective loading.
```

### T1055.002 — Process Injection: Portable Executable Injection
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0106 / AN0297` · Platforms: Windows · Log sources: Process Access (DC0035); Process Modification (DC0020); Process Creation (DC0032); File Creation (DC0039)

```text
Detects PE injection through a behavioral sequence where one process opens (OpenProcess) a handle to another, allocates remote memory (VirtualAllocEx), writes a PE header (MZ) or shellcode (WriteProcessMemory), then initiates a new thread (CreateRemoteThread or NtCreateThreadEx) in that process—executing injected code in memory without touching disk. Optional: injects a trampoline or shellcode that unpacks/reflectively maps the payload.
```

### T1055.003 — Process Injection: Thread Execution Hijacking
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0295 / AN0822` · Platforms: Windows · Log sources: Process Access (DC0035); Process Modification (DC0020); OS API Execution (DC0021); Process Creation (DC0032)

```text
Detects hijacking of an existing thread (OpenThread) through a behavioral chain involving thread suspension (SuspendThread), memory modification (VirtualAllocEx + WriteProcessMemory), context manipulation (SetThreadContext), and thread resumption—all within another live process's address space (ResumeThread).
```

### T1055.004 — Process Injection: Asynchronous Procedure Call
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0100 / AN0277` · Platforms: Windows · Log sources: Process Access (DC0035); Process Modification (DC0020); OS API Execution (DC0021); Process Creation (DC0032)

```text
Detects malicious injection behavior involving memory allocation, remote thread queuing via APC (e.g., QueueUserAPC), and altered thread context within another live process to execute unauthorized code under legitimate context.
```

### T1055.005 — Process Injection: Thread Local Storage
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0467 / AN1289` · Platforms: Windows · Log sources: Module Load (DC0016); Process Access (DC0035); Process Modification (DC0020); OS API Execution (DC0021)

```text
Detects thread local storage (TLS) callback injection by monitoring memory modifications to PE headers and TLS directory structures during or after process hollowing events, followed by anomalous thread behavior prior to main entry point execution.
```

### T1055.008 — Process Injection: Ptrace System Calls
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0203 / AN0579` · Platforms: Linux · Log sources: OS API Execution (DC0021); Process Creation (DC0032); Process Metadata (DC0034)

```text
Detects ptrace-based process injection by correlating audit logs of ptrace syscalls, memory modifications (e.g., poketext, pokedata), and suspicious register manipulation on a target process not normally debugged by the originator. Alerts on processes attempting to ptrace non-child or privileged processes, especially those followed by abnormal memory or execution behavior.
```

### T1055.009 — Process Injection: Proc Memory
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0541 / AN1494` · Platforms: Linux · Log sources: File Modification (DC0061); OS API Execution (DC0021); File Access (DC0055)

```text
Detects adversary behavior where a process enumerates and modifies another process's memory using /proc/[pid]/maps and /proc/[pid]/mem files. This includes identifying gadgets via memory mappings and overwriting process memory via low-level file modification or dd usage.
```

### T1055.011 — Process Injection: Extra Window Memory Injection
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0217 / AN0608` · Platforms: Windows · Log sources: Process Access (DC0035); OS API Execution (DC0021); Process Creation (DC0032)

```text
Detects adversary manipulation of Extra Window Memory (EWM) in a GUI process, where the attacker uses SetWindowLong or SetClassLong to redirect function pointers to injected shellcode stored in shared memory, then triggers execution via a window message like SendNotifyMessage.
```

### T1055.012 — Process Injection: Process Hollowing
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0382 / AN1076` · Platforms: Windows · Log sources: Process Creation (DC0032); Process Access (DC0035); Process Modification (DC0020); OS API Execution (DC0021)

```text
Detects adversary use of suspended process creation, using the CREATE_SUSPENDED flag via CreateProcess, followed by unmapping the memory of the child process (NtUnmapViewOfSection) and replacing it with malicious code via VirtualAllocEx/WriteProcessMemory, then SetThreadContext and ResumeThread to begin execution within the hollowed process.
```

### T1055.013 — Process Injection: Process Doppelgänging
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0544 / AN1501` · Platforms: Windows · Log sources: Process Creation (DC0032); Process Access (DC0035); File Creation (DC0039); OS API Execution (DC0021)

```text
Detects adversary abuse of Transactional NTFS (TxF) and undocumented process loading mechanisms (e.g., NtCreateProcessEx) to create a hollowed process from an uncommitted, maliciously tainted file image in memory, later executed via NtCreateThreadEx.
```

### T1055.014 — Process Injection: VDSO Hijacking
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0448 / AN1241` · Platforms: Linux · Log sources: OS API Execution (DC0021); Process Modification (DC0020); Module Load (DC0016); Process Creation (DC0032)

```text
Detects the redirection of syscall execution flow via modification of VDSO code stubs or GOT entries to load and execute a malicious shared object through mmap and ptrace.
```

### T1055.015 — Process Injection: ListPlanting
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0331 / AN0941` · Platforms: Windows · Log sources: Process Access (DC0035); Process Modification (DC0020); Process Creation (DC0032); OS API Execution (DC0021)

```text
Detects the use of message-based injection by monitoring for sequences involving FindWindow (EnumWindows or EnumChildWindows), VirtualAllocEx or related API calls, combined with suspicious PostMessage/SendMessage (e.g., LVM_SETITEMPOSITION) use to SysListView32 controls, followed by LVM_SORTITEMS invocation instead of WriteProcessMemory.
```

### T1068 — Exploitation for Privilege Escalation
`DET0514 / AN1419` · Platforms: Containers, Linux, Windows, macOS · Log sources: Driver Load (DC0079); Process Creation (DC0032); Logon Session Metadata (DC0088)

```text
Detects exploitation attempts targeting vulnerable kernel drivers or OS components, often followed by unusual process or token behavior.
```

`DET0514 / AN1420` · Platforms: Containers, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Process Access (DC0035); Module Load (DC0016)

```text
Detects escalation via vulnerable setuid binaries or kernel modules, often chained with unusual access to /proc/kallsyms or /dev/kmem.
```

`DET0514 / AN1421` · Platforms: Containers, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016)

```text
Detects use of vulnerable kernel extensions or entitlements abused via setuid or AppleScript injection chains.
```

`DET0514 / AN1422` · Platforms: Containers, Linux, Windows, macOS · Log sources: Logon Session Creation (DC0067); Container Enumeration (DC0091)

```text
Detects container breakout behavior via exploitation (e.g., DirtyPipe, CVE-2022-0847), followed by host OS interaction or escalated capability assignment.
```

### T1134 — Access Token Manipulation
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0283 / AN0786` · Platforms: Windows · Log sources: Logon Session Metadata (DC0088); Process Creation (DC0032); Process Access (DC0035); OS API Execution (DC0021); Active Directory Object Modification (DC0066)

```text
Detection of suspicious token manipulation chains: use of token-related APIs (e.g., LogonUser, DuplicateTokenEx) or commands (runas) → spawning of a new process under a different security context (e.g., SYSTEM) → mismatched parent-child process lineage or anomalies in Event Tracing for Windows (ETW) token/PPID data → abnormal lateral or privilege escalation activity.
```

### T1134.001 — Access Token Manipulation: Token Impersonation/Theft
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0482 / AN1324` · Platforms: Windows · Log sources: Process Creation (DC0032); Process Access (DC0035); OS API Execution (DC0021)

```text
Detection of token duplication and impersonation attempts by correlating suspicious command-line executions (e.g., runas) with API calls to DuplicateToken, DuplicateTokenEx, ImpersonateLoggedOnUser, or SetThreadToken. The chain includes the initial command execution or in-memory API invocation → token handle duplication or thread token assignment → a new or existing process assuming the impersonated user's context.
```

### T1134.002 — Access Token Manipulation: Create Process with Token
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0456 / AN1253` · Platforms: Windows · Log sources: Process Creation (DC0032); Process Access (DC0035); OS API Execution (DC0021); Logon Session Metadata (DC0088); Active Directory Object Modification (DC0066)

```text
A process (often after stealing/creating a token) calls CreateProcessWithTokenW/CreateProcessAsUserW or uses runas to spawn a **new** process whose security context (SID/LogonId/IntegrityLevel) differs from its parent. Chain: (1) suspicious command/API → (2) privileged handle or token duplication/open → (3) new child process running as another user / higher integrity → (4) optional follow‑on privileged/lateral actions.
```

### T1134.003 — Access Token Manipulation: Make and Impersonate Token
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0498 / AN1375` · Platforms: Windows · Log sources: Process Creation (DC0032); Logon Session Metadata (DC0088); OS API Execution (DC0021)

```text
A process creates a brand‑new logon session/token (LogonUser*/LsaLogonUser) and then assigns/impersonates it (SetThreadToken/ImpersonateLoggedOnUser) to run actions under that freshly created security context. Chain: (1) suspicious command or script block (e.g., runas /netonly, PowerShell P/Invoke of LogonUser) → (2) ETW/API evidence of LogonUser*/SetThreadToken → (3) Security 4624 New Logon (often LogonType=9 NewCredentials or 2/3 from a non‑interactive parent) with no interactive desktop → (4) sysmon 1 process(es) executing with the new LogonId/SID different from the parent process → (5) optional privileged ops/lateral movement.
```

### T1134.004 — Access Token Manipulation: Parent PID Spoofing
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0489 / AN1351` · Platforms: Windows · Log sources: Process Creation (DC0032); OS API Execution (DC0021); Process Metadata (DC0034)

```text
A process explicitly forges its parent using EXTENDED_STARTUPINFO + PROC_THREAD_ATTRIBUTE_PARENT_PROCESS (UpdateProcThreadAttribute → CreateProcess[A/W]/CreateProcessAsUserW) or other Native API paths, resulting in **mismatched/implausible lineage** across ETW EventHeader ProcessId, Security 4688 Creator Process ID/Name, and sysmon ParentProcessGuid. Often paired with privilege escalation when the chosen parent runs as SYSTEM.
```

### T1134.005 — Access Token Manipulation: SID-History Injection
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0136 / AN0383` · Platforms: Windows · Log sources: Active Directory Object Modification (DC0066); User Account Metadata (DC0013); OS API Execution (DC0021)

```text
Detection of unauthorized modification of Active Directory SID-History attributes to escalate privileges. This chain involves: (1) privileged operations or API calls to DsAddSidHistory or related AD modification functions, (2) observed attribute changes in SID-History (Event ID 5136), (3) new logon sessions where the token includes unexpected or privileged SID-History values, and (4) follow-on resource access using elevated privileges derived from SID-History injection.
```

### T1484 — Domain or Tenant Policy Modification
_Also in: Stealth (formerly Defense Evasion) (TA0005), Defense Impairment (TA0112)_

`DET0270 / AN0755` · Platforms: Identity Provider, Windows · Log sources: Active Directory Object Modification (DC0066); File Modification (DC0061); Process Creation (DC0032)

```text
Adversary modifies Group Policy Objects (GPOs), domain trust, or directory service objects via GUI, CLI, or programmatic APIs. Behavior includes creation/modification of GPOs, delegation permissions, trust objects, or rogue domain controller registration.
```

`DET0270 / AN0756` · Platforms: Identity Provider, Windows · Log sources: Application Log Content (DC0038); User Account Authentication (DC0002)

```text
Adversary modifies tenant policy through changes to federation configuration, trust settings, or identity provider additions in Microsoft 365/AzureAD via Portal, PowerShell, or Graph API. Includes setting authentication to federated or updating federated domains.
```

### T1484.001 — Domain or Tenant Policy Modification: Group Policy Modification
_Also in: Stealth (formerly Defense Evasion) (TA0005), Defense Impairment (TA0112)_

`DET0305 / AN0854` · Platforms: Windows · Log sources: Active Directory Object Modification (DC0066); File Modification (DC0061); User Account Modification (DC0010); Process Creation (DC0032); File Creation (DC0039)

```text
Adversary modifies GPO containers or files under SYSVOL using LDAP, ADSI, PowerShell (e.g., New-GPOImmediateTask) or GUI tools. This includes directory object changes (e.g., gPCFileSysPath), delegation assignments (SeEnableDelegationPrivilege), and SYSVOL file writes (ScheduledTasks.xml, GptTmpl.inf).
```

### T1484.002 — Domain or Tenant Policy Modification: Trust Modification
_Also in: Stealth (formerly Defense Evasion) (TA0005), Defense Impairment (TA0112)_

`DET0458 / AN1259` · Platforms: Identity Provider, Windows · Log sources: Active Directory Object Modification (DC0066); User Account Modification (DC0010); Process Creation (DC0032)

```text
Adversary modifies Active Directory domain trust settings via `netdom`, `nltest`, or PowerShell to add new domain trust or alter federation. Modifications occur in AD object attributes like trustDirection, trustType, trustAttributes, often paired with SeEnableDelegationPrivilege or certificate injection.
```

`DET0458 / AN1260` · Platforms: Identity Provider, Windows · Log sources: Application Log Content (DC0038); Command Execution (DC0064)

```text
Adversary adds federated identity provider (IdP) or modifies tenant domain authentication from Managed to Federated. Detected via API, PowerShell, or Admin Portal through federation events like `Set domain authentication`, `Add federated identity provider`, or `Update-MsolFederatedDomain`.
```

### T1548 — Abuse Elevation Control Mechanism
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0345 / AN0975` · Platforms: IaaS, Identity Provider, Linux, Office Suite, Windows, macOS · Log sources: Process Creation (DC0032); Logon Session Metadata (DC0088); Windows Registry Key Modification (DC0063)

```text
Correlate registry modifications (e.g., UAC bypass registry keys), unusual parent-child process relationships (e.g., control.exe spawning cmd.exe), and unsigned elevated process executions with non-standard tokens or elevation flags.
```

`DET0345 / AN0976` · Platforms: IaaS, Identity Provider, Linux, Office Suite, Windows, macOS · Log sources: File Metadata (DC0059); Process Metadata (DC0034); OS API Execution (DC0021)

```text
Monitor audit logs for setuid/setgid bit changes, executions where UID ≠ EUID (indicative of sudo or privilege escalation), and high-integrity binaries launched by unprivileged users.
```

`DET0345 / AN0977` · Platforms: IaaS, Identity Provider, Linux, Office Suite, Windows, macOS · Log sources: OS API Execution (DC0021); Process Metadata (DC0034); Process Creation (DC0032)

```text
Detect execution of `/usr/libexec/security_authtrampoline` or use of AuthorizationExecuteWithPrivileges API, and monitor process lineage for unusual launches of GUI apps with escalated privileges.
```

`DET0345 / AN0978` · Platforms: IaaS, Identity Provider, Linux, Office Suite, Windows, macOS · Log sources: User Account Modification (DC0010)

```text
Monitor for unexpected privilege elevation operations via SAML assertion manipulation, role injection, or changes to identity mappings that result in access escalation.
```

`DET0345 / AN0979` · Platforms: IaaS, Identity Provider, Linux, Office Suite, Windows, macOS · Log sources: User Account Modification (DC0010); Process Metadata (DC0034)

```text
Detect sudden privilege escalations such as IAM role changes, user-assigned privilege boundaries, or elevation via assumed roles beyond normal behavior.
```

### T1548.001 — Abuse Elevation Control Mechanism: Setuid and Setgid
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0110 / AN0307` · Platforms: Linux, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
Correlation of chmod operations setting setuid/setgid bits followed by privileged process execution (EUID != UID), especially from user-writable or abnormal paths.
```

`DET0110 / AN0308` · Platforms: Linux, macOS · Log sources: Command Execution (DC0064); Process Metadata (DC0034)

```text
Observation of chmod commands setting setuid/setgid bits, paired with launch of binaries under elevated execution context (e.g., root-owned binaries launched by unprivileged users).
```

### T1548.002 — Abuse Elevation Control Mechanism: Bypass User Account Control
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0388 / AN1094` · Platforms: Windows · Log sources: Process Creation (DC0032); Logon Session Metadata (DC0088); Windows Registry Key Modification (DC0063); Process Access (DC0035); Module Load (DC0016)

```text
Detects a multi-event behavior chain involving UAC bypass attempts via known auto-elevated binaries (e.g., eventvwr.exe, sdclt.exe), unauthorized Registry changes to UAC-related keys, and anomalous process execution with elevated privileges but lacking standard parent-child lineage. Suspicious patterns include invocation of auto-elevated COM objects or manipulation of isolatedCommand Registry entries without consent prompts.
```

### T1548.003 — Abuse Elevation Control Mechanism: Sudo and Sudo Caching
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0052 / AN0142` · Platforms: Linux, macOS · Log sources: Process Metadata (DC0034); File Modification (DC0061)

```text
Correlate command executions involving 'sudo' with elevated effective user ID (euid=0), especially when tty_tickets is disabled or timestamp_timeout is actively abused.
```

`DET0052 / AN0143` · Platforms: Linux, macOS · Log sources: Command Execution (DC0064); Process Termination (DC0033)

```text
Detect sudo activity with NOPASSWD in /etc/sudoers or disabling tty_tickets, followed by immediate privileged commands (e.g., echo 'Defaults !tty_tickets' >> /etc/sudoers).
```

### T1548.004 — Abuse Elevation Control Mechanism: Elevated Execution with Prompt
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0395 / AN1111` · Platforms: macOS · Log sources: Process Creation (DC0032); OS API Execution (DC0021); User Account Authentication (DC0002)

```text
Detects abuse of AuthorizationExecuteWithPrivileges API to gain elevated privileges via user credential prompts, typically through invocation of /usr/libexec/security_authtrampoline. Detection involves correlation of API usage, binary reputation, and prompt context.
```

### T1548.005 — Abuse Elevation Control Mechanism: Temporary Elevated Cloud Access
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0393 / AN1105` · Platforms: IaaS, Identity Provider, Office Suite · Log sources: User Account Metadata (DC0013)

```text
Multiple AWS CloudTrail events indicating temporary privilege escalation via PassRole and AssumeRole targeting newly created services or non-interactive infrastructure.
```

`DET0393 / AN1106` · Platforms: IaaS, Identity Provider, Office Suite · Log sources: User Account Metadata (DC0013); User Account Authentication (DC0002)

```text
Token creation or access delegation where a user impersonates a higher-privileged service account or performs domain-wide delegation actions, such as GCP's serviceAccountTokenCreator or Workspace impersonation.
```

`DET0393 / AN1107` · Platforms: IaaS, Identity Provider, Office Suite · Log sources: Application Log Content (DC0038); User Account Authentication (DC0002)

```text
Detection of ApplicationImpersonation role assignment or delegated mailbox access to service principals or rarely used users, especially outside of normal hours or geographic norms.
```

### T1548.006 — Abuse Elevation Control Mechanism: TCC Manipulation
_Also in: Stealth (formerly Defense Evasion) (TA0005)_

`DET0534 / AN1474` · Platforms: macOS · Log sources: Process Creation (DC0032); File Modification (DC0061); Command Execution (DC0064); Host Status (DC0018)

```text
Unauthorized modification of TCC.db followed by elevated process execution under a trusted parent (e.g., Finder, SystemUIServer) or via launchctl environment override. Also includes identification of SIP being disabled, which is highly uncommon and a prerequisite for this abuse path.
```

### T1611 — Escape to Host
`DET0219 / AN0612` · Platforms: Containers, ESXi, Linux, Windows · Log sources: Container Creation (DC0072); Volume Modification (DC0092)

```text
Detection of container escape attempts via bind mounts, privileged containers, or abuse of docker.sock. Defenders may observe anomalous volume mount configurations (e.g., hostPath to / or /proc), unexpected privileged container launches, or use of container administration commands to access host resources. These events typically correlate with subsequent process execution on the host outside of normal container isolation.
```

`DET0219 / AN0613` · Platforms: Containers, ESXi, Linux, Windows · Log sources: OS API Execution (DC0021); Process Creation (DC0032)

```text
Detection of Linux container escape attempts via syscalls (`unshare`, `keyctl`, `mount`) or process execution outside container namespaces. Defenders may correlate unusual system calls from containerized processes with subsequent process creation on the host or modification of host resources.
```

`DET0219 / AN0614` · Platforms: Containers, ESXi, Linux, Windows · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Detection of Windows container escape attempts by observing processes accessing host directories, symbolic link abuse, or privilege escalation attempts. Defenders may detect anomalous process execution with access to system-level directories outside of container boundaries.
```

`DET0219 / AN0615` · Platforms: Containers, ESXi, Linux, Windows · Log sources: Kernel Module Load (DC0031)

```text
Detection of ESXi escape attempts by monitoring for anomalies in hypervisor logs such as unexpected VM operations, privilege escalation events, or attempts to load malicious kernel modules within the hypervisor environment.
```


# Stealth (formerly Defense Evasion) (TA0005)

### T1006 — Direct Volume Access
`DET0426 / AN1193` · Platforms: Network Devices, Windows · Log sources: Process Access (DC0035); Process Creation (DC0032)

```text
Processes accessing raw logical drives (e.g., .\C:) to bypass file system protections or directly manipulate data structures.
```

`DET0426 / AN1194` · Platforms: Network Devices, Windows · Log sources: Command Execution (DC0064)

```text
CLI or automated utilities accessing raw device volumes or flash storage directly (e.g., via copy flash:, format, or partition commands).
```

### T1014 — Rootkit
`DET0377 / AN1061` · Platforms: Linux, Windows, macOS · Log sources: Driver Load (DC0079); Service Creation (DC0060); File Creation (DC0039)

```text
Unauthorized or anomalous loading of kernel-mode drivers or DLLs, concealed services, or abnormal modification of boot components indicative of rootkit activity.
```

`DET0377 / AN1062` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Modification (DC0061); Module Load (DC0016)

```text
Abnormal loading of kernel modules, direct tampering with /dev, /proc, or LD_PRELOAD behaviors hiding processes or files.
```

`DET0377 / AN1063` · Platforms: Linux, Windows, macOS · Log sources: Module Load (DC0016); Service Creation (DC0060); File Modification (DC0061)

```text
Execution of unsigned kernel extensions (KEXTs), tampering with LaunchDaemons, or userspace hooks into system libraries.
```

### T1027 — Obfuscated Files or Information
`DET0378 / AN1064` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Correlates script execution or suspicious parent processes with creation or modification of encoded, compressed, or encrypted file formats (e.g., .zip, .7z, .enc) and abnormal command-line syntax or PowerShell obfuscation.
```

`DET0378 / AN1065` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); File Modification (DC0061); Command Execution (DC0064)

```text
Detects use of gzip, base64, tar, or openssl in scripts or commands that encode/encrypt files after file staging or system enumeration.
```

`DET0378 / AN1066` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); File Creation (DC0039)

```text
Monitors use of archive or encryption tools (zip, openssl) tied to user-scripted activity or binaries writing encoded payloads under /Users or /Volumes.
```

`DET0378 / AN1067` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085)

```text
Identifies transfer of base64, uuencoded, or high-entropy files over HTTP, FTP, or custom protocols in lateral movement or exfiltration streams.
```

`DET0378 / AN1068` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: File Metadata (DC0059); OS API Execution (DC0021)

```text
Detects encoded PowerCLI or Base64-encoded payloads staged via datastore uploads or shell access (e.g., ESXi Shell or backdoored VIBs).
```

### T1027.001 — Obfuscated Files or Information: Binary Padding
`DET0553 / AN1528` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Access (DC0055); File Creation (DC0039)

```text
Detects the creation or execution of padded binary files (e.g., large size but minimal legitimate content) followed by process execution or lateral movement from the host.
```

`DET0553 / AN1529` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055); Process Creation (DC0032); File Creation (DC0039)

```text
Detects abnormal creation of binary files with significant size that are subsequently executed or accessed by non-standard users.
```

`DET0553 / AN1530` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Monitors for anomalous binary files written to disk with padded size and subsequent execution by user or service context.
```

### T1027.002 — Obfuscated Files or Information: Software Packing
`DET0023 / AN0066` · Platforms: Linux, Windows, macOS · Log sources: Process Access (DC0035); Process Creation (DC0032)

```text
Detection of unpacking behavior through abnormal memory allocation, followed by executable code injection and execution from non-image sections.
```

`DET0023 / AN0067` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Process Modification (DC0020)

```text
Correlates ELF file execution with high-entropy writable memory segments and self-modifying code patterns.
```

`DET0023 / AN0068` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Process Modification (DC0020)

```text
Detection of packed Mach-O binaries unpacking into memory and transferring control to dynamically modified code segments.
```

### T1027.003 — Obfuscated Files or Information: Steganography
`DET0119 / AN0331` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); File Access (DC0055)

```text
Detects execution of image viewers or PowerShell scripts accessing or decoding files with mismatched MIME headers or embedded script-like byte patterns; often correlated with suspicious parent-child process lineage and outbound connections.
```

`DET0119 / AN0332` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055); Process Creation (DC0032); Network Connection Creation (DC0082)

```text
Detects access to media files followed by execution of scripts (bash, Python, etc.) referencing those same files, or outbound traffic triggered shortly after file read. Correlates unusual use of tools like steghide, exiftool, or image libraries.
```

`DET0119 / AN0333` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055); Process Creation (DC0032); Network Connection Creation (DC0082)

```text
Detects manipulation of PNG, JPG, or GIF files by user-initiated scripts followed by script execution or exfiltration behavior, especially from osascript, python, or bash, in combination with LaunchAgent persistence or curl activity.
```

### T1027.004 — Obfuscated Files or Information: Compile After Delivery
`DET0501 / AN1381` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Connection Creation (DC0082)

```text
Detects compilation activity using csc.exe, ilasm.exe, or msbuild.exe initiated by user-space processes outside typical development environments, followed by execution or network activity from newly written binaries.
```

`DET0501 / AN1382` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Connection Creation (DC0082)

```text
Detects GCC or Clang invoked on suspicious file paths (e.g., /tmp/, ~/Downloads) with output to executable binaries, followed by execution or outbound traffic from these binaries.
```

`DET0501 / AN1383` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Connection Creation (DC0082)

```text
Detects non-standard compilation activity via Xcode CLI tools or bundled GCC/MONO packages writing new executable files and executing them outside dev environments (e.g., user Downloads folder).
```

### T1027.005 — Obfuscated Files or Information: Indicator Removal from Tools
`DET0189 / AN0540` · Platforms: Linux, Windows, macOS · Log sources: Application Log Content (DC0038); Process Creation (DC0032); File Creation (DC0039)

```text
Detection of known tools or malware flagged by antivirus, followed by a near-term drop of a similar binary with modified signature and resumed activity (execution, C2, or persistence).
```

`DET0189 / AN0541` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Process Modification (DC0020); File Metadata (DC0059); Application Log Content (DC0038)

```text
Detection of anti-malware quarantining or flagging a tool, followed by a new binary written to disk with a similar function or name and a resumed process chain.
```

`DET0189 / AN0542` · Platforms: Linux, Windows, macOS · Log sources: Application Log Content (DC0038); File Metadata (DC0059)

```text
Detection of XProtect or AV quarantining a known tool, followed by modification (file size, hash, string) and subsequent re-execution by the same or related user.
```

### T1027.006 — Obfuscated Files or Information: HTML Smuggling
`DET0313 / AN0872` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); Process Creation (DC0032); File Metadata (DC0059); Network Traffic Content (DC0085)

```text
Detection of browser-based or email client-driven file creation (often from temp directories) following navigation to or execution of HTML files containing JavaScript Blob APIs or base64 Data URLs, with follow-on execution of the dropped payload. Leveraging Sysmon EventID 15 to inspect Zone.Identifier ADS for HostUrl/ReferrerUrl indicators (e.g., HostUrl=about:internet). Optional: absence of a large HTTP download record for the same URL/client in proxy logs (suggests local assembly)
```

`DET0313 / AN0873` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Detection of browser-based downloads from HTML sources that trigger file creation in temp or user directories followed by execution of new files within short timeframes and suspicious parent-child lineage.
```

`DET0313 / AN0874` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); Process Creation (DC0032); File Metadata (DC0059)

```text
Detection of HTML-based downloads via Safari/Chrome that create obfuscated files (e.g., .zip, .app, .js) in user directories and are followed by suspicious executions from preview or launch services.
```

### T1027.007 — Obfuscated Files or Information: Dynamic API Resolution
`DET0091 / AN0250` · Platforms: Windows · Log sources: Process Creation (DC0032); Module Load (DC0016); OS API Execution (DC0021)

```text
Behavioral chain involving suspicious use of GetProcAddress and LoadLibrary following memory allocation and manual mapping, often paired with low entropy strings, abnormal API use without static import tables, or delayed module load behaviors.
```

### T1027.008 — Obfuscated Files or Information: Stripped Payloads
`DET0019 / AN0055` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); File Metadata (DC0059)

```text
Executable or script payloads lacking symbol information and readable strings that are created or dropped by unusual or short-lived processes.
```

`DET0019 / AN0056` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); File Modification (DC0061); File Metadata (DC0059)

```text
Executable or binary files created without symbol tables or with stripped sections, especially by non-user shell processes or compilers invoked outside standard dev paths.
```

`DET0019 / AN0057` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: File Creation (DC0039); Process Creation (DC0032); File Metadata (DC0059)

```text
Creation of run-only AppleScripts or Mach-O binaries lacking symbol table and string references, especially when dropped by user space scripting engines or staging apps.
```

`DET0019 / AN0058` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085)

```text
Inbound binary payloads transferred over HTTP/S with compressed or encoded headers, lacking signature markers or metadata indicative of compiler/toolchain.
```

### T1027.009 — Obfuscated Files or Information: Embedded Payloads
`DET0214 / AN0599` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); Process Creation (DC0032); File Metadata (DC0059)

```text
Detection of executables or scripts containing hidden embedded resources or secondary payloads, often with anomalies in file size vs. functionality or dropped child binaries.
```

`DET0214 / AN0600` · Platforms: Linux, Windows, macOS · Log sources: File Modification (DC0061); File Metadata (DC0059); File Access (DC0055)

```text
Detection of shell scripts, ELF binaries, or archives containing embedded secondary payloads, self-extracting components, or unusual compression behavior during runtime.
```

`DET0214 / AN0601` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); Process Creation (DC0032); File Metadata (DC0059)

```text
Detection of Mach-O binaries or AppleScripts that contain nested, encoded, or run-only embedded payloads dropped at runtime.
```

### T1027.010 — Obfuscated Files or Information: Command Obfuscation
`DET0505 / AN1394` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Detection of command-line activity exhibiting syntactic obfuscation patterns, such as excessive escape characters, base64 encoding, command concatenation, or outlier command length and entropy.
```

`DET0505 / AN1395` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Detection of shell commands that leverage encoded execution, command chaining, excessive piping, or unusual token patterns indicative of obfuscation.
```

`DET0505 / AN1396` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
Detection of obfuscated commands via shell, osascript, or AppleScript interpreters using unusual tokens, encoding, variable substitution, or runtime string reconstruction.
```

### T1027.011 — Obfuscated Files or Information: Fileless Storage
`DET0344 / AN0973` · Platforms: Linux, Windows · Log sources: Windows Registry Key Modification (DC0063); WMI Creation (DC0008)

```text
Detects abuse of fileless storage mechanisms such as Registry keys, WMI classes, and Event Logs used to stage payloads, scripts, or encoded content outside traditional files.
```

`DET0344 / AN0974` · Platforms: Linux, Windows · Log sources: File Creation (DC0039); File Metadata (DC0059)

```text
Detects usage of shared memory directories (/dev/shm, /run/shm) for temporary storage of obfuscated, encoded, or executable data without persistence to disk.
```

### T1027.012 — Obfuscated Files or Information: LNK Icon Smuggling
`DET0405 / AN1134` · Platforms: Windows · Log sources: Process Creation (DC0032); File Metadata (DC0059); Network Connection Creation (DC0082)

```text
Correlates LNK file execution with embedded resource extraction or suspicious network activity following initial launch, often leading to payload delivery via disguised icons.
```

### T1027.013 — Obfuscated Files or Information: Encrypted/Encoded File
`DET0087 / AN0237` · Platforms: Linux, Windows, macOS · Log sources: Module Load (DC0016); Process Access (DC0035); Process Creation (DC0032)

```text
Detection of processes that load or decode encrypted/encoded files in memory and subsequently execute or inject them, indicating payload unpacking or memory-resident malware.
```

`DET0087 / AN0238` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082)

```text
Detection of suspicious use of shell utilities or scripts that decode or decrypt a payload and execute it without writing to disk.
```

`DET0087 / AN0239` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032); Process Modification (DC0020)

```text
Detection of encoded payloads being decoded and executed in-memory using scripting tools or third-party decoders.
```

### T1027.014 — Obfuscated Files or Information: Polymorphic Code
`DET0324 / AN0919` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016); Process Access (DC0035)

```text
Identifies self-modifying executables that exhibit changes in binary hash, entropy, or memory sections during or between executions—often tied to dynamic unpacking or decryption behaviors.
```

`DET0324 / AN0920` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016); File Modification (DC0061)

```text
Detects files or processes where execution results in frequent re-creation or modification of ELF binaries or interpreter scripts, often using chmod + execve with abnormal entropy.
```

`DET0324 / AN0921` · Platforms: Linux, Windows, macOS · Log sources: Process Metadata (DC0034); File Creation (DC0039); Process Creation (DC0032); Process Modification (DC0020)

```text
Tracks modification of executables or interpreter payloads (e.g., Mach-O, dylib) that mutate across runs—using scripting engines, JIT compilers, or side-loaded plugins.
```

### T1027.015 — Obfuscated Files or Information: Compression
`DET0281 / AN0782` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Monitors for compression tool usage (e.g., 7zip, WinRAR, MakeCab) that follows or precedes file modification, suspicious file types (e.g., .exe, .dll) being compressed, or dropped from self-extracting archives followed by immediate execution.
```

`DET0281 / AN0783` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); File Access (DC0055); File Modification (DC0061)

```text
Detects sequential command-line compression utilities (e.g., gzip, tar, zip, 7z) followed by execution of unpacked files, especially in temp directories or under non-standard locations like /dev/shm or /tmp with ELF binaries.
```

`DET0281 / AN0784` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Metadata (DC0059); File Creation (DC0039)

```text
Identifies archive utilities (e.g., ditto, unzip, xar, pkgutil) used to extract payloads to non-standard paths, then correlates with execution or file permission changes (e.g., chmod +x) and process spawns from decompressed location.
```

### T1027.016 — Obfuscated Files or Information: Junk Code Insertion
`DET0322 / AN0913` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); Process Access (DC0035); Process Creation (DC0032)

```text
Detects the presence of executables with high NOP padding, unusually large binary size for their function, and follow-on execution or memory injection from such files, especially when originating from temp or user-space paths.
```

`DET0322 / AN0914` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); Process Creation (DC0032); Process Modification (DC0020)

```text
Detects ELF binaries written to disk that demonstrate anomalous file size or entropy, quickly followed by execution or memory region writes into remote processes (e.g., using ptrace).
```

`DET0322 / AN0915` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Process Modification (DC0020); Process Access (DC0035)

```text
Identifies Mach-O binaries dropped into temporary directories with abnormally high binary size or padding patterns, followed by privilege escalation, exec, or memory mapping of other processes.
```

### T1027.017 — Obfuscated Files or Information: SVG Smuggling
`DET0510 / AN1407` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); Process Creation (DC0032); Network Connection Creation (DC0082)

```text
Detects suspicious SVG file creation or download events followed by script engine execution (e.g., wscript.exe, mshta.exe, rundll32.exe), network callbacks, or browser-based credential collection.
```

`DET0510 / AN1408` · Platforms: Linux, Windows, macOS · Log sources: File Modification (DC0061); Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Detects downloaded SVG files followed by execution of browser processes or tools like xdg-open, and rapid follow-on network connections or process spawns to interpreters like python or bash.
```

`DET0510 / AN1409` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Detects SVGs downloaded via browser that invoke AppleScript, osascript, or JavaScriptCore processes, followed by network egress or file drop to LaunchAgents or ~/Library.
```

### T1027.018 — Obfuscated Files or Information: Invisible Unicode
`DET0920 / AN2063` · Platforms: Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032); Script Execution (DC0029); File Creation (DC0039); Module Load (DC0016)

```text
Detection identifies execution of scripts or files that appear visually benign (low printable character ratio) but result in runtime decoding, dynamic evaluation, and subsequent process or network activity. Correlation links script execution with abnormal Unicode density and follow-on behavior such as child process creation or outbound connections.
```

`DET0920 / AN2064` · Platforms: Linux, Windows, macOS · Log sources: File Metadata (DC0059); Command Execution (DC0064)

```text
Detection identifies execution of scripts containing high concentrations of invisible Unicode characters followed by decoding or interpretation behaviors (e.g., base64 decode, eval) and subsequent process or network activity. Emphasis is placed on mismatch between file entropy/structure and execution output.
```

`DET0920 / AN2065` · Platforms: Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Command Execution (DC0064); File Access (DC0055)

```text
Detection identifies execution of scripts or applications containing invisible Unicode payloads reconstructed at runtime, correlated with abnormal AppleScript, JavaScript for Automation, or shell execution and subsequent process or network behavior inconsistent with visible file content.
```

### T1036 — Masquerading
`DET0127 / AN0355` · Platforms: Containers, ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Service Creation (DC0060)

```text
Adversary renames LOLBINs or deploys binaries with spoofed file names, internal PE metadata, or misleading icons to appear legitimate. File creation is followed by execution or service registration inconsistent with known usage.
```

`DET0127 / AN0356` · Platforms: Containers, ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Modification (DC0061); File Metadata (DC0059)

```text
Adversary drops renamed binaries in uncommon directories (e.g., /tmp, /dev/shm) or uses special characters in names (e.g., trailing space, Unicode RLO). Execution or cronjob registration follows shortly after file drop.
```

`DET0127 / AN0357` · Platforms: Containers, ESXi, Linux, Windows, macOS · Log sources: Process Metadata (DC0034); Process Creation (DC0032); File Metadata (DC0059)

```text
Adversary creates disguised launch daemons or apps with misleading names and bundle metadata (e.g., Info.plist values inconsistent with binary path or icon). Launch is correlated with user logon or persistence setup.
```

`DET0127 / AN0358` · Platforms: Containers, ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Image Metadata (DC0028); File Modification (DC0061)

```text
Adversary uses renamed container images, injects files into containers with misleading names or metadata (e.g., renamed system binaries), and executes them during startup or scheduled jobs.
```

`DET0127 / AN0359` · Platforms: Containers, ESXi, Linux, Windows, macOS · Log sources: Service Metadata (DC0041); Command Execution (DC0064)

```text
Adversary places scripts or binaries with misleading names in /etc/rc.local.d or /var/spool/cron, or registers services with legitimate-sounding names not present in default ESXi builds.
```

### T1036.001 — Masquerading: Invalid Code Signature
`DET0031 / AN0089` · Platforms: Windows, macOS · Log sources: Process Creation (DC0032); File Metadata (DC0059); Command Execution (DC0064)

```text
Execution of binaries with invalid digital signatures, where metadata claims code is signed but validation fails. Behavior is often correlated with suspicious parent processes or unexpected execution paths.
```

`DET0031 / AN0090` · Platforms: Windows, macOS · Log sources: File Metadata (DC0059); Process Creation (DC0032); File Modification (DC0061)

```text
Binaries or applications executed with tampered or unverifiable code signatures. Often tied to Gatekeeper bypasses, App Translocation, or use of unsigned launch daemons by untrusted users.
```

### T1036.002 — Masquerading: Right-to-Left Override
`DET0527 / AN1461` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064); File Metadata (DC0059)

```text
Execution of files containing right-to-left override characters (U+202E) to masquerade true file extensions. Often found in phishing payloads or file downloads.
```

`DET0527 / AN1462` · Platforms: Linux, Windows, macOS · Log sources: File Metadata (DC0059); Process Creation (DC0032); File Access (DC0055)

```text
Execution of files with reversed filename extensions using Unicode RTLO character. Frequently used to deceive Gatekeeper and users in Safari or Mail-based phishing.
```

`DET0527 / AN1463` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Metadata (DC0059); File Access (DC0055)

```text
Execution of user-downloaded or created scripts with hidden extensions due to RTLO character insertion in filename, often present in desktop environments or phishing campaigns.
```

### T1036.003 — Masquerading: Rename Legitimate Utilities
`DET0005 / AN0012` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Command Execution (DC0064)

```text
Execution of binaries where the on-disk filename does not match PE metadata such as OriginalFilename or InternalName. Often observed with renamed LOLBAS or system binaries like rundll32, powershell, or psexec.
```

`DET0005 / AN0013` · Platforms: Linux, Windows, macOS · Log sources: Process Metadata (DC0034); Process Creation (DC0032); File Modification (DC0061)

```text
Execution of renamed or relocated native macOS utilities with uncommon names or non-default paths (e.g., renamed osascript, bash, or curl).
```

`DET0005 / AN0014` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Metadata (DC0059); Command Execution (DC0064)

```text
Execution of renamed common utilities (e.g., bash, nc, python, sh) from atypical directories or with names intended to deceive defenders or EDRs.
```

### T1036.004 — Masquerading: Masquerade Task or Service
`DET0117 / AN0324` · Platforms: Linux, Windows, macOS · Log sources: Service Creation (DC0060); Scheduled Job Creation (DC0001); Process Creation (DC0032)

```text
Creation or modification of Windows services or scheduled tasks with names or descriptions mimicking legitimate entries, followed by anomalous execution of untrusted binaries or LOLBAS.
```

`DET0117 / AN0325` · Platforms: Linux, Windows, macOS · Log sources: Scheduled Job Modification (DC0012); Service Metadata (DC0041); Scheduled Job Metadata (DC0005)

```text
Creation or modification of systemd service units or cron jobs using deceptive naming and untrusted command paths, often followed by lateral network activity or privilege escalation.
```

`DET0117 / AN0326` · Platforms: Linux, Windows, macOS · Log sources: Scheduled Job Metadata (DC0005); Process Creation (DC0032); Service Metadata (DC0041)

```text
Creation of LaunchAgents or LaunchDaemons with names resembling known system services but executing non-Apple signed code or scripts.
```

### T1036.005 — Masquerading: Match Legitimate Resource Name or Location
`DET0347 / AN0983` · Platforms: Containers, ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Detects processes or binaries executed from trusted directories (e.g., System32) or using trusted names (e.g., svchost.exe) where the metadata, hash, or parent process does not align with legitimate activity patterns.
```

`DET0347 / AN0984` · Platforms: Containers, ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Access (DC0055); Process Modification (DC0020); File Metadata (DC0059)

```text
Detects renamed binaries or scripts placed into trusted paths like /usr/bin or /lib with mismatched metadata or unexpected creation/modification times.
```

`DET0347 / AN0985` · Platforms: Containers, ESXi, Linux, Windows, macOS · Log sources: Process Metadata (DC0034); File Metadata (DC0059)

```text
Detects binaries or launch daemons in /System/Library or /Applications with mismatched bundle names, unexpected metadata, or improper installation origin.
```

`DET0347 / AN0986` · Platforms: Containers, ESXi, Linux, Windows, macOS · Log sources: Image Metadata (DC0028); Process Metadata (DC0034)

```text
Detects malicious containers or pods using names, labels, or namespaces that mimic legitimate workloads; also checks for image layer mismatches and unauthorized resource deployments.
```

`DET0347 / AN0987` · Platforms: Containers, ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016); Service Metadata (DC0041); Scheduled Job Creation (DC0001)

```text
Detects VIBs, scripts, or binaries placed into directories like /bin or /etc/vmware with names mimicking standard ESXi components. Also monitors unauthorized creation of services.
```

### T1036.006 — Masquerading: Space after Filename
`DET0292 / AN0812` · Platforms: Linux, macOS · Log sources: Process Creation (DC0032); File Metadata (DC0059)

```text
Detection of file execution where the file name contains a trailing space to masquerade as a known executable. Adversaries may exploit the way command line interpreters handle file names with trailing whitespace.
```

`DET0292 / AN0813` · Platforms: Linux, macOS · Log sources: Process Creation (DC0032); File Access (DC0055)

```text
Execution of renamed or dropped files with a trailing space to deceive users or analysts, especially in LaunchAgents or LaunchDaemons.
```

### T1036.007 — Masquerading: Double File Extension
`DET0366 / AN1033` · Platforms: Windows · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Detects adversary behavior where a file with a benign-looking first extension (e.g., .txt, .jpg) ends with a dangerous second extension (e.g., .exe, .scr), and is subsequently executed. The behavior chain includes file creation with misleading naming and user or system-initiated process execution from the disguised file.
```

### T1036.008 — Masquerading: Masquerade File Type
`DET0226 / AN0630` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); Process Creation (DC0032)

```text
Detects behavior where files with non-executable or misleading extensions (e.g., .jpg, .txt) are created or modified but subsequently executed as binaries based on internal file headers or abnormal parent process lineage. This includes identifying polyglot files or malformed magic bytes indicative of masquerading attempts.
```

`DET0226 / AN0631` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Metadata (DC0059)

```text
Detects when a script or binary is named with misleading or benign-looking extensions (.jpg, .doc) and is then executed via command line or a scheduled task. Includes ELF header mismatches and content-type inconsistencies on disk.
```

`DET0226 / AN0632` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Detects binaries disguised as media or document types through extension-only masquerading or by modifying the file signature. Observes execution of files whose extension is not typically executable (.jpg, .txt), yet have valid Mach-O headers or execute via Terminal or launch services.
```

### T1036.009 — Masquerading: Break Process Trees
`DET0443 / AN1223` · Platforms: Linux, macOS · Log sources: OS API Execution (DC0021); Process Creation (DC0032)

```text
Detects anomalous process execution patterns where a process's parent terminates quickly after process creation or is re-parented to 'init' (PID 1), often indicating double-fork or daemon-style detachment. These behaviors sever the parent-child relationship and obscure the execution origin in process tree analysis.
```

`DET0443 / AN1224` · Platforms: Linux, macOS · Log sources: Process Creation (DC0032); OS API Execution (DC0021)

```text
Detects execution patterns where a child process is detached from its original parent, often showing up under 'launchd' (PID 1) with no parent lineage. These breakages in the process tree are indicative of evasive techniques using daemon(), fork() or background execution flags.
```

### T1036.010 — Masquerading: Masquerade Account Name
`DET0383 / AN1077` · Platforms: Containers, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: User Account Creation (DC0014); User Account Metadata (DC0013)

```text
Detects adversary behavior where a newly created or renamed user account closely resembles existing service or administrator accounts to blend in and avoid detection. Common patterns include prefix/suffix modifications, homoglyphs, or use of names like 'admin1', 'adm1n', or 'backup_help'.
```

`DET0383 / AN1078` · Platforms: Containers, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: User Account Creation (DC0014); User Account Modification (DC0010); User Account Metadata (DC0013)

```text
Detects creation or renaming of accounts with names that closely match known service, root, or admin accounts. Behavior often follows account discovery or deletion, attempting to blend into system activity logs using trusted name conventions.
```

`DET0383 / AN1079` · Platforms: Containers, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: User Account Creation (DC0014); User Account Modification (DC0010); User Account Metadata (DC0013)

```text
Detects adversary creation of cloud or IdP accounts whose names resemble existing privileged or service accounts. May indicate preparation for privilege escalation or defense evasion.
```

`DET0383 / AN1080` · Platforms: Containers, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: User Account Creation (DC0014)

```text
Monitors for the creation of accounts inside containers using names that resemble legitimate orchestrator or backup identities to mask adversary persistence.
```

### T1036.011 — Masquerading: Overwrite Process Arguments
`DET0164 / AN0466` · Platforms: Linux · Log sources: Process Metadata (DC0034); Process Modification (DC0020)

```text
Detects adversary behavior where the command-line arguments of a running process are overwritten in memory to spoof the process name, typically replacing it with a benign or misleading string. The detection correlates unexpected null byte sequences, discrepancies between /proc/<pid>/cmdline and process ancestry, and suspicious memory writes shortly after process start.
```

### T1036.012 — Masquerading: Browser Fingerprint
`DET0898 / AN2029` · Platforms: Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085); Network Connection Creation (DC0082); OS API Execution (DC0021)

```text
Process execution without GUI context (e.g., powershell.exe, wscript.exe) generates HTTP traffic with a spoofed User-Agent mimicking a legitimate browser. No corresponding UI application (e.g., msedge.exe) is active or in parent lineage. The User-Agent deviates from known enterprise baselines or contains spoofed platform indicators.  User-Agent strings can be gathered with API calls such as ShellExecuteW to open the default browser on a socket to receive an HTTP reply, or by hard coding the User-Agent string for a specific browser.
```

`DET0898 / AN2031` · Platforms: Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085); Network Connection Creation (DC0082); Process Creation (DC0032)

```text
Detection of HTTP outbound requests with inconsistent or spoofed User-Agent headers from command-line tools (e.g., curl, wget, python requests) following interactive user shells or scheduled jobs outside of normal user session behavior.
```

`DET0898 / AN2032` · Platforms: Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Observation of scripted network requests (e.g., using osascript, curl, or python) that include mismatched or spoofed browser User-Agent strings compared to the typical macOS Safari or Chrome baseline, especially when triggered by non-interactive launch agents, login hooks, or background daemons.
```

### T1070 — Indicator Removal
`DET0184 / AN0520` · Platforms: Containers, ESXi, Linux, Network Devices, Office Suite, Windows, macOS · Log sources: File Deletion (DC0040); Application Log Content (DC0038); Windows Registry Key Modification (DC0063)

```text
Monitors sequences involving deletion/modification of logs, registry keys, scheduled tasks, or prefetch files following suspicious process activity or elevated access escalation.
```

`DET0184 / AN0521` · Platforms: Containers, ESXi, Linux, Network Devices, Office Suite, Windows, macOS · Log sources: File Deletion (DC0040); Application Log Content (DC0038)

```text
Detects deletion or overwriting of bash history, syslog, audit logs, and .ssh metadata following privilege elevation or suspicious process spawning.
```

`DET0184 / AN0522` · Platforms: Containers, ESXi, Linux, Network Devices, Office Suite, Windows, macOS · Log sources: Application Log Content (DC0038); File Deletion (DC0040); File Modification (DC0061)

```text
Detects clearing of unified logs, deletion of plist files tied to persistence, and manipulation of Terminal history after initial execution.
```

`DET0184 / AN0523` · Platforms: Containers, ESXi, Linux, Network Devices, Office Suite, Windows, macOS · Log sources: File Deletion (DC0040); File Metadata (DC0059)

```text
Monitors tampering with audit logs, volumes, or mounted storage often used for side-channel logging (e.g., /var/log inside containers) post-compromise.
```

`DET0184 / AN0524` · Platforms: Containers, ESXi, Linux, Network Devices, Office Suite, Windows, macOS · Log sources: File Deletion (DC0040)

```text
Tracks suspicious use of ESXi shell commands or PowerCLI to delete logs, rotate system files, or tamper with hostd/vpxa history.
```

`DET0184 / AN0525` · Platforms: Containers, ESXi, Linux, Network Devices, Office Suite, Windows, macOS · Log sources: Scheduled Job Modification (DC0012); Application Log Content (DC0038)

```text
Detects deletion or hiding of security-related mail rules, audit mailboxes, or calendar/log sync artifacts indicative of tampering post-intrusion.
```

### T1070.003 — Indicator Removal: Clear Command History
`DET0165 / AN0467` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); File Deletion (DC0040)

```text
Detects adversary behavior clearing command history via history -c, deletion or modification of ~/.bash_history, or manipulation of the HISTFILE environment variable post-login.
```

`DET0165 / AN0468` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); File Modification (DC0061)

```text
Detects adversary clearing shell history using history -c or deleting/altering ~/.zsh_history or ~/.bash_history. Focus on sessions with missing or wiped history.
```

`DET0165 / AN0469` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); File Deletion (DC0040); File Modification (DC0061)

```text
Detects PowerShell Clear-History invocation or deletion of ConsoleHost_history.txt to erase past PowerShell session history.
```

`DET0165 / AN0470` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: File Deletion (DC0040)

```text
Detects modification or truncation of /var/log/shell.log used to persist ESXi shell command history. Especially suspicious shortly after login or config changes.
```

`DET0165 / AN0471` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Detects use of clear history or clear logging commands on network device CLI to remove past activity logs.
```

### T1070.004 — Indicator Removal: File Deletion
`DET0140 / AN0392` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Deletion (DC0040); File Access (DC0055); Command Execution (DC0064)

```text
Detects adversary behavior deleting artifacts (e.g., dropped payloads, evidence files) using native or external utilities (e.g., del, erase, SDelete). Detects deletion events correlated with unusual process lineage or timing post-execution.
```

`DET0140 / AN0393` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Deletion (DC0040); Process Creation (DC0032)

```text
Detects deletion of suspicious files (e.g., payloads, temp exes, scripts) via rm, unlink, or secure deletion tools like shred, especially when performed by unexpected users or shortly after execution.
```

`DET0140 / AN0394` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Modification (DC0061); Process Creation (DC0032)

```text
Detects removal of adversary artifacts via rm, unlink, or secure tools, with focus on shell sessions, temp files, and modified LaunchAgents or system directories.
```

`DET0140 / AN0395` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Deletion (DC0040)

```text
Detects manual or scripted removal of logs, artifacts, or malware droppings via rm or PowerCLI in ESXi shell. Focus on deletions from /tmp/, /var/core/, or /scratch.
```

### T1070.005 — Indicator Removal: Network Share Connection Removal
`DET0103 / AN0286` · Platforms: Windows · Log sources: Logon Session Creation (DC0067); Process Creation (DC0032); Command Execution (DC0064); Network Traffic Content (DC0085)

```text
Detects network share disconnection attempts using command-line tools like net use /delete, PowerShell Remove-SmbMapping, and correlation with process lineage and SMB session teardown activity.
```

### T1070.006 — Indicator Removal: Timestomp
`DET0591 / AN1626` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Metadata (DC0059); File Access (DC0055); OS API Execution (DC0021)

```text
Detects attempts to modify file timestamps via API usage (e.g., SetFileTime), CLI tools (e.g., w32tm, PowerShell), or double-timestomp behavior where $SI and $FN timestamps are mismatched or reverted.
```

`DET0591 / AN1627` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Metadata (DC0059)

```text
Detects use of timestamp-altering commands like touch -a -m -t or touch -r, particularly when executed by unusual users or in suspicious directories.
```

`DET0591 / AN1628` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Metadata (DC0059)

```text
Detects timestamp changes using touch, SetFile, or direct metadata tampering (e.g., xattr manipulation) from Terminal, scripts, or low-level APIs.
```

`DET0591 / AN1629` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Modification (DC0061)

```text
Detects abuse of busybox commands (e.g., touch) or log timestamp tampering during backdoor persistence or evasion.
```

### T1070.007 — Indicator Removal: Clear Network Connection History and Configurations
`DET0049 / AN0133` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Windows Registry Key Modification (DC0063); Process Creation (DC0032); Command Execution (DC0064); Firewall Rule Modification (DC0051)

```text
Detects attempts to clear RDP/network history and modify network configuration artifacts through command execution, registry key deletion, firewall rule changes, and suspicious file deletions (e.g., Default.rdp, registry edits to Terminal Server Client keys).
```

`DET0049 / AN0134` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); File Modification (DC0061)

```text
Detects deletion or overwriting of logs/configs that store SSH or proxy activity, such as /var/log/auth.log or custom .bash_history clearing tied to SSH sessions or firewall rule changes.
```

`DET0049 / AN0135` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); File Modification (DC0061)

```text
Detects removal of Remote Login or Screen Sharing logs in Unified Logging, deletion of com.apple.UTun, or suspicious Terminal use of rm, sudo pfctl -F all to clear network state/config history.
```

`DET0049 / AN0136` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Network Traffic Content (DC0085)

```text
Detects firewall rule modifications or reset of logs/connection tables (e.g., clear logging, erase startup-config, write erase) following remote access activity on routers, switches, or VPN appliances.
```

### T1070.008 — Indicator Removal: Clear Mailbox Data
`DET0266 / AN0737` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Command Execution (DC0064); File Deletion (DC0040); File Modification (DC0061); Application Log Content (DC0038)

```text
Detects mailbox manipulation or deletion via PowerShell (e.g., Remove-MailboxExportRequest), file deletion from Outlook data stores (Unistore.db), or tampering with quarantined mail logs.
```

`DET0266 / AN0738` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Process Creation (DC0032); File Deletion (DC0040)

```text
Detects the use of mail utilities like mail or mailx to delete mailbox content, or file-level deletion of inbox files from /var/spool/mail/ or /var/mail/ following suspicious sessions.
```

`DET0266 / AN0739` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Command Execution (DC0064); File Deletion (DC0040)

```text
Detects removal of Apple Mail artifacts via AppleScript or direct deletion of mailbox content in ~/Library/Mail/, especially when preceded by Remote Login or C2-related API access.
```

`DET0266 / AN0740` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Application Log Content (DC0038); Command Execution (DC0064)

```text
Detects Exchange Online or on-prem transport rule changes (e.g., header stripping) and mailbox export cleanup via Remove-MailboxExportRequest, as well as admin actions via Exchange PowerShell sessions.
```

### T1070.009 — Indicator Removal: Clear Persistence
`DET0040 / AN0113` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); User Account Deletion (DC0009); Scheduled Job Creation (DC0001); Windows Registry Key Modification (DC0063)

```text
Detects adversary activity that removes persistence artifacts such as services, registry keys, scheduled tasks, user accounts, and binaries through commands like sc delete, schtasks /delete, or reg delete.
```

`DET0040 / AN0114` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Deletion (DC0040)

```text
Detects removal of persistence artifacts such as crontab entries, systemd service units, and malicious user accounts through commands like crontab -r, rm /etc/systemd/system/*.service, or userdel.
```

`DET0040 / AN0115` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Deletion (DC0040)

```text
Detects deletion of launch agents (~/Library/LaunchAgents/) and launch daemons (/Library/LaunchDaemons/), especially after suspicious process execution or when tied to known persistence methods.
```

`DET0040 / AN0116` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Deletion (DC0040)

```text
Detects adversary removal of persistence implants (e.g., rc.local entries or crontab injections) via CLI (rm, sed, crontab -r) and deletion of startup or management scripts.
```

### T1070.010 — Indicator Removal: Relocate Malware
`DET0439 / AN1216` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: File Creation (DC0039); File Deletion (DC0040)

```text
Detects the relocation of malicious executables via copy/move actions across suspicious folders (e.g., from Downloads to System32), followed by deletion of the original source or renaming to blend into legitimate binaries.
```

`DET0439 / AN1217` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: File Modification (DC0061)

```text
Detects binary movement or copying between untrusted and trusted paths (e.g., /tmp/ → /usr/bin/ or /etc/init.d/) that may indicate persistence attempts or cleanup of origin traces.
```

`DET0439 / AN1218` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); File Modification (DC0061)

```text
Detects movement of binaries to ~/Library/, /System/, or app bundle locations, especially after initial execution or download from Safari or Mail.
```

`DET0439 / AN1219` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Detects firmware or script relocation attempts (e.g., CLI-based copy, move, or rename) between temporary partitions and config startup folders on routers or switches.
```

### T1140 — Deobfuscate/Decode Files or Information
`DET0275 / AN0767` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Process Access (DC0035)

```text
An adversary leverages built-in tools such as certutil.exe, powershell.exe, or copy.exe to decode, reassemble, or extract hidden malicious content from obfuscated containers or encoded formats. The decoding utility often spawns shortly after file staging or download and may be chained with script interpreters or further payload execution.
```

`DET0275 / AN0768` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064)

```text
The adversary uses native utilities like base64, gzip, tar, or openssl to decode, decompress, or decrypt files that were previously staged or downloaded. These tools may be chained with curl/wget and executed via bash/zsh, often to extract an embedded payload or reverse shell script.
```

`DET0275 / AN0769` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064)

```text
The adversary invokes built-in scripting or decoding tools like base64, plutil, or AppleScript-based utilities to decode files embedded in staging artifacts. Decoding often occurs post-download or as part of post-exploitation payload deployment via zsh, python, or osascript.
```

### T1202 — Indirect Command Execution
`DET0200 / AN0576` · Platforms: Windows · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); File Creation (DC0039)

```text
Cause→effect chain: (1) A user or service launches an indirection utility (e.g., forfiles.exe, pcalua.exe, wsl.exe, scriptrunner.exe, ssh.exe with -o ProxyCommand/LocalCommand). (2) That utility spawns a secondary program/command (PowerShell, cmd, msiexec, regsvr32, curl, arbitrary EXE) and/or opens outbound network connections. (3) Optional precursor modification of SSH config to persist LocalCommand/ProxyCommand. Correlate process creation, command/script content, file access to %USERPROFILE%.ssh\config, and network connections from the utility or its child.
```

### T1207 — Rogue Domain Controller
_Also in: Defense Impairment (TA0112)_

`DET0276 / AN0770` · Platforms: Windows · Log sources: Active Directory Object Creation (DC0087); Active Directory Credential Request (DC0084); Active Directory Object Access (DC0071); Active Directory Object Modification (DC0066); Network Traffic Content (DC0085)

```text
Detection of rogue Domain Controller registration and Active Directory replication abuse by correlating: (1) creation/modification of nTDSDSA and server objects in the Configuration partition, (2) unexpected usage of Directory Replication Service SPNs (GC/ or E3514235-4B06-11D1-AB04-00C04FC2DCD2), (3) replication RPC calls (DrsAddEntry, DrsReplicaAdd, GetNCChanges) originating from non-DC hosts, and (4) Kerberos authentication by non-DC machines using DRS-related SPNs. These events in combination, especially from hosts outside the Domain Controllers OU, may indicate DCShadow or rogue DC activity.
```

### T1211 — Exploitation for Stealth
`DET0595 / AN1633` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016)

```text
Detects exploitation attempts targeting defensive security software or OS services. Defender observation includes abnormal process behavior (e.g., AV or EDR crashing unexpectedly), unsigned/untrusted modules loaded into defensive processes, or privilege escalation from security agent services. Multi-event correlation ties exploitation attempts to subsequent evasive behavior like service termination or missing logs.
```

`DET0595 / AN1634` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); Application Log Content (DC0038)

```text
Detects kernel- or user-space exploitation attempts targeting auditd, AV daemons, or security monitoring agents. Defender observation includes unexpected segfaults, privilege escalation attempts from low-privileged processes, or modifications to security binaries. Correlates exploitation attempts with subsequent gaps in logging or terminated processes.
```

`DET0595 / AN1635` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038); Process Creation (DC0032)

```text
Detects exploitation of macOS security and integrity services, such as Gatekeeper, XProtect, or EDR agents. Defender observations include unsigned processes attempting privileged operations, abnormal termination of security daemons, or modification of system integrity logs.
```

`DET0595 / AN1636` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Detects exploitation of IaaS cloud security boundaries to evade defense controls. Defender perspective includes anomalous API calls that bypass audit logging, disable monitoring, or manipulate guardrails (e.g., CloudTrail tampering). Correlation highlights when exploitation attempts precede sudden absence of expected telemetry.
```

`DET0595 / AN1637` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Detects adversary abuse of SaaS platform vulnerabilities to bypass logging, monitoring, or consent boundaries. Defender perspective focuses on abnormal application integration events, missing audit logs, or API calls from unauthorized service principals that align with exploitation attempts.
```

### T1216 — System Script Proxy Execution
`DET0466 / AN1288` · Platforms: Windows · Log sources: Process Creation (DC0032); Command Execution (DC0064); Module Load (DC0016); Process Access (DC0035); File Creation (DC0039)

```text
Execution of Microsoft-signed scripts (e.g., pubprn.vbs, installutil.exe, wscript.exe, cscript.exe) used to proxy execution of untrusted or external binaries. Behavior is detected through command-line process lineage, child process spawning, and unsigned payload execution from signed parent.
```

### T1216.001 — System Script Proxy Execution: PubPrn
`DET0528 / AN1464` · Platforms: Windows · Log sources: Process Creation (DC0032); Command Execution (DC0064); Network Connection Creation (DC0082); Module Load (DC0016)

```text
Execution of PubPrn.vbs via cscript.exe using the 'script:' moniker to load and execute a remote .sct scriptlet file, bypassing signature validation and proxying remote payloads through a signed Microsoft script host.
```

### T1216.002 — System Script Proxy Execution: SyncAppvPublishingServer
`DET0440 / AN1220` · Platforms: Windows · Log sources: Process Creation (DC0032); Command Execution (DC0064); Module Load (DC0016); Process Access (DC0035)

```text
Execution of SyncAppvPublishingServer.vbs through wscript.exe with a command-line containing embedded PowerShell, proxying malicious PowerShell execution through a Microsoft-signed VBScript interpreter to evade detection and restrictions.
```

### T1218 — System Binary Proxy Execution
`DET0081 / AN0226` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); Module Load (DC0016)

```text
Execution of trusted, Microsoft-signed binaries such as rundll32.exe, msiexec.exe, or regsvr32.exe used to execute externally hosted, unsigned, or suspicious payloads through command-line parameters or network retrieval.
```

`DET0081 / AN0227` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082)

```text
Execution of trusted system binaries (e.g., split, tee, bash, env) used in uncommon sequences or chained behaviors to execute malicious payloads or perform actions inconsistent with normal system or script behavior.
```

`DET0081 / AN0228` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082)

```text
Use of system binaries such as osascript, bash, or curl to download or execute unsigned code or files in conjunction with application proxying.
```

### T1218.001 — System Binary Proxy Execution: Compiled HTML File
`DET0342 / AN0968` · Platforms: Windows · Log sources: Process Creation (DC0032); File Creation (DC0039); Module Load (DC0016); Network Connection Creation (DC0082)

```text
Execution of hh.exe to open a .chm file followed by suspicious child processes or script engine invocation (VBScript, JScript, mshta, powershell). Behavior includes loading a CHM file from untrusted locations, or immediately spawning commands indicative of payload execution.
```

### T1218.002 — System Binary Proxy Execution: Control Panel
`DET0194 / AN0558` · Platforms: Windows · Log sources: Process Creation (DC0032); File Creation (DC0039); Module Load (DC0016); Windows Registry Key Creation (DC0056)

```text
Execution of control.exe or rundll32.exe with parameters pointing to CPL files, especially from non-standard directories or newly created files, followed by suspicious child process execution or registry modifications registering new Control Panel items.
```

### T1218.003 — System Binary Proxy Execution: CMSTP
`DET0328 / AN0932` · Platforms: Windows · Log sources: Command Execution (DC0064); Network Connection Creation (DC0082); Process Creation (DC0032); Process Access (DC0035); Windows Registry Key Creation (DC0056); Windows Registry Key Modification (DC0063); File Creation (DC0039)

```text
Execution of CMSTP.exe with arguments pointing to suspicious or remote INF/SCT/DLL payloads, optionally followed by outbound network connections to untrusted IPs, process injection via COM interfaces (CMSTPLUA, CMLUAUTIL), registry modifications registering malicious profiles, or creation of suspicious INF/DLL/SCT files prior to execution.
```

### T1218.004 — System Binary Proxy Execution: InstallUtil
`DET0138 / AN0388` · Platforms: Windows · Log sources: Command Execution (DC0064); Process Creation (DC0032); File Creation (DC0039); Module Load (DC0016)

```text
Execution of InstallUtil.exe from .NET framework directories with arguments specifying non-standard or attacker-supplied assemblies, especially when followed by suspicious child process creation or script execution. Detection also includes correlation of newly created binaries prior to InstallUtil invocation and anomalous command-line usage compared to historical baselines.
```

### T1218.005 — System Binary Proxy Execution: Mshta
`DET0506 / AN1397` · Platforms: Windows · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); File Creation (DC0039)

```text
Detection of mshta.exe execution where command-line arguments reference remote or local HTA/script content (VBScript/JScript) followed by subsequent file creation, network retrieval, or process spawning that indicates payload execution outside standard Internet Explorer security context. Correlation includes parent process lineage, command-line inspection, and network connection creation to untrusted or anomalous endpoints.
```

### T1218.007 — System Binary Proxy Execution: Msiexec
`DET0158 / AN0445` · Platforms: Windows · Log sources: Process Creation (DC0032); Module Load (DC0016); Network Connection Creation (DC0082)

```text
Detection of msiexec.exe execution where command-line arguments reference remote MSI packages, UNC paths, HTTP/HTTPS URLs, or DLLs, correlated with subsequent module loads and/or network connections to previously unseen destinations. The behavioral chain links process creation of msiexec.exe with suspicious parameters, network activity to retrieve payloads, and module loading indicative of malicious installation or DLL execution.
```

### T1218.008 — System Binary Proxy Execution: Odbcconf
`DET0486 / AN1335` · Platforms: Windows · Log sources: Process Creation (DC0032); Module Load (DC0016); Network Connection Creation (DC0082)

```text
Identifies abuse of odbcconf.exe to execute malicious DLLs using the REGSVR command flag. Behavior chain: (1) Process creation of odbcconf.exe with /REGSVR or /A {REGSVR ...} arguments → (2) DLL load by odbcconf.exe of non-standard or unsigned modules → (3) Optional follow-on process creation or network activity from loaded DLL.
```

### T1218.009 — System Binary Proxy Execution: Regsvcs/Regasm
`DET0361 / AN1028` · Platforms: Windows · Log sources: Process Creation (DC0032); Module Load (DC0016); Windows Registry Key Creation (DC0056); Windows Registry Key Modification (DC0063); File Creation (DC0039); Command Execution (DC0064); Network Connection Creation (DC0082)

```text
Abuse of Regsvcs.exe or Regasm.exe to execute arbitrary code embedded in .NET assemblies via [ComRegisterFunction]/[ComUnregisterFunction]. Behavioral chain: (1) Process creation of regsvcs/regasm with suspicious assembly paths/flags → (2) Assembly/DLL load inside regsvcs/regasm → (3) Registry writes to HKCR\CLSID/ProgID during COM registration → (4) Optional child process or network activity spawned by installer/registration code.
```

### T1218.010 — System Binary Proxy Execution: Regsvr32
`DET0282 / AN0785` · Platforms: Windows · Log sources: Process Creation (DC0032); Module Load (DC0016); Network Connection Creation (DC0082)

```text
Detection focuses on identifying anomalous regsvr32.exe executions that deviate from normal administrative or system use. Defenders may observe regsvr32.exe loading scriptlets or DLLs from unusual paths (especially temporary directories or remote URLs), command-line arguments invoking /i or /u with suspicious file references, network connections initiated by regsvr32.exe, and unsigned or untrusted DLLs being loaded shortly after regsvr32.exe invocation. Correlated sequences include regsvr32.exe process creation, module load of DLL/scriptlet, and optional outbound network traffic.
```

### T1218.011 — System Binary Proxy Execution: Rundll32
`DET0475 / AN1308` · Platforms: Windows · Log sources: Process Creation (DC0032); Module Load (DC0016); File Creation (DC0039); Network Connection Creation (DC0082)

```text
Detects rundll32.exe invoked with atypical arguments (.dll, .cpl, javascript:, mshtml). DLLs not normally loaded by rundll32 are mapped into memory. Control_RunDLL or RunHTMLApplication invoked. Suspicious DLLs or scripts accessed from disk or network. Rundll32 reaches out to external domains (e.g., fetching .sct or .hta).
```

### T1218.012 — System Binary Proxy Execution: Verclsid
`DET0042 / AN0118` · Platforms: Windows · Log sources: Process Creation (DC0032); Module Load (DC0016); Windows Registry Key Modification (DC0063); Network Connection Creation (DC0082)

```text
Detects abuse of verclsid.exe to execute COM objects by monitoring process creation, CLSID arguments, DLLs or scriptlet engines loaded into memory, and If the CLSID points to remote SCT/HTA content, verclsid.exe makes outbound connections.
```

### T1218.013 — System Binary Proxy Execution: Mavinject
`DET0433 / AN1207` · Platforms: Windows · Log sources: Process Creation (DC0032); Process Access (DC0035); Module Load (DC0016); File Creation (DC0039); Command Execution (DC0064); Network Connection Creation (DC0082)

```text
Abuse of mavinject.exe to inject DLLs or import descriptors into another running process. Chain: (1) mavinject.exe starts with /INJECTRUNNING or /HMODULE → (2) mavinject obtains high-access handles to a target process (VM_WRITE/CREATE_THREAD) → (3) target process loads attacker DLL (module load) → (4) optional follow-on child activity or network egress from the target process.
```

### T1218.014 — System Binary Proxy Execution: MMC
`DET0222 / AN0622` · Platforms: Windows · Log sources: Process Creation (DC0032); Module Load (DC0016); File Creation (DC0039); Windows Registry Key Creation (DC0056); Windows Registry Key Modification (DC0063); OS API Execution (DC0021); Network Connection Creation (DC0082); Command Execution (DC0064)

```text
Abuse of mmc.exe to execute non-Microsoft or user-staged .msc files and malicious COM CLSIDs. Behavioral chain: (1) suspicious mmc.exe invocation with /a or -Embedding and non-standard .msc path → (2) COM activation of non-baseline CLSIDs by mmc.exe → (3) mmc.exe loads non-baseline DLLs (user-writable/UNC/unsigned) → (4) optional network/DNS activity from mmc.exe.
```

### T1218.015 — System Binary Proxy Execution: Electron Applications
`DET0025 / AN0071` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Module Load (DC0016); Network Connection Creation (DC0082)

```text
Abuse of trusted Electron apps (Teams, Slack, Chrome) to spawn child processes or execute payloads via malicious command-line arguments (e.g., --gpu-launcher) and modified app resources (.asar). Behavior chain: suspicious parent process (Electron app) → unusual command-line args → child process creation → optional DLL/network artifacts.
```

`DET0025 / AN0072` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Abuse of Linux Electron binaries by modifying app.asar or config JS files and spawning unexpected child processes (bash, curl, python).
```

`DET0025 / AN0073` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Abuse of macOS Electron apps by modifying app.asar bundles and spawning child processes (osascript, curl, sh) from Electron executables.
```

### T1220 — XSL Script Processing
`DET0205 / AN0581` · Platforms: Windows · Log sources: Process Creation (DC0032); Module Load (DC0016)

```text
Execution of XSL scripts via msxsl.exe or wmic.exe using embedded JScript or VBScript for proxy execution. Detection correlates process creation, command-line patterns, and module load behavior of scripting components (e.g., jscript.dll).
```

### T1221 — Template Injection
`DET0566 / AN1564` · Platforms: Windows · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082)

```text
Detection of Office or document viewer processes (e.g., winword.exe) initiating network connections to remote templates or executing scripts due to manipulated template references (e.g., embedded in .docx, .rtf, or .dotm files), followed by suspicious child process creation (e.g., PowerShell).
```

### T1222 — File and Directory Permissions Modification
_Also in: Defense Impairment (TA0112)_

`DET0299 / AN0834` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Metadata (DC0059); Active Directory Object Modification (DC0066); File Creation (DC0039); Command Execution (DC0064)

```text
Sequential behavioral chain of privilege escalation through permission modification: (1) Process creation of permission-modifying utilities (icacls, takeown, attrib, cacls), (2) Correlation with unusual user context or timing, (3) DACL modification events targeting sensitive files/directories, (4) Subsequent file access or modification attempts indicating successful privilege bypass
```

`DET0299 / AN0835` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Metadata (DC0059); Command Execution (DC0064)

```text
Behavioral sequence of unauthorized privilege escalation via permission modification: (1) chmod/chown/setfacl process execution with suspicious parameters, (2) Targeting of critical system files or unusual permission values, (3) Correlation with non-privileged user context or unusual timing patterns, (4) Follow-on file access indicating successful permission bypass
```

`DET0299 / AN0836` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Metadata (DC0059)

```text
macOS-specific permission modification behavioral chain: (1) chmod/chown/chflags process execution, (2) System Integrity Protection (SIP) bypass attempts, (3) Extended attribute (xattr) modifications, (4) Unified log correlation with file system events, (5) Subsequent access to previously restricted resources
```

`DET0299 / AN0837` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Metadata (DC0059); Active Directory Object Modification (DC0066)

```text
ESXi hypervisor permission modification behavioral chain: (1) SSH access to ESXi host, (2) chmod/chown execution on VMFS datastore files or system configuration, (3) Modification of VM configuration files (.vmx) or virtual disk permissions, (4) Hostd service log correlation, (5) vCenter permission change events if centrally managed
```

### T1222.001 — File and Directory Permissions Modification: Windows Permissions
_Also in: Defense Impairment (TA0112)_

`DET0418 / AN1177` · Platforms: Windows · Log sources: Process Creation (DC0032); Active Directory Object Modification (DC0066); File Metadata (DC0059); File Creation (DC0039); Command Execution (DC0064); WMI Creation (DC0008)

```text
Multi-stage Windows DACL manipulation behavioral chain: (1) Process creation of permission-modifying utilities (icacls.exe, takeown.exe, attrib.exe, cacls.exe) or PowerShell ACL cmdlets, (2) Command-line analysis revealing privilege escalation intent through suspicious parameters (/grant, /takeown, /T, Set-Acl), (3) DACL modification events (4670) correlating with process execution, (4) Subsequent file access attempts (4663) indicating successful permission bypass, (5) Potential follow-on persistence or lateral movement activities
```

### T1222.002 — File and Directory Permissions Modification: Linux and Mac Permissions
_Also in: Defense Impairment (TA0112)_

`DET0351 / AN0998` · Platforms: Linux, macOS · Log sources: File Metadata (DC0059); Command Execution (DC0064); Process Creation (DC0032)

```text
Linux permission escalation behavioral chain: (1) Process creation of permission modification utilities (chmod, chown, chgrp, setfacl) with suspicious parameters indicating privilege escalation intent, (2) System call analysis revealing direct file metadata manipulation (chmod, fchmod, chown, fchown syscalls), (3) Extended attribute and ACL modifications targeting critical system paths, (4) Temporal correlation with subsequent file access or process execution from modified locations, (5) Anomalous permission patterns deviating from system baselines
```

`DET0351 / AN0999` · Platforms: Linux, macOS · Log sources: Process Creation (DC0032); File Modification (DC0061); File Metadata (DC0059)

```text
macOS permission and attribute manipulation behavioral chain: (1) Process execution of permission utilities (chmod, chown, chgrp) or macOS-specific tools (chflags) with suspicious parameters, (2) System Integrity Protection (SIP) bypass attempts through permission modifications, (3) File flags manipulation (uchg, schg, hidden) for evasion or persistence, (4) Extended attribute (xattr) modifications affecting security metadata, (5) Unified log correlation with file system events and subsequent access patterns, (6) Gatekeeper and code signing bypass through permission/attribute manipulation
```

### T1480 — Execution Guardrails
`DET0562 / AN1551` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); User Account Authentication (DC0002); Logon Session Creation (DC0067); Network Connection Creation (DC0082); Module Load (DC0016); Process Modification (DC0020); File Creation (DC0039); Windows Registry Key Modification (DC0063); WMI Creation (DC0008); Command Execution (DC0064)

```text
Windows environmental validation behavioral chain: (1) Rapid system discovery reconnaissance through WMI queries, registry enumeration, and network share discovery, (2) Environment-specific artifact collection (hostname, domain, IP addresses, installed software, hardware identifiers), (3) Cryptographic operations or conditional logic based on collected environmental values, (4) Selective payload execution contingent on environmental validation results, (5) Temporal correlation between discovery activities and subsequent execution or network communication
```

`DET0562 / AN1552` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Access (DC0055); Network Connection Creation (DC0082); Command Execution (DC0064); User Account Authentication (DC0002)

```text
Linux environmental validation behavioral chain: (1) Intensive system enumeration through command execution (uname, hostname, ifconfig, lsblk, mount), (2) File system reconnaissance targeting specific paths, network configurations, and installed packages, (3) Process and user enumeration to validate target environment characteristics, (4) Conditional script execution or binary activation based on environmental criteria, (5) Network connectivity validation and external IP address resolution for geolocation verification
```

`DET0562 / AN1553` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Access (DC0055)

```text
macOS environmental validation behavioral chain: (1) System profiling through system_profiler, sysctl, and hardware discovery commands, (2) Network interface and configuration enumeration for geolocation and network environment validation, (3) Application installation and version discovery for software environment fingerprinting, (4) Security feature detection (SIP, Gatekeeper, XProtect status), (5) Conditional payload execution based on macOS-specific environmental criteria and System Integrity Protection bypass validation
```

`DET0562 / AN1554` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
ESXi hypervisor environmental validation behavioral chain: (1) Virtual machine inventory and configuration enumeration through vim-cmd and esxcli commands, (2) Host hardware and network configuration discovery for hypervisor environment validation, (3) Datastore and storage configuration reconnaissance, (4) vCenter connectivity and cluster membership validation, (5) Selective malware deployment based on virtualization infrastructure characteristics and target VM validation
```

### T1480.001 — Execution Guardrails: Environmental Keying
`DET0474 / AN1305` · Platforms: Linux, Windows, macOS · Log sources: Logon Session Creation (DC0067); Process Creation (DC0032); Network Connection Creation (DC0082); Module Load (DC0016); Process Access (DC0035); WMI Creation (DC0008); Command Execution (DC0064)

```text
Windows-specific environmental keying behavioral chain: (1) Rapid system information discovery through multiple techniques (WMI queries, registry enumeration, network share discovery, hostname/domain checks), (2) Target validation through specific environmental artifact collection (AD domain membership, network topology, installed software versions), (3) Cryptographic operation correlation indicating payload decryption based on collected environmental values, (4) Subsequent malicious code execution following successful environmental validation, (5) Temporal clustering of discovery activities suggesting automated environmental assessment
```

`DET0474 / AN1306` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Access (DC0055); Process Creation (DC0032)

```text
Linux environmental keying behavioral chain: (1) System information gathering through native commands (uname, hostname, id, whoami, ifconfig/ip) and file system enumeration, (2) Network configuration discovery (route tables, DNS settings, network interfaces), (3) Filesystem and mount point analysis for target-specific directories or devices, (4) Process and service enumeration to identify target-specific software, (5) Cryptographic library usage correlation with collected environmental data, (6) Payload execution following successful environmental validation
```

`DET0474 / AN1307` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064); File Access (DC0055)

```text
macOS environmental keying behavioral chain: (1) System information discovery through native utilities (system_profiler, sw_vers, hostname, dscl) and Security framework queries, (2) Hardware and software enumeration including serial numbers, installed applications, and system versions, (3) Network configuration assessment (networksetup, scutil) and wireless network discovery, (4) Keychain and security context validation, (5) Unified Logs correlation with cryptographic framework usage (CommonCrypto, Security.framework), (6) Application bundle execution following environmental validation
```

### T1480.002 — Execution Guardrails: Mutual Exclusion
`DET0132 / AN0372` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Adversary-created named mutex using system APIs (e.g., CreateMutexW) followed by conditional process termination or alternate code path indicating malware avoiding reinfection.
```

`DET0132 / AN0373` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055); Process Termination (DC0033)

```text
File lock acquired via open() + flock() or lockf() on predictable path (e.g., /tmp/.lock123) followed by conditional early exit or divergent process behavior.
```

`DET0132 / AN0374` · Platforms: Linux, Windows, macOS · Log sources: OS API Execution (DC0021); Process Termination (DC0033)

```text
User-mode application uses flock() or NSDistributedLock to gain exclusive access to a resource file (e.g., /tmp/guard.lock), conditional logic alters execution if already locked.
```

### T1497 — Virtualization/Sandbox Evasion
_Also in: Discovery (TA0007)_

`DET0046 / AN0127` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016)

```text
Execution of discovery commands or API calls for virtualization artifacts (e.g., registry keys, device drivers, services), sleep/skipped execution behavior, or sandbox evasion DLLs before payload deployment.
```

`DET0046 / AN0128` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Execution of commands to enumerate virtualization-related files or processes (e.g., '/sys/class/dmi/id/product_name', dmesg, lscpu, lspci), or querying hypervisor interfaces prior to malware execution.
```

`DET0046 / AN0129` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016)

```text
Execution of scripts or binaries that check for virtualization indicators (e.g., system_profiler, ioreg -l, kextstat), combined with delay functions or anomalous launchd activity.
```

### T1497.001 — Virtualization/Sandbox Evasion: System Checks
_Also in: Discovery (TA0007)_

`DET0168 / AN0478` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016); Process Access (DC0035)

```text
Script or binary performs a rapid sequence of system discovery checks (e.g., CPU count, RAM size, registry keys, running processes) indicative of VM detection
```

`DET0168 / AN0479` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Shell script or binary uses multiple system commands (e.g., dmidecode, lscpu, lspci) in quick succession to detect virtualization environment
```

`DET0168 / AN0480` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Bash, Swift, or Objective-C programs enumerate system profile, I/O registry, or inspect kernel extensions to identify VM artifacts
```

### T1497.002 — Virtualization/Sandbox Evasion: User Activity Based Checks
_Also in: Discovery (TA0007)_

`DET0420 / AN1182` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Process Access (DC0035); Logon Session Metadata (DC0088)

```text
Process execution that probes user activity artifacts (e.g., desktop files, registry history) following recent user login/unlock events.
```

`DET0420 / AN1183` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055); Command Execution (DC0064)

```text
Access to shell history or GUI input state (xdotool, xinput) for presence validation prior to payload execution.
```

`DET0420 / AN1184` · Platforms: Linux, Windows, macOS · Log sources: OS API Execution (DC0021); File Access (DC0055)

```text
API usage or filesystem access revealing user state or browser artifacts (e.g., Safari bookmarks, CGEventState).
```

### T1497.003 — Virtualization/Sandbox Evasion: Time Based Checks
_Also in: Discovery (TA0007)_

`DET0141 / AN0396` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016)

```text
Process creation involving suspicious delays (e.g., Sleep, ping -n loops, WaitForSingleObject), followed by sensitive system access or lateral movement behaviors.
```

`DET0141 / AN0397` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Metadata (DC0059)

```text
Script-based execution of sleep loops or time delay commands (e.g., sleep, ping delay, while-loops) followed by file creation or network connections.
```

`DET0141 / AN0398` · Platforms: Linux, Windows, macOS · Log sources: OS API Execution (DC0021); Process Creation (DC0032)

```text
Use of usleep, nanosleep, or NSTimer calls in executables or binaries with no GUI interaction, especially followed by disk/network activity.
```

### T1535 — Unused/Unsupported Cloud Regions
`DET0247 / AN0690` · Platforms: IaaS · Log sources: Instance Start (DC0080); Cloud Storage Creation (DC0024); User Account Metadata (DC0013); Network Connection Creation (DC0082)

```text
Detects creation of cloud instances, services, or resources in normally unused or unsupported regions, especially following initial account access or credential use from known regions. Correlates resource provisioning across regions with absence of historical usage and alerting from standard logging services (e.g., GuardDuty not enabled in that region).
```

### T1564 — Hide Artifacts
`DET0502 / AN1384` · Platforms: ESXi, Linux, Office Suite, Windows, macOS · Log sources: File Creation (DC0039); Process Creation (DC0032); Windows Registry Key Modification (DC0063)

```text
Abuse of file/registry attributes to hide malicious files, directories, or services. Defender view: detection of attrib.exe setting hidden/system flags, creation of Alternate Data Streams, or registry keys altering file visibility.
```

`DET0502 / AN1385` · Platforms: ESXi, Linux, Office Suite, Windows, macOS · Log sources: Command Execution (DC0064); File Creation (DC0039)

```text
Hidden file creation using leading '.' or file attribute changes with chattr (immutable/hidden flags). Defender view: detect execution of chattr, lsattr anomalies, and unusual hidden files appearing in system directories.
```

`DET0502 / AN1386` · Platforms: ESXi, Linux, Office Suite, Windows, macOS · Log sources: Command Execution (DC0064); File Creation (DC0039)

```text
Hidden files via 'chflags hidden' or Apple-specific attributes, LaunchAgents/LaunchDaemons placed in non-standard hidden directories. Defender view: detect command execution modifying file flags and unusual plist creation in hidden paths.
```

`DET0502 / AN1387` · Platforms: ESXi, Linux, Office Suite, Windows, macOS · Log sources: Command Execution (DC0064); File Metadata (DC0059)

```text
Abuse of VMFS or ESXi shell to hide datastore files, renaming/moving VMDK or VMX files into hidden directories. Defender view: anomalous ESXi shell commands or file operations obscuring VM artifacts.
```

`DET0502 / AN1388` · Platforms: ESXi, Linux, Office Suite, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Malicious macros or embedded objects hidden within Office documents by renaming streams or using hidden OLE objects. Defender view: detection of hidden macro streams or objects in documents correlated with anomalous execution.
```

### T1564.001 — Hide Artifacts: Hidden Files and Directories
`DET0032 / AN0091` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Suspicious use of attrib.exe or PowerShell commands to set hidden attributes on files/directories. Defender view: processes modifying file attributes to 'hidden' or creating files with ADS (alternate data streams).
```

`DET0032 / AN0092` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); Command Execution (DC0064)

```text
Creation of files or directories with a leading '.' in privileged directories (/etc, /var, /usr/bin). Defender view: monitoring auditd logs for file creations where name begins with '.' and correlated with unusual user/process context.
```

`DET0032 / AN0093` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Metadata (DC0059)

```text
Use of chflags hidden or SetFile -a V commands to hide files, or creation of hidden files with leading '.'. Defender view: monitoring process execution and file metadata changes setting UF_HIDDEN attribute.
```

### T1564.002 — Hide Artifacts: Hidden Users
`DET0353 / AN1001` · Platforms: Linux, Windows, macOS · Log sources: User Account Creation (DC0014); Windows Registry Key Modification (DC0063)

```text
Registry modifications to HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\SpecialAccounts\UserList setting user visibility to 0, or creation of user accounts not shown on login screen. Defender view: correlation of account creation with registry edits that mark users hidden.
```

`DET0353 / AN1002` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Modification (DC0061)

```text
Use of gsettings or direct Display Manager modifications to hide users from greeter login screen. Defender view: anomalous command execution modifying org.gnome.login-screen or other greeter configurations.
```

`DET0353 / AN1003` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Modification (DC0061); User Account Metadata (DC0013)

```text
User creation or modification via dscl with IsHidden=1, UID<500, or plist edits to com.apple.loginwindow Hide500Users flag. Defender view: correlation of hidden account attributes with login screen exclusion.
```

### T1564.003 — Hide Artifacts: Hidden Window
`DET0128 / AN0360` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Windows Registry Key Modification (DC0063)

```text
Suspicious use of scripting parameters or registry edits to hide process windows (e.g., powershell.exe -WindowStyle Hidden, or registry modifications pushing window positions off screen). Defender view: correlation of hidden execution with anomalous process lineage or hVNC-like CreateDesktop API calls.
```

`DET0128 / AN0361` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); Process Metadata (DC0034)

```text
Suspicious invocation of GUI utilities or scripts with suppressed or redirected windowing options. Defender view: detection of X11 or Wayland calls to spawn windows that do not appear on active displays, or use of nohup/screen/tmux to mask interactive shells.
```

`DET0128 / AN0362` · Platforms: Linux, Windows, macOS · Log sources: File Modification (DC0061); Process Creation (DC0032)

```text
Modification of plist files to set apple.awt.UIElement or similar flags hiding app icons and windows, and dscl/command-line activity that suppresses visibility. Defender view: correlation of plist modifications with unexpected hidden user applications.
```

### T1564.004 — Hide Artifacts: NTFS File Attributes
`DET0432 / AN1206` · Platforms: Windows · Log sources: File Creation (DC0039); Process Creation (DC0032); File Metadata (DC0059); OS API Execution (DC0021)

```text
Suspicious use of NTFS file attributes such as Alternate Data Streams (ADS) or Extended Attributes (EA) to hide data. Defender perspective: anomalous file creations or modifications containing colon syntax (file.ext:ads), API calls like ZwSetEaFile/ZwQueryEaFile, or PowerShell/Windows utilities interacting with -stream parameters. Correlation across file metadata anomalies, process lineage, and command execution provides context.
```

### T1564.005 — Hide Artifacts: Hidden File System
`DET0461 / AN1271` · Platforms: Linux, Windows, macOS · Log sources: File Modification (DC0061); Windows Registry Key Modification (DC0063); Firmware Modification (DC0004)

```text
Anomalous creation or mounting of hidden partitions or virtual file systems. Defender view: detection of registry modifications linked to non-standard file systems, suspicious disk I/O patterns, or bootkit-like behavior where hidden volumes are accessed outside normal file system APIs.
```

`DET0461 / AN1272` · Platforms: Linux, Windows, macOS · Log sources: File Modification (DC0061); Command Execution (DC0064)

```text
Unusual mounting of loopback or pseudo file systems not aligned with legitimate administrative activity. Defender view: monitoring auditd and syslog for mount commands involving suspicious mount points, reserved blocks, or device mappings indicative of hidden partitions.
```

`DET0461 / AN1273` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Modification (DC0061)

```text
Hidden file system use through APFS containers or custom plist configuration. Defender view: anomalous use of hdiutil or diskutil to attach hidden partitions, modification of plist entries tied to system volumes, or suspicious raw disk access.
```

### T1564.006 — Hide Artifacts: Run Virtual Instance
`DET0321 / AN0909` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Service Creation (DC0060); Windows Registry Key Modification (DC0063)

```text
Unusual execution of virtualization binaries (VBoxManage.exe, vmware-vmx.exe, vmwp.exe) with headless or suppressed notification arguments. Registry and service modifications linked to virtualization installs. Defender view: anomalies in process creation, service metadata, and registry writes tied to enabling hidden VMs.
```

`DET0321 / AN0910` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Execution of QEMU, KVM, or VirtualBox processes with unusual flags (e.g., '-nographic', '-snapshot'). File creation of VM images in atypical directories. Defender view: monitoring audit logs for process executions and file modifications linked to hidden virtualization.
```

`DET0321 / AN0911` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Modification (DC0061)

```text
Execution of virtualization binaries (Parallels, VMware Fusion, VirtualBox) with arguments to hide UI. File monitoring for plist modifications indicating hidden virtualization behavior. Defender perspective: tracking process lineage and file modifications in system configs.
```

`DET0321 / AN0912` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064); Image Metadata (DC0028)

```text
Direct execution of /bin/vmx or presence of rogue .vmx files not registered in vCenter inventory. Defender perspective: anomalous commands in shell history, edits to rc.local.d/local.sh for persistence.
```

### T1564.007 — Hide Artifacts: VBA Stomping
`DET0012 / AN0034` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); Process Creation (DC0032)

```text
Discrepancies between VBA source code and p-code inside Office documents. Defender perspective: anomalies in file metadata streams, execution of Office processes loading macros without source code consistency, and script execution with no corresponding source metadata.
```

`DET0012 / AN0035` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Metadata (DC0059)

```text
Execution of Wine or LibreOffice macros with inconsistent VBA metadata. Defender perspective: file analysis showing p-code embedded without matching source streams.
```

`DET0012 / AN0036` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Metadata (DC0059)

```text
Opening of Office files where VBA source code appears benign or missing, but p-code remains active. Defender perspective: process execution of Office apps with macro execution lacking visible source components.
```

### T1564.008 — Hide Artifacts: Email Hiding Rules
`DET0192 / AN0551` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Command Execution (DC0064); Application Log Content (DC0038)

```text
Suspicious creation or modification of inbox rules through PowerShell (New-InboxRule, Set-InboxRule) to automatically delete, move, or hide emails. Defender perspective: unusual rule activity correlated with mailbox access and filtering patterns.
```

`DET0192 / AN0552` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: File Modification (DC0061); Process Creation (DC0032)

```text
Alterations to plist configuration files (RulesActiveState.plist, SyncedRules.plist, UnsyncedRules.plist, MessageRules.plist) that define email hiding or filtering rules. Defender perspective: unexpected changes in these files associated with Mail.app processes.
```

`DET0192 / AN0553` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Command Execution (DC0064); Application Log Content (DC0038)

```text
Rule manipulation through local email clients (e.g., Evolution, Thunderbird) or server-side filtering scripts (e.g., sieve) creating conditions to move or discard emails with security-related keywords.
```

`DET0192 / AN0554` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Suspicious rule creation within Outlook or Exchange clients, including auto-move or delete conditions tied to incident or security alert keywords. Defender perspective: correlation between missing inbound emails and newly added mailbox rules.
```

### T1564.009 — Hide Artifacts: Resource Forking
`DET0584 / AN1609` · Platforms: macOS · Log sources: File Metadata (DC0059); Command Execution (DC0064); Process Creation (DC0032)

```text
Unexpected creation or modification of files with com.apple.ResourceFork extended attributes containing unusually large or non-standard data. Defender perspective: detection of resource forks in contexts where they are uncommon, especially when paired with process execution or network activity.
```

### T1564.010 — Hide Artifacts: Process Argument Spoofing
`DET0045 / AN0126` · Platforms: Windows · Log sources: Process Creation (DC0032); Process Access (DC0035)

```text
Inconsistencies between process command-line arguments logged at creation time and subsequent process behavior. Defender perspective: monitoring for processes launched in a suspended state, followed by memory modifications (e.g., WriteProcessMemory targeting the PEB) that overwrite arguments before execution resumes. Detection also includes observing anomalous behaviors from processes whose logged arguments do not align with executed activity (e.g., network connections, file writes, or registry modifications).
```

### T1564.011 — Hide Artifacts: Ignore Process Interrupts
`DET0067 / AN0181` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
Execution of processes using nohup or shell redirection to ignore SIGHUP and continue running after session termination. Defender perspective: correlation between commands including nohup, disowned jobs, or & suffix with continued process execution after parent terminal exit.
```

`DET0067 / AN0182` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
PowerShell or script execution with parameters that suppress errors or ignore user interrupts, such as -ErrorAction SilentlyContinue. Defender perspective: detecting discrepancies between suppressed error arguments and continued execution behavior.
```

`DET0067 / AN0183` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
Use of nohup, disown, or AppleScript constructs to suppress process interrupts. Defender perspective: commands containing nohup or hidden background tasks (osascript with persistent execution) correlated with processes surviving user logouts.
```

### T1564.012 — Hide Artifacts: File/Path Exclusions
`DET0051 / AN0139` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); File Access (DC0055)

```text
Creation or modification of files in directories known to be excluded from AV scanning (e.g., C:\Windows\Temp, Exchange server directories, or default AV exclusions). Defender perspective: correlate file creation with execution behavior or anomalous parent processes writing to excluded paths.
```

`DET0051 / AN0140` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); File Metadata (DC0059)

```text
Adversaries writing or moving payloads into directories configured as AV/EDR exclusion paths (e.g., /tmp, /var/lib, or custom directories from auditd exclusion rules). Defender perspective: detect file creation in paths matching known exclusions correlated with unusual parent processes.
```

`DET0051 / AN0141` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); Process Creation (DC0032)

```text
Suspicious file creation or modification in directories ignored by XProtect or AV exclusions (e.g., ~/Library, temporary cache directories). Defender perspective: monitor file events in ignored paths with correlation to execution or persistence activity.
```

### T1564.013 — Hide Artifacts: Bind Mounts
`DET0428 / AN1196` · Platforms: Linux · Log sources: OS API Execution (DC0021); File Creation (DC0039); Process Metadata (DC0034)

```text
Abuse of bind mounts to obscure process directories. Defender perspective: detecting anomalous mount operations where a process’s /proc entry is remapped to another directory, often hiding malicious activity from native utilities (ps, top). Behavior chain includes: (1) execution of mount with -o bind or -B flags, (2) modification of /proc entries inconsistent with expected process lineage, and (3) subsequent anomalous activity from processes whose metadata no longer matches execution context.
```

### T1564.014 — Hide Artifacts: Extended Attributes
`DET0406 / AN1135` · Platforms: Linux, macOS · Log sources: File Metadata (DC0059); Command Execution (DC0064)

```text
Abuse of extended attributes (xattrs) to embed hidden payloads into legitimate files. Defender perspective: detect anomalous use of setfattr or getfattr commands, or direct syscalls (setxattr, getxattr) where attributes are unusually large or contain encoded data. Behavior chain includes: (1) execution of setfattr with suspicious namespaces (user., trusted.), (2) file metadata modification inconsistent with file size/hash, and (3) subsequent process execution reading attributes followed by decoding activity.
```

`DET0406 / AN1136` · Platforms: Linux, macOS · Log sources: Command Execution (DC0064); File Metadata (DC0059)

```text
Abuse of extended attributes (xattrs) to hide payloads in com.apple. or custom keys. Defender perspective: monitor suspicious use of xattr command with -w (write) and -p (print) flags, especially when followed by execution of interpreters like bash, Python, or osascript. Behavior chain includes: (1) suspicious file modification with new com.apple. attributes, (2) attribute content inconsistent with expected metadata tags (e.g., high entropy), (3) subsequent process execution correlated with extraction of the attribute.
```

### T1612 — Build Image on Host
`DET0459 / AN1261` · Platforms: Containers · Log sources: Image Creation (DC0015); Network Connection Creation (DC0082)

```text
Detection of container image build activity directly on the host using Docker or Kubernetes APIs. Defenders may observe Docker build requests, anomalous Dockerfile instructions (such as downloading code from unknown IPs), or creation of new images followed by immediate deployment. This behavior chain typically consists of an unexpected image creation event correlated with outbound network communication to non-standard or untrusted destinations.
```

### T1620 — Reflective Code Loading
`DET0300 / AN0838` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016); OS API Execution (DC0021); Script Execution (DC0029); Process Access (DC0035)

```text
Detect anomalous chains of memory allocation and execution inside the same process (e.g., VirtualAlloc → memcpy → VirtualProtect → CreateThread). Unlike process injection, reflective code loading does not perform cross-process memory writes — the suspicious activity occurs entirely within the process’s own PID context.
```

`DET0300 / AN0839` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); OS API Execution (DC0021)

```text
Monitor for in-process mmap + mprotect + execve/execveat activity where memory permissions are changed from writable to executable inside the same process without a corresponding ELF on disk.
```

`DET0300 / AN0840` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016)

```text
Suspicious calls to dlopen(), dlsym(), or mmap with RWX flags in processes that do not typically perform dynamic module loading. Monitor anonymous memory regions executed by user processes.
```

### T1622 — Debugger Evasion
_Also in: Discovery (TA0007)_

`DET0371 / AN1045` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); OS API Execution (DC0021)

```text
Monitor for suspicious use of Windows API calls such as IsDebuggerPresent() and NtQueryInformationProcess(), or processes manually checking the BeingDebugged flag in the Process Environment Block (PEB). Detect sequences of OutputDebugStringW() calls in short intervals that may indicate debugger flooding attempts.
```

`DET0371 / AN1046` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055)

```text
Monitor access to /proc/self/status where TracerPID field is queried, as this is a common technique for debugger detection. Detect processes that attempt to trigger exceptions intentionally and monitor whether exception handling indicates presence of a debugger.
```

`DET0371 / AN1047` · Platforms: Linux, Windows, macOS · Log sources: OS API Execution (DC0021)

```text
Detect suspicious calls to sysctl or ptrace API used to determine if a process is being debugged. Monitor for processes that flood OutputDebugString equivalents or generate abnormal exceptions to evade analysis.
```

### T1678 — Delay Execution
`DET0372 / AN1048` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016)

```text
Correlated use of sleep/delay mechanisms (e.g., kernel32!Sleep, NTDLL APIs) in short-lived processes, combined with parent processes invoking suspicious scripts (e.g., wscript, powershell) with minimal user interaction.
```

`DET0372 / AN1049` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Script Execution (DC0029)

```text
Shell scripts or binaries invoking repeated 'sleep', 'ping', or low-level syscalls (e.g., nanosleep) in short-lived execution chains with no user or system interaction. Frequently seen in malicious cron jobs or payload stagers.
```

`DET0372 / AN1050` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016)

```text
Execution of AppleScript, bash, or launchd jobs that invoke delay functions (e.g., sleep, delay in AppleScript) with limited parent interaction and staged follow-on commands.
```

### T1679 — Selective Exclusion
`DET0897 / AN2030` · Platforms: Windows · Log sources: Command Execution (DC0064); Process Creation (DC0032); File Modification (DC0061)

```text
A process with no prior history or outside of known whitelisted tools initiates file or registry modifications to configure exclusion rules for antivirus, backup, or file-handling systems. Or a file system enumeration for specific file names andcritical extensions like .dll, .exe, .sys, or specific directories such as 'Program Files' or security tool paths or system component discovery for the exclusion of the files or components.
```

### T1684 — Social Engineering
`DET0899 / AN2037` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Network Connection Creation (DC0082); Command Execution (DC0064); File Modification (DC0061)

```text
Detects users executing commands copied from chats, tickets, or emails, including curl|bash patterns, shell script launches from temp directories, credential changes, or SSH key additions shortly after communication events.
```

`DET0899 / AN2035` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); Logon Session Creation (DC0067); File Creation (DC0039)

```text
Detects user execution of newly received content or instructions shortly after external communication, including script launches, Office child process spawning, browser-to-script execution chains, or credential prompts followed by new logon sessions.
```

`DET0899 / AN2034` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002); Application Log Content (DC0038); saas:zoom

```text
Detects consent grants, password resets, role changes, external sharing, or token creation shortly after user interaction with messages, invites, or help desk workflows. Emphasis is placed on unusual requester relationships, new device context, or off-hours approvals.
```

`DET0899 / AN2033` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038); m365:exchange; m365:teams

```text
Detects suspicious inbound communications or collaboration requests followed by rapid sensitive user actions such as file sharing changes, macro enablement, OAuth consent, credential submission, or financial workflow approvals that deviate from historical relationships or normal approval patterns.
```

`DET0899 / AN2036` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Command Execution (DC0064); Network Connection Creation (DC0082); File Access (DC0055)

```text
Detects user-authorized execution of downloaded content or scripts after communication prompts, including browser downloads followed by osascript, shell, or installer execution and subsequent network activity.
```

### T1684.001 — Social Engineering: Impersonation
`DET0286 / AN0792` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Logon Session Creation (DC0067); Application Log Content (DC0038)

```text
Monitor for anomalous email activity originating from Windows-hosted applications (e.g., Outlook) where the sending account name or display name does not match the underlying SMTP address. Detect abnormal volume of outbound messages containing sensitive keywords (e.g., 'payment', 'wire transfer') or anomalous login locations for accounts associated with email sending activity.
```

`DET0286 / AN0793` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Command Execution (DC0064); Application Log Content (DC0038)

```text
Monitor mail server logs (Postfix, Sendmail, Exim) for anomalous From headers mismatching authenticated SMTP identities. Detect abnormal relay attempts, spoofed envelope-from values, or large-scale outbound campaigns targeting internal users.
```

`DET0286 / AN0794` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Monitor Mail.app activity or unified logs for anomalous SMTP usage, including mismatches between display name and authenticated AppleID or Exchange credentials. Detect use of third-party mail utilities that attempt to send on behalf of corporate identities.
```

`DET0286 / AN0795` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Monitor SaaS mail platforms (Google Workspace, M365, Okta-integrated apps) for SendAs/SendOnBehalfOf operations where the delegated permissions are unusual or newly granted. Detect impersonation attempts where adversaries configure rules to auto-forward or auto-reply with impersonated content.
```

`DET0286 / AN0796` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Monitor Office Suite applications (Outlook, Word mail merge, Excel macros) for abnormal automated message sending, especially when macros or scripts trigger email delivery. Detect patterns of impersonation language (urgent, payment, executive request) combined with anomalous execution of Office macros.
```

### T1684.002 — Social Engineering: Email Spoofing
`DET0431 / AN1202` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Monitor email message traces and headers for failed SPF, DKIM, or DMARC checks indicating spoofed sender identities. Correlate abnormal sender domains or mismatched return-paths with elevated spoofing likelihood.
```

`DET0431 / AN1203` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Detects spoofed emails by analyzing mail server logs (e.g., Postfix, Sendmail) for mismatched header fields, failed SPF/DKIM checks, and anomalies in SMTP proxy logs. Defender observes discrepancies between sending domain, return-path domain, and message metadata.
```

`DET0431 / AN1204` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Detects suspicious inbound mail traffic where SPF/DKIM/DMARC authentication fails or where sender and return-path domains mismatch, observable in Apple Mail unified logs or MDM-controlled logging pipelines.
```

`DET0431 / AN1205` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Correlates Office 365 or Google Workspace audit logs for spoofed sender addresses, failed email authentication, and anomalies in message delivery metadata. Defender observes failed SPF/DKIM checks and domain mismatches tied to suspicious campaigns.
```


# Defense Impairment (TA0112)

### T1553 — Subvert Trust Controls
`DET0452 / AN1246` · Platforms: Linux, Windows, macOS · Log sources: Windows Registry Key Modification (DC0063); File Creation (DC0039); Process Creation (DC0032)

```text
Detection correlates abnormal installation or modification of root or code-signing certificates, creation/modification of suspicious registry keys for trust providers, and unusual module loads from non-standard locations. Identifies unsigned or improperly signed executables bypassing trust prompts, combined with persistence artifacts.
```

`DET0452 / AN1247` · Platforms: Linux, Windows, macOS · Log sources: File Metadata (DC0059); Command Execution (DC0064)

```text
Detection monitors extended attribute manipulation (xattr) to strip quarantine or trust metadata, anomalous installation of root certificates in /etc/ssl or /usr/local/share/ca-certificates, and unauthorized modification of system trust stores. Correlates with unexpected process execution involving package managers or custom certificate utilities.
```

`DET0452 / AN1248` · Platforms: Linux, Windows, macOS · Log sources: File Metadata (DC0059); Command Execution (DC0064); Process Creation (DC0032)

```text
Detection monitors modification of code signing attributes, Gatekeeper/quarantine flags, and insertion of new trust certificates via security add-trusted-cert. Identifies adversary use of xattr to strip quarantine flags from downloaded binaries. Correlates with abnormal module loads bypassing SIP protections.
```

### T1553.001 — Subvert Trust Controls: Gatekeeper Bypass
`DET0288 / AN0800` · Platforms: macOS · Log sources: File Metadata (DC0059); Process Creation (DC0032); File Modification (DC0061)

```text
Correlates suspicious removal or modification of the com.apple.quarantine extended attribute, manipulation of LSFileQuarantineEnabled values in Info.plist, and unexpected process execution of unsigned or non-notarized binaries. Also monitors abnormal trust validation failures in unified logs and unusual activity in QuarantineEvents database entries.
```

### T1553.002 — Subvert Trust Controls: Code Signing
`DET0230 / AN0643` · Platforms: Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016)

```text
Detects execution of binaries signed with unusual or recently issued certificates, correlation of process execution with abnormal publisher metadata, and mismatched certificate chains. Monitors for revoked or unknown code signing certificates used in high-privilege contexts.
```

`DET0230 / AN0644` · Platforms: Windows, macOS · Log sources: File Metadata (DC0059); Process Creation (DC0032)

```text
Monitors Gatekeeper, spctl, and unified log entries for binaries executed with unexpected or untrusted signatures. Correlates file metadata changes with process launches where signature validation is skipped, altered, or fails but the process still executes.
```

### T1553.003 — Subvert Trust Controls: SIP and Trust Provider Hijacking
`DET0442 / AN1222` · Platforms: Windows · Log sources: Windows Registry Key Modification (DC0063); Module Load (DC0016); File Modification (DC0061)

```text
Detection of anomalous registry modifications to Subject Interface Packages (SIPs) or trust provider DLL mappings, unexpected loading of non-Microsoft cryptographic modules, or attempts to redirect WinVerifyTrust validation logic. Defender view focuses on registry tampering, suspicious DLL loads into trusted processes, and abnormal trust validation failures correlated across event streams.
```

### T1553.004 — Subvert Trust Controls: Install Root Certificate
`DET0056 / AN0153` · Platforms: Linux, Windows, macOS · Log sources: Windows Registry Key Modification (DC0063); Windows Registry Key Creation (DC0056); Process Creation (DC0032)

```text
Detection of unauthorized modifications to Windows root certificate stores by monitoring registry keys, certificate installation processes, and creation of new certificate entries not in baseline trusted lists.
```

`DET0056 / AN0154` · Platforms: Linux, Windows, macOS · Log sources: File Modification (DC0061); Command Execution (DC0064)

```text
Detection of unexpected additions or modifications to system-wide certificate stores or execution of commands adding certificates to trusted stores.
```

`DET0056 / AN0155` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Modification (DC0061)

```text
Detection of malicious certificate installation via monitoring execution of the security add-trusted-cert command and modifications to system keychains.
```

### T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass
`DET0257 / AN0712` · Platforms: Windows · Log sources: File Access (DC0055); File Creation (DC0039); File Metadata (DC0059)

```text
Detects extraction or mounting of container/archive files (e.g., .iso, .vhd, .zip) that originated from the Internet but whose contained files lack Zone.Identifier MOTW tagging. Correlates file creation metadata with subsequent execution of unsigned or untrusted binaries launched outside SmartScreen or Protected View.
```

### T1553.006 — Subvert Trust Controls: Code Signing Policy Modification
`DET0523 / AN1446` · Platforms: Windows, macOS · Log sources: Process Creation (DC0032); Windows Registry Key Modification (DC0063)

```text
Monitors execution of administrative utilities (e.g., bcdedit.exe) or registry modifications that disable Driver Signature Enforcement (DSE) or enable Test Signing. Correlates command-line activity, registry changes, and subsequent process executions that bypass signing enforcement.
```

`DET0523 / AN1447` · Platforms: Windows, macOS · Log sources: Command Execution (DC0064); Windows Registry Key Modification (DC0063); Process Creation (DC0032)

```text
Detects modification of System Integrity Protection (SIP) or code signing enforcement policies through csrutil or kernel variable tampering. Correlates execution of csrutil disable commands with subsequent policy state changes and anomalous unsigned process executions.
```

### T1578 — Modify Cloud Compute Infrastructure
`DET0308 / AN0861` · Platforms: IaaS · Log sources: Instance Start (DC0080); Instance Stop (DC0089); Volume Modification (DC0092); Volume Deletion (DC0098); Volume Creation (DC0097); Snapshot Creation (DC0057); Snapshot Deletion (DC0049); Snapshot Modification (DC0058); Cloud Service Metadata (DC0070)

```text
Detection focuses on identifying unauthorized or anomalous changes to compute infrastructure components. Defender perspective: monitor for creation, deletion, or modification of instances, volumes, and snapshots outside of approved change management windows; correlate abnormal activity such as rapid snapshot creation followed by new instance mounts, or repeated infrastructure changes by rarely used accounts. Flagging activity linked to unusual geolocation, API client, or automation script is suspicious.
```

### T1578.001 — Modify Cloud Compute Infrastructure: Create Snapshot
`DET0423 / AN1187` · Platforms: IaaS · Log sources: Snapshot Creation (DC0057); Snapshot Metadata (DC0062)

```text
Detection focuses on correlating snapshot creation events with subsequent instance creation and mounting activities. From a defender perspective, suspicious sequences include snapshot creation by unexpected or newly created IAM users, snapshots created from sensitive volumes without preceding change-control activity, or snapshots immediately followed by mounting to unauthorized instances. Cross-referencing with user behavior, IP geolocation, and automation context helps distinguish benign backup operations from adversary-driven snapshot exploitation.
```

### T1578.002 — Modify Cloud Compute Infrastructure: Create Cloud Instance
`DET0449 / AN1242` · Platforms: IaaS · Log sources: Instance Start (DC0080); Instance Metadata (DC0086); Instance Creation (DC0076)

```text
Detection focuses on abnormal or unauthorized cloud instance creation events. From a defender’s perspective, suspicious behavior includes VM/instance creation by rarely used or newly created accounts, creation events from unusual geolocations, or rapid sequences of snapshot creation followed by instance creation and mounting. Unexpected network or IAM policy changes applied to new instances can indicate adversarial use rather than legitimate provisioning.
```

### T1578.003 — Modify Cloud Compute Infrastructure: Delete Cloud Instance
`DET0084 / AN0234` · Platforms: IaaS · Log sources: Instance Stop (DC0089); Instance Metadata (DC0086); Instance Deletion (DC0081)

```text
Defenders can detect suspicious cloud instance deletions by correlating events across authentication, instance lifecycle, and account activity. From a defender’s perspective, behaviors of interest include instances deleted shortly after creation, deletions initiated by new or rarely used accounts, deletions following snapshot creation, and deletions originating from anomalous geolocations or access keys. These may indicate adversarial attempts to destroy forensic evidence or evade detection.
```

### T1578.004 — Modify Cloud Compute Infrastructure: Revert Cloud Instance
`DET0337 / AN0953` · Platforms: IaaS · Log sources: Instance Modification (DC0073); Instance Start (DC0080); Instance Stop (DC0089)

```text
Defenders can detect suspicious reversion of cloud compute instances by monitoring for unusual snapshot restores, rollback actions, or ephemeral storage resets that occur outside expected administrative workflows. From a defender’s perspective, relevant detection chains include: a snapshot restore triggered by a new or rarely used account, a sequence of snapshot creation immediately followed by a restore and instance start, or rollbacks performed from anomalous geographic or network locations. These patterns may indicate attempts to remove forensic evidence or re-establish a clean execution state for persistence.
```

### T1578.005 — Modify Cloud Compute Infrastructure: Modify Cloud Compute Configurations
`DET0492 / AN1356` · Platforms: IaaS · Log sources: Cloud Service Modification (DC0069)

```text
Defenders should monitor for anomalous or unauthorized changes to cloud compute configurations that alter quotas, tenant-wide policies, subscription associations, or allowed deployment regions. From a defender’s perspective, suspicious behavior chains include a sudden increase in compute quota requests followed by new instance or resource creation, policy modifications that weaken security restrictions, or enabling previously unused/unsupported cloud regions. Correlation across identity, configuration, and subsequent provisioning logs is critical to distinguish legitimate administrative activity from adversarial abuse.
```

### T1599 — Network Boundary Bridging
`DET0006 / AN0015` · Platforms: Network Devices · Log sources: Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
From a defender’s perspective, suspicious bridging is observed when network devices begin allowing traffic that contradicts existing segmentation or access policies. Observable behaviors include sudden modifications to ACLs or firewall rules, unusual cross-boundary traffic flows (e.g., east-west communications across separated VLANs), or simultaneous ingress/egress anomalies. Multi-event correlation is key: configuration changes on a router/firewall followed by unexpected traffic patterns, especially from unusual sources, is a strong indicator of compromise.
```

### T1599.001 — Network Boundary Bridging: Network Address Translation Traversal
`DET0163 / AN0465` · Platforms: Network Devices · Log sources: Network Traffic Content (DC0085); Network Traffic Flow (DC0078)

```text
Defenders may observe unauthorized or anomalous changes to NAT configurations, including the addition of new translation rules or modifications to existing ones. Suspicious behaviors include sudden introduction of NAT mappings bridging segmented networks, new port address translation rules that obscure true source IPs, or traffic flows inconsistent with expected network design. Multi-event correlation includes detecting configuration changes on routers/firewalls, followed by traffic traversing unexpected internal/external address pairs.
```

### T1600 — Weaken Encryption
`DET0339 / AN0961` · Platforms: Network Devices · Log sources: File Modification (DC0061); Network Traffic Content (DC0085); Module Load (DC0016)

```text
Defenders may observe unauthorized modifications to encryption-related configuration files, firmware, or crypto modules on network devices. Suspicious patterns include changes to cipher suite configurations, unexpected firmware updates affecting crypto libraries, disabling of hardware cryptographic accelerators, or reductions in key length policies. Correlating configuration changes with anomalies in encrypted traffic characteristics (e.g., weaker ciphers or sudden plaintext transmission) strengthens detection.
```

### T1600.001 — Weaken Encryption: Reduce Key Space
`DET0243 / AN0681` · Platforms: Network Devices · Log sources: File Modification (DC0061); Command Execution (DC0064); Network Traffic Content (DC0085)

```text
Defenders may observe attempts to alter cryptographic settings on network devices that reduce key strength or allowable cipher suites. Suspicious indicators include configuration changes that downgrade encryption algorithms, key length parameters, or the disabling of strong encryption in favor of legacy ciphers. These activities often appear as CLI commands modifying crypto policies, firmware changes affecting crypto libraries, or unexpected updates to key management files. Correlation across device config logs and traffic analysis showing weaker ciphers provides higher confidence of malicious key space reduction.
```

### T1600.002 — Weaken Encryption: Disable Crypto Hardware
`DET0494 / AN1360` · Platforms: Network Devices · Log sources: Command Execution (DC0064); File Modification (DC0061); Network Traffic Content (DC0085)

```text
Defenders may observe attempts to disable dedicated crypto hardware on network devices, often visible through anomalous CLI commands, unexpected firmware or configuration updates, and degraded encryption performance. Suspicious indicators include commands that alter hardware acceleration settings (e.g., disabling AES-NI or crypto engines), modification of system image files, or logs showing fallback from hardware to software encryption. Network traffic analysis may also reveal a sudden downgrade in throughput or cipher negotiation behavior consistent with the absence of hardware acceleration.
```

### T1601 — Modify System Image
`DET0170 / AN0482` · Platforms: Network Devices · Log sources: Command Execution (DC0064); File Modification (DC0061)

```text
Defenders may observe adversary attempts to alter or replace a network device’s operating system image through anomalous CLI commands, unexpected firmware updates, integrity check failures, or mismatches in version and checksum validation. Suspicious behavior includes modification of image files on storage, OS version output inconsistent with baselines, unexpected reloads or reboots after image replacement, and changes to boot configuration that load non-standard system images.
```

### T1601.001 — Modify System Image: Patch System Image
`DET0469 / AN1293` · Platforms: Network Devices · Log sources: Command Execution (DC0064); File Modification (DC0061); Firmware Modification (DC0004)

```text
Defenders may observe adversary attempts to patch system images by monitoring for anomalous file transfers (TFTP, SCP, FTP) of image files, unauthorized CLI commands altering boot system variables, integrity check mismatches between running and baseline OS images, and runtime memory manipulation attempts. Suspicious sequences include uploading a new image, modifying boot parameters, and subsequent reload/reboot of the device. In-memory patching attempts may manifest as debug commands or boot loader manipulation inconsistent with normal administrative activity.
```

### T1601.002 — Modify System Image: Downgrade System Image
`DET0569 / AN1570` · Platforms: Network Devices · Log sources: Command Execution (DC0064); File Modification (DC0061); File Metadata (DC0059)

```text
Defenders may observe adversary attempts to downgrade system images by monitoring for anomalous file transfers of OS image files (via TFTP, FTP, SCP), configuration changes pointing boot system variables to older image files, unexpected OS version strings after reboot, and checksum mismatches against approved baseline images. Suspicious chains include transfer of an older image, alteration of boot configuration, and reboot/reload of the device. Adversaries may also tamper with CLI output to disguise downgrade attempts, requiring independent validation of OS version and integrity.
```

### T1647 — Plist File Modification
`DET0109 / AN0306` · Platforms: macOS · Log sources: File Modification (DC0061); Process Creation (DC0032); Command Execution (DC0064)

```text
Monitor for unexpected modifications of plist files in persistence or configuration directories (e.g., ~/Library/LaunchAgents, ~/Library/Preferences, /Library/LaunchDaemons). Detect when modifications are followed by execution of new or unexpected binaries. Track use of utilities such as defaults, plutil, or text editors making changes to Info.plist files. Correlate file modifications with subsequent process launches or service starts that reference the altered plist.
```

### T1666 — Modify Cloud Resource Hierarchy
`DET0155 / AN0442` · Platforms: IaaS · Log sources: Cloud Service Modification (DC0069)

```text
Monitor for unauthorized or unusual modifications to cloud resource hierarchies such as AWS Organizations or Azure Management Groups. Defenders may observe anomalous calls to APIs like LeaveOrganization, CreateAccount, MoveAccount, or Azure subscription transfers. Correlate account activity with administrative role assignments, tenant transfers, or new subscription creation that deviates from organizational baselines. Multi-event correlation should track role elevation followed by hierarchy modifications within a short time window.
```

### T1685 — Disable or Modify Tools
`DET0497 / AN1369` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Service Creation (DC0060); Process Termination (DC0033); Windows Registry Key Modification (DC0063)

```text
Detection of adversary behavior that disables or modifies security tools, including killing AV/EDR processes, stopping services, altering Sysmon registry keys, or tampering with exclusion lists. Defenders observe process/service termination, registry modification, and abnormal absence of expected telemetry.
```

`DET0497 / AN1370` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Service Metadata (DC0041)

```text
Detects kill/systemctl/service commands against EDR, auditd, falco, osquery, rsyslog, journald, or agent processes; configuration edits disabling startup; module unload attempts; abrupt cessation of logs after privileged shell execution.
```

`DET0497 / AN1371` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Service Metadata (DC0041)

```text
Detection of adversary disabling endpoint security tools by unloading launch agents/daemons, modifying configuration profiles, or disabling Gatekeeper/XProtect/logging settings, or removing endpoint agents followed by telemetry loss.
```

`DET0497 / AN1372` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Cloud Service Modification (DC0069)

```text
Correlates control-plane API actions disabling cloud-native monitoring or sensor agents (CloudTrail, GuardDuty, Security Hub, Defender, monitoring agents), role abuse preceding disablement, or instance agent uninstall events
```

`DET0497 / AN1373` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Service Metadata (DC0041)

```text
Detects disabling container runtime security controls, removing sidecar sensors, modifying seccomp/AppArmor profiles, mounting host proc/sys paths to interfere with host logging, or killing in-container monitoring agents.
```

`DET0497 / AN1374` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Service Metadata (DC0041); Host Status (DC0018)

```text
Detects disabling AAA, syslog, SNMP traps, ACL logging, or security features on routers/switches/firewalls; correlates privileged login followed by configuration commit reducing visibility.
```

`DET0497 / AN2044` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Service Modification (DC0065)

```text
Detects esxcli commands disabling syslog, firewall, lockdown mode, or stopping hostd/vpxa; correlates command execution with reduced forwarding activity.
```

### T1685.001 — Disable or Modify Tools: Disable or Modify Windows Event Log
`DET0187 / AN0535` · Platforms: Windows · Log sources: Service Metadata (DC0041); Application Log Content (DC0038); Windows Registry Key Modification (DC0063); Process Creation (DC0032)

```text
Detection of attempts to disable or tamper with Windows Event Logging. This includes stopping or disabling the EventLog service, modifying registry keys related to EventLog and Autologger, using auditpol or wevtutil to disable categories or clear audit policies, and detecting suspicious gaps or resets in event logs. Defenders observe registry changes, service state changes, process execution of disabling commands, and anomalies in event record sequences.
```

### T1685.002 — Disable or Modify Tools: Disable or Modify Cloud Log
`DET0289 / AN0801` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Cloud Service Disable (DC0090); Cloud Service Modification (DC0069)

```text
Cloud API events where logging services are stopped, deleted, or modified in a way that disables audit visibility. Defender view: unauthorized StopLogging, DeleteTrail, or UpdateSink operations correlated with privileged user activity.
```

`DET0289 / AN0802` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Cloud Service Modification (DC0069)

```text
Disabling or modifying sign-in or audit log collection for user activities. Defender view: policy or configuration updates removing logging coverage for critical accounts.
```

`DET0289 / AN0803` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: User Account Modification (DC0010)

```text
Disabling mailbox or tenant-level audit logging, often using Set-MailboxAuditBypassAssociation or downgrading license tiers. Defender view: sudden absence of mailbox activity logging for monitored users.
```

`DET0289 / AN0804` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Cloud Service Disable (DC0090)

```text
Disabling or altering security and audit logs in SaaS admin panels (e.g., Slack, Zoom, Salesforce). Defender view: API calls or admin console changes that stop event exports or logging integrations.
```

### T1685.003 — Disable or Modify Tools: Modify or Spoof Tool UI
`DET0311 / AN0868` · Platforms: Linux, Windows, macOS · Log sources: Service Creation (DC0060); Process Creation (DC0032)

```text
Detection of inconsistencies between reported sensor health and actual process/service state. For example, Windows Defender tray icon/UI showing healthy status while corresponding Defender services (WinDefend, MsMpEng) are stopped or disabled. Correlates process creation events with missing or terminated security processes and spoofed health events.
```

`DET0311 / AN0869` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Host Status (DC0018)

```text
Monitoring for discrepancies between system daemon/service state and reported health messages (e.g., syslog shows AV/IDS daemon stopped, but spoofed messages claim it is still running). Detects userland processes impersonating AV/IDS command-line outputs or modifying log forwarding configurations.
```

`DET0311 / AN0870` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Host Status (DC0018)

```text
Detection of fake or spoofed macOS Security & Privacy GUIs showing healthy status after XProtect, Gatekeeper, or AV processes are disabled. Correlates user-space UI process creation with terminated or missing security daemons.
```

### T1685.004 — Disable or Modify Tools: Disable or Modify Linux Audit System Log
`DET0062 / AN0171` · Platforms: Linux · Log sources: Command Execution (DC0064); Process Modification (DC0020); File Modification (DC0061); Service Metadata (DC0041)

```text
Disabling or modifying the Linux Audit system through process termination (auditd killed), service management (systemctl stop auditd), or tampering with rule/configuration files (/etc/audit/audit.rules, audit.conf). Defender view: suspicious execution of auditctl/systemctl commands, file modifications to audit rules, or sudden absence of audit logs correlated with privileged execution.
```

### T1685.005 — Disable or Modify Tools: Clear Windows Event Logs
`DET0532 / AN1472` · Platforms: Windows · Log sources: Application Log Content (DC0038); Process Creation (DC0032); File Deletion (DC0040)

```text
Detects behavioral sequence where an adversary gains elevated privileges and clears event logs using native binaries (e.g., wevtutil), PowerShell, or direct file deletion of .evtx files.
```

### T1685.006 — Disable or Modify Tools: Clear Linux or Mac System Logs
`DET0520 / AN1438` · Platforms: Linux, macOS · Log sources: Process Creation (DC0032); File Deletion (DC0040)

```text
Detects log-clearing behavior by correlating suspicious command execution targeting log files under /var/log/, anomalous deletions or truncations of system logs, and unusual child processes (e.g., shell pipelines or redirections).
```

`DET0520 / AN1439` · Platforms: Linux, macOS · Log sources: Process Creation (DC0032); File Modification (DC0061)

```text
Detects adversary clearing log files on macOS by correlating calls to shell utilities (e.g., echo >, rm, truncate) targeting files in /var/log/ with unusual context (non-administrative users or abnormal process lineage).
```

### T1686 — Disable or Modify System Firewall
`DET0145 / AN0406` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Windows Registry Key Modification (DC0063)

```text
Detection of firewall tampering by monitoring processes executing netsh, PowerShell Set-NetFirewallProfile, or sc stop mpssvc. Registry modifications under HKLM\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters\FirewallPolicy also indicate adversarial actions.
```

`DET0145 / AN0407` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
Detection of iptables, nftables, or firewalld rule modifications. Correlation of sudden drops in active firewall rules with suspicious processes suggests adversarial evasion.
```

`DET0145 / AN0408` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Detection of PF firewall rule modifications via pfctl, socketfilterfw, or defaults write to com.apple.alf. Adversaries often disable firewall profiles entirely or whitelist malicious processes.
```

`DET0145 / AN0409` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Firewall Rule Modification (DC0051)

```text
Detection of firewall changes using esxcli network firewall set or vSphere API modifications. Sudden disabling of firewall rules across management interfaces is a strong adversarial signal.
```

`DET0145 / AN0410` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Firewall Rule Modification (DC0051)

```text
Detection of firewall ACL or rule base changes through CLI (e.g., no access-list, permit any any). Monitor configuration commits from unusual users or sessions.
```

### T1686.001 — Disable or Modify System Firewall: Cloud Firewall
`DET0424 / AN1188` · Platforms: IaaS · Log sources: Firewall Rule Modification (DC0051); Firewall Disable (DC0043)

```text
Creation, deletion, or modification of security groups and firewall rules in cloud control plane logs that expand access to cloud resources beyond expected baselines. Defender view: unexpected ingress/egress rules permitting 0.0.0.0/0 or opening atypical ports, often correlated with privileged role or API key activity.
```

### T1686.002 — Disable or Modify System Firewall: Network Device Firewall
`DET0306 / AN0855` · Platforms: Network Devices · Log sources: Firewall Rule Modification (DC0051); Logon Session Creation (DC0067); Command Execution (DC0064); Network Connection Creation (DC0082)

```text
Defender observes configuration changes on firewall/network appliance involving rule creation, modification, or deletion from abnormal management IPs or non-console channels (e.g., remote CLI, API). These are often correlated with a spike in previously blocked outbound traffic, unexpected allow-all rules, or bulk rule deletions. Behavior often follows unauthorized login, privilege escalation, or API abuse.
```

### T1686.003 — Disable or Modify System Firewall: Windows Host Firewall
`DET0901 / AN2043` · Platforms: Windows · Log sources: Process Creation (DC0032); Windows Registry Key Modification (DC0063); Windows Registry Key Creation (DC0056); Service Creation (DC0060); Network Connection Creation (DC0082)

```text
Detects processes or users modifying Windows Defender Firewall profiles, policies, or rules followed by measurable network exposure changes. Correlates firewall management execution, registry/policy mutation, service state changes, and subsequent inbound or outbound connectivity inconsistent with baseline administration.
```

### T1687 — Exploitation for Defense Impairment
`DET0900 / AN2038` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Service Metadata (DC0041); Process Creation (DC0032); Driver Load (DC0079)

```text
Detects suspicious interactions with security products followed by service crashes, unexpected restarts, driver unloads, telemetry gaps, or tamper-state changes. Correlates exploit precursor behavior with immediate degradation of defensive services and follow-on process execution.
```

`DET0900 / AN2039` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Command Execution (DC0064); Service Metadata (DC0041)

```text
Detects exploitation attempts against security daemons or kernel security modules followed by daemon termination, disabled logging, module unload, audit stoppage, or reduced endpoint telemetry. Correlates local execution or network input with control degradation.
```

`DET0900 / AN2042` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Detects exploitation or abuse of SaaS security workflows resulting in disabled alerts, reduced retention, bypassed enforcement, role escalation, or tokenized persistence that weakens monitoring. Correlates unusual admin/API activity with visibility reduction.
```

`DET0900 / AN2040` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Process Metadata (DC0034); Driver Metadata (DC0074); Network Traffic Content (DC0085)

```text
Detects crafted activity resulting in crashes or impairment of endpoint security extensions, network filters, launch daemons, or telemetry agents. Correlates process activity, system extension state changes, and telemetry interruption.
```

`DET0900 / AN2041` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Cloud Service Disable (DC0090); Instance Modification (DC0073); Firewall Rule Modification (DC0051)

```text
Detects exploitation of cloud-native security boundaries or management components followed by disabled logging, detached agents, changed security groups, policy bypass, or telemetry suppression. Correlates suspicious API activity with reduced control coverage.
```

### T1688 — Safe Mode Boot
`DET0116 / AN0323` · Platforms: Windows · Log sources: Process Creation (DC0032); Windows Registry Key Modification (DC0063); Windows Registry Key Creation (DC0056)

```text
Abuse of safe mode via BCD modification, boot configuration utilities (bcdedit.exe, bootcfg.exe), and registry persistence under SafeBoot keys. Defender view: suspicious boot configuration changes correlated with registry edits that enable adversary persistence or disable defenses.
```

### T1689 — Downgrade Attack
`DET0350 / AN0995` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Windows Registry Key Modification (DC0063)

```text
Detection of processes launching downgraded PowerShell versions (e.g., v2) or other legacy binaries that lack logging or security features. Correlates command-line arguments, process metadata, and version fields. Monitors registry changes to Defender or HVCI keys that could indicate intentional downgrades.
```

`DET0350 / AN0996` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); Process Metadata (DC0034)

```text
Monitors execution of older or legacy interpreters (e.g., python2, bash with restricted history logging), downgrade of TLS/SSL configurations, or forced fallback to unencrypted protocols. Detects suspicious reconfiguration of kernel modules or boot loaders to reduce integrity controls.
```

`DET0350 / AN0997` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Process Metadata (DC0034)

```text
Detection of execution of legacy scripting runtimes (e.g., older versions of Python, Bash, or PowerShell Core) lacking auditing. Monitoring for changes to EFI or system boot files indicative of downgrade-based persistence or bypass of integrity features.
```

### T1690 — Prevent Command History Logging
`DET0563 / AN1555` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
Detection of environment variable tampering (HISTFILE, HISTCONTROL, HISTFILESIZE) and absence of expected bash history writes. Correlation of unset or zeroed history variables with active shell sessions is indicative of adversarial evasion.
```

`DET0563 / AN1556` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Detection of bash/zsh history suppression via HISTFILE/HISTCONTROL manipulation and absence of ~/.bash_history updates. Observing environment variable changes tied to terminal processes is a strong indicator.
```

`DET0563 / AN1557` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
Detection of PowerShell history suppression using Set-PSReadLineOption with SaveNothing or altered HistorySavePath. Correlating these options with PowerShell usage highlights adversarial evasion attempts.
```

`DET0563 / AN1558` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Detection of unset HISTFILE or modified history variables in ESXi shell sessions. Correlation of suspicious shell sessions with no recorded commands despite active usage.
```

`DET0563 / AN1559` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Detection of CLI commands that disable history logging such as 'no logging'. Anomalous lack of new commands in session logs while activity persists is a strong signal.
```


# Credential Access (TA0006)

### T1003 — OS Credential Dumping
`DET0234 / AN0648` · Platforms: Linux, Windows, macOS · Log sources: Process Access (DC0035), Process Creation (DC0032), File Access (DC0055), Active Directory Object Access (DC0071)

```text
Processes accessing LSASS memory or SAM registry hives outside of trusted security tools, often followed by file creation or lateral movement. Detects unauthorized access to sensitive OS subsystems for credential extraction.
```

`DET0234 / AN0649` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055), Process Access (DC0035), Process Creation (DC0032)

```text
Processes opening /proc/*/mem or /proc/*/maps targeting credential-storing services like sshd or login. Behavior often includes high privilege escalation and memory inspection tools such as gcore or gdb.
```

`DET0234 / AN0650` · Platforms: Linux, Windows, macOS · Log sources: Process Metadata (DC0034), File Access (DC0055), Process Creation (DC0032)

```text
Unsigned processes accessing system memory or launching known credential scraping tools (e.g., osascript, dylib injections) to access the Keychain or sensitive memory regions.
```

### T1003.001 — OS Credential Dumping: LSASS Memory
`DET0363 / AN1030` · Platforms: Windows · Log sources: Process Access (DC0035), Process Creation (DC0032), File Creation (DC0039), User Account Metadata (DC0013), Windows Registry Key Modification (DC0063)

```text
A non-privileged or abnormal process attempts to open a handle with full access (0x1F0FFF) to lsass.exe and subsequently invokes memory dump, file creation, or registry modification indicative of credential scraping. This behavior chain reflects staged credential theft activity.
```

### T1003.002 — OS Credential Dumping: Security Account Manager
`DET0085 / AN0235` · Platforms: Windows · Log sources: Process Creation (DC0032), Windows Registry Key Modification (DC0063), File Creation (DC0039), File Modification (DC0061)

```text
An adversary running with SYSTEM-level privileges executes commands or accesses registry keys to dump the SAM hive or directly reads sensitive local files from the config directory. This behavior often involves sequential access to HKLM\SAM, HKLM\SYSTEM, and creation of .save or .dmp files, enabling offline hash extraction.
```

### T1003.003 — OS Credential Dumping: NTDS
`DET0586 / AN1611` · Platforms: Windows · Log sources: Process Creation (DC0032), File Modification (DC0061), File Creation (DC0039), Volume Creation (DC0097)

```text
Detects credential dumping attempts targeting the NTDS.dit database by monitoring shadow copy creation, suspicious file access to %SystemRoot%\NTDS\ntds.dit, and the use of tooling like ntdsutil.exe or volume management APIs.
```

### T1003.004 — OS Credential Dumping: LSA Secrets
`DET0437 / AN1212` · Platforms: Windows · Log sources: File Modification (DC0061), Process Creation (DC0032), Process Access (DC0035), Module Load (DC0016)

```text
Detects adversary activity aimed at accessing LSA Secrets, including registry key export of HKEY_LOCAL_MACHINE\SECURITY\Policy\Secrets or memory scraping via tools such as Mimikatz or PowerSploit's Invoke-Mimikatz.
```

### T1003.005 — OS Credential Dumping: Cached Domain Credentials
`DET0513 / AN1417` · Platforms: Linux, Windows · Log sources: File Access (DC0055), Process Creation (DC0032), Process Access (DC0035)

```text
Detects adversary behavior accessing Windows cached domain credential files using tools like Mimikatz, reg.exe, or PowerShell, often combined with registry exports or LSASS memory scraping.
```

`DET0513 / AN1418` · Platforms: Linux, Windows · Log sources: File Access (DC0055), Process Creation (DC0032), Process Access (DC0035)

```text
Detects access to SSSD or Quest VAS cached credential databases using tdbdump or other file access patterns, requiring sudo/root access.
```

### T1003.006 — OS Credential Dumping: DCSync
`DET0594 / AN1632` · Platforms: Windows · Log sources: Active Directory Object Access (DC0071), Active Directory Object Deletion (DC0068), Network Traffic Content (DC0085)

```text
Detects unauthorized invocation of replication operations (DCSync) via Directory Replication Service (DRS), often executed by threat actors using Mimikatz or similar tools from non-DC endpoints.
```

### T1003.007 — OS Credential Dumping: Proc Filesystem
`DET0593 / AN1631` · Platforms: Linux · Log sources: File Access (DC0055), File Modification (DC0061), Process Access (DC0035), Process Creation (DC0032)

```text
Monitoring adversary access to sensitive process memory via the /proc filesystem to extract credential material, often involving multi-step access to /proc/[pid]/mem or /proc/[pid]/maps combined with privilege escalation or credential scraping binaries.
```

### T1003.008 — OS Credential Dumping: /etc/passwd and /etc/shadow
`DET0446 / AN1234` · Platforms: Linux · Log sources: File Access (DC0055), Process Creation (DC0032)

```text
Adversaries attempt to read sensitive files such as /etc/passwd and /etc/shadow for credential dumping. This may involve access to the files directly via command-line utilities (e.g., cat, less), creation of backup copies, or parsing through post-exploitation frameworks. Multi-event correlation includes elevated process execution, file access/read on sensitive paths, and anomalous read behaviors tied to non-root or unusual users.
```

### T1040 — Network Sniffing
_Also in: Discovery (TA0007)_

`DET0314 / AN0875` · Platforms: IaaS, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032), Service Creation (DC0060)

```text
Detects suspicious execution of network monitoring tools (e.g., Wireshark, tshark, Microsoft Message Analyzer), driver loading indicative of promiscuous mode, or non-admin user privilege escalation to access NICs for capture.
```

`DET0314 / AN0876` · Platforms: IaaS, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032), Command Execution (DC0064), Network Traffic Content (DC0085)

```text
Correlates interface mode changes to promiscuous with execution of sniffing tools like tcpdump, tshark, or custom pcap libraries. Detects abnormal NIC configurations and unauthorized sniffing from non-root sessions.
```

`DET0314 / AN0877` · Platforms: IaaS, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085), Process Creation (DC0032), Command Execution (DC0064)

```text
Detects enabling of interface sniffing via packet capture tools or AppleScript triggering tcpdump. Leverages Unified Logs and process lineage to identify suspicious use of pfctl, tcpdump, or libpcap libraries.
```

`DET0314 / AN0878` · Platforms: IaaS, Linux, Network Devices, Windows, macOS · Log sources: Cloud Service Modification (DC0069)

```text
Detects creation of traffic mirroring sessions (e.g., AWS VPC Traffic Mirroring, Azure vTAP) that redirect traffic from critical assets to other virtual instances, often followed by file creation or session establishment.
```

`DET0314 / AN0879` · Platforms: IaaS, Linux, Network Devices, Windows, macOS · Log sources: User Account Authentication (DC0002), Command Execution (DC0064), Network Traffic Content (DC0085)

```text
Detects execution of capture commands via CLI (monitor capture, debug packet, etc.) or unauthorized CLI access followed by logging configuration changes on Cisco/Juniper/Arista gear.
```

### T1056 — Input Capture
_Also in: Collection (TA0009)_

`DET0102 / AN0282` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Access (DC0035), File Access (DC0055)

```text
Monitors for abnormal process behavior and API calls like SetWindowsHookEx, GetAsyncKeyState, or device input polling commonly used for keystroke logging.
```

`DET0102 / AN0283` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: File Access (DC0055), File Modification (DC0061), OS API Execution (DC0021)

```text
Detects use of tools/scripts accessing input devices like /dev/input/* or evdev via suspicious processes lacking GUI context.
```

`DET0102 / AN0284` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Metadata (DC0034), Process Creation (DC0032)

```text
Monitors for TCC-bypassing or unauthorized access to input services like IOHIDSystem or Quartz Event Services used in keylogging or screen monitoring.
```

`DET0102 / AN0285` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085), Network Connection Creation (DC0082)

```text
Detects web-based credential phishing by analyzing traffic to suspicious URLs that mimic login portals and POST credential content.
```

### T1056.001 — Input Capture: Keylogging
_Also in: Collection (TA0009)_

`DET0089 / AN0243` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Access (DC0035), File Access (DC0055), Service Creation (DC0060), Windows Registry Key Modification (DC0063)

```text
Monitors suspicious usage of Windows API calls like SetWindowsHookEx, GetKeyState, or polling functions within non-UI service processes, combined with Registry or driver modifications.
```

`DET0089 / AN0244` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: File Access (DC0055), OS API Execution (DC0021)

```text
Detects non-system processes accessing /dev/input/* or issuing ptrace/evdev syscalls used for reading keystroke buffers directly.
```

`DET0089 / AN0245` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Metadata (DC0034), Process Creation (DC0032)

```text
Detects unauthorized TCC access or use of Quartz Event Services (CGEventTapCreate) or IOHID for event tap installation within unexpected processes.
```

`DET0089 / AN0246` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Firmware Modification (DC0004), Network Traffic Content (DC0085)

```text
Keylogging on legacy network devices via unauthorized system image modification or remote capture of console keystrokes (telnet, SSH) through altered firmware or man-in-the-middle key sniffing.
```

### T1056.002 — Input Capture: GUI Input Capture
_Also in: Collection (TA0009)_

`DET0521 / AN1440` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Command Execution (DC0064)

```text
Detects suspicious use of PowerShell, .NET, or script interpreters to spawn processes that mimic UAC prompts, often with credential capture dialogue boxes invoked from non-standard parent processes.
```

`DET0521 / AN1441` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Command Execution (DC0064)

```text
Detects GUI-based credential prompts invoked via zenity/kdialog/dialog or X11 APIs from non-user-facing scripts or background shell sessions, often with authentication-related text.
```

`DET0521 / AN1442` · Platforms: Linux, Windows, macOS · Log sources: Script Execution (DC0029), Process Creation (DC0032)

```text
Detects AppleScript or Objective-C usage to generate fake authentication windows (e.g., using display dialog or NSAlert) from user-launched or persistence-related processes.
```

### T1056.003 — Input Capture: Web Portal Capture
_Also in: Collection (TA0009)_

`DET0480 / AN1320` · Platforms: Linux, Windows, macOS · Log sources: File Modification (DC0061), Network Traffic Content (DC0085)

```text
Detects unauthorized modifications to login-facing web server files (e.g., index.php, login.js) typically tied to VPN, SSO, or intranet portals. Correlates suspicious file changes with remote access artifacts or web shell behavior.
```

`DET0480 / AN1321` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039), Network Traffic Content (DC0085)

```text
Detects tampering of IIS-based login pages (e.g., default.aspx, login.aspx) tied to VPN, OWA, or SharePoint via script injection or unexpected editor processes modifying web roots.
```

`DET0480 / AN1322` · Platforms: Linux, Windows, macOS · Log sources: File Modification (DC0061), Network Traffic Content (DC0085)

```text
Detects unauthorized changes to locally hosted login pages on macOS (common in developer VPN environments) and links file edits to cron jobs, background scripts, or SUID binaries.
```

### T1056.004 — Input Capture: Credential API Hooking
_Also in: Collection (TA0009)_

`DET0139 / AN0389` · Platforms: Linux, Windows, macOS · Log sources: Process Access (DC0035), Module Load (DC0016), Process Modification (DC0020)

```text
Detects credential harvesting via userland API hooking (e.g., SetWindowsHookEx, IAT, or inline patching) by correlating memory modifications with hook installation functions and suspicious module loads in credential-sensitive processes like lsass.exe, explorer.exe, or winlogon.exe.
```

`DET0139 / AN0390` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Module Load (DC0016)

```text
Detects credential interception via malicious LD_PRELOAD-based shared libraries loaded into ssh, sudo, or scp processes. Correlates environment variable injection, unexpected library loads, and memory patching behavior.
```

`DET0139 / AN0391` · Platforms: Linux, Windows, macOS · Log sources: Module Load (DC0016), File Access (DC0055), Process Modification (DC0020)

```text
Detects DYLD_INSERT_LIBRARIES abuse to hook credential-sensitive applications by correlating process spawns with unauthorized library injection and monitoring changes to the __TEXT segment (code) of credential handling binaries.
```

### T1110 — Brute Force
`DET0463 / AN1275` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
High volume of failed logon attempts followed by a successful one from a suspicious user, host, or timeframe
```

`DET0463 / AN1276` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Multiple authentication failures for valid or invalid users followed by success from same IP/user
```

`DET0463 / AN1277` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Password spraying or brute force attempts across user pool within short time intervals
```

`DET0463 / AN1278` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Multiple failed authentications in unified logs (e.g., loginwindow or sshd)
```

`DET0463 / AN1279` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Excessive login attempts followed by success from SaaS apps like O365, Dropbox, etc.
```

### T1110.001 — Brute Force: Password Guessing
`DET0551 / AN1521` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Series of authentication failures (Event ID 4625) targeting the same or similar user accounts over time from one or more remote IPs
```

`DET0551 / AN1522` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Repeated failed SSH login attempts followed by a possible success from the same remote host
```

`DET0551 / AN1523` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Series of failed logins from loginwindow or sshd with repeated usernames or password prompts
```

`DET0551 / AN1524` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Multiple failed sign-in attempts from external sources across many users followed by success from the same IP
```

`DET0551 / AN1525` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Login attempt failures over SNMP, Telnet, or SSH interface, often reflected in logs or syslog events
```

`DET0551 / AN1526` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Password guessing attempts against web-based apps (e.g., Dropbox, Google Workspace) reflected in API or sign-in logs
```

### T1110.002 — Brute Force: Password Cracking
`DET0105 / AN0292` · Platforms: Identity Provider, Linux, Network Devices, Office Suite, Windows, macOS · Log sources: Process Creation (DC0032), File Access (DC0055), File Creation (DC0039), Process Access (DC0035)

```text
Use of hash-cracking tools (e.g., John the Ripper, Hashcat) after credential dumping, combined with high CPU usage or GPU invocation via unsigned binaries accessing password hash files
```

`DET0105 / AN0293` · Platforms: Identity Provider, Linux, Network Devices, Office Suite, Windows, macOS · Log sources: Process Creation (DC0032), File Access (DC0055)

```text
Execution of hash cracking binaries or scripts (e.g., john, hashcat) following access to shadow file or dumped hashes
```

`DET0105 / AN0294` · Platforms: Identity Provider, Linux, Network Devices, Office Suite, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Unsigned or scripting-based processes invoking password cracking binaries or accessing hashed credential artifacts post-login
```

`DET0105 / AN0295` · Platforms: Identity Provider, Linux, Network Devices, Office Suite, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Sudden valid logins from accounts that previously had credentials dumped but had not authenticated successfully in the past; correlated with timeline of suspected hash cracking
```

`DET0105 / AN0296` · Platforms: Identity Provider, Linux, Network Devices, Office Suite, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Offline cracking inferred by subsequent successful CLI or web-based authentications into routers or switches from previously dumped accounts
```

### T1110.003 — Brute Force: Password Spraying
`DET0487 / AN1336` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
A high volume of authentication failures using a single password (or small set) across many different user accounts within a defined time window
```

`DET0487 / AN1337` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Authentication failures across different accounts using a repeated or similar password via SSH or PAM stack within a short window
```

`DET0487 / AN1338` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Multiple failed login attempts across different users using common password patterns (e.g., 'Welcome2023')
```

`DET0487 / AN1339` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Sign-in failures across enterprise SSO applications or SaaS platforms from same IP address using the same password against multiple user identities
```

`DET0487 / AN1340` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Authentication failure logs on routers/switches showing repeated use of default or common passwords across multiple accounts
```

`DET0487 / AN1341` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Repeated failed authentication attempts to container APIs, control planes, or login shells across many user names using same password
```

`DET0487 / AN1342` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Failed authentication attempts across user mailboxes using identical or common passwords (e.g., OWA brute attempts)
```

`DET0487 / AN1343` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
SaaS applications receiving authentication failures for dozens of accounts using same password or login signature
```

### T1110.004 — Brute Force: Credential Stuffing
`DET0460 / AN1262` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Multiple failed authentication attempts using distinct username/password pairs from a single IP address or session within a short time window, targeting common services like RDP or SMB
```

`DET0460 / AN1263` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Rapid login failures across different users from a single IP address, targeting SSH or PAM login with distinct username-password pairs
```

`DET0460 / AN1264` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Burst of failed authentications with rotating usernames against loginwindow or remote management service using reused breached credentials
```

`DET0460 / AN1265` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Same source IP performing multiple authentication attempts using known breached username/password combinations across different identities in Azure AD, Okta, or Duo
```

`DET0460 / AN1266` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Multiple sign-in failures against cloud-based applications using username/password combinations leaked from unrelated domains
```

`DET0460 / AN1267` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Router/firewall/syslog logs showing authentication failures with unique usernames and reused credentials from same source IP
```

`DET0460 / AN1268` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Credential stuffing attempts against Kubernetes API or containerized login shells using stolen or leaked user credentials
```

`DET0460 / AN1269` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Use of leaked credential pairs against Outlook Web Access (OWA), Microsoft 365, or Exchange from a single client IP with multiple failures
```

`DET0460 / AN1270` · Platforms: Containers, ESXi, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Burst of failed login attempts across VM instances using leaked credential pairs from single IP in public cloud environments
```

### T1111 — Multi-Factor Authentication Interception
`DET0246 / AN0687` · Platforms: Linux, Windows, macOS · Log sources: Process Access (DC0035), Logon Session Creation (DC0067), Windows Registry Key Modification (DC0063)

```text
Behavior chain involving unexpected API calls to capture keyboard input, driver loads for keyloggers, or remote use of smart card authentication via logon sessions not initiated by local user interaction
```

`DET0246 / AN0688` · Platforms: Linux, Windows, macOS · Log sources: Process Access (DC0035), Driver Load (DC0079)

```text
Detection of unauthorized keylogger behavior through access to /dev/input, loading kernel modules (e.g., via insmod), or polling user input devices from non-user shells
```

`DET0246 / AN0689` · Platforms: Linux, Windows, macOS · Log sources: OS API Execution (DC0021), Process Creation (DC0032)

```text
Processes accessing TCC-protected input APIs or polling HID services without user interaction, or dynamically loaded keylogging frameworks using accessibility privileges
```

### T1187 — Forced Authentication
`DET0022 / AN0065` · Platforms: Windows · Log sources: File Creation (DC0039), File Modification (DC0061), Network Traffic Content (DC0085), Network Traffic Flow (DC0078)

```text
Adversary stages a lure that references a remote resource (e.g., LNK/SCF/Office template). When the user opens/renders the file or a shell enumerates icons, the host automatically attempts SMB or WebDAV authentication to the attacker host. The chain is: (1) lure file is created or modified in a user-exposed location → (2) user or system accesses the lure → (3) host makes outbound NTLM (SMB 139/445 or WebDAV over 80/443) to an untrusted destination → (4) repeated attempts from multiple users/hosts or from privileged workstations.
```

### T1212 — Exploitation for Credential Access
`DET0174 / AN0493` · Platforms: Identity Provider, Linux, Windows, macOS · Log sources: User Account Authentication (DC0002), Process Access (DC0035)

```text
Detects adversary exploitation of authentication mechanisms or credential validation processes. Defender perspective includes forged Kerberos tickets (e.g., MS14-068), abnormal LSASS memory access, replayed authentication attempts, and unexpected crashes of authentication services. Multi-event correlation ties exploitation attempts to abnormal process creation, service instability, and suspicious authentication events.
```

`DET0174 / AN0494` · Platforms: Identity Provider, Linux, Windows, macOS · Log sources: Process Creation (DC0032), User Account Authentication (DC0002)

```text
Detects exploitation of authentication daemons or PAM modules. Defender perspective includes failed or anomalous PAM authentications, abnormal segfaults in authentication services, and exploitation attempts followed by successful unauthorized logins. Correlation identifies memory corruption, replay attempts, and privilege escalation tied to credential services.
```

`DET0174 / AN0495` · Platforms: Identity Provider, Linux, Windows, macOS · Log sources: Application Log Content (DC0038), Process Creation (DC0032)

```text
Detects exploitation attempts against macOS authentication frameworks such as OpenDirectory or Keychain. Defender perspective includes abnormal crashes in opendirectoryd, unauthorized Keychain API usage, and unusual sudo or login events. Correlation links unexpected process behavior with credential access anomalies.
```

`DET0174 / AN0496` · Platforms: Identity Provider, Linux, Windows, macOS · Log sources: User Account Authentication (DC0002), Application Log Content (DC0038)

```text
Detects exploitation of vulnerabilities in cloud identity providers (IdPs) such as Azure AD or Okta for credential access. Defender perspective includes anomalous token creation or renewal, authentication bypass events, and API abuse to mint unauthorized tokens. Correlation highlights exploitation attempts tied to absent or inconsistent audit logs.
```

### T1528 — Steal Application Access Token
`DET0515 / AN1423` · Platforms: Containers, IaaS, Identity Provider, Office Suite, SaaS · Log sources: File Access (DC0055)

```text
Access and retrieval of container service account tokens followed by unauthorized API requests using those tokens to interact with the Kubernetes API server or internal services.
```

`DET0515 / AN1424` · Platforms: Containers, IaaS, Identity Provider, Office Suite, SaaS · Log sources: Cloud Service Enumeration (DC0083), Cloud Service Modification (DC0069)

```text
Token retrieval from instance metadata endpoints such as AWS IMDS or Azure IMDS, followed by API usage using the obtained token from non-standard applications.
```

`DET0515 / AN1425` · Platforms: Containers, IaaS, Identity Provider, Office Suite, SaaS · Log sources: Application Log Content (DC0038)

```text
Unusual OAuth app registration followed by user-granted OAuth tokens and subsequent high-privilege resource access via those tokens.
```

`DET0515 / AN1426` · Platforms: Containers, IaaS, Identity Provider, Office Suite, SaaS · Log sources: Cloud Storage Access (DC0025)

```text
Use of OAuth tokens by third-party apps to access user mail, calendar, or SharePoint resources where the token was granted recently or via spearphishing.
```

`DET0515 / AN1427` · Platforms: Containers, IaaS, Identity Provider, Office Suite, SaaS · Log sources: User Account Authentication (DC0002), Application Log Content (DC0038)

```text
Programmatic access to user content via stolen access tokens in platforms like Slack, GitHub, Google Workspace — especially from new IPs, apps, or excessive resource access.
```

### T1539 — Steal Web Session Cookie
`DET0509 / AN1402` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Access (DC0035), File Modification (DC0061), Process Creation (DC0032)

```text
Detects suspicious access to browser session cookie storage (e.g., Chrome’s `Cookies` SQLite DB) or memory reads of browser processes. Anomalous injection or memory dump utilities targeting browser processes such as `chrome.exe`, `firefox.exe`, or `msedge.exe`.
```

`DET0509 / AN1403` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: File Access (DC0055), Process Access (DC0035)

```text
Detects access to known browser cookie files (e.g., `~/.mozilla/firefox/*.default/cookies.sqlite`, `~/.config/google-chrome/`) and suspicious reads of browser memory via `/proc/[pid]/mem` or ptrace.
```

`DET0509 / AN1404` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Access (DC0035), File Access (DC0055)

```text
Detects unauthorized access to browser cookie paths (e.g., `~/Library/Application Support/Google/Chrome/Default/Cookies`) or `task_for_pid`/`vm_read` calls to Safari/Chrome memory space.
```

`DET0509 / AN1405` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038), File Modification (DC0061)

```text
Detects automation macros or VBA scripts in documents that access browser file paths, read cookie data, or attempt to exfiltrate browser session tokens over HTTP.
```

`DET0509 / AN1406` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002), Logon Session Creation (DC0067)

```text
Detects use of session cookies or authentication tokens from unusual user agents or locations. Identifies token reuse without reauthentication or attempts to bypass MFA using previously stolen cookies.
```

### T1552 — Unsecured Credentials
`DET0412 / AN1153` · Platforms: Containers, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: File Creation (DC0039), Process Creation (DC0032), Windows Registry Key Modification (DC0063)

```text
Unusual access to bash history, registry credentials paths, or private key files by unauthorized or scripting tools, with correlated file and process activity.
```

`DET0412 / AN1154` · Platforms: Containers, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: File Access (DC0055), Command Execution (DC0064)

```text
Reading of sensitive files like .bash_history, /etc/shadow, or private key directories by unauthorized users or unusual processes.
```

`DET0412 / AN1155` · Platforms: Containers, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: File Access (DC0055), Command Execution (DC0064)

```text
Unusual access to ~/Library/Keychains, ~/.bash_history, or Terminal command history by unauthorized processes or users.
```

`DET0412 / AN1156` · Platforms: Containers, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002), Application Log Content (DC0038)

```text
Unusual web-based access or API scraping of password managers, single sign-on sessions, or credential sync services via browser automation or anomalous API tokens.
```

`DET0412 / AN1157` · Platforms: Containers, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002), Cloud Service Metadata (DC0070)

```text
Unauthorized API or console calls to retrieve or reset password credentials, download key material, or modify SSO settings.
```

`DET0412 / AN1158` · Platforms: Containers, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: File Access (DC0055), Process Creation (DC0032)

```text
Access to container image layers or mounted secrets (e.g., Docker secrets) by processes not tied to entrypoint or orchestration context.
```

`DET0412 / AN1159` · Platforms: Containers, IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Command Execution (DC0064), Network Traffic Content (DC0085)

```text
Use of configuration backup utilities or CLI access to dump plaintext passwords, local user hashes, or SNMP strings.
```

### T1552.001 — Unsecured Credentials: Credentials In Files
`DET0307 / AN0856` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: File Creation (DC0039), Process Creation (DC0032), Logon Session Creation (DC0067)

```text
Correlated file access to insecure credential files (e.g., *.env,* .xml, *.ps1) followed by suspicious process execution or authentication using retrieved credentials. Detected through Sysmon logs and Windows Security Event logs.
```

`DET0307 / AN0857` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: File Access (DC0055), Command Execution (DC0064), Logon Session Creation (DC0067)

```text
File reads or process executions involving insecurely stored credential files (e.g., config files with password fields) by non-root or anomalous users followed by ssh authentication attempts.
```

`DET0307 / AN0858` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Command Execution (DC0064), File Access (DC0055), Logon Session Creation (DC0067)

```text
Terminal-based grep or open of plist/config files containing credentials, correlated with Keychain or system login attempts.
```

`DET0307 / AN0859` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: File Access (DC0055), Command Execution (DC0064), Network Connection Creation (DC0082)

```text
Container processes accessing mounted secrets or configuration paths (e.g., /run/secrets, /mnt/config) followed by network access or credential use.
```

`DET0307 / AN0860` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: File Access (DC0055), Command Execution (DC0064), Logon Session Creation (DC0067)

```text
Access to local credential/config files (e.g., ~/.aws/credentials) followed by metadata API calls or cloud role assumptions.
```

### T1552.002 — Unsecured Credentials: Credentials in Registry
`DET0250 / AN0694` · Platforms: Windows · Log sources: Process Creation (DC0032), Windows Registry Key Modification (DC0063), Windows Registry Key Access (DC0050)

```text
Defenders observe command-line executions or API-based registry reads targeting sensitive paths like HKLM or HKCU with keyword filters such as 'password', 'cred', or 'logon'. Typically performed by Reg.exe, PowerShell, custom binaries, or offensive tools such as Cobalt Strike. Correlation with process ancestry and command-line arguments indicates suspicious credential discovery activity.
```

### T1552.003 — Unsecured Credentials: Shell History
`DET0385 / AN1085` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055), Process Creation (DC0032), File Creation (DC0039)

```text
A process outside of interactive shell context reads ~/.bash_history directly (e.g., using cat, less, grep), often shortly after privilege escalation or user switch (su/sudo). This may be followed by credential scanning in memory or file writes to new locations.
```

`DET0385 / AN1086` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055), Process Metadata (DC0034)

```text
A process or terminal command outside of standard shell utilities reads the user's .bash_history file. On macOS, unified logs or telemetry tools like EndpointSecurity (ESF) may observe file read APIs or terminal process lineage that shows non-user-initiated access.
```

### T1552.004 — Unsecured Credentials: Private Keys
`DET0549 / AN1516` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: File Creation (DC0039), Network Share Access (DC0102), Process Creation (DC0032)

```text
A process (non-system or user-initiated) accesses private key files in user profile paths or system certificate stores followed by potential network connections or compression activity.
```

`DET0549 / AN1517` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: File Access (DC0055), Process Creation (DC0032)

```text
User or script-based access to ~/.ssh or other directories containing private keys followed by unusual shell activity or network connections.
```

`DET0549 / AN1518` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: File Access (DC0055), Process Creation (DC0032)

```text
Access to user private key directories (e.g., /Users/*/.ssh) via Terminal, scripting engines, or non-default processes.
```

`DET0549 / AN1519` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
CLI-based export of private key material (e.g., 'crypto pki export') with anomalous user session or AAA role escalation.
```

### T1552.005 — Unsecured Credentials: Cloud Instance Metadata API
`DET0001 / AN0001` · Platforms: IaaS · Log sources: Network Connection Creation (DC0082), Cloud Service Metadata (DC0070), Network Traffic Content (DC0085)

```text
Detects access attempts to cloud instance metadata endpoints (e.g., 169.254.169.254) from virtual machines or containerized workloads. This includes both direct access and SSRF exploitation patterns.
```

### T1552.006 — Unsecured Credentials: Group Policy Preferences
`DET0381 / AN1075` · Platforms: Windows · Log sources: File Creation (DC0039), Process Creation (DC0032), Network Share Access (DC0102), Script Execution (DC0029)

```text
Correlates file enumeration of XML files in the SYSVOL share with suspicious process execution that decodes or reads encrypted credentials embedded in Group Policy Preference files (e.g., Get-GPPPassword.ps1, gpprefdecrypt.py, Metasploit). Detects abnormal access to \DOMAIN\SYSVOL combined with XML file parsing or decryption logic.
```

### T1552.007 — Unsecured Credentials: Container API
`DET0198 / AN0571` · Platforms: Containers · Log sources: Command Execution (DC0064), User Account Authentication (DC0002), Process Creation (DC0032), Application Log Content (DC0038)

```text
Detection correlates anomalous Docker or Kubernetes API requests with access to logs, secrets, or service accounts. Observes unauthorized use of `docker logs`, `kubectl get secrets`, or direct API calls to Kubernetes API server endpoints. Identifies behavioral patterns where adversaries escalate from basic pod/container interaction to privileged API calls exposing sensitive credential material.
```

### T1552.008 — Unsecured Credentials: Chat Messages
`DET0111 / AN0309` · Platforms: Office Suite, SaaS · Log sources: Application Log Content (DC0038)

```text
Detection correlates message events in email and collaboration tools (e.g., Outlook, Teams) that contain regex-like patterns resembling credentials, API keys, or tokens. Anomalous forwarding or bulk copy activity of chat/email content containing secrets is flagged. Suspicious behavior includes users pasting secrets into direct messages or attaching config files with passwords.
```

`DET0111 / AN0310` · Platforms: Office Suite, SaaS · Log sources: Application Log Content (DC0038), User Account Authentication (DC0002)

```text
Detection monitors SaaS collaboration tools (e.g., Slack, Zoom, Jira) for messages or files containing credential-like patterns, or for suspicious API calls retrieving bulk chat histories by non-admin users. Identifies adversary behavior chains where chat logs are queried via APIs or integration bots to systematically extract sensitive material.
```

### T1555 — Credentials from Password Stores
`DET0430 / AN1198` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Process Access (DC0035), File Access (DC0055), Process Creation (DC0032)

```text
Monitors suspicious access to password stores such as LSASS, DPAPI, Windows Credential Manager, or browser credential databases. Detects anomalous process-to-process access (e.g., Mimikatz accessing LSASS) and correlation of credential store file reads with execution of non-standard processes.
```

`DET0430 / AN1199` · Platforms: IaaS, Linux, Windows, macOS · Log sources: File Access (DC0055), Process Creation (DC0032)

```text
Detects access to known password store files (e.g., /etc/shadow, GNOME Keyring, KWallet, browser credential databases). Monitors anomalous process read attempts and suspicious API calls that attempt to extract stored credentials.
```

`DET0430 / AN1200` · Platforms: IaaS, Linux, Windows, macOS · Log sources: File Access (DC0055), Process Creation (DC0032)

```text
Monitors Keychain database access and suspicious invocations of security and osascript utilities. Correlates process execution with attempts to dump or unlock Keychain data.
```

`DET0430 / AN1201` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Cloud Service Enumeration (DC0083), OS API Execution (DC0021)

```text
Detects attempts to access or enumerate cloud password/secrets storage services such as AWS Secrets Manager, Azure Key Vault, or GCP Secret Manager. Monitors API calls for abnormal enumeration or bulk retrieval of secrets.
```

### T1555.001 — Credentials from Password Stores: Keychain
`DET0396 / AN1112` · Platforms: macOS · Log sources: Process Creation (DC0032), OS API Execution (DC0021), File Access (DC0055)

```text
Detects suspicious access to macOS Keychain files and APIs. Observes processes invoking the 'security' utility or accessing Keychain databases directly, correlates these with abnormal parent process lineage or unexpected user context. Monitors attempts to dump, unlock, or read credential storage beyond normal application workflows.
```

### T1555.002 — Credentials from Password Stores: Securityd Memory
`DET0057 / AN0156` · Platforms: Linux, macOS · Log sources: Process Access (DC0035), Process Creation (DC0032)

```text
Detects suspicious memory access attempts targeting the `securityd` process. Observes tools invoking process memory read operations (e.g., ptrace, task_for_pid) against `securityd`. Correlates with anomalous parent process lineage, root privilege escalation, or repeated unauthorized attempts.
```

`DET0057 / AN0157` · Platforms: Linux, macOS · Log sources: Process Access (DC0035), File Access (DC0055), Command Execution (DC0064)

```text
Detects adversaries attempting to attach debuggers or memory dump utilities to credential storage daemons analogous to macOS `securityd`. Observes ptrace syscalls, /proc//mem access, or gcore dumps against sensitive processes. Correlates anomalies with privilege escalation or credential dumping attempts.
```

### T1555.003 — Credentials from Password Stores: Credentials from Web Browsers
`DET0037 / AN0105` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055), Process Access (DC0035), Process Creation (DC0032)

```text
Detects unauthorized access to web browser credential stores (e.g., Chrome Login Data, Edge Credential Locker) by processes other than the browser itself. Correlates file reads of credential databases with subsequent API calls to `CryptUnprotectData` or memory inspection attempts.
```

`DET0037 / AN0106` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055), Process Access (DC0035)

```text
Detects attempts to access browser credential stores (e.g., Firefox `logins.json`, Chrome SQLite DB) or processes (e.g., gnome-keyring-daemon). Observes unauthorized file reads and memory inspection of browser processes using ptrace or gdb.
```

`DET0037 / AN0107` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Access (DC0055)

```text
Detects abnormal access to Safari credential stores (Keychain-backed) or Chrome/Firefox login databases. Observes processes executing `security dump-keychain` or directly reading credential files in `~/Library/Application Support`. Correlates file access with suspicious process ancestry or unsigned binaries.
```

### T1555.004 — Credentials from Password Stores: Windows Credential Manager
`DET0134 / AN0378` · Platforms: Windows · Log sources: Process Creation (DC0032), Process Access (DC0035), File Metadata (DC0059)

```text
Detects unauthorized access to Windows Credential Manager through anomalous process execution (vaultcmd.exe, rundll32.exe keymgr.dll), suspicious API calls (CredEnumerateA), or direct file access to Credential Locker files. Correlates process creation with subsequent file reads of .vcrd/.vpol files under user Credential Locker directories.
```

### T1555.005 — Credentials from Password Stores: Password Managers
`DET0597 / AN1641` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Process Access (DC0035), File Metadata (DC0059)

```text
Detection of suspicious access to password manager processes (KeePass, 1Password, LastPass, Bitwarden) through abnormal process injection, memory reads, or command-line usage of vault-related DLLs. Correlates process creation with OS API calls and file access to vault databases (.kdbx, .opvault, .ldb).
```

`DET0597 / AN1642` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055), Process Access (DC0035)

```text
Suspicious access to password manager vaults (KeePassXC, gnome-keyring, pass) via memory scraping or unauthorized file reads. Detects unusual command execution involving gdb/strace attached to password manager processes.
```

`DET0597 / AN1643` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Access (DC0055), Process Access (DC0035)

```text
Detection of password manager database access (1Password .opvault, LastPass caches, KeePass .kdbx) outside expected parent processes. Identifies memory scraping attempts via suspicious API calls or tools attaching to password manager processes.
```

### T1555.006 — Credentials from Password Stores: Cloud Secrets Management Stores
`DET0130 / AN0366` · Platforms: IaaS · Log sources: Cloud Service Enumeration (DC0083)

```text
Detection of suspicious access to cloud-native secret management systems (AWS Secrets Manager, GCP Secret Manager, Azure Key Vault, HashiCorp Vault). Focuses on abnormal secret retrieval activity, such as secrets being accessed by unusual identities, from unexpected regions, outside business hours, or at high volume. Correlates API calls to secret retrieval with surrounding authentication events, role assumptions, and anomalous execution patterns.
```

### T1557 — Adversary-in-the-Middle
_Also in: Collection (TA0009)_

`DET0296 / AN0823` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Windows Registry Key Modification (DC0063), Network Connection Creation (DC0082)

```text
Detects suspicious DNS/ARP poisoning attempts, unauthorized modifications to registry/network configuration, or abnormal TLS downgrade activity. Correlates changes in system configuration with subsequent unusual network flows or authentication events.
```

`DET0296 / AN0824` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: File Modification (DC0061), Network Traffic Content (DC0085)

```text
Detects unauthorized edits to /etc/hosts, /etc/resolv.conf, or suspicious ARP broadcasts. Correlates file modifications with subsequent unexpected network sessions or service creation.
```

`DET0296 / AN0825` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Application Log Content (DC0038), Network Traffic Content (DC0085)

```text
Detects unauthorized edits to system configuration profiles, unexpected certificate trust changes, or abnormal ARP/DNS patterns indicative of interception.
```

`DET0296 / AN0826` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Flow (DC0078), File Modification (DC0061)

```text
Detects unauthorized firmware or configuration changes enabling adversary-in-the-middle positioning (e.g., route injection, DNS spoofing, SSL downgrade). Behavioral analytics focus on sudden changes to routing tables or image file integrity failures.
```

### T1557.001 — Adversary-in-the-Middle: Name Resolution Poisoning and SMB Relay
_Also in: Collection (TA0009)_

`DET0462 / AN1274` · Platforms: Windows · Log sources: Service Creation (DC0060), Windows Registry Key Modification (DC0063), Network Traffic Content (DC0085), Network Traffic Flow (DC0078)

```text
Detects anomalous network traffic on UDP 5355 (LLMNR) and UDP 137 (NBT-NS) combined with unauthorized SMB relay attempts, registry modifications re-enabling multicast name resolution, or suspicious service creation indicative of adversary-in-the-middle credential interception.
```

### T1557.002 — Adversary-in-the-Middle: ARP Cache Poisoning
_Also in: Collection (TA0009)_

`DET0387 / AN1091` · Platforms: Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082), Network Traffic Flow (DC0078)

```text
Detects anomalous ARP traffic or cache modifications on Windows endpoints that indicate ARP poisoning. Behavioral focus is on multiple IP addresses resolving to a single MAC, or unsolicited ARP replies from unauthorized devices.
```

`DET0387 / AN1092` · Platforms: Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085), Network Traffic Flow (DC0078)

```text
Detects suspicious gratuitous ARP responses or inconsistent IP-to-MAC mappings using auditd and packet capture. Behavioral focus is on unsolicited replies overriding legitimate ARP ownership.
```

`DET0387 / AN1093` · Platforms: Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078), Network Traffic Content (DC0085)

```text
Detects anomalous ARP cache changes and unsolicited ARP broadcasts using unified logs and packet capture. Behavioral detection includes multiple IP addresses mapped to the same MAC address and repeated gratuitous ARP traffic.
```

### T1557.003 — Adversary-in-the-Middle: DHCP Spoofing
_Also in: Collection (TA0009)_

`DET0468 / AN1290` · Platforms: Linux, Windows, macOS · Log sources: Application Log Content (DC0038), Network Traffic Content (DC0085)

```text
Detects rogue DHCP server activity and anomalous DHCP OFFER/ACK messages assigning unexpected DNS or gateway values. Detection correlates DHCP server role changes, DHCP exhaustion warnings, and sudden network configuration changes across endpoints.
```

`DET0468 / AN1291` · Platforms: Linux, Windows, macOS · Log sources: Application Log Content (DC0038), Network Traffic Flow (DC0078)

```text
Detects rogue DHCP activity by monitoring syslog for dhclient messages assigning unauthorized DNS/gateway values. Packet capture or IDS can detect multiple competing DHCP OFFERs from non-authorized servers.
```

`DET0468 / AN1292` · Platforms: Linux, Windows, macOS · Log sources: Application Log Content (DC0038), Network Traffic Content (DC0085)

```text
Detects DHCP spoofing by monitoring unified logs for unexpected DHCP ACK/OFFER parameters and correlating with packet captures for multiple DHCP servers. Behavioral emphasis is on inconsistent DNS and gateway assignments that redirect traffic.
```

### T1557.004 — Adversary-in-the-Middle: Evil Twin
_Also in: Collection (TA0009)_

`DET0379 / AN1069` · Platforms: Network Devices · Log sources: Network Traffic Flow (DC0078), Network Traffic Content (DC0085), Application Log Content (DC0038)

```text
Detects rogue Wi-Fi access points broadcasting the same SSID as legitimate APs with stronger signal strength, unexpected MAC/BSSID values, or inconsistent encryption settings. Correlates authentication attempts, captive portal redirections, and anomalous traffic flows through unauthorized APs.
```

### T1558 — Steal or Forge Kerberos Tickets
`DET0522 / AN1443` · Platforms: Linux, Windows, macOS · Log sources: Logon Session Metadata (DC0088), Process Access (DC0035)

```text
Detects anomalous Kerberos activity such as forged or stolen tickets by correlating malformed fields in logon events, RC4-encrypted TGTs, or TGS requests without corresponding TGT requests. Also detects suspicious processes accessing LSASS memory for ticket extraction.
```

`DET0522 / AN1444` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055), Active Directory Credential Request (DC0084)

```text
Detects suspicious access to SSSD secrets database and Kerberos key material indicating ticket theft or replay attempts. Correlates anomalous file access with unusual Kerberos service ticket requests.
```

`DET0522 / AN1445` · Platforms: Linux, Windows, macOS · Log sources: Logon Session Metadata (DC0088)

```text
Detects attempts to forge or replay Kerberos tickets by monitoring Unified Logs for anomalous kinit/klist activity and correlating unusual authentication sequences.
```

### T1558.001 — Steal or Forge Kerberos Tickets: Golden Ticket
`DET0144 / AN0405` · Platforms: Windows · Log sources: Logon Session Metadata (DC0088), Active Directory Credential Request (DC0084), Process Access (DC0035)

```text
Detects forged Kerberos Golden Tickets by correlating anomalous Kerberos ticket lifetimes, unexpected encryption types (e.g., RC4 in modern domains), malformed fields in logon/logoff events, and TGS requests without preceding TGT requests. Also monitors for abnormal patterns of access associated with elevated privileges across multiple systems.
```

### T1558.002 — Steal or Forge Kerberos Tickets: Silver Ticket
`DET0241 / AN0675` · Platforms: Windows · Log sources: Logon Session Metadata (DC0088), Active Directory Credential Request (DC0084), Process Access (DC0035)

```text
Detects forged Kerberos Silver Tickets by identifying anomalous Kerberos service ticket activity such as malformed fields in logon events, TGS requests without interaction with the KDC, and access attempts using service accounts outside expected hosts/resources. Also monitors suspicious processes accessing LSASS memory for credential dumping.
```

### T1558.003 — Steal or Forge Kerberos Tickets: Kerberoasting
`DET0157 / AN0444` · Platforms: Windows · Log sources: Active Directory Credential Request (DC0084), Process Access (DC0035), Logon Session Creation (DC0067), Logon Session Metadata (DC0088)

```text
Detects Kerberoasting attempts by monitoring for anomalous Kerberos TGS requests (Event ID 4769) with RC4 encryption (etype 0x17), accounts requesting an unusual number of service tickets in a short period, or service accounts targeted outside normal usage baselines. Also correlates suspicious process activity (e.g., Mimikatz invoking LSASS access) with Kerberos ticket anomalies.
```

### T1558.004 — Steal or Forge Kerberos Tickets: AS-REP Roasting
`DET0113 / AN0316` · Platforms: Windows · Log sources: Active Directory Credential Request (DC0084), Process Creation (DC0032)

```text
Detects AS-REP roasting attempts by monitoring for Kerberos AS-REQ/AS-REP authentication patterns where preauthentication is disabled (Event ID 4768 with Pre-Auth Type 0). Correlates these requests with subsequent service ticket activity (Event ID 4769) and anomalies such as requests using weak RC4 encryption (etype 0x17). Excessive enumeration of accounts with 'Do not require Kerberos preauthentication' set in Active Directory is another key detection point.
```

### T1558.005 — Steal or Forge Kerberos Tickets: Ccache Files
`DET0024 / AN0069` · Platforms: Linux, macOS · Log sources: File Access (DC0055), Process Creation (DC0032)

```text
Detects unauthorized access, copying, or modification of Kerberos ccache files (krb5cc_%UID% or krb5.ccache) in /tmp or custom paths defined by KRB5CCNAME. Correlates file access with suspicious processes (e.g., credential dumping tools) and subsequent anomalous Kerberos authentication requests from non-standard processes.
```

`DET0024 / AN0070` · Platforms: Linux, macOS · Log sources: File Access (DC0055), Process Creation (DC0032)

```text
Detects abnormal interaction with memory-based Kerberos ccache (API:{uuid}) or file-based overrides. Focus on processes attempting to enumerate or extract Kerberos tickets outside of built-in utilities. Detects use of open-source tools (e.g., Bifrost, modified Mimikatz ports) that interact with the Kerberos framework APIs.
```

### T1606 — Forge Web Credentials
`DET0260 / AN0717` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Web Credential Creation (DC0006), Logon Session Creation (DC0067)

```text
Defenders may detect adversaries forging web credentials in IaaS environments by monitoring for anomalous API activity such as AssumeRole or GetFederationToken being executed by unusual principals. These events often correlate with sudden logon sessions from unfamiliar IP addresses or regions. The chain is usually secret material misuse (stolen private key or password) → API request generating a new token → access to high-value resources.
```

`DET0260 / AN0718` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Web Credential Creation (DC0006), Web Credential Usage (DC0007)

```text
Forged web credentials may manifest as anomalous SAML token issuance, OpenID Connect token minting, or Zimbra pre-auth key usage. Defenders may see tokens issued without normal authentication events, multiple valid tokens generated simultaneously, or signing anomalies in IdP logs.
```

`DET0260 / AN0719` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Access (DC0035), Logon Session Creation (DC0067)

```text
Forged web credentials on Windows endpoints may be detected by anomalous browser cookie files, local token cache manipulations, or tools injecting tokens into sessions. Defenders may observe processes accessing LSASS or browser credential stores unexpectedly, followed by unusual logon sessions.
```

`DET0260 / AN0720` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: File Access (DC0055), Network Traffic Content (DC0085)

```text
On Linux systems, forged credentials may be injected into browser session files, curl/wget headers, or token caches in memory. Detection can leverage auditd to track processes accessing sensitive files (~/.mozilla, ~/.config/chromium, ~/.aws/credentials) and correlate with suspicious outbound connections.
```

`DET0260 / AN0721` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Logon Session Creation (DC0067), Web Credential Usage (DC0007)

```text
Forged credentials on macOS may be visible through Unified Logs showing abnormal access to Keychain or browser session files. Correlated with anomalous web session usage from Safari or Chrome processes outside typical user context.
```

`DET0260 / AN0722` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Web Credential Creation (DC0006), Web Credential Usage (DC0007)

```text
SaaS platforms may show forged credentials as unusual API keys, tokens, or session cookies being used without corresponding authentication. Correlated patterns include simultaneous valid sessions from multiple geographies, unusual API calls with new tokens, or bypass of expected MFA enforcement.
```

`DET0260 / AN0723` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Web Credential Creation (DC0006), Logon Session Creation (DC0067)

```text
Forged web credentials in Office Suite contexts may appear as abnormal authentication headers in Outlook or Teams traffic, or unexplained OAuth grants in M365/Azure logs. Defenders should correlate token usage events with missing authentication flows and mismatched device/user context.
```

### T1606.001 — Forge Web Credentials: Web Cookies
`DET0171 / AN0483` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Logon Session Creation (DC0067), Web Credential Usage (DC0007)

```text
Forged cookies in IaaS environments may appear as authentication attempts that bypass MFA, leveraging AssumeRole or session APIs with cookies that were never legitimately issued. Defenders should correlate cloud logs for cookie-based sessions without prior valid authentication, often followed by resource access from unfamiliar IP addresses.
```

`DET0171 / AN0484` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: File Creation (DC0039), Logon Session Creation (DC0067)

```text
Forged web cookies on Windows endpoints can be detected by monitoring unusual modifications of browser cookie stores (e.g., Chrome SQLite DB, Edge cache) by processes outside of browsers, followed by authentication events to SaaS or IaaS services. Defenders may observe processes writing directly to cookie storage paths or injecting tokens into browser sessions.
```

`DET0171 / AN0485` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: File Access (DC0055), Network Connection Creation (DC0082)

```text
On Linux, defenders may observe forged cookie activity as unauthorized modifications to browser cookie databases (e.g., ~/.mozilla/firefox/*/cookies.sqlite, ~/.config/chromium/Default/Cookies) or scripted injection of session tokens. Suspicious usage includes curl/wget commands embedding forged cookies in headers, correlated with abnormal session activity in SaaS or IaaS logs.
```

`DET0171 / AN0486` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: File Access (DC0055), Web Credential Usage (DC0007)

```text
Forged cookies on macOS may show up as abnormal access to Safari/Chrome cookie databases in ~/Library/Cookies, combined with unexpected logon sessions authenticated by those cookies. Unified Logs may show cookie injection events or abnormal access patterns to Keychain when linked to browser authentication flows.
```

`DET0171 / AN0487` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Web Credential Usage (DC0007), Logon Session Creation (DC0067)

```text
Forged cookies in SaaS environments manifest as valid web sessions without matching login activity, MFA enforcement bypass, or cookies reused across multiple devices/IPs. Defenders should look for cookie replay, concurrent sessions from multiple geographies, or session tokens generated by unrecognized apps.
```

### T1606.002 — Forge Web Credentials: SAML Tokens
`DET0148 / AN0418` · Platforms: IaaS, Identity Provider, Office Suite, SaaS, Windows · Log sources: Logon Session Metadata (DC0088), User Account Authentication (DC0002)

```text
Forged SAML tokens can be observed as authentication attempts with valid signatures but missing expected preceding Kerberos or authentication events. Defenders may correlate SAML assertions with absent Event IDs 4769, 1200, or 1202, or tokens issued with abnormal lifetimes, issuers, or claims compared to baseline.
```

`DET0148 / AN0419` · Platforms: IaaS, Identity Provider, Office Suite, SaaS, Windows · Log sources: Web Credential Usage (DC0007), Logon Session Creation (DC0067)

```text
Forged SAML tokens in IaaS environments often manifest as cross-cloud or cross-account authentication without matching STS events. Defenders may see AssumeRole or GetFederationToken API usage without a corresponding SAML assertion log from the trusted IdP.
```

`DET0148 / AN0420` · Platforms: IaaS, Identity Provider, Office Suite, SaaS, Windows · Log sources: Logon Session Creation (DC0067), Web Credential Creation (DC0006)

```text
Forged SAML tokens may be used on Windows systems to authenticate to federated apps without normal Kerberos activity. Defenders may detect anomalous event correlation, where access to SaaS/O365 via SAML occurs without prior TGT requests or user logons.
```

`DET0148 / AN0421` · Platforms: IaaS, Identity Provider, Office Suite, SaaS, Windows · Log sources: Web Credential Usage (DC0007), Logon Session Metadata (DC0088)

```text
Forged SAML tokens can appear as SaaS logins where authentication succeeded without MFA, or where tokens contain claims inconsistent with the user profile. Look for concurrent sessions across different geographies with the same SAML assertion ID.
```

`DET0148 / AN0422` · Platforms: IaaS, Identity Provider, Office Suite, SaaS, Windows · Log sources: Web Credential Usage (DC0007), Logon Session Creation (DC0067)

```text
Forged SAML tokens may be leveraged to access O365 apps such as Outlook or SharePoint. Defenders should monitor for token replay across multiple clients or access attempts to privileged mailboxes without prior interactive login.
```

### T1621 — Multi-Factor Authentication Request Generation
`DET0160 / AN0449` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002), Application Log Content (DC0038)

```text
Monitor for excessive or anomalous MFA push notifications or token requests, especially when login attempts originate from unusual IPs or geolocations and do not correspond to legitimate user-initiated sessions.
```

`DET0160 / AN0450` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Detect abnormal MFA activity within cloud service provider logs, such as repeated generation of MFA challenges for the same user session or mismatched MFA device and login origin.
```

`DET0160 / AN0451` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Detect repeated failed login events followed by MFA challenges triggered in rapid succession, especially if originating from service accounts or anomalous IP addresses.
```

`DET0160 / AN0452` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Monitor PAM and syslog entries for unusual frequency of login attempts that trigger MFA prompts, particularly when MFA challenges do not match expected user behavior.
```

`DET0160 / AN0453` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Detect anomalous OAuth or SSO logins that repeatedly generate MFA challenges, particularly where MFA approvals are denied or timed out by the user.
```

`DET0160 / AN0454` · Platforms: IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Logon Session Metadata (DC0088)

```text
Detect user account logon attempts that trigger multiple MFA challenges through enterprise identity integrations, especially if MFA push requests are generated without successful interactive login.
```

### T1649 — Steal or Forge Authentication Certificates
`DET0240 / AN0671` · Platforms: Identity Provider, Linux, Windows, macOS · Log sources: Active Directory Credential Request (DC0084), Windows Registry Key Access (DC0050)

```text
Monitor for abnormal certificate enrollment and usage activity in Active Directory Certificate Services (AD CS), registry access to certificate storage locations, and unusual process executions that attempt to export or access private keys.
```

`DET0240 / AN0672` · Platforms: Identity Provider, Linux, Windows, macOS · Log sources: File Access (DC0055), Command Execution (DC0064)

```text
Monitor for file access to certificate directories, commands invoking OpenSSL or PKCS#12 utilities to export or modify certificates, and processes accessing sensitive key storage paths.
```

`DET0240 / AN0673` · Platforms: Identity Provider, Linux, Windows, macOS · Log sources: Command Execution (DC0064), File Access (DC0055)

```text
Monitor for security commands and API calls interacting with the Keychain, as well as file access attempts to stored certificates and private keys in ~/Library/Keychains or /Library/Keychains.
```

`DET0240 / AN0674` · Platforms: Identity Provider, Linux, Windows, macOS · Log sources: Active Directory Object Modification (DC0066), Application Log Content (DC0038)

```text
Monitor for abnormal certificate enrollment events in identity platforms, unexpected use of token-signing certificates, and unusual CA configuration modifications.
```


# Discovery (TA0007)

### T1007 — System Service Discovery
`DET0483 / AN1325` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Enumeration of services via native CLI tools (e.g., `sc query`, `tasklist /svc`, `net start`) or API calls via PowerShell and WMI.
```

`DET0483 / AN1326` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Execution of service management commands like `systemctl list-units`, `service --status-all`, or direct reading of `/etc/init.d`.
```

`DET0483 / AN1327` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
Discovery via launchctl commands, or process enumeration using `ps aux | grep com.apple.` to identify daemons and services.
```

### T1010 — Application Window Discovery
`DET0097 / AN0271` · Platforms: Linux, Windows, macOS · Log sources: Process Access (DC0035); Command Execution (DC0064)

```text
Processes using Win32 API calls (e.g., EnumWindows, GetForegroundWindow) or scripting tools (e.g., PowerShell, VBScript) to enumerate open windows. These often appear with reconnaissance or data collection TTPs.
```

`DET0097 / AN0272` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Scripted or binary usage of X11 utilities (e.g., xdotool, wmctrl) or direct /proc/*/window mappings to discover open GUI windows and active desktops.
```

`DET0097 / AN0273` · Platforms: Linux, Windows, macOS · Log sources: OS API Execution (DC0021); Process Creation (DC0032)

```text
Processes that utilize AppleScript, `CGWindowListCopyWindowInfo`, or `NSRunningApplication` APIs to list active application windows and foreground processes.
```

### T1012 — Query Registry
`DET0209 / AN0589` · Platforms: Windows · Log sources: Process Creation (DC0032); Windows Registry Key Modification (DC0063); Command Execution (DC0064)

```text
Registry read access associated with suspicious or non-interactive processes querying system config, installed software, or security settings.
```

### T1016 — System Network Configuration Discovery
`DET0195 / AN0559` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Execution of built-in tools (e.g., ipconfig, route, netsh) or PowerShell/WMI queries to enumerate IP, MAC, interface status, or routing configuration.
```

`DET0195 / AN0560` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Execution of `ifconfig`, `ip a`, or access to `/proc/net/` indicating collection of local interface and route configuration.
```

`DET0195 / AN0561` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Execution of `ifconfig`, `networksetup`, or `system_profiler` to query IP/MAC/interface configuration and status.
```

`DET0195 / AN0562` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Use of `esxcli network` commands (e.g., `esxcli network nic list`, `esxcli network ip interface ipv4 get`) via SSH or hostd to enumerate adapter and IP information.
```

`DET0195 / AN0563` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
CLI-based execution of interface and routing discovery commands (e.g., `show ip interface`, `show arp`, `show route`) over Telnet, SSH, or console.
```

### T1016.001 — System Network Configuration Discovery: Internet Connection Discovery
`DET0357 / AN1015` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064); Network Connection Creation (DC0082)

```text
Execution of utilities (e.g., ping, tracert, Test-NetConnection) or scripted methods to test Internet connectivity by interacting with external IPs/domains.
```

`DET0357 / AN1016` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082)

```text
Execution of ping, traceroute, or curl/wget against public IPs/domains to verify Internet reachability.
```

`DET0357 / AN1017` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Execution of ping, traceroute, or network utility tools to external destinations; may include `scutil` or system_profiler.
```

`DET0357 / AN1018` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Script Execution (DC0029); Process Creation (DC0032)

```text
Execution of `ping`, `vmkping`, or `curl` from shell or through automation jobs/scripts to verify Internet egress.
```

### T1016.002 — System Network Configuration Discovery: Wi-Fi Discovery
`DET0464 / AN1280` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Enumeration of saved Wi-Fi profiles and cleartext password retrieval using `netsh wlan` or API-level access to `wlanAPI.dll`.
```

`DET0464 / AN1281` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055); Process Creation (DC0032)

```text
File access to NetworkManager connection configs and attempts to read PSK credentials from `/etc/NetworkManager/system-connections/*`.
```

`DET0464 / AN1282` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Use of the `security` command or Keychain API to extract known Wi-Fi passwords for target SSIDs.
```

### T1018 — Remote System Discovery
`DET0574 / AN1583` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082)

```text
Execution of network enumeration utilities (e.g., net.exe, ping.exe, tracert.exe) in short succession, often chained with lateral movement tools or system enumeration commands.
```

`DET0574 / AN1584` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082)

```text
Use of bash scripts or interactive shells to issue sequential ping, arp, or traceroute commands to map remote hosts.
```

`DET0574 / AN1585` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); File Access (DC0055)

```text
Execution of built-in or AppleScript-based system enumeration via `arp`, `netstat`, `ping`, and discovery of `/etc/hosts` contents.
```

`DET0574 / AN1586` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
ESXi shell or SSH access issuing `esxcli network diag ping` or viewing routing tables to identify connected hosts.
```

`DET0574 / AN1587` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Execution of discovery commands like `show cdp neighbors`, `show arp`, and other interface-level introspection on Cisco or Juniper devices.
```

### T1033 — System Owner/User Discovery
`DET0093 / AN0254` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Adversary launches built-in system tools (e.g., whoami, query user, net user) or scripts that enumerate user account information via local execution or remote API queries (e.g., WMI, PowerShell).
```

`DET0093 / AN0255` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Adversary runs commands like `whoami`, `id`, `w`, or `cat /etc/passwd` from non-interactive or scripting contexts to enumerate system user details.
```

`DET0093 / AN0256` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
Adversary uses `dscl`, `who`, or environment variables like `$USER` to identify accounts or sessions via Terminal or malicious LaunchAgents.
```

`DET0093 / AN0257` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: OS API Execution (DC0021); Command Execution (DC0064)

```text
Adversary executes CLI commands like `show users`, `show ssh`, or attempts to dump AAA user lists from routers or switches.
```

### T1046 — Network Service Discovery
`DET0376 / AN1057` · Platforms: Containers, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082)

```text
Detects processes performing network enumeration (e.g., port scans, service probing) by correlating process creation, socket connections, and sequential destination IP probing within a time window.
```

`DET0376 / AN1058` · Platforms: Containers, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
Detects use of network scanning utilities or scripts performing rapid connections to multiple services or hosts using auditd and netflow/pcap telemetry.
```

`DET0376 / AN1059` · Platforms: Containers, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Detects Bonjour-based mDNS enumeration or use of system tools (e.g., dns-sd, nmap) to find active services via multicast probing or targeted scans.
```

`DET0376 / AN1060` · Platforms: Containers, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
Detects lateral discovery or container breakout attempts using netcat, curl, or custom binaries probing other services within the same namespace or VPC subnet.
```

### T1049 — System Network Connections Discovery
`DET0320 / AN0903` · Platforms: ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Detects usage of commands or binaries (e.g., netstat, PowerShell Get-NetTCPConnection) and WMI or API calls to enumerate local or remote network connections.
```

`DET0320 / AN0904` · Platforms: ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Detects use of netstat, ss, lsof, or custom shell scripts to list current network connections. Often paired with privilege escalation or staging.
```

`DET0320 / AN0905` · Platforms: ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Detects shell-based enumeration of active connections using `netstat`, `lsof -i`, or AppleScript-based system discovery.
```

`DET0320 / AN0906` · Platforms: ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Detects shell or API usage of `esxcli network ip connection list` or `netstat` to enumerate ESXi host connections.
```

`DET0320 / AN0907` · Platforms: ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); OS API Execution (DC0021)

```text
Detects interactive or automated use of CLI commands like `show ip sockets`, `show tcp brief`, or SNMP queries for active sessions on routers/switches.
```

`DET0320 / AN0908` · Platforms: ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: OS API Execution (DC0021); Network Traffic Content (DC0085)

```text
Detects enumeration of cloud network interfaces, VPCs, subnets, or peer connections using CLI or SDKs (e.g., AWS CLI, Azure CLI, GCloud CLI).
```

### T1057 — Process Discovery
`DET0034 / AN0095` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Process Access (DC0035)

```text
Identifies adversary behavior that launches commands or invokes APIs to enumerate active processes (e.g., tasklist.exe, Get-Process, or CreateToolhelp32Snapshot). Detects execution combined with parent process lineage, network session context, or remote origin.
```

`DET0034 / AN0096` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); File Access (DC0055); Process Access (DC0035)

```text
Detects execution of common process enumeration utilities (e.g., ps, top, htop) or access to /proc with suspicious ancestry. Correlates command usage with interactive shell context and user role.
```

`DET0034 / AN0097` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Process Metadata (DC0034)

```text
Monitors execution of ps, top, or launchctl with unusual parent processes or from terminal scripts. Also detects AppleScript-based process listing or `system_profiler SPApplicationsDataType` misuse.
```

`DET0034 / AN0098` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Process Metadata (DC0034)

```text
Detects process enumeration using `esxcli system process list` or `ps` on ESXi shell or via unauthorized SSH sessions. Correlates with interactive sessions and abnormal user roles.
```

`DET0034 / AN0099` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Process Metadata (DC0034)

```text
Monitors CLI-based execution of `show process` or equivalent on routers/switches. Correlates unusual device access, unauthorized roles, or config mode changes.
```

### T1069 — Permission Groups Discovery
`DET0179 / AN0507` · Platforms: Containers, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Detection of adversary enumeration of domain or local group memberships via native tools such as net.exe, PowerShell, or WMI. This activity may precede lateral movement or privilege escalation.
```

`DET0179 / AN0508` · Platforms: Containers, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Detection of group enumeration using commands like 'id', 'groups', or 'getent group', often followed by privilege escalation or SSH lateral movement.
```

`DET0179 / AN0509` · Platforms: Containers, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Group membership checks via 'dscl', 'dscacheutil', or 'id', typically executed via terminal or automation scripts.
```

### T1069.001 — Permission Groups Discovery: Local Groups
`DET0114 / AN0317` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Detects attempts to enumerate local groups via Net.exe, PowerShell, or native API calls that precede lateral movement or privilege abuse.
```

`DET0114 / AN0318` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Detects enumeration of local groups using common binaries (groups, getent, cat /etc/group) or scripting with suspicious lineage.
```

`DET0114 / AN0319` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Detects use of dscl or id/group commands to enumerate local system groups, often by post-exploitation tools or persistence checks.
```

### T1069.002 — Permission Groups Discovery: Domain Groups
`DET0360 / AN1025` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Detection of domain group enumeration through command-line utilities such as 'net group /domain' or PowerShell cmdlets, followed by suspicious access to API calls or LSASS memory.
```

`DET0360 / AN1026` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064); Network Traffic Content (DC0085)

```text
Behavioral detection of domain group enumeration via ldapsearch or custom scripts leveraging LDAP over the network.
```

`DET0360 / AN1027` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Enumeration of domain groups using dscacheutil or dscl commands, often following initial login or domain trust queries.
```

### T1069.003 — Permission Groups Discovery: Cloud Groups
`DET0251 / AN0695` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Group Enumeration (DC0099)

```text
Detects adversarial use of cloud-native APIs (e.g., AWS IAM, Azure RBAC, GCP Identity) to enumerate cloud group memberships or policy mappings via unauthorized sessions or scripts.
```

`DET0251 / AN0696` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Command Execution (DC0064); Group Metadata (DC0105)

```text
Identifies unauthorized access or enumeration of administrative roles, security groups, or distribution groups via Exchange/SharePoint/Teams APIs or role discovery scripts.
```

`DET0251 / AN0697` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Group Enumeration (DC0099)

```text
Monitors API calls and service-specific logs for enumeration of organizational roles, permissions, and group structure, particularly outside of normal admin behavior baselines.
```

### T1082 — System Information Discovery
`DET0525 / AN1452` · Platforms: ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064); Windows Registry Key Modification (DC0063)

```text
Detection of processes executing system environment inspection operations followed by access to OS configuration APIs or registry locations that expose OS version, architecture, patch level, or hardware characteristics. Defenders observe process execution retrieving system configuration metadata immediately after process startup.
```

`DET0525 / AN1453` · Platforms: ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Execution of system enumeration commands such as `uname`, `df`, `uptime`, `hostname`, `lscpu`, and `cat /etc/os-release` through local terminal or scripts.
```

`DET0525 / AN1454` · Platforms: ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Execution of system info utilities like `systemsetup`, `sw_vers`, `uname`, or `sysctl` by terminal or scripted processes.
```

`DET0525 / AN1455` · Platforms: ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Execution of `esxcli system hostname get`, `esxcli system version get`, or `esxcli hardware` commands through SSH or local shell.
```

`DET0525 / AN1456` · Platforms: ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Instance Enumeration (DC0075)

```text
Use of cloud API calls (e.g., AWS EC2 DescribeInstances, Azure VM Inventory) to enumerate system configurations across assets.
```

`DET0525 / AN1457` · Platforms: ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Execution of `show version`, `show hardware`, or `show system` commands through CLI via SSH or console.
```

### T1083 — File and Directory Discovery
`DET0370 / AN1040` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Execution of file enumeration commands (e.g., 'dir', 'tree') from non-standard processes or unusual user contexts, followed by recursive directory traversal or access to sensitive locations.
```

`DET0370 / AN1041` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); File Access (DC0055)

```text
Use of file enumeration commands (e.g., 'ls', 'find', 'locate') executed by suspicious users or scripts accessing broad file hierarchies or restricted directories.
```

`DET0370 / AN1042` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); File Access (DC0055)

```text
Execution of file or directory discovery commands (e.g., 'ls', 'find') from terminal or script-based tooling, especially outside normal user workflows.
```

`DET0370 / AN1043` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); File Access (DC0055)

```text
Execution of esxcli commands to enumerate datastore, configuration files, or directory structures by unauthorized or remote users.
```

`DET0370 / AN1044` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Execution of file discovery commands (e.g., 'dir', 'show flash', 'nvram:') from CLI interfaces, especially by unauthorized users or from abnormal source IPs.
```

### T1087 — Account Discovery
`DET0587 / AN1612` · Platforms: ESXi, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); Group Enumeration (DC0099)

```text
Detection of processes performing local or domain account enumeration by invoking account directory queries or security APIs followed by structured output of account lists. The defender observes command execution or API invocation patterns that retrieve account information and produce enumeration artifacts shortly afterward.
```

`DET0587 / AN1613` · Platforms: ESXi, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: File Access (DC0055); Process Creation (DC0032)

```text
Enumeration of users and groups through suspicious shell commands or unauthorized access to /etc/passwd or /etc/shadow.
```

`DET0587 / AN1614` · Platforms: ESXi, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); User Account Metadata (DC0013)

```text
Detection of account enumeration through directory service queries or system utilities accessing account metadata stores, followed by structured enumeration output.
```

`DET0587 / AN1615` · Platforms: ESXi, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Cloud Service Enumeration (DC0083)

```text
Detection of enumeration of identity entities through cloud provider APIs where principals retrieve account metadata such as IAM users or roles in rapid succession.
```

`DET0587 / AN1616` · Platforms: ESXi, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Cloud Service Enumeration (DC0083); User Account Metadata (DC0013)

```text
Detection of identity directory enumeration through API calls or administrative queries retrieving multiple account objects within a short interval.
```

`DET0587 / AN1617` · Platforms: ESXi, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Detection of enumeration activity when system processes query ESXi host account configuration or management APIs to retrieve user account listings.
```

`DET0587 / AN1618` · Platforms: ESXi, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: User Account Metadata (DC0013)

```text
Account enumeration via bulk access to user directory features or hidden APIs.
```

`DET0587 / AN1619` · Platforms: ESXi, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Script Execution (DC0029)

```text
Account discovery via VBA macros, COM objects, or embedded scripting.
```

### T1087.001 — Account Discovery: Local Account
`DET0303 / AN0846` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Adversary enumeration of local user accounts using Net.exe, WMI, or PowerShell.
```

`DET0303 / AN0847` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Access (DC0055); Process Creation (DC0032)

```text
Enumeration of local users or groups via file access (/etc/passwd) or commands like id, groups.
```

`DET0303 / AN0848` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Enumeration of macOS local users using dscl, id, dscacheutil, or /etc/passwd access.
```

`DET0303 / AN0849` · Platforms: ESXi, Linux, Windows, macOS · Log sources: User Account Metadata (DC0013); Process Creation (DC0032)

```text
Enumeration of local ESXi accounts using esxcli or vSphere API from unauthorized sessions.
```

### T1087.002 — Account Discovery: Domain Account
`DET0129 / AN0363` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064); Network Traffic Content (DC0085)

```text
Adversary enumeration of domain accounts using net.exe, PowerShell, WMI, or LDAP queries from non-domain controllers or non-admin endpoints.
```

`DET0129 / AN0364` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064); Network Traffic Content (DC0085)

```text
Domain account enumeration using ldapsearch, samba tools (e.g., 'wbinfo -u'), or winbindd lookups.
```

`DET0129 / AN0365` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Domain group and user enumeration via dscl or dscacheutil, or queries to directory services from non-admin endpoints.
```

### T1087.003 — Account Discovery: Email Account
`DET0229 / AN0641` · Platforms: Office Suite, Windows · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
Enumeration of global address lists or email account metadata via PowerShell cmdlets (e.g., Get-GlobalAddressList) or MAPI/RPC from non-admin, non-mailserver systems.
```

`DET0229 / AN0642` · Platforms: Office Suite, Windows · Log sources: User Account Metadata (DC0013); Application Log Content (DC0038); User Account Authentication (DC0002)

```text
Suspicious querying of organization-wide directory data via Google Workspace Directory API or Outlook GAL sync in high volume from abnormal users, service accounts, or unknown device contexts.
```

### T1087.004 — Account Discovery: Cloud Account
`DET0386 / AN1087` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: User Account Metadata (DC0013); User Account Authentication (DC0002); Command Execution (DC0064)

```text
Enumeration of identity roles and users via API calls such as `Get-MsolRoleMember`, `az ad user list`, or Graph API tokens from unauthorized users or automation accounts.
```

`DET0386 / AN1088` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: User Account Authentication (DC0002); User Account Metadata (DC0013)

```text
Use of AWS CLI (`aws iam list-users`, `list-roles`), Azure CLI (`az ad user list`), or GCP CLI (`gcloud iam service-accounts list`) from endpoints or cloud shells where such activity is unexpected.
```

`DET0386 / AN1089` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Command Execution (DC0064); User Account Metadata (DC0013)

```text
Bulk enumeration of cloud user email identities through `Get-Recipient`, `Get-Mailbox`, `Get-User`, or Graph API directory listings by abnormal accounts or suspicious sessions.
```

`DET0386 / AN1090` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: User Account Metadata (DC0013); Application Log Content (DC0038)

```text
Access to organizational directories via Google Workspace Directory API, Slack SCIM, or Okta SCIM by apps or identities outside normal roles.
```

### T1120 — Peripheral Device Discovery
`DET0491 / AN1353` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Process Access (DC0035)

```text
Suspicious enumeration of attached peripherals via WMI, PowerShell, or low-level API calls potentially chained with removable device interactions.
```

`DET0491 / AN1354` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Access (DC0055); Drive Access (DC0054)

```text
Enumeration of USB and other peripheral hardware via udevadm, lshw, or /sys or /proc interfaces in proximity to collection or mounting behavior.
```

`DET0491 / AN1355` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Drive Access (DC0054)

```text
Execution of system utilities like 'system_profiler' and 'ioreg' to enumerate hardware components or USB devices, particularly if followed by clipboard, file, or network activity.
```

### T1124 — System Time Discovery
`DET0151 / AN0430` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016); Process Access (DC0035); File Creation (DC0039); Command Execution (DC0064); OS API Execution (DC0021); Scheduled Job Creation (DC0001); Scheduled Job Metadata (DC0005); Process Metadata (DC0034)

```text
Untrusted or unusual process/script (cmd.exe, powershell.exe, w32tm.exe, net.exe, custom binaries) queries system time/timezone (e.g., w32tm /tz, net time \host, Get-TimeZone, GetTickCount API) and (optionally) is followed within a short window by time-based scheduling or conditional execution (e.g., schtasks /create, at.exe, PowerShell Start-Sleep with large values).
```

`DET0151 / AN0431` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); OS API Execution (DC0021); User Account Authentication (DC0002); Scheduled Job Metadata (DC0005)

```text
A process (often spawned by a shell, interpreter, or malware implant) executes time discovery via commands (date, timedatectl, hwclock, cat /etc/timezone, /proc/uptime) or direct syscalls (time(), clock_gettime) and is (optionally) followed by scheduled task creation/modification (crontab, at) or conditional sleep logic.
```

`DET0151 / AN0432` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Scheduled Job Metadata (DC0005)

```text
Process/script execution of systemsetup -gettimezone, date, ioreg, or API usage (timeIntervalSinceNow, gettimeofday) followed by time-based scheduling (launchd plist modification) or sleep-based execution.
```

`DET0151 / AN0433` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Process Metadata (DC0034); Scheduled Job Metadata (DC0005)

```text
Interactive or remote shell/API invocation of esxcli system clock get or querying time parameters via hostd/vpxa shortly followed by time/ntp configuration checks or scheduled task creation, executed by non-standard accounts or outside maintenance windows.
```

`DET0151 / AN0434` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); File Modification (DC0061)

```text
Non-standard or rare users/locations issue CLI commands like "show clock detail" or "show timezone"; optionally followed by configuration of time/timezone or NTP sources. AAA/TACACS+ accounting and syslog correlate execution to identity, source IP, and privilege level.
```

### T1135 — Network Share Discovery
`DET0182 / AN0513` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); Named Pipe Metadata (DC0048); Command Execution (DC0064); OS API Execution (DC0021)

```text
Process or script enumerates network shares via CLI (net view/net share, PowerShell Get-SmbShare/WMI) or OS APIs (NetShareEnum/ srvsvc.NetShareEnumAll RPC) → bursts of outbound SMB/RPC connections (445/139, \host\IPC$ / srvsvc) to many hosts inside a short window → optional follow-on file listing or copy operations.
```

`DET0182 / AN0514` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); OS API Execution (DC0021)

```text
CLI tools (smbclient -L, smbmap, rpcclient, nmblookup) or custom scripts enumerate SMB shares on many internal hosts → corresponding SMB connections (445/139) captured by Zeek/Netflow within a short window.
```

`DET0182 / AN0515` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064); Network Traffic Flow (DC0078); Network Connection Creation (DC0082)

```text
Use of native/mac tools (sharing -l, smbutil view, mount_smbfs) or scripts to enumerate SMB shares across many hosts, followed by outbound SMB connections observed in PF/Zeek logs.
```

### T1201 — Password Policy Discovery
`DET0161 / AN0455` · Platforms: IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064); Active Directory Object Access (DC0071)

```text
Cause→effect chain: (1) a user or service spawns a shell/PowerShell that queries local/domain password policy via commands/cmdlets (e.g., `net accounts`, `Get-ADDefaultDomainPasswordPolicy`, `secedit /export`); (2) optional directory/LDAP reads from DCs; (3) same principal performs adjacent Discovery or credential-related actions within a short window. Correlate sysmon process creation with PowerShell ScriptBlock and Security logs.
```

`DET0161 / AN0456` · Platforms: IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); User Account Metadata (DC0013); Command Execution (DC0064)

```text
Chain: (1) interactive/non-interactive `chage -l`, `grep`/`cat` of PAM config (e.g., `/etc/pam.d/common-password`, `/etc/security/pwquality.conf`); (2) optional reads of `/etc/login.defs`; (3) same user performs account enumeration or password change attempts shortly after. Use auditd `execve` and file read events plus shell history collection.
```

`DET0161 / AN0457` · Platforms: IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032); User Account Metadata (DC0013)

```text
Chain: (1) execution of `pwpolicy` or MDM/DirectoryService reads of account policies; (2) optional read of `/Library/Preferences/com.apple.loginwindow` or config profiles; (3) follow-on credential probing or lateral movement by same user/session. Use unified logs and process telemetry.
```

`DET0161 / AN0458` · Platforms: IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Metadata (DC0013)

```text
Chain: (1) cloud API calls that fetch tenant/organization password policy (e.g., AWS `GetAccountPasswordPolicy`, GCP/OCI equivalents or IAM settings reads); (2) within a short window, the same principal creates users, rotates creds, or changes auth settings. Use cloud audit logs.
```

`DET0161 / AN0459` · Platforms: IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Metadata (DC0013)

```text
Chain: (1) IdP policy/read operations by a principal (e.g., Microsoft Entra/Graph requests to read password or authentication policies); (2) adjacent risky changes (role assignment, app consent) by same principal. Use IdP audit logs.
```

`DET0161 / AN0460` · Platforms: IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: User Account Metadata (DC0013)

```text
Chain: (1) SaaS admin API or PowerShell remote session reads tenant password/authentication settings (e.g., M365 Unified Audit Log ‘Cmdlet’ with `Get-MsolPasswordPolicy`/`Get-OrganizationConfig` parameters that expose password settings); (2) same session proceeds to mailbox or tenant changes.
```

`DET0161 / AN0461` · Platforms: IaaS, Identity Provider, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Chain: (1) privileged CLI sessions run read-only commands that dump AAA/password policies (e.g., `show aaa`, `show password-policy`); (2) same account changes AAA or user DB shortly after. Use network device AAA/command accounting or syslog.
```

### T1217 — Browser Information Discovery
`DET0013 / AN0037` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Command Execution (DC0064)

```text
Access to browser artifact locations (e.g., Chrome, Edge, Firefox) by processes like PowerShell, cmd.exe, or unknown tools, followed by file reads, decoding, or export operations indicating enumeration of bookmarks, autofill, or history databases.
```

`DET0013 / AN0038` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055); Command Execution (DC0064)

```text
Unauthorized shell or script-based access to browser config or SQLite history files, typically in ~/.config/google-chrome/, ~/.mozilla/, or ~/.var/app folders, indicating enumeration of bookmarks or saved credentials.
```

`DET0013 / AN0039` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055); Process Creation (DC0032)

```text
Scripting or CLI tool access to ~/Library/Application Support/Google/Chrome or ~/Library/Safari bookmarks, cookies, or history databases. Detection relies on unexpected processes accessing or reading from these locations.
```

### T1482 — Domain Trust Discovery
`DET0007 / AN0016` · Platforms: Windows · Log sources: Process Creation (DC0032); Module Load (DC0016); Process Access (DC0035); Command Execution (DC0064); Active Directory Object Access (DC0071)

```text
Adversary uses nltest, PowerShell, or Win32/.NET API to enumerate domain trust relationships (via DSEnumerateDomainTrusts, GetAllTrustRelationships, or LDAP queries), followed by discovery or authentication staging.
```

### T1518 — Software Discovery
`DET0392 / AN1100` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Adversary spawns a process or script to enumerate installed software using WMI, registry, or PowerShell, potentially followed by additional discovery or evasion behavior.
```

`DET0392 / AN1101` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Adversary invokes 'dpkg -l', 'rpm -qa', or other package managers via shell or script to enumerate installed software.
```

`DET0392 / AN1102` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Adversary runs 'system_profiler SPApplicationsDataType' or queries plist files to enumerate software via Terminal or scripts.
```

`DET0392 / AN1103` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Cloud Service Enumeration (DC0083); Command Execution (DC0064)

```text
Adversary uses cloud-native APIs or CLI (e.g., AWS Systems Manager, Azure Resource Graph) to list installed software on cloud workloads.
```

`DET0392 / AN1104` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Command Execution (DC0064); Application Log Content (DC0038)

```text
Adversary uses 'esxcli software vib list' to enumerate installed VIBs, drivers, and modules.
```

### T1518.001 — Software Discovery: Security Software Discovery
`DET0016 / AN0048` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016)

```text
Adversary executes commands to enumerate installed antivirus, EDR, or firewall agents using WMI, registry queries, and built-in tools (e.g., tasklist, netsh, sc query). Correlated with elevated process privileges or scripting engine usage.
```

`DET0016 / AN0049` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Adversary runs discovery commands such as `ps aux`, `systemctl status`, or `cat /etc/init.d/` to enumerate security software or services. Often occurs alongside privilege escalation or bash script execution.
```

`DET0016 / AN0050` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
Adversary attempts to detect monitoring agents such as Little Snitch, KnockKnock, or other system daemons via process listing (`ps -e`), application folder checks, and system extension listing.
```

### T1518.002 — Software Discovery: Backup Software Discovery
`DET0088 / AN0240` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Windows Registry Key Modification (DC0063); File Creation (DC0039)

```text
Defender observes execution of commands like `tasklist`, `sc query`, `reg query`, or PowerShell WMI/Registry queries targeting known backup products (e.g., Veeam, Acronis, CrashPlan). Behavior often includes parent-child lineage involving PowerShell or cmd.exe with discovery syntax, and enumeration of services, directories, or registry paths tied to backup software.
```

`DET0088 / AN0241` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Access (DC0055)

```text
Defender observes use of CLI tools (`find`, `grep`, `ls`, `dpkg`, `rpm`, `systemctl`, `ps aux`) to discover backup agents or config files (e.g., rsnapshot, duplicity, veeam). This often includes command lines that recursively search `/etc/`, `/opt/`, or `/var/` directories for keywords like `backup`, and parent-child relationships involving shell or Python scripts.
```

`DET0088 / AN0242` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Access (DC0055)

```text
Defender detects execution of `mdfind`, `launchctl`, or GUI-based enumeration (e.g., `/Applications/Time Machine.app`) along with command-line usage of `find`, `grep`, or `system_profiler` to identify installed backup tools like Time Machine, Carbon Copy Cloner, or Backblaze. Often triggered from Terminal sessions or within post-exploitation scripts.
```

### T1526 — Cloud Service Discovery
`DET0402 / AN1127` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Cloud Service Enumeration (DC0083); User Account Metadata (DC0013)

```text
Unusual enumeration of services and resources through cloud APIs such as AWS CLI `describe-*`, Azure Resource Manager queries, or GCP project listings. Defender perspective includes anomalous API calls, unexpected volume of service enumeration, and correlation of discovery with recently compromised sessions.
```

`DET0402 / AN1128` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Cloud Service Enumeration (DC0083); Logon Session Creation (DC0067)

```text
Enumeration of directories, applications, or service principals through APIs such as Microsoft Graph or Okta API. Defender perspective includes unexpected listing of users, roles, applications, and abnormal access to identity management endpoints.
```

`DET0402 / AN1129` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Cloud Service Enumeration (DC0083); Logon Session Creation (DC0067)

```text
Discovery of SaaS services connected to productivity platforms (e.g., Microsoft 365, Google Workspace). Defender perspective includes unexpected enumeration of enabled services, API integrations, or OAuth applications tied to user accounts.
```

`DET0402 / AN1130` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Cloud Service Enumeration (DC0083); Logon Session Creation (DC0067)

```text
Discovery of connected SaaS applications, APIs, or configurations within platforms like Salesforce, Slack, or Zoom. Defender perspective includes enumeration of available integrations, abnormal querying of service metadata, and follow-on attempts to exploit or persist via discovered services.
```

### T1538 — Cloud Service Dashboard
`DET0291 / AN0808` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Logon Session Creation (DC0067); Cloud Storage Metadata (DC0027)

```text
Detects web console login events followed by read-only or metadata retrieval activity from GUI sources (e.g., browser session, mobile client) rather than API/CLI sources. Correlates across CloudTrail, IAM identity logs, and user-agent context.
```

`DET0291 / AN0809` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: User Account Authentication (DC0002); Logon Session Creation (DC0067); Application Log Content (DC0038)

```text
Detects successful login to cloud identity portals (e.g., Okta, Azure AD, Google Identity) from atypical geolocations, devices, or user agents immediately followed by dashboard/portal navigation to sensitive pages such as user or app configuration.
```

`DET0291 / AN0810` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: User Account Authentication (DC0002); Logon Session Creation (DC0067); Application Log Content (DC0038)

```text
Detects login to admin consoles (e.g., Microsoft 365 Admin Center) from unrecognized users, devices, or geolocations followed by non-API data review or configuration read actions that suggest GUI dashboard use.
```

`DET0291 / AN0811` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Logon Session Creation (DC0067); User Account Authentication (DC0002); Application Log Content (DC0038)

```text
Detects SaaS web login followed by dashboard or web GUI page views from unfamiliar locations, devices, or access patterns. Identifies use of sensitive reporting or configuration consoles accessed from high-risk accounts.
```

### T1580 — Cloud Infrastructure Discovery
`DET0169 / AN0481` · Platforms: IaaS · Log sources: Instance Metadata (DC0086); Cloud Storage Enumeration (DC0017); Instance Enumeration (DC0075)

```text
Defenders should monitor for suspicious enumeration of cloud infrastructure components via APIs or CLI tools. Observable behaviors include repeated listing or description operations for compute instances, snapshots, storage buckets, and volumes. From a defender’s perspective, risky activity is often identified by new or untrusted identities making discovery calls (e.g., DescribeInstances, ListBuckets, az vm list, gcloud compute instances list), enumeration from unusual geolocations or IPs, or rapid multi-service discovery in sequence. Correlating discovery API usage with later snapshot creation or instance modification provides further context of adversary behavior.
```

### T1613 — Container and Resource Discovery
`DET0490 / AN1352` · Platforms: Containers · Log sources: Pod Enumeration (DC0037); Container Enumeration (DC0091)

```text
Detection of adversary attempts to enumerate containers, pods, nodes, and related resources within containerized environments. Defenders may observe anomalous API calls to Docker or Kubernetes (e.g., 'docker ps', 'kubectl get pods', 'kubectl get nodes'), unusual account activity against the Kubernetes dashboard, or unexpected queries against container metadata endpoints. These events should be correlated with user context and network activity to reveal resource discovery attempts.
```

### T1614 — System Location Discovery
`DET0043 / AN0119` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); OS API Execution (DC0021)

```text
Unusual process or API usage attempting to query system locale, timezone, or keyboard layout (e.g., calls to GetLocaleInfoW, GetTimeZoneInformation). Detection can be enhanced by correlating with processes not typically associated with system configuration queries, such as unknown binaries or scripts.
```

`DET0043 / AN0120` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
Detection of commands accessing locale, timezone, or language settings such as 'locale', 'timedatectl', or parsing /etc/timezone. Anomalous execution by unusual users or automation scripts should be flagged.
```

`DET0043 / AN0121` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
Detection of system calls or commands accessing system locale (e.g., 'defaults read -g AppleLocale', 'systemsetup -gettimezone'). Correlate with unusual parent processes or execution contexts.
```

`DET0043 / AN0122` · Platforms: IaaS, Linux, Windows, macOS · Log sources: OS API Execution (DC0021); Network Traffic Content (DC0085)

```text
Detection of queries to instance metadata services (e.g., AWS IMDS, Azure Metadata Service) for availability zone, region, or network geolocation details. Correlation with non-management accounts or non-standard workloads may indicate adversary reconnaissance.
```

### T1614.001 — System Location Discovery: System Language Discovery
`DET0565 / AN1561` · Platforms: Linux, Windows, macOS · Log sources: Windows Registry Key Access (DC0050); Process Creation (DC0032); OS API Execution (DC0021)

```text
Registry access to system language keys (e.g., HKLM\SYSTEM\CurrentControlSet\Control\Nls\Language) or suspicious processes invoking locale-related APIs (e.g., GetUserDefaultUILanguage, GetSystemDefaultUILanguage, GetKeyboardLayoutList). Defender visibility focuses on anomalous or non-standard processes issuing these queries, especially when run by unknown binaries or scripts.
```

`DET0565 / AN1562` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
Processes executing commands to query system locale and language settings, such as 'locale', 'echo $LANG', or parsing environment variables. Suspicious activity is indicated by these commands being run by unusual users, automation scripts, or non-administrative processes.
```

`DET0565 / AN1563` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032)

```text
Execution of commands to query system locale and language settings, such as 'defaults read -g AppleLocale' or 'systemsetup -gettimezone'. Unusual parent processes or execution contexts of these commands may indicate adversarial discovery.
```

### T1615 — Group Policy Discovery
`DET0055 / AN0152` · Platforms: Windows · Log sources: Active Directory Object Access (DC0071); Process Creation (DC0032); Command Execution (DC0064); Network Traffic Content (DC0085)

```text
Detection of adversary attempts to enumerate Group Policy settings through suspicious command execution (gpresult), PowerShell enumeration (Get-DomainGPO, Get-DomainGPOLocalGroup), and abnormal LDAP queries targeting groupPolicyContainer objects. Defenders observe unusual process lineage, script execution, or LDAP filter activity against domain controllers.
```

### T1619 — Cloud Storage Object Discovery
`DET0578 / AN1594` · Platforms: IaaS · Log sources: Cloud Storage Enumeration (DC0017); Cloud Storage Access (DC0025)

```text
Detection of suspicious enumeration of cloud storage objects via API calls such as AWS S3 ListObjectsV2, Azure List Blobs, or GCP ListObjects. Correlate access with account role, user context, and prior authentication activity to identify anomalous usage patterns (e.g., unusual account, unexpected regions, or large-scale enumeration in short time windows).
```

### T1652 — Device Driver Discovery
`DET0579 / AN1595` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Windows Registry Key Modification (DC0063)

```text
Monitor for suspicious usage of driver enumeration utilities (driverquery.exe) or API calls such as EnumDeviceDrivers(). Registry queries against HKLM\SYSTEM\CurrentControlSet\Services and HardwareProfiles that are abnormal may also indicate attempts to discover installed drivers and services. Correlate command execution, process creation, and registry access to build a behavioral chain of driver discovery.
```

`DET0579 / AN1596` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Access (DC0055)

```text
Detect attempts to enumerate kernel modules through lsmod, modinfo, or inspection of /proc/modules and /dev entries. Focus on unusual execution contexts such as unprivileged users or processes outside expected administrative workflows.
```

`DET0579 / AN1597` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Access (DC0055)

```text
Detect loading or inspection of kernel extensions (kextstat, kextfind) and file access to /System/Library/Extensions/. Monitor unexpected usage of these utilities by non-administrative users or scripts.
```

### T1654 — Log Enumeration
`DET0255 / AN0705` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Access (DC0055)

```text
Monitor for use of native utilities such as wevtutil.exe or PowerShell cmdlets (Get-WinEvent, Get-EventLog) to enumerate or export logs. Unusual access to security or system event channels, especially by non-administrative users or processes, should be correlated with subsequent file export or network transfer activity.
```

`DET0255 / AN0706` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Access (DC0055)

```text
Monitor for suspicious use of commands such as cat, less, grep, or journalctl accessing /var/log/ files. Abnormal enumeration of authentication logs (auth.log, secure) or bulk access to multiple logs in short time windows should be flagged.
```

`DET0255 / AN0707` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Access (DC0055)

```text
Detect abnormal access to unified logs via log show or fs_usage targeting system log files. Monitor for execution of shell utilities (cat, grep) against /var/log/system.log and for plist modifications enabling verbose logging.
```

`DET0255 / AN0708` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Access (DC0055)

```text
Monitor for cloud API calls that export or collect guest or system logs. Abnormal use of Azure VM Agent’s CollectGuestLogs.exe or AWS CloudWatch GetLogEvents across multiple instances should be correlated with lateral movement or data staging.
```

`DET0255 / AN0709` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Access (DC0055)

```text
Monitor ESXi shell or API access to host logs under /var/log/. Abnormal enumeration of vmkernel.log, hostd.log, or vpxa.log by unauthorized accounts should be flagged.
```

### T1673 — Virtual Machine Discovery
`DET0199 / AN0572` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Monitor for execution of hypervisor management commands such as `esxcli vm process list` or `vim-cmd vmsvc/getallvms` that enumerate virtual machines. Defenders observe unexpected users issuing VM listing commands outside normal administrative workflows.
```

`DET0199 / AN0573` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Detects attempts to enumerate VMs via hypervisor tools like `virsh`, `VBoxManage`, or `qemu-img`. Defender correlates suspicious command invocations with parent process lineage and unexpected users.
```

`DET0199 / AN0574` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Detects enumeration of VMs using PowerShell (`Get-VM`), VMware Workstation (`vmrun.exe`), or Hyper-V (`VBoxManage.exe`). Defender observes suspicious command lines executed by unexpected users or outside normal administrative sessions.
```

`DET0199 / AN0575` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Detects VM enumeration attempts using virtualization utilities such as VirtualBox (`VBoxManage`) or Parallels CLI. Defender observes abnormal invocation of VM listing commands correlated with non-admin users or unusual parent processes.
```

### T1680 — Local Storage Discovery
`DET0188 / AN0536` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Drive enumeration using PowerShell (`Get-PSDrive`), `wmic logicaldisk`, or Win32 API indicative of local volume enumeration by non-admin users or executed outside of baseline system inventory scripts.
```

`DET0188 / AN0537` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Abnormal use of `lsblk`, `fdisk -l`, `lshw -class disk`, or `parted` by non-admin users or within non-interactive shells suggests suspicious disk enumeration activity.
```

`DET0188 / AN0538` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Command Execution (DC0064)

```text
Disk enumeration via `diskutil list` or `system_profiler SPStorageDataType` run outside of user login or not associated with system inventory tools
```

`DET0188 / AN0539` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); User Account Authentication (DC0002)

```text
Use of `esxcli storage` or `vim-cmd vmsvc/getallvms` by unusual sessions or through interactive shells unrelated to administrative maintenance tasks.
```


# Lateral Movement (TA0008)

### T1021 — Remote Services
`DET0269 / AN0750` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Logon Session Creation (DC0067); Process Creation (DC0032); Network Connection Creation (DC0082)

```text
Logon via RDP or WMI by a user account followed by uncommon command execution, file manipulation, or lateral network connections.
```

`DET0269 / AN0751` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Logon Session Creation (DC0067); Command Execution (DC0064)

```text
SSH session from new source IP followed by interactive shell or privilege escalation (e.g., sudo, su) and outbound lateral connection.
```

`DET0269 / AN0752` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Logon Session Creation (DC0067); Process Creation (DC0032)

```text
Remote login via ARD or SSH followed by screensharingd process activity or modification of TCC-protected files.
```

`DET0269 / AN0753` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Logon Session Creation (DC0067); Network Connection Creation (DC0082)

```text
Use of cloud-based bastion or VM console session followed by commands that initiate outbound SSH or RDP sessions from the cloud instance to other environments.
```

`DET0269 / AN0754` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Logon Session Creation (DC0067); Command Execution (DC0064)

```text
vSphere API logins (vimService) or SSH to ESXi host followed by unauthorized shell commands or lateral remote logins from the ESXi host.
```

### T1021.001 — Remote Services: Remote Desktop Protocol
`DET0327 / AN0931` · Platforms: Windows · Log sources: Logon Session Creation (DC0067); Logon Session Metadata (DC0088); Network Connection Creation (DC0082); Process Creation (DC0032)

```text
Remote Desktop (RDP) logon by a user followed by unusual process execution, file access, or lateral movement activity within a short timeframe.
```

### T1021.002 — Remote Services: SMB/Windows Admin Shares
`DET0530 / AN1468` · Platforms: Windows · Log sources: Logon Session Creation (DC0067); Network Connection Creation (DC0082); Process Creation (DC0032)

```text
An SMB-based remote file share access followed by lateral movement actions such as remote service creation, task scheduling, or suspicious process execution on the target host using ADMIN$ or C$ shares.
```

### T1021.003 — Remote Services: Distributed Component Object Model
`DET0285 / AN0791` · Platforms: Windows · Log sources: Logon Session Creation (DC0067); Network Connection Creation (DC0082); Process Creation (DC0032); Module Load (DC0016)

```text
A remote DCOM invocation by a privileged account using RPC (port 135), followed by abnormal process instantiation or module loading on the remote system indicative of code execution.
```

### T1021.004 — Remote Services: SSH
`DET0596 / AN1638` · Platforms: ESXi, Linux, macOS · Log sources: Process Creation (DC0032); Logon Session Creation (DC0067); Network Traffic Flow (DC0078)

```text
SSH login from a remote system (via sshd), followed by user context execution of suspicious binaries or privilege escalation behavior.
```

`DET0596 / AN1639` · Platforms: ESXi, Linux, macOS · Log sources: Logon Session Metadata (DC0088); Network Traffic Content (DC0085); Process Creation (DC0032)

```text
SSH login detected via Unified Logs, followed by unusual process execution, especially outside normal user behavior patterns.
```

`DET0596 / AN1640` · Platforms: ESXi, Linux, macOS · Log sources: Logon Session Metadata (DC0088); Command Execution (DC0064); Network Traffic Flow (DC0078)

```text
SSH login via hostd or /var/log/auth.log, followed by CLI access to host shell or file manipulation in restricted areas.
```

### T1021.005 — Remote Services: VNC
`DET0178 / AN0504` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Logon Session Creation (DC0067); Network Traffic Flow (DC0078)

```text
Detection of VNC service or executable starting unexpectedly, followed by user session creation and interactive desktop activity (mouse/keyboard simulation).
```

`DET0178 / AN0505` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Logon Session Metadata (DC0088); Network Traffic Flow (DC0078)

```text
Spawning of VNC-related processes (e.g., x11vnc, vncserver) coupled with authentication logs and port listening behavior on TCP 5900.
```

`DET0178 / AN0506` · Platforms: Linux, Windows, macOS · Log sources: Logon Session Creation (DC0067); Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
Detection of VNC-based remote control via screensharingd activity in Unified Logs along with concurrent remote login activity or suspicious user interaction.
```

### T1021.006 — Remote Services: Windows Remote Management
`DET0477 / AN1313` · Platforms: Windows · Log sources: Logon Session Creation (DC0067); Process Creation (DC0032); Service Metadata (DC0041); Network Traffic Flow (DC0078)

```text
Adversaries using WinRM to remotely execute commands, launch child processes, or access WMI. The detection chain includes service use, network activity, remote session logon, and process creation within a short temporal window.
```

### T1021.007 — Remote Services: Cloud Services
`DET0008 / AN0017` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Logon Session Creation (DC0067); Command Execution (DC0064)

```text
Cloud login from atypical geolocation or user-agent string, followed by resource enumeration or infrastructure manipulation using cloud CLI/API
```

`DET0008 / AN0018` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Logon Session Creation (DC0067)

```text
Federated login using SSO or OAuth grant to cloud control plane, followed by directory or permissions enumeration
```

`DET0008 / AN0019` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: File Access (DC0055); Logon Session Creation (DC0067)

```text
Login to M365 or Google Workspace from CLI tools or unexpected source IPs, followed by mailbox or document access
```

`DET0008 / AN0020` · Platforms: IaaS, Identity Provider, Office Suite, SaaS · Log sources: Logon Session Creation (DC0067)

```text
Remote access to third-party SaaS with OAuth or API tokens post-initial compromise, followed by sensitive data access or configuration changes
```

### T1021.008 — Remote Services: Direct Cloud VM Connections
`DET0211 / AN0594` · Platforms: IaaS · Log sources: Logon Session Creation (DC0067); Process Creation (DC0032)

```text
Direct login to cloud-hosted virtual machines via cloud-native access methods (e.g., EC2 Instance Connect, Azure Serial Console, SSM), followed by command execution or privilege escalation on the VM
```

### T1080 — Taint Shared Content
`DET0471 / AN1298` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: File Creation (DC0039); Network Share Access (DC0102)

```text
Detects adversary tampering of shared directories via file drops (e.g., malicious LNK, EXE, VBS) followed by user execution or suspicious network activity.
```

`DET0471 / AN1299` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: File Modification (DC0061); Network Share Access (DC0102)

```text
Detects script or binary modification within shared NFS/SMB directories followed by process execution from those paths.
```

`DET0471 / AN1300` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: File Creation (DC0039); File Modification (DC0061)

```text
Detects modification of shared network folders via .app bundles or scripting files with hidden extensions (e.g., double extensions like docx.app).
```

`DET0471 / AN1301` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: File Creation (DC0039); Network Share Access (DC0102)

```text
Detects upload of malicious or unusual file types into cloud-shared folders, followed by user downloads or interactions.
```

`DET0471 / AN1302` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: File Modification (DC0061)

```text
Detects embedded macros or scripts added to shared documents or use of external references to execute code.
```

### T1210 — Exploitation of Remote Services
`DET0118 / AN0327` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Application Log Content (DC0038); Process Creation (DC0032); Network Connection Creation (DC0082); Module Load (DC0016); Process Access (DC0035); File Creation (DC0039); Network Traffic Content (DC0085)

```text
Correlates inbound network access to remote service ports (e.g., SMB/RPC 445/135, RDP 3389, WinRM 5985/5986) with near-time instability in the target service (crash, abnormal restart), suspicious child process creation under the service, and post-access lateral-movement behaviors. The chain indicates likely exploitation rather than normal administration.
```

`DET0118 / AN0328` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Application Log Content (DC0038); Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Links inbound network access to SSHD/SMB/NFS/Databases or custom daemons with subsequent daemon crash/restart, core dump, or spawning of shells/reverse shells from the service context, indicating remote exploitation.
```

`DET0118 / AN0329` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Application Log Content (DC0038); Network Traffic Content (DC0085)

```text
Detects exploitation targeting ESXi/vCenter by correlating attempts to reach known exploitable endpoints (OpenSLP 427, CIM 5989, Hostd/Vpxa HTTPS 443, ESXi SOAP) with vmkernel/hostd crashes, unexpected hostd/vpxa restarts, or new reverse/outbound connections from ESXi host/vCenter to internal assets.
```

`DET0118 / AN0330` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Application Log Content (DC0038); Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Ties inbound access to exposed services (ARD/VNC 5900, SSH 22, ScreenSharing, web services) with process crashes in unified logs and abnormal child processes spawned under those services (e.g., bash, curl) to indicate exploitation.
```

### T1534 — Internal Spearphishing
`DET0054 / AN0147` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Logon Session Creation (DC0067); User Account Authentication (DC0002); Logon Session Metadata (DC0088); Application Log Content (DC0038); Process Creation (DC0032)

```text
Sequence of internal email sent from a recently compromised user account (preceded by abnormal logon or device activity), with attachments or links leading to execution or credential harvesting. Defender observes: internal mail delivery to peers with high entropy attachments, followed by click events, process initiation, or credential prompts.
```

`DET0054 / AN0148` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); Application Log Content (DC0038); Network Traffic Content (DC0085)

```text
Delivery of suspicious internal communication (e.g., Thunderbird, Evolution) using compromised internal accounts. Sequence of: unexpected user activity + mail transfer logs + download or execution of attachments.
```

`DET0054 / AN0149` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Abnormal Apple Mail use, including internal email relays followed by file execution or script events (e.g., attachments launched via Preview, terminal triggered from Mail.app)
```

`DET0054 / AN0150` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Internal spearphishing via SaaS applications (e.g., Slack, Teams, Gmail): message sent from compromised user with attachment or URL, followed by click and credential access behavior.
```

`DET0054 / AN0151` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038); Command Execution (DC0064)

```text
Outlook or Word used to forward suspicious internal attachments with macro content. Defender observes attachment forwarding, auto-opening behaviors, or macro prompt interactions.
```

### T1550 — Use Alternate Authentication Material
`DET0338 / AN0954` · Platforms: Containers, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows · Log sources: Logon Session Creation (DC0067); Process Creation (DC0032)

```text
Use of stolen Kerberos tickets or token impersonation resulting in logon sessions from accounts without expected interactive logon events.
```

`DET0338 / AN0955` · Platforms: Containers, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows · Log sources: User Account Authentication (DC0002); Logon Session Creation (DC0067)

```text
Access tokens or SSH keys used without corresponding login shell or PAM module activity, particularly for remote execution.
```

`DET0338 / AN0956` · Platforms: Containers, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows · Log sources: Web Credential Usage (DC0007); User Account Authentication (DC0002)

```text
Token replay or impersonation in federated logins without interactive browser session or MFA prompts.
```

`DET0338 / AN0957` · Platforms: Containers, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows · Log sources: Web Credential Usage (DC0007); User Account Authentication (DC0002)

```text
Unusual reuse of OAuth access tokens from different geographic regions, without full login events.
```

`DET0338 / AN0958` · Platforms: Containers, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows · Log sources: Application Log Content (DC0038); User Account Metadata (DC0013)

```text
Container process uses mounted cloud credentials or token cache to authenticate without known orchestration.
```

`DET0338 / AN0959` · Platforms: Containers, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows · Log sources: Web Credential Usage (DC0007)

```text
Access token reuse to connect to SharePoint or Outlook APIs without interactive user context.
```

`DET0338 / AN0960` · Platforms: Containers, IaaS, Identity Provider, Linux, Office Suite, SaaS, Windows · Log sources: Web Credential Usage (DC0007); User Account Metadata (DC0013)

```text
Use of instance metadata tokens across instances or misuse of short-lived tokens issued for different roles.
```

### T1550.001 — Use Alternate Authentication Material: Application Access Token
`DET0185 / AN0526` · Platforms: Containers, IaaS, Identity Provider, Office Suite, SaaS · Log sources: Web Credential Usage (DC0007); User Account Authentication (DC0002)

```text
Use of AWS STS or GCP IAM APIs to request temporary tokens or federation sessions inconsistent with normal account activity, including from unexpected principals or regions.
```

`DET0185 / AN0527` · Platforms: Containers, IaaS, Identity Provider, Office Suite, SaaS · Log sources: Web Credential Usage (DC0007); User Account Authentication (DC0002)

```text
OAuth or SAML access tokens reused across multiple sessions or clients without corresponding MFA or login activity.
```

`DET0185 / AN0528` · Platforms: Containers, IaaS, Identity Provider, Office Suite, SaaS · Log sources: Web Credential Usage (DC0007); User Account Authentication (DC0002)

```text
Application access tokens used to call APIs (e.g., Google Workspace, Salesforce) without interactive logins, often with unusual scopes or elevated permissions.
```

`DET0185 / AN0529` · Platforms: Containers, IaaS, Identity Provider, Office Suite, SaaS · Log sources: Web Credential Usage (DC0007)

```text
OAuth token usage for Exchange Online or SharePoint API access without preceding login or from unauthorized clients.
```

`DET0185 / AN0530` · Platforms: Containers, IaaS, Identity Provider, Office Suite, SaaS · Log sources: Web Credential Usage (DC0007); User Account Authentication (DC0002)

```text
Compromised service account tokens mounted inside containers and reused for external API calls or lateral movement across services.
```

### T1550.002 — Use Alternate Authentication Material: Pass the Hash
`DET0409 / AN1144` · Platforms: Windows · Log sources: Logon Session Creation (DC0067); Active Directory Credential Request (DC0084); Network Connection Creation (DC0082); Process Creation (DC0032)

```text
Detects anomalous NTLM LogonType 3 authentications that occur without accompanying domain logon events, especially from lateral systems or involving built-in administrative tools. Monitors for mismatches between source user context and system being accessed. Correlates LogonSession creation, NTLM authentications, and process/service initiation to identify suspicious use of stolen password hashes for remote access or service logon without password entry. Detects overpass-the-hash by combining Kerberos ticket issuance with NTLM-based lateral movement.
```

### T1550.003 — Use Alternate Authentication Material: Pass the Ticket
`DET0352 / AN1000` · Platforms: Windows · Log sources: User Account Authentication (DC0002); Active Directory Credential Request (DC0084); Logon Session Creation (DC0067); Process Access (DC0035); Module Load (DC0016)

```text
Detects unauthorized Kerberos ticket injection by correlating service ticket (TGS - 4769) requests with absent corresponding account logons (4624) and prior Ticket Granting Ticket (TGT - 4768) activity. Highlights anomalous service ticket generation chains involving unexpected users, hosts, or times, and suspicious injection of tickets via mimikatz-like tooling into LSASS memory. Behavior also includes network lateral movement using Kerberos authentication absent expected interactive logon patterns.
```

### T1550.004 — Use Alternate Authentication Material: Web Session Cookie
`DET0074 / AN0201` · Platforms: IaaS, Office Suite, SaaS · Log sources: Web Credential Usage (DC0007); Logon Session Creation (DC0067)

```text
Anomalous access to cloud web applications using session tokens without corresponding MFA/credential validation, often from unusual locations or device fingerprints.
```

`DET0074 / AN0202` · Platforms: IaaS, Office Suite, SaaS · Log sources: Web Credential Usage (DC0007); User Account Authentication (DC0002)

```text
Session cookie reuse on unmanaged browsers, devices, or client types deviating from user baseline (e.g., switching from Chrome to curl).
```

`DET0074 / AN0203` · Platforms: IaaS, Office Suite, SaaS · Log sources: Logon Session Creation (DC0067)

```text
Web session tokens reused in native Office apps (e.g., Outlook, Teams) without associated token refresh or login behavior on the endpoint.
```

### T1563 — Remote Service Session Hijacking
`DET0079 / AN0216` · Platforms: Linux, Windows, macOS · Log sources: Logon Session Creation (DC0067); Process Creation (DC0032); Network Connection Creation (DC0082)

```text
Detection of anomalous RDP or remote service session activity where a logon session is hijacked rather than newly created. Indicators include mismatched user credentials vs. active session tokens, service session takeovers without corresponding successful logon events, or RDP shadowing activity without user consent.
```

`DET0079 / AN0217` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); Logon Session Creation (DC0067); Network Traffic Flow (DC0078)

```text
Detection of SSH/Telnet session hijacking via discrepancies between authentication logs and active session tables. Adversary behavior includes reusing or stealing active PTY sessions, attaching to screen/tmux, or issuing commands without corresponding login events.
```

`DET0079 / AN0218` · Platforms: Linux, Windows, macOS · Log sources: Logon Session Creation (DC0067); Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Detection of hijacked VNC or SSH sessions on macOS where adversaries take over an existing session rather than authenticating directly. Indicators include process execution from active sessions without new logon events, manipulation of TTY sessions, or anomalous network activity tied to dormant sessions.
```

### T1563.001 — Remote Service Session Hijacking: SSH Hijacking
`DET0256 / AN0710` · Platforms: Linux, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032); Logon Session Creation (DC0067)

```text
Suspicious reuse of SSH agent sockets across multiple users or processes, anomalous access to ~/.ssh/ or /tmp/ssh-* sockets, and abnormal patterns of lateral movement via SSH without new authentication events. Defender view: detect when one process accesses another user's SSH agent or when an existing SSH connection is used to pivot unexpectedly.
```

`DET0256 / AN0711` · Platforms: Linux, macOS · Log sources: Process Metadata (DC0034); Process Creation (DC0032); Logon Session Creation (DC0067)

```text
Unusual access to SSH agent sockets in /tmp/ or /private/tmp, process access to another user’s $SSH_AUTH_SOCK, and lateral SSH activity without corresponding login events. Defender view: correlation of socket access with anomalous network flows to internal systems.
```

### T1563.002 — Remote Service Session Hijacking: RDP Hijacking
`DET0588 / AN1620` · Platforms: Windows · Log sources: Logon Session Creation (DC0067); Process Creation (DC0032); Network Connection Creation (DC0082); Service Creation (DC0060)

```text
Detection of suspicious use of tscon.exe or equivalent methods to hijack legitimate RDP sessions. Defenders can observe anomalies such as session reassignments without corresponding authentication, processes spawned in the context of hijacked sessions, or unusual RDP network traffic flows that deviate from expected baselines.
```

### T1570 — Lateral Tool Transfer
`DET0183 / AN0516` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Share Access (DC0102); File Creation (DC0039); Process Creation (DC0032)

```text
Correlate suspicious file transfers over SMB or Admin$ shares with process creation events (e.g., cmd.exe, powershell.exe, certutil.exe) that do not align with normal administrative behavior. Detect remote file writes followed by execution of transferred binaries.
```

`DET0183 / AN0517` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Creation (DC0039)

```text
Monitor scp, rsync, curl, sftp, or ftp processes initiating transfers to internal systems combined with file creation events in unusual directories. Correlate transfer activity with subsequent execution of those binaries.
```

`DET0183 / AN0518` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Detect anomalous use of scp, rsync, curl, or third-party sync apps transferring executables into user directories. Correlate new file creation with immediate execution events.
```

`DET0183 / AN0519` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Metadata (DC0059); Command Execution (DC0064)

```text
Identify lateral transfer via datastore file uploads or internal scp/ssh sessions that result in new VMX/VMDK or script files. Correlate transfer with VM execution or datastore modification.
```


# Collection (TA0009)

### T1005 — Data from Local System
`DET0380 / AN1070` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Adversaries collecting local files via PowerShell, WMI, or direct file API calls often include recursive file listings, targeted file reads, and temporary file staging.
```

`DET0380 / AN1071` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: File Access (DC0055); Process Creation (DC0032)

```text
Adversaries using bash scripts or tools to recursively enumerate user home directories, config files, or SSH keys.
```

`DET0380 / AN1072` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); File Access (DC0055)

```text
Adversary use of bash/zsh or AppleScript to locate files and exfil targets like user keychains or documents.
```

`DET0380 / AN1073` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Collection of device configuration via CLI commands (e.g., `show running-config`, `copy flash`, `more`), often followed by TFTP/SCP transfers.
```

`DET0380 / AN1074` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: File Access (DC0055); Command Execution (DC0064)

```text
Adversaries accessing datastore or configuration files via `vim-cmd`, `esxcli`, or SCP to extract logs, VMs, or host configurations.
```

### T1025 — Data from Removable Media
`DET0511 / AN1410` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055); Drive Creation (DC0042); Process Creation (DC0032)

```text
Adversary mounts a USB device and begins enumerating, copying, or compressing files using scripting engines, cmd, or remote access tools.
```

`DET0511 / AN1411` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055); Drive Creation (DC0042); Process Creation (DC0032)

```text
Adversary mounts external drive to /media or /mnt then accesses or copies targeted data via shell, cp, or tar.
```

`DET0511 / AN1412` · Platforms: Linux, Windows, macOS · Log sources: Drive Creation (DC0042); File Access (DC0055); Process Creation (DC0032)

```text
Adversary attaches USB drive and accesses sensitive files using Finder, cp, or bash scripts.
```

### T1039 — Data from Network Shared Drive
`DET0410 / AN1145` · Platforms: Linux, Windows, macOS · Log sources: Network Share Access (DC0102); File Creation (DC0039)

```text
Monitoring of file access to network shares (e.g., C$, Admin$) followed by unusual read or copy operations by processes not typically associated with such activity (e.g., PowerShell, certutil).
```

`DET0410 / AN1146` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055); Drive Access (DC0054)

```text
Unusual access or copying of files from mounted network drives (e.g., NFS, CIFS/SMB) by user shells or scripts followed by large data transfer.
```

`DET0410 / AN1147` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055); Drive Access (DC0054)

```text
Detection of file access from mounted SMB shares followed by copy or exfil commands from Terminal or script interpreter processes.
```

### T1074 — Data Staged
`DET0014 / AN0040` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: File Access (DC0055); File Creation (DC0039); Process Creation (DC0032)

```text
Detects staging of sensitive files into temporary or public directories, compression with 7zip/WinRAR, or batch copy prior to exfiltration.
```

`DET0014 / AN0041` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: File Creation (DC0039); Process Creation (DC0032)

```text
Detects script or user activity copying files to a central temp or /mnt directory followed by archive/compression utilities.
```

`DET0014 / AN0042` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: File Access (DC0055); Process Creation (DC0032)

```text
Detects files collected into user temp or shared directories followed by compression with ditto, zip, or custom scripts.
```

`DET0014 / AN0043` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Cloud Storage Access (DC0025); File Access (DC0055)

```text
Detects virtual disk expansion or file copy operations to cloud buckets or mounted volumes from isolated instances.
```

`DET0014 / AN0044` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: File Access (DC0055); Command Execution (DC0064)

```text
Detects snapshots or data stored in VMFS volumes from root CLI or remote agents.
```

### T1074.001 — Local Data Staging
`DET0261 / AN0724` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Creation (DC0039); Process Creation (DC0032); File Access (DC0055)

```text
Detects file reads across locations followed by writes to temp or staging directories, often compressed or encrypted, indicating local staging behavior.
```

`DET0261 / AN0725` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Access (DC0055); Process Creation (DC0032)

```text
Detects aggregation of files from different directories into /tmp, /mnt, or user-specified directories with archiving tools like tar or gzip.
```

`DET0261 / AN0726` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Access (DC0055); Process Creation (DC0032)

```text
Detects staged data aggregated in /Users/Shared, /private/tmp with compression tools like ditto or zip, initiated via Terminal or AppleScript.
```

`DET0261 / AN0727` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Snapshot Creation (DC0057); Command Execution (DC0064)

```text
Detects local staging behavior via snapshot creation or files written into VMFS partitions by scripts or unauthorized shell access.
```

### T1074.002 — Remote Data Staging
`DET0071 / AN0194` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: File Creation (DC0039); Network Share Access (DC0102); Command Execution (DC0064)

```text
Detects file transfers or mounting operations from remote hosts followed by write actions into a local staging directory, often using SMB or remote shell activity.
```

`DET0071 / AN0195` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: File Access (DC0055); Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Detects inbound SCP, rsync, or NFS mounts from remote systems followed by aggregation of files into known staging paths like /mnt/staging or /var/tmp.
```

`DET0071 / AN0196` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Traffic Content (DC0085)

```text
Detects rsync or scp inbound from other hosts that then aggregate content into /Users/Shared or /private/tmp, often involving compressed files or scripts.
```

`DET0071 / AN0197` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: File Creation (DC0039); Network Traffic Content (DC0085); Command Execution (DC0064)

```text
Detects remote writes or snapshots mounted from other systems into a central ESXi VMFS path or NFS store used for remote staging of files before exfiltration.
```

`DET0071 / AN0198` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Cloud Storage Access (DC0025); Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Detects remote write activity across cloud VMs or object storage buckets within the same region/account that correlate with data aggregation across hosts.
```

### T1113 — Screen Capture
`DET0346 / AN0980` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016)

```text
Unusual use of screen capture APIs (e.g., CopyFromScreen) or command-line tools to write image files to disk.
```

`DET0346 / AN0981` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Invocation of built-in commands like screencapture or use of undocumented APIs from suspicious parent processes.
```

`DET0346 / AN0982` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Use of tools like xwd or import to generate screenshots, especially under non-GUI parent processes.
```

### T1114 — Email Collection
`DET0476 / AN1309` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Network Share Access (DC0102); Command Execution (DC0064); Application Log Content (DC0038); Network Connection Creation (DC0082)

```text
Correlates creation of email forwarding rules or header anomalies (e.g., X-MS-Exchange-Organization-AutoForwarded) with suspicious process execution, file access of .pst/.ost files, and network connections to external SMTP servers.
```

`DET0476 / AN1310` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: File Access (DC0055); Network Connection Creation (DC0082); Process Creation (DC0032)

```text
Detects file access to mbox/maildir files in conjunction with curl/wget/postfix execution, or anomalous shell scripts harvesting user mail directories.
```

`DET0476 / AN1311` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Application Log Content (DC0038); File Access (DC0055)

```text
Monitors Mail.app database or maildir file access, automation via AppleScript, and abnormal mail rule creation using scripting or UI automation frameworks.
```

`DET0476 / AN1312` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Command Execution (DC0064); Application Log Content (DC0038); Logon Session Creation (DC0067)

```text
Correlates unusual auto-forwarding rule creation via Exchange Web Services or Outlook rules engine, presence of X-MS-Exchange-Organization-AutoForwarded headers, and logon session anomalies from abnormal IPs.
```

### T1114.001 — Local Email Collection
`DET0047 / AN0130` · Platforms: Windows · Log sources: File Access (DC0055); Process Creation (DC0032); File Creation (DC0039); Network Connection Creation (DC0082)

```text
Detection focuses on processes that attempt to locate, access, or exfiltrate local Outlook data files (.pst/.ost) using file system access, native Windows utilities (e.g., PowerShell, WMI), or remote access tools with file browsing capabilities. The behavior chain includes directory enumeration, file access, optional compression or staging, and network transfer.
```

### T1114.002 — Remote Email Collection
`DET0048 / AN0131` · Platforms: Office Suite, Windows · Log sources: Logon Session Creation (DC0067); Application Log Content (DC0038); Command Execution (DC0064); Network Connection Creation (DC0082)

```text
Detects adversaries accessing remote mail systems (e.g., Exchange Online, O365) using stolen credentials or OAuth tokens, followed by scripted access to mailbox contents via PowerShell, AADInternals, or unattended API queries. Detection focuses on abnormal logon sessions, user agents, IP locations, and scripted or tool-based email data access.
```

`DET0048 / AN0132` · Platforms: Office Suite, Windows · Log sources: Application Log Content (DC0038); Logon Session Creation (DC0067); Command Execution (DC0064)

```text
Monitors programmatic access to user mailboxes in cloud-based email systems (e.g., O365, Exchange Online) using APIs or tokens. Focuses on OAuth misuse, suspicious MailItemsAccessed patterns, scripted keyword searches, and connections from untrusted agents or locations.
```

### T1114.003 — Email Forwarding Rule
`DET0576 / AN1589` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Command Execution (DC0064); Process Creation (DC0032); Cloud Service Metadata (DC0070)

```text
Creation of inbox rules via PowerShell (New-InboxRule) or transport rules using Exchange cmdlets. Correlates user behavior, cmdlet usage, and rule properties.
```

`DET0576 / AN1590` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Command Execution (DC0064); File Modification (DC0061)

```text
Creation or modification of Apple Mail rules by accessing plist files or GUI automation (AppleScript).
```

`DET0576 / AN1591` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Cloud Service Metadata (DC0070); Application Log Content (DC0038)

```text
Creation of email forwarding/redirect rules in Exchange Online via New-InboxRule or transport rule cmdlets, including auto-forwarding address field usage.
```

`DET0576 / AN1592` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: File Modification (DC0061); Command Execution (DC0064)

```text
Modification of Thunderbird message filters file or execution of CLI tools (e.g., formail/procmail) that alter .forward behavior.
```

### T1115 — Clipboard Data
`DET0341 / AN0965` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Process Access (DC0035)

```text
Detection of clipboard access via OS utilities (e.g., clip.exe, Get-Clipboard) by non-interactive or abnormal parent processes, potentially chained with staging or exfiltration commands.
```

`DET0341 / AN0966` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Detection of pbpaste/pbcopy clipboard access by processes without terminal sessions or linked to launch agents, potentially staged for collection.
```

`DET0341 / AN0967` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032)

```text
Detection of xclip or xsel access to clipboard buffers outside of user terminal context, especially when chained to staging (gzip, base64) or network exfiltration (curl, scp).
```

### T1119 — Automated Collection
`DET0186 / AN0531` · Platforms: IaaS, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Automated execution of native utilities and scripts to discover, enumerate, and exfiltrate files and clipboard content. Focus is on detecting repeated file access, scripting engine use, and use of command-line utilities commonly leveraged by collection scripts.
```

`DET0186 / AN0532` · Platforms: IaaS, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); File Access (DC0055)

```text
Repeated or automated access to user document directories or clipboard using shell scripts or utilities like xclip/pbpaste. Detectable via auditd syscall logs or osquery file events.
```

`DET0186 / AN0533` · Platforms: IaaS, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); Script Execution (DC0029)

```text
Use of pbpaste, AppleScript, or third-party automation frameworks (e.g., Automator) to collect clipboard or file content in bursts. Observable via unified logs.
```

`DET0186 / AN0534` · Platforms: IaaS, Linux, Office Suite, SaaS, Windows, macOS · Log sources: User Account Authentication (DC0002)

```text
Suspicious sign-ins to Graph API or sensitive resources using non-browser scripting agents (e.g., Python, PowerShell), often for programmatic access to mailbox or OneDrive content.
```

### T1123 — Audio Capture
`DET0221 / AN0619` · Platforms: Linux, Windows, macOS · Log sources: Process Access (DC0035); File Creation (DC0039); Process Creation (DC0032)

```text
Unusual or unauthorized processes accessing microphone APIs (e.g., winmm.dll, avrt.dll) followed by audio file writes to user-accessible or temp directories.
```

`DET0221 / AN0620` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055); Process Creation (DC0032); File Creation (DC0039)

```text
Processes accessing ALSA/PulseAudio devices or executing audio capture binaries like 'arecord', followed by file creation or suspicious child process spawning.
```

`DET0221 / AN0621` · Platforms: Linux, Windows, macOS · Log sources: OS API Execution (DC0021); Process Access (DC0035); File Creation (DC0039)

```text
Processes invoking AVFoundation or CoreAudio frameworks, accessing input devices via TCC logs or Unified Logs, followed by writing AIFF/WAV/MP3 files to disk.
```

### T1125 — Video Capture
`DET0197 / AN0568` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); Module Load (DC0016); File Creation (DC0039); OS API Execution (DC0021); Process Metadata (DC0034)

```text
A non-standard process (or script-hosted process) loads camera/video-capture libraries (e.g., avicap32.dll, mf.dll, ksproxy.ax), opens the Camera Frame Server/device, writes video/image artifacts (e.g., .mp4/.avi/.yuv) to unusual locations, and optionally initiates outbound transfer shortly after.
```

`DET0197 / AN0569` · Platforms: Linux, Windows, macOS · Log sources: OS API Execution (DC0021); File Access (DC0055); Process Metadata (DC0034); Command Execution (DC0064); Network Traffic Content (DC0085)

```text
A process opens/reads /dev/video* (V4L2), performs ioctl/read loops, writes large/continuous video artifacts to disk, and/or quickly establishes outbound connections for exfiltration.
```

`DET0197 / AN0570` · Platforms: Linux, Windows, macOS · Log sources: OS API Execution (DC0021); File Access (DC0055); Process Creation (DC0032); File Creation (DC0039)

```text
A non-whitelisted process receives TCC camera entitlement (kTCCServiceCamera), opens AppleCamera/AVFoundation device handles, writes .mov/.mp4 artifacts to unusual locations, and/or beacons/exfiltrates soon after.
```

### T1185 — Browser Session Hijacking
`DET0507 / AN1398` · Platforms: Windows · Log sources: Logon Session Metadata (DC0088); User Account Metadata (DC0013); Logon Session Creation (DC0067); Process Access (DC0035); Process Modification (DC0020); Module Load (DC0016); Network Connection Creation (DC0082)

```text
Adversary gains high integrity or special privileges (e.g., SeDebugPrivilege), locates a running browser process, opens it with write/inject rights, and modifies it (e.g., CreateRemoteThread / DLL load) to inherit cookies/tokens or establish a browser pivot. Optional step: create a new logon session or use explicit credentials, then drive the victim browser to intranet resources.
```

### T1213 — Data from Information Repositories
`DET0413 / AN1160` · Platforms: IaaS, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Network Share Access (DC0102); Cloud Storage Access (DC0025)

```text
Programmatic or excessive access to file shares, SharePoint, or database repositories by users not typically interacting with them. This includes abnormal access by privileged accounts, enumeration of large numbers of files, or downloads of sensitive content in bursts.
```

`DET0413 / AN1161` · Platforms: IaaS, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Command Execution (DC0064); Network Connection Creation (DC0082)

```text
Command-line tools (e.g., curl, rsync, wget, or custom Python scripts) used to scrape documentation systems or internal REST APIs. Unusual access patterns to knowledge base folders or shared team drives.
```

`DET0413 / AN1162` · Platforms: IaaS, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038); Cloud Service Modification (DC0069)

```text
Abuse of SaaS platforms such as Confluence, GitHub, SharePoint Online, or Slack to access excessive internal documentation or export source code/data. Includes use of tokens or browser automation from unapproved IPs.
```

`DET0413 / AN1163` · Platforms: IaaS, Linux, Office Suite, SaaS, Windows, macOS · Log sources: File Access (DC0055); Process Creation (DC0032)

```text
Access of mounted cloud shares or document repositories via browser, terminal, or Finder by users not typically interacting with those resources. Includes script-based enumeration or mass download.
```

### T1213.001 — Confluence
`DET0358 / AN1019` · Platforms: SaaS · Log sources: Application Log Content (DC0038); Logon Session Creation (DC0067); Network Traffic Content (DC0085)

```text
Detection of excessive or programmatic access to Confluence spaces or pages, particularly by privileged users, through a combination of access logs, API usage, and identity context. Correlates logon sessions, user roles, and abnormal document viewing or export behavior. Identifies burst access patterns and tools/scripts abusing the Confluence API for mass enumeration or data scraping.
```

### T1213.002 — Sharepoint
`DET0500 / AN1380` · Platforms: Office Suite, Windows · Log sources: Application Log Content (DC0038); Logon Session Creation (DC0067); Cloud Service Metadata (DC0070)

```text
Privileged or rarely used accounts performing bulk access to SharePoint files or metadata over a short time window, indicating potential scripted collection of sensitive internal documents.
```

### T1213.003 — Code Repositories
`DET0263 / AN0732` · Platforms: SaaS · Log sources: Cloud Service Metadata (DC0070); Logon Session Creation (DC0067); Application Log Content (DC0038)

```text
Anomalous or bulk download activity from private or restricted repositories by non-developer or privileged accounts, often preceded by unusual login behavior (e.g., unfamiliar geo, OAuth token use, elevated API rate).
```

### T1213.004 — Customer Relationship Management Software
`DET0550 / AN1520` · Platforms: SaaS · Log sources: Application Log Content (DC0038); Logon Session Creation (DC0067)

```text
Anomalous high-volume access to customer records in CRM software by a non-CRM admin user account, especially following initial authentication from a rare location or device. Behavior includes abnormal access to PII fields or data exports within a short time window.
```

### T1213.005 — Messaging Applications
`DET0567 / AN1565` · Platforms: Office Suite, SaaS · Log sources: Application Log Content (DC0038); Logon Session Creation (DC0067)

```text
Atypical access to Slack or Teams conversations via APIs, automation tokens, or bulk message export functionality, particularly after an account takeover or rare sign-in pattern. Often includes mass retrieval of chat history, download of message content, or scraping of workspace/channel metadata.
```

`DET0567 / AN1566` · Platforms: Office Suite, SaaS · Log sources: Application Log Content (DC0038); Logon Session Creation (DC0067)

```text
Suspicious access to Microsoft Teams chat messages via eDiscovery, Graph API, or export methods after rare or compromised sign-in. Often associated with excessive file access, sensitive content review, or anomaly from expected user behavior.
```

### T1213.006 — Databases
`DET0242 / AN0676` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Traffic Content (DC0085)

```text
Unusual database command-line access (e.g., `psql`, `mysql`, `mongo`) from non-admin users, occurring outside typical automation windows or without known service context. Often followed by data dumps to .sql/.csv files or outbound data transfers. Defender sees CLI tools launched interactively or by unusual parent processes, file writes to dump-like filenames, and external connections shortly after.
```

`DET0242 / AN0677` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Connection Creation (DC0082)

```text
Database client execution (e.g., sqlcmd.exe, isql.exe) by users or from locations not tied to enterprise automation or backups. Often followed by creation of .sql/.bak/.csv files, registry artifacts for ODBC/JDBC drivers, or encrypted ZIPs. Defender sees SQL tools launched by explorer.exe, Powershell, or odd parent processes, plus file writes in user temp locations.
```

`DET0242 / AN0678` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Traffic Content (DC0085)

```text
Execution of Java-based or CLI database tools (e.g., DBeaver, Beekeeper, mysql, psql) from user profiles not tied to dev/admin roles, especially when followed by file writes and cloud sync activity. Defender correlates GUI tool launches, file write events in ~/Downloads or ~/Documents, and outbound API calls to known cloud services.
```

`DET0242 / AN0679` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Cloud Service Metadata (DC0070); Cloud Storage Access (DC0025); Network Connection Creation (DC0082)

```text
Database enumeration and export activity (e.g., `SELECT * FROM`, `SHOW DATABASES`) issued via ephemeral VMs, admin APIs, or cloud shell from non-monitoring accounts. Defender correlates audit logs (CloudTrail, GCP Admin, AzureDiagnostics), storage write ops, and cross-region transfers by identities not tied to DB operations.
```

`DET0242 / AN0680` · Platforms: IaaS, Linux, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038); File Access (DC0055)

```text
Unusual or excessive database/table exports from SaaS database platforms (e.g., Snowflake, Firebase, BigQuery, Airtable) by users or apps not in known analytics or dev groups. Defender observes access patterns outside baseline working hours or with new query templates, and correlates those with audit logs or file downloads.
```

### T1530 — Data from Cloud Storage
`DET0484 / AN1328` · Platforms: IaaS, Office Suite, SaaS · Log sources: Cloud Storage Access (DC0025); User Account Metadata (DC0013); Network Traffic Content (DC0085)

```text
Spike in object access from new IAM user or role followed by data exfiltration to external IPs
```

`DET0484 / AN1329` · Platforms: IaaS, Office Suite, SaaS · Log sources: Cloud Storage Access (DC0025)

```text
OAuth token granted to external app followed by download of high-volume files in OneDrive/Google Drive
```

`DET0484 / AN1330` · Platforms: IaaS, Office Suite, SaaS · Log sources: Cloud Storage Access (DC0025); User Account Authentication (DC0002)

```text
Internal user account accesses shared links outside org followed by mass file download
```

### T1560 — Archive Collected Data
`DET0526 / AN1458` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Module Load (DC0016)

```text
Detects adversarial archiving of files prior to exfiltration by correlating execution of compression/encryption utilities (e.g., makecab.exe, rar.exe, 7z.exe, powershell Compress-Archive) with subsequent creation of large compressed or encrypted files. Identifies abnormal process lineage involving crypt32.dll usage, command-line arguments invoking compression switches, and file write operations to temporary or staging directories.
```

`DET0526 / AN1459` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Creation (DC0039)

```text
Detects adversarial archiving activity through invocation of utilities like tar, gzip, bzip2, or openssl used in non-administrative or unusual contexts. Correlates command execution patterns with file creation of compressed/encrypted outputs in staging directories (e.g., /tmp, /var/tmp).
```

`DET0526 / AN1460` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Detects use of macOS-native archiving or encryption tools (zip, ditto, hdiutil) for staging collected data. Identifies unexpected invocation of archive utilities by Office apps, browsers, or background daemons. Correlates file creation of .zip/.dmg containers with process lineage anomalies.
```

### T1560.001 — Archive via Utility
`DET0298 / AN0831` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Module Load (DC0016)

```text
Detects adversarial archiving using built-in or third-party utilities (makecab, diantz, xcopy, certutil, 7z, WinRAR, WinZip). Correlates suspicious process creation events with command-line arguments for compression/encoding, followed by creation of archive files (.cab, .zip, .7z, .rar). Identifies anomalous loading of crypt32.dll for encryption operations or execution of diantz.exe to compress remotely staged files.
```

`DET0298 / AN0832` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Creation (DC0039)

```text
Detects execution of archiving utilities (tar, gzip, bzip2, xz, zip, openssl) followed by suspicious archive file creation. Correlates archive creation in temporary or staging directories with execution of commands involving compression or encryption options.
```

`DET0298 / AN0833` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039)

```text
Detects invocation of macOS-native archiving utilities (zip, ditto, hdiutil) or openssl used for encryption. Correlates execution with archive or encrypted file creation (.zip, .dmg, .tar.gz) in user or temporary directories. Identifies anomalous use of archiving commands by Office applications or daemons.
```

### T1560.002 — Archive via Library
`DET0268 / AN0747` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016); File Creation (DC0039)

```text
Detects adversarial archiving using libraries (zlib, zip APIs) invoked by scripts or binaries. Correlates process executions of Python, PowerShell, or custom .NET binaries with DLL/module loads linked to compression libraries, followed by archive file creation.
```

`DET0268 / AN0748` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); Module Load (DC0016); File Creation (DC0039)

```text
Detects adversarial archiving by scripts or binaries calling compression libraries (libzip, zlib, bzip2). Correlates execution of Python, Perl, or compiled binaries with dynamic linking to archiving libraries and creation of compressed files in /tmp or user directories.
```

`DET0268 / AN0749` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Module Load (DC0016); File Creation (DC0039)

```text
Detects malicious archiving via system or third-party libraries (libz, libarchive) invoked by Python, Swift, or Objective-C binaries. Correlates unified logs of library loads with creation of compressed or encrypted archives (.zip, .gz, .bz2, .dmg).
```

### T1560.003 — Archive via Custom Method
`DET0438 / AN1213` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Process Access (DC0035)

```text
Detects suspicious custom compression/encryption routines through anomalous script or binary execution that produces high-entropy files without standard archiving utilities. Correlates script execution, memory API usage (bitwise ops, CryptoAPI calls), and creation of archive-like files with uncommon headers.
```

`DET0438 / AN1214` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064); File Creation (DC0039); Process Modification (DC0020)

```text
Detects custom archive routines by correlating script execution (Python, Perl, Bash) with creation of high-entropy files in temporary or user directories. Flags processes performing unusual bitwise operations or writing files without standard compression headers.
```

`DET0438 / AN1215` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Process Modification (DC0020)

```text
Detects custom archiving by monitoring execution of Swift/Objective-C apps or scripts producing high-entropy files with non-standard headers. Correlates unified logs of abnormal NSFileHandle/NSData operations, memory use of XOR/bitwise operations, and file creation events.
```

### T1602 — Data from Configuration Repository
`DET0592 / AN1630` · Platforms: Network Devices · Log sources: Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Defenders may observe adversary attempts to extract configuration data from management repositories by monitoring for anomalous SNMP queries, API calls, or protocol requests (e.g., NETCONF, RESTCONF) that enumerate system configuration. Suspicious sequences include repeated queries from untrusted IPs, abnormal query types requesting sensitive configuration data, or repository access occurring outside of normal administrative maintenance windows. Abnormal authentication attempts, sudden enumeration of device inventory, or bulk data transfer of configuration files may also be observed.
```

### T1602.001 — SNMP (MIB Dump)
`DET0453 / AN1249` · Platforms: Network Devices · Log sources: Network Traffic Content (DC0085); Network Connection Creation (DC0082); File Modification (DC0061)

```text
Defenders may observe suspicious SNMP MIB enumeration through abnormal queries for large sets of OIDs, repeated SNMP GETBULK/GETNEXT requests, or queries originating from non-administrative IP addresses. Anomalous use of community strings, authentication failures, or enumeration activity outside maintenance windows may also indicate attempts to dump MIB contents. Correlation across syslog, NetFlow, and SNMP audit data can reveal chains of behavior such as repeated authentication failures followed by successful large-scale OID retrieval.
```

### T1602.002 — Network Device Configuration Dump
`DET0233 / AN0647` · Platforms: Network Devices · Log sources: User Account Authentication (DC0002); Command Execution (DC0064); Network Traffic Content (DC0085); Network Connection Creation (DC0082)

```text
Defenders may observe adversary attempts to collect or export full device configurations by detecting unusual SNMP queries, Smart Install (SMI) activity, or CLI/API commands that request running or startup configuration dumps. Correlated behaviors include high-volume read requests for sensitive OIDs, repeated use of 'show running-config' or equivalent commands from untrusted IPs, or unexpected TFTP/SCP/FTP transfers containing configuration files. These behaviors often appear in sequence: anomalous authentication or privilege escalation, followed by bulk configuration retrieval and outbound transfer.
```


# Command and Control (TA0011)

### T1001 — Data Obfuscation
`DET0053 / AN0144` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085)

```text
Detects excessive outbound traffic to remote host over HTTP(S) from uncommon or previously unseen processes.
```

`DET0053 / AN0145` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082)

```text
Identifies custom or previously unseen userland processes initiating high-volume HTTP connections with low response volume.
```

`DET0053 / AN0146` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Flags unexpected user applications initiating long-lived HTTP(S) sessions with irregular traffic patterns.
```

### T1001.001 — Data Obfuscation: Junk Data
`DET0011 / AN0030` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Access (DC0035); Network Traffic Content (DC0085)

```text
Processes generating large outbound connections with disproportionate send/receive ratios, often to uncommon ports or hosts, potentially inserting meaningless data into protocol payloads.
```

`DET0011 / AN0031` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Outbound traffic with anomalous payload sizes and patterns from non-networking processes, often observed via packet inspection or connection logs.
```

`DET0011 / AN0032` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Previously unseen applications generating outbound connections with atypical data flow characteristics, such as excessive data with no return response.
```

`DET0011 / AN0033` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085); Network Connection Creation (DC0082)

```text
Anomalous traffic from ESXi host management daemons (like hostd or vpxa) embedding non-standard payloads in management protocols (e.g., HTTPS) or beaconing behavior.
```

### T1001.002 — Data Obfuscation: Steganography
`DET0235 / AN0651` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Detect the creation or modification of common media file formats (e.g., .jpg, .png, .wav) following suspicious process activity like compression or encryption, especially when paired with lateral movement or exfiltration behavior.
```

`DET0235 / AN0652` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085); File Metadata (DC0059)

```text
Unusual use of steganographic or media processing binaries (e.g., steghide, ffmpeg, imagemagick) followed by outbound communication to external IPs with high data output and media MIME types.
```

`DET0235 / AN0653` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Creation (DC0039); Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Abnormal usage of Preview, ImageMagick, or binary editors to alter images/documents, followed by exfiltration or outbound connections with mismatched file MIME types or payload structure.
```

`DET0235 / AN0654` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Metadata (DC0059); Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Suspicious modification of file artifacts (e.g., logs, ISO templates) on ESXi datastores, followed by beaconing or POST operations to external IPs potentially hiding payloads in file-like traffic.
```

### T1001.003 — Data Obfuscation: Protocol or Service Impersonation
`DET0470 / AN1294` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Untrusted processes creating outbound TLS/HTTPS connections with malformed certificates or header fields, often mismatched with target service behavior. Detects protocol impersonation attempts via traffic metadata analysis and host process lineage.
```

`DET0470 / AN1295` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Detection of binaries spawning encrypted sessions using OpenSSL or curl to external services with mismatched ports/protocols. Identifies behavior where internal services simulate trusted cloud service traffic patterns.
```

`DET0470 / AN1296` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Metadata (DC0034); Network Traffic Content (DC0085)

```text
Unsigned or suspicious applications initiating network traffic claiming to be browser, mail, or cloud clients. Detects impersonation via TLS fingerprint and User-Agent string deviation.
```

`DET0470 / AN1297` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
ESXi hosts initiating connections from non-standard daemons mimicking HTTP/HTTPS or SNMP traffic, but with irregular payload formats or expired/unsigned TLS certificates.
```

### T1008 — Fallback Channels
`DET0499 / AN1376` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Flow (DC0078)

```text
Establishing network connections on uncommon ports or protocols following C2 disruption or blocking. Often executed by processes that typically exhibit no network activity.
```

`DET0499 / AN1377` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Flow (DC0078)

```text
Creation of outbound connections on alternate ports or using covert transport (e.g., ICMP, DNS) from non-network-intensive processes, following known disruption or blocked traffic.
```

`DET0499 / AN1378` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Flow (DC0078)

```text
Outbound fallback traffic from low-profile or background launch agents using unusual protocols or destinations after primary channel inactivity.
```

`DET0499 / AN1379` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Flow (DC0078)

```text
Outbound traffic from host management services or guest-to-host interactions over unusual interfaces (e.g., backdoor API endpoints or external VPN tunnels).
```

### T1071 — Application Layer Protocol
`DET0444 / AN1225` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085); Network Connection Creation (DC0082)

```text
Detects suspicious usage of common application-layer protocols (e.g., HTTP, HTTPS, DNS, SMB) by abnormal processes, with high outbound byte counts or irregular ports, possibly indicating command and control or data exfiltration.
```

`DET0444 / AN1226` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Detects suspicious curl, wget, or custom socket traffic that leverages DNS, HTTPS, or IRC-style protocols with unbalanced traffic or beacon-like intervals.
```

`DET0444 / AN1227` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Command Execution (DC0064)

```text
Detects applications using abnormal protocols or high volume traffic not previously associated with the process image, such as Automator or AppleScript invoking curl or python sockets.
```

`DET0444 / AN1228` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085)

```text
Detects application-layer tunneling or unauthorized app protocols like DNS-over-HTTPS, embedded C2 in TLS/HTTP headers, or misused SMB traffic crossing VLANs.
```

### T1071.001 — Application Layer Protocol: Web Protocols
`DET0027 / AN0075` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085); Network Connection Creation (DC0082)

```text
Detects unexpected or high-volume HTTP/S/WebSocket communication from suspicious processes (e.g., PowerShell, rundll32) using uncommon user agents or mimicking browser traffic to unusual domains or IPs.
```

`DET0027 / AN0076` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Detects curl, wget, Python requests, or custom HTTP clients communicating over non-standard ports, with repetitive or beacon-like patterns or POST-heavy behavior to rare domains.
```

`DET0027 / AN0077` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Command Execution (DC0064)

```text
Detects applications such as Automator, AppleScript, or LaunchDaemons invoking HTTP/S traffic to non-standard domains or using suspicious headers (e.g., Base64 in URIs or cookie fields).
```

`DET0027 / AN0078` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Detects HTTP or HTTPS communication initiated by shell-based scripts or management daemons, especially those reaching public IPs over ports 80/443 using embedded curl or wget.
```

`DET0027 / AN0079` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085)

```text
Detects Web protocol misuse such as encoded HTTP headers, WebSocket upgrade requests with abnormal payloads, or TLS handshake anomalies suggesting embedded C2 channels.
```

### T1071.002 — Application Layer Protocol: File Transfer Protocols
`DET0416 / AN1169` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Detects FTP, SMB, or TFTP traffic initiated by suspicious processes like PowerShell, cmd.exe, or rundll32.exe—especially with large outbound file transfers or unbalanced traffic volume.
```

`DET0416 / AN1170` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Detects usage of FTP, SCP, or TFTP by non-interactive shells or automation scripts transferring large data volumes to untrusted IPs.
```

`DET0416 / AN1171` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Command Execution (DC0064)

```text
Detects Automator, AppleScript, or Terminal executing curl, lftp, or TFTP for binary transfer to untrusted IPs or unusual ports.
```

`DET0416 / AN1172` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Network Traffic Content (DC0085)

```text
Detects file movement or outbound TFTP/FTP transfers from ESXi host initiated via shell commands or injected scripts, particularly from scratch partitions or /tmp.
```

`DET0416 / AN1173` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085)

```text
Detects internal hosts generating large outbound FTP/TFTP/SMB sessions to external IPs, or file transfers using non-standard ports and application mismatches (e.g., FTP over port 80).
```

### T1071.003 — Application Layer Protocol: Mail Protocols
`DET0135 / AN0379` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Detects unauthorized use of SMTP/IMAP/POP3 by suspicious binaries (e.g., PowerShell, rundll32) to exfiltrate data or beacon via email, often bypassing proxy or content filters.
```

`DET0135 / AN0380` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Detects non-interactive or script-driven email transmission using tools like sendmail, mailx, or custom SMTP scripts by background processes, especially when sending attachments or large payloads.
```

`DET0135 / AN0381` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
Detects email-sending behavior via Terminal, AppleScript, or Automator that interfaces with SMTP or IMAP, typically using curl or mail-related APIs in unsanctioned contexts.
```

`DET0135 / AN0382` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085)

```text
Detects hosts transmitting large volumes of SMTP, IMAP, or POP3 traffic to external IPs or relays that aren't associated with the enterprise mail infrastructure.
```

### T1071.004 — Application Layer Protocol: DNS
`DET0400 / AN1121` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Detects high-frequency or anomalous DNS queries initiated by non-browser, non-system processes (e.g., PowerShell, rundll32, python.exe) used to establish command and control via DNS tunneling.
```

`DET0400 / AN1122` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Detects local daemons or scripts generating outbound DNS queries with long or frequent subdomains, indicative of DNS tunneling via tools like `iodine`, `dnscat2`, or `dig` from cronjobs or reverse shells.
```

`DET0400 / AN1123` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Flow (DC0078)

```text
Detects scripting environments (AppleScript, osascript, curl) or non-native tools performing DNS queries with encoded subdomains, often used for data exfiltration or beaconing.
```

`DET0400 / AN1124` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085)

```text
Detects clients issuing DNS queries with high volume, long subdomain lengths, encoded payload patterns, or to known malicious infrastructure; indicative of DNS-based C2 channels.
```

`DET0400 / AN1125` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
Detects unusual outbound DNS traffic from ESXi hosts, often from shell scripts, custom daemons, or malicious VIBs interacting with external DNS infrastructure outside the management plane.
```

### T1071.005 — Application Layer Protocol: Publish/Subscribe Protocols
`DET0002 / AN0002` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Detects non-standard processes (e.g., PowerShell, python.exe, rundll32.exe) making outbound connections using publish/subscribe protocols (e.g., MQTT, AMQP) over non-browser, encrypted channels, often beaconing to message brokers.
```

`DET0002 / AN0003` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Detects CLI tools (e.g., mosquitto_pub, nc, python scripts) interacting with pub/sub brokers using unusual topic names, high-frequency publication rates, or obfuscated payloads to non-standard hosts.
```

`DET0002 / AN0004` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
Detects osascript, curl, or custom binaries interacting with XMPP/MQTT brokers in unapproved destinations with encrypted payloads or frequent POST-like requests to broker URIs.
```

`DET0002 / AN0005` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085)

```text
Detects pub/sub traffic over unusual ports, high-frequency topic publications, and connections to known-bad or dynamic broker endpoints outside allowlisted infrastructure.
```

### T1090 — Proxy
`DET0445 / AN1229` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
Suspicious process spawning (e.g., rundll32, svchost, powershell, or netsh) followed by network connection creation to internal hosts or uncommon external endpoints on high or non-standard ports.
```

`DET0445 / AN1230` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
User-space tools (e.g., socat, ncat, iptables, ssh) used in non-standard ways to establish reverse shells, port-forwarding, or inter-host connections. Often chained with uncommon outbound destinations or SSH tunnels.
```

`DET0445 / AN1231` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078); Network Connection Creation (DC0082)

```text
AppleScript, LaunchAgents, or remote login services (ssh, networksetup) establishing proxy tunnels or dynamic port forwards to external IPs or alternate local hosts.
```

`DET0445 / AN1232` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Network Traffic Flow (DC0078); Network Connection Creation (DC0082)

```text
Direct use of nc, socat, or reverse tunnel scripts initiated by abnormal user contexts or unauthorized VIBs initiating connections from hypervisor to external systems.
```

`DET0445 / AN1233` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Firewall Rule Modification (DC0051); Network Traffic Flow (DC0078); Command Execution (DC0064)

```text
Dynamic or static port forwarding rules added to route traffic through an internal host, or configuration changes to proxy firewall rules not aligned with baselined policy.
```

### T1090.001 — Proxy: Internal Proxy
`DET0075 / AN0204` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
Anomalous process (e.g., rundll32, svchost, cmd) initiates connections to internal peer hosts not seen in typical communication baselines, used to proxy or forward traffic internally, often using SMB, RPC, or high ports.
```

`DET0075 / AN0205` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
socat, ssh, iptables, or ncat invoked from user space or cron jobs to create port forwarding, reverse shells, or inter-host tunnels between compromised Linux systems. Behavior is typically paired with socket activity and high entropy traffic.
```

`DET0075 / AN0206` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078); Service Creation (DC0060)

```text
Execution of AppleScript or Automator services launching ssh -L, socat, or launchctl items that dynamically reroute traffic from one Mac endpoint to another. LaunchAgents used to establish permanent internal tunnels.
```

`DET0075 / AN0207` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078); Network Connection Creation (DC0082)

```text
ESXi shell execution of tools/scripts (nc, socat, perl) relaying network traffic to other internal hosts, especially when initiated by unauthorized users or VMs.
```

`DET0075 / AN0208` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Firewall Rule Modification (DC0051); Network Traffic Flow (DC0078); Command Execution (DC0064)

```text
Configuration of internal NAT or proxy rules that redirect traffic between client segments internally (e.g., site-to-site port forwarding). Often used to relay internal beaconing or move traffic laterally through trust zones.
```

### T1090.002 — Proxy: External Proxy
`DET0325 / AN0922` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Unusual process (e.g., rundll32, mshta, wscript, or custom payloads) initiates network connection to external IPs/domains that proxy C2 traffic, often over uncommon ports or high entropy HTTP/S connections.
```

`DET0325 / AN0923` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085); Network Traffic Flow (DC0078)

```text
curl, wget, ncat, socat, or custom binaries initiate outbound traffic to Internet-based proxies (e.g., via VPS or CDN). Behavior may include reverse shell constructs or persistent outbound beacons.
```

`DET0325 / AN0924` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078); Network Connection Creation (DC0082)

```text
AppleScript or terminal sessions launch tools (curl, nc, ssh) to external IPs not commonly accessed. Outbound connections are made by LaunchAgents/LaunchDaemons, often masquerading as system services.
```

`DET0325 / AN0925` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078); Network Connection Creation (DC0082)

```text
ESXi shell or guest VM tools initiate external connections via scripted traffic forwarding to Internet-based proxies. Detected by firewall or shell audit logs showing outbound connection spikes from hypervisor or guest VM to remote proxy nodes.
```

`DET0325 / AN0926` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Firewall Rule Modification (DC0051); Network Traffic Flow (DC0078); Network Connection Creation (DC0082)

```text
Changes to NAT/firewall policies enabling outbound port forwarding from internal IPs to Internet-based proxy endpoints. Log spikes in outbound flows to CDN, VPS, or anomalous ASNs with few return packets.
```

### T1090.003 — Proxy: Multi-hop Proxy
`DET0359 / AN1020` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
Suspicious processes (e.g., Tor clients, relays, unknown binaries) launch with sustained encrypted outbound traffic to known anonymity infrastructure (e.g., Tor, I2P), and may relay to additional internal systems via reverse proxying, ICMP tunneling, or socket forwarding.
```

`DET0359 / AN1021` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
Tools such as tor, nglite, proxychains, chisel, or custom daemons repeatedly initiate outbound sessions to multiple nodes before final destination. This behavior is abnormal for Linux services outside of VPN, monitoring, or CDN relay contexts.
```

`DET0359 / AN1022` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); Network Traffic Flow (DC0078)

```text
LaunchAgents or LaunchDaemons initiate persistent Tor or relay processes that make encrypted outbound connections. May be paired with sandbox bypasses or unsigned executables communicating over SOCKS proxies.
```

`DET0359 / AN1023` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
Outbound encrypted traffic initiated from hypervisor shell or via VM backdoor mechanisms to relays in VPS infrastructure, especially if traversing multiple nodes before reaching Internet destination. Packet captures or firewall logs show non-VM communication paths.
```

`DET0359 / AN1024` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Network Traffic Content (DC0085); Firmware Modification (DC0004)

```text
Encrypted traffic or ICMP tunneling from border routers to internal routers or unknown external IPs. Forwarded traffic shows consistent hop-to-hop relaying without matching configured VPN or expected network topology.
```

### T1090.004 — Proxy: Domain Fronting
`DET0196 / AN0564` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085); Network Connection Creation (DC0082)

```text
Suspicious outbound HTTPS connections where the TLS Server Name Indication (SNI) does not match the HTTP Host header, indicating potential use of domain fronting to mask C2 traffic via CDNs.
```

`DET0196 / AN0565` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Applications such as curl, wget, or custom binaries initiate HTTPS connections where the TLS SNI is mismatched or absent while HTTP Host targets CDN-available C2 endpoints.
```

`DET0196 / AN0566` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Unsigned or user-space apps initiate TLS connections with one hostname and HTTP headers requesting a different domain, commonly abused in CDN-resident domain fronting techniques.
```

`DET0196 / AN0567` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Traffic originating from ESXi hosts or management interfaces displays SNI-to-Host mismatch behavior, particularly anomalous given typical infrastructure communication patterns.
```

### T1092 — Communication Through Removable Media
`DET0090 / AN0247` · Platforms: Linux, Windows, macOS · Log sources: Drive Creation (DC0042); File Creation (DC0039); Process Creation (DC0032)

```text
Behavioral sequence where removable media is mounted, files are written/updated, and subsequently read/executed on a separate host, suggesting removable-media relay communication.
```

`DET0090 / AN0248` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); Drive Creation (DC0042)

```text
Detection of file write-access to USB-mount directories (e.g., /media/, /run/media/) followed by same-file access or execution on another host.
```

`DET0090 / AN0249` · Platforms: Linux, Windows, macOS · Log sources: Drive Creation (DC0042); File Creation (DC0039)

```text
Correlates removable volume mounts (disk arbitration) with file I/O events on that volume, followed by same file execution shortly after insert.
```

### T1095 — Non-Application Layer Protocol
`DET0457 / AN1254` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Anomalous use of ICMP or UDP by non-network service processes for data exfiltration or remote control, especially if traffic bypasses proxy infrastructure or shows unusual flow patterns.
```

`DET0457 / AN1255` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
ICMP or raw socket traffic generated by user-mode processes like bash, Python, or nc, typically using ping, hping3, or crafted packets via libpcap or scapy.
```

`DET0457 / AN1256` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
Unsigned binaries or interpreted scripts initiating non-standard protocols (ICMP, UDP, SOCKS) outside of baseline network behavior.
```

`DET0457 / AN1257` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085)

```text
VMCI (Virtual Machine Communication Interface) traffic between guest and host, or between VMs, originating from non-management tools or unauthorized binaries.
```

`DET0457 / AN1258` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085); Network Traffic Flow (DC0078)

```text
Non-standard port/protocol pairings or low-entropy ICMP traffic resembling tunneling patterns (e.g., fixed-size pings with delays).
```

### T1102 — Web Service
`DET0425 / AN1189` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Detects unusual outbound connections to web services from uncommon processes using SSL/TLS, particularly those exhibiting high outbound data volume or persistence.
```

`DET0425 / AN1190` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Detects command-line tools, agents, or scripts making outbound HTTPS connections to popular web services like Discord, Slack, Dropbox, or Graph API in an unusual context.
```

`DET0425 / AN1191` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085); Network Connection Creation (DC0082)

```text
Detects user agents or background services making unauthorized or unscheduled web API calls to cloud/web services over HTTPS.
```

`DET0425 / AN1192` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Flow (DC0078)

```text
Detects guest VMs or management agents issuing HTTP(S) traffic to external services without a valid patch management or backup justification.
```

### T1102.001 — Web Service: Dead Drop Resolver
`DET0058 / AN0158` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Detection of a process or script that accesses a common web service to retrieve content containing obfuscated indicators of a secondary C2 server (dead drop resolver behavior).
```

`DET0058 / AN0159` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Detection of a process or script that accesses a common web service to retrieve content containing obfuscated indicators of a secondary C2 server (dead drop resolver behavior).
```

`DET0058 / AN0160` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085); Network Connection Creation (DC0082)

```text
Detection of a process or script that accesses a common web service to retrieve content containing obfuscated indicators of a secondary C2 server (dead drop resolver behavior).
```

`DET0058 / AN0161` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Network Connection Creation (DC0082)

```text
Detection of a process or script that accesses a common web service to retrieve content containing obfuscated indicators of a secondary C2 server (dead drop resolver behavior).
```

### T1102.002 — Web Service: Bidirectional Communication
`DET0035 / AN0100` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Suspicious processes initiating encrypted HTTPS connections to common web service domains, followed by abnormal data upload behavior or automated posting behavior indicative of C2 bidirectional traffic.
```

`DET0035 / AN0101` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
Non-interactive system processes making encrypted HTTPS connections to well-known web services followed by high outbound traffic volume or scripted upload patterns.
```

`DET0035 / AN0102` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082)

```text
Scripting engines (e.g., osascript, Python) initiating HTTPS requests to social media or content-sharing platforms, paired with automated response handling indicative of two-way communication.
```

### T1102.003 — Web Service: One-Way Communication
`DET0581 / AN1599` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Suspicious process initiating outbound connections to web services without corresponding response or return traffic, indicative of one-way command channels.
```

`DET0581 / AN1600` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
Curl, wget, or custom HTTP clients initiated by uncommon user accounts or cron jobs to popular web services, with no observed response parsing logic.
```

`DET0581 / AN1601` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Process using URLSession or similar API to fetch from web services without any response handling, indicative of one-way C2 channels.
```

`DET0581 / AN1602` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078)

```text
ESXi shell or scheduled tasks initiating outbound HTTPS to known public services without inbound return or loggable response, used to fetch instructions.
```

### T1104 — Multi-Stage Channels
`DET0228 / AN0637` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032)

```text
Initial process initiates outbound connection to first-stage C2, receives payloads or commands, then spawns or injects into a second process that establishes a new outbound connection to an unrelated destination (second-stage C2).
```

`DET0228 / AN0638` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
Shell script or binary initiates curl/wget request to staging domain, writes output to disk or memory, and shortly afterward launches another process that establishes new outbound connection to a different IP or hostname.
```

`DET0228 / AN0639` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
Initial process using NSURLSession or similar APIs reaches out to known staging domains, followed by creation of a reverse shell or RAT connecting to a second unrelated server.
```

`DET0228 / AN0640` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Process Creation (DC0032)

```text
CLI-based or API-based network call from the hypervisor to external staging host, shortly followed by a connection to a second external IP by a spawned process or scheduled task.
```

### T1105 — Ingress Tool Transfer
`DET0060 / AN0165` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082); File Creation (DC0039); Process Creation (DC0032)

```text
Unusual or uncommon processes initiate network connections to external destinations followed by file creation (tools downloaded).
```

`DET0060 / AN0166` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); File Creation (DC0039); Network Traffic Flow (DC0078)

```text
Shell-based tools (curl, wget, scp) initiate connections to external domains followed by creation of executable files on disk.
```

`DET0060 / AN0167` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Connection Creation (DC0082)

```text
Process execution of curl or wget followed by a network connection and a file created in temporary or user-specific directories.
```

`DET0060 / AN0168` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); File Creation (DC0039)

```text
Command line interface or vCLI triggers remote transfer using wget or curl, writing files into datastore paths or local tmp directories.
```

`DET0060 / AN0169` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Flow (DC0078); File Creation (DC0039)

```text
Network device logs show anomalous inbound file transfers or uncharacteristic flows with high payload volume to network devices with storage or automation hooks.
```

### T1132 — Data Encoding
`DET0108 / AN0302` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Atypical processes (e.g., powershell.exe, regsvr32.exe) encode large outbound traffic using Base64 or other character encodings; this traffic is sent over uncommon ports or embedded in protocol fields (e.g., HTTP cookies or headers).
```

`DET0108 / AN0303` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085); Command Execution (DC0064)

```text
Custom scripts or processes encode outbound traffic using gzip, Base64, or hex prior to exfiltration via curl, wget, or custom sockets. Encoding typically occurs before or during outbound connections from non-network daemons.
```

`DET0108 / AN0304` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064); Network Traffic Content (DC0085)

```text
Processes use built-in encoding utilities (e.g., base64, xxd, or plutil) to encode file contents followed by HTTP/HTTPS transfer via curl or custom applications.
```

`DET0108 / AN0305` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064); Network Traffic Content (DC0085); User Account Authentication (DC0002)

```text
ESXi daemons (e.g., hostd, vpxa) are wrapped or impersonated to send large outbound traffic using gzip/Base64 encoding over SSH or HTTP. These actions follow suspicious logins or shell access.
```

### T1132.001 — Data Encoding: Standard Encoding
`DET0124 / AN0345` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); Script Execution (DC0029); Network Traffic Flow (DC0078)

```text
Process invokes a standard encoder (e.g., PowerShell -enc, certutil -encode, base64 via .NET/Invoke-Expression) or emits long Base64/hex literals → shortly followed by outbound network egress with high bytes_out:bytes_in ratio or HTTP headers/payloads containing Base64/MIME blocks.
```

`DET0124 / AN0346` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Shell/utility (base64, xxd -p, od, openssl enc -base64, python/perl base64 libraries) encodes data → subsequent outbound connections (curl/wget/bash TCP, socat, python requests) with high asymmetry or Base64/MIME blobs in HTTP/DNS payloads.
```

`DET0124 / AN0347` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
Processes use base64/xxd/openssl/python Objective‑C APIs to encode data (seen in EndpointSecurity exec events or Unified Logs) → quick outbound connections with large bytes_out or HTTP POSTs carrying Base64/MIME bodies.
```

`DET0124 / AN0348` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Application Log Content (DC0038); Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
ESXi shell (BusyBox) or VMware utilities (openssl, python if present) used to Base64/hex encode data from datastore or config files → followed by abnormal egress from the host (NSX/flow logs) with asymmetric bytes_out or HTTPS posts to non-management endpoints.
```

### T1132.002 — Data Encoding: Non-Standard Encoding
`DET0326 / AN0927` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); Script Execution (DC0029); Network Traffic Flow (DC0078)

```text
A process/script constructs or references a custom/alphabet translation table (e.g., 64/85/32+ arbitrary chars, XOR/base-N loops) or emits long high-entropy strings that do NOT validate as standard Base64/Hex → shortly after, the same process (or its child) generates outbound traffic with asymmetric bytes_out:bytes_in, fixed-size beacons, or protocol/header mismatches (e.g., Content-Type says JSON but body fails JSON parse / contains non-standard alphabet).
```

`DET0326 / AN0928` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Shell scripts or binaries implement custom mapping tables (tr/sed/awk/golang/rust/python encode loops), or emit long high-entropy tokens that fail Base64/Hex validation → correlated with egress showing asymmetric flow, protocol-mismatch payloads, or DNS/HTTP bodies containing low-diversity-but-long custom alphabets.
```

`DET0326 / AN0929` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
EndpointSecurity/Unified Logs show processes generating custom alphabets or long high-entropy, non-standard tokens → network logs (PF/Zeek/EDR) show asymmetric beacons, protocol mismatches, or periodic fixed-size posts.
```

`DET0326 / AN0930` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Application Log Content (DC0038); Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
ESXi shell or scripts produce long, high-entropy tokens (non-standard alphabets) in shell.log/hostd, followed by outbound flows (NSX/Zeek) with asymmetric ratios or protocol mismatches to non-management endpoints.
```

### T1219 — Remote Access Tools
`DET0496 / AN1366` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Service Creation (DC0060); Windows Registry Key Creation (DC0056); Windows Registry Key Modification (DC0063); File Creation (DC0039); Network Connection Creation (DC0082)

```text
Chain of remote access tool behavior: (1) initial execution of remote-control/assist agent or GUI under user context; (2) persistence via service or autorun; (3) long-lived outbound connection/tunnel to external infrastructure; (4) interactive control signals such as shell or file-manager child processes spawned by the RAT parent.
```

`DET0496 / AN1367` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Connection Creation (DC0082)

```text
Sequence of RAT agent execution, systemd persistence, and long-lived external egress; optional interactive shells spawned from the agent.
```

`DET0496 / AN1368` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Connection Creation (DC0082)

```text
Electron/GUI or headless RAT execution followed by LaunchAgent/Daemon persistence and persistent external connections; interactive children (osascript/sh/curl) spawned by parent.
```

### T1219.001 — Remote Access Tools: IDE Tunneling
`DET0133 / AN0375` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Connection Creation (DC0082)

```text
Detection of the creation of VSCode or JetBrains CLI tunneling profiles followed by persistent remote access via IDE-integrated tunnels, potentially authenticated via GitHub or JetBrains accounts.
```

`DET0133 / AN0376` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Connection Creation (DC0082)

```text
Creation of VSCode tunnel configuration file combined with interactive remote session via code CLI or ssh with JetBrains gateway.
```

`DET0133 / AN0377` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); Network Connection Creation (DC0082)

```text
Detection of JetBrains or VSCode tunnel profile creation followed by unusual persistent SSH or IDE-based tunnel communications to devtunnel APIs.
```

### T1219.002 — Remote Access Tools: Remote Desktop Software
`DET0259 / AN0714` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); Network Connection Creation (DC0082); Firewall Rule Modification (DC0051)

```text
Adversary installation or use of RMM software (e.g., TeamViewer, AnyDesk, ScreenConnect) followed by outbound beaconing or remote session establishment
```

`DET0259 / AN0715` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082)

```text
Execution of known or custom VNC/remote desktop daemons or tunneling agents that initiate external communication after launch
```

`DET0259 / AN0716` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082)

```text
Initiation of remote desktop sessions via AnyDesk, TeamViewer, or Chrome Remote Desktop accompanied by unexpected user logins or system modifications
```

### T1219.003 — Remote Access Tools: Remote Access Hardware
`DET0159 / AN0446` · Platforms: Linux, Windows, macOS · Log sources: Drive Creation (DC0042)

```text
Detection of USB-based remote access hardware (e.g., TinyPilot, PiKVM) attached to the host via drive or peripheral enumeration, triggering vendor identifiers or unusual EDID announcements.
```

`DET0159 / AN0447` · Platforms: Linux, Windows, macOS · Log sources: Drive Creation (DC0042)

```text
Insertion of USB-based hardware proxies (e.g., PiKVM) which register under predictable names (e.g., tinypilot) or mount under known paths (e.g., /opt/tinypilot-privileged).
```

`DET0159 / AN0448` · Platforms: Linux, Windows, macOS · Log sources: Drive Creation (DC0042)

```text
Attachment of hardware-backed USB KVM devices (e.g., TinyPilot) that enumerate new HID or serial communication interfaces with identifiable metadata.
```

### T1568 — Dynamic Resolution
`DET0039 / AN0109` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032)

```text
Correlate high-frequency or anomalous DNS query activity with processes that do not normally generate network requests (e.g., Office apps, system utilities). Detect pseudo-random or high-entropy domain lookups indicative of domain generation algorithms (DGAs).
```

`DET0039 / AN0110` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
Monitor /var/log/audit/audit.log and DNS resolver logs for repeated failed lookups or connections to high-entropy domain names. Correlate suspicious DNS queries with process lineage (e.g., Python, bash, or unusual system daemons).
```

`DET0039 / AN0111` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Inspect unified logs for anomalous DNS resolutions triggered by non-network applications. Flag repeated connections to newly registered or algorithmically generated domains. Correlate with endpoint process telemetry.
```

`DET0039 / AN0112` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078)

```text
Monitor esxcli and syslog records for DNS resolver changes or repeated queries to unusual external domains by management agents. Detect unauthorized changes to VM or host network settings that redirect DNS lookups.
```

### T1568.001 — Dynamic Resolution: Fast Flux DNS
`DET0485 / AN1331` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032)

```text
Identify repeated DNS resolutions where the same domain name returns multiple IPs in short succession, combined with low TTL values and high query volume from unusual processes. Correlate with process lineage (e.g., Office apps spawning abnormal DNS lookups).
```

`DET0485 / AN1332` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078)

```text
Monitor resolver logs and auditd events for domains resolving to a rotating set of IPs within very short TTL intervals. Correlate high query rates from non-browser applications (e.g., python, curl).
```

`DET0485 / AN1333` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Process Creation (DC0032)

```text
Use unified logs to identify processes issuing repeated DNS queries where the resolved IP addresses change frequently within very short TTL values. Correlate with outbound network traffic to validate C2-like patterns.
```

`DET0485 / AN1334` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078)

```text
Monitor ESXi syslog and esxcli outputs for abnormal DNS resolver behavior, such as frequent domain-to-IP changes or unauthorized modifications of DNS settings used by management agents. Correlate domain lookups with short TTL values.
```

### T1568.002 — Dynamic Resolution: Domain Generation Algorithms
`DET0419 / AN1178` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032)

```text
Correlate DNS queries that generate domains with high entropy or gibberish patterns, combined with short-lived connections from unusual processes. Monitor Sysmon DNS events and Windows Security logs for abnormal query rates and failed lookups.
```

`DET0419 / AN1179` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
Identify processes issuing repeated DNS queries to random-looking domains with abnormal entropy or word concatenations. Correlate resolver logs with high NXDOMAIN rates and auditd socket connections.
```

`DET0419 / AN1180` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Process Creation (DC0032)

```text
Monitor unified DNS logs for abnormal domain queries with low lexical similarity to known domains, repeated failed lookups, and random string structures. Cross-check with process logs to confirm unusual origins (non-browser apps).
```

`DET0419 / AN1181` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078)

```text
Use ESXi syslogs to track abnormal DNS query patterns from management agents or VMs. Identify high-frequency, low-TTL, or unresolvable domains as suspicious. Correlate with unusual management plane process activity.
```

### T1568.003 — Dynamic Resolution: DNS Calculation
`DET0262 / AN0728` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032)

```text
Monitor DNS query results where subsequent connections use derived or unusual port numbers not explicitly resolved, especially when tied to suspicious processes. Correlate Sysmon DNS logs (Event ID 22) with process creation and socket activity.
```

`DET0262 / AN0729` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Network Traffic Content (DC0085)

```text
Inspect resolver and audit logs for processes initiating outbound connections to ports calculated from DNS response IPs. Abnormal ephemeral port usage shortly after DNS queries can indicate DNS calculation behavior.
```

`DET0262 / AN0730` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Use unified logs to detect unusual DNS responses correlated with subsequent connections to calculated or non-standard ports. Monitor non-browser apps making repeated outbound connections that deviate from expected patterns.
```

`DET0262 / AN0731` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078)

```text
Analyze ESXi syslogs for management agents or VMs making outbound connections to dynamically calculated ports derived from DNS responses. Cross-check with VM traffic baselines to identify anomalies.
```

### T1571 — Non-Standard Port
`DET0227 / AN0633` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032)

```text
Processes initiating outbound connections on uncommon ports or using protocols inconsistent with the assigned port. Correlating process creation with subsequent network connections reveals anomalies such as svchost.exe or Office applications using high, atypical ports.
```

`DET0227 / AN0634` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Application Log Content (DC0038); Process Creation (DC0032)

```text
Unusual daemons or user processes binding/listening on ports outside of standard ranges, or initiating client connections using mismatched protocol/port pairings.
```

`DET0227 / AN0635` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Process Creation (DC0032)

```text
Applications making outbound connections on non-standard ports or launchd services bound to ports inconsistent with system baselines.
```

`DET0227 / AN0636` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
VM services or management daemons communicating on ports not defined by VMware defaults, such as vpxa or hostd processes initiating traffic over high-numbered or unexpected ports.
```

### T1572 — Protocol Tunneling
`DET0538 / AN1483` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032)

```text
Processes such as plink.exe, ssh.exe, or netsh.exe establishing outbound network connections where traffic patterns show encapsulated protocols (e.g., RDP over SSH). Defender observations include anomalous process-to-network relationships, large asymmetric data flows, and port usage mismatches.
```

`DET0538 / AN1484` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Application Log Content (DC0038); Process Creation (DC0032)

```text
sshd, socat, or custom binaries initiating port forwarding or encapsulating traffic (e.g., RDP, SMB) through SSH or HTTP. Defender sees abnormal connect/bind syscalls, encrypted traffic on ports typically used for non-encrypted services, and outlier traffic volume patterns.
```

`DET0538 / AN1485` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085)

```text
launchd or user-invoked processes (ssh, socat) encapsulating traffic via SSH tunnels, VPN-style tooling, or DNS-over-HTTPS clients. Defender sees outbound TLS traffic with embedded DNS or RDP payloads.
```

`DET0538 / AN1486` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
VMware daemons or user processes encapsulating traffic (e.g., guest VMs tunneling via hostd). Defender sees network services inside ESXi creating flows inconsistent with management plane traffic, such as SSH forwarding or DNS-over-HTTPS from management interfaces.
```

### T1573 — Encrypted Channel
`DET0273 / AN0759` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082); Module Load (DC0016)

```text
Processes that normally do not initiate network connections establishing outbound encrypted TLS/SSL sessions, especially with asymmetric traffic volumes (client sending more than receiving) or non-standard certificate chains. Defender observations correlate process creation with unexpected network encryption libraries being loaded.
```

`DET0273 / AN0760` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082); Application Log Content (DC0038); Process Creation (DC0032)

```text
Processes like curl, wget, python, socat, or custom binaries initiating TLS/SSL sessions to non-standard destinations. Defender sees abnormal syscalls for connect(), loading of libssl libraries, and persistent outbound encrypted traffic from daemons not normally communicating externally.
```

`DET0273 / AN0761` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Applications or launchd jobs initiating encrypted TLS traffic to rare external hosts. Defender observes unified logs showing ssl/TLS API calls by processes not baseline-approved, and payload entropy suggesting encrypted C2 sessions.
```

`DET0273 / AN0762` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
VMware management daemons or guest processes initiating encrypted connections outside expected vCenter, update servers, or internal comms. Defender identifies hostd or vpxa initiating outbound TLS flows with uncommon destinations.
```

`DET0273 / AN0763` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
Unusual TLS tunnels through ports not normally encrypted (e.g., TLS on port 8080, 53). Defender sees NetFlow/IPFIX or packet inspection indicating high-entropy traffic volumes and asymmetric client/server exchange ratios.
```

### T1573.001 — Encrypted Channel: Symmetric Cryptography
`DET0143 / AN0400` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Module Load (DC0016); Network Connection Creation (DC0082)

```text
Processes that typically do not perform cryptographic operations loading symmetric encryption libraries (e.g., bcryptprimitives.dll, aes.dll), then initiating outbound connections with high-entropy payloads. Defender correlates process creation, DLL load, and anomalous encrypted traffic patterns.
```

`DET0143 / AN0401` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Application Log Content (DC0038); Module Load (DC0016)

```text
Unexpected processes (e.g., bash, python, custom binaries) dynamically loading libcrypto or performing AES/RC4 encryption operations, then initiating outbound sessions with abnormal byte entropy or asymmetric traffic patterns.
```

`DET0143 / AN0402` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Launchd jobs or user processes invoking symmetric crypto APIs from the Security framework and generating outbound connections carrying randomized payloads inconsistent with normal TLS patterns.
```

`DET0143 / AN0403` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Application Log Content (DC0038); Network Traffic Content (DC0085)

```text
ESXi daemons (hostd, vpxa) unexpectedly using symmetric encryption routines for external connections. Defender identifies logs of service traffic with encrypted payloads inconsistent with VMware management baselines.
```

`DET0143 / AN0404` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
Flows showing encrypted payloads with high entropy not matching TLS handshake patterns, particularly when occurring on non-standard ports. Defender observes NetFlow/IPFIX byte distribution anomalies or IDS/IPS detecting symmetric encryption patterns without associated key exchange.
```

### T1573.002 — Encrypted Channel: Asymmetric Cryptography
`DET0543 / AN1496` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Module Load (DC0016); Network Connection Creation (DC0082)

```text
Processes not typically associated with encryption loading asymmetric crypto libraries (e.g., rsaenh.dll, crypt32.dll) and subsequently initiating outbound TLS/SSL connections with abnormal certificate chains or handshakes. Defender correlates process creation, module load, and unusual encrypted sessions.
```

`DET0543 / AN1497` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Application Log Content (DC0038); Module Load (DC0016)

```text
Processes (e.g., bash, python, custom binaries) dynamically linking libcrypto/libssl for RSA key exchange, then creating external connections with abnormal certificate validation or handshake anomalies. Defender observes syscall traces and outbound asymmetric key exchanges from non-SSL-native processes.
```

`DET0543 / AN1498` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Applications or launchd services invoking RSA or public-key routines from the Security framework, followed by outbound SSL/TLS sessions with unrecognized certs or anomalous handshakes. Defender observes unified logs of API calls and suspicious network entropy.
```

`DET0543 / AN1499` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Application Log Content (DC0038); Network Traffic Content (DC0085)

```text
VMware services (hostd, vpxa) unexpectedly negotiating asymmetric crypto sessions to external endpoints outside vCenter or update servers. Defender sees encrypted handshakes in logs inconsistent with baseline ESXi communication patterns.
```

`DET0543 / AN1500` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Network Traffic Content (DC0085)

```text
Encrypted sessions detected with asymmetric key exchange anomalies on non-standard ports or with invalid/malformed certs. Defender correlates NetFlow/IPFIX with IDS/IPS detecting RSA exchanges outside expected TLS flows.
```

### T1665 — Hide Infrastructure
`DET0411 / AN1148` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082); Domain Registration (DC0101)

```text
Monitor DNS queries, proxy logs, and user-agent strings for anomalous patterns associated with adversary attempts to hide infrastructure. Defenders may observe DNS resolutions to short-lived domains, abnormal WHOIS registration data, or filtering of known defensive/responder IP addresses.
```

`DET0411 / AN1149` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Response Metadata (DC0106)

```text
Detect adversaries filtering traffic or modifying server responses to evade scanning. Monitor iptables, nftables, or proxy configurations that deny or redirect requests from known scanning agents or defensive tools.
```

`DET0411 / AN1150` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Response Content (DC0104)

```text
Monitor unified logs for manipulation of proxy configurations, DNS resolution, or filtering rules. Adversaries may redirect responses or use trusted domains that later resolve to malicious C2 infrastructure.
```

`DET0411 / AN1151` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085)

```text
Inspect network telemetry for adversary attempts to blend malicious traffic with legitimate flows using VPNs, proxies, or geolocation spoofing. Defensive teams may observe anomalous tunnels, encrypted sessions to suspicious domains, or geo-mismatched IP activity.
```

`DET0411 / AN1152` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Domain Registration (DC0101); Network Traffic Content (DC0085)

```text
Monitor VM-level DNS and network traffic logs for adversary-controlled domains or selective response behavior (e.g., dropped requests from security scanners).
```


# Exfiltration (TA0010)

### T1011 — Exfiltration Over Other Network Medium
`DET0077 / AN0212` · Platforms: Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082), Network Traffic Content (DC0085), File Creation (DC0039)

```text
Execution of file transfer or network access activity through non-primary interfaces (e.g., WiFi, Bluetooth, cellular) by processes not typically associated with such behavior (e.g., rundll32, powershell, regsvr32).
```
`DET0077 / AN0213` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064), Network Traffic Flow (DC0078)

```text
Use of rfkill, nmcli, or low-level tools (e.g., iw, hcitool, pppd) to enable alternate interfaces followed by data transfer via non-primary NICs.
```
`DET0077 / AN0214` · Platforms: Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085), Process Creation (DC0032), Host Status (DC0018)

```text
AppleScript or system calls to activate WiFi/Bluetooth interfaces (networksetup, blueutil), followed by exfiltration via AirDrop, cloud sync, or network socket.
```

### T1011.001 — Exfiltration Over Other Network Medium: Exfiltration Over Bluetooth
`DET0554 / AN1531` · Platforms: Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082), File Creation (DC0039), Process Creation (DC0032)

```text
Detection of non-interactive or suspicious processes accessing Bluetooth interfaces and transmitting outbound traffic following file access or staging activity.
```
`DET0554 / AN1532` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064), Network Connection Creation (DC0082), File Access (DC0055)

```text
Use of hcitool, bluetoothctl, or rfcomm to initialize Bluetooth connection paired with recent file reads by the same user or session.
```
`DET0554 / AN1533` · Platforms: Linux, Windows, macOS · Log sources: Command Execution (DC0064), Network Connection Creation (DC0082), File Access (DC0055)

```text
Observation of blueutil/networksetup commands or low-level APIs toggling Bluetooth or initiating transfers, especially if paired with recent large file read activity by non-GUI processes.
```

### T1020 — Automated Exfiltration
`DET0397 / AN1113` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032), Network Connection Creation (DC0082)

```text
Detection of automated tools or scripts periodically transmitting data to external destinations using scheduled tasks or background processes.
```
`DET0397 / AN1114` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032), Network Connection Creation (DC0082)

```text
Background scripts (e.g., via cron) or daemons transmitting data repeatedly to remote IPs or URLs.
```
`DET0397 / AN1115` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032), Network Connection Creation (DC0082), Scheduled Job Creation (DC0001)

```text
Observation of LaunchAgents or LaunchDaemons establishing periodic external connections indicative of automated data transfer.
```

### T1020.001 — Automated Exfiltration: Traffic Duplication
`DET0403 / AN1131` · Platforms: IaaS, Network Devices · Log sources: Network Traffic Flow (DC0078), Network Connection Creation (DC0082)

```text
Configuration changes to virtual TAP/mirror policies that forward traffic to unapproved destinations. Detection correlates management plane API calls with mirrored traffic observation.
```
`DET0403 / AN1132` · Platforms: IaaS, Network Devices · Log sources: Network Traffic Flow (DC0078), Network Connection Creation (DC0082)

```text
Unauthorized mirroring sessions initiated on routers/switches (e.g., via monitor session, mirror port) coupled with outbound traffic from mirrored interface to unexpected destinations.
```

### T1029 — Scheduled Transfer
`DET0399 / AN1118` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Network Connection Creation (DC0082), Scheduled Job Metadata (DC0005)

```text
Recurring network exfiltration initiated by scheduled or script-based processes exhibiting time-based regularity and consistent external destinations.
```
`DET0399 / AN1119` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Scheduled Job Metadata (DC0005), Network Connection Creation (DC0082)

```text
Detection of cron-based or script-based recurring transfers where the same script, user, or destination reappears at predictable intervals.
```
`DET0399 / AN1120` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), Scheduled Job Metadata (DC0005), Network Traffic Flow (DC0078)

```text
LaunchAgent or launchd recurring jobs initiating data transfer to consistent external IPs or domains with repeat timing signatures.
```

### T1030 — Data Transfer Size Limits
`DET0213 / AN0596` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082), Network Traffic Flow (DC0078)

```text
Adversary uses a process to establish outbound connections that transmit uniform packet sizes at a consistent interval, avoiding threshold-based network alerts.
```
`DET0213 / AN0597` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082), Network Traffic Flow (DC0078)

```text
Outbound connections from non-network-facing processes repeatedly send similarly sized payloads within uniform time intervals.
```
`DET0213 / AN0598` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078), Network Connection Creation (DC0082)

```text
Processes on macOS initiate external connections that consistently transmit data in fixed sizes using LaunchAgents or unexpected users.
```

### T1041 — Exfiltration Over C2 Channel
`DET0348 / AN0988` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032), Network Connection Creation (DC0082), Network Traffic Content (DC0085), File Access (DC0055)

```text
Identifies suspicious outbound traffic volume mismatches from processes that typically do not generate network activity, particularly over C2 protocols like HTTPS, DNS, or custom TCP/UDP ports, following file or data access.
```
`DET0348 / AN0989` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032), Network Connection Creation (DC0082), Network Traffic Content (DC0085), Network Traffic Flow (DC0078)

```text
Monitors for processes reading sensitive files then immediately initiating unusual outbound connections or bulk transfer sessions over persistent sockets, particularly with encrypted or binary payloads.
```
`DET0348 / AN0990` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085), Network Traffic Flow (DC0078), Process Creation (DC0032)

```text
Detects unauthorized applications or scripts accessing sensitive data followed by establishing encrypted outbound communication to rare external destinations or with abnormal byte ratios.
```
`DET0348 / AN0991` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078), Network Traffic Content (DC0085), File Access (DC0055)

```text
Detects VMs sending outbound traffic through non-standard services or to unknown destinations. Exfiltration over reverse shells tunneled via VMkernel or custom payloads routed via hostd/vpxa.
```

### T1048 — Exfiltration Over Alternative Protocol
`DET0131 / AN0367` · Platforms: ESXi, IaaS, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Network Connection Creation (DC0082), File Creation (DC0039), Process Creation (DC0032)

```text
Detects unusual outbound file transfer behavior using protocols like FTP, SMB, SMTP, or DNS, involving non-standard processes, off-hour activity, or uncommonly high volume.
```
`DET0131 / AN0368` · Platforms: ESXi, IaaS, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032), Network Connection Creation (DC0082), File Access (DC0055), File Modification (DC0061), Network Traffic Flow (DC0078)

```text
Detects file exfiltration using tools like curl, scp, or custom binaries over protocols such as FTP, HTTP/S, or DNS tunneling, especially outside baseline user behavior.
```
`DET0131 / AN0369` · Platforms: ESXi, IaaS, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Network Traffic Content (DC0085), Process Creation (DC0032), File Creation (DC0039)

```text
Detects non-native file transfer via curl, Python scripts, or AppleScript using uncommon protocols like FTP, SMTP, or DNS exfiltration through mDNSResponder abuse.
```
`DET0131 / AN0370` · Platforms: ESXi, IaaS, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Cloud Storage Access (DC0025), Network Traffic Flow (DC0078)

```text
Detects access to cloud APIs or CLI tools to move or sync files from sensitive buckets to external endpoints using protocols like HTTPS or S3 APIs.
```
`DET0131 / AN0371` · Platforms: ESXi, IaaS, Linux, Network Devices, Office Suite, SaaS, Windows, macOS · Log sources: Command Execution (DC0064), Network Connection Creation (DC0082)

```text
Detects outbound traffic from hostd/vpxa or guest VM interfaces using unauthorized protocols such as FTP, HTTP POST bursts, or long-lived DNS tunnels.
```

### T1048.001 — Exfiltration Over Alternative Protocol: Exfiltration Over Symmetric Encrypted Non-C2 Protocol
`DET0503 / AN1389` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082), Process Creation (DC0032)

```text
Detects the execution of non-browser processes establishing outbound encrypted network connections using uncommon symmetric encryption protocols (e.g., AES via PowerShell or custom scripts) to alternate external destinations.
```
`DET0503 / AN1390` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032), Network Connection Creation (DC0082), Network Traffic Flow (DC0078), Network Traffic Content (DC0085)

```text
Detects command-line utilities or scripts using encryption libraries or symmetric algorithms (e.g., OpenSSL AES, GPG, Python + PyCrypto) in conjunction with outbound file transfers or traffic to external destinations.
```
`DET0503 / AN1391` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032), Network Traffic Flow (DC0078), Network Connection Creation (DC0082)

```text
Detects symmetric key-based encryption operations (e.g., AES via Python, AppleScript, or OpenSSL) followed by unusual outbound connections from non-browser applications or scripted tools.
```
`DET0503 / AN1392` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078), Command Execution (DC0064), Network Traffic Content (DC0085)

```text
Detects unexpected encrypted egress traffic from management services (e.g., hostd) or guest VMs utilizing symmetric encryption without traditional protocols (e.g., FTP with embedded AES ciphertext).
```

### T1048.002 — Exfiltration Over Alternative Protocol: Exfiltration Over Asymmetric Encrypted Non-C2 Protocol
`DET0512 / AN1413` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082), Process Creation (DC0032), File Access (DC0055), Network Traffic Content (DC0085)

```text
Detects non-browser processes that establish encrypted outbound connections (e.g., TLS/SSL) to unfamiliar or atypical destinations for the host/user, following a data staging or compression event.
```
`DET0512 / AN1414` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032), Network Connection Creation (DC0082), Network Traffic Content (DC0085), File Access (DC0055)

```text
Detects staged file access (e.g., archive or obfuscation), followed by an encrypted outbound connection (TLS/HTTPS) from unusual processes such as curl/wget, Python scripts, or custom binaries.
```
`DET0512 / AN1415` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078), Process Creation (DC0032), File Access (DC0055), Network Traffic Content (DC0085)

```text
Detects abnormal encrypted network connections (via TLS/HTTPS) initiated by non-browser binaries, particularly after sensitive file access or compression events.
```
`DET0512 / AN1416` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064), Network Traffic Flow (DC0078)

```text
Detects unexpected encrypted outbound connections from management components or guest VMs using TLS, particularly after data volume spikes or script-based orchestration from within guest environments.
```

### T1048.003 — Exfiltration Over Alternative Protocol: Exfiltration Over Unencrypted Non-C2 Protocol
`DET0149 / AN0423` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Connection Creation (DC0082), Process Creation (DC0032), File Access (DC0055), Network Traffic Content (DC0085)

```text
Detects data access or staging events followed by outbound data flows using unencrypted protocols (e.g., FTP, HTTP) initiated by unexpected processes or to rare destinations.
```
`DET0149 / AN0424` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032), Network Connection Creation (DC0082), Network Traffic Content (DC0085), Network Traffic Flow (DC0078)

```text
Detects file access or compression utilities followed by outbound connections using curl, wget, ftp, or custom binaries communicating over unencrypted protocols.
```
`DET0149 / AN0425` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Flow (DC0078), Process Creation (DC0032), File Access (DC0055), Network Traffic Content (DC0085)

```text
Detects abnormal outbound HTTP/FTP connections by local scripts or binaries outside of standard browser activity, following access to local documents or user data.
```
`DET0149 / AN0426` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064), Network Traffic Flow (DC0078), Network Traffic Content (DC0085)

```text
Detects shell-based scripts accessing configuration files or snapshots and transmitting them over unencrypted protocols such as FTP or HTTP to non-management IPs.
```
`DET0149 / AN0427` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064), Network Traffic Flow (DC0078), Network Traffic Content (DC0085)

```text
Detects use of unencrypted protocols (e.g., TFTP, FTP, HTTP) to transfer configuration files, routing tables, or logs to untrusted IP addresses, especially using administrative commands like copy run ftp:.
```

### T1052 — Exfiltration Over Physical Medium
`DET0123 / AN0342` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Creation (DC0039), File Access (DC0055), Drive Creation (DC0042)

```text
Detects removable drive insertion followed by unusual file access, compression, or staging activity by unauthorized users or unexpected processes.
```
`DET0123 / AN0343` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055), Drive Creation (DC0042)

```text
Detects mounted external devices (via /media or /mnt) followed by large file read or copy operations by shell scripts, unauthorized users, or staging tools (e.g., tar, rsync).
```
`DET0123 / AN0344` · Platforms: Linux, Windows, macOS · Log sources: Drive Creation (DC0042), File Access (DC0055), Command Execution (DC0064)

```text
Detects mounting of external volumes followed by high-volume or sensitive file access via Finder, terminal, or third-party apps (e.g., rsync, zip).
```

### T1052.001 — Exfiltration Over Physical Medium: Exfiltration over USB
`DET0220 / AN0616` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Creation (DC0039), File Access (DC0055), Drive Creation (DC0042)

```text
Detects USB device insertion followed by high-volume or sensitive file access and staging activity by suspicious processes or accounts.
```
`DET0220 / AN0617` · Platforms: Linux, Windows, macOS · Log sources: File Access (DC0055), Drive Creation (DC0042)

```text
Detects USB block device mount followed by file access in sensitive directories or high-volume copy operations by user-controlled processes.
```
`DET0220 / AN0618` · Platforms: Linux, Windows, macOS · Log sources: Drive Creation (DC0042), File Access (DC0055), Process Creation (DC0032)

```text
Detects external volume mount with Finder, Terminal, or script-initiated file copy from user profiles, sensitive folders, or cloud storage sync directories to USB.
```

### T1537 — Transfer Data to Cloud Account
`DET0573 / AN1580` · Platforms: IaaS, Office Suite, SaaS · Log sources: Snapshot Modification (DC0058), Cloud Storage Modification (DC0023), Snapshot Creation (DC0057), Snapshot Metadata (DC0062), Network Traffic Content (DC0085)

```text
Detects snapshot sharing, backup exports, or data object transfers from victim-owned cloud accounts to other cloud identities within the same provider (e.g., AWS, Azure) using snapshot sharing, S3 bucket policy updates, or SAS URI generation.
```
`DET0573 / AN1581` · Platforms: IaaS, Office Suite, SaaS · Log sources: Cloud Storage Modification (DC0023), Cloud Storage Metadata (DC0027), Application Log Content (DC0038)

```text
Detects user activity that shares or syncs files with external domains via link generation, OneDrive external sharing, or file transfer actions involving non-whitelisted partner tenants.
```
`DET0573 / AN1582` · Platforms: IaaS, Office Suite, SaaS · Log sources: Cloud Storage Modification (DC0023), Cloud Storage Metadata (DC0027)

```text
Detects use of built-in SaaS sharing mechanisms to transfer ownership or share access of critical data to external tenants or untrusted users through API calls or link generation features.
```

### T1567 — Exfiltration Over Web Service
`DET0548 / AN1511` · Platforms: ESXi, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032), Network Connection Creation (DC0082), File Creation (DC0039)

```text
Processes that normally do not initiate network communications suddenly making outbound HTTPS connections with high outbound-to-inbound data ratios. Defender view: correlation between process creation logs (e.g., Word, Excel, PowerShell) and subsequent anomalous network traffic volumes toward common web services (Dropbox, Google Drive, OneDrive).
```
`DET0548 / AN1512` · Platforms: ESXi, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Command Execution (DC0064), File Access (DC0055), Network Traffic Flow (DC0078)

```text
Processes (tar, curl, python scripts) accessing large file sets and initiating outbound HTTPS POST requests with payload sizes inconsistent with baseline activity. Defender perspective: detect abnormal sequence of file archival followed by encrypted uploads to external web services.
```
`DET0548 / AN1513` · Platforms: ESXi, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032), File Access (DC0055), Network Traffic Content (DC0085)

```text
Office apps or scripts writing files followed by xattr manipulation (to evade quarantine) and subsequent HTTPS uploads. Defender perspective: anomalous file modification + outbound TLS traffic originating from non-networking apps (Word, Excel, Preview).
```
`DET0548 / AN1514` · Platforms: ESXi, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038), Network Traffic Content (DC0085)

```text
Abnormal API calls from user accounts invoking file upload endpoints outside normal baselines (M365, Google Drive, Box). Defender perspective: monitor unified audit logs for elevated frequency of Upload, Create, or Copy operations from compromised accounts.
```
`DET0548 / AN1515` · Platforms: ESXi, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Network Connection Creation (DC0082), File Access (DC0055)

```text
ESXi guest OS or management interface processes establishing unexpected external HTTPS connections. Defender perspective: monitor vmx or hostd processes making outbound web requests with significant data transfer.
```

### T1567.001 — Exfiltration Over Web Service: Exfiltration to Code Repository
`DET0318 / AN0895` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Access (DC0055), Network Connection Creation (DC0082), Process Creation (DC0032)

```text
Processes such as PowerShell, Git, or curl initiating outbound HTTPS POST requests to known code repository APIs (e.g., github.com, gitlab.com) immediately following large file reads. Defender view: correlation between file access of sensitive directories (e.g., Documents, Finance) and abnormal data uploads to repository domains.
```
`DET0318 / AN0896` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064), File Access (DC0055), Network Traffic Flow (DC0078)

```text
Processes like git, curl, or python scripts executing commands that package files (tar, gzip) followed by HTTPS uploads to code repository endpoints. Defender view: detect unusual git push activity or scripted HTTPS requests outside normal developer work hours.
```
`DET0318 / AN0897` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Access (DC0055), Network Traffic Content (DC0085)

```text
Office or scripting applications initiating unusual HTTPS traffic to code repository APIs with high outbound-to-inbound ratios. Defender perspective: monitor for sensitive file access in combination with network connections to github.com, gitlab.com, or bitbucket.org.
```
`DET0318 / AN0898` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Access (DC0055), Network Traffic Flow (DC0078)

```text
ESXi host processes (vmx, hostd) initiating HTTPS sessions toward external code repositories. Defender perspective: detect datastore reads followed by outbound web traffic inconsistent with administrative baselines.
```

### T1567.002 — Exfiltration Over Web Service: Exfiltration to Cloud Storage
`DET0570 / AN1571` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Access (DC0055), Network Connection Creation (DC0082), Process Creation (DC0032)

```text
Unusual processes (e.g., powershell.exe, excel.exe) accessing large local files and subsequently initiating HTTPS POST requests to domains associated with cloud storage services (e.g., dropbox.com, drive.google.com, box.com). Defender perspective: correlation between file reads in sensitive directories and high outbound traffic volume to known storage APIs.
```
`DET0570 / AN1572` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064), File Access (DC0055), Network Traffic Flow (DC0078)

```text
Processes such as curl, wget, rclone, or custom scripts executing uploads to cloud storage endpoints. Defender perspective: detect chained events where tar/gzip is executed to compress files followed by HTTPS PUT/POST requests to known storage services.
```
`DET0570 / AN1573` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Access (DC0055), Network Traffic Content (DC0085)

```text
Applications or scripts invoking cloud storage APIs (Dropbox sync, iCloud, Google Drive client) in unexpected contexts. Defender perspective: detect sensitive file reads by non-standard applications followed by unusual encrypted uploads to external cloud storage domains.
```
`DET0570 / AN1574` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Access (DC0055), Network Traffic Flow (DC0078)

```text
Unusual ESXi processes (vmx, hostd) reading datastore files and generating outbound HTTPS traffic toward external cloud storage endpoints. Defender perspective: anomalous datastore activity followed by network transfers to Dropbox, AWS S3, or other storage services.
```

### T1567.003 — Exfiltration Over Web Service: Exfiltration to Text Storage Sites
`DET0284 / AN0787` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Access (DC0055), Network Connection Creation (DC0082), Process Creation (DC0032)

```text
Unexpected processes (e.g., powershell.exe, wscript.exe, office apps) initiating HTTP POST/PUT requests to text storage domains like pastebin.com or hastebin.com, particularly when preceded by file access in sensitive directories. Defender perspective: correlation of process lineage, large clipboard/file read operations, and outbound uploads to text storage services.
```
`DET0284 / AN0788` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Command Execution (DC0064), File Access (DC0055), Network Traffic Content (DC0085)

```text
Use of curl, wget, or custom scripts to POST data to pastebin-like services. Defender perspective: identify chained behavior where files are compressed/read followed by HTTPS POST requests to text-sharing endpoints.
```
`DET0284 / AN0789` · Platforms: ESXi, Linux, Windows, macOS · Log sources: Process Creation (DC0032), File Access (DC0055), Network Traffic Flow (DC0078)

```text
Processes such as osascript, curl, or office applications sending data to text storage APIs/domains. Defender perspective: anomalous clipboard or file reads by unexpected applications immediately followed by outbound HTTPS requests to pastebin-like services.
```
`DET0284 / AN0790` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Access (DC0055), Network Traffic Content (DC0085)

```text
ESXi services (vmx, hostd) generating outbound HTTPS POST requests to text storage sites. Defender perspective: anomalous datastore or log reads chained with traffic to pastebin-like destinations.
```

### T1567.004 — Exfiltration Over Web Service: Exfiltration Over Webhook
`DET0153 / AN0436` · Platforms: ESXi, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032), Network Connection Creation (DC0082), File Access (DC0055)

```text
Unusual processes (e.g., powershell.exe, wscript.exe, mshta.exe) posting data to webhook endpoints (Discord, Slack, webhook.site) using HTTP POST/PUT requests. Defender perspective: suspicious process lineage followed by outbound HTTPS traffic to webhook domains.
```
`DET0153 / AN0437` · Platforms: ESXi, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Command Execution (DC0064), File Access (DC0055), Network Traffic Content (DC0085)

```text
Processes such as curl, wget, or custom scripts initiating POST requests to webhook endpoints with encoded or bulk data. Defender perspective: abnormal chaining of file compression or access followed by outbound data to webhook URLs.
```
`DET0153 / AN0438` · Platforms: ESXi, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032), File Access (DC0055), Network Traffic Flow (DC0078)

```text
Unexpected apps or scripts (osascript, curl, Automator workflows) exfiltrating data via webhooks. Defender perspective: correlation of clipboard/file read operations followed by HTTPS POST traffic to webhook services.
```
`DET0153 / AN0439` · Platforms: ESXi, Linux, Office Suite, SaaS, Windows, macOS · Log sources: File Access (DC0055), Network Traffic Content (DC0085)

```text
VMware services or management daemons generating HTTP POST requests to webhook endpoints, chained with unusual datastore or log access. Defender perspective: exfiltration from VM logs or disk images over webhook URLs.
```
`DET0153 / AN0440` · Platforms: ESXi, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038), Network Traffic Flow (DC0078)

```text
Suspicious SaaS tenant activity involving webhook configurations pointing to external or untrusted domains. Defender perspective: repeated automated exports or suspicious webhook endpoint registrations.
```


# Impact (TA0040)

### T1485 — Data Destruction
`DET0146 / AN0411` · Platforms: Containers, ESXi, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); File Deletion (DC0040)

```text
Adversary spawns command-line tools (e.g., del, cipher /w, SDelete) or scripts to recursively delete or overwrite user/system files. This may be correlated with abnormal file IO activity, registry writes, or tampering in critical system directories.
```

`DET0146 / AN0412` · Platforms: Containers, ESXi, IaaS, Linux, Windows, macOS · Log sources: File Deletion (DC0040); Process Creation (DC0032)

```text
Massive recursive deletions or overwrites via rm -rf, shred, dd, or wiper binaries. May include unlink syscalls, deletion of known config/data paths, or sequential overwrite patterns.
```

`DET0146 / AN0413` · Platforms: Containers, ESXi, IaaS, Linux, Windows, macOS · Log sources: File Deletion (DC0040); Process Termination (DC0033)

```text
Destruction via rm -rf, overwrite with dd or srm, often executed by script in /tmp or /private/tmp, may also involve file overwrite to political or decoy image data.
```

`DET0146 / AN0414` · Platforms: Containers, ESXi, IaaS, Linux, Windows, macOS · Log sources: Cloud Storage Deletion (DC0022)

```text
Adversary deletes critical infrastructure: EC2 instances, S3 buckets, snapshots, or volumes using elevated IAM credentials. Frequently includes batch API calls with Delete* or TerminateInstances.
```

`DET0146 / AN0415` · Platforms: Containers, ESXi, IaaS, Linux, Windows, macOS · Log sources: Volume Deletion (DC0098)

```text
Adversary destroys virtual disks (VMDK), images, or VMs by invoking vim-cmd, deleting datastore contents, or purging snapshots.
```

`DET0146 / AN0416` · Platforms: Containers, ESXi, IaaS, Linux, Windows, macOS · Log sources: File Deletion (DC0040); Command Execution (DC0064)

```text
Container process executes destructive file operations inside volume mounts or host paths. Includes rm -rf /mnt/volumes/, container breakout followed by host deletion attempts.
```

### T1485.001 — Lifecycle-Triggered Deletion
`DET0041 / AN0117` · Platforms: IaaS · Log sources: Cloud Storage Modification (DC0023)

```text
Adversary with write access to storage modifies lifecycle policies (e.g., via PutBucketLifecycle) to schedule rapid object deletion across one or more storage buckets. This is often used to trigger impact (destruction), remove logs (defense evasion), or force extortion (ransomware).
```

### T1486 — Data Encrypted for Impact
`DET0215 / AN0602` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Creation (DC0039); File Modification (DC0061)

```text
High-frequency file write operations using uncommon extensions, followed by ransom note creation, registry tampering, or shadow copy deletion. Often uses CLI tools like vssadmin, wbadmin, cipher, or PowerShell.
```

`DET0215 / AN0603` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: File Modification (DC0061); Process Creation (DC0032)

```text
Encryption via custom or open-source tools (e.g., openssl, gpg, aescrypt) recursively targeting user or system directories. Also includes overwrite of existing data and ransom note drops.
```

`DET0215 / AN0604` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: File Modification (DC0061); Process Creation (DC0032)

```text
Userland or kernel-level ransomware encrypting user files (Documents, Desktop) using `srm`, `gpg`, or compiled payloads. Often correlated with ransom note creation in multiple directories.
```

`DET0215 / AN0605` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: File Modification (DC0061); Command Execution (DC0064)

```text
Ransomware encrypts .vmdk, .vmx, .log, or VM config files in VMFS datastores. May rename to .locked or delete/overwrite with encrypted versions. Often correlates with shell commands run through `dcui`, SSH, or vSphere.
```

`DET0215 / AN0606` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Cloud Storage Modification (DC0023)

```text
Encryption of cloud storage objects (e.g., S3 buckets) via Server-Side Encryption (SSE-C) or by replacing objects with encrypted variants. May include API patterns like PutObject with SSE-C headers.
```

### T1489 — Service Stop
`DET0021 / AN0061` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Logon Session Metadata (DC0088); Service Creation (DC0060); Service Metadata (DC0041)

```text
Adversary disables or stops critical services (e.g., Exchange, SQL, AV, endpoint monitoring) using native utilities or API calls, often preceding destructive actions (T1485, T1486). Behavioral chain: Elevated execution context + stop-service or sc.exe or ChangeServiceConfigW + terminated or disabled service + possible follow-up file manipulation.
```

`DET0021 / AN0062` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Deletion (DC0040); Service Metadata (DC0041)

```text
Adversary executes systemctl or service stop targeting high-value services (e.g., mysql, sshd), possibly followed by rm or shred against data stores. Behavioral chain: sudo/su usage + stop command + /var/log/messages or syslog entries + file access/delete.
```

`DET0021 / AN0063` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Service Metadata (DC0041); Process Creation (DC0032)

```text
Use of launchctl to stop services or kill critical background processes (e.g., securityd, com.apple.*), typically followed by command-line tools like rm or diskutil. Behavioral chain: Terminal or remote shell + launchctl bootout/disable + process termination + follow-on modification.
```

`DET0021 / AN0064` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Service Metadata (DC0041); Process Termination (DC0033)

```text
Attacker disables VM-related services or stops VMs forcibly to target vmdk or logs. Behavioral chain: esxcli or vim-cmd stop + audit log showing user privilege use + datastore file manipulation.
```

### T1490 — Inhibit System Recovery
`DET0329 / AN0933` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); File Deletion (DC0040); Service Metadata (DC0041); Windows Registry Key Modification (DC0063)

```text
Process chains that use native utilities (vssadmin, wbadmin, diskshadow, bcdedit, REAgentC, wmic) with arguments to delete shadow copies, disable recovery, or remove backup catalogs
```

`DET0329 / AN0934` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); File Deletion (DC0040)

```text
Shell utilities or scripts deleting /etc/systemd/system/rescue.target, /etc/fstab backups, or /boot/efi partitions; chattr used to block snapshot auto-recovery
```

`DET0329 / AN0935` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Snapshot Deletion (DC0049)

```text
ESXi shell or vim-cmd execution that deletes all VM snapshots using vmsvc/snapshot.removeall or rm on snapshot paths
```

`DET0329 / AN0936` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064)

```text
Execution of erase, format, and reload in immediate sequence from a privileged AAA session
```

`DET0329 / AN0937` · Platforms: Containers, ESXi, IaaS, Linux, Network Devices, Windows, macOS · Log sources: Snapshot Deletion (DC0049); Cloud Storage Deletion (DC0022)

```text
Cloud API calls disabling snapshot scheduling, backup policies, versioning, followed by DeleteSnapshot/DeleteVolume operations
```

### T1491 — Defacement
`DET0238 / AN0662` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: File Modification (DC0061); Process Creation (DC0032); Application Log Content (DC0038)

```text
Adversary modifies website or application-hosted content via unauthorized file changes or script injections, often by exploiting web servers or CMS access.
```

`DET0238 / AN0663` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: File Modification (DC0061); Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Adversary gains shell access or uploads a malicious script to deface hosted web content in Nginx, Apache, or other services.
```

`DET0238 / AN0664` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); File Modification (DC0061)

```text
Adversary modifies internal or external site content through manipulated application bundles, hosted content, or web server configs.
```

`DET0238 / AN0665` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: File Modification (DC0061)

```text
Adversary defaces internal VM-hosted portals or web UIs by modifying static content on datastore-mounted paths.
```

`DET0238 / AN0666` · Platforms: ESXi, IaaS, Linux, Windows, macOS · Log sources: File Creation (DC0039); Cloud Storage Access (DC0025)

```text
Adversary uses compromised instance credentials or web application access to deface content hosted in S3 buckets, Azure Blob Storage, or GCP Buckets.
```

### T1491.001 — Internal Defacement
`DET0082 / AN0229` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Access (DC0055); File Creation (DC0039); File Modification (DC0061); Process Creation (DC0032)

```text
Adversary modifies internal UI messages (e.g., login banners, desktop wallpapers) or hosted intranet web pages by creating or altering content files using scripts or unauthorized access. Often preceded by privilege escalation or web shell deployment.
```

`DET0082 / AN0230` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Modification (DC0061); Process Creation (DC0032); User Account Modification (DC0010)

```text
Adversary leverages root or sudo access to alter system banners, web content directories (e.g., /var/www/html), or login configurations (/etc/issue). File creation or overwrites may coincide with suspicious script execution or cron job activity.
```

`DET0082 / AN0231` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Modification (DC0061); Script Execution (DC0029)

```text
Modification of user desktop backgrounds, login screen messages, or system banners by adversaries using admin privileges or script execution. May coincide with tampering in /Library/Desktop Pictures/ or use of AppleScript.
```

`DET0082 / AN0232` · Platforms: ESXi, Linux, Windows, macOS · Log sources: File Modification (DC0061); Command Execution (DC0064)

```text
Adversary modifies ESXi host login banner or MOTD file (/etc/motd), either through SSH or host console access. May involve configuration file overwrite or API calls from compromised vSphere clients.
```

### T1491.002 — External Defacement
`DET0590 / AN1622` · Platforms: IaaS, Linux, Windows, macOS · Log sources: File Modification (DC0061); Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Adversary modifies externally-facing web content by accessing and overwriting hosted HTML/JS/CSS files, typically following web shell deployment, credential abuse, or exploitation of web application vulnerabilities.
```

`DET0590 / AN1623` · Platforms: IaaS, Linux, Windows, macOS · Log sources: File Modification (DC0061); Logon Session Metadata (DC0088); Network Traffic Content (DC0085)

```text
Adversary compromises a Linux-based web server and modifies hosted web files by exploiting upload vulnerabilities, remote code execution, or replacing index.html via SSH/webshell.
```

`DET0590 / AN1624` · Platforms: IaaS, Linux, Windows, macOS · Log sources: File Modification (DC0061); Logon Session Metadata (DC0088)

```text
Adversary modifies web-facing content on macOS via web development environments like MAMP or misconfigured Apache instances, typically with access to the hosting user account or via persistence tools.
```

`DET0590 / AN1625` · Platforms: IaaS, Linux, Windows, macOS · Log sources: File Creation (DC0039); Cloud Storage Enumeration (DC0017); Cloud Storage Access (DC0025)

```text
Adversary modifies content in cloud-hosted websites (e.g., AWS S3-backed, Azure Blob-hosted sites) by gaining access to management consoles or APIs and uploading altered HTML/JS files.
```

### T1495 — Firmware Corruption
`DET0167 / AN0474` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Driver Load (DC0079); Firmware Modification (DC0004)

```text
Firmware flash utility invoked with elevated privileges followed by raw access to firmware device path or changes to boot configuration.
```

`DET0167 / AN0475` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Firmware Modification (DC0004); Process Creation (DC0032)

```text
Direct write access to /dev/mem or /sys/firmware combined with usage of firmware flashing utilities (e.g., flashrom).
```

`DET0167 / AN0476` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Firmware Modification (DC0004)

```text
EFI updates executed via system processes or binaries outside of expected patch windows or using unsigned firmware packages.
```

`DET0167 / AN0477` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Network Traffic Content (DC0085); Firmware Modification (DC0004)

```text
Firmware image uploaded via TFTP/SCP or web interface followed by reboot or unexpected loss of connectivity.
```

### T1496 — Resource Hijacking
`DET0267 / AN0741` · Platforms: Containers, IaaS, Linux, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); Host Status (DC0018); Network Connection Creation (DC0082)

```text
Persistent high CPU utilization combined with suspicious command-line execution (e.g., mining tools or obfuscated scripts) and outbound connections to mining/proxy networks.
```

`DET0267 / AN0742` · Platforms: Containers, IaaS, Linux, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); Host Status (DC0018); Network Traffic Flow (DC0078)

```text
Abnormal CPU/memory usage by unauthorized processes with outbound connections to known mining pools or using cron jobs/scripts to maintain persistence.
```

`DET0267 / AN0743` · Platforms: Containers, IaaS, Linux, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Background launch agents/daemons with high CPU use and network access to external mining services.
```

`DET0267 / AN0744` · Platforms: Containers, IaaS, Linux, SaaS, Windows, macOS · Log sources: Instance Start (DC0080); Host Status (DC0018); Network Traffic Flow (DC0078)

```text
Sudden spikes in cloud VM CPU usage with outbound traffic to mining pools and unauthorized instance creation.
```

`DET0267 / AN0745` · Platforms: Containers, IaaS, Linux, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); Host Status (DC0018); Network Traffic Flow (DC0078)

```text
High CPU usage by unauthorized containers running mining binaries or public proxy tools.
```

`DET0267 / AN0746` · Platforms: Containers, IaaS, Linux, SaaS, Windows, macOS · Log sources: Cloud Service Modification (DC0069); Application Log Content (DC0038)

```text
Abuse of cloud messaging platforms to send mass spam or consume quota-based resources.
```

### T1496.001 — Compute Hijacking
`DET0540 / AN1489` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Connection Creation (DC0082); Scheduled Job Creation (DC0001)

```text
Sustained execution of resource-intensive processes (e.g., cryptocurrency miners), often launched via scheduled tasks, WMI, or PowerShell. These processes frequently establish persistent external connections and attempt to evade detection using masqueraded or renamed binaries.
```

`DET0540 / AN1490` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078); Scheduled Job Creation (DC0001)

```text
Unusual long-running processes consuming high CPU cycles (e.g., via 'top' or 'ps') initiated via cron, shell scripts, or Docker. Connections to known mining pools or DNS over HTTPS usage as evasion.
```

`DET0540 / AN1491` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Persistent or background daemons (e.g., plist or launchd jobs) spawning high-CPU processes like xmrig or cpuminer. Outbound encrypted traffic to IPs/domains commonly used by mining proxies.
```

`DET0540 / AN1492` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Container Creation (DC0072); Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
Ephemeral or unauthorized container instantiation using public images (e.g., from DockerHub) that initiate high CPU usage shortly after startup. Often scheduled via Kubernetes or Docker socket abuse.
```

`DET0540 / AN1493` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Instance Start (DC0080); Host Status (DC0018)

```text
Unauthorized instance creation in unmonitored or unused regions. Burst of compute-intensive jobs in spot instances or sudden spike in resource usage in legitimate VMs.
```

### T1496.002 — Bandwidth Hijacking
`DET0028 / AN0080` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032)

```text
Processes invoking network-intensive child processes or uploading large data volumes, often from non-standard user or system contexts, with evidence of long-duration TCP/UDP sessions to unusual destinations.
```

`DET0028 / AN0081` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
User-initiated processes generating sustained outbound traffic over common or non-standard ports, often outside business hours, potentially linked to scanning or proxyjacking. Includes curl, wget, masscan, or proxy clients.
```

`DET0028 / AN0082` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Network Traffic Content (DC0085); Process Creation (DC0032)

```text
Suspicious long-lived or high-throughput connections by non-Apple signed apps or processes not commonly associated with network uploads. Detect background processes using open sockets for data egress.
```

`DET0028 / AN0083` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Containerized apps or sidecar containers generating excessive outbound traffic or being leveraged for proxy networks. Includes sudden increases in network interface stats, especially in dormant or low-util apps.
```

`DET0028 / AN0084` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Instance Start (DC0080); Network Traffic Flow (DC0078)

```text
Virtual instances or workloads generating sustained outbound data rates, often to TOR, VPN, or proxy endpoints. Often coincides with unusual IAM usage or deployed scripts (e.g., cron jobs using proxy clients).
```

### T1496.003 — SMS Pumping
`DET0156 / AN0443` · Platforms: SaaS · Log sources: Application Log Content (DC0038); User Account Authentication (DC0002)

```text
Automated and repetitive triggering of SMS messages through OTP/account verification fields on SaaS platforms, leveraging background messaging APIs such as Twilio, AWS SNS, or Amazon Cognito to generate traffic toward attacker-controlled numbers.
```

### T1496.004 — Cloud Service Hijacking
`DET0147 / AN0417` · Platforms: SaaS · Log sources: Cloud Service Modification (DC0069); Application Log Content (DC0038); User Account Metadata (DC0013)

```text
Adversary gains access to cloud-hosted services such as AWS SES, SNS, or OpenAI API, enables or modifies usage policies, and initiates resource-intensive actions (e.g., mass email/SMS or LLM queries), often from unauthorized regions or under anomalous identity conditions.
```

### T1498 — Network Denial of Service
`DET0518 / AN1434` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032)

```text
Executable or script generating large outbound network traffic targeting remote hosts or known amplification ports
```

`DET0518 / AN1435` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
Flooding tools like hping3 or nping sending large volumes of packets across multiple ports or IPs
```

### T1498.001 — Direct Network Flood
`DET0343 / AN0969` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Process Creation (DC0032)

```text
High-volume packet generation by local processes (e.g., PowerShell, cmd, curl.exe) or network service processes resulting in excessive outbound traffic over short time window, correlated with abnormal resource usage or degraded host responsiveness.
```

`DET0343 / AN0970` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Process Creation (DC0032)

```text
Kernel or userland processes generating high-rate network traffic (ICMP, UDP, TCP SYN) beyond expected interface throughput or user behavior norms.
```

`DET0343 / AN0971` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
Excessive outbound traffic via ping, curl, or custom scripts indicating flooding behavior, especially with no UI context or user interaction.
```

`DET0343 / AN0972` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078); Host Status (DC0018)

```text
VM or cloud instance generating anomalously high network egress targeting same destination IP or service, especially using stateless protocols.
```

### T1498.002 — Reflection Amplification
`DET0408 / AN1140` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); Host Status (DC0018)

```text
Outbound spoofed traffic to known amplification protocols (e.g., DNS, NTP, Memcached) combined with abnormal network traffic volume targeting remote reflectors, resulting in disproportionate traffic returned to a victim
```

`DET0408 / AN1141` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Command Execution (DC0064); Network Traffic Flow (DC0078); Host Status (DC0018)

```text
Spoofed outbound packets sent to amplification services from command-line tools or scripts, combined with abnormal outbound packet volume on known reflector ports
```

`DET0408 / AN1142` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078)

```text
Command-line initiated UDP traffic bursts to external reflection amplification ports using built-in scripting or binaries with network anomalies
```

`DET0408 / AN1143` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Firewall Rule Modification (DC0051); Network Traffic Flow (DC0078); Host Status (DC0018)

```text
Cloud-hosted VM or container generates spoofed UDP requests to third-party services on known amplifier ports, with high outbound-to-inbound traffic ratios in VPC Flow Logs
```

### T1499 — Endpoint Denial of Service
`DET0208 / AN0584` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Application Log Content (DC0038); Host Status (DC0018)

```text
Excessive resource exhaustion or service crash induced by processes launched by users or scripts that rapidly consume CPU/memory or attempt malformed service interactions.
```

`DET0208 / AN0585` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Host Status (DC0018); Application Log Content (DC0038)

```text
Malicious script or binary causes repeated kernel panics, OOM kills, or systemd service restarts targeting services like nginx, httpd, sshd.
```

`DET0208 / AN0586` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Application Log Content (DC0038); Host Status (DC0018)

```text
Adversary launches high-entropy process or malformed app bundle causing repeated application crashes and system slowdowns.
```

`DET0208 / AN0587` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Host Status (DC0018); Instance Start (DC0080); Network Traffic Flow (DC0078)

```text
Instance enters degraded/unhealthy state due to abnormal process load or memory exhaustion, often caused by automation or script-based attacks.
```

`DET0208 / AN0588` · Platforms: Containers, IaaS, Linux, Windows, macOS · Log sources: Host Status (DC0018); Application Log Content (DC0038)

```text
Container orchestrator logs show crashlooping pods, repeated resource exhaustion, or malicious binaries with infinite loops consuming systemd/cgroup limits.
```

### T1499.001 — OS Exhaustion Flood
`DET0356 / AN1012` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Host Status (DC0018); Network Traffic Content (DC0085)

```text
Burst of incomplete TCP handshakes (e.g., SYN floods) or uncorrelated ACK packets targeting the state table resulting in OS resource exhaustion.
```

`DET0356 / AN1013` · Platforms: Linux, Windows, macOS · Log sources: Process Creation (DC0032); Network Traffic Flow (DC0078); Host Status (DC0018)

```text
Flood of spoofed SYN or ACK packets causing exhaustion of OS TCP state table, potentially via user-space utilities or kernel-level DoS agents.
```

`DET0356 / AN1014` · Platforms: Linux, Windows, macOS · Log sources: Host Status (DC0018); Process Creation (DC0032); Network Traffic Content (DC0085)

```text
Adversary tool/script issuing mass SYN/ACK floods that degrade OS responsiveness and interrupt service response on macOS endpoints.
```

### T1499.002 — Service Exhaustion Flood
`DET0173 / AN0489` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Application Log Content (DC0038); Network Connection Creation (DC0082); Host Status (DC0018)

```text
High-frequency, repetitive service requests (e.g., HTTP, TLS renegotiation) originating from a single or small set of source IPs targeting endpoint web services or application ports, leading to exhaustion of CPU or memory on targeted Windows services.
```

`DET0173 / AN0490` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Process Access (DC0035); Network Traffic Flow (DC0078); Application Log Content (DC0038)

```text
Excessive inbound HTTP or TLS connections to services such as Apache or Nginx, causing worker thread exhaustion or segmentation faults.
```

`DET0173 / AN0491` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Host Status (DC0018); Network Traffic Content (DC0085)

```text
Flood of incoming TLS or HTTP(S) connections to macOS-hosted services (e.g., MAMP, Apache), causing high CPU usage and system unresponsiveness.
```

`DET0173 / AN0492` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Firewall Rule Modification (DC0051); Network Traffic Flow (DC0078); Host Status (DC0018)

```text
Automated or scripted HTTP/TLS flooding from one VM or cloud instance against another service, exploiting compute-based billing or exhaustion of service infrastructure.
```

### T1499.003 — Application Exhaustion Flood
`DET0415 / AN1165` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Application Log Content (DC0038); Process Creation (DC0032); Host Status (DC0018)

```text
Repeated invocation of high-resource application endpoints or GUI components causing CPU and memory spikes, logged as elevated request volumes, prolonged handle locks, or frequent crash recoveries.
```

`DET0415 / AN1166` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Process Creation (DC0032); Application Log Content (DC0038); Network Traffic Content (DC0085)

```text
Automated scripts or repeated CLI/API requests that trigger application backends to consume high CPU or memory (e.g., Apache/PHP, MySQL, mail servers), resulting in syslog errors and excessive process spawning.
```

`DET0415 / AN1167` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Application Log Content (DC0038); Process Creation (DC0032)

```text
Repetitive triggering of GUI or backend application workflows that cause increased CPU/memory usage, logged in unified logs as spin reports or crash dumps.
```

`DET0415 / AN1168` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Application Log Content (DC0038); Cloud Service Metadata (DC0070); Host Status (DC0018)

```text
Automated abuse of cloud-hosted applications (e.g., web apps, REST endpoints, internal APIs) causing compute exhaustion, high 5xx error rates, or frequent autoscaling triggers logged in app insights or cloudwatch.
```

### T1499.004 — Application or System Exploitation
`DET0304 / AN0850` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Application Log Content (DC0038); Process Creation (DC0032); Service Creation (DC0060)

```text
Exploitation of system or application vulnerability (e.g., CVE-based exploit) followed by service crash, restart, or repeated failure within a short time frame, impacting application/system availability.
```

`DET0304 / AN0851` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Process Termination (DC0033); Application Log Content (DC0038); Network Traffic Content (DC0085)

```text
User or remote input triggers application crash or segmentation fault (e.g., SIGSEGV) with service recovery attempts, observed via audit logs and systemd journaling.
```

`DET0304 / AN0852` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Application Log Content (DC0038); Process Creation (DC0032)

```text
Application crash or repeated restart cycle triggered by malformed input or exploit file, observed via unified logs and process crash monitoring.
```

`DET0304 / AN0853` · Platforms: IaaS, Linux, Windows, macOS · Log sources: Instance Stop (DC0089); Application Log Content (DC0038); Network Traffic Content (DC0085)

```text
Cloud workload exploitation leads to repeated container, service, or VM termination/restart, typically associated with CVE-based crash triggers or fuzzed payloads.
```

### T1529 — System Shutdown/Reboot
`DET0559 / AN1538` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Host Status (DC0018); Process Creation (DC0032)

```text
Correlate process execution of shutdown/reboot commands (e.g., shutdown.exe, restart-computer) with host status change logs (Event IDs 1074, 6006) and absence of related administrative context (e.g., user not in Helpdesk group).
```

`DET0559 / AN1539` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Host Status (DC0018)

```text
Detect 'shutdown', 'reboot', or 'systemctl poweroff' executions with auditd/syslog and absence of scheduled maintenance windows or approved user context.
```

`DET0559 / AN1540` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Process Creation (DC0032); Host Status (DC0018)

```text
Identify use of 'shutdown', 'reboot', or 'osascript' system shutdown invocations within unified logs and track unexpected shutdown sequences initiated by GUI or script. Cross-reference with user activity or absence thereof.
```

`DET0559 / AN1541` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Host Status (DC0018); Command Execution (DC0064)

```text
Detect commands such as 'esxcli system shutdown' or 'vim-cmd vmsvc/power.shutdown' executed outside of maintenance windows or via unusual users. Reboot logs in hostd.log and shell logs should be correlated.
```

`DET0559 / AN1542` · Platforms: ESXi, Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Host Status (DC0018)

```text
Monitor CLI 'reload' commands issued without scheduled maintenance, and correlate to TACACS+/AAA logs for privilege validation.
```

### T1531 — Account Access Removal
`DET0120 / AN0334` · Platforms: ESXi, IaaS, Linux, Office Suite, SaaS, Windows, macOS · Log sources: User Account Modification (DC0010); Process Creation (DC0032)

```text
Correlated user account modification (reset, disable, deletion) events with anomalous process lineage (e.g., PowerShell or net.exe from an interactive session), especially outside of IT admin change windows or by non-admin users.
```

`DET0120 / AN0335` · Platforms: ESXi, IaaS, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); User Account Authentication (DC0002)

```text
Password changes or account deletions via 'passwd', 'userdel', or 'chage' preceded by interactive shell or remote command execution from non-privileged accounts.
```

`DET0120 / AN0336` · Platforms: ESXi, IaaS, Linux, Office Suite, SaaS, Windows, macOS · Log sources: Command Execution (DC0064); User Account Authentication (DC0002)

```text
Execution of dscl or sysadminctl commands to disable, delete, or modify users combined with anomalous process ancestry or terminal session launch.
```

`DET0120 / AN0337` · Platforms: ESXi, IaaS, Linux, Office Suite, SaaS, Windows, macOS · Log sources: User Account Deletion (DC0009); User Account Authentication (DC0002)

```text
Invocation of esxcli 'system account remove' from vCLI, SSH, or vSphere API with anomalous user access or outside maintenance windows.
```

`DET0120 / AN0338` · Platforms: ESXi, IaaS, Linux, Office Suite, SaaS, Windows, macOS · Log sources: User Account Deletion (DC0009); User Account Authentication (DC0002)

```text
O365 UnifiedAuditLog entries for Remove-Mailbox or Set-Mailbox with account disable or delete actions correlated with suspicious login locations or MFA bypass.
```

`DET0120 / AN0339` · Platforms: ESXi, IaaS, Linux, Office Suite, SaaS, Windows, macOS · Log sources: User Account Modification (DC0010)

```text
Deletion or disablement of user accounts in platforms like Okta, Salesforce, or Zoom with anomalies in admin session attributes or mass actions within short duration.
```

### T1561 — Disk Wipe
`DET0137 / AN0384` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: User Account Metadata (DC0013); Drive Modification (DC0046); Driver Load (DC0079)

```text
Unusual direct disk access attempts (e.g., use of \.\PhysicalDrive notation), abnormal writes to MBR/boot sectors, and installation of kernel drivers that grant raw disk access. Correlate anomalous process creation with disk modification attempts and driver loads.
```

`DET0137 / AN0385` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Drive Access (DC0054); Process Creation (DC0032)

```text
Processes invoking destructive commands (dd, shred, wipe) with raw device targets (e.g., /dev/sda, /dev/nvme0n1). Detect direct writes to disk partitions and abnormal superblock or bootloader modifications. Correlate shell execution with subsequent block device I/O.
```

`DET0137 / AN0386` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Drive Modification (DC0046)

```text
Abnormal invocation of diskutil, asr, or low-level APIs (IOKit) to erase/partition drives. Correlate process execution with unified log entries showing destructive disk operations.
```

`DET0137 / AN0387` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); User Account Authentication (DC0002)

```text
Execution of destructive CLI commands such as 'erase startup-config', 'erase flash:' or 'format disk' on routers/switches. Detect privilege level escalation preceding destructive commands.
```

### T1561.001 — Disk Content Wipe
`DET0316 / AN0882` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: User Account Metadata (DC0013); Drive Modification (DC0046); Driver Load (DC0079)

```text
Processes attempting raw disk access via \.\PhysicalDrive paths, abnormal file I/O to MBR/boot sectors, or loading of third-party drivers (e.g., RawDisk) that enable disk overwrite. Correlate process creation, privilege usage, and disk modification events within a short time window.
```

`DET0316 / AN0883` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Drive Access (DC0054); Process Creation (DC0032)

```text
Execution of destructive utilities (dd, shred, wipe) targeting block devices, or processes invoking syscalls to directly overwrite /dev/sd or /dev/nvme partitions. Correlate abnormal file write attempts with shell process execution and block device access.
```

`DET0316 / AN0884` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Drive Modification (DC0046)

```text
Abnormal invocation of diskutil or asr with destructive flags (eraseDisk, zeroDisk), or low-level IOKit calls that overwrite raw disk content. Detect correlation between elevated process execution and disk erase operations.
```

`DET0316 / AN0885` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); User Account Authentication (DC0002)

```text
Execution of CLI commands erasing file systems or storage (erase flash:, format disk, erase nvram:). Detect authentication events followed by destructive commands within the same privileged session.
```

### T1561.002 — Disk Structure Wipe
`DET0297 / AN0827` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: User Account Metadata (DC0013); Drive Modification (DC0046); Driver Load (DC0079)

```text
Processes attempting raw disk access to overwrite sensitive structures such as the MBR or partition table using \.\PhysicalDrive notation. Detection relies on correlating process creation, privilege escalation, and raw sector writes in Sysmon and Security logs.
```

`DET0297 / AN0828` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Drive Access (DC0054); Process Creation (DC0032)

```text
Execution of utilities (dd, hdparm, sgdisk) or custom binaries attempting to overwrite disk boot structures (/dev/sda MBR sector or partition tables). Detection correlates shell execution with syscalls writing to sector 0 or disk metadata blocks.
```

`DET0297 / AN0829` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); Drive Modification (DC0046)

```text
Abnormal invocation of diskutil or asr that modifies partition tables or initializes raw devices. Monitor for IOKit system calls targeting disk headers or EFI boot sectors, correlated with elevated privileges.
```

`DET0297 / AN0830` · Platforms: Linux, Network Devices, Windows, macOS · Log sources: Command Execution (DC0064); User Account Authentication (DC0002)

```text
Execution of destructive CLI commands such as format flash:, format disk, or equivalent vendor-specific commands that erase filesystem structures. Detection correlates AAA logs showing privileged access with immediate format/erase commands.
```

### T1565 — Data Manipulation
`DET0059 / AN0162` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); File Modification (DC0061); File Metadata (DC0059); File Access (DC0055)

```text
Correlate unauthorized or anomalous file modifications, deletions, or metadata changes with suspicious process execution or API calls. Detect abnormal changes to structured data (e.g., database files, logs, financial records) outside expected business process activity.
```

`DET0059 / AN0163` · Platforms: Linux, Windows, macOS · Log sources: File Modification (DC0061); Network Traffic Content (DC0085)

```text
Detect unauthorized manipulation of log files, database entries, or system configuration files through auditd and syslog. Correlate shell commands that alter HISTFILE or data-related processes with abnormal file access patterns.
```

`DET0059 / AN0164` · Platforms: Linux, Windows, macOS · Log sources: File Modification (DC0061); OS API Execution (DC0021)

```text
Detect manipulation of system or application files in /Library, /System, or user data directories using FSEvents and Unified Logs. Identify anomalous process execution modifying plist files, structured data, or logs outside expected update cycles.
```

### T1565.001 — Stored Data Manipulation
`DET0193 / AN0555` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); File Deletion (DC0040); File Metadata (DC0059); File Modification (DC0061)

```text
Identify unauthorized creation, deletion, or modification of business-critical stored data such as Office documents, database files, and log archives. Detect anomalous processes modifying stored data outside of expected workflows (e.g., non-database processes modifying database files).
```

`DET0193 / AN0556` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); File Modification (DC0061)

```text
Detect suspicious file creation, modification, or deletion in stored data directories (e.g., /var/lib/mysql/, /var/log/, mail spools). Identify shell commands interacting directly with structured data files instead of legitimate database utilities.
```

`DET0193 / AN0557` · Platforms: Linux, Windows, macOS · Log sources: File Modification (DC0061); File Deletion (DC0040)

```text
Monitor sensitive data files such as plist-based storage, mail archives, or Office files for unexpected modifications. Detect anomalous processes modifying stored data outside expected update cycles using FSEvents and Unified Logs.
```

### T1565.002 — Transmitted Data Manipulation
`DET0254 / AN0702` · Platforms: Linux, Windows, macOS · Log sources: Network Connection Creation (DC0082); File Metadata (DC0059)

```text
Monitor for anomalies in transmitted data streams, including mismatched file integrity checks, API interception, or man-in-the-middle modifications. Detect unexpected use of APIs that handle network I/O where transmitted data integrity could be manipulated.
```

`DET0254 / AN0703` · Platforms: Linux, Windows, macOS · Log sources: OS API Execution (DC0021); Network Traffic Content (DC0085)

```text
Detect alterations of transmitted data via monitoring syscalls (send, recv, write) or middleware interception. Identify mismatched file hashes when compared at origin vs. destination. Watch for anomalous activity from processes interacting with secure transmission services (e.g., OpenSSL, scp).
```

`DET0254 / AN0704` · Platforms: Linux, Windows, macOS · Log sources: Network Traffic Flow (DC0078); OS API Execution (DC0021)

```text
Monitor system APIs such as CFNetwork and SecureTransport for anomalies in transmitted data streams. Detect mismatches in file hashes or SSL/TLS downgrade attempts that enable manipulation of transmitted data.
```

### T1565.003 — Runtime Data Manipulation
`DET0391 / AN1097` · Platforms: Linux, Windows, macOS · Log sources: File Creation (DC0039); File Metadata (DC0059); Windows Registry Key Modification (DC0063)

```text
Monitor for runtime data manipulations by detecting suspicious modification of application binaries, API hooking, or unexpected behavior from processes responsible for rendering or displaying data. Correlate registry edits, process creation, and unexpected binary hash mismatches.
```

`DET0391 / AN1098` · Platforms: Linux, Windows, macOS · Log sources: File Modification (DC0061); OS API Execution (DC0021)

```text
Detect runtime manipulation by monitoring system calls for modifications to shared libraries, ELF binaries, or environment variables that affect how data is displayed. Look for suspicious writes to application directories and mismatch in binary integrity baselines.
```

`DET0391 / AN1099` · Platforms: Linux, Windows, macOS · Log sources: File Metadata (DC0059); File Modification (DC0061)

```text
Monitor for runtime manipulation by observing changes in application bundles, unexpected signing modifications, and runtime API calls that inject or alter how data is displayed. Detect alterations in CFNetwork or CoreFoundation frameworks responsible for rendering data.
```

### T1657 — Financial Theft
`DET0495 / AN1361` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Logon Session Creation (DC0067); Process Creation (DC0032)

```text
Monitor for anomalous access to financial applications, browser-based banking sessions, or enterprise ERP systems from Windows endpoints. Detect mass emailing of payment instructions, sudden rule changes in Outlook for financial staff, or use of clipboard data exfiltration tied to cryptocurrency wallet addresses.
```

`DET0495 / AN1362` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Command Execution (DC0064); Application Log Content (DC0038)

```text
Monitor server and endpoint logs for unusual outbound network connections to cryptocurrency nodes, unauthorized scripts accessing financial systems, or automation targeting payment file formats. Detect curl/wget activity aimed at exfiltrating transaction data or credentials from financial apps.
```

`DET0495 / AN1363` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Process Creation (DC0032); Application Log Content (DC0038)

```text
Monitor unified logs for access to payment applications, browser plug-ins, or Apple Pay services from non-standard processes. Detect anomalous use of Automator scripts or keychain extraction targeting financial account credentials.
```

`DET0495 / AN1364` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Monitor SaaS financial systems (e.g., QuickBooks, Workday, SAP S/4HANA cloud) for unauthorized access, rule changes, or mass export of financial data. Detect anomalous transfers initiated via SaaS APIs or new MFA-disabled logins targeting finance apps.
```

`DET0495 / AN1365` · Platforms: Linux, Office Suite, SaaS, Windows, macOS · Log sources: Application Log Content (DC0038); File Modification (DC0061)

```text
Monitor email and document management systems for fraudulent invoices, impersonation of vendors, or BEC-style payment redirections. Detect abnormal editing of invoice templates, or emails containing known fraud language combined with attachment delivery.
```

### T1667 — Email Bombing
`DET0355 / AN1008` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Application Log Content (DC0038); File Creation (DC0039)

```text
Detect abnormally high volume of inbound email messages or repetitive attachments being delivered to a single mailbox within a short time window. Defenders should look for anomalous spikes in message counts and repetitive attachment file creation events correlated with targeted users.
```

`DET0355 / AN1009` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: File Creation (DC0039); Application Log Content (DC0038)

```text
Monitor mail server logs (e.g., Postfix, Sendmail) for excessive connections or inbound message counts targeting a single recipient. Correlate with repetitive attachment storage in /var/mail or /var/spool/mail directories.
```

`DET0355 / AN1010` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Application Log Content (DC0038)

```text
Detect abnormal use of email clients (e.g., Outlook, Thunderbird) showing mass arrival of messages or repetitive attachments being locally stored. Correlate message volume with file creation activity in mail cache directories.
```

`DET0355 / AN1011` · Platforms: Linux, Office Suite, Windows, macOS · Log sources: Application Log Content (DC0038); File Creation (DC0039)

```text
Monitor unified logs and Mail.app activity for repetitive incoming messages with attachments. Defenders should look for large volumes of incoming mail stored under ~/Library/Mail with unusual timing or repetitive subjects.
```

