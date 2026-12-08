# Computer Networks and Security - Revision

## Index

- **Q1.** What is the OSI model, and how does a HolidayLandmark request travel from Layer 7 down to Layer 1 on the sender, then from Layer 1 up to Layer 7 on the receiver? How can you observe each layer in practice?
- **Q2.** What is the transport layer, and what does it do? What are the two main transport-layer protocols, and how do they work?
- **Q3.** Why do you add an HTTPS (TCP port 443) inbound rule to an AWS EC2 security group when hosting HolidayLandmark, and what does Apache do after AWS allows the connection?
  - FAQ 34.1 -- When should you block or restrict incoming TCP traffic in an AWS EC2 security group?
  - FAQ 34.2 -- Should TCP 443 always stay open for a public website like HolidayLandmark?
- **Q4.** Why does one server with a single IP address use multiple ports? What does each common port do, where do you configure it, and how can you test it?
- **Q5.** Explain how DNS, IP, TCP, TLS, and HTTP work together when a browser opens an HTTPS URL. Draw a sequence diagram for a fresh connection.
- **Q6.** Compare TCP and UDP. Explain the TCP three-way handshake and choose a transport for file transfer and live voice traffic, with reasons.
- **Q7.** Divide 192.168.10.0/24 into four equal subnets. Give the subnet mask, network address, usable host range, and broadcast address for each.
- **Q8.** Explain SQL injection in the context of a login form. Show how a parameterized query handles user input safely and explain why string concatenation is risky.
- **Q9.** Differentiate encryption, hashing, and digital signatures. Give one use case for each and explain why passwords should be stored with a salted password-hashing algorithm.

---

## Q1. What is the OSI model, and how does a HolidayLandmark request travel from Layer 7 down to Layer 1 on the sender, then from Layer 1 up to Layer 7 on the receiver? How can you observe each layer in practice?

**Core idea:** how data moves from one application, across a network, to another application - DOWN the stack on the sender, layer 7 -> layer 1.

### Structure to recall
- Real-life analogy - delivering a parcel to a flat
- Step 1 - Sender (Chrome): Layer 7 down to Layer 1
- Step 2 - Receiver (server): Layer 1 up to Layer 7
- What you actually configure, Layers 1-6, when deploying HolidayLandmark

### Layer by layer

**7. Application**
- Chrome reads the URL and builds an HTTP GET -> `https://holidaylandmark.com/bookings`
- **Define:** the requests and responses that programs use to communicate (Chrome sends `GET /bookings`, HolidayLandmark returns an HTML page).

**6. Presentation**
- TLS encrypts the request (GET or JSON data) so it is unreadable - set up in the vhost via `SSLEngine on`, `SSLCertificateFile`, `SSLCertificateKeyFile`.
- Example request shape: `GET /api/trips?city=Jaipur`
- `Content-Type` header decides `application/json` or `text/html`.
- **Define:** handles how data is represented and protected (an API sends booking details as JSON, and TLS encrypts the HTTP request/response in transit).

**5. Session**
- Every Laravel setting that controls the cookie - login, logout.
- **Define:** describes how a conversation between applications is started, maintained, and ended (Laravel keeps you signed in across Bookings and Profile using an application-layer session cookie).

**4. Transport**
- The two places 443 has to be opened: (i) make Apache listen on TCP port 443, (ii) allow inbound TCP port 443 to reach it.
- **Define:** handles end-to-end communication between applications (Chrome, Apache, Laravel, MariaDB, DHCP, SSH). Uses port numbers to deliver data to the correct program/service on the receiving device.

