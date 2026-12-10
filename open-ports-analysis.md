# Open Ports Analysis

## 1. Introduction and Objective

This report analyses a TCP SYN scan of the `192.168.25.0/24` network, performed with Nmap 7.99 from a Kali Linux virtual machine in VMware Workstation on 10 December 2026. The raw output is in [`scan-result.txt`](scan-result.txt).

The objective is to identify open ports, understand the associated services, assess possible risks and recommend security measures.

## 2. Scan Summary

| Item | Value |
|---|---|
| Addresses scanned | 256 |
| Hosts up | 4 |
| Hosts with open ports | 2 |
| Total open TCP ports | 4 |
| Duration | 214.94 seconds |

## 3. Hosts Discovered

| IP Address | Likely Role (inferred) | Open Ports | Other Ports |
|---|---|---|---|
| 192.168.25.1 | VMware host adapter (the physical host computer) | 3306, 6666, 8080 | 997 filtered |
| 192.168.25.2 | VMware NAT gateway and DNS | 53 | 999 closed |
| 192.168.25.254 | VMware DHCP server | None found | 1000 filtered |
| 192.168.25.134 | Kali Linux (scanning machine) | None found | 1000 filtered |

Roles are inferred from VMware's usual NAT network addressing and the MAC address vendor. The scan alone does not confirm them.

## 4. Findings

| IP Address | Port | Protocol | Service | Purpose | Potential Security Risk | Recommended Measures |
|---|---|---|---|---|---|---|
| 192.168.25.1 | 3306 | TCP | mysql | MySQL / MariaDB database | Password guessing, data exposure, exploitation of an outdated server | Bind to `127.0.0.1`; use strong passwords; block with the firewall |
| 192.168.25.1 | 6666 | TCP | irc | Listed as IRC based on the port number | An unneeded service increases exposure; plain-text IRC traffic can be read | Confirm which application uses it; close it if not needed |
| 192.168.25.1 | 8080 | TCP | http-proxy | Alternative web server or proxy port | Exposed admin pages, unencrypted traffic, open proxy if misconfigured | Require authentication; restrict access; use encryption |
| 192.168.25.2 | 53 | TCP | domain | DNS name resolution | Low on a private virtual network; misuse if exposed more widely | Keep it internal; keep VMware updated |

## 5. Port Explanations

### 3306/tcp: MySQL
MySQL stores application data. Usually only applications on the same computer or a few trusted servers need to reach it. Here it is reachable from the virtual network. **This is the most important finding**, because a database holds data directly.

### 6666/tcp: Reported as IRC
IRC is a text chat protocol. A `-sS` scan names services from the port number only, so another application may be using this port.

### 8080/tcp: HTTP Proxy / Alternate HTTP
Port 8080 is often used by development web servers, application servers and proxies. The scan does not show which one is running.

### 53/tcp: DNS
DNS translates domain names into IP addresses. It also commonly uses UDP, which this scan did not test.

## 6. Interpreting Closed and Filtered Ports

- **Closed:** The host replied with RST. It is reachable, but nothing is listening (`192.168.25.2`).
- **Filtered:** No reply was received, often because a firewall drops the probe (`192.168.25.1` and `.254`).
- **No open ports on `.254`:** This does not mean it offers no services. DHCP uses UDP, which was not scanned.
- **Scanning machine (`.134`):** All ports appear filtered. A local firewall rule is a possible cause.

## 7. Why Unnecessarily Open Ports Are Dangerous

- Each listening service increases the attack surface.
- Forgotten services may not receive updates.
- Weak or default passwords can allow unauthorized access.
- A compromised machine on the same network can use these services to move further. This matters if a deliberately vulnerable VM such as Metasploitable2 is run on this network.

An open port is not automatically a vulnerability. No vulnerability was confirmed by this scan.

## 8. Recommendations

| Priority | Action |
|---|---|
| High | Restrict MySQL (3306) to localhost or trusted addresses |
| High | Close port 6666 if its service is not required |
| Medium | Secure or disable the service on port 8080 |
| Low | Keep VMware and its virtual network services updated |

For virtual lab machines, a host-only network reduces unnecessary exposure. The host firewall should remain enabled.

## 9. Scope of the Scan

- Only Nmap's 1,000 default TCP ports were scanned.
- UDP ports and service versions were not checked.
- The scan covered a VMware virtual network, not the physical Wi-Fi or Ethernet network.

## 10. Conclusion

Four hosts were found, with four open TCP ports on two of them. The ports on `192.168.25.1`, especially MySQL, deserve the most attention. Restricting access and disabling services that are not required would reduce the exposure.
