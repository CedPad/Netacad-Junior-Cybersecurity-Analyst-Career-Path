# Packet Tracer - Investigate a Threat Landscape (Endpoint Security)

Background / Scenario
The threat landscape consists of all the vulnerabilities that can be exploited by threat actors. Every cybersecurity incident involves the exploitation of vulnerabilities by different types of threat actors. Some threat actors want money, others want to be famous, and yet others want to destroy information and infrastructure.

Note: In this activity, both the Data Center and ISP/Telco sites are locked.

<p align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/db2cd2cf-b580-418a-89b2-1e77ca96c860" />
</p>

Objectives

Part 1: Investigate a Network Configuration Vulnerability
Part 2: Investigate a Phishing Malware Vulnerability
Part 3: Investigate a Wireless Network and DNS Vulenrability

Instructions

Part 1: Investigate a Network Configuration Vulnerability

Step 1: Use a guest network to gain access to other devices on the network.

Scenario: A guest wireless network is open and accessible by anyone. By using `Nmap` to run a scan, which can identify and discover details about all the active device. One of the device appears to be a webcam. It's IP address is 192.168.100.101.

A. I used the **Smartphone 3** and ping the IP address - `ping 192.168.100.101`.

<p align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/ad41c51e-388e-4928-98b7-6f791fcc07e3" />
</p>

- I have successfully ping the webcam IP address and that someone could take control of the webcam.

Step 2: Explore the Home network to identify the vulnerability.

Scenario: Click **Home** and navigate the `Home Office PC`.

- From the Home Office PC I navigate to the command prompt and use the command `ipconfig`.

Q1. What is the IP address?

``` text
Answer: 192.168.100.105
```

Q2. What is the default gateway?

``` text
Answer: 192.168.100.1
```

A. After I confirm the default gateway I pivot to the web browser and enter `192.168.100.1` that lead me to login to the **Home Wireless Router** with a default login credentials - `admin`. 


B. Then I navigated to the Wireless Security to Guest Network submenu.

<p align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/9c3c89b9-c621-46cb-8a79-1ad5341b1db2" />
<p/>

Q3. Review the **Basic Wireless Settings**. Which of the radios are active?

``` text
Answer: 2.4 GHz and 5 GHz - 2 and 5 Ghz - 1 are active.
```

Q4. Review the **Basic Wireless Settings**. What are the SSIDs that are assigned to these radios?

``` text
Answer: Broadcast SSID are enabled
```

Q5. Click **Wireless Security** submenu. Is security activated for each of the radios? Are passphrases set?

``` text
Answer: For the 2.4 GHz and 5 GHz - 2, the security mode is set to WPA2 Personal with a passphrase of homePa55. 5 GHz -1 has a security mode set to disabled.
```

Q6. Is the Guest network active? If so, on which radio?

``` text
Answer: Yes, the guest network is active on 5 GHz -1.
```

Q7. What would you propose to secure this network?

``` text
My recommendation is to set to WPA 2 personal, Encryption to AES and set a strong passphrase. Configure the router to block guest device from communicating with in internal local network devices. Then change the router's default login credentials.
```

Part 2: Investigate a Phishing Malware Vulnerability

Step 1: Pose as a threat actor and create a phishing email. (Adversary POV)

Scenario: Navigated to the Cafe network. I have compose a phishing email where I would persuade users to direct them to a link `pix.example.com`.

I have send the phishing email from the following;
- `user1@mail.isp.net`
- `user2@mail.isp.net`
- `user3@mail.isp.net`

<p align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/3d3a0f3f-cb65-44e4-802f-aca34c7d66f4" />
<p/>

Step 2: Open the emails received from the threat actor. (Victim POV)

Scenario: I navigated to the **Branch Office** choose the device `Laptop BR-1` to check my email.

<p align="center">
  <img width="600"  alt="image" src="https://github.com/user-attachments/assets/b052aa59-0c63-4bb4-ba0a-4b864eef92d2" />
<p/>





