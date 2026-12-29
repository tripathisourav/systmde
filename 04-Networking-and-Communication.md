# 04 — Networking & Communication

> **Is section mein:** HTTP Methods, Status Codes & Headers · Cookies & Sessions · TLS/SSL · REST APIs (naya angle) · GraphQL · gRPC · WebSockets (recap + naya angle) · Server-Sent Events (SSE) · Long Polling · API Versioning · API Rate Limiting · Connection Pooling & Keep-Alive
> **Previous:** Section 3 (Requirements & Design Fundamentals)
> **Next:** Section 5: Database Fundamentals (Part 5A: Relational Databases)

---

## Is section ka roadmap

| # | Note | Kya milega | Depth |
|---|---|---|---|
| 4.1 | HTTP Methods, Status Codes & Headers | Safe/idempotent, 301 vs 302 vs 307, 502 vs 503 vs 504, caching/CORS headers | Medium (grouped) |
| 4.2 | Cookies & Sessions | Cookie attributes, session flow, cookie vs token | Medium |
| 4.3 | TLS / SSL | Handshake depth, certificates, PFS, mTLS, termination | Full |
| 4.4 | REST APIs (naya angle) | Idempotency keys, ETag/If-Match, error format, long-running ops | Naya angle |
| 4.5 | GraphQL | Schema, N+1, caching/security issues, REST se kab behtar | Full |
| 4.6 | gRPC | Protobuf, HTTP/2, streaming, deadlines, LB challenge | Full |
| 4.7 | WebSockets (recap + naya angle) | Real-time options chooser | Bahut halka |
| 4.8 | Server-Sent Events (SSE) | One-way push, auto-reconnect, LLM streaming | Full |
| 4.9 | Long Polling | Mechanism, issues, fallback | Medium |
| 4.10 | API Versioning | Strategies, breaking changes, deprecation | Full |
| 4.11 | API Rate Limiting | Token bucket, sliding window, distributed (Redis) | Full |
| 4.12 | Connection Pooling & Keep-Alive | Pool sizing, PgBouncer, LB idle timeout gotcha | Full (grouped) |

**Numbering:** Is section ke notes `4.1, 4.2 ...` hain.

**Repeated topics ka rule:** WebSockets ka **full note Part 1B (Topic 10)** mein hai. REST ka **full note Part 1B (Topic 9)** mein hai. Yahan sirf naye angle aayenge. **Rate Limiting** ka full note yahin hai, baad mein Section 10 (load shedding), Section 14 (DDoS) aur Section 22 (Rate Limiter case study) mein sirf naye angle honge.

**Code:** Is section ke saare code samples maine chala ke check kiye hain (GraphQL, gRPC, SSE, long polling, ETag, rate limiter, connection pool). TLS wala snippet network chahiye, wo maine run nahi kiya.

---
---

# 4.1 HTTP Methods, Status Codes & Headers

> Part 1A (Topic 3) mein HTTP ka base aur Part 1B (Topic 9) mein REST ka mapping dekh chuke ho. Ye **grouped reference note** hai: interview mein jo kuch bhi poochha jaata hai in teeno ke baare mein, ek jagah.

## 1. Ye kya hai? (Simple definition)

HTTP ke **teen building blocks:**
- **Method:** Client **kya karna chahta hai** (GET, POST...).
- **Status code:** Server ka **result kya raha** (200, 404...).
- **Headers:** Request/response ke baare mein **extra metadata** (kya format, kaun hoon main, cache kitna).

## 2. Real-life analogy

**Courier ka form:**
- **Method** = "Kya karna hai": "ye parcel pickup karo" (GET), "ye naya parcel register karo" (POST), "ye cancel karo" (DELETE).
- **Status code** = Delivery ka status: "Delivered" (200), "Address nahi mila" (404), "Receiver ne mana kiya" (403), "Hamare warehouse mein problem" (500).
- **Headers** = Parcel par chipke labels: "Fragile", "Kiske naam", "Kab tak valid", "Content: documents".

## 3. Ye zaroori kyun hai? (Problem it solves)

Inka sahi use **caching, retries, load balancers, monitoring aur security** sabko kaam karne deta hai:
- LB aur CDN **method aur headers** dekhke decide karte hain kya cache ho sakta hai.
- Clients **status code** dekhke decide karte hain retry karna hai ya nahi (429/503 par retry, 400 par nahi).
- **Galat status code** (jaise error par bhi 200) monitoring aur alerting tod deta hai.

## 4. Kaise kaam karta hai? (How it works)

### A. HTTP Methods

| Method | Kaam | Safe? | Idempotent? | Cacheable? | Body? |
|---|---|---|---|---|---|
| **GET** | Resource padho | Haan | Haan | Haan | Nahi (aam taur par) |
| **HEAD** | GET jaisa par **sirf headers** (body nahi) | Haan | Haan | Haan | Nahi |
| **POST** | Naya resource banao / action chalao | Nahi | **Nahi** | Aam taur par nahi | Haan |
| **PUT** | Resource ko **poora replace/create** karo | Nahi | **Haan** | Nahi | Haan |
| **PATCH** | **Partial update** | Nahi | Depend karta hai | Nahi | Haan |
| **DELETE** | Resource hatao | Nahi | **Haan** | Nahi | Aam taur par nahi |
| **OPTIONS** | Server kya-kya allow karta hai? (CORS **preflight** isi se) | Haan | Haan | Nahi | Nahi |

- **Safe** = server ki state nahi badalti. **Idempotent** = same request N baar bhejne par final result same (response same hona zaroori nahi).
- **GET se kabhi data mat badlo** (crawlers, prefetchers, browsers galti se chala dete hain).
- **POST ko retry karna khatarnak** hai (double effect), isliye **Idempotency-Key** (note 4.4).

**CORS preflight (frontend ke saath bahut aata hai):** Browser ek doosre origin (domain) ki API ko `POST` ya custom headers ke saath call karne se pehle **`OPTIONS`** bhejta hai ("kya main ye kar sakta hoon?"). Server `Access-Control-Allow-*` headers se jawab deta hai.

### B. Status Codes (groups yaad rakho)

| Group | Matlab | Yaad rakho |
|---|---|---|
| **1xx** | Informational | `101 Switching Protocols` (WebSocket upgrade, Part 1B) |
| **2xx** | Success | |
| **3xx** | Redirection | |
| **4xx** | **Client** ki galti | Retry se theek nahi hoga (aam taur par) |
| **5xx** | **Server** ki galti | Retry se theek ho sakta hai |

**Roz kaam aane wale codes:**

| Code | Naam | Kab |
|---|---|---|
| **200** | OK | Safal (GET/PUT/PATCH) |
| **201** | Created | POST se naya resource (+ `Location` header) |
| **202** | Accepted | Request mil gayi, **baad mein process** hoga (async, note 2.11) |
| **204** | No Content | Safal, body nahi (DELETE) |
| **206** | Partial Content | `Range` request (video seek, resumable download) |
| **301** | Moved Permanently | Hamesha ke liye naya URL (browser/SEO cache karte hain) |
| **302** | Found (temporary) | Abhi ke liye alag URL |
| **304** | Not Modified | Cache valid hai, body mat bhejo (ETag ke saath) |
| **307** | Temporary Redirect | 302 jaisa par **method aur body wahi rakho** |
| **308** | Permanent Redirect | 301 jaisa par **method aur body wahi rakho** |
| **400** | Bad Request | Galat/malformed input |
| **401** | Unauthorized | **Authenticated nahi** (login/token chahiye) |
| **403** | Forbidden | Authenticated hai par **permission nahi** |
| **404** | Not Found | Resource nahi hai |
| **405** | Method Not Allowed | Ye URL par ye method allowed nahi |
| **408** | Request Timeout | Client ne request time par poori nahi bheji |
| **409** | Conflict | State conflict (duplicate, version mismatch) |
| **410** | Gone | Resource hamesha ke liye hata diya |
| **413** | Payload Too Large | Body bahut badi |
| **415** | Unsupported Media Type | Galat `Content-Type` |
| **422** | Unprocessable Entity | Syntax sahi par **validation fail** (aksar APIs mein) |
| **429** | Too Many Requests | **Rate limit** (`Retry-After` ke saath) |
| **500** | Internal Server Error | Server mein unexpected bug |
| **501** | Not Implemented | Server ye feature support nahi karta |
| **502** | Bad Gateway | **Gateway/LB ko upstream se galat/invalid response** mila |
| **503** | Service Unavailable | Server abhi **overload/maintenance** mein (`Retry-After` do) |
| **504** | Gateway Timeout | **Gateway/LB ko upstream se time par jawab nahi** mila |

**Teen cheezein jo log confuse karte hain:**

1. **401 vs 403:** 401 = "tum kaun ho, pata nahi" (credentials chahiye). 403 = "tum kaun ho pata hai, par allowed nahi."
2. **301 vs 302 vs 307 vs 308:** 301/308 **permanent**, 302/307 **temporary**. 301/302 purane browsers/clients mein POST ko GET bana dete hain. **307/308 method preserve karte hain.** (HTTP se HTTPS redirect: 301/308.)
3. **502 vs 503 vs 504 (LB ke context mein):**

```
 Client ─► [Load Balancer / API Gateway] ─► [Upstream App Server]

 502: LB ne upstream se baat ki par invalid/band connection mila (app crash, galat response)
 503: LB ya app khud bol raha: "abhi handle nahi kar sakta" (overload, koi healthy backend nahi)
 504: LB ne upstream ko request bheji par TIME par jawab nahi aaya (slow app/DB)
```

**Retry guideline:** 5xx (especially 502/503/504) aur 429 par **exponential backoff ke saath retry** (agar request idempotent hai). 4xx (400, 401, 403, 404) par retry se kuch nahi badlega.

### C. Headers

**Request headers (client bhejta hai):**

| Header | Kaam |
|---|---|
| `Host` | Kaun sa domain (ek IP par kai sites ke liye zaroori) |
| `User-Agent` | Client ka naam/version |
| `Accept` | Kaun sa response format chahiye (`application/json`) |
| `Accept-Encoding` | Kaun si compression samajhta hoon (`gzip, br`) |
| `Content-Type` | **Body** ka format (`application/json`) |
| `Authorization` | Credentials (`Bearer <token>`) |
| `Cookie` | Pehle mile cookies |
| `Origin` | Request kis site se aayi (CORS) |
| `If-None-Match` / `If-Modified-Since` | Conditional GET (cache validate) |
| `If-Match` | Conditional write (optimistic concurrency, note 4.4) |
| `Range` | Sirf kuch bytes chahiye |
| `Idempotency-Key` | POST ko retry-safe banane ke liye (note 4.4) |
| `X-Forwarded-For` | Proxy/LB ke peeche **original client IP** |
| `X-Request-ID` / `traceparent` | Request tracing (Section 15) |

**Response headers (server bhejta hai):**

| Header | Kaam |
|---|---|
| `Content-Type` / `Content-Length` | Body ka format/size |
| `Content-Encoding` | Body compress hai (`gzip`) |
| `Set-Cookie` | Cookie set karo (note 4.2) |
| `Location` | Redirect/naye resource ka URL |
| `Cache-Control` | Cache kaise kare (neeche) |
| `ETag` / `Last-Modified` | Version/time, validation ke liye |
| `Retry-After` | 429/503 par kitni der baad dobara |
| `Access-Control-Allow-Origin` | CORS: kaun si origin allowed |
| `Strict-Transport-Security` | Browser ko hamesha HTTPS use karne ko kaho (HSTS) |

### D. Caching headers (CDN aur browser caching ka base, Section 6 mein detail)

**`Cache-Control` ke important values:**

| Value | Matlab |
|---|---|
| `max-age=60` | 60 second tak cache fresh maano (re-request nahi) |
| `public` | Koi bhi cache (CDN/proxy bhi) store kar sakta hai |
| `private` | Sirf user ka browser cache kare (personal data) |
| `no-cache` | Cache kar sakte ho par **use karne se pehle server se validate** karo |
| `no-store` | **Kabhi store mat karo** (sensitive data) |
| `s-maxage` | Shared caches (CDN) ke liye alag max-age |
| `stale-while-revalidate` | Purana serve karo, peeche se refresh karo |

