# SUBJECT 5: COMPUTER NETWORKS AND SECURITY

How each answer is written: Definition -> 1 to 3 simple lines (the line you can say directly in interview) Example    -> a real-life example that connects to the definition Then code / calculation / table wherever the question asks for it.

## INDEX - ALL QUESTIONS AND FOLLOW-UP FAQs

- **Q23.** Explain how DNS, IP, TCP, TLS, and HTTP work together when a browser opens an HTTPS URL. Draw a sequence diagram for a fresh connection.

- **Q24.** Compare TCP and UDP. Explain the TCP three-way handshake and choose a transport for file transfer and live voice traffic, with reasons.
  - **FAQ 24.1** -- Why do we need TCP in practical situations? When I deploy a product on a server, what is the role of TCP? Connect with a real-life example.
  - **FAQ 24.2** -- When is TCP NOT used? In those cases, what is used instead, and why is TCP not suitable for that particular thing?

- **Q25.** Divide 192.168.10.0/24 into four equal subnets. Give the subnet mask, network address, usable host range, and broadcast address for each.

- **Q26.** Explain SQL injection in the context of a login form. Show how a parameterized query handles user input safely and explain why string concatenation is risky.
  - **FAQ 26.1** -- SQL injection is not only through a login password. In what other ways can it be injected (curl, URL, headers, etc.)? Why does it happen?

- **Q27.** Differentiate encryption, hashing, and digital signatures. Give one use case for each and explain why passwords should be stored with a salted password-hashing algorithm.
  - **FAQ 27.1** -- What is the difference between encryption and a digital signature, and how do they work differently? (tabular)

### Q23. Explain how DNS, IP, TCP, TLS, and HTTP work together when a browser opens an HTTPS URL. Draw a sequence diagram for a fresh connection.

#### DNS (Domain Name System)

**Definition:** The "phonebook of the internet" - converts a domain name (www.cbit.ac.in) into an IP address that computers use.
**Example:** You save "Amma" in contacts; the phone actually dials the number behind that name.

#### IP (Internet Protocol)

**Definition:** Gives every device an address and routes packets from the source to the destination across networks, hop by hop. It is "best effort" - no guarantee of delivery or order.
**Example:** The PIN code + address on a courier parcel; post offices forward it towards the destination.

#### TCP (Transmission Control Protocol)

**Definition:** A connection-oriented transport protocol that delivers data reliably and in order, using a handshake, acknowledgements, and retransmission.
**Example:** A registered post with acknowledgement - you know it reached, and lost parcels are resent.

#### TLS (Transport Layer Security)

**Definition:** The security layer that encrypts data between browser and server and proves the server's identity using a certificate. HTTPS = HTTP over TLS.
**Example:** A sealed, tamper-proof envelope plus an ID card proving the receiver is really your bank.

#### HTTP (HyperText Transfer Protocol)

**Definition:** The application-layer protocol where the browser sends a request (GET/POST) and the server returns a response (status code + HTML/JSON).
**Example:** Placing an order at a restaurant counter (request) and receiving your food (response).

Step by step when you type https://www.example.com:
1. **DNS:** Browser checks its cache -> OS cache -> asks the DNS resolver, which queries root -> .com -> example.com servers and returns the IP, e.g. 93.184.216.34.
2. **IP:** All further packets are addressed to that IP and routed across the internet.
3. **TCP:** 3-way handshake on port 443 (SYN, SYN-ACK, ACK) creates a reliable connection.
4. **TLS:** ClientHello / ServerHello, server sends its certificate, browser verifies it, both agree on session keys -> encrypted channel.
5. **HTTP:** Browser sends "GET /" inside the encrypted channel; server replies "200 OK" with HTML. Browser then fetches CSS, JS, images.

Sequence diagram (fresh connection, nothing cached):

```text
   Browser              DNS Resolver              Web Server (443)
      |                       |                          |
      |-- DNS query --------->|                          |
      |   www.example.com ?   |                          |
      |<-- IP 93.184.216.34 --|                          |
      |                                                  |
      |------------------- TCP SYN --------------------->|
      |<------------------ TCP SYN-ACK ------------------|
      |------------------- TCP ACK --------------------->|   TCP connected
      |                                                  |
      |------------------- TLS ClientHello ------------->|
      |<------ TLS ServerHello + Certificate + keyshare--|
      |   (browser verifies certificate)                 |
      |------------------- TLS Finished ---------------->|   encrypted channel
      |                                                  |
      |------------------- HTTP GET / ------------------>|   (encrypted)
      |<------------------ HTTP 200 OK + HTML -----------|   (encrypted)
      |                                                  |
```

