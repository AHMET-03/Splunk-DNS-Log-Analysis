# End-to-End DNS Log Analysis & Threat Hunting (Splunk)

## 🎯 Objective
This project demonstrates a full-cycle security analysis of DNS infrastructure logs. The goal was to ingest raw, unstructured machine data, transform it into actionable intelligence using manual field extraction, and perform threat hunting queries to identify network anomalies.

## 🛠️ Tools & Technologies
* SIEM: Splunk Enterprise (Standalone Environment)
* Data Processing: Regular Expressions (Regex)
* Query Language: Search Processing Language (SPL)
* Dataset: 422,000+ machine-generated DNS logs

---

## 🚀 Project Workflow

### 1. Data Ingestion & Indexing
I successfully ingested a massive dataset of over 422k raw events. During this phase, I defined a custom sourcetype dnslogs to ensure proper event breaking and time-stamping, which is critical for accurate forensic timelines.

![Data Ingestion](Data%20Ingestion.png.png)

### 2. Manual Field Extraction (The "Parsing" Phase)
Raw DNS logs are often unstructured. I utilized the Splunk Interactive Field Extractor to engineer custom Regular Expressions (Regex). This allowed me to normalize the data by extracting high-value security fields that were not natively recognized, such as:
* src_ip & src_port
* dst_ip & dst_port
* query_domain
* record_type (A, AAAA, PTR, etc.)

![Field Extraction](Regex_field_Extraction.png.png)

### 3. Threat Hunting & Statistical Analysis
With the fields normalized, I developed SPL queries to audit network traffic. By building statistical tables, I was able to monitor communication patterns across critical ports like 53 (DNS) and 5355 (LLMNR). 

This level of visibility is essential for detecting:
* DNS Beaconing: Finding internal hosts talking to suspicious external IPs.
* Unauthorized DNS Servers: Identifying rogue devices acting as DNS resolvers.
* Large Data Exfiltration: Spotting unusually large DNS queries.

![Analysis Table](DNS_Traffic_Table_View.png.png)

---

## 🔍 Sample Hunting Query
I used the following logic to correlate and visualize the top-talking hosts in the network:

```splunk
index=* sourcetype=dnslogs 
| table src_ip, src_port, dst_ip, dst_port, _time
| sort - _time
