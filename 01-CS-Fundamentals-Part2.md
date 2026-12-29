# 01 — Computer Science Fundamentals (Part 2 of 2)

> **Part 1B covers:** REST Architecture · WebSockets (full note) · Operating System Fundamentals · Processes & Threads · Concurrency & Parallelism · Memory Management · CPU & I/O Basics · Linux Fundamentals
> **Previous:** Part 1A (Internet, Client-Server, HTTP/HTTPS, DNS, TCP/UDP, IP & Ports, OSI, Network Protocols)
> **Next:** Section 2: System Design Fundamentals

---

## Is part mein kya hai

| # | Topic | Kyun zaroori hai (interview mein) |
|---|---|---|
| 9 | REST Architecture | Har API design question ka base |
| 10 | WebSockets | Chat, notifications, live tracking, trading. **Full note yahin hai** |
| 11 | Operating System Fundamentals | Kernel, syscalls, file descriptors: "too many open files" jaise real problems |
| 12 | Processes & Threads | Server ka concurrency model samajhne ke liye |
| 13 | Concurrency & Parallelism | Race condition, deadlock, async. Bahut poochha jaata hai |
| 14 | Memory Management | Latency numbers, OOM, GC pauses, caches |
| 15 | CPU & I/O Basics | CPU-bound vs I/O-bound, bottleneck pehchanna |
| 16 | Linux Fundamentals | Production debugging, deployment, graceful shutdown |

**Numbering:** Part 1A mein topics 1-8 the, to yahan 9 se 16 tak chalega (Section 1 ke order mein).

**Note:** OS aur Linux sirf utna hai jitna system design aur real-world kaam mein chahiye. Poora OS course nahi.

---
---

# Topic 9: REST Architecture

> **Yahan REST poori detail mein hai.** Section 4 mein "REST APIs" aayega to sirf naye angle (versioning, rate limiting, API design best practices) add honge.

## 1. Ye kya hai? (Simple definition)

**REST (Representational State Transfer)** ek **architectural style** hai jisse web APIs design karte hain. Isme har cheez ek **resource** hoti hai (user, order, restaurant), jise ek **URL** se pehchana jaata hai, aur uspar **HTTP methods** (GET, POST, PUT, DELETE) se kaam hota hai. Data aam taur par **JSON** mein aata-jaata hai.

REST koi protocol ya library nahi hai. Ye **design ke rules/guidelines** hain (Roy Fielding ne 2000 mein apne PhD thesis mein diye). Jo API in rules ko follow kare use "RESTful" kehte hain.

## 2. Real-life analogy

**Swiggy ka menu aur counter:**
- Har cheez ka ek fixed "address" hai: `restaurants/42/menu`, `orders/9981`.
- Har cheez par sirf kuch standard actions: **dekho** (GET), **naya banao** (POST), **poora badlo** (PUT), **thoda badlo** (PATCH), **hatao** (DELETE).
- Counter wala har baar naya customer maanke serve karta hai. Usse pehle ka kuch yaad nahi, isliye har order mein pura detail dena padta hai (**stateless**).

## 3. Ye zaroori kyun hai? (Problem it solves)

REST ke rules ke bina har team apni marzi se API banati hai:

```
/getUser?id=5        /fetchUserDetails      /user_info/5       /api/readUser
```

Isse client developers confuse hote hain, aur caching, monitoring, tooling kuch bhi standard nahi rehta.

REST deta hai: **predictable design**, HTTP ke built-in features (caching, status codes, auth headers) ka reuse, aur **stateless** hone ki wajah se **easy horizontal scaling**.

## 4. Kaise kaam karta hai? (How it works)

### REST ke 6 constraints

| # | Constraint | Matlab | System design par asar |
|---|---|---|---|
| 1 | **Client-Server** | UI aur data/logic alag | Dono independently evolve ho sakte hain |
| 2 | **Stateless** | Har request mein server ko sab kuch mile (token, params). Server request ke beech session yaad nahi rakhta | **Horizontal scaling aasan** (koi bhi server koi bhi request handle kar le) |
| 3 | **Cacheable** | Response batata hai ki cache ho sakta hai ya nahi (`Cache-Control`, `ETag`) | Load aur latency kam |
| 4 | **Uniform Interface** | Resources URL se, standard methods, self-descriptive messages | Sabko same tareeke se samajh aata hai |
| 5 | **Layered System** | Client ko pata nahi seedha server se baat ho rahi ya beech mein LB/cache/gateway hai | LB, CDN, API gateway aasani se lag sakte hain |
| 6 | **Code on Demand** (optional) | Server client ko code bhej sakta hai (JavaScript) | Rarely discussed |

### URL (resource) design

**Rule: URL mein noun (cheez), verb nahi. Action ka kaam HTTP method karta hai.**

| Galat (verb) | Sahi (noun + method) |
|---|---|
| `GET /getAllUsers` | `GET /users` |
| `GET /getUser?id=5` | `GET /users/5` |
| `POST /createUser` | `POST /users` |
| `POST /deleteUser/5` | `DELETE /users/5` |
| `GET /getUserOrders/5` | `GET /users/5/orders` |

**Naming tips:** plural nouns (`/users`), lowercase, hyphen (`/order-items`), hierarchy sirf 1-2 level (`/users/5/orders`, zyada nested nahi), filter/sort/page ke liye **query params**: `/orders?status=paid&sort=-created_at&page=2`.

### Methods ka mapping (CRUD)

| Operation | Request | Success code | Safe? | Idempotent? |
|---|---|---|---|---|
| List | `GET /users` | 200 | Haan | Haan |
| Read | `GET /users/42` | 200 | Haan | Haan |
| Create | `POST /users` | **201 Created** (+ `Location` header) | Nahi | **Nahi** |
| Replace (poora) | `PUT /users/42` | 200 ya 204 | Nahi | **Haan** |
| Update (partial) | `PATCH /users/42` | 200 | Nahi | Depend karta hai (aam taur par design se idempotent banate hain, par guarantee nahi) |
| Delete | `DELETE /users/42` | 204 | Nahi | **Haan** |

- **Safe** = server ka data nahi badalta (sirf padhna).
- **Idempotent** = same request 1 baar ya 10 baar bhejo, **final result same**. (Detail Section 4 aur Section 8: Idempotency.)

### Status codes jo roz kaam aate hain

| Code | Matlab | Kab |
|---|---|---|
| **200** OK | Safal | GET/PUT/PATCH |
| **201** Created | Nayi cheez ban gayi | POST |
| **204** No Content | Safal, body nahi | DELETE |
| **400** Bad Request | Client ki galti (galat input) | Validation fail |
| **401** Unauthorized | Login/auth nahi hai | Token missing/invalid |
| **403** Forbidden | Login hai par permission nahi | Role access |
| **404** Not Found | Resource nahi mila | |
| **409** Conflict | State conflict | Duplicate, version mismatch |
| **429** Too Many Requests | Rate limit | |
| **500** Internal Server Error | Server mein bug | |
| **503** Service Unavailable | Server abhi handle nahi kar sakta | Overload/maintenance |

