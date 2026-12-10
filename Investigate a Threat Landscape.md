### 🔎 Packet Tracer - Investigate a Threat Landscape (Endpoint Security)

---

> **Background / Scenario**
> 
> The threat landscape consists of all the vulnerabilities that can be exploited by threat actors. Every cybersecurity incident involves the exploitation of vulnerabilities by different types of threat actors. Some threat actors want money, others want to be famous, and yet others want to destroy information and infrastructure.

#### 📝 Note: In this activity, both the Data Center and ISP/Telco sites are locked.

<p align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/db2cd2cf-b580-418a-89b2-1e77ca96c860" />
</p>

---

### 🎯 Objectives

🔹 Part 1: Investigate a Network Configuration Vulnerability

🔹 Part 2: Investigate a Phishing Malware Vulnerability

🔹 Part 3: Investigate a Wireless Network and DNS Vulnerability

---

<details>
  <summary><strong>🔎 Part 1: Investigate a Network Configuration Vulnerability</strong></summary>

## Step 1: Use a guest network to gain access to other devices on the network.

Scenario: A guest wireless network is open and accessible by anyone. By using `Nmap` to run a scan, which can identify and discover details about all the active device. One of the device appears to be a webcam. It's IP address is 192.168.100.101.

---

#### A. I used the **Smartphone 3** and ping the IP address - `ping 192.168.100.101`.

<p align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/ad41c51e-388e-4928-98b7-6f791fcc07e3" />
</p>

🔹 I have successfully ping the webcam IP address and that someone could take control of the webcam.

---

## Step 2: Explore the Home network to identify the vulnerability.

Scenario: Click **Home** and navigate the `Home Office PC`.

🔹 From the Home Office PC I navigate to the command prompt and use the command `ipconfig`.

---

Q1. What is the IP address?

``` text
Answer: 192.168.100.105
```

---

Q2. What is the default gateway?

``` text
Answer: 192.168.100.1
```

#### A. After I confirm the default gateway I pivot to the web browser and enter `192.168.100.1` that lead me to login to the **Home Wireless Router** with a default login credentials - `admin`. 


#### B. Then I navigated to the Wireless Security to Guest Network submenu.

---

<p align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/9c3c89b9-c621-46cb-8a79-1ad5341b1db2" />
<p/>

---

Q3. Review the **Basic Wireless Settings**. Which of the radios are active?

``` text
Answer: 2.4 GHz and 5 GHz - 2 and 5 Ghz - 1 are active.
```

---

Q4. Review the **Basic Wireless Settings**. What are the SSIDs that are assigned to these radios?

``` text
Answer: For the 2.4 GHz and 5 GHz-2 radios, the SSID is HomeNet. 
For the 5 GHz-1 radio, the SSID is Guest.
```

---

Q5. Click **Wireless Security** submenu. Is security activated for each of the radios? Are passphrases set?

---

``` text
Answer: For the 2.4 GHz and 5 GHz - 2, the security mode is set 
to WPA2 Personal with a passphrase of homePa55. 
5 GHz -1 has a security mode set to disabled.
```

---

Q6. Is the Guest network active? If so, on which radio?

``` text
Answer: Yes, the guest network is active on 5 GHz -1.
```

---

Q7. What would you propose to secure this network?

``` text
My recommendation is to set to WPA 2 personal, Encryption to AES and set a strong passphrase. 
Configure the router to block guest device from 
communicating with in internal local network devices. 
Then change the router's default login credentials.
```

</details>

---

<details>
  <summary><strong>🔎 Part 2: Investigate a Phishing Malware Vulnerability</strong></summary>

## Step 1: Pose as a threat actor and create a phishing email. (Adversary POV)

Scenario: Navigated to the Cafe network. I have compose a phishing email where I would persuade users to direct them to a link `pix.example.com`.

I have send the phishing email from the following;
- `user1@mail.isp.net`
- `user2@mail.isp.net`
- `user3@mail.isp.net`

<p align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/3d3a0f3f-cb65-44e4-802f-aca34c7d66f4" />
<p/>

---

## Step 2: Open the emails received from the threat actor. (Victim POV)

Scenario: I navigated to the **Branch Office** choose the device `Laptop BR-1` to check my email.

<p align="center">
  <img width="600"  alt="image" src="https://github.com/user-attachments/assets/b052aa59-0c63-4bb4-ba0a-4b864eef92d2" />
<p/>

#### A. I click the link and directed me to the domain `http://pix.example.com`. 

Q1. What happened when the webpage loaded?

``` text
Answer: It encrypted my files and I need to pay for it 
before the due or my files will be lost.
```

---

