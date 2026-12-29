# 01 — Computer Science Fundamentals (Part 1 of 2)

> **Part 1A covers:** How the Internet Works · Client-Server Architecture · HTTP & HTTPS · DNS · TCP & UDP · IP Addresses & Ports · OSI Model · Network Protocols
> **Next (Part 1B):** REST, WebSockets, OS Fundamentals, Processes & Threads, Concurrency, Memory, CPU & I/O, Linux

---

## Is part mein kya hai

| # | Topic | Kyun zaroori hai (interview mein) |
|---|---|---|
| 1 | How the Internet Works | "Browser mein URL daalo to kya hota hai?" — sabse famous question |
| 2 | Client-Server Architecture | Har system design ka base |
| 3 | HTTP & HTTPS | Har API, har web app isi pe chalta hai |
| 4 | DNS | Load balancing, CDN, multi-region sab DNS se judte hain |
| 5 | TCP & UDP | Protocol choose karna (chat vs video call vs gaming) |
| 6 | IP Addresses & Ports | Networking ki bhasha: NAT, CIDR, VPC ke liye base |
| 7 | OSI Model | L4 vs L7 load balancer samajhne ke liye |
| 8 | Network Protocols | ARP, DHCP, ICMP, BGP, SMTP, SSH — ek-ek line ka clarity |

**Note:** Ye sirf "system design interview ke liye jitna chahiye" utna networking hai, poora Computer Networks ka course nahi.

---
---

# Topic 1: How the Internet Works

## 1. Ye kya hai? (Simple definition)

Internet **lakhon-karodon networks ka ek bada network** hai jo ek common language (**IP protocol**) bolte hain. Tumhara data chhote-chhote tukdon (**packets**) mein toot-ta hai, alag-alag **routers** se guzarta hai, aur destination par wapas jud jaata hai.

Internet ≠ Web. **Web (WWW)** Internet ke upar chalne wali ek service hai (websites). Email, WhatsApp, online games bhi Internet use karte hain, par "web" nahi hain.

## 2. Real-life analogy

**India Post / Delhivery ka courier network** socho:

- Tum ek badi book bhejna chahte ho. Courier wale use **kai chhote parcels** mein tod dete hain.
- Har parcel par **destination address** (IP address) likha hota hai.
- Parcels alag-alag **sorting hubs** (routers) se hote hue jaate hain. Koi Nagpur se, koi Hyderabad se.
- Destination par sab parcels **dobara jod** diye jaate hain.
- Agar koi parcel kho jaye, to dobara bhej sakte hain.

Yahi packet switching hai.

## 3. Ye zaroori kyun hai? (Problem it solves)

Agar Internet na ho ya ye design na ho, to:

- Har do computers ke beech **dedicated wire** chahiye hoga (impossible).
- Ek line toot gayi to poora communication band.
- Line ek hi call ke liye **reserved** rahegi, chahe tum kuch bol rahe ho ya nahi (wastage).

Packet switching ye teeno problems solve karta hai: **sharing, resilience, efficiency**.

## 4. Kaise kaam karta hai? (How it works)

### Basic picture

```
 Tumhara Phone/Laptop
        │  (WiFi / Mobile data)
        ▼
 Home Router  ──►  ISP (Jio / Airtel / ACT)
                        │
                        ▼
              Internet Backbone (bade ISPs, undersea cables)
                        │
         ┌──────────────┼──────────────┐
         ▼              ▼              ▼
   IXP (exchange)   CDN Edge      Cloud Data Center
                                  (AWS / GCP / Azure)
                                       │
                                       ▼
                                  Tumhara Server
```

### Step by step: ek packet ka safar

1. **Data tukdon mein toot-ta hai.** Ek photo upload karoge to wo hazaron packets banegi (har packet roughly 1500 bytes tak; Ethernet ka standard MTU).
2. **Har packet par header lagta hai:** source IP, destination IP, sequence info.
3. **Router next hop decide karta hai.** Router ke paas routing table hoti hai: "Is destination ke liye agla router kaun sa?" Router ko poora raasta nahi pata hota, sirf **agla kadam**.
4. **Packets alag raaston se ja sakte hain.** Isliye order mein na aana normal hai.
5. **Destination par reassemble hota hai.** Reassembly aur retransmission ka kaam upar ka layer (TCP) karta hai.

### Bade players

| Component | Kaam |
|---|---|
| **ISP** | Tumhe Internet se jodta hai (Jio, Airtel, BSNL) |
| **Backbone / Tier-1 networks** | Duniya bhar ke bade ISPs ko jodne wali high-speed lines (undersea cables sahit) |
| **IXP (Internet Exchange Point)** | Jagah jahan alag-alag networks seedha ek dusre se connect hote hain (traffic sasta aur tez) |
| **CDN** | Content ko user ke paas cache karke rakhta hai (Section 6/17 mein detail) |
| **Data center** | Jahan servers rakhe hote hain |

### Latency kahan se aati hai? (design ke liye bahut kaam ki cheez)

```
Total latency = Propagation + Transmission + Processing + Queuing
```

| Part | Matlab | Control kar sakte ho? |
|---|---|---|
| **Propagation delay** | Signal ko distance tay karne mein lagne wala time (fibre mein roughly 200,000 km/s) | Sirf server ko user ke paas rakh kar |
| **Transmission delay** | Data ko wire par dalne ka time (size / bandwidth) | Payload chhota karo, compress karo |
| **Processing delay** | Router/server ka packet process karna | Efficient code, hardware |
| **Queuing delay** | Router ki line mein wait karna (congestion) | Traffic kam karo, load balance karo |

**Rough number (approximation):** Mumbai se US East Coast ka distance lagbhag 12,000-13,000 km hai. Sirf light ki speed (fibre mein) ke hisaab se one-way minimum ~60 ms lagega. Real RTT (round trip time) isse kaafi zyada hota hai, aksar 200 ms ke aas-paas, kyunki raasta seedha nahi hota. **Physics ko hum cheat nahi kar sakte**, isliye global products mein servers users ke paas lagte hain.

### Sabse famous question: "Browser mein google.com type karne par kya hota hai?"

```
 1. Browser URL parse karta hai (scheme=https, host=google.com, port=443)
 2. Browser cache / OS cache check  ──► IP mil gaya? Skip step 3
 3. DNS resolution   ──► google.com → 142.250.x.x          (Topic 4)
 4. TCP 3-way handshake  (client ↔ server, port 443)       (Topic 5)
 5. TLS handshake   ──► encrypted channel ready            (Topic 3)
 6. HTTP request bheja:  GET / HTTP/2                      (Topic 3)
 7. Server side:  Load Balancer → Web server → App → Cache/DB
 8. HTTP response wapas aaya (HTML)
 9. Browser HTML parse karta hai, CSS/JS/images ke liye
    aur requests karta hai (parallel), page render karta hai
```

> **Tip:** Is flow ko ek baar copy mein khud likh ke practice karo. Interviewer har step par "aur andar jao" bol sakta hai (DNS kaise? TCP kaise? TLS kaise?). Is part ke baaki topics wahi "andar jao" wale hain.

Beech mein ek chhota hidden step: tumhara laptop **ARP** se router ka MAC address pata karta hai (Topic 8), aur router **NAT** karke private IP ko public IP mein badalta hai (Topic 6).

## 5. Types / Variants / Key concepts

**Packet switching vs Circuit switching**

| | Packet Switching (Internet) | Circuit Switching (purani phone line) |
|---|---|---|
| Path | Har packet alag raasta le sakta hai | Poora path call ke liye reserve |
| Efficiency | Bandwidth shared, zyada efficient | Bekaar baithi line bhi reserved |
| Failure | Ek link toote to reroute | Call drop |
| Quality guarantee | Best effort, guarantee nahi | Fixed quality |
| Delay | Variable (jitter) | Fixed |

**Bandwidth vs Latency vs Throughput** (bahut confuse hote hain)

| Term | Matlab | Analogy (highway) |
|---|---|---|
| **Bandwidth** | Maximum data jo ek link le ja sakti hai | Highway ki lanes ki sankhya |
| **Latency** | Ek packet ko A se B jaane mein time | Ek gaadi ko Delhi-Jaipur pahunchne mein time |
| **Throughput** | Actual data jo asal mein pahunch raha hai | Ek ghante mein asal mein kitni gaadiyan pahunchi |

(Detail Section 3 mein, "Latency & Throughput" topic.)

## 6. Trade-offs

**Packet switching ke fayde:** resilient, efficient, scalable.
**Nuksan:** guarantee nahi (packet loss, delay, out-of-order). Is kami ko upar ke protocols (TCP) handle karte hain.

**Design lessons:**
- Distance = latency. User ke paas server/CDN rakho.
- Network unreliable hai. Hamesha timeouts, retries aur failures ke liye design karo (Section 11).

## 7. Real-world usage

- **Google** ka apna private global backbone network hai, jisse wo apne data centers ko jodta hai (public internet par nirbhar kam).
- **Netflix** apne **Open Connect** appliances ISPs ke andar rakhta hai taaki video user ke ISP se hi mil jaye.
- **CDNs** (Cloudflare, Akamai) duniya bhar mein edge locations rakhte hain.

## 8. Code

Network ka time khud napo (DNS vs TCP connect time):

```python
import socket
import time

host = "example.com"

# 1) DNS lookup ka time
t0 = time.perf_counter()
ip = socket.gethostbyname(host)
t1 = time.perf_counter()

# 2) TCP connection (handshake) ka time
sock = socket.create_connection((ip, 80), timeout=5)
t2 = time.perf_counter()
sock.close()

print(f"IP: {ip}")
print(f"DNS lookup  : {(t1 - t0) * 1000:.1f} ms")
print(f"TCP connect : {(t2 - t1) * 1000:.1f} ms")
```

Command line se raasta dekhna:

```bash
ping example.com            # reachability + RTT
traceroute example.com      # Linux/Mac: kaun se routers se guzra
tracert example.com         # Windows
```

## 9. Common mistakes / misconceptions

| Galat soch | Sahi baat |
|---|---|
| "Internet = WWW" | Web ek service hai, Internet poora network hai |
| "Internet = WiFi" | WiFi sirf tumhare device ko router se jodta hai |
| "Packets ek hi raaste se jaate hain" | Alag raaste ho sakte hain, order bhi badal sakta hai |
| "Zyada bandwidth = kam latency" | Bandwidth aur latency alag cheezein hain |
| "Network reliable hota hai" | Hamesha fail hone ka assume karo (fallacies of distributed computing) |

## 10. Interview Corner

**Q1. Browser mein URL type karne par kya hota hai?**
> "Pehle browser URL parse karke cache check karta hai. Phir DNS se domain ka IP aata hai. Uske baad us IP ke port 443 par TCP handshake hota hai, phir TLS handshake se encrypted channel banta hai. Phir browser HTTP request bhejta hai, jo load balancer se hote hue web/app server tak jaati hai, jo cache ya database se data laakar response deta hai. Browser HTML parse karke baaki resources fetch karta hai aur page render karta hai."

**Q2. Packet switching kya hai? Circuit switching se kaise alag hai?**
> "Packet switching mein data chhote packets mein tootkar alag-alag raaston se jaata hai aur destination par jodta hai. Isme bandwidth shared hoti hai, to efficient hai, aur link fail ho to reroute ho jaata hai. Circuit switching mein path call ke liye reserved hota hai, to quality guaranteed hoti hai par resources waste hote hain."

