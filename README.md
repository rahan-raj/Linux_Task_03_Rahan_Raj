# Linux_Task_03_Rahan_Raj
This task focuses on understanding how Linux manages processes, monitors system resources, and automates tasks using shell scripts.

**Intern Name:** Rahan Raj K R                
**Date:** June 2026 

## 📋 Table of Contents
[part-a-process-monitoring](#part-a-process-monitoring)  
[part-b-process-management](#part-b-process-management)  
[part-c-system-monitoring](#part-c-system-monitoring)  
[part-d-service-monitoring](#part-d-service-monitoring)  
[part-e-shell-scripting](#part-e-shell-scripting)  
[part-f-security-monitoring-challenge](#part-f-security-monitoring-challenge)  
[part-g-mini-soc-activity](#part-g-mini-soc-activity)  
[topics-studied](#topics-studied)


---


## Part A: Process Monitoring

**Commands used:**
```
ps
ps aux
top
htop
```
![process monitoring](./screenshots/Part-A_process_monitoring_1.PNG)
![process monitoring](./screenshots/Part-A_process_monitoring_2.PNG)
![process monitoring](./screenshots/Part-A_process_monitoring_3.PNG)

**Q: What is a Process?**
A process is a running instance of a program. When a program is executed, the operating system loads it into memory and manages its execution as a process.

**Q: What is a PID?**
PID (Process ID) is a unique number assigned by the Linux kernel to every running process, used to identify and manage it.

**Q: Which process is consuming the most CPU?**
The Xorg process is consuming 5.9% CPU

**Q: Which process is consuming the most Memory?**
The Xorg process is consuming 4.5% Memory

---

## Part B: Process Management

**Steps performed:**
1. Ran `sleep 300` in a new terminal.
2. Found the process using: ( in another terminal )
   ```
   ps aux | grep sleep
   ```
3. Terminated using:
   ```
   kill <PID>
   ```
4. If process did not stop, used:
   ```
   kill -9 <PID>
   ```

![Process Management](./screenshots/Part-B_Process_management_1.PNG)
![Process Management](./screenshots/Part-B_Process_management_2.PNG)

**Documentation:**
- PID found: 80406 
- Command used: `kill <PID>` / `kill -9 <PID>`
- Result: Process terminated successfully

---

## Part C: System Monitoring

**Commands used:**
```
free -h
df -h
uptime
uname -a
```
![System monitoring](./screenshots/Part-C_System_monitoring.PNG)

**System Summary Report**
| Metric          | Value |
|-----------------|-------|
| Total RAM       | 2.9Gi  |
| Available RAM   | 1.9Gi  |
| Disk Usage      | 16 GiB used |
| System Uptime   | 2:47 |
| Kernel Version  | 6.19.14+kali-amd64 |

---

## Part D: Service Monitoring

**Commands used:**
```
systemctl status ssh
systemctl status NetworkManager
```
![Service monitoring](./screenshots/Part-D_Service_monitoring.PNG)

**Q: What is a Service?**
A service is a background program managed by `systemd` that runs continuously or on demand, often providing core system functions without direct user interaction (e.g., SSH, networking).

**Q: Why are services important?**
Services provide essential functionality such as remote access, networking, and logging that the system and users rely on to operate properly.

**Q: How can a stopped service affect a system?**
Depending on the service, stopping it can disable critical functions — e.g., stopping SSH prevents remote login, and stopping NetworkManager can cause loss of network connectivity.

---

## Part E: Shell Scripting

**Script Name:** `system_report.sh`

**File creation:**
```
nano system_report.sh
```

```bash
#!/bin/bash
echo "System Information Report"
echo "User: $(whoami)"
echo "Hostname: $(hostname)"
echo "Date: $(date +%d-%m-%Y)"
echo "Current Directory: $(pwd)"
echo ""
echo "Memory Usage:"
free -h
echo ""
echo "Disk Usage:"
df -h
```

**Execution:**
```
chmod +x system_report.sh
./system_report.sh
```
![shell scripting](./screenshots/Part-E_Shell_scripting.PNG)
![shell scripting](./screenshots/Part-E_Shell_scripting_2.PNG)


---

## Part F: Security Monitoring Challenge

| Command   | Purpose | Example Output | Security Use Case |
|-----------|---------|-----------------|-------------------|
| `netstat` | Displays network connections, routing tables, and listening ports | `netstat -tulnp` | Identify unexpected open ports or unauthorized connections |
| `ss`      | Modern, faster replacement for netstat to display socket statistics | `ss -tulnp` | Quickly audit listening services and active connections |
| `who`     | Shows currently logged-in users | `who` | Detect unauthorized active sessions |
| `w`       | Shows logged-in users and what they are currently doing | `w` | Spot suspicious user activity in real time |
| `last`    | Shows login history of users | `last` | Investigate past logins for unauthorized access attempts |


---

## Part G: Mini SOC Activity

**Scenario:** A system is running slowly.

**1. How would I identify resource-heavy processes?**
Using `top` or `htop` and sort by CPU usage (`Shift+P`) or memory usage (`Shift+M`) to find which processes are consuming the most resources.

**2. How would I determine whether a process is suspicious?**
Check the process name and file path for anything unfamiliar, verify which user owns it, check how long it has been running, and use `ss`/`netstat` to check for unusual network connections. Processes running from temporary directories or with unrecognized names are red flags / malicious.

**3. What information would I collect before terminating a process?**
PID, PPID, command/path, owning user, start time, CPU/memory usage, and any active network connections — this information is useful for further investigation and logging.

---

##  Topics Studied
- Linux Processes & Process Lifecycle
- PID and PPID
- `top` and `htop`
- Process Signals
- System Monitoring Commands
- Shell Scripting Basics
- Linux Services


---


This repository contains all screenshots, the shell script, system report, command outputs, and research answers . submitted as part of the internship tasks.