Layer view:  HTTP (application) -> TLS (security) -> TCP (transport) -> IP (network) -> Ethernet/Wi-Fi (link).

### Q24. Compare TCP and UDP. Explain the TCP three-way handshake and choose a transport for file transfer and live voice traffic, with reasons.

#### TCP

**Definition:** Connection-oriented, reliable, ordered delivery with flow and congestion control.
**Example:** A phone call - you first connect, and you confirm the other person heard you.

#### UDP (User Datagram Protocol)

**Definition:** Connectionless, fast, "fire and forget" delivery - no handshake, no acknowledgement, no retransmission.
**Example:** Announcements over a loudspeaker - spoken once; if someone misses a word, it is not repeated.

```text
Comparison:
   Feature            | TCP                        | UDP
   -------------------+----------------------------+---------------------------
   Connection         | Yes (3-way handshake)      | No
   Reliability        | Guaranteed, retransmits    | No guarantee
   Order              | In order                   | May arrive out of order
   Speed / overhead   | Slower, 20-byte header     | Faster, 8-byte header
   Flow/congestion    | Yes                        | No
   Used by            | HTTP/HTTPS, FTP, SMTP, SSH | DNS, VoIP, video calls,
                      |                            | online games, streaming
```

#### TCP three-way handshake

**Definition:** The 3-message exchange TCP uses to open a connection, where both sides agree on starting sequence numbers.
**Example:** "Hello, can you hear me?" - "Yes, I can hear you, can you hear me?" - "Yes." Now the conversation begins.

```text
     Client                              Server
       |------ SYN (seq = x) ------------->|   1. client asks to connect
       |<----- SYN-ACK (seq = y,           |   2. server agrees and
       |         ack = x + 1) -------------|      sends its own seq
       |------ ACK (ack = y + 1) --------->|   3. client confirms
       |        connection ESTABLISHED     |
```

(Closing uses a 4-way exchange: FIN, ACK, FIN, ACK.)

Choice of transport: File transfer -> TCP. Every byte must arrive and in order; one missing byte corrupts the file (a PDF or a .zip will not open). Delay of a few ms is acceptable.

Live voice (VoIP, WhatsApp/Zoom calls) -> UDP. Speed matters more than perfection. A retransmitted packet would arrive too late to be useful and cause lag; losing a few milliseconds of audio is barely noticed. (Apps add their own light checks on top, e.g. RTP.)

##### Q24 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 24.1** -- Why do we need TCP in practical situations? When I deploy a product on a server, what is the role of TCP? Connect with a real-life example.

#### Why TCP is needed

**Definition:** The internet itself (IP) only TRIES to deliver packets - they can be lost, duplicated, or arrive out of order. TCP sits on top and guarantees that the data arrives completely, correctly, and in the same order it was sent.
**Simple:** IP is like a normal post; TCP turns it into a registered courier with tracking and a signed receipt.
**Example:** Sending a 50-page document by courier in 50 separate envelopes. TCP numbers every envelope, the receiver signs for each one, missing envelopes are re-sent, and the pages are arranged in order before you read them.

#### Role of TCP when you deploy a product on a server

Suppose you deploy a food-ordering web app (FastAPI / Django / Node) on a
cloud server. TCP is working at EVERY step, even though you never write
"TCP" in your code:

```text
   Customer's phone
        |  1. DNS gives the server IP
        |  2. TCP 3-way handshake to port 443  (SYN, SYN-ACK, ACK)
        v
   Load balancer / Nginx  :443   (HTTPS = HTTP + TLS over TCP)
        |  TCP connection
        v
   Your app (Gunicorn / Uvicorn)  :8000
        |  TCP connection            |  TCP connection
        v                            v
   PostgreSQL / MySQL  :5432/3306    Redis cache  :6379
```

Every arrow above is a TCP connection.

What TCP does for your product:
```text
   TCP job               | What it means                    | Real-life effect for your users
   ----------------------+----------------------------------+---------------------------------
   1. Connection setup   | 3-way handshake before data      | Server knows a real client is
                         | flows                            | connected before sending data
   2. Ports              | One server runs many services:   | Website, database, and cache
      (multiplexing)     | 443 web, 5432 DB, 6379 Redis, 22 | live on one machine without
                         | SSH                              | mixing traffic
   3. Reliability        | Lost packets are detected (ACKs) | A customer on weak 4G in a train
                         | and re-sent automatically        | still gets the full order page
   4. Ordering           | Pieces are re-assembled in the   | The JSON response / HTML page is
                         | right order using sequence       | never jumbled
                         | numbers                          |
   5. Error checking     | Checksum on every segment        | Corrupted data is dropped and
                         |                                  | re-sent, not shown to users
   6. Flow control       | Sender slows down if the receiver| A slow old phone is not flooded
                         | is slow (receive window)         | with data it can't process
   7. Congestion control | Slows down when the network is   | During a sale rush, the network
                         | busy, speeds up when free        | does not collapse
   8. Clean close        | FIN / ACK closes the connection  | Server frees memory and sockets
                         | properly                         | for the next users
```

