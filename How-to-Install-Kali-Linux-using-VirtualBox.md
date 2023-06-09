Welcome to this beginner-friendly guide on installing Kali Linux.  
By using Oracle VM VirtualBox, you can create a safe and isolated environment to explore cybersecurity challenges, like the ones on hackthebox.com.  
Oracle VM VirtualBox and Kali Linux are open-source programs.

## Why Use a Virtual Machine?

* **Safety**: Virtual machines provide a protected space for experimenting without risking your main OS. It keeps your personal files (your cat photos) and data safe from potential security risks. Personally, I used to hesitate to try new things on my computer, fearing that I might accidentally break it. With a virtual machine, I could explore and learn without worrying about the consequences.

* **Reproducibility**: Virtual machines allow you to save and restore previous states. If something went wrong or I wanted to start fresh, I could easily revert back to a known working configuration.

* **Flexibility**: With a virtual machine, you can try different setups, tools, and configurations. Kali Linux comes with a wide range of preinstalled programs that can help you solve HackTheBox challenges. These programs are specifically designed for penetration testing and offer powerful tools and utilities to assist you in your cybersecurity endeavors.

Now, let's proceed with the installation of Kali Linux using VirtualBox.

## Prerequisites
Before we begin, make sure you do NOT have the following tools installed:

* Oracle VM VirtualBox
* Kali Linux

## Step 1: Download VirtualBox and Kali Linux

1. Visit the VirtualBox website: [Oracle VM VirtualBox](https://www.virtualbox.org/wiki/Downloads).

2. Download the version of VirtualBox that matches your operating system. Follow the installation instructions specific to your operating system.

3.  Next, go to the Kali Linux website: [Kali Linux](https://www.kali.org/get-kali/#kali-platforms).

4. Under [Kali Virtual Machines](https://www.kali.org/get-kali/#kali-virtual-machines) choose "Kali VirtualBox 64-bit" to download the Kali Linux virtual machine image.
> <img width="500" alt="KaliVirtualBox" src="https://github.com/women4cyber/htb/assets/136072168/51542c9b-28cf-447d-a4fd-ab044f025729">

5. Unzip the Kali Linux folder (e.g. kali-linux-2023.2-virtualbox-amd64.7z)

## Step 2: Open VirtualBox

1. After installing VirtualBox, launch the application. You will see the VirtualBox Manager window.  

2. Click on the "Add" button to import the Kali Linux virtual machine.  
> <img width="500" alt="vm_kali_add" src="https://github.com/women4cyber/htb/assets/136072168/ee0aec07-8ba6-4ae8-bff6-0d96be887193"> 

3. Browse and select the **vbox** file from the unzipped Kali Linux folder (e.g., kali-linux-2023.2-virtualbox-amd64.vbox).  
> <img width="500" alt="vm_kali_choose" src="https://github.com/women4cyber/htb/assets/136072168/2ebc9412-b51f-48ad-afeb-8de36f3bc299"> 

4. Once the virtual machine is added, select it from the list and click on the "Start" button.  
> <img width="500" alt="vm_kali_start" src="https://github.com/women4cyber/htb/assets/136072168/0c8ad45b-85ba-4fac-b028-08d6fb080800"> 

5. The Kali Linux virtual machine will start, and you will see the login screen.  
Enter the default **username "kali"** and **password "kali"** to log in.  
> <img width="500" alt="kali_login" src="https://github.com/women4cyber/htb/assets/136072168/e1a85cd3-2c5a-4532-aa56-780476cb9fd4"> 

_Congratulations! You have successfully installed Kali Linux using VirtualBox. Now you can explore the exciting world of cybersecurity challenges._

