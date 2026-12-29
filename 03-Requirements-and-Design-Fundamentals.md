# 03 — Requirements & Design Fundamentals

> **Is section mein:** Functional & Non-Functional Requirements · Scalability · Availability · Reliability & Fault Tolerance · Maintainability · Performance, Latency & Throughput · Consistency & Durability · Security (intro) · Capacity Estimation (Back-of-the-Envelope, Traffic, Storage, Bandwidth)
> **Previous:** Section 2 (System Design Fundamentals)
> **Next:** Section 4: Networking & Communication

---

## Is section ka roadmap

| # | Note | Kya milega | Depth |
|---|---|---|---|
| 3.1 | Functional & Non-Functional Requirements | Interview ke pehle 5-7 minute: kya poochna hai | Full |
| 3.2 | Scalability | Vertical vs horizontal, bottlenecks, Amdahl's law, scaling journey | Full |
| 3.3 | Availability | Nines, downtime table, serial vs parallel math, MTBF/MTTR | Full |
| 3.4 | Reliability & Fault Tolerance | Fault vs failure, SPOF, intuition. Section 11 mein deep dive | Medium (grouped) |
| 3.5 | Maintainability | Operability, simplicity, evolvability | Halka |
| 3.6 | Performance, Latency & Throughput | Percentiles, tail latency, Little's Law | Full (grouped) |
| 3.7 | Consistency & Durability | Intuition. Section 8 mein models, Section 5 mein internals | Medium (grouped) |
| 3.8 | Security (intro) | CIA, AuthN vs AuthZ. Section 14 mein detail | Halka |
| 3.9 | Capacity Estimation | **Numbers cheat-sheet**, traffic/storage/bandwidth, 2 worked examples, estimator code | Full (grouped) |

**Numbering:** Is section ke notes `3.1, 3.2 ...` hain.

**Repeated topics ka rule:** Scalability, Availability, Fault Tolerance, Consistency aur Security yahan **concept aur intuition** ke roop mein pehli baar aa rahe hain. Detail wale notes aage hain: Scaling techniques (Section 7, 10), Fault tolerance patterns (Section 11), Consistency models aur CAP (Section 8), Security deep dive (Section 14).

---
---

# 3.1 Functional & Non-Functional Requirements

> Ye grouped note hai. Interview mein pehle 5-7 minute inhi par jaate hain, aur poora design inhi se nikalta hai.

## 1. Ye kya hai? (Simple definition)

- **Functional Requirements (FR):** System **kya karega**. Features, behaviors, user actions. ("User URL daal ke short link bana sake.")
- **Non-Functional Requirements (NFR):** System **kitni achhi tarah karega**. Speed, scale, availability, security, consistency jaise quality attributes aur constraints. ("Short link 100 ms se kam mein redirect ho aur 99.99% available rahe.")

**Yaad rakhne ka tareeka:** FR = **"Kya?"**, NFR = **"Kitna achha / kitna zyada / kitna reliable?"**

## 2. Real-life analogy

**Zomato par khana order karna:**
- **FR:** Restaurant search karo, menu dekho, order do, payment karo, delivery track karo.
- **NFR:** Dinner ke peak (8-10 PM) mein bhi app **chale** (availability), search **300 ms** mein aaye (latency), payment mein **galat paisa na kate** (consistency/durability), tumhara card data **safe** rahe (security), IPL final ke din **10x traffic** handle ho (scalability).

Do apps ke FR same ho sakte hain (order dena), par NFR alag hone par unka **design bilkul alag** hoga.

## 3. Ye zaroori kyun hai? (Problem it solves)

- **Requirements architecture decide karte hain** (note 2.1). "Chat app banao" ka matlab 1,000 users hain ya 50 crore, ye pata nahi to design shuru hi nahi ho sakta.
- Bina clarify kiye design karoge to **galat cheez solve** karoge. (100 users ke liye Kafka + sharding laga diya.)
- Interview mein **clarifying questions poochna ek bada positive signal** hai. Seedha boxes banana shuru karna negative.
- Real kaam mein bhi: galat/chhooti hui requirement = baad mein mehnga rework.

## 4. Kaise kaam karta hai? (How it works)

### FR ke examples (3 systems)

| System | Functional Requirements |
|---|---|
| **URL Shortener** | Long URL se short URL banao · Short URL par redirect · Custom alias (optional) · Expiry (optional) · Click analytics (optional) |
| **Chat app** | 1:1 chat · Group chat · Delivery/read receipts · Online/last-seen · Media bhejna · Message history |
| **Ride-hailing (Uber/Ola)** | Ride request · Nearby driver match · Live location tracking · Fare estimate · Payment · Rating |

### NFR ke main categories

| NFR | Sawal jo poochna hai | Measurable kaise banao |
|---|---|---|
| **Scalability** | Kitne users/requests? Growth kitni? | "100M DAU, 10k QPS peak, 3 saal mein 5x" |
| **Availability** | Kitna downtime chalega? | "99.99% (~52 min/saal)" |
| **Latency/Performance** | Response kitna fast? | "p99 < 200 ms" |
| **Throughput** | Per second kitna? | "50k writes/sec" |
| **Consistency** | Stale data chalega? | "Strong for payments, eventual for likes" |
| **Durability** | Data loss chalega? | "Ek baar ack kiya to kabhi lost nahi" |
| **Reliability/Fault tolerance** | Failures mein kya? | "Ek AZ gir jaaye to bhi chale" |
| **Security** | Kaun access kare? Kaunsa data sensitive? | "PII encrypted, RBAC, audit logs" |
| **Maintainability** | Kitni jaldi badal sakein? | "Daily deploys, zero-downtime" |
| **Cost** | Budget? | "Infra cost < X per month" |
| **Geography** | Users kahan? | "India + US, data residency" |

### Constraints (requirements se alag)

Budget, team size aur skills, deadline, existing tech stack, compliance/regulation (jaise card data ke liye PCI-DSS, personal data ke liye India ka DPDP Act 2023 / GDPR). Ye design ko limit karte hain.

### Bad vs Good NFR (SMART banao)

| Bura (vague) | Accha (measurable) |
|---|---|
| "System fast hona chahiye" | "p99 latency < 200 ms, 10k QPS par" |
| "Highly available" | "99.99% monthly availability" |
| "Scalable" | "1 crore DAU, 3 saal mein 5x growth" |
| "Secure" | "TLS everywhere, PII encrypted at rest, har access audit-logged" |
| "Koi data loss nahi" | "RPO = 0 for payments (Section 11)" |

### Interview mein requirement gathering: checklist

```
USERS & SCALE
  ▢ Kitne users? DAU/MAU? Growth? Peak aur average traffic?
  ▢ Kahan ke users (India only / global)?

FEATURES (FR)
  ▢ Core features kaun se? Kya in-scope, kya out-of-scope?
  ▢ Web / Android / iOS? Third-party integration?

DATA
  ▢ Read:write ratio? Data size per item? Kitne time tak rakhna (retention)?
  ▢ Search chahiye? Media (images/video) hai?

QUALITY (NFR)
  ▢ Latency target? Availability target?
  ▢ Consistency: strong ya eventual chalega?
  ▢ Durability: data loss acceptable?
  ▢ Security/compliance: PII? Payments?

CONSTRAINTS
  ▢ Budget/team/timeline? Existing stack?
```

### Prioritization: scope kaise chhota karo

45 minute mein sab nahi bana sakte. **Core 3-4 features** lo aur baaki **explicitly out-of-scope** batao.

| Label | Matlab | Example (URL shortener) |
|---|---|---|
| **Must have (P0)** | Iske bina system bekaar | Short URL banao, redirect |
| **Should have (P1)** | Important, par pehle version mein na ho to chalega | Expiry, custom alias |
| **Could have (P2)** | Nice to have | Analytics dashboard |
| **Won't have (abhi)** | Jaan bujh kar out-of-scope | Paid plans, QR codes |

**Interview mein bolne ka script (pehle 5 minute):**

> "Main pehle requirements clarify karta hoon. Functional: core features [A, B, C] in-scope rakhunga aur [D, E] out-of-scope. Non-functional: scale kya hai? [DAU/QPS]. Latency, availability aur consistency ki kya expectation hai? Meri assumptions ye hain: [list]. Kya ye theek hain? Phir main estimation aur design par jaunga."

### NFR design ko kaise badalte hain (Section 3 ka asli faayda)

| Agar requirement ye ho... | To design mein ye lever |
|---|---|
| Read-heavy, low latency | Cache, CDN, read replicas |
| Write-heavy, bahut high | Sharding, queues, append-only stores |
| High availability | Redundancy, multi-AZ/region, failover |
| Strong consistency | Single leader, transactions, quorum |
| Spiky traffic | Autoscaling, queue buffering, rate limiting |
| Large data | Sharding, object storage, compression |
| Global users | Multi-region, CDN, GeoDNS |
| Strict security | Encryption, RBAC, audit, network isolation |

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Quality attributes** | NFR ko "-ilities" bhi kehte hain: scalability, availability, reliability, maintainability... |
| **Goals vs Non-goals** | Design doc mein likhte hain kya **solve nahi** kar rahe (scope control) |
| **SLA / SLO / SLI** | Availability/latency ke formal targets aur measurements (Section 15) |
| **User story** | "Ek user ke roop mein main X karna chahta hoon taaki Y" |
| **Acceptance criteria** | Kab maane ki requirement pura hua |
| **Back-of-envelope** | Requirements se numbers nikalna (note 3.9) |

## 6. Trade-offs

- **Zyada requirements = zyada complexity.** Har NFR ki cost hoti hai (99.999% availability bahut mehnga).
- **NFRs aapas mein conflict karte hain:** strong consistency vs availability, low latency vs durability, security vs usability.
- Isliye **prioritize** karo: "is system mein top 2-3 NFR kaun se hain?" (note 2.12.)

## 7. Real-world usage

- Badi companies ke **design docs** mein "Goals" aur "Non-goals" sections hote hain, aur SRE teams **SLOs** (measurable NFR) set karti hain.
- Product teams **PRD (Product Requirements Document)** mein FR likhti hain, aur engineers design doc mein NFR aur trade-offs jodte hain.

## 8. Code

Is topic mein code nahi hai. Upar ka **checklist aur script** hi tumhara "tool" hai. (Ek requirements template Section 21 mein aayega.)

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| Seedha design shuru karna | Pehle FR + NFR + scale clarify |
| Sirf FR par dhyan | Design NFR drive karte hain |
| Vague NFR ("fast", "scalable") | Numbers ke saath |
| Har feature scope mein le lena | Core 3-4 chuno, baaki out-of-scope |
| Assumptions chhupana | Ucchaaro: "Main maan raha hoon ki ..." |
| Interviewer ke jawab ke bina aage badhna | Key numbers confirm karo |
| Sab NFR ko equally important maanna | Top 2-3 prioritize karo |
| Requirements ek baar fix maanna | Naye constraints par revisit karne ko taiyaar raho |

## 10. Interview Corner

**Q1. Functional aur non-functional requirements mein difference?**
> "Functional requirements batate hain system kya karega, yaani features aur behavior. Non-functional requirements batate hain kitni achhi tarah karega: scalability, latency, availability, consistency, security waghera. Architecture mainly NFR se decide hota hai."

**Q2. System design interview ko tum kaise shuru karte ho?**
> "Requirements clarify karke: core functional features aur out-of-scope, phir scale (users, QPS, data size, read-write ratio), latency aur availability targets, consistency needs, aur constraints. Phir assumptions ucchaarke confirm karta hoon aur estimation par jaata hoon."

**Q3. Kuch important NFRs batao aur unhe measurable kaise banate ho?**
> "Scalability (DAU, peak QPS), latency (p99 target), availability (nines), consistency (strong ya eventual), durability (RPO), aur security. Vague 'fast' ki jagah 'p99 < 200 ms at 10k QPS' jaisa number rakhte hain."

**Q4. Agar interviewer scale na bataye to?**
> "Main reasonable assumptions khud karta hoon aur clearly bolta hoon, jaise '10 crore DAU maan raha hoon, read-heavy 100:1'. Phir poochta hoon ki ye theek hai ya badalna chahiye. Design assumptions par based hai, ye dikhana zaroori hai."

**Q5. Non-goals kya hote hain aur kyun likhte hain?**
> "Jo cheezein system jaan bujh kar solve nahi karta. Isse scope control hota hai aur over-engineering se bachte hain."

**Q6. Requirement aur constraint mein difference?**
> "Requirement system se kya chahiye wo hai. Constraint wo limit hai jisme kaam karna hai: budget, team skills, deadline, existing tech, regulations."

**Q7. Alag-alag systems mein NFR priority kaise alag hoti hai?**
> "Payments mein consistency, durability aur security top par; social feed mein availability aur low latency, thodi staleness chalegi; ticket booking mein double booking rokne ke liye consistency. (Detail note 2.12.)"

**Follow-up / trap:**
- *"Tumne itne sawal poochhe, time nahi waste hua?"* → Interview ke shuru ke 5-7 minute requirements ke liye ideal hain. Par time-box karo aur jaldi assumptions pe aao.
- *"Interviewer kehta hai 'just design it', koi detail nahi."* → Assumptions state karo, simple requirements likho, aur confirm karke aage badho.

**Design mein kaise bring karein:**
> "Main har major design decision ko ek NFR se jodunga. Jaise 'read-heavy aur p99 < 100 ms chahiye, isliye cache lagata hoon.'"

## 11. Quick Revision

- **FR = kya karega. NFR = kitna achha karega.** Design mostly NFR se nikalta hai.
- Pehle **users, scale, read:write, latency, availability, consistency, durability, security** poochho.
- NFR **measurable** banao (numbers).
- **Core 3-4 features**, baaki out-of-scope. **Assumptions ucchaaro.**
- NFRs conflict karte hain, **top 2-3 prioritize** karo.
- Requirement → design lever ka table yaad rakho.

---
---

# 3.2 Scalability

> **Concept aur intuition yahan.** Scaling techniques (load balancers, horizontal/vertical scaling, autoscaling) Section 7 mein, aur database scaling, sharding, caching strategies Section 10 aur 5 mein aayengi.

## 1. Ye kya hai? (Simple definition)

**Scalability** system ki wo ability hai ki **load badhne par (users, requests, data) resources badha kar** performance ko acceptable rakh sake, **bina poora redesign kiye**.

Scalable ka matlab "bahut bada" nahi hai. Matlab hai: **load 10x ho to hum resources badha ke (aur reasonable cost mein) usse handle kar sakein.**

## 2. Real-life analogy

**IRCTC Tatkal ka 10 baje wala rush:**
- Normal din mein system aaram se chalta hai. Subah 10:00 baje achanak lakhon log ek saath tatkal book karte hain.
- **Scalable system:** rush aate hi extra servers jud jaate hain, aur sabko serve karta hai.
- **Non-scalable system:** ek hi server hai, **crash/slow**. "Server busy, try again."

**Shaadi ka khana:** 100 mehmaan to ek halwai kaafi. 5000 mehmaan aaye to ya to **bada chulha** (vertical) ya **kai halwai aur kai counters** (horizontal).

## 3. Ye zaroori kyun hai? (Problem it solves)

Bina scalability ke:
- Traffic badhte hi latency badh jaati hai, phir timeouts, phir crash.
- Success hi system ki dushman ban jaati hai ("viral ho gaye aur site gir gayi").
- Har baar load badhne par poora rewrite karna padta hai.

## 4. Kaise kaam karta hai? (How it works)

### Scalability ke dimensions

| Dimension | Matlab | Example |
|---|---|---|
| **Load scalability** | Zyada requests/users | 1k se 1 crore users |
| **Data scalability** | Zyada data volume | GB se PB |
| **Geographic scalability** | Duniya bhar ke users | India se global |
| **Organizational scalability** | Zyada engineers/teams | 5 se 500 engineers (microservices ka ek kaaran) |

### Vertical vs Horizontal scaling

```
VERTICAL (scale UP)                    HORIZONTAL (scale OUT)
 ┌─────────────┐                        ┌────┐ ┌────┐ ┌────┐ ┌────┐
 │   BADI      │                        │ S1 │ │ S2 │ │ S3 │ │ S4 │
 │  MACHINE    │  (zyada CPU/RAM)       └────┘ └────┘ └────┘ └────┘
 │ 64 core     │                           chhoti machines ki sankhya badhao
 │ 512 GB      │                              (LB ke peeche)
 └─────────────┘
```

| | **Vertical (Scale Up)** | **Horizontal (Scale Out)** |
|---|---|---|
| Kya karte ho | Machine bada karo (zyada CPU/RAM/disk) | Zyada machines jodo |
| Aasani | **Bahut aasan** (code change nahi) | Complex (distributed system) |
| Limit | **Hardware ki hard limit** | Theoretically bahut zyada |
| Cost | Bade machines ka cost **non-linear** (bahut mehnga) | Commodity machines, roughly linear |
| Single point of failure | **Haan** (ek machine) | Nahi (kai machines) |
| Downtime upgrade par | Aksar haan (restart) | Nahi (rolling) |
| Data/consistency | Simple (ek machine) | Hard (replication, sharding) |
| Requirement | Kuch nahi | **Stateless app tier** (note 2.10), LB |
| Kab | Shuruat, DB ko pehle vertical scale (chalega jab tak chalega) | Long-term, high scale |