(Poori list Section 4 mein.)

### Ek poora request/response example

```
POST /api/v1/orders HTTP/1.1
Host: api.shop.com
Authorization: Bearer <token>
Content-Type: application/json
Idempotency-Key: 7c9e-4f1a              ← retry safe banane ke liye (neeche dekho)

{"restaurant_id": 42, "items": [{"id": 7, "qty": 2}]}
```

```
HTTP/1.1 201 Created
Location: /api/v1/orders/9981
Content-Type: application/json

{"id": 9981, "status": "placed", "total": 540}
```

### Baaki zaroori cheezein (short mein)

- **Pagination:** badi list ek saath mat bhejo. `?page=2&limit=20` ya **cursor-based** (`?cursor=abc`). (Detail Section 10.)
- **Versioning:** `/api/v1/...` (sabse common), ya header se. Breaking change ho to `v2`. (Detail Section 4.)
- **Consistent error format:**
  ```json
  { "error": { "code": "VALIDATION_ERROR", "message": "name is required", "field": "name" } }
  ```
- **Idempotency key:** `POST /payments` ko network timeout ke baad retry karoge to **double payment** ho sakti hai. Client ek unique `Idempotency-Key` bhejta hai, server uska result save karta hai aur same key dobara aane par naya payment nahi banata. (Stripe is pattern ke liye famous hai.)
- **HATEOAS:** response mein agle possible actions ke links dena. Theoretical REST ka hissa hai, par industry mein kam use hota hai. Interview mein naam aa sakta hai, bas ek line yaad rakho.

## 5. Types / Variants / Key concepts

**Richardson Maturity Model (sirf idea):**

| Level | Kya |
|---|---|
| 0 | Ek hi endpoint par sab (`POST /api`), RPC jaisa |
| 1 | Alag resources (`/users`, `/orders`) |
| 2 | Sahi HTTP methods + status codes (**zyadatar industry yahin hai**) |
| 3 | HATEOAS |

**REST vs RPC vs GraphQL (short, detail Section 4):**

| | REST | gRPC (RPC) | GraphQL |
|---|---|---|---|
| Style | Resources + HTTP methods | Function calls | Ek endpoint, client query likhta hai |
| Data format | JSON | Protobuf (binary) | JSON |
| Fit | Public APIs, CRUD | Internal service-to-service | Mobile/complex UIs jahan flexible data chahiye |
| Weakness | Over/under-fetching, kai round trips | Browser support limited | Caching mushkil, complexity |

## 6. Trade-offs

| Pros | Cons |
|---|---|
| Simple, universal, har language/tool support | **Over-fetching** (zarurat se zyada data) aur **under-fetching** (kai calls karni padti hain) |
| HTTP caching free mein | **Chatty:** ek screen ke liye kai requests |
| Stateless = easy scaling | Real-time/push nahi (uske liye WebSocket/SSE) |
| Human readable (JSON) | JSON binary se bada/slow |
| Debug aasan (curl, Postman) | Strict contract nahi (OpenAPI se solve hota hai) |

**Kab REST:** public APIs, CRUD-heavy apps, third-party integrations.
**Kab nahi:** internal high-throughput microservice calls (gRPC), flexible mobile data needs (GraphQL), live updates (WebSocket).

## 7. Real-world usage

- **Stripe, GitHub, Razorpay** jaise APIs REST-style (JSON over HTTPS) hain. Stripe ka **idempotency key** pattern bahut cited hai.
- Zyadatar company ke **public/external APIs** REST hote hain, aur internal mein gRPC/events mix.
- **OpenAPI (Swagger)** se REST APIs ko document aur test karte hain.

## 8. Code

Ek chhota **REST CRUD API** (Flask, in-memory). `pip install flask`

```python
from flask import Flask, jsonify, request

app = Flask(__name__)
users = {1: {"id": 1, "name": "Aman"}}   # DB ki jagah dict (sirf demo)
next_id = 2

@app.get("/api/v1/users")
def list_users():
    return jsonify(list(users.values())), 200

@app.get("/api/v1/users/<int:user_id>")
def get_user(user_id):
    user = users.get(user_id)
    if user is None:
        return jsonify({"error": "user not found"}), 404
    return jsonify(user), 200

@app.post("/api/v1/users")
def create_user():
    global next_id
    data = request.get_json(silent=True) or {}
    if not data.get("name"):
        return jsonify({"error": "name is required"}), 400
    user = {"id": next_id, "name": data["name"]}
    users[next_id] = user
    next_id += 1
    # 201 Created + Location header (naya resource kahan hai)
    return jsonify(user), 201, {"Location": f"/api/v1/users/{user['id']}"}

@app.put("/api/v1/users/<int:user_id>")
def replace_user(user_id):
    if user_id not in users:
        return jsonify({"error": "user not found"}), 404
    data = request.get_json(silent=True) or {}
    if not data.get("name"):
        return jsonify({"error": "name is required"}), 400
    users[user_id] = {"id": user_id, "name": data["name"]}   # poora replace
    return jsonify(users[user_id]), 200

@app.delete("/api/v1/users/<int:user_id>")
def delete_user(user_id):
    users.pop(user_id, None)        # DELETE idempotent: dobara karo, result same
    return "", 204

if __name__ == "__main__":
    app.run(port=5000)
```

Test:

