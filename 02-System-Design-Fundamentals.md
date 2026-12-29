# 02 — System Design Fundamentals

> **Is section mein:** What is System Design & Software Architecture · Monolithic · Microservices · SOA · Client-Server (recap) · Three-Tier & Layered · Event-Driven · Serverless · Distributed Systems Basics · Stateful vs Stateless · Sync vs Async Communication · Architectural Trade-offs
> **Previous:** Section 1 (CS Fundamentals, Part 1A + 1B)
> **Next:** Section 3: Requirements & Design Fundamentals

---

## Is section ka roadmap

| # | Note | Kya milega | Depth |
|---|---|---|---|
| 2.1 | System Design & Software Architecture | Ye subject kya hai, HLD vs LLD, architecture vs design | Halka (grouped) |
| 2.2 | Monolithic Architecture | Sabse basic style, aur kab sahi hai | Full |
| 2.3 | Microservices Architecture | Style, costs, kab use karein. **Full note yahin** | Full |
| 2.4 | Service-Oriented Architecture (SOA) | Microservices ka "bada bhai" | Halka |
| 2.5 | Client-Server (recap) | Part 1A mein full tha, sirf naya angle | Bahut halka |
| 2.6 | Three-Tier & Layered Architecture | Tier vs Layer ka farak, controller-service-repository | Medium (grouped) |
| 2.7 | Event-Driven Architecture | Events, producers, consumers. **Full note yahin** | Full |
| 2.8 | Serverless Architecture | FaaS, cold start, cost model | Full |
| 2.9 | Distributed Systems Basics | Intuition pehle, theory baad mein (Section 8) | Medium |
| 2.10 | Stateful vs Stateless Systems | Scaling ki sabse badi key | Full |
| 2.11 | Synchronous vs Asynchronous Communication | Request-response vs messaging | Full |
| 2.12 | Architectural Trade-offs | Interview mein "kyun" ka jawab kaise dein | Full |

**Numbering:** Is section mein notes ko `2.1, 2.2 ...` kaha gaya hai.

**Repeated topics ka rule:** Monolith vs Microservices, Event-Driven, Stateless aur Sync/Async yahan **pehli baar full** explain ho rahe hain. Aage (Section 9, 10, 12) mein sirf naye angle aayenge aur is note ka reference hoga.

---
---

# 2.1 What is System Design? & What is Software Architecture?

> Ye do closely related topics hain, isliye ek **halke grouped note** mein.

## 1. Ye kya hai? (Simple definition)

- **System Design:** Ek aisa software system **plan karna** jo requirements (kya karna hai + kitne scale par) ko pura kare. Isme tum decide karte ho: kaun se components hon (servers, DB, cache, queue), wo kaise jude hon, data kaise behta ho, aur failures mein kya ho.
- **Software Architecture:** System ka **high-level structure aur wo bade faisle jinhe baad mein badalna mehnga hota hai** (jaise monolith ya microservices, kaun sa database type, services kaise baat karengi).

Short mein: **System design = plan banane ki poori activity. Architecture = us plan ka "bone structure" aur uske bade decisions.**

## 2. Real-life analogy

**Sheher ki planning vs ek building ka naksha:**
- **City planning (HLD / architecture):** kahan sadkein, kahan metro, kahan paani/bijli ki supply, kahan residential aur commercial zones. Ye faisle baad mein badalna bahut mehnga hai.
- **Building ka floor plan (LLD):** ek building ke andar kamre kahan, kaun si wiring, kaun si design. Ye city plan ke andar hota hai.
- **Construction (implementation):** asli code/kaam.

## 3. Ye zaroori kyun hai? (Problem it solves)

Bina design ke seedha code likhoge to:
- Jab users 100 se 1 crore honge, system **toot jaayega** aur rewrite karna padega.
- Har team apni marzi se banayegi, **chaos** hoga.
- Baad mein bade changes **bahut mehnge** padenge (jaise building ban jaane ke baad neev badalna).

Design se tum **pehle hi** sochte ho: kya fail ho sakta hai, kahan bottleneck aayega, kya trade-off lena hai.

## 4. Kaise kaam karta hai? (How it works)

### Abstraction ke levels

```
 Level 1: SYSTEM / ARCHITECTURE          "Kaun se bade parts, kaise jude?"
          (Monolith? Microservices? Kaun sa DB? Cache? Queue?)
               │
               ▼
 Level 2: HIGH-LEVEL DESIGN (HLD)        "Har part ke andar kya, API/DB schema/data flow"
          (Services, APIs, tables, caching strategy, scaling)
               │
               ▼
 Level 3: LOW-LEVEL DESIGN (LLD)         "Code level: classes, interfaces, patterns"
          (Classes, methods, design patterns, SOLID)
               │
               ▼
 Level 4: IMPLEMENTATION                 Asli code
```

### HLD vs LLD

| | **HLD (High-Level Design)** | **LLD (Low-Level Design)** |
|---|---|---|
| Focus | System ke bade components aur unke beech ka interaction | Ek component ke andar ka code structure |
| Output | Architecture diagram, API list, DB schema, data flow | Class diagram, interfaces, sequence diagrams, code |
| Sawal | "WhatsApp kaise design karoge?" | "Parking Lot / Splitwise ka code design karo" |
| Jo cheezein aati hain | Load balancer, cache, DB, queue, CDN, scaling | OOP, SOLID, design patterns, thread safety |
| Roadmap mein | Section 21, 22 | Section 20 |

### Architecture vs Design vs Implementation

| | Architecture | Design | Implementation |
|---|---|---|---|
| Scope | Poora system | Ek component/module | Code |
| Badalna | **Bahut mehnga** | Medium | Aasan |
| Example | "Hum microservices use karenge, PostgreSQL + Redis + Kafka" | "Order service mein ye 3 tables aur ye API" | "ye function aise likha" |

### Architecture ko kya drive karta hai? (Architectural drivers)

```
  Functional Requirements   (kya karna hai: order dena, pay karna)
  +
  Quality Attributes        (kaisa karna hai: fast, available, secure, scalable) ← sabse zyada architecture decide karte hain
  +
  Constraints               (budget, team size, deadline, existing tech, compliance)
        │
        ▼
     ARCHITECTURE
```

**Sabse important baat:** Do systems jinke features same hain par scale/availability alag hai, unka architecture alag hoga. Isiliye interview mein pehle **requirements aur scale** poochte hain (Section 3).

### Architectural styles (is section ka map)

| Style | Ek-line |
|---|---|
| Monolith | Sab ek jagah |
| Microservices | Chhoti independent services |
| SOA | Enterprise-level reusable services (ESB ke saath) |
| Client-Server | Request karne wala aur serve karne wala |
| Three-Tier / Layered | Code/deployment ko layers mein baantna |
| Event-Driven | Events se services ek doosre ko trigger karti hain |
| Serverless | Server manage karna nahi, functions chalao |

## 5. Types / Variants / Key concepts

- **Quality attributes (-ilities):** scalability, availability, reliability, maintainability, performance, security. (Section 3 mein detail.)
- **Architecturally significant decision:** jo decision quality attributes ko bada asar de aur baad mein badalna mehnga ho.
- **ADR (Architecture Decision Record):** Ek chhota document jisme likhte hain "humne kya decide kiya, kyun, aur kaun se alternatives reject kiye." (Section 21 mein.)
- **Conway's Law:** "System ka structure us organization ke communication structure jaisa ban jaata hai jisne use banaya." (Jaise 4 teams = aksar 4 major components.)

## 6. Trade-offs

Architecture ka asli matlab **trade-offs choose karna** hai. Har decision kuch fayda deta hai aur kuch kimat maangta hai. (Poora framework note 2.12 mein.)

**Over-engineering ka risk:** 100 users ke liye 50 microservices banana bhi galat design hai. **Sahi design = requirements ke hisaab se "just enough".**

## 7. Real-world usage

Har badi company ke paas architecture reviews, ADRs aur design docs hote hain. Naya feature ya service banane se pehle ek **design doc** likhna aur review karwana industry ka standard tareeka hai.

## 8. Code

Is topic mein code nahi hai. Ye conceptual hai. (Code LLD sections mein aayega.)

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "System design = bas boxes aur arrows" | Har box ke peeche **kyun** aur trade-off hona chahiye |
| Seedha technology (Kafka, Redis) se shuru karna | Pehle requirements aur scale, phir technology |
| Pehle din se "Google scale" ka design | Requirements ke hisaab se design, aur evolve karne ka raasta rakho |
| "Ek hi perfect architecture hoti hai" | Har architecture ek trade-off hai, context par depend karta hai |
| HLD aur LLD ko mix karna | Interview mein pehle pata karo kaun sa round hai |
| Buzzwords (microservices, AI, blockchain) bina wajah ke | Har component ko justify karo |

## 10. Interview Corner

**Q1. System design kya hai?**
> "Requirements ko pura karne ke liye system ke components, unke interactions aur data flow ko plan karna, scale, availability aur performance jaisi quality attributes ko dhyan mein rakhte hue. Isme technology choices aur trade-offs bhi shamil hote hain."

**Q2. HLD aur LLD mein difference?**
> "HLD system ke bade components, APIs, database, caching aur scaling ki baat karta hai, jaise 'WhatsApp design karo.' LLD ek component ke andar classes, interfaces aur design patterns ki baat karta hai, jaise 'Parking Lot ka class design.'"

**Q3. Software architecture kya hai?**
> "System ka high-level structure aur wo key decisions jo baad mein badalna mehnga hote hain: architectural style, major components, unke beech communication, data storage choices aur quality attributes ke liye trade-offs."

**Q4. Architecture aur design mein kya difference?**
> "Architecture poore system ke bade, costly-to-change decisions hain. Design ek component ke andar ke detailed decisions hain jo comparatively aasani se badal sakte hain."

**Q5. Architecture decide karne mein sabse zyada kya asar daalta hai?**
> "Quality attributes jaise scalability, availability, latency, consistency, aur constraints jaise team size aur budget. Features se zyada ye decide karte hain ki architecture kaisa hoga."

**Q6. Tum system design interview ko kaise start karte ho?**
> "Pehle requirements clarify karta hoon (functional aur non-functional), phir scale estimate karta hoon, phir high-level architecture, phir 2-3 key components mein deep dive, aur end mein bottlenecks aur trade-offs."

**Follow-up / trap:**
- *"Tum seedha microservices kyun nahi bolte?"* → Kyunki requirements aur team size dekhe bina style choose karna galat hai. Chhote system ke liye modular monolith behtar ho sakta hai.
- *"Design 'sahi' kab kehte hain?"* → Jab wo requirements aur constraints ko pura kare, aur trade-offs justify ho sakein. Koi ek "perfect" design nahi hota.

**Design mein kaise bring karein:**
> "Main pehle requirements aur scale clarify karunga kyunki wahi architecture decide karenge, phir ek simple design se shuru karke bottlenecks ke hisaab se evolve karunga."

## 11. Quick Revision

- **System design** = requirements ko scale par pura karne ka plan. **Architecture** = bade, mehnge-to-badalne wale decisions.
- **HLD** = components, APIs, DB, scaling. **LLD** = classes, patterns, code structure.
- Architecture ko drive karte hain: **quality attributes + constraints** (sirf features nahi).
- Styles: Monolith, Microservices, SOA, Layered, Event-Driven, Serverless.
- "Just enough" design. Over-engineering bhi galti hai.
- Har decision = **trade-off**. Justify karo.

---
---

# 2.2 Monolithic Architecture

## 1. Ye kya hai? (Simple definition)

**Monolith** mein poora application **ek hi codebase**, **ek hi build/deployable unit** hota hai. User management, orders, payments, notifications, sab ek hi program ke andar alag modules/packages ki tarah rehte hain, aur aam taur par **ek hi database** share karte hain.

## 2. Real-life analogy

**Ek hi bada dhaba/restaurant ki kitchen:** starters, main course, roti, dessert sab ek hi kitchen mein ek hi team banati hai. Saaman, gas, staff sab shared. Chhote scale par bahut efficient hai, kyunki koi bhi cheez ek doosre se turant coordinate ho jaati hai. Par agar kitchen mein aag lag gayi to **poora restaurant band**. Aur agar sirf biryani ki demand badhi, to poori kitchen badi karni padegi.

## 3. Ye zaroori kyun hai? (Problem it solves)

Shuruat mein jab team chhoti hai aur product naya hai, tab tumhe **speed** chahiye. Monolith deta hai:

- **Simplicity:** ek repo, ek deploy, ek jagah debug.
- **Fast development:** modules ek doosre ko seedha function call se call karte hain (network nahi).
- **ACID transactions:** ek hi database mein order aur payment ek saath commit ya rollback ho sakte hain.
- **Kam operational overhead:** ek app chalani hai, 50 services nahi.

Agar tum shuru se hi complex architecture lagaoge to **product banne se pehle infra mein time lagega**.

## 4. Kaise kaam karta hai? (How it works)

```
               ┌─────────────────────────────────────┐
  Client ───►  │         MONOLITH (ek process)        │
  (Browser/    │                                     │
   App)        │  ┌────────┐ ┌────────┐ ┌─────────┐  │
               │  │ Users  │ │ Orders │ │Payments │  │   ← modules, aapas mein
               │  │ module │ │ module │ │ module  │  │     function calls
               │  └───┬────┘ └───┬────┘ └────┬────┘  │
               │      └──────────┼───────────┘       │
               └─────────────────┼───────────────────┘
                                 ▼
                          ┌─────────────┐
                          │ ONE DATABASE │
                          └─────────────┘
```

### Monolith ko scale kaise karte hain

Poore monolith ki **multiple identical copies** chalao Load Balancer ke peeche (horizontal scaling). Shared DB sabke liye.

```
              ┌─► Monolith copy 1 ─┐
 Client ─► LB ─┼─► Monolith copy 2 ─┼──► One Database (+ cache, read replicas)
              └─► Monolith copy 3 ─┘
```

Dhyan do: **sirf ek hissa heavy ho (jaise search), tab bhi poori app ki copy chalani padti hai.** Isse resource waste hota hai.

## 5. Types / Variants / Key concepts

