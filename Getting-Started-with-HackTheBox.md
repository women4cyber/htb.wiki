In this guide, I'll walk you through the process of signing up, downloading the necessary tools and launching the VPN in Kali Linux.  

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

<img width="300" alt="terminal_button" src="https://github.com/women4cyber/htb/assets/136072168/f7ffad97-c279-447e-a005-38629d622603">  

> Optional: Change font size in the terminal (I work on a laptop and for me, it is difficult to read 10pt size font)  
Terminal -> File -> Prefernces -> Appereance -> Font -> Change -> Size -> e.g. 14 -> Ok -> Ok     

<img width="300" alt="terminal_change_fontsize1" src="https://github.com/women4cyber/htb/assets/136072168/d29d3b64-c5d2-488d-a68a-aff95bb3da69">.  
<img width="300" alt="terminal_change_fontsize2" src="https://github.com/women4cyber/htb/assets/136072168/343cbaa2-8e77-4155-9105-0c8379e0d7a6">

4. Optional: In the terminal, update the package lists by running the following command:  

<pre><code>sudo apt update</code></pre>

5. Check that OpenVPN is installed:  
<pre><code>openvpn --version</code></pre>  
<img width="500" alt="openvpn_version" src="https://github.com/women4cyber/htb/assets/136072168/9e390dfc-e367-46bd-8613-99b3d3e47410">

> If you do not have OpenVPN, install it by running the command: 
<pre><code>sudo apt install openvpn</code></pre>  

6. Download your HackTheBox VPN configuration file from the HackTheBox website.  
It should have a `.ovpn` extension.  

<img width="500" alt="htb_vpn1" src="https://github.com/women4cyber/htb/assets/136072168/fe4dd160-36e9-4c51-aa1a-f537e4596f77">. 

<img width="300" alt="htb_vpn2" src="https://github.com/women4cyber/htb/assets/136072168/b16415e6-e326-47b1-b7f4-6859ce012f38">. 

<img width="300" alt="htb_vpn3" src="https://github.com/women4cyber/htb/assets/136072168/00137c5c-236b-47e6-b621-5dc527980f9c">.  

_Answer from the 'hackthebox' webpage, what to choose  UDP or TCP protocol:_  
_UDP is the default and works best for most people, though switching to TCP can help in cases where you are experiencing some client-side packet filtering or stability issues._  

<img width="300" alt="htb_vpn4" src="https://github.com/women4cyber/htb/assets/136072168/9b99a112-21f0-4f64-b0f1-46bc4b19799e">

7. Place the downloaded `.ovpn` file in the `/etc/openvpn/` directory. You can use the following command to copy/move the file: 
  
> _Note!_  
`cp command - copy file`  
`mv command - move file`  

<pre><code>sudo cp /path to your/vpn-config.ovpn /etc/openvpn/</code></pre> 
> e.g.    
<pre><code>sudo cp /home/kali/Downloads/lab_women4cyber.ovpn /etc/openvpn/</code></pre>  

<img width="500" alt="htb_vpn5" src="https://github.com/women4cyber/htb/assets/136072168/c931619e-77c3-4dbf-a0bb-36acb5ecdb3c">. 

> Optional: You can check 'openvpn' folder to ensure that the file is in place. 

<img width="300" alt="htb_vpn6" src="https://github.com/women4cyber/htb/assets/136072168/00e5b799-de61-420a-b268-27aa0e45eada">. 

8. To connect to the HackTheBox VPN, run the command: 

<pre><code>sudo openvpn /etc/openvpn/your-vpn-config.ovpn</code></pre>  
> e.g.  
<pre><code>sudo openvpn /etc/openvpn/lab_women4cyber.ovpn</code></pre>   

In the log you will see a record like: 'Initialization Sequence Completed'. 

<img width="500" alt="vpn_connect1" src="https://github.com/women4cyber/htb/assets/136072168/9785bd30-5a54-4368-b79a-3efcbe582e1b"> 
 
...  
<img width="500" alt="vpn_connect2" src="https://github.com/women4cyber/htb/assets/136072168/aface4e0-08c3-41ec-9deb-d0da53704729">

> Check connection at [HackTheBox](https://app.hackthebox.com/home) webpage: 

> If you still see 'offline':  

<img width="300" alt="htb_vpn7" src="https://github.com/women4cyber/htb/assets/136072168/cf24188f-672a-4e23-86a0-ba1337a82d89">. 
 
> Try to refresh the webpage:  

<img width="280" alt="vpn_connect4" src="https://github.com/women4cyber/htb/assets/136072168/75b4869a-4db6-41e2-a705-341ab64e3685">  


_Congratulations! You are now connected to the HackTheBox VPN in Kali Linux. You can start exploring the challenges and sharpen your cybersecurity skills on the HackTheBox platform._

_Happy hacking!_
