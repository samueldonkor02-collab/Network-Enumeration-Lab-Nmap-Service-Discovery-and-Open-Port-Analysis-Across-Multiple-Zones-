# Network-Enumeration-Lab-Nmap-Service-Discovery-and-Open-Port-Analysis-Across-Multiple-Zones-
Nmap enumeration lab: port/service discovery and OS fingerprinting across three hosts in a segmented lab network.

Network Enumeration Lab: Nmap, Service Discovery and Open Port Analysis Across Multiple Zones

Nmap · Kali Linux · CompTIA Labs · Active Directory · OPNsense · Service Fingerprinting

Overview

This lab gave me hands-on practice with network reconnaissance and enumeration using Nmap. I scanned three different hosts within the CompTIA lab environment: a border host, an internal Windows server and a guest network gateway.

The main goal was to find out what services were actually exposed on each host, identify the open ports and use Nmap’s service and OS detection to understand what was running.

One thing I wanted to get better at was not just running a scan and scrolling through the terminal output. I saved each scan to a file and then used grep to quickly find the information I needed. This made it much easier to go back to the results and check specific ports, services and OS information without having to read through the entire scan again.

Objective

The objective of this lab was to become more comfortable with running repeatable Nmap scans against different hosts and network zones.

I wanted to practise identifying open ports, discovering services, checking OS fingerprints and saving the results so they could be reviewed later.

Environment

Attacker machine: Kali Linux VM running as root

Primary IP address: 10.1.24.66

Guest network IP: 192.168.16.6

Border host: 203.0.113.1

Internal server: 10.1.16.2 (MS10.ad.structureality.com)

Guest network gateway: 192.168.16.254

Lab platform: CompTIA Learning Platform using LabClient and labondemand.com

Tools I Used

Nmap

I used Nmap to scan the hosts and identify open ports, running services, service versions and possible operating systems.

The main scan I used was:

nmap <target> -F -sS -sV -O -Pn -oN <filename>.nmap

grep

I used grep to search through the saved Nmap results for specific information.

For example:

grep open border-scan.nmap
grep OS border-scan.nmap

This saved time compared with reading through the complete scan every time.

dhclient

I used dhclient when I needed to move onto the guest network.

dhclient -r && dhclient

This released the existing DHCP lease and requested a new one.

ip a

I used ip a s eth0 to check the current IP address and make sure my Kali machine was actually connected to the correct network before scanning.

What I Did

Checking My Network Position

Before starting the scans, I checked my network interface with:

ip a s eth0

This allowed me to confirm which IP address and subnet my Kali machine was using.

When I moved to the guest network, I released and renewed the DHCP lease using:

dhclient -r && dhclient

I then checked the interface again and confirmed that my Kali machine had received the 192.168.16.6/24 address.

This was important because I didn’t want to assume I was on the correct network before starting the scan.

Scanning the Border Host

I started by scanning the border host:

nmap 203.0.113.1 -F -sS -sV -O -Pn -oN border-scan.nmap

The scan found one open port:

25/tcp running Postfix SMTP.

Nmap was unable to confidently identify the operating system because there were not enough open and closed ports available for reliable fingerprinting.

It did make a low confidence guess of FreeBSD 11.2 and identified the service host as mailgw.structureality.com.

I then searched the saved results instead of going back through the entire output:

grep open border-scan.nmap
grep OS border-scan.nmap

This gave me a quick way to find the information I needed.

Scanning the Internal Server

Next I scanned the internal Windows server:

nmap 10.1.16.2 -F -sS -sV -O -Pn -oN server-scan.nmap

This host had a much larger number of exposed services compared with the border host.

The open ports included:

25 SMTP using hMailServer

80 HTTP using Microsoft IIS 10.0

111 rpcbind

135 MSRPC

139 NetBIOS session service

143 IMAP using hMailServer

443 HTTPS

445 Microsoft DS / SMB

587 SMTP

2049 mountd / NFS

3306 MySQL/MariaDB

5357 HTTP

The SMB service identified the system as a Windows Server environment and referenced the structureality workgroup.

Nmap returned several possible OS matches rather than one definite answer. The guesses included Windows Server 2016 at 98 percent confidence, Windows Server 2012/2012 R2 at 93 percent, Windows Server 2012 R2 at 91 percent and Windows 7 Professional at 89 percent.

Nmap also stated that there was no exact OS match under the test conditions.

This was a useful part of the lab because it showed me that OS detection isn’t always something I should take as fact. A high percentage does not automatically mean the result is confirmed.

I saved the results and filtered them using:

grep open server-scan.nmap
grep OS server-scan.nmap

I then used the output to answer one of the CompTIA lab questions about which services were accessible through the open ports.

I actually got this question wrong on my first attempt.

That was useful because it showed me that I shouldn’t answer based on what I remember a port usually means. I needed to look at the actual scan results and compare each open port against the options in the question.

Scanning the Guest Network Gateway

After renewing the DHCP lease and confirming that I was on the guest network, I scanned the gateway:

nmap 192.168.16.254 -F -sS -sV -O -Pn -oN guest-scan.nmap

The results were quite different from the internal Windows server.

The open ports were:

25 SMTP using Postfix

53 DNS using Unbound 1.17.1

80 HTTP using OPNsense

