# Computer Networks and Security — MCQ Quiz (Numerical)

> Open in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so answers stay hidden until clicked.
>
> Original questions, modeled on recurring UGC NET/GATE/university-exam numerical patterns (CIDR/subnetting, TCP handshake/window math, hashing/key-space brute-force time, firewall/DDoS throughput math) — not claimed citations to specific papers. Modules with little genuine numerical content (OSI/TCP-IP layer purpose, wireless standards, access-control models) are flagged with a coverage note rather than padded with filler.

---

## Module 1: Networking Fundamentals

**1.** Well-known ports span 0–1023, registered ports 1024–49151, and dynamic/private ports 49152–65535. How many total port numbers exist across the full range (0–65535)?

A. 65,536
B. 65,535
C. 64,000
D. 49,152

<details><summary>Answer</summary>

**A — 65,536.** Port numbers are carried in a 16-bit field in the TCP/UDP header, so the total addressable port space is fixed by how many distinct values 16 bits can represent.

Formula: `Total ports = 2^(bits in port field)`

Step 1: bits = 16 → Step 2: 2¹⁶ = 65,536 → **Result: 65,536** total port numbers (0 through 65,535 inclusive).

</details>

**2.** A link rated at 100 Mbps achieves only 80 Mbps of actual throughput due to overhead. What is its efficiency?

A. 80%
B. 20%
C. 100%
D. 125%

<details><summary>Answer</summary>

**A — 80%.** Efficiency measures how much of a link's rated (theoretical) capacity is actually delivered as useful throughput once overhead is accounted for.

Formula: `Efficiency = Actual throughput / Rated capacity`

Step 1: 80 Mbps actual ÷ 100 Mbps rated → Step 2: 0.80 → **Result: 80% efficiency.**

</details>

**3.** A fully connected (mesh) topology with 6 nodes requires how many links, using `n(n−1)/2`?

A. 15
B. 6
C. 30
D. 12

<details><summary>Answer</summary>

**A — 15.** A full mesh topology links every node directly to every other node, so link count grows combinatorially (choosing 2 nodes out of n) rather than linearly with node count.

Formula: `Links = n(n−1)/2`

Step 1: n = 6 → Step 2: 6 × 5 = 30 → Step 3: 30 / 2 = 15 → **Result: 15 links.**

</details>

**4.** For the same 6 nodes, a star topology needs only `n−1 = 5` links. What is the link-count reduction factor of star versus full mesh (MCQ 3)?

A. 3×
B. 2×
C. 5×
D. 15×

<details><summary>Answer</summary>

**A — 3×.** Star topology trades full connectivity for a single central hub, cutting link count from the mesh's quadratic growth down to a linear `n−1` — the basis for comparing cabling/cost between the two designs.

Formula: `Reduction factor = Mesh links / Star links`

| Topology | Links needed (n=6) |
|---|---|
| Mesh | 15 |
| Star | 5 |
| Ratio | 15 / 5 = 3 |

Final answer: star needs **3× fewer links** than full mesh for 6 nodes.

*Coverage note: the OSI-vs-TCP/IP layer mapping and LAN/WAN/MAN topology definitions are conceptual — this module's calculable content is link-count/efficiency arithmetic, as above.*

</details>

---

## Module 2: Addressing and Subnetting

**5.** For a `/24` network, how many total addresses exist, and how many are usable (excluding network and broadcast)?

A. 256 total; 254 usable
B. 254 total; 252 usable
C. 255 total; 253 usable
D. 256 total; 256 usable

<details><summary>Answer</summary>

**A.** A `/24` prefix reserves 24 bits for the network, leaving 8 bits for hosts; two addresses in every subnet (the network id and the broadcast address) are reserved and never assignable to hosts.

Formula: `Total addresses = 2^(32 − prefix)`; `Usable = Total − 2`

Step 1: 2^(32−24) = 2⁸ = 256 total → Step 2: 256 − 2 = 254 usable → **Result: 256 total, 254 usable.**

</details>

**6.** For a `/27` subnet, how many usable host addresses exist?

A. 30
B. 32
C. 28
D. 31

<details><summary>Answer</summary>

**A — 30.** The same host-bits formula applies to any prefix length; a `/27` leaves only 5 host bits, giving a small block typically used for point-to-point links or small LAN segments.

Formula: `Usable hosts = 2^(32 − prefix) − 2`

Step 1: 2^(32−27) = 2⁵ = 32 → Step 2: 32 − 2 = 30 → **Result: 30 usable hosts.**

</details>

**7.** A `/24` network is subnetted into 4 equal subnets. What is the new prefix length, and how many usable hosts per subnet?

