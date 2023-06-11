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
<img width="500" alt="nmap1" src="https://github.com/women4cyber/htb/assets/136072168/661609f9-6535-4912-82be-9ee6ba1683e6">  

> **Note:** 
> * `nmap`: Nmap is a network scanning tool.  
> * `-sT`: Performs a TCP scan, which sends TCP SYN packets to the target ports to check for open ports.  
> * `-Pn`: Skips host discovery and assumes the target is online.  
> * `-sCV`: Enables version detection and default script scanning, which provides information about the services running on the target.  
> * `--top-ports 100`: Scans the top 100 most common ports on the target.  

Additionally, you can run a simpler version of the command without specifying the top ports.  
This will perform a scan against all ports, which might take longer but provides more comprehensive results.

<pre><code>nmap -sT -Pn -sCV 10.10.11.214</code></pre>  

> **Note:**
> Use the **right arrow** to complete Kali Linux suggestion.  
> <img width="500" alt="terminal_autocomplete" src="https://github.com/women4cyber/htb/assets/136072168/1a6365d9-9cd0-491b-bab5-84851d9c9ad3"> 

Run the following command to perform a TCP scan on all ports with aggressive timing and version detection:  

<pre><code>nmap -Pn -p- -T4 10.10.11.214</code></pre>  

<img width="500" alt="nmap3" src="https://github.com/women4cyber/htb/assets/136072168/e59b0369-53d7-4540-a66e-5cf054cfcb4b">. 


> **Note:**. 
> * `-p-`: Scans all ports  
> * `-T4`: Sets aggressive timing template  
  
**50051** is the default port for the gRPC channel 