**Q3. Latency, bandwidth aur throughput mein difference?**
> "Bandwidth link ki maximum capacity hai, latency ek packet ke pahunchne ka time, aur throughput asal mein jitna data per second deliver ho raha hai. Highway analogy: bandwidth = lanes, latency = ek gaadi ka travel time, throughput = ghante mein pahunchi gaadiyan."

**Q4. Packets out-of-order kyun aate hain?**
> "Kyunki har packet independently route hota hai aur alag path le sakta hai. Isliye TCP jaise upper layer sequence numbers se unhe sahi order mein jodta hai."

**Q5. CDN/edge servers ka kya role hai?**
> "Propagation delay kam karne ke liye content user ke paas cache karna. Distance latency ka bada hissa hai, aur wo software se kam nahi hota."

**Q6. Router aur switch mein kya difference hai?**
> "Switch ek hi LAN ke andar MAC address ke basis par frames forward karta hai (Layer 2). Router alag-alag networks ko jodta hai aur IP address ke basis par packets forward karta hai (Layer 3)."

**Follow-up / trap questions:**
- *"Bandwidth double kar de to latency aadhi ho jaayegi?"* → **Nahi.** Latency mein propagation delay hota hai jo distance par depend karta hai. Bandwidth sirf transmission delay ko affect karta hai, wo bhi bade data ke liye.
- *"Mumbai se US ka server, 50 ms response kyun nahi mil sakta?"* → Physics. Light ki speed fibre mein limited hai, isliye multi-region deployment ya CDN chahiye.

**Design mein kaise bring karein:**
> "Users globally hain, to network latency important hai. Main static content CDN se serve karunga aur servers users ke nazdeek regions mein rakhunga. Network ko unreliable maanke timeouts aur retries bhi design karunga."

## 11. Quick Revision

- Internet = networks ka network, data **packets** mein, **routers** hop-by-hop forward karte hain.
- Packets alag raaste le sakte hain, order guarantee nahi. TCP upar se sahi karta hai.
- Latency = propagation + transmission + processing + queuing. **Distance sabse bada, aur control se bahar.**
- Bandwidth ≠ latency ≠ throughput.
- URL flow: **DNS → TCP → TLS → HTTP → server → response → render.**
- CDN/edge = latency kam karne ka standard tareeka.

---
---

# Topic 2: Client-Server Architecture

> Ye topic Section 2 mein dobara aayega. **Poori detail yahin hai.** Wahan sirf naye angle (3-tier, layers) add honge.

## 1. Ye kya hai? (Simple definition)

Ek taraf **client** hota hai jo kaam **maangta** hai (request), dusri taraf **server** jo kaam **karke deta** hai (response). Client aur server alag machines (ya alag processes) hote hain jo network par baat karte hain.

## 2. Real-life analogy

**Restaurant:**
- **Customer** = client (order deta hai).
- **Waiter** = network (request le jaata hai, response laata hai).
- **Kitchen** = server (khana banata hai, data/logic yahin hai).
- Ek kitchen **hazaron customers** ko serve karti hai, aur customer ko ye nahi pata kitchen mein kaise banta hai.

**Zomato** mein: tumhara app = client, Zomato ke servers = server.

## 3. Ye zaroori kyun hai? (Problem it solves)

Agar sab kuch tumhare phone par hota (koi server nahi):

- Data **har user ke paas alag** hota. Ek user ka order dusre ko dikhega kaise?
- Business logic (pricing, payment) user ke haath mein hota, to **hack/cheat** kar sakta.
- Update karna ho to **har user ka app** update karna padta.
- Phone ki limited power: bada computation, search, recommendation sab phone par possible nahi.

Client-Server se: **centralized data, centralized control, aur shared resources.**

## 4. Kaise kaam karta hai? (How it works)

```
   ┌──────────┐   1. Request (HTTP/TCP)    ┌──────────┐
   │  CLIENT  │ ─────────────────────────► │  SERVER  │
   │ (Browser,│                            │ (Process │
   │  App)    │ ◄───────────────────────── │  + Data) │
   └──────────┘   2. Response              └──────────┘
```

1. Server ek **port par listen** karta hai (jaise 443).
2. Client server ke **IP/domain + port** par connect karta hai.
3. Client **request** bhejta hai ("mera profile do").
4. Server **process** karta hai (DB query, calculation) aur **response** deta hai.
5. Connection band ya reuse ho jaata hai.

**Zaroori baat:** Client aur server **roles** hain, machines ke type nahi. Ek hi machine ek jagah server aur dusri jagah client ho sakti hai:

```
Browser ──► App Server ──► Database Server
 (client)   (server for browser,   (server)
             client of DB)
```

## 5. Types / Variants / Key concepts

**Kitna kaam client karta hai?**

| Type | Matlab | Example |
|---|---|---|
| **Thin client** | Client sirf UI dikhata hai, logic server par | Purani server-rendered websites |
| **Thick/Fat client** | Client par kaafi logic aur kabhi kabhi local data | Mobile apps, SPAs (React), games |

**Tiers (short mein, detail Section 2 mein):**
- **2-tier:** Client ↔ Database (seedha)
- **3-tier:** Client ↔ App Server ↔ Database (industry standard)

**Stateless vs Stateful server (short mein):**
- **Stateless:** Har request apne aap mein complete, server kuch yaad nahi rakhta (scale karna aasan).
- **Stateful:** Server client ki history yaad rakhta hai (scale karna mushkil). Detail Section 2 mein.

## 6. Trade-offs

| | Client-Server | Peer-to-Peer (P2P) |
|---|---|---|
| Control | Centralized, easy | Decentralized |
| Security/Auth | Aasan (ek jagah check) | Mushkil |
| Scalability | Server ko scale karna padta hai (cost) | Naye peers = naya capacity |
| Single point of failure | Haan, server down to sab down | Nahi |
| Cost | Server infra ka kharcha | Kam |
| Examples | Web apps, banking, WhatsApp | BitTorrent |

**Kab use karein:** Lagbhag har product (login, payment, data consistency chahiye).
**Kab nahi:** Jab central server ka cost/legal/censorship issue ho aur data sync critical na ho (file sharing).

**Client-server ki sabse badi kamzori: server = single point of failure aur bottleneck.** Isi se aage load balancing, replication, caching aate hain.

## 7. Real-world usage

- Lagbhag saari web aur mobile apps: IRCTC, Zomato, UPI apps (client = app, server = bank/NPCI side systems).
- **WhatsApp:** Messages tumhare phone se **server** tak jaate hain, aur server unhe dusre user ke phone tak pahunchata hai. Direct phone-to-phone nahi.
- **BitTorrent** P2P ka classic example hai.

## 8. Code

Ek simple **TCP echo server aur client** (runnable). Server text ko UPPERCASE karke wapas deta hai.

**server.py**

```python
import socket
import threading

HOST, PORT = "127.0.0.1", 5000

def handle_client(conn, addr):
    """Ek client ki baat sambhalta hai (alag thread mein)."""
    print(f"[+] Connected: {addr}")
    with conn:
        while True:
            data = conn.recv(1024)          # client ka message padho
            if not data:                    # empty = client ne connection band kiya
                break
            conn.sendall(data.upper())      # response bhejo
    print(f"[-] Disconnected: {addr}")

def main():
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as server:
        server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
        server.bind((HOST, PORT))           # port se bind
        server.listen()                     # connections ka wait
        print(f"Server listening on {HOST}:{PORT}")
        while True:
            conn, addr = server.accept()    # naya client aaya
            threading.Thread(target=handle_client,
                             args=(conn, addr), daemon=True).start()

if __name__ == "__main__":
    main()
```

**client.py**

```python
import socket

with socket.create_connection(("127.0.0.1", 5000)) as s:
    s.sendall(b"hello server")
    print("Server ne kaha:", s.recv(1024).decode())   # HELLO SERVER
```

Pehle `python server.py`, phir dusre terminal mein `python client.py`. Ye wahi cheez hai jo har web server andar se karta hai (bas HTTP ke rules ke saath).

## 9. Common mistakes / misconceptions

| Galat soch | Sahi baat |
|---|---|
| "Server = koi bada physical computer" | Server ek **role/process** hai, VM, container ya laptop par bhi ho sakta hai |
| "Client = browser" | Mobile app, CLI, doosra server, IoT device, sab client ho sakte hain |
| "Ek server hamesha server hi hota hai" | App server DB ka client hota hai |
| "Server sab sambhal lega" | Ek server ki limit hoti hai (CPU, memory, connections) |

## 10. Interview Corner

**Q1. Client-server architecture samjhao.**
> "Client request bhejta hai, server process karke response deta hai. Server centralized data aur logic rakhta hai aur kai clients ko serve karta hai. Ye roles hain, machine types nahi, to app server DB ke liye client ban jaata hai."

**Q2. Client-server aur peer-to-peer mein kya difference hai?**
> "Client-server mein roles fixed hain aur control centralized hai. P2P mein har node client aur server dono hai. Client-server mein security aur consistency aasan hai par server single point of failure aur cost hai. P2P mein resilience zyada hai par control aur consistency mushkil."

**Q3. Thin client aur thick client mein difference?**
> "Thin client sirf UI dikhata hai aur logic server par hota hai. Thick client par logic aur kabhi data bhi hota hai, jaise mobile app ya React SPA. Thick client se server load kam hota hai par security aur updates ka dhyaan rakhna padta hai."

**Q4. Client ko hum trust kyun nahi kar sakte?**
> "Client user ke control mein hota hai, use modify kiya ja sakta hai. Isliye validation, authorization aur pricing jaisa logic hamesha server par bhi enforce karna chahiye."

**Q5. Ek server millions of users ko kaise handle kare?**
> "Ek server limited hai. Hum horizontal scaling karte hain: kai servers ko load balancer ke peeche rakhte hain, server ko stateless rakhte hain, aur caching/replication use karte hain. (Detail aage ke sections mein.)"

**Q6. Server down ho jaaye to kya hota hai?**
> "Single server hai to poori service down. Isliye redundancy, multiple servers, health checks aur failover chahiye."

**Follow-up / trap:**
- *"Kya WhatsApp P2P hai kyunki 'end-to-end encrypted' hai?"* → **Nahi.** E2E encryption ka matlab server message ko padh nahi sakta, par message server se hokar hi jaata hai. Architecture client-server hai.
- *"Server ko kitne clients handle karne chahiye?"* → Depend karta hai (CPU, I/O, memory, connection model). Number guess nahi karte, load testing se nikalte hain.

**Design mein kaise bring karein:**
> "High level mein clients hain jo hamare API servers se baat karte hain. Main servers ko stateless rakhunga taaki load balancer ke peeche horizontally scale ho sake, aur single point of failure na rahe."

## 11. Quick Revision

- **Client request karta hai, server response deta hai.** Roles hain, machines nahi.
- Ek machine ek jagah server aur dusri jagah client ho sakti hai.
- Server centralized control deta hai, par **single point of failure + bottleneck** bhi hai.
- Thin client = logic server par, Thick client = logic client par.
- Client par trust mat karo, validation server par bhi.
- Scale ka jawab: **load balancer + stateless servers + cache + replication.**

---
---

# Topic 3: HTTP & HTTPS

> HTTP Methods, Status Codes aur Headers ki **poori detail Section 4** mein aayegi (grouped note). Yahan sirf base aur HTTPS ka concept hai.

## 1. Ye kya hai? (Simple definition)

**HTTP (HyperText Transfer Protocol)** client aur server ke beech baat karne ke **rules** hain. Client ek **request** bhejta hai, server ek **response** deta hai. Ye Application layer ka protocol hai aur TCP (HTTP/3 mein QUIC) ke upar chalta hai.