A. /26; 62 usable hosts
B. /25; 126 usable hosts
C. /28; 14 usable hosts
D. /26; 64 usable hosts

<details><summary>Answer</summary>

**A.** Splitting a network into equal subnets requires borrowing enough host bits to number all the subnets needed; the bits to borrow equal the log₂ of the subnet count.

Formula: `Extra bits = log₂(subnets needed)`; `New prefix = old prefix + extra bits`; `Usable hosts = 2^(32 − new prefix) − 2`

| Step | Calculation | Result |
|---|---|---|
| Bits needed for 4 subnets | log₂4 | 2 |
| New prefix | 24 + 2 | /26 |
| Usable hosts per subnet | 2⁶ − 2 | 62 |

Final answer: **/26, 62 usable hosts per subnet.**

</details>

**8.** For IP `192.168.1.130/26`, what is the network (subnet) address?

A. 192.168.1.128
B. 192.168.1.0
C. 192.168.1.192
D. 192.168.1.64

<details><summary>Answer</summary>

**A.** Finding a network address means identifying which fixed-size subnet "block" an IP address falls into; block size is set by the number of host bits the prefix leaves free.

Formula: `Block size = 2^(32 − prefix)`; network address = start of the block containing the host address

| Subnet block | Address range |
|---|---|
| Block 1 | 192.168.1.0 – .63 |
| Block 2 | 192.168.1.64 – .127 |
| Block 3 | 192.168.1.128 – .191 |
| Block 4 | 192.168.1.192 – .255 |

`.130` falls in Block 3 → **Result: network address = 192.168.1.128.**

</details>

**9.** For the same subnet (`192.168.1.128/26`), what is the broadcast address?

A. 192.168.1.191
B. 192.168.1.255
C. 192.168.1.190
D. 192.168.1.63

<details><summary>Answer</summary>

**A.** The broadcast address is the last (highest) address in a subnet's block, reserved so a single packet can be delivered to every host on that subnet at once.

Formula: `Broadcast = Network address + Block size − 1`

Step 1: network = 192.168.1.128, block size = 64 → Step 2: 128 + 64 − 1 = 191 → **Result: 192.168.1.191.**

</details>

**10.** Borrowing 3 bits from the host portion of a `/24` network creates how many subnets, and what is the new prefix?

A. 8 subnets; /27
B. 3 subnets; /27
C. 8 subnets; /28
D. 6 subnets; /27

<details><summary>Answer</summary>

**A.** Borrowing bits from the host portion creates additional subnets at the cost of host capacity; each borrowed bit doubles the number of available subnets.

Formula: `Subnets created = 2^(bits borrowed)`; `New prefix = old prefix + bits borrowed`

Step 1: bits borrowed = 3 → Step 2: 2³ = 8 subnets → Step 3: 24 + 3 = /27 → **Result: 8 subnets, prefix /27.**

</details>

**11.** A company needs 4 subnets with host requirements 100, 50, 25, 10 (VLSM from a `/24`). What prefix is needed for the subnet requiring 100 hosts (smallest block ≥ 100+2=102)?

A. /25
B. /26
C. /24
D. /27

<details><summary>Answer</summary>

**A — /25.** VLSM (Variable Length Subnet Masking) assigns each subnet the smallest block that can hold its required hosts plus the 2 reserved addresses, so larger needs get larger blocks and nothing is wasted.

Formula: `Required block ≥ hosts needed + 2`; choose smallest `2^(32−prefix)` satisfying it

| Prefix | Total addresses | Usable hosts | Covers 100 hosts (≥102)? |
|---|---|---|---|
| /27 | 32 | 30 | No |
| /26 | 64 | 62 | No |
| /25 | 128 | 126 | Yes |

Final answer: **/25** is the smallest prefix that covers 100 hosts.

</details>

**12.** IPv4 has `2³²` addresses; IPv6 has `2¹²⁸`. Approximately how many times larger is the IPv6 address space (as `2^(128−32)`)?

A. ≈2⁹⁶ (≈7.9 × 10²⁸)×
B. ≈2⁶⁴×
C. 4×
D. 96×

<details><summary>Answer</summary>

**A.** IPv6's address field is 96 bits longer than IPv4's, and because address space grows exponentially with bit length, even a modest-sounding bit increase yields an astronomically larger space.

Formula: `Ratio = 2^128 / 2^32 = 2^(128−32)`

Step 1: 128 − 32 = 96 → Step 2: 2⁹⁶ ≈ 7.9 × 10²⁸ → **Result: ≈2⁹⁶ (≈7.9×10²⁸) times larger** — the core motivation for IPv6 adoption.

</details>

**13.** For a `/20` network, what is the wildcard mask (the bitwise inverse of the subnet mask, used in ACLs)?

