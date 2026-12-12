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

<details> <summary><strong>📌 DHCP Attack</strong></summary>

<p align="left" > <h2>Normal DHCP Operation</h2>
  DHCP servers dynamically provide IP configuration information to clients.
</p>

<p>
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/a2affb09-6885-4682-9948-c304493728c9" />

</p>

<p align="left"> <h2> DHCP Attacks</h2>
  
  <details> <summary><strong> 📍 DHCP Spoofing Attack</strong></summary>
    
>
>🔹 A DHCP spoofing attack occurs when a rogue DHCP server is connected to the network and provides false IP configuration parameters to legitimate clients. A rogue server can provide a variety of misleading information.

📝 Assume a threat actor has successfully connected a rogue DHCP server to a switch port on the same subnet as the target clients. The goal of the rogue server is to provide clients with false IP configuration information.

<details> <strong><summary> <h2>📍 Steps in a DHCP spoofing attack.</h2> </summary></strong>

---
  
📌 Client Broadcasts DHCP Discovery Messages.

🔹The client broadcast a `DHCP Discover request` looking for a response from a DHCP server. Both servers receive the message.

---

<p align="center">
  <img width="600"  alt="image" src="https://github.com/user-attachments/assets/47012bf7-a365-43fb-abdc-057e76407f26" />

</p>

---

📌 DHCP Servers Respond with Offers.

🔹The Legitimate and rogue DHCP servers each respond with valid IP configuration parameters. `The client replies to the first offer received`.

---

<p align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/28325a76-e8d8-419f-9a15-102d1b5d1ace" />

</p>

---

📌 Client Accepts Rogue DHCP Request

🔹In this scenario, the client received the rogue offer first. It broadcasts a DHCP request accepting the parameters from the rogue server. `The legitimate and rogue server each receive the request`.

---

<p align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/a9c68cd6-c530-4776-93a8-2d6d5278dbc2" />

</p>

---

📌 Rogue DHCP Acknowledges the Request

🔹However, `only the rogue server unicasts a reply to the clients to acknowledge its request`. The legitimate server stops communicating with the client because the request has already been acknowledged.

---

<p align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/96206ba6-ca7c-476b-8adb-eafa989a5db7" />

</p>
  
</details> 


    
  </details>
</p>

  
</details>

---

<details> <summary><strong>📌 HTTP and HTTPS </strong></summary>

---

🔹Some malicious sites take advantages of vulnerable plugins or browser vulnerabilities to compromise the client's system. Larger networks rely on `Intrusion Detection Systems (IDSs)` to scan downloaded files for malware.
>If detected, the IDS issues alerts and records the event to log files for later analysis.

🔹Server connection logs can often reveal information about the type of scan or attack. The different types of connection status codes are listed.

<details> <summary><strong>Connection Status Codes</strong></summary>

|Code Range | Category | Meaning | Example |
|---|---|---| ---|
| 1xx | Informational | Request received: processing continues. |  100 (Cont.) ,101 (Switch Protocols), 102 (Processing) |
| 2xx | Success | Request was successfully received and processed.| 200 (Ok), 201 (Created), 202 (Accepted), 204 (No Content) | 
| 3xx | Redirection | Further action is needed, usually redirecting to another URL. | 301 , 302( Found) , 304 (Not Modified), 307 (Temporary Redirect) |
| 4xx | Client Error | There is a problem with the client's request. | 400 (Bad Request), 401 (Unathorized), 403, 404, 405 (Method Not Allowed), 429 (To Many Request) |
| 5xx | Server Error | The server failed to fulfill a valid request. | 500, 501, 502 (Bad Gateway), 503 (Service Unavailable), 504 (Gateway Timeout) |




  
</details>

  
</details>




