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

- **Q26a.** Define cryptography and explain its main goals.

- **Q27.** Differentiate encryption, hashing, and digital signatures. Give one use case for each and explain why passwords should be stored with a salted password-hashing algorithm.
  - **FAQ 27.1** -- What is the difference between encryption and a digital signature, and how do they work differently? (tabular)

- **Q28.** Explain the OSI model and the TCP/IP model, layer by layer. How do routers and switches move a packet from source to destination, and where does IPv6 fit in?

- **Q29.** Explain the CIA triad and common network/web attacks - sniffing, spoofing, man-in-the-middle, DoS/DDoS, XSS, and CSRF. How do firewalls, IDS/IPS, VPNs, and proxies defend against them?

- **Q30.** Explain Wi-Fi security standards (WEP, WPA, WPA2, WPA3) and common wireless network risks. Then explain multi-factor authentication and the difference between DAC and RBAC access control models.

- **Q31.** Explain Public Key Infrastructure (PKI) and certificates in the TLS handshake. Compare TLS with IPsec/VPN tunneling and Kerberos as security protocols.

- **Q32.** What is the transport layer, and what does it do? What are the two main transport-layer protocols, and how do they work?

- **Q33.** What is the OSI model, and how does a HolidayLandmark request travel from Layer 7 down to Layer 1 on the sender, then from Layer 1 up to Layer 7 on the receiver? How can you observe each layer in practice?

- **Q34.** Why do you add an HTTPS (TCP port 443) inbound rule to an AWS EC2 security group when hosting HolidayLandmark, and what does Apache do after AWS allows the connection?
  - **FAQ 34.1** -- When should you block or restrict incoming TCP traffic in an AWS EC2 security group?
  - **FAQ 34.2** -- Should TCP 443 always stay open for a public website like HolidayLandmark?

- **Q35.** Why does one server with a single IP address use multiple ports? What does each common port do, where do you configure it, and how can you test it?
  - **FAQ 35.1** -- When Chrome opens `http://holidaylandmark.com`, how does Apache's `Listen 80` directive allow it to receive the TCP connection? How does the OS use destination port 80 to deliver it to Apache's listening socket? And once Apache has the request, how does it use `ServerName` and `DocumentRoot` to pick the right site and files?
  - **FAQ 35.2** -- How does `Require all granted` allow requests from any client to pass Apache's authorization check?
  - **FAQ 35.3** -- Why do we use `AllowOverride All` in Apache for Laravel's `public` folder? How do the rules in `public/.htaccess` send a request for `/my-bookings` to `public/index.php`?
  - **FAQ 35.4** -- What are the common Apache `Require` rules used inside a `<Directory>` block (`Require all granted`, `Require all denied`, `Require ip`, and `Require valid-user`), what does each rule allow or deny, and when should you use each one?
  - **FAQ 35.5** -- How can you use Apache's `<FilesMatch>` to block browser access to sensitive files such as `.env`, `.sql` backups, and `.log` files? How can you use `<FilesMatch>` to set browser cache rules for static CSS, JavaScript, and image files?
  - **FAQ 35.6** -- Why does Chrome use port 443 while Laravel uses port 3306? What does `bind-address = 127.0.0.1` do?
  - **FAQ 35.7** -- What five rules can go in HolidayLandmark's `public/.htaccess`, and when would you use each one?
  - **FAQ 35.8** -- What do Apache's `ProxyPass` and `ProxyPassReverse` directives do, and can you use them to put two apps on different ports behind the same port-443 Apache?

- **Q36.** What is network security, and what is the CIA triad? Explain confidentiality, integrity, and availability with a HolidayLandmark example for each.

- **Q37.** Explain common network threats and attacks - sniffing, spoofing, man-in-the-middle, DoS, and DDoS - with a HolidayLandmark example and a safe command to observe or check each one.

- **Q38.** Explain how firewalls, IDS, IPS, VPNs, and reverse proxies defend a network, with a real-life analogy and a HolidayLandmark example for each.

- **Q39.** Compare symmetric encryption, asymmetric encryption, and hashing - how does each work, with a practical example and a parcel analogy for each?
  - **FAQ 39.1** -- How do symmetric and asymmetric keys both fit into a single HTTPS/TLS connection? What are the key properties of hashing, and which hashing algorithms should you use for checksums versus passwords?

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

#### Practical example - opening https://holidaylandmark.com/my-bookings

When you open `https://holidaylandmark.com/my-bookings`, Chrome uses DNS to find the server's IP address, IP to route packets, TCP to connect to port 443, TLS to secure the connection, and HTTP to request `/my-bookings`. Assume Chrome is opening a NEW connection using HTTP/1.1 over TCP (nothing cached).

```text
Step      | What it does                              | HolidayLandmark example
----------+--------------------------------------------+--------------------------------------------------
1. DNS    | Resolves the hostname to an IP address.     | Look up holidaylandmark.com. DNS only needs
          |                                              | the hostname.
2. IP     | Routes packets toward the destination IP    | The OS puts the resolved address into the
          | address.                                    | outgoing IP packets. IP carries the TCP
          |                                              | handshake and the later TLS traffic.
3. TCP    | Establishes a reliable connection to the     | Chrome connects to port 443, the default port
          | destination IP and port.                     | for HTTPS. If Apache handles HTTPS directly,
          |                                              | the server's OS delivers the connection to
          |                                              | Apache's listening socket.
4. TLS    | Verifies the server's identity and encrypts  | Chrome sends holidaylandmark.com via SNI,
          | the connection.                              | which helps Apache select the certificate,
          |                                              | and checks the certificate is valid for that
          |                                              | hostname.
5. HTTP   | Sends the request and receives the response  | Chrome sends `GET /my-bookings` with
          | over TLS.                                    | `Host: holidaylandmark.com`. Apache can pass
          |                                              | the request to Laravel, which handles the
          |                                              | route and checks the login session.
```

**Coding example (Python)** - the same request, using only the standard library, showing exactly where each step happens:

```python
import socket
import ssl

host = "holidaylandmark.com"
port = 443
path = "/my-bookings"

# 1. DNS. Resolve the hostname and choose the first address returned.
family, sock_type, protocol, _, address = socket.getaddrinfo(
    host, port, type=socket.SOCK_STREAM
)[0]
print("DNS resolved to:", address[0])

with socket.socket(family, sock_type, protocol) as tcp:
    tcp.settimeout(10)

    # 2. IP. The OS routes packets to address[0].
    # 3. TCP. connect() establishes the connection to that IP on port 443.
    tcp.connect(address)
    print("TCP connected to:", address)

    # 4. TLS. Use the hostname for SNI and certificate verification.
    context = ssl.create_default_context()
    with context.wrap_socket(tcp, server_hostname=host) as https:
        print("TLS version:", https.version())

        # 5. HTTP. Send the method, path, and Host header inside TLS.
        request = (
            f"GET {path} HTTP/1.1\r\n"
            f"Host: {host}\r\n"
            "Connection: close\r\n"
            "\r\n"
        )
        https.sendall(request.encode("ascii"))

        # Read the first line of the HTTP response.
```

The hostname appears three times for three different jobs: DNS uses it to find an IP address, TLS uses it to select and verify the certificate, and HTTP uses it to identify the website. The path `/my-bookings` first appears only in the HTTP request. The script sends no Laravel session cookie, so if `/my-bookings` requires sign-in, you may see a response like `HTTP/1.1 302 Found` when Laravel redirects to login.

**Same table, with a courier/parcel analogy added:**

```text
Step      | What it does                | HolidayLandmark example        | Courier or parcel analogy
----------+------------------------------+---------------------------------+------------------------------------
1. DNS    | Finds the IP address for a   | Chrome looks up                 | You look up a company's street
          | hostname.                    | holidaylandmark.com.             | address using its name.
2. IP     | Routes packets toward the    | Routers forward packets         | The courier sends the parcel
          | destination IP address.      | toward the IP address Chrome    | through sorting hubs toward the
          |                               | found.                           | street address on its label.
3. TCP    | Connects to the destination   | Chrome connects to port 443,    | The courier checks in at
          | port and delivers data        | where Apache is listening in    | receiving desk 443, tracks each
          | reliably and in order.        | this example.                   | numbered box, and resends any
          |                               |                                  | missing box so the desk can
          |                               |                                  | assemble them in order.
4. TLS    | Verifies the server's         | Chrome checks the certificate   | You verify the recipient's ID
          | identity and encrypts the     | for holidaylandmark.com before  | and use a locked container that
          | connection.                   | sending the request.             | only the verified recipient can
          |                               |                                  | open.
5. HTTP   | Specifies what the browser    | Chrome sends                    | The note inside the parcel says
          | wants and carries the         | `GET /my-bookings`, and         | "Please send me my bookings,"
          | server's reply.               | Laravel handles that request.   | and the recipient sends back a
          |                               |                                  | reply.
```

**Pointwise, in plain words:**
- **DNS finds the IP address.** It looks up `holidaylandmark.com` to find the address Chrome should connect to.
- **IP routes the packets.** Routers use the destination IP address to forward packets toward the server.
- **TCP connects to port 443.** Chrome establishes a reliable connection to the HTTPS service at that IP address. If Apache handles HTTPS directly, it accepts the connection on port 443.
- **TLS secures the connection.** Chrome verifies the certificate for `holidaylandmark.com` and establishes encryption with the server.
- **HTTP requests the page.** Chrome sends `GET /my-bookings` through the encrypted connection. Laravel can then check your login session and return your bookings or redirect you to sign in.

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

### Q26a. Define cryptography and explain its main goals.

#### Cryptography

**Definition:** Cryptography is the science (and practice) of protecting information by transforming it into a form that unauthorized people cannot read or tamper with, using mathematical techniques, while allowing the intended parties to use it normally.
**Example:** Locking a letter inside a sealed, tamper-evident box before sending it by courier - a stranger who intercepts the box cannot read the letter or change it without being noticed, but the intended receiver can open it with the right key.

Cryptography is the umbrella term; **encryption**, **hashing**, and **digital signatures** (covered in detail in Q27) are the practical techniques built on top of it.

```text
Main goals of cryptography:
   Goal              | What it means                              | Achieved mainly by
   ------------------+---------------------------------------------+----------------------------
   Confidentiality    | Only authorized parties can read the data   | Encryption (symmetric /
                      |                                               | asymmetric)
   Integrity          | Data was not altered in transit or storage   | Hashing, HMAC
   Authentication     | Proves who the sender/origin really is       | Digital signatures,
                      |                                               | certificates
   Non-repudiation    | Sender cannot later deny having sent it      | Digital signatures
```

Broad categories:
- **Symmetric cryptography** - same secret key used to encrypt and decrypt (e.g. AES). Fast, used for bulk data.
- **Asymmetric cryptography** - a public/private key pair; what one key locks, only the other unlocks (e.g. RSA, ECC). Used for key exchange, digital signatures, certificates.
- **Hash functions** - one-way, fixed-size "fingerprint" of data (e.g. SHA-256). Used for integrity checks and password storage.

**Real-life tie-in:** Every time your browser opens an HTTPS site (Q23), cryptography is working underneath - TLS uses asymmetric cryptography to exchange a session key, symmetric cryptography (e.g. AES) to encrypt the actual traffic fast, and hashing to make sure no byte was changed in transit.

Interview one-liner: "Cryptography is the science of securing information through mathematical techniques so that only authorized parties can read or verify it. Its main goals are confidentiality, integrity, authentication, and non-repudiation, and these are delivered through encryption, hashing, and digital signatures."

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

### Q28. Explain the OSI model and the TCP/IP model, layer by layer. How do routers and switches move a packet from source to destination, and where does IPv6 fit in?

#### OSI model

**Definition:** A 7-layer reference model describing how data moves from one application, across a network, to another application - each layer has one job and talks only to the layer directly above/below it.
**Example:** A courier company split into 7 specialist departments - packing, addressing, routing, and delivery each handled by a different team, instead of one person doing everything.

```text
   Layer            | Job                                        | Example protocol/unit
   -------------------+---------------------------------------------+---------------------------
   7. Application    | What the user's app actually wants to say   | HTTP, DNS, SMTP (data)
   6. Presentation    | Formats/encrypts/compresses the data         | TLS, JPEG, ASCII (data)
   5. Session         | Opens/manages/closes a conversation          | Sessions, sockets (data)
   4. Transport       | End-to-end delivery, reliable or fast        | TCP, UDP (segment)
   3. Network         | Logical addressing and routing between      | IP, routers (packet)
                      | networks                                     |
   2. Data link       | Framing and addressing on one physical link  | Ethernet, Wi-Fi, switches
                      |                                               | (frame)
   1. Physical        | Raw bits over a wire/radio signal            | Cables, radio (bits)
```

#### TCP/IP model

**Definition:** A simpler, 4-layer model that groups OSI's 7 layers into 4 practical ones - this is the model the actual internet runs on.
**Simple:** OSI is the teaching diagram; TCP/IP is what's really implemented.

```text
   TCP/IP layer          | Combines OSI layers           | Example
   ------------------------+----------------------------------+---------------------------
   Application            | Application + Presentation +      | HTTP, DNS, TLS
                          | Session                            |
   Transport              | Transport                         | TCP, UDP
   Internet                | Network                           | IP, routing
   Network access/Link     | Data link + Physical               | Ethernet, Wi-Fi
```

**Why TCP/IP won out in practice:** it was simpler, already running on the real internet before OSI was finished as a standard, and vendors built working TCP/IP products while OSI was still being designed by committee - so the industry adopted what already worked.

#### How a router and a switch move a packet - MAC vs IP

