


1. Which hosts are in the Republic, and which are in the Sith network?

Republic-PC1(10.10.10.1) and Republic-PC2 with (10.10.10.1)- Republic Network hosts

SITH-PC1(192.168.50.1) and SITH-PC2 (192.168.50.1) 0 - Sith Network hosts

2. What is each network's network ID, subnet mask, usable host range, and broadcast address?

Republic network's networkId = 10.10.10.0
SITH network networkID = 192.168.50.0

3. Which IP address should each router interface use? Why must the two router interfaces have different subnets?

IP Address for router's f0/0 interface = 10.10.10.1.
IP Address for router f0/1 interface = 192.168.50.1

These interface need to be in separate network so that they can interact and communicate with other hosts in that network.

4. What default gateway will each PC use?

PCs in each subnet will use default gateway of the router interface in that network.
For the Republic network = 10.10.10.1
For the SITH network = 192.168.50.1

5. Predict whether a Republic PC can reach a Sith PC before the router is configured, after the router is configured, and after the ACL security mission.

No communication will be possible until the router is configured to recognize each network. Once the router is configured to recognize each network, then communication will be allowed. The ACLs will also restrict traffic between networks.



Republic Network
Network: 10.10.10.0 /24
PC1 address: 10.10.10.11 /24
PC2 Address: 10.10.10.12 /24
Gateway: 10.10.10.1
Subnet Mask: 255.255.255.0

Sith Network
Network: 192.168.50.0 /24
PC1 Address: 192.168.50.11 /24
PC2 Address: 192.168.50.12 /24
Gateway: 192.168.50.1
Subnet Mask: 255.255.255.0
