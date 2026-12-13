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

**A — 65,536.** The full 16-bit port field gives `2¹⁶ = 65,536` values (0 through 65,535 inclusive).

</details>

**2.** A link rated at 100 Mbps achieves only 80 Mbps of actual throughput due to overhead. What is its efficiency?

A. 80%
B. 20%
C. 100%
D. 125%

<details><summary>Answer</summary>

**A — 80%.** `80/100 = 0.80 = 80%`.

</details>

**3.** A fully connected (mesh) topology with 6 nodes requires how many links, using `n(n−1)/2`?

A. 15
B. 6
C. 30
D. 12

<details><summary>Answer</summary>

**A — 15.** `6 × 5 / 2 = 15`.

</details>

**4.** For the same 6 nodes, a star topology needs only `n−1 = 5` links. What is the link-count reduction factor of star versus full mesh (MCQ 3)?

A. 3×
B. 2×
C. 5×
D. 15×

<details><summary>Answer</summary>

**A — 3×.** `15 / 5 = 3`.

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

**A.** `2^(32−24) = 2⁸ = 256` total addresses; usable `= 256 − 2 = 254` (subtracting the network and broadcast addresses).

</details>

**6.** For a `/27` subnet, how many usable host addresses exist?

A. 30
B. 32
C. 28
D. 31

<details><summary>Answer</summary>

**A — 30.** `2^(32−27) − 2 = 2⁵ − 2 = 32 − 2 = 30`.

</details>

**7.** A `/24` network is subnetted into 4 equal subnets. What is the new prefix length, and how many usable hosts per subnet?

A. /26; 62 usable hosts
B. /25; 126 usable hosts
C. /28; 14 usable hosts
D. /26; 64 usable hosts

<details><summary>Answer</summary>

**A.** 4 subnets need `log₂4 = 2` extra bits → `/24 + 2 = /26`. Usable hosts `= 2^(32−26) − 2 = 64 − 2 = 62`.

</details>

**8.** For IP `192.168.1.130/26`, what is the network (subnet) address?

A. 192.168.1.128
B. 192.168.1.0
C. 192.168.1.192
D. 192.168.1.64

<details><summary>Answer</summary>

**A.** `/26` gives a block size of 64. Subnet boundaries: 0–63, 64–127, 128–191, 192–255. `.130` falls in the 128–191 block → network address `192.168.1.128`.

</details>

**9.** For the same subnet (`192.168.1.128/26`), what is the broadcast address?

A. 192.168.1.191
B. 192.168.1.255
C. 192.168.1.190
D. 192.168.1.63

<details><summary>Answer</summary>

**A.** Broadcast `= network + block size − 1 = 128 + 64 − 1 = 191` → `192.168.1.191`.

</details>

**10.** Borrowing 3 bits from the host portion of a `/24` network creates how many subnets, and what is the new prefix?

A. 8 subnets; /27
B. 3 subnets; /27
C. 8 subnets; /28
D. 6 subnets; /27

<details><summary>Answer</summary>

**A.** `2³ = 8` subnets; new prefix `= 24 + 3 = /27`.

</details>

**11.** A company needs 4 subnets with host requirements 100, 50, 25, 10 (VLSM from a `/24`). What prefix is needed for the subnet requiring 100 hosts (smallest block ≥ 100+2=102)?

A. /25
B. /26
C. /24
D. /27

<details><summary>Answer</summary>

**A — /25.** `/25` gives `2⁷=128` addresses, 126 usable — the smallest power-of-2 block ≥ 102. (`/26` gives only 62 usable, too few.)

</details>

**12.** IPv4 has `2³²` addresses; IPv6 has `2¹²⁸`. Approximately how many times larger is the IPv6 address space (as `2^(128−32)`)?

A. ≈2⁹⁶ (≈7.9 × 10²⁸)×
B. ≈2⁶⁴×
C. 4×
D. 96×

