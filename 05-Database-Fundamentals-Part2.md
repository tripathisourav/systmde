# 05 — Database Fundamentals (Part 2 of 3): NoSQL Databases

> **Part 5B covers:** NoSQL Overview · Document Databases · Key-Value Stores · Wide-Column Stores · Graph Databases · MongoDB · Cassandra · DynamoDB
> **Previous (Part 5A):** Relational Databases (SQL, keys, joins, indexing, B+ Tree, query optimization, transactions & ACID, normalization)
> **Next (Part 5C):** Database Internals (Storage Engines, WAL, MVCC, Locking, Isolation Levels) + Database Design Decisions (SQL vs NoSQL, Schema Design, Read-/Write-Heavy Workloads, Data Modeling)

---

## Is part ka roadmap

| # | Note | Kya milega | Depth |
|---|---|---|---|
| 5.9 | NoSQL Overview | Kyun aaya, 4 types, BASE, query-first modeling | Full |
| 5.10 | Document Databases | Embed vs reference, indexing, kab use karein | Full |
| 5.11 | Key-Value Stores | Redis ke data structures (asli demo), key design | Full |
| 5.12 | Wide-Column Stores | Partition key, clustering key, LSM, query-first tables | Full |
| 5.13 | Graph Databases | Nodes/edges, traversal, SQL se farak (asli recursive CTE) | Medium |
| 5.14 | MongoDB | Replica set, sharding, shard key, write/read concern | Full |
| 5.15 | Cassandra | Ring, RF, tunable consistency (quorum), tombstones | Full |
| 5.16 | DynamoDB | PK/SK, GSI, capacity (RCU/WCU), hot partition, transactions | Full |

**Numbering:** Part 5A ke baad `5.9` se jaari.

**Ye part kaise banaya aur kya "asli" hai (seedhi baat):**

| Cheez | Kaise test hua |
|---|---|
| **Redis** | **Asli Redis server** (Ubuntu package) par chalaya, outputs asli hain |
| **Graph traversal** | **Asli PostgreSQL** (recursive CTE) par chalaya |
| **DynamoDB code** | `boto3` code **moto emulator** par chalaya (API semantics asli jaise, par asli AWS ki throttling, latency, limits emulate nahi hote) |
| **MongoDB code** | **mongomock** (in-memory mock) par chalaya. **Asli MongoDB server par nahi** |
| **Cassandra ring/quorum** | Meri **apni Python simulation** (concept samjhane ke liye, asli Cassandra nahi) |
| **CQL aur Cypher** | Sirf reference ke liye, **run nahi kiya** |

Jahan "asli run" likha hai wahan sachmuch us tool ka output hai. Baaki jagah note mein clearly bataya hai.

**Repeated topics ka rule:** **Consistent hashing** ka full note Section 19 mein hoga (yahan sirf ring ka intuition). **CAP/PACELC, replication, quorum** Section 8 mein. **LSM tree, WAL, MVCC, storage engines** Part 5C mein. **SQL vs NoSQL ka final decision framework** Part 5C mein.

---
---

# 5.9 NoSQL Overview

## 1. Ye kya hai? (Simple definition)

**NoSQL ("Not Only SQL")** un databases ka group hai jo **relational table model ke bajaye** alag data models use karte hain (documents, key-value, wide-column, graph) aur aam taur par **horizontal scaling, flexible schema aur specific access patterns** ke liye bane hain.

> **NoSQL = "SQL nahi chahiye" nahi hai.** Matlab: har problem ke liye ek hi tarah ka database nahi, **kaam ke hisaab se sahi database.**

## 2. Real-life analogy

**Mall ya sabzi mandi:** Ek hi dukaan mein sab kuch nahi bikta. Dairy alag, kirana alag, kapde alag, har dukaan apne saamaan ke liye **specialized**.

- **Document DB** = **patient ki file**: ek folder mein uski saari reports, prescriptions, history ek saath.
- **Key-Value** = **cloak room ka locker**: token number (key) do, saamaan (value) turant. Andar kya hai usse locker wale ko matlab nahi.
- **Wide-Column** = **bahut bada ledger**, har page ek account ka, aur page ke andar date ke hisaab se sorted entries.
- **Graph** = **rishton ka naksha**: kaun kisko jaanta hai, kaun kiska dost.

## 3. Ye zaroori kyun hai? (Problem it solves)

**NoSQL kyun aaya? 2000s ke web-scale problems:**

| RDBMS ki dikkat | NoSQL ka jawab |
|---|---|
| **Writes ek primary par** (vertical scaling ki limit) | **Built-in sharding**, kai nodes par writes |
| **Manual sharding** bahut mushkil | Partitioning database ka core feature |
| **Fixed schema**, migrations bhaari | **Flexible schema** (naye fields bina migration) |
| **Joins aur ACID** sharded setup mein mehnge | Joins hata ke, data **query ke hisaab se pehle se jodke** |
| **Availability** (primary fail = failover time) | **Multi-node, multi-region replication**, tunable consistency |
| Alag data shapes (JSON, graph) relational mein awkward | Natural data models |

**Pichhe ka itihaas (documented):** Google ka **Bigtable** paper (2006), Amazon ka **Dynamo** paper (2007: shopping cart ko hamesha available rakhna tha) aur Facebook ka **Cassandra** (Dynamo + Bigtable ke idea) ne is field ko shape kiya.

## 4. Kaise kaam karta hai? (How it works)

### NoSQL systems ke common design traits

```
 1. HORIZONTAL SCALE   : data ko partition key ke hash se kai nodes par baanto (sharding built-in)
 2. REPLICATION        : har partition ki kai copies (availability + read scale)
 3. QUERY-FIRST MODEL  : pehle socho "kaun si queries chalengi", phir table/collection design karo (denormalized)
 4. TUNABLE CONSISTENCY: kuch operations strong, kuch eventual (BASE soch)
 5. LIMITED JOINS      : joins nahi ya bahut limited, data pehle se jod ke rakho
 6. FLEXIBLE SCHEMA    : schema-on-read (par app ko structure sambhalna padta hai)
```

### 4 main types (aur 3 aur jo jaanne chahiye)

| Type | Data model | Examples | Sabse achha | Kamzor |
|---|---|---|---|---|
| **Document** | JSON/BSON documents, collections | **MongoDB**, Couchbase, Firestore | Nested, flexible entities (catalog, profiles, content) | Bahut relational data, cross-document transactions |
| **Key-Value** | key → value | **Redis**, **DynamoDB**, Memcached, etcd | Ultra-fast lookup by key (cache, sessions, counters) | Value ke andar query nahi |
| **Wide-Column** | Row key + dynamic columns, partitioned | **Cassandra**, HBase, Bigtable, ScyllaDB | Bahut zyada writes, time-series, query-per-table | Ad-hoc queries, joins, flexibility |
| **Graph** | Nodes + edges (relationships) | **Neo4j**, Amazon Neptune | Relationship-heavy queries (social, fraud, recommendations) | Bade scale par sharding mushkil |
| *Time-series* | Time-stamped metrics | InfluxDB, TimescaleDB, Prometheus | Metrics, IoT | General purpose nahi |
| *Search* | Inverted index | **Elasticsearch**, OpenSearch | Full-text search, logs | Primary store nahi |
| *Vector* | Embeddings similarity | pgvector, Pinecone, Milvus | AI/semantic search | Alag use case |

### BASE vs ACID

| | **ACID** (aam RDBMS) | **BASE** (aam NoSQL soch) |
|---|---|---|
| Full form | Atomicity, Consistency, Isolation, Durability | **B**asically **A**vailable, **S**oft state, **E**ventually consistent |
| Focus | Correctness | **Availability aur scale** |
| Consistency | Strong | Eventual (kai cases mein tunable) |

> **Dhyan:** BASE ek sochne ka tareeka hai, strict standard nahi. **Aaj ke NoSQL transactions bhi dete hain:** MongoDB multi-document ACID transactions (4.0+), DynamoDB `TransactWriteItems`. Fark ye hai ki unki cost aur limits hain, aur design mein unse bachna behtar.

### Query-first data modeling (sabse bada mindset shift)

```
 RELATIONAL (entity-first)                    NoSQL (query-first)
 1. Entities socho (users, orders)            1. ACCESS PATTERNS likho:
 2. Normalize karo                               "user ke latest 10 orders", "status ke hisaab se orders"
 3. Queries baad mein joins se                2. Har pattern ke liye key/table/collection design karo
                                              3. Data DENORMALIZE/duplicate karo, joins nahi
```

**Rule:** NoSQL mein **schema tumhari queries se aata hai.** Queries badli to model badalna padta hai. Isliye access patterns pehle clear hone chahiye.

### Ek hi data, chaar models (conceptual, run nahi kiya)

User **Aman** ke 2 orders:

```
 RELATIONAL : users(1, Aman) ──< orders(10, user_id=1), orders(11, user_id=1)      (join se jodte hain)

 DOCUMENT   : { "_id": 1, "name": "Aman", "orders": [ {"id": 10, "total": 500}, {"id": 11, "total": 1500} ] }

 KEY-VALUE  : "user:1"          → {"name": "Aman"}
              "user:1:orders"   → [10, 11]          (ya har order alag key)

 WIDE-COLUMN: PK = user_id (partition), CK = order_ts (sorted):
              (user=1) → [2026-12-01: {id:10, total:500}] [2026-12-05: {id:11, total:1500}]

 GRAPH      : (Aman:User) ─[PLACED]→ (Order10) ,  (Aman) ─[PLACED]→ (Order11)
```

### SQL vs NoSQL (preview; poora decision framework Part 5C mein)

| | **SQL (RDBMS)** | **NoSQL** |
|---|---|---|
| Schema | Fixed, enforced | Flexible |
| Relationships | Joins, FKs | Embedding/duplication, app-level |
| Transactions | Strong ACID (multi-row, multi-table) | Limited ya costly |
| Scaling | Vertical + replicas; sharding mushkil | **Horizontal (built-in)** |
| Queries | Powerful ad-hoc SQL | **Fixed access patterns** |
| Consistency | Strong | Tunable/eventual |
| Best for | Relational, transactional data | Massive scale, specific access patterns, flexible data |

### Polyglot persistence (real systems ka sach)

Ek system mein **kai alag databases**, har kaam ke liye sahi wala:

```
 PostgreSQL → orders, payments (ACID)       Redis → cache, sessions, rate limits
 Elasticsearch → search                     Cassandra/DynamoDB → feeds, events, high-write data
 S3 → media files                           Neo4j → recommendations/fraud graph (agar zaroori)
```

Trade-off: **operational complexity** (kai systems manage karna, data sync).

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Partition key** | Wo key jiske hash se tay hota hai data kis node par jaayega |
| **Hot partition** | Ek partition par bahut load (celebrity key). Design ki sabse badi galti |
| **Denormalization** | Data jaan bujhkar duplicate (query fast, writes complex) |
| **Schema-on-read** | Structure padhte waqt interpret hota hai. App ko schema sambhalna padta hai |
| **Eventual consistency** | Copies thodi der baad converge (note 3.7) |
| **Tunable consistency** | Per-request R/W ka level (Cassandra, DynamoDB) |
| **Polyglot persistence** | Kai databases, har kaam ke liye sahi |
| **Consistent hashing** | Nodes add/remove par kam data move karne wali partitioning (Section 19) |

## 6. Trade-offs