```bash
curl -i http://127.0.0.1:5000/api/v1/users
curl -i -X POST http://127.0.0.1:5000/api/v1/users \
     -H "Content-Type: application/json" -d '{"name": "Riya"}'
curl -i http://127.0.0.1:5000/api/v1/users/2
curl -i -X DELETE http://127.0.0.1:5000/api/v1/users/2
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| URL mein verbs (`/getUser`, `/deleteOrder`) | Noun + HTTP method |
| Sab kuch `POST` se, ya error par bhi **200** | Sahi method aur sahi status code |
| "Stateless = server par koi data nahi" | Stateless ka matlab: server **request ke beech client ka session** yaad nahi rakhta. DB mein data to hota hi hai |
| `GET` se data badalna (`GET /delete?id=5`) | GET safe hona chahiye (crawlers, prefetch se galti se delete ho jaayega) |
| Bahut deep nesting (`/a/1/b/2/c/3/d/4`) | Flat rakho, query params use karo |
| "REST = HTTP + JSON" | Wo implementation detail hai, REST ek design style hai |
| Pagination ke bina list endpoint | 10 lakh records ek saath = server aur client dono ka crash |
| Payment `POST` ko retry-safe na banana | Idempotency key |

## 10. Interview Corner

**Q1. REST kya hai?**
> "REST ek architectural style hai jisme har cheez resource hoti hai, URL se identify hoti hai, aur HTTP methods se manipulate hoti hai. Ye stateless, cacheable aur layered hota hai, aur uniform interface deta hai. Data aam taur par JSON mein aata hai."

**Q2. REST ke principles/constraints batao.**
> "Client-server, stateless, cacheable, uniform interface, layered system, aur optional code-on-demand. System design ke liye sabse important stateless hai kyunki isse horizontal scaling aasan hoti hai."

**Q3. PUT, PATCH aur POST mein difference?**
> "POST nayi resource banata hai aur idempotent nahi hota. PUT poori resource ko replace karta hai aur idempotent hai. PATCH partial update karta hai."

**Q4. Idempotency kya hai aur kyun zaroori hai?**
> "Ek hi request ko kai baar bhejne par bhi final state same rehna. Network failure mein clients retry karte hain, to double effect (jaise double payment) se bachne ke liye ye zaroori hai. GET, PUT, DELETE naturally idempotent hain. POST ke liye idempotency key use karte hain."

**Q5. 401 aur 403 mein difference?**
> "401: tum authenticated nahi ho (token nahi ya galat). 403: tum authenticated ho par is cheez ki permission nahi."

**Q6. REST stateless kyun hai? Fayda kya hai?**
> "Server har request ko independent maanta hai, to koi bhi instance koi bhi request handle kar sakta hai. Isse load balancer ke peeche easily horizontal scale hota hai aur ek server mar jaaye to session kho nahi jaata."

**Q7. REST aur GraphQL mein kya difference? Kab kaun sa?**
> "REST mein alag endpoints aur fixed response hote hain, to over/under-fetching ho sakti hai. GraphQL mein client exact fields query karta hai. Simple CRUD aur public APIs ke liye REST, complex UI data needs ke liye GraphQL."

**Q8. Badi list ka API kaise design karoge?**
> "Pagination. Chhoti/static data ke liye offset-based, badi ya frequently changing list ke liye cursor-based, kyunki offset badhne par slow hota hai aur beech mein inserts se duplicates/miss ho sakte hain."

**Follow-up / trap:**
- *"Login ke liye session cookie use karte ho to REST stateless kaise?"* → Strictly, session server-side state hai. Stateless banane ke liye **token (JWT)** har request mein bhejte hain jisme info hoti hai, ya session ko **shared store (Redis)** mein rakhte hain taaki app servers khud stateless rahein. Dono practical tareeke hain, trade-off Section 14 mein.
- *"DELETE idempotent hai to dusri baar 404 kyun aata hai?"* → **Idempotent ka matlab server ki final state same hai**, response code same hona zaroori nahi.

**Design mein kaise bring karein:**
> "Main resource-oriented REST APIs banaunga: `POST /orders`, `GET /orders/{id}`. Versioned (`/v1`), paginated, consistent error format, aur payment jaise critical writes ke liye idempotency key ke saath. Service stateless hogi taaki LB ke peeche scale ho."

## 11. Quick Revision

- REST = **resources (noun URLs) + HTTP methods + stateless**.
- Constraints: client-server, **stateless**, cacheable, uniform interface, layered.
- **GET/PUT/DELETE idempotent, POST nahi.** Critical POST ke liye **idempotency key**.
- Sahi status codes: 200/201/204, 400/401/403/404/409/429, 500/503.
- List endpoints = **pagination** (cursor-based badi data ke liye).
- Weakness: over/under-fetching, chatty, real-time nahi.

---
---

# Topic 10: WebSockets

> **WebSockets ka poora explanation yahin hai.** Baad ke sections (Section 4: Networking, Section 18: Real-Time Systems) mein sirf naye angle (SSE/long polling comparison, chat/presence architecture) aayenge aur is note ka reference hoga.

## 1. Ye kya hai? (Simple definition)

**WebSocket** ek protocol hai jo client aur server ke beech **ek hi lambi-chalne wali TCP connection** par **dono taraf se (full-duplex)** real-time baat karne deta hai. Ek baar connection ban gaya to **server khud client ko data push** kar sakta hai, client ko baar-baar poochna nahi padta.

## 2. Real-life analogy

- **HTTP** = **chitthi/SMS**: tum bhejte ho, wo jawab deta hai. Naya sawal ho to dobara chitthi.
- **WebSocket** = **phone call**: ek baar call lag gayi, dono jab chahein tab bol sakte hain. Beech mein har baar "hello" nahi bolna padta.

Aur **polling** = tum har 5 second mein phone karke poochte ho "koi naya message?". Mehnga aur bekaar.

## 3. Ye zaroori kyun hai? (Problem it solves)

HTTP request-response model mein **server khud se kuch bhej nahi sakta**. Live cheezein (chat, cricket score, cab ki location, stock price) ke liye ye problem hai:

| Tareeka | Problem |
|---|---|
| **Short polling** (har X sec mein poocho) | Zyadatar requests khaali. Server par bekaar load, aur update late aata hai (X sec tak) |
| **Long polling** | Server request rok ke rakhta hai jab tak data na ho. Behtar, par har response ke baad nayi request + headers ka overhead |
| **WebSocket** | Ek connection, dono taraf se turant data, chhota overhead |

## 4. Kaise kaam karta hai? (How it works)

### Step 1: HTTP se shuru, phir "upgrade"

WebSocket connection **normal HTTP request** se shuru hoti hai (isse firewalls/proxies ke saath chal jaata hai), jisme client "protocol badlo" bolta hai:

```
GET /chat HTTP/1.1
Host: chat.example.com
Upgrade: websocket                              ← "mujhe WebSocket chahiye"
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==     ← random key
Sec-WebSocket-Version: 13
```

Server agar maan jaye to:

```
HTTP/1.1 101 Switching Protocols               ← 200 nahi, 101
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=   ← key se bana hua jawab
```

### Step 2: Ab HTTP khatam, WebSocket frames shuru

```
 Client                                   Server
   │ ── HTTP Upgrade request ───────────► │
   │ ◄── 101 Switching Protocols ──────── │
   │                                      │
   │ ◄══════ same TCP connection ═══════► │
   │ ── "hello" (frame) ────────────────► │
   │ ◄── "naya message aaya" (frame) ──── │   ← server ne khud push kiya
   │ ── ping ───────────────────────────► │
   │ ◄── pong ─────────────────────────── │   ← connection zinda hai
   │ ── close ──────────────────────────► │
```

- Data **frames** mein jaata hai (text ya binary). Header bahut chhota (kuch bytes), HTTP ke headers jaisa bhaari nahi.
- **Ping/Pong frames** heartbeat ke liye. **Close frame** se gracefully band hota hai.
- URL scheme: **`ws://`** (plain) aur **`wss://`** (TLS, production mein hamesha ye).
- **TCP ke upar** chalta hai, to ek connection ke andar **message order guaranteed** hai.

## 5. Types / Variants / Key concepts

### Real-time ke 4 tareeke ek saath (Section 4 mein detail, yahan comparison)

| | Short Polling | Long Polling | SSE (Server-Sent Events) | **WebSocket** |
|---|---|---|---|---|
| Direction | Client → Server (poocho) | Client → Server (rok ke) | **Server → Client** only | **Dono taraf** |
| Connection | Har baar nayi | Har response ke baad nayi | Ek lambi HTTP connection | Ek lambi connection |
| Overhead | Bahut zyada | Medium | Kam | **Sabse kam** |
| Latency | Poll interval tak | Kam | Kam | **Sabse kam** |
| Auto-reconnect | Khud banao | Khud banao | **Built-in** | Khud banao |
| Data type | Koi bhi | Koi bhi | Sirf text (UTF-8) | Text + binary |
| Use | Simple, kam frequency | Fallback | Notifications, live feed, stock ticker (one-way) | **Chat, games, collaboration, trading** |