| Type | Kya hai | Note |
|---|---|---|
| **Simple (big ball of mud) monolith** | Code ka koi structure nahi, sab sab par depend karta hai | Bura. Maintain karna bahut mushkil |
| **Modular monolith** | Ek deployable, par **andar strict module boundaries**. Modules ek doosre ki DB tables nahi chhute, sirf defined interfaces se baat karte hain | **Bahut accha raasta.** Baad mein microservices mein todna aasan |
| **Distributed monolith** | Microservices dikhte hain par sab ek saath deploy karni padti hain ya ek hi DB share karti hain | **Anti-pattern.** Dono ke nuksan, kisi ka fayda nahi |

**Modular monolith** ko aajkal bahut recommend kiya jaata hai: monolith ki simplicity + clean boundaries, aur zaroorat par ek module ko service bana sakte ho.

## 6. Trade-offs

| Pros | Cons |
|---|---|
| Simple development, test, deploy | Code bada hone par **samajhna aur badalna mushkil** |
| Single DB = **easy ACID transactions** | **Deploy slow:** chhota change bhi poori app redeploy |
| Koi network call nahi modules ke beech (fast) | **Ek bug poori app gira sakta hai** (memory leak, infinite loop) |
| Debugging aasan (ek stack trace) | **Scaling all-or-nothing** (har cheez ko saath scale karna) |
| Kam infra aur ops cost | **Technology lock-in** (ek hi language/framework) |
| | Bahut badi team mein **merge conflicts, coordination** problem |

**Kab use karein:**
- Startup/MVP, chhoti team, product-market fit dhundh rahe ho.
- Domain simple ya abhi clear nahi.
- Strong consistency chahiye (financial transactions jo ek DB mein simple hain).

**Kab NAHI (ya soch samajh kar):**
- Bahut saari independent teams ek hi codebase mein ek doosre ko block kar rahi ho.
- Alag-alag parts ki scaling needs bahut alag hon (jaise video encoding vs login).
- Ek module ki failure poore system ko nahi giri-ani chahiye.

## 7. Real-world usage

- Bahut saare successful products monolith se shuru hue aur scale par bhi monolith ya modular monolith chalate hain.
- **Shopify** apna bada Rails application publicly modular monolith ki tarah describe karta hai.
- **Stack Overflow** ke engineers ne publicly bataya hai ki wo kam servers par monolithic application chalate hain.
- Early Twitter ek Ruby on Rails monolith tha (publicly documented), jo baad mein services mein tuta.

**Seekh:** Monolith ka matlab "purana/bura" nahi hota. Sahi context mein ye bahut achha choice hai.

## 8. Code

Monolith ka sabse bada fayda dikhane wala example: **ek hi DB transaction mein order aur payment** ek saath commit ya rollback (`sqlite3`, standard library):

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE wallets (user_id INTEGER PRIMARY KEY, balance INTEGER)")
db.execute("CREATE TABLE orders  (id INTEGER PRIMARY KEY AUTOINCREMENT, user_id INTEGER, amount INTEGER)")
db.execute("INSERT INTO wallets VALUES (1, 500)")
db.commit()

def place_order(user_id: int, amount: int):
    """Orders module + Payments module, ek hi process, ek hi transaction."""
    try:
        with db:                                   # transaction: sab ya kuch nahi
            row = db.execute("SELECT balance FROM wallets WHERE user_id=?", (user_id,)).fetchone()
            if row[0] < amount:
                raise ValueError("Insufficient balance")
            db.execute("UPDATE wallets SET balance = balance - ? WHERE user_id=?", (amount, user_id))
            db.execute("INSERT INTO orders (user_id, amount) VALUES (?, ?)", (user_id, amount))
        print(f"Order placed: {amount}")
    except ValueError as e:
        print(f"Order failed (rollback ho gaya): {e}")

place_order(1, 300)    # Order placed
place_order(1, 300)    # Failed: balance sirf 200 bacha, aur order bhi insert nahi hua
print(db.execute("SELECT * FROM wallets").fetchall())   # [(1, 200)]
print(db.execute("SELECT * FROM orders").fetchall())    # [(1, 1, 300)]
```

Agar Orders aur Payments alag microservices hote, to ye "ek saath commit/rollback" itna aasan nahi hota. Wahan **Saga pattern** chahiye (Section 12).

**Modular monolith ka folder structure (idea):**

```
shop/
├── main.py                  # app entrypoint
├── modules/
│   ├── users/
│   │   ├── api.py           # public interface (dusre modules yahi use karenge)
│   │   ├── service.py
│   │   └── repository.py    # sirf is module ki tables
│   ├── orders/   (same structure)
│   └── payments/ (same structure)
└── shared/                  # logging, config
```

**Rule:** `orders` module `users.api` ko call kare, `users` ki DB tables ko seedha query nahi kare.

## 9. Common mistakes / misconceptions

| Galat soch | Sahi baat |
|---|---|
| "Monolith = bad architecture" | Context ke hisaab se best ho sakta hai, khaaskar shuruat mein |
| "Monolith scale nahi hota" | Horizontal scaling + cache + read replicas se kaafi scale hota hai |
| "Ek hi language/DB hona = ek hi server" | Monolith ki kai copies chal sakti hain |
| "Microservices mein jaana = progress" | Ye complexity badhata hai. Zaroorat ho tab hi |
| Modules ke beech DB tables seedha join karna | Boundaries toot jaati hain, baad mein split karna impossible |
| Code structure ke bina bada karna | "Big ball of mud" ban jaata hai |

## 10. Interview Corner

**Q1. Monolithic architecture kya hai?**
> "Poora application ek hi codebase aur ek deployable unit hota hai, jisme saare modules ek hi process mein chalte hain aur aam taur par ek hi database share karte hain."

**Q2. Monolith ke fayde aur nuksan?**
> "Fayde: simple development, easy debugging, ACID transactions, kam ops cost, modules ke beech fast function calls. Nuksan: bada hone par maintain karna mushkil, slow deploys, ek bug poori app gira sakta hai, scaling all-or-nothing, aur tech lock-in."

**Q3. Monolith ko scale kaise karoge?**
> "Multiple identical instances ko load balancer ke peeche chalaunga (horizontal scaling), app ko stateless rakhunga, aur DB ke liye caching, read replicas aur indexing use karunga."

**Q4. Modular monolith kya hai? Kyun?**
> "Ek single deployable jisme andar strict module boundaries hote hain aur modules sirf defined interfaces se baat karte hain. Isse monolith ki simplicity milti hai aur baad mein zaroorat par kisi module ko service mein nikalna aasan hota hai."

**Q5. Distributed monolith kya hai?**
> "Aisi system jo microservices jaisi dikhti hai par services tightly coupled hain, ek saath deploy karni padti hain ya ek hi database share karti hain. Isme microservices ki complexity aur monolith ki coupling dono milti hain."

**Q6. Naye startup ke liye monolith ya microservices?**
> "Aam taur par modular monolith. Domain abhi clear nahi hota, team chhoti hoti hai, aur speed zaroori hai. Jab scaling ya team coordination ki asli problems aayein tab services nikalte hain."

**Follow-up / trap:**
- *"Monolith mein ek module ko alag scale karna ho to?"* → Poori app ki copies chalani padti hain (waste). Isi case mein us module ko alag service banane ka argument banta hai.
- *"Monolith mein ek hi DB hai to ye SPOF nahi?"* → Haan, isliye DB ko replication aur failover ke saath rakhte hain (Section 8, 11). Ye monolith specific nahi, DB ke liye bhi chahiye.

**Design mein kaise bring karein:**
> "Main shuru mein modular monolith se start karunga kyunki team chhoti hai aur strong consistency simple hai. Boundaries clean rakhunga taaki jab scale ya team size mange to module ko service bana sakun."

## 11. Quick Revision

- **Monolith** = ek codebase, ek deployable, aam taur par ek DB.
- Fayde: **simplicity, ACID, fast calls, easy debug**. Nuksan: **slow deploys, all-or-nothing scaling, tight coupling, ek bug sab gira de**.
- Scale: **LB ke peeche multiple copies**, stateless app, cache, read replicas.
- **Modular monolith** = best of both. **Distributed monolith** = worst of both.
- Startup/MVP ke liye default sahi choice.

---
---

# 2.3 Microservices Architecture

> **Microservices ka full conceptual note yahin hai.** Section 12 mein sirf naye angle aayenge: service decomposition, DDD, bounded contexts, service discovery, API Gateway, Saga, CQRS, service mesh, deployment. Is note ka reference hoga.

## 1. Ye kya hai? (Simple definition)

**Microservices** mein application ko **chhoti, independent services** mein todte hain. Har service **ek business capability** sambhalti hai (jaise Orders, Payments, Users), **apna code, apna deployment aur apna data** rakhti hai, aur doosri services se **network par** (HTTP/gRPC/events) baat karti hai.

## 2. Real-life analogy

**Food court vs ek hi dhaba:**
- Food court mein har stall alag hai: pizza wala, biryani wala, juice wala. Sabka apna owner, apna kitchen, apna stock.
- Biryani stall band ho gaya? Baaki chalte rahe (**fault isolation**). Biryani ki demand zyada? Sirf us stall ko bada karo (**independent scaling**).
- Par ab agar customer **combo order** kare (pizza + juice ek bill mein), to **stalls ke beech coordination** chahiye. Ek hi dhaba hota to ye aasan tha (**distributed coordination ki cost**).

## 3. Ye zaroori kyun hai? (Problem it solves)

Jab monolith bahut bada ho jaata hai:

- 100+ engineers ek hi codebase mein **ek doosre ko block** karte hain.
- Ek chhota change poori app redeploy karwata hai (risky aur slow).
- Search ko 50 servers chahiye par login ko 2, par **dono ek saath scale** hote hain.
- Ek module ka bug poori app gira deta hai.

Microservices deta hain: **independent deployment, independent scaling, fault isolation, aur team autonomy.**

## 4. Kaise kaam karta hai? (How it works)

### E-commerce ka example

```
                           ┌──────────────┐
   Client ───► API Gateway ─┤ User Service │──► [User DB]
  (Web/App)    (single       ├──────────────┤
               entry point)  │Product Svc   │──► [Product DB]
                             ├──────────────┤
                             │ Order Service│──► [Order DB]
                             │     │   │    │
                             │     │   └────┼──► (sync) ► Payment Service ──► [Payment DB]
                             │     │        │
                             └─────┼────────┘
                                   │ OrderPlaced event (async)
                                   ▼
                            ┌─────────────┐
                            │Message Broker│ (Kafka/RabbitMQ)
                            └──┬───────┬──┘
                               ▼       ▼
                      Notification   Inventory
                        Service       Service
```

### Microservices ki key characteristics

| Characteristic | Matlab |
|---|---|
| **Business capability par based** | Service ek business function (Orders) ke around, technical layer (UI/DB) ke around nahi |
| **Independently deployable** | Ek service ko baaki ko chhue bina deploy kar sakte ho |
| **Database per service** | Har service ka apna data store. **Doosri service ki DB seedha access nahi** (sirf uski API se) |
| **Chhoti aur focused** | Ek team own kar sake (Amazon ka "two-pizza team" idea). Size lines of code se nahi, **responsibility** se |
| **Smart endpoints, dumb pipes** | Logic services mein, communication simple (HTTP/events). Bhaari ESB nahi |
| **Design for failure** | Maano ki doosri service fail hogi: timeouts, retries, circuit breaker (Section 11) |
| **Decentralized tech choice** | Har service apni language/DB choose kar sakti hai (par har cheez ki cost hai) |
| **Heavy automation** | CI/CD, monitoring, containers zaroori |

### Communication: 2 tarike (detail 2.11 aur Section 12 mein)

| Tarika | Example | Kab |
|---|---|---|
| **Synchronous** (request-response) | REST, gRPC | Jawab abhi chahiye ("user ka profile do") |
| **Asynchronous** (events/messages) | Kafka, RabbitMQ, SQS | Jawab ki turant zaroorat nahi, decoupling chahiye ("order place hua, baaki sab sun lo") |

### Naye problems jo microservices lekar aate hain

Monolith mein ye problems **the hi nahi**:

| Problem | Kyun aati hai | Aage kahan |
|---|---|---|
| **Network failures aur latency** | Function call ab network call hai. Slow, fail ho sakta hai | Section 11 (timeouts, retries, circuit breaker) |
| **Distributed transactions** | Ek ACID transaction ab kai services/DBs mein bant gayi | Section 8, 12 (Saga, 2PC) |
| **Data consistency** | Har service ka apna DB, **eventual consistency** | Section 8 |
| **Service discovery** | Services ka IP badalta rehta hai, kaun kahan hai? | Section 12 |
| **Debugging aur observability** | Ek request 10 services se guzri. Kahan fail hui? | Section 15 (distributed tracing) |
| **Testing** | Integration testing mushkil | Section 12 |
| **Versioning** | Service API badli to clients toot sakte hain | Section 4 |
| **Operational overhead** | 50 services = 50 pipelines, 50 dashboards | Section 16 |
| **Cross-service queries** | Joins nahi, data alag DBs mein | API composition, CQRS (Section 12) |

## 5. Types / Variants / Key concepts

### Monolith vs Microservices (interview ka sabse common table)

| | **Monolith** | **Microservices** |
|---|---|---|
| Deployment | Ek unit, sab saath | Har service alag, independent |
| Scaling | Poori app | Har service alag (granular) |
| Database | Aam taur par ek shared | Database per service |
| Transactions | Aasan ACID | Mushkil (Saga, eventual consistency) |
| Communication | In-process function call (fast) | Network call (slow, fail ho sakta hai) |
| Failure impact | Ek bug sab gira sakta hai | Fault isolation (agar sahi design ho) |
| Team structure | Ek bada team, shared code | Chhoti autonomous teams |
| Tech stack | Ek | Har service ki apni |
| Debugging | Aasan | Mushkil (distributed tracing chahiye) |
| Operational complexity | Kam | **Bahut zyada** |
| Initial speed | **Tez** | Slow (infra, pipelines, contracts) |
| Latency (end-to-end) | Kam | Zyada (network hops) |
| Best for | Startup, chhoti team, simple domain | Badi organizations, alag-alag scale needs, mature DevOps |

### Kab microservices ki taraf jaana chahiye? (practical signals)

- Kai teams ek doosre ko deploy/merge mein **block** kar rahi hain.
- Alag parts ki **scaling needs bahut alag** hain.
- Ek hissa baar-baar girke baaki system giraa deta hai, **fault isolation** chahiye.
- Alag parts ko **alag technology** ki zaroorat hai.
- Team DevOps, CI/CD, monitoring mein **mature** hai.

### Kaise shuru karein? (migration)

Ek saath rewrite mat karo. **Strangler Fig pattern** (Section 13): ek-ek feature monolith se nikal ke naye service mein shift karo, aur dheere dheere monolith "sookh" jaaye.

## 6. Trade-offs

| Pros | Cons |
|---|---|
| Independent deploy aur scale | **Distributed system ki saari complexity** (network, consistency, tracing) |
| Fault isolation | Data consistency mushkil, joins nahi |
| Team autonomy, parallel development | Zyada infra, tooling aur ops cost |
| Technology flexibility | Latency badhti hai (network hops) |
| Chhote services samajhna aasan | Bahut chhoti services = "nanoservices" anti-pattern, overhead zyada |
| | Galat boundaries = tight coupling, sab ek saath deploy (distributed monolith) |

**Golden rule:** Microservices **organizational scaling** ka solution zyada hain, **technical performance** ka kam. Shuru mein monolith, jab zaroorat dikhe tab split ("MonolithFirst" approach, jo Martin Fowler jaise logon ne popular kiya).

## 7. Real-world usage

- **Netflix:** 2008 ke ek bade database corruption outage ke baad AWS aur microservices ki taraf gaye (publicly documented). Aaj hundreds of services chalate hain.
- **Amazon:** Early 2000s se service-oriented design. "Two-pizza team" culture famous hai.
- **Uber:** Monolith se microservices; baad mein publicly bataya ki bahut saari services ke complexity ko manage karne ke liye services ko domain-wise group karne ki koshish ki.
- **Counter-example (balance ke liye):** Amazon Prime Video ki team ne 2023 mein ek **video quality monitoring tool** (poora Prime Video nahi) ko distributed serverless setup se ek single process mein move kiya aur publicly infra cost mein badi kami (~90% bataya) report ki. **Seekh:** microservices har jagah behtar nahi hote, context matter karta hai.

## 8. Code

Do chhoti services: **User Service** aur **Order Service**. Order service user service ko **HTTP se call** karti hai, **timeout** ke saath aur failure handle karti hai. (`pip install flask requests`)

**user_service.py** (port 5001)

```python
from flask import Flask, jsonify