443 HTTPS using OPNsense

8000 HTTP alternate using OPNsense

The combination of services made it clear that this was an OPNsense firewall/router.

Nmap also identified FreeBSD 11.2 as a possible operating system, although the confidence was low.

Again, I saved the results and searched them using:

grep open guest-scan.nmap
grep OS guest-scan.nmap

This was a good example of how service information can help identify the type of device even when OS detection isn’t completely reliable.

A Small Command Line Mistake

I also made a small mistake while working through the lab and accidentally entered a garbled command into the terminal.

The shell returned:

zsh: no such file or directory

Nothing destructive happened. It was just a reminder that I need to slow down when entering commands, especially when working in a terminal as root.

What’s in This Repository

network-enumeration-lab/
├── README.md
├── scans/
│   ├── border-scan.nmap
│   ├── server-scan.nmap
│   └── guest-scan.nmap
└── screenshots/
    ├── 01-server-scan-open-ports.png
    ├── 02-server-scan-os-detection.png
    ├── 03-border-scan-results.png
    ├── 04-guest-scan-results.png
    ├── 05-dhcp-renewal-and-interface-check.png
    └── 06-comptia-lab-question-open-services.png

The repository contains the full Nmap scan results as well as screenshots showing the important stages of the lab.

Skills I Picked Up

One of the biggest things I took from this lab was learning to save scan results rather than relying completely on the terminal output.

Using -oN allowed me to keep the results and then use commands such as:

grep open server-scan.nmap
grep OS server-scan.nmap

I also got more comfortable understanding Nmap’s OS detection. The results are not always definitive, and I learned that confidence percentages and warnings such as “no exact match” need to be taken seriously.

Another useful lesson was checking my own network position before scanning. Using ip a and renewing DHCP when necessary helped me make sure I was actually connected to the network I intended to test.

The lab also helped me connect port numbers with real services rather than simply memorising them for Security+.

For example, seeing port 445 associated with SMB on a Windows server and port 3306 associated with MySQL made the information much easier to understand in a practical context.

I also learned to slow down when answering questions based on scan results. Getting one of the CompTIA questions wrong on my first attempt showed me that I need to verify the actual evidence rather than relying on memory.

Finally, I learned that you can sometimes identify the role of a device from the combination of services it exposes. The guest gateway was a good example because the OPNsense web interface, Unbound DNS and FreeBSD fingerprint all pointed towards it being a firewall/router appliance.

How This Applies to the Real World

Network enumeration is an important part of security assessments and penetration testing.

Before trying to exploit or secure a system, you first need to understand what is actually exposed.

Looking at these three hosts side by side made that quite clear.

The border host had a very small exposure with only SMTP visible.

The internal Windows server had a much larger attack surface, with services including IIS, SMB, NetBIOS, IMAP, MySQL, RPC and NFS.

The guest gateway had services that were consistent with a firewall appliance running OPNsense.

The internal server stood out to me the most. Having so many different services running on one machine would be something I would want to investigate further in a real security assessment.

The important question wouldn’t just be “What ports are open?”

It would be “Why are these services exposed, are they required, and are they properly secured?”

That is where enumeration starts becoming useful from a security perspective.

Where I’m Coming From

I’m making the move into cybersecurity from a healthcare background, so this is a completely different field for me.

At the same time, I think some of the habits transfer over.

I’m used to following procedures, paying attention to detail, protecting sensitive information and staying calm when something doesn’t go as expected.

I’m currently studying for CompTIA Security+ and building practical labs alongside the theory because I want to develop the hands on experience that I don’t yet have from working in cybersecurity.

I’m also keeping the mistakes in my lab documentation.

I got one of the lab questions wrong on my first attempt, and rather than removing that from the write up, I wanted to keep it there.

For me, the point of documenting these labs isn’t to make it look like everything worked perfectly the first time. It’s to show what I actually did, what I learned and how I improved my approach.

What I Want to Learn Next

My next step is to move beyond basic fast scans and start doing more detailed enumeration.

I want to practise using full port scans with -p- so I can identify services that aren’t running on the most common ports.

I also want to start using Nmap’s NSE scripts to gather more information from services such as SMB and RPC.

From there, I want to build a repeatable enumeration process that starts with broad discovery and then moves into more targeted service specific investigation.

I’d also like to get better at documenting findings in a format that could eventually be used in a real security assessment report.

Limitations

This lab was a discovery exercise rather than a complete security assessment.

The fast scans only checked Nmap’s common ports, so they did not cover the entire 65,535 TCP port range.

The OS detection was also inconclusive or low confidence on some of the hosts, so I wouldn’t treat those guesses as confirmed operating systems without further investigation.

I didn’t perform deeper enumeration of the individual services either. For example, I didn’t enumerate SMB shares, investigate RPC endpoints or perform HTTP directory enumeration.

I also only performed a single scan against each host.

In a real assessment, I would use additional scanning and service specific techniques to build a more complete picture of the environment.

References

Nmap Documentation: https://nmap.org/book/man.html

Nmap OS Detection Reference: https://nmap.org/book/osdetect.html

OPNsense Documentation: https://docs.opnsense.org/

CompTIA Security+: https://www.comptia.org/certifications/security

Kali Linux was used as the attacker VM throughout the lab.
