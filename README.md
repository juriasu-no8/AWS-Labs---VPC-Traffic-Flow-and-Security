<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# VPC Traffic Flow and Security

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-security)

**Author:** Julius Jaramillo  
**Email:** juliusjaramillo08@gmail.com

---
# Executive Summary

A cloud network needs clear rules for where traffic can go and who can reach each system. Without them, internal systems can be exposed or services can stop working. This training project built those controls for a network in Amazon Web Services (AWS).

I created a public subnet by adding a route to the internet, then set up two layers of protection: a security group for individual resources and a network access control list (ACL) for the whole subnet. I also used the command line to create a second network in another region, and a central dashboard to view resources across all regions.

This lab covered setup, and I tested live connections later in the series. For a live system, I would allow only the traffic each service needs and regularly check every region for unused or unapproved resources.

Tools: AWS VPC, route tables, internet gateway, security groups, network ACLs, AWS CLI, EC2 Global View
---

## VPC Traffic Flow and Security

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-security_92b0b0b4)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC (Virtual Private Cloud) is a private, isolated network that I can create within the AWS cloud. It lets me launch AWS resources, like EC2 instances, in a virtual network that I fully control. I can define subnets, route tables, security groups, and network ACLs to manage how traffic flows within the VPC and to the internet.

It’s useful because it provides security, flexibility, and control over my cloud environment. I can isolate resources, control inbound and outbound traffic, connect to on-premises networks via VPN, and design the network topology to fit my application’s needs, making it essential for building secure and scalable cloud applications.

### How I used Amazon VPC in this project

In today’s project, I used Amazon VPC as the foundation for building my cloud network. I created a VPC along with a public subnet and an internet gateway, then set up a route table to direct traffic, a security group to control access to my resources, and a Network ACL for subnet-level security. I also tested deploying resources in a new region using the AWS CLI and tracked all my VPC resources across regions with EC2 Global View. This allowed me to manage traffic flow, secure my resources, and get a complete multi-region overview of my network setup.

### One thing I didn't expect in this project was...

One thing I didn’t expect in this project was how quickly the route tables and network ACLs layered together to control traffic at both the subnet and instance levels. I knew security groups manage access, but seeing how the route table determines traffic flow and how a NACL can allow or deny traffic for an entire subnet gave me a deeper understanding of VPC networking and multi-layered security. It was eye-opening to see all these components work together to make the network both functional and secure.

### This project took me...

This project took me about 2 to 3 hours to complete. Most of the time was spent carefully creating and configuring the VPC, subnets, internet gateway, route table, security group, and Network ACL, as well as testing multi-region deployments and tracking resources using EC2 Global View. Taking screenshots and documenting each step for clarity also added some extra time, but it helped ensure everything was properly set up and recorded.

---

## Route tables

A route table is like a GPS for your VPC, guiding network traffic to its destination. It contains a set of rules called routes that determine where data from your subnet should go. Every subnet must be associated with a route table, which tells traffic whether it should stay within the VPC or go to an external network. For example, a route directing traffic to an internet gateway allows resources in a public subnet, like a web server, to communicate with the internet. Routes within the table are evaluated from specific destinations to general ones, ensuring efficient and secure traffic flow.

A subnet becomes public only when its route table has a route that directs internet-bound traffic to an internet gateway. Without this route, instances in the subnet cannot reach the internet even if an internet gateway is attached to the VPC. The route table acts like a map, telling the subnet that any traffic not destined for the VPC (e.g., 0.0.0.0/0) should go through the internet gateway. This connection is what allows resources like web servers in the subnet to send and receive traffic from the internet, effectively making the subnet “public.”

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-security_0a07b191)

---

## Route destination and target

In a route table, each route has two main parts: Destination and Target.

Destination: This is the IP address range that the traffic is trying to reach. For example, 10.0.0.0/16 represents all IPs inside your VPC, while 0.0.0.0/0 represents all IPv4 addresses outside your VPC.

Target: This is where the traffic should go to reach that destination. For internal VPC traffic, the target is local, meaning it stays within the VPC. For internet-bound traffic, the target is the internet gateway (igw-xxxxxx), which forwards traffic to the internet.

Essentially, the destination defines where traffic wants to go, and the target defines how it gets there.

The new route you add to make your subnet public has:

Destination: 0.0.0.0/0 – this means all IPv4 addresses outside your VPC.

Target: your Internet Gateway (e.g., igw-07e1a82f3b48c2f2d) – this sends the traffic to the internet.

This route ensures that any traffic not meant for your VPC is forwarded through the internet gateway, allowing your public subnet to communicate with external networks.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-security_0a07b191)

---

## Security groups

A security group is a virtual firewall for resources in your VPC, controlling inbound and outbound traffic at the instance level. It doesn’t attach to the VPC or subnet but to individual resources like EC2 instances. Security groups use rules based on protocols (types of data like HTTP, SSH, FTP) and port numbers (specific “doors” for that data) to decide what traffic is allowed in or out. They ensure that only authorized traffic reaches your resources while blocking everything else, providing a first line of defense for your cloud environment.

