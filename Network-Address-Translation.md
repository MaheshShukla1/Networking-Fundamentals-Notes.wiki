NAT DIAGRAM

![nats_newdiagram](https://github.com/MaheshShukla1/Networking-notes-101/assets/95337825/5b8d1508-a5f3-4a15-80ef-0135d1fdc445)

## **Concepts**

Nat acts as a traffic controller in the network, translating local Ip addresses into public Ip addresses and vice versa.

It prevents the exhaustion of Ipv4 addresses by allowing multiple devices to share a single public address.
Nat manages communication between devices in a private network and the internet.

## **Types of Nat**

## **Static Nat** 

Each private Ip address is mapped to a specific public Ip address permanently.
Suitable for devices requiring constant accessibility from the internet. like web servers.

Ensure Reliable and consistent communication but can be costly due to the one-to-one Ip mapping.

## **Dynamic Nat** 

Shares a pool of IP addresses among multiple private Ip address.
Address flexibility as private Ip use any available public IP from the pool.
Ideal for organizations with moving devices from available public Ips, balancing cost and efficiency.

# PORT DIAGRAM

![port_address](https://github.com/MaheshShukla1/Networking-notes-101/assets/95337825/f660b416-d417-4516-92d9-dfd476c1b083)

# Port Address translation(PAT)

Allowing multiple devices in a private network is sharing a single Public Ip address.
Distinguishes devices based on unique source port numbers, enabling simultaneous communication.

Efficiency utilizes public Ips but can lead to slower speeds if too many devices share the same Ip.

# Implement Of NAT

Identify public and private interfaces on network devices.

Specify public and private Ip address and goes of Nat(static, dynamic or Pat)

Apply and verify Nat configuration to ensure correct functionality.

# Troubleshooting Nat issues

Confirm Nat configuration accuracy, including Ip address and routing tables.

Check routing settings to ensure packets reach their destination.

Use tools like ping or traceroute to track packet paths and verify address translation in Nat tables.

Inspect firewall settings for potential conflicts with Nat translation

Analyze log and debug information for error message related to Nat or packet drops.

# Nat and cybersecurity

Nat provides obscurity by hiding private Ip address from external Networks, reducing hacking risks.

It reduces the attack surface by consolidating multiple IPs into a single external Ip.

Creates isolation between internal networks and the internet, enhancing security.

Protect against Ip spoofing attack by verifying source and destination Ip address.

# Manual Ip assignment

## **Explanation**

In manual Ip assignment you, as the network administrator manually configure the Ip address setting for each device on the network.
This includes specifying The ip address, subnet mask, default gateway, and Dns server address

## **Benefits**

Provides full control over Ip address allocation allowing for specific network configuration tailored to each device needs.

## **Challenges**

time consuming and labor-intensive prone to human error such as duplicate IP addresses or incorrect configurations

## **Use Case**

Suitable for small networks with a limited number of devices where precise control over IP addressing is necessary.
# DHCP DIAGRAM

![dhcp](https://github.com/MaheshShukla1/Networking-notes-101/assets/95337825/ee51fe4e-9bae-4cc9-9a0e-ae9d00ec14f1)

# Automatic Ip assignment (DHCP)

**Explanation**

DHCP automates by assigning Ip address to device on the network when a device connects to a network, it sends a Dhcp request , and the Dhcp server dynamically assigns an available Ip address along with over network configuration parameters.

## **Benefits**

saves time and efforts by eliminating manual Ip assignment, handle Ip address conflicts and supports dynamic allocation IP addresses.

## **Challenges**

Relies on functioning of DHCP server, network disruption if the DHCP server is unavailable 

## **Use cases**

Ideal for medium for large networks where scalability and efficient Ip address management are crucial.

# Apipac (Automate Private Ip addressing)

## **Explanation**

APIPA is a callback mechanism used when a device cannot obtain an Ip address from DHCP.

It assign a temporary IP address from the reversed APIPA range (169.154.0.1) to 169.254.255.224 to Facaliates local network communication

## **Benefits**

Ensures devices can communicate within the local network even without a DHCP server, prevents complete network isolation in case of DHCP server failure.

## **Challenges**

Limited functionality as APIPA addresses cannot access the internal or other subnets' temporary solution until DHCP service is restored.

## **Use Case**

Act as a backup in network where DHCP server availability is uncertain or during DHCP server maintenance
# Ip Reservation Diagram

![ip_reservation](https://github.com/MaheshShukla1/Networking-notes-101/assets/95337825/8298bec5-0a44-405b-8a84-8526612fa5fc)

# Ip Reservation

**Explanation**:- Ip reservation allows the DHCP server to reserve specific Ip address for designated devices based on their mac addresses. This ensures that certain devices always require the same Ip address whenever they connect to the network.

## **Benefits**

Provides and consistent and predictable Ip address for critical devices such as servers, printer or network equipment, simplifies network management.

## **Challenges**

Requires configuration and management with the DHCP server, may not be necessary for all devices on the network

## **Use Case**

Particularly useful for devices that require static Ip address for operation stability and accessibility.

## **In-depth notes**

**Manual Assignment**

Customized configuration suitable for small networks but required Meticulous management as the networks expands

**Automatic Assignment (DHCP)**

Streamlines Ip address allocation, recommended for medium for large network for efficient resource utilization.

**APIPA**

Act as a contingency plan, ensure basic network connectivity during DHCP server down time or configuration issues.

**Ip reservation**

Ensure consistency for important devices, reduces the risk of Ip conflicts and simplifies network troubleshooting for designated devices.
# Mac Address Spoofing Diagram

![macspoofing](https://github.com/MaheshShukla1/Networking-notes-101/assets/95337825/142d2213-11f8-4c94-bbd8-8fc128deb3eb)

# Mac addressing spoofing

**Definition**  
Mac address spoofing is the act of altering the mac address of a device to impersonate another device or to hide the true identity of the device

## **Note**
A mac address is like a unique identity for devices on a network. It helps devices communicate with each other effectively.

## **Purpose**
It can be used for legitimate purpose like enhancing privacy by preventing tracking based on Mac address, however, it's often exploited maliciously by bypass network access controls or to conduct activities anonymously.

## **Note**
helps device communicate within network segment

**Format**
48-bit number (12 hexadecimal digits) usually displayed in six pairs (e.g 1A-2B-3C-4D-5E-6F)

# Mac address Filtering Diagram

![mac_filter](https://github.com/MaheshShukla1/Networking-notes-101/assets/95337825/aa56e7ca-092c-4404-a10b-982784a9ffb7)

# Mac address filtering

**Definition**

Mac address filtering is a security measure used in routers and access points to control network across based on Mac address.

**Implementation**

Administrators create a list of allowed (whitelist) or denied (blocklist) Mac addresses.

Only devices with Mac addresses on the whitelist can connect to the network, white those on the blacklist are blocked.

**Limitations**

While Mac address filtering adds a layer of security, it is not fool proof due to Mac address spoofing. Hackers can sniff the Mac address of authorized devices and use them to bypass filtering.

**Complimentary**

Mac address filtering should be combined with other security measures like strong encryption, firewalls, intrusion detection systems, and regular security audits for comprehensive network security.

# Mac Address management

**challenges**

In a large network, managing Mac addresses can be complex due to the sheer number of devices. Keeping track of Mac addresses ensures uniqueness, and updating access control lists can be daunting tasks.

**Tools and solution**

Network administrators use Mac address management tools and techniques to streamline these processes. These tools automate Mac address tracking, assist in policy enforcement and enhance network visibility.

**Best Practices**

Implementing centralized Mac address management, regularly updating access control lists, and monitoring for unauthorized Mac address activity are crucial best practices.

# Mac address and devices identification

**Device identification**

Mac addresses are used not only for network communication but also for device identification in various contexts like device provisioning, network troubleshooting and asset tracking.

**Unique Identifiers**

While Mac address are Theoretically unique instances of Mac address duplication can occur due to error or malicious activities like Mac address cloning addressing and resolving these duplications are important for network integrity.

# Uniqueness of Mac address

No two devices globally share the same Mac address
consist of an organization unique identification (OUI) and a serial number. indicating the manufacturer and device uniqueness.

# Mac vs Ip Diagram

![macvsip](https://github.com/MaheshShukla1/Networking-notes-101/assets/95337825/1cf63ead-2c7d-4859-8bc4-d214162b6394)

# Mac vs Ip address

**Mac address**:- Local identifier for devices within a network segment

**Ip address**:- Used for routing data across the network layer.

**How mac address work**

Assigned to devices network interface controller (NIC) for communication at the data link layer.

Help directed data packets within a local network

# Structure of Mac address

**Comprises six pair of hexadecimal digits**

**First three pair represents the manufactures (OUI), and the remaining three pair are device specific**

# Mac address spoofing

Changing the Mac address of a device to another address.
legitimate use for privacy but can be misused to unauthorized network access.

# Mac address filtering

Security method allowing or denying network access based on Mac address.

can be bypassed through Mac address spoofing so it's not foolproof.

**Mac addresses play a vital role in network communication ensuring data reaches the correct devices within the local network. understanding their structure, uniqueness and security implication is essential for network management security practices**

# Internetworking concept

Imagine a massive party where everyone's invited, representing different networks. Internetworking is like having a magic key that allows seamless interaction between these networks, and remains part of a larger, interconnected network like the internet. this about creating bridges between independent network so they can share information and resources.
# Routers Diagram

![routers](https://github.com/MaheshShukla1/Networking-notes-101/assets/95337825/a29f1c95-2ec7-438b-b5df-6211005b5c4b)

# Role of routers

Routers are compared to digital postmen, responsible for delivering data packets between different networks. They connect local networks to the broader internet, acting as gatekeeper to ensure data reaches its destination accurately.


