# Remote Desktop Access to an Azure Virtual Machine

## Project Summary

**Description:** A walkthrough of connecting to a Windows 10 Azure Virtual Machine via Remote Desktop Protocol (RDP), including troubleshooting a real connection failure caused by a deallocated VM.

**Languages:** N/A (Azure Portal / GUI-based configuration)

**Environments:** Windows 10, Microsoft Azure

**Technologies/Services Used:** Azure Resource Groups, Azure Virtual Machines, Azure Virtual Network, Remote Desktop Connection


**Why this matters:** Reliable remote desktop protocol is not only convenient but also allows more flexibility in the work place. It supports hybrid work models, allowing employees to alternate between in-office and remote work seamlessly while maintaining access to their resources. This increases productivity and allows workers to be more efficient throughout the day by also having the remote support when needed. 

---

## Overview

Before this project could begin, OSTicket needed a place to live — so the first step was setting up the underlying Azure infrastructure and confirming remote access to it.

1. Starting point: an Azure subscription with OSTicket already installed on the target VM.

![Azure subscription overview](images/image60.png)

2. A resource group named **OS Ticket** was created to house the project. A resource group acts as a container for related resources — grouping things like access control, billing, and lifecycle management under one roof so they can be managed (and later deleted) together.

3. Opening the virtual machine in the Azure Portal surfaces everything needed to connect via Remote Desktop — most importantly, its public IP address.

4. The VM itself: named **wealthbank888**, running Windows 10, hosted in the Central US region, with 2 vCPUs. Its virtual network and subnet were auto-created during VM setup, and the Primary NIC's public IP is what's used to RDP in.

![VM details and public IP](images/image55.png)

## Step-by-Step: Connecting via Remote Desktop

1. Go to **Start Menu → type "Remote" → click Remote Desktop Connection**.

![Opening Remote Desktop Connection](images/image15.png)

2. In the Remote Desktop Connection window, enter the VM's public IP address in the "Computer" field (in this case, `9.234.17.118`).

![Entering the public IP](images/image54.png)

3. Clicking **Connect** returned an error: unable to connect to the remote computer. This was the first troubleshooting moment of the project — a quick check of the VM's status in Azure confirmed the VM had been deallocated (turned off), not that anything was misconfigured.

![Connection error](images/image40.png)

4. To resolve this, the VM was located in the Azure Portal and started. Its status showed **"Stopped (deallocated)"** rather than "Running" — the root cause of the failed connection.

![VM status: stopped](images/image22.png)
![Starting the VM](images/image57.png)

5. After refreshing, the status updated to **"Running,"** and the Remote Desktop connection was attempted again.

![VM status: running](images/image8.png)
![Reconnecting](images/image44.png)

6. Entering the public IP address again and logging in with the VM credentials completed the connection — including accepting the certificate warning that's expected on a fresh connection.

![Login prompt](images/image29.png)
![Certificate warning](images/image4.png)
![Successful login](images/image47.png)

7. With the connection established, the environment was ready for the next phase: installing and configuring OSTicket.

---
