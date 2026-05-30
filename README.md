# Mininet-Simulator
This project is about learning the Mininet simulator and understanding how attackers intercept and manipulate network traffic in real-world scenarios.

I have set up a virtual LAN using Mininet.
• Used Wireshark to capture traffic (e.g., passwords sent over HTTP).
• Performed ARP spoofing and DNS spoofing using Ettercap or Bettercap.
• Simulated DoS attacks and analyze packet loss or queuing behavior.

Introduction
This lab was conducted within a Mininet emulated network to safely explore critical security flaws inherent in modern networking. 
This lab explored network security vulnerabilities using Mininet to simulate a local area network and Wireshark to capture and analyze network traffic. 
The experiment demonstrates how attackers can intercept unencrypted communications in real-world scenarios.

Tools Used
- Mininet: Network emulation
- Wireshark: Packet capture and analysis
- Ettercap: network security tool that performs man-in-the-middle attacks
- Hping3: generate and send custom TCP/UDP/ICMP packets

Methodology
Task 1: Set up a virtual LAN using Mininet.
A simple single topology was created in Mininet with two hosts and one switch: h1 (attacker/victim), h2 (server/victim).
I checked the reachability with pingall

Task 2: Used Wireshark to capture traffic 
On h2 I started a simple HTTP server using python3 -m http.server 80 &
I checked the server is running

Started a packet dump on h1 using tcpdump (the command-line version of Wireshark)
-i h1-eth0: Listens on h1's network interface.
-w capture.pcap: Saves all captured packets to a file named capture.pcap.
&: Runs it in the background.

Generated traffic to capture sending a password using Python
h1 python3 -c "import urllib.request; response = urllib.request.urlopen('http://10.0.0.2/?username=admin&password=plaintextpass123'); print(response.read().decode())"
Output:
Checked the capture file has been created
Checked the capture file has been created
Used the Wireshark command line version to analyze the capture:
Listed all packets
Basic file information
Successfully intercepted the traffic with Wireshark 

Task 3:  Perform ARP spoofing and DNS spoofing using Ettercap ARP spoofing .

ARP spoofing is a type of attack in which a malicious actor sends falsified ARP (Address Resolution Protocol) messages over a local area network. This results in the linking of an attacker's MAC address with the IP address of a legitimate computer or server on the network.

Step 1
Changed topology using 3 hosts. 
sudo mn -c       (clear cache from previous topologies)
sudo mn --topo single,3 --mac      # h1=attacker, h2=victim, h3=server
Enabled ip forwarding on h1

Before spoofing I list the arp table on h2

Spoofing from h1 to h2,h3
h1 ettercap -T -i h1-eth0 -M arp:remote /10.0.0.2// /10.0.0.3//
On H1 arp spoofing on h2 and h3

After spoofing 
On host2 we show the arp table again. We notice that the mac addresses of host 3 points to host 1

DNS spoofing

On H1 a spoofing entry is inserted which points facebook.com to H1 in the following file /etc/ettercap/etter.dns
Run Ettercap with the DNS spoof plugin
h1 ettercap -T -i h1-eth0 -M arp:remote /10.0.0.2// /10.0.0.3// -P dns_spoof
Verified by using nslookup facebook.com which points to h1

TASK 4. Simulate DoS attacks and analyze packet loss or queuing behavior
For this scenario I am going to simulate a SYN flood a web server on port 80 (from H1 to web server H3)
We install hping3 (Offensive Security, n.d.),  a network tool able to send custom ICMP/UDP/TCP packets and to display target replies like ping does with ICMP replies. It handles fragmentation and arbitrary packet body and size, and can be used to transfer files under supported protocols. Using hping3, you can test firewall rules, perform (spoofed) port scanning, test network performance using different protocols, do path MTU discovery, perform traceroute-like actions under different protocols, fingerprint remote operating systems, audit TCP/IP stacks, etc. hping3 is scriptable using the Tcl language.
h1 hping3 --flood -S -p 80 10.0.0.2
--flood = send packets as fast as possible
-S = set SYN flag
-p 80 = destination port

Before and after the flood on port 80 is initiated 

Using Wireshark io Graph to display Tcp errors after the attack.

Reflection on Security Implications
 
The interception of plaintext credentials in this experiment highlights critical security vulnerabilities inherent in unencrypted protocols like HTTP. In real-world scenarios, this vulnerability allows attackers on the same network to easily capture sensitive information including passwords, personal data, and session cookies without sophisticated tools. The simplicity of this attack underscores why encryption is essential for any communication involving sensitive data.
 
The transition to encrypted protocols like HTTPS is not merely a recommendation but a necessity in modern network communications. HTTPS provides confidentiality through encryption, integrity through message authentication codes, and authentication through digital certificates. Organizations that continue to use unencrypted protocols for sensitive transactions expose themselves and their users to significant risks including identity theft, unauthorized access, and data breaches. This experiment serves as a stark reminder that any data transmitted without encryption should be considered effectively public to anyone with network access.
Regarding arp spoofing, it is clear that it is still be very vulnerable to attacks where the attacker can redirect traffic without getting noticed. Dns spoofing concludes that if you control name resolution you control where the user goes. 
DoS simulation shows how flood pings can shut down a service even with the basic ping command
Modern defenses lean on encryption like https, dnssec to avoid these disruptions. 
 
Conclusion
This lab successfully demonstrated how easily unencrypted network traffic can be intercepted and analyzed using common tools. The findings emphasize the critical importance of using encrypted protocols for all sensitive communications and implementing proper security measures such as HTTPS, VPNs, and network segmentation to protect against eavesdropping attacks.


References
Offensive Security. (n.d.). hping3. In Kali Linux tools. Kali Linux. https://www.kali.org/tools/hping3/
