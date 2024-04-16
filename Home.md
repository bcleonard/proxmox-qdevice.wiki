Welcome to the proxmox-qdevice wiki!

- [History of the Project](#history-of-the-project)
- [Pre-requisites](#pre-requisites)
- [What's Supported?](#whats-supported)
- [What's NOT Supported?](#whats-not-supported)
- [What's My Configuration?](#whats-my-configuration)

## History of the Project

## Pre-requisites

## What's Supported?

## What's NOT Supported?

## What's My Configuration?

I have a two (2) node Proxmox cluster.   The two nodes are not running a HA configuration, but rather one (1) node contains all of my virtual instances I use for work (plus a few others) and the second node is for all my personal virtual instances.

I needed an external qdevice running on a device that wasn't one of the two.   I have a Network Attached Storage (NAS) device that has the ability to run virtual machines.  I have various raspberry pi's running as well, but my NAS runs 24x7 with a UPS so for availablity and stability, I went with it.

I created a small virtual instannce on the NAS server with 1 CPU, 1 GB memory & 10 GB disk space.  It auto starts on boot.  The base OS runs Debian (latest version) and has docker installed on it.   I've attached two virtual ethernet adapters to the virtual instance.  The first is for the virtual instance and the 2nd is what I use to attached to docker.

I created a MACVLAN network (see the docker compose file) that has the range of 1 IP address.  The MACVLAN network is then attached to the container when it starts.  The container then binds to the MACVLAN network and assigns a hostname and static IP Adddress to the container.

In my DNS server, I've created an entry for the specific Hostname / IP Address combination.   This way I keep track of the IP Address assigned and I can reference the container by hostname if needed.

In my proxmox configuration, I use the IP address assigned to add the qdevice.
