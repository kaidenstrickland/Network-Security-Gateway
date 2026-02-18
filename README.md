<h1>Stateful Network Security Gateway</h1>

<h2>Objective</h2>
The objective of this project was to implement and configure a stateful packet-filtering firewall to secure a Linux-based gateway. By defining granular policies, this lab demonstrates how to control network traffic flow, prevent unauthorized access, and mitigate common network-level threats.
<br />

<h2>Project Summary</h2>
In this lab, I transitioned from a routing setup to a hardened security environment using Iptables (or UFW). I configured default "Deny-All" policies to minimize the attack surface and implemented specific rules to allow only essential services, such as SSH for administration and HTTPS for web traffic. The project includes technical verification of the firewall's capabilities, ensuring that only established and related connections are permitted to return to the internal network.
<br />

<h2>Languages and Utilities Used</h2>

- <b>PowerShell</b> 
- <b>Iptables</b>
- <b>Nmap</b>
- <b>Conntrack</b>

<h2>Environments Used </h2>

- <b>Ubuntu(Linux)</b>
- <b>VirtualBox</b>
- <b>Windows 11 Host</b>

<h2>Project Report:</h2>

<p align="left">
<h2>Step 1: Default Gateway redirection</h2>
 
- <b>Purpose: To force all of VM 1’s outbound traffic to pass through VM 2 by manually reconfiguring its network path. This establishes VM 2 as the "Middleman" for the entire network segment.</b>
<p align="center">
<img width="450" height="20" alt="fw1" src="https://github.com/user-attachments/assets/d1d77c5f-6f87-47c6-a5db-b2ff3539f41f" />


- <b>Verification of the updatednetwork path: </b>
<p align="center">
<img width="624" height="61" alt="fw2" src="https://github.com/user-attachments/assets/074b8b55-7d53-49d6-9828-d71a4ef7f47c" />

<h2>Step 2: Enable Packet Forwarding</h2>
 
- <b>Purpose: To enable VM 2 to act as a router rather than an endpoint. This ensures that packets arriving from VM 1 are not discarded but are instead passed through the VM 2 system to their final destination.</b>
<p align="center">
<img width="238" height="32" alt="fw3" src="https://github.com/user-attachments/assets/4424beb3-fc50-46df-bd62-422120eeb176" />

<h2>Step 3: DNS Resolution</h2>
 
- <b>Purpose: Bypass local DNS issues (no connection) by pointing the system’s DNS resolver to Google’s DNS to resolve domain names into IP addresses.</b>
<p align="center">
<img width="320" height="26" alt="fw4" src="https://github.com/user-attachments/assets/70e0ca43-6257-44cc-8853-74b48f36fc8f" />


- <b>Verification of connection to Google DNS using ping:</b>
<p align="center">
<img width="283" height="73" alt="fw5" src="https://github.com/user-attachments/assets/fab80e6c-896e-40c1-8ecb-f57a014a15f2" />


<h2>Step 4: Network Address Translation and Masquerading</h2>
 
- <b>Purpose: By enabling IP Masquerading on the external interface (Internet facing via enp0s8). It allows the private, non-routable IP addresses of internal machines to be translated into the gateway’s public IP address for outbound communication. This not only provides internet access to the private network but also hides the internal network topology from the external.</b>
<p align="center">
<img width="344" height="8" alt="fw11" src="https://github.com/user-attachments/assets/79d2f260-40ad-4c01-b8e8-6b98facad7c5" />

 
- <b>Verification/Analyzing Post-Routing NAT Traffic:</b>
<p align="center">
<img width="359" height="158" alt="fwn" src="https://github.com/user-attachments/assets/98d5b389-adcc-45fb-b78b-3b60c3794780" />

 
- <b>Verification Analysis: The output shows the packet counters for the POSTROUTING chain.</b>
- <b>These active counters prove that the NAT table is successfully translating the victim's private traffic into the gateway's public IP address.</b>

<h2>Step 5: Victim Login</h2>
 
- <b>Purpose: Purpose: We ensure that the gateway discards any packet that has not been explicitly authorized by a subsequent rule. This effectively reduces the attack surface, preventing unauthorized transit through the gateway and protecting the system from unsolicited external traffic.</b>
<p align="center">
<img width="209" height="19" alt="fwdd" src="https://github.com/user-attachments/assets/d3c693f4-19ab-42ef-963e-df605e91f75b" />

- <b>Firewall Verification:</b>
<p align="center">
<img width="360" height="107" alt="frddp" src="https://github.com/user-attachments/assets/f1cdda1b-e355-491e-b0cf-8922ee5eb45d" />


<h2>Step 6: Allowing Loopback and Stateful Inspection</h2>
 
- <b>Purpose: Purpose: To allow the system to talk to itself (Loopback) and to permit "return traffic." The Loopback rule (lo) is essential for local services and system health, while the Connection Tracking (conntrack) tells the firewall to track outbound requests. When a website sends data back to the victim, the firewall sees it's a “RELATED” or “ESTABLISHED” connection, and lets it through.</b>

<p align="center">
<img width="428" height="27" alt="fwcn" src="https://github.com/user-attachments/assets/5fc8e80a-4b3f-4bf9-82a3-60b8fac9b846" />


<h2>Step 7: Administrative Access through SSH</h2>
 
- <b>Purpose: Ensures that the gateway remains configurable and manageable through a secure protocol after the default policy has been set to DROP.</b>