app = Flask(__name__)
USERS = {1: {"id": 1, "name": "Aman", "city": "Bhopal"}}

@app.get("/users/<int:user_id>")
def get_user(user_id):
    user = USERS.get(user_id)
    if not user:
        return jsonify({"error": "user not found"}), 404
    return jsonify(user)

if __name__ == "__main__":
    app.run(port=5001)
```

**order_service.py** (port 5002)

```python
from flask import Flask, jsonify, request
import requests

app = Flask(__name__)
USER_SERVICE_URL = "http://127.0.0.1:5001"

@app.post("/orders")
def create_order():
    data = request.get_json(silent=True) or {}
    user_id = data.get("user_id")

    # Doosri service ko network par call: timeout ZAROOR lagao
    try:
        resp = requests.get(f"{USER_SERVICE_URL}/users/{user_id}", timeout=2)
    except requests.exceptions.RequestException:
        # User service down/slow: graceful failure (poori request crash nahi)
        return jsonify({"error": "user service unavailable, try again later"}), 503

    if resp.status_code == 404:
        return jsonify({"error": "invalid user"}), 400

    user = resp.json()
    order = {"order_id": 101, "user": user["name"], "item": data.get("item")}
    return jsonify(order), 201

if __name__ == "__main__":
    app.run(port=5002)
```

Test:

```bash
curl -X POST http://127.0.0.1:5002/orders -H "Content-Type: application/json" \
     -d '{"user_id": 1, "item": "Laptop"}'
# user_service band karke dobara try karo -> 503 aayega, crash nahi
```

**Dekho:** Monolith mein ye ek function call hota. Yahan **network, timeout aur failure handling** zaroori ho gaye. Yahi microservices ki hidden cost hai.

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "Microservices = modern/better" | Ye ek trade-off hai. Complexity ke badle flexibility |
| Shuru se hi microservices | Pehle modular monolith, phir zaroorat par split |
| **Shared database** across services | Tight coupling. Database per service rakho |
| Bahut chhoti services (nanoservices) | Overhead faayde se zyada. Boundaries business capability se |
| Services ko ek saath deploy karna padta hai | Ye **distributed monolith** hai |
| Har call synchronous chain (A→B→C→D) | Latency badhti hai, ek failure poori chain giraata hai. Async/events consider karo |
| Timeouts/retries na lagana | Network fail hota hai. Resilience patterns zaroori (Section 11) |
| Monitoring/tracing ke bina | 10 services mein bug dhoondhna impossible |
| "Microservices se performance badhegi" | Latency aksar badhti hai. Fayda scale aur team autonomy ka hai |

## 10. Interview Corner

**Q1. Microservices kya hain?**
> "Application ko chhoti independent services mein todna, har ek ek business capability par focused, apne code, deployment aur database ke saath, aur network par (REST/gRPC/events) ek doosre se baat karti hain."

**Q2. Monolith aur microservices mein difference? Kab kaun sa?**
> "Monolith ek deployable unit hai, simple aur ACID-friendly, par scale aur deploy all-or-nothing hota hai. Microservices independent deploy aur scale, fault isolation aur team autonomy dete hain, par distributed system ki complexity aati hai. Startup aur chhoti team ke liye monolith, badi organizations ya alag scaling needs ke liye microservices."

**Q3. Microservices ke challenges kya hain?**
> "Network latency aur failures, distributed transactions aur eventual consistency, service discovery, debugging ke liye distributed tracing, versioning, testing, aur operational overhead."

**Q4. Database per service kyun?**
> "Taaki services loosely coupled rahein aur independently badal aur scale ho sakein. Shared DB se schema changes ek saath sabko affect karte hain aur effectively distributed monolith ban jaata hai. Cross-service data API ya events se milta hai."

**Q5. Services ek doosre se kaise baat karti hain?**
> "Synchronous: REST ya gRPC jab turant jawab chahiye. Asynchronous: message broker (Kafka, RabbitMQ) se events, jab decoupling aur resilience chahiye."

**Q6. Microservices mein transaction kaise handle karte ho?**
> "ACID transaction ek DB tak limited hai. Services ke beech Saga pattern use karte hain jisme har step local transaction hai aur failure par compensating actions chalte hain, aur eventual consistency accept karte hain. (Detail Section 12.)"

**Q7. Monolith ko microservices mein kaise todoge?**
> "Strangler Fig pattern. Pehle boundaries (business capabilities) pehchanta hoon, phir ek ek feature ko naye service mein nikalta hoon, traffic gradually shift karta hoon aur monolith ko shrink karta hoon. Pehle modular monolith bana ke boundaries saaf karna bhi madad karta hai."

**Q8. Distributed monolith kya hai? Kaise bachein?**
> "Services jo tightly coupled hain, shared database ya synchronous call chains ke saath, aur ek saath deploy karni padti hain. Bachne ke liye clear business boundaries, database per service, aur async communication jahan suitable ho."

**Follow-up / trap:**
- *"Microservices se performance badhti hai?"* → Nahi, aksar end-to-end latency badhti hai kyunki network hops aate hain. Fayda scalability, resilience aur team velocity ka hai.
- *"Ek service doosri service ko sync call kare aur wo slow ho jaaye to?"* → Cascading failure ka risk. Timeouts, circuit breaker, bulkhead, aur kahin possible ho to async communication (Section 11).
- *"Kya hum har feature ko service bana dein?"* → Nahi. Boundaries business capability se, aur har service ki ops cost hoti hai.
- *"Conway's Law ka yahan kya role?"* → Services ka structure aksar teams ke structure ko reflect karta hai. Isliye team boundaries aur service boundaries ko align karte hain.

**Design mein kaise bring karein:**
> "Is scale aur team size ke liye main [modular monolith ya microservices] choose karunga, aur kyun: [reason]. Agar microservices, to business capability ke hisaab se split, database per service, sync calls resilient (timeouts, circuit breaker) aur cross-service workflows ke liye events/Saga."

## 11. Quick Revision

- **Microservices** = chhoti independent services, **apna code + deploy + DB**, network par baat.
- Fayde: **independent deploy/scale, fault isolation, team autonomy**.
- Costs: **network failures, distributed transactions, eventual consistency, tracing, ops overhead**.
- **Database per service**, shared DB = distributed monolith.
- Pehle **modular monolith**, phir zaroorat par split (**Strangler Fig**).
- Ye mainly **organizational scaling** ka tool hai, performance ka nahi.

---
---

# 2.4 Service-Oriented Architecture (SOA)

> Halka note. Microservices ko samajhne ke liye SOA ka context chahiye, aur interview mein "SOA vs Microservices" aksar poochha jaata hai.

## 1. Ye kya hai? (Simple definition)

**SOA** mein application ko **reusable services** ke roop mein banaya jaata hai, jo **well-defined interfaces (contracts)** ke saath apni functionality expose karti hain. Ye services **poore enterprise mein reuse** hoti hain, aur aksar ek central **ESB (Enterprise Service Bus)** ke through ek doosre se connect hoti hain.

## 2. Real-life analogy

**Aadhaar authentication service:** Bank, SIM company, gas agency, sab apni-apni identity verification khud nahi banate. Sab ek **common, reusable service** ko call karte hain, jiska ek fixed contract (interface) hai. Yahi SOA ki soch hai: **ek baar banao, enterprise mein sab reuse karein.**

## 3. Ye zaroori kyun hai? (Problem it solves)

Badi enterprises (banks, telecom, insurance) mein:
- Har department ne **apna alag system** banaya (silos). Customer ka data 5 jagah duplicate.
- Purane (legacy) systems alag technologies mein hain aur **ek doosre se baat nahi kar paate**.
- Wahi functionality (jaise "customer verify karo") har team ne dobara likhi.

SOA ne diya: **reuse, integration, aur standardization.**

## 4. Kaise kaam karta hai? (How it works)

```
  Consumers (Web app, Mobile, Partner systems)
          │
          ▼
  ┌────────────────────────────────────────────┐
  │      ESB (Enterprise Service Bus)           │
  │  routing · message transformation ·         │
  │  protocol conversion · orchestration        │
  └──┬──────────┬───────────┬─────────────┬─────┘
     ▼          ▼           ▼             ▼
 Customer    Billing    Inventory     Legacy
 Service     Service    Service      Mainframe
```

- **Service contract:** service kya karti hai, kaisa input/output (aam taur par **WSDL**).
- **ESB:** beech ka "smart" layer jo routing, format conversion (XML ↔ JSON ↔ legacy), aur workflows sambhalta hai.
- **Protocol:** aksar **SOAP (XML)**, par REST bhi ho sakta hai.
- **Coarse-grained services:** bade business functions (jaise "CustomerManagement").

Ek **SOAP request** ka namoona (REST/JSON se kitna bhaari hai, dekho):

```xml
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope">
  <soap:Body>
    <GetCustomer xmlns="http://example.com/customers">
      <CustomerId>42</CustomerId>
    </GetCustomer>
  </soap:Body>
</soap:Envelope>
```

Wahi cheez REST mein: `GET /customers/42`

## 5. Types / Variants / Key concepts

### SOA vs Microservices

| | **SOA** | **Microservices** |
|---|---|---|
| Scope | **Enterprise-wide** reuse | **Single application** ke andar |
| Granularity | Coarse (bade services) | Fine (chhoti, focused) |
| Communication | Aksar **ESB** ke through ("smart pipes") | Seedha HTTP/gRPC/events ("dumb pipes, smart endpoints") |
| Protocol | SOAP/XML aam | REST/JSON, gRPC, events |
| Data | Aksar shared databases | **Database per service** |
| Governance | Centralized (standards, committees) | Decentralized, team autonomy |
| Deployment | Shared infra, heavy | Independent, containers, CI/CD |
| Focus | Reuse aur integration | Independence aur agility |
| Failure point | **ESB SPOF/bottleneck** ban sakta hai | Distributed, par har service resilient honi chahiye |

Kai log microservices ko "SOA ka behtar, halka roop" maante hain (Netflix ke Adrian Cockcroft ne ise "fine-grained SOA" kaha tha, publicly documented). Dono ki soch similar hai (services), par **scale, coupling aur governance** mein farak hai.

## 6. Trade-offs

| Pros | Cons |
|---|---|
| Reuse (duplication kam) | **ESB** bottleneck aur single point of failure ban sakta hai |
| Heterogeneous aur legacy systems ko jodna aasan | **Heavy protocols** (SOAP/XML) |
| Standardization | Centralized governance = **slow change** |
| Enterprise integration ke liye mature | Shared DB se tight coupling |

**Kab:** Badi enterprise integration, legacy systems jodna.
**Kab nahi:** Naye, fast-moving, cloud-native products. Wahan microservices/event-driven zyada fit.

## 7. Real-world usage

Banks, insurance, telecom aur government systems mein SOA aur SOAP-based integrations aaj bhi kaafi milte hain, khaaskar legacy systems ke saath. Naye products zyadatar REST/gRPC/events par jaate hain.

## 8. Code

Is topic mein code nahi hai. Upar SOAP vs REST ka comparison hi kaafi hai.

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "SOA aur microservices bilkul same hain" | Similar soch, par scope, granularity, governance aur communication alag |
| "SOA dead hai" | Enterprise integration mein abhi bhi chalta hai. Bas naye products mein kam |
| "ESB hamesha acha" | Business logic ESB mein bhar do to wo **bottleneck aur monolith** ban jaata hai |

## 10. Interview Corner

**Q1. SOA kya hai?**
> "Application ko reusable, well-defined services mein banana jo enterprise mein share ho sakein, aur aam taur par ESB aur SOAP/XML ke through integrate hoti hain."

**Q2. SOA aur Microservices mein difference?**
> "SOA enterprise-wide reuse aur integration par focused hai, coarse-grained services, centralized governance aur ESB ke saath. Microservices ek application ke andar fine-grained independent services hain, database per service, decentralized governance aur lightweight communication ke saath."

**Q3. ESB kya hai? Uski problem?**
> "Enterprise Service Bus ek central middleware hai jo routing, transformation aur orchestration karta hai. Problem: wo bottleneck aur single point of failure ban sakta hai, aur usme logic bhar jaane se tight coupling aur slow changes hote hain."

**Q4. SOAP aur REST mein difference?**
> "SOAP ek strict XML-based protocol hai contract (WSDL) ke saath, heavy par standardized (security, transactions ke built-in standards). REST resource-oriented, lightweight, aam taur par JSON, aur zyada flexible."

**Follow-up / trap:**
- *"Kya microservices SOA ka hi naya naam hai?"* → Poori tarah nahi. Philosophy overlap karti hai, par microservices fine-grained, independently deployable, decentralized data aur governance par zor dete hain.

**Design mein kaise bring karein:**
> "Agar bahut saare legacy systems jodne hain to integration layer (ESB ya API gateway) consider karunga, par business logic us layer mein nahi daalunga."

## 11. Quick Revision

- **SOA** = enterprise-wide **reusable services** + aksar **ESB** + SOAP/XML.
- **Microservices** = fine-grained, independent, **database per service**, dumb pipes.
- ESB ki kamzori: **bottleneck/SPOF**.
- SOA ab mainly **legacy/enterprise integration** mein.

---
---

# 2.5 Client-Server Architecture (Recap + naya angle)

> **Poora note Part 1A (Topic 2) mein hai.** Yahan sirf wo naya angle jo Section 2 ke architecture styles ke saath fit hota hai.

**Ek-line recap:** Client request karta hai, server response deta hai. Ye **roles** hain, machine types nahi. (Server = single point of failure aur bottleneck, jiska jawab load balancing + replication hai.)

## Naya angle: Client-Server ek "base pattern" hai, baaki styles uske upar bante hain

```
 1-tier:    [Client + Logic + Data ek hi jagah]            (desktop app, purana)
 2-tier:    [Client+Logic] ◄──► [Database]                 (client seedha DB se)
 3-tier:    [Client] ◄──► [App Server] ◄──► [Database]     (industry standard, note 2.6)
 N-tier:    [Client] ◄► [LB] ◄► [Web] ◄► [App] ◄► [Cache] ◄► [DB] ...