| NoSQL ke fayde | Nuksan |
|---|---|
| Horizontal scale, high write throughput | **Ad-hoc queries/joins nahi**, access patterns pehle se fix |
| Flexible schema, tez iteration | Schema app mein hai (inconsistent data ka risk) |
| High availability, multi-region | **Eventual consistency**, conflicts handle karna |
| Specialized data models | **Data duplication**, updates kai jagah |
| | Transactions limited/costly, tooling SQL jaisi mature nahi |

**Kab NoSQL:** Bahut bada scale ya write throughput, simple/known access patterns, flexible/nested data, global distribution, ya specialized model (graph, key-value cache).
**Kab nahi (default SQL):** Relational data, complex ad-hoc queries/reporting, multi-entity ACID transactions, aur jab scale ki zaroorat abhi nahi hai.

## 7. Real-world usage

- **Amazon Dynamo paper → DynamoDB**: shopping cart jaise "hamesha available" use case.
- **Google Bigtable → HBase/Cassandra family**: bade scale ke wide-column stores.
- **Redis/Memcached**: caching aur sessions (Facebook ka "Scaling Memcache" paper documented hai).
- **MongoDB** (catalogs, content, profiles), **Neo4j** (graph analysis), **Elasticsearch** (search/logs) alag alag niches mein.
- Zyadatar companies **polyglot** hain: SQL core + kuch NoSQL.

## 8. Code

Is overview note mein alag code nahi hai. **Upar ek hi data ke 4 models** ka comparison hai, aur har type ka asli code aage ke notes mein hai (Redis, MongoDB, DynamoDB, graph traversal).

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "NoSQL = schema nahi" | Schema app code mein shift hota hai. Validation lagao |
| "NoSQL hamesha SQL se tez/scalable" | Specific patterns par haan. Ad-hoc queries/joins par nahi |
| "NoSQL mein transactions nahi" | Ab hain (MongoDB, DynamoDB), par limits/cost ke saath |
| "Scale chahiye to NoSQL" | Pehle replicas, caching, partitioning. 1,000 users par NoSQL ka reason nahi |
| "MongoDB ko relational jaise use karna (har cheez reference + `$lookup`)" | Document model ka fayda khatam. Ya to embed karo ya SQL lo |
| Access patterns pehle se na socha | NoSQL ka sabse badi prerequisite |
| Hot partition ignore karna | Partition key ka design pehle |
| "NoSQL = ek hi type" | 4+ alag type, alag strengths |
| Hype/resume ke liye choose karna | Requirements se justify karo |

## 10. Interview Corner

**Q1. NoSQL kya hai? Kyun aaya?**
> "Non-relational databases jo document, key-value, wide-column aur graph jaise alag data models use karte hain. Web-scale par RDBMS ki limitations (single-primary writes, manual sharding, rigid schema) ki wajah se aaye, aur built-in horizontal scaling, flexible schema, aur high availability dete hain, trade-off mein joins aur strong consistency ki kuch limits ke saath."

**Q2. NoSQL ke types aur example use cases?**
> "Document (MongoDB: catalog, profiles), Key-Value (Redis/DynamoDB: cache, sessions, carts), Wide-Column (Cassandra: time-series, high-write feeds), Graph (Neo4j: social graph, fraud, recommendations)."

**Q3. SQL vs NoSQL kab kaun sa?**
> "Relational data, complex queries aur multi-entity transactions ke liye SQL default. Jab bahut bada write scale ya data volume, simple known access patterns, flexible/nested data, ya global distribution chahiye to NoSQL. Aksar dono (polyglot persistence)."

**Q4. BASE kya hai? ACID se kaise alag?**
> "Basically Available, Soft state, Eventually consistent: availability aur scale ko priority, consistency baad mein converge. ACID correctness aur strong consistency ko priority. Practically aaj ke NoSQL mein tunable consistency aur limited transactions bhi hote hain."

**Q5. NoSQL mein data modeling kaise karte ho?**
> "Query-first: pehle access patterns likhta hoon, phir har pattern ke liye partition/sort keys ya document structure design karta hoon, aur data ko denormalize (duplicate) karta hoon taaki bina joins ke ek read mein jawab mile."

**Q6. Hot partition kya hai?**
> "Jab ek partition key par bahut zyada traffic aata hai (celebrity user, current date ki key) aur ek node par load ho jaata hai jabki baaki idle. Partition key aisi chunte hain jo load evenly phailaye, ya key mein salt/bucket jodte hain."

**Q7. Polyglot persistence kya hai?**
> "Ek system mein kai databases, har workload ke liye sahi wala: SQL transactions ke liye, Redis cache ke liye, Elasticsearch search ke liye, Cassandra/DynamoDB high-write data ke liye. Fayda fit-for-purpose, nuksan operational complexity aur data sync."

**Follow-up / trap:**
- *"NoSQL mein joins kaise karte ho?"* → Nahi karte. Data pehle se denormalize/embed, ya application-side joins (batched), ya read models. Join chahiye to SQL soch.
- *"MongoDB schemaless hai to validation kyun?"* → Schema app mein shift hota hai. Bina validation ke inconsistent documents. MongoDB mein JSON Schema validators hote hain.
- *"1 crore users hain, NoSQL lena chahiye?"* → Sirf user count se nahi. Access patterns, write rate, data size. PostgreSQL bhi 1 crore users aaram se sambhalta hai (replicas, caching, partitioning).

**Design mein kaise bring karein:**
> "Core transactional data SQL mein. Jahan access pattern simple aur scale bahut bada hai (feeds, events, carts) wahan DynamoDB/Cassandra, hot reads ke liye Redis, search ke liye Elasticsearch. Har choice ko access pattern aur NFR se justify karunga."

## 11. Quick Revision

- **NoSQL** = alag data models + **horizontal scale** + flexible schema + tunable consistency. "Not Only SQL."
- **4 types:** Document (MongoDB), Key-Value (Redis/DynamoDB), Wide-Column (Cassandra), Graph (Neo4j).
- **Query-first modeling**, **denormalize**, **joins nahi**, **partition key ka design = sabse zaroori**.
- **BASE** soch par aaj ke NoSQL mein transactions bhi (limited).
- **Hot partition** sabse bada risk. **Polyglot persistence** real systems mein.
- Default SQL, NoSQL jab specific reason ho.

---
---

# 5.10 Document Databases

## 1. Ye kya hai? (Simple definition)

**Document database** data ko **self-contained documents** (aam taur par JSON/BSON) ke roop mein store karta hai. Documents **collections** mein rakhe jaate hain, **ek hi collection ke documents ka structure alag ho sakta hai**, aur document ke andar **nested objects aur arrays** ho sakte hain. Examples: **MongoDB**, Couchbase, Firestore, CouchDB, Amazon DocumentDB.

## 2. Real-life analogy

**Hospital mein patient ki file:**
- Relational tareeke mein patient ki info 6 alag registers mein bikhri hoti (personal, reports, prescriptions, billing...), file banane ke liye sabko jodna padta.
- Document model mein **ek folder** hai jisme patient ki **saari cheezein ek saath**. Doctor ko ek hi jagah se poori picture.
- Aur har patient ke folder mein alag cheezein ho sakti hain (kisi ke paas X-ray, kisi ke paas nahi).

## 3. Ye zaroori kyun hai? (Problem it solves)

- **Object-relational mismatch:** App mein tum `Order` object banate ho jisme items ki list, address, payment, sab nested hai. Relational mein ye 4-5 tables mein bikhra hai, aur ek order laane ke liye kai joins.
- **Flexible attributes:** Product catalog: phone ke attributes (RAM, battery), shirt ke attributes (size, fabric) alag. Relational mein ya to bahut saare nullable columns ya messy EAV tables.
- **Tez iteration:** Naya field jodna = migration nahi, bas naye documents mein likho.

## 4. Kaise kaam karta hai? (How it works)

### Document ka example

```json
{
  "_id": 1,
  "user": { "id": "u1", "name": "Aman" },
  "status": "paid",
  "items": [
    { "sku": "laptop", "qty": 1, "price": 55000 },
    { "sku": "mouse",  "qty": 2, "price": 500 }
  ],
  "shipping": { "city": "Bhopal", "pincode": "462001" },
  "total": 56000
}
```

**Ek read mein poora order** (items, address, user ka naam), koi join nahi.

### Relational se mapping

| RDBMS | Document DB (MongoDB) |
|---|---|
| Database | Database |
| Table | **Collection** |
| Row | **Document** |
| Column | **Field** |
| Primary key | `_id` |
| JOIN | **Embedding** ya `$lookup` |
| Foreign key | Reference (manual, enforce nahi hota) |
| Schema | Optional (validation rules laga sakte ho) |

### Sabse zaroori design decision: **Embed vs Reference**

```
 EMBED (nest karo)                              REFERENCE (alag document, ID se jodo)
 order = { items: [ {...}, {...} ] }            post = { _id: 9, author_id: "u1" }   user = { _id: "u1", ... }
```

| Embed karo jab | Reference karo jab |
|---|---|
| **1:few** (order ke 3-10 items) | **1:many bahut** / **unbounded** (user ke lakhon posts) |
| Data **saath mein padha** jaata hai | Child ko **alag se access** karna hai |
| Child ka **parent ke bina matlab nahi** | **Many-to-many** hai |
| Child **kam badalta** hai | Child **baar baar independently update** hota hai |
| Document size chhota rahega (MongoDB limit **16 MB** per document) | Document bahut bada ho jaayega |

**Examples:**
- **Order + items:** embed (saath padhte hain, bounded).
- **User + posts:** reference (posts unbounded, alag se query).
- **Product + reviews:** reference ya hybrid (recent 10 reviews embed, baaki alag).
- **Order mein user ka naam:** "extended reference": user ka naam order mein copy (display ke liye) aur `user_id` bhi. Naam badla to purane orders mein purana naam (aksar acceptable, historical).

### Common modeling patterns

| Pattern | Kya |
|---|---|
| **Subset pattern** | Sirf hot data embed (latest 10 reviews), baaki alag |
| **Bucket pattern** | Time-series/IoT: ek document mein ek ghante ke 60 readings (document count kam) |
| **Extended reference** | Display ke liye related entity ke kuch fields copy |
| **Schema versioning** | Document mein `schema_version`, app purane/naye dono handle kare |
| **Computed pattern** | Precomputed totals/counters document mein |

### Indexing aur queries

- **Indexes:** single-field, **compound**, **multikey** (array ke har element par), text, geospatial (2dsphere), **TTL** (documents khud expire), partial, **unique**.
- **Queries:** field/nested field par filter, projection, sort, aur **aggregation pipeline** (`$match`, `$group`, `$sort`, `$lookup`).
- **Index ke baare mein B-Tree ka sab logic note 5.4/5.5 jaisa hi hai.** Bina index ke collection scan.

### Consistency aur transactions

- **Ek document par operations atomic** hain (nested/array dono shamil). Isliye **jo cheezein saath badalti hain unhe ek document mein rakhna** transaction se bachata hai.
- **Multi-document ACID transactions** MongoDB mein 4.0 (replica set) aur 4.2 (sharded) se available hain, par **costly** hain. Design aisa karo ki zaroorat kam pade.

### Schema flexibility ka sach

"Schemaless" ek bhram hai. Schema hota hai, bas **database enforce nahi karta**, **application karta hai**. Production mein **schema validation** (MongoDB JSON Schema validator) aur versioning lagao, warna alag alag shapes ke documents ka dher ban jaata hai.

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **BSON** | Binary JSON (MongoDB ka format, extra types: Date, ObjectId, Decimal128) |
| **ObjectId** | MongoDB ka default `_id` (12 byte, time-based prefix, roughly sorted) |
| **Multikey index** | Array ke elements par index |
| **TTL index** | Time ke baad document auto-delete |
| **Change streams** | Collection ke changes ko stream karna (CDC) |
| **Aggregation pipeline** | Stages ki chain (match → group → sort) |
| **Managed/compatible** | MongoDB Atlas, Amazon DocumentDB (MongoDB-API-compatible, alag implementation) |