**Rule of thumb:** sirf server → client chahiye to **SSE** kaafi (aasan, HTTP-friendly). Dono taraf frequent messages chahiye to **WebSocket**.

### WebSocket ko scale karne ki challenges (interview ka asli hissa)

WebSocket connections **stateful aur long-lived** hoti hain. Ye REST se bahut alag problem hai.

```
                        ┌──► WS Server A  (Alice connected)  ──┐
 Users ─► Load Balancer ─┼──► WS Server B  (Bob connected)    ──┼──► Redis Pub/Sub
        (WebSocket-aware)└──► WS Server C  (Charlie connected)──┘     ya Kafka
```

**Problem:** Alice server A par hai, Bob server B par. Alice ne Bob ko message bheja. Server A ko Bob ki connection nahi pata!

**Solutions:**
1. **Pub/Sub backplane:** Har WS server ek shared channel (Redis Pub/Sub, Kafka) se jura hota hai. Server A message publish karta hai, server B subscribe karke Bob ko push kar deta hai.
2. **Connection registry:** Redis mein `user_id → server_id` mapping rakho, to pata ho ki kis server ko message bhejna hai.

**Baaki challenges:**

| Challenge | Kya hota hai | Solution |
|---|---|---|
| **Memory/connection limit** | Har connection memory aur file descriptor leti hai | Tuning, event-driven servers, aur scale out. (Ek server kitne connections sambhalega: depend karta hai, ye test karke nikalte hain, tens of thousands se lakhs tak ho sakta hai) |
| **Dead connections** | Phone ne network khoya ya app band hua, par TCP ko turant pata nahi chalta (half-open connection) | **Heartbeat (ping/pong)** + timeout |
| **Proxy/LB idle timeout** | LB aksar idle connection kuch der (aam taur par ~60 sec default) baad kaat deta hai | Heartbeat se connection active rakho, ya LB timeout badhao |
| **Reconnect storm (thundering herd)** | Server restart hua to lakhon clients **ek saath** reconnect karte hain aur server dub jaata hai | Client mein **exponential backoff + jitter** (random delay) |
| **Authentication** | Browser WebSocket constructor mein custom headers nahi daal sakte | Short-lived token query param / cookie / pehle message mein bhejo. (URL mein token logs mein aa sakta hai, dhyan rakho) |
| **Delivery guarantee nahi** | Connection toot gayi to beech ke messages kho sakte hain | Message IDs, **ACK**, aur reconnect par "last_seen_id" se missed messages fetch karo |
| **Slow client / backpressure** | Client dheema hai, server ke buffer mein messages jamaa hote jaate hain | Buffer limit, slow client ko drop/disconnect |
| **Deployment** | Server restart par saare connections tootte hain | Graceful drain, rolling deploy, client auto-reconnect |

**LB ke baare mein:** LB ko WebSocket upgrade support karna chahiye (L7 LB ya L4). Connection ek hi backend se chipki rehti hai, to **sticky sessions ki zaroorat connection ke liye nahi hoti** (connection khud sticky hai). Par fallback transports (jaise Socket.IO ka long-polling) ke liye sticky chahiye ho sakta hai.

## 6. Trade-offs

| Pros | Cons |
|---|---|
| Real-time, **low latency**, bi-directional | **Stateful**, scale karna mushkil |
| Chhota per-message overhead | Har connection resource khaati hai |
| Server khud push kar sakta hai | Load balancer, proxy, firewall configuration |
| Ek connection reuse | Reconnect, heartbeat, ordering/delivery khud sambhalo |
| | HTTP caching, status codes, REST tooling nahi milta |

**Kab use karein:** chat, live collaboration (docs), multiplayer games, live trading/price tickers, live location tracking, typing indicators, presence.

**Kab NAHI:**
- Simple CRUD / request-response → REST.
- Sirf server → client, kam frequency → **SSE** ya polling bhi kaafi.
- Bahut kam frequent updates (har kuch minute mein) → polling/push notification sasta.

## 7. Real-world usage

- **Slack** apni real-time messaging ke liye WebSocket based API deta hai (documented).
- **Zerodha Kite Connect** live market ticks ke liye WebSocket streaming deta hai (documented).
- **Crypto exchanges** (jaise Binance) live price/order-book streams WebSocket par dete hain (documented).
- **Collaborative editors** (jaise Figma) real-time sync ke liye WebSockets use karte hain.
- WhatsApp, Telegram jaise messengers apne custom protocols par persistent connections use karte hain. Exact internals main yahan claim nahi karunga.

## 8. Code

**Server (Python, `websockets` library):** `pip install websockets` (v11+). Ye ek **simple broadcast chat server** hai: jo bhi message aaye, sabko bhejo.

```python
import asyncio
import websockets

connected = set()    # abhi connected saare clients

async def handler(ws):
    connected.add(ws)
    try:
        async for message in ws:                     # client ka har message
            print("Aaya:", message)
            websockets.broadcast(connected, message) # sab ko push (server -> clients)
    finally:
        connected.discard(ws)                        # disconnect par hatao

async def main():
    async with websockets.serve(handler, "localhost", 8765):
        print("WebSocket server ready: ws://localhost:8765")
        await asyncio.Future()                       # forever chalao

asyncio.run(main())
```

**Python client:**

```python
import asyncio
import websockets

async def main():
    async with websockets.connect("ws://localhost:8765") as ws:
        await ws.send("namaste sabko")
        print("Mila:", await ws.recv())

asyncio.run(main())
```

**Browser (JavaScript) client + reconnect with backoff + jitter:**

```javascript
let retry = 0;

function connect() {
  const ws = new WebSocket("wss://chat.example.com/ws?token=SHORT_LIVED_TOKEN");

  ws.onopen = () => {
    retry = 0;                                  // connect ho gaya, counter reset
    ws.send(JSON.stringify({ type: "hello" }));
  };

  ws.onmessage = (event) => {
    console.log("Server ne bheja:", JSON.parse(event.data));
  };

  ws.onclose = () => {
    // Exponential backoff + jitter: 1s, 2s, 4s ... max 30s, aur thoda random
    const delay = Math.min(30000, 1000 * 2 ** retry) * (0.5 + Math.random() / 2);
    retry++;
    setTimeout(connect, delay);                 // reconnect storm se bachne ke liye
  };
}

connect();
```

## 9. Common mistakes / misconceptions

