# Endpoint Vulnerabilities

<h2 align="left">ARP Vulnerabilities</h2>


<p align="justify" >
  Host broadcast an ARP REQUEST to other host on the network segments to determine the MAC address of a host with a particular IP address. All host on the subnet receive and process the ARP Request. The host with the matching IP address in the ARP Request sends and ARP Reply.
</p>

---

## ARP Cache Poisoning

🔹ARP cache poisoning can be used to launch various man-in-the-middle (MITM) attacks



<details > <summary ><strong>📌 ARP Cache Poisoning process.</strong></summary>

🔹ARP Request: PC-A requires the MAC address of its default gateway (R!): therfore, it sends an ARP Request for the MAC address of 192.168.10.1

🔹ARP Reply: R1 updates its ARP cache with the IP and MAC address of PC-A. R1 sends an ARP reply to PC-A, which then updates its ARP cache with the IP and MAC addresses of R1.

🔹Spoofed Gratuitous ARP Replies: 
<p align="justify"> In the figure, the threat actor sends two spoofed gratuitous ARP Replies using its own MAC address for the indicated destination IP addresses. PC-A updates its ARP cache with its default gateway which is now pointing to the threat actor’s host MAC address. R1 also updates its ARP cache with the IP address of PC-A pointing to the threat actor’s MAC address.
The threat actor’s host is executing an ARP poisoning attack. 
  
  The ARP poisoning attack can be passive or active. Passive ARP poisoning is where threat actors steal confidential information. Active ARP poisoning is where threat actors modify data in transit, or inject malicious data.
</p>

<p >
  ![Uploading image.png…]()

</p>

  
</details>