## 6. Trade-offs

| Fayda | Nuksan |
|---|---|
| Natural fit app objects ke liye, **ek read mein poora data** | **Cross-entity relationships/joins** kamzor |
| Flexible schema, tez iteration | Schema discipline app par (inconsistent data risk) |
| Horizontal scaling (sharding) | Duplication, updates kai jagah |
| Nested/array queries aasaan | Bade/unbounded arrays ek anti-pattern (document bloat) |
| | Multi-document transactions costly |

**Kab document DB:** product catalogs, content management, user profiles, mobile/web app backends, event/IoT payloads, jahan data **hierarchical aur saath padha jaata** hai.
**Kab nahi:** highly relational data (bahut many-to-many), complex multi-entity transactions (banking ledger), heavy ad-hoc joins/analytics, strict schema integrity ki zaroorat.

## 7. Real-world usage

- **MongoDB** bahut saari companies mein catalogs, content, profiles, aur app backends ke liye use hota hai.
- **Firestore** (Google) mobile/web apps ke backend ke liye document model deta hai.
- **Couchbase** caching + document use cases, **CouchDB** offline-sync ke liye.

## 8. Code

MongoDB ka poora runnable-style example (CRUD, array update, aggregation, unique index) **note 5.14** mein hai. Yahan embed vs reference ka SQL se comparison:

```sql
-- RELATIONAL: order dikhane ke liye 3 table ka join
SELECT o.id, u.name, i.sku, i.qty
FROM orders o JOIN users u ON u.id = o.user_id JOIN order_items i ON i.order_id = o.id
WHERE o.id = 1;
```
```javascript
// DOCUMENT (MongoDB): ek hi lookup, join nahi
db.orders.findOne({ _id: 1 })
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| Sab kuch reference karke `$lookup` se jodna | Relational jaisa design. Embed ya SQL lo |
| **Unbounded array** document mein (user ke saare comments) | 16 MB limit, document bloat. Alag collection |
| Poora data ek mega-document mein | Chhote, focused documents |
| "Schemaless hai to validation nahi" | Validators + schema versioning |
| Index ke bina queries | Collection scan. Query patterns par index |
| Multi-document transactions par nirbhar | Design se bachao (related data ek document mein) |
| Referential integrity ki ummeed | Reference enforce nahi hota, app/cleanup jobs |
| Document ko baar baar poora rewrite karna | `$set`, `$inc`, `$push` jaise partial updates |
| Sharding ke liye random/monotonic key | Shard key ka dhyan (note 5.14) |

## 10. Interview Corner

**Q1. Document database kya hai? RDBMS se kaise alag?**
> "Data JSON/BSON documents ke roop mein collections mein store hota hai, jisme nested objects aur arrays ho sakte hain aur har document ka structure alag ho sakta hai. RDBMS mein fixed schema tables hain aur relationships joins se. Document DB mein related data aksar ek document mein embed hota hai, to ek read mein poora entity mil jaata hai."

**Q2. Embed vs reference kaise decide karte ho?**
> "Embed jab data 1:few ho, saath padha jaata ho, aur bounded ho. Reference jab 1:many unbounded ho, many-to-many ho, ya child ko alag se access/update karna ho. MongoDB mein document size 16 MB tak limited hai."

**Q3. Document DB mein relationships kaise handle hote hain?**
> "Embedding se (nested), ya references (ID store karke) aur application-side ya `$lookup` se. Joins relational jitne powerful ya efficient nahi, to model aisa banate hain ki zyadatar queries ek document se ho jaayein."

**Q4. Schemaless ka matlab?**
> "Database schema enforce nahi karta, par schema app mein hota hai. Production mein validation rules aur schema versioning lagate hain taaki inconsistent documents na bane."

**Q5. Document DB kab choose karoge? Kab nahi?**
> "Hierarchical, flexible data jo saath padha jaata hai: catalogs, profiles, content, mobile backends. Nahi: bahut relational data, complex multi-entity transactions, ya heavy ad-hoc joins aur reporting, wahan RDBMS."

**Q6. Bucket pattern kya hai?**
> "Time-series data (jaise sensor readings) ko ek-ek reading ke document ki jagah ek ghante ya ek din ke bucket document mein group karna. Documents aur index entries kam, reads aur storage efficient."

**Follow-up / trap:**
- *"MongoDB mein ACID transactions hain?"* → Haan multi-document (4.0+), par costly aur limits. Single-document operations atomic hain, isliye data modeling se transaction ki zaroorat kam karo.
- *"Document ko update karne par poora document rewrite hota hai?"* → Logically partial update (`$set`), par storage engine level par document ka naya version likha ja sakta hai. Bade documents mein baar baar update costly.
- *"Reviews unbounded hain, embed kar dein?"* → Nahi. Subset pattern: recent kuch embed, baaki alag collection.

**Design mein kaise bring karein:**
> "Product catalog (alag attributes) aur user profiles ke liye document DB: ek read mein poora product. Embed vs reference access pattern se: order+items embed, user+posts reference. Schema validation, aur zaroori queries ke liye compound indexes."

## 11. Quick Revision

- **Document DB** = JSON documents in collections, nested + arrays, flexible schema. Table→collection, row→document.
- **Embed (1:few, saath padha)** vs **Reference (unbounded, many-to-many, alag access)**. Document limit **16 MB**.
- Patterns: **subset, bucket, extended reference, schema versioning**.
- **Single-document atomic**, multi-document transactions costly. **Schemaless ≠ validation-free.**
- Fit: catalogs, profiles, content. Misfit: heavy relational/joins.

---
---

# 5.11 Key-Value Stores

## 1. Ye kya hai? (Simple definition)

**Key-Value store** sabse simple NoSQL model hai: ek **giant dictionary/hash map**. Tum ek **key** dete ho, wo ek **value** lautata hai (`GET key`, `SET key value`, `DEL key`). Value ke andar kya hai (string, JSON, binary, ya Redis jaise data structure) uski **query nahi** hoti, sirf **key se access**.

**Do tarah ke:** **In-memory** (Redis, Memcached: bahut fast, aksar cache) aur **persistent/distributed** (DynamoDB, Riak, Aerospike, etcd: durable, scalable).

## 2. Real-life analogy

**Cloak room ka locker:**
- Token number (**key**) dikhao, saamaan (**value**) turant mil jaata hai. Bahut tez.
- Locker wale ko **andar kya hai matlab nahi**.
- Tum ye nahi pooch sakte "wo saare lockers dikhao jinme laal bag hai" (**value par query nahi**). Sirf token number se.

## 3. Ye zaroori kyun hai? (Problem it solves)

Bahut saare use cases mein sirf **ID se turant data** chahiye: session, cart, cache, feature flags, counters, rate limits. Wahan relational ka overhead (parsing, joins, planner, locks) bekaar hai. Chahiye:
- **Ultra-low latency** (sub-millisecond).
- **Bahut zyada throughput** (lakhon ops/sec).
- **Simple horizontal scale** (key ke hash se partition).

## 4. Kaise kaam karta hai? (How it works)

```
 Client ── GET user:42 ──► [Key-Value Store]
                              hash("user:42") → partition/node  →  value
                              (in-memory hash table, ya disk par LSM/B-tree)
```

- **Partitioning:** key ka hash decide karta hai kaun si node/partition (consistent hashing, Section 19).
- **Replication:** copies availability ke liye.
- **TTL:** key khud expire (cache/session ke liye).
- **Query sirf key se.** (Range/secondary queries limited ya nahi, jab tak store alag se support na kare, jaise DynamoDB mein GSI.)

### Redis: sirf "string value" nahi, data structures ka server

Redis **data structure store** hai. **Maine asli Redis par ye sab chalaya:**

| Structure | Use case | Commands (example) |
|---|---|---|
| **String** | Cache, session, counters | `SET`, `GET`, `INCR`, `EX` (TTL) |
| **Hash** | Object/profile (fields alag) | `HSET`, `HGETALL`, `HINCRBY` |
| **List** | Queue/stack | `LPUSH`, `RPOP` |
| **Set** | Unique items, mutual friends | `SADD`, `SINTER` |
| **Sorted Set** | **Leaderboard**, rankings, delay queue | `ZADD`, `ZREVRANGE`, `ZREVRANK` |
| **Streams** | Event log/queue (consumer groups) | `XADD`, `XREADGROUP` |
| **Bitmap / HyperLogLog** | Daily active users, approx unique counts | `SETBIT`, `PFADD` |
| **Geo** | Nearby search | `GEOADD`, `GEOSEARCH` |

**Asli output:**

```
--- STRING: cache / session
GET     : {"user_id": 42} | TTL: 2 sec
2.2s baad: None (expire ho gayi)
--- INCR: atomic counter
page:views = 5
--- HASH: user profile (fields alag)
{'name': 'Aman', 'city': 'Bhopal', 'plan': 'free', 'logins': '1'}
--- LIST: simple queue
RPOP    : job1 | bacha: 2
--- SET: mutual friends
SINTER  : {'neha'}
--- SORTED SET: leaderboard
Top 3   : [('riya', 450.0), ('neha', 390.0), ('aman', 320.0)]
Riya rank: 1
--- SET NX EX: simple distributed lock
lock 1  : True
lock 2  : None (already locked)
--- Fixed-window rate limiter (INCR + EXPIRE)
[True, True, True, False, False]
--- Pipeline: network round trips bachao
5000 SETs  alag-alag: 166 ms | pipeline: 38 ms
```

### Redis kyun itna fast?

- **Data RAM mein** (nanoseconds, note 3.9/1B).
- **Single-threaded command execution** (ek time par ek command), to **har command atomic** aur locks ki zaroorat nahi (Part 1B). Network I/O `epoll` se (Part 1B Topic 15). (Naye versions mein I/O threads optional hain.)
- Simple data structures, efficient C code.

**Asli benchmark (is sandbox par, `redis-benchmark`, 50 clients, ek run; approximate, har run mein badalta hai):**

```
SET: ~1.9 lakh requests/sec, p50 = 0.167 ms
GET: ~1.9 lakh requests/sec, p50 = 0.167 ms
```

(Pehle ek aur run mein ~1.3-1.4 lakh/sec aaya tha. Hardware aur load par depend karta hai. Note 3.9 ka "~1 lakh ops/sec" order of magnitude sahi baitha.)

**Pipelining:** 5000 SETs alag alag round trips mein **166 ms**, ek pipeline mein **38 ms** (~4x). Network round trips bachana bada fayda hai.

### Persistence (Redis ko database kab maanein?)

| Mode | Kaise | Data loss risk |
|---|---|---|
| **No persistence** | Sirf RAM (pure cache) | Restart par sab gaya |
| **RDB snapshots** | Periodic point-in-time dump | Last snapshot ke baad ka data |
| **AOF (append-only file)** | Har write log mein (`appendfsync always/everysec/no`) | `everysec` mein ~1 second tak ka loss |
| **Replication** | Replica par copy | Async hai, failover par recent writes ja sakte hain |

(Note 3.7: durability ek spectrum hai.) **Memcached** purely cache hai (persistence nahi, simple string values, multi-threaded).

### Key design (zaroori)

| Rule | Detail |
|---|---|
| **Namespacing** | `entity:id:field` (jaise `user:42:cart`, `session:abc`) |
| **Chhoti values** | Bade blobs (MBs) network aur memory ko hurt karte hain |
| **Hot keys se bacho** | Ek key par lakhon requests ek hi node par. Replicate/shard/local cache |
| **Har cache key par TTL** | Warna memory bharti hai |
| **`KEYS *` mat chalao** | Pura server block. **`SCAN`** use karo |
| **Big keys** | Ek bahut bada hash/list/zset operations ko slow karta hai |
| **Eviction policy** | Memory bhare to kya hataye (LRU/LFU, Section 6) |

### Use cases ka map

| Use case | Kaise |
|---|---|
| **Cache** (DB ke aage) | `GET/SET` + TTL (Section 6) |
| **Session store** | `session:<id>` → data, TTL (note 4.2) |
| **Counters/analytics** | `INCR`, HyperLogLog |
| **Rate limiter** | `INCR + EXPIRE` ya Lua token bucket (note 4.11) |
| **Leaderboard** | Sorted set |
| **Queue / pub-sub** | List, Streams, Pub/Sub (Section 9) |
| **Distributed lock** | `SET key val NX EX` (limitations, Section 8) |
| **Feature flags, config** | Simple keys |
| **Shopping cart** | DynamoDB/Redis (Dynamo paper ka original use case) |

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **In-memory KV** | Redis, Memcached: fast, memory-limited, cache |
| **Persistent distributed KV** | DynamoDB, Riak, Aerospike: durable, scale-out |
| **Embedded KV** | RocksDB, LevelDB: app ke andar (databases ke storage engine mein) |
| **Coordination KV** | etcd, ZooKeeper, Consul: config aur leader election (consensus, Section 8) |
| **Redis Cluster** | Keys ko 16384 hash slots mein baant ke kai nodes par |
| **Cache-aside** | App pehle cache dekhe, miss par DB (Section 6) |

## 6. Trade-offs

| Fayda | Nuksan |
|---|---|
| **Sabse fast aur simple**, lakhon ops/sec | **Value par query/secondary index nahi**, joins nahi |
| Horizontal scale aasan | **Memory mehnga** (in-memory stores) |
| Simple API | Sab logic app mein (relationships, consistency) |
| TTL built-in | Durability/consistency limited (Redis) |
| | Hot keys, big keys |

**Kab:** Cache, sessions, counters, rate limiting, leaderboards, feature flags, carts.
**Kab nahi:** Complex queries, relationships, strong durability ke saath primary data store (Redis ko akele primary DB mat banao), bada cold data.

## 7. Real-world usage

- **Redis** bahut saari companies mein cache, sessions, leaderboards aur rate limiting ke liye. Twitter ne apni timelines ki caching ke liye Redis ke use ke baare mein publicly bataya hai.
- **Memcached:** Facebook ka "Scaling Memcache at Facebook" paper (documented) bade scale ka classic reference hai.
- **DynamoDB:** Amazon ke Dynamo paper se inspired, KV + document hybrid (note 5.16).
- **etcd:** Kubernetes ka cluster state store (documented).

## 8. Code

**Redis (Python `redis-py`)**: upar ke outputs isi se aaye hain. `pip install redis`. **Maine asli Redis par chalaya hai.**

```python
import time
import redis