| Galat soch | Sahi baat |
|---|---|
| "WebSocket HTTP se alag, poori naya connection hai" | Shuruaat HTTP Upgrade se hoti hai, phir wahi TCP connection WebSocket ban jaati hai |
| "WebSocket hamesha polling se behtar" | Simple/kam frequency use case mein overkill, aur scale karna mushkil |
| "Connection khula hai to client zinda hai" | Half-open connections hoti hain. **Heartbeat** zaroori |
| "WebSocket server ko aasani se scale kar sakte hain jaise REST" | Stateful hai. Pub/Sub backplane aur connection management chahiye |
| "TCP guarantee deta hai to message delivery guaranteed" | Sirf ek zinda connection ke andar. Connection tootne par beech ke messages kho sakte hain, app-level ACK/replay chahiye |
| "Sab real-time ke liye WebSocket" | Sirf one-way push ke liye SSE simple aur kaafi hota hai |
| "Reconnect simple retry loop hai" | Bina backoff/jitter ke thundering herd se server girta hai |

## 10. Interview Corner

**Q1. WebSocket kya hai aur HTTP se kaise alag hai?**
> "WebSocket ek persistent, full-duplex connection hai jisme server aur client dono kabhi bhi data bhej sakte hain. HTTP request-response hai jisme server khud push nahi kar sakta. WebSocket HTTP Upgrade se shuru hoti hai aur phir wahi TCP connection par frames chalte hain, to per-message overhead kam hota hai."

**Q2. WebSocket handshake kaise hota hai?**
> "Client HTTP GET bhejta hai `Upgrade: websocket` aur ek `Sec-WebSocket-Key` ke saath. Server `101 Switching Protocols` aur `Sec-WebSocket-Accept` (key se bana hua) bhejta hai. Uske baad protocol WebSocket ban jaata hai."

**Q3. Polling, long polling, SSE aur WebSocket mein kya difference aur kab kaun sa?**
> "Short polling mein client baar-baar poochta hai, wasteful hai. Long polling mein server request rok ke rakhta hai jab tak data na ho. SSE mein ek HTTP connection par server se client ko one-way stream hoti hai, built-in reconnect ke saath. WebSocket dono taraf ki low-latency communication deta hai. Chat aur games ke liye WebSocket, one-way notifications ya live feed ke liye SSE, aur kam frequency updates ke liye polling."

**Q3b. Chat app mein Alice server A par aur Bob server B par hai, message kaise pahunchega?**
> "Servers ke beech ek pub/sub backplane (Redis Pub/Sub ya Kafka) hoga. Server A message publish karega, server B jo Bob ki connection hold karta hai wo subscribe karke Bob ko push karega. Alternative: Redis mein user-to-server mapping rakh ke seedha sahi server ko forward karna."

**Q4. WebSocket servers ko scale kaise karoge?**
> "Servers ko horizontally scale karunga WebSocket-aware load balancer ke peeche. Connection stateful hoti hai, to cross-server messaging ke liye pub/sub, connection registry, heartbeats se dead connections detect karna, aur graceful drain se deploy. Per-server connection limit load test se nikalunga."

**Q5. Dead ya half-open connection kaise detect karoge?**
> "Heartbeat: server ping bhejta hai aur pong ka timeout wait karta hai. Na aaye to connection close karke resources free kar deta hai. Client side par bhi heartbeat ya timeout rakhta hoon taaki wo reconnect kare."

**Q6. Server restart par lakhon clients ek saath reconnect karein to?**
> "Thundering herd. Client side par exponential backoff aur jitter (random delay) lagata hoon, aur server side par connection rate limiting aur gradual rollout/draining."

**Q7. WebSocket mein authentication kaise?**
> "Handshake ke time short-lived token (query param ya cookie) ya connection ke baad pehle message mein token bhejke server verify karta hai. Token ko URL mein bhejne par logs mein leak ka dhyan rakhna padta hai, isliye short-lived aur single-use token behtar."

**Q8. Kya WebSocket message delivery guarantee karta hai?**
> "Nahi. TCP sirf ek zinda connection ke andar ordering aur reliability deta hai. Connection tootne par messages kho sakte hain. Isliye message IDs, ACKs, aur reconnect par last seen ID se missed messages dobara fetch karna padta hai (ya message ko durable storage/queue mein rakhna)."

**Follow-up / trap:**
- *"WebSocket ke liye sticky sessions chahiye?"* → Connection khud ek hi server se bandhi rehti hai, to connection ke liye alag sticky nahi chahiye. Par agar Socket.IO jaise library long-polling fallback use kare to sticky sessions chahiye ho sakte hain.
- *"Ek server par kitne WebSocket connections?"* → Fixed number nahi hota. Memory, file descriptor limits, message rate aur workload par depend karta hai. Load test karke batata hoon, aur estimation ke liye mention karta hoon ki typical tuned servers tens of thousands se lakhs tak connections hold kar sakte hain (approximate).
- *"Notification ke liye WebSocket ya SSE?"* → Sirf server → client hai to SSE simple aur proxy-friendly. Agar client se bhi frequent messages ya binary data chahiye to WebSocket.

**Design mein kaise bring karein:**
> "Chat/live tracking jaisi real-time requirement ke liye main WebSocket gateway layer rakhunga jo connections hold kare aur stateless backend services se alag ho. Cross-server delivery ke liye pub/sub, offline users ke liye message queue/DB, aur heartbeat + reconnect + backoff client mein."

## 11. Quick Revision

- WebSocket = **ek persistent, full-duplex connection**. Shuruaat **HTTP Upgrade (101)** se.
- Server **khud push** kar sakta hai. `ws://` / **`wss://`** (production mein).
- **Stateful** hai, scaling ka jawab: **pub/sub backplane** (Redis/Kafka) + connection registry.
- Zaroori cheezein: **heartbeat (ping/pong)**, **reconnect with backoff + jitter**, auth at handshake, ACK/replay (delivery guarantee nahi).
- One-way push → **SSE** kaafi. Two-way real-time → **WebSocket**. Kam frequency → polling.
- Idle timeouts (LB/proxy) ko heartbeat se handle karo.

---
---

# Topic 11: Operating System Fundamentals

> Sirf system design ke liye jo zaroori hai: OS kya karta hai, kernel/user space, system calls aur file descriptors.

## 1. Ye kya hai? (Simple definition)

**Operating System (OS)** wo software hai jo **hardware (CPU, RAM, disk, network)** aur **tumhare programs** ke beech baithta hai. Wo hardware ko manage karta hai, programs ko resources baantta hai, aur unhe ek doosre se alag rakhta hai.

OS ka dil **kernel** hai. Linux, Windows, macOS sab ke apne kernel hain. Servers par zyadatar **Linux** chalta hai.

## 2. Real-life analogy

**Bade restaurant ka manager:**
- Kitchen, tables, waiters (hardware) manager ke control mein.
- Har customer (program) direct kitchen mein nahi ghus sakta. Wo **waiter (system call)** se order deta hai.
- Manager decide karta hai kaun si table kis ko milegi (memory), kaun sa chef kab kaam karega (CPU scheduling), aur ek customer dusre ki plate ko haath na lagaye (isolation).

## 3. Ye zaroori kyun hai? (Problem it solves)

OS ke bina:
- Har program ko khud hardware chalana padta (disk ke sectors, network card ke registers).
- Ek buggy program poori machine **crash** kar deta ya doosre ka data padh leta.
- CPU/RAM ko kaun kitna use karega, koi fair tareeka nahi hota.

