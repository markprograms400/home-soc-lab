# home-soc-lab
A small isolated Security Operations Center lab for collecting Windows telemetry, investigating alerts, and documenting detection tests.

# Objectives
- Deploy a Wazuh manager, indexer, and dashboard on Ubuntu Server.
- Monitor a Windows 11 endpoint with the Wazuh agent and Sysmon
- Gernerate benign, repeatable test events and investigate them in Wazuh
- Document detection logic, evidence, false-positive considerations, and limitations

# Lab architecture
                         VMware Host-only network
                 (isolated private lab; no bridged adapter)

  Kali Linux VM  ─────── Windows-Target VM ─────── Ubuntu Wazuh VM
  controlled tests       Wazuh agent + Sysmon       Manager + Indexer + Dashboard

# Components
System	Role	Key configuration
Ubuntu Server	Wazuh SIEM	Wazuh manager, indexer, dashboard; Host-only adapter
Windows 11	Monitored endpoint	Wazuh agent named windows-target; Sysmon; Host-only adapter
Kali Linux	Controlled test system	Host-only adapter; used only against lab-owned systems

# Data sources
- Windows Security, System, and Application event channels collected by the Wazuh agent.
- Sysmon Operational event channel, configured in the Windows agent ossec.conf:

  <localfile>
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>

- Wazuh alerts and agent status in the dashboard.

# Set up Summary 

- Create the Ubuntu Wazuh VM and install Wazuh. Ensure the dashboard, indexer, and manager services are running.
- Create the Windows 11 VM on the same VMware Host-only network. Install the Wazuh agent and set its manager address to the Ubuntu VM's current Host-only IP.
- Confirm the Windows agent appears as Active in Wazuh.
- Install Sysmon on Windows and verify events appear in Event Viewer under Microsoft-Windows-Sysmon/Operational.
- Add the Sysmon event-channel block above to the Wazuh agent configuration, then restart the agent.
- Generate a benign event such as running whoami; verify it reaches Wazuh.
- Add Kali to the same Host-only network only when ready for controlled, low-impact tests against your own Windows VM.