r = redis.Redis(port=6379, decode_responses=True)

# STRING + TTL: session/cache
r.set("session:abc123", '{"user_id": 42}', ex=2)          # 2 second baad khud expire
print(r.get("session:abc123"), r.ttl("session:abc123"))

# Atomic counter
r.incr("page:views")

# HASH: object ke fields alag-alag update ho sakte hain
r.hset("user:42", mapping={"name": "Aman", "city": "Bhopal", "plan": "free"})
r.hincrby("user:42", "logins", 1)

# SORTED SET: leaderboard
r.zadd("leaderboard", {"aman": 320, "riya": 450, "neha": 390, "karan": 210})
print(r.zrevrange("leaderboard", 0, 2, withscores=True))   # top 3

# SET NX EX: simple lock (pehla jeete)
print(r.set("lock:order:9", "worker-1", nx=True, ex=10))   # True
print(r.set("lock:order:9", "worker-2", nx=True, ex=10))   # None (already locked)

# Fixed-window rate limiter
def allow(user, limit=3, window=60):
    key = f"rl:{user}"
    n = r.incr(key)
    if n == 1:
        r.expire(key, window)            # pehli request par window shuru
    return n <= limit

# Pipeline: kai commands ek round trip mein
p = r.pipeline(transaction=False)
for i in range(5000):
    p.set(f"k{i}", i)
p.execute()
```

**Cache-aside pattern (sabse common use):**

```python
import json

def get_user(user_id):
    key = f"user:{user_id}"
    cached = r.get(key)
    if cached:
        return json.loads(cached)                       # cache HIT
    user = db_query_user(user_id)                        # cache MISS: DB se lao
    r.set(key, json.dumps(user), ex=300)                 # 5 min ke liye cache (TTL zaroori)
    return user
```

(Cache patterns, invalidation, stampede: Section 6.)

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "Redis = sirf cache" | Data structures server hai (sorted sets, streams, geo). Par primary DB banana risky |
| Redis ko durable primary store maanna | AOF `everysec` mein ~1s loss, async replication. Zaroorat ho to persistence plan |
| `KEYS *` production mein | `SCAN` |
| Cache keys par TTL nahi | Memory bharti hai, stale data |
| Ek hot key par sab traffic | Key sharding, local cache |
| Bade values/big keys | Chhote rakho, ya object storage |
| Value ke andar se query karne ki ummeed | Sirf key se. Secondary index chahiye to alag store |
| Redis ko multi-threaded samajhna (commands) | Commands single-threaded, isliye atomic |
| Redlock par blind trust | Distributed lock ki limitations (Section 8) |
| Pipeline/batching na karna | Round trips ka cost (166 ms vs 38 ms) |

## 10. Interview Corner

**Q1. Key-Value store kya hai? Kab use karte ho?**
> "Key se value ka simple mapping, GET/SET/DELETE, bahut fast aur aasani se scale hota hai. Cache, sessions, counters, rate limiting, leaderboards, shopping carts, feature flags ke liye, jahan sirf ID se access chahiye aur value ke andar query nahi."

**Q2. Redis itna fast kyun hai?**
> "Data RAM mein, single-threaded command execution (locks nahi, har command atomic), efficient C data structures, aur epoll based non-blocking I/O. Pipelining se round trips bhi kam. Ek node lakhon ops/sec de sakta hai."

**Q3. Redis ke data structures aur unke use cases?**
> "String (cache, counters), Hash (objects), List (queue), Set (unique items, mutual friends), Sorted Set (leaderboards), Streams (event log), HyperLogLog (approx unique counts), Geo (nearby search)."

**Q4. Redis persistence ke options?**
> "RDB snapshots (periodic dump), AOF (har write ka log, fsync policy always/everysec/no), ya dono. Replication availability ke liye par async hai. Koi bhi option strong durability guarantee nahi deta jaise RDBMS ka commit, to primary data store ke liye soch samajh ke."

**Q5. Redis vs Memcached?**
> "Memcached simple multi-threaded in-memory cache hai (strings, no persistence). Redis data structures, persistence, replication, pub/sub, Lua scripting deta hai. Simple cache ke liye dono, features ke liye Redis."

**Q6. Distributed Redis (cluster) mein keys kaise baantte hain?**
> "Redis Cluster mein 16384 hash slots hote hain, key ka CRC16 hash slot tay karta hai, aur slots nodes mein baante hote hain. Nodes add/remove par slots migrate hote hain. (Consistent hashing ka idea, Section 19.)"

**Q7. Hot key problem kya hai? Kaise handle karoge?**
> "Ek key par bahut zyada traffic, to uska node bottleneck. Fix: app-level local cache, key ko replicas mein copies (key#1, key#2... random read), ya read replicas, ya request coalescing."

**Q8. Cache stale ho jaaye to?**
> "TTL, write-through/invalidation par update, ya event-based invalidation. Stale data kitna chalega ye requirement par depend karta hai. (Section 6.)"

**Follow-up / trap:**
- *"Redis single-threaded hai to ek hi core use karta hai, scale kaise?"* → Cluster se kai instances/shards, ya ek machine par kai instances. I/O threads optional (naye versions). Throughput node-wise scale out.
- *"Redis mein data khoya nahi jayega?"* → Default settings mein khoya ja sakta hai. Durability ke liye AOF always/everysec aur replication, aur phir bhi RDBMS jaisa guarantee nahi.
- *"SET NX EX se lock safe hai?"* → Ek single Redis par basic hai, par failover/GC pause/clock issues mein fencing token chahiye. (Section 8.)

**Design mein kaise bring karein:**
> "Sessions, rate limits aur hot reads ke liye Redis (TTL ke saath, cache-aside). Carts/high-scale lookups ke liye DynamoDB. Key naming namespaced, values chhoti, hot keys ka plan, aur eviction/persistence policy requirement ke hisaab se."

## 11. Quick Revision

- **Key-Value** = key → value, **sirf key se access**, O(1)-ish, bahut fast. **In-memory (Redis/Memcached)** vs **persistent (DynamoDB, Riak)**.
- **Redis** = data structures: **String, Hash, List, Set, Sorted Set, Streams, HLL, Geo.** Asli demo: TTL expire, INCR, SINTER, leaderboard, lock, rate limiter.
- Fast kyun: **RAM + single-threaded atomic commands + epoll**. ~1-2 lakh ops/sec (sandbox), **pipelining 4x**.
- Persistence: **RDB / AOF / replication**, koi bhi RDBMS jaisa strong nahi.
- **Namespaced keys, TTL, `SCAN` not `KEYS`, hot/big keys se bacho.**
- Use: cache, sessions, counters, rate limit, leaderboard, locks, carts. Nahi: complex queries, primary data akela.

---
---

# 5.12 Wide-Column Stores

## 1. Ye kya hai? (Simple definition)

**Wide-column store** mein data **tables** mein hota hai, par har row ek **partition key** se pehchani jaati hai, **partition ke andar rows ek clustering key se sorted** hoti hain, aur **alag rows ke columns alag ho sakte hain** (sparse). Data kai nodes par **partition key ke hash** se baanta jaata hai. Bahut zyada **writes** aur **query-by-partition** ke liye optimized. Examples: **Apache Cassandra**, ScyllaDB, **HBase**, **Google Bigtable**, Azure Cosmos DB (Cassandra API).

> **Bada confusion door karo:** **Wide-column ≠ column-oriented (columnar).**
> - **Wide-column** (Cassandra, Bigtable): OLTP-style, high-write, **row/partition-wise** access.
> - **Columnar** (Parquet, ClickHouse, Redshift, BigQuery): **analytics (OLAP)**, ek column ka data saath store, bade scans/aggregations ke liye.
> Naam milta-julta hai par kaam alag hai.

## 2. Real-life analogy

**Bank ka bada ledger:**
- Har **account ka ek page** (partition). Kisi bhi account ka page **seedha khol** sakte ho (partition key se).
- Page ke andar **entries date ke hisaab se sorted** (clustering key). "Pichhle 10 lenden" turant.
- **Naye lenden bas page ke end mein likh do** (append). Purani entry ko dhoondh ke badalna nahi.
- **Par** "un saare accounts ke naam batao jinhone ₹500 nikaale" ke liye **saare pages palatne** padenge. Wide-column iske liye bana hi nahi.

## 3. Ye zaroori kyun hai? (Problem it solves)

- **Massive write throughput** (lakhon writes/sec): events, messages, sensor data, activity feeds.
- **Linear horizontal scaling**: nodes jodo, capacity badhao.
- **High availability, no single point of failure** (**masterless**, multi-datacenter).
- RDBMS ka B+ Tree **random in-place writes** mehnge hain aur ek primary bottleneck (Part 5A).

## 4. Kaise kaam karta hai? (How it works)

### Data model: keyspace → table → partition → rows

```
 Table: orders_by_user      PRIMARY KEY ((user_id), order_ts)
                              ─────────  ────────
                           partition key  clustering key

 Partition user_id = 42  (ek hi node group par, saath-saath)
 ┌───────────────────────────────────────────────────────────┐
 │ order_ts=2026-12-20 | amount=9000 | status=paid           │ ← clustering key se sorted
 │ order_ts=2026-12-05 | amount=1500 | status=placed         │   (DESC rakha to latest pehle)
 │ order_ts=2026-12-01 | amount=500  | status=paid           │
 └───────────────────────────────────────────────────────────┘
 Partition user_id = 77  (shayad kisi aur node par)
 ┌───────────────────────────────────────────────────────────┐ ...