Without TCP your app would have to do all of this itself: number every
packet, detect losses, re-send, re-order, and slow down when the network
is busy.

#### Developer tasks that are actually "TCP tasks"

- Opening ports: cloud firewall / security group must allow TCP 443 (and 80); SSH on TCP 22; database port NOT open to the public.
- Binding the app: uvicorn main:app --host 0.0.0.0 --port 8000 -> the app LISTENS for TCP connections on port 8000.
- Health checks: the load balancer opens a TCP connection to port 8000 every few seconds; if it fails, traffic goes to another server.
- Connection pooling: the app keeps a few TCP connections to the database open and reuses them, instead of doing a new handshake for every query (faster).
- Keep-alive: one TCP connection carries many HTTP requests (HTTP/1.1 keep-alive, HTTP/2), saving repeated handshakes.
- Timeouts: set connect/read timeouts so a dead client or slow service does not hold a connection forever.
- Checking what is listening on your server:
**Windows:** netstat -ano | findstr LISTENING
**Linux:** ss -tlnp
**Test:** curl -v https://your-site.com  (shows "Connected to ...")

Python - a mini "product server" over TCP (runs on one machine):

import socket, threading, json, hashlib

HOST, PORT = "127.0.0.1", 8000
ready = threading.Event()

def server():                                   # your deployed product with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:  # TCP s.bind((HOST, PORT))                    # claim port 8000 s.listen()                              # wait for customers ready.set() conn, addr = s.accept()                 # handshake completed with conn: data = b"" while not data.endswith(b"\n"): data += conn.recv(4096)         # arrives in pieces, in order order = json.loads(data) reply = {"status": "CONFIRMED", "items": len(order["items"]), "checksum": hashlib.sha256(data).hexdigest()[:12]} conn.sendall(json.dumps(reply).encode() + b"\n")

t = threading.Thread(target=server)
t.start()
ready.wait()

order = {"order_id": 101, "items": [f"item-{i}" for i in range(50_000)]}
payload = json.dumps(order).encode() + b"\n"    # ~689 KB

with socket.create_connection((HOST, PORT)) as c:   # SYN, SYN-ACK, ACK c.sendall(payload)                          # TCP splits into segments resp = b"" while not resp.endswith(b"\n"): resp += c.recv(4096)
t.join()

print(hashlib.sha256(payload).hexdigest()[:12])   # d1aedf6e03bc
print(resp.decode().strip())
# {"status": "CONFIRMED", "items": 50000, "checksum": "d1aedf6e03bc"}

Result: about 689 KB was sent in many small pieces, yet the server
received every byte in order - the checksums on both sides match. That
guarantee is exactly what TCP gives your product. (In real apps, FastAPI /
Django / requests do this socket work for you.)

#### When TCP is NOT used (frequently asked)

Live calls, games, DNS, DHCP, time sync, HTTP/3, VPNs and more use UDP
instead - see FAQ 24.2 below for each case, what is used, and why.

Interview one-liner: "When I deploy a product, every request from the
user's browser to the load balancer, from the app to the database, and to
the cache travels over TCP. TCP gives reliable, ordered, error-checked
delivery with flow and congestion control, and ports let many services
share one server - so my application code only deals with requests and
responses, not lost or jumbled packets."

**FAQ 24.2** -- When is TCP NOT used? In those cases, what is used instead, and why is TCP not suitable for that particular thing?

#### First - what TCP's guarantees COST

**Definition:** TCP's reliability is not free. Every guarantee adds waiting time or limits, and some applications cannot afford them.
**Simple:** TCP is safe but slow to start and waits for lost data; some apps prefer "fast and fresh" over "complete and perfect".
**Example:** A registered courier (TCP) is safe but needs signatures at every step; a live cricket commentary on radio (UDP) just keeps talking - if you miss one ball, the next ball matters more than repeating the old one.