OS ye deta hai: **abstraction** (files, sockets), **isolation** (processes alag), aur **resource sharing** (CPU scheduling, memory management).

## 4. Kaise kaam karta hai? (How it works)

### OS ke main kaam

| Kaam | Kya karta hai | System design se connection |
|---|---|---|
| **Process management** | Programs ko chalana, CPU time baantna (scheduling) | Concurrency, thread pools |
| **Memory management** | RAM ka allocation, virtual memory | OOM, caching, swap (Topic 14) |
| **File system** | Disk par files ka organization | Storage, logging, databases |
| **I/O management** | Disk, network, devices | Bottlenecks (Topic 15) |
| **Networking** | TCP/IP stack kernel mein | Sockets, connection limits |
| **Security** | Users, permissions, isolation | Containers, access control |

### User space vs Kernel space

```
┌──────────────────────────────────────────────┐
│          USER SPACE                            │
│  Tumhara app (Python/Java), nginx, Redis ...  │
│  (restricted: hardware seedha nahi chhoo sakta)│
├───────────── System Call (syscall) ───────────┤
│          KERNEL SPACE                          │
│  Scheduler │ Memory Mgr │ File System │ TCP/IP │
│  (privileged: hardware access karta hai)      │
├──────────────────────────────────────────────┤
│               HARDWARE                         │
│        CPU │ RAM │ Disk │ Network Card        │
└──────────────────────────────────────────────┘
```

- **User mode:** Tumhara code yahan chalta hai. Restricted.
- **Kernel mode:** Kernel ka code yahan. Poora hardware access.
- Jab tumhare code ko kuch OS-level chahiye (file padhna, network packet bhejna, memory lena), wo **system call** karta hai: user mode se kernel mode mein jaana, kaam, aur wapas.

**System call ka cost:** Mode switch thoda mehnga hota hai (microsecond ke aas-paas). Isliye bahut zyada chhote syscalls (jaise 1 byte ka `write` baar-baar) slow hote hain, aur **batching/buffering** kaam aati hai.

**Kuch common syscalls:** `open`, `read`, `write`, `close`, `socket`, `accept`, `fork`, `mmap`, `epoll_wait`.

### File Descriptor (FD): sabse important idea

Unix/Linux ka motto: **"everything is a file."** Jab tum file, socket, ya pipe kholte ho, OS ek chhota integer deta hai jise **file descriptor** kehte hain. Aage ka saara kaam usi number se hota hai.

```
FD 0 = stdin    FD 1 = stdout    FD 2 = stderr
FD 3 = tumhari kholi hui file
FD 4 = ek network socket (client connection)
FD 5 = ek aur client connection ...
```

**Ye kyun important hai:** Har client connection ek **FD** khati hai. OS har process ko limited FDs deta hai (default aksar 1024, `ulimit -n`). Isliye busy server par **"Too many open files"** error aata hai aur naye connections reject ho jaate hain. Production servers par ye limit badhai jaati hai.

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Kernel** | OS ka core, hardware ko control karta hai |
| **Monolithic vs Microkernel** | Linux monolithic (sab kernel mein, fast). Microkernel mein kam cheezein kernel mein (secure, par slow). Sirf naam yaad rakho |
| **Shell** | Command line interface jo kernel se baat karta hai (bash) |
| **Daemon/Service** | Background mein chalne wala program (nginx, sshd) |
| **Virtualization / VM** | Ek machine par kai OS (hypervisor) |
| **Container** | Alag OS nahi, **ek hi kernel share** karta hai par isolated (namespaces + cgroups). Detail Section 16 |

## 6. Trade-offs

| Cheez | Fayda | Nuksan |
|---|---|---|
| **Kernel/user isolation** | Safe, ek app crash ho to poori machine nahi | Syscall overhead |
| **VM** | Strong isolation, alag OS | Heavy (poora OS), slow boot |
| **Container** | Halka, fast start, density | Kernel shared, isolation VM se kam |

## 7. Real-world usage

- Internet ke zyadatar servers **Linux** par chalte hain.
- **Docker/Kubernetes** containers Linux kernel ke **namespaces** (isolation) aur **cgroups** (resource limits: CPU/memory) par bane hain.
- **Nginx, Redis, Node.js** `epoll` (Linux syscall) use karke hazaron connections ek thread se sambhalte hain (Topic 13, 15).

## 8. Code

```python
import os
import socket
import resource   # Linux/Mac

print("Mera Process ID:", os.getpid())

# File kholo -> OS ek file descriptor deta hai
f = open("/tmp/demo.txt", "w")
print("File ka FD:", f.fileno())           # aam taur par 3

# Socket bhi ek FD hai ("everything is a file")
s = socket.socket()
print("Socket ka FD:", s.fileno())         # aam taur par 4

# Is process ke liye kitne FDs ki limit hai?
soft, hard = resource.getrlimit(resource.RLIMIT_NOFILE)
print(f"Open files limit -> soft: {soft}, hard: {hard}")

s.close()
f.close()
```

Command line:

```bash
ulimit -n                      # current FD limit
ls /proc/<pid>/fd | wc -l      # ek process ne kitne FDs khole hain (Linux)
strace -c python script.py     # kaun se syscalls kitni baar hue (Linux)
```

## 9. Common mistakes / misconceptions

| Galat soch | Sahi baat |
|---|---|
| "Container = chhoti VM" | Container ke paas apna kernel nahi, host ka kernel share karta hai |
| "Socket aur file alag duniya hain" | Dono FD hain, same OS abstraction |
| "Server par connection limit sirf CPU/RAM se aati hai" | FD limit (`ulimit`) bhi ek bada limit hai |
| "System call free hai" | Mode switch ka cost hota hai |
| "OS sirf programs chalata hai" | Memory, files, I/O, networking, security sab manage karta hai |

## 10. Interview Corner

**Q1. Operating System kya karta hai?**
> "OS hardware aur applications ke beech ka layer hai. Wo process scheduling, memory management, file system, I/O aur networking sambhalta hai, aur processes ko ek doosre se isolate karta hai."

**Q2. Kernel kya hai?**
> "OS ka core part jo privileged mode mein chalta hai, hardware ko directly control karta hai aur scheduling, memory, file system aur networking provide karta hai."

**Q3. User mode aur kernel mode mein difference? System call kya hai?**
> "User mode mein application code restricted hota hai. Hardware ya protected resources chahiye to wo system call karta hai, jisse CPU kernel mode mein jaata hai, kernel kaam karta hai aur wapas aata hai. Ye isolation aur safety ke liye hai."

**Q4. File descriptor kya hai? 'Too many open files' kyun aata hai?**
> "FD ek integer handle hai jo OS file, socket ya pipe ke liye deta hai. Har process ki FD limit hoti hai. Busy server par har connection ek FD leti hai, to limit khatam hone par naye connections fail hote hain. Solution: `ulimit` badhana, connections ko theek se close karna (leaks check), aur connection pooling."