### Inbound vs Outbound rules

An inbound rule in a security group defines what incoming traffic is allowed to reach your resource. It specifies the source (IP address or range), the protocol (like HTTP, SSH, or FTP), and the port number that can be accessed. Any traffic that doesn’t match an inbound rule is automatically blocked.

For the security group, the inbound rules typically include:

HTTP (Port 80) – allows web traffic from anywhere.

SSH (Port 22) – allows secure shell access from a specific IP (like your computer).

HTTPS (Port 443) – allows secure web traffic from anywhere, if needed.

These rules let authorized users access your resource while keeping unwanted traffic out.

An outbound rule in a security group defines what outgoing traffic my resource is allowed to send. It specifies the destination IPs, protocols, and port numbers that the resource can communicate with. Any traffic that doesn’t match an outbound rule is automatically blocked.

For my security group, the outbound rules I set allow all traffic to leave the resource, so it can communicate with the internet or other resources as needed. This means all protocols and ports are allowed to any destination, ensuring my instance can access updates, external services, or send responses back to users.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-security_92b0b0b4)

---

## Network ACLs

A Network ACL (NACL) is a virtual firewall that controls traffic at the subnet level in a VPC. Unlike security groups, which protect individual resources, NACLs apply rules to all resources within a subnet, deciding what inbound and outbound traffic is allowed or denied. Each rule specifies a protocol, port range, and source or destination IP range. NACLs provide an extra layer of security, letting you block or allow traffic across the subnet in addition to the protections set by security groups.

### Security groups vs. network ACLs

The main difference between security groups and network ACLs (NACLs) is how and where they control traffic:

Security Groups act as virtual firewalls for individual resources (like EC2 instances). They are stateful, meaning if an incoming request is allowed, the response is automatically allowed back out. Rules define allowed inbound and outbound traffic based on protocols, ports, and IP addresses.

Network ACLs (NACLs) control traffic at the subnet level, applying to all resources within a subnet. They are stateless, so you must explicitly allow both inbound and outbound traffic separately. NACLs can allow or deny traffic, giving an extra layer of security in addition to security groups.

In short, security groups protect individual instances, while NACLs protect entire subnets.

---

## Default vs Custom Network ACLs

### Similar to security groups, network ACLs use inbound and outbound rules

For all default Network ACLs (NACLs) in AWS, the rules are:

Inbound Rules: Allow all traffic from any IPv4 or IPv6 address.

Outbound Rules: Allow all traffic to any IPv4 or IPv6 address.

This means the default NACL doesn’t block any traffic—it allows all inbound and outbound communication. It essentially provides a permissive layer, relying on security groups to enforce more specific traffic controls.

For a custom Network ACL (NACL), the inbound and outbound rules define exactly what traffic is allowed or denied for the subnet:

Inbound rules control the traffic entering the subnet. Each rule specifies the protocol, port range, and source IP addresses that are allowed or denied. Traffic that doesn’t match an allow rule can be blocked if a deny rule exists.

Outbound rules control the traffic leaving the subnet. Each rule specifies the protocol, port range, and destination IP addresses that are allowed or denied.

Unlike default NACLs, custom NACLs are stateless and can explicitly allow or deny traffic in either direction, giving fine-grained control over subnet-level network access.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-security_4faeb056)

---

## Tracking VPC Resources

The three resources I deployed in the us-east-2 region are:

VPC – created with CIDR block 10.0.0.0/24 and named new-region-VPC.

Internet Gateway (IG) – created and named new-region-IG.

Security Group (SG) – created with the name new-region-sg and a description for testing in the new region.

In EC2 Global View, I can see all my VPC resources across every AWS region in a single dashboard. This includes VPCs, subnets, route tables, internet gateways, security groups, and NAT gateways. It also shows EC2 instances, their status, and which VPC or subnet they belong to. Essentially, it gives me a centralized, multi-region overview of my cloud infrastructure, making it easy to track, manage, and document all resources without switching regions.

I would use EC2 Global View whenever I need a centralized overview of all my AWS resources across multiple regions. This is especially useful for tracking VPCs, subnets, route tables, security groups, and EC2 instances without having to switch between regions. It helps with inventory management, auditing, troubleshooting, and documenting my cloud infrastructure, ensuring I have full visibility of all resources in one place.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-security_b03ea6162)

---
# Conclusion

This project showed me that routing and security answer different questions. The route table decides where traffic can go, while the security group and network ACL decide whether it's allowed. An internet gateway alone doesn't make a subnet public. It also needs a route to that gateway.

I also learned why visibility matters. Resources created in another region are easy to forget, and a forgotten resource can add cost or give an attacker something nobody is watching. Viewing all regions in one place makes those gaps easier to find.

My next step would be to define the network as code using CloudFormation or Terraform. This would make the setup repeatable, allow changes to be reviewed before they're applied, and make unexpected changes easier to detect.
---