**HTTPS = HTTP + TLS.** Wahi HTTP, bas **encrypted** aur **verified** channel ke andar.

## 2. Real-life analogy

- **HTTP** = **postcard**. Raaste mein jo bhi uthake padh sakta hai (postman, sorting wala).
- **HTTPS** = **sealed, tamper-proof courier envelope** jis par sender ki verified ID bhi hai. Sirf receiver khol sakta hai, aur koi chhed-chhaad kare to pata chal jaata hai.

## 3. Ye zaroori kyun hai? (Problem it solves)

**HTTP kyun:** Client aur server ko ek **common format** chahiye ("kaunsi cheez maangi, kaise bheji, result kya hai"). Bina standard ke har app apna protocol banata.

**HTTPS kyun:** Plain HTTP mein koi beech mein (public WiFi, ISP, hacker) ye kar sakta hai:
1. **Padh sakta hai** (password, OTP, card number).
2. **Badal sakta hai** (response mein ads/malware daal de).
3. **Fake server ban sakta hai** (tumhe pata hi na chale ki bank ki site nakli hai).

HTTPS teeno rokta hai: **Confidentiality** (koi padh na sake), **Integrity** (badla na jaa sake), **Authentication** (server asli hai).

## 4. Kaise kaam karta hai? (How it works)

### HTTP request/response ka format

**Request:**

```
GET /api/users/42 HTTP/1.1          ← request line: METHOD  PATH  VERSION
Host: api.example.com                ← headers (metadata)
Accept: application/json
Authorization: Bearer <token>
                                     ← khaali line
(body, agar POST/PUT ho)             ← body
```

**Response:**

```
HTTP/1.1 200 OK                      ← status line: VERSION  CODE  REASON
Content-Type: application/json       ← headers
Content-Length: 24
Cache-Control: max-age=60

{"id":42,"name":"Rahul"}             ← body
```

**Teen cheezein yaad rakho:**
1. **Method** (kya karna hai): GET, POST, PUT, DELETE...
2. **Status code** (result kya hua): 200 OK, 404 Not Found, 500 Server Error...
3. **Headers** (extra info): Content-Type, Authorization, Cache-Control...

### HTTP stateless hai

Server **har request ko independent** maanta hai, pichli request yaad nahi rakhta. To login kaise yaad rehta hai? Client har request ke saath **cookie ya token** bhejta hai (detail Section 4: Cookies & Sessions, Section 14: JWT).

### HTTPS ke andar kya hota hai (TLS handshake, simplified)

```
Client                                        Server
  │ ─── 1. ClientHello (supported ciphers) ──► │
  │ ◄── 2. ServerHello + Certificate ───────── │   "Ye mera certificate hai"
  │                                            │
  │ 3. Client certificate verify karta hai     │
  │    (trusted CA ne sign kiya? domain match? │
  │     expire to nahi?)                       │
  │                                            │
  │ ◄── 4. Key exchange: dono milke ─────────► │   ek shared secret key
  │        ek session key banate hain          │   (asymmetric crypto se)
  │                                            │
  │ ═══ 5. Ab saara data session key se ═════► │   (symmetric, fast)
  │        encrypted bheja jaata hai           │
```

**Samajhne wali baatein:**
- **Certificate** = server ka "ID card", jise ek trusted **CA (Certificate Authority)** ne sign kiya hota hai (Let's Encrypt, DigiCert...). Browser mein trusted CAs ki list pehle se hoti hai.
- **Asymmetric crypto** (public/private key) sirf **key exchange/verification** ke liye (slow hai). **Symmetric crypto** (ek shared key) asli data ke liye (fast).
- **TLS 1.3** mein handshake sirf **1 round trip** leta hai (TLS 1.2 mein 2). Isliye modern HTTPS itna slow nahi hota.

(TLS ki aur depth Section 4 aur Section 14 mein.)

## 5. Types / Variants / Key concepts

### HTTP versions

| Version | Key idea | Problem / limitation |
|---|---|---|
| **HTTP/1.0** | Har request ke liye **nayi TCP connection** | Bahut slow (har baar handshake) |
| **HTTP/1.1** | **Persistent connection** (keep-alive), `Host` header, chunked transfer | **Head-of-line blocking**: ek connection par request ek-ek karke. Browsers isliye ek host par ~6 parallel connections kholte hain |
| **HTTP/2** | **Multiplexing** (ek TCP connection par kai requests parallel), **binary framing**, **header compression (HPACK)** | Ek packet lost hua to poori TCP connection ruk jaati hai (**TCP level HOL blocking**) |
| **HTTP/3** | **QUIC (UDP ke upar)**, har stream independent, handshake mein TLS 1.3 built-in, connection migration (WiFi se mobile data par switch ho to connection nahi tootta) | Nayi hai, kuch networks UDP block karte hain, to fallback hota hai |

**Yaad rakhne ka tareeka:** 1.1 = "ek line mein kaam", 2 = "ek connection, kai parallel streams", 3 = "TCP hata ke QUIC".

### HTTP vs HTTPS

| | HTTP | HTTPS |
|---|---|---|
| Port (default) | 80 | 443 |
| Encryption | Nahi | Haan (TLS) |
| Server identity | Verify nahi | Certificate se verified |
| Tampering | Ho sakti hai | Detect ho jaati hai |
| SEO / browser warnings | "Not secure" warning | Trusted |
| Overhead | Nahi | Chhota handshake + CPU (ab negligible) |

## 6. Trade-offs

| Decision | Fayda | Nuksan | Kab |
|---|---|---|---|
| **HTTPS hamesha** | Security, trust | Certificate manage karna, thoda CPU | **Hamesha** (internal traffic mein bhi, ya kam se kam sensitive ke liye) |
| **TLS termination at Load Balancer** | Backend servers par CPU bachta hai, certs ek jagah | LB se backend tak traffic plain (agar internal network trusted nahi to re-encrypt/mTLS) | Common pattern |
| **HTTP/2** | Kam connections, fast | TCP HOL blocking | Default choice for web |
| **HTTP/3** | Lossy/mobile networks par best | UDP restrictions, tooling nayi | Mobile-heavy, global users |
| **Long-lived connection (keep-alive)** | Handshake bachta hai | Server par idle connections ka memory | Almost always |

## 7. Real-world usage

- Lagbhag poora web HTTPS par hai. Chrome plain HTTP ko "Not secure" dikhata hai.
- **Let's Encrypt** free certificates deta hai, isne HTTPS ko mainstream banaya.
- **Google, Cloudflare** HTTP/3 (QUIC) support karte hain. **QUIC pehle Google ne develop kiya**, phir IETF ne standardize kiya.
- **gRPC** HTTP/2 par chalta hai (Section 4).

## 8. Code

**1) Raw HTTP request, socket se (taaki samajh aaye HTTP sirf text hai):**

```python
import socket

request = (
    "GET / HTTP/1.1\r\n"
    "Host: example.com\r\n"
    "Connection: close\r\n"
    "\r\n"
)

with socket.create_connection(("example.com", 80)) as s:
    s.sendall(request.encode())
    response = b""
    while chunk := s.recv(4096):
        response += chunk

# Pehli kuch lines: status line + headers
print(response.decode(errors="ignore")[:300])
```

**2) Normal tareeka (`requests` library):**

```python
import requests

r = requests.get("https://api.github.com", timeout=5)
print(r.status_code)                 # 200
print(r.headers["Content-Type"])     # application/json; charset=utf-8
print(r.json().keys())               # body parse karke
```

**3) Ek chhota HTTP server (standard library):**

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import json

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/hello":
            body = json.dumps({"message": "namaste"}).encode()
            self.send_response(200)                              # status line
            self.send_header("Content-Type", "application/json") # header
            self.send_header("Content-Length", str(len(body)))
            self.end_headers()
            self.wfile.write(body)                               # body
        else:
            self.send_response(404)
            self.end_headers()

HTTPServer(("127.0.0.1", 8000), Handler).serve_forever()
```

Test: `curl -v http://127.0.0.1:8000/hello` (`-v` se request/response headers dikhte hain).

## 9. Common mistakes / misconceptions

| Galat soch | Sahi baat |
|---|---|
| "HTTPS mein URL/path bhi chhup jaata hai kisi se" | Path, query aur body encrypted hote hain, par **domain name** DNS lookup aur TLS handshake (SNI) mein dikh sakta hai |
| "POST GET se zyada secure hai" | Dono plain text bhejte hain. Security HTTPS se aati hai, method se nahi. (GET mein data URL mein hota hai to logs mein save hota hai, ye alag issue hai) |
| "HTTP connectionless hai" | HTTP **stateless** hai (state yaad nahi rakhta), par neeche TCP connection hoti hai |
| "HTTPS ka matlab website safe hai" | Sirf channel secure hai. Website khud phishing wali ho sakti hai |
| "HTTPS bahut slow hai" | TLS 1.3 + session resumption ke baad overhead bahut kam hai |

## 10. Interview Corner

**Q1. HTTP aur HTTPS mein kya difference hai?**
> "HTTP plain text mein data bhejta hai, to koi beech mein padh ya badal sakta hai. HTTPS usi HTTP ko TLS ke andar chalata hai jo encryption, integrity aur server authentication deta hai, certificate ke zariye. HTTP port 80 aur HTTPS port 443 par chalta hai."

**Q2. HTTPS kaise kaam karta hai?**
> "Client ClientHello bhejta hai, server apna certificate bhejta hai. Client check karta hai ki certificate trusted CA ne sign kiya hai aur domain match karta hai. Phir dono key exchange se ek shared session key banate hain. Uske baad saara data us symmetric key se encrypt hota hai, kyunki symmetric fast hai. Asymmetric crypto sirf handshake mein use hoti hai."

**Q3. HTTP stateless ka matlab kya hai? Phir login kaise yaad rehta hai?**
> "Server har request ko independent maanta hai aur pichla context nahi rakhta. Login ke liye client har request ke saath cookie ya token (JWT) bhejta hai, ya server session store (jaise Redis) mein session ID se lookup karta hai."

**Q4. HTTP/1.1, 2 aur 3 mein kya difference hai?**
> "1.1 mein persistent connections hain par ek connection par request ek ke baad ek, to head-of-line blocking hoti hai. HTTP/2 mein multiplexing aur header compression hai, ek connection par kai parallel streams. Par TCP level HOL blocking rehti hai. HTTP/3 QUIC (UDP) par chalta hai, streams independent hain aur handshake fast hai."

**Q5. Keep-alive kya hai aur kyun zaroori hai?**
> "Ek TCP connection ko multiple requests ke liye reuse karna. Bina iske har request par TCP aur TLS handshake dobara hota, jo latency aur CPU dono waste karta hai."

**Q6. TLS termination kya hota hai?**
> "Load balancer par TLS decrypt kar lena aur backend ko plain (ya internally re-encrypted) HTTP bhejna. Isse certificate management centralized hoti hai aur backend CPU bachta hai."

**Q7. Certificate kaun verify karta hai aur kaise?**
> "Browser/OS mein trusted root CAs ki list hoti hai. Server ka certificate ek chain of trust se kisi root CA tak sign hota hai. Browser signature, expiry aur domain match check karta hai."

**Follow-up / trap:**
- *"HTTPS slow hota hai na?"* → Pehle thoda hota tha. TLS 1.3 mein 1 RTT handshake aur session resumption se overhead bahut kam hai. Security ke saamne negligible.
- *"Man-in-the-middle HTTPS mein kaise rokta hai?"* → Certificate verification. Attacker ke paas domain ka valid, trusted CA-signed certificate nahi hota, to browser warning deta hai.