**Practical raasta:** Pehle vertical (sasta aur simple), phir horizontal jab limit ya SPOF ka problem aaye. App tier ko **stateless** rakho taaki horizontal aasan ho. **Database ko horizontally scale karna sabse mushkil hai** (replication, sharding, Section 8, 10).

### Scaling ki asli rukawat: bottlenecks

Zyada servers jodne se hi scale nahi hota. System ki **sabse kamzor kadi** limit tay karti hai:

| Bottleneck | Example | Fix |
|---|---|---|
| **Stateful component** | Local sessions, local files | Externalize state (note 2.10) |
| **Database** | Writes ek hi primary par | Replicas, caching, sharding, async writes |
| **Single point** | Ek load balancer, ek queue | Redundancy |
| **Locks / contention** | Sab ek hi row/lock ke peeche | Partition, reduce lock scope |
| **Hotspot** | Ek celebrity ka data ek hi shard par | Key redesign, caching (Section 10) |
| **Network / bandwidth** | Egress saturate | CDN, compression |
| **Serial code path** | Kuch hissa parallel ho hi nahi sakta | **Amdahl's Law** (neeche) |

### Amdahl's Law (sirf idea, interview mein kabhi kabhi aata hai)

Agar program ka **p** hissa parallel ho sakta hai, to **n** machines lagane par speedup:

```
Speedup = 1 / ( (1 - p) + p / n )
Max speedup (n → ∞) = 1 / (1 - p)
```

Matlab: **jo hissa serial hai wahi limit tay karta hai.** Agar 5% kaam serial hai (p = 0.95), to chahe kitni bhi machines lagao, speedup **20x se zyada nahi** hoga. Isliye serial bottlenecks (ek DB write path, ek lock) dhoondh ke hatao. (Real systems mein coordination/contention ki wajah se performance aur bhi gir sakti hai, isko "Universal Scalability Law" kehte hain. Naam yaad rakho.)

### Scaling levers (map, detail aage ke sections mein)

| Lever | Kaam | Section |
|---|---|---|
| Stateless app tier + Load balancer | Compute scale out | 2.10, 7 |
| Caching (Redis, CDN) | Reads ka load DB se hatao | 6 |
| Read replicas | Read scaling | 8, 10 |
| Sharding / partitioning | Write aur data scaling | 8, 10 |
| Async processing / queues | Spikes absorb karna, decoupling | 9 |
| Rate limiting, load shedding | Overload se bachna | 4, 10 |
| Autoscaling | Load ke hisaab se resources | 7, 16 |
| CDN / edge | Static aur geographic scale | 6, 17 |
| Multi-region | Global scale aur availability | 19 |

### Scaling journey: ek server se crore users tak (typical evolution)

```
 Stage 1: Ek server (app + DB)                              ← MVP
 Stage 2: DB alag server par
 Stage 3: Load balancer + kai stateless app servers          ← sessions externalize
 Stage 4: Cache (Redis) + CDN for static content
 Stage 5: DB read replicas
 Stage 6: Queues + background workers (async kaam)
 Stage 7: DB sharding / NoSQL jahan zaroori
 Stage 8: Multi-region + global traffic management
```

**Rule:** Har stage tab lo jab **metrics** dikhayein ki bottleneck aa raha hai. Pehle se sab mat lagao (over-engineering).

### Scalability ko measure kaise karein

- **Load testing:** Badhte load par throughput aur latency napo (k6, wrk, JMeter, Locust jaise tools).
- **Scalability curve:** Resources double karne par throughput kitna badha? Ideal **linear**. Agar nahi to bottleneck hai.
- **Cost per request:** Scale ke saath ye gir na chahiye (ya kam se kam na badhe).

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Elasticity** | Load ke saath resources **automatically** badhna aur ghatna (cloud autoscaling). Scalability + automation |
| **Linear scalability** | 2x resources = 2x throughput (ideal) |
| **Scale to zero** | Load nahi to resources zero (serverless, note 2.8) |
| **Stateless service** | Horizontal scaling ki shart (note 2.10) |

**Scalability vs Performance:** Performance = ek request kitni fast. Scalability = load badhne par performance banaye rakhna. Ek system fast ho sakta hai (1 user ke liye) par scalable nahi, aur ulta bhi.

## 6. Trade-offs

| Decision | Fayda | Nuksan |
|---|---|---|
| Vertical scaling | Simple, quick | Limit, SPOF, mehnga |
| Horizontal scaling | Bahut scale, resilient | Complexity, consistency issues |
| Over-provisioning | Spike safe | Paisa waste |
| Under-provisioning | Sasta | Overload, outage |
| Caching | Load kam, fast | Stale data, invalidation |
| Sharding | Write/data scale | Cross-shard queries/transactions mushkil |

**Rule:** "Design for ~10x current load, not 1000x." Over-engineering bhi ek failure hai.

## 7. Real-world usage

- **IRCTC Tatkal, flash sales (Big Billion Days jaise), IPL ke din streaming** famous examples hain jahan **achanak spike** handle karna padta hai.
- **Hotstar** ne IPL/World Cup par crores concurrent viewers handle karne ki baat publicly ki hai. Aise events ke liye pehle se **capacity planning aur load testing** hoti hai.
- Google, Netflix, Amazon sab **horizontal scaling** par bane hain (commodity machines, stateless services, sharded data).

## 8. Code

**Amdahl's Law ka calculator** (dekho serial hissa kaise limit lagata hai):

```python
def amdahl_speedup(parallel_fraction: float, n: int) -> float:
    """p fraction parallel ho sakta hai, n machines/cores laga diye."""
    return 1 / ((1 - parallel_fraction) + parallel_fraction / n)

print(f"{'p (parallel)':<14}{'n=2':>7}{'n=10':>7}{'n=100':>8}{'n=1000':>8}{'max':>8}")
for p in (0.5, 0.9, 0.95, 0.99):
    row = [round(amdahl_speedup(p, n), 1) for n in (2, 10, 100, 1000)]
    print(f"{p:<14}{row[0]:>7}{row[1]:>7}{row[2]:>8}{row[3]:>8}{round(1 / (1 - p), 1):>8}")

# Output (approx):
# p (parallel)     n=2   n=10   n=100  n=1000     max
# 0.5              1.3    1.8     2.0     2.0     2.0
# 0.9              1.8    5.3     9.2     9.9    10.0
# 0.95             1.9    6.9    16.8    19.6    20.0
# 0.99             2.0    9.2    50.3    91.0   100.0
```

**Seekh:** 95% parallel kaam par 1000 machines lagao to bhi 20x se zyada nahi. **Serial bottleneck hatana** zyada zaroori hai, machines badhane se.

Load testing ka ek chhota namoona (command line):

```bash
# wrk: 4 threads, 100 connections, 30 second
wrk -t4 -c100 -d30s http://localhost:8000/api/health
# Output mein Requests/sec aur latency distribution milta hai
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "Servers badhao = scalable" | Bottleneck (DB, lock, stateful) dhoondo, warna kuch nahi badhega |
| "Scalability = performance" | Alag cheezein. Ek fast system scalable nahi ho sakta |
| "Pehle din se Google scale" | Over-engineering. ~10x ke liye design, metrics se evolve |
| Stateful app servers ko horizontal scale karna | Pehle stateless banao |
| DB ko bhool jaana | App tier scale hota hai, DB aksar asli bottleneck |
| Auto-scaling hi kaafi | Warm-up time, DB limits, downstream dependencies bhi dekho |
| Load test ke bina claim | Numbers se prove karo |
| Average load par design | **Peak** par design (aur spikes) |

## 10. Interview Corner

**Q1. Scalability kya hai?**
> "System ki wo ability ki load (users, requests, data) badhne par resources jodkar acceptable performance banaye rakhe, bina redesign ke. Ideal mein resources double karne par capacity lagbhag double hoti hai."

**Q2. Vertical aur horizontal scaling mein difference? Kab kya?**
> "Vertical mein ek machine bada karte hain, simple hai par hardware limit aur SPOF hai. Horizontal mein machines ki sankhya badhate hain, zyada scale aur resilience milti hai par complexity aati hai. Shuruat mein vertical, long-term aur high scale ke liye horizontal, aur app tier ko stateless rakhte hain."

**Q3. System ko horizontally scale karne ke liye kya zaroori hai?**
> "Stateless app servers, load balancer, state ko external stores (DB, Redis, S3) mein, aur DB ke liye replication aur sharding. Bottlenecks pehchan ke unhe hatana."

**Q4. Scaling ke bottlenecks kya hote hain?**
> "Stateful components, database (khaas karke writes), single points of failure, locks aur contention, hotspots, network bandwidth, aur serial code paths."

**Q5. Scalability aur elasticity mein difference?**
> "Scalability load badhne par capacity badhane ki ability hai. Elasticity usko automatically aur dynamically karna hai, load ke saath resources badhna aur ghatna."

**Q6. Aap kaise pata karoge ki system scale ho paayega?**
> "Load testing se throughput aur latency badhte load par napta hoon, scalability curve dekhta hoon, bottleneck pehchanta hoon, aur capacity estimation se pehle hi numbers nikal leta hoon."

**Q7. Amdahl's law kya batata hai?**
> "Parallelism se speedup ka limit serial hisse se tay hota hai. Agar 5% kaam serial hai to chahe kitni bhi machines lagao speedup 20x se zyada nahi hoga. Isliye serial bottlenecks hatane par focus karte hain."

**Q8. Database ko scale kaise karoge?**
> "Pehle vertical scaling, indexing aur query optimization. Phir caching aur read replicas read ke liye. Write ya data size ke liye sharding. Ya workload ke hisaab se NoSQL. (Detail Section 5, 8, 10.)"

**Follow-up / trap:**
- *"10x traffic aaya aur servers double kiye par latency abhi bhi badi hai, kyun?"* → Bottleneck shayad DB ya koi shared resource hai, app servers nahi. Metrics (CPU, DB, queue depth) dekho, galat jagah scale karne se fayda nahi.
- *"Auto-scaling laga dena kaafi nahi?"* → Nahi. New instances ko warm-up time lagta hai, spike usse tez ho sakta hai (pre-scale/queue buffer), aur downstream DB/dependencies ki apni limit hoti hai.
- *"Sab kuch horizontally scale kar do, vertical kyun?"* → Vertical simple, sasta aur fast hota hai shuruat mein. Complexity tabhi lo jab zaroorat ho.

**Design mein kaise bring karein:**
> "Main estimation se peak QPS aur data growth nikalunga, app tier ko stateless rakhke LB ke peeche horizontally scale karunga, aur DB ke liye pehle cache aur read replicas, phir zaroorat par sharding. Har stage metrics dekh ke lunga."

## 11. Quick Revision

- **Scalability** = load badhne par resources jodkar performance banaye rakhna, redesign ke bina.
- **Vertical** (bada machine: simple, limit, SPOF) vs **Horizontal** (zyada machines: scale, complexity, stateless chahiye).
- **Bottleneck** hi limit hai: DB, stateful parts, locks, hotspots, serial paths (**Amdahl**).
- Journey: **LB → cache/CDN → replicas → queues → sharding → multi-region**, metrics ke saath.
- **Elasticity** = automatic scaling. **Design for ~10x**, 1000x nahi.
- App tier asaan, **database sabse mushkil** scale.

---
---

# 3.3 Availability

> Availability ka **concept aur math** yahan. Redundancy, failover, active-active/passive, DR jaise techniques Section 11 mein.

## 1. Ye kya hai? (Simple definition)

**Availability** system ka wo fraction hai jisme wo **kaam karne ke liye up aur accessible** hota hai. Aam taur par **% mein** batate hain (jaise 99.9%) aur "nines" mein bolte hain.

```
Availability = Uptime / (Uptime + Downtime)
```

## 2. Real-life analogy

**Chemist ki dukaan:**
- **99%** available: mahine mein ~7 ghante band (kabhi raat ko, kabhi chhutti par).
- **99.99%**: lagbhag hamesha khuli. 24x7 pharmacy jo power cut mein bhi generator se chale.
- **Raat 2 baje bukhaar** mein dawai chahiye to wahi pharmacy kaam aati hai jo us waqt khuli ho. **Availability = jab zaroorat ho tab uplabdh.**

Aur UPI payment: **raat 11 baje** bhi chalna chahiye, "maintenance chal raha hai" bahut kharab experience hai.

## 3. Ye zaroori kyun hai? (Problem it solves)

- Downtime = **revenue loss, trust loss, SLA penalties.**
- Payment, healthcare, trading jaise systems mein downtime ka matlab seedha nuksan.
- Users ko alternatives mil jaate hain, wo wapas nahi aate.

Availability batati hai ki **tum kitna downtime afford kar sakte ho**, aur usi se tay hota hai ki kitni redundancy (aur kitna paisa) lagega.

## 4. Kaise kaam karta hai? (How it works)

### "Nines" aur downtime ka table (yaad kar lo)

| Availability | "Nines" | Downtime / saal | Downtime / mahina (30 din) | Downtime / din |
|---|---|---|---|---|
| 99% | 2 nines | ~3.65 din (87.6 ghante) | ~7.2 ghante | ~14.4 minute |
| 99.9% | 3 nines | ~8.76 ghante | ~43.8 minute | ~1.44 minute (86 sec) |
| 99.95% | | ~4.4 ghante | ~21.9 minute | ~43 second |
| **99.99%** | 4 nines | **~52.6 minute** | **~4.4 minute** | ~8.6 second |
| **99.999%** | 5 nines | **~5.3 minute** | **~26 second** | ~0.9 second |

**Rule of thumb:** Har extra "nine" lagbhag **10x kam downtime**, aur **10x zyada mehnga/mushkil** (redundancy, automation, testing).

**Quick yaad:** 99.9% ≈ mahine mein **44 minute**. 99.99% ≈ mahine mein **4 minute**.

### Availability kaise napte hain

- **Time-based:** Kitne minute up the / total minute.
- **Request-based:** Successful requests / total requests. (Modern systems mein ye zyada accurate, kyunki "partial outage" bhi pakadta hai.)

### Availability ka math: Serial vs Parallel (interview mein impress karne wali cheez)

**Serial (chain mein, sab up hone chahiye) → availability GHATTI hai:**

```
 Client ──► [A: 99.9%] ──► [B: 99.9%] ──► [C: 99.9%]

 Total = 0.999 × 0.999 × 0.999 ≈ 0.997  →  99.7%
```

**Parallel (redundant copies, koi ek chale to kaam ho jaaye) → availability BADHTI hai:**

```
            ┌─► [Server 1: 99%] ─┐
 Client ─►  │                    ├─► kaam chalega agar koi EK bhi up ho
            └─► [Server 2: 99%] ─┘

 Total = 1 − (1 − 0.99) × (1 − 0.99) = 1 − 0.0001 = 0.9999  →  99.99%
```

**Do 99% servers parallel mein = 99.99%!** Yahi redundancy ka jaadu hai (maan kar ki failures independent hain, aur failover sahi kaam kare).

**Key takeaways:**
1. **Chain jitni lambi, availability utni kam.** (Isliye sync dependency chains chhoti rakho, note 2.11.)
2. **Kisi bhi dependency ki availability tumhari upper limit hai.** Agar tum 99.99% promise karte ho aur tumhara DB 99.9% hai (bina redundancy), to jhooth hai.
3. **Redundancy se availability badhti hai**, par load balancer jaise "shared" components khud SPOF na ban jaayein.

### MTBF aur MTTR (ek aur lens)

```
Availability = MTBF / (MTBF + MTTR)