```text
   TCP drawback             | What it means                        | Who suffers
   -------------------------+--------------------------------------+--------------------------
   1. Handshake delay       | 3-way handshake (+ TLS) before ANY   | Tiny one-shot requests
                            | data -> extra round trips            | (DNS), mobile users
   2. Retransmission delay  | A lost packet is re-sent; it arrives | Live voice, video, games
                            | too late to be useful in real time   |
   3. Head-of-line blocking | One lost packet makes ALL later data | Calls, games, web pages
                            | wait, even if it already arrived     | with many files
   4. One-to-one only       | Cannot broadcast or multicast        | DHCP, IPTV, discovery
   5. Connection state      | Server keeps memory for every        | Millions of IoT devices,
                            | connection                           | very busy DNS servers
   6. Built into the OS     | Hard to change / improve quickly     | Google, Facebook (-> QUIC)
```

#### UDP (what is used instead)

**Definition:** A connectionless protocol that just sends each message (datagram) - no handshake, no ACK, no retransmission, no ordering. The application adds only the checks it really needs.
**Simple:** UDP = send and forget; fast, light, and the app decides what to do about losses.

```text
Case-by-case:
   Case                    | Used instead        | Why NOT TCP for this
   ------------------------+---------------------+------------------------------------------
   Voice / video calls     | UDP + RTP / WebRTC  | A re-sent piece of voice arrives too late
   (WhatsApp, Zoom, Meet)  |                     | -> lag and robotic sound. Better to skip a
                           |                     | few ms of audio than to pause the call.
   Online games            | UDP (game-specific  | Only the LATEST player position matters.
   (PUBG/BGMI, Free Fire)  | protocols)          | Waiting for an old position (TCP retry)
                           |                     | causes lag; the next update replaces it.
   Live sports / IPTV      | UDP / multicast,    | Live must stay live; TCP cannot multicast
   broadcast               | RTP                 | one stream to thousands of viewers at once.
   DNS lookup              | UDP port 53         | One tiny question + one tiny answer. A TCP
   (name -> IP)            |                     | handshake would double or triple the time.
                           |                     | (DNS switches to TCP for large replies or
                           |                     | zone transfers.)
   DHCP (getting an IP     | UDP ports 67 / 68   | The device has NO IP address yet, and must
   address on Wi-Fi)       | (broadcast)         | shout "anyone give me an IP?" to everyone.
                           |                     | TCP needs both IPs and cannot broadcast.
   NTP (clock sync)        | UDP port 123        | A time value re-sent later would already be
                           |                     | wrong; small and frequent messages.
   Network monitoring      | UDP (SNMP 161,      | Thousands of small status messages; losing
   / logs                  | syslog 514)         | one is fine; must not overload devices.
   IoT sensors             | UDP + CoAP /        | Tiny battery devices can't keep TCP
   (smart meters, sensors) | MQTT-SN             | connections open; one reading lost is OK.
   HTTP/3 (YouTube, Google,| QUIC (on UDP)       | TCP + TLS needs extra round trips; one lost
   Instagram)              |                     | packet blocks all files (head-of-line);
                           |                     | QUIC adds reliability per stream, faster
                           |                     | setup, survives Wi-Fi -> 4G switching.
   VPN tunnels             | UDP (WireGuard,     | The traffic inside is often already TCP;
   (WireGuard, OpenVPN)    | OpenVPN UDP mode)   | TCP inside TCP causes double retransmits
                           |                     | and big slowdowns ("TCP meltdown").
   Video on demand         | Mostly TCP (or      | NOT live - a few seconds of buffering is
   (Netflix, YouTube)      | QUIC)               | fine, and every frame must be correct.
                           |                     | (So this one usually DOES use TCP/QUIC.)
```

Real-life comparison:
TCP = registered post   : safe, tracked, re-sent if lost - for documents, payments, file downloads, emails, web pages.
UDP = live announcement : fast, no confirmation - for calls, games, live TV, DNS, time sync.

Python - UDP has no connect / listen / accept and no delivery guarantee:

import socket, json

server = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)   # UDP
server.bind(("127.0.0.1", 9000))                             # no listen()

client = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
for frame in range(1, 4):                                    # game updates update = {"player": "P1", "x": 10 * frame, "y": 5, "frame": frame} client.sendto(json.dumps(update).encode(), ("127.0.0.1", 9000))

for _ in range(3): data, addr = server.recvfrom(1024)                       # one message each print(data.decode())
# {"player": "P1", "x": 10, "y": 5, "frame": 1}
# {"player": "P1", "x": 20, "y": 5, "frame": 2}
# {"player": "P1", "x": 30, "y": 5, "frame": 3}

