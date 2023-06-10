Hacking Instructions for Beginners. 

## Prerequisites

[Install Oracle VM VirtualBox and Kali Linux virtual machine](https://github.com/women4cyber/htb/wiki/How-to-Install-Kali-Linux-using-VirtualBox)  
[Connect to the HackTheBox VPN](https://github.com/women4cyber/htb/wiki/Getting-Started-with-HackTheBox)  

## Step 1: Accessing HackTheBox PC Machine  

1. Start by visiting the [HackTheBox PC machine](https://app.hackthebox.com/machines/PC) website.

<img width="500" alt="htb_pc_main1" src="https://github.com/women4cyber/htb/assets/136072168/2d1b5268-f061-4a44-ac44-3299c7126e78">  

2. If the PC Machine is offline, press the '**Join Machine**' button.  

<img width="500" alt="htb_pc_main2" src="https://github.com/women4cyber/htb/assets/136072168/8135329f-5daf-42a6-ba0a-2cb54736c2e3">  

Once you join the machine, you will be provided with the IP address of the PC Machine, which is '**10.10.11.214**'.  

## Step 2: Gathering Information with Nmap

> **Nmap** is a powerful network scanning tool that can help us discover open ports, services, and vulnerabilities on a target machine. Nmap is pre-installed in Kali Linux.

1. Launch Oracle VM VirtualBox and start the Kali Linux virtual machine (default username "kali" and password "kali"). 
2. Open a terminal in Kali Linux.
Run the following command to perform a TCP port scan with service version detection and default scripts against the target IP address.   
This command will provide you with information about the open ports, services running on those ports, and potential vulnerabilities.  

<pre><code>nmap -sT -Pn -sCV --top-ports 100 10.10.11.214</code></pre> 

> **Note:**  
>     - `nmap`: Nmap is a network scanning tool.  
>     - `-sT`: Performs a TCP scan, which sends TCP SYN packets to the target ports to check for open ports.  
>     - `-Pn`: Skips host discovery and assumes the target is online.  
>     - `-sCV`: Enables version detection and default script scanning, which provides information about the services running on the target.  
>     - `--top-ports 100`: Scans the top 100 most common ports on the target.  

Additionally, you can run a simpler version of the command without specifying the top ports.  
This will perform a scan against all 65535 ports, which might take longer but provides more comprehensive results.

<pre><code>nmap -sT -Pn -sCV 10.10.11.214</code></pre>  

## Step 3: Changing Permissions on /etc/hosts
In some cases, we might need to modify system files to proceed with the exploitation process. Changing permissions on a file can allow us to make necessary modifications.




Run the following command to change the permissions on the /etc/hosts file:
plaintext
Copy code
sudo chmod -R 777 /etc/hosts
This command grants read, write, and execute permissions to all users on the system.

Step 4: Conducting a Full Port Scan
A full port scan helps us identify all open ports on the target machine, allowing us to gain a better understanding of its network services.

Run the following command to perform a full port scan with aggressive timing against the target machine:
plaintext
Copy code
sudo nmap -Pn -p- -T4 10.10.11.214
This command will scan all 65535 ports using aggressive timing parameters to speed up the scanning process.

Step 5: Service Enumeration
Service enumeration helps us gather information about specific services running on the target machine, such as their versions and potential vulnerabilities.

Run the following command to scan a specific port (e.g., port 50051) on the target machine and retrieve service version information:
plaintext
Copy code
nmap -p 50051 -sV -sC -Pn 10.10.11.214
This command will scan port 50051 and provide information about the service running on that port.

Step 6: Installing and Using grpcui
To interact with gRPC services, we can use the grpcui tool, which provides a web