MTBF = Mean Time Between Failures   (failures kitne door-door)
MTTR = Mean Time To Recovery        (failure ke baad theek hone mein kitna time)
```

**Example:** MTBF = 1000 ghante, MTTR = 1 ghanta → 1000/1001 ≈ **99.9%**.

**Insight:** Availability badhane ke do raaste: **failures kam karo (MTBF badhao)** ya **recovery tez karo (MTTR ghatao)**. Aksar **MTTR kam karna sasta aur effective** hota hai: achhi monitoring, auto-failover, rollback, runbooks. (Isliye modern systems "failure rokne" se zyada "jaldi recover" par focus karte hain.)

### Availability badhane ke tareeke (map, detail Section 11)

| Technique | Kaam |
|---|---|
| **Redundancy** (N+1, N+2) | Ek fail ho to doosri le |
| **Replication** | Data ki kai copies |
| **Failover** (automatic) | Fail hone par traffic doosre par |
| **Health checks + LB** | Kharab instances ko traffic na do |
| **Multi-AZ / multi-region** | Poora data center fail ho to bhi chale |
| **Zero-downtime deploys** (rolling, blue-green, canary) | Planned downtime hatao |
| **Graceful degradation** | Poora na chale to bhi core chale |
| **Timeouts, retries, circuit breaker** | Failures ko phailne se rokna |
| **Monitoring + on-call** | MTTR kam karna |

### Kitni availability chahiye? (typical targets, context par depend)

| System | Typical target |
|---|---|
| Internal tools, batch jobs | ~99% - 99.5% |
| Consumer apps | ~99.9% |
| Payments, core infra, APIs | ~99.99% |
| Telecom, critical infra | 99.999% |

**100% target galat hota hai:** kabhi nahi milta, aur user ka khud ka phone/ISP bhi 100% nahi hota. Google SRE ka famous idea: **error budget** (Section 15): thodi unavailability "allowed" rakhte ho taaki fast change/deploy kar sako.

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **High Availability (HA)** | Single point of failure hata kar zyada uptime |
| **SLA / SLO / SLI** | SLA = customer se promise (contract), SLO = internal target, SLI = actual measurement (Section 15) |
| **Planned vs unplanned downtime** | Maintenance vs achanak failure. Kai SLAs planned ko exclude karte hain, par modern design zero-downtime deploys chahta hai |
| **Failure domain** | Ek saath fail hone wali cheezon ka group: process, machine, rack, AZ, region |
| **SPOF (Single Point of Failure)** | Wo component jiske fail hone se poora system gir jaaye |
| **Blast radius** | Failure ka asar kitna door tak |

**Availability vs Reliability:** Availability = jab chahiye tab up. Reliability = sahi kaam karna (note 3.4). Dono alag.

## 6. Trade-offs

| Chahiye | Kimat |
|---|---|
| Zyada nines | **Mehnga:** zyada redundancy, multi-region, automation, testing, 24x7 on-call |
| Strong consistency + high availability | Partition mein dono nahi (CAP, Section 8) |
| Multi-region active-active | Complexity, data conflict handling, cost |
| Failover automatic | Galat failover (split brain, Section 8) ka risk |

**Practical:** Requirement se zyada availability design karna paise ki barbaadi hai. Business se poocho: "1 ghanta downtime ka nuksan kitna?" aur usse nines tay karo.

## 7. Real-world usage

- Cloud providers apne services ke **published SLAs** dete hain (aksar 99.9% se 99.99% ke beech, service aur configuration par depend). Docs mein dekho ki multi-AZ deploy karne par hi wo SLA milta hai.
- **Multi-AZ deployments** (ek region ke kai data centers) standard practice hain.
- **Google SRE** practices (SLO, error budget) industry ka reference hain.

## 8. Code

**Availability calculator:** nines se downtime, aur serial/parallel combinations.

```python
from math import prod

def downtime(availability_pct: float) -> dict:
    """Availability % se kitna downtime allowed hai."""
    unavailable = 1 - availability_pct / 100
    return {
        "per_year_min":  round(unavailable * 365 * 24 * 60, 1),
        "per_month_min": round(unavailable * 30 * 24 * 60, 1),
        "per_day_sec":   round(unavailable * 24 * 3600, 1),
    }

def serial(*avail):      # sab up hone chahiye
    return prod(avail)

def parallel(*avail):    # koi ek bhi up ho to chalega
    return 1 - prod(1 - a for a in avail)

for a in (99, 99.9, 99.99, 99.999):
    print(f"{a}% ->", downtime(a))

print("3 services serial (99.9% each):", round(serial(0.999, 0.999, 0.999) * 100, 3), "%")   # 99.7
print("2 servers parallel (99% each) :", round(parallel(0.99, 0.99) * 100, 4), "%")           # 99.99
print("3 servers parallel (99% each) :", round(parallel(0.99, 0.99, 0.99) * 100, 6), "%")     # 99.9999

# Realistic: LB (99.99%) ke peeche 2 app servers (99%) aur ek DB (99.9%)
app_tier = parallel(0.99, 0.99)
total = serial(0.9999, app_tier, 0.999)
print("LB + 2 app + DB (serial of parallel):", round(total * 100, 3), "%")   # DB limit kar raha hai (~99.89%)
```

**Seekh:** Aakhri line dekho: app tier redundant hai par **DB single hai (99.9%)**, to poora system ~99.89% par atka. **Sabse kamzor non-redundant kadi system ko limit karti hai.** DB ko bhi replicate karna padega.

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "99.9% aur 99.99% mein kya farak" | 10x downtime ka farak (44 min vs 4 min mahine mein) |
| Parallel servers = automatically HA | Failure independent ho, failover sahi ho, aur LB/DB jaisi shared cheezein SPOF na hon |
| Sirf app servers redundant, DB single | DB hi SPOF ban jaata hai |
| 100% availability ka target | Unrealistic. Error budget socho |
| Availability = "kabhi crash na ho" | Availability recovery speed (MTTR) par bhi depend karti hai |
| Nines ko bina context ke quote karna | Kaise napa (time/request-based), kis scope mein, planned downtime shamil ya nahi? |
| Multi-AZ = multi-region | AZ ek region ke andar hota hai. Region-wide outage alag baat hai |
| Ek hi cloud region par poori nirbhartaa | Region level failure ka plan chahiye (agar requirement ho) |

## 10. Interview Corner

**Q1. Availability kya hai? Kaise napte hain?**
> "System ka wo fraction jisme wo up aur kaam karne layak hota hai, uptime / (uptime + downtime). Aam taur par nines mein bolte hain. Time-based ya request-based (successful requests / total requests) napa ja sakta hai."

**Q2. 99.9% aur 99.99% availability ka matlab kya? Kitna downtime?**
> "99.9% matlab saal mein lagbhag 8.76 ghante ya mahine mein ~44 minute downtime. 99.99% matlab saal mein ~52 minute ya mahine mein ~4 minute. Har extra nine par downtime 10x kam hota hai aur cost aur complexity bahut badhti hai."

**Q3. Availability badhane ke tareeke?**
> "SPOF hatana redundancy aur replication se, automatic failover, health checks ke saath load balancing, multi-AZ ya multi-region deploy, zero-downtime deployments, graceful degradation, aur monitoring se MTTR kam karna."

**Q4. Serial aur parallel components ki availability kaise nikalte hain?**
> "Serial mein availabilities multiply hoti hain, to ghatti hai, jaise teen 99.9% components se ~99.7%. Parallel redundant mein 1 minus unavailabilities ka product, to badhti hai, jaise do 99% servers se 99.99%, maan kar ki failures independent hain."

**Q5. MTBF aur MTTR kya hain? Availability se relation?**
> "MTBF failures ke beech ka average time, MTTR failure se recovery ka average time. Availability = MTBF / (MTBF + MTTR). Isliye availability badhane ke liye ya failures kam karo ya recovery tez karo. Aksar MTTR kam karna zyada practical hai."

**Q6. SLA, SLO aur SLI mein difference?**
> "SLI ek measurement hai (jaise successful requests ka %). SLO internal target hai (99.95%). SLA customer ke saath contract hai jisme target aur penalty hoti hai. SLO aam taur par SLA se zyada strict rakhte hain. (Section 15.)"

**Q7. Is system ki availability 99.99% kaise guarantee karoge jab dependency 99.9% hai?**
> "Dependency ki availability meri upper limit hai agar wo critical path par hai. Redundancy (multi-region/replica), caching, graceful degradation ya fallback, ya dependency ko async/off-critical-path karna padega, warna 99.99% claim nahi kar sakta."

**Follow-up / trap:**
- *"Do servers hain, har ek 99% available, to kya system 99.99% hai?"* → Sirf tab jab failures independent hon, failover automatic aur sahi ho, aur LB/DB jaisi shared cheezein bhi redundant hon. Correlated failures (same rack, same bug, same deploy) se ye math tootta hai.
- *"Availability aur reliability same hain?"* → Nahi. Ek system up (available) rehkar galat data (unreliable) de sakta hai.
- *"Planned maintenance downtime count hota hai?"* → SLA definition par depend karta hai. Modern systems zero-downtime deployments chahte hain.

**Design mein kaise bring karein:**
> "Availability target [99.99%] hai, to main SPOF hataunga: LB redundant, app servers multi-AZ, DB replicated with automatic failover, aur critical path ki dependencies ki availability dhyan mein rakhunga. Monitoring aur auto-recovery se MTTR kam karunga."

## 11. Quick Revision

- **Availability = uptime / total.** Nines: **99.9% ≈ 44 min/mahina**, **99.99% ≈ 4.4 min/mahina**, **99.999% ≈ 26 sec/mahina**.
- Har nine = **10x kam downtime, 10x zyada cost**.
- **Serial = multiply (ghatti)**, **Parallel = 1 − Π(1−a) (badhti)**.
- **Sabse kamzor non-redundant kadi** limit hai. DB/LB ko bhi redundant rakho.
- **Availability = MTBF/(MTBF+MTTR)**. **MTTR kam karna** aksar behtar.
- SLA/SLO/SLI, SPOF, failure domain, multi-AZ yaad rakho.

---
---

# 3.4 Reliability & Fault Tolerance

> Ye grouped note hai. **Fault tolerance ke patterns aur techniques (circuit breaker, bulkhead, failover, DR, chaos engineering) Section 11 mein full detail se aayenge.** Yahan concept, vocabulary aur intuition.

## 1. Ye kya hai? (Simple definition)

- **Reliability:** System **sahi kaam karta rahe**, chahe cheezein galat ho rahi hon (hardware fail, bugs, human galtiyan, load spike). Yaani **expected function, expected performance par, expected time tak**.
- **Fault Tolerance:** System ki wo ability ki **kuch components fail hone par bhi** poora system chalta rahe (ya gracefully degrade ho), user ko failure dikhe bina.

**Do alag shabd, bahut zaroori:**

| Term | Matlab | Example |
|---|---|---|
| **Fault** | Ek **component** apni spec se hat gaya | Ek disk kharab, ek server crash, ek bug |
| **Failure** | **Poora system** user ko service dena band kar de | Website khul hi nahi rahi |

**Goal:** Faults ko **tolerate** karo taaki wo **failures** na ban jaayein. (Zero faults possible nahi, isliye design failures rokne ka hota hai.)

## 2. Real-life analogy

**Train mein spare engine aur tatkal quota:**
- Ek engine kharab hua (**fault**). Agar railway ke paas **spare engine** (redundancy) hai aur turant jod diya, to **yatri ko pata bhi nahi chala** (fault tolerated, failure nahi hui).
- Agar spare nahi hai, to train ruk gayi (**failure**).

**Reliable:** wahi train jo time par pahunche, sahi station par, bina accident ke. **Ek hi baar late ho jaana unreliable nahi**, par baar-baar ho to haan.

## 3. Ye zaroori kyun hai? (Problem it solves)

**Bade scale par failures normal hain, exception nahi:**

```
10,000 disks, har ek ka saal mein ~1-2% failure chance (approx)
→ saal mein ~100-200 disk failures
→ lagbhag har 2-3 din mein ek disk mar raha hai!
```

Isliye "failure kabhi nahi hoga" ki soch galat hai. **Design hi failure maan ke karna padta hai.**

Bina fault tolerance:
- Ek chhoti failure (ek server, ek dependency) poore system ko gira deti hai (**cascading failure**).
- Data loss, bad user experience, nuksan.

## 4. Kaise kaam karta hai? (How it works)

### Faults ke types

| Type | Example | Note |
|---|---|---|
| **Hardware** | Disk, RAM, power, network switch, poora rack ka fail | Random, independent aksar. Redundancy se handle |
| **Software** | Bugs, memory leaks, deadlocks, ek bad deploy | **Correlated:** wahi bug sab servers par ek saath. Redundancy se nahi bachta |
| **Human** | Galat config, galat command, bad release | Aksar outages ka bada kaaran. Automation, review, safe rollouts |
| **External/Dependency** | Third-party API down, DNS issue, cloud region outage | Timeouts, fallbacks |
| **Load/Overload** | Traffic spike, retry storm | Rate limiting, load shedding, backpressure |

### Reliable system ke principles

1. **Single Point of Failure (SPOF) dhoondo aur hatao.**

```
        ❌ SPOF wala                         ✅ SPOF hata hua
   Client ─► [1 Load Balancer]          Client ─► [LB-1] [LB-2]   (redundant)
                  │                                    │
            [1 App Server]                      [App-1] [App-2] [App-3]
                  │                                    │
              [1 Database]                      [DB Primary] ─► [DB Replica]
```

2. **Redundancy:** Har critical component ki ek ya zyada extra copy (N+1, N+2).
3. **Isolation (failure domains):** Process, machine, rack, AZ, region. Failure ek jagah rahe, phailne na paaye (**blast radius** chhota). (Bulkhead pattern, Section 11.)
4. **Detect karo:** Health checks, heartbeats, monitoring. Jo dikhta nahi wo fix nahi hota.
5. **Recover karo:** Automatic failover, restart, rollback. (MTTR kam, note 3.3.)
6. **Fail fast, degrade gracefully:** Dependency fail ho to **turant error ya fallback**, atke mat raho. Poora feature na chale to **core chalao**.
7. **Retry sahi tareeke se:** Timeouts + exponential backoff + **idempotency** (Part 2.9). Bina soche retry **retry storm** bana deta hai.
8. **Design for failure:** "Ye component fail hoga to kya hoga?" har box par poochho.

### Fault tolerance techniques ka map (detail Section 11)

| Technique | Ek-line |
|---|---|
| **Redundancy / Replication** | Extra copies (compute aur data) |
| **Failover (active-passive / active-active)** | Fail hone par traffic doosre par |
| **Health checks + load balancing** | Kharab instance ko traffic band |
| **Timeouts + retries + backoff** | Slow/failed calls se bachna |
| **Circuit breaker** | Baar-baar fail hone wali dependency ko kuch der call na karo |
| **Bulkhead** | Resources ko isolate karo taaki ek ka failure sab na khaa jaaye |
| **Graceful degradation** | Poora feature na ho to simplified version |
| **Load shedding / rate limiting** | Overload mein kuch requests jaan bujh kar reject |
| **Checkpointing / WAL** | Crash ke baad wapas wahin se |
| **Backups, DR** | Bade disasters se recovery |
| **Chaos engineering** | Jaan bujh kar failures inject karke test |

### Reliability vs Availability (bahut poochha jaata hai)

| | **Availability** | **Reliability** |
|---|---|---|
| Sawal | System **up** hai jab chahiye? | System **sahi** kaam kar raha hai? |
| Measure | Uptime % (nines) | Failure rate, MTBF, correctness |
| Failure ka matlab | Service unreachable | Galat result ya baar-baar failure |
| Example | Site khul rahi hai par **galat balance** dikha rahi hai | Site hamesha sahi data deti hai par **maintenance ke liye 2 ghante band** |

**Ek system available par unreliable ho sakta hai** (up hai par galat/corrupt data), aur **reliable par kam available** (sahi kaam karta hai par kabhi kabhi poora down). Dono chahiye par alag cheezein hain.

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **MTBF / MTTR** | Failures ke beech ka time / recovery ka time (note 3.3) |
| **Failure rate** | Kitni baar fail (jaise per year) |
| **Cascading failure** | Ek failure doosre components ko girati jaati hai (retry storm, overload) |
| **Graceful degradation** | Partial functionality ke saath chalna |
| **Fail-safe / fail-secure** | Failure par safe state (jaise door lock khula ya band) |
| **Redundancy: active vs passive** | Dono copies traffic leti hain, ya ek standby (Section 11) |

## 6. Trade-offs

| Fayda | Kimat |
|---|---|
| Redundancy se resilience | **Cost** (extra machines), **complexity** (sync, failover logic) |
| Automatic failover | Galat failover ka risk (split brain, Section 8) |
| Retries | Duplicates, retry storms (idempotency + backoff chahiye) |
| Zyada isolation | Resource utilization kam, operational complexity |
| Chaos testing | Production risk ka dar, culture chahiye |

**Practical:** Sab kuch fault-tolerant banana mehnga hai. **Business ke hisaab se priority:** payment path ko 99.99%+ fault tolerant banao, internal report tool ko shayad zaroorat nahi.

## 7. Real-world usage

- **Netflix** ne Chaos Monkey (random instances band karke test) jaisi chaos engineering popular ki (publicly documented).
- **Cloud multi-AZ** deployments, **RAID** (disk redundancy), **replicated databases** standard hain.
- **Amazon, Google** ki design culture: "everything fails, all the time" (Werner Vogels ka mashhoor kathan).

## 8. Code

**Graceful degradation ka chhota example:** recommendation service fail ho to homepage **poora fail nahi** hota, fallback dikhata hai.

```python
import random

def fetch_personalized_recommendations(user_id):
    """Dependency jo kabhi kabhi fail/slow ho jaati hai."""
    if random.random() < 0.5:                      # 50% fail (demo ke liye)
        raise TimeoutError("recommendation service timeout")
    return ["Laptop", "Phone", "Headphones"]

FALLBACK_TRENDING = ["Trending: Shoes", "Trending: Watch"]   # cached/static fallback

def get_homepage(user_id):
    try:
        recs = fetch_personalized_recommendations(user_id)
        source = "personalized"
    except TimeoutError:
        recs = FALLBACK_TRENDING                    # GRACEFUL DEGRADATION: core page chalta raha
        source = "fallback"
    return {"user": user_id, "recommendations": recs, "source": source}

for _ in range(4):
    print(get_homepage("u_42"))
