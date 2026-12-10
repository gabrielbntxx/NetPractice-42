*This project has been created as part of the 42 curriculum by <login>.*

# NetPractice

## Description

NetPractice is a practical introduction to computer networking. The goal is to make 10 small simulated networks work by fixing their configuration: IP addresses, subnet masks and routing tables of hosts, switches, routers and an "Internet" node.

Each level shows a broken network diagram and one or more goals (e.g. *host A needs to communicate with host B*). Only the unshaded (white) fields can be edited. A level is solved when every goal is marked **OK**, meaning packets can travel both ways (forward and reverse) between the required devices.

The networks are fictitious and run entirely in the browser: nothing is sent to a real network.

## Instructions

### Running the training interface

1. Download the archive attached to the project page and extract it into any folder.
2. From that folder, run:

   ```bash
   ./run.sh
   ```

   This starts a local web server and opens the interface in your default browser.
3. If `run.sh` does not work, start the server manually and open the page yourself:

   ```bash
   python3 -m http.server 49242
   # then open http://localhost:49242 in your browser
   ```

4. On the welcome page, enter your **intranet login** in the *Training* tab (this is required: your configuration is generated from it), then click **Start!**.
   The *Evaluation* tab generates random configurations, as used during the defense.

### Solving a level

- Edit the white fields until the configuration is correct.
- Click **Check again** to test it.
- Read the logs at the bottom right of the page: they show the path of each packet and why it fails (no matching route, invalid IP, duplicate IP, etc.).
- When all goals are OK, a **Next level** button appears.

### Exporting configurations

Before moving to the next level, click **Get my config** to download the configuration of the current level. Do this for each of the 10 levels.

### Submission

- The repository must contain **10 exported configuration files (one per level)**, placed at the **root** of the repository, alongside this `README.md`.
- Double-check file names before pushing.
- During the defense, 3 random levels must be solved within a limited time. No external tools are allowed, except a simple calculator such as `bc`.

## Key concepts and method

### IP address and subnet mask

An IPv4 address is 32 bits, written as 4 bytes. The mask defines which part identifies the **network** and which part identifies the **host**.

| CIDR | Mask | Block size | Usable hosts |
|------|------|-----------|--------------|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

In each block, the **first address** is the network address and the **last address** is the broadcast address. Neither can be assigned to an interface.

Example: `109.102.18.252/30` → network `.252`, usable `.253` and `.254`, broadcast `.255`.

### Rules applied in every level

- **Same link = same network**: two interfaces connected directly (or through a switch) must share the same network address and mask.
- **No overlap**: two different subnets must not have overlapping address ranges, otherwise devices think a remote host is local.
- **No duplicates**: every IP on the same network must be unique.
- **Gateway**: a host's default route must point to the IP of the router interface on its own network.
- **Routes**: a route is `destination/mask => next hop`. The destination should be a network address, and the next hop must be reachable through a directly connected interface. `default` is the same as `0.0.0.0/0`.
- **Both ways**: a goal only passes if the reply can come back too, so check routes in both directions (including the Internet node's routes back to your networks).
- **Internet**: public addresses only. Private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) cannot be routed from the Internet node.

### Devices

- **Switch**: layer 2 device, forwards frames to every device on the same network. It has no IP and no routing table.
- **Router**: layer 3 device, links different networks and forwards packets using its routing table.

## Resources

### Networking concepts studied

- TCP/IP addressing (IPv4, network and host parts)
- Subnet masks and CIDR notation
- Default gateways
- Routers and switches
- Routing tables and next hops
- OSI layers (mainly layer 2, data link, and layer 3, network)
- Public and private IP ranges

### References

- [RFC 791 – Internet Protocol](https://datatracker.ietf.org/doc/html/rfc791)
- [RFC 1918 – Address Allocation for Private Internets](https://datatracker.ietf.org/doc/html/rfc1918)
- [RFC 4632 – Classless Inter-domain Routing (CIDR)](https://datatracker.ietf.org/doc/html/rfc4632)
- [Cloudflare – What is a subnet?](https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/)
- [Cloudflare – What is the OSI model?](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)
- [Cisco – IP Addressing and Subnetting for New Users](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-3.html)

### Use of AI

AI was used as a learning aid, not as a replacement for understanding:

- **Explanations**: clarifying concepts such as masks, broadcast addresses, overlapping subnets and routing decisions.
- **Debugging**: reading the interface logs together with the network diagram to identify why a goal failed (wrong next hop, overlapping subnets, uncovered destination, duplicate IP), then fixing it manually.
- **Documentation**: helping structure and write this README.

Every solution was checked in the interface with **Check again** and understood before moving on, since the defense requires solving random levels without any assistance.