```

| Style | Client-Server se kaise judta hai |
|---|---|
| Three-Tier/Layered | Server side ko aur tiers/layers mein todna |
| Microservices | Ek server ki jagah kai chhote servers, aur wo ek doosre ke clients bhi hain |
| Event-Driven | Client-server request/response ke saath events ka async layer |
| Serverless | Server ki jagah functions, par client-server logic wahi |

**Yaad rakho:** Is roadmap ka har system, chahe kitna bhi complex ho, aakhir mein "clients → kai servers" hi hai. Bas beech mein aur boxes (LB, cache, queue, DB) lagte hain.

**Interview mein kaise use karein:** "Basic model client-server hai. Main server side ko tiers mein todunga aur zarurat ke hisaab se services aur async components jodunga." (Q&A aur trap questions Part 1A, Topic 2 mein hain.)

---
---

# 2.6 Three-Tier & Layered Architecture

> Ye do closely related topics hain, isliye **ek grouped note**. Sabse zaroori baat: **Tier aur Layer alag cheezein hain.**

## 1. Ye kya hai? (Simple definition)

- **Layered Architecture:** Ek hi application ke **code ko logical layers** mein baantna (jaise Controller → Service → Repository). Har layer ka ek kaam, aur wo sirf apne neeche wali layer par depend karti hai.
- **Three-Tier Architecture:** Application ko **3 physical/deployment tiers** mein baantna: **Presentation** (UI), **Application/Logic**, aur **Data** (database). Har tier alag machines/processes par chal sakta hai.

**Yaad rakhne ka tareeka:** **Layer = code ka organization (logical). Tier = deployment/machines ka organization (physical).**

## 2. Real-life analogy

**Bank ki branch:**
- **Presentation tier:** Counter par baithe staff aur token machine (customer yahin se interact karta hai).
- **Logic tier:** Back-office jo rules check karta hai (loan eligible? limit kya?).
- **Data tier:** Vault/records room. Customer **seedha vault mein nahi ja sakta**, sirf staff ke through.

Counter wala seedha vault nahi kholta, wo back-office se poochta hai. Isi ko **layering** kehte hain.

## 3. Ye zaroori kyun hai? (Problem it solves)

Sab kuch ek hi jagah mix karoge (UI code mein SQL queries, SQL mein business rules) to:
- Ek chhota change kai jagah tod deta hai.
- Test karna mushkil (UI chalaye bina logic test nahi hota).
- **Security risk:** database seedha client ko expose.
- Scale nahi kar sakte: UI aur logic aur DB ek hi machine par.

Layers/tiers se: **separation of concerns, testability, security, aur independent scaling.**

## 4. Kaise kaam karta hai? (How it works)

### Three-Tier (deployment view)

```
  ┌──────────────┐     ┌───────────────────────┐     ┌──────────────┐
  │ PRESENTATION │     │  APPLICATION / LOGIC  │     │     DATA     │
  │     TIER     │ ──► │         TIER          │ ──► │     TIER     │
  │ Browser/App  │ ◄── │ (stateless app        │ ◄── │ DB (primary  │
  │ + web server │     │  servers, many copies)│     │ + replicas)  │
  └──────────────┘     └───────────────────────┘     └──────────────┘
      Public               Private network              Private network
                      (sirf LB/web tier se reachable)   (sirf app tier se reachable)
```

**Fayde:**
- **Security:** DB internet par exposed nahi. Sirf app tier DB tak pahunchta hai.
- **Independent scaling:** App tier ke 10 servers, DB tier alag tareeke se scale (replicas, sharding).
- **Flexibility:** UI badal do (web → mobile), logic wahi rahega.

### Layered (code view): Controller → Service → Repository

```
 HTTP Request
     │
     ▼
 ┌────────────────────────────────────────────┐
 │ 1. Controller / API layer                   │  Request parse, validation, response banana
 │    (UserController)                         │  (koi business logic nahi)
 └───────────────────┬────────────────────────┘
                     ▼
 ┌────────────────────────────────────────────┐
 │ 2. Service / Business Logic layer           │  Rules, workflows, transactions
 │    (UserService)                            │  ("email unique ho", "limit se zyada nahi")
 └───────────────────┬────────────────────────┘
                     ▼
 ┌────────────────────────────────────────────┐
 │ 3. Repository / Data Access layer           │  DB queries ek hi jagah
 │    (UserRepository)                         │
 └───────────────────┬────────────────────────┘
                     ▼
                 Database
```

**Rules:**
- Har layer **sirf apne neeche** wali layer ko call kare (strict layering).
- **Business logic sirf service layer mein.** Controller patla (thin), repository sirf data access.
- Layers ke beech **DTO/models** pass karo, DB entities ko seedha client tak mat bhejo.
- Upar ki layer neeche ki layer ke **interface** par depend kare, implementation par nahi (**Dependency Inversion**), isse testing aasan hoti hai.

### Strict vs Relaxed layering

| | Strict | Relaxed |
|---|---|---|
| Rule | Sirf immediate neeche wali layer | Neeche ki koi bhi layer |
| Fayda | Clean boundaries | Kam boilerplate |
| Nuksan | Kabhi kabhi pass-through code | Coupling badh sakti hai |

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **N-tier** | 3 se zyada tiers: Web tier, App tier, Cache tier, DB tier, etc. |
| **4-layer (DDD-style)** | Presentation → Application → **Domain** → Infrastructure. Domain layer mein core business rules |
| **Hexagonal / Clean architecture** | Dependencies **andar (domain) ki taraf** point karti hain. DB/UI "plugins" hain. (Naam yaad rakho, detail LLD mein) |
| **MVC** | Model-View-Controller, presentation-side pattern. Layering se related par alag |

### Tier vs Layer

| | **Layer** | **Tier** |
|---|---|---|
| Matlab | Code ka logical organization | Deployment/physical separation |
| Kahan | Ek hi application ke andar | Alag machines/processes/networks |
| Example | Controller, Service, Repository | Browser, App server, DB server |
| Ek tier mein kai layers? | Haan (app tier mein controller+service+repository) | |

## 6. Trade-offs

| Pros | Cons |
|---|---|
| Simple, sab jaante hain | **Sinkhole anti-pattern:** requests layers se guzarti hain par koi layer kuch karti nahi (sirf pass-through) |
| Testing aasan (repository mock karo) | Ek feature ke liye kai layers mein changes |
| Separation of concerns | **Anemic domain model:** logic service mein, objects sirf data, OOP ka fayda kam |
| Tier-wise scaling aur security | Chhoti apps ke liye over-structure |
| | Tiers ke beech network latency |

**Kab:** Lagbhag har enterprise/web app ka default structure. **Kab nahi:** Bahut chhote scripts, ya jahan clean/hexagonal ya event-driven zyada fit ho.

## 7. Real-world usage

- **Spring Boot** (Controller/Service/Repository), **Django**, **Express** (routes/services), **ASP.NET**: layered structure ka standard.
- Zyadatar web apps **three-tier** deploy hoti hain: load balancer + app servers + managed DB (jaise AWS RDS), DB private subnet mein.

## 8. Code

Layered structure ka chhota Python example. **Repository ko interface se jodna** (DIP) aur **service mein business rules** dekho. Testing ke liye fake repository bhi.

```python
from abc import ABC, abstractmethod

# ---------- Repository layer (data access) ----------
class UserRepository(ABC):                      # interface
    @abstractmethod
    def find_by_email(self, email: str): ...
    @abstractmethod
    def save(self, user: dict): ...

class InMemoryUserRepository(UserRepository):   # asli mein ye SQL DB hota
    def __init__(self):
        self._users = {}
    def find_by_email(self, email):
        return self._users.get(email)
    def save(self, user):
        self._users[user["email"]] = user

# ---------- Service layer (business logic) ----------
class UserService:
    def __init__(self, repo: UserRepository):   # DIP: interface par depend, implementation par nahi
        self.repo = repo

    def register(self, name: str, email: str) -> dict:
        if "@" not in email:
            raise ValueError("invalid email")             # business rule
        if self.repo.find_by_email(email):
            raise ValueError("email already registered")  # business rule
        user = {"name": name, "email": email}
        self.repo.save(user)
        return user

# ---------- Controller layer (thin: parse + response) ----------
class UserController:
    def __init__(self, service: UserService):
        self.service = service

    def post_register(self, payload: dict):
        try:
            user = self.service.register(payload.get("name", ""), payload.get("email", ""))
            return 201, user
        except ValueError as e:
            return 400, {"error": str(e)}

# ---------- Wiring (Dependency Injection) ----------
controller = UserController(UserService(InMemoryUserRepository()))
print(controller.post_register({"name": "Aman", "email": "aman@x.com"}))   # (201, {...})
print(controller.post_register({"name": "Aman", "email": "aman@x.com"}))   # (400, email already registered)
print(controller.post_register({"name": "Riya", "email": "riya"}))         # (400, invalid email)
```

**SOLID mapping:**
- **S (Single Responsibility):** Controller = HTTP, Service = rules, Repository = data.
- **D (Dependency Inversion):** Service interface (`UserRepository`) par depend karta hai, concrete DB par nahi. Kal SQL repository laga do, service nahi badlegi.

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| Controller mein business logic aur SQL | Thin controller, logic service mein, SQL repository mein |
| "Layer aur tier same hain" | Layer = logical, Tier = physical |
| DB ko public internet par expose karna | Private subnet, sirf app tier se access |
| Entities ko seedha API response mein bhejna | DTOs use karo (internal fields leak na hon) |
| Har chhoti cheez ke liye 6 layers | Over-engineering. Zaroorat jitni layers |
| Upar ki layer neeche ki concrete class par depend | Interface par depend karo |

## 10. Interview Corner

**Q1. Three-tier architecture kya hai?**
> "Application ko Presentation, Application/Logic aur Data tiers mein baantna, jo alag machines ya networks par chal sakte hain. Isse security (DB exposed nahi), independent scaling aur flexibility milti hai."

**Q2. Layer aur tier mein difference?**
> "Layer code ka logical organization hai (controller, service, repository), tier deployment ka physical separation hai (browser, app server, DB server). Ek tier ke andar kai layers ho sakti hain."

**Q3. Controller, Service, Repository ke kaam?**
> "Controller request parse karke validation aur response sambhalta hai. Service business logic aur transactions rakhti hai. Repository database access ko encapsulate karta hai."

**Q4. Business logic controller mein kyun nahi?**
> "Controller HTTP se tightly coupled hota hai, to logic reuse aur test karna mushkil ho jaata hai. Service mein rakhne se wahi logic API, batch job ya CLI sabse reuse hota hai aur HTTP ke bina test hota hai."

**Q5. DB ko public kyun nahi rakhte?**
> "Security. DB private network mein rakhte hain aur sirf app tier ko access dete hain, taaki attack surface kam ho aur access control app layer se ho."

**Q6. Three-tier mein har tier ko scale kaise karoge?**
> "Web/App tier ko stateless rakhke load balancer ke peeche horizontal scale. Data tier ko read replicas, caching, aur zarurat par sharding se."

**Q7. Layered architecture ki kamzoriyan?**
> "Sinkhole anti-pattern (pass-through layers), anemic domain model, ek feature ke liye kai layers mein changes, aur chhoti apps ke liye over-structure."

**Follow-up / trap:**
- *"Strict layering mein controller seedha repository call kar sakta hai?"* → Strict mein nahi, relaxed mein haan. Par simple CRUD mein pass-through service bekaar lagti hai, to trade-off hai. Business logic aate hi service layer zaroori.
- *"Layered architecture aur microservices mein relation?"* → Har microservice ke andar bhi aksar layered (controller-service-repository) structure hota hai. Layering ek service ke andar ka organization hai, microservices services ke beech ka.

**Design mein kaise bring karein:**
> "Mera deployment three-tier hoga: public LB, stateless app tier private subnet mein, aur database private subnet mein replication ke saath. Code layered rakhunga taaki business logic testable aur reusable rahe."

## 11. Quick Revision

- **Layer = code (logical)**, **Tier = deployment (physical)**.
- Three-tier: **Presentation → Application → Data**. DB private rakho.
- Layers: **Controller (thin) → Service (business logic) → Repository (data)**.
- Dependencies neeche ki taraf, **interfaces par depend** (DIP).
- Anti-patterns: **sinkhole**, anemic domain, fat controller.
- Har tier alag scale hota hai (app: horizontal, DB: replicas/sharding).

---
---

# 2.7 Event-Driven Architecture (EDA)

> **Event-Driven Architecture ka full note yahin hai.** Section 9 mein sirf broker-level details aayenge (Kafka, RabbitMQ, delivery guarantees, Event Sourcing). Section 12 mein Saga aur CQRS. Is note ka reference hoga.

## 1. Ye kya hai? (Simple definition)

**Event-Driven Architecture** mein components ek doosre ko **seedha call nahi karte**. Jab kuch hota hai, to ek component **event** (ek tathya: "ye ho gaya") publish karta hai, aur **jinhe interest hai wo us event par react** karte hain. Publisher ko pata nahi hota ki kaun sun raha hai.

## 2. Real-life analogy

**WhatsApp group ka announcement / YouTube ka notification bell:**
- Channel ne naya video upload kiya (**event: VideoUploaded**).
- Channel ko nahi pata kaun-kaun subscribe hai. Wo kisi ko call nahi karta.
- Subscribers ko notification milta hai (**consumers react karte hain**). Koi video dekhta hai, koi like karta hai, koi ignore.
- Naya subscriber aaya to channel ko kuch badalna nahi padta.

## 3. Ye zaroori kyun hai? (Problem it solves)

**Swiggy-jaisa order flow, bina events ke (synchronous chain):**

```
Order Service ──► Payment ──► Inventory ──► Notification ──► Rewards ──► Analytics
   (ek ke baad ek, sab ka wait)