<details><summary>Answer</summary>

**A.** `2¹²⁸ / 2³² = 2⁹⁶ ≈ 7.9 × 10²⁸` — an astronomically larger address space, the core motivation for IPv6.

</details>

**13.** For a `/20` network, what is the wildcard mask (the bitwise inverse of the subnet mask, used in ACLs)?

A. 0.0.15.255
B. 0.0.240.0
C. 0.0.16.0
D. 0.0.31.255

<details><summary>Answer</summary>

**A.** `/20` subnet mask = `255.255.240.0`. Wildcard (inverse) `= 0.0.15.255` (`255−255=0, 255−255=0, 255−240=15, 255−0=255`).

</details>

**14.** How many `/24` subnets fit inside a `/16` supernet?

A. 256
B. 16
C. 65,536
D. 128

<details><summary>Answer</summary>

**A — 256.** `2^(24−16) = 2⁸ = 256`.

</details>

**15.** How many usable host addresses exist in a `/30` subnet — the standard choice for point-to-point router links?

A. 2
B. 4
C. 1
D. 0

<details><summary>Answer</summary>

**A — 2.** `2^(32−30) − 2 = 4 − 2 = 2` — exactly enough for the two routers on each end of the link, which is precisely why `/30` is the conventional choice.

</details>

---

## Module 3: Transport Layer Protocols

**16.** Establishing 1 TCP connection requires a 3-way handshake (SYN, SYN-ACK, ACK = 3 messages). For 100 simultaneous connections, how many total handshake messages are exchanged?

A. 300
B. 100
C. 200
D. 400

<details><summary>Answer</summary>

**A — 300.** `100 × 3 = 300`.

</details>

**17.** TCP's 32-bit sequence number field wraps around after `2³² = 4,294,967,296` bytes. At 1 Gbps (125 MB/s) throughput, how long until wraparound?

A. ≈34.4 seconds
B. ≈4.3 seconds
C. ≈343 seconds
D. ≈1 second

<details><summary>Answer</summary>

**A — ≈34.4 s.** `4,294,967,296 / 125,000,000 ≈ 34.4` seconds.

</details>

**18.** RTT=100 ms, bandwidth=10 Mbps. What is the bandwidth-delay product (the optimal TCP window size)?

A. 125 KB
B. 100 KB
C. 10 KB
D. 1 MB

<details><summary>Answer</summary>

**A — 125 KB.** `10 Mbps × 0.1 s = 1 Mb = 1,000,000/8 = 125,000 bytes ≈ 125 KB`.

</details>

**19.** Sender's window = 64 KB, RTT = 50 ms. What is the maximum achievable throughput (window ÷ RTT), ignoring other limits?

A. ≈10.5 Mbps
B. ≈64 Mbps
C. ≈1.3 Mbps
D. ≈128 Mbps

<details><summary>Answer</summary>

**A — ≈10.5 Mbps.** `64 KB / 0.05 s = 65,536 bytes / 0.05 s = 1,310,720 bytes/s ≈ 1.31 MB/s ≈ 10.5 Mbps`.

</details>

**20.** TCP's minimum header is 20 bytes; UDP's is 8 bytes. For 1,000 packets of 500-byte payload each, what is the total header-overhead difference between TCP and UDP?

A. 12 KB more for TCP
B. 8 KB more for TCP
C. 20 KB more for TCP
D. 28 KB more for TCP

<details><summary>Answer</summary>

**A — 12 KB.** TCP overhead `= 1,000 × 20 = 20,000` bytes. UDP overhead `= 1,000 × 8 = 8,000` bytes. Difference `= 12,000` bytes `= 12 KB`.

</details>

**21.** TCP slow start doubles `cwnd` each RTT, starting at 1 MSS (1,460 bytes). After 5 RTTs (before any loss), what is `cwnd`?