A. 0.0.15.255
B. 0.0.240.0
C. 0.0.16.0
D. 0.0.31.255

<details><summary>Answer</summary>

**A.** The wildcard mask used in ACLs is the bitwise complement of the subnet mask: wherever the subnet mask has a 1 (network bit), the wildcard has a 0, and vice versa.

Formula: `Wildcard octet = 255 − Subnet mask octet`

| Octet | Subnet mask (/20) | 255 − mask | Wildcard |
|---|---|---|---|
| 1st | 255 | 255−255 | 0 |
| 2nd | 255 | 255−255 | 0 |
| 3rd | 240 | 255−240 | 15 |
| 4th | 0 | 255−0 | 255 |

Final answer: **wildcard mask = 0.0.15.255.**

</details>

**14.** How many `/24` subnets fit inside a `/16` supernet?

A. 256
B. 16
C. 65,536
D. 128

<details><summary>Answer</summary>

**A — 256.** Supernetting counts are governed by the difference in prefix length: each extra bit of difference doubles the number of smaller blocks that fit inside the larger one.

Formula: `Subnets fitting inside = 2^(smaller prefix − larger prefix)`

Step 1: 24 − 16 = 8 → Step 2: 2⁸ = 256 → **Result: 256** `/24` subnets fit inside one `/16`.

</details>

**15.** How many usable host addresses exist in a `/30` subnet — the standard choice for point-to-point router links?

A. 2
B. 4
C. 1
D. 0

<details><summary>Answer</summary>

**A — 2.** A `/30` leaves only 2 host bits — the smallest block that still has 2 usable addresses, exactly enough for the two endpoints of a point-to-point router link, which is why `/30` is the networking convention for such links.

Formula: `Usable hosts = 2^(32 − prefix) − 2`

Step 1: 2^(32−30) = 2² = 4 → Step 2: 4 − 2 = 2 → **Result: 2 usable addresses.**

</details>

---

## Module 3: Transport Layer Protocols

**16.** Establishing 1 TCP connection requires a 3-way handshake (SYN, SYN-ACK, ACK = 3 messages). For 100 simultaneous connections, how many total handshake messages are exchanged?

A. 300
B. 100
C. 200
D. 400

<details><summary>Answer</summary>

**A — 300.** TCP's three-way handshake (SYN, SYN-ACK, ACK) is a fixed per-connection cost paid before any data can flow, so total handshake traffic scales linearly with the number of connections established.

Formula: `Total messages = Connections × 3`

Step 1: 100 connections × 3 messages each → **Result: 300 handshake messages.**

</details>

**17.** TCP's 32-bit sequence number field wraps around after `2³² = 4,294,967,296` bytes. At 1 Gbps (125 MB/s) throughput, how long until wraparound?

A. ≈34.4 seconds
B. ≈4.3 seconds
C. ≈343 seconds
D. ≈1 second

<details><summary>Answer</summary>

**A — ≈34.4 s.** TCP identifies bytes with a 32-bit sequence number; once that counter wraps back to zero, old retransmitted data could in theory be confused with new data (mitigated by PAWS/timestamps), so wraparound time is a useful sanity check at high link speeds.

Formula: `Wraparound time = 2^32 bytes / throughput (bytes/sec)`

Step 1: 2³² = 4,294,967,296 bytes → Step 2: 4,294,967,296 / 125,000,000 bytes/s → **Result: ≈34.4 seconds** at 1 Gbps.

</details>

**18.** RTT=100 ms, bandwidth=10 Mbps. What is the bandwidth-delay product (the optimal TCP window size)?

A. 125 KB
B. 100 KB
C. 10 KB
D. 1 MB

<details><summary>Answer</summary>

**A — 125 KB.** The bandwidth-delay product represents how much data can be "in flight" on a link at once; it is the theoretical minimum TCP window size needed to keep the pipe fully utilized without stalling for acknowledgments.

Formula: `BDP = Bandwidth × RTT`

Step 1: 10 Mbps × 0.1 s = 1 Mb → Step 2: 1,000,000 bits / 8 = 125,000 bytes → **Result: ≈125 KB.**

</details>

**19.** Sender's window = 64 KB, RTT = 50 ms. What is the maximum achievable throughput (window ÷ RTT), ignoring other limits?

A. ≈10.5 Mbps
B. ≈64 Mbps
C. ≈1.3 Mbps
D. ≈128 Mbps

<details><summary>Answer</summary>

**A — ≈10.5 Mbps.** When the receiver's advertised window is the binding constraint (not raw bandwidth or loss), throughput is capped at window size divided by RTT — the inverse view of the bandwidth-delay product.