<p align="center">
<img width="496" height="13" alt="fwnn" src="https://github.com/user-attachments/assets/908a4084-4262-4331-ab8b-45e1d5af9a51" />

 
- <b>Verification of rules so far, you can see the SSH (port 22), Loopback (lo), and the RELATED, ESTABLISHED rules are being accepted through the firewall.</b>
<p align="center">
<img width="447" height="137" alt="fwck" src="https://github.com/user-attachments/assets/149145e6-a045-42c6-bf52-405a862bb47a" />

<h2>Step 8: Selective Egress Filtering (Allowing Web Traffic)</h2>
 
- <b>Purpose: To permit the victim to access the web via HTTPS while maintaining strong security environment. By only opening specific ports, we prevent the victim machine from using unprotected protocols which can expose sensitive data (like credentials) as seen in the MitM lab.</b>
<p align="center">
<img width="482" height="12" alt="fweg" src="https://github.com/user-attachments/assets/02cdb2d4-3080-413a-b4ff-263490fdd366" />


<h2>Step 9: Enabling DNS</h2>
 
- <b>Purpose: To allow the victim to resolve domain names. The browser can't find google.com if it can't talk to a DNS server.</b>
<p align="center">
<img width="462" height="27" alt="fwdns" src="https://github.com/user-attachments/assets/e258e9b7-4255-4509-b9e9-307c08c94524" />


<h2>Step 10: Website vs PING test</h2>
 
- <b>Purpose: Demonstrate the protocol-specific enforcement of our firewall. You can see that access to Facebook is permitted through HTTPS, but our PING request is timed out because ICMP is not permitted through. This shows that our default rules are working because if the request does not match a specific rule in our table, it is dropped.</b>
<p align="center">
<img width="468" height="193" alt="fwtest" src="https://github.com/user-attachments/assets/4a011698-6c70-494a-b9ee-61f1d156f43c" />


<h2>Step 11: Command Line Test Using Curl</h2>
 
- <b>Purpose: To perform another test filtering policy at the command line. Using curl, we directly observe how the gateway handles individual connection attempts to HTTP (Port 80) which times out, versus HTTPS (Port 443) which has an established connection. This shows that our model is correctly implemented, ensuring that only encrypted traffic is permitted to exit the network while insecure traffic is dropped at the connection level.</b>
<p align="center">
<img width="356" height="65" alt="fwcurl1" src="https://github.com/user-attachments/assets/ee789e4c-96b6-4198-bac8-e5455be317b3" />
<p align="center">
<img width="265" height="22" alt="fwcurl2" src="https://github.com/user-attachments/assets/6ad8f855-46c2-41ed-85e9-3ed342cf9e37" />


<h2>Step 12: Stateful Connection Tracking using Conntrack</h2>
 
- <b>Purpose: To verify that the firewall remembers outbound requests, we can prove that the gateway identifies return traffic from a website as part of an ESTABLISHED session through the keyword [ASSURED]. This confirms that the firewall is successfully letting authorized data back in while still blocking all other unknown or unauthorized incoming connection attempts.</b>
<p align="center">
<img width="453" height="181" alt="fwcon" src="https://github.com/user-attachments/assets/7a268558-1660-4c00-b831-a02d67a24d4e" />


<h2>Step 13: Packet Drop Log Analysis</h2>
 
- <b>Purpose: To provide visibility into network violations by configuring a logging rule, which generates a alert every time a packet is dropped, allowing for real-time monitoring of unauthorized access attempts or protocol violations (Port 80).</b>
<p align="center">
<img width="451" height="11" alt="fwlog1" src="https://github.com/user-attachments/assets/1260ed0c-edfa-4702-9eca-99d9a48d8ef0" />
<p align="center">
<img width="436" height="37" alt="fwlog2" src="https://github.com/user-attachments/assets/e1b511ae-a7ce-40c9-a2e5-369501dad643" />


<h2>Step 14: Reconnaissance Testing with Nmap</h2>
 
- <b>Purpose: To perform a final security test and verify the firewall's effectiveness from an external perspective. By simulating a reconnaissance scan, we can confirm that the drop policy is correctly obscuring network services and made network mapping more difficult through timing out. The goal is to see a "Filtered" status, which proves the firewall is discarding unauthorized packets and effectively hiding the system's existence from potential attackers.</b>
<p align="center">
<img width="284" height="98" alt="fwnmap" src="https://github.com/user-attachments/assets/83457807-2497-4f57-85e8-b9af27c9b5de" />

- <b>-Port 80 shows filtered because the unauthorized traffic was dropped per the rules in the firewall.</b>
- <b>-Port 443 shows filtered because the FORWARD rule only applies to traffic passing through the Gateway to the internet, not traffic stopping at the Gateway.</b>
- <b>-Port 22 shows closed because the packets got through, but no application was awaiting the request, so no response was given.</b>


<h2>Final Summary</h2>
The objective of this project was to transition a standard routing environment into a stateful security gateway. By implementing an iptables-based firewall that authorized specific port traffic (DNS, SSH, and HTTPS), I established a "Default Deny" posture that reduced the network attack surface while maintaining functional connectivity for authorized services.
<br />

<h2>Key Takeaways:</h2>

- <b>Benefits of Default Deny:</b> Using "Drop All" rather than “Permit All” default policy ensures that only explicitly trusted traffic can move through the network, which is the most effective way to protect the network as traffic is not accepted unless part of a specific allow rule.
- <b>Chain Logic (Input vs. Forward): </b> I learned the distinction between traffic to a device (INPUT) and traffic through a device (FORWARD). This allowed me to secure the gateway itself while still providing internet access to the internal machine.
- <b>Network Mapping and Forensics: </b> Implementing logging rules demonstrated that a firewall is not just a barrier but a diagnostic tool. Captured logs provide the evidence necessary to identify the source and timing of unauthorized access attempts in order to create reports and aid in network management.
 
<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