```

- **Partition key:** tay karta hai data **kis node(s)** par jaayega (hash). Query mein **partition key dena zaroori**.
- **Clustering key:** partition ke andar **sorting order**, **range queries** (`order_ts > ...`) isi par.
- Primary key = **(partition key, clustering columns)**.

**CQL (Cassandra Query Language) example (reference, run nahi kiya):**

```sql
CREATE TABLE orders_by_user (
  user_id  uuid,
  order_ts timestamp,
  order_id uuid,
  status   text,
  amount   int,
  PRIMARY KEY ((user_id), order_ts, order_id)
) WITH CLUSTERING ORDER BY (order_ts DESC);

-- Latest 10 orders: ek partition se, already sorted, bahut fast
SELECT * FROM orders_by_user WHERE user_id = ? LIMIT 10;

-- Range within partition
SELECT * FROM orders_by_user WHERE user_id = ? AND order_ts >= '2026-12-01' AND order_ts < '2026-12-08';
```

### Query-first: "ek query, ek table"

CQL SQL jaisi dikhti hai par **joins nahi**, **arbitrary `WHERE` nahi**. Har access pattern ke liye **alag table**, aur data **duplicate**:

| Access pattern | Table |
|---|---|
| Ek user ke latest orders | `orders_by_user` PK `((user_id), order_ts)` |
| Status ke hisaab se aaj ke orders | `orders_by_status_day` PK `((status, day), order_ts)` |
| Order ID se seedha | `orders_by_id` PK `((order_id))` |

Ek order place hone par **teeno tables mein write** (app ya batch se). **Writes bahut sasta hain**, isliye ye theek hai. (Isko NoSQL ka "denormalize by design" kehte hain.)

> **`ALLOW FILTERING`** ka matlab "partition key ke bina scan kar do": **anti-pattern**, bade tables par cluster ko dubo deta hai.

### Write path (LSM Tree): Cassandra ke itna fast hone ka raaz

```
 Write ──► 1) COMMIT LOG   (sequential append, disk, crash safety = WAL)
       └─► 2) MEMTABLE     (memory mein sorted structure)
                │  bhar gaya to FLUSH
                ▼
           3) SSTable       (immutable sorted file on disk)  ── background COMPACTION se merge hote rehte hain

 Read ──► memtable + kai SSTables check (Bloom filter se "yahan nahi hai" jaldi pata)
```

- **Sirf sequential appends**, **read-before-write nahi**, **in-place update nahi** → writes bahut tez (Part 5C mein LSM vs B+ Tree).
- **Reads** thode mehnge (kai SSTables) par Bloom filters aur compaction se control.
- **Delete = tombstone** (mark): asli data compaction mein hatata hai. **Bahut saare tombstones reads ko slow** karte hain (common production problem).
- **Updates = naya version** (timestamp wala): **last-write-wins** by timestamp.

### Partition design: sabse important cheez

| Rule | Kyun |
|---|---|
| **Evenly distribute** (high cardinality partition key) | Warna **hot partition/node** |
| **Bounded size** (guideline: partition chhota, aksar ~100 MB ke neeche; bahut badi partition slow) | Unbounded growth reads/compaction/repair ko kharab karta hai |
| **Query ka partition key pata ho** | Warna cluster-wide scan |
| **Time-series mein time bucket jodo** | Ek device ki partition hamesha ke liye badhti na rahe |

**Time-series example:** `PRIMARY KEY ((device_id, day), ts)`. Partition = (device, din), din badalte hi nayi partition. Bounded aur evenly distributed.

### Consistency aur availability

- **Masterless (peer-to-peer):** har node barabar, koi single master nahi. **Tunable consistency** (ONE/QUORUM/ALL per query), poora note 5.15 mein.
- **Lightweight transactions (LWT)**: `INSERT ... IF NOT EXISTS` (Paxos based, **slow**, kam use karo).
- **Joins, foreign keys, multi-table ACID transactions nahi.**

### HBase / Bigtable (alag taste)

| | **Cassandra / ScyllaDB** | **HBase / Bigtable** |
|---|---|---|
| Architecture | **Masterless** peer-to-peer ring | Master + region servers, data distributed file system (HDFS/Colossus) par |
| Consistency | **Tunable (aksar eventual)** | **Strong per row** (ek row ka ek hi owner region server) |
| Sorting | Partition ke andar sorted | **Poora row key space lexicographic sorted** (range scan across rows) |
| Multi-DC | **Strong point** | Bigtable replication available, HBase mein limited |
| Use | High-write, multi-DC, always-on | Hadoop/analytics ecosystem, bade sorted scans, Google-scale (Bigtable managed) |

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Keyspace** | Database/schema jaisa container (replication settings yahin) |
| **Partition key / clustering key** | Kahan jaayega / andar kaise sorted |
| **SSTable / Memtable / Commit log** | LSM ke 3 hisse |
| **Compaction** | SSTables ko merge, duplicates/tombstones saaf |
| **Bloom filter** | "Key is SSTable mein nahi hai" ka fast probabilistic check |
| **Tombstone** | Delete marker (gc_grace_seconds tak rehta hai) |
| **Wide row** | Ek partition mein bahut saare clustering rows |
| **ScyllaDB** | Cassandra-compatible, C++ mein rewrite (zyada per-node performance) |

## 6. Trade-offs

| Fayda | Nuksan |
|---|---|
| **Bahut zyada write throughput**, linear scale | **Ad-hoc queries nahi**, joins nahi |
| Masterless HA, multi-DC | **Query-first modeling** (queries badli to table naya) |
| Predictable low latency by partition | **Data duplication** (kai tables) |
| Time-series/event data ke liye natural | Eventual consistency, tombstones, repairs, compaction ka operational weight |
| | Secondary indexes/aggregations weak |

**Kab:** Time-series, IoT, messaging/activity feeds, event logs, bahut bada write-heavy data jahan access pattern known hai.
**Kab nahi:** Chhota data, ad-hoc analytics, relationships/joins, strong multi-row transactions, queue-jaisa pattern (delete-heavy: tombstones).

## 7. Real-world usage

- **Netflix** ne Cassandra ko bade scale par use karne ke baare mein publicly bahut likha hai.
- **Discord** ne messages ko Cassandra se **ScyllaDB** par migrate kiya (unka 2023 ka engineering blog documented hai), hot partitions aur compaction/GC ki wajah se.
- **Facebook** ne Cassandra banaya (inbox search ke liye), phir open-source kiya. **Instagram** ne bhi ek samay use kiya (publicly bataya).
- **Google Bigtable**: Search, Maps, Gmail jaisi Google services ka base (paper documented).

## 8. Code

**Python driver (reference, run nahi kiya, Cassandra cluster chahiye):** `pip install cassandra-driver`

```python
from cassandra.cluster import Cluster
from cassandra import ConsistencyLevel
from cassandra.query import SimpleStatement
import uuid, datetime

session = Cluster(["10.0.0.1", "10.0.0.2"]).connect("shop")

# Prepared statements: bar bar chalne wali queries ke liye (parse ek baar)
insert = session.prepare(
    "INSERT INTO orders_by_user (user_id, order_ts, order_id, status, amount) VALUES (?, ?, ?, ?, ?)")
uid = uuid.uuid4()
session.execute(insert, (uid, datetime.datetime.utcnow(), uuid.uuid4(), "placed", 1500))

# Query-time par consistency level choose karo (tunable)
q = SimpleStatement("SELECT * FROM orders_by_user WHERE user_id = %s LIMIT 10",
                    consistency_level=ConsistencyLevel.LOCAL_QUORUM)
for row in session.execute(q, (uid,)):
    print(row.order_ts, row.amount)