**3. Network**
- What you actually set in the AWS VPC console: VPC IP range, web subnet, EC2 private IP, EC2 public IP.
- **Define:** uses IP addresses and routing to move packets between networks (your router forwards packets toward HolidayLandmark's public IP on AWS).

**2. Data Link**
- One local hop at a time: join local network -> identify the local router's MAC -> identify the EC2 network interface.
- **Define:** delivers frames across a single local link (your laptop uses your router's MAC address to hand off the packet on your home network).

**1. Physical**
- Wi-Fi, Ethernet.
- **Define:** carries bits as signals (radio waves over Wi-Fi, electrical signals over copper Ethernet, or pulses of light through fiber).

---

## Q2. What is the transport layer, and what does it do? What are the two main transport-layer protocols, and how do they work?

- Carries data between applications running on different devices.
- IP address = building's street address; port = flat number.
- **Define:** the transport layer handles end-to-end communication between applications (Chrome, Apache, Laravel, MariaDB, DHCP, SSH). Uses port numbers to deliver data to the correct program/service on the receiving device.
- Delivers it to the right application or service:
  - IP address -> right device
  - Port -> right application or service

### TCP vs UDP (quick recall)
- **TCP:** connection-oriented and reliable - sets up a handshake and retransmits lost data. Example: Chrome opens a website using HTTPS over TCP port 443 with HTTP/1.1.
- **UDP:** connectionless - example use: live voice.

---

## Q3. Why do you add an HTTPS (TCP port 443) inbound rule to an AWS EC2 security group when hosting HolidayLandmark, and what does Apache do after AWS allows the connection?

- AWS security group = which connections are even allowed to REACH the server - like a security guard deciding who can enter the building.
- AWS lets a connection in; Apache is the application sitting inside the server.
- Apache serves the site; TCP port 443 is the entrance for HTTPS visitors.
- Apache is the one that LISTENS on the port and SERVES the site.
- If AWS blocks TCP port 443 -> browser connection times out.

### FAQ 34.1 -- When should you block or restrict incoming TCP traffic in an AWS EC2 security group?
- Restrict by who actually needs that port.

### FAQ 34.2 -- Should TCP 443 always stay open for a public website like HolidayLandmark?
- For a public site served over standard Apache HTTPS -> yes, always open: HTTPS -> TCP 443 -> Source `0.0.0.0/0`.
- SSH (22) stays restricted to your own IP.
- Database (3306) stays restricted to the application server's security group.

---

## Q4. Why does one server with a single IP address use multiple ports? What does each common port do, where do you configure it, and how can you test it?

- IP address = building's street address; port = entrance for one particular service at that address.
- A single server/IP runs multiple services (Apache, SSH, MariaDB) at the same time - traffic lands on the same IP; the port tells the OS which service to hand it to.
- Three different doors for the same building:
  1. The browser connects to TCP 443 for the website.
  2. A developer connects to TCP 22 for SSH.
  3. Laravel connects to TCP 3306 for MariaDB.
- Apache can even serve MULTIPLE websites on the same port 443 (the domain name/SNI picks the vhost).

### Quick-recall port notes
- `Port / protocol | Service | What it does | Where to configure`
- FTP - transfers files.
- SSH/SFTP - developer login / file transfer to Ubuntu.
- HTTPS = 443 -> `<VirtualHost *:443>`
- TCP 3306 - MariaDB/MySQL - Theory: staff-only door to the records room.
- TCP 5432 - PostgreSQL - Theory: same idea, different filing system.
- Laravel `.env` setting:
  - `DB_HOST=127.0.0.1`
  - `DB_PORT=3306`
- Vhost configuration:
  - `Listen 80` is what actually opens that door on the building.
  - `ServerName` and `DocumentRoot` then decide WHICH website, and whose files, answer once a visitor walks through it.
  - TCP 443 - Apache HTTPS - Theory: 443 is the same reception door as 80, but encrypts everything exchanged after the handshake (e.g. booking or card details).
- Other common services to recall: SMTP, DNS, DHCP, FTP.

---

## Q5. Explain how DNS, IP, TCP, TLS, and HTTP work together when a browser opens an HTTPS URL. Draw a sequence diagram for a fresh connection.

*(Full sequence diagram and layer breakdown already written up in `computer networks and security.md`.)*

---

## Q6. Compare TCP and UDP. Explain the TCP three-way handshake and choose a transport for file transfer and live voice traffic, with reasons.

## Q7. Divide 192.168.10.0/24 into four equal subnets. Give the subnet mask, network address, usable host range, and broadcast address for each.

## Q8. Explain SQL injection in the context of a login form. Show how a parameterized query handles user input safely and explain why string concatenation is risky.

## Q9. Differentiate encryption, hashing, and digital signatures. Give one use case for each and explain why passwords should be stored with a salted password-hashing algorithm.