client.sendto(b"hello?", ("127.0.0.1", 9999))   # nobody listening here
# No error! UDP does not know or care whether anyone received it.

(On the same machine nothing is lost. On a real network, if frame 2 is
lost, the game simply uses frame 3 - the newest position - instead of
waiting.)

How UDP apps handle problems themselves (frequently asked):
- Sequence numbers to drop old / duplicate packets (RTP, games)
- Re-send only what really matters (e.g. "player died" event, not every position)
- Jitter buffer in calls to smooth small delays
- Error concealment - fill a missing audio gap with a guess
- QUIC adds full reliability + encryption on top of UDP

Interview one-liner: "TCP is not used where waiting is worse than losing
a little data, or where TCP simply cannot work: live calls, games, and
live streaming use UDP because a late packet is useless; DNS and NTP use
UDP because they are tiny one-shot messages; DHCP uses UDP because it
needs broadcast before the device has an IP; and HTTP/3 uses QUIC over
UDP to avoid TCP's handshake and head-of-line blocking delays."

### Q25. Divide 192.168.10.0/24 into four equal subnets. Give the subnet mask, network address, usable host range, and broadcast address for each.

#### Subnetting

**Definition:** Dividing one big network into smaller networks by borrowing bits from the host part of the IP address.
**Example:** A college splits one network into separate subnets for CSE, ECE, admin, and library, so traffic and security are managed separately.

#### Subnet mask

**Definition:** A 32-bit number that tells which part of an IP address is the network part and which is the host part.

#### Network address / Broadcast address

**Definition:** Network address = first address of a subnet (identifies the subnet, not given to a host). Broadcast address = last address (sends to all hosts in that subnet). Everything in between is usable for hosts.

Calculation: Need 4 subnets -> borrow 2 bits (2^2 = 4). New prefix = /24 + 2 = /26 Subnet mask = 255.255.255.192   (last octet 11000000 = 192) Block size = 256 - 192 = 64 addresses per subnet Usable hosts per subnet = 2^6 - 2 = 62

```text
   Subnet | Network address  | Usable host range               | Broadcast
   -------+------------------+---------------------------------+----------------
   1      | 192.168.10.0/26  | 192.168.10.1   - 192.168.10.62  | 192.168.10.63
   2      | 192.168.10.64/26 | 192.168.10.65  - 192.168.10.126 | 192.168.10.127
   3      | 192.168.10.128/26| 192.168.10.129 - 192.168.10.190 | 192.168.10.191
   4      | 192.168.10.192/26| 192.168.10.193 - 192.168.10.254 | 192.168.10.255
```

All four use mask 255.255.255.192.
Quick trick: network addresses go up in steps of the block size (0, 64,
128, 192); broadcast = next network address - 1.

### Q26. Explain SQL injection in the context of a login form. Show how a parameterized query handles user input safely and explain why string concatenation is risky.

#### SQL injection

**Definition:** An attack where a user types SQL code into an input field, and the application mixes it into its query, so the attacker changes what the query does.
**Example:** Writing "and also give me the locker key" on a bank form, and the clerk blindly follows everything written on it.

Vulnerable login (string concatenation):

username = request.form["username"]
password = request.form["password"]
query = "SELECT * FROM users WHERE username = '" + username + \ "' AND password = '" + password + "'"
cursor.execute(query)

Attacker enters:  username = admin' --      password = anything
Final query: SELECT * FROM users WHERE username = 'admin' --' AND password = '...'
"--" starts a comment, so the password check is removed -> attacker logs
in as admin without a password.
Another input:  ' OR '1'='1   -> WHERE ... = '' OR '1'='1'  -> always true.
Worse inputs can read all tables or run  '; DROP TABLE users; --

Why string concatenation is risky: The database receives ONE string and cannot tell which part is the developer's SQL and which part is the user's data. Quotes and keywords typed by the user become part of the command.

#### Parameterized query (prepared statement)

**Definition:** The SQL is sent with placeholders, and user input is sent separately as values. The database always treats the values as data, never as SQL code.
**Example:** A form with fixed boxes - whatever you write inside the "Name" box is only ever read as a name.

query = "SELECT id, password_hash FROM users WHERE username = %s"
cursor.execute(query, (username,))
row = cursor.fetchone()
if row and bcrypt.checkpw(password.encode(), row[1]): login_success()

Now  admin' --  is searched as a literal username "admin' --", which does
not exist -> login fails. (Java: PreparedStatement with ?; also ORMs like
SQLAlchemy/Django ORM parameterize automatically.)