<p align="center" >
  <img width="600"  alt="image" src="https://github.com/user-attachments/assets/f5f8d57d-9273-41e1-9df0-bb843dc42930" />
</p>

---

Q2. What is this type of attack called?

``` text
Answer: A ransomware attack
```

---

Q3. Describe the damage this type of attack can cause within an organization?

```text
Answer: The organization faces direct cost from ransom demands and lost revenue during downtime. 
This will also cause reputational damage and legal penalties
leading to loss of customer trust and potential regulatory fines.
```

</details>

---

<details>
  <summary><strong>🔎 Part 3: Investigate a Wireless network and DNS Vulnerability</strong></summary>
  
>
> **In this part, you will investigate how a rogue access point can be used to entice users to connect to a fake wireless network. When combined with network services such as DHCP and DNS, users can become victims of malicious website attacks through DNS hijacking.

---

## Step 1: Connect to the threat actor's wireless network.

#### A. Using the `Cafe Customer` laptop navigated to `PC Wireless` application to connect from an available wireless networks.

<p align="center" >
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/d5fc6f42-880d-45b7-9c9f-efb8f9229a8a" />
</p>

Q1. If you were in the Cafe, which wireless network would you chose to connect to? Explain.

``` text
Answer: I would choose the one with a security like WPA/WPA2 Personal. 
You can check this on the network details. 
Because this would guaranty that the connection is safe.

Upon looking at the wireless connection available. 
There are distinct name - 1 Cafe_WiFi and 3 Cafe_WIFI_Fast. 
On this activity I should connect to the Cafe_WIFI_Fast.
```

---

## Step 2: Visit your favorite social media site.

#### A. I navigated to a web `friends.example.com`.

Q2. What happened?

``` text
Answer: I was directed to a ransomware attack 
similar to the previous attack from 
the Branch Office that encrypted my files.
```

---

 Q3. What was the URL for the malware server that was used in the phishing attack scenario? Is it the same?

 ``` text
Answer: The URL is friends.example.com. 
The attack is the same from the phishing attack scenario.
```

---

## Step 3: Investigate the source of the attack.

---

Scenario: From the Cafe Customer Laptop, I have check the IP Configuration and navigated to the VPN Laptop to also check the IP Configuration.

<p align="center" >
  <img width="700" alt="image" src="https://github.com/user-attachments/assets/5ccc26e3-12c9-4c91-9ca7-70c0e4fae8c1" />
</p>

---

Q1. What are the differences between the addresses of the laptops?

``` text
Answer: They have different DNS Server -- 
VPN Laptop has 10.2.0.125, while Cafe Customer has 192.168.10.199. 
The network ID is also different, 
for the VPN -- 192.168.0.# while 
Cafe Customer -- 192.168.10.#
```

---

🔹 Investigate the Cafe Hacker Laptop

Q2. What is its IP address? Why is this significant?

``` text
 The IP address of the Cafe Hacker laptop is 10.6.0.250. 
 Looking at the DNS table on both friends.example.com and 
 pix.example.com resolve to 10.0.6.250.

The attacker has set up a rogue DHCP server on 
the local cafe Wi-Fi network assigns the hacker 
laptop's own IP address as the victim's DNS server.
```

---

<p align="center" >
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/56bfc6fc-b01f-4076-9508-6a42f5003e29" />
</p>

---

#### A. Under the DHCP. Notice that the DNS server address distributed to the host over DHCP is the same one assigned to `Cafe Customer`.

<p align="center" >
  <img width="1341" alt="image" src="https://github.com/user-attachments/assets/cad0335b-b073-487d-aa65-a66d4d155ce6" />
</p>

---

Q3. What are the steps in this attack?

``` text
1. Set Up a Rogue DHCP Server. The attacker configured the Cafe Hacker Laptop to act as an rogue DHCP sever on the local public Wi-Fi network.

2. Distribute malicious network settings to victims. When a victim (such as Cafe Customer) connects to the cafe network and requests an IP address via DHCP, the rogue DHCP server responds first and assigns the attacker's own IP address as the victim's DNS server.

3. Configure a malicious DNS Server (DNS Spoofing). The attacker enabled the DNS service on their laptop and created false A Records that map legitimate domain names (such as friends.example.com) to a malicious server's IP address (10.6.0.250).

4. Intercept and Redirect Victim Traffic. When the victim attempts to visit the legitimate website, their device queries the rogue DNS server on the hacker's laptop, which resolves the domain to the fraudulent IP address.

5. The victim's browser id silently redirected to the fake/malicious web server instead of the real site, allowing the attacker to steal login credentials or infect the victim's device malware. 
```

</details>