```

**Cassandra ring aur quorum ki asli simulation note 5.15 mein hai (maine chalayi).**

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| Wide-column = columnar | Alag. Cassandra OLTP-style, ClickHouse/Redshift OLAP |
| RDBMS jaisa normalize + joins | Query-first, ek query ek table, denormalize |
| `ALLOW FILTERING` / partition key bina query | Cluster-wide scan, anti-pattern |
| **Unbounded partition** (ek user/device ki ek hi partition hamesha badhti) | Time bucket jodo |
| Low-cardinality partition key (`status`, `country`) | Hot partition. High-cardinality/composite |
| Cassandra ko **queue** banana (insert + delete) | Tombstones. Kafka/SQS |
| Multi-partition `BATCH` ko performance ke liye | Coordinator pe load. Batch sirf same partition/atomicity ke liye |
| Secondary index har cheez par | Limited/slow. Naya table behtar |
| LWT har write par | Slow (Paxos). Kam use |
| Repairs/compaction ignore | Operational discipline chahiye |

## 10. Interview Corner

**Q1. Wide-column store kya hai? Columnar database se farak?**
> "Rows partition key se kai nodes par baante jaate hain, partition ke andar clustering key se sorted, aur rows ke columns alag ho sakte hain. OLTP-style high-write workloads ke liye. Columnar databases (Redshift, ClickHouse) ek column ka data saath store karte hain, analytics aur bade scans ke liye. Naam milta hai par use alag."

**Q2. Cassandra mein partition key aur clustering key?**
> "Partition key ka hash tay karta hai data kis node par jaayega, aur query mein dena zaroori hai. Clustering key partition ke andar rows ka sorted order hai aur range queries wahin hoti hain. Dono milke primary key."

**Q3. Cassandra mein writes itne fast kyun hain?**
> "LSM-tree: write commit log mein sequential append aur memtable mein, baad mein immutable SSTables mein flush. Read-before-write nahi, in-place update nahi, bas sequential I/O. Background compaction SSTables merge karta hai."

**Q4. Cassandra mein data modeling kaise karte ho?**
> "Query-first. Access patterns likhta hoon, har query ke liye alag table design karta hoon jisme partition key query ka filter ho aur clustering key sort/range ho, aur data kai tables mein duplicate karta hoon. Partition evenly distributed aur bounded rakhta hoon, time-series mein time bucket jodta hoon."

**Q5. Tombstone kya hai? Problem kya?**
> "Delete ka marker, kyunki immutable files mein seedha delete nahi hota. Bahut saare tombstones (queue patterns, TTL-heavy data) reads ko slow karte hain kyunki unhe skip karna padta hai, aur gc_grace_seconds tak rehte hain."

**Q6. Hot partition kya hai? Kaise bachein?**
> "Ek partition par zyada load ya size. Partition key high-cardinality rakho, time ya hash bucket jodo (device_id, day), aur unbounded growth rokne ke liye bounded partitions."

**Q7. Cassandra vs HBase/Bigtable?**
> "Cassandra masterless, tunable (aksar eventual) consistency, multi-DC mein strong. HBase/Bigtable master-based, strong consistency per row, poora row key space sorted, Hadoop/Google ecosystem. High-availability multi-DC ke liye Cassandra, strong row consistency aur sorted scans ke liye HBase/Bigtable."

**Q8. Cassandra kab nahi use karoge?**
> "Chhota data, ad-hoc queries/analytics, joins ya multi-row transactions chahiye, ya delete-heavy queue pattern. Wahan PostgreSQL ya doosre tools."

**Follow-up / trap:**
- *"Cassandra mein secondary index laga lein har query ke liye?"* → Low-cardinality ya limited cases mein; high-cardinality ya cluster-wide queries mein slow (har node check). Behtar: query ke liye naya table (materialized view bhi option par production caveats).
- *"Cassandra mein 'ACID' hai?"* → Single-partition level par isolation/atomicity limited (row-level). Multi-partition ACID nahi. LWT slow compare-and-set deta hai.
- *"Hot partition kaise pakadoge?"* → Metrics (per-partition size/latency), `nodetool tablehistograms`, uneven node CPU/latency. Prevention data model se.

**Design mein kaise bring karein:**
> "Chat messages/activity feed/IoT jaise write-heavy, query-known data ke liye Cassandra/Scylla: partition by (conversation_id, time_bucket), clustering by message_ts DESC, LOCAL_QUORUM reads/writes, aur multi-DC replication. Transactional data SQL mein."

## 11. Quick Revision

- **Wide-column** (Cassandra, Bigtable, HBase) ≠ columnar. **Partition key** (kahan) + **clustering key** (andar sort).
- **Query-first: ek query, ek table**, denormalize, joins nahi, `ALLOW FILTERING` nahi.
- **LSM write path:** commit log + memtable → SSTables → compaction. Writes sasti, **delete = tombstone**.
- Partition: **even, bounded, time-bucketed.** Hot partition = sabse badi galti.
- Cassandra: **masterless, tunable consistency, multi-DC.** HBase/Bigtable: **strong per row, master-based.**
- Use: time-series, feeds, messaging, events. Nahi: ad-hoc, joins, queues.

---
---

# 5.13 Graph Databases

## 1. Ye kya hai? (Simple definition)

**Graph database** data ko **nodes** (entities: Person, Product) aur **edges** (relationships: FOLLOWS, BOUGHT) ke roop mein store karta hai, aur dono par **properties** ho sakti hain. Relationships yahan **pehli class citizen** hain (SQL mein jaisa joins se banaana nahi padta). Queries **traversal** hoti hain: "is node se shuru karo, in edges par chalo." Examples: **Neo4j**, Amazon Neptune, JanusGraph, TigerGraph, ArangoDB.

## 2. Real-life analogy

**Rishton ka naksha (family tree ya LinkedIn network):**
- Log = circles (nodes), rishte = lines (edges).
- "Mere dost ke dost jo mere dost nahi" jaisa sawal naksha par **ungli se chal ke** (traverse karke) aasani se mil jaata hai.
- Wahi sawal agar **register (table)** mein dhoondhna ho to har step par registers ko jodna (join) padega, aur jitna door jaao (3-4 hop), utna bhaari.

## 3. Ye zaroori kyun hai? (Problem it solves)

**Relationship-heavy queries** SQL mein dard hain:

- "Friends of friends" = **self-join**. "3-4 hops door" = **kai self-joins ya recursive CTE**. Har hop par intermediate rows **explode** hoti hain.
- Join ka cost bade tables par badhta hai. Graph DB mein traversal cost **us node ke aas-paas ke neighbours** par depend karta hai, **poore dataset ke size par nahi**.
- Fraud rings, recommendation paths, network topology jaise sawal **relationships ke patterns** ke hain, rows ke nahi.

## 4. Kaise kaam karta hai? (How it works)

### Property graph model

```
   (Aman:Person {city:'Bhopal'}) ──[:FOLLOWS {since:2024}]──► (Riya:Person)
            │                                                      │
        [:FOLLOWS]                                             [:FOLLOWS]
            ▼                                                      ▼
   (Neha:Person) ───────────────[:FOLLOWS]──────────────────► (Tara:Person)
```

- **Node:** label (`Person`) + properties.
- **Edge:** direction, type (`FOLLOWS`), properties.

### Query language: Cypher (Neo4j ka) (reference, run nahi kiya)

```cypher
// Aman ke friends-of-friends jinhe wo abhi follow nahi karta
MATCH (me:Person {name: 'Aman'})-[:FOLLOWS]->()-[:FOLLOWS]->(fof:Person)
WHERE fof <> me AND NOT (me)-[:FOLLOWS]->(fof)
RETURN DISTINCT fof.name;

// 4 hop tak shortest path
MATCH p = shortestPath((a:Person {name:'Aman'})-[:FOLLOWS*..4]->(b:Person {name:'Isha'}))
RETURN length(p);
```

Pattern jaisa likhte ho: `(a)-[:REL]->(b)`. Dusre languages: **Gremlin** (traversal steps), **SPARQL** (RDF triple stores), aur **GQL** (graph query ka ISO standard, 2024).

### Wahi sawal SQL mein (asli PostgreSQL run)

Maine ek chhota social graph banaya: Aman → Riya, Neha · Riya → Karan, Tara · Neha → Tara · Karan → Vikas · Tara → Vikas · Vikas → Isha.

```sql
CREATE TABLE people (id INT PRIMARY KEY, name TEXT);
CREATE TABLE follows (src INT REFERENCES people(id), dst INT REFERENCES people(id), PRIMARY KEY (src, dst));
CREATE INDEX ON follows (dst);
```

**2-hop (friends-of-friends) = do JOIN:**

```sql
SELECT DISTINCT p.name
FROM follows f1 JOIN follows f2 ON f2.src = f1.dst JOIN people p ON p.id = f2.dst
WHERE f1.src = 1 AND f2.dst <> 1 AND f2.dst NOT IN (SELECT dst FROM follows WHERE src = 1)
ORDER BY p.name;
```
```
 name
-------
 Karan
 Tara
```

**Kitne hops door? (recursive CTE, arbitrary depth):**

```sql
WITH RECURSIVE reach(id, hops, path) AS (
  SELECT 1, 0, ARRAY[1]
  UNION ALL
  SELECT f.dst, r.hops + 1, r.path || f.dst
  FROM reach r JOIN follows f ON f.src = r.id
  WHERE NOT f.dst = ANY(r.path)                 -- cycle se bachao
)
SELECT p.name, MIN(r.hops) AS hops FROM reach r JOIN people p ON p.id = r.id GROUP BY p.name ORDER BY hops, p.name;
```
```
 name  | hops
-------+------
 Aman  |    0
 Neha  |    1
 Riya  |    1
 Karan |    2
 Tara  |    2
 Vikas |    3
 Isha  |    4
```

**Seekh:** SQL (recursive CTE) se ye **ho jaata hai**, aur chhote/medium graphs aur limited depth par bilkul theek hai. Par **bahut bade graphs, deep traversals, aur complex patterns** (jaise "do accounts jinke devices, address, phone overlap karte hain") par SQL queries bhaari aur slow ho jaati hain, aur graph DB ka pattern-matching syntax padhne mein aasan hota hai.

### Graph DB andar kaise tez hota hai: index-free adjacency (Neo4j ka idea)

Har node apne **adjacent edges ke direct pointers** rakhta hai. Traversal mein **index lookup nahi**, pointer follow karte jaao. To **har hop ka cost us node ke neighbours ke count par** hai, poore graph ke size par nahi. (SQL join mein har hop par index B+ Tree lookup, `O(log n)`.)

### Use cases

| Use case | Graph kaise madad karta hai |
|---|---|
| **Social network** | Mutual friends, "people you may know", influence |
| **Recommendations** | "Jinhone X kharida unhone Y bhi kharida" paths |
| **Fraud detection** | Fraud rings: alag accounts jo same device/phone/address share karte hain |
| **Knowledge graphs** | Entities aur unke rishte (search, AI) |
| **Network/IT topology** | Impact analysis ("ye server gira to kaun kaun affect") |
| **Access control / permissions** | User → group → role → resource paths |
| **Routing/logistics** | Shortest path, route planning |
| **Identity resolution** | Same insaan ke kai records jodna |

**Graph algorithms:** shortest path, **PageRank**, community detection, centrality, similarity (Neo4j GDS jaise libraries).

### Scaling ki asli problem

Graph ko **shard karna mushkil**: edges cut karne se **traversal cross-partition** ho jaata hai (network hops, slow). Isliye:
- Aksar graph DB **ek bade instance + read replicas** par chalta hai, ya **specialized distributed** (TigerGraph, Neptune, JanusGraph on Cassandra/HBase).
- Bahut companies graph DB ko **primary store nahi**, balki **ek derived/secondary view** (fraud/recommendation) banake chalati hain jisme data main DB se sync hota hai.
- **Interesting fact:** **Facebook ka TAO** (paper documented) social graph ke liye graph-style API deta hai, par peeche **sharded MySQL + caching** hai. Matlab "graph" ka workload hamesha graph DB nahi hota.

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Property graph** | Nodes/edges par key-value properties (Neo4j, Neptune, TigerGraph) |
| **RDF / triple store** | (subject, predicate, object) triples, SPARQL (semantic web, knowledge graphs) |
| **Traversal** | Node se edges follow karke chalna |
| **Hop / depth** | Kitne edges door |
| **Index-free adjacency** | Node mein direct neighbour pointers |
| **Supernode (hub)** | Bahut saare edges wala node (celebrity), traversal slow, design challenge |
| **Cypher / Gremlin / SPARQL / GQL** | Query languages |

## 6. Trade-offs

| Fayda | Nuksan |
|---|---|
| Relationship queries **natural aur fast** (deep hops) | **Sharding/horizontal scale mushkil** |
| Pattern matching aasan, readable queries | Chhote ecosystem aur expertise, tooling kam |
| Schema flexible, relationships evolve | Bulk analytics/aggregations (SUM, GROUP BY) mein weak |
| Fraud/recommendation jaise problems ke liye ideal | **Supernodes** performance problem |
| | Primary store ke roop mein kam suitable |

**Kab graph:** Relationships hi data ka kendra hon, deep ya variable-depth traversals, pattern matching (fraud rings), recommendations, knowledge graphs.
**Kab nahi:** Simple CRUD, aggregations/reporting, 1-2 hop joins (SQL kaafi), bahut bada write-heavy data jise shard karna ho.

## 7. Real-world usage

- **Fraud detection** (banks, payments): shared devices/accounts ke rings pakadna (graph algorithms).
- **Recommendation engines, knowledge graphs** (kai e-commerce aur search/AI products).
- **LinkedIn jaise networks** relationship-heavy hain, par scale par custom graph stores/infrastructure use karte hain (publicly discussed). Exact internals ka claim main nahi karunga.
- **Neo4j** sabse popular graph DB, **Amazon Neptune** managed option.

## 8. Code

SQL traversal upar **asli PostgreSQL** par chali (outputs asli). Neo4j/Cypher maine run nahi kiya (alag server chahiye). Cypher mein data load karna:

```cypher
// Nodes aur relationships banana (reference)
CREATE (a:Person {name:'Aman'}), (r:Person {name:'Riya'}), (n:Person {name:'Neha'}),
       (a)-[:FOLLOWS]->(r), (a)-[:FOLLOWS]->(n);