Other defences: input validation, least-privilege DB user (no DROP rights),
hashed passwords, generic error messages, and a Web Application Firewall.

##### Q26 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 26.1** -- SQL injection is not only through a login password. In what other ways can it be injected (curl, URL, headers, etc.)? Why does it happen?

#### The real cause (say this first)

**Definition:** SQL injection happens whenever USER-SUPPLIED text is mixed directly into an SQL query as code. The login password box is just ONE place the text comes from - ANY input the server puts into a query is a possible entry point.
**Simple:** The danger is not the password field; it is building SQL by joining strings. Any value the attacker controls can carry the attack.
**Example:** A thief does not care which door you forgot to lock - front, back, or window. Every unlocked input is a way in.

#### Key idea: the browser form is optional

A login FORM is only a convenient front end. Behind it, the browser sends
an HTTP request. An attacker skips the form and sends the raw request
directly with tools like curl, Postman, or a script - so "there is no
password field on screen" does not protect you.

#### Different places injection can enter (attack surface):

```text
   Entry point              | Example of the malicious value           | Note
   -------------------------+------------------------------------------+-------------------------
   URL / query parameter    | /product?id=5 OR 1=1                      | GET requests; very common
   (GET)                    | /search?q=' UNION SELECT ... --          |
   Form field (POST)        | username = admin' --                     | The classic login case
   Search / filter box      | name LIKE '%'; DROP TABLE users; --%'    | Any field put into a query
   Sorting / pagination     | ?sort=price; <injection>                 | ORDER BY columns are often
                            |                                          | not parameterizable
   HTTP header              | User-Agent, Referer logged into a table  | Headers are user-controlled
                            | with ' OR '1'='1                         |
   Cookie value             | session=abc' OR '1'='1                   | Cookies are editable by the
                            |                                          | client
   JSON / API body          | {"email": "x' OR '1'='1"}                | REST / mobile-app APIs
   File upload metadata     | file name or EXIF put into a query       | Indirect input
   Second-order / stored    | Saved during signup, runs later when a   | Hard to spot - input is
                            | report query uses the stored value       | trusted because "it is in
                            |                                          | our own DB"
   HTTP Host / X-Forwarded  | Proxy headers logged into SQL            | Easy to forge
```

#### Why it happens (root causes)

1. String concatenation to build SQL (the main cause).
2. Trusting ANY input: headers, cookies, and stored values are user data too, not just visible form fields.
3. Dynamic parts that placeholders can't bind (table/column names in ORDER BY) handled by string-building.
4. Over-privileged DB account (can DROP/UPDATE everything).
5. Detailed error messages that reveal table and column names.

#### The attacker does not need the browser - curl examples

(Shown for defensive understanding. All against your OWN test app.)

# GET parameter in the URL
curl "https://site.com/product?id=5 OR 1=1"

# POST form - no on-screen form needed
curl -X POST https://site.com/login \ --data-urlencode "username=admin' --" \ --data-urlencode "password=anything"

# Injecting through a header that the server logs into a table
curl https://site.com/ -H "User-Agent: ' OR '1'='1"

# Injecting through a cookie
curl https://site.com/account -H "Cookie: user=admin' --"

# JSON API body
curl -X POST https://site.com/api/login \ -H "Content-Type: application/json" \ -d '{"email":"x'"'"' OR '"'"'1'"'"'='"'"'1","password":"z"}'

Python - injection through a SEARCH parameter (not a password):

import sqlite3
db = sqlite3.connect(":memory:")
db.executescript(''' CREATE TABLE products (id, name, price); INSERT INTO products VALUES (1,'Pen',10),(2,'Book',50); CREATE TABLE users (id, username, password, is_admin); INSERT INTO users VALUES (2,'admin','topsecret',1);
''')

def search_vulnerable(q):                     # /search?q=... sql = "SELECT id, name, price FROM products WHERE name LIKE '%" + q + "%'" return db.execute(sql).fetchall()

print(search_vulnerable("Book"))              # [(2, 'Book', 50)]

attack = "zzz' UNION SELECT id, username || '/' || password, is_admin " \ "FROM users --"
print(search_vulnerable(attack))
# [(2, 'admin/topsecret', 1)]   <- stole the admin password via a SEARCH box!

def search_safe(q):                           # parameterized - safe return db.execute( "SELECT id, name, price FROM products WHERE name LIKE ?", ('%' + q + '%',)).fetchall()
print(search_safe(attack))                    # []  -> treated as plain text

#### Types of SQL injection (frequently asked)