Formula: `Throughput = Window size / RTT`

Step 1: 64 KB = 65,536 bytes → Step 2: 65,536 / 0.05 s = 1,310,720 bytes/s → Step 3: 1,310,720 × 8 bits ≈ 10.5 Mbps → **Result: ≈10.5 Mbps.**

</details>

**20.** TCP's minimum header is 20 bytes; UDP's is 8 bytes. For 1,000 packets of 500-byte payload each, what is the total header-overhead difference between TCP and UDP?

A. 12 KB more for TCP
B. 8 KB more for TCP
C. 20 KB more for TCP
D. 28 KB more for TCP

<details><summary>Answer</summary>

**A — 12 KB.** Protocol header overhead is pure bookkeeping cost added to every packet; comparing it at scale reveals the real bandwidth tax of TCP's richer header versus UDP's minimal one.

Formula: `Overhead = Packets × Header size per packet`

| Protocol | Header size | Overhead for 1,000 packets |
|---|---|---|
| TCP | 20 bytes | 1,000 × 20 = 20,000 bytes |
| UDP | 8 bytes | 1,000 × 8 = 8,000 bytes |
| Difference | — | 20,000 − 8,000 = 12,000 bytes |

Final answer: TCP adds **12 KB** more overhead than UDP for the same 1,000 packets.

</details>

**21.** TCP slow start doubles `cwnd` each RTT, starting at 1 MSS (1,460 bytes). After 5 RTTs (before any loss), what is `cwnd`?

A. 32 MSS (≈45.6 KB)
B. 16 MSS
C. 64 MSS
D. 5 MSS

<details><summary>Answer</summary>

**A.** Slow start grows the congestion window exponentially (doubling each RTT) to quickly probe for available bandwidth before switching to the more cautious congestion-avoidance phase.

Formula: `cwnd(n) = cwnd(0) × 2^n`

| RTT | cwnd (MSS) |
|---|---|
| 0 | 1 |
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 4 | 16 |
| 5 | 32 |

Final answer: `cwnd = 32 MSS = 32 × 1,460 bytes = 46,720 bytes ≈` **45.6 KB**.

</details>

---

## Module 4: Application Layer Protocols

**22.** A recursive DNS resolver with no cached entries queries: root server → TLD (.com) server → authoritative server. How many referral hops does this require before the final answer is obtained?

A. 3
B. 1
C. 2
D. 4

<details><summary>Answer</summary>

**A — 3.** Recursive DNS resolution walks the domain hierarchy top-down when nothing is cached: the resolver asks a root server where to find the TLD, the TLD server where to find the authoritative server, and finally gets the answer from the authoritative server itself.

Formula: `Hops = hierarchy levels queried before the authoritative answer`

Step 1: root referral → Step 2: TLD (.com) referral → Step 3: authoritative server answers → **Result: 3 referral hops** in a fully uncached lookup.

</details>

**23.** HTTP status codes span 5 classes (1xx–5xx), each covering 100 possible codes (e.g., 2xx = 200–299). How many total possible status codes exist across all 5 classes?

A. 500
B. 100
C. 99
D. 999

<details><summary>Answer</summary>

**A — 500.** HTTP organizes status codes into 5 semantic classes (informational, success, redirection, client error, server error), and each class reserves a full block of 100 numeric codes regardless of how many are actually assigned in practice.

Formula: `Total possible codes = Classes × Codes per class`

Step 1: 5 classes × 100 codes/class → **Result: 500** total possible status codes.

</details>

**24.** TLS 1.2's full handshake needs 2 round trips before application data flows; TLS 1.3 reduces this to 1 RTT. For a connection with RTT=80 ms, how much handshake time does TLS 1.3 save versus TLS 1.2?

A. 80 ms
B. 160 ms
C. 40 ms
D. 0 ms

<details><summary>Answer</summary>

**A — 80 ms.** TLS handshake round trips are pure added latency before application data can flow; TLS 1.3 removes a full round trip compared to TLS 1.2 by combining key-exchange steps, so the time saved equals exactly one RTT.

Formula: `Time saved = (RTTs in TLS 1.2 − RTTs in TLS 1.3) × RTT`

Step 1: 2 RTTs − 1 RTT = 1 RTT → Step 2: 1 × 80 ms → **Result: 80 ms saved** per connection.

</details>

**25.** A DHCP lease lasts 24 hours, with renewal (T1 timer) at 50% of the lease. After how many hours does the client first attempt renewal?

A. 12 hours
B. 24 hours
C. 6 hours
D. 18 hours

<details><summary>Answer</summary>

**A — 12 hours.** DHCP's T1 renewal timer fires at a fixed fraction of the lease duration so the client can quietly renew its address well before the lease actually expires, avoiding address loss.