```

Problems:
- **Tight coupling:** Order service ko har service ka address aur API pata hona chahiye.
- **Naya feature = Order service badlo:** "loyalty points" jodna ho to Order service ka code badlo aur deploy karo.
- **Slow:** Total time = sab services ka time jod.
- **Failure cascade:** Notification service slow/down hui to **order hi fail** ho jaayega.

**Events ke saath:**

```
Order Service ──► publish "OrderPlaced" ──► [Broker] ──┬──► Payment
   (kaam khatam, aage badho)                           ├──► Inventory
                                                        ├──► Notification
                                                        ├──► Rewards   (naya consumer, Order service ko kuch nahi badla)
                                                        └──► Analytics
```

EDA deta hai: **loose coupling, async processing, resilience, aur aasan extensibility.**

## 4. Kaise kaam karta hai? (How it works)

### Teen main parts

| Part | Role | Example |
|---|---|---|
| **Producer / Publisher** | Event banata aur publish karta hai | Order Service |
| **Broker / Event channel** | Events ko receive karke consumers tak pahunchata aur beech mein **buffer** rakhta hai | Kafka, RabbitMQ, AWS SNS+SQS |
| **Consumer / Subscriber** | Event sunke apna kaam karta hai | Payment, Notification, Analytics |

```
 Producer ──► [ Broker: topic "orders" ] ──► Consumer A
                       │                 └─► Consumer B
                       │                 └─► Consumer C
              (events store/queue hote hain,
               consumer down ho to baad mein process)
```

### Event vs Command vs Message (confusion door karo)

| | **Event** | **Command** |
|---|---|---|
| Matlab | **Jo ho chuka** (fact), past tense | **Kuch karo** (request/instruction), imperative |
| Naam | `OrderPlaced`, `PaymentCompleted` | `ProcessPayment`, `SendEmail` |
| Receiver | Zero, ek ya kai (publisher ko pata nahi) | Ek specific handler |
| Reject kar sakta? | Nahi, jo hua so hua | Haan, handler mana kar sakta hai |
| Coupling | **Loose** | Zyada (sender jaanta hai kisko bhejna) |

**Message** ek generic shabd hai jo dono ko cover karta hai.

### Event kaisa dikhta hai

```json
{
  "event_id": "evt_7f3a9c",
  "event_type": "OrderPlaced",
  "event_version": 1,
  "occurred_at": "2026-12-21T10:15:32Z",
  "data": {
    "order_id": "ord_9981",
    "user_id": "u_42",
    "amount": 540,
    "items": [{"id": 7, "qty": 2}]
  }
}
```

**Event design tips:** unique `event_id` (idempotency ke liye), `event_type` past tense mein, `version` (schema badle to), timestamp.

### Event payload ke 2 style (EDA ka important concept)

| Style | Event mein kya | Fayda | Nuksan |
|---|---|---|---|
| **Event Notification** | Sirf "kuch hua" + ID (`order_id`) | Chhota event | Consumer ko details ke liye producer ko API call karni padti hai (coupling wapas) |
| **Event-Carried State Transfer** | Zaroori saara data event mein hi | Consumer independent, koi callback nahi | Bada event, data duplication, schema management |

### Do tarah ki coordination: Choreography vs Orchestration

```
CHOREOGRAPHY (har service events sunke khud react kare, koi boss nahi)
 Order ─OrderPlaced─► Payment ─PaymentDone─► Inventory ─Reserved─► Shipping
 
ORCHESTRATION (ek central orchestrator step by step bata-ta hai)
              ┌─────────────┐
              │ Orchestrator │──► "Payment karo" ──► Payment
              │ (Order Saga) │──► "Stock reserve karo" ──► Inventory
              └─────────────┘──► "Ship karo" ──► Shipping
```

| | **Choreography** | **Orchestration** |
|---|---|---|
| Control | Decentralized | Central coordinator |
| Coupling | Loose | Orchestrator sab jaanta hai |
| Flow samajhna | **Mushkil** (flow kai services mein bikhra) | Aasan (ek jagah dikhta hai) |
| Debugging | Mushkil | Aasan |
| Fit | Simple, kam steps | Complex workflows (Saga, Section 12) |

### EDA ke important patterns (map)

| Pattern | Ek-line | Kahan detail |
|---|---|---|
| **Pub/Sub** | Ek event, kai subscribers | Section 9 |
| **Event Sourcing** | State ko events ke sequence ke roop mein store karna | Section 9 (full) |
| **CQRS** | Read aur write models alag, aksar events se sync | Section 12 (full) |
| **Saga** | Distributed transaction events ke zariye | Section 12 (full) |
| **Outbox** | DB aur event publish ko reliably jodna | Section 13 |

### EDA ki asli challenges

| Challenge | Kyun | Kaise handle |
|---|---|---|
| **Eventual consistency** | Producer ne kaam kiya par consumers baad mein process karenge | UI ko is hisaab se design karo ("order placed, processing") |
| **Duplicate events** | Broker aksar at-least-once deliver karta hai | **Idempotent consumers** (processed event_id track karo) |
| **Ordering** | Kai partitions/consumers mein order bigad sakta hai | Same key ke events same partition mein (Kafka), ordering ki zaroorat ho to |
| **Debugging/tracing** | Koi single call stack nahi | Correlation ID, distributed tracing (Section 15) |
| **Schema evolution** | Event ka format badalna, purane consumers toot sakte hain | Versioning, backward-compatible changes |
| **Dual-write problem** | DB mein save kiya par event publish fail (ya ulta) | **Outbox pattern** (Section 13) |
| **"Event spaghetti"** | Kon kise trigger karta hai, samajhna mushkil | Documentation, event catalog, tracing |
| **Poison messages** | Ek kharab event baar-baar fail | Retry limits, Dead Letter Queue (Section 9) |

## 5. Types / Variants / Key concepts

(Upar "Do tarah ki coordination", "Event payload style" aur patterns table mein cover.)

**Broker topology vs Mediator topology:** Broker topology = choreography (events + broker, koi central controller nahi). Mediator topology = orchestration (central mediator).

## 6. Trade-offs

| Pros | Cons |
|---|---|
| **Loose coupling** (producer consumers ko nahi jaanta) | **Eventual consistency** |
| **Extensible:** naya consumer jodo, producer nahi badlega | Debugging aur tracing mushkil |
| **Resilient:** consumer down ho to broker buffer karta hai | Duplicates, ordering ki zimmedari |
| **Scalable:** consumers independently scale | Broker operate karne ki complexity |
| **Async:** producer ko wait nahi | Flow samajhna mushkil (spaghetti) |
| Audit/replay ke liye events useful | Event schema governance |

**Kab use karein:**
- Ek action par **kai independent reactions** (order → payment, notification, analytics).
- High-throughput data pipelines (logs, clickstream, IoT).
- Services ko decouple karna, ya alag teams ke systems integrate karna.
- Audit trail ya replay chahiye.

**Kab NAHI:**
- Simple CRUD jahan seedha request-response kaafi hai.
- Jahan **turant, strongly consistent** jawab chahiye (jaise "balance abhi kitna hai").
- Chhoti team jo broker operate karne ki cost nahi utha sakti.

## 7. Real-world usage

- **LinkedIn** ne Kafka ko apne activity streams aur data pipelines ke liye banaya, aur baad mein open-source kiya (publicly documented). Kafka aaj event streaming ka standard hai.
- **Netflix, Uber** jaisi companies bade scale par events/streaming platforms use karti hain (publicly bataya gaya).
- E-commerce aur food delivery jaise domains mein order lifecycle events ke through natural fit hai (yahan example illustrative hai, kisi company ka internal design claim nahi).
- Cloud mein: **AWS SNS/SQS/EventBridge, Google Pub/Sub, Azure Event Grid** managed event services hain.

## 8. Code

Ek **in-process event bus** (idea samajhne ke liye). Asli systems mein ye role Kafka/RabbitMQ ka hota hai (Section 9).

```python
from collections import defaultdict

class EventBus:
    def __init__(self):
        self._subscribers = defaultdict(list)

    def subscribe(self, event_type: str, handler):
        self._subscribers[event_type].append(handler)

    def publish(self, event_type: str, data: dict):
        for handler in self._subscribers[event_type]:
            handler(data)            # asli broker mein ye async/alag process mein hota

bus = EventBus()

# ----- Consumers (har ek apna kaam karta hai, ek doosre ko nahi jaanta) -----
def send_notification(event):
    print(f"[Notification] Order {event['order_id']} confirm, SMS bhejo")

def update_inventory(event):
    print(f"[Inventory]    Stock kam karo: {event['items']}")

def add_reward_points(event):          # NAYA consumer, producer ko chhue bina add hua
    print(f"[Rewards]      {event['user_id']} ko {event['amount'] // 10} points")

bus.subscribe("OrderPlaced", send_notification)
bus.subscribe("OrderPlaced", update_inventory)
bus.subscribe("OrderPlaced", add_reward_points)

# ----- Producer -----
def place_order(user_id, amount, items):
    order_id = "ord_9981"
    # ... order DB mein save ...
    bus.publish("OrderPlaced", {"order_id": order_id, "user_id": user_id,
                                "amount": amount, "items": items})
    return order_id          # producer ko consumers ka wait nahi (asli broker mein)

place_order("u_42", 540, [{"id": 7, "qty": 2}])
```

**Idempotent consumer (duplicate events se bachna):**

```python
processed_ids = set()        # asli mein: DB/Redis mein

def handle_payment_event(event):
    if event["event_id"] in processed_ids:
        print("Duplicate event, ignore:", event["event_id"])
        return
    # ... payment ka asli kaam ...
    processed_ids.add(event["event_id"])
    print("Processed:", event["event_id"])

e = {"event_id": "evt_1", "type": "PaymentRequested"}
handle_payment_event(e)      # Processed
handle_payment_event(e)      # Duplicate, ignore (broker ne dobara bheja tab bhi safe)
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "EDA = Kafka" | Kafka ek tool hai. EDA ek architecture style hai (RabbitMQ, SNS/SQS bhi) |
| "Events se sab kuch async aur fast ho jaata hai" | End-to-end completion mein delay ho sakta hai. Producer fast hota hai, kaam baad mein |
| Event aur command ko mix karna | Event = jo hua (past), command = kuch karo |
| Consumer ko idempotent na banana | Duplicates aate hain. Idempotency zaroori |
| DB save aur event publish alag-alag (dual write) | Ek fail hua to inconsistency. **Outbox pattern** |
| Har cheez event se (even request-response jaisi) | Jahan turant jawab chahiye wahan sync better |
| Event schema ko bina version ke badalna | Consumers toot jaayenge |

## 10. Interview Corner

**Q1. Event-driven architecture kya hai?**
> "Components events (kuch ho chuka) publish karke aur sunke communicate karte hain, seedha ek doosre ko call nahi karte. Producer ko consumers ka pata nahi hota, jisse loose coupling, async processing aur aasan extensibility milti hai."

**Q2. Event aur command mein difference?**
> "Event past tense mein ek tathya hai ('OrderPlaced'), jo kai consumers sun sakte hain aur reject nahi hota. Command ek specific handler ko kaam karne ka request hai ('ProcessPayment'), jo reject ya fail ho sakta hai."

**Q3. Choreography aur orchestration mein difference?**
> "Choreography mein koi central controller nahi, har service events sunke apna kaam karti hai, loosely coupled par flow samajhna mushkil. Orchestration mein ek central orchestrator steps control karta hai, flow dikhta hai aur debug aasan hai par coupling zyada. Complex workflows mein orchestration, simple flows mein choreography."

**Q4. EDA ke fayde aur nuksan?**
> "Fayde: loose coupling, extensibility, resilience (broker buffer), scalability. Nuksan: eventual consistency, debugging aur tracing mushkil, duplicates aur ordering handle karna, schema evolution, aur broker ki operational complexity."

**Q5. Duplicate events kaise handle karoge?**
> "Consumer ko idempotent banata hoon. Har event ka unique ID hota hai, aur processed IDs track karta hoon ya operation ko naturally idempotent rakhta hoon (jaise upsert), taaki same event dobara aane par side effect na ho."

**Q6. Event ordering kaise maintain karoge?**
> "Global ordering mehngi hai. Zaroorat sirf ek entity ke events ke order ki hoti hai, to same key (jaise order_id) ke events ko same partition mein bhejta hoon jahan order preserved rehta hai. (Kafka detail Section 9.)"

**Q7. DB mein save karke event publish karna hai, agar beech mein crash ho jaaye to?**
> "Ye dual-write problem hai. Outbox pattern use karta hoon: event ko usi DB transaction mein ek outbox table mein likhta hoon, aur alag process us table se reliably broker ko publish karta hai. (Section 13.)"

**Q8. Kab request-response aur kab events?**
> "Jab turant jawab aur strong consistency chahiye (balance check, login) to request-response. Jab ek action ke kai independent reactions hon, decoupling ya buffering chahiye, to events."

