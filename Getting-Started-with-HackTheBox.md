In this guide, I'll walk you through the process of signing up, downloading the necessary toolsand launching the VPN in Kali Linux.  

### Step 1: Sign Up for HackTheBox

1. Visit the HackTheBox website: [HackTheBox](https://www.hackthebox.eu/).
2. Click on the **Get Started** button and choose  [HTB Labs: Level up your hacking skills](https://app.hackthebox.com/invite).  
<img width="500" alt="htb_main" src="https://github.com/women4cyber/htb/assets/136072168/a343ca4d-fae2-4bd8-86d5-5f0e5cbb4ce3">  

3. Fill in the required details and complete the registration process.
<img width="500" alt="htb_labs_singup" src="https://github.com/women4cyber/htb/assets/136072168/7eafd6ec-dd92-4846-89df-eaf67deaeed3">

4. Once registered, log in to your [HackTheBoxLabs](https://app.hackthebox.com/home) account using the credentials you provided. Do not forget to validate your email.  

### Step 2: Downloading Kali Linux and Setting Up VPN

1. If you haven't already, follow the previous instructions to [download and install Oracle VM VirtualBox and Kali Linux](https://github.com/women4cyber/htb/wiki/How-to-Install-Kali-Linux-using-VirtualBox).  
2. Launch Oracle VM VirtualBox and start the Kali Linux virtual machine (default username "kali" and password "kali").
3. Once Kali Linux is booted up, open the terminal.
4. In the terminal, update the package lists by running the following command: 

<pre><code>sudo apt update</code></pre>

5. Install the OpenVPN package by running the command: 
<pre><code>sudo apt install openvpn</code></pre>  

6. Download your HackTheBox VPN configuration file from the HackTheBox website. It should have a `.ovpn` extension.
7. Place the downloaded `.ovpn` file in the `/etc/openvpn/` directory. You can use the following command to copy the file: 
<pre><code>sudo cp /path/to/your/vpn-config.ovpn /etc/openvpn/</code></pre>  

8. To connect to the HackTheBox VPN, run the command: 
<pre><code>sudo openvpn /etc/openvpn/your-vpn-config.ovpn</code></pre>

9. Enter your HackTheBox username and password when prompted.

Congratulations! You are now connected to the HackTheBox VPN in Kali Linux. You can start exploring the challenges and sharpen your cybersecurity skills on the HackTheBox platform.

_Happy hacking!_