**Q5. VM aur container mein difference?**
> "VM poora alag guest OS chalata hai hypervisor ke upar, to strong isolation par heavy. Container host kernel share karta hai aur namespaces/cgroups se isolate hota hai, to halka aur fast hai par isolation thoda kam."

**Q6. Syscall costly kyun hota hai aur kaise kam karein?**
> "User se kernel mode switch aur uska overhead. Batching, buffering aur kam syscalls (jaise bade reads/writes) se kam karte hain."

**Follow-up / trap:**
- *"Server ek hi port par lakhon connections kaise sambhalta hai jabki FD limit hoti hai?"* → FD limit badhai jaati hai (`ulimit`, system-wide limits), aur event-driven I/O (`epoll`) se ek thread bahut saare FDs monitor karta hai. (Topic 13, 15.)
- *"Container aur VM ke security difference?"* → Container ka kernel shared hai, to kernel vulnerability se escape ka risk. Isliye sensitive multi-tenant mein VM/microVM (jaise Firecracker) bhi use hote hain.

**Design mein kaise bring karein:**
> "Capacity plan karte waqt main OS-level limits bhi dhyan mein rakhta hoon: file descriptors, ephemeral ports, aur memory. Production servers mein ulimit tune karke aur connection pooling use karta hoon."

## 11. Quick Revision

- OS = hardware aur apps ke beech: **process, memory, file system, I/O, network, security**.
- **Kernel mode** (privileged) vs **user mode** (restricted). Beech ka bridge: **system call**.
- **File descriptor** = file/socket ka integer handle. Har connection = ek FD. Limit = `ulimit -n`.
- "Too many open files" = FD limit ya leak.
- **Container = shared kernel**, VM = alag guest OS.
- Syscalls ka overhead hota hai: batch/buffer karo.

---
---

# Topic 12: Processes & Threads

## 1. Ye kya hai? (Simple definition)

- **Process:** Chalta hua program. Iske paas **apni alag memory**, apne resources (FDs) hote hain. Ek process doosre ki memory nahi dekh sakta.
- **Thread:** Process ke **andar** ek chhota execution unit. Ek process mein kai threads ho sakte hain jo **same memory share** karte hain.

## 2. Real-life analogy

**Restaurant (process) aur uske waiters (threads):**
- **Process** = poora restaurant. Apni kitchen, apna stock, apni building. Dusra restaurant (process) bilkul alag.
- **Thread** = restaurant ke andar kaam karne wale waiters. Sab **same kitchen aur stock share** karte hain. Isliye fast coordination hota hai, par do waiters ek hi plate ek saath uthayein to **jhagda** (race condition).

## 3. Ye zaroori kyun hai? (Problem it solves)

Ek hi kaam (single thread) hoga to:
- Ek user ki request fasi (jaise slow DB call) to baaki sab wait karenge.
- Multi-core CPU ke baaki cores bekaar rahenge.

Processes/threads se server **kai kaam ek saath** kar pata hai aur **cores ko use** kar pata hai.

## 4. Kaise kaam karta hai? (How it works)

### Process vs Thread, memory ka picture

```
        PROCESS A                          PROCESS B
┌──────────────────────────┐      ┌──────────────────────────┐
│  Code │ Heap (shared)    │      │  Code │ Heap             │
│       │                  │      │       │                  │
│ Thread1 Thread2 Thread3  │      │  Thread1                 │
│ [stack] [stack] [stack]  │      │  [stack]                 │
└──────────────────────────┘      └──────────────────────────┘
   threads: heap/code SHARE,         A aur B ki memory
   har thread ka apna STACK          ek doosre se ISOLATED
```

- **Process:** apna address space (code, heap, stack, FDs).
- **Thread:** apna **stack** aur registers, par **heap, code, FDs process ke saath shared**.

### Process ki states (simple)

```
 New ──► Ready ◄──────────────┐
           │  (scheduler      │ (time slice khatam / preempt)
           ▼   ne chuna)      │
        Running ──────────────┘
           │
           ▼ (I/O ya lock ka wait)
        Waiting/Blocked ──► (I/O pura) ──► Ready
           │
           ▼
       Terminated
```

### Context switch

CPU ek time par ek core par ek hi thread chala sakta hai. **Scheduler** threads ko baari baari se chalata hai. Jab ek thread se doosre par jaate hain to current thread ka state (registers, program counter) save karna aur naya load karna padta hai. Ise **context switch** kehte hain.

- **Cost hai:** CPU cache/TLB cold ho jaate hain, scheduler ka kaam. (Order of microseconds, approximate.)
- **Process switch > Thread switch** (process switch mein memory mapping bhi badalni padti hai, thread switch mein same address space hai).
- Bahut zyada threads banaoge to CPU kaam ke bajaye **context switching mein time** lagayega.

### IPC (Inter-Process Communication)

Processes ki memory alag hai, to unhe baat karne ke liye mechanism chahiye: **pipes**, **sockets** (same machine par bhi), **shared memory**, **message queues**, files, signals. Microservices/containers sab network sockets se baat karte hain (isi ka bada roop).

## 5. Types / Variants / Key concepts

### Process vs Thread

| | Process | Thread |
|---|---|---|
| Memory | Alag (isolated) | Shared (heap), alag stack |
| Creation cost | Zyada | Kam |
| Context switch | Mehnga | Sasta |
| Communication | IPC (mushkil) | Shared memory (aasan, par race conditions) |
| Crash | Ek crash, baaki safe | Ek thread ki galti poore process ko le doobti hai |
| Security/Isolation | Strong | Weak |
| Example | Alag browser tab (Chrome) | Server ke request-handling threads |

### Server ke concurrency models

| Model | Kaise | Example |
|---|---|---|
| **Process per connection** | Har client ke liye naya process | PostgreSQL (har connection ke liye backend process) |
| **Thread per connection/request** | Har request ke liye thread (ya thread pool) | Tomcat, MySQL (thread per connection), Java Spring MVC |
| **Event loop (single thread + non-blocking I/O)** | Ek thread, hazaron connections | Node.js, Nginx workers, Redis (commands ek thread mein) |
| **Lightweight threads** | Runtime ke "green threads" | Go **goroutines**, Java **virtual threads** (Java 21+), Python `asyncio` coroutines |

(Detail agle topic mein.)

### Real examples

- **Chrome** har tab/site ko alag process mein chalata hai taaki ek tab crash ho to browser na gire aur security achhi rahe.
- **PostgreSQL** per-connection process use karta hai, isliye hazaron direct connections mehngi padti hain. Isi wajah se **connection pooling** (PgBouncer) common hai.
- **Nginx** kam worker processes (aam taur par ~cores ke barabar) chalata hai, har worker event loop se hazaron connections sambhalta hai.

### Python ka GIL (interview mein aksar aata hai)

CPython mein **GIL (Global Interpreter Lock)** hota hai: ek time par sirf ek thread Python bytecode chala sakta hai.
- **I/O-bound** kaam mein threads madad karte hain (wait ke dauran GIL chhoot jaata hai).
- **CPU-bound** kaam mein threads se speed nahi badhti. **multiprocessing** (alag processes) use karo.
- (Python ke naye versions mein optional "free-threaded" build aa raha hai, par default CPython mein GIL hi hai.) Java/Go mein ye limitation nahi.