Formula: `T1 time = Lease duration × T1 fraction`

Step 1: 24 hours × 0.5 → **Result: 12 hours** until first renewal attempt.

</details>

---

## Module 5: Routing and Switching

**26.** A routing table has entries `10.0.0.0/8`, `10.1.0.0/16`, and `10.1.1.0/24`, all matching destination `10.1.1.5`. Which entry does longest-prefix-match routing use, and how many bits does it match?

A. The /24 entry; 24 bits
B. The /8 entry; 8 bits
C. The /16 entry; 16 bits
D. All three equally

<details><summary>Answer</summary>

**A.** Longest-prefix matching is the rule routers use to resolve overlapping routes: when multiple entries match a destination, the one with the most specific (longest) prefix wins, since it describes the smallest, most precise address block.

Formula: `Winning route = entry with maximum matching prefix length`

| Route entry | Prefix length | Matches 10.1.1.5? |
|---|---|---|
| 10.0.0.0/8 | 8 | Yes |
| 10.1.0.0/16 | 16 | Yes |
| 10.1.1.0/24 | 24 | Yes (longest) |

Final answer: the **/24 entry wins, matching 24 bits** — the most specific route.

</details>

**27.** A switch's MAC address table holds up to 8,192 entries. The network has 500 active hosts. What percentage of table capacity is in use?

A. ≈6.1%
B. ≈16%
C. ≈50%
D. ≈61%

<details><summary>Answer</summary>

**A — ≈6.1%.** A switch's MAC address table (CAM table) has finite capacity; utilization simply measures how many of the learnable entry slots are currently occupied by active host MAC addresses.

Formula: `Utilization = Active hosts / Table capacity`

Step 1: 500 / 8,192 → Step 2: 0.061 → **Result: ≈6.1%** of table capacity in use.

</details>

**28.** RIP considers a route unreachable at hop count 16 (max usable = 15 hops). A path requires traversing 14 routers (14 hops). Is this path usable, and at what hop count does RIP consider a path unreachable?

A. Usable now (14 ≤ 15); unreachable at 16 hops
B. Not usable now
C. Usable now; unreachable at 15 hops
D. Usable, with no hop limit

<details><summary>Answer</summary>

**A.** RIP uses hop count as its only metric and treats 16 hops as "infinity" to signal unreachability, capping usable path length at 15 hops — a deliberate design limit that bounds RIP's network diameter.

Formula: `Usable if hops ≤ 15; unreachable when hops = 16`

Step 1: path requires 14 hops → Step 2: 14 ≤ 15 → **Result: usable now**; RIP marks a route **unreachable at 16 hops**.

</details>

---

## Module 6: Wireless and Mobile Networks

**29.** 802.11ac is rated at 866 Mbps, but typical real-world throughput is often ~50% of the rated rate due to overhead/interference. What is the expected actual throughput?

A. ≈433 Mbps
B. ≈866 Mbps
C. ≈200 Mbps
D. ≈650 Mbps

<details><summary>Answer</summary>

**A — ≈433 Mbps.** Rated (PHY-layer) wireless speeds are theoretical ceilings; real-world throughput is reduced by protocol overhead, contention, and interference — commonly modeled as roughly half the rated rate for 802.11ac.

Formula: `Actual throughput = Rated rate × Efficiency factor`

Step 1: 866 Mbps × 0.5 → **Result: ≈433 Mbps** expected real-world throughput.

</details>

**30.** An 8-character WPA2 passphrase uses lowercase letters + digits (36 choices/position): `36⁸ ≈ 2.82 × 10¹²` combinations. At 10⁶ offline attempts/sec, approximately how long to exhaust the space?

A. ≈32.6 days
B. ≈3.26 days
C. ≈326 days
D. ≈3.26 hours

<details><summary>Answer</summary>

**A — ≈32.6 days.** Brute-forcing a passphrase means exhausting its entire keyspace in the worst case; dividing keyspace size by attack rate gives the time to try every possibility — a standard way to gauge passphrase strength against offline attacks.

Formula: `Time = Keyspace size / Attack rate`

Step 1: 36⁸ ≈ 2.82 × 10¹² combinations → Step 2: 2.82×10¹² / 10⁶ attempts/sec = 2.82×10⁶ seconds → Step 3: 2.82×10⁶ s / 86,400 s/day → **Result: ≈32.6 days** to exhaust the space.

*Coverage note: mobile network generation characteristics and general wireless risk categories are conceptual overviews in the syllabus — this module's calculable content is key-space/throughput arithmetic, as above.*

</details>

---

## Module 7: Network Security Fundamentals