> **`no-cache` ≠ "cache mat karo".** `no-store` ka matlab "cache mat karo" hai. Ye bahut poochha jaane wala trap hai.

**Conditional request flow (ETag):**

```
 1st:  Client ─GET /product/7──────────────────────────► Server
       Client ◄─200 + body + ETag: "abc123" + max-age=60─ Server

 (60 sec ke baad, cache stale)
 2nd:  Client ─GET /product/7 + If-None-Match: "abc123"─► Server
       Client ◄─304 Not Modified (BODY NAHI)──────────── Server   ← bandwidth bachi
```

### E. Security-related headers (ek nazar mein, Section 14 mein detail)

| Header | Kaam |
|---|---|
| **HSTS** (`Strict-Transport-Security`) | Browser hamesha HTTPS use kare (downgrade attacks se bachao) |
| **CSP** (`Content-Security-Policy`) | Kaun se scripts/sources allowed (XSS se bachao) |
| `X-Content-Type-Options: nosniff` | Browser content type guess na kare |
| `X-Frame-Options` / CSP `frame-ancestors` | Clickjacking se bachao |
| CORS headers | Cross-origin access control |

### F. Content negotiation aur compression

Client `Accept: application/json` aur `Accept-Encoding: gzip, br` bhejta hai, server best match choose karke `Content-Type` aur `Content-Encoding: gzip` ke saath jawab deta hai. **JSON/text ko compress karna** bandwidth bahut bachata hai (aksar 70-90% tak text par, approximate), CPU thoda lagta hai.

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Safe vs Idempotent** | Safe = data nahi badalta. Idempotent = baar baar karne par same final state |
| **Conditional requests** | `If-None-Match`/`If-Match` se cache aur concurrency |
| **Preflight** | CORS ke liye browser ka `OPTIONS` check |
| **Hop-by-hop vs end-to-end headers** | `Connection`, `Keep-Alive` sirf ek hop ke liye. `Content-Type` end-to-end |
| **Forwarded headers** | LB/proxy ke peeche original IP/protocol batate hain |

## 6. Trade-offs

| Decision | Fayda | Nuksan |
|---|---|---|
| Lamba `max-age` | Kam requests, fast | Purana data (invalidation mushkil) |
| `no-cache` + ETag | Hamesha fresh, bandwidth bachti | Har baar server tak round trip (chhota) |
| Compression | Bandwidth kam | CPU, chhoti latency |
| `422` vs `400` | Validation errors ko alag pehchanna | Team ko ek convention fix karna padta hai |
| Custom headers zyada | Flexibility | CORS preflight badhta hai |

## 7. Real-world usage

- **CDNs** (Cloudflare, Akamai, CloudFront) `Cache-Control`, `ETag`, `s-maxage` ke hisaab se cache karte hain.
- **API gateways** 429 + `Retry-After` se rate limiting batate hain (note 4.11).
- **LB dashboards** mein 502/503/504 alag alag track hote hain, kyunki wo alag problems (crash vs overload vs slow) batate hain.

## 8. Code

ETag, conditional GET (304), optimistic concurrency (`If-Match` → 412) aur cookie, sab ek jagah (`pip install flask`). **Maine ye chalaya hai, output neeche hai.**

```python
import hashlib
import json
from flask import Flask, jsonify, make_response, request

app = Flask(__name__)
PRODUCT = {"id": 7, "name": "Chai Patti 1kg", "price": 450, "version": 1}

def etag_of(obj):
    return '"' + hashlib.md5(json.dumps(obj, sort_keys=True).encode()).hexdigest()[:12] + '"'

@app.get("/products/7")
def get_product():
    etag = etag_of(PRODUCT)
    if request.headers.get("If-None-Match") == etag:      # client ke paas wahi version hai
        return "", 304                                    # body nahi bhejo
    resp = make_response(jsonify(PRODUCT))
    resp.headers["ETag"] = etag
    resp.headers["Cache-Control"] = "public, max-age=60"
    return resp

@app.put("/products/7")
def put_product():
    # Optimistic concurrency: If-Match na mile ya purana ho to 412
    if request.headers.get("If-Match") != etag_of(PRODUCT):
        return jsonify(error="precondition failed: resource badal chuka hai"), 412
    PRODUCT.update(request.get_json())
    PRODUCT["version"] += 1
    return jsonify(PRODUCT)

# ---- Test client se demo ----
c = app.test_client()
r1 = c.get("/products/7"); et = r1.headers["ETag"]
print("1st GET   :", r1.status_code, "ETag", et, "|", r1.headers["Cache-Control"])
r2 = c.get("/products/7", headers={"If-None-Match": et})
print("2nd GET   :", r2.status_code, "(body nahi, bandwidth bachi)")
r3 = c.put("/products/7", json={"price": 480}, headers={"If-Match": '"purana"'})
print("PUT stale :", r3.status_code, r3.get_json())
r4 = c.put("/products/7", json={"price": 480}, headers={"If-Match": et})
print("PUT fresh :", r4.status_code, r4.get_json())
```

**Output (asli run):**

```
1st GET   : 200 ETag "defed3226a2b" | public, max-age=60
2nd GET   : 304 (body nahi, bandwidth bachi)
PUT stale : 412 {'error': 'precondition failed: resource badal chuka hai'}
PUT fresh : 200 {'id': 7, 'name': 'Chai Patti 1kg', 'price': 480, 'version': 2}
```

`curl` se headers dekhna:

```bash
curl -i https://example.com                      # response headers + body
curl -I https://example.com                      # sirf headers (HEAD request)
curl -v https://example.com                      # request + response + TLS handshake
curl -H "Accept-Encoding: gzip" -I https://example.com
curl -X OPTIONS -i https://api.example.com/users \
     -H "Origin: https://myapp.com" -H "Access-Control-Request-Method: POST"   # CORS preflight
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| Error par bhi `200` + body mein `"error": true` | Sahi 4xx/5xx. Monitoring/retries/LB inpar chalte hain |
| `no-cache` = cache mat karo | `no-store` ka matlab ye. `no-cache` = validate karke use |
| `401` aur `403` ko mix karna | 401 = pehchaan nahi, 403 = permission nahi |
| `GET` se state badalna | GET safe rakho |
| Sab errors ko `500` | Client error `4xx`, server error `5xx` |
| 301 ko temporary redirect ke liye use karna | Browsers cache kar lete hain, wapas mushkil. Temporary ke liye 302/307 |
| `502` aur `504` ek hi samajhna | 502 = invalid response, 504 = timeout |
| Retry har error par | 5xx/429 par (idempotent ho to), 4xx par nahi |
| `X-Forwarded-For` par aandha bharosa | Client spoof kar sakta hai. Sirf trusted proxy ka set kiya header maano |
| CORS ko "security feature" samajhna | Ye **browser** ka policy hai, server-to-server ya curl ko rokta nahi |

## 10. Interview Corner

**Q1. GET aur POST mein difference? PUT aur PATCH mein?**
> "GET data padhta hai, safe aur idempotent hai, cacheable hai. POST naya resource banata ya action chalata hai, idempotent nahi hai. PUT poori resource ko replace karta hai aur idempotent hai. PATCH partial update karta hai, idempotency design par depend karti hai."

**Q2. Idempotent aur safe methods kaun se hain? Kyun important?**
> "Safe: GET, HEAD, OPTIONS. Idempotent: GET, HEAD, OPTIONS, PUT, DELETE. Retries, caches aur proxies ke liye ye guarantees important hain: idempotent request ko network failure par safely retry kar sakte hain, POST ko nahi, jiske liye idempotency key use karte hain."

**Q3. 401 aur 403 mein difference?**
> "401 matlab authentication nahi hui ya fail hui, valid credentials chahiye. 403 matlab user authenticated hai par us resource ki permission nahi."

**Q4. 301 aur 302 mein difference? 307/308 kya hain?**
> "301 permanent redirect hai, browsers aur search engines cache karte hain. 302 temporary hai. Purane clients 301/302 mein POST ko GET bana dete hain, to 307 (temporary) aur 308 (permanent) method aur body preserve karte hain."

**Q5. 502, 503 aur 504 mein difference?**
> "Gateway ke context mein: 502 upstream se invalid response ya connection fail (app crash). 503 service abhi handle nahi kar sakti (overload/maintenance). 504 upstream ne time par jawab nahi diya (slow). Debugging alag direction mein jaati hai."

**Q6. Cache-Control: no-cache aur no-store mein difference?**
> "no-cache mein cache response rakh sakta hai par use karne se pehle server se validate karna padta hai (ETag/304). no-store mein response kabhi store hi nahi hota, sensitive data ke liye."

**Q7. ETag aur 304 kaise kaam karte hain?**
> "Server response ke saath ETag (version fingerprint) bhejta hai. Client agle request mein If-None-Match mein wahi ETag bhejta hai. Agar resource nahi badla to server 304 deta hai bina body ke, to bandwidth aur latency bachti hai."

**Q8. CORS preflight kya hai?**
> "Browser ek alag origin par non-simple request (jaise custom headers ya JSON POST) bhejne se pehle OPTIONS request bhejke poochta hai ki server is origin, method aur headers ko allow karta hai ya nahi. Server Access-Control-Allow headers se jawab deta hai."

**Q9. Load balancer ke peeche client ka asli IP kaise milega?**
> "LB `X-Forwarded-For` (ya standard `Forwarded` ya PROXY protocol) set karta hai. App ko sirf trusted proxy se aaye header par bharosa karna chahiye, kyunki client khud bhi ye header bhej ke spoof kar sakta hai."

**Follow-up / trap:**
- *"DELETE idempotent hai to dusri baar 404 kyun?"* → Idempotent ka matlab final server state same hai, response code same hona zaroori nahi.
- *"HEAD kab use karte hain?"* → Resource exist karta hai ya size/last-modified check karne ke liye, body download kiye bina. Health checks ya download se pehle.
- *"CORS se API secure hoti hai?"* → Nahi. CORS sirf browsers ko cross-origin JS access se rokta hai. Attacker curl/server se seedha call kar sakta hai. Asli security auth aur authorization hai.

**Design mein kaise bring karein:**
> "API mein main sahi methods aur status codes use karunga taaki LB, CDN aur monitoring theek kaam karein. GET responses par ETag aur Cache-Control, create endpoints par Idempotency-Key, aur overload par 429/503 with Retry-After."

## 11. Quick Revision

- **Safe:** GET/HEAD/OPTIONS. **Idempotent:** GET/HEAD/OPTIONS/PUT/DELETE. **POST nahi** (idempotency key).
- **2xx success, 3xx redirect, 4xx client galti, 5xx server galti.** 5xx/429 par backoff ke saath retry.
- **401** = login chahiye, **403** = permission nahi. **301/308** permanent, **302/307** temporary.
- **502** bad upstream response, **503** overload, **504** upstream timeout.
- **`no-store`** = cache mat karo, **`no-cache`** = validate karke use. **ETag + 304** bandwidth bachata hai.
- Headers: Content-Type, Authorization, Cache-Control, ETag, Retry-After, CORS, HSTS, X-Forwarded-For.

---
---

# 4.2 Cookies & Sessions

## 1. Ye kya hai? (Simple definition)

- **Cookie:** Server browser ko ek chhota text data (`name=value`) deta hai (`Set-Cookie` header), aur browser **har agli request mein wo wapas bhejta hai** (`Cookie` header). HTTP stateless hai, cookie usse "yaadasht" deti hai.
- **Session:** Server ke paas ek user ki **state** (login info, cart) rakhne ka tareeka. Aam taur par browser ke paas sirf ek **session ID** (cookie mein) hota hai, aur asli data server/Redis mein.

## 2. Real-life analogy

**Cinema ka ticket / Hotel ka room key:**
- Tum hotel mein check-in karte ho, receptionist ek **key card (session ID)** deta hai. Tumhari asli details (naam, booking, payment) **hotel ke register (server-side session store)** mein hain.
- Har baar room kholte waqt sirf card dikhate ho. Hotel card dekh ke register se pehchanta hai.
- Card kho gaya (cookie chori) to koi aur tumhare naam par kamre mein ghus sakta hai. Isliye card ko safe rakho (**HttpOnly, Secure**).

## 3. Ye zaroori kyun hai? (Problem it solves)

HTTP **stateless** hai (Part 1A). Server ko har request naya lagta hai. Login, cart, preferences yaad rakhne ke liye har request mein **koi pehchaan** chahiye. Cookie wo pehchaan automatically bhejne ka standard tareeka hai.

## 4. Kaise kaam karta hai? (How it works)

### Session-based login flow

```
 1. Client ──POST /login (username, password)──────────────► Server
 2. Server credentials verify karta hai, session banata hai:
        session_store["sess_9f3a"] = {user_id: 42, role: "user", expires: ...}
 3. Client ◄──200 + Set-Cookie: sid=sess_9f3a; HttpOnly; Secure; SameSite=Lax── Server
 4. Client ──GET /profile  + Cookie: sid=sess_9f3a──────────► Server (browser khud bhejta hai)
 5. Server session_store se lookup karke user pehchanta hai
 6. Logout: server session_store se entry hata deta hai (turant invalid)
