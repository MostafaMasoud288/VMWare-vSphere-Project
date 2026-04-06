# VMWare-vSphere-Project
VMware vSphere Infrastructure Implementation
Date: February 2026

This repository documents the end-to-end deployment and configuration of a VMware vSphere environment. The project covers everything from initial ESXi installation to the implementation of advanced enterprise features like High Availability (HA) and Fault Tolerance (FT).

📋 Table of Contents
Objective

Installation

Deploy vCenter Server as a Virtual Appliance (vCSA)

Connect ESXi Hosts to vCenter Server

Enable Advanced Features (vMotion, HA, and DRS)

Create a Basic VM and Install an OS

Upload ISOs to a Content Library

Operations: Cloning, Snapshotting, and Template Creation

Migrate VMs between ESXi Hosts

Configure Virtual Switches (vSWs) and Port Groups

Management & VM Port Groups

Dedicated switches for Storage and Migration

Create and Manage NFS Datastore

Configure Cluster Services (HA & DRS)

Enable Fault Tolerance (FT) for VMs

🚀 Project Overview
Infrastructure Setup
The project begins with the foundational installation of ESXi hosts and the deployment of the vCenter Server Appliance (vCSA). By centralizing management, the environment allows for the orchestration of multiple hosts and advanced networking.

Networking & Storage
A critical component of this deployment involves configuring Standard or Distributed Switches (vSWs). I implemented specific port groups to isolate traffic types:

Management Traffic: For host access.

vMotion/Migration: For seamless VM movement.

Storage Traffic: To connect to the NFS Datastores configured for shared virtual disk storage.

Business Continuity & High Availability
To ensure "five-nines" availability, the following VMware features were implemented:

vMotion: Live migration of VMs with zero downtime.

vSphere HA: Automatic restart of VMs on functional hosts in the event of a hardware failure.

DRS (Distributed Resource Scheduler): Dynamic load balancing of resources across the cluster.

Fault Tolerance (FT): Providing continuous availability by maintaining a "shadow" secondary copy of a VM that takes over instantly if the primary fails.

Lifecycle Management
The project also demonstrates proficiency in daily operations, such as:

Standardizing deployments using Templates and Content Libraries.

Managing state with Snapshots and Clones.

🛠️ Tech Stack
Hypervisor: VMware ESXi

Management: VMware vCenter Server (vCSA)

Storage: NFS

Networking: Virtual Switches, Port Groups, vMotion TCP/IP Stack
