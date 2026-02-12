# CS_Task01
# TCP SYN Scan using Nmap

## Objective
The objective of this task was to perform a TCP SYN scan using Nmap to identify open ports, analyze running services, and evaluate potential security risks.

## Tools Used
- Nmap
- Wireshark (optional)
- xsltproc (for HTML report generation)

## Methodology
1. Installed Nmap and launched the terminal with administrative privileges.
2. Executed a TCP SYN scan using:
   nmap -sS scanme.nmap.org
3. Performed service version detection:
   nmap -sS -sV scanme.nmap.org
4. Saved the scan results in multiple formats using:
   nmap -oA scan_results scanme.nmap.org
5. Captured packets with Wireshark to observe the TCP handshake behavior.
6. Researched common services running on the discovered ports.
7. Identified possible security risks and mitigation strategies.

## Results
The scan identified several open ports including SSH (22), HTTP (80), and HTTPS (443), indicating active services on the target host.

## Conclusion
The TCP SYN scan proved to be a fast and efficient method for port discovery. The exercise demonstrated how open ports can reveal service exposure and potential attack surfaces, reinforcing the importance of proper network hardening.

## Ethical Note
The scan was conducted only on authorized targets intended for security testing.
