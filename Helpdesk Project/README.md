# Overview
- This helpdesk features the demonstration of key skills of a tier 1 helpdesk professional. This project will show the installation and configuration of Windows client and server (Version 2022), as well as key skills such as patch management, user account management.


# Tools Used
- VMware Workstation Pro: Hypervisor
- Windows Server 2022: Domain Controller
- Windows 11 Pro: User Workstation
- Action1: Patch Management Platform

# Table of contents
- [Deploying Windows Server 2022](#1-Deploying-Windows-Server-2022)
- [Configuring Active Directory]
- [Creating User Accounts]
- [Deploying a Windows 11 client]

# 1) Deploying Windows Server 2022
- I obtained the ISO file to deploy the Windows server on Microsoft's evaluation center webpage
- Direct link: https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022

- I followed the installation instructions, and deployed the Windows server
<img width="1026" height="767" alt="image" src="https://github.com/user-attachments/assets/95f9284b-3484-45ad-9d99-375aac69a30b" />

- Section 2 involves the installation and configuration of active directory onto the server.

# 2) Configuring Active Directory
- This section focuses on the implementation of active directory, and converting the server into a domain controller.

- To begin with configuring Active Directory, I installed the feature of Active Directory Domain Services (ADDS) onto the server.
<img width="1021" height="727" alt="image" src="https://github.com/user-attachments/assets/70f8cf48-2aac-4bcc-ad04-c5c613e0cbf7" />

- We can see that the installation of ADDS was successful, but requires the promotion of the server to a domain controller (DC) to continue.

- To promote the server into a domain controller, I utilized PowerShell to continue the process of DC promotion
<img width="1021" height="676" alt="image" src="https://github.com/user-attachments/assets/3622259a-a223-4448-b542-4bc92e274597" />

- I followed the intial process of DC promotion using the GUI, but once I configured the settings I began use PowerShell.
<img width="982" height="332" alt="image" src="https://github.com/user-attachments/assets/952317e5-3272-48a6-82f2-b8fddbc50e22" />

- However, the command failed since the local administrator account had no password present, causing the command to fail.
<img width="957" height="202" alt="image" src="https://github.com/user-attachments/assets/ebc90aab-9f71-427b-a473-b82c159a01bb" />

- As a result, I changed the local administrator account password to fit the password complexity requirements.
<img width="1020" height="282" alt="image" src="https://github.com/user-attachments/assets/3af95862-bd09-4131-b67f-11893b4c3263" />

- Once the password requirements were met, the server was promoted into a Domain Controller.

<img width="1025" height="767" alt="image" src="https://github.com/user-attachments/assets/b95d1f50-fc77-4264-bd37-fc1867a5e04a" />

- I also created a network share to simplify further sections of the project.
<img width="1400" height="740" alt="image" src="https://github.com/user-attachments/assets/5e214219-9dec-46df-a0bd-8d35b344e739" />

- Section 3 involves the creation of two user accounts  to be used for later sections in the project.

# 3) Creating User Accounts
- This section features the creation of two user accounts: Vincent and Lorena using the GUI.

- I created the first user account: Vincent
<img width="555" height="467" alt="image" src="https://github.com/user-attachments/assets/bc1d1607-f85e-4bb3-baff-a56155041626" />

- I began to create the second user account: Lorena
<img width="562" height="482" alt="image" src="https://github.com/user-attachments/assets/d01c2d0d-53a3-4ce4-8d94-f764121960ce" />

- We can see both user accounts within the User's container.
<img width="1472" height="699" alt="image" src="https://github.com/user-attachments/assets/b444e19b-6d16-47ed-9e78-7c4639966828" />


# 4) Deploying a Windows 11 client
- This section involves the installation of two Windows 11 VMs, and joining the machines to the **phoenixtech.net** domain.

- I obtained an ISO file for Windows 11 on the Download Windows 11 page: https://www.microsoft.com/en-us/software-download/windows11
- Once I downloaded the disk file, I configured it through VMware, but I changed the network settings to be host-only to bypass the microsoft account page.
<img width="1142" height="432" alt="image" src="https://github.com/user-attachments/assets/eaa9302e-3bed-443f-b2ce-0cfc129f1d50" />

- Once Windows 11 booted up, I followed the installation instructions
<img width="927" height="666" alt="image" src="https://github.com/user-attachments/assets/b68e41f2-dc13-47b6-9622-c59bb3ab9cfa" />

- Once I reached this screen, I pressed Shift+fn+f10 to bring up a command prompt and used the command OOBE\BYPASSNRO to allow me to create a local account
<img width="942" height="665" alt="image" src="https://github.com/user-attachments/assets/896e9366-62aa-407f-9744-f89bbc62d744" />

- By clicking the option of "I don't have internet", I was able to create a local account, and finish the setup process of the VM.
<img width="937" height="605" alt="image" src="https://github.com/user-attachments/assets/e1de0f91-3a8e-4de8-a382-79ff1bd9b718" />

- Once the VM was configured, I began to configure the domain's network settings.