**Design mein kaise bring karein:**
> "Saari client traffic HTTPS hogi. Main TLS load balancer ya API gateway par terminate karunga, aur sensitive internal services ke liye mTLS consider karunga. Mobile/global users ke liye HTTP/2 ya HTTP/3 enable karunga."

## 11. Quick Revision

- HTTP = request/response ke rules. **Method + Status code + Headers + Body.**
- HTTP **stateless**. State cookies/tokens se aati hai.
- **HTTPS = HTTP + TLS**: confidentiality + integrity + authentication.
- TLS: certificate verify, asymmetric se key exchange, **symmetric se data**.
- **1.1** persistent conn, **2** multiplexing, **3** QUIC over UDP.
- Production mein: HTTPS hamesha, TLS LB par terminate, keep-alive on.

---
---

# Topic 4: DNS (Domain Name System)

## 1. Ye kya hai? (Simple definition)

DNS Internet ki **phone book** hai. Wo **domain name** (`google.com`) ko **IP address** (`142.250.x.x`) mein badalta hai, kyunki computers IP se baat karte hain par insaan naam yaad rakhte hain.

## 2. Real-life analogy

Tumhare phone ki **contact list**: tum "Mummy" dabate ho, phone number apne aap lag jaata hai. Number yaad rakhne ki zaroorat nahi.

Ya purane zamane ka **JustDial / directory enquiry**: naam batao, number lo. Aur agar tumhare paas number pehle se saved hai (cache), to dobara poochne ki zaroorat nahi.

## 3. Ye zaroori kyun hai? (Problem it solves)

DNS ke bina:
- Har website ka IP yaad rakhna padta (`142.250.183.14`).
- Server ka IP badle (migration, failure) to **sab users ko batana** padta.
- Ek naam ke peeche **kai servers** (load balancing, geo routing) lagana mushkil hota.

DNS ek **indirection layer** hai: naam fixed rehta hai, IP peeche badal sakta hai. System design mein ye bahut powerful hai.

## 4. Kaise kaam karta hai? (How it works)

### DNS ek hierarchy hai (ulte tree jaisa)

```
                    . (Root)
                    │
        ┌───────────┼───────────┐
       .com        .org        .in          ← TLD servers
        │
    ┌───┴────┐
 google.com  amazon.com                     ← Authoritative nameservers
    │
 www.google.com, mail.google.com            ← Records
```

### Resolution flow: `www.google.com` ka IP kaise milta hai?

```
 Browser
   │ 1. Browser cache mein hai? (haan to khatam)
   │ 2. OS cache / hosts file mein hai?
   ▼
 Recursive Resolver  (ISP ka, ya 8.8.8.8 Google / 1.1.1.1 Cloudflare)
   │ 3. Resolver ke cache mein hai? (haan to khatam)
   │
   │ 4. "www.google.com?" ──► Root server
   │    ◄── "Main nahi jaanta, .com wale TLD server se poocho"
   │
   │ 5. "www.google.com?" ──► .com TLD server
   │    ◄── "google.com ke nameservers ye hain (ns1.google.com...)"
   │
   │ 6. "www.google.com?" ──► Authoritative nameserver
   │    ◄── "IP hai 142.250.x.x, TTL 300 seconds"
   ▼
 Resolver answer cache karta hai (TTL tak) aur browser ko deta hai
```

**Do tarah ke servers:**
- **Recursive resolver:** Tumhari taraf se poora kaam karta hai (poochta phirta hai) aur answer cache karta hai.
- **Authoritative nameserver:** Domain ka **asli owner**, final answer ka source.

**Caching har level par hoti hai** (browser, OS, resolver), isliye zyadatar lookups root tak jaate hi nahi. Cache kitni der rahega, wo record ka **TTL** decide karta hai.

**Protocol:** DNS normally **UDP port 53** par chalta hai (chhote queries, fast). Bade responses ya zone transfers ke liye **TCP 53**. Privacy ke liye **DoH (DNS over HTTPS)** aur **DoT (DNS over TLS)** bhi hain.

## 5. Types / Variants / Key concepts

### Important DNS records

| Record | Kaam | Example |
|---|---|---|
| **A** | Domain → **IPv4** | `example.com → 93.184.216.34` |
| **AAAA** | Domain → **IPv6** | `example.com → 2606:2800:...` |
| **CNAME** | Domain → **dusra domain** (alias) | `www.example.com → example.com` |
| **NS** | Is domain ke **nameservers** kaun hain | `example.com → ns1.provider.com` |
| **MX** | Is domain ki **email** kaun receive karega | `example.com → mail.example.com` |
| **TXT** | Free text (SPF, domain verification) | `"v=spf1 include:..."` |

### TTL (Time To Live)

Record kitne seconds tak cache mein rakha ja sakta hai.

| TTL | Fayda | Nuksan |
|---|---|---|
| **Lamba (jaise 24 hrs)** | Kam DNS queries, fast, kam load | IP badalne par purana IP bahut der tak chalega |
| **Chhota (jaise 60 sec)** | Changes/failover jaldi dikhte hain | Zyada queries, thoda zyada latency |

### DNS ko system design mein kaise use karte hain

| Use | Kaise |
|---|---|
| **DNS Round Robin** | Ek naam ke kai A records, resolver alag-alag IP return karta hai (basic load distribution) |
| **GeoDNS / Latency-based routing** | User ke location ke hisaab se nearest region ka IP |
| **Failover** | Health check fail ho to DNS dusre region ka IP dene lage |
| **CDN routing** | CDN DNS se user ko nearest edge server par bhejta hai |

## 6. Trade-offs

**DNS-based load balancing ki limitations (interview mein poochte hain):**

| Limitation | Kyun |
|---|---|
| **Caching** | Server down ho gaya par clients/resolvers purana IP cache karke baithe hain (TTL tak, kabhi kabhi uske baad bhi) |
| **Health awareness kam** | DNS ko ek server ke mar jaane ka turant pata nahi chalta (jab tak health checks na ho) |
| **Even distribution nahi** | Ek bada ISP resolver apne saare users ko ek hi IP de sakta hai |

**Isliye:** DNS se **coarse routing** (region level), aur **fine-grained load balancing** actual Load Balancer se (Section 7).

## 7. Real-world usage

- **AWS Route 53:** weighted, latency-based, geolocation aur failover routing policies deta hai.
- **Cloudflare (1.1.1.1)** aur **Google (8.8.8.8)** popular public resolvers hain.
- **CDNs** (Akamai, Cloudflare) DNS aur anycast ke zariye user ko nearest edge par bhejte hain.
- **Root servers:** 13 logical root server identities (A se M) hain, jo hazaron anycast instances ke roop mein duniya mein phaile hain. Isliye ek jagah ka fail hona poore DNS ko nahi girata.

## 8. Code

**Python se DNS lookup:**

```python
import socket

# Simple: domain -> IPv4
print(socket.gethostbyname("google.com"))

# Detailed: saare IPs (IPv4 + IPv6), jo ek domain ke peeche hain
for family, _, _, _, addr in socket.getaddrinfo("google.com", 443,
                                                proto=socket.IPPROTO_TCP):
    print(family.name, addr[0])
```

**Command line (zaroor try karo):**

```bash
dig google.com                 # A record + TTL + kis server ne answer diya
dig +short google.com          # sirf IP
dig MX gmail.com               # email servers
dig NS google.com              # nameservers
dig +trace www.google.com      # Root -> TLD -> Authoritative poora raasta dikhata hai
nslookup google.com            # Windows par bhi chalta hai
```

`dig +trace` se tum upar wala resolution flow apni aankhon se dekh sakte ho.

## 9. Common mistakes / misconceptions

| Galat soch | Sahi baat |
|---|---|
| "DNS change turant sab jagah dikhta hai" | Cached records TTL tak purane rehte hain. Isliye migration se pehle TTL kam karte hain |
| "DNS propagation ek global broadcast hai" | Propagation nahi, bas **cache expiry** hai |
| "CNAME kahin bhi laga sakte hain" | Root/apex domain (`example.com`) par standard CNAME nahi chalta (providers ALIAS/ANAME dete hain) |
| "DNS sirf name→IP hai" | Email routing (MX), verification (TXT), load balancing, failover bhi |
| "DNS down = internet down" | Jinke IP pata hain ya cache mein hain, unke liye kaam chalta rahega. Par naye lookups fail honge |

## 10. Interview Corner

**Q1. DNS kya hai aur kaam kaise karta hai?**
> "DNS domain name ko IP mein badalta hai. Browser pehle apna aur OS ka cache dekhta hai, phir recursive resolver ko poochta hai. Resolver agar cache mein na paaye to root server se TLD server, phir authoritative server tak jaata hai, final IP leta hai, TTL ke saath cache karta hai aur client ko deta hai."

**Q2. Recursive resolver aur authoritative server mein kya difference hai?**
> "Recursive resolver client ki taraf se poori lookup karta hai aur answers cache karta hai (jaise ISP ya 8.8.8.8). Authoritative server domain ke asli records rakhta hai aur final answer deta hai."

**Q3. TTL kya hai aur kaise choose karte hain?**
> "TTL batata hai ki record kitni der cache ho sakta hai. Lamba TTL load aur latency kam karta hai par changes late dikhte hain. Chhota TTL failover/migration ke liye acha hai par queries badhti hain. Planned migration se pehle TTL kam kar dete hain."

**Q4. A record aur CNAME mein difference?**
> "A record domain ko seedha IP deta hai. CNAME ek domain ko dusre domain ka alias banata hai aur resolution wahan se aage badhti hai."

**Q5. DNS se load balancing kaise hoti hai? Kya limitations hain?**
> "Ek naam ke kai A records (round robin), ya latency/geo-based routing. Limitation: caching ki wajah se failover slow hai, health awareness limited hai, aur distribution uneven ho sakti hai. Isliye DNS se region-level routing aur LB se instance-level balancing karte hain."

**Q6. DNS TCP use karta hai ya UDP?**
> "Zyadatar UDP port 53 (chhote, fast queries). Bade responses, zone transfers ya fallback ke liye TCP 53."

**Q7. GeoDNS kya hota hai?**
> "User ke resolver ke location ke hisaab se alag IP return karna, taaki user ko nearest region mile."

**Follow-up / trap:**
- *"DNS server down ho jaaye to kya hoga?"* → Cached entries wale lookups chalte rahenge. Naye lookups fail honge. Isliye redundancy ke liye kai nameservers rakhte hain (aur anycast).
- *"Failover ke liye sirf DNS kaafi hai?"* → Nahi. TTL aur caching ki wajah se slow aur unpredictable hai. Health-checked LB ya multi-layer approach chahiye.

**Design mein kaise bring karein:**
> "Multi-region deployment mein main Route 53 jaise DNS ke latency-based ya geo routing se users ko nearest region bhejunga, health checks ke saath. Region ke andar instance-level balancing load balancer karega. Migration se pehle TTL kam kar dunga."

## 11. Quick Revision

- DNS = **naam → IP**. Hierarchy: **Root → TLD → Authoritative**.
- Flow: browser cache → OS → **recursive resolver** → (root → TLD → authoritative).
- Caching har jagah, **TTL** control karta hai.
- Records: **A, AAAA, CNAME, NS, MX, TXT.**
- DNS routing = region-level (geo/latency/failover). Fine balancing = Load Balancer.
- "Propagation" = bas cache expiry. Migration se pehle TTL kam karo.

