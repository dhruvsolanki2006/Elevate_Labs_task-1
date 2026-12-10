# Task 1: Scan Your Local Network for Open Ports

## 1. Project Title

**Local Network Open Port Scan using Nmap** (Cyber Security Internship, Task 1)

## 2. Project Overview

I used Nmap on a Kali Linux virtual machine to discover hosts and open TCP ports on a VMware virtual network (`192.168.25.0/24`), then reviewed the possible security risks.

| File | Description |
|---|---|
| [`scan-result.txt`](scan-result.txt) | Nmap scan output |
| [`open-ports-analysis.md`](open-ports-analysis.md) | Detailed analysis |
| `README.md` | Project summary |

## 3. Objective

To discover open ports on devices in a local network and understand the network's exposure.

## 4. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Nmap 7.99 | Host discovery and port scanning |
| Kali Linux | Scanning system |
| VMware Workstation | Virtualisation and virtual networking |
| Wireshark (optional) | Packet analysis (not used in this scan) |

## 5. Practical Requirements

- Kali Linux with Nmap
- Root privileges for the SYN scan
- Permission to scan the target network

## 6. Network Scanning Methodology

1. Identified the Kali machine's address, `192.168.25.134`.
2. Scanned its `/24` network with a TCP SYN scan.
3. Saved the output to a text file.
4. Recorded active hosts, open ports and services.
5. Assessed possible risks and security measures.

In a SYN scan, Nmap sends a SYN packet. A **SYN-ACK** reply means the port is open, **RST** means closed, and no reply usually means filtered. Nmap does not complete the TCP handshake.

## 7. Commands Used

```bash
sudo nmap -sS -oN scan-result.txt 192.168.25.134/24
cat scan-result.txt
```

`192.168.25.134/24` covers the same range as `192.168.25.0/24`.

| Option | Meaning |
|---|---|
| `-sS` | TCP SYN scan |
| `-oN` | Save output in normal text format |
| `/24` | Scan 256 addresses |

## 8. Scan Results

| IP Address | Open Ports | Observation |
|---|---|---|
| 192.168.25.1 | 3306, 6666, 8080 | 997 filtered ports |
| 192.168.25.2 | 53 | 999 closed ports |
| 192.168.25.254 | None found | 1000 filtered ports |
| 192.168.25.134 | None found | Scanning machine; 1000 filtered ports |

**4 hosts up**, scanned in **214.94 seconds**.

## 9. Open Ports and Services Analysis

| Host | Port/Protocol | Service Name | Purpose |
|---|---|---|---|
| 192.168.25.1 | 3306/tcp | mysql | Database server |
| 192.168.25.1 | 6666/tcp | irc | Chat service (based on port number) |
| 192.168.25.1 | 8080/tcp | http-proxy | Alternate web or proxy service |
| 192.168.25.2 | 53/tcp | domain | DNS |

Service names are based on port numbers because version detection was not used.

## 10. Security Risks Identified

These are potential risks, not confirmed vulnerabilities.

- **MySQL:** password guessing or data exposure if access is poorly restricted.
- **Port 6666:** an unneeded listening service would increase exposure.
- **Port 8080:** possible exposure of a web application or proxy.
- **DNS:** possible misuse if reachable beyond the intended network.

## 11. Recommended Security Measures

- Bind MySQL to `127.0.0.1` if remote access is not needed.
- Close ports 6666 and 8080 if their services are not required.
- Disable unnecessary services.
- Restrict access with the host firewall.
- Use strong passwords and keep software updated.
- Rescan after changes.

## 12. Role of Wireshark in Network Traffic Analysis

Wireshark was not used for this scan. It can complement Nmap by showing the packets behind each result, using filters such as these:

| Display Filter | Shows |
|---|---|
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | SYN packets |
| `tcp.flags.syn == 1 && tcp.flags.ack == 1` | SYN-ACK replies |
| `ip.addr == 192.168.25.1 && tcp.port == 3306` | MySQL port traffic |
| `arp` | Local host discovery |

## 13. Key Learnings

- How a CIDR range defines the addresses to scan.
- The difference between open, closed and filtered ports.
- A host can be up even when no open ports are found.
- A SYN scan names services by port number, not by detecting the application.
- Virtual networks include their own gateway and DHCP services.

## 14. Conclusion

The scan found four hosts and four open TCP ports. The services on `192.168.25.1`, particularly MySQL, should be reviewed and restricted if not required.

## 15. Disclaimer

This work is for educational purposes. Scan only systems and networks that you own or are authorized to test. The results reflect the virtual network at the time of scanning, and only 1,000 common TCP ports per host were checked.
