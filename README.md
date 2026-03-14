# Project-6: Rootkit Detection Kernel Integrity Monitoring

## Project Objective
To demonstrate the ability of Wazuh SIEM to detect "invisible" threats. I simulated a kernel-level compromise using the Diamorphine Rootkit on a Kali Linux agent and used Wazuh Rootcheck to identify the anomaly.

## The Attack Scenario
Malware: Diamorphine (Linux Kernel Module Rootkit).
Capability: Hidden processes and hidden kernel modules.
Execution: Loaded the module into the Kali kernel and used specific signals to hide a sleep process from system tools like ps and top.

## Detection Methodology
Standard OS tools failed to see the process. However, Wazuh Rootcheck performs "Cross-checking" by:
Calling the OS process table.
Directly checking system calls (getpid, kill).
Identifying the "Ghost" process where the two lists do not match.

## Evidence of Detection
Wazuh Rule ID: 510
Alert Description: Host-based anomaly detection - hidden process.
MITRE ATT&CK Mapping: T1014 (Rootkit)

## Challenges & Troubleshooting
Kernel Versioning: Encountered a compilation error due to PROC_ROOT_INO being deprecated in Kernel 6.18. Resolved by modifying the C source code to use PROCFS_ROOT_INO.
Stealth Removal: The rootkit successfully hid itself from rmmod. I used a system reboot to clear the non-persistent module from memory.
