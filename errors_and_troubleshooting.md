1.Root/Administrator Privileges Required
Error: You requested a scan type which requires root privileges.
Command: nmap -sS scanme.nmap.org
Fix: Run with elevated rights → sudo nmap -sS scanme.nmap.org

2.Failed to Resolve Hostname
Error: Failed to resolve "example.test".
Command: nmap -sS example.test
Fix: Verify hostname or use IP → nmap -sS 45.33.32.156

3.Host Seems Down
Error: Note: Host seems down. If it is really up, try -Pn
Command: nmap -sS 45.33.32.156
Fix: Skip host discovery → nmap -sS -Pn 45.33.32.156

4.Network is Unreachable
Error: Network is unreachable
Command: nmap -sS 192.168.1.1
Fix: Check internet/network configuration and rerun the scan.

5.All Ports are Filtered
Output: All 1000 scanned ports are filtered
Command: nmap -sS target_ip
Fix: Indicates firewall/security filtering; try detection → nmap -sS -Pn target_ip