## 6. Trade-offs

| Approach | Pros | Cons | Kab |
|---|---|---|---|
| **Multi-process** | Strong isolation, ek crash baaki ko nahi giraata, GIL bypass | Heavy, memory zyada, IPC complex | CPU-bound, fault isolation, Python |
| **Multi-thread** | Light, shared memory fast | Race conditions, deadlocks, ek bug sab giraa sakta hai | I/O-bound, shared state |
| **Event loop** | Bahut saare connections kam memory se | Blocking call poora loop rok deta hai, CPU-heavy kaam bura | Network I/O-heavy servers |

**Thread pool kyun:** har request par naya thread banana mehnga hai (creation + ~1 MB stack aam taur par Java mein). **Pool** mein fixed threads banaye rakhte hain aur reuse karte hain, aur load par limit lagti hai.

## 7. Real-world usage

(Upar "Real examples" mein: Chrome, PostgreSQL, Nginx, Redis, Node.js, Go goroutines.)

## 8. Code

**1) Memory sharing ka fark (thread vs process):**

```python
import threading
import multiprocessing

counter = 0

def increment():
    global counter
    counter += 1

if __name__ == "__main__":
    t = threading.Thread(target=increment)
    t.start(); t.join()
    print("Thread ke baad :", counter)    # 1  (memory shared)

    p = multiprocessing.Process(target=increment)
    p.start(); p.join()
    print("Process ke baad:", counter)    # 1  (child ne apni copy badli, parent ka nahi)
```

**2) CPU-bound vs I/O-bound: threads kab kaam karte hain, kab nahi:**

```python
import time
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

def cpu_task(n):                 # CPU-bound: sirf calculation
    total = 0
    for i in range(n):
        total += i * i
    return total

def io_task(_):                  # I/O-bound: wait karna (network/DB jaisa)
    time.sleep(1)

def run(label, executor_cls, fn, args, workers=4):
    start = time.perf_counter()
    with executor_cls(max_workers=workers) as ex:
        list(ex.map(fn, args))
    print(f"{label:<28}: {time.perf_counter() - start:.2f}s")

if __name__ == "__main__":
    cpu_args = [5_000_000] * 4
    io_args = [None] * 4

    run("CPU-bound  + Threads",   ThreadPoolExecutor,  cpu_task, cpu_args)   # slow (GIL)
    run("CPU-bound  + Processes", ProcessPoolExecutor, cpu_task, cpu_args)   # fast (4 cores par)
    run("I/O-bound  + Threads",   ThreadPoolExecutor,  io_task,  io_args)    # ~1s (parallel wait)
    run("I/O-bound  + Processes", ProcessPoolExecutor, io_task,  io_args)    # ~1s par heavy
```

Expected pattern (numbers machine par depend karte hain): CPU-bound mein **processes** jeete, I/O-bound mein **threads** kaafi hain aur halke bhi.

## 9. Common mistakes / misconceptions

| Galat soch | Sahi baat |
|---|---|
| "Zyada threads = zyada speed" | Cores se zyada CPU-bound threads sirf context-switching badhate hain |
| "Threads hamesha processes se behtar" | Isolation aur fault tolerance ke liye processes behtar |
| "Python threads parallel CPU kaam karte hain" | GIL ki wajah se nahi (CPython mein). I/O mein help, CPU mein multiprocessing |
| "Thread safe automatically hota hai" | Shared memory = race conditions. Locks/immutability chahiye |
| "Node.js single thread = slow" | Event loop se I/O-heavy workloads mein bahut efficient. CPU-heavy kaam se blocking hoti hai |
| "Har request ke liye naya thread bana do" | Thread pool use karo, limits lagao |

## 10. Interview Corner

**Q1. Process aur thread mein difference?**
> "Process ka apna alag address space aur resources hote hain, isolated hota hai. Thread process ke andar hota hai aur heap, code, FDs share karta hai, sirf stack aur registers alag. Thread creation aur context switch sasta hai par shared memory se race conditions aate hain. Process mein isolation strong hai par heavy."

**Q2. Context switch kya hai aur kyun costly?**
> "Scheduler jab CPU ko ek thread/process se doosre par deta hai to pehle ka state save aur naya load karna padta hai. Cache aur TLB bhi cold ho sakte hain. Bahut zyada threads hon to CPU asli kaam ki jagah switching mein time lagata hai."

**Q3. Multi-threading aur multi-processing mein kab kya?**
> "I/O-bound aur shared state ke liye threads. CPU-bound (Python mein khaas karke), fault isolation, ya security ke liye processes."

**Q4. Thread pool kya hai aur kyun?**
> "Pehle se bane hue threads ka set jo tasks reuse karte hain. Thread creation ka cost bachta hai aur concurrency par limit lagti hai, jisse server overload se bachta hai."

**Q5. GIL kya hai?**
> "CPython ka lock jo ek time par ek hi thread ko Python bytecode chalane deta hai. I/O-bound mein threads kaam karte hain par CPU-bound mein parallelism nahi milti, uske liye multiprocessing use karte hain."

**Q6. Nginx/Node.js ek thread se hazaron connections kaise handle karte hain?**
> "Event loop aur non-blocking I/O. Wo `epoll` jaise mechanism se kai connections monitor karte hain aur jis par data ready hota hai sirf wahi process karte hain, wait mein thread block nahi hota."

**Q7. PostgreSQL mein connection pooling kyun zaroori hai?**
> "Postgres har connection ke liye alag process chalata hai, jo memory aur context switching ke liye mehnga hai. Hazaron direct connections se performance girta hai, to pooler (PgBouncer) kam persistent connections multiplex karta hai."

**Follow-up / trap:**
- *"Thread crash karta hai to kya hota hai?"* → Agar unhandled fatal error (jaise memory corruption/segfault) ho to poora process gir sakta hai kyunki memory shared hai. Process model mein sirf wahi process girta hai.
- *"Kitne threads rakhne chahiye?"* → CPU-bound: lagbhag cores ke barabar. I/O-bound: zyada (wait ke hisaab se). Load test se tune karo. (Rule of thumb Topic 13 mein.)

**Design mein kaise bring karein:**
> "App server ek thread pool ya event loop model par chalega, aur stateless hoga. CPU-heavy kaam (jaise image processing) ko main alag worker processes/queue consumers mein daalunga taaki request threads block na hon."

## 11. Quick Revision

- **Process** = isolated memory. **Thread** = process ke andar, **heap share**, stack alag.
- Context switch sasta threads mein, mehnga processes mein. Zyada threads ≠ zyada speed.
- Models: **process-per-conn** (Postgres), **thread-per-conn/pool** (Tomcat), **event loop** (Nginx, Node, Redis), **lightweight threads** (goroutines, virtual threads).
- **GIL:** Python threads I/O mein help, CPU mein nahi → multiprocessing.
- Chrome = process per tab (isolation). Postgres ke liye = connection pooler.
- CPU-heavy kaam request path se alag rakho.

---
---