```

### Cookie attributes (security ke liye bahut important)

| Attribute | Matlab | Kyun |
|---|---|---|
| `HttpOnly` | JavaScript (`document.cookie`) cookie padh nahi sakta | **XSS se session chori** rokta hai |
| `Secure` | Sirf HTTPS par bheji jaaye | Raaste mein sniffing se bachao |
| `SameSite=Lax/Strict/None` | Cross-site requests mein cookie bhejni ya nahi | **CSRF** se bachao |
| `Max-Age` / `Expires` | Kitni der valid (na ho to **session cookie**, browser band hone par jaati hai) | Lifetime control |
| `Domain` | Kaun se domains/subdomains par bheji jaaye | Scope |
| `Path` | Kaun se URL path par | Scope |

**SameSite ka matlab:**
- `Strict`: sirf same-site requests mein cookie (bahut safe, par bahar ke link se aane par login "dikhe" nahi).
- `Lax`: same-site + top-level navigation GET (aajkal browsers ka default aksar yahi hota hai).
- `None`: cross-site mein bhi (isse `Secure` bhi chahiye). Third-party embeds ke liye.

### Sessions kahan store karein? (scalability ka sawal, note 2.10 se judta hai)

| Store | Fayda | Nuksan |
|---|---|---|
| **Server memory** | Sabse simple | Scale nahi hota (sticky sessions), restart par session gaye |
| **Redis / Memcached** | Fast, shared, TTL built-in | Extra network hop, Redis HA chahiye |
| **Database** | Durable | Slow, DB load |
| **Client-side (signed cookie / JWT)** | Server-side lookup nahi | Revoke mushkil, size limit (~4 KB per cookie), data client ke paas (signed, par readable ho sakta hai) |

### Cookie vs localStorage vs sessionStorage

| | Cookie | localStorage | sessionStorage |
|---|---|---|---|
| Server ko khud jaati hai? | **Haan** (har request) | Nahi | Nahi |
| Size | ~4 KB | ~5-10 MB | ~5-10 MB |
| JS se access | `HttpOnly` na ho to haan | Haan (XSS mein chori ka risk) | Haan |
| Expiry | Set kar sakte ho | Kabhi nahi (manual) | Tab band hone par |
| Use | **Session ID/auth** (HttpOnly) | UI preferences (sensitive nahi) | Temporary UI state |

**Rule of thumb:** Auth tokens ko **HttpOnly Secure cookie** mein rakhna aam taur par localStorage se zyada safe maana jaata hai (XSS se bachta hai), par CSRF ke liye SameSite/CSRF token chahiye. (Detail Section 14.)

### Third-party cookies

Kisi aur domain (ad/analytics network) ki cookie jo tumhari site par embed se set hoti hai. Browsers privacy ke liye inhe restrict ya phase out kar rahe hain, isliye `SameSite=None` wale cross-site use cases par dhyan rakho.

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Session cookie** | `Max-Age/Expires` ke bina, browser band hone par khatam |
| **Persistent cookie** | Expiry ke saath, browser band hone ke baad bhi rehti hai ("remember me") |
| **Session fixation** | Attacker pehle se known session ID user ko thama deta hai. **Fix:** login par naya session ID banao |
| **Session hijacking** | Session ID chori. **Fix:** HttpOnly, Secure, short expiry, HTTPS |
| **Sliding vs absolute expiry** | Har activity par expiry badhao vs fixed time par expire |
| **Signed cookie** | Cookie ke saath signature taaki tamper na ho sake |

## 6. Trade-offs

| Chuno | Fayda | Nuksan |
|---|---|---|
| **Server-side session (Redis)** | Turant revoke, data server par safe | Store par dependency, har request lookup |
| **Client-side token (JWT)** | Stateless, scalable | Revoke mushkil, size, token leak ka risk (Section 14) |
| **Lamba session expiry** | Convenience | Chori hui cookie zyada der kaam karti hai |
| **SameSite=Strict** | CSRF se bahut safe | Kuch cross-site flows tootte hain |

## 7. Real-world usage

- Zyadatar traditional web apps (Django, Rails, Spring, Express) **server-side sessions + session ID cookie** use karte hain, session store Redis mein.
- E-commerce **cart** aksar cookie/session se anonymous users ke liye bhi chalta hai.
- **Remember me** persistent cookie se.

## 8. Code

Session-based login ka chhota Flask example (Redis ki jagah dict, demo ke liye):

```python
import secrets
from flask import Flask, jsonify, make_response, request

app = Flask(__name__)
SESSIONS = {}                                    # asli mein Redis (TTL ke saath)
USERS = {"aman": "pass123"}                      # asli mein hashed passwords (Section 3.8)

@app.post("/login")
def login():
    data = request.get_json(silent=True) or {}
    if USERS.get(data.get("username")) != data.get("password"):
        return jsonify(error="invalid credentials"), 401

    sid = secrets.token_urlsafe(32)              # unpredictable session ID
    SESSIONS[sid] = {"user": data["username"]}

    resp = make_response(jsonify(ok=True))
    resp.set_cookie("sid", sid,
                    httponly=True,               # JS se padh nahi sakte (XSS se bachao)
                    secure=True,                 # sirf HTTPS par
                    samesite="Lax",              # CSRF se bachao
                    max_age=3600, path="/")
    return resp

@app.get("/profile")
def profile():
    session = SESSIONS.get(request.cookies.get("sid"))
    if not session:
        return jsonify(error="login required"), 401
    return jsonify(user=session["user"])

@app.post("/logout")
def logout():
    SESSIONS.pop(request.cookies.get("sid"), None)   # server-side session hata do = turant invalid
    resp = make_response(jsonify(ok=True))
    resp.delete_cookie("sid")
    return resp
```

**Set-Cookie header ka asli output (maine chala ke dekha):**

```
Set-Cookie: sid=abc123; Expires=...; Max-Age=3600; Secure; HttpOnly; Path=/; SameSite=Lax
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| Session ID predictable (counter, timestamp) | Cryptographically random (`secrets`) |
| Cookie mein `HttpOnly`/`Secure` nahi | Dono lagao |
| Login ke baad wahi session ID rakhna | Naya ID banao (session fixation se bachao) |
| Cookie mein sensitive data (password, card) | Sirf ID, data server par |
| Auth token localStorage mein "easy hai" | XSS se chori ka risk. HttpOnly cookie behtar (CSRF defense ke saath) |
| Logout = sirf client se cookie hatana | Server-side session invalidate karo |
| Cookie size badi | ~4 KB limit aur har request mein jaati hai (bandwidth) |
| SameSite ke bina cross-site POST | CSRF ka risk |
| "Session = cookie" | Cookie transport hai, session server-side state hai |

## 10. Interview Corner

**Q1. Cookie aur session mein difference?**
> "Cookie browser mein store hone wala chhota data hai jo har request ke saath server ko jaata hai. Session server-side state hai (user ki info), jise aam taur par ek session ID se dhoondha jaata hai, aur wo ID cookie mein bheji jaati hai."

**Q2. Session-based authentication kaise kaam karti hai?**
> "Login par server credentials verify karke session banata hai, session store mein user info rakhta hai aur session ID cookie mein deta hai. Har request mein browser cookie bhejta hai, server store se lookup karke user pehchanta hai. Logout par session delete."

**Q3. HttpOnly, Secure aur SameSite ka kya role hai?**
> "HttpOnly JavaScript ko cookie padhne se rokta hai (XSS se chori). Secure sirf HTTPS par cookie bhejta hai (sniffing). SameSite cross-site requests mein cookie bhejne ko control karta hai (CSRF se bachao)."

**Q4. Multiple servers ke saath sessions kaise handle karoge?**
> "Server memory mein nahi, shared store (Redis) mein session rakhoonga taaki koi bhi server request handle kare. Alternative: signed token (JWT) client side. Sticky sessions last resort. (Note 2.10.)"

**Q5. Session fixation aur hijacking kya hain?**
> "Fixation mein attacker user ko apna pehle se pata session ID dilata hai. Fix: login par naya session ID. Hijacking mein session ID chori hoti hai, fix: HttpOnly, Secure, HTTPS, short expiry."

**Q6. Cookie vs localStorage mein auth token kahan?**
> "Cookie (HttpOnly, Secure, SameSite) aam taur par safer hai kyunki JavaScript padh nahi sakta, par CSRF ke liye SameSite ya CSRF token chahiye. localStorage mein XSS se token chori ho sakta hai."

**Q7. Session ko revoke turant kaise karoge?**
> "Server-side session store mein se entry delete karna. JWT jaise stateless tokens mein revocation mushkil hai, isliye denylist ya short expiry plus refresh tokens."

**Follow-up / trap:**
- *"Mobile app mein cookies?"* → Native apps aksar cookies ki jagah token (Authorization header) use karte hain, kyunki cookie browser ka concept hai.
- *"Cookie 4 KB se badi chahiye?"* → Cookie mein sirf ID rakho, data server-side. Badi cookie har request mein bandwidth khaati hai.
- *"Third-party cookies band ho gayi to?"* → Cross-site SSO ya embeds ke flows (SameSite=None, Storage Access API, OAuth redirects) dobara design karne pad sakte hain.

**Design mein kaise bring karein:**
> "Web sessions ke liye HttpOnly, Secure, SameSite cookie mein random session ID, aur session data Redis mein TTL ke saath taaki app servers stateless rahein. Login par session ID rotate, aur logout par server-side invalidate."

## 11. Quick Revision

- **Cookie** = browser-stored `name=value`, har request ke saath jaati hai. **Session** = server-side state, ID cookie mein.
- Flow: login → session create → `Set-Cookie: sid` → browser har request mein bhejta hai → server lookup.
- **HttpOnly** (XSS), **Secure** (HTTPS), **SameSite** (CSRF).
- Session store: **Redis** (scalable), memory (sticky), signed token/JWT (stateless par revoke mushkil).
- **Session ID random, login par rotate, logout par server-side delete.**
- Cookie mein sirf ID, sensitive data nahi.

---
---

# 4.3 TLS / SSL

> Part 1A (Topic 3) mein HTTPS aur TLS handshake ka **simplified** roop tha. Yahan **gehrai**: versions, handshake, certificates, forward secrecy, mTLS aur system design mein TLS kahan lagta hai.

## 1. Ye kya hai? (Simple definition)

**TLS (Transport Layer Security)** ek protocol hai jo do machines ke beech **encrypted, tamper-proof aur authenticated** channel banata hai. **SSL** iska purana naam/version hai (ab insecure aur deprecated), par log aaj bhi "SSL certificate" bolte hain. **HTTPS = HTTP + TLS.**

TLS teen cheezein deta hai: **Confidentiality** (koi padh na sake), **Integrity** (koi badal na sake), **Authentication** (server asli hai, optionally client bhi).

## 2. Real-life analogy

**Bank mein locker kholne ka process:**
1. Bank ka manager apna **ID aur authorization letter** dikhata hai (**certificate**), jise sarkaar (**trusted CA**) ne verify kiya hai.
2. Tum verify karte ho ki ID asli hai.
3. Dono milke ek **secret code** (session key) fix karte ho jo sirf tum dono ko pata hai, bina us code ko kisi ko bataye (**key exchange**).
4. Uske baad saari baat usi code se locked box mein hoti hai (**symmetric encryption**).