**Follow-up / trap:**
- *"EDA mein user ko 'order confirmed' kab bologe, jab payment asynchronous hai?"* → UX design: pehle 'order received/processing' dikhao, final status event se update (push/polling). Ya critical step (payment) ko sync rakho aur baaki ko async.
- *"Events se coupling poori khatam ho jaati hai?"* → Nahi. Event schema ek contract hai, to schema level ki coupling rehti hai. Time/location coupling kam hoti hai.
- *"Broker down ho jaaye to?"* → Broker ko replicated/highly-available rakhte hain. Producer ke paas outbox ya retry hota hai. (Section 9, 11.)

**Design mein kaise bring karein:**
> "Order place hone ke baad notification, inventory, analytics jaisi independent cheezein main events se karunga taaki order service decoupled aur fast rahe. Payment jaise critical step ko sync rakhunga ya Saga se manage karunga. Consumers idempotent honge aur DB-event consistency ke liye outbox use karunga."

## 11. Quick Revision

- **EDA** = components **events publish/subscribe** karte hain, seedha call nahi.
- **Event = jo hua (past tense)**, Command = kuch karo.
- Parts: **Producer → Broker → Consumers**.
- **Choreography** (decentralized) vs **Orchestration** (central).
- Challenges: **eventual consistency, duplicates (idempotency), ordering, tracing, schema versioning, dual-write (Outbox)**.
- Sahi jagah: ek action ke kai independent reactions; galat jagah: simple sync CRUD.

---
---

# 2.8 Serverless Architecture

## 1. Ye kya hai? (Simple definition)

**Serverless** mein tum sirf **code (functions)** likhte ho, aur cloud provider use **chalane, scale karne aur manage karne** ka kaam karta hai. Tumhe servers provision, patch ya capacity plan nahi karne padte. Tum **sirf jitna use kiya utna** pay karte ho.

**Dhyan do:** "Serverless" ka matlab ye nahi ki servers nahi hain. Servers hain, par **tumhe unhe manage nahi karna**.

## 2. Real-life analogy

**Apni gaadi vs Ola/Uber:**
- **Apni gaadi (server):** EMI, petrol, insurance, parking, service sab tumhari zimmedari. Gaadi khadi rahe tab bhi kharcha.
- **Ola/Uber (serverless):** Jab zaroorat ho tab bulao, **sirf ride ka paisa** do. Maintenance aur parking ki tension nahi.
- **Par:** Roz 10 ghante chalana ho to Ola mehnga padega (**steady load par serverless mehnga**). Aur cab bulane par **kuch minute wait** (**cold start**).

## 3. Ye zaroori kyun hai? (Problem it solves)

Traditional servers ke saath:
- **Capacity planning:** Kitne servers chahiye? Kam rakhe to crash, zyada rakhe to paisa barbaad.
- **Idle cost:** Raat ko koi user nahi, par servers chal rahe hain aur bill aa raha hai.
- **Ops ka kaam:** OS patching, scaling rules, monitoring setup.
- **Spiky traffic:** Achanak 100x traffic aaye to scale hone mein time.

Serverless deta hai: **auto-scaling (zero se hazaron tak), pay-per-use, aur kam ops.**

## 4. Kaise kaam karta hai? (How it works)

### Function-as-a-Service (FaaS) flow

```
 Trigger (event)                 Cloud Platform                    Tumhara Function
 ─────────────────             ───────────────────              ───────────────────
 HTTP request (API Gateway)  ┐
 File upload (S3)            │   1. Event aaya
 Queue message (SQS)         ├──►2. Execution environment      ──► 3. Function chala
 Schedule (cron)             │      available? (warm)               4. Result return
 DB change (stream)          ┘      nahi? naya banao (COLD START)
                                  5. Zyada events? Aur copies chalao (auto-scale)
                                  6. Koi event nahi? Zero tak scale down
```

**Example: image resize**

```
 User upload ──► S3 bucket ──(event)──► Lambda: thumbnail banao ──► S3 (thumbnails)
                                                │
                                                └──► DynamoDB (metadata save)
```

Na koi server manage, na idle cost. Jab upload aaye tabhi function chalta hai.

### Cold start vs Warm start

| | **Cold start** | **Warm start** |
|---|---|---|
| Kab | Naya execution environment banana pade (pehli request, ya traffic badhne par naye instances) | Pehle se bana environment reuse |
| Kya hota hai | Environment banao → runtime start → tumhara code load → init code chalao | Seedha handler chalao |
| Latency | **Extra delay** (kuch sau ms se kuch seconds, language/package size par depend) | Kam |

**Cold start kam karne ke tareeke:** chhota package, halka runtime (Go/Node/Python aam taur par Java se jaldi start hote hain), **provisioned concurrency** (kuch instances pehle se garam rakhna, extra cost), initialization code ko optimize karna (heavy imports kam).

### Statelessness (zaroori rule)

Function ke **execution environments temporary** hain. Wo reuse ho sakte hain, par **guarantee nahi**. To:
- Kuch bhi important **memory ya local disk mein mat rakho** (agle invocation mein na mile).
- State **external services** mein: DB, S3, Redis. (Note 2.10 dekho.)
- Ek environment aam taur par ek time par ek hi request handle karta hai (AWS Lambda mein), concurrency ke liye alag-alag environments chalte hain.

### Serverless ke flavors

| Type | Matlab | Example |
|---|---|---|
| **FaaS** | Tumhara code functions ki tarah | AWS Lambda, Google Cloud Functions, Azure Functions |
| **BaaS (Backend-as-a-Service)** | Ready-made managed backend services | Firebase, S3, DynamoDB, Cognito/Auth0 (auth) |
| **Serverless containers** | Container image do, platform scale kare, server manage nahi | Google Cloud Run, AWS Fargate |
| **Serverless databases** | Capacity auto-adjust, use ke hisaab se bill | DynamoDB on-demand, Aurora Serverless |

### Limits (AWS Lambda ke approx, **current docs se verify karo**, ye badalte rehte hain)

| Limit | Approx |
|---|---|
| Max execution time | ~15 minute |
| Memory | 128 MB se ~10 GB tak (CPU memory ke saath badhti hai) |
| Local `/tmp` storage | Default chhota (~512 MB), configurable zyada |
| Concurrency | Account-level default limit hoti hai (increase request kar sakte ho) |

**Yaad rakho:** Serverless **lambe-chalne wale** ya **bahut heavy** jobs ke liye nahi hai.

## 5. Types / Variants / Key concepts

- **Event sources:** HTTP, storage events, queues, schedules, streams.
- **Provisioned concurrency:** Pehle se warm instances (cold start kam, cost zyada).
- **Function chaining:** Ek function doosre ko call kare. (Zyada chain = "Lambda pinball" anti-pattern: debugging, latency aur cost ka bura mix.)
- **Orchestration:** Step Functions jaise tools workflows ke liye.
- **Edge functions:** CDN edge par chalne wale functions (Cloudflare Workers, Lambda@Edge): user ke bahut paas.

## 6. Trade-offs

| Pros | Cons |
|---|---|
| **Zero server management** | **Cold starts** (latency spikes) |
| **Auto-scaling** zero se bade scale tak | **Vendor lock-in** (provider-specific triggers, tooling) |
| **Pay-per-use**, idle cost nahi | **Steady high traffic par mehnga** (containers/VMs sasti) |
| Spiky/unpredictable traffic ke liye best | **Time/memory limits**, long jobs nahi |
| Fast shuruat, kam ops | **Debugging/local testing** mushkil |
| Event-driven glue ke liye natural | **Stateless**, state external rakhni padti hai |
| | Database connections: har function instance apna connection khole to DB overwhelm ho sakta hai (**connection pooling/proxy** chahiye, jaise RDS Proxy) |

**Cost ka intuition:** Bill roughly **(requests ki sankhya) + (execution time × memory)** se banta hai. Kam ya spiky traffic par bahut sasta. Par jab traffic 24x7 high aur predictable ho, to reserved servers/containers aksar sasti padti hain. **Break-even traffic par decide hota hai**, isliye estimate karke dekho.

**Kab use karein:**
- Webhooks, cron/scheduled jobs, file/image/video processing triggers.
- Spiky ya unpredictable API traffic, prototypes/MVPs.
- Event-driven "glue" (queue consumer, notifications).
- Chhote backends jahan ops team nahi hai.

**Kab NAHI:**
- Lambe-chalne ya heavy compute jobs (video transcode ghanton ka, ML training).
- Steady high throughput jahan cost zyada padegi.
- Ultra-low, consistent latency (cold starts).
- Long-lived connections / heavy in-memory state (game servers, WebSocket-heavy systems).
- Jahan vendor lock-in ya portability bahut important hai.

## 7. Real-world usage

- Bahut saari companies Lambda/Cloud Functions ko **event processing, scheduled jobs, webhooks aur APIs** ke liye use karti hain. Cloud providers ke published case studies mein media processing, IoT aur backend APIs milte hain (main kisi company ka specific internal claim nahi kar raha).
- **Balance:** Amazon Prime Video ka ek component (note 2.3) serverless orchestration se single process mein gaya kyunki us workload par cost aur scale ke hisaab se wo behtar tha. Matlab serverless har workload ke liye nahi.

## 8. Code

**AWS Lambda ka handler (Python), API Gateway se HTTP request:**

```python
import json
import os

# ---- Init code: COLD START par ek baar chalta hai, warm invocations mein reuse hota hai ----
# DB/SDK clients yahan banao, handler ke andar nahi (har request par naya connection na bane)
TABLE_NAME = os.environ.get("TABLE_NAME", "users")

def lambda_handler(event, context):
    # API Gateway (HTTP) event se query param
    params = event.get("queryStringParameters") or {}
    name = params.get("name", "dost")

    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({"message": f"Namaste {name}"}),
    }
```

**S3 upload trigger wala handler:**

```python
def lambda_handler(event, context):
    for record in event["Records"]:
        bucket = record["s3"]["bucket"]["name"]
        key = record["s3"]["object"]["key"]
        print(f"Nayi file aayi: s3://{bucket}/{key}")
        # yahan thumbnail banao, metadata DB mein save karo ...
    return {"processed": len(event["Records"])}
```

**Local par test (function ko seedha call karke):**

```python
fake_event = {"queryStringParameters": {"name": "Aman"}}
print(lambda_handler(fake_event, None))
# {'statusCode': 200, ..., 'body': '{"message": "Namaste Aman"}'}
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "Serverless = servers hi nahi" | Servers hain, bas tum manage nahi karte |
| "Serverless hamesha sasta" | Steady high traffic par aksar mehnga. Estimate karo |
| "Cold start koi problem nahi" | Latency-sensitive paths par asar. Mitigation plan rakho |
| Function mein state memory mein rakhna | Environment reuse ki guarantee nahi. External store |
| Har function har baar naya DB connection khole | Connection exhaustion. Pooling/proxy, aur clients init code mein |
| Lambdas ki lambi chain | Debugging, latency, cost ka bura mix. Orchestration ya single service consider karo |
| "Portable hai, kahin bhi chalega" | Triggers aur tooling provider-specific, lock-in |
| Long job ko Lambda mein daalna | Time limit. Containers/batch jobs |

## 10. Interview Corner

**Q1. Serverless kya hai?**
> "Execution model jisme developer sirf code deta hai aur cloud provider infrastructure, scaling aur availability sambhalta hai. Billing use ke hisaab se hoti hai. Servers hote hain par abstracted hain."

**Q2. FaaS aur BaaS mein difference?**
> "FaaS mein tumhara custom code functions ke roop mein event par chalta hai (Lambda). BaaS mein ready-made managed backend services use karte ho jaise authentication, database ya storage (Firebase, S3, Cognito) bina khud banaye."

**Q3. Cold start kya hai aur kaise kam karoge?**
> "Naya execution environment banane aur code load karne ka extra latency. Kam karne ke liye provisioned concurrency, chhota deployment package, halka runtime, init code optimize karna, aur latency-critical path ko warm rakhna."

**Q4. Serverless ke limitations?**
> "Cold starts, execution time aur memory limits, vendor lock-in, debugging aur local testing ki mushkil, stateless hona, aur steady high traffic par cost zyada ho sakti hai. DB connection management bhi issue ban sakta hai."

**Q5. Serverless vs containers (Kubernetes/ECS)?**
> "Serverless mein zero ops aur auto-scale to zero, par limits aur lock-in. Containers mein zyada control, long-running processes aur predictable cost steady load par, par cluster aur ops ki zimmedari. Spiky, event-driven workloads ke liye serverless, steady aur complex services ke liye containers."

**Q6. Serverless mein state kaise manage karte hain?**
> "Functions stateless hote hain, to state external stores mein: databases (DynamoDB), cache (Redis), object storage (S3). Environment ke andar ka memory ya /tmp sirf temporary cache ki tarah, correctness ke liye nahi."

**Q7. Serverless scale kaise hota hai?**
> "Platform har concurrent event ke liye alag execution environment spin up karta hai, aur traffic gir jaaye to scale down (zero tak). Concurrency limits hoti hain, jo account/function level par set aur increase ki ja sakti hain."

**Q8. Kab serverless nahi use karoge?**
> "Lambe chalne wale ya heavy compute jobs, steady high traffic jahan cost zyada hogi, ultra-low consistent latency, long-lived connections, ya jab portability bahut zaroori ho."

**Follow-up / trap:**
- *"Lambda se RDS (relational DB) use karoge to kya problem?"* → Har concurrent Lambda instance apna DB connection kholta hai, to scale par DB ke max connections khatam ho sakte hain. Solution: connection pooling proxy (jaise RDS Proxy), ya DynamoDB jaise serverless-friendly DB.
- *"Serverless mein 'noisy' traffic ka bill kaise control?"* → Concurrency limits, throttling, budgets aur alerts.
- *"Kya serverless mein microservices hote hain?"* → Haan, ek service kai functions se ban sakti hai. Dono orthogonal concepts hain (architecture style vs execution model).

**Design mein kaise bring karein:**
> "Image processing ya notification jaise event-triggered, spiky kaam ke liye main serverless functions use karunga. Core steady-traffic APIs containers par rakhunga, aur cost break-even estimate karunga."

## 11. Quick Revision

- **Serverless** = code do, provider run/scale kare, **pay-per-use**. Servers hote hain, tum manage nahi karte.
- **FaaS** (Lambda), **BaaS** (Firebase/S3), serverless containers (Cloud Run/Fargate).
- **Cold start** = latency spike; fix: provisioned concurrency, chhota package.
- **Stateless**, state external. DB connections ka dhyan (RDS Proxy).
- Best: **spiky/event-driven**. Bura: **long jobs, steady high traffic, ultra-low latency**.
- Vendor lock-in aur debugging trade-offs.

---
---

# 2.9 Distributed Systems Basics

> **Yahan sirf intuition aur bada picture.** CAP, consistency models, Raft/Paxos, quorum, sharding jaisi theory Section 8 mein aayegi. Pehle "kya galat ho sakta hai" samjho.

## 1. Ye kya hai? (Simple definition)

**Distributed system** kai **independent computers (nodes)** ka collection hai jo **network** par ek doosre se baat karke ek **single system** ki tarah kaam karte hain. User ko lagta hai ek hi service hai, par peeche kai machines (kabhi kai data centers) kaam kar rahi hain.

## 2. Real-life analogy

**Ek bank ki kai branches, par account ek hi:**
- Bhopal branch mein paise nikale, to Mumbai branch ko bhi pata hona chahiye.
- Branches **phone lines** (network) se baat karti hain. Line kharab ho sakti hai, slow ho sakti hai.
- Har branch ki **apni ghadi** hai, sabki ghadiyan exactly same nahi.
- Ek branch band ho jaaye, baaki chalti rehni chahiye.

Yahi poori distributed systems ki kahani hai: **kai jagah kaam, network se coordination, aur kuch na kuch hamesha fail.**

## 3. Ye zaroori kyun hai? (Problem it solves)

Ek akeli machine ki limits hain:

| Problem (single machine) | Distributed system ka jawab |
|---|---|
| **Capacity limit:** CPU/RAM/disk ki limit hoti hai | **Scale out:** kai machines |
| **Single point of failure:** machine mari to sab band | **Redundancy/replication:** ek mari to doosri |
| **Latency:** US ka user Mumbai server se door | **Geo-distribution:** user ke paas servers |
| **Cost:** bahut badi machine bahut mehngi | Kai sasti commodity machines |

Aaj ka koi bhi large-scale system (Google, Netflix, UPI) distributed hai.

## 4. Kaise kaam karta hai? (How it works)

### Pehle intuition: "2 servers, 1 network failure" (CAP ki neev, Section 8 mein detail)

```
        Network OK                              Network FAIL (partition)
 ┌───────────┐   ┌───────────┐              ┌───────────┐ ✂ ┌───────────┐
 │ Server A  │◄─►│ Server B  │              │ Server A  │   │ Server B  │
 │ bal=1000  │   │ bal=1000  │              │ bal=1000  │   │ bal=1000  │
 └───────────┘   └───────────┘              └───────────┘   └───────────┘
   Withdraw 800 → A, B dono update                ▲                 ▲
                                            User1: withdraw 800  User2: withdraw 800
                                            (same account, dono servers alag alag)