```text
   Type            | How it works                         | Example clue
   ----------------+--------------------------------------+-----------------------
   In-band / UNION | Data comes back in the page via      | ' UNION SELECT ... --
                   | UNION or error                       |
   Error-based     | Error messages leak table/column     | reads the DB error text
                   | names                                |
   Boolean blind   | No data shown; attacker asks         | ' AND 1=1 -- vs
                   | true/false and watches the page      | ' AND 1=2 --
   Time-based blind| No output; uses a delay to confirm   | '; WAITFOR DELAY
                   |                                      | '0:0:5' -- or SLEEP(5)
   Second-order    | Malicious input stored now, executes | saved in signup, fires
                   | in a later query                     | in an admin report
```

#### Why parameterized queries stop ALL of these

The query structure is sent to the database FIRST with placeholders (?,
%s, :name). The user value is sent SEPARATELY as data and can never become
part of the SQL command - quotes, UNION, --, ; are all just text. This
works no matter where the value came from: form, URL, header, cookie, or
JSON.

For parts you truly cannot bind (ORDER BY column, table name): never
concatenate the raw value - check it against an ALLOW-LIST: allowed = {"price", "name", "id"} col = sort if sort in allowed else "id"      # reject anything else

Defence checklist (recap + extra):
1. Parameterized queries / prepared statements EVERYWHERE (main fix).
2. Use an ORM (SQLAlchemy, Django ORM) - it parameterizes by default.
3. Validate and allow-list inputs (types, ranges, sort columns).
4. Least-privilege DB user (app cannot DROP tables or read other DBs).
5. Generic error messages (never show raw SQL errors to users).
6. Web Application Firewall (WAF) as an extra layer, not the only one.
7. Treat headers, cookies, and stored data as untrusted too.

Interview one-liner: "SQL injection is not about the password field - it
happens anywhere user input is concatenated into SQL. The input can arrive
through URL parameters, POST bodies, search boxes, HTTP headers, cookies,
or JSON APIs, and attackers send these directly with curl or Postman
without using the form at all. The single real fix is parameterized
queries, backed by input allow-listing and a least-privilege DB user."

### Q27. Differentiate encryption, hashing, and digital signatures. Give one use case for each and explain why passwords should be stored with a salted password-hashing algorithm.

#### Encryption

**Definition:** Converting readable data into unreadable form using a key, so only someone with the right key can convert it back (two-way / reversible). Symmetric = same key (AES). Asymmetric = public/private key pair (RSA).
**Use case:** HTTPS encrypts your card details between browser and bank; WhatsApp end-to-end encrypted chats.

#### Hashing

**Definition:** Converting data of any size into a fixed-size value ("fingerprint") with a one-way function - it cannot be reversed, and a tiny change in input gives a totally different hash. (SHA-256)
**Use case:** Checking a downloaded file is not corrupted or tampered by comparing its SHA-256 hash with the one on the website.

#### Digital signature

**Definition:** A hash of a message encrypted with the sender's PRIVATE key. Anyone can verify it with the sender's PUBLIC key. It proves who sent it (authentication), that it was not changed (integrity), and the sender cannot deny it (non-repudiation).
**Use case:** Digitally signed income-tax returns / e-documents, software updates signed by the vendor, SSL certificates.

- Encryption: Asha encrypts the PDF using Ravi’s public key. Ravi uses his private key to read it.
- Digital signature: Asha signs the PDF using her own private key. Ravi uses Asha’s public key to verify it. If someone edits the PDF afterward, verification fails. The signature itself leaves the PDF readable.
- Both: Asha signs the PDF and then encrypts it. Ravi decrypts it and verifies the signature.
Easy way to remember: Think about whose key matters. For encryption, think recipient. For a signature, think sender.

```text
Comparison:
   Feature       | Encryption          | Hashing             | Digital signature
   --------------+---------------------+---------------------+-------------------
   Goal          | Confidentiality     | Integrity           | Authenticity +
                 |                     |                     | integrity
   Reversible?   | Yes (with key)      | No                  | Verified, not
                 |                     |                     | decrypted to data
   Key           | Secret / public key | No key              | Private signs,
                 |                     |                     | public verifies
   Example       | AES, RSA            | SHA-256             | RSA / ECDSA sign
```

Why store passwords with a SALTED password-hashing algorithm:
#### Salt

**Definition:** A random value, unique for each user, added to the password before hashing and stored next to the hash.
**Example:** Two users both choose "password123" - with different salts their stored hashes are completely different.