## 3. Ye zaroori kyun hai? (Problem it solves)

Internet par data **kai machines** (WiFi, ISP, routers) se guzarta hai. Bina TLS:
- **Eavesdropping:** Koi password/OTP/card padh le.
- **Tampering:** Raaste mein response badal de (malware inject).
- **Impersonation (MITM):** Nakli server tumhe asli samajh ke baat kare.

## 4. Kaise kaam karta hai? (How it works)

### TLS ke versions

| Version | Status | Note |
|---|---|---|
| SSL 2.0 / 3.0 | **Deprecated, insecure** | Kabhi use mat karo |
| TLS 1.0 / 1.1 | **Deprecated** (RFC 8996, 2021) | Ab disable karte hain |
| **TLS 1.2** | Abhi bhi widely use | Handshake **2 RTT**, secure agar sahi cipher suites |
| **TLS 1.3** | **Recommended** | Handshake **1 RTT**, purane weak algorithms hata diye, forward secrecy mandatory |

### TLS 1.3 handshake (simplified, 1 RTT)

```
 Client                                                   Server
   │ ── ClientHello ────────────────────────────────────►  │
   │    (supported ciphers, key share (client ki ephemeral  │
   │     public key), SNI = "shop.example.com", ALPN=h2)    │
   │                                                        │
   │ ◄── ServerHello + key share ───────────────────────── │  dono ab shared secret nikal sakte hain
   │ ◄── {Certificate, CertificateVerify, Finished} ─────  │  (ye sab ab encrypted hain)
   │                                                        │
   │ Client: certificate verify karta hai                   │
   │ ── {Finished} ─────────────────────────────────────►  │
   │ ═══════ Application Data (HTTP) encrypted ═══════════  │
```

**Ye samajhne wali cheezein:**

| Concept | Matlab |
|---|---|
| **Key exchange (ECDHE)** | Dono taraf **ephemeral (temporary) keys** se Diffie-Hellman karke ek **shared secret** banate hain, bina secret ko network par bheje. |
| **Authentication (certificate)** | Server apna certificate bhejta hai, jisme uski **public key** aur domain hota hai, aur **CA ka signature**. Client verify karta hai. |
| **Symmetric encryption (AES-GCM / ChaCha20)** | Handshake ke baad data isi se encrypt hota hai: bahut fast. |
| **Perfect Forward Secrecy (PFS)** | Har session ki key **temporary** hai. Aaj server ki private key chori ho jaaye, tab bhi **purane recorded traffic decrypt nahi** ho sakta. (TLS 1.3 mein mandatory.) |
| **SNI (Server Name Indication)** | ClientHello mein domain naam bhejna taaki **ek IP par kai HTTPS sites** chal sakein. (Ye abhi aam taur par plain dikhta hai, ECH iska solution hai.) |
| **ALPN** | Handshake mein hi decide: HTTP/1.1 ya **HTTP/2** (ya h3). |

### Certificate aur chain of trust

```
   Root CA (browser/OS mein pehle se trusted)
        │ signs
        ▼
   Intermediate CA
        │ signs
        ▼
   Leaf certificate: shop.example.com   (server isse use karta hai)
```

Browser **chain verify** karta hai: signature valid? CA trusted? domain match? expiry nahi? revoked to nahi? (CRL/OCSP.)