// Mutual follows
MATCH (a:Person {name:'Aman'})-[:FOLLOWS]->(x)<-[:FOLLOWS]-(b:Person {name:'Riya'})
RETURN x.name;
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "Graph DB har relational data ke liye behtar" | Relationship-centric queries ke liye. Simple CRUD/reporting SQL |
| Graph DB ko primary OLTP store banana (bina soche) | Aksar derived view/secondary store |
| Bahut bade graph ko aasani se shard karne ki ummeed | Cross-partition traversals mehnge |
| Supernode ignore | Celebrity nodes par traversal explode. Limit/design |
| SQL recursive CTE ko "kabhi kaam nahi karta" kehna | Chhote/medium depth par theek |
| Properties ko relationships ki jagah store karna | Relationship ko edge banao |
| Traversal depth unbounded | Depth limit (`*..4`), warna query explode |
| Analytics aggregations graph DB se | Warehouse/columnar behtar |

## 10. Interview Corner

**Q1. Graph database kya hai? Kab use karoge?**
> "Nodes aur edges ke roop mein data, relationships first-class. Jab relationships hi query ka kendra hon: social network, recommendations, fraud rings, knowledge graphs, network topology, jahan variable-depth traversals aur pattern matching chahiye."

**Q2. Graph DB SQL se kaise behtar? Index-free adjacency kya hai?**
> "Deep relationship queries SQL mein kai self-joins ya recursive CTE banti hain, har hop par join cost aur rows explode. Graph DB mein node apne neighbours ke direct pointers rakhta hai (index-free adjacency), to traversal cost local neighbourhood par depend karta hai, poore dataset par nahi."

**Q3. Friends-of-friends SQL mein kaise karoge?**
> "Do self-joins on follows table, ya recursive CTE variable depth ke liye, cycle se bachne ke liye path track karke. Chhote depth par theek, par bahut deep ya bade graphs par graph DB behtar."

**Q4. Graph databases ko scale karna mushkil kyun?**
> "Graph ko shard karne se edges kat-ti hain aur traversals partitions ke beech network hops karte hain, jo slow hai. Isliye aksar single large instance + replicas, ya specialized distributed graph systems, aur graph ko derived view ki tarah use karte hain."

**Q5. Fraud detection mein graph kaise madad karta hai?**
> "Accounts, devices, phones, addresses ko nodes aur unke links ko edges banake fraud rings (kai accounts same device/address share) pattern matching ya community detection se pakadte hain, jo table scans se mushkil hai."

**Q6. Supernode problem kya hai?**
> "Aisa node jiske bahut zyada edges hain (celebrity). Uske through traversal har baar lakhon edges explore karta hai, slow. Mitigation: edge types/filters, depth limits, precomputed aggregates, ya model mein breakup."

**Q7. Facebook ka social graph graph database mein hai?**
> "Facebook ka TAO graph-style API deta hai (objects aur associations) par peeche sharded MySQL aur caching hai. Matlab graph workload ke liye graph model chahiye par dedicated graph DB zaroori nahi."

**Follow-up / trap:**
- *"Neo4j kab nahi?"* → Jab write throughput bahut high aur data bahut bada ho jise shard karna ho, ya mainly aggregations/analytics. Wahan other stores.
- *"Graph DB aur document DB (embedded references) mein farak?"* → Document DB mein relationships IDs se manual, multi-hop traversal app mein. Graph DB mein relationships native aur query language traversal ke liye.

**Design mein kaise bring karein:**
> "Fraud/recommendation jaise relationship-heavy feature ke liye main main DB se data stream (CDC) karke ek graph store banaunga aur wahan traversals/algorithms chalaunga. Primary transactional data SQL mein rahega."

## 11. Quick Revision

- **Graph DB** = nodes + edges + properties, **relationships first-class**, queries = **traversals** (Cypher/Gremlin/GQL).
- SQL mein friends-of-friends = **self-joins / recursive CTE** (asli demo: hops 0..4). Graph DB deep hops par behtar.
- **Index-free adjacency**: neighbours ke direct pointers.
- Use: **social, recommendations, fraud rings, knowledge graphs, topology.**
- Weakness: **sharding mushkil, supernodes, aggregations kamzor.** Aksar **secondary/derived store.**

---
---

# 5.14 MongoDB

> Document model ka concept note 5.10 mein hai. Yahan **MongoDB ki architecture**: replica sets, sharding, shard key, write/read concern, aur code.

## 1. Ye kya hai? (Simple definition)

**MongoDB** sabse popular **document database** hai. Data **BSON documents** mein, **collections** mein. Isme **replica sets** (high availability) aur **sharding** (horizontal scale) built-in hain. Default storage engine **WiredTiger** (compression aur document-level concurrency ke saath).

## 2. Real-life analogy

**Head office aur branches:**
- **Replica set:** ek **head office (primary)** jahan saari entries (writes) hoti hain, aur **2 branches (secondaries)** jo head office ki copy rakhti hain. Head office band ho jaaye to branches **election karke naya head** chun leti hain (automatic failover).
- **Sharding:** customers ki files **alag-alag shehron ke head offices** mein baant di gayi hain (A-H Mumbai, I-P Delhi, ...). Har shehar ka apna head+branches (apna replica set). Ek **receptionist (mongos)** sahi shehar bhej deta hai.

## 3. Ye zaroori kyun hai? (Problem it solves)

Document DB ke fayde (flexible, nested data) ke saath:
- **High availability:** ek server mare to bhi data aur service chalu (replica set).
- **Horizontal scale:** data aur writes ek machine ki limit se bade ho jaayein to **shards** mein baanto.
- **Rich queries:** indexes, aggregation, geospatial, text, change streams.

## 4. Kaise kaam karta hai? (How it works)

### Architecture

```
                              ┌─────────────┐
   App (driver) ─────────────►│   mongos    │  ← query router (stateless, kai chalte hain)
                              └──────┬──────┘
                    config servers ◄─┤ (cluster metadata: kaun sa chunk kis shard par)
                    (replica set)    │
              ┌──────────────────────┼──────────────────────┐
              ▼                      ▼                      ▼
        ┌──────────┐           ┌──────────┐           ┌──────────┐
        │ Shard 1  │           │ Shard 2  │           │ Shard 3  │
        │ (replica │           │ (replica │           │ (replica │
        │   set)   │           │   set)   │           │   set)   │
        │ P  S  S  │           │ P  S  S  │           │ P  S  S  │   P = primary, S = secondary
        └──────────┘           └──────────┘           └──────────┘
```

### Replica set (HA)

- **1 primary** (saari writes) + **secondaries** (copy). Kam se kam **3 members** (odd number, election ke liye majority).
- **Replication:** primary har write **oplog** (operations ka capped collection) mein likhta hai, secondaries oplog padhke apply karte hain (**async**, to **replication lag** ho sakta hai).
- **Automatic failover:** primary mare to secondaries **election** (Raft-jaisa protocol) se naya primary chunti hain. Default election timeout ~10 second, to failover kuch seconds mein (is dauran writes unavailable).
- **Read preference:** `primary` (default, latest data), `secondary`/`secondaryPreferred` (read scale, par stale ho sakta hai), `nearest` (low latency).

### Write concern aur read concern (durability aur consistency ke dials)

| Write concern | Matlab | Risk |
|---|---|---|
| `w: 1` | Sirf primary ne likha to ack | Primary fail hua, secondaries tak nahi pahunchi to write **rollback ho sakti hai** |
| `w: "majority"` | Majority members ne likha tab ack | **Failover mein safe** (rollback nahi), thodi zyada latency |
| `j: true` | Journal (WAL) par fsync ke baad ack | Crash durability |

(MongoDB 5.0 se default write concern aam taur par `majority` hai, documented. Apne version ke docs verify karo.)

| Read concern | Matlab |
|---|---|
| `local` | Node ka latest data (rollback ho sakta hai) |
| `majority` | Sirf majority-committed data (rollback nahi) |
| `linearizable` | Sabse strong (slow) |
| `snapshot` | Transactions ke liye consistent snapshot |

> **Ye wahi consistency vs latency vs durability trade-off hai** (note 3.7, Section 8): `w: majority` + `readConcern: majority` = safer, slow; `w: 1` = fast, risky.

### Sharding

```
 Collection "orders" ko shard key se chunks mein todo:
   chunk A [user_id: min..hash 1000]  → Shard 1
   chunk B [hash 1001..2000]          → Shard 2     ← balancer chunks ko shards ke beech migrate karta hai
   chunk C ...
```

- **Shard key** (document ka ek field ya fields) tay karta hai document kis **chunk/shard** par jaayega. **Sabse important decision, galat chuna to badalna mushkil/mehnga** (naye versions mein resharding possible, par bhaari operation).
- **Chunks:** shard key range ke tukde (default size ~128 MB, version par depend). **Balancer** background mein chunks ko shards ke beech barabar karta hai.
- **Query routing:**
  - Query mein **shard key hai** → **targeted query**, sirf ek (ya kuch) shard.
  - Shard key **nahi** → **scatter-gather**: sab shards ko bhejo aur result merge (slow, scale nahi).

### Shard key ka chunav

| Strategy | Kaise | Fayda | Nuksan |
|---|---|---|---|
| **Hashed** (`{user_id: "hashed"}`) | Key ka hash | **Evenly distribution**, hot spot nahi | **Range queries** shard key par efficient nahi (sab shards) |
| **Ranged** (`{user_id: 1}`) | Key ranges | **Range queries targeted** | **Monotonic keys par hotspot** |

**Achhi shard key ke gun:** **High cardinality**, **low frequency** (kisi ek value par bahut saare documents nahi), **non-monotonic** (sequential nahi), aur queries mein **aati hai** (targeted queries).

| Candidate | Verdict |
|---|---|
| `{ user_id: "hashed" }` | **Achha**: even distribution, user-wise queries targeted |
| `{ _id: 1 }` (ObjectId) | **Bura**: monotonic, saari nayi writes **last chunk par** (hot shard) |
| `{ created_at: 1 }` | **Bura**: monotonic hotspot |
| `{ status: 1 }` | **Bura**: low cardinality, **jumbo chunks** (kuch hi values) |
| `{ tenant_id: 1, user_id: 1 }` (compound) | **Achha** multi-tenant ke liye |

### Indexes aur WiredTiger (short)

- Indexes **B-tree** (note 5.5). Compound, multikey, TTL, partial, text, 2dsphere.
- **WiredTiger:** document-level concurrency control (MVCC), compression (snappy/zstd), **journal (WAL)** + periodic **checkpoints**. (Internals Part 5C.)
- **Covered queries:** query ka jawab index se hi (projection ke saath), document padhna nahi.

### Transactions

- **Single-document operations atomic.**
- **Multi-document ACID transactions** (4.0 replica set, 4.2 sharded), snapshot isolation. Limits (time limit default ~60 s), performance cost. **Design se bacho** (related data ek document mein).

### Aur features (naam)

**Aggregation pipeline**, **change streams** (CDC), **time-series collections** (5.0+), **Atlas Search/Vector Search** (managed), **TTL indexes**, schema validation, MongoDB **Atlas** (managed cloud).

### MongoDB vs PostgreSQL (JSONB)