---
---

# Topic 5: TCP & UDP

## 1. Ye kya hai? (Simple definition)

Dono **Transport layer** ke protocols hain. Inka kaam hai ek machine ke **ek application** se dusri machine ke **ek application** tak data pahunchana (IP sirf machine tak pahunchata hai, port application tak).

- **TCP (Transmission Control Protocol):** Reliable, ordered, connection-based. "Pahunchne ki guarantee."
- **UDP (User Datagram Protocol):** Fast, simple, connectionless. "Fenk diya, aage tumhara kaam."

## 2. Real-life analogy

- **TCP = phone call / registered speed post.** Pehle "hello, sun pa rahe ho?" (connection), har baat ka "haan samjha" (ACK), samajh na aaye to "dobara bolna" (retransmission), aur baatein sahi order mein.
- **UDP = radio / cricket live commentary ya postcard.** Broadcast kar diya. Koi sentence miss ho gaya to commentator rukega nahi, kyunki live mein purani cheez dobara bolne ka fayda nahi.

## 3. Ye zaroori kyun hai? (Problem it solves)

IP network **unreliable** hai: packets lost, duplicate, out-of-order ho sakte hain. Ab application ke liye do raaste:

1. Application ko sab sahi chahiye (file download, bank transaction) → **TCP** ye sab sambhal leta hai.
2. Application ko **speed/low latency** chahiye aur thoda loss chalega (video call, game) → **UDP**, koi extra overhead nahi.

## 4. Kaise kaam karta hai? (How it works)

### TCP

**Step 1: Connection establishment (3-way handshake)**

```
Client                          Server
  │ ──── SYN (seq=x) ─────────►  │     "Baat kar sakte hain?"
  │ ◄─── SYN-ACK (seq=y, ack=x+1)│     "Haan, tum bhi taiyaar ho?"
  │ ──── ACK (ack=y+1) ───────►  │     "Haan, shuru karte hain"
  │                              │
  │ ═══ ab data bhej sakte hain ═│
```

Isme **1 RTT** lagta hai data bhejne se pehle. Isi wajah se connection reuse (keep-alive, connection pooling) itna important hai.

**Step 2: Reliable data transfer**
- Har byte/segment ko **sequence number** milta hai, to receiver sahi order mein jod sakta hai.
- Receiver **ACK** bhejta hai. Agar timeout tak ACK na aaye to sender **retransmit** karta hai.

**Step 3: Flow control**
Receiver apna **window size** batata hai ("main itna data abhi le sakta hoon"), taaki tez sender dheemay receiver ko dubo na de.

**Step 4: Congestion control**
Sender network ki halat dekh ke speed adjust karta hai: **slow start** (dheere shuru, phir tezi se badhao), packet loss dikhe to speed kam karo. Naam yaad rakho: **Reno, CUBIC, BBR** (algorithms). Itna kaafi hai.

**Step 5: Connection close (FIN/ACK)**
Dono taraf se FIN aur ACK. Close karne wali taraf kuch der **TIME_WAIT** state mein rehti hai. (Production issue: bahut saari short connections se ports/sockets TIME_WAIT mein phans sakte hain, isliye connection reuse achha hai.)

**TCP header:** minimum 20 bytes.

### UDP

```
Client                          Server
  │ ──── Datagram ──────────►    │     Koi handshake nahi
  │ ──── Datagram ──────────►    │     Koi ACK nahi
  │ ──── Datagram ──────────►    │     Koi order guarantee nahi
```

- Koi connection nahi, koi handshake nahi, koi retransmission nahi.
- Har datagram independent hai. Kho gaya to kho gaya.
- **UDP header sirf 8 bytes.**
- Reliability chahiye to **application khud banaye** (jaise QUIC UDP ke upar apni reliability banata hai).

## 5. Types / Variants / Key concepts

### TCP vs UDP

| | TCP | UDP |
|---|---|---|
| Connection | Haan (3-way handshake) | Nahi |
| Reliability | Guaranteed delivery (retransmit) | Nahi |
| Ordering | Guaranteed | Nahi |
| Speed / overhead | Dheema, zyada overhead | Tez, kam overhead |
| Header size | 20+ bytes | 8 bytes |
| Flow/Congestion control | Haan | Nahi (app ki zimmedari) |
| Data unit | Byte **stream** (message boundaries nahi) | **Datagram** (message boundaries bachti hain) |
| Broadcast/Multicast | Nahi | Haan |
| Use cases | HTTP/1.1, HTTP/2, DB connections, email, file transfer, SSH | DNS, video/voice calls, live streaming, gaming, HTTP/3 (QUIC), metrics (StatsD) |

### Head-of-line blocking (TCP ki ek weakness)

TCP order guarantee karta hai. Agar packet #3 kho gaya, to #4, #5, #6 aa bhi gaye hon tab bhi application ko tab tak nahi diye jaate jab tak #3 dobara na aa jaye. Isi wajah se HTTP/3 ne UDP/QUIC choose kiya.

## 6. Trade-offs

| Chahiye | Choose karo | Kyun |
|---|---|---|
| Data correct aur complete (payments, chat messages, files) | **TCP** | Loss ya order ka bigaad nahi chalega |
| Real-time, latency sensitive, thoda loss chalega (call, game, live video) | **UDP** | Purana packet retransmit karne ka koi fayda nahi, nayi frame important hai |
| Chhota request-response, ek packet mein (DNS) | **UDP** | Handshake ka overhead bekaar |
| Reliability + speed dono, modern | **QUIC (UDP ke upar)** | Apni reliability, streams independent |

**Kab TCP nahi:** live video call mein TCP use karoge to ek packet loss se poori stream ruk sakti hai, aur video "freeze" hogi.
**Kab UDP nahi:** jab tum khud reliability banana nahi chahte aur data critical hai.

## 7. Real-world usage

- **HTTP/1.1, HTTP/2, databases (MySQL, PostgreSQL), SSH, SMTP:** TCP.
- **DNS:** zyadatar UDP.
- **Video calls / live streaming (Zoom, Meet, WebRTC):** realtime media ke liye mainly UDP.
- **Online games:** zyadatar UDP (position updates jaldi chahiye, purana update bekaar).
- **HTTP/3:** QUIC over UDP.

## 8. Code

**TCP:** (Topic 2 mein dekha, yahan sirf difference) `SOCK_STREAM`, `listen()`, `accept()`, `connect()`.

**UDP server + client:**

**udp_server.py**

```python
import socket

# SOCK_DGRAM = UDP
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as server:
    server.bind(("127.0.0.1", 6000))
    print("UDP server ready on 6000")
    while True:
        data, addr = server.recvfrom(1024)       # koi accept()/connection nahi
        print(f"{addr} ne bheja: {data.decode()}")
        server.sendto(b"mil gaya", addr)         # seedha address par reply
```

**udp_client.py**

```python
import socket

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as client:
    client.settimeout(2)                         # UDP mein reply ki guarantee nahi
    client.sendto(b"hello via UDP", ("127.0.0.1", 6000))
    try:
        data, _ = client.recvfrom(1024)
        print("Reply:", data.decode())
    except socket.timeout:
        print("Reply nahi aaya (packet lost ya server band)")  # UDP mein ye normal hai
```

Dhyan do: UDP mein `connect/accept` nahi hai, aur client ko **timeout khud handle** karna padta hai.

## 9. Common mistakes / misconceptions

| Galat soch | Sahi baat |
|---|---|
| "UDP unreliable hai to bekaar hai" | Latency-sensitive apps ke liye wahi best hai. Apps upar se reliability bana sakte hain |
| "TCP mein data hamesha pahunchta hai" | Network hi toot jaye to nahi. TCP sirf network ke andar best effort + retransmit deta hai, aur failure detect karta hai |
| "TCP message boundaries rakhta hai" | TCP byte **stream** hai. Ek `send()` ka ek `recv()` hona zaroori nahi, framing (length prefix/delimiter) khud karni padti hai |
| "Har request par nayi TCP connection theek hai" | Handshake (+ TLS) ka 1-3 RTT waste hota hai. Connection reuse/pooling karo |
| "UDP mein security nahi" | Security (DTLS/QUIC) upar ke layer se aati hai |

## 10. Interview Corner

**Q1. TCP aur UDP mein difference?**
> "TCP connection-oriented, reliable aur ordered hai. Handshake, ACKs, retransmission, flow aur congestion control ke saath. UDP connectionless hai, koi guarantee nahi, par fast aur low overhead. Reliable data (payments, files, web) ke liye TCP, aur latency-sensitive (calls, gaming, live streaming) ke liye UDP."

**Q2. TCP 3-way handshake explain karo.**
> "Client SYN bhejta hai, server SYN-ACK deta hai, client ACK bhejta hai. Isse dono taraf sequence numbers sync hote hain aur connection ready hota hai. Isme 1 RTT lagta hai, isiliye connection reuse zaroori hai."

**Q3. Handshake 2-way kyun nahi, 3-way kyun?**
> "Dono sides ko apna sequence number confirm karwana hota hai aur ye bhi confirm karna hota hai ki dusri taraf ka bhej aur receive dono kaam kar raha hai. Teen steps mein dono directions establish ho jaate hain."

**Q4. Flow control aur congestion control mein difference?**
> "Flow control sender ko receiver ki capacity se bachata hai (receiver window). Congestion control sender ko network ki capacity se bachata hai (slow start, loss par speed kam karna)."

**Q5. Video calling UDP par kyun hoti hai?**
> "Real-time mein latency important hai. Agar ek packet kho gaya to wo retransmit hokar late aayega, jab tak uska relevance khatam ho chuka hoga, aur TCP ki ordering se baaki frames bhi ruk jaate. UDP mein hum loss ignore kar ke agla frame dikha dete hain."

**Q6. DNS UDP kyun use karta hai?**
> "Query aur response chhote hote hain, ek packet mein fit ho jaate hain, to handshake ka overhead nahi chahiye. Bade responses ke liye TCP fallback hota hai."

**Q7. HTTP/3 UDP par kyun chalta hai?**
> "TCP ke head-of-line blocking aur handshake latency se bachne ke liye. QUIC UDP ke upar apni reliability, streams aur TLS 1.3 handshake combine karke deta hai."

**Follow-up / trap:**
- *"UDP unreliable hai to kya UDP par reliable protocol bana sakte hain?"* → **Haan.** QUIC, ya game engines apni reliability layer banate hain, sirf wahi jo zaroori hai (jaise sirf critical events ke liye ACK).
- *"Chat app mein TCP ya UDP?"* → Messages TCP (delivery guarantee zaroori, WebSocket TCP par). Par voice/video call ka media UDP par.
- *"TCP mein 'connection' kahan hoti hai, network mein ya endpoints mein?"* → Sirf endpoints (client aur server OS) ke state mein. Beech ke routers ko isse matlab nahi.

**Design mein kaise bring karein:**
> "Mere API aur DB traffic TCP par hain, to main connection pooling aur keep-alive use karunga taaki handshake cost na ho. Real-time voice/video component ke liye WebRTC/UDP use karunga."

## 11. Quick Revision

- **TCP:** handshake, ACK, retransmit, ordering, flow + congestion control. Reliable par slow.
- **UDP:** no connection, no guarantee, 8-byte header. Fast.
- 3-way handshake = **SYN → SYN-ACK → ACK** (1 RTT). Connection reuse karo.
- TCP ka weakness: **head-of-line blocking**. HTTP/3 (QUIC/UDP) isse solve karta hai.
- Web, DB, payments → TCP. Calls, gaming, live video, DNS → UDP.
- TCP byte stream hai, message boundaries khud banao.