**Definition:** A switch moves frames WITHIN one local network using MAC addresses (Layer 2); a router moves packets BETWEEN different networks using IP addresses (Layer 3), decrementing the hop count and picking the next hop each time.
**Example:** A switch is like an office receptionist directing visitors to the right room by name (MAC = the person's name, valid only inside this one building). A router is like the postal service moving the same parcel between different cities using the PIN code (IP = the address, valid across the whole country).

```text
   Step                                      | What happens
   --------------------------------------------+------------------------------------------------
   1. Host checks the destination IP           | Same subnet? -> send directly (switch handles it
                                                | using MAC addresses). Different subnet? -> send
                                                | to the default gateway (router).
   2. Switch (same LAN)                        | Looks up the destination MAC in its MAC address
                                                | table, forwards the frame out the matching port
                                                | only - does not look at IP addresses at all.
   3. Router (different networks)              | Looks up the destination IP in its routing table,
                                                | picks the best next hop, rewrites the frame's
                                                | MAC addresses for the next link, and forwards it.
   4. Repeat hop by hop                        | Each router along the path repeats step 3 until
                                                | the packet reaches the destination network, where
                                                | a switch delivers the final frame to the host.
```

**Static vs dynamic routing:** Static routes are entered manually by an admin and never change by themselves - simple and predictable, but doesn't adapt if a link fails. Dynamic routing uses a routing protocol (e.g. OSPF, BGP) so routers automatically learn and update routes as the network changes - more complex, but self-healing.

#### Where IPv6 fits in

**Definition:** IPv6 is the newer addressing scheme (128-bit addresses, e.g. `2001:0db8::1`) that replaces IPv4's 32-bit addresses (e.g. `192.168.10.5`), introduced because the world ran out of available IPv4 addresses.
**Example:** IPv4 is like a town that ran out of 4-digit house numbers as it grew; IPv6 is switching to a much longer numbering scheme so every single device on Earth can get its own unique address, with room to spare.
IPv6 still sits at the same OSI Layer 3 / TCP/IP Internet layer as IPv4 - it is a direct replacement for IP addressing, not a new layer.

Interview one-liner: "OSI is the 7-layer teaching model, TCP/IP is the
4-layer model the real internet runs on; a switch forwards frames inside
one network using MAC addresses, while a router forwards packets between
networks using IP addresses and a routing table, built either manually
(static) or learned automatically (dynamic) - and IPv6 is simply a newer,
much larger address space at that same IP layer, created because IPv4
addresses ran out."

### Q29. Explain the CIA triad and common network/web attacks - sniffing, spoofing, man-in-the-middle, DoS/DDoS, XSS, and CSRF. How do firewalls, IDS/IPS, VPNs, and proxies defend against them?

#### CIA triad

**Definition:** The three goals every security control is trying to protect - Confidentiality (only the right people can read data), Integrity (data isn't changed without authorization), and Availability (the system stays usable when needed).
**Example:** A bank locker: Confidentiality = only you can open it; Integrity = nobody can swap what's inside without your knowledge; Availability = the bank is open when you actually need to access it.

#### Common attacks

```text
   Attack                | Definition                                    | Example
   ------------------------+--------------------------------------------------+------------------------------------------
   Sniffing               | Passively capturing traffic on a network to    | Reading unencrypted Wi-Fi traffic at a
                          | read data in transit                           | cafe with a packet capture tool
   Spoofing               | Forging a source address/identity to          | Sending email that looks like it's from
                          | impersonate someone else                       | your bank (sender address faked)
   Man-in-the-middle (MITM)| Secretly sitting between two parties and      | Intercepting login traffic on an open
                          | reading/altering their traffic                 | Wi-Fi hotspot before it reaches HTTPS
   DoS / DDoS             | Flooding a system with traffic/requests so    | Thousands of fake requests overwhelm a
                          | real users can't use it (hits Availability)   | website until it goes down
   XSS (Cross-Site         | Injecting malicious script into a page so it  | A comment box that doesn't escape input
   Scripting)              | runs in OTHER users' browsers                  | lets an attacker steal other visitors'
                          |                                                 | session cookies
   CSRF (Cross-Site        | Tricking a logged-in user's browser into      | A hidden form on a malicious site submits
   Request Forgery)        | submitting a request they didn't intend        | "transfer money" using the victim's own
                          |                                                 | already-logged-in session
```

**XSS vs CSRF vs SQL injection (Q26), quickly told apart:** SQL injection attacks the DATABASE through unsafe input. XSS attacks OTHER USERS' BROWSERS by injecting script that the server stores/reflects back. CSRF attacks the SERVER by abusing a victim's already-authenticated session, without needing to inject anything into the page at all.

**Preventing XSS:** escape/encode all user input before rendering it in HTML, and use a Content-Security-Policy header.
**Preventing CSRF:** require a unique, unpredictable CSRF token on every state-changing request (form submit), and check the `SameSite` cookie attribute.

#### Defenses

```text
   Defense       | Definition                                       | What it mainly protects against
   ----------------+-----------------------------------------------------+----------------------------------------
   Firewall       | Filters traffic in/out of a network based on rules   | Blocks unwanted ports/IPs - a first
                  | (allow/deny by IP, port, protocol)                   | line against scanning and unwanted access
   IDS/IPS        | IDS detects and alerts on suspicious traffic; IPS    | Spots known attack patterns (signatures/
                  | detects AND actively blocks it                       | anomalies) - sniffing, scans, exploits
   VPN            | Encrypts traffic through a tunnel between two        | Protects data in transit over untrusted
                  | points, hiding it from anyone on the path            | networks - defeats sniffing/MITM on public
                  |                                                       | Wi-Fi
   Proxy          | Sits between client and server, can filter, cache,   | Hides internal clients, can block
                  | or inspect traffic on their behalf                   | malicious sites, adds a layer before
                  |                                                       | requests reach internal servers
```

Interview one-liner: "Every attack targets one leg of the CIA triad -
sniffing and MITM break confidentiality, spoofing and CSRF break
integrity/trust, and DoS/DDoS breaks availability; XSS and CSRF are web-
layer attacks that abuse a user's browser or session rather than the
database directly. Firewalls filter by rule, IDS/IPS detect and (for IPS)
block known attack patterns, VPNs encrypt traffic in transit, and proxies
add a controlled layer between clients and servers - together they cover
the network, not just one point."

### Q30. Explain Wi-Fi security standards (WEP, WPA, WPA2, WPA3) and common wireless network risks. Then explain multi-factor authentication and the difference between DAC and RBAC access control models.

#### Wi-Fi security standards

**Definition:** A sequence of wireless encryption standards, each replacing the previous one because it was broken or became too weak.
**Example:** Upgrading a house's front-door lock generation after generation, each time the old lock type became easy to pick.

```text
   Standard | Definition                                          | Status
   ----------+--------------------------------------------------------+-------------------------------------
   WEP      | Original Wi-Fi encryption; uses a weak, static key     | Broken - crackable in minutes, must
            | and a flawed algorithm (RC4)                           | not be used today
   WPA      | Stop-gap fix for WEP; added TKIP (per-packet key        | Deprecated - also has known
            | mixing) without new hardware                            | weaknesses
   WPA2     | Uses AES-CCMP encryption, much stronger; still the     | Widely used, but vulnerable to the
            | most common standard in practice                       | KRACK attack and weak-password
            |                                                          | cracking (offline dictionary attack)
   WPA3     | Adds Simultaneous Authentication of Equals (SAE),      | Current recommended standard
            | resisting offline password-guessing even with a        |
            | weak password; forward secrecy per session              |
```

**Common wireless risks:** rogue/evil-twin access points impersonating a legitimate network, weak/shared pre-shared keys that are easy to guess, open (unencrypted) public Wi-Fi exposing traffic to sniffing, and devices auto-connecting to known SSID names that an attacker can spoof.

#### Multi-factor authentication (MFA)

**Definition:** Proving identity using two or more independent factors - something you KNOW (password), something you HAVE (OTP/device/token), and something you ARE (fingerprint/face) - so a stolen password alone isn't enough to log in.
**Example:** Your bank asks for your password AND an OTP sent to your phone before letting you transfer money - stealing just the password isn't enough.

#### Access control models - DAC vs RBAC

**Definition:** DAC (Discretionary Access Control) lets the resource's OWNER decide who else can access it; RBAC (Role-Based Access Control) grants access based on a user's assigned ROLE in the organization, not who owns the resource.
**Example:** DAC = you personally share a Google Doc with specific people you choose. RBAC = a company's HR system automatically gives every "Manager" role access to salary reports, regardless of who created the report.

```text
   Aspect              | DAC                                   | RBAC
   ----------------------+------------------------------------------+-----------------------------------------
   Who decides access   | The resource's owner, per resource       | An admin, by assigning roles company-wide
   Flexibility          | Very flexible, but hard to audit at      | Easier to audit and manage at scale -
                        | scale (every file has its own owner)      | change the role, access changes everywhere
   Typical use          | Personal file sharing (Google Drive,     | Enterprise systems (HR, banking, admin
                        | shared folders)                           | panels) with well-defined job functions
```

Interview one-liner: "Wi-Fi security moved WEP -> WPA -> WPA2 -> WPA3,
each fixing the previous standard's weak encryption, and WPA3 is the only
one that should be used today. MFA stops a stolen password alone from
being enough by requiring a second independent factor. DAC lets each
resource's owner choose who gets access, which is flexible but hard to
audit at scale; RBAC instead grants access by job role, which is what
large organizations use because changing one role instantly updates
everyone who holds it."

### Q31. Explain Public Key Infrastructure (PKI) and certificates in the TLS handshake. Compare TLS with IPsec/VPN tunneling and Kerberos as security protocols.

#### Public Key Infrastructure (PKI)

**Definition:** The system of Certificate Authorities (CAs), digital certificates, and trust chains that lets a browser verify a server's public key really belongs to the claimed domain, without ever having met that server before.
**Example:** A passport office (CA) issues passports (certificates) that other countries trust, because they trust the ISSUING office, not the traveler personally - you don't need to personally know everyone whose passport you accept.

#### Certificates in the TLS handshake

**Definition:** During the TLS handshake (briefly shown in Q23), the server presents an X.509 certificate containing its public key, domain name, and the CA's digital signature over that certificate; the browser verifies the signature using the CA's own public key, which it already trusts.
**Example:** Checking a passport's hologram/seal against what you know a genuine government seal looks like, instead of calling the passport holder's government to confirm every single time.

```text
   Step                                  | What happens
   -----------------------------------------+---------------------------------------------------
   1. Server sends its certificate         | Contains server's public key + domain + CA's
                                            | signature over all of that
   2. Browser checks the chain of trust    | Is this certificate signed by a CA the browser's
                                            | OS/browser already trusts (root CA store)?
   3. Browser checks validity               | Not expired, not revoked, domain name matches
   4. If valid                              | Browser trusts the server's public key and proceeds
                                            | to establish the encrypted session (Q23)
```

**Why this matters:** without PKI, you'd have no way to tell a genuine `bank.com` server's public key from an attacker's fake one during a man-in-the-middle attempt (Q29) - the CA's signature is what lets the browser trust a key it has never seen before.

#### TLS vs IPsec/VPN vs Kerberos

```text
   Protocol             | What it secures                                 | Typical use
   -----------------------+-----------------------------------------------------+-----------------------------------------
   TLS                   | One application connection (e.g. browser <-> one    | HTTPS websites, APIs - secures a single
                          | web server), using certificates for trust            | TCP connection at a time
   IPsec / VPN tunneling  | ALL IP traffic between two points, at the network    | Site-to-site VPNs, "road warrior" remote
                          | layer - the applications above don't even know it's  | access - makes a remote network feel local
                          | encrypted                                            |
   Kerberos               | Authentication within a trusted network/domain,     | Windows Active Directory logins - proves
                          | using a trusted third party (Key Distribution       | identity once, then issues tickets for
                          | Center) issuing time-limited "tickets"                | other services without re-entering a
                          |                                                       | password each time
```

**Simple way to tell them apart:** TLS protects ONE connection to ONE server (per-app). IPsec/VPN protects ALL traffic between two network endpoints (network-wide, app-unaware). Kerberos isn't about encrypting traffic at all - it's about PROVING WHO YOU ARE once, inside a trusted network, so you don't have to re-authenticate to every internal service separately.

Interview one-liner: "PKI is the trust system of CAs and certificates that
lets a browser verify a server's public key belongs to the claimed domain
without having met it before, and that's exactly what happens during the
TLS handshake in Q23. TLS secures a single application connection using
that certificate trust; IPsec/VPN instead encrypts all traffic between
two network endpoints at a lower layer, regardless of which application is
talking; and Kerberos isn't about encrypting a channel at all - it's a
ticket-based way to authenticate once inside a trusted network and reuse
that proof across many internal services."

### Q32. What is the transport layer, and what does it do? What are the two main transport-layer protocols, and how do they work?

#### Transport layer

**Definition:** The transport layer is Layer 4 of the OSI model (Q28). It carries data between applications running on different devices. The IP address helps data reach the right device, and the port number helps deliver it to the right application or service.
**Example:** The IP address is like a building's street address; the port number is like the flat number inside that building - a courier needs both to reach the right person, not just the building.

#### The two main transport-layer protocols

**Definition:** TCP and UDP are the two transport-layer protocols. TCP trades speed for reliability and order; UDP trades reliability for speed and low overhead. (Full comparison and real-life use cases in Q24.)

```text
   Protocol | How it works                                         | Example
   ---------+-------------------------------------------------------+---------------------------------------
   TCP      | Connection-oriented. It establishes a connection       | Chrome opens a website using HTTPS
            | before exchanging application data, retransmits        | over TCP port 443 with HTTP/1.1 or
            | missing data, and delivers bytes in order.             | HTTP/2.
   UDP      | Connectionless. It sends individual messages called    | A live voice call can use UDP to
            | datagrams without a transport-layer handshake. UDP      | send audio as it is recorded.
            | itself does not guarantee delivery or order.           |
```

Interview one-liner: "The transport layer is Layer 4 - it uses the IP
address to reach the right device and the port number to reach the right
application on it. TCP is connection-oriented and reliable, setting up a
handshake and retransmitting lost data, which is why HTTPS traffic runs
over TCP; UDP is connectionless and just sends datagrams with no
guarantee of delivery or order, which is why live voice and video use it
- a late, retransmitted packet would be useless anyway."

### Q33. What is the OSI model, and how does a HolidayLandmark request travel from Layer 7 down to Layer 1 on the sender, then from Layer 1 up to Layer 7 on the receiver? How can you observe each layer in practice?

#### OSI model (quick recap - full definition and 7-layer table in Q28)

**Definition:** The OSI model is a 7-layer reference model describing how data moves from one application, across a network, to another application. When a request is SENT, data moves DOWN the stack, layer 7 -> layer 1. When it is RECEIVED, data moves UP the stack, layer 1 -> layer 7. A response simply reverses the direction.
**Example:** You open `https://holidaylandmark.com/bookings` in Chrome on a Windows laptop. Chrome connects straight to Apache on an Ubuntu EC2 instance over HTTPS on TCP port 443 (no load balancer in front).

#### Real-life analogy - delivering a parcel to a flat

**Definition:** Each layer below Application maps to one step of getting a physical parcel from your hands into a specific flat - a locked envelope, a visitor pass, a numbered door, a street address, a courier handoff, and the physical act of carrying it.

```text
   Layer            | What happens in the flat-delivery story               | What happens in HolidayLandmark
   -------------------+-----------------------------------------------------------+---------------------------------------------
   6. Presentation    | The courier puts your message in a locked envelope -   | TLS encrypts the HTTP request, including
                      | people carrying it can see the delivery address, but   | /api/trips?city=Jaipur and its headers.
                      | can't read the message inside.                         | Apache's HTTPS vhost enables TLS with
                      |                                                          | SSLEngine on, pointing to the certificate
                      |                                                          | and private key.
   5. Session        | Your message includes a visitor pass issued when you   | Chrome includes the Laravel session cookie
                      | first signed in - the person in the flat uses it to    | in the request. Laravel uses it to find
                      | recognise you on later visits.                          | your session. The cookie travels INSIDE
                      |                                                          | the encrypted request, and Laravel handles
                      |                                                          | it at the application layer.
   4. Transport      | The flat has a service door numbered 443 - the guard   | The AWS security group allows inbound TCP
                      | must allow deliveries to that door, and someone        | 443, and Apache listens on that port. TCP
                      | inside must be ready to answer it.                      | establishes the connection and delivers
                      |                                                          | the request bytes in order.
   3. Network        | The parcel has an address, and the delivery company    | IP addressing and routes get the packet to
                      | uses it to route the parcel to the right complex,      | EC2. The VPC is the complex, the subnet is
                      | building, and flat.                                    | the building, and the private IP identifies
                      |                                                          | EC2 inside it; the public IP gives internet
                      |                                                          | visitors an address to reach.
   2. Data Link      | The courier hands the parcel to the next person on     | Your laptop sends a frame across Wi-Fi to
                      | the route - each handoff has its own local delivery    | its local router. The router's MAC address
                      | label.                                                  | identifies the next hop on that link; the
                      |                                                          | next link uses a new frame.
   1. Physical       | Someone must physically carry the parcel for each      | The bits travel as radio signals over
                      | handoff.                                               | Wi-Fi, electrical signals over copper
                      |                                                          | Ethernet, or light through fiber.
```

#### Step 1 - Sender (Chrome): Layer 7 down to Layer 1

```text
   Layer            | What happens for this request                     | How to observe it in practice
   -------------------+-------------------------------------------------------+---------------------------------------------
   7. Application     | Chrome reads the URL and builds an HTTP GET          | Chrome DevTools -> Network tab: reload and
                      | /bookings request.                                    | select the /bookings request; check Request
                      |                                                        | Method and Status Code.
   6. Presentation    | TLS encrypts the request so it is unreadable in      | Chrome's address bar padlock -> Certificate;
                      | transit; the response may be HTML or JSON.           | DevTools -> Security tab shows the TLS
                      |                                                        | version and cipher used.
   5. Session        | Chrome attaches the session cookie so the server      | DevTools -> Application -> Cookies: look
                      | recognises you are already logged in.                 | for the site's session cookie after login.
   4. Transport      | Chrome opens a TCP connection to port 443; TCP       | On the server (Ubuntu): `sudo ss -ltnp
                      | delivers bytes in order and retransmits losses.      | 'sport = :443'` shows which process is
                      |                                                        | listening on that port.
   3. Network        | Packets are addressed with the laptop's and the      | Windows: `ipconfig` shows the Default
                      | server's IP, routed hop by hop via the gateway.       | Gateway. Ubuntu: `ip route` shows the
                      |                                                        | server's routing table.
   2. Data Link      | The laptop sends a Wi-Fi frame to the local router;   | Windows: `arp -a` shows the gateway's IPv4
                      | each hop re-frames the packet for its own link.      | address paired with its MAC address.
   1. Physical       | The laptop transmits bits as Wi-Fi radio signals;     | Windows: `netsh wlan show interfaces` shows
                      | later hops may carry the same bits as light in       | the Wi-Fi connection and signal strength.
                      | fiber.                                                |
```

A fresh connection also needs the TCP handshake, then the TLS handshake, before Chrome's HTTP request actually leaves (full sequence diagram in Q23).

#### Step 2 - Receiver (server): Layer 1 up to Layer 7

```text
   Order  | What happens on the receiving side
   -------+-----------------------------------------------------------------------
   1 -> 2 | The server's network card turns radio/electrical/light signals back
         | into bits, and the link layer reassembles the frame.
   3 -> 4 | IP delivers the packet to the server; Ubuntu's TCP stack reassembles
         | the byte stream and hands it to the socket listening on port 443.
   5 -> 6 | Apache's TLS stack decrypts the bytes so the HTTP request becomes
         | readable; the session cookie travels inside this decrypted request.
   7      | Apache parses the HTTP request and passes it to PHP/Laravel; Laravel
         | matches the `/bookings` route, checks the session, and returns the
         | bookings page or a sign-in redirect.
```

#### Step 3 - The response reverses direction

```text
   Message                          | Sender               | Receiver
   -----------------------------------+------------------------+------------------------
   Request  GET /bookings            | Chrome:      7 -> 1    | HolidayLandmark: 1 -> 7
   Response (bookings page)          | HolidayLandmark: 7 -> 1| Chrome:          1 -> 7
```

**Remember:** the sender starts with an application-level message and ends by sending raw signals; the receiver starts with raw signals and ends by reconstructing the application-level message.

#### What you actually configure, Layers 1-6, when deploying HolidayLandmark

**Definition:** Each OSI layer maps to a real, concrete setting when you deploy an app on Apache + Laravel + AWS EC2 - the layer is not just a diagram, it is a specific config file or AWS setting.

```text
   Layer            | Practical HolidayLandmark scenario                    | What you actually configure
   -------------------+-----------------------------------------------------------+----------------------------------------------
   6. Presentation    | A customer submits booking details; TLS must protect  | In Apache's
                      | the request between Chrome and Apache.                 | /etc/apache2/sites-available/holidaylandmark.conf,
                      |                                                         | inside <VirtualHost *:443>: SSLEngine on,
                      |                                                         | SSLCertificateFile, SSLCertificateKeyFile.
   5. Session        | A customer logs in, opens Bookings, then Profile,      | In Laravel's .env, SESSION_DRIVER (e.g.
                      | and stays signed in across pages.                      | database) picks where session data lives;
                      |                                                         | the browser resends the session cookie on
                      |                                                         | every later request. This is application-
                      |                                                         | layer session management, not a separate
                      |                                                         | OSI "session protocol".
   4. Transport      | Chrome must be able to reach Apache on TCP port 443.   | /etc/apache2/ports.conf must have
                      |                                                         | `Listen 443`; the EC2 security group must
                      |                                                         | allow inbound TCP 443 - Listen opens the
                      |                                                         | socket, the security group lets traffic
                      |                                                         | reach it.
   3. Network        | Internet traffic needs an IP address and a route to   | Give the EC2 instance a public IPv4 / an
                      | reach your instance.                                   | Elastic IP; the subnet's route table sends
                      |                                                         | 0.0.0.0/0 to an Internet Gateway.
   2. Data Link      | Your laptop must first put a frame onto the local     | Join the Wi-Fi network; the network
                      | Wi-Fi link before it ever reaches the internet.        | adapter handles framing automatically - on
                      |                                                         | EC2, `ip link` shows the virtual interface
                      |                                                         | and its MAC address. No vhost setting exists
                      |                                                         | for this layer.
   1. Physical       | Bits must physically leave your laptop and arrive at  | Connect over Wi-Fi/Ethernet on your side;
                      | AWS's hardware somewhere.                              | AWS owns and operates the physical servers
                      |                                                         | and network gear on its side - nothing you
                      |                                                         | configure directly.
```

**The Apache distinction worth remembering:** `Listen 443` is the TRANSPORT setting - it makes Apache accept connections on that port at all. `<VirtualHost *:443>` is what SELECTS which website handles those connections. The `SSLEngine`/`SSLCertificateFile` directives inside that vhost are the PRESENTATION-layer setting - they configure the encryption for that selected site.

#### What the actual bytes look like at Application and Presentation layer

**Definition:** Application layer is the raw HTTP request/response text itself - method, path, headers, body. Presentation layer is what wraps that text so it survives the trip unreadable to anyone else - here, TLS.

```text
GET /api/trips/availability?trip_id=42&seats=2 HTTP/1.1
Host: holidaylandmark.com
Accept: application/json

POST /api/bookings HTTP/1.1
Host: holidaylandmark.com
Content-Type: application/json
Content-Length: 24

{"trip_id":42,"seats":2}
```

That plain text above is exactly what Layer 7 (Application) hands down. Before it leaves the laptop, Layer 6 (Presentation) encrypts it using the certificate Apache was configured with (`SSLEngine on`, `SSLCertificateFile`, `SSLCertificateKeyFile`) - so what actually travels on the wire is unreadable ciphertext, and Apache's TLS stack is what turns it back into the readable request above on arrival.

#### Session layer - every Laravel setting that controls the cookie

**Definition:** `SESSION_DRIVER` in Laravel's `.env` (e.g. `database`) decides WHERE session data is stored; the rest of the session settings, read from `config/session.php`, decide how the cookie itself behaves - its lifetime, its name, and when the browser sends it back.

```text
   Setting                    | Example                 | What it does
   ----------------------------+--------------------------+-------------------------------------------------
   SESSION_LIFETIME            | 120                      | Session's idle lifetime in minutes - after
                               |                          | about two hours of inactivity, the user may
                               |                          | need to sign in again.
   SESSION_EXPIRE_ON_CLOSE     | false                    | Lets the session cookie persist across browser
                               |                          | restarts until it expires. With `true`, Laravel
                               |                          | issues a browser-session cookie instead.
   SESSION_COOKIE              | holidaylandmark_session  | Sets the name of the cookie the browser sends
                               |                          | back to Laravel.
   SESSION_SECURE_COOKIE       | true                     | Tells the browser to send the cookie only over
                               |                          | HTTPS.
   SESSION_HTTP_ONLY           | true                     | Prevents JavaScript from reading the cookie;
                               |                          | the browser can still attach it to requests.
   SESSION_SAME_SITE           | lax                      | Limits when the browser sends the cookie on
                               |                          | requests that originate from another site.
   SESSION_DOMAIN              | leave unset for one host | Keeps the cookie scoped to the hostname that
                               |                          | set it, unless you need it shared across
                               |                          | subdomains.
```

#### Session layer - the cookie's life, step by step

**Definition:** The flow below is what the SESSION_* settings above actually produce in practice - a visitor pass that is issued once at login, stored by the browser, and replayed automatically on every later request so Laravel recognises the same visitor without asking for a password again.

```text
You sign in to HolidayLandmark
            |
            v
Laravel saves your user ID in a server-side session
            |
            v
Laravel sends a session cookie to Chrome
            |
            v
Chrome stores the cookie (your visitor pass)
            |
            v
You open My Bookings
            |
            v
Chrome automatically sends the cookie with the request
            |
            v
Laravel uses the cookie to find your session
            |
            v
Laravel reads your user ID and shows your bookings
```

#### Transport layer - the two places 443 has to be opened

**Definition:** TCP port 443 has to be allowed in TWO independent places before a connection can complete - Apache's own listening socket, and the AWS security group in front of it (full walkthrough in Q34).

```text
   OSI layer          | What you set                          | Where you set it
   --------------------+----------------------------------------+--------------------------------------------
   Transport (Layer 4) | Make Apache listen on TCP port 443.    | Ubuntu: set `Listen 443` in
                       |                                          | /etc/apache2/ports.conf.
   Transport (Layer 4) | Allow inbound TCP port 443 to reach     | AWS: EC2 -> Security Groups -> Inbound
                       | Apache.                                  | rules -> add HTTPS (TCP 443).
```

For HolidayLandmark: `Listen 443` opens the listening socket; the AWS rule allows traffic to reach it - miss either one and the site is unreachable (see the three failure combinations in Q34).

#### Network layer - what you actually set in the AWS VPC console

**Definition:** At Layer 3 you configure IP addresses, subnets, and routes. For an EC2 server hosting `holidaylandmark.com` directly, these are set mainly in the AWS VPC and EC2 consoles, not in Apache or Laravel at all.

```text
   Setting            | Example                  | Where you set it                         | What it does
   --------------------+---------------------------+--------------------------------------------+---------------------------------------------
   VPC IP range        | 10.0.0.0/16               | VPC -> Your VPCs -> Create VPC             | Defines the private IPv4 address range for
                       |                           |                                            | your AWS network.
   Web subnet          | 10.0.1.0/24               | VPC -> Subnets -> Create subnet            | Gives your web server a smaller address
                       |                           |                                            | range within the VPC.
   EC2 private IP      | 10.0.1.20                 | EC2 -> Launch instances -> Network         | Gives the server an internal address; pick
                       |                           | settings -> Advanced network                | one in the subnet or let AWS assign one.
                       |                           | configuration -> Primary IP                 |
   EC2 public IP       | an Elastic IP for a fixed | EC2 -> Elastic IPs -> Allocate ->           | Gives visitors a public IPv4 destination
                       | address                   | Associate                                   | for reaching the web server.
   Internet Gateway    | an IGW attached to your   | VPC -> Internet gateways -> Attach to a    | Connects the VPC to the internet.
                       | VPC                       | VPC                                         |
   Internet route      | 0.0.0.0/0 -> the IGW      | VPC -> Route tables -> Select the web      | Sends IPv4 traffic to the Internet Gateway.
                       |                           | subnet's route table -> Add route          |
```

#### Data Link layer - one local hop at a time

**Definition:** Layer 2 moves data across only ONE local link at a time - your laptop sends a Wi-Fi frame to your router; the router then forwards the IP packet using a NEW frame on the next link. The original Wi-Fi frame only ever needs to reach your router, never the whole way to the server.

```text
   Setting or check                  | Example                        | Where you do it                              | What it does
   ------------------------------------+---------------------------------+-------------------------------------------------+---------------------------------------------
   Join a local network               | Connect to your home Wi-Fi     | Windows -> Settings -> Network & Internet ->   | Lets your laptop exchange frames with the
                                       |                                 | Wi-Fi                                            | Wi-Fi access point.
   Identify the local router's MAC    | Find the Default Gateway, e.g. | Windows: `ipconfig` for the gateway IP, then     | Shows the local IP-to-MAC mapping your
   address                             | 192.168.1.1                    | look it up with `arp -a`                         | laptop uses to reach the router.
   Identify the EC2 network interface | Find an interface such as      | Ubuntu EC2: run `ip link`                        | Shows the virtual network interface and its
                                       | `ens5` and its `link/ether`     |                                                   | MAC address - AWS provides the interface,
                                       | address                         |                                                   | Ubuntu handles local frame processing.
```

**HolidayLandmark example:** your laptop uses the ROUTER's MAC address for the first local hop; the router then re-frames the same IP packet with a DIFFERENT MAC for its own next hop toward the internet - the MAC address only ever tells you who gets the parcel at the NEXT handoff, not the final destination.

#### Physical layer - the two common cases

```text
   Medium   | What you do                                                              | What it means
   ----------+----------------------------------------------------------------------------+-----------------------------------------
   Wi-Fi    | Connect to the access point; Windows: `netsh wlan show interfaces`          | Bits travel as radio signals between
            |                                                                             | laptop and access point.
   Ethernet | Plug the cable into your laptop and router, then check the Ethernet         | Bits travel as electrical signals (or
            | connection status / link light, if available.                              | light, over fiber further along the path).
```

Interview one-liner: "The OSI model is 7 layers; a request goes down the
sender's stack from application to physical, and up the receiver's stack
from physical to application, and the response just reverses direction.
In a real deployment every layer maps to something concrete: TLS
certificates in the Apache vhost are Presentation, the Laravel session
driver and cookie are Session, `Listen 443` plus the security group rule
are Transport, the Elastic IP and route table are Network, and Wi-Fi/
Ethernet framing and signals are Data Link and Physical - so OSI isn't
just a diagram, it's literally where each config setting lives."

### Q34. Why do you add an HTTPS (TCP port 443) inbound rule to an AWS EC2 security group when hosting HolidayLandmark, and what does Apache do after AWS allows the connection?

#### Security group vs Apache (two separate jobs)

**Definition:** An AWS security group is a stateful firewall attached to the EC2 instance, at the network/transport boundary (Q28's Layers 3-4, Q29's firewall) - it decides which connections are even allowed to REACH the server. Apache is the application sitting inside the server - it decides what to DO with a connection once it arrives. The two are independent: AWS lets a connection in, Apache serves the site.
**Example:** HolidayLandmark runs inside a rented flat. The security group is the building's gate guard; TCP port 443 is the entrance for HTTPS visitors; Apache is the person inside who actually answers the door and hands over the booking page.

```text
   Step                                   | Who does it                         | What it means
   ------------------------------------------+-----------------------------------------+-------------------------------------------
   1. Customer opens https://holiday-        | Browser tries to connect to TCP 443   | A connection attempt is made to the
      landmark.com                           | on the server's public IP               | server's public IP, port 443.
   2. Gate check                             | AWS security group (inbound rules)    | Checks whether an inbound rule allows
                                              |                                          | TCP, port 443, from this source IP.
   3. Door answered                          | Apache on the EC2 instance              | Must be LISTENING on 443 and configured
                                              |                                          | with a virtual host for HTTPS to actually
                                              |                                          | serve the site (Q33's Transport vs
                                              |                                          | Presentation distinction).
```

#### Configuring the inbound rule in AWS

EC2 -> Security Groups -> select the group attached to the instance -> Inbound rules -> Edit inbound rules -> Add rule.

```text
   Field        | What to select                         | What it means
   --------------+------------------------------------------+----------------------------------------
   Type          | HTTPS                                    | AWS auto-fills protocol TCP and port 443
   Protocol      | TCP                                       | Allows traffic using TCP
   Port range    | 443                                       | Allows traffic to the HTTPS entrance
   Source        | 0.0.0.0/0 for a public website             | Allows visitors from any IPv4 address;
                 |                                           | use "My IP" instead if testing only from
                 |                                           | your own laptop
```

#### What happens when you open the website - three combinations

```text
   Situation                                            | Result
   --------------------------------------------------------+-----------------------------------------
   Apache is ready, but AWS blocks TCP 443                | Browser times out - the gate guard
                                                           | never let the connection through.
   AWS allows TCP 443, but Apache isn't listening          | The connection reaches the server, but
                                                           | nothing answers on that port.
   AWS allows TCP 443 AND Apache is configured for HTTPS   | Chrome connects and gets the
                                                           | HolidayLandmark page.
```

**Remember:** the AWS security group only lets the connection IN; Apache is the one that LISTENS on the port and SERVES the site - neither one alone is enough.

##### Q34 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 34.1** -- When should you block or restrict incoming TCP traffic in an AWS EC2 security group?

#### Restrict by who actually needs that port

**Definition:** Only open a port to the public when the public genuinely needs it. Every other port should be restricted to the specific IP or security group that legitimately needs it - the same principle as least-privilege (Q26's least-privilege DB user).

```text
   Scenario                                          | TCP port | Who should be allowed in?
   -----------------------------------------------------+----------+--------------------------------------------
   Public HolidayLandmark website served directly       | 443      | Public visitors - keep HTTPS open to
   from EC2                                              |          | everyone (0.0.0.0/0).
   Developer logs in to Ubuntu using SSH                | 22       | Only your trusted IP / office network -
                                                          |          | use "My IP", never 0.0.0.0/0.
   Laravel connects to MariaDB on another EC2 instance   | 3306     | Only the Laravel server's security group
                                                          |          | as the source on the database server.
   HolidayLandmark runs behind an AWS load balancer      | 80/443   | Only the load balancer's security group
                                                          |          | as the source on the EC2 instances -
                                                          |          | visitors connect to the load balancer,
                                                          |          | not directly to EC2.
```

**Flat analogy:** customers can enter the public reception (443); only staff can enter the maintenance room (22); only the application itself needs access to the records room (3306).

**Where to change it:** EC2 -> Security Groups -> Inbound rules -> Edit inbound rules. Security groups only contain ALLOW rules, so to "block" access you remove the broad rule or narrow its source - and check every OTHER security group attached to the same instance too, since any one of them allowing the connection is enough to let it through.

**FAQ 34.2** -- Should TCP 443 always stay open for a public website like HolidayLandmark?

**Answer:** Yes - for a public site served over standard Apache HTTPS, inbound TCP 443 normally stays open to everyone (HTTPS -> TCP 443 -> Source 0.0.0.0/0), because any visitor's browser needs to reach it. That does not mean every port should be open: SSH (22) stays restricted to your own IP, and the database (3306) stays restricted to the application server's security group - only the port the public actually uses is public.

If a load balancer sits in front, the public TCP 443 rule moves to the LOAD BALANCER's security group instead; the EC2 instances behind it are then restricted to accept web traffic only from the load balancer, not directly from the internet.

Interview one-liner: "AWS and Apache do two separate jobs - the security
group is a gate that decides whether a connection is allowed to reach the
server at all, and Apache is what actually listens on the port and serves
the site once it arrives; both have to be correct, or the site either
times out or has nothing answering. Only ports the public genuinely needs,
like 443 for a public website, should be open to 0.0.0.0/0 - everything
else, like SSH or the database port, should be restricted to the specific
IP or security group that legitimately needs it, and that restriction
moves to the load balancer's security group once one is introduced."

### Q35. Why does one server with a single IP address use multiple ports? What does each common port do, where do you configure it, and how can you test it?

#### Why one IP address needs multiple ports

**Definition:** The IP address is a building's street address; a port is a numbered entrance for one particular service at that address. One server can run Apache, SSH, and MariaDB at the same time - traffic lands on the same IP, and the operating system uses the protocol + destination port to deliver it to the right service (this is the Transport layer's job - Q28, Q33).
**Example:** For HolidayLandmark, the browser connects to TCP 443 for the website, a developer connects to TCP 22 for SSH, and Laravel connects to TCP 3306 for MariaDB - three different doors into the same building. Apache can even serve MULTIPLE websites on the same port 443; the domain name (via TLS SNI / the `Host` header) is what lets Apache pick the right vhost (Q33's `<VirtualHost *:443>`).

#### Common ports - what each does, where to configure it, how to test it

(Examples assume a service is already installed; replace placeholders like `SERVER_IP` and `MAIL_HOST` with real values.)

```text
   Port / protocol | Service            | What it does                               | Where to configure                        | Test command
   -----------------+----------------------+----------------------------------------------+----------------------------------------------+------------------------------------------------
   20, 21 TCP       | FTP                 | Transfers files; 21 = commands, 20 =         | vsftpd.conf: listen_port=21,              | ftp FTP_HOST 21
                    |                     | traditional active-mode data source port.    | connect_from_port_20=YES                   |
   22 TCP           | SSH / SFTP          | Developer login / file transfer to Ubuntu.   | sshd_config: Port 22 (check ssh.socket     | ssh -p 22 ubuntu@SERVER_IP
                    |                     |                                                | too if using socket activation)             |
   23 TCP           | Telnet              | Remote text terminal, legacy devices only.   | Isolated lab Telnet socket unit:           | telnet 127.0.0.1 23
                    |                     |                                                | ListenStream=127.0.0.1:23                  |
   25 TCP           | SMTP relay          | Delivers mail between mail servers.          | Postfix master.cf: the smtp inet service   | openssl s_client -starttls smtp -connect
                    |                     |                                                | runs smtpd                                 | MAIL_HOST:25
   53 UDP/TCP       | DNS                 | Resolves a domain to an IP address.          | BIND named.conf.options: listen-on port    | dig @127.0.0.1 holidaylandmark.com A
                    |                     |                                                | 53 { 127.0.0.1; };                         |
   67, 68 UDP       | DHCPv4              | Gives a device its IP settings (67=server,   | Kea kea-dhcp4.conf: interfaces-config +    | sudo tcpdump -ni eth1 'udp port 67 or
                    |                     | 68=client).                                   | subnet4 pool                               | udp port 68'
   80 TCP           | HTTP                | Lets a browser open an http:// URL.          | Apache: Listen 80 + <VirtualHost *:80>     | curl -I http://holidaylandmark.com/
   110, 995 TCP     | POP3 / POP3S        | Downloads email to a mail client.            | Dovecot 10-master.conf: pop3-login         | openssl s_client -connect MAIL_HOST:995
                    |                     |                                                | service, pop3s with ssl = yes              |
   123 UDP          | NTP                 | Synchronises device clocks.                  | chrony.conf: allow 192.168.50.0/24         | sudo ss -lunp 'sport = :123'
   143, 993 TCP     | IMAP / IMAPS        | Lets a mail client read/sync folders.        | Dovecot 10-master.conf: imap-login         | openssl s_client -connect MAIL_HOST:993
                    |                     |                                                | service, imaps with ssl = yes              |
   161, 162 UDP     | SNMP                | Queries devices (161), receives alerts (162).| snmpd.conf: agentAddress; snmptrapd.conf:  | sudo ss -lunp 'sport = :161 or
                    |                     |                                                | snmpTrapdAddr                              | sport = :162'
   389, 636 TCP     | LDAP / LDAPS        | Looks up users/groups in a directory.        | /etc/default/slapd: SLAPD_SERVICES=        | openssl s_client -connect
                    |                     |                                                | "ldap:/// ldaps:/// ldapi:///"             | LDAP_HOST:636
   443 TCP          | HTTPS               | Opens the site over encrypted HTTP/1.1 or    | Apache: Listen 443 + <VirtualHost *:443>   | curl --http1.1 -I
                    |                     | HTTP/2.                                       | with SSLEngine on + cert/key               | https://holidaylandmark.com/
   443 UDP          | HTTP/3              | Opens the site over QUIC, if both sides      | Caddyfile: protocols h1 h2 h3 in the       | sudo ss -lunp 'sport = :443'; curl
                    |                     | support it.                                   | global servers block                       | --http3-only -I https://...
   445 TCP          | SMB                 | Opens a shared folder on the network.        | Samba smb.conf: [global] smb ports = 445   | open \\SERVER\Shared in Explorer
   465, 587 TCP     | SMTP submission     | Lets an app/mail client submit outgoing      | Postfix master.cf: submissions (465,       | openssl s_client -starttls smtp -connect
                    |                     | mail.                                         | TLS from start) / submission (587,         | MAIL_HOST:587
                    |                     |                                                | STARTTLS), both authenticated               |
   1433 TCP         | SQL Server          | Connects a client to Microsoft SQL Server.   | SQL Server Config Manager: TCP/IP ->       | sqlcmd -S tcp:DB_HOST,1433 -U db_user
                    |                     |                                                | IPAll -> TCP Port 1433                     |
   3306 TCP         | MariaDB / MySQL     | Lets Laravel query the bookings database.    | my.cnf [mysqld]: port=3306, bind-address=  | mysql --protocol=TCP -h 127.0.0.1 -P
                    |                     |                                                | 127.0.0.1; Laravel .env: DB_HOST/DB_PORT   | 3306 -u hl_user -p hl_booking
   3389 TCP/UDP     | RDP                 | Opens a remote Windows desktop.              | Windows: Settings -> System -> Remote      | mstsc /v:WINDOWS_SERVER:3389
                    |                     |                                                | Desktop -> enable                          |
   5432 TCP         | PostgreSQL          | Connects an application to PostgreSQL.       | postgresql.conf: listen_addresses,         | psql -h localhost -p 5432 -U app_user
                    |                     |                                                | port=5432; pg_hba.conf for auth            | -d app_db
   6379 TCP         | Redis               | Lets Laravel read/write cache or session     | redis.conf: bind 127.0.0.1, port 6379;     | redis-cli -h 127.0.0.1 -p 6379 PING
                    |                     | data.                                         | Laravel .env: REDIS_HOST/REDIS_PORT        |
   8080 TCP         | Alternate HTTP      | Opens a local demo (e.g. Docker web app).    | compose.yaml: ports:                       | curl http://localhost:8080/
                    |                     |                                                | ["127.0.0.1:8080:80"]                      |
   9000 TCP         | PHP-FPM             | Apache passes PHP work to a PHP-FPM worker   | PHP-FPM pool: listen = 127.0.0.1:9000;     | sudo ss -ltnp 'sport = :9000'; load a
                    |                     | via FastCGI.                                  | Apache: SetHandler proxy:fcgi://...        | Laravel page through Apache
   27017 TCP        | MongoDB             | Connects a client to MongoDB.                | mongod.conf net: bindIp: 127.0.0.1,        | mongosh "mongodb://127.0.0.1:27017"
                    |                     |                                                | port: 27017                                |
```

#### The order to follow when configuring ANY port

1. **Set the listener in the service** - e.g. Apache uses `Listen 443`, MariaDB uses `port=3306`.
2. **Configure the client to connect** - Chrome uses 443 by default for an `https://` URL; Laravel reads `DB_HOST`/`DB_PORT` for its database connection.
3. **Allow traffic through the firewall / AWS security group, only if it crosses the network** (Q34). A public EC2 site needs TCP 443 open to visitors; a MariaDB connection to `127.0.0.1:3306` stays inside the server and needs no AWS inbound rule at all.
4. **Verify the listener and test the service** - on Ubuntu, `sudo ss -ltunp` shows every TCP/UDP socket that is ready to receive traffic and which process owns it, then run the matching client command from the table above.

#### Configuration walkthroughs, port by port (no table - exact settings)

These assume the service is already installed; apply only the sections you actually need.

**1. TCP 80 - Apache HTTP**
**Theory:** Port 80 is the plain, unlocked reception entrance for the web service - anyone typing a bare `http://` address is routed here first. `Listen 80` is what actually opens that door on the building; `ServerName` and `DocumentRoot` then decide WHICH website, and whose files, answer once a visitor walks through it.
Add `Listen 80` only if it isn't already present, then add a vhost:
```text
Listen 80

<VirtualHost *:80>
    ServerName holidaylandmark.com
    DocumentRoot "/opt/lampp/htdocs/holida-new/hl-home/public"

    <Directory "/opt/lampp/htdocs/holida-new/hl-home/public">
        AllowOverride All
        Require all granted
    </Directory>
    # Keep the PHP handler your LAMPP setup already uses.
</VirtualHost>
```
`Listen 80` opens the TCP port; `ServerName` selects the website; `DocumentRoot` points Apache to Laravel's `public` folder. Check loaded vhosts with `sudo /opt/lampp/bin/apachectl -S`.

##### FAQ 35.1

**Chrome opens `http://holidaylandmark.com`: how does the request actually get from the TCP port into the right files?**

**1. How does Apache's `Listen 80` directive allow it to receive the TCP connection?**
`Listen 80` tells Apache's master process to create a listening socket bound to port 80 (on all or on a chosen IP) and ask the operating system to hand it any incoming TCP connection addressed to that port. Without this directive, nothing on the server is listening on port 80 at all, so the OS would simply refuse the connection (`connection refused`) - Apache has to explicitly ask for that door before it can ever open it.

**2. How does the server's OS use TCP destination port 80 to deliver the connection to Apache's listening socket?**
Every TCP segment carries a destination port in its header (Q28's Transport layer). The OS kernel keeps a table of which process owns which listening socket; when a SYN packet arrives addressed to port 80, the kernel matches that destination port against the table, finds Apache's listening socket, and completes the 3-way handshake (Q24) on Apache's behalf - handing the now-established connection to Apache to read the HTTP request from. This lookup is exactly why one IP can run many services (Q35): the port number is the only thing that tells the OS which process should get this particular connection.

**3. Once Apache has the HTTP request, how does it use `ServerName` and `DocumentRoot` to select the vhost and find Laravel's `public` folder?**
Apache reads the `Host:` header inside the plain-text HTTP request (e.g. `Host: holidaylandmark.com`) and compares it against the `ServerName` of every `<VirtualHost *:80>` block it has loaded - this is how ONE port-80 listening socket can still serve many different websites (Q35's "Apache can serve multiple websites on the same port" point). Once it finds the matching vhost, that block's `DocumentRoot` tells Apache exactly which folder on disk holds the application's public files - here, Laravel's `public/` directory - so it knows where to look for `index.php` and serve the request from.

**In one line:** `Listen 80` opens the door, the OS's port-to-socket lookup gets the connection to the right process, and `ServerName`/`DocumentRoot` are what let that one process still pick the right website and the right files once the request is actually in its hands.

#### Quick comparison: the two `<Directory>` directives in every vhost above

```text
   Directive              | Type                        | Simple meaning
   ------------------------+------------------------------+--------------------------------------------------
   AllowOverride All       | .htaccess configuration      | Controls which rules Apache can read FROM
                           |                              | .htaccess. All allows all directive types
                           |                              | supported in .htaccess.
   Require all granted     | Access control               | Controls WHO can access the folder through
                           | (authorization)               | Apache. "all granted" allows any client to pass
                           |                              | this check.
```

##### FAQ 35.2

**How does `Require all granted` allow requests from any client to pass Apache's authorization check?**

**Definition:** `Require all granted` is an Apache 2.4 authorization directive (from `mod_authz_core`), placed inside a `<Directory>` block. It replaces the old Apache 2.2 `Order allow,deny` / `Allow from all` style of access control.
**What it actually does:** for every request Apache matches to that `<Directory>` block, Apache evaluates the `Require` directives there to decide whether the request is AUTHORIZED to be served at all - independent of whether the file itself exists. `Require all granted` is the unconditional form: it says "no IP check, no user/password check, no condition of any kind - authorize this request, always." Because the condition is unconditionally true, Apache never returns `403 Forbidden` for this directory; it simply moves on to actually locating and serving the requested file.
**Why it matters for Laravel's `public` folder:** without some `Require` rule, Apache 2.4 defaults to denying access, and every request would get a 403 before Laravel even runs. `Require all granted` is what makes the folder reachable by any visitor in the first place - access control for WHO can reach the site at all is meant to happen earlier, at the AWS security group (Q34), not inside this directive.

##### FAQ 35.3

**Why do we use `AllowOverride All` in Apache for Laravel's `public` folder? How do the rules in `public/.htaccess` send a request for `/my-bookings` to `public/index.php`?**

**Why `AllowOverride All` is needed**

**Definition:** `AllowOverride` controls whether Apache is even willing to READ a `.htaccess` file sitting inside a directory. The default, `AllowOverride None`, makes Apache ignore `.htaccess` completely (faster, since it doesn't check the filesystem for one on every request). `AllowOverride All` tells Apache: "read and apply whatever `.htaccess` file you find in this directory."
**Why Laravel needs it:** Laravel ships a `public/.htaccess` containing `mod_rewrite` rules that are what give the app its clean URLs (`/my-bookings` instead of `/index.php?route=my-bookings`). If `AllowOverride` were `None`, that `.htaccess` would simply never run, and only requests for files that physically exist in `public/` (like `/index.php` itself) would work - every clean Laravel route would 404.

**How `public/.htaccess` turns `/my-bookings` into `public/index.php`**

Laravel's default `public/.htaccess` (simplified):
```text
RewriteEngine On

# Redirect trailing slashes if not a folder
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_URI} (.+)/$
RewriteRule ^ %1 [L,R=301]

# Send requests to the front controller
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ index.php [L]
```

```text
   Step | What happens for a request to /my-bookings
   ------+------------------------------------------------------------------
   1    | `RewriteEngine On` turns on mod_rewrite for this directory - this
        | only runs at all because AllowOverride All let Apache read the
        | file.
   2    | The trailing-slash rule is checked first and does not match
        | (there's no trailing slash to strip).
   3    | The front-controller rule checks two conditions: is
        | REQUEST_FILENAME a directory (`!-d`)? No - there's no physical
        | `public/my-bookings/` folder. Is it a file (`!-f`)? No - there's
        | no physical `public/my-bookings` file either.
   4    | Both conditions are true, so `RewriteRule ^ index.php [L]` fires:
        | Apache internally rewrites the request to `index.php` and `[L]`
        | stops processing further rules - the browser's address bar still
        | shows `/my-bookings`, only the file Apache actually executes
        | changes.
   5    | Apache hands `index.php` to PHP-FPM (Q35's port 9000 walkthrough).
        | Laravel's front controller boots and reads the ORIGINAL request
        | path from `REQUEST_URI` (mod_rewrite preserves it), then its own
        | router - not Apache - matches `/my-bookings` to the right
        | `Route::get()` and runs that controller.
```

**Remember:** `.htaccess` only decides WHICH PHP FILE Apache executes (always `index.php`); it is Laravel's OWN router, reading the untouched original URL, that decides WHICH CONTROLLER actually handles `/my-bookings`.

##### FAQ 35.4

**What are the common Apache `Require` rules inside a `<Directory>` block, and when should you use each one?**

**Definition:** `Require` is the Apache 2.4 authorization directive family (`mod_authz_core` / `mod_authz_host` / `mod_authz_user`) that decides WHO is allowed past this `<Directory>` block, before Apache even looks at whether the requested file exists. `Require all granted` (FAQ 35.2) is only ONE of several `Require` rules available - which one you pick depends on who the directory is actually meant for.

```text
   Apache 2.4 rule                | What it does                                | When to use it
   ----------------------------------+--------------------------------------------+-------------------------------------------
   Require all granted               | Allows every client through this Apache     | HolidayLandmark's Laravel public folder -
                                      | access check.                               | Laravel itself can still require login for
                                      |                                              | My Bookings at the application layer.
   Require all denied                | Blocks every client at this Apache access   | A directory you want to block from web
                                      | check.                                      | access entirely (e.g. a storage/ or .env
                                      |                                              | folder that should never be served).
   Require ip 192.168.1.0/24         | Allows only clients from the specified IP   | An internal admin dashboard that should be
                                      | address or range.                           | reachable only from a known office/VPN
                                      |                                              | network.
   Require valid-user                | Allows anyone who successfully signs in     | A staging site protected by an Apache
                                      | through the authentication configured in    | login prompt (HTTP Basic Auth), before any
                                      | Apache (e.g. HTTP Basic Auth).              | code even runs.
```

**Where each one fits for HolidayLandmark:**
- The `public/` folder uses `Require all granted` so every visitor can reach the site at all - "who can see a booking" is then Laravel's OWN job (Q29's auth, Q27's sessions), not Apache's.
- A folder that should never be reachable over HTTP at all (like Laravel's `storage/` or `.env`) should use `Require all denied`, as a second line of defense even if it is accidentally placed under the web root.
- An internal tool meant only for the office network uses `Require ip`, so even a correct password doesn't help an outside attacker who isn't on that network.
- A pre-launch staging copy of the site can sit behind `Require valid-user` + Apache's own `AuthType`/`AuthUserFile`, so nobody even reaches Laravel without first passing a server-level login prompt.

**Remember:** these `Require` rules all run at the Apache/network boundary (Q29's defense-in-depth), one layer OUTSIDE of whatever authentication/authorization Laravel itself does afterward - they decide if the request is even allowed to reach the application, not which user is logged in once it does.

##### FAQ 35.5

**Using `<FilesMatch>` to block sensitive files, and to set cache rules for static assets**

**Definition:** `<FilesMatch>` lets you apply Apache directives to every file whose NAME matches a regular expression, regardless of which folder it happens to sit in - useful whenever you want a rule to cover a whole CLASS of filenames (every `.env*`, every `.log`, every `.css`/`.js`) instead of listing each file one by one.

**1. Blocking sensitive files (`.env`, SQL backups, logs) from ever being served over HTTP**

```text
<FilesMatch "(?i)(^\.env(?:\..*)?$|\.(sql|bak|log)$)">
    Require all denied
</FilesMatch>
```

```text
   Regex piece            | What it matches
   -------------------------+--------------------------------------------------------
   (?i)                    | Case-insensitive, so .ENV or .Env is caught too.
   ^\.env(?:\..*)?$        | .env itself, and any variant with a suffix - .env.backup,
                           | .env.production, .env.old, etc.
   \.(sql|bak|log)$        | Any filename ENDING in .sql, .bak, or .log, wherever it
                           | is (a DB dump, a backup copy, an app/error log).
```

**Why it matters:** these files can leak database credentials, API keys, or raw customer data if a visitor simply requests them by URL (e.g. `https://holidaylandmark.com/.env`). `Require all denied` here overrides the folder's own `Require all granted` (FAQ 35.2/35.4) for ONLY filenames matching this pattern - so the rest of `public/` stays reachable, but these specific files return `403 Forbidden` even if one is ever accidentally placed inside the web root.
**Where to put it:** inside the `<Directory>` block for `public/` (or a parent directory covering it), so it applies no matter how deep the matching file is nested.
**Test:** `curl -I https://holidaylandmark.com/.env` -> should return `403`, never the file's contents.

**2. Setting browser cache rules for static CSS/JS/image files**

```text
<Directory "/opt/lampp/htdocs/holida-new/hl-home/public/assets">
    <FilesMatch "\.(css|js|png|webp|svg|woff2)$">
        Header set Cache-Control "public, max-age=3600"
    </FilesMatch>
</Directory>
```

**What it does:** for any file ending in `.css`, `.js`, `.png`, `.webp`, `.svg`, or `.woff2` inside `assets/`, Apache adds a `Cache-Control: public, max-age=3600` response header. `public` allows shared caches (browsers AND any CDN/proxy in front) to store a copy; `max-age=3600` tells them it's safe to reuse that copy for one hour without asking the server again.
**Why it matters for HolidayLandmark:** a repeat visitor's browser stops re-downloading the same unchanged logo, stylesheet, and script on every page load - pages feel faster, and Apache/PHP-FPM handle fewer redundant requests for files that rarely change.
**Needs:** `mod_headers` enabled (`Header set` comes from that module).
**Watch out for:** if an asset's CONTENT changes but its FILENAME doesn't, cached browsers will keep serving the stale 1-hour-old copy - the usual fix is cache-busting (versioned filenames like `app.a1b2c3.css`, or a query string like `app.css?v=2`) so a changed file gets a new URL and is never confused with the old cached one.

#### Quick objective check - Apache HTTPS vhost for HolidayLandmark (MCQs)

```text
   # | Question                                                      | Options
   ---+------------------------------------------------------------------+------------------------------------------------
   1 | Which TCP destination port does Chrome use by default for      | A. 80  B. 443  C. 3306
     | https://holidaylandmark.com?                                   |
   2 | Does <VirtualHost *:443> itself make Apache listen on port     | A. Yes  B. No, a matching Listen directive is
     | 443?                                                            | needed  C. Yes, if ServerName is set
   3 | Which directive identifies the hostname this virtual host      | A. DocumentRoot  B. SSLEngine  C. ServerName
     | serves?                                                         |
   4 | Which directive enables TLS for this virtual host?             | A. SSLEngine on  B. AllowOverride All
     |                                                                  | C. Require all granted
   5 | Which file typically contains the site certificate and the     | A. privkey.pem  B. fullchain.pem  C. .htaccess
     | intermediate certificates?                                      |
   6 | Which file contains the server's private key?                  | A. fullchain.pem  B. public/index.php
     |                                                                  | C. privkey.pem
   7 | If two HTTPS websites share the same IP and port 443, what      | A. The URL path  B. The hostname sent via TLS
     | lets Apache choose the right certificate during the TLS         | SNI  C. The Laravel session cookie
     | handshake?                                                      |
   8 | Which directive points Apache to Laravel's public folder?      | A. ServerName  B. DocumentRoot
     |                                                                  | C. SSLCertificateFile
   9 | What does the <Directory> block do?                            | A. Applies settings to the specified
     |                                                                  | filesystem directory and its subdirectories
     |                                                                  | B. Opens a TCP port  C. Chooses the TLS
     |                                                                  | certificate
   10| Which directive lets Apache apply the rewrite rules in         | A. SSLEngine on  B. Require all granted
     | Laravel's public/.htaccess?                                     | C. AllowOverride All
   11| With Require all granted, can Laravel still require a login    | A. Yes  B. No
     | for My Bookings?                                                |
   12| Does this HTTPS virtual host automatically redirect            | A. Yes  B. No, HTTP needs its own redirect rule
     | http://holidaylandmark.com to HTTPS?                            |
```

**Answers:**

```text
   # | Answer | Why
   ---+--------+---------------------------------------------------------------------------
   1 | B      | HTTPS uses port 443 by default.
   2 | B      | Listen 443 tells Apache to accept connections on that port. If it's
     |        | already configured, reuse it.
   3 | C      | ServerName holidaylandmark.com identifies the website's hostname.
   4 | A      | SSLEngine on enables TLS for the virtual host.
   5 | B      | SSLCertificateFile points to the certificate chain file.
   6 | C      | SSLCertificateKeyFile points to the private key that matches the site
     |        | certificate.
   7 | B      | Chrome sends the hostname via SNI during the TLS handshake, before
     |        | sending the HTTP request.
   8 | B      | DocumentRoot sets the filesystem directory Apache serves for the site.
   9 | A      | <Directory> applies Apache settings to that filesystem path.
   10| C      | AllowOverride All permits supported .htaccess directives, including
     |        | Laravel's rewrite rules when mod_rewrite is loaded.
   11| A      | Apache allows the request through its access check. Laravel applies its
     |        | own login rules.
   12| B      | The *:443 block handles HTTPS. A redirect on the HTTP side, commonly in
     |        | a *:80 virtual host, sends visitors to HTTPS.
```

**2. TCP 443 - Apache HTTPS**
**Theory:** 443 is the same reception door as 80, but behind a locked, ID-checked entrance - TLS (the certificate + private key) lets a visitor's browser confirm it has really reached `holidaylandmark.com`, and encrypts everything exchanged after that, before any booking or card detail crosses the threshold.
Ensure `Listen 443` is present, then add the SSL vhost with real certificate paths:
```text
<VirtualHost *:443>
    ServerName holidaylandmark.com
    DocumentRoot "/opt/lampp/htdocs/holida-new/hl-home/public"

    SSLEngine on
    SSLCertificateFile "/path/to/fullchain.pem"
    SSLCertificateKeyFile "/path/to/privkey.pem"

    <Directory "/opt/lampp/htdocs/holida-new/hl-home/public">
        AllowOverride All
        Require all granted
    </Directory>
    # Keep the PHP handler your LAMPP setup already uses.
</VirtualHost>
```
Check with `sudo /opt/lampp/bin/apachectl -t`, then test with `curl -I https://holidaylandmark.com/`.

**3. UDP 443 - HTTP/3 with Caddy** (Caddy as public web server, Apache listening locally on `127.0.0.1:8080`)
**Theory:** This reuses the SAME door number (443) but swaps the knock from TCP to UDP - QUIC builds its own reliability and encryption directly into the UDP exchange, skipping TCP's separate handshake plus TLS handshake. Caddy is the one actually answering this UDP door and quietly handing the finished request to Apache behind the scenes.
```text
{
    servers {
        protocols h1 h2 h3
    }
}

holidaylandmark.com {
    reverse_proxy 127.0.0.1:8080
}
```
`h3` enables HTTP/3 over UDP; Caddy still serves the TCP versions via `h1`/`h2`. Check with `sudo ss -lunp 'sport = :443'`.

**4. TCP 8080 - Alternate Apache HTTP port** (Apache serving locally only)
**Theory:** Binding to `127.0.0.1:8080` instead of `*:80` makes this a private side door that only processes running on the SAME machine can knock on - nothing outside the server can reach it directly. It lets Apache keep serving the app while a different public-facing server (like the Caddy example above) sits in front and forwards traffic to it.
```text
Listen 127.0.0.1:8080

<VirtualHost 127.0.0.1:8080>
    ServerName holidaylandmark.com
    DocumentRoot "/opt/lampp/htdocs/holida-new/hl-home/public"
    <Directory "/opt/lampp/htdocs/holida-new/hl-home/public">
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```
Test locally: `curl -H 'Host: holidaylandmark.com' http://127.0.0.1:8080/` - this is the kind of backend the Caddy example above could proxy to.

**5. TCP 9000 - PHP-FPM**
**Theory:** Apache cannot execute PHP by itself. Port 9000 is an INTERNAL door between the web server and the pool of PHP workers - whenever a request is for a `.php` file, Apache forwards it through this FastCGI door instead of answering it directly; PHP-FPM does the real work and hands the rendered result back.
Pool file (e.g. `/etc/php/8.4/fpm/pool.d/www.conf`):
```text
listen = 127.0.0.1:9000
```
Apache vhost, using `mod_proxy`/`mod_proxy_fcgi`:
```text
<FilesMatch "\.php$">
    SetHandler "proxy:fcgi://127.0.0.1:9000"
</FilesMatch>
```
Check with `sudo ss -ltnp 'sport = :9000'`, then open a PHP page through Apache.

**6. TCP 3306 - MariaDB / MySQL**
**Theory:** If 443 is the public reception, 3306 is the staff-only door to the records room. Customers never connect here directly - only Laravel does, to read and write bookings - which is why `bind-address = 127.0.0.1` keeps it reachable only from the same server, not from the internet.
Server config (e.g. `/etc/mysql/mariadb.conf.d/50-server.cnf`):
```text
[mysqld]
bind-address = 127.0.0.1
port = 3306
```
Laravel `.env`:
```text
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=hl_booking
DB_USERNAME=hl_user
```
Test: `mysql --protocol=TCP -h 127.0.0.1 -P 3306 -u hl_user -p hl_booking`.

##### FAQ 35.6

**Why does Chrome use port 443 while Laravel uses port 3306? What does `bind-address = 127.0.0.1` do?**

**In simple words - why different ports:** every port is just a different numbered door on the same building (Q35's intro). Chrome is a VISITOR - it only ever needs the public reception door, 443, to reach the website over HTTPS. Laravel is STAFF, working inside the building - it needs a completely different door, 3306, to reach the records room (MariaDB) and fetch booking data. They use different ports simply because they are talking to two different services for two different reasons - a browser never talks to MariaDB directly, and MariaDB never serves web pages.

```text
   Who            | Talks to    | Port | Why
   -----------------+--------------+------+--------------------------------------------
   Chrome (visitor) | Apache       | 443  | Fetching the HolidayLandmark website over
                    |              |      | HTTPS.
   Laravel (staff)  | MariaDB      | 3306 | Reading/writing bookings - a completely
                    |              |      | separate, internal service.
```

**Definition - local loopback address:** `127.0.0.1` is the local loopback address - it's called "loopback" because the traffic LOOPS BACK to the same computer that sent it, instead of going out onto a real network (Q33's Data Link/Physical layers, Wi-Fi/Ethernet, never get involved at all). For example, when Laravel connects to `127.0.0.1:3306`, the operating system delivers the connection straight to MariaDB on that same machine - the traffic never goes out through Wi-Fi or Ethernet.

**What `bind-address = 127.0.0.1` does:** it makes MariaDB listen for TCP connections ONLY on the local loopback address - the server talking to itself - instead of on every network interface. Use it when Laravel and MariaDB run on the same server: Laravel can still connect locally (`127.0.0.1:3306`), but no other machine on the network or the internet can reach that listener at all, no matter what the AWS security group allows. It's the config-file equivalent of the "staff-only door" theory from item 6 above - even if someone got the right credentials, they can't even knock on this door from outside the building.

##### FAQ 35.7

**Five rules for HolidayLandmark's `public/.htaccess`, and when to use each one**

**Definition:** `public/.htaccess` is read per-request because `AllowOverride All` tells Apache to do so (FAQ 35.3). Laravel may already ship some of these rules - check the file before adding anything, and make sure Apache has permitted the relevant override.

**1. Send Laravel routes to `index.php`** (already covered in full in FAQ 35.3)
```text
RewriteEngine On

RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ index.php [L]
```
**When to use:** `/bookings` is a Laravel route, while `/css/app.css` is an actual file - Apache should pass `/bookings` to `index.php` and serve the CSS file directly. The two conditions mean "no file exists at this path" and "no directory exists at this path." This is usually already present in Laravel's own `.htaccess`, and uses `mod_rewrite`.

**2. Redirect an old URL to a new page**
```text
RewriteRule ^my-bookings/?$ /bookings [R=301,L]
```
**When to use:** you renamed `/my-bookings` to `/bookings`, and people still click old links (bookmarks, old emails, search results). Place this rule ABOVE the catch-all rule from #1, since rules are evaluated top to bottom and `[L]` stops at the first match. The browser's address bar actually changes to `/bookings` (a real redirect, not an internal rewrite like #1). Use `R=302` instead of `R=301` while still testing, since a `301` gets cached by browsers and search engines as "permanent."

**3. Block access to sensitive files** (already covered in full in FAQ 35.5)
```text
<FilesMatch "(?i)(^\.env(?:\..*)?$|\.(sql|bak|log)$)">
    Require all denied
</FilesMatch>
```
**When to use:** as a BACKUP measure, in case someone accidentally drops a file like `.env`, `backup.sql`, or `debug.log` inside `public/`. Apache returns `403 Forbidden` for a matching filename - but the real fix is still to keep these files OUTSIDE Laravel's public directory in the first place; this rule is a safety net, not a substitute for that.

**4. Cache public CSS, JavaScript, and images** (already covered in full in FAQ 35.5)
```text
<FilesMatch "\.(css|js|png|jpe?g|webp|svg)$">
    Header set Cache-Control "public, max-age=3600"
</FilesMatch>
```
**When to use:** the homepage and the Bookings page share the same stylesheet, script, and logo - let the browser reuse them for an hour instead of re-downloading on every page. Needs `mod_headers`. If the rule should only apply to one asset folder, place it in THAT folder's own `.htaccess` instead of the top-level one.

**5. Turn off directory listings**
```text
Options -Indexes
```
**When to use:** a visitor opens `/images/` directly and that folder has no `index.html`/`index.php` of its own - without this rule, Apache's default behaviour is to show a plain listing of every filename in the folder. `Options -Indexes` hides that listing while leaving individual files still reachable by their exact URL: `/images/logo.webp` still loads fine, but `/images/` alone shows a 403 instead of a file list. If the FILES themselves need protecting (not just the listing), use access rules (`Require all denied`, #3) or keep them outside `public/` entirely - hiding the listing does not stop someone who already knows or guesses the exact filename.

##### FAQ 35.8

**What do `ProxyPass` and `ProxyPassReverse` do, and can they put two apps on different ports behind the same port-443 Apache?**

**Proxy:** an intermediary that receives a request and forwards it to another server. When Apache receives requests from visitors and forwards them to a backend, Apache is acting as a REVERSE PROXY (the backend's own identity stays hidden behind Apache's).

**`ProxyPass`:** an Apache configuration directive that tells the reverse proxy which URL path to forward, and where to send it. It answers: **"Where should this request go?"**

**`ProxyPassReverse`:** rewrites any redirect or `Location`/cookie-path header that the BACKEND sends back, so it points at the PUBLIC URL instead of the backend's own internal address. It answers: **"Which public URL should the client follow if the backend returns a redirect?"** Without it, a redirect from the backend could leak its internal host/port (e.g. `127.0.0.1:5000`) straight into the visitor's browser.

**Can you use `ProxyPass` to put two apps on different ports behind the same Apache on 443?** Yes. Use `ProxyPass` when two apps run on the same server but listen on different ports, and you want visitors to reach BOTH through Apache on HTTPS port 443 - the apps can share the same IP address, since Apache alone is what's actually exposed to the internet; it inspects the path and forwards each request to whichever backend port owns it.

Each point below is a separate, independent example. Drop a snippet inside the existing `<VirtualHost *:443>` unless it shows its own virtual host. The IPs and certificate paths are examples. HTTP reverse proxying needs `mod_proxy` and `mod_proxy_http` enabled (Apache HTTP Server 2.4).

**1. Same server, different port** - Apache receives the request on 443 and forwards `/flask-app/health` to Flask on `127.0.0.1:5000/health`.
```text
ProxyPass        "/flask-app/" "http://127.0.0.1:5000/"
ProxyPassReverse "/flask-app/" "http://127.0.0.1:5000/"
```

**2. Different server, backend still on port 5000** - move Flask to a second server and change only the backend address, from `127.0.0.1` to its private IP `10.0.2.25`.
```text
ProxyPass        "/flask-app/" "http://10.0.2.25:5000/"
ProxyPassReverse "/flask-app/" "http://10.0.2.25:5000/"
```

**3. Different server, different backend port** - forward `/java-api/health` to a Java application at `10.0.2.30:8080/health`.
```text
ProxyPass        "/java-api/" "http://10.0.2.30:8080/"
ProxyPassReverse "/java-api/" "http://10.0.2.30:8080/"
```

**4. Route by URL path** - under `holidaylandmark.com`, Apache serves Laravel locally and forwards the two matching path prefixes to their own backends.
```text
DocumentRoot "/opt/lampp/htdocs/holida-new/hl-home/public"

ProxyPass        "/flask-app/" "http://127.0.0.1:5000/"
ProxyPassReverse "/flask-app/" "http://127.0.0.1:5000/"

ProxyPass        "/java-api/" "http://10.0.2.30:8080/"
ProxyPassReverse "/java-api/" "http://10.0.2.30:8080/"
```

**5. Route by hostname** - add a separate virtual host for `api.holidaylandmark.com` instead of splitting by path. Its DNS record must point to Apache, and its certificate must cover that hostname.
```text
<VirtualHost *:443>
    ServerName api.holidaylandmark.com

    SSLEngine on
    SSLCertificateFile "/path/to/api/fullchain.pem"
    SSLCertificateKeyFile "/path/to/api/privkey.pem"

    ProxyPass        "/" "http://10.0.2.30:8080/"
    ProxyPassReverse "/" "http://10.0.2.30:8080/"
</VirtualHost>
```

**6. Handle public HTTPS in Apache** - Chrome connects to Apache over HTTPS on 443; Apache terminates TLS and forwards `/flask-app/` to Flask over plain HTTP on port 5000. The existing Laravel `<Directory>` and PHP handler settings stay in the same virtual host.
```text
<VirtualHost *:443>
    ServerName holidaylandmark.com
    DocumentRoot "/opt/lampp/htdocs/holida-new/hl-home/public"

    SSLEngine on
    SSLCertificateFile "/path/to/fullchain.pem"
    SSLCertificateKeyFile "/path/to/privkey.pem"

    ProxyPass        "/flask-app/" "http://127.0.0.1:5000/"
    ProxyPassReverse "/flask-app/" "http://127.0.0.1:5000/"
</VirtualHost>
```

**7. Balance requests across two Java servers** - Apache spreads requests for `/java-api/` across two backends. Needs `mod_proxy_balancer`, `mod_lbmethod_byrequests`, and `mod_slotmem_shm` as well.
```text
<Proxy "balancer://java-backends">
    BalancerMember "http://10.0.2.30:8080"
    BalancerMember "http://10.0.2.31:8080"
    ProxySet lbmethod=byrequests
</Proxy>

ProxyPass        "/java-api/" "balancer://java-backends/"
ProxyPassReverse "/java-api/" "balancer://java-backends/"
```

**8. Rewrite a backend redirect** - `ProxyPassReverse` rewrites an absolute backend `Location` header that matches the configured backend URL, so the browser follows the public HolidayLandmark URL instead of the backend's own address.
```text
ProxyPass        "/flask-app/" "http://10.0.2.25:5000/"
ProxyPassReverse "/flask-app/" "http://10.0.2.25:5000/"
```
| Who sends the redirect? | `Location` header |
|---|---|
| Flask -> Apache | `http://10.0.2.25:5000/login` |
| Apache -> Chrome | `https://holidaylandmark.com/flask-app/login` |

Check the LAMPP config before reloading Apache: `sudo /opt/lampp/bin/apachectl -t`.

For full worked walkthroughs: [How I integrated Flask and Laravel on one server using Apache reverse proxy](https://www.debug.school/rakeshdevcotocus_468/how-i-integrated-flask-and-laravel-on-one-server-using-apache-reverse-proxy-222l) and [How to redirect and manage incoming traffic using proxy in virtual host](https://www.debug.school/rakeshdevcotocus_468/how-to-redirect-and-manage-incoming-traffic-using-proxy-in-virtual-host-1dh6).

**7. TCP 5432 - PostgreSQL**
**Theory:** Same records-room idea as MariaDB (port 3306), just a different filing system - the application connects to its own local database door, and `pg_hba.conf` is the guest-list deciding exactly which user/host combination is even allowed to knock.
`postgresql.conf`:
```text
listen_addresses = 'localhost'
port = 5432
```
`pg_hba.conf` (example local rule): `host app_db app_user 127.0.0.1/32 scram-sha-256`
Test: `psql -h 127.0.0.1 -p 5432 -U app_user -d app_db`.

**8. TCP 6379 - Redis**
**Theory:** This is a quick-access drawer sitting beside the records room, not the records room itself - Laravel keeps sessions or cached results here for speed, but Redis is never the permanent source of truth the way MariaDB/PostgreSQL is.
`/etc/redis/redis.conf`:
```text
bind 127.0.0.1
port 6379
```
Laravel `.env`: `REDIS_HOST=127.0.0.1` / `REDIS_PORT=6379`.
Test: `redis-cli -h 127.0.0.1 -p 6379 PING` -> replies `PONG`.

**9. TCP 27017 - MongoDB**
**Theory:** Another staff-only records door, this time for an application that stores documents (JSON-like records) instead of rows and tables - the "only the app talks to this port" principle is identical to MariaDB and PostgreSQL above.
`/etc/mongod.conf`:
```text
net:
  bindIp: 127.0.0.1
  port: 27017
```
Test: `mongosh "mongodb://127.0.0.1:27017"`.

**10. TCP 1433 - Microsoft SQL Server** (Windows, SQL Server Configuration Manager)
**Theory:** The Windows-world equivalent of the MariaDB door above - a fixed, known port number so client tools and applications always know exactly which address to knock on, instead of a different port being assigned every time the service restarts.
1. SQL Server Network Configuration -> Protocols for your instance -> TCP/IP -> enable, set Listen All = Yes.
2. IP Addresses -> IPAll: TCP Dynamic Ports = empty, TCP Port = 1433.
3. Restart the instance. Test: `sqlcmd -S tcp:DB_HOST,1433 -U db_user`.

**11. TCP 22 - SSH / SFTP**
**Theory:** This is a separate staff entrance for the people who maintain the building itself, not for customers - a developer uses it to get a terminal (or move files) on the server, which is exactly why it should be locked down to trusted IPs rather than left open the way port 443 is (Q34's least-privilege idea).
`/etc/ssh/sshd_config` (or a file under `sshd_config.d/`): `Port 22`
Validate with `sudo sshd -t` (check `ssh.socket` too if using socket activation). Test: `ssh -p 22 ubuntu@SERVER_IP`.

**12. TCP 20/21 - Active FTP** (isolated local lab)
**Theory:** Think of this as the building's loading dock for bulk file drop-offs - 21 is where the courier first announces themselves (commands), and in older "active mode" FTP, 20 was traditionally the dock's OWN door for pushing the actual data back out, rather than the visitor opening that door themselves.
`/etc/vsftpd.conf`:
```text
listen=YES
listen_ipv6=NO
listen_address=127.0.0.1
listen_port=21
connect_from_port_20=YES
```
Test: `ftp 127.0.0.1 21`. Port 21 handles commands; port 20 is traditionally the server's data-connection source port in active mode.

**13. TCP 23 - Telnet** (isolated lab only - unencrypted)
**Theory:** This is the building's OLD, unlocked front door - still useful for talking to legacy devices in a closed lab, but it carries every keystroke, including passwords, in plain text, so it should never face a real network (same weakness as WEP in Q30).
Systemd socket unit:
```text
[Socket]
ListenStream=127.0.0.1:23
Accept=yes

[Install]
WantedBy=sockets.target
```
Needs a matching `telnet@.service` to launch the Telnet server per connection. Test: `telnet 127.0.0.1 23`.

**14. TCP 445 - SMB file sharing**
**Theory:** This is the door to a shared storage room inside the same building/local network - a colleague's Windows laptop opens it to browse a shared folder; it is a LAN-facing service and is not meant to be exposed to the public internet.
`/etc/samba/smb.conf`:
```text
[global]
    smb ports = 445

[Shared]
    path = /srv/samba/shared
    read only = yes
    guest ok = no
```
Check with `testparm`, then open `\\SERVER\Shared` in Windows Explorer.

**15. TCP/UDP 3389 - Windows Remote Desktop**
**Theory:** Unlike SSH's text-only terminal, this door hands over the ENTIRE desk - a full graphical desktop session - so it is one of the most sensitive ports a server can expose; it must be scoped to a trusted network only, exactly the way FAQ 34.1 restricts SSH.
1. Settings -> System -> Remote Desktop -> enable; pick allowed users.
2. In Windows Defender Firewall with Advanced Security, scope the Remote Desktop inbound rules to a trusted network.
Default port is 3389. Test: `mstsc /v:WINDOWS_SERVER:3389`.

**16. TCP 25, 465, 587 - Postfix SMTP**
**Theory:** Mail uses different doors for different senders - port 25 is where OTHER mail servers hand off letters building-to-building (server-to-server), while 587/465 are the doors a building's OWN residents (an authenticated app or mail client) use to post outgoing mail; that is why 587/465 require authentication and 25 does not.
`/etc/postfix/master.cf` (keep your existing cert / auth backend / relay policy):
```text
smtp         inet  n  -  y  -  -  smtpd
submission   inet  n  -  y  -  -  smtpd
  -o smtpd_tls_security_level=encrypt
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_relay_restrictions=permit_sasl_authenticated,reject
submissions  inet  n  -  y  -  -  smtpd
  -o smtpd_tls_wrappermode=yes
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_relay_restrictions=permit_sasl_authenticated,reject
```
25 = server-to-server mail transfer; 587 = authenticated submission with STARTTLS (test: `openssl s_client -starttls smtp -connect MAIL_HOST:587`); 465 = authenticated submission with TLS from the start (test: `openssl s_client -connect MAIL_HOST:465`).

**17. TCP 110, 995, 143, 993 - Dovecot POP3/IMAP**
**Theory:** These are the doors where a resident COLLECTS their mail rather than sends it - POP3 (110/995) takes the mail away to one device, while IMAP (143/993) leaves it on the shelf and keeps it synced across every device that checks in; the `s` ports (995/993) are simply the same doors behind a TLS lock.
`/etc/dovecot/conf.d/10-master.conf`:
```text
service pop3-login {
  inet_listener pop3  { port = 110 }
  inet_listener pop3s { port = 995; ssl = yes }
}
service imap-login {
  inet_listener imap  { port = 143 }
  inet_listener imaps { port = 993; ssl = yes }
}
```
Test: `openssl s_client -connect MAIL_HOST:995` (POP3S) or `:993` (IMAPS). Set an unused listener's port to 0 if only TLS access is needed.

**18. TCP/UDP 53 - DNS with BIND**
**Theory:** This isn't really a door into HolidayLandmark at all - it's the building's reception DIRECTORY (Q23), telling a visitor which street address to walk to before they ever knock on port 80/443. UDP is used for the normal, tiny question-and-answer; DNS falls back to TCP only for larger replies.
`/etc/bind/named.conf.options` (inside the existing `options` block):
```text
listen-on port 53 { 127.0.0.1; };
allow-query { localhost; };
```
Validate with `sudo named-checkconf`. Test UDP: `dig @127.0.0.1 holidaylandmark.com A`; test TCP: `dig +tcp @127.0.0.1 holidaylandmark.com A`.

**19. UDP 67/68 - DHCPv4 with Kea** (separate lab network, DHCP server's `eth1` = 192.168.50.1/24)
**Theory:** Before a new tenant (device) even HAS a street address, it can't use TCP to ask for one - DHCP is the intercom a device shouts into over UDP broadcast ("anyone give me an IP?"), and the server on port 67 answers while the device listens on port 68 (same reason DHCP needs UDP, not TCP - Q24's FAQ 24.2).
`/etc/kea/kea-dhcp4.conf`:
```text
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": ["eth1"] },
    "lease-database": { "type": "memfile" },
    "subnet4": [
      { "id": 1, "subnet": "192.168.50.0/24",
        "pools": [ {"pool": "192.168.50.100 - 192.168.50.150"} ] }
    ]
  }
}
```
Server uses UDP 67, client uses UDP 68 automatically. Observe with `sudo tcpdump -ni eth1 'udp port 67 or udp port 68'` while a client joins.

**20. UDP 123 - NTP with Chrony**
**Theory:** The building's shared wall clock - every device checks this door periodically to stay in sync, which matters for HolidayLandmark because mismatched clocks can break TLS certificate validation and make log timestamps across servers impossible to correlate.
`/etc/chrony/chrony.conf`: `allow 192.168.50.0/24`
After reload/restart, check with `sudo ss -lunp 'sport = :123'`.

**21. UDP 161/162 - SNMP**
**Theory:** Two one-way maintenance lines - 161 is where a monitoring station politely POLLS a device ("how are you doing?"), and 162 is the alarm line a device uses to proactively SHOUT a trap ("something just broke") without being asked first.
`/etc/snmp/snmpd.conf`: `agentAddress udp:127.0.0.1:161`
`/etc/snmp/snmptrapd.conf`: `snmpTrapdAddr udp:127.0.0.1:162`
Authentication/authorisation is configured separately. Check both: `sudo ss -lunp 'sport = :161 or sport = :162'`.

**22. TCP 389/636 - OpenLDAP**
**Theory:** This is the building's HR directory door - it answers "which room/department is this person assigned to" so other systems can check who an employee is and what they're allowed to access, rather than each service keeping its own separate user list; 636 is the same directory behind a locked, encrypted door.
`/etc/default/slapd` (where this file is used): `SLAPD_SERVICES="ldap:/// ldaps:/// ldapi:///"`
`ldap:///` listens on TCP 389; `ldaps:///` listens on TCP 636 (needs a working TLS config); `ldapi:///` is a local Unix socket. Test: `openssl s_client -connect LDAP_HOST:636`.

**The pattern across all of these:** in Apache, `Listen` opens a port and the vhost selects a website; in PHP-FPM, `listen` opens the FastCGI endpoint; in MariaDB/PostgreSQL/Redis/MongoDB, a `port`/`bind` setting defines the database endpoint. After configuring any service, run `sudo ss -ltunp` to confirm what is actually listening, then test with the matching client command.

Interview one-liner: "One IP address is one building; each port is a
numbered entrance for one service, and the OS uses protocol + destination
port to route incoming traffic to the right one - that's why the same EC2
instance can run Apache on 443, SSH on 22, and MariaDB on 3306 at the same
time. Configuring a port always follows the same four steps: set the
listener in the service config, point the client at that host/port, open
the firewall or AWS security group only if the traffic actually crosses
the network, and verify with `ss -ltunp` plus a matching client command
before calling it done."

### Q36. What is network security, and what is the CIA triad? Explain confidentiality, integrity, and availability with a HolidayLandmark example for each.

**Definition:** Network security protects data as it travels between devices and keeps network services available to the people who need them. The CIA triad describes three goals of network security.

```text
Term             | Simple meaning                              | HolidayLandmark example
-----------------+----------------------------------------------+-------------------------------------------------
Confidentiality  | Only authorized people or systems can read    | HTTPS encrypts your login details and session
                 | the data.                                     | cookie while they travel between Chrome and the
                 |                                                | server. Someone watching the network traffic
                 |                                                | cannot read those details.
Integrity        | Data stays accurate and unchanged unless an   | If someone modifies the encrypted booking
                 | authorized change is made.                    | response in transit, TLS detects the tampering
                 |                                                | and rejects the altered data.
Availability     | Authorized users can reach and use the        | If one HolidayLandmark web server fails, a load
                 | service when they need it.                    | balancer can send new requests to a healthy
                 |                                                | server so users can still open My Bookings.
```

**Example (real-life analogy):** Think of a parcel delivery. Confidentiality means only the intended recipient can read the letter inside. Integrity means the recipient can tell if the letter was changed. Availability means the delivery service is operating when you need to send or receive the parcel.

### Q37. Explain common network threats and attacks - sniffing, spoofing, man-in-the-middle, DoS, and DDoS - with a HolidayLandmark example and a safe command to observe or check each one.

**Definition:** These are the common ways network traffic or identity can be abused - by reading it, faking it, sitting in the middle of it, or overwhelming it so legitimate users cannot get through.

```text
Threat/attack    | Simple meaning                | HolidayLandmark example         | Courier analogy              | Safe command or example
-----------------+--------------------------------+-----------------------------------+--------------------------------+---------------------------------------------
Sniffing         | Capturing and observing        | Someone who can observe a plain   | Someone reads the note inside | Run `curl -v https://holidaylandmark.com/`
                 | network traffic.                | HTTP login request could read     | an unsealed parcel.            | to see the TLS connection details from
                 |                                  | the credentials. HTTPS encrypts   |                                 | your own client.
                 |                                  | the request contents.             |                                 |
Spoofing         | Faking an identity or source    | A fake booking email displays     | Someone puts HolidayLandmark's | Open a suspicious email's "Show original"
                 | to appear trustworthy.          | "HolidayLandmark Support" as      | name on a parcel they sent     | view and check its `Authentication-Results`
                 |                                  | the sender.                       | themselves.                    | for SPF, DKIM, and DMARC.
Man-in-the-middle| Getting between two parties     | Someone in the network path       | Someone intercepts the parcel, | Run `curl -v https://holidaylandmark.com/`
(MITM)           | and relaying their messages,    | changes a booking confirmation    | replaces the note, and         | and look for successful certificate
                 | with the potential to read or   | sent over plain HTTP.             | delivers it.                   | verification. This shows that your client
                 | change them.                     |                                    |                                 | accepted the server's certificate for the
                 |                                  |                                    |                                 | hostname.
DoS              | Disrupting a service so         | Excessive requests from one       | One sender floods the courier  | Run `curl -I --max-time 5
(Denial of       | legitimate users cannot use     | source exhaust the booking        | office with parcels.           | https://holidaylandmark.com/` for a SINGLE
Service)         | it.                              | service's capacity, and visitors  |                                 | status check. A timeout or `503` is a
                 |                                  | see timeouts.                     |                                 | symptom to investigate alongside server
                 |                                  |                                    |                                 | metrics.
DDoS             | Disrupting a service with       | Many devices send traffic at      | Many senders flood the same    | Check load balancer or CDN logs for a
(Distributed     | traffic from many sources.      | once, and customers cannot open   | courier office at once.         | sudden traffic spike across many client
DoS)             |                                  | My Bookings.                      |                                 | IPs, alongside rising latency or error
                 |                                  |                                    |                                 | rates.
```

### Q38. Explain how firewalls, IDS, IPS, VPNs, and reverse proxies defend a network, with a real-life analogy and a HolidayLandmark example for each.

**Definition:** These are the common defensive controls that sit in front of or inside a network - filtering connections, watching for and reacting to suspicious traffic, encrypting remote access, and hiding backend services behind a single trusted entry point.

```text
Control          | What it does                    | Real-life analogy              | HolidayLandmark example
-----------------+-----------------------------------+-----------------------------------+------------------------------------
Firewall         | Allows or blocks connections     | A gate guard checks who can       | Allow customers to reach Apache on
                 | based on rules such as source    | enter and which entrance they     | TCP 443. Allow only Apache to
                 | IP, protocol, and port.           | can use.                           | reach Flask on TCP 5000.
IDS              | Inspects traffic and raises      | A security camera alerts the      | Suricata watches traffic and logs
(Intrusion       | alerts when it matches           | guard about suspicious activity.  | a detection alert for an
Detection        | detection rules.                  |                                     | administrator to review.
System)          |                                   |                                     |
IPS              | Inspects traffic inline and      | A guard stands in the doorway     | Suricata drops traffic that
(Intrusion       | can drop packets that match       | and can stop someone from          | matches an enabled `drop` rule.
Prevention       | blocking rules.                    | entering.                           |
System)          |                                   |                                     |
VPN              | Creates an encrypted tunnel      | A private passage that staff      | An administrator connects to
(Virtual         | between approved devices or       | can use with a key.                | WireGuard before opening a
Private Network) | networks.                          |                                     | private dashboard or using SSH.
Reverse proxy    | Receives requests on behalf of   | A receptionist sends each         | Apache forwards `/flask-app/` to
                 | backend applications and           | visitor to the appropriate        | Flask on a private server.
                 | forwards them.                     | department.                        |
```

### Q39. Compare symmetric encryption, asymmetric encryption, and hashing - how does each work, with a practical example and a parcel analogy for each?

**Definition:** Symmetric and asymmetric encryption both scramble data so it can be reversed back to the original, but they differ in which key does the decrypting. Hashing does not encrypt at all - it is one-way, used to prove data has not changed rather than to hide it.

```text
Concept               | How it works                     | Practical example                 | Parcel analogy
-----------------------+-----------------------------------+-------------------------------------+-----------------------------------
Symmetric encryption  | The SAME secret key encrypts and | Once Chrome and HolidayLandmark    | You and the recipient have
                       | decrypts the data. Examples:      | establish TLS traffic keys, they   | copies of the same key to a
                       | AES, ChaCha20.                     | use symmetric encryption to        | locked parcel box.
                       |                                    | protect requests and responses.    |
                       |                                    | Each direction uses its own        |
                       |                                    | traffic key.                        |
Asymmetric encryption | For public-key encryption, the   | To send a short secret to a        | Your colleague hands out open
                       | sender encrypts with the          | colleague, you encrypt it using    | padlocks that anyone can snap
                       | recipient's PUBLIC key, and the   | their public key. They open it     | shut, while keeping the only
                       | recipient decrypts with their      | using their private key.           | key that opens them.
                       | PRIVATE key. Example: RSA-OAEP.    |                                      |
Hashing                | A hash function turns data into  | You calculate the SHA-256 hash of  | You compare the parcel's
                       | a FIXED-LENGTH value. It is       | a HolidayLandmark backup and       | fingerprint with the expected
                       | designed to be one-way.            | compare it with a checksum         | fingerprint.
                       |                                    | obtained from a trusted source to  |
                       |                                    | check whether the file changed.    |
```

##### FAQ 39.1

**How do symmetric and asymmetric keys both fit into a single HTTPS/TLS connection? What are the key properties of hashing, and which hashing algorithms should you use for checksums versus passwords?**

**How both key types fit into HTTPS:** In a typical TLS 1.3 connection, Apache uses its PRIVATE key to sign part of the handshake, and Chrome verifies that signature with the PUBLIC key in the certificate (asymmetric). Chrome and Apache also perform a key exchange to derive symmetric traffic keys. Those symmetric keys protect the actual HTTP request, such as `GET /my-bookings` - so one connection uses asymmetric keys to prove identity and agree on a secret, then switches to much faster symmetric keys for the bulk of the traffic.

**Hashing properties:**

```text
Property               | Simple meaning
------------------------+-----------------------------------------------------------------
Deterministic           | The same input always gives the same hash when you use the same
                        | algorithm.
Fixed-length output     | SHA-256 produces 256 bits whether the input is a single word or
                        | a large backup.
One-way                 | Recovering an input from its hash is designed to be
                        | computationally impractical. For a predictable input like a weak
                        | password, someone can still hash guesses and compare the results.
Sensitive to changes    | Even changing one character typically produces a very different
                        | hash.
Collision resistance    | Two different inputs can have the same hash, but a secure
                        | algorithm makes such a pair impractical to find.
```

**Try it on Ubuntu** - these two inputs differ only in the last digit, so you will see two completely different SHA-256 hashes:
```text
printf '%s' 'Booking ID: 101' | sha256sum
printf '%s' 'Booking ID: 102' | sha256sum
```

**Common hashing algorithms and when to use them:**

```text
Algorithm                         | Typical use
------------------------------------+------------------------------------------------------
SHA-256, SHA-512, SHA3-256          | General-purpose cryptographic hashing, such as
                                    | calculating a file checksum.
Argon2id, bcrypt, scrypt, PBKDF2    | Password hashing. These use a salt and are designed
                                    | to make repeated guesses more expensive. In Laravel,
                                    | `Hash::make($password)` stores a password hash, and
                                    | `Hash::check($password, $storedHash)` verifies a
                                    | login attempt.
MD5, SHA-1                          | Legacy checksums and compatibility. Their collision
                                    | resistance is broken, so avoid them for
                                    | security-sensitive integrity checks.
```
**Example (real-life analogy):** Think of a parcel delivery. Confidentiality means only the intended recipient can read the letter inside. Integrity means the recipient can tell if the letter was changed. Availability means the delivery service is operating when you need to send or receive the parcel.
