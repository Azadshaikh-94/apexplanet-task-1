# Virtual Cybersecurity Lab — Setup Documentation

## 1. Objective
Set up an isolated practice environment with:
- VirtualBox or VMware as the virtualization platform.
- Kali Linux as the attacker/analysis machine.
- Metasploitable2 or DVWA as the intentionally vulnerable target.
- A private Host-Only network for communication between lab VMs.

## 2. Lab architecture

```text
             Host computer
                  |
              VirtualBox
                  |
        Host-Only private network
             /           \
            /             \
       Kali Linux       Target VM
   (attacker/analysis) (Metasploitable2
                        or DVWA)
```

The target VM must remain isolated. Do not use Bridged networking for an intentionally vulnerable target. Avoid exposing vulnerable services to the public internet.

## 3. Environment details — fill in your actual values

| Item | Actual value |
|---|---|
| Host operating system | [Enter your OS and version] |
| Virtualization software | [VirtualBox/VMware and version] |
| Attacker VM | Kali Linux [version] |
| Target VM | [Metasploitable2/DVWA and version] |
| Host-Only network name | [Enter network name] |
| Kali lab IP address | [Enter actual IP] |
| Target lab IP address | [Enter actual IP] |

Do not publish public IPs, passwords, private keys or other sensitive information.

## 4. Network configuration verification
1. Open the VM network settings.
2. Confirm both lab VMs use the same Host-Only network.
3. Boot both VMs.
4. On Kali, run:
   ```bash
   ip addr
   ip route
   ```
5. On the target, identify its lab IP using the available network command.
6. From Kali, test only the target VM's private lab IP:
   ```bash
   ping -c 4 TARGET_LAB_IP
   ```
7. Record whether replies were received. Some systems may block ICMP, so a failed ping alone does not prove the network is broken.

## 5. Wireshark test capture
1. Open Wireshark on Kali.
2. Select the Host-Only interface.
3. Start a capture.
4. Generate permitted traffic between your own lab VMs (for example, a ping).
5. Stop the capture.
6. Apply the `icmp` display filter if you generated ICMP traffic.
7. Save an evidence capture as `screenshots/lab-test.pcapng` only if it contains no sensitive information.

## 6. Verification record — complete after testing

| Check | Result |
|---|---|
| Kali boots successfully | [Pass/Not yet tested] |
| Target boots successfully | [Pass/Not yet tested] |
| Both VMs use the same Host-Only network | [Pass/Not yet tested] |
| Lab IP addresses recorded | [Yes/No] |
| Kali-to-target connectivity checked | [Pass/Fail/ICMP blocked/Not tested] |
| Wireshark capture saved | [Yes/No] |

## 7. Screenshot evidence
Save genuine screenshots in the repository's `screenshots/` directory. Suggested filenames:
- `01-kali-running.png`
- `02-target-running.png`
- `03-host-only-network.png`
- `04-ip-addresses.png`
- `05-connectivity-test.png`
- `06-wireshark-capture.png`

Only include screenshots you actually captured. Hide usernames, passwords, tokens, public IPs and other private information before publishing.

## 8. Result and conclusion
[Write a short conclusion after completing the setup. State which VMs were installed, whether the private network worked, and whether a Wireshark capture was successfully collected. Mention any issue that remains unresolved.]

## 9. Safety statement
This environment is intended for authorized educational practice. Vulnerable machines must remain isolated from public and production networks. Testing outside this lab requires explicit permission.