---
---

# Topic 6: IP Addresses & Ports

> Ye "grouped" note hai (IP + Ports ek saath), thoda halka structure.

## 1. Ye kya hai? (Simple definition)

- **IP address:** Network par ek machine (device) ka **address**.
- **Port:** Us machine ke andar ek **specific application/service** ka **darwaza** (16-bit number, 0 se 65535).

**IP + Port milke batate hain ki "kis machine ke kis app se baat karni hai."** Isse **socket address** kehte hain, jaise `142.250.183.14:443`.

## 2. Real-life analogy

**Society ka address:**
- **IP address** = building ka address ("Tower B, Sector 62, Noida").
- **Port** = flat number ("Flat 443").
- Courier building tak IP se pahunchta hai, aur sahi flat tak port se.

## 3. Ye zaroori kyun hai? (Problem it solves)

- **IP** ke bina data ko kis machine tak le jaana hai, pata nahi.
- **Port** ke bina ek hi machine par chalte kai programs (web server, DB, SSH) ke beech confusion: incoming packet kisko dena hai?

## 4. Kaise kaam karta hai? (How it works)

### IPv4 vs IPv6

| | IPv4 | IPv6 |
|---|---|---|
| Size | 32-bit | 128-bit |
| Format | `192.168.1.10` (4 numbers, 0-255) | `2001:0db8:85a3::8a2e:0370:7334` (hex) |
| Total addresses | ~4.3 billion (2^32) | Practically unlimited (2^128) |
| Problem | **Khatam ho gaye** (exhaustion) | Adoption dheere dheere |

IPv4 addresses kam padne ki wajah se **NAT** aur private IPs ka concept aaya.

### Public vs Private IP

| Type | Range (IPv4) | Matlab |
|---|---|---|
| **Private** | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Sirf local network (ghar/office/VPC) ke andar valid, Internet par route nahi hote |
| **Public** | Baaki saare | Internet par globally unique |
| **Loopback** | `127.0.0.1` (localhost) | Apni hi machine |

### NAT (Network Address Translation), short mein

Tumhare ghar mein 10 devices hain par ISP ne **ek public IP** diya hai. Router **NAT** karta hai:

```
Laptop  192.168.1.5:51000 ─┐
Phone   192.168.1.6:42000 ─┼─► Router (public IP 49.x.x.x) ─► Internet
TV      192.168.1.7:38000 ─┘     NAT table:
                                  192.168.1.5:51000 ↔ 49.x.x.x:60001
                                  192.168.1.6:42000 ↔ 49.x.x.x:60002
```

Router outgoing packet ka source (private IP:port) badal ke public IP:port kar deta hai aur jawab aane par wapas translate karta hai. **Ek public IP ke peeche kai devices** chhup jaate hain. (Cloud mein: **NAT Gateway** ki wajah se private servers Internet se bahar ja sakte hain par bahar se seedha andar nahi aa sakte. Section 16.)

### CIDR notation (subnetting ka short version)

`192.168.1.0/24` ka matlab: **pehle 24 bits network ke hain**, baaki `32 - 24 = 8` bits hosts ke.

```
Total addresses = 2^(32 - prefix)
```

| CIDR | Total addresses | Use |
|---|---|---|
| `/32` | 1 | Ek akela IP |
| `/24` | 256 | Chhota subnet (usable ~254, kuch reserved) |
| `/16` | 65,536 | Bada network (jaise ek VPC) |
| `/8` | ~16.7 million | Bahut bada |

(Cloud mein har subnet mein kuch addresses reserved hote hain, jaise AWS mein 5. VPC ki detail Section 16 mein.)

### Ports

| Range | Naam | Use |
|---|---|---|
| 0 - 1023 | **Well-known ports** | Standard services (root privilege chahiye) |
| 1024 - 49151 | **Registered ports** | Applications (MySQL, Redis, etc.) |
| 49152 - 65535 | **Dynamic/Ephemeral** | Client ko OS temporarily deta hai |

(Linux ka default ephemeral range thoda alag hota hai, roughly 32768-60999. Ye OS par depend karta hai.)

**Yaad rakhne layak ports:**

| Port | Service | Port | Service |
|---|---|---|---|
| **22** | SSH | **3306** | MySQL |
| **25** | SMTP (email bhejna) | **5432** | PostgreSQL |
| **53** | DNS | **6379** | Redis |
| **80** | HTTP | **27017** | MongoDB |
| **443** | HTTPS | **9092** | Kafka |
| **21** | FTP | **5672** | RabbitMQ (AMQP) |
| **9200** | Elasticsearch | **2181** | ZooKeeper |

### Connection ki pehchaan: 4-tuple / 5-tuple

Ek TCP connection **kis cheez se unique** hoti hai?

```
(Source IP, Source Port, Destination IP, Destination Port) + Protocol
```

Server har client ke liye **alag ephemeral source port** dekhta hai, isliye ek hi server port 443 par **lakhon connections** chal sakte hain.

## 5. Types / Variants / Key concepts

- **Static IP** (fixed, servers ke liye) vs **Dynamic IP** (DHCP se, badalta rehta hai, ghar ke devices).
- **Elastic/Floating IP (cloud):** ek fixed public IP jo failover par dusre server par move ho sakta hai.
- **0.0.0.0:** "saare network interfaces par listen karo" (server code mein dikhega). `127.0.0.1` par listen karoge to sirf local machine se access hoga.
- **Anycast:** Ek hi IP kai locations par announce hota hai, aur network user ko nearest location tak le jaata hai (CDN, DNS root, Cloudflare use karte hain).

## 6. Trade-offs

| Decision | Note |
|---|---|
| **IPv4 + NAT** | Chalta hai, par end-to-end connectivity (peer-to-peer) mushkil, NAT table state rakhta hai |
| **IPv6** | Address problem solve, NAT ki zaroorat kam, par dual-stack complexity |
| **Private subnets (cloud)** | Database/internal services ko Internet se door rakhna (security), par bahar jaane ke liye NAT chahiye |
| **Server `0.0.0.0` bind** | Reachable, par accidentally public expose ho sakta hai (firewall/security group zaroori) |

## 7. Real-world usage

- **Cloud VPCs (AWS/GCP/Azure):** tum CIDR block choose karte ho (jaise `10.0.0.0/16`) aur subnets banate ho: public subnet (load balancer) aur private subnet (DB, app).
- **Kubernetes/Docker:** har pod/container ko private IP milta hai.
- ISPs mobile networks mein aksar **CGNAT** (carrier-grade NAT) use karte hain, kyunki public IPv4 kam hain.

## 8. Code

```python
import ipaddress

# IP validate karo, aur type dekho
ip = ipaddress.ip_address("192.168.1.10")
print(ip.version, ip.is_private)           # 4 True

# Network/subnet ke baare mein
net = ipaddress.ip_network("10.0.0.0/24")
print(net.num_addresses)                   # 256
print(net.netmask)                         # 255.255.255.0
print(ipaddress.ip_address("10.0.0.77") in net)   # True
print(list(net.hosts())[:3])               # pehle 3 usable host IPs

# Subnet ko aur chhote tukdon mein todna
for subnet in ipaddress.ip_network("10.0.0.0/24").subnets(new_prefix=26):
    print(subnet)         # 10.0.0.0/26, 10.0.0.64/26, ...
```

Kaun sa process kaun se port par hai (Linux/Mac):

```bash
ss -tulpn          # listening ports + process (Linux)
lsof -i :8000      # port 8000 par kaun hai
curl http://127.0.0.1:8000
```

## 9. Common mistakes / misconceptions

| Galat soch | Sahi baat |
|---|---|
| "Ek server sirf 65,535 connections le sakta hai" | **Galat.** 65,535 ports ki limit ek client IP se ek hi (server IP:port) tak ki hai. Server ek port par kai clients se lakhon connections le sakta hai (limit RAM, file descriptors, etc. ki hoti hai) |
| "Mera public IP = mere laptop ka IP" | Laptop ka private IP hota hai, public IP router ka hota hai |
| "Private IP Internet par kaam karta hai" | Nahi, wo sirf local network mein valid hai |
| "localhost aur 0.0.0.0 same hain" | `127.0.0.1` sirf apni machine, `0.0.0.0` listen karne ke liye saare interfaces |
| "Port = process" | Port ek number hai jise OS ek process se bind karta hai. Ek time par ek port par ek hi process (normally) |

## 10. Interview Corner

**Q1. IP address aur port mein kya difference hai?**
> "IP address network par machine ko identify karta hai, aur port us machine par specific application ko. Dono milke socket banate hain, jaise 10.0.0.5:443."

**Q2. Public aur private IP mein kya difference hai?**
> "Public IP Internet par globally unique aur routable hota hai. Private IP (10.x, 172.16-31.x, 192.168.x) sirf local network mein valid hota hai. Private devices Internet se NAT ke zariye baat karte hain."

**Q3. NAT kya hai aur kyun zaroori hai?**
> "NAT router par private IP:port ko public IP:port mein translate karta hai. IPv4 addresses kam the, isliye ek public IP ke peeche kai devices ko share karne ke liye ye aaya. Side effect: bahar se andar direct connection mushkil hota hai, to security thodi badhti hai par P2P mushkil hota hai."

**Q4. CIDR /24 ka matlab kya hai? Kitne hosts?**
> "Pehle 24 bits network ke aur baaki 8 bits hosts ke. Total 2^8 = 256 addresses. Network aur broadcast address hata ke ~254 usable (cloud mein kuch aur reserved)."

**Q5. Ek server ek port par kitne connections le sakta hai?**
> "Connection 4-tuple (src IP, src port, dst IP, dst port) se identify hoti hai. Har client ka source IP:port alag hota hai, to ek server port par lakhon connections possible hain. Limit hardware, memory aur file descriptors ki hoti hai, 65,535 ki nahi."

**Q6. IPv4 aur IPv6 mein kya difference hai? IPv6 kyun?**
> "IPv4 32-bit hai (~4.3 billion addresses) jo khatam ho gaye. IPv6 128-bit hai, practically unlimited addresses deta hai."

**Q7. 127.0.0.1 kya hai?**
> "Loopback address, yaani apni hi machine. Local development aur testing ke liye."

**Follow-up / trap:**
- *"Load balancer se backend tak ports kam pad sakte hain kya?"* → **Haan**, ek source IP se ek destination IP:port tak ~64K ephemeral ports hi hain. Bahut zyada short-lived connections ho to **port exhaustion** ho sakta hai. Solution: connection pooling/keep-alive, ya zyada source IPs / backends.
- *"Ek hi port par do servers chala sakte hain?"* → Normally ek IP:port par ek hi process listen kar sakta hai. (Special options jaise `SO_REUSEPORT` multiple processes allow karte hain, par wo advanced hai.)

**Design mein kaise bring karein:**
> "Main VPC mein public subnet mein load balancer rakhunga aur app servers/DB private subnets mein. Bahar jaane ke liye NAT gateway, aur security groups se sirf zaroori ports (443 LB par, DB port sirf app servers se) open karunga."

## 11. Quick Revision

- **IP = machine ka address, Port = machine ke andar app ka darwaza.** Socket = IP:Port.
- IPv4 = 32-bit (khatam), IPv6 = 128-bit.
- Private ranges: **10/8, 172.16/12, 192.168/16**. **NAT** inhe public IP se jodta hai.
- CIDR: `/n` → **2^(32-n)** addresses. `/24` = 256.
- Yaad ports: **22, 53, 80, 443, 3306, 5432, 6379, 27017, 9092.**
- Connection identity = **4-tuple**, isliye ek port par lakhon connections chal sakte hain.