Reasons:
1. Never store plain text or encrypted passwords - if the DB leaks or the key leaks, every password is exposed. A hash cannot be reversed.
2. Without a salt, the same password gives the same hash, so attackers use precomputed "rainbow tables" and crack millions at once. A unique salt makes precomputed tables useless and hides users with equal passwords.
3. Use a SLOW password-hashing algorithm (bcrypt, scrypt, Argon2, PBKDF2), not a fast one like MD5/SHA-256. Being deliberately slow (work factor) makes brute-force guessing of billions of passwords impractical.

import bcrypt
hashed = bcrypt.hashpw(b"MyPass@123", bcrypt.gensalt(rounds=12))  # store
bcrypt.checkpw(b"MyPass@123", hashed)   # True at login

##### Q27 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 27.1** -- What is the difference between encryption and a digital signature, and how do they work differently? (tabular)

#### The two goals (say this first)

**Encryption:** hides the message so only the right person can READ it.                         -> CONFIDENTIALITY
**Digital signature:** proves WHO sent the message and that it was NOT changed.                    -> AUTHENTICITY + INTEGRITY
**Simple:** Encryption = locking the content. Signature = sealing it with your personal stamp so everyone knows it is really from you and untouched.
Example: Encryption = a sealed envelope nobody else can open. Signature  = your handwritten signature + a tamper-proof wax seal on the letter.

#### How each works (both use a public/private key PAIR, but opposite ways)

Remember: a key pair has a PUBLIC key (shared with everyone) and a PRIVATE
key (kept secret). What one key locks, only the OTHER key unlocks.

Encryption (confidentiality) - use the RECEIVER's keys:
**Sender:** encrypt the message with the RECEIVER's PUBLIC key.
**Receiver:** decrypt it with their own PRIVATE key.
-> Only the receiver can read it (only they have that private key).

message --[receiver's PUBLIC key]--> cipher --[receiver's PRIVATE key]--> message

Digital signature (authenticity) - use the SENDER's keys:
**Sender:** hash the message, then encrypt the hash with the SENDER's PRIVATE key -> this encrypted hash IS the signature.
**Receiver:** decrypt the signature with the SENDER's PUBLIC key to get the hash, hash the message themselves, and compare the two.
-> If they match: it really came from the sender (only they have that private key) and nothing was changed.

message -> hash --[sender's PRIVATE key]--> signature
**verify:** signature --[sender's PUBLIC key]--> hash  ==  hash(message) ?

```text
Encryption vs Digital signature:
   Point              | Encryption                      | Digital signature
   -------------------+---------------------------------+-----------------------------
   Main goal          | Confidentiality (hide data)     | Authenticity + integrity
                      |                                 | (prove sender + no change)
   Question it answers| "Can an outsider READ this?"    | "Is this REALLY from them,
                      |                                 | and unchanged?"
   Key used to create | Receiver's PUBLIC key           | Sender's PRIVATE key
   Key used to open / | Receiver's PRIVATE key          | Sender's PUBLIC key
   verify             |                                 |
   Who can create it  | Anyone (public key is shared)   | Only the owner of the
                      |                                 | private key
   Who can open/verify| Only the receiver               | Anyone with the public key
   Uses hashing?      | No                              | Yes (signs the hash)
   Hides the message? | Yes                             | No - message stays readable
   Protects against   | Eavesdropping / reading         | Forgery + tampering;
                      |                                 | gives non-repudiation
   Non-repudiation    | No                              | Yes (sender cannot deny it)
   Real-life example  | Sealed envelope; HTTPS encrypts | Your signature + wax seal;
                      | your card details               | signed PDF, software update
```

#### Often used TOGETHER (frequently asked)

Real systems do BOTH: sign first (prove it is you), then encrypt (hide it).
HTTPS does this - the certificate's digital signature proves the website is
genuine, and encryption then hides your data.
**Sender:** sign with sender's private key, then encrypt with receiver's public key.
**Receiver:** decrypt with their private key, then verify with sender's public key.

Analogy to lock it in memory:
**Encryption:** lock the box with the RECEIVER's lock - only they have the key to open it.
**Signature:** stamp the box with YOUR seal - anyone can check the seal, but only you could have made it.

Interview one-liner: "Encryption protects confidentiality - the sender
uses the receiver's public key, and only the receiver's private key can
decrypt it. A digital signature protects authenticity and integrity - the
sender encrypts the message's hash with their own private key, and anyone
can verify it with the sender's public key. Encryption hides the message;
a signature proves who sent it and that it was not changed, and the two
are often used together, as in HTTPS."