# Kabhi personalized, kabhi fallback, par homepage kabhi crash nahi hota
```

**Seekh:** Failure ko user tak pahunchne se pehle **absorb** karo. (Timeouts, retries aur circuit breaker ke saath poora pattern Section 11 mein.)

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "Failure nahi hoga" | Bade scale par failures routine hain |
| "Redundancy laga di, ho gaya" | Failover test karo. Bina test wali redundancy kaam nahi karti |
| Redundant servers par same bug/same config | **Correlated failures.** Diversity, canary deploys |
| Retry bina backoff/jitter | Retry storm, system aur gir jaata hai |
| Sirf hardware failures socha | Software bugs aur **human galtiyan** bade kaaran hain |
| Reliability = availability | Alag cheezein |
| Backup = replication | Replication delete/corruption bhi copy kar deta hai. Backup alag zaroori |
| Dependency timeouts na lagana | Ek slow dependency saare threads kha leti hai |

## 10. Interview Corner

**Q1. Reliability kya hai? Availability se kaise alag?**
> "Reliability ka matlab system sahi kaam karta rahe, failures ke bawajood. Availability ka matlab system jab chahiye tab up ho. Ek system up rehkar galat data de sakta hai (available par unreliable), aur ek sahi kaam karne wala system maintenance ke liye down ho sakta hai (reliable par kam available)."

**Q2. Fault aur failure mein difference?**
> "Fault ek component ka spec se hat jaana hai, jaise ek disk fail. Failure poore system ka user ko service dena band karna hai. Fault tolerant design faults ko failures banne se rokta hai."

**Q3. Single Point of Failure kya hai? Kaise hatate ho?**
> "Wo component jiske fail hone se poora system gir jaaye. Har layer par redundancy: redundant load balancers, multiple app servers kai AZs mein, replicated DB with failover. Har box par poochta hoon 'ye fail ho to kya hoga?'"

**Q4. Fault tolerance ke kuch techniques batao.**
> "Redundancy aur replication, automatic failover, health checks, timeouts aur retries with backoff, circuit breaker, bulkhead, graceful degradation, load shedding, aur backups. Aur chaos engineering se unhe test karte hain."

**Q5. Cascading failure kya hai? Kaise rokte hain?**
> "Ek component ki failure ya slowness doosron ko overload karke unhe bhi gira deti hai, jaise retries ya threads ka atakna. Timeouts, circuit breakers, bulkheads, backpressure, load shedding aur rate limiting se rokte hain."

**Q6. Graceful degradation ka example do.**
> "Recommendation service down ho to personalized ki jagah cached trending items dikhana, ya search down ho to browse chalu rakhna. Core experience chalta rehta hai."

**Q7. Hardware failures ki wajah se kya sochna chahiye bade scale par?**
> "Bade scale par failures routine hain: hazaron disks mein har kuch din mein ek fail hoga. Isliye replication, automatic recovery aur monitoring zaroori hain, aur system ko failure maan ke design karna chahiye."

**Follow-up / trap:**
- *"Sab servers par same software hai, redundancy se bug se bachoge?"* → Nahi, correlated failure hai. Canary/rolling deploys, feature flags, aur quick rollback se blast radius chhota karte hain.
- *"Retry karne se reliability badhti hai?"* → Sahi tareeke se haan (backoff, idempotency, limits). Galat tareeke se retry storm se outage badhti hai.
- *"Replication aur backup mein difference?"* → Replication real-time copy hai (availability), par galat delete ya corruption bhi copy ho jaata hai. Backup point-in-time recovery deta hai.

**Design mein kaise bring karein:**
> "Main har layer ka SPOF hataunga aur failure domains (AZ) mein spread karunga. Dependencies par timeouts, retries with backoff aur circuit breaker, critical features ke liye graceful degradation, aur failover ko regularly test karunga."

## 11. Quick Revision

- **Fault** = component kharab, **Failure** = poora system service nahi de raha. Faults ko tolerate karo.
- **SPOF hatao, redundancy, isolation, detect + recover, fail fast, graceful degradation.**
- Faults: **hardware, software (correlated), human, dependency, overload.**
- **Reliability** (sahi kaam) ≠ **Availability** (up).
- **Replication ≠ Backup.** Retry ke saath **backoff + idempotency**.
- Detail: **Section 11**.

---
---

# 3.5 Maintainability

> Halka note. Interviews mein aksar "reliability, scalability, **maintainability**" ek saath poochha jaata hai.

## 1. Ye kya hai? (Simple definition)

**Maintainability** ka matlab: system ko **chalaana, samajhna aur badalna kitna aasan** hai. Software ki zyadatar cost shuruaati likhne mein nahi, **baad mein maintain karne mein** jaati hai: bugs fix, naye features, naye engineers ka onboarding, upgrades.

## 2. Real-life analogy

**Maruti ki gaadi vs kisi rare imported gaadi:**
- Maruti ka service center har sheher mein hai, spare parts aasani se milte hain, mechanic sab jaante hain (**maintainable**).
- Rare gaadi mein koi chhoti si kharabi ho to parts 2 mahine mein aate hain aur mechanic dhoondhna padta hai (**hard to maintain**).

Code aur systems mein bhi yahi: **aasan structure, achhe tools, clear documentation** = maintainable.

## 3. Ye zaroori kyun hai? (Problem it solves)

- Unmaintainable system mein har change **dara dene wala** hota hai ("ye chhoo diya to kuch aur toot jaayega").
- Naye engineers ko samajhne mein mahine lagte hain.
- Bugs fix karne mein time zyada, features kam. **Technical debt** badhta jaata hai.
- Outages mein dhoondhna aur fix karna mushkil, MTTR badhta hai.

## 4. Kaise kaam karta hai? (How it works)

Maintainability ke **teen pillars** (Martin Kleppmann ki book "Designing Data-Intensive Applications" ka popular framing):

| Pillar | Matlab | Kaise achieve karein |
|---|---|---|
| **Operability** | Operations team ke liye system **chalaana aasan** | Achhi monitoring/logging, health checks, automation (CI/CD, runbooks), safe defaults, predictable behavior, documentation |
| **Simplicity** | Naye engineer ke liye **samajhna aasan** | Achhi abstractions, clear module boundaries, kam hidden dependencies, **accidental complexity** hatao |
| **Evolvability** | **Badalna aasan** (requirements badalte hain) | Modular design, tests, backward-compatible APIs, feature flags, schema migrations, loose coupling |

**Complexity ke do prakaar:**
- **Essential complexity:** Problem ki apni complexity (tax rules jaise).
- **Accidental complexity:** Hamare design ki wajah se aayi extra complexity (over-engineering, tangled code). **Ise hatao.**

### Practical checklist

| Area | Practice |
|---|---|
| Code | Clean structure, naming, SOLID, chhote functions (Section 20) |
| Tests | Unit + integration tests, CI mein auto-run |
| Deploy | CI/CD, zero-downtime deploys, easy rollback |
| Observability | Logs, metrics, traces, alerts (Section 15) |
| Docs | README, architecture diagrams, ADRs, runbooks |
| APIs | Versioning, backward compatibility (Section 4) |
| Data | Schema migrations, backward compatible changes |
| Dependencies | Regular upgrades, minimal aur well-known libraries |
| Config | Config code se alag (env variables), feature flags |

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Technical debt** | Shortcut jiska "byaaj" baad mein dena padta hai |
| **Backward compatibility** | Naya version purane clients/data ke saath chale |
| **Feature flags** | Code deploy karo, feature baad mein on/off |
| **Runbook** | Incident mein "kya karna hai" ki step-by-step guide |
| **Boring technology** | Proven, simple tech chuno, naya hype nahi |

## 6. Trade-offs

| Decision | Fayda | Nuksan |
|---|---|---|
| Shortcut/quick hack | Jaldi ship | Technical debt, baad mein mehnga |
| Zyada abstraction | Flexibility | Accidental complexity, samajhna mushkil |
| Microservices | Teams ko independent evolution | Operability complexity (note 2.3) |
| Naya tech | Kuch fayde | Team ko seekhna, hiring, kam community support |

**Balance:** Maintainability ka matlab har cheez ko perfect banana nahi. **Jahan change zyada hoga wahan flexibility, baaki jagah simple.**

## 7. Real-world usage

- Badi companies **code review, CI/CD, design docs aur on-call runbooks** ko serious process maante hain.
- **Google, Amazon** jaise companies ke engineering cultures mein "operational excellence" ek core cheez hai.

## 8. Code

Is topic mein alag code nahi hai. Maintainability ke code-level practices (SOLID, DRY/KISS, clean structure) Section 20 (LLD) mein hain. Layered structure ka example note 2.6 mein dekha.

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "Pehle ship, maintain baad mein soch lenge" | Debt compounding hoti hai |
| "Zyada abstraction = maintainable" | Over-abstraction accidental complexity hai |
| Docs/runbooks na likhna | Incident mein MTTR badhta hai |
| Latest tech chuna hype par | Boring, proven tech aksar better |
| Tests ke bina refactor | Dar ke saath changes, bugs |
| Sirf code ko maintainable banana | Operability (monitoring, deploy) bhi |

## 10. Interview Corner

**Q1. Maintainability kya hai?**
> "System ko chalaana, samajhna aur badalna kitna aasan hai. Teen pillars: operability (ops ke liye aasan), simplicity (samajhna aasan), aur evolvability (badalna aasan)."

**Q2. Technical debt kya hai?**
> "Jaldi ship karne ke liye liye gaye shortcuts jinki kimat baad mein development slow hone aur bugs ke roop mein chukani padti hai. Kuch debt jaan bujh kar acceptable hota hai, par track aur repay karna zaroori hai."

**Q3. Accidental aur essential complexity mein difference?**
> "Essential complexity problem ki apni hai. Accidental complexity hamare design ya tooling se aayi hai, jaise over-engineering. Maintainability ke liye accidental complexity hatate hain."

**Q4. Evolvability kaise badhaoge?**
> "Modular design aur loose coupling, achhe automated tests, backward-compatible APIs aur schemas, feature flags, aur CI/CD jisse chhote, safe changes baar baar ho sakein."

**Follow-up / trap:**
- *"Microservices maintainability badhate hain?"* → Kuch cheezein (independent change) behtar, par operability (deployments, tracing, debugging) mushkil. Trade-off hai (note 2.3).

**Design mein kaise bring karein:**
> "Main clear module boundaries, observability aur CI/CD ko design ka hissa banaunga, aur boring proven technologies prefer karunga jahan possible ho."

## 11. Quick Revision

- **Maintainability** = chalaana, samajhna, badalna aasan.
- Teen pillars: **Operability, Simplicity, Evolvability.**
- **Accidental complexity** hatao. **Technical debt** track karo.
- Tests, CI/CD, observability, docs, backward compatibility.
- Boring tech > hype.

---
---

# 3.6 Performance, Latency & Throughput

> Ye grouped note hai. Interviews mein "latency vs throughput", "p99" aur "Little's Law" bahut aate hain.

## 1. Ye kya hai? (Simple definition)

| Term | Matlab |
|---|---|
| **Performance** | System **kitni tez aur kitna zyada** kaam kar sakta hai (umbrella term) |
| **Latency** | **Ek request** ko poora hone mein lagne wala time (ms mein) |
| **Response time** | Client ko dikhne wala total time = **service time + queueing + network** |
| **Throughput** | **Per second kitna kaam** complete hua (requests/sec, QPS, TPS, MB/s) |
| **Bandwidth** | Link ki **maximum capacity** (Part 1A) |

## 2. Real-life analogy

**Highway aur toll plaza:**
- **Latency:** Ek gaadi ko Delhi se Jaipur pahunchne mein kitna time.
- **Throughput:** Ek ghante mein kitni gaadiyan Jaipur pahunchi.
- **Bandwidth:** Highway ki lanes (maximum capacity).
- **Toll plaza par queue:** Gaadiyan zyada aayein to **latency badh jaati hai** (queueing), bhale lanes (bandwidth) wahi hon.

**Pani ki pipe:** Latency = ek boond ko pipe ke ek sire se doosre tak jaane ka time. Throughput = per second kitna pani nikla. Pipe mota karne (bandwidth) se throughput badhta hai, par boond ka safar (latency) nahi ghat-ta.

## 3. Ye zaroori kyun hai? (Problem it solves)

- Slow system = users chhod dete hain. **Latency seedha business metric** (conversion, engagement) ko affect karti hai.
- Alag alag requirements: ek chat app ko **low latency**, ek analytics pipeline ko **high throughput** chahiye. Dono ek saath optimize karna mushkil (note 2.12).
- "Average fast hai" kehna dhoka hai (neeche), asli experience **tail latency** se tay hota hai.

## 4. Kaise kaam karta hai? (How it works)

### Latency ko samajhna: percentiles (average kyun jhoothi hai)

Maan lo 1000 requests mein 990 ka time ~50 ms hai aur 10 requests 2000 ms (2 second) leti hain.

```
Average ≈ (990×50 + 10×2000) / 1000 ≈ 69.5 ms    ← "achha" dikhta hai
Par 1% users ko 2 second wait karna pad raha hai!
```

**Percentiles use karo:**

| Percentile | Matlab |
|---|---|
| **p50 (median)** | 50% requests is time ya usse tez. "Typical" experience |
| **p95** | 95% requests is se tez. 5% isse dheeme |
| **p99** | 99% requests is se tez. **Tail latency** |
| **p99.9** | 99.9% requests is se tez |

**SLOs percentiles par set karte hain** (jaise "p99 < 300 ms"), average par nahi.

### Tail latency amplification (bada insight)

Ek user request agar **N backend calls** (fan-out) karti hai, to **kam se kam ek call ke slow hone ka chance** bahut badh jaata hai:

```
P(request slow) = 1 − (1 − p)^N

Agar har call ka p99 slow hai (p = 1% slow), aur N = 100 calls:
1 − 0.99^100 ≈ 63%   →  63% user requests kam se kam ek slow call jhelti hain!
```

Isliye bade microservices/fan-out systems mein **tail latency** par bahut mehnat lagti hai (hedged requests, timeouts, caching). (Google ka mashhoor paper "The Tail at Scale" is par hai.)

### Latency kahan se aati hai?

```
Client → DNS → TCP/TLS → LB → App → [Cache / DB / other services] → App → Client
  (har step latency add karta hai; sabse bada hissa aksar network aur I/O)
