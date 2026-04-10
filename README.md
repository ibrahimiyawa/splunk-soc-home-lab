# SOC Home Lab — Splunk SIEM & Sysmon Threat Hunting

!Splunk Logo (https://img.shields.io/badge/Splunk-Enterprise-blue) 
!Sysmon (https://img.shields.io/badge/Sysmon-Endpoint-blue) 
!Windows (https://img.shields.io/badge/Windows-Event_Logs-green)

A practical Security Operations Center (SOC) home lab built to gain hands-on experience in log ingestion, threat hunting, and blue team operations using Splunk.

## 🎯 Project Overview

This lab demonstrates how to set up a functional SIEM environment for monitoring Windows endpoints. I configured Splunk Enterprise with Universal Forwarder and deployed Sysmon (SwiftOnSecurity config) to collect rich endpoint telemetry. I then simulated real-world attacks and performed threat hunting using SPL queries.

Goal: Build real SOC Analyst skills — alert triage, log analysis, and detection engineering in a controlled environment.

## 🛠️ Technologies Used

- Splunk Enterprise (SIEM)
- Splunk Universal Forwarder
- Sysmon (with SwiftOnSecurity configuration)
- Windows Event Logs (Security, System, Application, Sysmon/Operational)
- SPL (Search Processing Language)
- Attack Simulation (Brute-force, Living-off-the-Land via CMD & PowerShell)

## 📋 Lab Features

- Centralized log collection via Universal Forwarder on port 9997
- High-fidelity endpoint logging with Sysmon
- Detection of:
  - Brute-force login attempts (EventCode=4625)
  - Successful logins (EventCode=4624)
  - Process creation with full command lines (EventCode=1)
  - Suspicious PowerShell activity
- Real attack simulation and hunting queries

## 🧪 Key Queries Used

```spl
# All incoming logs
index=main

# Failed logins (Brute force)
EventCode=4625

# Process creation (Sysmon)
EventCode=1

# Suspicious PowerShell
EventCode=1 powershell.exe CommandLine=*

# Network connections
EventCode=3
