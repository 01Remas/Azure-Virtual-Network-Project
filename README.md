# Azure-Virtual-Network-Project

Project Overview

This project demonstrates the creation and configuration of an Azure Virtual Network using Microsoft Azure.

The network represents a small company environment with two subnets, each associated with a separate Network Security Group (NSG).

**Project Objectives**

* Understand Azure Virtual Networks.
* Create and organize Azure Resource Groups.
* Configure IP address spaces and subnets.
* Understand Network Security Groups (NSGs).
* Associate NSGs with the appropriate subnets.
* Document the network architecture.

**Environment**

* Cloud Platform: Microsoft Azure
* Subscription: Azure for Students
* Region: Spain Central
* Resource Group: RG-Azure-VNet-Project
* Virtual Network: VNet-Office
* Address Space: 10.0.0.0/16

**Network Configuration**

Component	Configuration
Web Subnet	10.0.1.0/24
Management Subnet	10.0.2.0/24
Web NSG	NSG-Web
Management NSG	NSG-Management

**Implementation** 
 1. Azure Virtual Networking<br>
 2.  IPv4 Addressing and Subnetting<br>
 3.  Network Security Groups (NSGs)<br>
 4.  Cloud Network Configuration<br>
 5.  Azure Resource Management<br>

**Network Components**

* Resource Group

* Organizes and manages related Azure resources.

* Virtual Network

* Provides a private networking environment for Azure resources.

*  Subnets

* Divide the virtual network into smaller network segments.

* Network Security Groups

* Control inbound and outbound network traffic through security rules.

* Network Architecture

**The virtual network contains two subnets:**

* Web-Subnet: 10.0.1.0/24
* Management-Subnet: 10.0.2.0/24

Each subnet is associated with its own Network Security Group.

**Skills Gained**

* Microsoft Azure Fundamentals
* Virtual Network Configuration
* IPv4 Addressing and Subnetting
* Network Security Groups
* Cloud Networking
* Azure Resource Management
* Technical Documentation

**Screenshots**
The following screenshots demonstrate the Azure Virtual Network configuration performed during this project.

- [View Resource Group](Screenshots/Resource-Group.png)
- [View Virtual Network](Screenshots/Virtual-Network.png)
- [View Address Space](Screenshots/Address-Space.png)
- [View Subnet Configuration](Screenshots/Subnet-Configuration.png)
- [View Web NSG](Screenshots/NSG-Web.png)
- [View NSG Inbound Rules](Screenshots/NSG-Inbound-Rules.png)
- [View NSG Outbound Rules](Screenshots/NSG-Outbound-Rules.png)
- [View Network Architecture Diagram](Screenshots/08-Azure-VNet-Network-Diagram.png)<br>

**Conclusion**<br>
This project provided practical experience in creating and organizing Azure network resources, configuring subnets, associating Network Security Groups, and understanding cloud network security.