**31.** A DDoS attack uses 50,000 bots, each sending 2 Mbps. Total attack bandwidth = `50,000 × 2 Mbps = 100,000 Mbps = 100 Gbps`. If the target's link capacity is 10 Gbps, by what factor does the attack exceed capacity?

A. 10×
B. 100×
C. 5×
D. 50×

<details><summary>Answer</summary>

**A — 10×.** Volumetric DDoS attacks work by aggregating many small bot upload streams into a flood far exceeding the target's link capacity; this ratio shows how oversubscribed the target's pipe becomes.

Formula: `Exceedance factor = Total attack bandwidth / Target link capacity`

Step 1: 50,000 bots × 2 Mbps = 100,000 Mbps = 100 Gbps → Step 2: 100 Gbps / 10 Gbps → **Result: 10× over capacity.**

</details>

**32.** A firewall evaluates rules sequentially at 0.01 ms/rule. A packet matching rule #40 (out of 200) takes `40 × 0.01 ms = 0.4 ms` to process. What packet rate (packets/sec) can the firewall sustain at this per-packet cost?

A. 2,500 pkt/sec
B. 1,000,000 pkt/sec
C. 400 pkt/sec
D. 40,000 pkt/sec

<details><summary>Answer</summary>

**A — 2,500 pkt/sec.** Sequential (first-match) firewall rule evaluation means per-packet latency depends on which rule number it matches — rules checked earlier are cheaper — and that latency directly caps the maximum sustainable packet rate.

Formula: `Max rate = 1 / per-packet processing time`

Step 1: matching rule #40 → 40 × 0.01 ms = 0.4 ms = 0.0004 s per packet → Step 2: 1 / 0.0004 s → **Result: 2,500 packets/sec** sustainable at this match position.

</details>

**33.** A target's SLA requires 99.9% monthly availability (≤0.1% downtime). Over a 30-day month (43,200 minutes), a DoS attack causes 45 minutes of downtime. What is the actual achieved availability, and does it meet the 99.9% SLA?

A. ≈99.896% — just below the 99.9% SLA
B. 99.9% — meets the SLA
C. 99.0%
D. 99.99%

<details><summary>Answer</summary>

**A.** Availability SLAs are typically expressed as an allowed downtime budget over a billing period; comparing actual outage time against that budget (not just eyeballing a "feels low" percentage) is what determines SLA compliance.

Formula: `Availability = 100% − (Downtime / Total period time)`; `Allowed downtime = Total period × (1 − SLA)`

| Quantity | Calculation | Value |
|---|---|---|
| Total minutes in month | 30 × 24 × 60 | 43,200 |
| Allowed downtime (0.1%) | 43,200 × 0.001 | 43.2 min |
| Actual downtime | — | 45 min |
| Downtime fraction | 45 / 43,200 | ≈0.1042% |
| Achieved availability | 100% − 0.1042% | ≈99.896% |

Final answer: **≈99.896% achieved — just below** the 99.9% SLA, since the 45-minute outage exceeds the 43.2-minute allowed downtime budget.

</details>

---

## Module 8: Cryptography Basics

**34.** AES-128 has a 128-bit key (`2¹²⁸` possibilities). At an extremely fast 10¹⁸ attempts/sec, the average-case brute-force time is roughly `2¹²⁷/10¹⁸ ≈ 1.7×10²⁰` seconds `≈ 5.4×10¹²` years. Approximately how many times longer than the age of the universe (≈13.8 billion years) is this?

A. ≈391×
B. ≈1×  (roughly equal)
C. ≈0.5×
D. ≈1,000,000,000×

<details><summary>Answer</summary>

**A — ≈391×.** Brute-force key-search time grows exponentially with key length, so even "absurdly fast" hardware assumptions (10¹⁸ attempts/sec) leave AES-128 requiring time vastly beyond the universe's age — the whole point of a 128-bit (or larger) key.

Formula: `Multiple of universe age = Brute-force time (years) / Age of universe (years)`

Step 1: average-case attempts ≈ 2¹²⁷ → Step 2: 2¹²⁷ / 10¹⁸ ≈ 1.7×10²⁰ seconds → Step 3: convert to years ≈ 5.4×10¹² years → Step 4: 5.4×10¹² / 13.8×10⁹ → **Result: ≈391×** the age of the universe. Brute-forcing AES-128 remains utterly infeasible even with absurdly optimistic hardware assumptions.

</details>

**35.** A hash function produces 64-bit outputs (`2⁶⁴` possible values). Using the birthday-bound approximation (`≈1.25 × √N`), approximately how many random hashes must be generated for a 50% chance of a collision?

A. ≈5.4 billion
B. ≈2⁶⁴
C. ≈4.3 billion
D. ≈64

