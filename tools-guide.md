# Security Tools — Familiarization Guide

Use these tools only on your own lab systems, test applications or targets for which you have explicit permission.

## 1. Wireshark — packet capture and analysis
**Purpose:** Captures and analyzes network packets to help understand protocols and troubleshoot network communication.

Basic workflow:
1. Open Wireshark.
2. Select the lab network interface.
3. Start a capture.
4. Generate permitted test traffic, such as a ping between your own lab VMs.
5. Stop the capture and inspect packet details.
6. Save the capture as a `.pcapng` file if appropriate for your report.

Example display filters:
- `icmp` — ICMP packets.
- `dns` — DNS packets.
- `tcp` — TCP packets.
- `http` — HTTP packets (where visible).

A capture may contain sensitive information. Keep it private and sanitize it before sharing.

## 2. Nmap — network discovery and scanning
**Purpose:** Helps identify hosts, services and ports on a network.

Example for the user's own lab target only:
```bash
nmap -sV TARGET_LAB_IP
```
Replace `TARGET_LAB_IP` with the IP address of your isolated, authorized target VM.

- `-sV` attempts to identify service versions.
- Review scan results and document only what was observed.
- Do not scan public or third-party systems without explicit authorization.

## 3. Burp Suite — web application testing proxy
**Purpose:** Intercepts and inspects HTTP/HTTPS requests and responses between a browser and a web application.

Basic familiarization:
1. Open Burp Suite.
2. Use a temporary test browser/profile.
3. Configure the browser to use Burp's local proxy.
4. Visit only a local test application that you own or are authorized to assess.
5. Observe requests and responses in Proxy/HTTP history.
6. Do not test real accounts or third-party websites without written permission.

## 4. Netcat — network debugging utility
**Purpose:** A general-purpose utility for reading from and writing to network connections. It can help with basic connectivity testing and debugging.

Check the installed version/help:
```bash
nc -h
```

For a basic local-only listening demonstration, use two terminals on the same lab VM.

Terminal 1:
```bash
nc -l 127.0.0.1 4444
```

Terminal 2:
```bash
nc 127.0.0.1 4444
```

Type a short test message in one terminal and observe it in the other. Exact options can differ between Netcat versions.

## Evidence to add
Add your own screenshots showing:
- A Wireshark capture of lab-generated traffic.
- Nmap output from your authorized lab target.
- Burp Suite showing a request to your local test application, if configured.
- Netcat local test, if completed.

Do not mark a tool as completed until you have personally tried it.