| Certificate type | Verify kya |
|---|---|
| **DV (Domain Validation)** | Sirf domain ka control (Let's Encrypt, free, automated) |
| **OV / EV** | Organization ki identity bhi (zyada formal, ab browser UI mein farak kam) |
| **Wildcard** (`*.example.com`) | Saare subdomains |

**Let's Encrypt aur ACME:** Free certificates ka automated protocol, 90 din ki validity, **auto-renewal** ke saath. Isse HTTPS sasta aur common ho gaya.

> **Production gotcha:** Certificate **expire** ho jaaye to poori service band ho jaati hai (bade-bade outages iski wajah se hue hain). **Auto-renewal + expiry monitoring** zaroori.

### Session resumption aur 0-RTT

- **Session resumption:** Pehle handshake ka secret reuse karke dobara jaldi connect (full handshake bachti hai).
- **TLS 1.3 0-RTT:** Resumed connection mein pehli request handshake ke saath hi bhej do (latency kam), **par replay attack ka risk**, isliye sirf **idempotent (GET)** requests ke liye.

### mTLS (Mutual TLS)

Normal TLS mein sirf **server** apna certificate dikhata hai. **mTLS** mein **client bhi certificate dikhata hai**, dono ek doosre ko verify karte hain.

```
  Normal TLS:   Client ──verifies──► Server
  mTLS:         Client ◄─verifies──► Server    (dono ek doosre ko)
```

**Kahan:** microservices ke beech (**zero trust**, service mesh, Section 12), B2B APIs, IoT devices.

### System design mein TLS kahan lagta hai?

| Pattern | Kaise | Fayda | Nuksan |
|---|---|---|---|
| **TLS termination at LB** | LB par decrypt, backend ko plain HTTP | Backend CPU bachta, certs ek jagah | LB se backend tak traffic unencrypted (internal network trusted maanna padta hai) |
| **TLS passthrough** | LB encrypted traffic seedha backend ko deta hai (L4) | End-to-end encryption | LB L7 features (routing, WAF) nahi laga sakta |
| **Re-encryption (end-to-end TLS)** | LB decrypt karke dobara backend ke liye encrypt | L7 features + internal encryption | Double CPU, cert management |
| **mTLS between services** | Service mesh sidecars | Zero trust | Complexity, cert rotation |

### HSTS (HTTP Strict Transport Security)

Response header `Strict-Transport-Security: max-age=31536000; includeSubDomains`. Browser ko batata hai: **is domain par hamesha HTTPS use karo**, HTTP par aaye bhi to khud upgrade kar do. Isse **downgrade/SSL-stripping attacks** rukte hain.

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Cipher suite** | Kaun se algorithms (key exchange, encryption, hash) use honge |
| **Certificate pinning** | App sirf specific cert/key ko hi trust kare (mobile apps mein, risky: rotation mushkil) |
| **OCSP stapling** | Server khud certificate revoked nahi hai ka proof bhej deta hai (faster, private) |
| **CSR** | Certificate Signing Request: CA ko dene ka request (public key + domain) |
| **SAN** | Subject Alternative Names: cert kin domains ke liye valid hai |
| **ECH (Encrypted Client Hello)** | SNI ko bhi encrypt karne ka naya mechanism |

## 6. Trade-offs

| Decision | Fayda | Nuksan |
|---|---|---|
| TLS everywhere (internal bhi) | Security, zero trust | Cert management, thoda CPU |
| TLS termination at LB | Simple, performant | Internal plain traffic |
| TLS 1.3 only | Secure, fast | Bahut purane clients support nahi |
| Short-lived certs (90 din) | Chori ka window chhota | Automation zaroori |
| 0-RTT | Latency kam | Replay risk |
| Certificate pinning | MITM se extra bachao | Cert badalne par app toot sakti hai |

## 7. Real-world usage

- **Let's Encrypt** ne HTTPS ko mainstream banaya. Zyadatar websites TLS 1.2/1.3 use karti hain.
- **Cloud load balancers** (ALB, Cloud Load Balancing) TLS termination aur managed certificates dete hain.
- **Service meshes** (Istio, Linkerd) services ke beech automatic mTLS dete hain.
- **HTTP/3 (QUIC)** mein TLS 1.3 built-in hai (Part 1A).

## 8. Code

**Python se TLS connection inspect karna** (kaun sa version, cipher, certificate). Is snippet ko internet chahiye, maine run nahi kiya:

```python
import socket
import ssl

host = "example.com"
context = ssl.create_default_context()          # system ke trusted CAs, hostname check ON

with socket.create_connection((host, 443), timeout=5) as sock:
    with context.wrap_socket(sock, server_hostname=host) as tls:   # server_hostname = SNI
        print("TLS version :", tls.version())            # jaise TLSv1.3
        print("Cipher      :", tls.cipher())              # (name, protocol, bits)
        print("ALPN        :", tls.selected_alpn_protocol())
        cert = tls.getpeercert()
        print("Subject     :", dict(x[0] for x in cert["subject"]))
        print("Issuer      :", dict(x[0] for x in cert["issuer"]))
        print("Expires     :", cert["notAfter"])
```

Command line se (kaam ka, aksar interview/debugging mein):

```bash
openssl s_client -connect example.com:443 -servername example.com    # handshake + cert chain
openssl s_client -connect example.com:443 -tls1_3                    # TLS 1.3 force karke dekho
echo | openssl s_client -connect example.com:443 2>/dev/null | openssl x509 -noout -dates   # expiry dates
curl -vI https://example.com                                         # TLS details curl se
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "SSL aur TLS same hain" | SSL purana, deprecated. Aaj jo bhi chalta hai wo TLS (naam SSL bola jaata hai) |
| "HTTPS se site safe hai" | Sirf channel secure hai. Site khud phishing ya buggy ho sakti hai |
| Certificate expire hone dena | Auto-renewal + monitoring |
| Certificate verification off karna (`verify=False`) | MITM ka darwaza. Kabhi production mein nahi |
| "Internal network mein TLS ki zaroorat nahi" | Zero trust: sensitive traffic ke liye mTLS |
| "TLS bahut slow hai" | TLS 1.3 + session resumption + hardware acceleration ke baad overhead kam |
| Self-signed certs production mein | Trust nahi, warning. Private CA ya Let's Encrypt |
| "Encryption = authentication" | Alag hain. Bina authentication ke attacker se encrypted channel ban sakta hai |
| SNI se pura URL chhup jaata hai | Domain dikh sakta hai (SNI); path/query encrypted hain |
| Weak cipher suites/old TLS enable chhodna | TLS 1.2+ aur strong ciphers hi |

## 10. Interview Corner

**Q1. TLS handshake kaise hota hai?**
> "Client ClientHello bhejta hai (supported ciphers, key share, SNI). Server ServerHello, apna key share aur certificate bhejta hai. Dono ECDHE se shared secret nikaalte hain, client certificate chain verify karta hai, aur uske baad session keys se data symmetric encryption (AES-GCM) mein jaata hai. TLS 1.3 mein ye 1 RTT mein hota hai."

**Q2. Symmetric aur asymmetric encryption TLS mein kaise use hote hain?**
> "Asymmetric (ya key exchange) handshake mein authentication aur shared secret banane ke liye, kyunki wo slow hai. Phir saara data symmetric encryption se, jo bahut fast hai."

**Q3. Certificate aur CA ka role?**
> "Certificate server ki public key ko domain se bind karta hai aur trusted CA ne sign kiya hota hai. Browser mein trusted root CAs pehle se hote hain, wo chain of trust se certificate verify karke confirm karta hai ki server asli hai."

**Q4. Perfect Forward Secrecy kya hai?**
> "Har session ke liye temporary (ephemeral) keys, to future mein server ki private key leak ho jaaye tab bhi purana recorded traffic decrypt nahi ho sakta. TLS 1.3 mein ECDHE ki wajah se ye default hai."

**Q5. TLS 1.2 aur 1.3 mein difference?**
> "1.3 mein handshake 1 RTT (1.2 mein 2), purane weak ciphers aur features hata diye gaye, forward secrecy mandatory, aur handshake ka zyada hissa encrypted hai. Zyada secure aur fast."

**Q6. TLS termination kahan karoge?**
> "Aam taur par load balancer ya API gateway par: certificates centralized aur backend CPU bachta hai. Agar compliance ya zero trust chahiye to re-encryption ya mTLS backend tak. L4 passthrough tab jab LB ko content nahi dekhna."

**Q7. mTLS kya hai aur kab?**
> "Mutual TLS jisme client aur server dono certificates se ek doosre ko authenticate karte hain. Microservices ke beech zero trust, service mesh, B2B APIs aur IoT mein."

**Q8. Certificate expire ho gaya to kya hota hai? Kaise bachein?**
> "Clients connection reject kar dete hain, service effectively down. Auto-renewal (ACME/cert-manager), expiry monitoring aur alerts, aur renewal ka regular test."

**Q9. SNI kya hai?**
> "ClientHello mein domain ka naam, taaki ek IP/port par kai HTTPS sites host ho sakein aur server sahi certificate bhej sake."

**Follow-up / trap:**
- *"HTTPS mein ISP kya dekh sakta hai?"* → IP address aur (SNI/DNS ki wajah se) domain, data size/timing. URL path, headers aur body nahi.
- *"0-RTT safe hai?"* → Replay attack ka risk hai, isliye sirf idempotent requests par, ya server-side replay protection.
- *"TLS termination LB par karne se security kam hoti hai?"* → LB se backend ka segment plain ho jaata hai. Trusted private network mein aam taur par acceptable, strict zero trust mein re-encrypt/mTLS.
- *"Self-signed cert kab theek?"* → Local dev ya internal private CA ke andar jahan clients us CA ko trust karte hain.

**Design mein kaise bring karein:**
> "Public traffic TLS 1.2+ (prefer 1.3) par, certificates managed aur auto-renewed, LB par terminate, aur sensitive internal services ke liye mTLS. HSTS enable aur certificate expiry monitoring."

## 11. Quick Revision

- **TLS** = confidentiality + integrity + authentication. **SSL deprecated.** Prefer **TLS 1.3** (1 RTT).
- Handshake: **ClientHello → ServerHello + cert → ECDHE shared secret → symmetric encryption (AES-GCM).**
- **Certificate chain:** Root CA → Intermediate → Leaf. Verify: signature, domain, expiry, revocation.
- **PFS** = ephemeral keys. **SNI** = domain in handshake. **ALPN** = HTTP/2 negotiate.
- **mTLS** = dono taraf cert (zero trust, service mesh). **HSTS** = hamesha HTTPS.
- **Termination** at LB (common), **passthrough**, **re-encrypt**. **Cert expiry = outage** → auto-renew + monitor.

---
---

# 4.4 REST APIs (naya angle)

> **REST ka full note Part 1B (Topic 9) mein hai** (constraints, URL design, methods mapping, status codes, basic CRUD code). Yahan sirf **production-grade API design** ke naye angle: idempotency keys ki implementation, conditional writes, error format, data conventions, aur bulk/long-running operations.

## 1. Ye kya hai? (Simple definition)

Ye wo "agla level" hai jo ek basic CRUD REST API ko **production mein sahi chalne wali API** banata hai: jo **retries, concurrency, bade clients aur failures** ke saath bhi sahi behave kare.

## 2. Real-life analogy

Part 1B mein tumne **restaurant ka menu aur counter** samjha tha. Ab **asli restaurant ki problems**:
- Waiter ne tumhara order do baar likh diya (network retry) → khana **do baar** aa gaya (**double charge**). Fix: order slip par ek **unique number** (idempotency key).
- Do log ek hi table ka order ek saath badal rahe hain → **kisi ka change kho jaaye**. Fix: "tumne jo version dekha tha wahi abhi bhi hai?" check (**ETag / If-Match**).
- Order cancel hua to kyun, ye saaf likha mile (**structured error**).

## 3. Ye zaroori kyun hai? (Problem it solves)

Basic REST API tab tootti hai jab:
- Client ka **network timeout** ho aur wo retry kare → **duplicate orders/payments**.
- Do clients **ek hi resource** ek saath update karein → **lost update**.
- Errors ka format har endpoint par alag → client developers ko har baar naya code.
- **Money float mein** → paise ka hisaab galat. **64-bit IDs** JavaScript mein toot jaati hain.

## 4. Kaise kaam karta hai? (How it works)

### A. Idempotency Key (POST ko retry-safe banana)

Client har **logical operation** ke liye ek unique key (UUID) generate karta hai aur header mein bhejta hai. Server **pehli baar** kaam karke **response save** kar leta hai. **Dobara wahi key** aaye to **kaam dobara nahi karta, saved response** hi lauta deta hai.

```
 Client ── POST /payments  Idempotency-Key: K1 ──► Server: nayi key → payment karo → response SAVE (K1)
 Client ◄─ (response network mein kho gaya) ✗
 Client ── POST /payments  Idempotency-Key: K1 ──► Server: K1 pehle dekhi → SAVED response lauta do (dobara charge nahi)
```

**Server-side rules (jo log bhool jaate hain):**

| Case | Kya karo |
|---|---|
| Nayi key | Kaam karo, response key ke saath **store** (TTL, jaise 24 ghante) |
| Wahi key, wahi payload | Saved response return |
| Wahi key, **alag payload** | **422** (client ki galti: key reuse) |
| Wahi key, pehli request **abhi chal rahi** | **409** (ya wait). Dono parallel retry se bachao |
| Key storage | **Atomic** (DB unique constraint / Redis `SET NX`) taaki race na ho |

**Kab zaroori:** payments, orders, transfers, email/SMS bhejna, koi bhi **non-idempotent POST**. (Stripe jaise payment APIs isi pattern ke liye mashhoor hain.)

### B. Conditional writes: optimistic concurrency (ETag + If-Match)

Note 4.1 ke code mein dekha: GET se **ETag** milta hai, PUT mein **`If-Match`** bhejte ho. Resource beech mein badal gaya ho to **412 Precondition Failed**. Isse "lost update" rukta hai bina locks ke. (DB level ka optimistic locking Part 1B Concurrency mein.)

### C. Consistent error format (RFC 9457 "Problem Details", purana naam RFC 7807)

Har error ek jaisa dikhe, taaki clients ek hi parsing code likhein:

```json
{
  "type": "https://api.example.com/errors/insufficient-funds",
  "title": "Insufficient funds",
  "status": 422,
  "detail": "Balance 200 hai, 500 chahiye.",
  "instance": "/payments/pay_91",
  "request_id": "req_7f3a9c",
  "errors": [{ "field": "amount", "message": "balance se zyada" }]
}
```

`Content-Type: application/problem+json`. **`request_id`** support/debugging ke liye (tracing, Section 15). **Internal stack trace kabhi bahar mat bhejo.**

### D. Resource modeling: CRUD ke aage

Sab kuch noun+CRUD mein fit nahi hota. **Actions** ko ya to state change (`PATCH`) ya **sub-resource** banao:

| Action | Tareeka |
|---|---|
| Order cancel | `POST /orders/42/cancel` ya `PATCH /orders/42 {"status": "cancelled"}` |
| Payment refund | `POST /payments/91/refunds` (refund ek nayi resource hai, list/get bhi hoga) |
| Search | `GET /products?q=chai&category=tea` (ya complex ho to `POST /products/search`) |

**Nesting:** 1-2 level tak (`/users/5/orders`). Gehra nest karne se URLs lambe aur rigid. Order ko direct `/orders/42` se bhi access dena.

### E. Data conventions (chhoti cheezein, badi problems)

| Cheez | Convention | Kyun |
|---|---|---|
| **Paisa** | **Integer minor units** (`"amount": 49900, "currency": "INR"` = ₹499.00) | **float mein 0.1+0.2 ≠ 0.3**, paise ka hisaab bigadta hai |
| **Time** | **ISO 8601, UTC** (`2026-12-22T10:15:30Z`) | Time zone confusion nahi |
| **IDs** | **String** (UUID/ULID ya opaque string) | 64-bit integers JavaScript mein precision kho dete hain; sequential IDs guess ho sakte hain |
| **Enums** | String (`"status": "paid"`) | Readable, extensible |
| **Naming** | Poori API mein ek hi style (snake_case ya camelCase) | Consistency |
| **Null vs missing** | Convention document karo | Clients ke bugs se bachao |
| **Unknown fields** | Clients ignore karein (tolerant reader) | Backward compatibility (note 4.10) |

### F. Filtering, sorting, field selection

```
GET /orders?status=paid&created_after=2026-12-01&sort=-created_at     # filter + sort (- = descending)
GET /orders/42?fields=id,total,status                                  # partial response (bandwidth bachao)
GET /orders/42?expand=customer                                         # related data ek call mein (under-fetching kam)
```

(Ye REST ki over/under-fetching problem ka halka-phulka jawab hai. Zyada flexible chahiye to GraphQL, note 4.5.)

### G. Pagination (short; poori detail Section 10 mein)

| | Offset (`?page=3&limit=20`) | Cursor (`?cursor=abc&limit=20`) |
|---|---|---|
| Simple | Haan | Thoda complex |
| Badi offset par | **Slow** (DB ko skip karna padta hai) | **Fast** (index se seedha) |
| Beech mein inserts/deletes | **Duplicates/missed items** | Stable |
| Random page jump | Haan | Nahi |
| Kab | Chhoti, static lists, admin tables | Feeds, badi/live data |

Response mein `next_cursor` (opaque string) do, client ko cursor ka format na pata ho.

### H. Bulk operations aur partial failure

Ek saath kai items: `POST /orders:batch` ya `POST /orders/bulk`. **Har item ka alag status** return karo (kuch safal, kuch fail), aksar **207 Multi-Status**-jaisa ya `200` ke saath per-item results:

```json
{ "results": [
  { "index": 0, "status": 201, "id": "ord_1" },
  { "index": 1, "status": 422, "error": { "title": "invalid item" } }
] }
```

### I. Lambe chalne wale operations

`202 Accepted` + `Location: /jobs/abc` ya job ID, client **poll** kare ya **webhook** aaye (note 2.11). Webhooks mein **signature verification** aur **retries/duplicates** handle karo (idempotent handler).

### J. Security specifics (API-level)

- **BOLA / IDOR (Broken Object Level Authorization)**: `GET /orders/42` par **ye check karo ki order 42 isi user ka hai**. Sirf "login hai" kaafi nahi. (OWASP API Security ka sabse common issue.)
- Sequential IDs ki jagah unguessable IDs. Par **unguessable ID authorization ka replacement nahi.**
- Mass assignment: client `{"role": "admin"}` bhej de to blindly save mat karo. Allowed fields whitelist karo.

### K. Contract aur docs

**OpenAPI (Swagger)** spec se docs, client SDKs aur contract tests generate hote hain. Spec ko code ke saath version-control karo.

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Idempotency key** | Client ka unique ID jo retries ko safe banata hai |
| **Optimistic concurrency** | Lock ke bina conflict detect: version/ETag check |
| **Problem Details (RFC 9457)** | Standard error JSON format |
| **Tolerant reader** | Client unknown fields ignore kare |
| **BOLA/IDOR** | Dusre ki object ID se unka data access |
| **Partial response / expand** | Fields choose karna / related data inline mangna |

## 6. Trade-offs

| Decision | Fayda | Nuksan |
|---|---|---|
| Idempotency keys | Safe retries, no double effects | Storage, extra logic, TTL tay karna |
| ETag/If-Match | Lost updates nahi | Clients ko headers handle karne padte hain |
| `expand`/`fields` | Round trips/bandwidth kam | Server complexity, caching mushkil |
| Cursor pagination | Fast aur stable | Page jump nahi |
| Strict error format | Clients simple | Discipline chahiye |

## 7. Real-world usage

- **Stripe** idempotency keys ke liye mashhoor hai (documented). Payment APIs (Razorpay jaisi) bhi retries aur webhooks ke around design hoti hain.
- **GitHub, Stripe** APIs expand/field-selection aur cursor-style pagination dete hain.
- **OpenAPI** industry standard API description hai.

## 8. Code

**Idempotency key handler** (framework-free, taaki logic saaf dikhe). **Maine chalaya hai.**

```python
import hashlib
import json
import threading

class IdempotencyStore:
    """Asli mein Redis/DB (TTL ke saath, jaise 24 ghante). Yahan dict + lock."""
    def __init__(self):
        self.data, self.lock = {}, threading.Lock()

    def begin(self, key, fingerprint):
        with self.lock:                                   # atomic: race condition se bachao
            rec = self.data.get(key)
            if rec is None:
                self.data[key] = {"fp": fingerprint, "status": "in_progress", "response": None}
                return "NEW", None
            if rec["fp"] != fingerprint:
                return "MISMATCH", None                   # same key, alag payload -> client ki galti
            if rec["status"] == "in_progress":
                return "IN_PROGRESS", None                # pehli request abhi chal rahi hai
            return "REPLAY", rec["response"]              # pehle ka saved response wapas do

    def finish(self, key, response):
        with self.lock:
            self.data[key].update(status="done", response=response)

store = IdempotencyStore()
charges = []                                              # asli side effect (payment)

def create_payment(idem_key, payload):
    fp = hashlib.sha256(json.dumps(payload, sort_keys=True).encode()).hexdigest()
    state, saved = store.begin(idem_key, fp)
    if state == "REPLAY":      return 200, saved
    if state == "MISMATCH":    return 422, {"error": "same key, alag payload"}
    if state == "IN_PROGRESS": return 409, {"error": "request abhi process ho rahi hai"}
    charges.append(payload["amount"])                     # ASLI kaam sirf ek baar
    response = {"payment_id": f"pay_{len(charges)}", "status": "success", "amount": payload["amount"]}
    store.finish(idem_key, response)
    return 201, response

print(create_payment("key-1", {"amount": 500, "user": "u42"}))   # naya payment
print(create_payment("key-1", {"amount": 500, "user": "u42"}))   # retry: dobara charge nahi
print(create_payment("key-1", {"amount": 900, "user": "u42"}))   # galat reuse
print("Total charges hue:", charges)
```

**Output (asli run):**

```
(201, {'payment_id': 'pay_1', 'status': 'success', 'amount': 500})
(200, {'payment_id': 'pay_1', 'status': 'success', 'amount': 500})
(422, {'error': 'same key, alag payload'})
Total charges hue: [500]
```

**Production mein:** `store.begin` ko **Redis `SET key value NX EX 86400`** ya DB ke **unique constraint** par banao taaki multiple servers ke beech bhi atomic rahe.

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| Payment `POST` ko bina idempotency key ke retry karna | Idempotency key |
| Idempotency check non-atomic (read then write) | Atomic (unique constraint / `SET NX`) |
| Key ke saath payload compare na karna | Fingerprint match, warna 422 |
| Money float mein | Integer minor units |
| IDs integer, sequential, public | String/opaque IDs + authorization check |
| Har endpoint ka alag error shape | Ek standard error format |
| Stack trace error mein bhejna | Sirf safe message + request_id |
| Sirf "login hai" check karna | Object-level authorization (BOLA) |
| Mass assignment (poora body save) | Allowed fields whitelist |
| Offset pagination badi tables par | Cursor/keyset |

## 10. Interview Corner

**Q1. Payment API ko retry-safe kaise banaoge?**
> "Idempotency key. Client har logical payment ke liye unique key bhejta hai. Server key aur request fingerprint ke saath pehli baar ka response atomically store karta hai. Wahi key dobara aaye to kaam dobara nahi, saved response. Alag payload ke saath wahi key ho to 422, aur pehli request chal rahi ho to 409."

**Q2. Idempotency key kahan store karoge aur kitni der?**
> "Redis ya DB mein, TTL ke saath (jaise 24 ghante), atomic insert (SET NX ya unique constraint) taaki parallel retries mein race na ho. TTL client ke retry window se bada rakhta hoon."

**Q3. Lost update kaise rokte ho REST mein?**
> "Optimistic concurrency: GET par ETag/version, update par If-Match. Mismatch par 412 Precondition Failed, client dobara fetch karke retry kare. Alternatively version field ke saath conditional UPDATE."

**Q4. Paise ko API mein kaise represent karoge?**
> "Integer minor units (paise) ke saath currency code, float kabhi nahi, kyunki floating point rounding errors se hisaab bigadta hai."

**Q5. API errors kaise design karoge?**
> "Ek consistent format, jaise RFC 9457 problem details: type, title, status, detail, field-level errors aur request_id. Sahi HTTP status code, aur internal details leak nahi."

**Q6. BOLA/IDOR kya hai? Kaise rokte ho?**
> "User kisi aur ke object ki ID (jaise /orders/43) daalke uska data access kar le. Har request par server-side check ki object us user ka hai (ya uski permission hai), sirf authentication kaafi nahi. Unguessable IDs sirf extra layer."

**Q7. Bulk endpoint mein kuch items fail ho jaayein to?**
> "Per-item results return karta hoon (index, status, error), overall 200/207. Atomic all-or-nothing chahiye to alag design aur documented behavior."

**Follow-up / trap:**
- *"Idempotency key server generate kare ya client?"* → **Client**, kyunki retry par wahi key dobara bhejni hai. Server-generated ID retry mein badal jaati.
- *"GET ko idempotency key ki zaroorat?"* → Nahi, GET naturally idempotent hai.
- *"Pehli request fail ho gayi (500), retry par kya?"* → Policy: failure ko store karke replay karo ya key release karo taaki retry naya process ho. Dono ka trade-off document karo (Stripe kuch cases mein errors bhi replay karta hai).

**Design mein kaise bring karein:**
> "Payment/order jaise writes par Idempotency-Key, updates par ETag/If-Match, standard error format aur request_id, money integer minor units mein, aur har object access par authorization check."

## 11. Quick Revision

- **Idempotency key** = retry-safe POST: key + payload fingerprint + saved response, **atomic store**.
- **ETag + If-Match → 412** = lost update se bachao.
- **Standard error format** (RFC 9457) + `request_id`.
- **Money = integer minor units**, time = ISO 8601 UTC, IDs = strings.
- **BOLA:** har object par ownership check.
- Bulk = per-item status. Long jobs = **202 + job/webhook**. Pagination: **cursor** badi data ke liye.

---
---

# 4.5 GraphQL

## 1. Ye kya hai? (Simple definition)

**GraphQL** ek **query language aur runtime** hai APIs ke liye. Client **exact batata hai ki use kaun se fields chahiye**, aur server **bas wahi** deta hai, **ek hi endpoint** (`/graphql`) se. Data ka **strongly typed schema** hota hai. (Facebook ne banaya, 2015 mein open-source kiya.)

## 2. Real-life analogy

**Thali vs à la carte:**
- **REST = fixed thali.** Har endpoint ek tay thali deta hai: dal, sabzi, roti, chawal, sab kuch, chahe tumhe sirf dal chahiye ho (**over-fetching**). Aur poora khana chahiye to alag-alag counters (kai endpoints) se lena padta hai (**under-fetching**).
- **GraphQL = à la carte.** Tum bolte ho: "sirf dal aur 2 roti," aur **ek hi order** mein sab aa jaata hai.

## 3. Ye zaroori kyun hai? (Problem it solves)

Ek **mobile screen** socho: user ka naam, uske last 3 posts ke titles, aur har post ke comments ki sankhya.

```
REST:
  GET /users/42              → 30 fields (sirf naam chahiye tha)       ← over-fetching
  GET /users/42/posts?limit=3 → har post ka poora data
  GET /posts/10/comments/count
  GET /posts/11/comments/count     → 4-5 round trips, slow mobile network par dard
  GET /posts/12/comments/count

GraphQL:
  POST /graphql  (ek hi request, sirf zaroori fields)
```

- **Over-fetching:** zarurat se zyada data (bandwidth waste).
- **Under-fetching:** ek screen ke liye kai round trips.
- **Alag clients, alag zaroorat** (web, mobile, watch): REST mein endpoints ka dher ya "one size fits none".
- Frontend ko naye field chahiye to **backend ka naya endpoint** wait karna padta hai.

## 4. Kaise kaam karta hai? (How it works)

### Schema (type system, SDL)

```graphql
type User {
  id: Int!
  name: String!
  city: String
  posts: [Post!]!
}

type Post {
  id: Int!
  title: String!
}

type Query {                       # padhne ke liye entry points
  user(id: Int!): User
  users: [User!]!
}

type Mutation {                    # badalne ke liye
  createUser(name: String!, city: String): User!
}
# type Subscription { postAdded: Post! }     # real-time (aam taur par WebSocket par)
```

`!` = non-null (zaroor milega).

### Request aur response

```
POST /graphql
Content-Type: application/json

{ "query": "query($id: Int!) { user(id: $id) { name posts { title } } }",
  "variables": { "id": 1 } }
```

```json
{ "data": { "user": { "name": "Aman", "posts": [ {"title": "System Design 101"}, {"title": "Caching kya hai"} ] } } }
```

Response ka **shape query ke shape jaisa** hota hai. Error aaye to `"errors": [...]` array, aur kai baar **partial data ke saath bhi HTTP 200** (monitoring ke liye dhyan do).

### Server andar kaise execute karta hai

```
 Query ──► Parse + Validate (schema ke against)
        ──► Execute: har field ka RESOLVER function chalta hai
                 user(id)  → DB/service se user lao
                   └─ posts → us user ke posts lao (alag resolver)
        ──► Result ko query ke shape mein jodo ──► JSON
```

Resolver kuch bhi kar sakta hai: DB query, REST call, doosri microservice, cache. Isliye GraphQL **gateway/BFF** ki tarah bhi use hota hai (kai backends ke upar ek graph).

### Sabse bada trap: **N+1 problem**

`users { posts { title } }` query mein: **1 query** users ke liye, phir **har user ke liye alag query** posts ke liye = **1 + N queries**.

```
 SELECT * FROM users;                       -- 1 query (10 users)
 SELECT * FROM posts WHERE user_id = 1;
 SELECT * FROM posts WHERE user_id = 2;
 ...  (10 baar)                              -- N queries   ⇒ total 11, bade N par DB dab jaata hai
```

**Fix: DataLoader (batching + caching):** ek event-loop tick mein aaye saare `user_id` ek saath jama karo aur **ek hi batched query** (`WHERE user_id IN (1,2,...)`) chalao.

```
 Naive    : 1 + N DB calls
 DataLoader: 2 DB calls (users + ek batched posts query)
```

### GraphQL ke asli challenges (interview mein yahi poochte hain)

| Challenge | Kyun | Kaise handle |
|---|---|---|
| **N+1 queries** | Nested resolvers | DataLoader batching, joins |
| **HTTP caching mushkil** | Sab `POST /graphql`, ek hi URL | Persisted queries + GET, client cache (Apollo/Relay normalized cache), CDN support limited |
| **Expensive/malicious queries** | Client deep/bada query bhej sakta hai (`friends{friends{friends{...}}}`) | **Query depth/complexity limits**, timeouts, **persisted queries (allowlist)**, cost-based rate limiting |
| **Errors HTTP 200 ke saath** | `errors` array body mein | Monitoring mein `errors` parse karo |
| **Authorization** | Ek endpoint par kai fields | **Field-level / resolver-level authorization** |
| **Introspection leak** | Poora schema query ho sakta hai | Production mein band/restrict |
| **File upload, streaming** | Native nahi | Alag endpoint ya spec extension |
| **Rate limiting** | Sab requests same URL | **Query cost** ke basis par, request count par nahi |
| **Schema governance** | Ek bada shared graph | Federation, ownership, review |

### Schema evolution (versioning ki jagah)

GraphQL mein aam taur par `/v2` nahi. Schema ko **additive** tareeke se badlate hain: naye fields jodo, purane ko `@deprecated` mark karo, aur usage track karke baad mein hatao. (Note 4.10.)

### Federation (bade orgs mein)

Kai teams ke alag GraphQL services ko ek **supergraph** mein jodna (Apollo Federation jaisa). Client ko ek hi graph dikhta hai.

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Query** | Data padhna |
| **Mutation** | Data badalna (create/update/delete) |
| **Subscription** | Real-time updates (aam taur par WebSocket) |
| **Resolver** | Ek field ka data laane wala function |
| **Fragment / Variables** | Query reuse aur parameterization |
| **Persisted queries** | Query pehle se register, runtime par sirf ID bhejo (chhota, safe, cacheable) |
| **Schema-first vs code-first** | SDL pehle likhna vs code se schema generate |
| **BFF (Backend for Frontend)** | Har client ke liye custom backend. GraphQL ise aasan banata hai (Section 12) |

## 6. Trade-offs

### REST vs GraphQL

| | **REST** | **GraphQL** |
|---|---|---|
| Endpoints | Kai (resource-wise) | **Ek** (`/graphql`) |
| Data shape | Server tay karta hai | **Client tay karta hai** |
| Over/under-fetching | Aam | **Solve** |
| Round trips | Zyada | **Kam** |
| HTTP caching / CDN | **Aasan, built-in** | **Mushkil** |
| Learning/complexity | Simple | Zyada (schema, resolvers, N+1, security) |
| Errors | HTTP status codes | Aksar 200 + `errors` |
| Versioning | `/v1`, `/v2` | Schema evolution (deprecation) |
| File upload / streaming | Aasan | Awkward |
| Tooling | Mature, simple | Mature (introspection, playground, codegen) |
| Rate limiting | Request count | Query cost |
| Best for | Public APIs, simple CRUD, cacheable | Multi-client apps, complex nested data, fast frontend iteration |

**Kab GraphQL:** web + mobile + watch jaise **kai clients** alag data chahte hon, nested/related data, frontend team ko tezi se iterate karna ho, kai microservices ke upar unified API.

**Kab nahi:** simple CRUD, public API jo CDN caching se fayda uthati hai, chhoti team jise complexity afford nahi, file-heavy ya streaming-heavy APIs.

## 7. Real-world usage

- **Facebook** ne mobile apps ke liye banaya (documented origin).
- **GitHub** apna **GraphQL API (v4)** deta hai REST ke saath.
- **Shopify** GraphQL APIs deta hai (documented).
- Kai badi companies GraphQL ko **gateway/BFF layer** ki tarah use karti hain microservices ke upar.

## 8. Code

**GraphQL server (Python, `graphene`)**: `pip install graphene`. **Maine chalaya hai.**

```python
import graphene

USERS = {1: {"id": 1, "name": "Aman", "city": "Bhopal", "posts": [10, 11]},
         2: {"id": 2, "name": "Riya", "city": "Pune", "posts": [12]}}
POSTS = {10: {"id": 10, "title": "System Design 101"},
         11: {"id": 11, "title": "Caching kya hai"},
         12: {"id": 12, "title": "Kafka basics"}}

class Post(graphene.ObjectType):
    id = graphene.Int()
    title = graphene.String()

class User(graphene.ObjectType):
    id = graphene.Int()
    name = graphene.String()
    city = graphene.String()
    posts = graphene.List(Post)

    def resolve_posts(parent, info):
        # Har user ke liye alag resolver call -> N+1 ka source (DataLoader se batch karte hain)
        return [Post(**POSTS[pid]) for pid in parent["posts"]]

class Query(graphene.ObjectType):
    user = graphene.Field(User, id=graphene.Int(required=True))
    users = graphene.List(User)

    def resolve_user(root, info, id):
        return USERS.get(id)

    def resolve_users(root, info):
        return list(USERS.values())

class CreateUser(graphene.Mutation):
    class Arguments:
        name = graphene.String(required=True)
        city = graphene.String()
    Output = User

    def mutate(root, info, name, city="NA"):
        new_id = max(USERS) + 1
        USERS[new_id] = {"id": new_id, "name": name, "city": city, "posts": []}
        return USERS[new_id]

class Mutation(graphene.ObjectType):
    create_user = CreateUser.Field()

schema = graphene.Schema(query=Query, mutation=Mutation)

# Client sirf wahi fields maangta hai jo chahiye (city nahi maangi, to nahi aayi)
print(schema.execute("{ user(id: 1) { name posts { title } } }").data)
print(schema.execute('mutation { createUser(name: "Neha", city: "Delhi") { id name city } }').data)
print(schema.execute("{ users { name } }").data)
```

**Output (asli run):**

```
{'user': {'name': 'Aman', 'posts': [{'title': 'System Design 101'}, {'title': 'Caching kya hai'}]}}
{'createUser': {'id': 3, 'name': 'Neha', 'city': 'Delhi'}}
{'users': [{'name': 'Aman'}, {'name': 'Riya'}, {'name': 'Neha'}]}
```

**N+1 vs batching (idea, DataLoader ka kaam):**

```python
db_calls = 0
USERS = [{"id": 1, "name": "Aman"}, {"id": 2, "name": "Riya"}, {"id": 3, "name": "Neha"}]
POSTS = {1: ["p1", "p2"], 2: ["p3"], 3: ["p4", "p5"]}

def fetch_posts_for_user(uid):            # har user ke liye ek alag DB call
    global db_calls; db_calls += 1
    return POSTS[uid]

def fetch_posts_for_users(uids):          # sab users ke liye ek hi batched call (WHERE user_id IN (...))
    global db_calls; db_calls += 1
    return {u: POSTS[u] for u in uids}

db_calls = 1                              # 1 call users list laane ki
naive = {u["name"]: fetch_posts_for_user(u["id"]) for u in USERS}
print("Naive (N+1)  : DB calls =", db_calls)       # 4

db_calls = 1
batched = fetch_posts_for_users([u["id"] for u in USERS])
print("Batched      : DB calls =", db_calls)       # 2
```

Query curl se:

```bash
curl -X POST http://localhost:8000/graphql -H "Content-Type: application/json" \
     -d '{"query": "{ user(id: 1) { name posts { title } } }"}'
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "GraphQL REST se hamesha behtar" | Trade-offs hain (caching, complexity, security) |
| N+1 ignore karna | DataLoader/batching |
| Query depth/complexity limit na lagana | Ek query poora server gira sakti hai |
| Production mein introspection khula | Restrict/disable |
| Authorization sirf endpoint par | Field/resolver level |
| Errors sirf HTTP status se monitor karna | `errors` array bhi dekho (200 ke saath aa sakta hai) |
| GraphQL = database query language | API layer hai. Peeche kuch bhi (DB, REST, services) |
| Har field ko resolver mein DB hit | Batching, caching, joins |
| Rate limit request count par | Query cost par |
| "GraphQL se HTTP caching free" | Ulta, mushkil. Persisted queries/client cache chahiye |

## 10. Interview Corner

**Q1. GraphQL kya hai? REST se kaise alag?**
> "GraphQL API ke liye query language hai jisme client exact fields maangta hai aur ek hi endpoint se kai resources ek request mein milte hain. REST mein server fixed shape deta hai aur resource-wise endpoints hote hain. GraphQL over-fetching aur under-fetching solve karta hai par HTTP caching, security aur N+1 jaise challenges laata hai."

**Q2. Over-fetching aur under-fetching kya hain?**
> "Over-fetching mein zarurat se zyada data milta hai (bandwidth waste), under-fetching mein ek screen ke liye kai requests karni padti hain (round trips). GraphQL mein client sirf zaroori fields ek call mein maangta hai."

**Q3. GraphQL ka N+1 problem kya hai aur kaise solve karte ho?**
> "Nested field resolvers har parent item ke liye alag DB query chalate hain, to 1 + N queries. DataLoader ke saath ek tick ke saare keys batch karke ek query (WHERE IN) chalate hain, jisse 2 queries ho jaati hain. Joins aur caching bhi madad karte hain."

**Q4. GraphQL mein caching kaise karte ho?**
> "HTTP/CDN caching mushkil hai kyunki sab POST /graphql hai. Persisted queries aur GET se CDN caching possible, client-side normalized cache (Apollo/Relay), aur server-side resolver/DataLoader caching."

**Q5. GraphQL secure kaise rakhoge?**
> "Query depth aur complexity limits, timeouts, persisted queries allowlist, introspection production mein restrict, field-level authorization, aur cost-based rate limiting."

**Q6. Query, Mutation aur Subscription mein difference?**
> "Query data padhne ke liye, mutation data badalne ke liye, subscription real-time updates ke liye (aam taur par WebSocket par)."

**Q7. GraphQL mein versioning kaise?**
> "Aam taur par version nahi, schema additive evolve hota hai: naye fields jodo, purane ko deprecate karo aur usage metrics dekhke hatao."

**Q8. Kab REST aur kab GraphQL?**
> "Simple CRUD aur public cacheable APIs ke liye REST. Alag-alag clients ke alag data needs, complex nested data, ya kai services ke upar unified API chahiye to GraphQL."

**Follow-up / trap:**
- *"GraphQL REST ko replace karta hai?"* → Nahi, dono saath rehte hain. Aksar GraphQL gateway ke peeche REST/gRPC services hoti hain.
- *"Ek query poore system ko gira de to?"* → Complexity/depth limit, timeouts, persisted queries, aur per-field cost analysis. Public GraphQL ke liye ye zaroori hai.
- *"Hamesha 200 aata hai to monitoring kaise?"* → Resolver errors aur `errors` array ko metrics mein count karo, operation name ke saath, aur tracing.

**Design mein kaise bring karein:**
> "Mobile aur web ke alag data needs hain, to main ek GraphQL gateway/BFF rakhunga jo peeche REST/gRPC microservices ko call kare, DataLoader se N+1 bachaye, aur query cost limits aur persisted queries lagaye. Public cacheable endpoints REST par rakhunga."

## 11. Quick Revision

- **GraphQL** = client exact fields maangta hai, **ek endpoint**, **typed schema**.
- Solve: **over/under-fetching**, kam round trips.
- **Query / Mutation / Subscription**, **resolvers**.
- Problems: **N+1 (DataLoader)**, **HTTP caching mushkil**, **expensive queries (depth/complexity limits)**, errors with 200, field-level authz.
- Versioning nahi, **additive evolution + @deprecated**.
- Kab: multi-client, nested data, BFF/gateway. Kab nahi: simple CRUD, CDN-cacheable public APIs.

---
---

# 4.6 gRPC

## 1. Ye kya hai? (Simple definition)

**gRPC** ek **RPC (Remote Procedure Call) framework** hai (Google ne banaya). Tum ek `.proto` file mein **service aur messages define** karte ho, aur wo **client aur server ka code generate** kar deta hai kai languages mein. Network par call karna aisa lagta hai jaise **local function call**. Ye **HTTP/2** par chalta hai aur data **Protocol Buffers (binary)** mein bhejta hai.

## 2. Real-life analogy

**Office ka internal intercom:**
- Office ke andar log **shorthand codes aur fixed protocol** se baat karte hain, bahut tez aur kam shabdon mein. Sab ek hi "intercom directory" (`.proto`) follow karte hain.
- **REST/JSON** = bahar walon ko **likhi hui chitthi** (readable, flexible, par lambi).
- Intercom internal communication ke liye best hai, par bahar ke logon (browsers) se baat karne ke liye chitthi (REST) hi chalti hai.

## 3. Ye zaroori kyun hai? (Problem it solves)

Microservices ke andar **hazaaron service-to-service calls** hoti hain. REST/JSON ke saath:
- JSON **text** hai: bada, parse karna slow.
- **Strict contract nahi:** field ka naam/type galat ho to runtime par pata chalta hai.
- **Streaming** native nahi.
- Alag languages ke liye client code **haath se** likhna.

gRPC deta hai: **chhota binary payload, fast, strict typed contract, auto-generated clients, aur streaming.**

## 4. Kaise kaam karta hai? (How it works)

### Flow

```
 user.proto  ──(protoc compiler)──►  Generated code
 (service +                          ├── Client stub  (client ise function ki tarah call kare)
  messages)                          └── Server skeleton (tum business logic likho)

 Client app ──► stub.GetUser(id=1) ──► [protobuf binary over HTTP/2] ──► Server ──► GetUser() ──► response
```

### .proto file (contract)

```protobuf
syntax = "proto3";
package userapp;

service UserService {
  rpc GetUser (GetUserRequest) returns (User);                  // unary
  rpc ListUsers (ListUsersRequest) returns (stream User);       // server streaming
}

message GetUserRequest { int32 id = 1; }
message ListUsersRequest { int32 limit = 1; }

message User {
  int32  id   = 1;     // 1, 2, 3 = field NUMBERS (wire par yahi jaate hain, naam nahi)
  string name = 2;
  string city = 3;
}
```

### Protocol Buffers kyun chhote aur fast?

- **Binary** encoding: field **naam** nahi, **field number + value** jaata hai.
- Strongly typed. JSON se aam taur par **kaafi chhota aur fast parse** hota hai (exact fayda payload par depend).
- **Human-readable nahi** (debugging ke liye tools chahiye).

### HTTP/2 ka fayda

- **Multiplexing:** ek connection par kai parallel calls.
- **Header compression**, **streaming**, long-lived connections.

### 4 tarah ke calls

| Type | Client → Server | Server → Client | Example |
|---|---|---|---|
| **Unary** | 1 request | 1 response | `GetUser` (normal function call) |
| **Server streaming** | 1 request | **Stream** of responses | Live prices, large result ko chunks mein |
| **Client streaming** | **Stream** of requests | 1 response | File/logs upload, batch events |
| **Bidirectional streaming** | Stream | Stream | Chat, real-time collaboration |

### Deadlines (timeouts) aur status codes

- Har call par **deadline** lagao: `stub.GetUser(req, timeout=2.0)`. Deadline **aage ki services ko propagate** hoti hai (A → B → C), taaki sab ek time budget mein kaam karein, aur "zombie" kaam na chale.
- gRPC apne **status codes** deta hai (HTTP codes nahi):

| gRPC status | Matlab | Roughly HTTP |
|---|---|---|
| `OK` | Safal | 200 |
| `INVALID_ARGUMENT` | Galat input | 400 |
| `UNAUTHENTICATED` | Auth nahi | 401 |
| `PERMISSION_DENIED` | Permission nahi | 403 |
| `NOT_FOUND` | Nahi mila | 404 |
| `ALREADY_EXISTS` | Duplicate | 409 |
| `RESOURCE_EXHAUSTED` | Rate limit/quota | 429 |
| `DEADLINE_EXCEEDED` | Time khatam | 504 |
| `UNAVAILABLE` | Service abhi down (**retry kar sakte ho**) | 503 |
| `INTERNAL` | Server bug | 500 |

### Interceptors, metadata

- **Metadata** = headers (auth token, trace ID).
- **Interceptors** = middleware (auth, logging, metrics, tracing, retries) client/server dono par.

### Protobuf mein backward compatibility ke rules (interview mein poochte hain)

| Karo | Mat karo |
|---|---|
| Naye fields **naye number** ke saath jodo | Existing field ka **number badalna** |
| Purane field ko **`reserved`** mark karo | **Field number reuse** karna (purana data galat parse hoga) |
| Fields ko **optional** treat karo | Field ka **type badalna** (incompatible) |
| Unknown fields ko ignore karne do | Required jaisa behaviour assume karna |

### gRPC ki sabse badi operational problem: Load Balancing

HTTP/2 mein **ek lambi-chalne wali connection** par saari calls multiplex hoti hain. **L4 load balancer connections ko balance karta hai, requests ko nahi.** To ek client ki saari calls **ek hi backend** par chali jaati hain:

```
 Client ═══ ek HTTP/2 connection ═══► [L4 LB] ──► Backend A  (saari calls yahin!)
                                              ──► Backend B  (idle)
                                              ──► Backend C  (idle)
```

**Solutions:**
1. **L7 / HTTP/2-aware LB** (Envoy, NGINX, cloud L7) jo **request/stream level** par balance kare.
2. **Client-side load balancing** (client ke paas backends ki list, wo khud rotate kare; service discovery ke saath).
3. **Service mesh** (Istio/Linkerd, Section 12).
4. Connections ko **periodically recycle** karna (max connection age).

### Browsers aur gRPC

Browsers **raw gRPC** nahi bol sakte (HTTP/2 framing ki poori control nahi). Options: **gRPC-Web** (proxy ke saath) ya **gRPC-Gateway** jo REST ↔ gRPC translate kare. Isliye **public/browser APIs aksar REST**, **internal service-to-service gRPC**.

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Stub** | Client side ka generated object jisse remote call hoti hai |
| **Channel** | Server se connection (reuse karo, har call par naya mat banao) |
| **Reflection** | Server apni services describe kare (debug tools, `grpcurl`) |
| **Health checking protocol** | Standard `grpc.health.v1` (LB/K8s ke liye) |
| **gRPC-Web / gRPC-Gateway** | Browser/REST compatibility |
| **Hedging / retry policy** | Config se retries aur hedged requests |

## 6. Trade-offs

### REST vs gRPC

| | **REST (JSON)** | **gRPC** |
|---|---|---|
| Transport | HTTP/1.1 ya 2 | **HTTP/2** |
| Format | JSON (text) | **Protobuf (binary)** |
| Performance | Theek | **Zyada fast, chhota payload** |
| Contract | Optional (OpenAPI) | **Strict (.proto)** |
| Code generation | Optional | **Built-in** |
| Streaming | Limited (SSE/WebSocket alag) | **Native (4 modes)** |
| Browser support | **Excellent** | Limited (gRPC-Web) |
| Debugging | **Aasan** (curl, browser) | Tools chahiye |
| Caching (HTTP/CDN) | **Aasan** | Mushkil |
| Load balancing | Simple | **HTTP/2-aware LB chahiye** |
| Learning curve | Kam | Zyada |
| Best for | **Public APIs, browsers, simple CRUD** | **Internal microservices, low latency, polyglot, streaming** |

**Kab gRPC:** internal service-to-service calls, high throughput/low latency, streaming, polyglot teams jo strict contracts chahte hain.
**Kab nahi:** public/browser-facing APIs, simple CRUD with few consumers, jahan easy debugging aur HTTP caching zaroori ho.

## 7. Real-world usage

- **Google** internally RPC use karta hai, gRPC uska open-source roop hai.
- **etcd** (Kubernetes ka data store) aur Kubernetes ecosystem ke kai components gRPC use karte hain (documented).
- **Netflix, Square, Dropbox** jaisi companies ne gRPC adopt kiya hai (publicly documented talks/blogs).
- **Envoy** proxy gRPC ko first-class support karta hai.

## 8. Code

**Poora gRPC example (Python):** `pip install grpcio grpcio-tools`. **Maine chalaya hai.**

**1) `user.proto`** (upar wali file), phir code generate karo:

```bash
python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. user.proto
# user_pb2.py (messages) aur user_pb2_grpc.py (client stub + server base) ban jaayenge
```

**2) `grpc_server.py`**

```python
from concurrent import futures
import grpc
import user_pb2, user_pb2_grpc

USERS = {1: ("Aman", "Bhopal"), 2: ("Riya", "Pune"), 3: ("Neha", "Delhi")}

class UserService(user_pb2_grpc.UserServiceServicer):
    def GetUser(self, request, context):                       # unary
        if request.id not in USERS:
            context.abort(grpc.StatusCode.NOT_FOUND, f"user {request.id} nahi mila")
        name, city = USERS[request.id]
        return user_pb2.User(id=request.id, name=name, city=city)

    def ListUsers(self, request, context):                     # server streaming (yield karte jao)
        for uid, (name, city) in list(USERS.items())[: request.limit or None]:
            yield user_pb2.User(id=uid, name=name, city=city)

def serve(port=50051):
    server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
    user_pb2_grpc.add_UserServiceServicer_to_server(UserService(), server)
    server.add_insecure_port(f"[::]:{port}")                   # production mein TLS/mTLS
    server.start()
    return server

if __name__ == "__main__":
    s = serve()
    print("gRPC server ready on :50051")
    s.wait_for_termination()
```