A. 32 MSS (≈45.6 KB)
B. 16 MSS
C. 64 MSS
D. 5 MSS

<details><summary>Answer</summary>

**A.** `cwnd = 1 × 2⁵ = 32 MSS = 32 × 1,460 = 46,720 bytes ≈ 45.6 KB`.

</details>

---

## Module 4: Application Layer Protocols

**22.** A recursive DNS resolver with no cached entries queries: root server → TLD (.com) server → authoritative server. How many referral hops does this require before the final answer is obtained?

A. 3
B. 1
C. 2
D. 4

<details><summary>Answer</summary>

**A — 3.** Root, TLD, and authoritative server referrals — 3 hops in the uncached chain.

</details>

**23.** HTTP status codes span 5 classes (1xx–5xx), each covering 100 possible codes (e.g., 2xx = 200–299). How many total possible status codes exist across all 5 classes?

A. 500
B. 100
C. 99
D. 999

<details><summary>Answer</summary>

**A — 500.** `5 classes × 100 codes/class = 500`.

</details>

**24.** TLS 1.2's full handshake needs 2 round trips before application data flows; TLS 1.3 reduces this to 1 RTT. For a connection with RTT=80 ms, how much handshake time does TLS 1.3 save versus TLS 1.2?

A. 80 ms
B. 160 ms
C. 40 ms
D. 0 ms

<details><summary>Answer</summary>

**A — 80 ms.** Saving `= 1 RTT × 80 ms = 80 ms` (2 RTTs vs 1 RTT).

</details>

**25.** A DHCP lease lasts 24 hours, with renewal (T1 timer) at 50% of the lease. After how many hours does the client first attempt renewal?

A. 12 hours
B. 24 hours
C. 6 hours
D. 18 hours

<details><summary>Answer</summary>

**A — 12 hours.** `24 × 0.5 = 12` hours.

</details>

---

## Module 5: Routing and Switching

**26.** A routing table has entries `10.0.0.0/8`, `10.1.0.0/16`, and `10.1.1.0/24`, all matching destination `10.1.1.5`. Which entry does longest-prefix-match routing use, and how many bits does it match?

A. The /24 entry; 24 bits
B. The /8 entry; 8 bits
C. The /16 entry; 16 bits
D. All three equally

<details><summary>Answer</summary>

**A.** Longest-prefix match always prefers the most specific route — `/24` matches the most bits (24) of the destination address.

</details>

**27.** A switch's MAC address table holds up to 8,192 entries. The network has 500 active hosts. What percentage of table capacity is in use?

A. ≈6.1%
B. ≈16%
C. ≈50%
D. ≈61%

<details><summary>Answer</summary>

**A — ≈6.1%.** `500 / 8,192 ≈ 0.061 ≈ 6.1%`.

</details>

**28.** RIP considers a route unreachable at hop count 16 (max usable = 15 hops). A path requires traversing 14 routers (14 hops). Is this path usable, and at what hop count does RIP consider a path unreachable?

A. Usable now (14 ≤ 15); unreachable at 16 hops
B. Not usable now
C. Usable now; unreachable at 15 hops
D. Usable, with no hop limit

<details><summary>Answer</summary>