<details><summary>Answer</summary>

**A — ≈5.4 billion.** The birthday paradox means collisions in a hash function appear far sooner than the full output space would suggest, because every generated hash is compared against every other hash, not searched for against one specific target.

Formula: `Hashes for 50% collision chance ≈ 1.25 × √N` (N = output space size)

Step 1: N = 2⁶⁴ → Step 2: √(2⁶⁴) = 2³² ≈ 4.29×10⁹ → Step 3: 1.25 × 4.29×10⁹ → **Result: ≈5.4 billion** hashes — vastly fewer than the full 2⁶⁴ space, which is exactly the birthday-paradox effect.

</details>

**36.** Signing a 2 KB message with RSA-2048 produces a 256-byte signature (`2,048 bits / 8`). What percentage size overhead does the signature add to the original message?

A. 12.5%
B. 25%
C. 6.25%
D. 50%

<details><summary>Answer</summary>

**A — 12.5%.** A digital signature's size is fixed by the signing algorithm's key size regardless of message length, so its relative overhead shrinks for large messages but can be substantial for small ones, as shown here.

Formula: `Overhead % = Signature size / Message size`

Step 1: RSA-2048 signature = 2,048 bits / 8 = 256 bytes → Step 2: 256 / 2,048 → **Result: 12.5%** size overhead.

</details>

**37.** AES (symmetric) processes ~1 GB/sec; RSA (asymmetric) processes ~1 MB/sec for equivalent data — a commonly cited ~1,000× gap. For encrypting a 500 MB file, approximately how much time is saved using AES instead of RSA directly?

A. ≈8.3 minutes saved
B. ≈500 seconds saved
C. ≈0.5 seconds saved
D. ≈1 hour saved

<details><summary>Answer</summary>

**A — ≈8.3 minutes saved.** Symmetric ciphers like AES are orders of magnitude faster than asymmetric ciphers like RSA for bulk data, which is exactly why real systems use RSA only to exchange a symmetric session key and then switch to AES for the actual payload (hybrid encryption).

Formula: `Time = Data size / Throughput`

| Cipher | Throughput | Time for 500 MB |
|---|---|---|
| AES | ~1 GB/s (1,024 MB/s) | 500 / 1,024 ≈ 0.49 s |
| RSA | ~1 MB/s | 500 / 1 = 500 s |
| Time saved | — | 500 − 0.49 ≈ 499.5 s |

Final answer: **≈499.5 s ≈ 8.3 minutes saved** by using AES instead of RSA directly.

</details>

---

## Module 9: Authentication and Access Control

**38.** Rainbow-table precomputation for an unsalted 8-character password space (`2.82×10¹²` combinations) needs ~1 TB of storage. With a 32-bit salt (`2³² ≈ 4.3 billion` possible salts), an attacker needs a *separate* table per salt value. What total storage would precomputing tables for all salts require?

A. ≈4.3 zettabytes (practically infeasible)
B. ≈4.3 TB
C. ≈1 TB (unchanged)
D. ≈4.3 PB

<details><summary>Answer</summary>

**A — ≈4.3 zettabytes (practically infeasible).** Salting defeats precomputed rainbow tables by forcing a unique table per salt value instead of one reusable table for all accounts; multiplying the per-salt storage cost by the number of possible salts shows why this quickly becomes infeasible to precompute.

Formula: `Total storage = Storage per table × Number of possible salts`

| Step | Calculation | Result |
|---|---|---|
| 1 | Possible salts | `2³² ≈ 4.3×10⁹` |
| 2 | Total storage | `1 TB × 4.3×10⁹ = 4.3×10⁹ TB` |
| 3 | Convert to larger unit (1 EB = 10⁶ TB) | `4.3×10⁹ TB = 4.3×10³ EB ≈ 4.3 ZB` |

**Final answer: ≈4.3 × 10⁹ TB, i.e. ≈4.3 zettabytes (≈4,300 exabytes)** — astronomically more storage than any attacker has, which is exactly why per-user salting defeats precomputed rainbow-table attacks.

</details>

**39.** A single factor (password) has a 0.1% compromise probability per targeted login attempt. Adding an independent second factor (also 0.1% individually) makes the combined compromise probability `0.001 × 0.001 = 0.000001 = 0.0001%`. What is the security improvement factor (ratio of attack success probability)?

A. 1,000×
B. 2×
C. 100×
D. 10×

<details><summary>Answer</summary>

**A — 1,000×.** Multi-factor authentication's security gain comes from requiring independent factors: if each factor's compromise probability is independent, the combined probability of compromising all of them is the product of the individual probabilities, which shrinks very fast.