---
---

# Topic 7: OSI Model

> Sirf utna jitna system design interview mein kaam aata hai. Poora CN course nahi.

## 1. Ye kya hai? (Simple definition)

OSI (Open Systems Interconnection) model ek **conceptual framework** hai jo network communication ko **7 layers** mein baantta hai. Har layer ka ek alag kaam hai aur wo sirf apne upar/neeche wali layer se baat karti hai. Ye ek **sochne ka tareeka** hai, koi actual software nahi.

## 2. Real-life analogy

**Courier se parcel bhejna:**
1. Tum **letter** likhte ho (Application: kya bhejna hai).
2. Letter ko **envelope** mein daalte ho, address likhte ho (Transport/Network).
3. Courier company envelope ko **box** mein pack karti hai, label lagati hai (Data Link).
4. Box **truck/train** se jaata hai (Physical).
5. Destination par ulta: box khula, envelope nikla, letter padha.

Har step ek **layer** hai, aur har layer apna "wrapper" lagati hai. Isse **encapsulation** kehte hain.

## 3. Ye zaroori kyun hai? (Problem it solves)

- Networking bahut complex hai. Layers mein todne se har part **alag se** samjha, badla aur debug kiya ja sakta hai (WiFi se Ethernet badlo, HTTP waisa hi rahega).
- Common vocabulary: "ye **L4** ka issue hai" ya "**L7** load balancer" bolne par sab same cheez samajhte hain.
- Debugging: problem kis layer par hai? (cable? IP? port? HTTP?)

## 4. Kaise kaam karta hai? (How it works)

### 7 layers (upar se neeche)

| # | Layer | Kaam | Data unit | Examples |
|---|---|---|---|---|
| **7** | **Application** | User ke apps ka protocol | Data | HTTP, HTTPS, DNS, SMTP, FTP, SSH |
| **6** | **Presentation** | Format, encoding, encryption, compression | Data | TLS (aksar yahan maana jaata hai), JSON/UTF-8 encoding |
| **5** | **Session** | Session start/maintain/end | Data | Session management, RPC sessions |
| **4** | **Transport** | End-to-end delivery, **ports**, reliability | Segment (TCP) / Datagram (UDP) | **TCP, UDP** |
| **3** | **Network** | Routing, **IP addresses** | Packet | **IP**, ICMP, routers |
| **2** | **Data Link** | Same network ke andar delivery, **MAC address** | Frame | Ethernet, WiFi, switches, ARP |
| **1** | **Physical** | Raw bits, cable/radio | Bits | Cables, fibre, radio signals |

**Yaad rakhne ka mnemonic (neeche se upar, 1→7):** **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way.
Ya upar se neeche (7→1): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

### Encapsulation (data neeche jaate hue wrappers lagta hai)

```
Sender                                              Receiver
  App data  "GET /index.html"                          App data
     │ + TCP header (ports, seq)  = Segment               ▲
     ▼                                                    │ headers hat-te hain
  + IP header (src/dst IP)        = Packet                │ (decapsulation)
     ▼                                                    │
  + Ethernet header/trailer (MAC) = Frame                 │
     ▼                                                    │
  Bits ═════════════ wire / WiFi ═════════════════════════╯
```

### TCP/IP model (practical, 4 layers)

Real world mein TCP/IP model zyada use hota hai. OSI sirf reference.

| TCP/IP layer | OSI layers | Examples |
|---|---|---|
| **Application** | 5, 6, 7 | HTTP, DNS, TLS, SMTP |
| **Transport** | 4 | TCP, UDP |
| **Internet** | 3 | IP |
| **Link** | 1, 2 | Ethernet, WiFi |

## 5. Types / Variants / Key concepts

### Network devices kis layer par?

| Device | Layer | Dekhta kya hai |
|---|---|---|
| **Switch** | L2 | MAC address (same LAN ke andar frame forward) |
| **Router** | L3 | IP address (alag networks ke beech packet forward) |
| **Firewall** | L3/L4 (kuch L7 bhi) | IP, port, (kabhi kabhi app content) |
| **Load Balancer** | **L4 ya L7** | L4: IP + port. L7: HTTP URL, headers, cookies |

### L4 vs L7 (sabse zyada kaam ki baat)

| | **L4 (Transport)** | **L7 (Application)** |
|---|---|---|
| Kya dekhta hai | IP + Port | HTTP path, headers, cookies, body |
| Speed | Tez (kam processing) | Thoda dheema (content parse karta hai) |
| Smart routing | Nahi | Haan (`/api` → service A, `/images` → service B) |
| TLS termination | Aam taur par nahi (pass-through) | Haan |
| Use | Raw TCP/UDP traffic, bahut high throughput | Web/API routing, microservices |

(Poori detail Section 7: Load Balancing mein.)

## 6. Trade-offs

OSI ek model hai, to trade-off ye hai: **real-world layers clean nahi hain.** TLS kis layer mein? (OSI mein aksar L6, TCP/IP mein Application ke andar.) ARP L2 ya L3? (beech mein.) Isliye interview mein **zyada argue mat karo**, "commonly L6 maana jaata hai, par ye debatable hai" bolna safe hai.

## 7. Real-world usage

- **AWS:** Network Load Balancer (**L4**) aur Application Load Balancer (**L7**) naam hi isi model se aaye hain.
- Debugging mein roz use: "ping chal raha hai (L3 theek), par port 443 connect nahi ho raha (L4 problem / firewall), ya HTTP 500 aa raha hai (L7 app issue)."

## 8. Code

Layer-wise debugging, command line se:

```bash
# L3 (IP reachability)
ping 8.8.8.8

# L4 (kya port khula hai?)
nc -zv example.com 443         # connection ban gaya?

# L7 (HTTP response)
curl -I https://example.com    # headers dekho
curl -v https://example.com    # TLS handshake + request/response sab
```

Agar `ping` chalta hai par `nc` fail hota hai → L3 theek, L4/firewall issue. Agar `nc` chalta hai par `curl` 500 deta hai → network theek, app mein bug.

## 9. Common mistakes / misconceptions

| Galat soch | Sahi baat |
|---|---|
| "OSI real protocol stack hai" | Ye reference model hai. Real internet TCP/IP par chalta hai |
| "HTTP L4 par hai" | HTTP **L7**, TCP **L4**, IP **L3** |
| "Load balancer sirf ek type ka hota hai" | L4 aur L7 alag capabilities rakhte hain |
| "Har layer ko yaad karna zaroori hai" | Practically L2, L3, L4, L7 kaafi hain |

## 10. Interview Corner

**Q1. OSI model ki 7 layers batao.**
> "Physical, Data Link, Network, Transport, Session, Presentation, Application. Practically main 4 pe focus karta hoon: L2 (MAC, switch), L3 (IP, router), L4 (TCP/UDP, ports) aur L7 (HTTP, DNS)."

**Q2. TCP, IP, HTTP, ARP kaun si layer par hain?**
> "HTTP L7, TCP L4, IP L3. ARP L2 aur L3 ke beech mein kaam karta hai, kyunki wo IP ko MAC se map karta hai."

**Q3. L4 aur L7 load balancer mein difference?**
> "L4 sirf IP aur port dekhta hai aur TCP/UDP level par forward karta hai, to bahut fast hai par content-aware nahi. L7 HTTP request parse karta hai, to path/header/cookie ke basis par smart routing, TLS termination aur sticky sessions kar sakta hai, par thoda heavy hota hai."

**Q4. Router aur switch kis layer par?**
> "Switch L2 par MAC address se frames forward karta hai. Router L3 par IP address se packets alag networks ke beech forward karta hai."

**Q5. OSI aur TCP/IP model mein difference?**
> "OSI 7 layers ka theoretical model hai. TCP/IP 4 layers ka practical model hai (Application, Transport, Internet, Link) jo internet actually use karta hai."

**Q6. Encapsulation kya hai?**
> "Data jab neeche ki layers se guzarta hai to har layer apna header lagati hai: segment, packet, frame. Receiver par ye headers ek ek karke hatte hain."

**Follow-up / trap:**
- *"TLS kaun si layer par hai?"* → Debatable. OSI view mein aksar L6, TCP/IP view mein application layer ke andar (TCP ke upar). Direct answer ke bajaye ye kehna safe hai: "TCP ke upar, application protocols ke neeche."
- *"Kab L4 LB, kab L7?"* → Raw throughput ya non-HTTP protocol (DB, gaming) → L4. Path-based routing, microservices, TLS termination → L7.

**Design mein kaise bring karein:**
> "Edge par L7 load balancer ya API gateway rakhunga jo path-based routing aur TLS termination karega. Internal high-throughput TCP traffic ke liye L4 balancer use kar sakta hoon."

## 11. Quick Revision

- 7 layers: **Physical, Data Link, Network, Transport, Session, Presentation, Application.**
- Yaad rakho: **L2 = MAC/switch, L3 = IP/router, L4 = TCP/UDP + ports, L7 = HTTP/DNS.**
- Data neeche jaate hue **encapsulate** hota hai (segment → packet → frame).
- Real world = **TCP/IP model** (4 layers).
- **L4 LB** = IP + port, fast. **L7 LB** = HTTP aware, smart routing.
- Debugging layer-by-layer: ping → nc → curl.

---
---

# Topic 8: Network Protocols

