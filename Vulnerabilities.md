# 💻 Endpoint Vulnerabilities

---

<details > <summary ><strong>📌ARP Vulnerabilities.</strong></summary>


<p align="justify" >
  Host broadcast an ARP REQUEST to other host on the network segments to determine the MAC address of a host with a particular IP address. All host on the subnet receive and process the ARP Request. The host with the matching IP address in the ARP Request sends and ARP Reply.
</p>

🔹ARP cache poisoning can be used to launch various man-in-the-middle (MITM) attacks

---

## ARP Cache Poisoning

🔹ARP Request: PC-A requires the MAC address of its default gateway (R!): therfore, it sends an ARP Request for the MAC address of 192.168.10.1

🔹ARP Reply: R1 updates its ARP cache with the IP and MAC address of PC-A. R1 sends an ARP reply to PC-A, which then updates its ARP cache with the IP and MAC addresses of R1.

🔹Spoofed Gratuitous ARP Replies: 
<p align="justify"> In the figure, the threat actor sends two spoofed gratuitous ARP Replies using its own MAC address for the indicated destination IP addresses. PC-A updates its ARP cache with its default gateway which is now pointing to the threat actor’s host MAC address. R1 also updates its ARP cache with the IP address of PC-A pointing to the threat actor’s MAC address.
The threat actor’s host is executing an ARP poisoning attack. 
  
  The ARP poisoning attack can be passive or active. Passive ARP poisoning is where threat actors steal confidential information. Active ARP poisoning is where threat actors modify data in transit, or inject malicious data.
</p>

<p >
<img width="733" height="457" alt="image" src="https://github.com/user-attachments/assets/1b3cd9d8-aaf8-4c33-a4fb-8c9bddeb9bd1" />

</p>
  
</details>

---

<details> <summary> <strong>📌 DNS Attacks</strong></summary>

---

<p align="justify">
🔹 The Domain Name Service (DNS) protocol defines an automated service that matches resources names with the required numeric network address, such as the IPv4 or IPv6 address.
</p>

<details > <summary><strong>🎯 DNS Open Resolver Attacks </strong></summary>

  ---
  
  <p align="left">
    <h2>📍DNS cache poisoning attacks. </h2>
        Threat actors send spoofed, falsified record resource (RR) information to a DNS resolver to redirect users from legitimate sites to malicious sites.
  </p>

  <p align="left">
    <h2>📍DNS amplification and reflection atacks. </h2>
        Threat actors send DNS messages to the open resolvers using the IP address of a target host. These attacks are possible because the open resolver responds to queries from anyone asking question.
  </p>

  <p align="left">
    <h2>📍DNS resource utilization attacks. </h2>
        This DoS attack consumes all the available resources to negatively affect the operations of the DNS open resolver. The impact of this DoS attack may require the DNS open resolver to be rebooted or services to be stopped and restarted.
  </p>

</details>

<details> <summary> <strong>🎯 DNS Stealth Attacks</summary>

---

 <p align="left">
    <h2>📍Fast Flux. </h2>
        Threat actors use this technique to hide their phishing and malware delivery sites behind a quickly-changing network of compromised DNS hosts. The DNS IP addresses are continuously changed within minutes. Botnets often employ Fast Flux techniques to effectively hide malicious servers from being detected.
  </p>

  <p align="left">
    <h2>📍Double IP Flux. </h2>
        Threat actors use this technique to rapidly change the hostname to IP address mappings and to also change the authoritative name server. This increases the difficulty of identifying the source of the attack.
  </p>

  <p align="left">
    <h2>📍Domain Generation Algorithms. </h2>
        TThreat actors use this technique in malware to randomly generate domain names that can then be used as rendezvous points to their command and control (C&C) servers.
  </p>
  
</details>


<details> <summary> <strong>📍 DNS Domain Shadowing Attacks</strong></summary>

  ---
  
  <p align="left">
    Domain shadowing involves the threat actor gathering domain account credentials in order to silently create multiple sub-domains to be used during the attacks. These subdomains typically point to malicious servers without alerting the actual owner of the parent domain.
    
 </p>
  
</details>


<details> <summary> <strong>📌 DNS Tunneling</strong></summary>
  
  <p align="left">
    It is necessary for the cybersecurity analyst to be able to detect when an attacker is using DNS tunneling to steal data, and prevent and contain the attack. To accomplish this, the security analyst must implement a solution that can block the outbound communications from the infected hosts.
    
 </p>

>
>⚠️For example, a TXT record can store the commands that are sent to the infected host bots as DNS replies. A DNS tunneling attack using TXT works like this:

``` text
a.  The data is split into multiple encoded chunks.

b.  Each chunk is placed into a lower level domain name label of the DNS query.

c.  Because there is no response from the local or networked DNS for the query, the request is sent to the ISP’s recursive DNS servers.

d.  The recursive DNS service will forward the query to the attacker’s authoritative name server.

e.  The process is repeated until all of the queries containing the chunks are sent.

f.  When the attacker’s authoritative name server receives the DNS queries from the infected devices, it sends responses for each DNS query, which contains the encapsulated, encoded commands.

g.  The malware on the compromised host recombines the chunks and executes the commands hidden within.

```

>
> 🛑 To be able to stop DNS tunneling. DNS security solutions, such as CISCO Umbrella, block much of the DNS tunneling traffic by identifying suspicious domains. `Pay particular attention to DNS queries that are longer than average, or those that have a suspicious domain name.`

  
  </details>
  
</details>

---






