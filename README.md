


# Enterprise Network Design and Implementation Using Cisco Packet Tracer

## Project Overview

This project involved designing and implementing a multi-branch enterprise network using Cisco Packet Tracer.

The simulated organisation, SMD Limited, consists of a central headquarters (SMD HQ) connected to four regional branches: Lagos, Oyo, Ogun and Osun.

The goal was to build a functional enterprise network that supports communication between branches, secure remote router administration, automatic IP address allocation, hostname resolution and access to shared web resources.

## Network Architecture

The network consists of:

- Central headquarters and four regional branches.
- Cisco routers and LAN switches.
- End-user devices.
- DHCP, DNS and Web Servers.
- Serial WAN connections.

## Technologies and Concepts

- Cisco Packet Tracer
- Cisco IOS
- IPv4 Addressing and VLSM
- RIPv2 Dynamic Routing
- DHCP and DHCP Relay
- DNS Configuration
- SSH Remote Administration
- HTTP Web Services
- Network Troubleshooting

## Key Implementations

**1. IP Addressing and VLSM**

Designed an addressing plan based on the host requirements of each regional network, using appropriate subnet sizes for LAN and WAN connections.

**2. Router Configuration**

Configured router hostnames, interface addresses, authentication and basic device security.

**3. Secure Remote Access**

Implemented SSH version 2 for encrypted remote router administration.

**4. Dynamic Routing**

Configured RIPv2 to allow routers to exchange routing information and learn routes to remote networks automatically.

**5. DHCP Services**

Deployed a DHCP server in the Ogun branch and configured DHCP relay to support clients in remote networks.

**6. DNS Services**

Configured DNS records to allow devices to access network resources using hostnames.

**7. Web Server Deployment**

Deployed a web server in the Oyo branch and configured DNS resolution for `smdlimited.com`.

## Testing and Verification

I performed connectivity and service tests using:

- `show ip interface brief`
- `show ip route`
- `show ip protocols`
- `show ip rip database`
- `ping`
- `traceroute`

I also tested DHCP address allocation, DNS hostname resolution, SSH remote access and website accessibility across the simulated branches.

## Project Outcome

The implementation demonstrated communication between the regional networks and successful access to the hosted website using both its IP address and DNS hostname.

This project strengthened my practical understanding of enterprise networking, router configuration, dynamic routing, network services and troubleshooting.

## Project Documentation

Detailed project documentation, configuration explanations and implementation screenshots will be included in this repository.

## Author

**Oyewole Samad Oluwasanjo**

GitHub: [SMD744](https://github.com/SMD744)