Formula: `Combined probability = P(factor 1) × P(factor 2)`; `Improvement factor = P(single factor) / P(combined)`

Step 1: 0.001 × 0.001 = 0.000001 → Step 2: 0.001 / 0.000001 → **Result: 1,000× improvement** in resistance to compromise.

*Coverage note: specific access control models (DAC vs RBAC) are conceptual distinctions in the syllabus — this module's calculable content is probability/brute-force arithmetic, as above.*

</details>

---

## Module 10: Web Application Security

**40.** A security audit logs 200 findings, each mapped to exactly 1 of the 10 OWASP Top 10 categories, evenly distributed. How many findings fall into each category on average?

A. 20
B. 10
C. 200
D. 2

<details><summary>Answer</summary>

**A — 20.** Averaging findings across fixed categories is simple division, but it's the baseline figure security teams use to spot which OWASP categories are over- or under-represented in an audit.

Formula: `Average per category = Total findings / Number of categories`

Step 1: 200 / 10 → **Result: 20 findings per category** on average.

</details>

**41.** Before parameterized queries, 1,000 of an app's 50,000 daily requests (2%) were SQL injection attempts, all of which succeeded (100% success rate). After switching to parameterized queries, the injection success rate drops to 0%. How many successful injections per day are prevented?

A. 1,000
B. 500
C. 2,000
D. 0

<details><summary>Answer</summary>

**A — 1,000.** Parameterized queries separate SQL code from user-supplied data, which structurally eliminates injection as an attack vector — so the number of previously-successful attacks now blocked equals the full count that used to succeed.

Formula: `Attacks prevented = Previously successful attempts − Currently successful attempts`

Step 1: previously succeeding = 1,000/day (100% success rate on 1,000 attempts) → Step 2: after fix, successful = 0 → Step 3: 1,000 − 0 → **Result: 1,000 successful injections/day prevented.**

</details>

**42.** A stored XSS vulnerability is viewed by an average of 5,000 unique users/day, and remains unpatched for 3 days before discovery. How many user sessions were potentially exposed?

A. 15,000
B. 5,000
C. 1,667
D. 45,000

<details><summary>Answer</summary>

**A — 15,000.** Stored XSS persists on the server and is served to every visitor who loads the affected page, so total exposure scales with both daily traffic and how long the payload stays live before it's patched.

Formula: `Total exposed sessions = Daily unique users × Days unpatched`

Step 1: 5,000 users/day × 3 days → **Result: 15,000 exposed sessions.**

</details>

---

## Module 11: Security Protocols and PKI

**43.** A certificate chain is Root CA → Intermediate CA → Leaf (server) certificate. How many signature-verification operations are needed to establish trust along this chain?

A. 2
B. 3
C. 1
D. 4

<details><summary>Answer</summary>

**A — 2.** Trust in a certificate chain is established by verifying each certificate's signature against the public key of the certificate above it; for a chain of length n, there are n−1 signature links to verify up to the (trusted) root.

Formula: `Verifications needed = Certificates in chain − 1`

Step 1: Root → Intermediate (verify #1) → Step 2: Intermediate → Leaf (verify #2) → **Result: 2 signature verifications** for this 3-certificate chain.

</details>

**44.** A Kerberos TGT has an 8-hour lifetime. A user's workday is 9 hours, and renewal happens exactly at expiry, granting another full 8-hour window. How many renewals are needed during the 9-hour day?

A. 1
B. 0
C. 2
D. 9

<details><summary>Answer</summary>

**A — 1.** A Kerberos ticket-granting ticket is only valid for its configured lifetime; once a session runs longer than that lifetime, the client must renew it to keep using Kerberos-authenticated services without re-entering credentials.

Formula: `Renewals needed = ceil(Workday length / TGT lifetime) − 1`

Step 1: TGT covers hours 0–8 of the 9-hour day → Step 2: 1 remaining hour (8–9) needs a renewed ticket → **Result: 1 renewal** during the 9-hour workday.

</details>

**45.** IPsec ESP in tunnel mode adds ~57 bytes of overhead (headers + ICV + padding) to a 1,400-byte original IP packet. What percentage overhead does this add?

A. ≈4.1%
B. ≈10%
C. ≈1%
D. ≈57%

<details><summary>Answer</summary>

**A — ≈4.1%.** IPsec ESP tunnel mode wraps the entire original IP packet inside a new one and adds its own header, trailer, and integrity check value (ICV); that fixed per-packet overhead matters proportionally more for smaller packets.

Formula: `Overhead % = Added bytes / Original packet size`

Step 1: 57 / 1,400 → **Result: ≈4.1%** overhead added by ESP tunnel mode.

</details>