**A.** `14 ≤ 15` (RIP's max usable hop count), so this path is currently usable. RIP designates hop count 16 as "infinity"/unreachable.

</details>

---

## Module 6: Wireless and Mobile Networks

**29.** 802.11ac is rated at 866 Mbps, but typical real-world throughput is often ~50% of the rated rate due to overhead/interference. What is the expected actual throughput?

A. ≈433 Mbps
B. ≈866 Mbps
C. ≈200 Mbps
D. ≈650 Mbps

<details><summary>Answer</summary>

**A — ≈433 Mbps.** `866 × 0.5 = 433 Mbps`.

</details>

**30.** An 8-character WPA2 passphrase uses lowercase letters + digits (36 choices/position): `36⁸ ≈ 2.82 × 10¹²` combinations. At 10⁶ offline attempts/sec, approximately how long to exhaust the space?

A. ≈32.6 days
B. ≈3.26 days
C. ≈326 days
D. ≈3.26 hours

<details><summary>Answer</summary>

**A — ≈32.6 days.** `2.82×10¹² / 10⁶ = 2.82×10⁶` seconds `≈ 32.6` days.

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

**A — 10×.** `100 Gbps / 10 Gbps = 10`.

</details>

**32.** A firewall evaluates rules sequentially at 0.01 ms/rule. A packet matching rule #40 (out of 200) takes `40 × 0.01 ms = 0.4 ms` to process. What packet rate (packets/sec) can the firewall sustain at this per-packet cost?

A. 2,500 pkt/sec
B. 1,000,000 pkt/sec
C. 400 pkt/sec
D. 40,000 pkt/sec

<details><summary>Answer</summary>

**A — 2,500 pkt/sec.** `1 / 0.0004 s = 2,500` packets/sec.

</details>

**33.** A target's SLA requires 99.9% monthly availability (≤0.1% downtime). Over a 30-day month (43,200 minutes), a DoS attack causes 45 minutes of downtime. What is the actual achieved availability, and does it meet the 99.9% SLA?

A. ≈99.896% — just below the 99.9% SLA
B. 99.9% — meets the SLA
C. 99.0%
D. 99.99%

<details><summary>Answer</summary>

**A.** Downtime fraction `= 45 / 43,200 ≈ 0.001042 = 0.1042%`. Availability `= 100% − 0.1042% ≈ 99.896%`, which falls just short of the 99.9% (≤0.1% downtime) requirement — the allowed downtime budget was only `43,200 × 0.001 = 43.2` minutes, and 45 exceeds it.

</details>

---

## Module 8: Cryptography Basics

**34.** AES-128 has a 128-bit key (`2¹²⁸` possibilities). At an extremely fast 10¹⁸ attempts/sec, the average-case brute-force time is roughly `2¹²⁷/10¹⁸ ≈ 1.7×10²⁰` seconds `≈ 5.4×10¹²` years. Approximately how many times longer than the age of the universe (≈13.8 billion years) is this?

A. ≈391×
B. ≈1×  (roughly equal)
C. ≈0.5×
D. ≈1,000,000,000×

<details><summary>Answer</summary>

**A — ≈391×.** `5.4×10¹² years / 13.8×10⁹ years ≈ 391`. Brute-forcing AES-128 remains utterly infeasible even with absurdly optimistic hardware assumptions.

</details>

**35.** A hash function produces 64-bit outputs (`2⁶⁴` possible values). Using the birthday-bound approximation (`≈1.25 × √N`), approximately how many random hashes must be generated for a 50% chance of a collision?

A. ≈5.4 billion
B. ≈2⁶⁴
C. ≈4.3 billion
D. ≈64

<details><summary>Answer</summary>

**A — ≈5.4 billion.** `√(2⁶⁴) = 2³² ≈ 4.29×10⁹`. `1.25 × 4.29×10⁹ ≈ 5.37×10⁹ ≈ 5.4 billion` — vastly fewer than the full `2⁶⁴` space, which is exactly the birthday-paradox effect.

</details>

**36.** Signing a 2 KB message with RSA-2048 produces a 256-byte signature (`2,048 bits / 8`). What percentage size overhead does the signature add to the original message?

A. 12.5%
B. 25%
C. 6.25%
D. 50%

<details><summary>Answer</summary>

**A — 12.5%.** `256 bytes / 2,048 bytes = 0.125 = 12.5%`.

</details>

**37.** AES (symmetric) processes ~1 GB/sec; RSA (asymmetric) processes ~1 MB/sec for equivalent data — a commonly cited ~1,000× gap. For encrypting a 500 MB file, approximately how much time is saved using AES instead of RSA directly?

A. ≈8.3 minutes saved
B. ≈500 seconds saved
C. ≈0.5 seconds saved
D. ≈1 hour saved

<details><summary>Answer</summary>

**A — ≈8.3 min.** AES: `500 / 1024 ≈ 0.49` sec. RSA: `500 / 1 = 500` sec. Difference `≈ 499.5` sec `≈ 8.3` minutes — illustrating why hybrid encryption (RSA only for a symmetric key, AES for bulk data) is standard practice.

</details>

---

## Module 9: Authentication and Access Control

**38.** Rainbow-table precomputation for an unsalted 8-character password space (`2.82×10¹²` combinations) needs ~1 TB of storage. With a 32-bit salt (`2³² ≈ 4.3 billion` possible salts), an attacker needs a *separate* table per salt value. What total storage would precomputing tables for all salts require?

A. ≈4.3 exabytes (practically infeasible)
B. ≈4.3 TB
C. ≈1 TB (unchanged)
D. ≈4.3 PB

<details><summary>Answer</summary>

**A — ≈4.3 EB.** `1 TB × 4.3×10⁹ ≈ 4.3×10⁹ TB = 4.3 exabytes` — demonstrating numerically why salting defeats precomputed rainbow-table attacks.

</details>

**39.** A single factor (password) has a 0.1% compromise probability per targeted login attempt. Adding an independent second factor (also 0.1% individually) makes the combined compromise probability `0.001 × 0.001 = 0.000001 = 0.0001%`. What is the security improvement factor (ratio of attack success probability)?

A. 1,000×
B. 2×
C. 100×
D. 10×

<details><summary>Answer</summary>

**A — 1,000×.** `0.001 / 0.000001 = 1,000`.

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

**A — 20.** `200 / 10 = 20`.

</details>

**41.** Before parameterized queries, 1,000 of an app's 50,000 daily requests (2%) were SQL injection attempts, all of which succeeded (100% success rate). After switching to parameterized queries, the injection success rate drops to 0%. How many successful injections per day are prevented?

A. 1,000
B. 500
C. 2,000
D. 0

<details><summary>Answer</summary>

**A — 1,000.** All 1,000 previously-successful daily attempts are now neutralized (`1,000 → 0`).

</details>

**42.** A stored XSS vulnerability is viewed by an average of 5,000 unique users/day, and remains unpatched for 3 days before discovery. How many user sessions were potentially exposed?

A. 15,000
B. 5,000
C. 1,667
D. 45,000

<details><summary>Answer</summary>

**A — 15,000.** `5,000 × 3 = 15,000`.

</details>

---

## Module 11: Security Protocols and PKI

**43.** A certificate chain is Root CA → Intermediate CA → Leaf (server) certificate. How many signature-verification operations are needed to establish trust along this chain?

A. 2
B. 3
C. 1
D. 4

<details><summary>Answer</summary>

**A — 2.** Intermediate is verified by Root (1), and Leaf is verified by Intermediate (1) `= 2` verifications for a 3-certificate chain.

</details>

**44.** A Kerberos TGT has an 8-hour lifetime. A user's workday is 9 hours, and renewal happens exactly at expiry, granting another full 8-hour window. How many renewals are needed during the 9-hour day?

A. 1
B. 0
C. 2
D. 9

<details><summary>Answer</summary>

**A — 1.** After 8 hours, the TGT expires and must be renewed once to cover the remaining 1 hour of the 9-hour workday.

</details>

**45.** IPsec ESP in tunnel mode adds ~57 bytes of overhead (headers + ICV + padding) to a 1,400-byte original IP packet. What percentage overhead does this add?

A. ≈4.1%
B. ≈10%
C. ≈1%
D. ≈57%

<details><summary>Answer</summary>

**A — ≈4.1%.** `57 / 1,400 ≈ 0.0407 ≈ 4.1%`.

</details>