| | **MongoDB** | **PostgreSQL + JSONB** |
|---|---|---|
| Data model | Documents native | Relational + JSON columns |
| Transactions/joins | Limited (multi-doc costly) | **Full ACID, joins** |
| Horizontal scale | **Built-in sharding** | Manual/extensions (Citus) |
| Flexible schema | **Native** | JSONB columns |
| Ecosystem | Document-focused | **SQL ecosystem** |
| Kab | Document-first data, built-in sharding chahiye | Mostly relational + kuch flexible fields |

> **Interview honest answer:** Bahut saare use cases ke liye **PostgreSQL + JSONB** kaafi hai. MongoDB tab, jab data model document-first ho aur built-in sharding/HA ka fayda chahiye.

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Replica set** | Primary + secondaries, automatic failover |
| **Oplog** | Replication ke liye operations ka log |
| **mongos / config servers** | Sharded cluster ka router / metadata |
| **Chunk / balancer** | Shard key range ka tukda / chunks ko barabar karne wala process |
| **Jumbo chunk** | Itna bada chunk jo split/migrate nahi ho sakta (low-cardinality key) |
| **Scatter-gather** | Shard key ke bina query sab shards ko |
| **Arbiter** | Vote karta hai par data nahi rakhta (kam recommended) |
| **Write/Read concern, read preference** | Durability, consistency, kahan se padhna |

## 6. Trade-offs

| Fayda | Nuksan |
|---|---|
| Flexible documents, nested data | Relational integrity/joins kamzor |
| Built-in HA (replica sets) aur sharding | **Shard key galat = bada dard**, scatter-gather |
| Rich indexing aur aggregation | Memory/index sizing zaroori (working set RAM mein) |
| Managed Atlas, bada ecosystem | Multi-document transactions costly |
| | `w:1`/stale secondary reads ke consistency gotchas |

## 7. Real-world usage

- Catalogs, content management, user profiles, IoT/event data, mobile backends mein MongoDB common hai (publicly kai companies ke case studies hain, main specific internal claims nahi kar raha).
- **MongoDB Atlas** managed service kai cloud providers par.

## 8. Code

**CRUD, array update, aggregation, unique index.** `pip install pymongo` (asli server ke liye). **Maine ye logic `mongomock` (in-memory mock) par chalaya hai, asli MongoDB server par nahi.** Asli code mein bas `MongoClient(...)` badalta hai.

```python
import mongomock                          # asli: from pymongo import MongoClient
from pymongo.errors import DuplicateKeyError

client = mongomock.MongoClient()          # asli: MongoClient("mongodb://localhost:27017")
db = client["shop"]

# Embedded document: order + items ek hi document mein
db.orders.insert_many([
    {"_id": 1, "user": {"id": "u1", "name": "Aman"}, "status": "paid",
     "items": [{"sku": "laptop", "qty": 1, "price": 55000}, {"sku": "mouse", "qty": 2, "price": 500}], "total": 56000},
    {"_id": 2, "user": {"id": "u1", "name": "Aman"}, "status": "placed",
     "items": [{"sku": "keyboard", "qty": 1, "price": 1500}], "total": 1500},
    {"_id": 3, "user": {"id": "u2", "name": "Riya"}, "status": "paid",
     "items": [{"sku": "monitor", "qty": 1, "price": 9000}], "total": 9000},
])
print(db.orders.find_one({"_id": 1}, {"_id": 0, "items": 1})["items"])        # ek read mein order + items

# Nested field aur array par query
print([d["_id"] for d in db.orders.find({"user.id": "u1", "status": "paid"})])
print([d["_id"] for d in db.orders.find({"items.sku": "mouse"})])

# Update operators: $push, $inc, $set (poora document rewrite nahi)
db.orders.update_one({"_id": 2}, {"$push": {"items": {"sku": "pad", "qty": 1, "price": 200}}, "$inc": {"total": 200}})
db.orders.update_one({"_id": 2}, {"$set": {"status": "paid"}})

# Aggregation pipeline
pipeline = [{"$match": {"status": "paid"}},
            {"$group": {"_id": "$user.name", "orders": {"$sum": 1}, "spent": {"$sum": "$total"}}},
            {"$sort": {"spent": -1}}]
print(list(db.orders.aggregate(pipeline)))

# Unique index
db.users.create_index("email", unique=True)
db.users.insert_one({"email": "aman@x.com", "name": "Aman"})
try:
    db.users.insert_one({"email": "aman@x.com", "name": "Duplicate"})
except DuplicateKeyError:
    print("DuplicateKeyError: unique index ne rok diya")
```

**Output (mongomock par asli run):**

```
[{'sku': 'laptop', 'qty': 1, 'price': 55000}, {'sku': 'mouse', 'qty': 2, 'price': 500}]
[1]
[1]
{'status': 'paid', 'items': [{'sku': 'keyboard'}, {'sku': 'pad'}], 'total': 1700}
[{'orders': 2, 'spent': 57700, '_id': 'Aman'}, {'orders': 1, 'spent': 9000, '_id': 'Riya'}]
DuplicateKeyError: unique index ne rok diya
```

**Replica set, write/read concern (reference, run nahi kiya):**

```python
from pymongo import MongoClient, WriteConcern, ReadPreference
from pymongo.read_concern import ReadConcern

client = MongoClient("mongodb://h1:27017,h2:27017,h3:27017/?replicaSet=rs0")   # replica set (failover automatic)

orders = client.shop.get_collection(
    "orders",
    write_concern=WriteConcern(w="majority", j=True),       # majority ack + journal fsync (safe)
    read_concern=ReadConcern("majority"),                    # sirf majority-committed data
    read_preference=ReadPreference.PRIMARY,                  # latest chahiye to primary
)

# Multi-document transaction (jab zaroori ho; costly)
with client.start_session() as s:
    with s.start_transaction():
        client.shop.accounts.update_one({"_id": 1}, {"$inc": {"balance": -300}}, session=s)
        client.shop.accounts.update_one({"_id": 2}, {"$inc": {"balance": +300}}, session=s)
```

**Sharding setup (mongosh, reference, run nahi kiya):**

```javascript
sh.enableSharding("shop")
sh.shardCollection("shop.orders", { user_id: "hashed" })   // hashed shard key: even distribution
// Query mein user_id ho to targeted:  db.orders.find({ user_id: "u1" })
// user_id na ho to scatter-gather (sab shards)
```

**Explain se dekho query index use kar rahi hai ya nahi:**

```javascript
db.orders.find({ "user.id": "u1" }).explain("executionStats")
// winningPlan: IXSCAN (index) ya COLLSCAN (poora scan = problem)
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| Shard key = `_id`/timestamp (monotonic) | Hashed ya non-monotonic high-cardinality key |
| Low-cardinality shard key (`status`) | Jumbo chunks, uneven |
| Query mein shard key nahi (scatter-gather) | Shard key query mein, ya index/model badlo |
| `w: 1` aur failover mein data loss ka dhyan nahi | `w: majority` critical data ke liye |
| Secondary se read karke "latest" ki ummeed | Replication lag, stale reads |
| Unbounded arrays | 16 MB limit, document bloat |
| `$lookup`-heavy relational design | Embed ya SQL |
| Index ke bina queries (COLLSCAN) | `explain()` se verify, indexes |
| Working set RAM se bada | Disk reads, slow. Sizing |
| Sab kuch multi-document transactions mein | Single-document design |
| Arbiter par nirbhar HA | Data-bearing members (3) |
| "MongoDB = no schema, no validation" | Validators, schema versioning |

## 10. Interview Corner

**Q1. MongoDB ka architecture batao (replica set aur sharding).**
> "Replica set mein ek primary (writes) aur secondaries hote hain jo oplog se async replicate karte hain, aur primary fail hone par election se automatic failover. Sharded cluster mein data shard key se chunks mein kai shards (har ek replica set) par baanta jaata hai, mongos queries route karta hai aur config servers metadata rakhte hain, aur balancer chunks ko barabar karta hai."

**Q2. Shard key kaise chunte ho?**
> "High cardinality, low frequency, non-monotonic, aur wo jo queries mein aati ho taaki queries targeted hon. Hashed key distribution even karti hai par range queries efficient nahi. Monotonic keys (ObjectId, timestamp) par hotspot hota hai, low-cardinality (status) par jumbo chunks."

**Q3. Targeted query aur scatter-gather mein difference?**
> "Query mein shard key ho to mongos sirf relevant shard(s) ko bhejta hai (targeted, fast). Shard key na ho to sab shards ko bhejke result merge karta hai (scatter-gather), jo scale nahi hota aur slow."

**Q4. Write concern aur read concern kya hain?**
> "Write concern batata hai write kitne members par pahunchne par ack milega: w:1 sirf primary, w:majority majority par (failover mein rollback nahi, safe). Read concern batata hai kaun sa data dikhega: local, majority (sirf majority-committed), linearizable. Ye durability, consistency aur latency ka trade-off hain."

**Q5. Replica set mein primary fail ho to kya hota hai?**
> "Secondaries heartbeat miss karti hain, election hota hai (Raft-jaisa), majority vote se naya primary chuna jaata hai, kuch seconds mein. Is dauran writes unavailable. w:1 se likhi jo writes replicate nahi hui thi wo rollback ho sakti hain, w:majority se nahi."

**Q6. MongoDB vs PostgreSQL JSONB?**
> "MongoDB document-native hai aur built-in sharding aur HA deta hai. PostgreSQL JSONB mein relational plus flexible fields, full ACID aur joins, aur mature SQL ecosystem. Bahut saare use cases ke liye JSONB kaafi, MongoDB tab jab data document-first ho aur built-in horizontal scaling chahiye."

**Q7. MongoDB mein transactions?**
> "Single document par operations atomic. Multi-document ACID transactions 4.0 (replica set) aur 4.2 (sharded) se, snapshot isolation par, par costly aur time-limited, isliye data model aisa banao ki related data ek document mein ho."

**Q8. Slow query kaise debug karoge?**
> "explain('executionStats') se dekhta hoon COLLSCAN ya IXSCAN, docs examined vs returned. Phir compound index, covered query, ya query/model badalna. Profiler/slow query log se slow ops pakadta hoon."

**Follow-up / trap:**
- *"Secondary se read karoge to kya risk?"* → Replication lag se stale data. Read-your-writes bhi toot sakta hai. Strong chahiye to primary ya majority read concern.
- *"Shard key baad mein badal sakte hain?"* → Naye versions mein resharding possible hai par bhaari operation. Isliye shuru mein sahi chuno.
- *"ObjectId shard key kyun bura?"* → Roughly increasing hai, to saari nayi inserts last chunk (ek shard) par, hotspot. Hashed ya compound key.

**Design mein kaise bring karein:**
> "Document-first data (catalog/profiles) ke liye MongoDB replica set (3 nodes, multi-AZ), `w: majority` critical writes ke liye. Scale ke liye sharding, shard key `{tenant_id, user_id}` ya hashed `user_id`, queries mein shard key. Indexes explain se verify, aur working set RAM mein."

## 11. Quick Revision

- **MongoDB** = document DB: **replica set (HA)** + **sharding (scale)**, engine **WiredTiger**.
- **Replica set:** 1 primary + secondaries, **oplog** async replication, **election failover**, min 3 members.
- **`w:1` risky (rollback), `w:majority` safe.** Read concern **majority**. Secondary reads = **stale**.
- **Shard key:** high cardinality + low frequency + **non-monotonic**. **Hashed** = even, **ranged** = range queries. **ObjectId/timestamp = hotspot.**
- **Targeted** (shard key hai) vs **scatter-gather** (nahi).
- Single-doc atomic, **multi-doc transactions costly**. Bahut cases mein **PostgreSQL JSONB** kaafi.

---
---