```

Reference numbers (Part 1B, approx): RAM ~100 ns · SSD ~100 µs · same-DC network ~0.5 ms · cross-region ~100 ms+.

### Throughput aur latency ka rishta: "hockey stick"

```
Latency
  │                                   /
  │                                  /
  │                                 /       ← utilization 100% ke paas
  │                              _.-        latency achanak explode karti hai
  │              ___..---''''
  │____.--''''''
  └──────────────────────────────────► Load (utilization)
     50%      70%        90%  100%
```

**Queueing ki wajah se:** jaise-jaise server ka **utilization 100% ke paas** jaata hai, requests queue mein wait karti hain aur latency **tezi se** badhti hai (linearly nahi). Isliye **60-70% utilization** par target rakhte hain, 100% par nahi (headroom).

### Little's Law (bahut kaam ki)

```
L = λ × W

L = system mein average kitni requests ek saath hain (concurrency)
λ = arrival rate (requests/second = throughput)
W = average time ek request system mein bitati hai (latency)
```

**Examples:**
- 1,000 RPS aur avg latency 0.2 s → **L = 200 requests ek saath in-flight.** Matlab tumhe ~200 concurrent requests handle karne ki capacity chahiye (threads/async slots).
- DB: 5,000 QPS, har query 20 ms connection hold kare → **L = 5000 × 0.02 = 100 connections** average mein use hote hain. Connection pool size isi se tay karo (peak par zyada).
- WebSocket servers: 10,000 naye users/sec, har ek avg 5 minute (300 s) connected → **L = 10,000 × 300 = 30 lakh concurrent connections.**

**Little's Law capacity planning ka sabse aasan tool hai.**

### Performance improve karne ke tareeke

| Goal | Levers |
|---|---|
| **Latency kam karo** | Caching (Redis, CDN), user ke paas servers, calls kam karo (batching, denormalization), parallel calls, connection reuse (keep-alive, pooling), indexes, payload chhota (compression), async (user ko kam wait), efficient algorithms |
| **Throughput badhao** | Horizontal scaling, batching, async/non-blocking I/O, sharding, efficient serialization (protobuf), queues se smoothing |

### Latency vs Throughput: kabhi-kabhi opposite

| Technique | Throughput | Latency |
|---|---|---|
| **Batching** | ↑ (overhead share hota hai) | ↑ (batch pura hone tak wait) |
| **Pipelining/Parallelism** | ↑ | Kabhi same |
| **Zyada replicas sync** | Reads ↑ | Writes ↑ (sab ka ack) |

### Performance measure kaise karein

- **Histograms/percentiles** (p50, p95, p99), average nahi.
- **Load testing:** k6, wrk, JMeter, Locust.
- **Profiling aur tracing:** Kahan time ja raha hai (Section 15).
- **Coordinated omission** (naam yaad rakho): load tester agar slow response ka wait karte hue naye requests nahi bhejta, to latency kam dikhti hai. Sahi tools open-loop load dete hain.

### Units: QPS, RPS, TPS

- **QPS** = Queries Per Second (aam taur par reads/DB).
- **RPS** = Requests Per Second (HTTP).
- **TPS** = Transactions Per Second.

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Tail latency** | Slowest requests (p99, p99.9) ka time |
| **Jitter** | Latency ka variation |
| **Service time vs queueing time** | Kaam karne ka time vs line mein wait karne ka time |
| **Headroom** | Peak ke liye extra capacity (utilization 100% na rakho) |
| **Hedged request** | Slow lagne par doosri replica ko bhi request bhejo, jo pehle aaye wo lo (tail kam karne ka trick) |
| **Goodput** | Useful kaam ka throughput (retries/errors hata ke) |

## 6. Trade-offs

| Decision | Fayda | Nuksan |
|---|---|---|
| Cache lagana | Latency kam | Stale data, complexity |
| Batching | Throughput ↑, cost ↓ | Latency ↑ |
| Async | Perceived latency ↓ | Eventual consistency (note 2.11) |
| Zyada servers (low utilization) | Latency stable | Cost ↑ |
| Compression | Bandwidth ↓ | CPU ↑, thodi latency |

## 7. Real-world usage

- Companies **p99/p99.9 latency SLOs** rakhti hain, aur dashboards mein percentiles dekhti hain.
- **Google "The Tail at Scale"** paper tail latency ke techniques (hedged requests, etc.) ke liye reference hai.
- **CDNs** isi liye latency kam karne ke liye bane (Section 6, 17).

## 8. Code

**Percentiles vs average, tail amplification aur Little's Law:**

```python
import math
import random

random.seed(42)

# 1000 requests: 990 ~50ms (normal), 10 requests 2000ms (slow DB / GC pause jaisa)
latencies = [max(1, random.gauss(50, 10)) for _ in range(990)] + [2000] * 10
latencies.sort()

def percentile(sorted_data, p):
    """Nearest-rank method: p-th percentile."""
    k = math.ceil(p / 100 * len(sorted_data))
    return sorted_data[k - 1]

mean = sum(latencies) / len(latencies)
print(f"mean  = {mean:.1f} ms")                         # ~69 ms, 'theek' dikhta hai
for p in (50, 95, 99, 99.9):
    print(f"p{p:<4} = {percentile(latencies, p):.1f} ms")
print(f"max   = {latencies[-1]:.1f} ms")
# p50 ~50ms, p95 ~66ms, p99 ~80ms, p99.9 = 2000ms -> tail mein asli kahani hai


# ---- Tail latency amplification ----
def prob_slow(p_slow_per_call, n_calls):
    return 1 - (1 - p_slow_per_call) ** n_calls

print(f"100 calls, har ek 1% slow -> {prob_slow(0.01, 100) * 100:.0f}% requests slow")   # ~63%


# ---- Little's Law: L = lambda * W ----
def littles_law(arrival_rate_per_s, avg_time_s):
    return arrival_rate_per_s * avg_time_s

print("Concurrent requests:", littles_law(1000, 0.2))        # 200
print("DB connections     :", littles_law(5000, 0.02))       # 100
print("WS connections     :", littles_law(10_000, 300))      # 3,000,000
```

**Seekh:** Mean achha dikha, par p99.9 poori kahani batata hai. Aur Little's Law se concurrency ka seedha number mil gaya.

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "Average latency 70 ms hai, sab theek" | Percentiles (p95/p99) dekho. Average tail chhupa deta hai |
| Latency aur throughput ko same samajhna | Alag. Ek request ka time vs per-second kaam |
| Bandwidth badhao = latency kam | Propagation delay wahi rehta hai (Part 1A) |
| 100% utilization par run karna | Queueing se latency explode. 60-70% target |
| Throughput badhane ke liye batching aur bhool jaana ki latency badhegi | Trade-off batao |
| Load test mein sirf average dekhna | Percentiles + errors dekho |
| Fan-out ka effect ignore | N calls = tail ka multiplier |
| "Fast" ko measurable na banana | "p99 < 200 ms at 10k QPS" |
| Bits aur bytes mix karna | Mbps (bits) vs MBps (bytes), 8x ka farak |

## 10. Interview Corner

**Q1. Latency aur throughput mein difference?**
> "Latency ek request ke poora hone ka time hai, throughput per second kitne requests complete hue. Highway analogy: latency ek gaadi ka travel time, throughput ghante mein pahunchi gaadiyan. Dono related hain par alag, aur kabhi kabhi trade-off mein (batching se throughput badhta hai par latency bhi)."

**Q2. p99 latency kya hai? Average kyun galat hai?**
> "p99 wo value hai jisse 99% requests tez hoti hain, yaani tail latency. Average kuch slow outliers ko chhupa deta hai. Agar 1% requests 2 second leti hain to average achha dikhega par un users ka experience kharab hoga, isliye SLOs percentiles par set karte hain."

**Q3. Tail latency amplification kya hai?**
> "Agar ek user request N backend calls karti hai aur har ek ke slow hone ka chance p hai, to kam se kam ek slow call ka chance 1 minus (1 minus p) ki power N hota hai. 100 calls aur 1% slow par ~63% requests affect hoti hain. Isliye fan-out systems mein tail latency par kaam karte hain: timeouts, hedged requests, caching."

**Q4. Little's Law kya hai aur kaise use karoge?**
> "L = λ × W: average concurrent requests = arrival rate × avg latency. Capacity planning mein: 1000 RPS aur 200 ms latency par ~200 concurrent requests, to utne threads/async slots ya connection pool chahiye. DB connection pool size isi se nikalta hoon."

**Q5. Latency kam karne ke tareeke?**
> "Caching aur CDN, user ke paas servers, network calls kam karna (batching, denormalization), parallel calls, connection reuse, indexes, payload compression aur chhota karna, aur non-critical kaam async karna."

**Q6. System 100% utilization par kyun nahi chalate?**
> "Queueing theory ke hisaab se utilization 100% ke paas jaate hi latency tezi se explode karti hai kyunki requests wait mein jama hoti hain. Isliye ~60-70% par target karte hain taaki spikes ke liye headroom rahe."

**Q7. Throughput kaise badhate ho?**
> "Horizontal scaling, batching, async aur non-blocking I/O, efficient serialization, sharding, aur queues se spikes smooth karna. Bottleneck pehchan ke us par kaam."

**Q8. Bandwidth, latency aur throughput ko ek line mein samjhao.**
> "Bandwidth maximum capacity hai, latency ek request ka time, throughput actual per-second delivery."

**Follow-up / trap:**
- *"Servers double kar diye par latency nahi ghati, kyun?"* → Latency mostly per-request time hai (network, DB, algorithm). Servers badhane se throughput/queueing improve hoti hai, per-request time nahi. Latency ghatane ke liye bottleneck ya distance kam karo.
- *"Hum 99.9th percentile kyun dekhte hain, bahut rare hai?"* → Bade scale par rare bhi bahut users hote hain (1 crore requests/day par 0.1% = 10,000 requests), aur fan-out se tail amplify hoti hai.
- *"Cache se latency ghati par p99 bura hai, kyun?"* → Cache miss par DB jaata hai (slow path). Hit ratio, cache warm-up, aur miss path ki performance dekho.

**Design mein kaise bring karein:**
> "Mere latency target [p99 < 200 ms] ke liye main critical path mein network hops kam rakhunga, reads par cache, aur heavy kaam async. Little's Law se concurrency aur pool sizes nikalunga, aur utilization ~60-70% par rakhunga."

## 11. Quick Revision

- **Latency** = ek request ka time. **Throughput** = per second kaam. **Bandwidth** = capacity.
- **Percentiles (p50/p95/p99/p99.9)**, average nahi. **Tail latency** matter karti hai.
- **Fan-out amplification:** 1 − (1−p)^N (100 calls, 1% slow → ~63%).
- **Little's Law: L = λ × W** (concurrency = rate × latency).
- **Utilization 100% par latency explode**, 60-70% target.
- Latency ↓: cache, CDN, kam hops. Throughput ↑: scale out, batching, async. Batching latency badhata hai.

---
---

# 3.7 Consistency & Durability

> Ye grouped note hai. **Consistency models, CAP/PACELC, quorum Section 8 mein**, aur **ACID, WAL, isolation levels Section 5 mein** detail se aayenge. Yahan intuition aur vocabulary.

---

## Part A: Consistency

### 1. Ye kya hai? (Simple definition)

**Consistency** ka matlab: jab data ki **kai copies** ya **kai readers** hon, to sabko **sahi aur (jitna zaroori ho utna) same data** dikhe.

**Dhyan do, "consistency" ke do alag matlab hain (bahut confusion hota hai):**

| | **ACID ka "C"** | **CAP / Distributed ka "C"** |
|---|---|---|
| Kahan | Database transactions (Section 5) | Replicated/distributed systems (Section 8) |
| Matlab | Transaction DB ko ek **valid state se doosri valid state** mein le jaaye (constraints, jaise balance ≥ 0, foreign keys toot na jaayein) | Har read ko **latest write** dikhe (jaise ek hi copy ho, **linearizability**) |
| Sawal | "Rules/invariants bache?" | "Sabko same latest data dikha?" |

**Aage jab "strong vs eventual consistency" bolenge, wo doosra matlab hai.**

### 2. Real-life analogy

- **Cricket score:** Stadium ke screen par score aur tumhare phone ke app par score mein **2-3 second ka farak** ho sakta hai. Koi dikkat nahi. Ye **eventual consistency** hai: thodi der baad sab same.
- **IRCTC seat booking:** Ek seat do logon ko **kabhi nahi** mil sakti. Yahan **strong consistency** chahiye.
- **Bank passbook:** ATM par balance abhi ka dikhna chahiye, "kal tak ka" nahi.

### 3. Ye zaroori kyun hai? (Problem it solves)

Hum **replication** (data ki kai copies) isliye karte hain: availability aur read scale ke liye. Par copies ke beech update pahunchne mein **time lagta hai (replication lag)**. Is dauran:

```
 Client ──write x=2──► Leader (x=2)  ──(async replicate, 1 sec lag)──► Follower (x=1 abhi bhi)
 Client ──read x ─────► Follower  →  x = 1   ❌ STALE (purana data)
```

Ab sawal ye hai: **ye stale data kab acceptable hai, kab nahi?** Yahi consistency ka sawal hai.

### 4. Kaise kaam karta hai? (How it works)

**Consistency ka spectrum (strong se weak):**

| Model | Guarantee | Example | Cost |
|---|---|---|---|
| **Strong (Linearizable)** | Har read latest write dekhe, jaise ek hi copy ho | Bank balance, seat booking, unique username | Zyada latency, partition mein availability kam |
| **Sequential/Causal** | Related events ka order sabko same dikhe (reply, original post ke baad) | Comments/replies | Medium |
| **Read-your-writes** | **Tum apna** likha hua turant padh sako | Profile update karke refresh | Kam |
| **Monotonic reads** | Time peeche na jaaye (ek baar naya dekha to purana wapas na dikhe) | Feed refresh | Kam |
| **Eventual** | Update ruk jaaye to **aakhirkar** sab copies same ho jaayengi | Likes count, views, DNS, recommendations | Sabse tez, sabse available |

(Poori detail Section 8.)

**Common anomalies (bugs jaise dikhte hain):**

| Anomaly | Kya dikhta hai | Fix idea |
|---|---|---|
| **Read-your-writes violation** | Profile badla, refresh kiya, purana naam dikha | Recent writers ko leader se padhao, ya session consistency |
| **Monotonic read violation** | Pehle naya post dikha, refresh par gayab | Ek user ko ek hi replica par rakho |
| **Stale read** | Purana balance/stock | Critical reads leader/quorum se |
| **Write conflicts** (multi-leader) | Do jagah ek saath update | Conflict resolution (LWW, CRDT, Section 19) |

**Kab strong, kab eventual (decision table):**

| Strong chahiye | Eventual chalega |
|---|---|
| Payments, balance | Likes, views, follower counts |
| Inventory/seat (double booking) | News feed, recommendations |
| Unique constraints (username) | Analytics, search index freshness |
| Authentication/permission changes | DNS, CDN cache |
| | Social "last seen" |

### 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Replication lag** | Leader se follower tak update pahunchne ka delay |
| **Tunable consistency** | Per-operation choose karo (Cassandra: ONE/QUORUM/ALL) |
| **Quorum** | Majority nodes se read/write, taaki latest mile (Section 8) |
| **Session consistency** | Ek user session ke andar read-your-writes + monotonic reads |
| **CAP / PACELC** | Partition mein C vs A; normal mein latency vs C (Section 8) |

### 6. Trade-offs

| Strong consistency | Eventual consistency |
|---|---|
| Correct, simple soch | Fast, highly available |
| **Zyada latency** (replicas ka coordination) | **App ko stale/conflicts handle karne padte hain** |
| Partition mein availability gir sakti hai | Users ko kabhi kabhi purana data |
| Scale mushkil | Scale aasan |

**Rule:** Jahan galat data ka nuksan bada hai (paisa, inventory) wahan strong. Jahan thodi staleness harmless hai (likes, feeds) wahan eventual. **Ek hi system mein dono mix hote hain.**

### 7. Real-world usage

- **DynamoDB:** Reads by default eventually consistent, aur strongly consistent read ka option (documented).
- **Cassandra:** Tunable consistency (ONE, QUORUM, ALL).
- **Amazon S3:** 2020 ke baad strong read-after-write consistency deta hai (AWS ne announce kiya tha).
- **Google Spanner:** Globally strong ("external") consistency (documented), TrueTime ke saath.
- **DNS aur CDN caches:** Naturally eventually consistent (TTL).

### 8. Code

**Replication lag aur read-your-writes ka simulation:**

```python
import threading
import time

class ReplicatedStore:
    """Ek leader aur ek follower. Follower tak update 'lag' second baad pahunchta hai."""
    def __init__(self, lag_seconds=1.0):
        self.leader = {}
        self.follower = {}
        self.lag = lag_seconds

    def write(self, key, value):
        self.leader[key] = value                                   # leader par turant
        threading.Timer(self.lag, lambda: self.follower.__setitem__(key, value)).start()  # follower par baad mein

    def read(self, key, from_leader=False):
        return (self.leader if from_leader else self.follower).get(key)

store = ReplicatedStore(lag_seconds=1.0)
store.write("profile:42", "Aman (naya naam)")

print("Turant, follower se :", store.read("profile:42"))                   # None  -> STALE
print("Turant, leader se   :", store.read("profile:42", from_leader=True)) # Aman (naya naam)
time.sleep(1.2)
print("1.2s baad, follower :", store.read("profile:42"))                   # Aman (naya naam)


# ---- Fix: Read-your-writes (user ne abhi likha hai to uske liye leader se padho) ----
class Client:
    RECENT_WINDOW = 2.0            # lag se thoda bada window

    def __init__(self, store):
        self.store = store
        self.last_write_at = 0.0

    def write(self, key, value):
        self.store.write(key, value)
        self.last_write_at = time.time()

    def read(self, key):
        recently_wrote = (time.time() - self.last_write_at) < self.RECENT_WINDOW
        return self.store.read(key, from_leader=recently_wrote)   # recent writer -> leader

store2 = ReplicatedStore(lag_seconds=1.0)
user = Client(store2)
user.write("profile:7", "Riya (naya)")
print("Read-your-writes ke saath, turant:", user.read("profile:7"))   # Riya (naya)  -> user ko apna write dikha
```

---

## Part B: Durability

### 1. Ye kya hai? (Simple definition)

**Durability** ka matlab: jab system ne kehdiya "data save ho gaya" (**commit/ack**), to wo data **crash, power failure ya disk kharab hone par bhi** nahi khoyega. (ACID ka "D".)

### 2. Real-life analogy

- **Pencil se likhi cheez** (RAM) mit sakti hai. **Pen se register mein likhi** (disk) rehti hai.
- Aur agar register aag mein jal jaaye? Isliye **photocopy teen alag jagah** rakhte hain (replication, alag shehar mein bhi).
- **Bank locker:** sirf ek branch mein nahi, records kai jagah safe.

### 3. Ye zaroori kyun hai? (Problem it solves)

Payment ho gaya ("success" bola) par crash ke baad record gayab? Ya user ki photos/orders kho gayi? **Data loss trust aur paisa dono khatam karta hai.** Availability thodi der ki problem hai, par **data loss permanent hota hai.**

### 4. Kaise kaam karta hai? (How it works)

**Durable write ka raasta (kab "ack" bolte ho, wahi durability tay karta hai):**

```
 Client ──write──► Server
                     │ 1. Memory mein likha          ← abhi crash hua to KHO GAYA
                     │ 2. WAL (log) disk par + fsync ← process/machine restart se bach gaya
                     │ 3. Replica(s) par bhi likha   ← ek machine/disk mar gayi to bhi safe
                     │ 4. Kai AZ/region mein copies  ← poora data center gir gaya to bhi safe
                     ▼
                   ACK to client  (jitna aage ack, utni durability, utni latency)
```

| Ack kab? | Kis cheez se bachata | Kimat |
|---|---|---|
| **Memory mein likhte hi** | Kuch nahi (crash par loss) | Sabse fast |
| **Local disk par `fsync` ke baad** | Process crash/restart | Thodi latency |
| **Kam se kam 1 replica par persist** | Ek machine/disk fail | Zyada latency |
| **Quorum, alag AZ mein** | AZ failure | Aur zyada latency |

(WAL aur fsync Part 1B Topic 15 aur Section 5 mein.)

**Durability ke tareeke:**

| Technique | Kaam |
|---|---|
| **WAL + fsync** | Crash ke baad log se recover |
| **Replication** (sync ya async) | Machine/disk/AZ failure |
| **Backups / snapshots** | Galat delete, corruption, disaster se point-in-time recovery |
| **Checksums + scrubbing** | Silent data corruption (bit rot) pakadna |
| **Erasure coding** | Object stores mein kam overhead par durability (full copies se kam storage) |
| **Multi-AZ / multi-region** | Bade failures |

**Durability vs Availability:**

| | **Durability** | **Availability** |
|---|---|---|
| Sawal | Data **khoya to nahi?** | Data **abhi access** ho sakta hai? |
| Example | Disk mein safe hai par server down (durable, unavailable) | |

**S3 ka example:** AWS ke docs ke mutabiq S3 **99.999999999% (11 nines) durability** ke liye design hai (ek object jaisi cheez kho jaane ka expected chance bahut hi kam, AWS ke hisaab se 1 crore objects mein ~10,000 saal mein ek), jabki availability alag number hai (Standard ke liye ~99.99% design). **Do alag metrics.**

**Replication ≠ Backup:** Replication real-time copy hai, to galat delete ya corruption bhi **copy ho jaata hai**. Backup point-in-time purana state deta hai. **3-2-1 rule:** 3 copies, 2 alag media, 1 offsite.

**RPO (Recovery Point Objective):** Kitna data loss acceptable hai? Async replication mein RPO > 0 (jo abhi replicate nahi hua wo kho sakta hai). (Section 11.)

### 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Sync vs async replication** | Sync: replica ack ke baad hi client ko ack (durable, slow). Async: pehle ack, baad mein replicate (fast, loss window) |
| **Group commit** | Kai transactions ka ek saath fsync (cost share) |
| **Point-in-time recovery (PITR)** | Kisi bhi purane moment par DB restore |
| **Bit rot** | Disk par data ka chupke se kharab ho jaana |
| **RPO / RTO** | Data loss limit / recovery time limit (Section 11) |

### 6. Trade-offs

| Chuno | Fayda | Kimat |
|---|---|---|
| Har write par fsync + sync replicas | Maximum durability | Write latency ↑, throughput ↓ |
| Async replication / buffered writes | Fast | Crash par recent data loss ka risk |
| Zyada copies / regions | Disaster-safe | Storage cost ↑, complexity |

**Kab zyada durability:** payments, orders, medical/financial records. **Kab kam chalega:** cache, session data, metrics (regenerate ho sakta hai).

### 7. Real-world usage

- **PostgreSQL/MySQL:** WAL aur fsync on commit (configurable).
- **Kafka:** Durability ke liye replication factor 3, `acks=all`, `min.insync.replicas=2` jaisi settings (neeche config).
- **Redis:** Default mostly in-memory. Durability ke liye RDB snapshots/AOF (`appendfsync everysec` mein ~1 second ka data loss ho sakta hai). (Section 6, 23.)
- **S3:** 11 nines durability design, multi-AZ.

### 8. Code

Kafka producer/topic ki durability settings (config snippet):

```properties
# Topic level
replication.factor=3          # har partition ki 3 copies
min.insync.replicas=2         # kam se kam 2 replicas in-sync honi chahiye write accept karne ke liye

# Producer level
acks=all                      # leader + in-sync replicas ke ack ke baad hi success
enable.idempotence=true       # retries mein duplicates nahi
```

**Trade-off:** `acks=all` zyada durable par thoda slow, `acks=1` fast par leader fail hone par data loss ho sakta hai. (Kafka detail Section 9.)

fsync ka cost ka demo Part 1B (Topic 15) mein dekha tha.

### 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "ACID ka C aur CAP ka C same" | Alag matlab (invariants vs latest-read) |
| "Eventual consistency = galat/buggy data" | Design choice hai. Thodi der baad sab converge hota hai |
| "Replication = backup" | Delete/corruption bhi replicate hota hai. Backup alag |
| "Durable = hamesha available" | Alag metrics |
| "SSD hai to fsync nahi chahiye" | Page cache/OS buffers crash par kho sakte hain |
| "11 nines = kabhi data nahi khoega" | Bahut kam probability, par application bugs/galat delete se loss ho sakta hai. Backups/versioning chahiye |
| Sab data par strong consistency | Mehnga. Zaroorat ke hisaab se mix |
| "Strong consistency aur high availability dono free" | Partition mein dono nahi (CAP) |

### 10. Interview Corner

**Q1. Consistency kya hai? Strong aur eventual mein difference?**
> "Replicated data mein sab readers ko kitna latest aur same data dikhta hai. Strong consistency mein har read latest write dekhti hai, correct par zyada latency aur partition mein kam availability. Eventual mein copies kuch der baad converge hoti hain, fast aur available par stale reads ho sakte hain."

**Q2. ACID ka C aur CAP ka C same hain?**
> "Nahi. ACID ka C ka matlab transaction DB ko valid state mein rakhe, yaani constraints na tootein. CAP ka C ka matlab har read latest write dekhe, yaani linearizability."

**Q3. Read-your-writes consistency kya hai? Kaise implement karoge?**
> "User ko apna kiya hua write turant dikhna chahiye. Replication lag ke saath follower se padhne par purana dikh sakta hai. Fix: recent writers ke reads leader se, ya write ke timestamp tak replica catch-up ka wait, ya sticky session."

**Q4. Kab strong consistency aur kab eventual?**
> "Paisa, inventory, seat booking, unique constraints mein strong. Likes, views, feeds, recommendations, analytics mein eventual chalega. Ek hi system mein dono mix karta hoon."

**Q5. Durability kya hai? Kaise achieve karte ho?**
> "Ack ke baad data crash ya disk failure mein bhi na khoye. WAL + fsync, replication (sync ya async), backups aur snapshots, checksums, aur multi-AZ copies se achieve karte hain."

**Q6. Durability aur availability mein difference?**
> "Durability ka matlab data khoya nahi, availability ka matlab abhi access ho sakta hai. Ek system durable par temporarily unavailable ho sakta hai, jaise server down par disk safe."

**Q7. Replication aur backup mein difference?**
> "Replication real-time copy hai availability ke liye, par galat delete ya corruption bhi copy ho jaata hai. Backup point-in-time purana state deta hai, accidental ya malicious deletion se recovery ke liye."

**Q8. Sync aur async replication ka trade-off?**
> "Sync mein replica persist karne ke baad ack, to durable par latency zyada aur replica slow ho to write slow. Async mein pehle ack aur baad mein replicate, to fast par leader fail hone par recent writes kho sakte hain (RPO > 0)."

**Follow-up / trap:**
- *"Strong consistency aur high availability dono mil sakte hain?"* → Normal operation mein kaafi had tak, par network partition mein nahi (CAP). Aur normal mein bhi strong consistency latency badhati hai (PACELC, Section 8).
- *"S3 11 nines durable hai, to backup ki zaroorat nahi?"* → Durability hardware failures ke liye hai. Galti se delete ya application bug se loss ho sakta hai. Versioning aur backups/replication alag account/region mein chahiye.
- *"Redis durable hai?"* → Default nahi. RDB/AOF se partial durability, `everysec` mein ~1 sec loss possible. Primary data store ke liye soch samajh ke.

**Design mein kaise bring karein:**
> "Payment aur order data ke liye strong consistency aur high durability: single leader, sync replication ya quorum across AZs, WAL. Feed aur like counts ke liye eventual consistency aur async replication. Backups aur PITR alag se."

### 11. Quick Revision

- **Consistency:** ACID-C (invariants) ≠ CAP-C (latest read). Spectrum: **strong → causal → read-your-writes → eventual**.
- **Replication lag** se stale reads. **Read-your-writes** fix: recent writers ko leader se padhao.
- Paisa/inventory = strong. Likes/feeds = eventual.
- **Durability** = ack ke baad data na khoye: **WAL+fsync, replication, backups, multi-AZ**.
- **Replication ≠ backup.** **Durability ≠ availability.** **RPO** = loss limit.
- Ack kab dete ho = durability vs latency trade-off.

---
---

# 3.8 Security (Intro)

> Halka note. **Authentication, OAuth/JWT, encryption, SQLi/XSS/CSRF, secrets, Zero Trust sab Section 14 mein full detail se aayenge.** Yahan big picture aur vocabulary taaki design discussions mein security bhoola na jaaye.

## 1. Ye kya hai? (Simple definition)

**Security** ka matlab system aur data ko **unauthorized access, chheda-chhaadi, aur misuse se bachana**, taaki sahi log hi sahi cheez kar sakein.

## 2. Real-life analogy

**Society ka security:**
- **Gate par guard** pehchaan poochta hai (**Authentication: tum kaun ho?**).
- **Visitor sirf us flat tak ja sakta hai jahan ka invite ho** (**Authorization: tum kya kar sakte ho?**).
- **CCTV aur visitor register** (**Audit logging**).
- **Tijori mein zaroori cheezein** (**Encryption**).
- Society ke **bahar ki boundary, gate, lift ki chaabi, flat ka lock**, kai layers (**Defense in depth**). Ek lock toote to bhi baaki bachaate hain.

## 3. Ye zaroori kyun hai? (Problem it solves)

- **Data breach** = trust, paisa aur legal nuksan. Personal data ke liye kai jagah **kanoon** hain (EU ka GDPR, India ka Digital Personal Data Protection Act 2023, card data ke liye PCI-DSS standard).
- Internet par system **hamesha attack ke zone mein** hota hai.
- Security baad mein jodna **bahut mehnga** hota hai. Design ke time se hona chahiye.

## 4. Kaise kaam karta hai? (How it works)

### CIA triad (security ke teen goals)

| | Matlab | Example |
|---|---|---|
| **Confidentiality** | Sirf authorized log data dekh sakein | Encryption, access control |
| **Integrity** | Data chheda-chhaadi na ho sake | Hashing, signatures, checksums |
| **Availability** | Authorized users ko service mile | DDoS protection, redundancy |

### Authentication vs Authorization

| | **Authentication (AuthN)** | **Authorization (AuthZ)** |
|---|---|---|
| Sawal | **Tum kaun ho?** | **Tum kya kar sakte ho?** |
| Example | Password, OTP, biometric, Sign-in with Google | Admin hi user delete kare, tum sirf apna order dekho |
| HTTP code | 401 | 403 |

### Defense in depth: kai layers

```
 Internet
    │
 ┌──▼───────────────────────────────┐
 │ EDGE: WAF, DDoS protection,       │  rate limiting, bot protection
 │       rate limiting, TLS          │
 ├───────────────────────────────────┤
 │ NETWORK: VPC, private subnets,    │  DB internet par exposed nahi
 │          firewalls/security groups│
 ├───────────────────────────────────┤
 │ APPLICATION: AuthN/AuthZ, input   │  validation, secure coding
 │          validation, API gateway  │
 ├───────────────────────────────────┤
 │ DATA: encryption at rest,         │  least privilege, masking PII
 │       access controls             │
 ├───────────────────────────────────┤
 │ OPS: secrets management, audit    │  patching, monitoring, alerts
 │      logs, monitoring             │
 └───────────────────────────────────┘
```

### Security ke core principles

| Principle | Matlab |
|---|---|
| **Least privilege** | Sirf utna access jitna zaroori ho |
| **Defense in depth** | Kai layers, ek fail ho to baaki |
| **Never trust the client** | Validation aur authorization hamesha server par (Part 1A, Topic 2) |
| **Secure by default** | Default settings safe hon |
| **Fail securely** | Failure par access band karo, khol mat do |
| **Minimize attack surface** | Kam ports, kam features, kam dependencies |
| **Zero Trust** | Network ke andar ka bhi automatically trust nahi (Section 14) |

### Common threats aur ek-line mitigation

| Threat | Kya | Mitigation |
|---|---|---|
| **SQL Injection** | Input se SQL query badal di | Parameterized queries |
| **XSS** | Malicious script page mein | Output escaping, CSP |
| **CSRF** | User ke browser se unwanted request | CSRF tokens, SameSite cookies |
| **MITM / eavesdropping** | Raaste mein data padhna | HTTPS/TLS |
| **DDoS** | Traffic ki baadh se service girana | CDN, rate limiting, DDoS protection |
| **Credential stuffing / brute force** | Leaked passwords se login try | Rate limit, MFA, strong hashing |
| **Broken access control** | Dusre ka data access (IDOR) | Har request par authorization check |
| **Data leak** | Secrets/PII logs ya git mein | Secrets manager, redact logs, encryption |
| **Insider threat** | Andar ka insaan | Least privilege, audit logs |

(Standard reference list: **OWASP Top 10**.)

### Data ki hifazat

| Cheez | Kaise |
|---|---|
| **Transit mein** | TLS/HTTPS (Part 1A) |
| **Rest par (disk/DB)** | Encryption at rest, key management |
| **Passwords** | **Plain ya fast hash (MD5/SHA-1) kabhi nahi.** Slow salted hash (bcrypt/scrypt/argon2) |
| **PII / sensitive data** | Minimize, encrypt, mask, access control, retention limit |
| **Card data** | Khud store mat karo. Payment gateway ki tokenization (PCI-DSS scope kam) |
| **Secrets (API keys, DB password)** | Code/git mein nahi. Secrets manager |

### HLD interview mein security kaise discuss karein (checklist)

```
▢ AuthN: kaun login karega? (OAuth/JWT/session) ... authentication API gateway par
▢ AuthZ: roles/permissions kahan check? (har service par)
▢ TLS har jagah (client-LB, aur sensitive internal)
▢ Encryption at rest (DB, S3), key management
▢ Rate limiting aur DDoS/WAF edge par
▢ Input validation, parameterized queries
▢ Secrets management
▢ Audit logging (kaun ne kya kiya)
▢ PII handling aur compliance (GDPR/DPDP, PCI)
▢ Network isolation: DB private subnet mein
```

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Symmetric encryption** | Ek hi key se lock/unlock (fast, data ke liye, jaise AES) |
| **Asymmetric encryption** | Public/private key jodi (key exchange, signatures, jaise RSA/ECC) |
| **Hashing** | One-way fingerprint (passwords, integrity). Encryption nahi |
| **Salt** | Password hash mein random value taaki same password ka hash alag ho |
| **MFA** | Kai factors (password + OTP) |
| **RBAC / ABAC** | Role-based / attribute-based access control (Section 14) |
| **WAF** | Web Application Firewall |

## 6. Trade-offs

| Chuno | Fayda | Kimat |
|---|---|---|
| Zyada security checks | Safe | Latency, friction, complexity |
| MFA | Account takeover kam | User friction |
| Har service mein mTLS | Internal traffic bhi secure | Cert management ka overhead |
| Strict access | Leak ka risk kam | Developer productivity kam |

**Balance:** Risk ke hisaab se (kitna sensitive data, kitna exposure). **Security ko requirement ke roop mein define karo**, afterthought nahi.

## 7. Real-world usage

- **HTTPS everywhere** web ka standard ban chuka hai.
- **"Sign in with Google"** jaise OAuth/OIDC logins (Section 14).
- **UPI jaise payment systems** device binding, PIN aur kai layers par kaam karte hain (general idea).
- Bade breaches ki post-mortems aksar misconfiguration, leaked credentials ya broken access control batati hain.

## 8. Code

**1) Password ko safely store karna (salted slow hash):**

```python
import hashlib
import hmac
import os

def hash_password(password: str):
    salt = os.urandom(16)                                   # har user ka random salt
    key = hashlib.scrypt(password.encode(), salt=salt, n=2**14, r=8, p=1)   # slow hash
    return salt, key                                        # DB mein dono save karo

def verify_password(password: str, salt: bytes, stored_key: bytes) -> bool:
    key = hashlib.scrypt(password.encode(), salt=salt, n=2**14, r=8, p=1)
    return hmac.compare_digest(key, stored_key)             # constant-time compare

salt, stored = hash_password("meri-secret-pass")
print(verify_password("meri-secret-pass", salt, stored))    # True
print(verify_password("galat-pass", salt, stored))          # False
```

(Production mein bcrypt/argon2 libraries ya framework ka built-in password hasher use karo.)

**2) SQL injection: galat vs sahi (`sqlite3`):**

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE users (id INTEGER, name TEXT, secret TEXT)")
db.executemany("INSERT INTO users VALUES (?, ?, ?)", [(1, "aman", "s1"), (2, "riya", "s2")])

user_input = "x' OR '1'='1"          # attacker ka input

# ❌ GALAT: string jodna. Attacker ki wajah se query badal gayi, saari rows aa gayi
unsafe = f"SELECT * FROM users WHERE name = '{user_input}'"
print("Unsafe :", db.execute(unsafe).fetchall())            # saare users leak!

# ✅ SAHI: parameterized query. Input sirf data hai, SQL ka hissa nahi
safe = "SELECT * FROM users WHERE name = ?"
print("Safe   :", db.execute(safe, (user_input,)).fetchall())   # [] (koi match nahi)
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| Security baad mein jodenge | Design ke time se |
| "Encryption = security" | Ek hissa. AuthN/AuthZ, validation, secrets bhi |
| Passwords plain text ya MD5/SHA-1 | Slow salted hash (bcrypt/scrypt/argon2) |
| Apna crypto khud banana | Proven libraries use karo |
| Client par validation/authorization pe bharosa | Server par hamesha |
| Secrets git/code mein | Secrets manager |
| Sabko admin access "convenience" ke liye | Least privilege |
| Logs mein PII/tokens | Redact karo |
| "Internal network safe hai" | Zero Trust soch |
| Authentication ho gaya to authorization bhi | Har request par authz check (IDOR) |

## 10. Interview Corner

**Q1. CIA triad kya hai?**
> "Confidentiality (sirf authorized log dekhein), Integrity (data chheda na jaa sake), Availability (authorized users ko service mile). Security ke teen core goals."

**Q2. Authentication aur authorization mein difference?**
> "Authentication batata hai tum kaun ho (login), authorization batata hai tum kya kar sakte ho (permissions). Pehle AuthN phir AuthZ. HTTP mein 401 aur 403."

**Q3. Passwords kaise store karte ho?**
> "Plain text kabhi nahi. Har user ke liye random salt ke saath slow hashing algorithm jaise bcrypt, scrypt ya argon2 se hash karke store karta hoon, taaki DB leak hone par bhi passwords recover karna mushkil ho."

**Q4. Defense in depth kya hai?**
> "Security ki kai layers: edge (WAF, rate limiting), network (private subnets), application (authN/authZ, validation), data (encryption, least privilege), aur ops (secrets, audit). Ek layer toote to baaki bachaati hain."

**Q5. SQL injection se kaise bachte hain?**
> "Parameterized queries ya prepared statements, input validation, ORM ka sahi use, aur DB user ko least privilege. User input ko kabhi SQL string mein seedha concatenate nahi karte."

**Q6. Data ko encrypt kahan-kahan karoge?**
> "In transit TLS se, at rest DB aur object storage mein encryption se, aur keys ko KMS jaise key management service mein. Sensitive fields ke liye extra field-level encryption ya tokenization."

**Q7. HLD mein security kaise cover karoge?**
> "Authentication API gateway par, authorization har service par, TLS, encryption at rest, rate limiting aur WAF edge par, secrets management, audit logging, network isolation (DB private subnet), aur PII compliance."

**Q8. Card payment data ko kaise handle karoge?**
> "Khud store karne se bachta hoon. Payment gateway ki tokenization use karta hoon taaki raw card data mere systems se na guzre, jisse PCI-DSS scope kam hota hai."

**Follow-up / trap:**
- *"JWT use kiya to secure ho gaya?"* → Nahi. Token ki expiry, signature verification, secure storage, revocation, aur HTTPS bhi chahiye. (Section 14.)
- *"HTTPS laga diya, ab sab safe?"* → Sirf transit protect hota hai. App-level bugs (injection, broken access control), data at rest aur secrets alag hain.
- *"Internal services ke beech TLS kyun, network private hai?"* → Zero Trust: attacker andar aa gaya (ya insider) to internal traffic bhi padh/badal sakta hai. Sensitive traffic ke liye mTLS.

**Design mein kaise bring karein:**
> "Main security ko NFR ke roop mein shuru mein hi list karunga: auth model, encryption in transit/at rest, rate limiting, secrets, audit aur PII/compliance, aur har component par 'attack ho to kya' poochunga."

## 11. Quick Revision

- **CIA:** Confidentiality, Integrity, Availability.
- **AuthN = kaun ho (401). AuthZ = kya kar sakte ho (403).**
- **Defense in depth, least privilege, never trust client, secure by default.**
- **Passwords: salted slow hash (bcrypt/scrypt/argon2).** SQLi: **parameterized queries.**
- **TLS in transit, encryption at rest, secrets manager, audit logs, rate limiting.**
- Card data: **tokenization (PCI-DSS)**. Personal data: **GDPR/DPDP**. Detail: **Section 14**.

---
---

# 3.9 Capacity Estimation (Back-of-the-Envelope: Traffic, Storage, Bandwidth)

> Roadmap ke teen/chaar topics (Capacity Estimation, Back-of-the-Envelope Calculations, Traffic/Storage/Bandwidth Estimation) closely related hain, isliye ek **grouped note**. Isme **numbers cheat-sheet**, formulas, aur do worked examples hain. HLD case studies (Section 22) mein har system ki estimation isi method se hogi.

## 1. Ye kya hai? (Simple definition)

**Capacity estimation / back-of-the-envelope calculation** ka matlab hai: **kuch simple assumptions aur round numbers se jaldi andaza lagana** ki system ko **kitna traffic (QPS), kitna storage, kitna bandwidth, kitni memory aur kitne servers** chahiye honge. **Exact answer nahi, sahi order of magnitude** (10 se 1000 ka farak pakadna).

## 2. Real-life analogy

**Shaadi ka caterer:**
- 500 mehmaan aayenge. Har ek lagbhag 400 gram khana khaayega → ~200 kg khana.
- Sab ek saath nahi aate, par **peak time** (8-9 baje) par 60% log ek saath. To utne counters, utne waiters.
- Caterer **exact gram** nahi nikaalta. Usse **rough andaza** chahiye taaki na khana kam pade, na bekaar jaaye.

Design se pehle yahi karna hai: **"kitna aayega?" ka andaza**, taaki sahi size ka system banao.

## 3. Ye zaroori kyun hai? (Problem it solves)

- Estimation se pata chalta hai ki **kaun si cheez bottleneck banegi**: storage? bandwidth? DB writes? Isi se **design decisions** nikalte hain.
  - Write QPS chhota (100/sec) → single DB chalega. Write QPS 1 lakh/sec → sharding/queue chahiye.
  - Storage 50 GB → ek DB. 50 PB → distributed object storage.
  - Egress 50 Gbps → CDN zaroori.
- Interview mein ye dikhata hai ki tum **numbers se sochte ho**, hawa mein nahi.
- Real kaam mein: infra cost aur capacity planning.

## 4. Kaise kaam karta hai? (How it works)

### A. Numbers jo yaad rakhne hain (cheat-sheet)

**Powers aur units:**

| Power | Approx value | Naam | Storage unit |
|---|---|---|---|
| 10³ (≈2¹⁰) | Hazaar (thousand) | K | **KB** |
| 10⁶ (≈2²⁰) | 10 lakh (million) | M | **MB** |
| 10⁹ (≈2³⁰) | 100 crore (billion) | B / G | **GB** |
| 10¹² (≈2⁴⁰) | Trillion | T | **TB** |
| 10¹⁵ (≈2⁵⁰) | Quadrillion | P | **PB** |

(Estimation mein 1 KB = 1000 B maan lo. Fark chhota hai.)

**Time (sabse kaam ka trick):**

| | Seconds | Shortcut |
|---|---|---|
| 1 din | 86,400 | **≈ 10⁵ (1 lakh)** |
| 1 mahina (30 din) | 2,592,000 | ≈ 2.6 × 10⁶ |
| 1 saal | 31,536,000 | ≈ 3 × 10⁷ |

**QPS ka shortcut:** `QPS ≈ requests_per_day / 10⁵`. (Ye thoda kam deta hai, ~14%, kyunki 86,400 < 10⁵. Interview mein chalta hai. Exact chahiye to 86,400.)

| Daily requests | ≈ Average QPS |
|---|---|
| 1 million (10 lakh) | ~12 |
| 10 million (1 crore) | ~120 |
| 100 million (10 crore) | ~1,200 (1.2k) |
| 1 billion (100 crore) | ~12,000 (12k) |
| 10 billion | ~120,000 (1.2 lakh) |

**Data sizes (approx):**

| Cheez | Size |
|---|---|
| 1 ASCII character | 1 byte |
| UTF-8 character | 1 se 4 bytes (Hindi/Devanagari aksar **3 bytes**) |
| int / float | 4 bytes |
| bigint / long / double / timestamp | 8 bytes |
| UUID | 16 bytes (binary) / 36 bytes (text) |
| IPv4 address | 4 bytes |
| Chhota DB row / record | ~100 B se 1 KB |
| Tweet-jaisa text post | ~300 B (metadata ke saath ~1 KB tak) |
| Chat message (text + metadata) | ~100-200 B |
| Profile photo / thumbnail | ~100 KB |
| Compressed web photo | ~200 KB se 1 MB |
| Phone ki original photo (JPEG) | ~2-5 MB |
| 1 min audio (MP3 128 kbps) | ~1 MB |
| 1 min video | ~10-50 MB (quality par depend: 720p se 1080p) |

**Bits vs Bytes (trap!):** 1 Byte = 8 bits. Network bandwidth **bits** mein: `1 Gbps = 125 MB/s`. `Mbps` (bits) aur `MBps` (bytes) mix mat karo.

**Latency numbers (Part 1B se):** RAM ~100 ns · SSD random read ~100 µs · same-DC round trip ~0.5 ms · cross-region ~100 ms+.

**Component capacity (ROUGH order-of-magnitude, bahut kuch hardware, workload aur tuning par depend karta hai. Asli system ko benchmark karo!):**

| Component | Approx capacity (ek node) |
|---|---|
| App server (typical API, DB calls ke saath) | ~ hazaaron RPS tak (kai hundred se kuch hazaar typical) |
| Nginx / reverse proxy (static ya proxy) | ~ kai 10,000 RPS |
| PostgreSQL / MySQL (primary, simple queries) | ~ hazaaron se ~10k+ QPS (writes kam) |
| Redis (single node, simple commands) | ~ 1 lakh ops/sec ke aas-paas |
| Kafka broker | ~ kai 100 MB/s throughput |
| SSD | ~ 10k se lakhon IOPS |
| Server NIC (cloud) | 1 / 10 / 25 Gbps typical |
| Typical cloud instance | 4-16 cores, 16-64 GB RAM |

### B. Estimation ke steps (framework)

```
1. ASSUMPTIONS    ──► DAU, actions per user, read:write ratio, item size, retention (state karo!)
2. TRAFFIC        ──► Daily → avg QPS → PEAK QPS (×2-3)
3. STORAGE        ──► items/day × size × retention × replication (+ overhead)
4. BANDWIDTH      ──► QPS × size × 8  (ingress aur egress alag)
5. MEMORY/CACHE   ──► hot data (≈20%) ko RAM mein
6. SERVERS        ──► peak QPS / (per-server capacity × utilization) + redundancy
7. SANITY CHECK   ──► Number realistic hai? Design par kya asar?
```

### C. Traffic estimation

```
Daily requests   = DAU × actions per user per day
Average QPS      = Daily requests / 86,400   (ya ≈ /10⁵)
Peak QPS         = Average QPS × peak factor
Read QPS / Write QPS  = read:write ratio se split
```

- **Peak factor:** aam consumer apps mein **2-3x** maan lo (traffic din mein ek time par bhaari hota hai). **Events** (IPL match, flash sale, Tatkal 10 AM) mein **10x ya zyada** ho sakta hai, unke liye alag plan.
- **Read:write ratio:** social/content apps mein reads bahut zyada (jaise 100:1, **assumption batao**). Chat mein lagbhag 1:1. Payments mein writes important.

### D. Storage estimation

```
Storage per day  = new items per day × size per item
Total storage    = per day × 365 × retention years × replication factor
                   (+ 20-50% index/metadata/overhead buffer, workload par depend)
```

- **Replication factor ~3** maan lo (DBs mein aam). Object stores (jaise S3) **erasure coding** se kam overhead rakhte hain, exact design par depend.
- **Retention:** kitne saal data rakhna? Hot vs cold storage alag hota hai.
- **Growth:** Data aur users badhte hain, isliye buffer rakho (jaise 2-3x over 3-5 saal).
- **Text vs media:** Media (photos/video) storage ka bada hissa leta hai, aksar metadata ke 100-1000x. Alag object storage mein jaata hai.

### E. Bandwidth estimation

```
Ingress (upload)   = write QPS × item size × 8   (bits/sec)
Egress (download)  = read QPS × served size × 8
```

- **Egress aksar bada** hota hai (reads zyada). **Cloud mein egress paid** hota hai (lagbhag $0.05-0.10 per GB ke aas-paas, provider aur region par depend, approximate), isliye **CDN** use karke origin ka egress kam karte hain.
- Replication, inter-AZ aur cache-fill ka internal traffic bhi hota hai (kai baar bhoola jaata hai).

### F. Memory / Cache estimation

**80/20 rule (Pareto):** Aksar ~20% data par ~80% reads aate hain. To **daily read data ka ~20%** cache mein rakho:

```
Cache memory ≈ 0.2 × (daily reads × size per item)
```

Phir isse Redis nodes ki sankhya nikaalo (node = 16-64+ GB RAM, thoda overhead aur replicas bhi).

### G. Servers ki sankhya

```
Servers = Peak QPS / (per-server RPS × target utilization)   + redundancy (N+1 ya N+2, kai AZ)
```

- **Utilization 60-70%** par target (note 3.6, queueing).
- **Concurrency (Little's Law):** `L = QPS × latency`. 35k QPS × 0.1 s = **3,500 in-flight requests**, ye threads/async capacity aur connection pools tay karta hai.
- Connections-heavy systems (WebSocket) mein servers **connections** se tay hote hain: `servers = concurrent connections / connections per server`.

### H. Worked Example 1: Photo-sharing app (Instagram-jaisa, simplified)

**Assumptions (state karo!):**
- 1 crore (10M) photos upload per day.
- Read:write = **100:1** → 100 crore (1B) photo views per day.
- Stored photo (saare variants milake) avg **500 KB**. Feed mein serve hone wali photo avg **200 KB**.
- Metadata per photo **1 KB**. Retention **5 saal**. Replication **3x**. Peak factor **3x**.
- App server ~2,000 RPS, 60% utilization target.

**Calculations (neeche ka code yehi number deta hai):**

| Cheez | Hisaab | Result |
|---|---|---|
| **Write QPS** | 10M / 86,400 | ~116/s avg, **~350/s peak** |
| **Read QPS** | 1B / 86,400 | ~11,600/s avg, **~35,000/s peak** |
| **Storage / din** | 10M × 500 KB | **~5 TB/din** |
| **Storage 5 saal × 3** | 5 TB × 365 × 5 × 3 | **~27 PB** (erasure coding se kam) |
| **Metadata / din** | 10M × 1 KB | ~10 GB/din (~3.65 TB/saal) |
| **Ingress bandwidth** | 116 × 500 KB × 8 | ~460 Mbps avg, ~1.4 Gbps peak |
| **Egress bandwidth** | 11,600 × 200 KB × 8 | **~18.5 Gbps avg, ~55 Gbps peak** |
| **Cache (metadata)** | 20% × (1B × 1 KB = 1 TB) | ~200 GB → ~4-6 Redis nodes (64 GB) + replicas |
| **App servers** | 35,000 / (2,000 × 0.6) | ~30 servers (+ redundancy) |
| **In-flight requests** | 35,000 × 0.1 s | ~3,500 concurrent |

**Isse design kya nikalta hai? (asli maksad)**

1. **Write QPS chhota (~350/s peak)** → metadata DB ke liye single primary + replicas kaafi, writes ke liye sharding abhi zaroori nahi.
2. **Read QPS bada (~35k/s)** → cache aur **CDN** zaroori. Read replicas.
3. **Storage 5 TB/din** → photos **DB mein nahi**, **object storage (S3-jaisa)** mein. Metadata DB mein (chhota).
4. **Egress ~55 Gbps peak** → **CDN ke bina impossible/mehnga.** Agar CDN 90% hit kare to origin ko ~5-6 Gbps.
5. **Metadata ~3.65 TB/saal** → shuru mein ek bada replicated DB, baad mein sharding.

> Ye hai estimation ka asli faayda: **numbers se architecture ke faisle nikalna.**

### I. Worked Example 2: Chat app (short)

**Assumptions:** 10 crore (100M) DAU, har ek ~40 messages/din. Message ~200 B (text + metadata). 30% users peak par online. Retention 5 saal, replication 3x.

| Cheez | Hisaab | Result |
|---|---|---|
| Messages / din | 100M × 40 | **4 billion/din** |
| **Write QPS** | 4B / 86,400 | **~46k/s avg, ~140k/s peak** |
| Storage / din | 4B × 200 B | ~800 GB/din |
| Storage 5 saal × 3 | 800 GB × 365 × 5 × 3 | **~4.4 PB** |
| Bandwidth | 46k × 200 B × 8 | ~74 Mbps avg (chhota, text hai) |
| **Concurrent connections** | 30% × 100M | **~3 crore (30M) WebSocket connections** |
| Connection servers | 30M / 100k per server (assumption) | **~300 servers** |

**Insight:** Chat mein bottleneck **bandwidth nahi**, balki **persistent connections (30M!)** aur **high write throughput (140k/s)** hai. To WebSocket gateway layer, pub/sub backplane (Part 1B) aur write-optimized store (jaise Cassandra, Section 5) soch-ne wale hain. Media (photos/video) alag object storage mein, text se kahin zyada.

(Group chat mein **fan-out** deliveries multiply karti hai, wo alag se estimate hota hai. URL Shortener, Twitter, Uber, YouTube ki estimation Section 22 mein.)

### J. Interview mein estimation kaise present karein

1. **Pehle assumptions bolo** aur confirm karo: "DAU 10 crore, read:write 100:1 maan raha hoon."
2. **Round numbers use karo.** 86,400 ko 10⁵, 1.15 ko 1. Interviewer ko speed chahiye, calculator-precision nahi.
3. **Units likho.** Hamesha. (B vs b, KB vs MB.)
4. **Peak factor aur replication** mat bhoolo.
5. **Har result ko design se jodo:** "isliye CDN," "isliye object storage."
6. **Sanity check:** "5 TB/din? Realistic hai, photo app ke liye."
7. **Time-box: 3-5 minute.** Estimation lambi na khinche.

## 5. Types / Variants / Key concepts

| Estimation | Kya nikalta hai | Kaun si design decision |
|---|---|---|
| **Traffic (QPS)** | Avg + peak reads/writes | Scaling, caching, sharding |
| **Storage** | Daily/yearly/total | DB vs object store, sharding, retention |
| **Bandwidth** | Ingress/egress | CDN, compression, network |
| **Memory** | Cache size | Redis nodes, eviction |
| **Servers** | App/connection servers | Cost, autoscaling, redundancy |
| **Cost** (bonus) | Infra bill ka andaza | Build vs buy, architecture choice |

## 6. Trade-offs

| Decision | Note |
|---|---|
| **Precision vs speed** | Interview mein order of magnitude kaafi. Zyada precision time waste |
| **Conservative vs optimistic assumptions** | Capacity planning mein thoda conservative (peak, growth), warna outage. Par over-provisioning mehnga |
| **Average vs peak** | Peak par size karo, average par nahi |
| **Estimate vs measure** | Estimate design ke liye, **load test** se validate |

## 7. Real-world usage

- Companies **capacity planning** karti hain: expected growth + events (festival sales, IPL) ke liye pehle se capacity, aur **load testing** se validate.
- Cloud mein **cost estimation** (calculators) design decisions ka hissa hota hai.
- Design docs mein "Scale & Capacity" section hota hai.

## 8. Code

**Reusable estimator** (neeche ka output upar ki tables se match karta hai). Standard library hi kaafi hai.

```python
import math

SECONDS_PER_DAY = 86_400

def human(n: float, unit: str = "B") -> str:
    """Bade numbers ko padhne layak banao (decimal units: 1 KB = 1000 B)."""
    for prefix in ["", "K", "M", "G", "T", "P"]:
        if abs(n) < 1000:
            return f"{n:.1f} {prefix}{unit}"
        n /= 1000
    return f"{n:.1f} E{unit}"

def estimate(daily_writes, read_write_ratio, stored_size_bytes, served_size_bytes,
             retention_years=5, replication=3, peak_factor=3,
             server_rps=2000, target_utilization=0.6):
    daily_reads = daily_writes * read_write_ratio

    # ---- Traffic ----
    write_qps = daily_writes / SECONDS_PER_DAY
    read_qps = daily_reads / SECONDS_PER_DAY
    peak_write_qps = write_qps * peak_factor
    peak_read_qps = read_qps * peak_factor

    # ---- Storage ----
    storage_per_day = daily_writes * stored_size_bytes
    storage_total = storage_per_day * 365 * retention_years * replication

    # ---- Bandwidth (bits per second) ----
    ingress_bps = write_qps * stored_size_bytes * 8
    egress_bps = read_qps * served_size_bytes * 8

    # ---- Servers (read path ke liye) ----
    effective_rps = server_rps * target_utilization
    servers = math.ceil(peak_read_qps / effective_rps)

    print(f"Daily writes           : {human(daily_writes, '')}")
    print(f"Daily reads            : {human(daily_reads, '')}")
    print(f"Write QPS (avg / peak) : {write_qps:,.0f} / {peak_write_qps:,.0f}")
    print(f"Read  QPS (avg / peak) : {read_qps:,.0f} / {peak_read_qps:,.0f}")
    print(f"Storage / day          : {human(storage_per_day)}")
    print(f"Storage {retention_years}y x{replication} copies  : {human(storage_total)}")
    print(f"Ingress (avg / peak)   : {human(ingress_bps, 'bps')} / {human(ingress_bps * peak_factor, 'bps')}")
    print(f"Egress  (avg / peak)   : {human(egress_bps, 'bps')} / {human(egress_bps * peak_factor, 'bps')}")
    print(f"App servers (peak read): ~{servers}  (har ek {server_rps} RPS, {int(target_utilization*100)}% utilization par)")

print("=== Photo-sharing app ===")
estimate(daily_writes=10_000_000, read_write_ratio=100,
         stored_size_bytes=500_000, served_size_bytes=200_000)

print()
print("=== Chat app (messages) ===")
# Dhyan: chat mein servers connections se tay hote hain (Little's Law / connections per server),
# neeche ka 'App servers' number sirf request-rate ke hisaab se hai.
estimate(daily_writes=4_000_000_000, read_write_ratio=1,
         stored_size_bytes=200, served_size_bytes=200, server_rps=20_000)
```

**Actual output (maine chala ke check kiya):**

```
=== Photo-sharing app ===
Daily writes           : 10.0 M
Daily reads            : 1.0 G
Write QPS (avg / peak) : 116 / 347
Read  QPS (avg / peak) : 11,574 / 34,722
Storage / day          : 5.0 TB
Storage 5y x3 copies  : 27.4 PB
Ingress (avg / peak)   : 463.0 Mbps / 1.4 Gbps
Egress  (avg / peak)   : 18.5 Gbps / 55.6 Gbps
App servers (peak read): ~29  (har ek 2000 RPS, 60% utilization par)

=== Chat app (messages) ===
Daily writes           : 4.0 G
Daily reads            : 4.0 G
Write QPS (avg / peak) : 46,296 / 138,889
Read  QPS (avg / peak) : 46,296 / 138,889
Storage / day          : 800.0 GB
Storage 5y x3 copies  : 4.4 PB
Ingress (avg / peak)   : 74.1 Mbps / 222.2 Mbps
Egress  (avg / peak)   : 74.1 Mbps / 222.2 Mbps
App servers (peak read): ~12  (har ek 20000 RPS, 60% utilization par)
```

(Chat ke "App servers ~12" par dhyan mat do. Chat ka asli server count connections se aata hai, upar table mein ~300.)

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| Assumptions bataye bina numbers | Pehle assumptions state + confirm |
| **Average par design** | Peak (×2-3, events par 10x+) par |
| **Replication/backups bhool jaana** | Storage × 3 (ya erasure coding), backups alag |
| **Bits aur bytes mix** | Mbps (bits) vs MBps (bytes), 8x |
| Bahut precise calculation mein time lagana | Round numbers, order of magnitude |
| Units na likhna | Hamesha units |
| Read:write ratio assume na karna | Ye traffic aur design dono badal deta hai |
| Estimate ko design se na jodna | Har number ka matlab batao: "isliye CDN/sharding" |
| Media aur text ek jaisa maanna | Media storage/bandwidth ka bada hissa, alag treat karo |
| Utilization 100% maan ke servers | 60-70% par, redundancy ke saath |
| Estimation ke baad load test na karna (real kaam mein) | Estimate + measure dono |
| Indexes, metadata, growth ignore | 20-50% buffer aur growth plan |

## 10. Interview Corner

**Q1. Capacity estimation kyun karte hain?**
> "Taaki pata chale ki traffic, storage, bandwidth aur servers ki scale kya hai, aur usse bottleneck aur design decisions (cache, CDN, sharding, object storage) nikal sakein. Interview mein ye dikhata hai ki hum numbers se reasoning karte hain."

**Q2. 10 crore DAU, har user din mein 10 requests karta hai. QPS kya hoga?**
> "Daily requests = 10 crore × 10 = 100 crore (1 billion). Average QPS = 1B / 86,400 ≈ 11.6k, round karke ~12k. Peak 3x maan ke ~35k QPS."

**Q3. Twitter-jaisa system, 50 crore tweets/din, har tweet ~300 bytes. Storage?**
> "50 crore × 300 B = ~150 GB/din text. Saal mein ~55 TB, 3x replication ke saath ~165 TB/saal. Par media (photos/video) text se kahin zyada hogi: agar 10% tweets mein 500 KB image ho to 5 crore × 500 KB = ~25 TB/din, wo dominate karega aur object storage mein jaayegi."

**Q4. Bandwidth estimate kaise karte ho? Bits aur bytes ka dhyan?**
> "QPS × payload size × 8 se bits/sec. Ingress aur egress alag nikalta hoon, egress aam taur par bada. Mbps bits mein hai, MBps bytes mein, 8x ka farak. 1 Gbps = 125 MB/s. Egress bada ho to CDN."

**Q5. Peak traffic kaise maante ho?**
> "Average se 2-3x (consumer apps mein din ke ek hisse mein concentration), aur known events (sale, IPL, Tatkal) ke liye 10x ya zyada alag plan. Interviewer se traffic pattern bhi poochta hoon."

**Q6. Kitne servers chahiye?**
> "Peak QPS ko per-server capacity × target utilization (~60-70%) se divide karta hoon, phir redundancy (N+1 ya N+2, kai AZ) jodta hoon. Per-server capacity load test se. Connection-heavy systems mein concurrent connections / connections per server."

**Q7. Estimation se design par kya asar padta hai? Example do.**
> "Agar write QPS chhota hai par reads bade, to cache aur read replicas. Agar storage petabytes mein hai to object storage aur sharding. Agar egress bahut zyada hai to CDN. Chat mein ~3 crore concurrent connections hain, to WebSocket gateway aur pub/sub design ka core ban jaate hain."

**Q8. Estimation kitni accurate honi chahiye?**
> "Order of magnitude sahi ho (10 se 1000 ka farak pakadna). Exact nahi, assumptions clear aur reasonable honi chahiye. Real systems mein estimate ko load testing aur monitoring se validate karte hain."

**Follow-up / trap:**
- *"86,400 use karoge ya 10⁵?"* → Interview mein 10⁵ shortcut (≈14% under-estimate), par bolo ki exact 86,400 hai aur margin ke liye peak factor already hai.
- *"3x peak factor kahan se aaya?"* → Assumption hai, aur ye maanna aur confirm karna theek hai. Traffic pattern ke hisaab se badalta hai. Interviewer se poochho ya conservative maano.
- *"Storage mein kya kya shamil karoge?"* → Raw data × replication + index/metadata overhead + backups + growth buffer. Hot aur cold tiers alag.
- *"Bandwidth sirf client-server hai?"* → Nahi. Replication, inter-AZ, cache fill aur service-to-service traffic bhi.

**Design mein kaise bring karein:**
> "Design se pehle main 3-4 minute quick estimation karunga: QPS (avg/peak), storage per year, bandwidth, aur cache size. Phir har number ko ek design decision se jodunga, jaise 'peak reads 35k hain isliye cache aur CDN, storage 5 TB/din hai isliye object store.'"

## 11. Quick Revision

- **1 din ≈ 10⁵ sec.** **QPS ≈ daily requests / 10⁵.** (1B/din ≈ 12k QPS.)
- **Peak = 2-3x avg** (events mein 10x+). **Utilization 60-70%.**
- **Storage = items/day × size × 365 × years × replication (3)** + overhead + growth.
- **Bandwidth = QPS × size × 8** (bits!). Egress bada → **CDN**.
- **Cache ≈ 20% of daily reads (80/20).** **Servers = peak QPS / (RPS × util)** + redundancy.
- **Little's Law:** concurrency = QPS × latency.
- Har number → ek **design decision**. Assumptions bolo, round numbers, units likho.

---
---

# Section 3: One-Page Master Cheat-Sheet

## Availability (nines)

| Availability | Downtime / saal | Downtime / mahina |
|---|---|---|
| 99% | ~3.65 din | ~7.2 ghante |
| 99.9% | ~8.76 ghante | ~44 min |
| 99.99% | ~52.6 min | ~4.4 min |
| 99.999% | ~5.3 min | ~26 sec |

## Formulas ek jagah

| Kya | Formula |
|---|---|
| Availability | `Uptime / (Uptime + Downtime)` = `MTBF / (MTBF + MTTR)` |
| Serial availability | `a1 × a2 × a3` (ghatti hai) |
| Parallel availability | `1 − (1−a1)(1−a2)` (badhti hai) |
| Amdahl's Law | `1 / ((1−p) + p/n)`, max = `1/(1−p)` |
| Tail amplification | `1 − (1−p)^N` |
| Little's Law | `L = λ × W` (concurrency = rate × latency) |
| Avg QPS | `daily requests / 86,400` (≈ `/10⁵`) |
| Peak QPS | `Avg QPS × (2 se 3)` |
| Storage | `items/day × size × 365 × years × replication` |
| Bandwidth | `QPS × size × 8` (bits/sec) |
| Cache | `≈ 0.2 × daily read data` |
| Servers | `Peak QPS / (per-server RPS × 0.6)` + redundancy |

## Numbers ek jagah

| | |
|---|---|
| 1 din | ≈ 86,400 s ≈ 10⁵ s |
| 1 saal | ≈ 3 × 10⁷ s |
| 1 Gbps | 125 MB/s |
| RAM / SSD / same-DC / cross-region | ~100 ns / ~100 µs / ~0.5 ms / ~100 ms+ |
| Chat message / photo / 1 min video | ~200 B / ~200 KB-1 MB / ~10-50 MB |

## NFR → design lever (note 3.1 recap)

Read-heavy → **cache/CDN/replicas** · Write-heavy → **sharding/queues** · High availability → **redundancy/multi-AZ/failover** · Strong consistency → **single leader/quorum/transactions** · Spiky → **autoscaling/queue buffering/rate limiting** · Large data → **object storage/sharding** · Global → **multi-region/CDN** · Security → **encryption/RBAC/audit**.

## Section 3 ke 10 sabse zaroori takeaways

1. **FR = kya, NFR = kitna achha.** Design NFR se nikalta hai. Pehle requirements aur scale clarify karo.
2. **Scalability:** bottleneck hi limit hai. Vertical pehle, horizontal long-term, app tier stateless, **DB sabse mushkil**.
3. **Availability:** nines yaad karo. **Serial multiply, parallel redundancy**, MTTR kam karo, DB/LB ko bhi redundant rakho.
4. **Fault vs failure.** SPOF hatao, failure maan ke design karo. **Replication ≠ backup.**
5. **Reliability ≠ availability** (sahi kaam vs up).
6. **Maintainability:** operability, simplicity, evolvability. Accidental complexity hatao.
7. **Latency ≠ throughput.** **Percentiles (p99)**, average nahi. Tail amplification aur **Little's Law**. Utilization 60-70%.
8. **Consistency:** ACID-C ≠ CAP-C. Strong paisa/inventory ke liye, eventual likes/feeds ke liye. **Read-your-writes** fix.
9. **Durability:** ack kab dete ho (WAL+fsync, replicas, multi-AZ). Durability ≠ availability.
10. **Estimation:** assumptions bolo, round numbers, peak ×3, replication ×3, bits vs bytes, aur **har number ko design decision se jodo**.

## Self-check (bina dekhe jawab do)

1. Ek URL shortener ke liye 5 functional aur 5 non-functional requirements measurable roop mein likho.
2. Vertical vs horizontal scaling kab? Amdahl's Law kya limit batata hai?
3. 99.99% availability ka monthly downtime? Do 99% servers parallel mein kitna dete hain, aur kab ye math tootta hai?
4. LB (99.99%) + 3 app servers (99%, parallel) + ek DB (99.9%). Overall availability aur sabse kamzor kadi?
5. Reliability aur availability mein fark, ek example ke saath. Fault aur failure?
6. p50 = 50 ms, p99 = 2 s. Average kyun galat? 100 backend calls fan-out mein p99 slow ho to kitne % requests affect?
7. 2,000 RPS aur 150 ms latency. Little's Law se concurrent requests? DB connection pool size kaise nikaloge?
8. User ne profile badla par refresh par purana dikha. Kyun, aur kaise fix?
9. 5 crore (50M) DAU, har user 20 requests/din, read:write 50:1, item 2 KB, 3 saal retention, 3x replication. QPS, storage, egress nikalo.
10. Chat app mein bottleneck bandwidth kyun nahi, connections kyun? Isse kaunse design decisions nikalte hain?

---

**Section 3 complete.** ✅
**Next: Section 4, Networking & Communication.** (HTTP Methods, Status Codes, Headers (grouped), Cookies & Sessions, TLS/SSL, REST APIs (naya angle), GraphQL, gRPC, SSE, Long Polling, API Versioning, API Rate Limiting, Connection Pooling, Keep-Alive.)
