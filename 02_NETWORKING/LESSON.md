\# How Computers Talk



* When you open a website or run a quick check in a terminal, your computer is juggling addresses, doors, protocols, and name lookups in a fraction of a second. Once you see how IP routing, ports, TCP/UDP, DNS, HTTP/HTTPS, and packet captures fit together, network troubleshooting stops looking like magic.
* Over the internet or network data is transferred using many protocols , which are nothing but a set of rules to be followed.
* The model of TCP/IP is used for the whole process of data transferring over internet which include several layers . On the surface you can see it as large data broken into smaller chunks and then send over to the receiver end . Though breaking data into these smaller chunks and sending it involves many processes . This chunk of data is called packet



\## Networking Overview Diagram



!\[Client to server communication flow](./images/networking-diag.png)


When you type [https://example.com](https://example.com), your computer first asks a DNS server for the website's real IP address, then sends the traffic through your router and the internet to reach that server. Before asking for the page, your device and the server shake hands (TCP 3-way handshake) and lock the connection with encryption (TLS 1.3) so nobody can spy on it. Once it's secure, your browser sends an HTTP request, gets back a 200 OK response with the site's files, and displays the webpage on your screen.


\## 1. IP (Internet Protocol) Addresses (IPv4 \& IPv6)



* While transferring data over internet basic thing that is required is obviously the address , i.e. , from where it came from and where is its destination . That's where IP Addresses comes in ; it is basically a special address given to each server/computer so that it can be located over the internet . It can be seen as your home address that helps any delivery to reach your doorstep.
* These Protocols govern the language of communication between computers over a network.



\### What is IPv4 (Internet Protocol version 4)?



IPv4 Addresses are set of numbers which can be divided into four octets in each octet numbers vary from 0-255(octet 2^8)



| Octet #1 | . | Octet #2 | . | Octet #3 | . | Octet #4 |

| :---: | :---: | :---: | :---: | :---: | :---: | :---: |

| \*\*192\*\* | . | \*\*168\*\* | . | \*\*1\*\* | . | \*\*1\*\* |

| `0-255` | | `0-255` | | `0-255` | | `0-255` |



* This version gives roughly \*\*4.3 billion\*\* which had been followed since earlier times but Because billions of phones, laptops, servers, and IoT devices are online today, we effectively ran out of public IPv4 addresses.



\### IPv6 (Internet Protocol version 6) :



* To solve IPv4 problems it is a modern replacement where 128-bit number written as 8 groups of 4 \*\*hexadecimal digits\*\* (called hextets) separated by colons (:).



\*\*Full address:\*\* `2001:0db8:0000:0000:0000:0000:0000:0001`  

\*\*Compressed form:\*\* `2001:db8::1`



```

&#x20; Hextet #1  Hextet #2  Hextet #3  Hextet #4  Hextet #5  Hextet #6  Hextet #7  Hextet #8

+----------+----------+----------+----------+----------+----------+----------+----------+

|   2001   :   0db8   :   0000   :   0000   :   0000   :   0000   :   0000   :   0001   |

+----------+----------+----------+----------+----------+----------+----------+----------+

&#x20;0000-ffff  0000-ffff  0000-ffff  0000-ffff  0000-ffff  0000-ffff  0000-ffff  0000-ffff 

```



* These provide \*\*\~340 \* 10^38\*\*(almost infinite) unique addresses.



\### Public vs. Private Addresses



* Not every IP address is reachable from the open internet:



* Private IP addresses are used inside your home or campus Wi-Fi (e.g., 192.168.x.x, 10.x.x.x, 172.16.x.x–172.31.x.x in IPv4, or fc00::/7 in IPv6).



* Public IP addresses are unique across the entire internet and are assigned by your ISP.



* Loopback address (127.0.0.1 in IPv4, ::1 in IPv6) always points back to your own machine (localhost).





\### Command: `ip a`



```text

1: lo: <LOOPBACK,UP,LOWER\_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000

&#x20;   link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00

&#x20;   inet 127.0.0.1/8 scope host lo

&#x20;      valid\_lft forever preferred\_lft forever

&#x20;   inet 10.255.255.254/32 brd 10.255.255.254 scope global lo

&#x20;      valid\_lft forever preferred\_lft forever

&#x20;   inet6 ::1/128 scope host proto kernel\_lo

&#x20;      valid\_lft forever preferred\_lft forever

2: eth0: <BROADCAST,MULTICAST,UP,LOWER\_UP> mtu 1500 qdisc mq state UP group default qlen 1000

&#x20;   link/ether 00:15:5d:70:1f:3f brd ff:ff:ff:ff:ff:ff

&#x20;   altname enx00155d701f3f

&#x20;   inet 172.29.4.214/20 brd 172.29.15.255 scope global eth0

&#x20;      valid\_lft forever preferred\_lft forever

&#x20;   inet6 fe80::215:5dff:fe70:1f3f/64 scope link proto kernel\_ll

&#x20;      valid\_lft forever preferred\_lft forever

```



\### What to focus on the output screen:-

* \*\*lo (Loopback interface)\*\*: Your virtual self-test interface. It holds 127.0.0.1/8 and ::1/128 (scope host), plus a WSL2-specific 10.255.255.254/32 entry used for internal forwarding. Its MTU is 65536 because traffic never leaves the kernel. MTU - it is nothing but the largest packet size that a network interface can send in one single piece without breaking it up.



* \*\*eth0\*\* (Virtual Ethernet / WSL2 NAT): UP and LOWER\_UP mean the link is active, with a standard 1500-byte MTU.



* \*\*MAC address\*\* (link/ether): 00:15:5d:70:1f:3f is the Layer 2 hardware address (Hyper-V/WSL2 virtual NIC prefix). MAC (Media Access Control) addess is a unique address that is embedded in your laptop or device that you have and is used to give output on that device .



* \*\*IPv4\*\* (inet): 172.29.4.214/20 is a private IPv4 address inside the 172.16.0.0/12 range .



* \*\*IPv6\*\* (inet6): fe80::215:5dff:fe70:1f3f/64 (scope link) is an auto-generated link-local IPv6 address—useful on the local segment, not directly routable on the public internet.





\### Command: `ping -c 2 1.1.1.1`



```text

PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.

64 bytes from 1.1.1.1: icmp\_seq=1 ttl=56 time=5.44 ms

64 bytes from 1.1.1.1: icmp\_seq=2 ttl=56 time=5.30 ms



\--- 1.1.1.1 ping statistics ---

2 packets transmitted, 2 received, 0% packet loss, time 2005ms

rtt min/avg/max/mdev = 5.304/5.453/5.613/0.126 ms

```

* `ping <target>` - The ping command is used when we want to test whether a connection to a remote resource is possible.



* \*\*Target \& payload\*\*: ping sent ICMP echo requests to 1.1.1.1 (Cloudflare's public resolver) with 56 bytes of payload data, which becomes 84 bytes on the wire once IP + ICMP headers are included.



* \*\*Replies \& sequence numbers\*\*: icmp\_seq=1 and icmp\_seq=2 both came back with 64 bytes of ICMP data, showing the destination is reachable.Basically telling connection can be made.



* \*\*TTL\*\* (ttl=56): \*\*Time to Live\*\* decrements by 1 at each router hop so stuck packets don't loop forever. Starting from a common default like 64 (Linux/macOS), a ttl=56 roughly suggests around 8 hops were crossed (though exact hop counts can vary with routing/asymmetric paths).



* \*\*Latency\*\* (time=5.44 ms, 5.30 ms): Round-trip time (RTT) is only \~5 ms, which is very fast—and note that if you stop early (Ctrl+C) instead of using -c, you won't see the summary stats line at the bottom.





\## 2. Ports \& Transport Protocols (TCP vs. UDP)



If an IP address is the building's street address, a \*\*port\*\* is the apartment or door number that routes traffic to the right service (0–65535).

If a sever is a huge building , then a port is basically doors in that building in which resources lay.



\* \*\*Well-known ports (0–1023):\*\* e.g., `22` (SSH), `53` (DNS), `80` (HTTP), `443` (HTTPS)

\* \*\*Registered / ephemeral ports:\*\* used by apps and outgoing client connections



\### TCP vs. UDP

* Once an IP address gets packets to the right machine, these protocols decide how data is packaged and delivered to the right application port. These are the 2 main Transport layer protocols.





\* \*\*TCP:\*\* (Transmission Control Protocol)

* It requires an established connection first which is done by a 3 step handshake: SYN → SYN-ACK → ACK (will exaplain in the diagram).
* It always adjusts its sending speed of packets so that there is no loss of data and gives more accuracy rather than speed
* Used in data transfers where accuracy is needed rather than speed ex: File or Doc transfer
* Connection-oriented, reliable, ordered, retransmits drops (HTTP/HTTPS, SSH).





\* \*\*UDP:\*\* (User Datagram Protocol)

* It is connectionless and packets of data are essentially thrown at the receiving computer -- if it can't keep up then that's its problem.It does not care
* It us really fast and used for fast data transfers like audio or video calls but it may loose data packets if receiver is not good enough ; like in Zoom calls when img becomes pixelated and audio cracks .
* Connectionless, low-overhead, faster for real-time/query traffic (DNS, gaming, streaming).





\### Command: `ss -tulnp`



```text

Netid       State         Recv-Q        Send-Q                Local Address:Port               Peer Address:Port       Process

udp         UNCONN        0             0                        127.0.0.54:53                      0.0.0.0:\*

udp         UNCONN        0             0                     127.0.0.53%lo:53                      0.0.0.0:\*

udp         UNCONN        0             0                    10.255.255.254:53                      0.0.0.0:\*

udp         UNCONN        0             0                         127.0.0.1:323                     0.0.0.0:\*

udp         UNCONN        0             0                         127.0.0.1:323                     0.0.0.0:\*

udp         UNCONN        0             0                             \[::1]:323                        \[::]:\*

udp         UNCONN        0             0                             \[::1]:323                        \[::]:\*

tcp         LISTEN        0             4096                  127.0.0.53%lo:53                      0.0.0.0:\*

tcp         LISTEN        0             4096                     127.0.0.54:53                      0.0.0.0:\*

tcp         LISTEN        0             1000                 10.255.255.254:53                      0.0.0.0:\*

```





\### What to focus on:

* Local-only exposure: Every entry binds to loopback (127.0.0.x, ::1) or WSL2's internal 10.255.255.254 address—nothing is exposed on 0.0.0.0 for external networks.



* DNS on port 53: Both UDP (UNCONN) and TCP (LISTEN) are present for name resolution.



* Time sync on port 323: IPv4 and IPv6 localhost listeners are both active.



* Missing Process column: Normal when ss cannot read the owning process details in the current shell/namespace.







\## 3. DNS (How Names Become IPs)



DNS is another protocol under TCP , Humans remember domain names like `example.com`, but computers need IP addresses like `93.184.216.34` to route packets. \*\*DNS (Domain Name System)\*\* is the phonebook of the internet that translates domain names into IP addresses. It convert these names of domain into IP addresses which can be used to route packets.



\### DNS Lookup Order

When you type a URL into your browser, your computer checks in this order:

1\. \*\*Local Hosts File\*\* (`/etc/hosts`) — manual IP-to-domain overrides (checked first).

2\. \*\*Local DNS Cache\*\* — remembers recent lookups until their \*\*TTL\*\* (Time To Live) expires.

3\. \*\*Recursive DNS Server\*\* — usually your ISP/router, Cloudflare (`1.1.1.1`), or Google (`8.8.8.8`).

4\. \*\*Root → TLD → Authoritative Name Server\*\* — finds the official DNS record and sends the IP back.



\### Common DNS Record Types

| Record | Purpose |

| :--- | :--- |

| \*\*A\*\* | Maps a domain to an \*\*IPv4\*\* address |

| \*\*AAAA\*\* | Maps a domain to an \*\*IPv6\*\* address |

| \*\*CNAME\*\* | Alias pointing one domain name to another |

| \*\*MX\*\* | Mail server responsible for receiving email |



\### Command: `dig example.com @1.1.1.1`

* When you visit a website in your web browser this all happens automatically, but we can also do it manually with a tool called dig
* Dig allows us to manually query DNS servers of our choice for information about domains



```text

; <<>> DiG 9.20.24-1ubuntu0.5-Ubuntu <<>> example.com @1.1.1.1

;; global options: +cmd

;; Got answer:

;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 31765

;; flags: qr rd ra ad; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1



;; OPT PSEUDOSECTION:

; EDNS: version: 0, flags:; udp: 1232

; COOKIE: 5716935f46d7871a010000006b34e680c1764ecf81659bba (good)

;; QUESTION SECTION:

;example.com.                   IN      A



;; ANSWER SECTION:

example.com.            251     IN      A       172.66.147.243

example.com.            251     IN      A       104.20.23.154



;; Query time: 4 msec

;; SERVER: 1.1.1.1#53(1.1.1.1) (UDP)

;; WHEN: Wed Dec 30 11:09:52 UTC 2026

;; MSG SIZE  rcvd: 100

```



\### What to focus on:

\* \*\*`status: NOERROR`:\*\* The lookup succeeded with no DNS error codes.

\* \*\*Flags (`qr rd ra ad`):\*\* Query response (`qr`), recursion desired/available (`rd`, `ra`), and DNSSEC authenticated data (`ad`).

\* \*\*`ANSWER SECTION`:\*\* Returned \*\*2\*\* IPv4 `A` records (`172.66.147.243` and `104.20.23.154`), meaning `example.com` can load-balance/fail over across multiple IPs.

\* \*\*TTL (`251` seconds):\*\* Both records remain valid in cache for about 4 minutes and 11 seconds before re-querying.

\* \*\*Resolver \& speed:\*\* Answered over `UDP` port `53` by `1.1.1.1` in `4 msec` (100-byte response, EDNS UDP buffer size `1232`).





\## 4. HTTP \& HTTPS (How Web Requests Work)



* \*\*HTTP\*\* (Hyper Text Transfer Protocol) : HTTP messages are packets of data exchanged between a user (the client) and the web server. These messages are very important for understanding how web applications work because they show how users' requests and the server's responses are communicated.

&#x20;  There are two types of HTTP messages:



&#x20;  HTTP Requests: Sent by the user to trigger actions on the web application.

&#x20;  HTTP Responses: Sent by the server in response to the user’s request.



* \*\*HTTPS\*\* : Is nothing but a secure form of HTTP so the data is encrypted and cannot be stolen or tampered with in between the request.



Once DNS returns an IP address, your browser or terminal connects to the server (usually on port `80` for \*\*HTTP\*\* or port `443` for \*\*HTTPS\*\*), negotiates \*\*TLS\*\* encryption (for HTTPS), and sends an \*\*HTTP request\*\* (like `GET /`). The server then replies with a status code, headers, and the page content.

\*\*GET /\*\* - is request used to retrieve data from a server

\*\*POST /\*\* - is request that is used to create or update resource on the server.



\### Common HTTP Status Codes

| Code | Meaning |

| :--- | :--- |

| \*\*`200 OK`\*\* | Request succeeded |

| \*\*`301 / 302`\*\* | Redirect to another URL |

| \*\*`403 Forbidden`\*\* | Server understood, but refused access |

| \*\*`404 Not Found`\*\* | The requested resource doesn't exist |

| \*\*`500 Internal Server Error`\*\* | Something broke on the server side |

* These Status Codes tells you whether a web request succeeded , redirected  or failed .



\### Command: `curl -v https://example.com -o /dev/null`

* curl in general is used to make HTTP request from given domain name to display the detailed connection along with the webpage html body.
* The command curl -v https://example.com -o /dev/null makes an HTTP request to https://example.com, displays detailed connection and header logs, and discards the webpage body.



```text

\* Host example.com:443 was resolved.

\* IPv6: 2606:4700:10::6814:179a, 2606:4700:10::ac42:93f3

\* IPv4: 172.66.147.243, 104.20.23.154

\*   Trying \[2606:4700:10::6814:179a]:443...

\* Immediate connect fail: Network is unreachable

\*   Trying 172.66.147.243:443...

\* SSL connection using TLSv1.3 / TLS\_AES\_256\_GCM\_SHA384

\* ALPN: server accepted h2

\* SSL certificate verified via OpenSSL.

\* Established connection to example.com (172.66.147.243 port 443) from 172.29.4.214 port 45946

> GET / HTTP/2

> Host: example.com

> User-Agent: curl/8.18.0

> Accept: \*/\*

< HTTP/2 200

< content-type: text/html; charset=utf-8

< server: cloudflare

< cf-cache-status: HIT

< cf-ray: a720a4c24b7f4700-DEL

< alt-svc: h3=":443"; ma=86400

```



\### What to focus on:

\* \*\*`Trying <IP>:443...` / `Connected`:\*\* Shows the TCP 3-way handshake connecting to port `443`. (SYN -> SYN-ACK -> ACK)

\* \*\*TLS / SSL handshake lines:\*\* Certificate verification and negotiated protocol (`ALPN`, TLS version).

\* \*\*`>` lines (Outgoing Request):\*\* What your client sent (e.g., `GET / HTTP/2`, `Host: example.com`).

\* \*\*`<` lines (Incoming Response):\*\* Server status code (e.g., `HTTP/2 200`), `content-type`, and headers.





## 5. Packet Capture with Wireshark

### Introduction to Wireshark and Packet Analysis

Wireshark is a free, open-source network protocol analyzer (packet sniffer) used to capture, inspect, and troubleshoot traffic moving across a network. Instead of guessing what happened between `ip a`, `dig`, and `curl`, **packet analysis** lets you see the actual frames on the wire—verifying source/destination addresses, ports, flags, DNS answers, and TLS/HTTP handshakes.
pcap : packet capture

Once you pick a network interface (such as Wi-Fi, Ethernet, or loopback) and start capturing, Wireshark records traffic into `pcapng` (or `pcap`) files and organizes the window into three panes:
- **Packet List (top):** Summary table of captured frames (time, delta, source/destination IP, protocol, length, and info).
- **Packet Details (middle):** Layered protocol dissection (`Ethernet II` → `IPv4` → `UDP`/`TCP` → `DNS`/`TLS`/`HTTP`).
- **Packet Bytes (bottom):** Raw hexadecimal and ASCII representation of the selected frame.

In practice, display filters (`dns`, `http`, `tls`, `tcp.port == 443`) cut through background noise, and features like **Follow Stream** (e.g., Follow HTTP/TCP Stream) let you reconstruct full conversations when investigating requests or troubleshooting failures.

![Wireshark capture](./images/wireshark-capture.png)

- **Filter used:** `dns`
- **Key takeaway:** Captured `194` DNS packets on Wi-Fi (`0%` dropped), showing `192.168.1.104` querying `192.168.1.1` over UDP/53 (e.g., source port `57455` on packet 99) and receiving `HTTPS`, `CNAME`, and `A` responses such as `216.239.32.3` and `142.250.193.131`.



\## 6. Practical Exercises



1\. \*\*Identify the scope:\*\* What does `127.0.0.1` vs. `172.29.4.214` represent?

&#x20;  <details><summary>Answer</summary>Loopback (localhost) vs. private IPv4 in `172.16.0.0/12`.</details>

2\. \*\*Check TTL:\*\* In `dig`, what does the `251` TTL mean?

&#x20;  <details><summary>Answer</summary>Seconds the record can stay cached before re-querying.</details>

3\. \*\*Protocol check:\*\* Which protocol is connectionless and prioritizes speed over guaranteed delivery (TCP or UDP)?

&#x20;  <details><summary>Answer</summary>UDP.</details>

4\. \*\*Port role:\*\* Which port is used for HTTPS traffic?

&#x20;  <details><summary>Answer</summary>Port `443`.</details>

5\. \*\*IPv4 Lookups:\*\* `ping muirlandoracle.co.uk` what is IPv4 address?

&#x20;  <details><summary>Answer</summary>217.160.0.152</details>



\## Mistakes I Made



\- Left opening ```` ``` ```` blocks unclosed while pasting IPv6 diagrams and command outputs—swallowing later headings until I checked the Markdown preview.

\- Typed `1.1.1.` instead of `1.1.1.1` in the CLI/heading before catching the missing octet.

\- Tried to think of `dig` on its own, when it actually ships as part of the DNS utilities package (`dnsutils` / `bind9-dnsutils` on Ubuntu WSL2).

\- Ran commands early on that surfaced local/private interface addresses (`172.29.4.214`, `10.255.255.254`) and edge/region metadata (such as Cloudflare `DEL` headers in `curl -v`), reminding me to review and redact before pushing to GitHub.

\- Stopped early with `Ctrl+C` during initial `ping` testing without `-c` and missed the summary statistics at the bottom.

\- Almost committed the diagram's `<!-- ... -->` prompt comment and an unclosed `curl -v` fence in the draft.































