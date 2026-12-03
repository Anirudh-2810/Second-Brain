---
course_code: "CSF"
course_name: "CS Fundamentals — Placement Kit"
unit: "Computer Networks"
tags: [cs-fundamentals, computer-networks, placements, interview, concept]
last_updated: "2026-11-19"
description: "Placement/GATE Computer Networks revision: OSI vs TCP-IP, subnetting worked example, TCP vs UDP, DNS/HTTP, devices, ports, and a roadmap gap list."
confidence: high
---

## For future agent

This is a distilled Computer Networks revision note for placement and GATE prep, organised the way interviewers ask: models → data link → network/subnetting → transport → application → common Q&A. It was built only from the three extracted sources in `raw-sources/CS-Fundamentals/Computer-Network/`, so every fact is sourced and gaps are marked `(TBC)` rather than filled from memory. The companion image-only PDF and any facts about handshake/congestion control/VLAN/DHCP working are NOT in the sources — verify before treating them as settled.

---

## 1. Layered models

### OSI — 7 layers (ISO standard)

| # | Layer | PDU | Address | Devices | Protocols |
|---|-------|-----|---------|---------|-----------|
| 7 | Application | Message | — | Gateway | HTTP, FTP, SMTP, DNS, Telnet |
| 6 | Presentation | Message | — | Gateway | syntax/semantics |
| 5 | Session | Message | — | Gateway | dialog control |
| 4 | Transport | Segment / Datagram | Port | Gateway | TCP, UDP |
| 3 | Network | Packet | IP (WAN) | Router, 3-layer switch | IP, ICMP |
| 2 | Data Link | Frame | MAC (LAN) | Bridge, 2-layer switch | ARP, RARP |
| 1 | Physical | Bits | — | Hub, Repeater | — |

- Three groupings: layers 1–3 = network layers, layer 4 = transport, layers 5–7 = application layers.
- **Data Link** = node-to-node delivery inside a LAN. **Network** = source-to-destination between networks. **Transport** = process-to-process (end-to-end), identified by port.
- **Socket address = IP address + port number.**

Per-layer duties (interview phrasing):

1. **Physical** — raw bit stream over a physical medium (twisted-pair, fibre, wireless); bits ↔ electrical/optical/mechanical signals.
2. **Data Link** — framing, frame synchronisation, flow control, error control, physical addressing, link management.
3. **Network** — routing (best path), logical addressing, packetizing, internetworking, fragmentation.
4. **Transport** — delivers the message with error checking; connection-oriented (receiver ACKs) vs connectionless (no ACK).
5. **Session** — begins, maintains, ends the session; reports upper-layer errors.
6. **Presentation** (translation layer) — character-code translation, data conversion, compression, encryption.
7. **Application** — lets the user access the network; HTTP is the most widely used application protocol.

### TCP/IP — 4 layers

Source lists: Application, Transport, Internet, Network layer — a set of protocol layers designed for exchanging data across different network types. *(The 4th name in the source reads "Network Layer" where most texts say link/network-access — wording `(TBC)`.)*

### OSI vs TCP/IP (as framed in the source)