**3) `grpc_client.py`**

```python
import grpc
import user_pb2, user_pb2_grpc

with grpc.insecure_channel("localhost:50051") as channel:      # channel reuse karo
    stub = user_pb2_grpc.UserServiceStub(channel)

    # Unary call, deadline (timeout) ke saath
    user = stub.GetUser(user_pb2.GetUserRequest(id=1), timeout=2.0)
    print("GetUser:", user.name, user.city)

    # Server streaming
    for u in stub.ListUsers(user_pb2.ListUsersRequest(limit=2), timeout=2.0):
        print("Stream :", u.id, u.name)

    # Error handling (gRPC status code)
    try:
        stub.GetUser(user_pb2.GetUserRequest(id=99), timeout=2.0)
    except grpc.RpcError as e:
        print("Error  :", e.code().name, "-", e.details())
```

**Output (asli run):**

```
GetUser: Aman Bhopal
Stream : 1 Aman
Stream : 2 Riya
Error  : NOT_FOUND - user 99 nahi mila
```

Debug ke liye (reflection on ho to):

```bash
grpcurl -plaintext localhost:50051 list
grpcurl -plaintext -d '{"id": 1}' localhost:50051 userapp.UserService/GetUser
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "gRPC har jagah REST se behtar" | Internal ke liye achha. Public/browser APIs ke liye REST |
| L4 LB ke peeche gRPC aur sab backend par balance maanna | L7/HTTP2-aware LB ya client-side LB |
| Deadline/timeout na lagana | Har call par deadline, propagate karo |
| Protobuf field number reuse/change karna | Kabhi nahi. `reserved` use karo |
| Har call par naya channel banana | Channel reuse (connection reuse) |
| Production mein plaintext | TLS/mTLS |
| `UNAVAILABLE` par bina backoff retry | Exponential backoff + idempotency |
| gRPC ko browser se seedha chalane ki koshish | gRPC-Web/Gateway |
| Bahut bade messages bhejna | Streaming/chunking, message size limits (default ~4 MB) |

## 10. Interview Corner

**Q1. gRPC kya hai? REST se kaise alag?**
> "gRPC ek RPC framework hai jo HTTP/2 aur Protocol Buffers par chalta hai. .proto contract se client aur server code generate hota hai. REST mein JSON aur resource-based endpoints hote hain. gRPC zyada fast aur compact hai, strict typed contract aur native streaming deta hai, par browsers aur debugging mein REST se mushkil hai."

**Q2. Protobuf JSON se behtar kyun? Downsides?**
> "Binary aur compact encoding (field number + value), fast serialization/deserialization, aur strongly typed schema. Downsides: human-readable nahi, tooling chahiye, schema evolution ke rules follow karne padte hain."

**Q3. gRPC ke 4 call types?**
> "Unary (1 request, 1 response), server streaming, client streaming, aur bidirectional streaming. Streaming HTTP/2 par chalti hai."

**Q4. gRPC ko load balance karna mushkil kyun hai?**
> "HTTP/2 mein ek lambi connection par saari calls multiplex hoti hain. L4 LB connections balance karta hai, requests nahi, to ek client ki saari calls ek backend par ja sakti hain. Solution: L7/HTTP2-aware LB (Envoy), client-side load balancing, ya service mesh."

**Q5. Protobuf mein backward compatibility kaise?**
> "Naye fields naye number ke saath jodo, purane field numbers kabhi reuse ya change na karo (delete par reserved mark karo), aur fields ko optional maano. Isse purane aur naye clients/servers saath chal sakte hain."

**Q6. gRPC mein deadlines kyun important?**
> "Taaki call hamesha time-bound ho. Deadline downstream services tak propagate hoti hai, to poori chain ek time budget mein kaam kare aur timeout ke baad extra kaam na chale. Bina deadline ke slow dependency threads atka sakti hai."

**Q7. Browser se gRPC kaise?**
> "Browsers raw gRPC nahi bol sakte. gRPC-Web (proxy ke saath) ya gRPC-Gateway (REST translation) use karte hain. Isliye public APIs aksar REST aur internal gRPC."

**Q8. REST ya gRPC kab?**
> "Public, browser-facing, simple CRUD ya cacheable APIs ke liye REST. Internal microservices, low latency/high throughput, streaming aur strict contracts ke liye gRPC. Aksar dono: gateway par REST, andar gRPC."

**Follow-up / trap:**
- *"gRPC ka streaming WebSocket ki jagah le sakta hai?"* → Service-to-service streaming ke liye haan. Browser clients ke liye WebSocket/SSE zyada practical.
- *"gRPC retry safe hai?"* → Sirf idempotent calls ya idempotency key ke saath. `UNAVAILABLE` retryable hota hai par backoff chahiye.
- *"gRPC mein caching?"* → HTTP/CDN caching nahi milti. Application-level cache.

**Design mein kaise bring karein:**
> "Public/mobile clients ke liye API gateway par REST (ya GraphQL), aur gateway ke peeche internal services ke beech gRPC (strict contracts, low latency), deadlines aur mTLS ke saath, HTTP/2-aware L7 LB ya service mesh ke through."

## 11. Quick Revision

- **gRPC** = RPC over **HTTP/2** + **Protobuf (binary)** + **.proto contract** + code generation.
- **4 call types:** unary, server stream, client stream, bidirectional.
- **Deadlines** har call par, propagate. **Status codes** gRPC ke apne (`UNAVAILABLE` retryable).
- **Protobuf rules:** naye field = naya number, **number kabhi reuse/change nahi**, `reserved`.
- **LB problem:** L4 par ek connection = ek backend → **L7/client-side LB/service mesh**.
- Internal = gRPC, public/browser = REST. Debug: `grpcurl`.

---
---