```

Ab server A aur B ek doosre se baat **nahi kar sakte**. Dono ko request aa gayi: "800 nikaalo." Kya karein?

| Option | Kya hoga | Naam |
|---|---|---|
| **Dono ko mana kar do** ("abhi service available nahi") | Data sahi rahega, par service **unavailable** | **Consistency choose kiya** |
| **Dono ko allow karo** | Service chalti rahi, par **balance -600** ho sakta hai (data inconsistent) | **Availability choose kiya** |

**Network partition mein dono nahi mil sakte.** Ye hi **CAP theorem** ka dil hai (Section 8). Abhi bas ye samjho: **distributed systems mein har cheez ek trade-off hai.**

### Distributed systems ki asli mushkilen

| Challenge | Kya matlab |
|---|---|
| **Partial failure** | Kuch nodes fail, baaki chal rahe. Single machine mein ya sab chalta hai ya sab band, yahan beech ki halat hoti hai |
| **Network unreliable** | Messages **kho** sakte, **delay** ho sakte, **duplicate** ho sakte, **order** badal sakta hai |
| **Slow vs dead pata nahi chalta** | Node jawab nahi de raha: mar gaya, ya network slow, ya bas busy? Tum **pata nahi kar sakte** |
| **No global clock** | Har machine ki ghadi alag (drift). "Pehle kya hua?" batana mushkil (Section 8) |
| **Concurrency** | Kai nodes ek hi data par ek saath kaam karte hain |
| **Consistency** | Data ki kai copies, sab same kaise rahein? |
| **Coordination** | Kaun leader hai? Sab kis baat par agree karein? (consensus: Raft/Paxos) |
| **Observability** | Ek request 10 machines se guzri, kahan atki? |

### Sabse zaroori sabak: "Timeout ka matlab fail hona nahi"

Client ne server ko request bheji, **timeout** ho gaya. Ab kya hua?

```
Possibility 1: Request server tak pahunchi hi nahi.         → server ne kuch nahi kiya
Possibility 2: Server ne kaam kar diya, par RESPONSE kho gaya → kaam ho chuka hai!
Possibility 3: Server slow hai, abhi bhi process kar raha.    → kaam hone wala hai!
```

Client ko **pata nahi** kaun sa hua. Agar payment ka request tha aur tum **retry** karo, to **double charge** ho sakta hai. Isiliye **idempotency** (same request dobara bhejne par bhi ek hi effect) distributed systems ka core idea hai. (Code neeche, detail Section 8.)

### Distributed computing ke 8 fallacies (galat dharnaayein jo log maan lete hain)

Ye Sun Microsystems ke engineers ne identify ki thi. **Interview mein bahut kaam aati hain.**

| # | Fallacy (galat maanyata) | Sach |
|---|---|---|
| 1 | Network reliable hai | Packets khote hain, connections tootte hain |
| 2 | Latency zero hai | Network call memory access se lakhon guna slow |
| 3 | Bandwidth infinite hai | Limited, aur costly |
| 4 | Network secure hai | Attackers hote hain, encrypt karo |
| 5 | Topology nahi badalti | Servers aate-jaate hain, IPs badalte hain |
| 6 | Ek hi administrator hai | Kai teams, kai policies |
| 7 | Transport cost zero hai | Serialization, bandwidth ka paisa lagta hai |
| 8 | Network homogeneous hai | Alag hardware, protocols, versions |

### Distributed system ke building blocks (roadmap ka map)

| Building block | Kya solve karta hai | Section |
|---|---|---|
| **Load balancing** | Traffic ko kai servers mein baantna | 7 |
| **Replication** | Data ki kai copies (availability, read scaling) | 8 |
| **Partitioning / Sharding** | Data ko kai machines mein baantna (write scaling) | 8 |
| **Consensus (Raft/Paxos)** | Nodes ka ek baat par agree karna (leader election) | 8 |
| **Caching** | Latency kam karna | 6 |
| **Messaging/queues** | Async communication, buffering | 9 |
| **Service discovery** | Services ko ek doosre ko dhoondhna | 12 |
| **Fault tolerance patterns** | Retry, circuit breaker, timeouts | 11 |
| **Observability** | Logging, metrics, tracing | 15 |

## 5. Types / Variants / Key concepts

- **Scalability:** Load badhne par system handle kar paaye (Section 3, 10).
- **Availability:** System kitna "up" hai (Section 3, 11).
- **Latency:** Response time.
- **Transparency:** User ko pata na chale ki peeche kai machines hain.
- **Idempotency:** Same operation dobara karne par ek hi effect (Section 8).

## 6. Trade-offs

Distributed system se tumhe **scale aur availability** milti hai, par kimat mein: **complexity, consistency ke sawal, debugging ki mushkil, aur network par nirbhar rehna.**

**Golden rule (bahut mashhoor):** **Jab tak zaroori na ho, distributed mat banao.** Ek machine par kaam chal raha hai to usi par chalao. Distribution complexity ek real cost hai (isi liye modular monolith + replicas se shuru karna aksar sahi hota hai).

## 7. Real-world usage

Google (Spanner, Bigtable), Amazon (DynamoDB, S3), Netflix, UPI/NPCI jaise payment systems, WhatsApp, sab distributed systems hain. Inke research papers (jaise Google MapReduce, Bigtable, Amazon Dynamo) is field ki neev hain.

## 8. Code

**"Timeout = fail nahi" ka demo aur idempotency key se fix.** Server ne payment kar diya, par **response raaste mein kho gaya**, client ne retry kiya.

```python
import uuid

class PaymentServer:
    def __init__(self):
        self.balance = 1000
        self.seen = {}                      # idempotency_key -> pehle ka result

    def charge(self, amount, idem_key=None):
        if idem_key and idem_key in self.seen:
            return self.seen[idem_key]      # pehle hi process ho chuka, dobara nahi karo
        self.balance -= amount
        result = {"status": "ok", "balance": self.balance}
        if idem_key:
            self.seen[idem_key] = result
        return result

class LossyLink:
    """Network simulate: PEHLA response hamesha kho jaata hai (server kaam kar chuka hota hai)."""
    def __init__(self):
        self.calls = 0
    def send(self, fn, *args):
        self.calls += 1
        result = fn(*args)                  # server ne process kar liya
        if self.calls == 1:
            raise TimeoutError("response lost")   # par client tak nahi pahuncha
        return result

def client_charge(server, amount, use_idempotency):
    link = LossyLink()
    key = str(uuid.uuid4()) if use_idempotency else None   # har logical payment ki ek unique key
    for attempt in range(1, 4):
        try:
            return link.send(server.charge, amount, key)
        except TimeoutError:
            print(f"  attempt {attempt}: timeout, retry kar raha hoon...")

print("Bina idempotency key:")
s1 = PaymentServer()
client_charge(s1, 100, use_idempotency=False)
print("  final balance:", s1.balance)     # 800  -> DOUBLE CHARGE!

print("Idempotency key ke saath:")
s2 = PaymentServer()
client_charge(s2, 100, use_idempotency=True)
print("  final balance:", s2.balance)     # 900  -> sirf ek baar charge
```

**Seekh:** Network par retry karna zaroori hai, aur retry safe tabhi hai jab operation **idempotent** ho.

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "Timeout aaya = request fail hui" | Ho sakta hai kaam ho chuka ho. Idempotency chahiye |
| "Network call function call jaisi hai" | Slow, unreliable, partial failure |
| "Mera system distributed nahi hai" | App + DB alag machines = already distributed |
| "Zyada machines = hamesha behtar" | Zyada machines = zyada failure modes aur complexity |
| "Sab nodes ki ghadi same hai" | Clock drift hota hai. Timestamps par ordering bharosa mat karo |
| "Distributed = microservices" | Monolith ki kai copies + DB bhi distributed system hai |
| "Pehle din se hi distributed design" | Zaroorat par. Pehle simple |

## 10. Interview Corner

**Q1. Distributed system kya hai? Kyun banate hain?**
> "Kai independent machines jo network par coordinate karke ek single system ki tarah dikhti hain. Scalability, availability (single point of failure hatana), aur geographic latency kam karne ke liye banate hain."

**Q2. Distributed systems ki main challenges?**
> "Partial failures, unreliable network (loss, delay, duplication, reordering), no global clock, data consistency across replicas, coordination aur consensus, concurrency, aur debugging/observability."

**Q3. Partial failure kya hai?**
> "Kuch components fail hote hain aur baaki chalte rehte hain. Single machine mein aam taur par ya sab chalta hai ya sab band, par distributed mein beech ki halat hoti hai, to system ko aisi halat mein bhi sahi behave karna padta hai."

**Q4. Server ne timeout kiya, kaise pata chalega ki request process hui ya nahi?**
> "Nahi pata chalta. Request pahunchi hi nahi ho, ya process ho gayi par response kho gaya, ya server slow ho. Isliye operations ko idempotent banate hain ya idempotency key use karte hain taaki retry safe ho."

**Q5. Distributed computing ke fallacies mein se do batao.**
> "Network reliable hai aur latency zero hai. Real mein packets khote hain, connections tootte hain, aur network call local call se bahut slow hoti hai, isliye timeouts, retries aur failure handling zaroori hain."

**Q6. Do servers ke beech network partition ho jaaye to kya hoga?**
> "Ya to consistency choose karo aur partition ke dauran requests reject karo (availability gawao), ya availability choose karo aur inconsistent data ka risk lo. Dono ek saath nahi mil sakte, ye CAP theorem ka dil hai."

**Q7. Kya monolith + database distributed system hai?**
> "Technically haan, kyunki app aur DB alag processes/machines hain jo network par baat karte hain, to network failures, latency aur partial failure wahan bhi lagoo hain."

**Follow-up / trap:**
- *"Slow node aur dead node mein farak kaise karoge?"* → Pakka nahi kar sakte. Failure detectors timeouts/heartbeats se **sandeh** karte hain, par galat bhi ho sakte hain. Isliye systems ko galat suspicion ke saath bhi safe design karte hain.
- *"Distributed system banana kab avoid karein?"* → Jab ek machine ya simple replicated setup requirements pura kar raha ho. Complexity ek cost hai.

**Design mein kaise bring karein:**
> "Main maan ke chalta hoon ki network fail hoga: har remote call par timeout, retries with backoff, aur writes ko idempotent banaunga (idempotency keys). Aur consistency vs availability ka trade-off requirement ke hisaab se choose karunga."

## 11. Quick Revision

- **Distributed system** = kai machines, network par, ek system ki tarah. Reasons: **scale, availability, latency**.
- Challenges: **partial failure, unreliable network, no global clock, consistency, consensus**.
- **Timeout ≠ failure.** Retry safe karne ke liye **idempotency**.
- **8 fallacies:** network reliable, latency zero, bandwidth infinite, ... sab galat.
- Partition mein **Consistency vs Availability** (CAP, Section 8).
- **Zaroori na ho to distributed mat banao.**

---
---

# 2.10 Stateful vs Stateless Systems

> **Stateless ka full note yahin hai.** Section 10 (Scalability) mein sirf scaling angle aayega (stateless services ko horizontally scale karna, autoscaling), aur Section 14 mein sessions vs JWT ki security depth.

## 1. Ye kya hai? (Simple definition)

- **Stateless:** Server **client ke baare mein kuch yaad nahi rakhta**. Har request mein wo saari jaankari hoti hai jo server ko chahiye. Koi bhi server koi bhi request handle kar sakta hai.
- **Stateful:** Server **client ki state (session, history, context) apni memory mein yaad rakhta hai** requests ke beech.

## 2. Real-life analogy

- **Stateless = chai tapri:** Tum har baar poora order bolte ho ("ek kadak chai, kam cheeni"). Chaiwala tumhe yaad nahi rakhta. Dusra chaiwala aa gaya to bhi koi dikkat nahi, kyunki order poora bataya gaya hai. **Koi bhi chaiwala chalega.**
- **Stateful = mohalle ka kirana uncle:** Wo tumhara naam, "usual" saaman aur udhaar yaad rakhte hain. Tum bas bolte ho "hamesha wala dena". Par uncle chhutti par gaye to naya dukaandaar **kuch nahi jaanta**, aur tumhe sab dobara batana padta hai.

## 3. Ye zaroori kyun hai? (Problem it solves)

Stateful servers ke saath scaling mein dikkat:

```
 User login karta hai ──► LB ──► Server A   (session Server A ki memory mein)
 Agli request          ──► LB ──► Server B   ──► "Tum logged in nahi ho!" ❌