| OSI | TCP/IP |
|-----|--------|
| Open System Interconnection | Transmission Control Protocol / Internet Protocol |
| 7 layers | 4 layers |
| Model first, then protocols | Protocols first, then model |
| Protocol independent | Protocol dependent |
| Separate session + presentation layers | Both folded into application layer |
| Network layer: connection-oriented **and** connectionless | Network layer: connectionless only |
| Vertical approach | Horizontal approach |
| "Less reliable" vs TCP/IP | "More reliable" (source's wording) |

---

## 2. Physical & data link

### Topologies

| Topology | Shape | Failure behaviour / notes |
|----------|-------|---------------------------|
| Bus | all nodes on one shared central cable | shared medium; a broken bus kills the network; small networks only |
| Star | all nodes to one central device | easy to install/troubleshoot; one cable failure isolates one node, but central-device failure kills it; common in offices/homes |
| Ring | each node to two neighbours, one continuous path | no central server; a single node failure kills the network; rarely used (costly); SONET, SDH |
| Mesh | every node individually connected (full or partial) | robust (one cable failure isolates only that node), no central switch; high cabling cost, hard to configure, rarely used |
| Tree | star networks hung off one bus (expanded star) | segments isolate failures, but the main bus is a single point of failure; Ethernet used |
| Hybrid | combination of different topologies | keeps strengths, drops weaknesses; flexible across environments |

### Devices — domains (high-yield table)

| Device | Broadcast domain | Collision domain | Notes |
|--------|-----------------|------------------|-------|
| Hub / Repeater | not a separator | not a separator | passive device (Layer 1) |
| Bridge | not a separator | separator | connects similar networks |
| Switch (L2) | not a separator | separator | maintains a lookup table, forwards frames |
| Router | separator | separator | WAN device, operates on IP, connects dissimilar networks |
| Gateway | separator | separator | multiprotocol converter; highly sophisticated router |

- **Gateway vs router:** router moves data between two *similar* networks; gateway between two *dissimilar* networks.
- **Congested switch:** switch receives packets faster than the shared link can drain its buffer → buffer runs out → packets dropped.
- **Hub/switch/router distinction** is flagged `[Very IMP]` in the roadmap (see §7).

### Addresses & resolution

- **MAC address** — Media Access Control address; unique, no two devices share one. Every NIC has its own MAC identifying the PC on the network.
- **Node vs link** — the computers are nodes; the physical medium (optical fibre, coax) connecting them is a link. A link includes cables *and* the protocols used to communicate.
- **ARP** — maps IP → MAC (used in LAN). **RARP** — maps MAC → IP.
- **Multiplexing** — techniques allowing simultaneous transmission of multiple signals over a single data link.

### IEEE 802 standards

| Std | Use |
|-----|-----|
| 802.1 | higher-layer LAN protocols |
| 802.2 | LLC |
| 802.3 | Ethernet |
| 802.5 | Token Ring MAC |
| 802.11 | Wireless LAN (Wi-Fi) |
| 802.15 | Wireless PAN (Bluetooth) |
| 802.16 | Wireless MAN |

- **10Base-T** = 10 Mbps, baseband (vs broadband), T = twisted-pair cable.
- **UTP cable max length:** 90–100 metres.
- **VLAN / MAC table internals / switching algorithms** — not covered in the extracted sources → `(TBC)`.

---

## 3. Network layer — IPv4, subnetting, NAT

### Addressing basics

- **IP address** = unique 32-bit software address of a computer in a network.
- **Public IP** — assigned by your ISP, enables internet communication. **Private IP** — reserved ranges, not valid on the public internet; reaching the internet from one requires a proxy or NAT server.
- **Network ID** = all host bits 0. **DBA (Directed Broadcast Address)** = all host bits 1.
- First octet `0` → DHCP client; `127` → loopback.

| Class | First bits | Network bits | Host bits | Range |
|-------|-----------|--------------|-----------|-------|
| A | 0 | 8 | 24 | 1–126 |
| B | 10 | 16 | 16 | 128–191 |
| C | 110 | 24 | 8 | 192–223 |
| D | 1110 | — | — | 224–239 (multicast) |
| E | 1111 | — | — | 240–255 (research) |

- Default masks: A `255.0.0.0`, B `255.255.0.0`, C `255.255.255.0`.
- Private ranges: `10.0.0.0–10.255.255.255`, `172.16.0.0–172.31.255.255`, `192.168.0.0–192.168.255.255`.
- **APIPA** — Automatic Private IP Addressing (Microsoft feature).
- **Virtual IP, CIDR notation, VLSM** — not in the extracted sources → `(TBC)`.

### NAT

- NAT router converts private IP → public IP on the way out, public IP → private IP on the way in.
- A computer can hold multiple IP addresses at different times, and multiple MAC addresses to support fault tolerance.
- **Address sharing benefit:** hosts on the internet see only the public IP of the translation device's external interface, not the internal private addresses (a security side benefit).

### Subnetting — worked example (source's numbers)

**IP** `199.48.98.99`, **mask** `255.255.255.224`:

- Subnet ID = bitwise AND of IP & mask = `199.48.98.96`
- Subnets: $2^3 - 2 = 6$
- Hosts per subnet: $2^5 - 2 = 30$
- 1st subnet ID `199.48.98.32`, 2nd subnet ID `199.48.98.64`
- 1st subnet: first host `.33`, last host `.62`, DBA `.63`

> **Rule of thumb (source):** wherever the mask has continuous 1s, use the $(x+32)$ formula to step through further subnet IDs for this mask.

Reasoning to say out loud: `224 = 11100000` → 3 bits borrowed from the host part → $2^3-2$ subnets, 5 host bits left → $2^5-2$ hosts, block size $2^5 = 32$.

### TTL & ICMP

- **TTL** — 8-bit IP-header field, decremented at each router. At 0 the packet is dropped and ICMP sends *Time Exceeded* to the source; effectively a hop count.
- **ICMP error messages:** Source Quench (router buffer full → slow down), Parameter Problem (corrupted header), Time Exceeded (fragment timer expires), Destination Unreachable, Redirection (wrong path → corrected path).
- **ICMP queries:** Echo Request/Reply (PING), Timestamp Request/Reply (measures RTT).
- **PING** = Packet Internet Groper; uses ICMP to test reachability.
- **Loopback `127.x.x.x`** — troubleshoots the local machine, never enters the network; stays as destination address.

### IPv4 vs IPv6

| Feature | IPv4 | IPv6 |
|---------|------|------|
| Default | Stateful | Stateless |
| Speed | Slower | Faster |
| ARP | Required | Not required (MAC is part of the IPv6 address) |
| DHCP | Required | Not required (stateless auto-configuration) |
| NAT | Required | Not required |
| Broadcasting | Supported | Not supported (multicast + anycast only) |
| Multiple IPs | One at a time | Multiple at the same time |

- **Anycasting:** all nodes share one address; the nearest node serves the request. IPv6 suits mobile/wireless via stateless auto-config.
- **IPv4 header:** VER(4), HLEN(4), Service(8), Total Length(16) | Identification(16), Flags(3), Fragment Offset(13) | TTL(8), Protocol(8), Header Checksum(16) | Source IP(32) | Dest IP(32) | Options & Padding.
- **IPv6 base header = 40 bytes:** VER(4), Traffic Class(8), Flow Label(20) | Payload Length(16), Next Header(8), Hop Limit(8) | Source(128) | Dest(128).

---

## 4. Transport — TCP vs UDP

### Comparison

| Feature | TCP | UDP |
|---------|-----|-----|
| Header | dynamic, 20–60 bytes | fixed, 8 bytes |
| Connection | connection-oriented | connectionless |
| Sequence numbers | yes | no |
| Flow control | yes | no |
| Error control | yes | optional |
| Speed | slower | faster |
| Multicast/broadcast | no | yes |
| Checksum | mandatory | optional |
| Typical use | HTTP, FTP, SMTP, Telnet | TFTP, DNS, SNMP |

### TCP timers

| Timer | Purpose |
|-------|---------|
| Retransmission (timeout) | dynamic timer; retransmit the segment if no ACK before expiry |
| TIME-WAIT | during termination; stops a just-closed port reopening too fast |
| Keep-alive | long idle connections; server sends 10 probe segments if no response for 2 hours |
| Persistent | breaks zero-window-size deadlock by keeping window-size info flowing |

### Port numbers (as listed in the source)

| Protocol | Port |
|----------|------|
| DNS | TCP/UDP 53 |
| HTTP | TCP 80 |
| SMTP | TCP 25 |
| POP3 | 110 (source lists UDP — transport `(TBC)`) |
| Telnet | TCP 23 |
| FTP | TCP 20 data / 21 control |
| DHCP | UDP 67 |

- **Connection-oriented vs connectionless** (OSI L4): connection-oriented = receiver ACKs each packet; connectionless = no ACK.

> **`(TBC)` — not in any extracted source:** three-way handshake, sliding window, flow control mechanics (ACK/window), congestion control (slow start, congestion avoidance, fast retransmit). The roadmap does not list them either, but these are standard placement questions — treat this section as incomplete until a source covering them is added.

---

## 5. Application layer

### DNS (Domain Name System)

- Naming system for internet resources (nodes + applications); maps domain names to their IP addresses so users don't have to memorise IPs. Introduced by Paul Mockapetris and Jon Postel in 1983.
- Also a client/server support program: other programs use it, e.g. to find the IP of an e-mail recipient.
- **Working:** user types `https://www.example.com` → DNS translates the name into an IP → the computer uses that IP to locate the page.
- **DNS forwarder:** a server configured to forward queries it can't resolve quickly to external DNS servers. Behaviour: resolve from cache first → if unresolved, forward to another DNS server → if no forwarder, fall back to root hints.

### HTTP

- Client-server, **synchronous**, **stateless**, port 80. The most widely used application protocol — the user's web-page request goes out over HTTP.
- **Persistent HTTP:** multiple objects over one connection. **Non-persistent HTTP:** a separate connection per object (source: "more secure").
- Methods: GET, POST, PUT, HEAD, CONNECT, TRACE, OPTIONS.
- **HTTP vs HTTPS, SSL/TLS handshake** are roadmap-flagged topics; details `(TBC)` — the sources give no TLS content.

### File transfer

- **FTP:** control connection on port 21 stays open; separate data connection on port 20 closes after the download. Authorised users only, uses TCP.
- **TFTP:** uses UDP, anonymous users, flow control at the application layer.
- **Anonymous FTP:** public servers let users log in as an anonymous guest without identifying themselves.
- Roadmap asks FTP vs Secure FTP — Secure FTP specifics `(TBC)`.

### Mail

- **SMTP:** text-based *push* protocol, port 25, TCP. MIME extends it to carry graphical data.
- **POP3 / IMAP4** are *pull* protocols (retrieve from server). POP3: mails are equal/serial. IMAP4: mails can be kept in a hierarchy and it provides security. POP3 works in Delete mode and Keep mode.

### DHCP & friends

- Roadmap flags "What is DHCP and how does it work" — source only gives: first octet `0` = DHCP client, DHCP uses UDP 67, IPv4 requires DHCP while IPv6 uses stateless auto-configuration. Full DHCP DORA flow `(TBC)`.
- **APIPA** (Automatic Private IP Addressing) is the Microsoft fallback when DHCP fails.

### Commands (roadmap `[IMP]` list)

- `ping` — checks connectivity to a device by IP or name.
- `netstat` — current TCP/IP settings of a connection.
- Roadmap also names: `telnet`, `ipconfig`, `route`, `arp`, `hostname`, `ftp`, `tracert` (and `ltp`, likely a typo — `(TBC)`). Useful extras from the interview source: `netstat`, `ping`.

---

## 6. Common interview Q&A

**Q: What happens when you type a URL in the browser?** *(roadmap `Very IMP`-adjacent)*
Assembled strictly from sources: (1) you type the domain name; (2) DNS translates it into an IP address the computer can use; (3) the request is carried by the TCP/IP protocol set to that host; (4) the user's page request goes over HTTP (port 80) — or HTTPS if used, `(TBC)`; (5) layers strip/encapsulate: application data → segments (L4) → packets (L3, TTL decremented per router) → frames (L2, MAC-addressed) → bits (L1), then mirrored on the way back. Caching, recursive resolver hops, TCP handshake and TLS steps are **not in the sources** → `(TBC)`.

**Q: TCP vs UDP in one line?**
TCP is connection-oriented with sequence numbers, flow control, mandatory checksum and a 20–60 byte dynamic header (reliable, slower); UDP is connectionless with a fixed 8-byte header, no flow control, optional checksum (fast, supports multicast/broadcast). TCP carries HTTP/FTP/SMTP/Telnet; UDP carries TFTP/DNS/SNMP.

**Q: Hub vs switch vs router?**
Hub = Layer 1, splits neither collision nor broadcast domain (shared medium). Switch = Layer 2, one collision domain per port, keeps a forwarding lookup table, does not split the broadcast domain. Router = Layer 3, splits both, routes on IP between dissimilar networks. Gateway = splits both, converts between protocols.

**Q: Circuit vs packet switching?**

| | Circuit | Packet |
|--|---------|--------|
| Phases | establish → transfer → release | direct transfer |
| Path | fixed upfront | chosen per packet by the router |
| Technique | not store-and-forward | store-and-forward |
| Delay | uniform | variable |
| Resource reservation | yes | no (shareable) |
| Waste | more | less |
| Congestion | at connection setup | during data transfer |
| Fault tolerance | no (can't divert) | yes (re-routable) |
| Use | long, reliable messages | short, fast messages |

**Q: What makes a network reliable / performant?**
Reliability: downtime, failure frequency, recovery time, catastrophe exposure. Performance: number of users, transmission medium, hardware, software. Effectiveness/efficiency = performance + reliability + robustness + security. Security threats: unauthorised access and viruses.

**Q: Subnetting drill** — redo `199.48.98.99 / 255.255.255.224` from §3 without looking: AND → subnet ID, borrow 3 bits → 6 subnets, 5 host bits → 30 hosts, block size 32 → subnets `.32`, `.64`, `.96`, first host `.33`, last `.62`, DBA `.63`. Numerical MCQs like this are called out as common Round-1 (coding test) material.

**Q: Miscellaneous one-liners**
Protocol = rules governing communication; elements = syntax (format/order), semantics (meaning of bit groups), timing (when and how fast). Bandwidth = range between a signal's upper and lower frequency limits. Sneakernet = data carried on removable media. Peer-peer processes = processes on each machine that communicate at a given layer. RAID = fault tolerance via multiple disks. RSA = Rivest-Shamir-Adleman public-key encryption.

---

## 7. Roadmap coverage checklist

From `CN-Roadmap.md` — status of each roadmap item against what the extracted sources actually contain:

- OSI + TCP/IP and comparison — ✅ covered (§1)
- Fundamentals: client/server/host/peer/packet/noise; hub vs switch vs router; LAN/MAN/WAN; OSI layer packet transmission — ⚠️ devices ✅; LAN/MAN/WAN ranges and the packet-traversal walkthrough `TBC`
- What happens when you type a URL — ⚠️ partial (§6)
- HTTP vs HTTPS, SSL/TLS + handshaking — ❌ `TBC`
- DHCP, ARP working — ARP ✅ (IP→MAC only); DHCP working ❌ `TBC`
- SMTP working — ✅ §5 (push, port 25, MIME; POP3/IMAP4 pull)
- Networking commands — ⚠️ `ping`, `netstat` explained; rest listed only
- APIs: how APIs work, API Gateway, REST vs HTTP API — ❌ `TBC` (cross-ref [[systems-design/system-design-interview|system design]])
- IPv4 vs IPv6 — ✅ §3
- DNS (V.V.IMP) — ✅ §5; virtual IP, server-side load balancer — ❌ `TBC`
- Public vs private IP — ✅ §3
- Cryptography: symmetric vs asymmetric, hashing, AES/DES/MD5 — ⚠️ only RSA named; rest `TBC`
- FTP vs Secure FTP — ⚠️ FTP only
- Caching, scaling, containerisation vs virtualisation, 2G→5G, modem vs router — ❌ `TBC` (cross-ref [[systems-design/system-design-interview|system design]])
- DDoS, firewalls, attacks, Bluetooth/hotspot/GPS — ❌ `TBC`
- Numerical MCQs for Round 1 — ✅ subnetting drill in §3/§6

**Study routing:** pair this with [[dsa-interview-playbook]] for the DSA half of the same interview loop, [[c-interview-revision-plain-language]] for socket-level C questions, [[python-interview-revision-plain-language]] for socket/high-level questions, and [[example-question-bank]] for drilling these as prompts. Broader prep context: [[01-Areas/Programming/INDEX|Programming index]] and [[market-analysis-tech-2026]].

---

## Source coverage

**Read (3 files, all text):**

1. `Computer-Network_Networking-Interview-Questions.pdf.txt` (extracted text staging of `Networking-Interview-Questions.pdf`) — 47 Q&A: topologies, bandwidth, reliability/performance factors, gateway vs router, DNS, NIC, 10Base-T, NOS, network types, MAC/IP/private/public IP, APIPA, protocol elements, OSI layer-by-layer, UTP length, RIP, TCP/IP, `netstat`, `ping`, congested switch, multiplexing, RSA, OSI vs TCP/IP, domain vs workgroup.
2. `raw-sources/CS-Fundamentals/Computer-Network/CN-Roadmap.md` — important-topic checklist and interview-practice links (used for §7).
3. `raw-sources/CS-Fundamentals/Computer-Network/Computer-Network-Notes-for-Placements-and-GATE.md` — IP classes, private ranges, NAT, subnetting worked example, device/domain table, IPv4 vs IPv6, PING/loopback, circuit vs packet, OSI table, IEEE 802, TTL, ICMP, TCP timers, TCP vs UDP, ports, application protocols, header formats, ARP/RARP.

**Not extracted:**

- `Computer-Network-Notes-for-Placements-and-GATE.pdf` (17 pages) — **image-only scan, no text layer; not read.** Its markdown sibling (file 3 above) was used instead, so the PDF's unconverted content (if any beyond the markdown) is `(TBC)`.
- `raw-sources/CS-Fundamentals/Computer-Network/README.md` — **does not exist** in that folder (only `CN-Roadmap.md`, the notes `.md`/`.pdf`, and `Networking-Interview-Questions.pdf`).
- Repo path for all of the above: `raw-sources/CS-Fundamentals/Computer-Network/`.

**`(TBC)` items in this note:** three-way handshake / sliding window / flow & congestion control; VLAN and switch internals; CIDR/VLSM/virtual IP; DHCP DORA flow; HTTPS/SSL/TLS; API/REST/API-gateway; load balancer; cryptography beyond RSA; DDoS/firewalls/attacks; LAN/MAN/WAN ranges and full URL-typed walkthrough; POP3 transport protocol (source says UDP).
