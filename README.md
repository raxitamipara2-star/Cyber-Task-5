# Task 5 - Capture and Analyze Network Traffic Using Wireshark

## Internship: Cyber Security Internship

## Objective

Capture live network packets and analyze basic protocols using
Wireshark.

------------------------------------------------------------------------

## Tool Used

-   Wireshark (Free Network Protocol Analyzer)

------------------------------------------------------------------------

## Steps Performed

1.  Installed Wireshark.
2.  Started packet capture on active Wi-Fi interface.
3.  Generated traffic by browsing websites and using ping command.
4.  Captured packets for approximately 1 minute.
5.  Applied display filters (DNS, TCP, ICMP, TLS).
6.  Exported capture as `.pcapng` file.

------------------------------------------------------------------------

## Protocols Identified

### 1. DNS (Domain Name System)

-   Resolves domain names to IP addresses.
-   Observed DNS query and response packets.
-   Uses UDP port 53.

### 2. TCP (Transmission Control Protocol)

-   Connection-oriented and reliable protocol.
-   Observed TCP 3-way handshake (SYN, SYN-ACK, ACK).

### 3. ICMP (Internet Control Message Protocol)

-   Used for network testing.
-   Observed Echo Request and Echo Reply packets.

### 4. TLS / HTTPS

-   Secure encrypted web communication.
-   Majority of traffic observed was encrypted.

------------------------------------------------------------------------

## Observations

-   DNS queries occur before accessing a website.
-   TCP ensures reliable communication.
-   ICMP verifies connectivity.
-   Most web traffic today uses HTTPS encryption.

------------------------------------------------------------------------

## Key Concepts

-   Packet capture
-   Protocol analysis
-   TCP/IP fundamentals
-   Network troubleshooting
-   Wireshark filtering techniques

------------------------------------------------------------------------

## Deliverables

-   Packet Capture File (.pcapng)
-   Screenshots of filtered protocols
-   README Report

------------------------------------------------------------------------

## Outcome

This task provided hands-on experience in capturing and analyzing real
network traffic using Wireshark.