```

Problems:
- User ek **specific server se bandh** jaata hai (**sticky sessions** chahiye).
- Server crash hua to **saare users ke sessions gaye** (log out).
- Naya server add karna, purana hatana (autoscaling, deployment) **session toot-ta hai**.
- Load **uneven** ho sakta hai (heavy users ek hi server par).

**Stateless design** deta hai: kisi bhi request ko koi bhi server handle kare, easy horizontal scaling, easy failover, easy deployment.

## 4. Kaise kaam karta hai? (How it works)

### Sabse important insight: **State gayab nahi hoti, jagah badalti hai**

Stateless banane ka matlab ye nahi ki state hai hi nahi. State ko **app server se bahar** kisi aur jagah rakhte hain.

```
STATEFUL (state server ke andar)             STATELESS (state bahar)

 Client ──► LB ──► [App Server A: sessions]   Client ──► LB ──┬─► [App Server A] ──┐
              └──► [App Server B: sessions]                    ├─► [App Server B] ──┼─► [Redis / DB]
   (LB ko sticky rakhna padta hai)                             └─► [App Server C] ──┘   (shared state)
                                                (koi bhi server, koi bhi request)
```

### State ko kahan rakhein? (3 options)

| Option | Kaise | Fayda | Nuksan |
|---|---|---|---|
| **1. Sticky sessions** (LB affinity) | LB ek user ko hamesha ek hi server par bhejta hai | Simple, koi code change nahi | Uneven load, server crash par session gaya, scaling/deploy mein dikkat. **Asli stateless nahi** |
| **2. External session store** (Redis/DB) | Server session ID se Redis mein lookup karta hai | App servers stateless, sessions durable (agar Redis replicated) | Har request mein extra network hop, Redis ek critical dependency (HA chahiye) |
| **3. Client-side token** (JWT / signed cookie) | State (user id, roles) token mein, client har request mein bhejta hai, server signature verify karta hai | **Koi server-side lookup nahi**, sabse stateless | Token revoke karna mushkil, size badi, sensitive data token mein na daalo. (Detail Section 14) |

### "State" kai tarah ki hoti hai

| Type | Example | Kahan rakho |
|---|---|---|
| **Session state** | Login info, cart | Redis / token |
| **Persistent state** | Users, orders | Database |
| **File state** | Uploaded files, images | Object storage (S3), local disk par nahi |
| **Cache state** | Frequently used data | Redis/Memcached (ya local cache jo **disposable** ho) |
| **Connection state** | TCP/WebSocket connections | Inherently stateful (Part 1B, WebSocket note) |
| **Scheduled/background state** | In-memory timers, counters | Shared store, ya sirf ek instance par chalao |

### Chhupi hui state ke jaal (aksar interview mein poochte hain)

| Hidden state | Problem |
|---|---|
| Local disk par upload ki file | Dusre server par nahi milti. **S3 use karo** |
| In-memory rate-limit counters | Har server alag count karta hai. **Redis use karo** |
| In-memory cache jo correctness ke liye zaroori | Servers ke beech inconsistent. Cache sirf disposable honi chahiye |
| Cron job har instance par | Same job 10 baar chalega. Leader election ya alag scheduler |
| App-level global variables | Instances ke beech alag |

### Stateful systems jo jaan bujh kar stateful hain

**Databases, caches, message brokers, WebSocket gateways, game servers, streaming servers.** Inhe scale karna mushkil hota hai (replication, sharding, consistency). Isliye design principle:

> **App tier ko stateless rakho, aur state ko dedicated stateful tier (DB, Redis, S3) mein push karo.** Un stateful systems ko scale karne ke liye specialized techniques lagao.

```
   ┌────────────────────────────────┐
   │  Stateless tier (easy to scale)│   ← LB ke peeche 10 ya 100 servers
   │  App servers                   │
   └───────────────┬────────────────┘
                   ▼
   ┌────────────────────────────────┐
   │  Stateful tier (hard to scale) │   ← Replication, sharding, HA
   │  DB · Redis · S3 · Kafka       │
   └────────────────────────────────┘
```

## 5. Types / Variants / Key concepts

| | **Stateless** | **Stateful** |
|---|---|---|
| Server kya yaad rakhta hai | Kuch nahi (request ke beech) | Client session/context |
| Request mein | Poori info chahiye (token, params) | Chhota (session ID kaafi) |
| Scaling | **Aasan** (add/remove servers) | Mushkil |
| Failover | Aasan, koi bhi server le le | Session loss ya replication chahiye |
| Load balancing | Simple (round robin) | Sticky ya state transfer |
| Deployment/Autoscaling | Smooth | Disruptive |
| Per-request latency | Thodi zyada (state fetch) | Kam (local memory) |
| Examples | REST APIs, Lambda, CDN edge | DB, WebSocket servers, game servers, TCP connections |

**Do jagah jahan ye idea milta hai:**
- **Kubernetes:** `Deployment` stateless pods ke liye (interchangeable), `StatefulSet` stateful workloads ke liye (stable identity aur storage, jaise databases).
- **12-Factor App:** processes stateless aur share-nothing hone chahiye, state backing services mein.

## 6. Trade-offs

| Decision | Fayda | Nuksan |
|---|---|---|
| **Stateless + Redis session store** | Easy scale, resilient | Extra hop, Redis HA ki zaroorat |
| **Stateless + JWT** | Koi lookup nahi, bahut scalable | Revoke mushkil, token size, security care |
| **Sticky sessions** | Quick fix | Uneven load, failover issues |
| **Stateful (in-memory)** | Fastest, simple code | Scale/failover/deploy mushkil. Real-time/games mein kabhi zaroori |

**Kab stateful chalega:** Real-time games, video streaming sessions, WebSocket connections, jahan latency critical aur state connection ke saath bandhi ho. Tab bhi state ko replicate ya persist karne ka plan rakho.

## 7. Real-world usage

- **REST** ka stateless constraint (Part 1B, Topic 9) isi liye hai: scaling aasan.
- **AWS Lambda** ya CDN edge functions stateless hain by design.
- **Kubernetes Deployment vs StatefulSet** same idea ka infrastructure version.
- Web apps mein aam pattern: **stateless app servers + Redis (sessions/cache) + DB + S3.**

## 8. Code

**1) Problem: stateful servers (har server ki apni memory):**

```python
import uuid

class StatefulServer:
    def __init__(self, name):
        self.name = name
        self.sessions = {}                      # server ki apni memory mein state

    def login(self, user):
        sid = str(uuid.uuid4())
        self.sessions[sid] = {"user": user}
        return sid

    def profile(self, sid):
        s = self.sessions.get(sid)
        return f"[{self.name}] Hello {s['user']}" if s else f"[{self.name}] Not logged in!"

A, B = StatefulServer("A"), StatefulServer("B")
sid = A.login("aman")
print(A.profile(sid))     # [A] Hello aman
print(B.profile(sid))     # [B] Not logged in!   <-- LB ne request B ko bhej di
```

**2) Fix 1: Shared session store (Redis jaisa), servers stateless:**

```python
shared_store = {}          # asli mein Redis (sab servers ek hi store se baat karte hain)

class StatelessServer:
    def __init__(self, name, store):
        self.name, self.store = name, store     # server ke paas apni koi state nahi

    def login(self, user):
        sid = str(uuid.uuid4())
        self.store[sid] = {"user": user}
        return sid

    def profile(self, sid):
        s = self.store.get(sid)
        return f"[{self.name}] Hello {s['user']}" if s else f"[{self.name}] Not logged in!"

A2, B2 = StatelessServer("A", shared_store), StatelessServer("B", shared_store)
sid = A2.login("aman")
print(A2.profile(sid))    # [A] Hello aman
print(B2.profile(sid))    # [B] Hello aman     <-- koi bhi server chalega
```

**3) Fix 2: Signed token (idea JWT jaisa), koi server-side store nahi:**

```python
import base64, hashlib, hmac, json, time

SECRET = b"change-me-in-real-life"      # sab servers ke paas same secret (asli mein secrets manager)

def make_token(user, ttl=3600):
    payload = json.dumps({"user": user, "exp": time.time() + ttl}).encode()
    body = base64.urlsafe_b64encode(payload).decode()
    sig = hmac.new(SECRET, body.encode(), hashlib.sha256).hexdigest()
    return f"{body}.{sig}"

def verify_token(token):
    try:
        body, sig = token.split(".")
        expected = hmac.new(SECRET, body.encode(), hashlib.sha256).hexdigest()
        if not hmac.compare_digest(sig, expected):
            return None                                   # chhed-chhaad hui
        payload = json.loads(base64.urlsafe_b64decode(body))
        return payload if payload["exp"] > time.time() else None   # expiry check
    except Exception:
        return None

token = make_token("aman")
print(verify_token(token))              # {'user': 'aman', 'exp': ...}  kisi bhi server par chalega
print(verify_token(token + "x"))        # None (signature galat)
```

(Asli projects mein **PyJWT jaisi library** use karo. Ye sirf idea samjhane ke liye hai. Revocation aur security ki baatein Section 14 mein.)

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "Stateless = koi state nahi" | State hai, bas app server se **bahar** (DB/Redis/token) |
| "Redis session store use karne se service stateful ho gayi" | Service stateless hai, state externalize hui hai |
| "JWT hamesha behtar" | Revoke/logout mushkil, token size. Trade-off |
| "Sticky sessions se problem solve" | Sirf chhupai. Crash/deploy par session jaata hai, load uneven |
| "Local disk par upload save kar lo" | Multi-server mein file nahi milegi. Object storage |
| "Local in-memory cache = stateless violation" | Disposable cache theek hai, par correctness uspe nirbhar na ho |
| "Stateful system galat hota hai" | DB, WebSocket jaise systems inherently stateful hain. Bas unhe alag tier mein rakho |
| "REST stateless matlab server par data nahi" | Sirf session-level state nahi, DB ka data to hai hi |

## 10. Interview Corner

**Q1. Stateful aur stateless mein difference?**
> "Stateless server requests ke beech client ka koi context yaad nahi rakhta, har request self-contained hoti hai. Stateful server client ki session state apni memory mein rakhta hai. Stateless ko horizontally scale aur failover karna aasan hai."

**Q2. Scalability ke liye stateless kyun behtar hai?**
> "Koi bhi server koi bhi request handle kar sakta hai, to load balancer simple round robin kar sakta hai, naye servers aasani se add ya remove ho sakte hain, aur ek server fail ho jaaye to koi session nahi khota. Autoscaling aur rolling deployments bhi smooth hote hain."

**Q3. Stateless system mein sessions kaise handle karoge?**
> "Teen tareeke: external session store jaise Redis (server session ID se lookup kare), client-side signed token jaise JWT, ya sticky sessions (kam preferred). Zyadatar production mein Redis ya JWT."

**Q4. Sticky sessions ki problems?**
> "Load uneven ho sakta hai, server crash par us par ke sessions chale jaate hain, aur scaling ya deployment mein users ko disrupt karta hai. Ye state ko server mein hi rakhta hai, to asli stateless nahi."

**Q5. JWT aur server-side session mein trade-off?**
> "JWT mein server ko lookup nahi karna padta, to scalable hai, par token ko expiry se pehle revoke karna mushkil hai aur size bada hota hai. Server-side session (Redis) mein turant revoke ho sakta hai par har request par lookup aur store par dependency. (Detail Section 14.)"

**Q6. Stateful services ko scale kaise karte hain? (jaise DB, WebSocket servers)**
> "DB ke liye replication, partitioning/sharding. WebSocket ke liye connections ko kai servers mein baantna aur cross-server messaging ke liye pub/sub, aur connection registry. State ko replicate ya persist bhi karna padta hai."

**Q7. Kubernetes mein Deployment aur StatefulSet?**
> "Deployment interchangeable stateless pods ke liye hai. StatefulSet stable network identity aur persistent storage ke saath ordered pods deta hai, databases jaise stateful workloads ke liye."

**Q8. Chhupi hui state kahan ho sakti hai?**
> "Local disk par uploaded files, in-memory rate limit counters, process-level caches jo correctness par asar daalte hain, aur har instance par chalne wale cron jobs. Inhe object storage, Redis ya leader election se sambhalte hain."

**Follow-up / trap:**
- *"JWT 'stateless' hai to user ko logout kaise karoge?"* → Seedha nahi ho sakta jab tak token expire na ho. Short expiry + refresh tokens, ya revocation list/denylist (jo thodi state wapas la deti hai), ya server-side session. Trade-off.
- *"Stateless service latency zyada nahi hogi extra lookup se?"* → Thodi badhti hai (Redis ~ sub-millisecond se kuch ms). Fayda scalability aur reliability ka milta hai. Hot data local (disposable) cache se bhi kam kar sakte ho.
- *"Redis down ho jaaye to?"* → Sab sessions affected. Isliye Redis ko replicated/HA (Sentinel/Cluster) rakhte hain, aur degrade gracefully (Section 11).

**Design mein kaise bring karein:**
> "Main app tier ko stateless rakhunga taaki LB ke peeche horizontally scale ho. Sessions Redis mein ya JWT mein, uploads S3 mein, aur persistent data DB mein. Stateful components (DB, cache, broker) ko replication aur sharding se alag scale karunga."

## 11. Quick Revision

- **Stateless:** server request ke beech kuch yaad nahi rakhta. **Stateful:** session memory mein.
- **State gayab nahi hoti, bahar jaati hai** (Redis, DB, S3, ya client token).
- Sessions ke 3 tareeke: **sticky** (kamzor), **Redis session store**, **JWT**.
- Hidden state: **local disk, in-memory counters, per-instance cron**.
- **App tier stateless, state dedicated stateful tier mein.**
- Kubernetes: **Deployment = stateless, StatefulSet = stateful.**

---
---