> Ye **grouped, halka** note hai. Har protocol ek-do line mein: kya hai, kyun hai, aur kab kaam aata hai. Jo protocols alag sections mein detail mein aayenge (REST, WebSocket, gRPC, Kafka's protocol), unka sirf reference hai.

## 1. Ye kya hai? (Simple definition)

**Protocol = baat karne ke rules.** Jaise do log tab baat kar paate hain jab dono ek hi bhasha bolein, waise do machines tab baat karti hain jab dono ek hi protocol follow karein. Alag-alag kaamon ke liye alag protocols hain.

## 2. Real-life analogy

Alag situations mein alag etiquette:
- **Phone call** (TCP): "hello" se shuru, "bye" se khatam.
- **Postcard** (UDP): likha, daal diya.
- **Email ka format** (SMTP): "To, From, Subject".
- **Court mein bolne ke rules**: formal, fixed procedure (SSH/TLS jaise secure protocols).

## 3. Ye zaroori kyun hai? (Problem it solves)

Bina standard protocols ke har company apna tareeka banati aur **koi interoperability** na hoti. Chrome Google ke server se, Firefox Amazon ke server se tabhi baat kar paata hai kyunki sab HTTP bolte hain.

## 4. Kaise kaam karta hai? (How it works)

### Network ko chalane wale "background" protocols

| Protocol | Layer | Kya karta hai | Ek-line explanation |
|---|---|---|---|
| **ARP** | L2/L3 | **IP → MAC** address map karta hai (same LAN mein) | Laptop poochta hai "192.168.1.1 kiske paas hai?" (broadcast), router apna MAC batata hai |
| **DHCP** | L7 (UDP) | Device ko **IP address automatically** deta hai | WiFi connect karte hi IP, gateway, DNS milta hai. Steps: **D**iscover, **O**ffer, **R**equest, **A**cknowledge |
| **ICMP** | L3 | Network ke **error aur diagnostic** messages | `ping` aur `traceroute` iske upar chalte hain. "Destination unreachable", "TTL exceeded" bhi yehi |
| **BGP** | L7 (TCP 179) | **Internet ki routing**: alag-alag ISPs/networks (AS) ek dusre ko batate hain "ye IP range mere paas se jaata hai" | Internet ke "Google Maps ka road network update" jaisa |
| **NTP** | L7 (UDP 123) | **Clock synchronize** karta hai | Distributed systems mein clock issues (Section 8: Clock Synchronization) |

### Application level ke protocols (kaam ke hisaab se)

| Kaam | Protocol | Transport | Port | Note |
|---|---|---|---|---|
| Web pages/APIs | **HTTP / HTTPS** | TCP (HTTP/3: UDP) | 80 / 443 | Topic 3 |
| Domain lookup | **DNS** | UDP (+TCP) | 53 | Topic 4 |
| Remote login / secure shell | **SSH** | TCP | 22 | Encrypted, servers ko manage karne ke liye. **SFTP** SSH ke upar file transfer |
| File transfer (purana) | **FTP** | TCP | 21 | Plain text, ab kam use (SFTP/S3 better) |
| Email **bhejna** | **SMTP** | TCP | 25 / 587 | Server-to-server aur client-to-server |
| Email **padhna** | **IMAP** (server par rakhta hai) / **POP3** (download karke hata deta hai) | TCP | 143 (993 secure) / 110 (995 secure) | Aaj zyadatar IMAP |
| Real-time two-way | **WebSocket** | TCP | 80 / 443 | **Part 1B mein full note** |
| Microservices RPC | **gRPC** | HTTP/2 (TCP) | custom | **Section 4** |
| IoT messaging | **MQTT** | TCP | 1883 | Chhote devices, low bandwidth (Section 9/18 mein mention) |
| Message queues | **AMQP** (RabbitMQ) | TCP | 5672 | Section 9 |

### Do cheezein jo interview mein kaam aati hain

**1. `ping` aur `traceroute` kaise kaam karte hain (ICMP + TTL):**

```
Packet mein ek TTL (Time To Live) counter hota hai.
Har router TTL ko 1 se kam karta hai. TTL 0 hua to router packet phenk ke
"TTL exceeded" ICMP message wapas bhejta hai.

traceroute trick: TTL=1 bhejo → pehla router jawab dega
                  TTL=2 bhejo → doosra router jawab dega ... aise poora raasta pata chal jaata hai.
```

**2. BGP aur Internet outage (ek real kissa):**
October 2021 mein Facebook ka lamba outage hua. Company ke publicly bataye gaye post-mortem ke mutabiq ek configuration change se unke BGP routes withdraw ho gaye aur unke DNS servers tak bhi pahunch nahi rahi, to naam resolve hona band ho gaya. Seekh: **BGP, DNS aur network ek dusre par depend karte hain**, aur ek galat change poori service ko bahar kar sakta hai.

## 5. Types / Variants / Key concepts

**Text vs Binary protocols**

| | Text (HTTP/1.1, SMTP) | Binary (HTTP/2, gRPC, Kafka protocol) |
|---|---|---|
| Padhna | Insaan padh sakta hai (debug aasan) | Tools chahiye |
| Size/Speed | Bada, slow parse | Chhota, fast |

**Secure vs insecure variants:** HTTP → HTTPS, FTP → SFTP/FTPS, SMTP → SMTPS/STARTTLS, Telnet → SSH. Hamesha secure version choose karo.

## 6. Trade-offs

Protocol choose karna ek design decision hai:

| Zaroorat | Choose karo | Kyun |
|---|---|---|
| Standard web/API | **HTTPS (REST)** | Universal, tooling, caching |
| Service-to-service, high performance | **gRPC** | Binary, HTTP/2, streaming |
| Server se client ko live updates | **WebSocket / SSE** | Persistent connection |
| Async events, decoupling | **Message queue (Kafka/RabbitMQ)** | Buffering, retries |
| Real-time audio/video | **UDP (WebRTC)** | Low latency |
| Server ko manage karna | **SSH** | Secure remote access |

(Is table ki detail baaki sections mein aayegi. Abhi bas map yaad rakho.)

## 7. Real-world usage

- Roz: tumhara phone **DHCP** se IP leta hai, **DNS** se naam resolve karta hai, **TCP+TLS+HTTP** se app chalata hai. Peeche **ARP** (LAN par) aur **BGP** (Internet par) chalte rehte hain.
- Servers ko manage karna: **SSH**. Code push: Git SSH ya HTTPS par.
- Gmail jaise clients **IMAP/SMTP** (ya apne APIs) use karte hain.

## 8. Code

Ek chhota **port check** function (kya service sun rahi hai?):

```python
import socket

def is_port_open(host: str, port: int, timeout: float = 2.0) -> bool:
    """TCP connect try karke batata hai ki port par koi sun raha hai ya nahi."""
    try:
        with socket.create_connection((host, port), timeout=timeout):
            return True
    except OSError:
        return False

for name, port in [("HTTP", 80), ("HTTPS", 443), ("SSH", 22)]:
    print(f"example.com {name:<5} ({port}): {is_port_open('example.com', port)}")
```

Useful commands:

```bash
ping -c 4 google.com               # ICMP, RTT dekhne ke liye
traceroute google.com              # raasta (TTL trick)
arp -a                             # tumhare LAN ka IP -> MAC table
ssh user@server-ip                 # remote login
nslookup google.com                # DNS
```

## 9. Common mistakes / misconceptions

| Galat soch | Sahi baat |
|---|---|
| "ping fail hua to server down hai" | Kai servers/firewalls ICMP block karte hain. Server zinda ho sakta hai, port check karo |
| "FTP safe hai" | Plain text, credentials bhi plain. SFTP/SCP use karo |
| "SMTP email padhne ke liye hai" | SMTP **bhejne** ke liye, padhne ke liye IMAP/POP3 |
| "DHCP static IP deta hai" | Dynamic (lease par). Servers ko static/reserved IP chahiye |

## 10. Interview Corner

**Q1. ARP kya hai?**
> "Address Resolution Protocol. Same LAN mein IP address se MAC address pata karta hai. Device broadcast karta hai 'ye IP kiske paas hai?' aur owner apna MAC batata hai."

**Q2. DHCP kya hai aur kaise kaam karta hai?**
> "Network join karne wale device ko automatically IP, gateway aur DNS deta hai. Process DORA hai: Discover, Offer, Request, Acknowledge."

**Q3. ping aur traceroute kaise kaam karte hain?**
> "Dono ICMP aur TTL use karte hain. Ping ICMP echo bhejta hai aur reply ka RTT napta hai. Traceroute TTL 1, 2, 3 badha ke bhejta hai, har router TTL expire hone par ICMP 'time exceeded' bhejta hai, to raaste ke saare routers pata chal jaate hain."

**Q4. BGP kya hai?**
> "Border Gateway Protocol. Internet ke alag-alag networks (autonomous systems) ke beech routing information exchange karta hai, yaani kaun sa IP range kis raaste se milega. Galat BGP config se bade outages ho sakte hain."

**Q5. SMTP, IMAP aur POP3 mein difference?**
> "SMTP email bhejne ke liye. IMAP aur POP3 padhne ke liye: IMAP mail server par rakhta hai aur kai devices sync karta hai, POP3 download karke aam taur par server se hata deta hai."

**Q6. SSH aur Telnet mein kya difference?**
> "SSH encrypted hai aur authentication deta hai. Telnet plain text hai, to insecure hai aur ab use nahi karna chahiye."

**Q7. System design mein protocol kaise choose karte ho?**
> "Use case ke hisaab se. Public API ke liye HTTPS/REST, internal high-performance calls ke liye gRPC, live updates ke liye WebSocket/SSE, async decoupling ke liye message queue, aur real-time media ke liye UDP/WebRTC."

**Follow-up / trap:**
- *"Ping chal raha hai par website nahi khul rahi, kahan dekhoge?"* → L3 theek hai. Phir L4 (kya port 443 khula hai: `nc -zv`), phir TLS/L7 (`curl -v`), phir DNS (`dig`), aur app logs.
- *"Ek hi domain par kam load kaise?"* → Ye DNS/LB topic hai. (Topic 4 aur Section 7.)

**Design mein kaise bring karein:**
> "Main har communication path ke liye protocol justify karunga: client-API ke liye HTTPS, internal calls ke liye gRPC ya async events ke liye Kafka, aur real-time updates ke liye WebSocket."

## 11. Quick Revision

- **ARP:** IP → MAC (LAN). **DHCP:** IP automatically (**DORA**). **ICMP:** ping/traceroute. **BGP:** internet routing. **NTP:** clock sync.
- **SSH (22), SMTP (25/587), IMAP (143/993), FTP (21), DNS (53), HTTP/HTTPS (80/443).**
- Secure variants use karo: HTTPS, SFTP, SSH.
- Protocol ek **design decision** hai, use-case se choose karo.
- Ping fail ≠ server down (ICMP block ho sakta hai).

---
---

# Part 1A: One-Page Master Cheat-Sheet

## Protocol / Port / Transport / Layer (ek nazar mein)

| Protocol | Transport | Port | OSI Layer |
|---|---|---|---|
| HTTP | TCP | 80 | 7 |
| HTTPS | TCP (HTTP/3: UDP) | 443 | 7 (TLS ke saath) |
| DNS | UDP (+TCP) | 53 | 7 |
| SSH | TCP | 22 | 7 |
| SMTP | TCP | 25 / 587 | 7 |
| DHCP | UDP | 67 / 68 | 7 |
| TCP / UDP | n/a | n/a | 4 |
| IP / ICMP | n/a | n/a | 3 |
| Ethernet / WiFi / ARP | n/a | n/a | 2 |

## "URL type karne par kya hota hai" (ek line mein)

**DNS** (naam → IP) → **TCP handshake** → **TLS handshake** → **HTTP request** → **LB → app → cache/DB** → **response** → **render**

## Part 1A ke 10 sabse zaroori takeaways

1. Internet = packet switching. Network **unreliable** hai, failure assume karo.
2. **Distance = latency.** CDN/multi-region se hi kam hota hai.
3. Client-server: server **single point of failure + bottleneck**. Solution: LB + stateless + replication.
4. HTTP **stateless**. State cookies/tokens se.
5. HTTPS = HTTP + TLS (certificate verify, asymmetric se key exchange, symmetric se data).
6. HTTP/1.1 → /2 (multiplexing) → /3 (QUIC over UDP).
7. DNS = naam → IP. Caching + TTL. Region-level routing, instance-level nahi.
8. TCP = reliable + ordered (handshake costly, reuse karo). UDP = fast, no guarantee.
9. Connection = 4-tuple, isliye ek port par lakhon connections.
10. **L4 LB** = IP+port, **L7 LB** = HTTP-aware.

## Self-check (bina dekhe jawab do)

1. Browser mein URL daalne se response aane tak ke 8 steps batao.
2. HTTP/2 aur HTTP/3 mein kya fark hai, aur HTTP/3 UDP kyun?
3. DNS TTL kaise choose karoge migration ke time?
4. Chat app aur video call, dono ke liye TCP/UDP kaun sa aur kyun?
5. 65,535 ports ka matlab ye kyun nahi ki server 65,535 connections hi le sakta hai?
6. L4 aur L7 load balancer mein kab kaun sa?

---

**Part 1A complete.** ✅
**Next: Part 1B**, REST, WebSockets (full note), OS Fundamentals, Processes & Threads, Concurrency & Parallelism, Memory Management, CPU & I/O Basics, Linux Fundamentals.
