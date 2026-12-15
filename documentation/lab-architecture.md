# SOC Home Lab Architecture

## 1. Overview

This project uses a virtualized environment to simulate a Security Operations Center (SOC).

The lab consists of an Ubuntu Server running Wazuh and a Windows 11 virtual machine monitored through the Wazuh agent.

The objective is to collect endpoint telemetry, monitor security events, and investigate potentially suspicious activity.

---

## 2. Lab Infrastructure

| Component | Configuration |
|---|---|
| Physical Host | Dell OptiPlex 7050 |
| Hypervisor | Microsoft Hyper-V |
| SOC Server | Ubuntu Server |
| SIEM Platform | Wazuh |
| Monitoring Dashboard | Wazuh Dashboard |
| Endpoint | Windows 11 Virtual Machine |
| Endpoint Agent | Wazuh Agent |

---

## 3. Lab Architecture

The following diagram illustrates the logical structure of the lab environment.

    DELL OPTIPLEX 7050
       Physical Host
             |
             v
      MICROSOFT HYPER-V
             |
       +-----+-----+
       |           |
       v           v
    UBUNTU       WINDOWS 11
    SERVER       VIRTUAL MACHINE
       |           |
       v           v
    WAZUH       WAZUH AGENT
    MANAGER         |
       |            v
       |       WINDOWS EVENT LOGS
       |            |
       +------------+
             |
             v
      WAZUH DASHBOARD
      Security Monitoring

---

## 4. Data Collection and Monitoring

The Windows 11 endpoint runs the Wazuh agent, which communicates with the Wazuh server to provide endpoint security telemetry.

The Wazuh platform is used to:

- Collect endpoint security events.
- Monitor Windows system activity.
- Review and filter security alerts.
- Investigate potentially suspicious activity.
- Analyze endpoint telemetry.

---

## 5. Current Implementation

The following components have been successfully configured:

- Ubuntu Server deployed in Hyper-V.
- Wazuh platform installed and operational.
- Windows 11 virtual endpoint enrolled.
- Wazuh agent successfully communicating with the server.
- Initial Windows event investigations performed.