> ## Optional: Step 3: Add PC Machine IP address to hosts.   
> 
> In some cases, you might need to modify system files to proceed with the exploitation process. Changing permissions on a file can allow you to make necessary modifications.  
>
> <img width="500" alt="hosts2" src="https://github.com/women4cyber/htb/assets/136072168/ec98de6b-ace0-4390-b737-50ee67303d5d">  
>
> Run the following command to change the permissions on the `/etc/hosts` file:  
> 
> <pre><code>sudo chmod -R 777 /etc/hosts</code></pre>  
> 
> <img width="500" alt="hosts3" src="https://github.com/women4cyber/htb/assets/136072168/10e762dd-060d-4e54-8770-d313ff696c07">  
> 
> **Note:**
> * `sudo`: Runs the command with administrative privileges.  
> * `chmod -R 777`: This command grants read, write, and execute permissions to all users on the system.  
> 
> Include the '**10.10.11.214**' IP address of the PC Machine to `hosts` file (e.g. '10.10.11.214    htb-pc) and save the file.  
> 
> <img width="400" alt="hosts4" src="https://github.com/women4cyber/htb/assets/136072168/41e41142-cb4f-4ee7-853c-a3fcbf5e32a8">
> 
> The same command as in the previous step, but now you can use `htb-pc` instead of typing full IP address:  
>
> <pre><code>nmap -Pn -p- -T4 htb-pc</code></pre>  
>
> <img width="500" alt="hosts5" src="https://github.com/women4cyber/htb/assets/136072168/cfc726be-f81b-4d1e-abba-c63782dd7210">. 
>
  
## Step 4: Service Enumeration
Service enumeration helps us gather information about specific services running on the target machine, such as their versions and potential vulnerabilities.  
Run the following command to scan a specific port (e.g., port 50051) on the target machine and retrieve service version information:  
 
<pre><code>nmap -p 50051 -sV -sC -Pn htb-pc</code></pre>   

## Step 5: Installing grpcui and grpcurl

To interact with gRPC services, we can use the grpcui and grpcurl tools.  

`grpcui` is a command-line tool used to interactively explore gRPC services. It provides a **web UI** that allows you to make gRPC requests and view the service definition.  
It can be helpful when working with gRPC APIs.
  
`grpcurl` is a command-line tool for making gRPC requests directly **from the terminal**. It allows you to interact with gRPC servers, send requests, and inspect the responses.  
It is useful for testing and debugging gRPC services.  

1. To check if grpcui and grpcurl are installed in Kali Linux, you can run the following commands:  

<pre><code>grpcui --version</code></pre>  
<pre><code>grpcurl --version</code></pre>  

<img width="300" alt="grpcui__grpcurl_versions1" src="https://github.com/women4cyber/htb/assets/136072168/19aec0f8-a514-45ce-8ec4-f00b82df25ea">  

If you see the message grpcui: command not found, it means that grpcui is not installed.
Similarly, if you see the message grpcurl: command not found, it means that grpcurl is not installed.

2. Download the grpcui and grpcurl binaries. You can visit the GitHub releases page for each tool and download the appropriate binary for your system:  
* [grpcui GitHub releases](https://github.com/fullstorydev/grpcui/releases). 
* [grpcurl GitHub releases](https://github.com/fullstorydev/grpcurl/releases) 

<img width="300" alt="grp_downloads" src="https://github.com/women4cyber/htb/assets/136072168/42d6b9c3-0d30-476a-9c07-3a80623e6d01">. 

> **Note:** 
> Command to check your Kali Linux version:  
> <pre><code>uname -m</code></pre>  
> <img width="300" alt="linux_version" src="https://github.com/women4cyber/htb/assets/136072168/cf2d1abe-a8b6-4c7c-b325-c4f3da19f469">  
>  
>  * `uname`: is used to retrieve certain system information from a Linux OS.  
>  * `-m`: provides the machine hardware name or architecture   

3. Once downloaded, unzip the downloaded files. You can do this by navigating to the directory where the downloaded files are located and running unzip

<pre><code>cd /home/kali/Downloads</code></pre>  
<pre><code>ls</code></pre>  

<img width="500" alt="cd_ls_downloads" src="https://github.com/women4cyber/htb/assets/136072168/f25430f9-fd32-4ddb-b13e-9facf4e0c0b6">   
  
> **Note:**  
> * `cd`: is used to change the current working directory to the specified directory path  
> * `ls`: is used to list the files and directories in the current directory. 

<pre><code>tar -xzf [filename]</code></pre> 
e.g. 
<pre><code>tar -xzf grpcurl_1.8.7_linux_x86_64.tar.gz</code></pre>. 

> **Note:**  
> * `tar`: is used to create, view, extract, and manipulate archive files in the tar format 
> * `-xzf`: -x option tells tar to extract the files, the -z option indicates that the input file is compressed with gzip, and the -f option specifies the input file   

<img width="500" alt="unzip_grpcurl" src="https://github.com/women4cyber/htb/assets/136072168/d6cca25f-ce07-4280-a6ee-1dce2db24790">.    
<img width="300" alt="unzip_grpcui_grpcurl2" src="https://github.com/women4cyber/htb/assets/136072168/50c3eb08-e0f1-4414-8c14-cd8fdb024fc7">  

4. Move the `grpcui` and `grpcurl` binaries to a directory in your system's PATH. For example, you can move them to the `/usr/local/bin` directory using the following commands:

<pre><code>sudo mv grpcui /usr/local/bin/</code></pre>  
<pre><code>sudo mv grpcurl /usr/local/bin/</code></pre> 

<img width="300" alt="move_grpcui_grpcurl" src="https://github.com/women4cyber/htb/assets/136072168/1d062110-a1c4-41ac-96f1-2b642c46c804">. 

5. Make the binaries executable by running the following commands:
shell

<pre><code>sudo chmod +x /usr/local/bin/grpcui</code></pre>  
<pre><code>sudo chmod +x /usr/local/bin/grpcurl</code></pre>
  
<img width="300" alt="executable_grp" src="https://github.com/women4cyber/htb/assets/136072168/22e15260-8ede-4c63-a7f2-df2a6d04e10d">  

> **Note:**  
> * `chmod`: is used to change the permissions of files and directories (one more example in optional step 3) 
> * `+x`: is used for setting the executable permission for the file or directory. The + symbol signifies adding permissions, and x represents the executable permission.    

6. Verify the installation by running the respective version commands again:  

<pre><code>grpcui --version</code></pre>  
<pre><code>grpcurl --version</code></pre>  

<img width="300" alt="grp_version2" src="https://github.com/women4cyber/htb/assets/136072168/ac82a919-15a7-48d4-9788-7689093a3b04">. 

If everything is installed correctly, you should see the version information for grpcui and grpcurl without any error messages.  
Now you can proceed with using these tools for interacting with gRPC services.  

## Step 6: Using grpcui



## Step 7: Using grpcurl

_The name and password can be used random, I will use the name: cyber and the password cyber_

_I have to create twice the same user to log in successfully, I do not know the root cause of this issue. So if you cannot log in or log in with `-v` parameter, recreate the user with the same name and password._



<pre><code></code></pre> 


## Submit 'User Own' Flag  

1. Copy the flag hash from your terminal. The flag hash will look something like this: 04d2f13d1b2a5624c9f945b4c4979c0a. This hash represents your achievement in obtaining user-level access on the machine.  

2. Open the [HackTheBox PC machine](https://app.hackthebox.com/machines/PC) website.  
On the PC machine page, locate the section for submitting flags (press 'Submit Flag')

<img width="500" alt="htb_submit_flag" src="https://github.com/women4cyber/htb/assets/136072168/722fb926-9c0c-43a8-b1d7-256d57daae46">. 

3. Enter the flag hash you copied from the terminal into the input field on the submission form.  
Rate the difficulty of the machine based on your experience.  
Once you have entered the flag hash and rated the difficulty, click on the 'Submit Flag' button to submit your achievement.  

<img width="300" alt="submit_user_glag" src="https://github.com/women4cyber/htb/assets/136072168/45dd8f07-5100-4668-8c60-457f5dadc745">. 

<img width="500" alt="check_user_flag" src="https://github.com/women4cyber/htb/assets/136072168/cedf5716-b66e-4cda-aeff-89a7038c73f2">. 

_'User Own' flag confirms that you have completed the user-level objectives and obtained access to the machine as a regular user._  

