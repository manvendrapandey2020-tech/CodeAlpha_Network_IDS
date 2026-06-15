# Task 4: Network Intrusion Detection System
**Project:** Snort IDS Configuration & Detection Rules  

---

## 1. Project Overview
[cite_start]This project sets up a network-based intrusion detection system (IDS) to monitor network traffic continuously and flag suspicious or malicious activity[cite: 46, 48].

## 2. Custom Snort Detection Rules
[cite_start]Below are custom rules designed to alert system administrators when potential malicious activity or unauthorized scanning is detected on the local network.

### Rule 1: Detect ICMP (Ping) Scan
```text
alert icmp any any -> $HOME_NET any (msg:"ICMP Ping Attempt Detected"; sid:1000001; rev:1;)
