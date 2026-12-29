# 05 — Database Fundamentals (Part 1 of 3): Relational Databases

> **Part 5A covers:** Relational Databases (PostgreSQL, MySQL) · Tables, Relationships, Primary & Foreign Keys · Joins · Indexing · B-Tree & B+ Tree · Query Optimization · Transactions & ACID · Normalization & Denormalization
> **Next (Part 5B):** NoSQL Databases (Document, Key-Value, Wide-Column, Graph) + MongoDB / Cassandra / DynamoDB
> **Part 5C:** Database Internals (Storage Engines, WAL, MVCC, Locking, Isolation Levels) + Database Design Decisions (SQL vs NoSQL, Schema Design, Data Modeling)

---

## Is part ka roadmap

| # | Note | Kya milega | Depth |
|---|---|---|---|
| 5.1 | Relational Databases: PostgreSQL & MySQL | RDBMS kya hai, query ka safar, PG vs MySQL | Full |
| 5.2 | Tables, Relationships, Primary & Foreign Keys | 1:1, 1:N, M:N, constraints, ID strategies (auto-increment vs UUID vs Snowflake) | Full (grouped) |
| 5.3 | Joins | INNER/LEFT/FULL/anti-join, join algorithms, pitfalls | Full |
| 5.4 | Indexing | Kab, kaise, composite/covering/partial, real EXPLAIN timings | Full |
| 5.5 | B-Tree & B+ Tree | Structure, height, fanout, clustered vs secondary | Full |
| 5.6 | Query Optimization | EXPLAIN ANALYZE, sargability, pagination, N+1 | Full |
| 5.7 | Transactions & ACID | Atomicity, isolation intro, lost update, deadlock | Full (grouped) |
| 5.8 | Normalization & Denormalization | 1NF-3NF, anomalies, kab denormalize karein | Full (grouped) |

**Numbering:** Is section ke notes `5.1, 5.2 ...` hain, aur teeno parts (5A, 5B, 5C) mein chalega.

**Ye part kaise banaya:** Maine **asli PostgreSQL 16** install karke saare SQL aur Python demos chalaye. Jahan **"asli run"** likha hai, wo output sachmuch us database se aaya hai (timings machine par depend karte hain, par pattern wahi rehta hai). MySQL ke baare mein jo bhi likha hai wo documented behavior par hai, maine MySQL run nahi kiya.

**Repeated topics ka rule:** **Isolation levels, MVCC, locking, WAL** ki poori detail **Part 5C** mein aayegi. Yahan ACID aur transactions ka base hai, aur isolation ka sirf ek real demo. **Connection pooling** Section 4 (note 4.12) mein ho chuka hai.

---
---

# 5.1 Relational Databases: PostgreSQL & MySQL

## 1. Ye kya hai? (Simple definition)

**Relational Database (RDBMS)** mein data **tables** (rows aur columns) mein store hota hai, aur tables ke beech **relationships** (keys ke zariye) hote hain. Tum data ko **SQL (Structured Query Language)** se padhte aur badalte ho. Ye **schema**, **constraints** (rules) aur **transactions** (ACID) enforce karta hai.

Relational model ka idea **E.F. Codd** ne 1970 mein diya tha. Aaj bhi duniya ke zyadatar business data ke peeche yahi hai.

**Do sabse popular open-source RDBMS: PostgreSQL aur MySQL.**

## 2. Real-life analogy

**School ke registers:**
- **Students register** (roll no, naam, class), **Fees register** (roll no, amount, date), **Marks register** (roll no, subject, marks).
- Teeno alag registers hain par **roll number** se jude hain. Naam sirf ek jagah likha hai, baaki jagah roll number.
- Principal poochta hai "Class 10 ke un bachon ki list jinki fees baaki hai aur marks 40 se kam" → alag registers ko **roll number se jodke** jawab (ye **JOIN** hai).
- **Rule:** fees register mein aisa roll number nahi ho sakta jo students register mein hai hi nahi (**foreign key**).

## 3. Ye zaroori kyun hai? (Problem it solves)

Excel/files mein data rakhoge to:
- **Duplicate aur inconsistent** data (ek hi customer ka address 5 jagah, 3 jagah purana).
- **Ek saath kai users** likhein to data kharab ho jaata hai (concurrency).
- **Crash** ke beech mein data aadha likha reh jaata hai (durability/atomicity).
- Complex sawal ("pichhle mahine har city mein top 3 products") ke liye programming karni padti hai.

RDBMS deta hai: **structured data, integrity rules, powerful queries (SQL), concurrent access, aur crash-safety (ACID).**

## 4. Kaise kaam karta hai? (How it works)

### Ek query ka safar (andar kya hota hai)

```
 Client:  SELECT * FROM orders WHERE user_id = 42;
    │
    ▼
 ┌────────────────────── DATABASE SERVER ──────────────────────┐
 │ 1. Connection (auth, session)                                │
 │ 2. PARSER      : SQL sahi hai? (syntax)                      │
 │ 3. ANALYZER    : tables/columns exist? permissions?          │
 │ 4. PLANNER/OPTIMIZER : kaun sa raasta sabse sasta?           │
 │       (seq scan ya index scan? join order? join algorithm?)  │
 │ 5. EXECUTOR    : plan chalata hai                            │
 │ 6. STORAGE ENGINE : pages (8-16 KB blocks) padhta/likhta hai │
 │       ├── Buffer cache/pool (RAM mein hot pages)             │
 │       ├── WAL (crash safety)                                 │
 │       └── Data files (disk)                                  │
 └──────────────────────────────────────────────────────────────┘
    │
    ▼
 Result rows client ko
```

**Optimizer** sabse dimaagi hissa hai: tum sirf **kya chahiye** (declarative) batate ho, **kaise nikalna hai** wo optimizer tay karta hai (statistics ke basis par). Isiliye ek hi query ka plan data badalne par badal sakta hai.

### SQL ki categories

| Category | Matlab | Example |
|---|---|---|
| **DDL** (Definition) | Structure | `CREATE TABLE`, `ALTER`, `DROP`, `CREATE INDEX` |
| **DML** (Manipulation) | Data badalna | `INSERT`, `UPDATE`, `DELETE` |
| **DQL** (Query) | Data padhna | `SELECT` |
| **TCL** (Transaction) | Transactions | `BEGIN`, `COMMIT`, `ROLLBACK` |
| **DCL** (Control) | Permissions | `GRANT`, `REVOKE` |

### Row-oriented storage

RDBMS (PostgreSQL, MySQL) aam taur par **row-oriented** hote hain: ek row ka poora data ek saath disk par. **OLTP** (orders, payments: ek record padho/likho) ke liye best. **Analytics (OLAP)** ke liye **column-oriented** stores (BigQuery, Redshift, ClickHouse) behtar hote hain (Section 5C/17 mein mention).

### PostgreSQL vs MySQL

| | **PostgreSQL** | **MySQL** (InnoDB) |
|---|---|---|
| Positioning | Feature-rich, standards-compliant, **extensible** | Simple, mature, web-scale mein bahut popular |
| Ownership | Community project (open-source) | Oracle ke paas (open-source + forks jaise **MariaDB**) |
| Connection model | **Process per connection** | **Thread per connection** |
| Default isolation | **READ COMMITTED** | **REPEATABLE READ** |
| MVCC | Rows ke multiple versions table mein (heap), **VACUUM** se saaf | Purane versions **undo log** mein |
| Table/index layout | Heap table + alag indexes (sab secondary) | **Clustered index**: table khud primary key B+ Tree mein |
| Page size (default) | 8 KB | 16 KB |
| Advanced features | **JSONB** (indexable), arrays, range types, CTEs, window functions, partial/expression indexes, GIN/GiST, full-text, **extensions** (PostGIS, pgvector) | JSON type, window functions, CTEs, full-text; kam exotic types |
| Replication | Streaming + logical replication | Binlog-based (async, semi-sync, Group Replication) |
| Storage engines | Ek (heap) | **Pluggable** (InnoDB default) |
| Typical use | Complex queries, analytics-ish OLTP, geospatial, "default choice" naye projects mein | Simple high-read web apps, bade legacy/LAMP ecosystems |

**Dono managed services mein milte hain:** AWS RDS, Google Cloud SQL, Azure, aur **Amazon Aurora** (MySQL-compatible aur PostgreSQL-compatible dono editions).

**Practical advice:** Naya project ho aur koi khaas constraint na ho to **PostgreSQL** ek safe default hai (features aur correctness). Team MySQL mein expert ho ya ecosystem MySQL ka ho to MySQL bhi bilkul theek. **"Sahi schema aur indexes" is bahas se zyada important hai.**

**Aur options (naam yaad rakho):** SQLite (embedded, ek file), SQL Server, Oracle; **NewSQL** (CockroachDB, Google Spanner, TiDB: SQL + horizontal scaling, Part 5C).

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Schema** | Tables, columns, types aur constraints ka structure |
| **OLTP vs OLAP** | Chhote, bahut saare transactions (orders) vs bade analytical queries (reports) |
| **Primary / Replica** | Writes primary par, reads replicas par (Section 8, 10) |
| **Stored procedures / triggers** | DB ke andar logic (kam use karte hain, testing/versioning mushkil) |
| **View / Materialized view** | Saved query / saved query ka stored result |
| **CTE (`WITH`)** | Query ko readable parts mein todna |
| **Window functions** | `ROW_NUMBER() OVER (...)`, ranking/running totals |

## 6. Trade-offs

| RDBMS ke fayde | Limits |
|---|---|
| **ACID**, integrity, strong consistency | **Horizontal write scaling mushkil** (sharding manual aur complex) |
| Powerful SQL, joins, aggregations | Schema change bade tables par bhaari |
| Mature tooling, ecosystem | Ek primary writes ka bottleneck |
| Predictable behavior | Unstructured/flexible data ke liye NoSQL zyada natural (Part 5B) |

**Kab RDBMS:** structured data, relationships, transactions (orders, payments, inventory, users), complex queries. **Aksar default choice hona chahiye**, jab tak scale ya data shape kuch aur na maange.

## 7. Real-world usage

- **PostgreSQL** aur **MySQL** duniya ki bahut badi websites aur companies mein core transactional store hain (publicly documented). Instagram jaisi companies ne PostgreSQL par bade scale tak kaam kiya (publicly bataya hai).
- **MySQL** bahut badi web-scale deployments mein (jaise Facebook ke MySQL-based infra ke bare mein publicly likha gaya hai) aur Vitess jaise sharding layers ke saath.
- Payments, banking, e-commerce orders ka core almost hamesha RDBMS hota hai.

## 8. Code

**Python se PostgreSQL (`psycopg2`)**: parameterized queries aur transaction. `pip install psycopg2-binary`. **Maine chalaya hai.**

```python
import psycopg2
from psycopg2.extras import RealDictCursor

conn = psycopg2.connect("dbname=shop user=postgres host=/var/run/postgresql")

# 'with conn' = ek transaction: andar sab theek to COMMIT, exception aaye to ROLLBACK
with conn, conn.cursor(cursor_factory=RealDictCursor) as cur:
    cur.execute("INSERT INTO products (name, price) VALUES (%s, %s) RETURNING id", ("Webcam", 2500))
    pid = cur.fetchone()["id"]
    cur.execute("UPDATE products SET price = price + 100 WHERE id = %s", (pid,))
    cur.execute("SELECT id, name, price FROM products WHERE id = %s", (pid,))
    print("READ  :", dict(cur.fetchone()))
    cur.execute("DELETE FROM products WHERE id = %s", (pid,))
    print("DELETE: rows =", cur.rowcount)
```

**Output (asli run):**

```
READ  : {'id': 34, 'name': 'Webcam', 'price': 2600}
DELETE: rows = 1
```

**Dhyan do:** `%s` placeholders se **SQL injection nahi hota** (note 3.8). Kabhi f-string se SQL mat banao. Asli apps mein **connection pool** use karo (note 4.12).

`psql` (PostgreSQL ka CLI) ke kaam ke commands:

```sql
\l                -- databases ki list
\c shop           -- database badlo
\dt               -- tables
\d orders         -- table ka structure (columns, indexes, FKs)
\timing on        -- har query ka time dikhao
EXPLAIN ANALYZE SELECT ...;   -- plan + asli execution (note 5.6)
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "SQL = purana, NoSQL = modern, to NoSQL lo" | RDBMS aksar sahi default. Choice workload par (Part 5C) |
| "RDBMS scale nahi hota" | Replicas, caching, partitioning se bahut scale hota hai. Writes ki sharding mushkil hai |
| `SELECT *` har jagah | Sirf zaroori columns (bandwidth, covering index) |
| Query ko string jodke banana | Parameterized queries |
| Business logic poora stored procedures mein | Maintain/test/version mushkil, scale mushkil |
| "PostgreSQL ya MySQL, ek hi hai" | Architecture aur defaults alag (isolation, MVCC, clustered index) |
| Optimizer par bharosa na karna / hints har jagah | Pehle statistics, indexes, query ठीक करो |

## 10. Interview Corner

**Q1. RDBMS kya hai? Kyun use karte hain?**
> "Data ko tables mein rows aur columns ke roop mein store karta hai, keys se relationships banata hai, SQL se query hota hai, aur schema, constraints aur ACID transactions enforce karta hai. Structured data, integrity aur complex queries ke liye."

**Q2. Ek SQL query database ke andar kaise execute hoti hai?**
> "Parser syntax check karta hai, analyzer tables/columns aur permissions verify karta hai, optimizer statistics ke basis par sabse sasta plan chunta hai (index ya seq scan, join order/algorithm), executor plan chalata hai, aur storage engine buffer cache aur disk pages se data laata hai."

**Q3. PostgreSQL aur MySQL mein key differences?**
> "PostgreSQL process-per-connection hai, feature-rich (JSONB, extensions, advanced indexes), MVCC heap mein versions rakhke VACUUM se saaf karta hai, default isolation READ COMMITTED. MySQL InnoDB thread-per-connection hai, clustered primary key index, undo-log based MVCC, default REPEATABLE READ. Dono mature hain, choice team aur requirements par."

**Q4. OLTP aur OLAP mein difference?**
> "OLTP mein bahut saare chhote transactions (orders, payments), row-oriented RDBMS. OLAP mein bade analytical queries bahut saare rows par, column-oriented warehouses (BigQuery, Redshift, ClickHouse) behtar."

**Q5. RDBMS ko scale kaise karte hain?**
> "Vertical scaling, indexes aur query tuning, caching, read replicas reads ke liye, partitioning/sharding writes aur data size ke liye. (Section 8, 10.)"

**Q6. Aap PostgreSQL kab chunoge, kab MySQL?**
> "Naye project mein aam taur par PostgreSQL feature set aur correctness ke liye. Agar team ka MySQL expertise ya existing ecosystem hai, ya simple high-read workload hai, to MySQL bhi. Dono mein sahi schema aur indexes zyada important."

**Follow-up / trap:**
- *"Optimizer galat plan chuna to kya karoge?"* → `EXPLAIN ANALYZE` dekho, `ANALYZE` se statistics refresh, index ya query rewrite, aur last resort hints. (Note 5.6.)
- *"ORM use karna theek hai?"* → Productivity ke liye haan, par generated queries (N+1) aur plans dekhte raho.

**Design mein kaise bring karein:**
> "Core transactional data (users, orders, payments) ke liye main RDBMS (PostgreSQL) rakhunga: ACID aur relationships chahiye. Reads ke liye cache aur read replicas, aur bahut zyada scale par partitioning/sharding. Baaki workloads (search, analytics, feeds) ke liye alag specialized stores."

## 11. Quick Revision

- **RDBMS** = tables + relationships + **SQL** + schema/constraints + **ACID**.
- Query path: **parser → analyzer → optimizer → executor → storage engine**. Optimizer **declarative → physical plan** banata hai.
- **PostgreSQL**: process/connection, JSONB+extensions, heap+VACUUM, default **READ COMMITTED**. **MySQL InnoDB**: thread/connection, **clustered PK**, undo-log MVCC, default **REPEATABLE READ**.
- Row-oriented = **OLTP**. Column-oriented = **OLAP**.
- Strong: integrity, joins, transactions. Weak: **horizontal write scaling**.
- Parameterized queries hamesha. Default choice jab tak kuch aur na maange.

---
---

# 5.2 Tables, Relationships, Primary & Foreign Keys

> **Grouped note:** Tables, relationships aur keys ek hi cheez ke hisse hain: data ko sahi tarah se model karna.

## 1. Ye kya hai? (Simple definition)

- **Table:** Ek entity ka data (users, orders). **Row (tuple/record)** = ek item, **column (attribute)** = ek property.
- **Relationship:** Tables ke beech link (ek user ke kai orders).
- **Primary Key (PK):** Row ko **unique pehchanne** wala column(s). **Foreign Key (FK):** Dusri table ke PK ko **point** karne wala column, jo **referential integrity** enforce karta hai.

## 2. Real-life analogy

- **Aadhaar number = Primary Key:** har insaan ka unique, kabhi khaali nahi, duplicate nahi.
- **PAN card par Aadhaar link = Foreign Key:** PAN record mein jo Aadhaar likha hai wo **asli Aadhaar database mein hona zaroori** hai. Nakli number daalne se system mana kar deta hai.
- **Shaadi ka card aur guest list:** ek guest ek se zyada card (1:N), ek card par kai guests ke naam (N:M, beech mein ek list/register chahiye).

## 3. Ye zaroori kyun hai? (Problem it solves)

- **PK ke bina** pata nahi chalta kaunsi row kaunsi hai ("Aman" naam ke 3 log).
- **FK ke bina** orphan data ban jaata hai: order hai par uska user exist hi nahi karta.
- Data ek jagah rakhke (user ka naam sirf `users` mein) **duplicate aur inconsistency** hatate hain.

## 4. Kaise kaam karta hai? (How it works)

### Constraints (database khud rules enforce karta hai)

| Constraint | Matlab |
|---|---|
| `NOT NULL` | Khaali nahi ho sakta |
| `UNIQUE` | Duplicate nahi (jaise email) |
| `PRIMARY KEY` | `UNIQUE` + `NOT NULL`, table mein ek hi |
| `FOREIGN KEY` | Value dusri table mein exist karni chahiye |
| `CHECK` | Custom rule (`price >= 0`) |
| `DEFAULT` | Value na di to default |

**Maine ye schema asli PostgreSQL par banaya aur constraints todke dekhe:**

```sql
CREATE TABLE users (
  id         BIGSERIAL PRIMARY KEY,
  email      TEXT NOT NULL UNIQUE,
  name       TEXT NOT NULL,
  city       TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE products (
  id    BIGSERIAL PRIMARY KEY,
  name  TEXT NOT NULL,
  price INT  NOT NULL CHECK (price >= 0)
);

CREATE TABLE orders (
  id         BIGSERIAL PRIMARY KEY,
  user_id    BIGINT NOT NULL REFERENCES users(id) ON DELETE RESTRICT,   -- foreign key
  status     TEXT   NOT NULL DEFAULT 'placed',
  amount     INT    NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE order_items (                       -- many-to-many ka junction table
  order_id   BIGINT NOT NULL REFERENCES orders(id)   ON DELETE CASCADE,
  product_id BIGINT NOT NULL REFERENCES products(id),
  qty        INT    NOT NULL CHECK (qty > 0),
  PRIMARY KEY (order_id, product_id)             -- composite primary key
);
```

**Constraint violations (asli errors):**

```
INSERT INTO orders (user_id, amount) VALUES (999, 100);
ERROR:  insert or update on table "orders" violates foreign key constraint "orders_user_id_fkey"
DETAIL:  Key (user_id)=(999) is not present in table "users".

DELETE FROM users WHERE id = 1;
ERROR:  update or delete on table "users" violates foreign key constraint "orders_user_id_fkey" on table "orders"
DETAIL:  Key (id)=(1) is still referenced from table "orders".

INSERT INTO products (name, price) VALUES ('Bad', -5);
ERROR:  new row for relation "products" violates check constraint "products_price_check"
```

Database ne **galat data ko andar aane hi nahi diya.** Application ke bug se bhi integrity bachi.

### Relationships ke 3 types

```
 ONE-TO-ONE (1:1)       users ──── user_profiles      (ek user, ek profile)
                        PK hi FK bhi: user_profiles.user_id = PK + FK

 ONE-TO-MANY (1:N)      users ───< orders             (ek user, kai orders)
                        FK "many" wali table mein (orders.user_id)

 MANY-TO-MANY (M:N)     orders >───< products         (ek order mein kai products,
                              via order_items         ek product kai orders mein)
                        beech mein JUNCTION table, jisme dono ke FK (+ extra columns jaise qty)
```

**ER diagram (is schema ka):**

```
 ┌─────────┐ 1       N ┌──────────┐ 1       N ┌─────────────┐ N       1 ┌──────────┐
 │  users  │───────────│  orders  │───────────│ order_items │───────────│ products │
 │ id (PK) │           │ id (PK)  │           │ order_id FK │           │ id (PK)  │
 │ email   │           │ user_id  │           │ product_id  │           │ name     │
 │ name    │           │   (FK)   │           │ qty         │           │ price    │
 └─────────┘           └──────────┘           │ PK(order_id,│           └──────────┘
                                              │   product_id)│
                                              └─────────────┘
```

### Keys ki family

| Key | Matlab |
|---|---|
| **Primary key** | Chuni hui unique pehchaan (table mein ek) |
| **Candidate key** | Jo bhi column(s) unique pehchan sakte hain (PK inme se ek) |
| **Unique key** | Unique par PK nahi, NULL allowed (DB-wise rules alag) |
| **Composite key** | Kai columns milke (order_id, product_id) |
| **Surrogate key** | Banawati ID (auto-increment/UUID), business meaning nahi |
| **Natural key** | Asli data jaise email/PAN |
| **Foreign key** | Dusri table ke key ko refer |

**Surrogate vs natural:** Email ko PK mat banao. **Email badal sakti hai** (aur FK mein har jagah update karni padegi), lambi hai (index bada), aur privacy issue. **Surrogate ID PK** rakho, email par `UNIQUE`.

### Referential actions (parent delete/update hone par child ka kya?)

| Action | Matlab |
|---|---|
| `RESTRICT` / `NO ACTION` | Parent delete karne se **mana** (jab tak child hain) |
| `CASCADE` | Parent delete → child bhi delete (order delete → order_items delete) |
| `SET NULL` | Child ka FK NULL |
| `SET DEFAULT` | Child ka FK default value |

**Dhyan:** `CASCADE` khatarnak ho sakta hai (ek delete se hazaaron rows). Business data par `RESTRICT` ya **soft delete** (`deleted_at` column) safer.

### Primary key ke liye ID strategy (system design ka favourite sawal)

| Strategy | Fayda | Nuksan |
|---|---|---|
| **Auto-increment** (`BIGSERIAL`/`IDENTITY`/`AUTO_INCREMENT`) | Chhota (8 B), ordered, index mein insert fast | **Guessable** (`/orders/1043`), **distributed/sharded setup mein mushkil** (ek central counter), merge karna mushkil |
| **UUID v4** (random, 16 B) | Globally unique, koi coordination nahi, unguessable | **Random** hone se B+ Tree index mein inserts bikhre (page splits, cache locality kharab), bada (16 B) |
| **UUID v7 / ULID** (time-ordered) | Globally unique **aur** roughly sorted, insert-friendly (UUIDv7 ab RFC 9562 mein standardized) | Time leak, thoda bada |
| **Snowflake-style ID** (64-bit: timestamp + machine ID + sequence) | Chhota, time-sorted, distributed generation | Generator infra aur clock sync chahiye (Section 22) |

**Rule:** Single DB mein auto-increment bilkul theek. **Distributed/sharded** ya public IDs ke liye time-ordered ID (UUIDv7/ULID/Snowflake).

### FK aur large-scale systems

FK constraints **integrity** dete hain par **cost** bhi: har insert par parent lookup, locks, aur **sharding mein cross-shard FK possible nahi**, online schema changes mushkil. Isliye bahut bade systems aksar **FK constraint hata ke integrity application level par enforce** karte hain (aur periodic consistency checks). **Chhote/medium systems mein FK rakho.**

### FK par index lagao

| DB | Behavior |
|---|---|
| **PostgreSQL** | FK column par **automatic index nahi** banta. `orders(user_id)` par khud `CREATE INDEX` karo, warna join aur parent delete slow |
| **MySQL InnoDB** | FK ke liye index **zaroori** hai aur na ho to khud bana deta hai |

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **NULL** | "Pata nahi/nahi hai". `NULL = NULL` false/unknown hota hai. `IS NULL` use karo. `COUNT(col)` NULLs ko ignore karta hai |
| **Junction/bridge table** | M:N ko 2 × 1:N mein todta hai |
| **Soft delete** | Row delete karne ke bajaye `deleted_at` set (recovery, audit) |
| **Data types** | `INT/BIGINT`, `TEXT/VARCHAR`, `NUMERIC` (paisa), `BOOLEAN`, `TIMESTAMPTZ`, `JSONB`, `UUID` |
| **Money** | `INT` (minor units) ya `NUMERIC`. **`FLOAT` kabhi nahi** (note 4.4) |
| **Timestamps** | `TIMESTAMPTZ` (UTC) rakho |

## 6. Trade-offs

| Decision | Fayda | Nuksan |
|---|---|---|
| FK constraints | Integrity, DB-level safety | Write overhead, sharding/online migration mushkil |
| Surrogate ID | Stable, chhota | Natural uniqueness alag se enforce (`UNIQUE`) |
| Auto-increment | Simple, fast | Guessable, distributed mushkil |
| UUID v4 | Unique, unguessable | Index locality kharab |
| Soft delete | Recovery, audit | Har query mein `deleted_at IS NULL`, unique constraints tricky |
| `ON DELETE CASCADE` | Kam code | Accidental mass delete |

## 7. Real-world usage

- **Instagram/Twitter-jaise** companies ne distributed time-sortable ID schemes publicly describe kiye (Twitter ka **Snowflake** famous hai).
- Zyadatar OLTP apps: `id BIGINT` auto-increment ya UUID PK, FK constraints ke saath, aur critical natural keys par `UNIQUE`.

## 8. Code

Upar ka schema aur constraint errors **asli PostgreSQL run** ke hain. Junction table ka fayda **3-table join** mein dikhega (note 5.3).

**Ek aur: 1:1 relationship (PK = FK):**

```sql
CREATE TABLE user_profiles (
  user_id BIGINT PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,   -- PK bhi, FK bhi
  bio     TEXT,
  avatar  TEXT
);
```

**Self-referencing FK (hierarchy):**

```sql
CREATE TABLE employees (
  id         BIGSERIAL PRIMARY KEY,
  name       TEXT NOT NULL,
  manager_id BIGINT REFERENCES employees(id)      -- manager bhi isi table ka employee
);
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| Email/phone ko PK banana | Surrogate ID + `UNIQUE` |
| FK nahi lagana ("app dekh lega") | Integrity DB-level par (jab tak scale constraints na ho) |
| PostgreSQL mein FK column par index na lagana | Joins aur deletes slow. Index lagao |
| `CASCADE` har jagah | Accidental mass delete. `RESTRICT`/soft delete |
| M:N ko comma-separated column (`"1,2,3"`) mein | Junction table |
| `NULL` ko value samajhna (`= NULL`) | `IS NULL` |
| Paisa `FLOAT` mein | Integer minor units / `NUMERIC` |
| Random UUID v4 ko hamesha PK banana (badi write-heavy table) | Time-ordered (UUIDv7/ULID) consider karo |
| Soft delete ke saath unique constraint bhoolna | Partial unique index (`WHERE deleted_at IS NULL`) |

## 10. Interview Corner

**Q1. Primary key aur foreign key kya hain?**
> "Primary key row ko uniquely identify karta hai, unique aur not null hota hai. Foreign key dusri table ke key ko refer karta hai aur referential integrity enforce karta hai, yaani orphan rows nahi ban sakti."

**Q2. Many-to-many relationship kaise model karte ho?**
> "Junction (bridge) table se. Jaise orders aur products ke beech order_items, jisme dono ke foreign keys aur extra attributes (qty) hote hain, aur (order_id, product_id) composite primary key."

**Q3. Surrogate key aur natural key mein difference? Kya choose karoge?**
> "Natural key asli data hai (email, PAN), surrogate banawati ID. Aam taur par surrogate PK rakhta hoon kyunki natural keys badal sakti hain aur bade hote hain, aur natural uniqueness ke liye UNIQUE constraint."

**Q4. Auto-increment vs UUID?**
> "Auto-increment chhota aur ordered hai, index inserts fast, par guessable aur distributed setup mein central counter chahiye. UUID v4 globally unique aur unguessable hai par random hone se index locality kharab hoti hai aur 16 byte hai. Distributed systems mein time-ordered IDs (UUIDv7, ULID, Snowflake) achhe hain."

**Q5. Snowflake ID kya hai?**
> "64-bit time-sortable ID: timestamp bits, machine/datacenter ID bits aur per-millisecond sequence. Har node bina coordination ke unique, roughly ordered IDs bana sakta hai. Clock skew ka dhyan rakhna padta hai."

**Q6. Foreign key ke fayde aur nuksan? Bade systems FK kyun hataate hain?**
> "Fayda: DB-level integrity. Nuksan: write overhead, locks, sharding mein cross-shard FK impossible, aur online schema changes mushkil. Bade/sharded systems integrity application level par enforce karte hain aur periodic consistency checks."

**Q7. ON DELETE CASCADE ke risks?**
> "Ek parent delete se hazaaron child rows chhupe-chhupe delete ho sakti hain, lambe locks aur accidental data loss. Business data par RESTRICT ya soft delete safer."

**Q8. NULL ke saath kya dhyan rakhte ho?**
> "NULL ka matlab unknown hai, `NULL = NULL` true nahi hota, to IS NULL use karte hain. Aggregates (COUNT(col)) NULL ignore karte hain, aur NOT IN subquery mein NULL ho to unexpected empty result aata hai."

**Follow-up / trap:**
- *"Postgres mein FK par index automatically banta hai?"* → Nahi. Referencing column par khud index lagao. MySQL InnoDB mein zaroori hai aur auto ban jaata hai.
- *"Soft delete se kya problems?"* → Har query mein filter, unique constraints (deleted rows ke saath conflict), table bloat, privacy/erasure (GDPR) ke liye hard delete bhi chahiye.

**Design mein kaise bring karein:**
> "Schema mein entities ke liye surrogate BIGINT/UUIDv7 PK, natural keys par UNIQUE, relationships FK se, M:N ke liye junction tables, FK columns par index. Sharding plan ho to ID scheme (Snowflake/ULID) aur FK-less design pehle soch lunga."

## 11. Quick Revision

- **PK** = unique + not null. **FK** = dusri table ke key ko refer, integrity. **UNIQUE/CHECK/NOT NULL** = rules DB enforce karta hai.
- **1:1** (PK=FK), **1:N** (FK "many" side par), **M:N** (junction table).
- **Surrogate PK + natural key par UNIQUE.** Email ko PK mat banao.
- ID: **auto-increment** (simple), **UUIDv4** (random, index ke liye bura), **UUIDv7/ULID/Snowflake** (time-ordered, distributed).
- **PG mein FK par index khud lagao.** `CASCADE` khatarnak, `RESTRICT`/soft delete safer.
- **Bade sharded systems FK hata dete hain.** Money = integer. `NULL` = `IS NULL`.

---
---

# 5.3 Joins

## 1. Ye kya hai? (Simple definition)

**JOIN** do (ya zyada) tables ki rows ko ek **common column (aam taur par FK = PK)** ke basis par jodke **ek combined result** deta hai. Relational databases ka sabse powerful feature.

## 2. Real-life analogy

**Do registers ko roll number se milana:**
- **INNER JOIN:** sirf unn bachon ki list jinka naam **dono registers** mein hai.
- **LEFT JOIN:** **Students register ke sab** bacche, aur jinki fees aayi unki fees ki entry bhi. Jinki fees ki entry nahi, unke saamne **khaali (NULL)**.
- **Anti-join:** Wo bacche **jinki fees ki entry kisi register mein nahi** (defaulters list).

## 3. Ye zaroori kyun hai? (Problem it solves)

Normalized data (note 5.8) alag tables mein hota hai (users, orders, products). Ek meaningful jawab ("kis user ne kya kharida") ke liye in tables ko **jodna** padta hai. Join ke bina har table ko alag padhke application mein jodna padta (slow, N+1).

## 4. Kaise kaam karta hai? (How it works)

**Data (asli PostgreSQL run, note 5.2 ka schema):**

```
 users:   Aman(1, Bhopal) · Riya(2, Pune) · Neha(3, Delhi) · Karan(4, NULL)
 orders:  #1 Aman 55500 · #2 Aman 1500 · #3 Riya 9000        (Neha aur Karan ka koi order nahi)
```

### Join types

```
 INNER JOIN             LEFT JOIN               FULL OUTER JOIN         CROSS JOIN
  A ∩ B                  A + (A∩B)               A ∪ B                   A × B (har A, har B)
 ┌───┬───┐              ┌───┬───┐              ┌───┬───┐
 │ A │ B │              │ A │ B │              │ A │ B │
 └─▲─┘                  └█▲█┴───┘              └█▲█┴▲█▲┘
```

| Join | Kya deta hai |
|---|---|
| **INNER JOIN** | Sirf wo rows jahan **dono taraf match** hai |
| **LEFT JOIN** | **Left table ki saari rows**, right se match ho to wahan ki values, warna NULL |
| **RIGHT JOIN** | Left join ka ulta (practically LEFT hi likhte hain, tables ki jagah badal ke) |
| **FULL OUTER JOIN** | Dono taraf ki saari rows, match na ho to NULL |
| **CROSS JOIN** | **Cartesian product**: har left row × har right row (naam: combos banane ke liye) |
| **SELF JOIN** | Table ko khud se jodna (employee ↔ manager) |

### Asli queries aur outputs

**INNER JOIN: sirf matching**

```sql
SELECT u.name, o.id AS order_id, o.amount
FROM users u INNER JOIN orders o ON o.user_id = u.id
ORDER BY u.name, o.id;
```
```
 name | order_id | amount
------+----------+--------
 Aman |        1 |  55500
 Aman |        2 |   1500
 Riya |        3 |   9000
```

**LEFT JOIN: saare users, order ho ya na ho**

```sql
SELECT u.name, o.id AS order_id
FROM users u LEFT JOIN orders o ON o.user_id = u.id
ORDER BY u.name, o.id;
```
```
 name  | order_id
-------+----------
 Aman  |        1
 Aman  |        2
 Karan |           ← NULL (order nahi)
 Neha  |           ← NULL
 Riya  |        3
```

**Anti-join: jinhone kabhi order nahi kiya** (LEFT JOIN + `IS NULL`)

```sql
SELECT u.name
FROM users u LEFT JOIN orders o ON o.user_id = u.id
WHERE o.id IS NULL;
```
```
 name
-------
 Karan
 Neha
```

**Teen tables ka join (M:N via junction): kisne kya kharida**

```sql
SELECT u.name, p.name AS product, oi.qty
FROM users u
JOIN orders o       ON o.user_id = u.id
JOIN order_items oi ON oi.order_id = o.id
JOIN products p     ON p.id = oi.product_id
ORDER BY u.name, p.name;
```
```
 name | product  | qty
------+----------+-----
 Aman | Keyboard |   1
 Aman | Laptop   |   1
 Aman | Mouse    |   1
 Riya | Monitor  |   1
```

**LEFT JOIN + GROUP BY: har user ka total spend (zero wale bhi dikhein)**

```sql
SELECT u.name, COUNT(o.id) AS orders, COALESCE(SUM(o.amount), 0) AS total
FROM users u LEFT JOIN orders o ON o.user_id = u.id
GROUP BY u.name ORDER BY u.name;
```
```
 name  | orders | total
-------+--------+-------
 Aman  |      2 |  57000
 Karan |      0 |      0
 Neha  |      0 |      0
 Riya  |      1 |   9000
```

Dhyan do: `COUNT(o.id)` use kiya (`COUNT(*)` nahi), kyunki `COUNT(*)` NULL wali row ko bhi 1 ginta aur Karan ke 0 orders ki jagah 1 dikhata.

### DB andar kaise join karta hai: 3 algorithms

| Algorithm | Kaise | Kab achha |
|---|---|---|
| **Nested Loop** | Outer table ki har row ke liye inner table mein lookup (index ke saath) | Ek table chhota ya filtered, doosre par **index** |
| **Hash Join** | Chhoti table ka hash table memory mein bana ke badi table ke saath match | Badi tables, **equality join**, index nahi |
| **Merge Join** | Dono tables sorted ho (ya sort karke) phir sath-sath chalte hain | Dono sorted (index se), badi range joins |

Optimizer statistics dekhke chunta hai (note 5.6 mein plan dikhta hai). **Join columns par index** hona sabse bada tuning hai.

### Subqueries: IN vs EXISTS (semi/anti join)

```sql
-- Semi-join: jinke kam se kam ek order hai
SELECT name FROM users u WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);

-- Anti-join: jinke koi order nahi
SELECT name FROM users u WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
```

> **`NOT IN` ka trap:** `WHERE id NOT IN (SELECT user_id FROM orders)` mein agar subquery mein **ek bhi NULL** ho to result **khaali** aata hai (NULL ki three-valued logic). Anti-join ke liye **`NOT EXISTS`** ya `LEFT JOIN ... IS NULL` safe hai.

### Join ke pitfalls (interview favourites)

| Pitfall | Kya hota hai | Fix |
|---|---|---|
| **Join explosion** | One-to-many join se parent ki row duplicate hoti hai, `SUM` galat (double count) | Pehle aggregate karo (subquery/CTE) phir join, ya `DISTINCT` soch ke |
| **ON bhool jaana** | **Cartesian product**: 1000 × 1000 = 10 lakh rows | Hamesha `ON` condition |
| **LEFT JOIN ke right-table filter ko `WHERE` mein daalna** | Wo condition NULL rows ko hata deti hai, LEFT JOIN **INNER ban jaata hai** | Filter `ON` mein ya `WHERE ... OR col IS NULL` |
| **NULL keys** | `NULL = NULL` match nahi karta | `IS NOT DISTINCT FROM` (jab chahiye) |
| **Join columns par index nahi** | Bade tables par full scans | FK/join columns par index |
| **Bahut saari tables ka join** | Planner ko mushkil, slow | Query/schema simplify, denormalize ya pre-aggregate |
| **Sharded DB mein cross-shard join** | Network par expensive ya impossible | Data co-locate (same shard key), denormalize, application-side join |
| **Microservices mein cross-service join** | Alag DBs, join nahi | API composition, CQRS/read models (Section 12) |

**LEFT JOIN ka classic galti ka example:**

```sql
-- ❌ Aim: saare users + unke 'paid' orders.  Galat: WHERE ne LEFT JOIN ko INNER bana diya
SELECT u.name, o.id FROM users u LEFT JOIN orders o ON o.user_id = u.id
WHERE o.status = 'paid';                              -- jinke order hi nahi (NULL) wo gayab

-- ✅ Sahi: right-table ka filter ON mein
SELECT u.name, o.id FROM users u LEFT JOIN orders o ON o.user_id = u.id AND o.status = 'paid';
```

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Equi-join** | `=` par join (sabse common) |
| **Natural join** | Same naam ke columns par auto join (risky, avoid) |
| **Lateral join** | Har left row ke liye subquery jo us row ko dekh sake (top-N per group) |
| **Join order** | Optimizer tay karta hai (kaun pehle) |
| **Application-side join** | App mein do queries karke jodna (sharded/microservices mein) |

## 6. Trade-offs

| Decision | Fayda | Nuksan |
|---|---|---|
| **DB join** | Ek round trip, DB optimize karta hai | Bade/sharded data par heavy |
| **App-side join** (N+1/batched) | Sharded/microservices mein possible | Zyada round trips (batch karo), logic app mein |
| **Denormalize (join bachao)** | Reads fast | Writes aur consistency mushkil (note 5.8) |
| **Join vs Subquery** | Aksar equivalent. Readability/plan dekho | Optimizer ke hisaab se alag ho sakta hai |

## 7. Real-world usage

- OLTP apps mein 2-5 table ke joins roz ki baat hain (indexed keys par).
- **NoSQL aur sharded systems** (Cassandra, DynamoDB) mein joins nahi hote, isliye **data model query ke hisaab se denormalized** banate hain (Part 5B).
- Analytics warehouses mein bade star-schema joins optimized hote hain.

## 8. Code

SQL outputs upar **asli PostgreSQL** se hain. Python mein **N+1 vs JOIN vs batched** ka asli comparison (200 users, 2000 orders). **Maine chalaya hai.**

```python
queries = 0
def q(cur, sql, args=None):
    global queries
    queries += 1
    cur.execute(sql, args)
    return cur.fetchall()

# ❌ N+1: pehle users, phir har user ke liye alag query
users = q(cur, "SELECT id, name FROM n1_users")                                  # 1 query
result = {name: q(cur, "SELECT amount FROM n1_orders WHERE user_id = %s", (uid,))   # +200 queries
          for uid, name in users}

# ✅ Ek JOIN
rows = q(cur, "SELECT u.name, o.amount FROM n1_users u LEFT JOIN n1_orders o ON o.user_id = u.id")

# ✅ Batched IN (jab join possible na ho, jaise alag services/DBs)
ids = [u[0] for u in users]
rows = q(cur, "SELECT user_id, amount FROM n1_orders WHERE user_id = ANY(%s)", (ids,))
```

**Output (asli run):**

```
N+1 pattern : 201 queries, 7.7 ms
Single JOIN : 1 query,   1.6 ms
Batched IN  : 2 queries, 1.9 ms
```

Local machine par network latency lagbhag zero hai, phir bhi 201 queries ~5x slow thi. **Asli network par (har query ~1 ms+ RTT) ye farak aur bhi bada hota hai.** ORM (lazy loading) se N+1 chupke se aa jaata hai.

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| `COUNT(*)` LEFT JOIN ke saath | `COUNT(o.id)` (NULL rows ko 0 gino) |
| LEFT JOIN ka filter `WHERE` mein | `ON` mein |
| `NOT IN` + NULLs | `NOT EXISTS` |
| `ON` bhool jaana (Cartesian) | Hamesha join condition |
| One-to-many join ke baad `SUM` aur double counting na dekhna | Pehle aggregate |
| Join columns par index nahi | Index |
| Loop mein query (N+1) | Join ya batched `IN` |
| Sharded DB par bade cross-shard joins | Shard key co-locate/denormalize |
| "JOIN hamesha slow hota hai" | Indexed keys par bahut fast. Slow tab jab index na ho ya data explode |

## 10. Interview Corner

**Q1. INNER, LEFT, RIGHT, FULL join mein difference?**
> "INNER sirf dono taraf match wali rows. LEFT left table ki saari rows, right match na ho to NULL. RIGHT uska ulta. FULL OUTER dono ki saari rows, match na ho to NULL. CROSS har row ka har row se product."

**Q2. Un users ko kaise nikaaloge jinhone kabhi order nahi kiya?**
> "LEFT JOIN orders aur WHERE orders.id IS NULL, ya NOT EXISTS subquery. NOT IN se bachta hoon kyunki subquery mein NULL ho to result khaali aata hai."

**Q3. Join kaise execute hota hai? Algorithms?**
> "Nested loop (chhoti outer table, inner par index), hash join (chhoti table ka hash table, equality joins aur badi tables), merge join (dono sorted). Optimizer statistics dekhke chunta hai."

**Q4. N+1 problem kya hai?**
> "Ek query se parent rows laana aur phir har row ke liye alag query chalana, to 1 + N queries. Join ya batched IN (WHERE id = ANY(...)) se 1-2 queries mein hota hai. ORMs ki lazy loading mein aksar chupke se aata hai."

**Q5. Join slow ho to kya check karoge?**
> "EXPLAIN ANALYZE: join columns par index hai? Seq scan/hash join kitni rows par? Statistics purane to nahi (ANALYZE)? Rows explode to nahi ho rahe? Filters pehle laga sakte hain? Zaroorat par query rewrite ya denormalize."

**Q6. Sharded database mein joins kaise karte hain?**
> "Cross-shard joins mehnge/mushkil hain. Related data ko same shard key par co-locate karte hain, ya denormalize karte hain, ya application-side joins (batched) aur read models/CQRS."

**Q7. LEFT JOIN ke baad WHERE mein right-table ka filter lagane se kya hota hai?**
> "Wo NULL rows ko hata deta hai, to LEFT JOIN effectively INNER JOIN ban jaata hai. Filter ON clause mein dena chahiye."

**Q8. Join explosion kya hai?**
> "One-to-many join se parent ki row child ke count jitni duplicate ho jaati hai, to parent ke columns par SUM double count hota hai. Pehle child ko aggregate karo phir join, ya sahi grain par aggregate."

**Follow-up / trap:**
- *"JOIN aur subquery mein kaun tez?"* → Modern optimizers aksar dono ko same plan mein badal dete hain. Plan dekho (`EXPLAIN`), assumption mat karo.
- *"Microservices mein join kaise?"* → Alag DBs mein DB join nahi. API composition (BFF/gateway), events se local read model (CQRS), ya data duplicate. (Section 12.)

**Design mein kaise bring karein:**
> "OLTP mein indexed FK par chhote joins theek. Read-heavy bade joins ko denormalized/materialized read model ya cache se serve karunga. Sharded setup mein shard key aise chunta hoon ki zyadatar joins ek shard ke andar rahein."

## 11. Quick Revision

- **INNER** (match), **LEFT** (left ki sab + match/NULL), **FULL**, **CROSS** (product), **SELF**.
- **Anti-join:** `LEFT JOIN ... IS NULL` ya `NOT EXISTS`. **`NOT IN` + NULL = trap.**
- **LEFT JOIN ka right filter `ON` mein**, warna INNER ban jaata hai. `COUNT(col)` not `COUNT(*)`.
- Algorithms: **nested loop, hash, merge.** Join columns par **index**.
- Pitfalls: **Cartesian (ON bhoolna), join explosion, N+1, cross-shard joins.**
- N+1: **201 queries vs 1-2** (asli run). Join ya batched `IN`.

---
---

# 5.4 Indexing

## 1. Ye kya hai? (Simple definition)

**Index** ek **alag, sorted data structure** hai jo kisi column (ya columns) par banta hai taaki database **poori table padhe bina** wanted rows jaldi dhoondh sake. Table ka data "kitab" hai aur index uske **piche ka alphabetical index**.

## 2. Real-life analogy

- **Kitab ka index:** "Indexing" shabd kis page par hai? Piche ke index mein dekho (jaldi), 600 page palat'ne ki zaroorat nahi (**full table scan**).
- **Phone ki contact list (alphabetical):** "Rahul" jaldi mil jaata hai kyunki naam sorted hain. Number se naam dhoondhna ho to? Wo list us column par sorted nahi, to ek ek karke dekhna padega. Agar number par bhi ek alag index ho to ho jaayega.
- **Cost:** Naya contact add karne par list sorted rakhne ke liye jagah banani padti hai (**write slow**).

## 3. Ye zaroori kyun hai? (Problem it solves)

Bina index ke database ko har query ke liye **poori table scan** karni padti hai: `O(n)`. 10 lakh rows par ye ~75 ms hai, 10 crore par seconds, aur har request par. **Index se `O(log n)`**: lagbhag turant.

## 4. Kaise kaam karta hai? (How it works)

### Asli experiment: 10 lakh (1M) rows, ek query

Table `big_orders` (65 MB, 1,000,000 rows, `user_id` 1 se 1 lakh). Query: ek user ke orders.

```sql
EXPLAIN (ANALYZE, COSTS OFF) SELECT * FROM big_orders WHERE user_id = 4242;
```

**Index ke bina (asli run):**

```
 Gather (actual time=14.674..75.177 rows=6 loops=1)
   Workers Planned: 2
   ->  Parallel Seq Scan on big_orders (actual time=40.803..68.176 rows=2 loops=3)
         Filter: (user_id = 4242)
         Rows Removed by Filter: 333331          ← 10 lakh rows padhe, sirf 6 chahiye the!
 Execution Time: 75.203 ms
```

**Index banane ke baad:**

```sql
CREATE INDEX idx_big_user ON big_orders (user_id);
ANALYZE big_orders;
```
```
 Bitmap Heap Scan on big_orders (actual time=0.046..0.079 rows=6 loops=1)
   Recheck Cond: (user_id = 4242)
   Heap Blocks: exact=6
   ->  Bitmap Index Scan on idx_big_user (actual time=0.035..0.035 rows=6 loops=1)
         Index Cond: (user_id = 4242)
 Execution Time: 0.096 ms                         ← 75 ms se 0.096 ms (~780x tez)
```

**Index ka size:** 9 MB (table 65 MB ka ~14%). Isme **sorted `user_id` → row location (TID)** ki entries hain (B+ Tree, note 5.5).

### Index kaise "use" hota hai

```
 Query: WHERE user_id = 4242
    │
    ▼
 Index (sorted B+ Tree): 4242 dhoondo ──► [TID: page 812, row 3], [page 3011, row 9], ...
    │                                      (6 matching entries)
    ▼
 Table (heap): sirf in 6 jagah jaakar actual rows padho         ← baaki 9,99,994 rows chhui hi nahi
```

### Index ke types (kaun sa kab)

| Type | Kya | Kab |
|---|---|---|
| **B-Tree** (default) | Sorted tree: `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, prefix `LIKE 'abc%'` | **Zyadatar cases** |
| **Hash** | Sirf equality (`=`) | Nishchit equality lookups (kam use) |
| **GIN** (PostgreSQL) | Inverted index: arrays, JSONB, full-text search | "Is array/JSON mein ye element hai?" |
| **GiST / SP-GiST** | Geometric, range types, nearest-neighbor | Geospatial (PostGIS) |
| **BRIN** | Bahut chhota, naturally ordered bade tables par (time-series) | Billion-row time-ordered tables |
| **Full-text / trigram** | Text search, `LIKE '%abc%'` (pg_trgm) | Search |
| **Vector index** (HNSW/IVF) | Similarity search | Embeddings (pgvector), Section 22 |

### Index ke design variants

**1. Composite (multi-column) index: column ka order matter karta hai**

```sql
CREATE INDEX idx_big_user_status ON big_orders (user_id, status);
```

Ye index pehle `user_id` par sorted, phir har `user_id` ke andar `status` par sorted hai. **Leftmost-prefix rule:** index tabhi use hota hai jab query **leftmost column(s)** par filter kare.

| Query | Index use? |
|---|---|
| `WHERE user_id = 4242 AND status = 'paid'` | **Haan** (dono columns) |
| `WHERE user_id = 4242` | **Haan** (leftmost) |
| `WHERE status = 'cancelled'` (sirf doosra column) | **Nahi** (leftmost nahi) |

**Asli run:**

```
 -- user_id + status:
 Index Scan using idx_big_user_status on big_orders (actual rows=2 loops=1)
   Index Cond: ((user_id = 4242) AND (status = 'paid'::text))
 Execution Time: 0.056 ms

 -- sirf status:
 Parallel Seq Scan on big_orders (actual rows=41695 loops=3)
   Filter: (status = 'cancelled'::text)
 Execution Time: 70.503 ms                          ← index kaam nahi aaya
```

> **Column order ka rule of thumb:** **equality** columns pehle, phir **range** column, phir sort column. Aur jo column sabse zyada alag-alag queries mein akela aata hai wo aage. (Naye versions mein, jaise PostgreSQL 18 aur MySQL 8.0.13+, kuch cases mein "skip scan" optimization aa gayi hai jo is rule ko thoda dheela karti hai, par design ke liye yahi rule maano.)

**2. Covering index (index-only scan):** Query ke **saare columns index mein hi** hon to table (heap) tak jaana hi nahi padta.

```sql
CREATE INDEX idx_big_user_cover ON big_orders (user_id) INCLUDE (amount);   -- amount sirf payload ke liye
SELECT user_id, amount FROM big_orders WHERE user_id = 4242;
```
```
 Index Only Scan using idx_big_user_cover on big_orders (actual rows=6 loops=1)
   Index Cond: (user_id = 4242)
   Heap Fetches: 0                                  ← table ko chhua hi nahi
 Execution Time: 0.079 ms
```

(PostgreSQL mein index-only scan ke liye table ka **visibility map** updated hona chahiye, isliye `VACUUM` ka bhi role hai.)

**3. Partial index:** Sirf **kaam ki rows** par index. Chhota aur tez.

```sql
CREATE INDEX idx_big_placed ON big_orders (created_at) WHERE status = 'placed';
```

Asli size: **partial 2.7 MB** vs same column ka **full index 21 MB**. Jab hamesha "pending/active" rows hi query hoti hon (jaise `status = 'placed'`), ya soft-delete (`WHERE deleted_at IS NULL`) ke saath unique constraint.

**4. Expression (functional) index:** Column par function lagake search karna ho.

```sql
CREATE INDEX idx_users_lower_email ON users (lower(email));
SELECT * FROM users WHERE lower(email) = 'aman@x.com';      -- ab index use hoga
```

**5. Unique index:** Uniqueness enforce karta hai (`UNIQUE` constraint iske upar hi bante hain).

### Index kab KAAM NAHI karta (sargability)

**Sargable** = query aisi ho ki index use ho sake. **Column par function/expression lagaoge to index ignore** ho jaata hai.

**Asli run:**

```sql
-- ❌ column par function: poori table scan
SELECT count(*) FROM big_orders WHERE date(created_at) = '2026-06-15';
```
```
 Parallel Seq Scan on big_orders ...
   Filter: (date(created_at) = '2026-06-15'::date)
 Execution Time: 100.281 ms
```
```sql
-- ✅ range likho: index use
SELECT count(*) FROM big_orders WHERE created_at >= '2026-06-15' AND created_at < '2026-06-16';
```
```
 Index Only Scan using idx_big_created on big_orders (actual rows=2836 loops=1)
   Index Cond: ((created_at >= ...) AND (created_at < ...))
 Execution Time: 0.583 ms                           ← 100 ms se 0.58 ms
```

**Index ignore hone ke aur common wajah:**

| Galat pattern | Kyun | Fix |
|---|---|---|
| `WHERE func(col) = x` (`LOWER`, `DATE`, `YEAR`) | Column ka transformed value index mein nahi | Range likho ya **expression index** |
| `WHERE col LIKE '%abc'` (leading wildcard) | Sorted order prefix par based | `pg_trgm`/full-text search |
| `WHERE col + 1 = 10` | Expression | `col = 9` |
| **Type mismatch** (`varchar` col vs number) | Implicit cast | Sahi type compare karo |
| `WHERE col != x` / `NOT IN` | Zyadatar rows match | Query soch badlo |
| **Low selectivity** (jaise `status` ke 5 values, 20% rows match) | Planner seq scan sasta samajhta hai | Composite/partial index, ya seq scan hi theek |
| `OR` alag-alag columns par | Index merge hota hai kabhi kabhi | `UNION` ya composite design |
| **Chhoti table** | Seq scan hi tez | Index ki zaroorat nahi |

### Index ki cost (free nahi hai!)

| Cost | Detail |
|---|---|
| **Write slow** | Har `INSERT/UPDATE/DELETE` par **table ke saath har index bhi update**. 5 index = ~6 jagah likhna |
| **Storage** | Index khud disk/RAM leta hai (upar 9 MB, 21 MB...) |
| **Memory** | Hot index pages buffer cache mein, doosre data ki jagah leta hai |
| **Maintenance** | Bloat, REINDEX, vacuum |

**Isliye:** sirf **zaroori** indexes lagao. Unused indexes hatao (PostgreSQL: `pg_stat_user_indexes` mein `idx_scan = 0`).

### Index kab lagayein (guidelines)

- Columns jo **`WHERE`**, **`JOIN ... ON`**, **`ORDER BY`**, **`GROUP BY`** mein aate hain.
- **Foreign key columns** (PostgreSQL mein khud lagao, note 5.2).
- **High selectivity** (kam rows match). Unique-ish columns best.
- Read-heavy tables par zyada, **write-heavy** tables par kam (har index = write ki cost).
- Query patterns dekhkar **composite** banao, har column ka alag-alag nahi.

### Production mein index banana (bada gotcha)

Bade table par normal `CREATE INDEX` **writes ko block** karta hai. PostgreSQL mein **`CREATE INDEX CONCURRENTLY`** (writes chalte rehte hain, par slow aur do pass) use karo. MySQL InnoDB mein online DDL. **Peak time par bade table par index mat banao bina plan ke.**

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Selectivity / cardinality** | Column ke kitne distinct values. Zyada distinct = index zyada kaam ka |
| **Clustered index** | Table ka data khud index ke order mein (InnoDB PK) (note 5.5) |
| **Secondary (non-clustered) index** | Table se alag, rows ko point karta hai |
| **Index-only scan** | Index se hi jawab, table nahi chhuta |
| **Bitmap scan** | Index se matching locations ka bitmap banake table padhna (kai rows ke liye efficient) |
| **Index bloat** | Updates/deletes se index mein khaali jagah |
| **Hot spot (right-most inserts)** | Sequential keys hamesha index ke last page par likhte hain |

## 6. Trade-offs

| Decision | Fayda | Nuksan |
|---|---|---|
| Zyada indexes | Reads fast | Writes slow, storage |
| Composite index | Ek index kai queries serve | Order galat to bekaar, bada size |
| Covering index | Heap access nahi | Bada index, writes pe cost |
| Partial index | Chhota, fast | Sirf specific queries ke liye |
| Index nahi (chhoti table) | Simple | Table badhne par problem |

**Rule:** "Read-heavy table, query pattern clear: index. Write-heavy ingestion table: kam indexes, ya bulk load ke baad index." Hamesha `EXPLAIN` se verify.

## 7. Real-world usage

- Har production DB mein query patterns ke hisaab se **composite indexes** carefully design hote hain; slow query log/`pg_stat_statements` se missing indexes dhoondhte hain.
- **Time-series/log tables:** BRIN ya partitioning + time column index.
- **Search:** GIN/full-text ya alag search engine (Elasticsearch, Section 22).
- **Bulk loads:** pehle data load, phir index (kyunki load ke dauran index maintain karna slow).

## 8. Code

Upar ka poora SQL aur outputs **asli PostgreSQL 16** se hain (1M rows). Unused/missing index dhoondhne ke queries:

```sql
-- Kaun se indexes kabhi use nahi hue (hatane ke candidates)
SELECT relname AS table, indexrelname AS index, idx_scan, pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;

-- Kaun si tables par seq scans zyada ho rahe (index ki zaroorat ho sakti hai)
SELECT relname, seq_scan, seq_tup_read, idx_scan
FROM pg_stat_user_tables
ORDER BY seq_tup_read DESC LIMIT 10;

-- Table aur index ka size
SELECT pg_size_pretty(pg_table_size('big_orders')) AS table_size,
       pg_size_pretty(pg_indexes_size('big_orders')) AS all_indexes_size;
```

MySQL mein:

```sql
SHOW INDEX FROM orders;
EXPLAIN SELECT * FROM orders WHERE user_id = 42;      -- type=ref/range/ALL (ALL = full scan)
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "Har column par index" | Writes slow, storage waste. Query patterns se |
| Composite index ka order galat | Equality, range, sort order. Leftmost prefix |
| Column par function lagana | Sargable predicate / expression index |
| Low-cardinality column (`gender`, `status`) par akela index | Planner use nahi karega. Composite/partial |
| "Index hai to query tez hogi" | `EXPLAIN` se confirm. Type mismatch/function se ignore |
| Bade table par peak time normal `CREATE INDEX` | `CONCURRENTLY` |
| Index maintenance bhoolna | Bloat, unused index cleanup |
| `LIKE '%text%'` par B-tree se umeed | Trigram/full-text |
| Sirf reads dekhna, writes ka cost ignore | Write-heavy tables par kam indexes |
| PostgreSQL mein FK par index na lagana | Joins/delete slow |

## 10. Interview Corner

**Q1. Index kya hai? Kaise tezi laata hai?**
> "Ek alag sorted data structure (aam taur par B+ Tree) jo column values ko row locations se map karta hai. Full table scan O(n) ki jagah O(log n) mein rows dhoondhta hai. Asli test mein 10 lakh rows par ek query 75 ms se 0.1 ms ho gayi."

**Q2. Index ki downsides?**
> "Har insert/update/delete par index bhi update hona padta hai, to writes slow, storage aur memory zyada, aur maintenance (bloat). Isliye sirf zaroori indexes lagate hain."

**Q3. Composite index mein column order kaise decide karte ho? Leftmost prefix rule?**
> "Index pehle pehle column par sorted hota hai, phir agle par. Isliye query ko leftmost column(s) par filter karna padta hai, warna index use nahi hota. Order: equality columns pehle, phir range, phir sort. Aur wahi column aage jo alag-alag queries mein akela aata hai."

**Q4. Covering index kya hai?**
> "Aisa index jisme query ke saare columns hote hain, to database table ko padhe bina index se hi jawab deta hai (index-only scan). INCLUDE columns se payload jodte hain."

**Q5. Index kab use nahi hota?**
> "Column par function ya expression ho (non-sargable), leading wildcard LIKE, type mismatch, low selectivity (planner seq scan sasta samajhta hai), ya table bahut chhoti ho. EXPLAIN se verify karta hoon."

**Q6. Partial aur expression index kya hain?**
> "Partial index sirf kuch rows par (WHERE condition ke saath), chhota aur fast. Expression index column par function ke result par, jaise lower(email), taaki case-insensitive search index use kare."

**Q7. Production mein bade table par index kaise banate ho?**
> "PostgreSQL mein CREATE INDEX CONCURRENTLY taaki writes block na hon (zyada time lagta hai), off-peak mein, aur MySQL mein online DDL. Pehle staging par size aur time estimate."

**Q8. Slow query ke liye index chunne ka process?**
> "Slow query pakadta hoon (slow log/pg_stat_statements), EXPLAIN ANALYZE se dekhta hoon seq scan aur rows removed by filter kitni, phir WHERE/JOIN/ORDER BY columns par composite index design karta hoon, aur dobara EXPLAIN se confirm."

**Follow-up / trap:**
- *"status column (5 values) par index lagaya par use nahi ho raha, kyun?"* → Low selectivity: ~20% rows match hoti hain, to seq scan sasta hai. (Mere test mein `status` akele par 70 ms seq scan hi aaya.) Composite ya partial index soch.
- *"Index se writes kitne slow?"* → Har index ek aur write. 5 indexes = lagbhag 6x jagah likhna. Bulk load se pehle index hatana aur baad mein banana kabhi tez hota hai.
- *"Primary key par alag se index lagana padta hai?"* → Nahi, PK automatically unique index hai.

**Design mein kaise bring karein:**
> "Query patterns ke hisaab se composite indexes (equality, range, sort order), FK columns par index, hot queries ke liye covering/partial index, aur EXPLAIN se verify. Write-heavy tables par indexes kam, aur bade tables par CONCURRENTLY."

## 11. Quick Revision

- **Index** = sorted structure (B+ Tree) → **O(log n)** lookup. Asli test: **75 ms → 0.096 ms** (10 lakh rows).
- **Composite:** **leftmost prefix**, order = equality → range → sort. **Covering (INCLUDE)** = index-only scan. **Partial** = chhota (2.7 MB vs 21 MB).
- **Sargable:** column par function mat lagao (`date(col)` = 100 ms vs range = 0.58 ms).
- Index **nahi** use: function, leading `%`, type mismatch, low selectivity, chhoti table.
- **Cost:** writes slow, storage, bloat. Unused indexes hatao.
- Production: **`CREATE INDEX CONCURRENTLY`**. Hamesha `EXPLAIN` se verify.

---
---

# 5.5 B-Tree & B+ Tree

## 1. Ye kya hai? (Simple definition)

**B-Tree** ek **self-balancing tree** hai jiski har node mein **kai keys** hote hain (sau-hazaar tak) aur jo **disk ke liye optimize** hai. **B+ Tree** uska variant hai jisme **saara asli data/pointers sirf leaf nodes mein** hote hain aur leaves aapas mein **linked list** ki tarah jude hote hain. **Database indexes lagbhag hamesha B+ Tree (ya uska variant) hote hain** (PostgreSQL ka "btree" aur MySQL InnoDB dono).

## 2. Real-life analogy

**Library ka system:**
- **Floor guide (root):** "A-F: 1st floor, G-M: 2nd floor, ..."
- **Shelf label (internal node):** "Floor 2, Shelf 3: Gandhi se Gupta tak"
- **Book (leaf):** Asli kitab.
- Teen step mein lakhon kitaabon mein se ek mil jaati hai. Aur "Gandhi se Gupta tak saari kitaabein" chahiye to **ek shelf par aage-aage chalte jao** (leaf linking = range scan).

## 3. Ye zaroori kyun hai? (Problem it solves)

Disk (aur SSD) par **ek read ek page (8-16 KB) padhta hai**, aur random read mehnga hai (Part 1B: SSD ~100 µs, HDD ~10 ms). **Tree ki height = disk reads ki sankhya.**

- **Binary tree:** 10 lakh entries par height ~20 → **20 random reads.** Bahut.
- **B-Tree:** har node mein **kai sau** keys (poora ek page), to height sirf **3-4**. Isliye 3-4 reads mein kuch bhi mil jaata hai.

**B-Tree ka design = "kam height, wide nodes", kyunki disk page-at-a-time padhti hai.**

## 4. Kaise kaam karta hai? (How it works)

### B+ Tree ka structure

```
                          [ 40 | 80 ]                       ← ROOT (internal node: sirf keys + child pointers)
                         /     |     \
              [10|20|30]    [50|60|70]    [90|100|110]       ← INTERNAL nodes
              /  |  |  \     ...             ...
   ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
   │ 1 5 8 10 │→│ 12 15 20 │→│ 22 25 30 │→│ 35 38 40 │→ ...   ← LEAF nodes (saari keys + row pointers)
   └──────────┘ └──────────┘ └──────────┘ └──────────┘          aur ek doosre se LINKED (→)
        ↑ har node = ek disk page, sab leaves same depth par
```

- **Internal nodes:** sirf **separator keys + child pointers** (routing). Data nahi, isliye chhote, **zyada children (fanout)** ek page mein.
- **Leaf nodes:** **saari keys + row pointer (ya poori row)**, sorted, aur **next leaf ka pointer**.
- **Balanced:** **saare leaves same depth par.** Har lookup ka cost predictable.

### Search (point lookup)

```
 Key 25 dhoondo:
 1. Root [40|80]: 25 < 40 → pehle child
 2. Internal [10|20|30]: 20 ≤ 25 < 30 → teesra child
 3. Leaf [22 25 30]: 25 mil gaya → row pointer
 ⇒ 3 page reads (upar ke levels aksar RAM cache mein, to real disk reads 1-2)
```

### Range scan (B+ Tree ka asli fayda)

`WHERE id BETWEEN 22 AND 38`: tree se **22 wala leaf** dhoondo, phir **leaf links ke saath aage chalte jao** jab tak 38 na ho. Tree dobara upar-neeche nahi. Isliye **range queries aur `ORDER BY`** B+ Tree par bahut fast. (Hash index range nahi kar sakta.)

### Insert aur page split

```
 Leaf full hai (page bhar gaya) aur naya key aaya:
   [22 25 30 33]  + 28   →  SPLIT  →  [22 25 28]  [30 33]      aur parent mein naya separator key (30) jodo
 Parent bhi full ho to wo bhi split, root split ho to tree ek level ooncha.   (tree upar ki taraf badhta hai, isliye balanced rehta hai)
```

- **Sequential keys** (auto-increment, time-ordered): hamesha **right-most leaf** par append, fast aur pages bhare hue.
- **Random keys** (UUID v4): **beech ke pages mein** insert, baar baar **page splits**, fragmentation, write amplification, cache locality kharab. (Isiliye note 5.2 mein UUID v4 ko PK ke liye risky kaha tha.)
- **Delete:** key hata di, bahut khaali ho to pages merge (ya kai systems lazy rehte hain, jisse **bloat**).

### Height kitni hoti hai? (asli data)

PostgreSQL ke `pageinspect` extension se maine 10 lakh entries wale index (`idx_big_user`) ka structure dekha:

```
 levels_above_leaf = 2   → root → internal → leaf  = 3 levels
 pages: root 1, internal 4, leaf 1130, (total 1136 pages, 8 KB each ≈ 9 MB)
 root par sirf 4 children, har internal page par ~280 children (1130 / 4)
```

**Fanout ~300 maan ke estimate (approximate):**

| Rows | B+ Tree levels | Binary tree depth |
|---|---|---|
| 1,000 | 2 | ~10 |
| 1 lakh | 2 | ~17 |
| 10 lakh (1M) | **3** | ~20 |
| 10 crore (100M) | **4** | ~27 |
| 100 crore (1B) | **4** | ~30 |

**Matlab:** 100 crore rows mein bhi **sirf 4 page reads** (aur upar ke 2-3 levels RAM mein cached, to real disk reads 1-2). Isliye indexes itne powerful hain. (Exact numbers key size, page size, fill factor par depend karte hain.)

### B-Tree vs B+ Tree

| | **B-Tree** | **B+ Tree** |
|---|---|---|
| Data kahan | **Har node mein** (internal mein bhi) | **Sirf leaves mein** |
| Internal node size | Bada (data bhi) | **Chhota** → zyada fanout, kam height |
| Range scan | Tree traverse karke (inefficient) | **Leaf linked list** par seedha |
| Lookup cost | Kabhi jaldi (internal mein mil jaye) | **Hamesha leaf tak** (predictable) |
| Duplicate/ordered access | Mushkil | Aasan |
| Databases mein | Rarely | **Almost har RDBMS index** |

### Clustered vs Non-clustered (secondary) index

```
  MySQL InnoDB (clustered):                          PostgreSQL (heap + indexes):
  ┌─────────────────────────────┐                    ┌──────────────┐        ┌─────────────────┐
  │ PK B+ Tree                  │                    │ Index        │  TID   │ HEAP TABLE      │
  │  leaf = POORI ROW (clustered)│                    │ (key → TID)  │───────►│ (rows, unsorted)│
  └─────────────────────────────┘                    └──────────────┘        └─────────────────┘
  Secondary index: key → PRIMARY KEY value            Sab indexes TID (page, row) ko point karte hain
   (phir PK B+ Tree mein dobara lookup)
```

| | **InnoDB** | **PostgreSQL** |
|---|---|---|
| Table ka data | **PK B+ Tree ke leaves mein** (table = clustered index) | Alag **heap** (unordered) |
| Secondary index leaf | **PK value** rakhta hai (phir PK tree mein dobara dhoondo, "double lookup") | **TID** (heap location) |
| PK range scan | Bahut fast (data physically sorted) | Heap mein bikhre ho sakte hain |
| PK ka size/type ka asar | **Har secondary index mein PK copy**, to **badi/random PK sab indexes ko bloat** karti hai | Utna nahi (TID chhota) |
| PK sequential hona | **Bahut important** (page splits) | Kam critical par phir bhi achha |

**Interview gotcha:** InnoDB mein **UUID v4 (random, 16 byte) PK** ya lambi string PK **table aur har secondary index dono** ko bada aur fragmented banati hai. Isliye **chhoti, sequential/time-ordered PK** prefer.

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Fanout / branching factor** | Ek node ke kitne children. Zyada = kam height |
| **Page = node** | Ek tree node = ek disk page (PG 8 KB, InnoDB 16 KB) |
| **Fill factor** | Page kitna bhara rakhna (khaali jagah inserts ke liye) |
| **Page split / merge** | Full page ko do mein todna / khaali pages jodna |
| **Index deduplication (PG 13+)** | Duplicate keys ke TIDs ek entry mein (index chhota) |
| **LSM Tree** | Write-optimized alternative (Cassandra, RocksDB, Part 5B/5C) |
| **Hash index** | O(1) equality, range nahi |
| **Right-most hot spot** | Sequential inserts ek hi leaf par contention |

## 6. Trade-offs

| B+ Tree | |
|---|---|
| Pros | Predictable O(log n) reads, **range scans aur sorting fast**, disk-friendly, balanced |
| Cons | **Random writes mehnge** (page splits, in-place updates), write amplification, fragmentation |

**B+ Tree vs LSM Tree (preview, Part 5C):**

| | **B+ Tree** (PG, MySQL, Oracle) | **LSM Tree** (Cassandra, RocksDB, LevelDB) |
|---|---|---|
| Reads | **Fast, predictable** | Kai levels check karne padte hain (Bloom filters se kam) |
| Writes | Random in-place, slower | **Sequential appends, bahut fast** |
| Best for | Read-heavy/mixed OLTP | **Write-heavy** (logs, time-series, feeds) |

## 7. Real-world usage

- **PostgreSQL, MySQL (InnoDB), Oracle, SQL Server, SQLite** sab B+ Tree style indexes use karte hain.
- **File systems** (NTFS, ext4, APFS ke variants), **MongoDB (WiredTiger)** bhi B-tree family use karte hain.
- **Cassandra, RocksDB, HBase** LSM-based (alag tradeoff).

## 8. Code

**1) Height calculator** (approximate fanout 300, leaf mein ~350 entries). **Maine chalaya hai.**

```python
import math

def btree_levels(n_rows, fanout=300, leaf_entries=350):
    """B+ Tree mein kitne levels (root se leaf tak) lagenge. Approximate."""
    h = 1
    while leaf_entries * fanout ** (h - 1) < n_rows:
        h += 1
    return h

for n in (10**3, 10**5, 10**6, 10**8, 10**9):
    print(f"{n:>13,}  btree levels={btree_levels(n)}  binary-tree depth={math.ceil(math.log2(n))}")
```

**Output (asli run):**

```
        1,000  btree levels=2  binary-tree depth=10
      100,000  btree levels=2  binary-tree depth=17
    1,000,000  btree levels=3  binary-tree depth=20
  100,000,000  btree levels=4  binary-tree depth=27
1,000,000,000  btree levels=4  binary-tree depth=30
```

(1M rows par 3 levels, jo asli PostgreSQL index ke structure se match karta hai.)

**2) Asli index ka structure dekhna (PostgreSQL `pageinspect`):**

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;

SELECT level AS levels_above_leaf, root AS root_page FROM bt_metap('idx_big_user');
-- levels_above_leaf = 2, root_page = 290

SELECT type, count(*) FROM (
  SELECT (bt_page_stats('idx_big_user', i)).type
  FROM generate_series(1, (pg_relation_size('idx_big_user')/8192)::int - 1) i
) s GROUP BY type ORDER BY 2 DESC;
--  l (leaf) = 1130,  i (internal) = 4,  r (root) = 1
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "B-Tree = Binary Tree" | B = Balanced/multi-way, har node mein kai keys. Binary tree bilkul alag |
| "Index hash table jaisa hai" | B+ Tree sorted hai, range aur ORDER BY support karta hai |
| UUID v4 ko InnoDB PK banana | Random inserts, fragmentation, har secondary index mein 16 byte PK |
| "Tree 1 crore rows par bahut gehra hoga" | Fanout bada hone se height 3-4 hi |
| "B+ Tree sirf lookup ke liye" | **Range scan aur sorted order** uska asli fayda |
| Lambi string PK | Secondary indexes bloat (InnoDB) |
| "Index hamesha RAM mein hai" | Hot pages cache mein, baaki disk par. Bada index = cache pressure |
| B-Tree aur B+ Tree ko same samajhna | B+ mein data sirf leaves mein, leaves linked |

## 10. Interview Corner

**Q1. B-Tree/B+ Tree kya hai? Database indexes mein kyun use hota hai?**
> "Self-balancing multi-way tree jisme har node ek disk page hota hai aur usme kai sau keys hoti hain, to tree bahut shallow (3-4 levels) rehta hai aur lookup kam disk reads mein ho jaata hai. Disk page-at-a-time padhti hai, isliye ye design disk ke liye ideal hai. Databases B+ Tree variant use karte hain."

**Q2. B-Tree aur B+ Tree mein difference?**
> "B-Tree mein data har node mein hota hai, B+ Tree mein sirf leaves mein. B+ Tree ke internal nodes chhote hote hain to fanout zyada aur height kam, aur leaves linked list se jude hote hain to range scan aur ordered traversal efficient hota hai. Lookup cost hamesha leaf tak, predictable."

**Q3. B+ Tree par range query kaise kaam karti hai?**
> "Tree se range ka pehla key dhoondta hai, phir leaf nodes ki linked list par aage chalta hai jab tak range khatam. Tree ko baar baar traverse nahi karna padta, to range aur ORDER BY fast."

**Q4. 10 crore rows ke index ki height kitni hogi?**
> "Fanout ~300 maane to lagbhag 4 levels. Upar ke levels aksar cache mein, to 1-2 disk reads. Binary tree mein ~27 levels hote."

**Q5. Page split kya hota hai? Random aur sequential keys par kya farak?**
> "Page full ho to usse do pages mein todte hain aur parent mein separator key jodte hain. Sequential keys right-most page par append hoti hain, fast aur bhare hue pages. Random keys (UUID v4) beech ke pages mein insert hoti hain, to baar baar splits, fragmentation aur write amplification."

**Q6. Clustered aur non-clustered index mein difference?**
> "Clustered mein table ka data khud index ke order mein store hota hai (InnoDB mein primary key). Non-clustered alag structure hai jo rows ko point karta hai. InnoDB mein secondary index PK value rakhta hai, to lookup do trees se hota hai, aur isliye badi PK sab indexes ko bada kar deti hai."

**Q7. B+ Tree vs LSM Tree?**
> "B+ Tree reads aur range scans mein fast aur predictable par random in-place writes mehnge. LSM Tree writes ko memory mein jama karke sequential files mein flush karta hai, to writes bahut fast par reads ke liye kai levels check karne padte hain (bloom filters, compaction). Read-heavy OLTP ke liye B+ Tree, write-heavy ke liye LSM."

**Follow-up / trap:**
- *"Hash index kab B+ Tree se behtar?"* → Sirf exact-match equality lookups mein O(1). Par range, ORDER BY, prefix nahi. Isliye B+ Tree default.
- *"B+ Tree ki height badhne par kya hota hai?"* → Har extra level ek aur page read. Par fanout bada hone se height bahut dheere badhti hai (100x data = ~1 extra level).
- *"Random UUID PK kyun bura hai?"* → Insert beech ke pages mein, splits, cache locality kam, aur InnoDB mein har secondary index mein copy hoke badh jaata hai.

**Design mein kaise bring karein:**
> "Primary key ke liye chhota, time-ordered ID (BIGINT ya UUIDv7/ULID) taaki B+ Tree inserts sequential rahein. Range queries (time-based, pagination) ke liye B+ Tree indexes, aur bahut write-heavy workloads ke liye LSM-based store consider."

## 11. Quick Revision

- **B+ Tree** = wide nodes (page = node), **fanout ~300**, height **3-4** (1M rows = 3, 1B rows = 4). **Data sirf leaves mein, leaves linked** → fast **range scan**.
- Lookup = tree height page reads (upar ke levels cached).
- **Insert → page split.** Sequential keys = append (fast), **random keys (UUIDv4) = splits/fragmentation.**
- **InnoDB:** clustered PK (table = PK tree), secondary index mein **PK value** → badi PK sab indexes bloat. **PostgreSQL:** heap + indexes (TID).
- **B+ Tree** (reads, OLTP) vs **LSM** (writes, Cassandra/RocksDB).

---
---

# 5.6 Query Optimization

## 1. Ye kya hai? (Simple definition)

**Query optimization** ka matlab: ek SQL query ko **kam time, kam CPU, kam I/O, kam memory** mein chalana, bina result badle. Isme do level hain: (1) **database ka optimizer** apna best plan chunta hai, aur (2) **tum** indexes, query rewrite aur schema se optimizer ko behtar raasta dete ho.

## 2. Real-life analogy

**Google Maps se Delhi se Jaipur:**
- Optimizer = Maps. Wo kai raaste (plans) ka estimate (traffic, distance) lagake best chunta hai.
- Agar Maps ka **traffic data purana** hai (stale statistics), to wo galat raasta chunega.
- Tum bhi madad kar sakte ho: "NH48 lo" (index), "waypoint mat jodo" (extra joins hatao), "shortcut ka raasta khol do" (query rewrite).
- Lekin **raasta kitna lamba/mehnga hai ye dekhna (`EXPLAIN`) sabse pehle zaroori hai**, andaze se nahi.

## 3. Ye zaroori kyun hai? (Problem it solves)

Ek slow query ka asar sirf us query tak nahi rehta:
- **Latency** badhti hai (user dekhta hai).
- Query **connections hold** karti hai → **pool exhaust** (note 4.12).
- **CPU/IO** khaati hai, baaki queries bhi slow.
- Lambi transactions → **locks** → blocking (Part 5C).
- Cascading failure.

DB aksar system ka **bottleneck** hota hai, aur query tuning sabse sasta aur bada fayda deta hai (hardware badalne se pehle).

## 4. Kaise kaam karta hai? (How it works)

### Pehla niyam: andaza mat lagao, MEASURE karo

```
 1. PAKDO     : slow query log / pg_stat_statements / APM se sabse mehngi queries (total time × calls)
 2. SAMJHO    : EXPLAIN (ANALYZE) se plan dekho
 3. FIX KARO  : index / rewrite / schema / cache
 4. VERIFY    : dobara EXPLAIN ANALYZE, aur production metrics
```

### EXPLAIN padhna

```sql
EXPLAIN SELECT ...;                  -- sirf plan (estimate), query chalti NAHI
EXPLAIN (ANALYZE, BUFFERS) SELECT ...; -- asli mein chalata hai, actual time aur rows deta hai
```

> **Dhyan:** `EXPLAIN ANALYZE` query ko **sachmuch chalata hai.** `UPDATE/DELETE` par karna ho to `BEGIN; EXPLAIN ANALYZE ...; ROLLBACK;`.

**Plan ke nodes aur matlab:**

| Node | Matlab |
|---|---|
| **Seq Scan** | Poori table padhi (bade table par red flag, chhoti/low-selectivity par theek) |
| **Index Scan / Index Only Scan** | Index se rows (aur index-only = table nahi chhua) |
| **Bitmap Index + Heap Scan** | Index se locations ka bitmap, phir table pages padhna (kai rows ke liye) |
| **Nested Loop / Hash Join / Merge Join** | Join algorithms (note 5.3) |
| **Sort** | Sorting (memory/disk par, bada ho to disk spill) |
| **Aggregate / Gather** | Group/aggregate, parallel workers ka result |

**Kya dekhna hai:**

| Signal | Matlab |
|---|---|
| **`Rows Removed by Filter`** bahut bada | Index missing, ya filter late lag raha |
| **Estimated rows vs actual rows** mein bada farak | **Statistics purane** → `ANALYZE`. Optimizer galat plan chun raha |
| **`Seq Scan`** bade table par chhoti result ke liye | Index chahiye |
| **`Sort` with disk spill** | Index se sorted data lo ya memory badhao |
| **`loops=N` bahut bada** (nested loop) | Inner side par index chahiye, ya join algorithm badlo |
| **Buffers: shared read** zyada | Data cache mein nahi (disk I/O) |

### Asli experiment 1: Seq Scan → Index (note 5.4)

```
 Parallel Seq Scan ... Rows Removed by Filter: 333331 ... Execution Time: 75.203 ms
 ↓ (index lagaya)
 Bitmap Heap Scan ... Execution Time: 0.096 ms
```

**Lekin Seq Scan hamesha bura nahi:** `WHERE status = 'cancelled'` ~20% rows deta hai, planner ne **seq scan chuna (70 ms)** kyunki itni zyada rows ke liye index se random reads zyada mehnge padte.

### Asli experiment 2: SELECT * vs sirf zaroori columns (covering)

`SELECT user_id, amount ...` + covering index → **Index Only Scan, Heap Fetches: 0, 0.079 ms**. `SELECT *` hota to table tak jaana padta (aur zyada data network par).

### Asli experiment 3: OFFSET vs Keyset pagination (10 lakh rows, page 45,000 ke paas)

```sql
-- ❌ OFFSET: DB ko pehli 9 lakh rows padhke phenkni padti hain
SELECT id, amount FROM big_orders ORDER BY id LIMIT 20 OFFSET 900000;
```
```
 Index Scan using big_orders_pkey ... (actual time=1.953..163.589 rows=900020 ...)   ← 9 lakh rows chali!
 Execution Time: 189.711 ms
```
```sql
-- ✅ KEYSET: "pichhli page ke last id ke baad ki 20 rows"
SELECT id, amount FROM big_orders WHERE id > 900000 ORDER BY id LIMIT 20;
```
```
 Index Scan using big_orders_pkey ... Index Cond: (id > 900000)  rows=20
 Execution Time: 0.033 ms                              ← 190 ms se 0.033 ms (~5,700x)
```

**Offset jitna bada, utna slow** (linear). Keyset hamesha constant. (Section 10 mein pagination poora.) Trade-off: keyset mein "page 500 par seedha jao" nahi.

### Asli experiment 4: Writes: row-by-row vs batch vs COPY (5,000 rows)

```
1) har row par COMMIT                      :    539.5 ms
2) ek transaction, row-by-row              :     66.7 ms
3) multi-row batch (execute_values)        :     17.6 ms
4) COPY (bulk)                             :      7.5 ms
```

**Har COMMIT par `fsync`** (note 1B Topic 15, 3.7) hoti hai, isliye alag-alag commits ~70x slow. **Batch karo, transaction mein group karo, bulk load ke liye `COPY`.**

### Asli experiment 5: N+1 (note 5.3)

`201 queries (7.7 ms)` vs `1 JOIN (1.6 ms)`. Asli network par aur bada farak.

### Query optimization ka checklist

| # | Technique | Kab/Kyun |
|---|---|---|
| 1 | **Sahi index** (WHERE/JOIN/ORDER BY, composite order) | Seq scan on bade table |
| 2 | **Sargable predicates** (column par function nahi) | `date(col)=` jaisa (100 ms → 0.58 ms) |
| 3 | **Sirf zaroori columns** (`SELECT *` avoid) | Bandwidth, covering index |
| 4 | **`LIMIT` + keyset pagination** | Badi lists, deep pages |
| 5 | **N+1 hatao** (JOIN/batched IN) | ORM lazy loading |
| 6 | **Batch writes** (`COPY`, multi-row insert, transaction grouping) | Ingestion |
| 7 | **Filters pehle, joins baad** (selective conditions) | Intermediate rows kam |
| 8 | **`EXISTS` vs correlated subquery / `NOT EXISTS` vs `NOT IN`** | Semi/anti joins |
| 9 | **Statistics fresh** (`ANALYZE`, autovacuum) | Galat row estimates |
| 10 | **Partitioning** (time-based) + **partition pruning** | Bahut bade tables (old data drop bhi aasan) |
| 11 | **Materialized view / pre-aggregation / summary table** | Bhaari aggregations bar bar |
| 12 | **Caching** (Redis) aur **read replicas** | Hot reads (Section 6, 8) |
| 13 | **Chhoti transactions**, lambe locks nahi | Blocking, pool exhaustion |
| 14 | **Connection pooling** | Connection overhead (note 4.12) |
| 15 | **Denormalize** (jahan joins bahut mehnge) | Read-heavy, note 5.8 |

### Common slow-query anti-patterns

| Anti-pattern | Fix |
|---|---|
| `WHERE LOWER(email) = ...` / `date(col) = ...` | Expression index ya range |
| `LIKE '%abc%'` | Trigram/full-text index |
| Deep `OFFSET` | Keyset pagination |
| `SELECT COUNT(*)` bade table par bar bar (PostgreSQL mein exact count scan karta hai) | Approx count, counter table, cache |
| `ORDER BY random()` | Doosra tareeka (sampling) |
| Bahut lambi `IN (...)` list | Temp table/join, batching |
| `NOT IN (subquery with NULLs)` | `NOT EXISTS` |
| Type mismatch (`WHERE varchar_col = 123`) | Sahi type |
| Bina `LIMIT` ke unbounded queries | Hamesha bound |
| ORM ka generated bhaari query/N+1 | Generated SQL dekho, eager loading/joins |
| Har request par heavy aggregate | Pre-aggregate/cache |

### Tools

| DB | Tools |
|---|---|
| **PostgreSQL** | `EXPLAIN (ANALYZE, BUFFERS)`, **`pg_stat_statements`**, `auto_explain`, `pg_stat_user_tables/indexes`, pgBadger |
| **MySQL** | `EXPLAIN` / `EXPLAIN ANALYZE`, **slow query log**, Performance Schema, `pt-query-digest` |
| **App level** | APM (Datadog, New Relic), ORM query logging |

> **MySQL ka purana "query cache" MySQL 8.0 mein hata diya gaya** (documented), PostgreSQL mein built-in query result cache nahi hota. Result caching application level par (Redis) karte hain.

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Query planner/optimizer** | Cost-based: statistics se plan ka cost estimate karke sasta chunta hai |
| **Statistics** | Column value distribution, row counts. `ANALYZE` update karta hai |
| **Cost vs actual** | Cost optimizer ka estimate. Actual time asli. Dono mein bada farak = stats problem |
| **Prepared statements** | Query ek baar parse, baar baar execute (parse overhead kam, injection se bachao) |
| **Parallel query** | Bade scans ke liye kai workers (plan mein `Gather`) |
| **Partition pruning** | Planner sirf relevant partitions padhe |
| **Plan caching / plan regression** | Cached plan ka bad ho jaana (data skew) |

## 6. Trade-offs

| Decision | Fayda | Nuksan |
|---|---|---|
| Aur indexes | Reads tez | Writes slow (note 5.4) |
| Denormalize / pre-aggregate | Reads bahut tez | Writes/consistency complex |
| Cache | Latency kam | Staleness, invalidation |
| Keyset pagination | Constant time | Random page jump nahi |
| Query hints | Plan control | Fragile, data badle to galat |
| Partitioning | Bade tables manageable | Complexity, cross-partition queries |

**Rule:** Pehle **measure**, phir sabse bada bottleneck, phir cheapest fix (index/rewrite), tab jaake cache/denormalize/shard.

## 7. Real-world usage

- Har team ka standard process: **slow query review**, `pg_stat_statements` dashboards, index review, aur migration se pehle `EXPLAIN` (staging par production-sized data ke saath).
- Large teams **query linting** aur **ORM N+1 detection** CI mein lagate hain.

## 8. Code

SQL/EXPLAIN outputs upar **asli PostgreSQL** se hain. Batch insert wala **Python code** (asli run):

```python
import io
import psycopg2
from psycopg2.extras import execute_values

conn = psycopg2.connect("dbname=shop user=postgres host=/var/run/postgresql")
cur = conn.cursor()
rows = [(i % 1000, f"event-{i}") for i in range(5000)]

# 1) Har row par COMMIT (sabse slow: har baar fsync)
for r in rows:
    cur.execute("INSERT INTO events (user_id, payload) VALUES (%s, %s)", r)
    conn.commit()

# 3) Multi-row batch (ek statement mein hazaar rows)
execute_values(cur, "INSERT INTO events (user_id, payload) VALUES %s", rows, page_size=1000)
conn.commit()

# 4) COPY: bulk load ka sabse tez tareeka
buf = io.StringIO("".join(f"{u}\t{p}\n" for u, p in rows))
cur.copy_expert("COPY events (user_id, payload) FROM STDIN", buf)
conn.commit()
```

**Slow queries pakadne ka query (PostgreSQL, `pg_stat_statements` enabled ho to):**

```sql
SELECT calls, round(total_exec_time::numeric, 1) AS total_ms,
       round(mean_exec_time::numeric, 2) AS mean_ms, left(query, 80) AS query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;                       -- sabse zyada total time khane wali queries
```

**Statistics refresh aur table health:**

```sql
ANALYZE big_orders;                                     -- statistics update
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum FROM pg_stat_user_tables;   -- dead tuples/bloat
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| Andaze se optimize | `EXPLAIN ANALYZE` se measure |
| Har query par index se hal | Pehle plan, kabhi rewrite ya stats sahi |
| `EXPLAIN ANALYZE` ko write query par production mein chalana | Wo query chalata hai. Transaction + ROLLBACK |
| Seq Scan ko hamesha bura samajhna | Low selectivity/chhoti table par best |
| Staging par chhota data par test | Production-size data par plan alag aata hai |
| Estimated vs actual rows ignore | Stale statistics, `ANALYZE` |
| `SELECT *` + ORM defaults | Sirf columns, eager/lazy loading dekho |
| Deep OFFSET pagination | Keyset |
| Row-by-row inserts ka loop | Batch/COPY |
| Sab kuch cache kar do | Pehle query/index sahi, cache baad mein |
| Optimizer hints har jagah | Pehle statistics/indexes. Hints fragile |

## 10. Interview Corner

**Q1. Slow query ko kaise optimize karte ho?**
> "Pehle measure: slow query log ya pg_stat_statements se mehngi queries pakadta hoon. Phir EXPLAIN ANALYZE se plan dekhta hoon: seq scan, rows removed by filter, estimated vs actual rows, sorts. Phir fix: sahi index, sargable predicates, sirf zaroori columns, keyset pagination, N+1 hatana, ya statistics refresh. Fix ke baad dobara EXPLAIN aur metrics se verify."

**Q2. EXPLAIN aur EXPLAIN ANALYZE mein difference?**
> "EXPLAIN sirf optimizer ka estimated plan dikhata hai. EXPLAIN ANALYZE query ko asli mein chalata hai aur actual time aur rows bhi dikhata hai. Write queries par ANALYZE se data badal jaata hai, to transaction mein chalake rollback karte hain."

**Q3. Seq Scan hamesha bura hai?**
> "Nahi. Chhoti table ya jab query ka bada hissa (jaise 20% rows) chahiye to seq scan index se tez ho sakta hai kyunki index ke random reads mehnge padte. Optimizer cost se decide karta hai."

**Q4. Optimizer galat plan kyun chun leta hai?**
> "Aksar statistics purane hote hain ya data skewed hota hai, to row estimates galat. ANALYZE se statistics refresh, extended statistics, ya query/index rewrite. Estimated vs actual rows ka bada farak pehla signal hai."

**Q5. OFFSET pagination mein kya problem hai?**
> "Offset jitna bada, DB ko utni rows padhke phenkni padti hain, to linear slow (mere test mein offset 9 lakh par ~190 ms). Keyset pagination (WHERE id > last_id ORDER BY id LIMIT n) index se seedha jaati hai, constant time (~0.03 ms), par random page jump nahi."

**Q6. Bulk data insert kaise tez karoge?**
> "Row-by-row aur har baar commit nahi. Ek transaction mein group karo, multi-row INSERT ya batch API, aur bade loads ke liye COPY. Asli test mein 5,000 rows 540 ms se 7.5 ms (COPY) tak aayi. Bulk load ke dauran indexes baad mein banana bhi madad karta hai."

**Q7. N+1 problem kaise pakadte aur theek karte ho?**
> "ORM/DB query logs mein ek hi pattern ki saikdon queries dikhti hain. Fix: JOIN, eager loading, ya batched `WHERE id IN (...)`. APM/query-count assertions tests mein."

**Q8. Query optimization ke levels?**
> "Query level (rewrite, sargable, columns), index level, schema level (denormalize, partition, materialized views), aur system level (cache, read replicas, pooling, hardware). Sabse sasta fix pehle."

**Follow-up / trap:**
- *"Index laga diya par query ab bhi slow, kyun?"* → Index use nahi ho raha (function, type mismatch, low selectivity), ya join/sort bottleneck hai, ya stats purane, ya query bahut zyada rows laa rahi hai. EXPLAIN se dekho.
- *"Query tez par application slow?"* → N+1, bahut saari chhoti queries, network round trips, serialization, ya pool exhaustion. DB ke bahar bhi dekho.
- *"COUNT(*) PostgreSQL mein slow kyun?"* → MVCC ki wajah se exact count ke liye rows scan karni padti hain (visibility). Approximate count (`pg_class.reltuples`), counter table ya cache.

**Design mein kaise bring karein:**
> "Main hot queries ke liye indexes aur sargable queries design karunga, pagination keyset par, writes batch/COPY se, aur slow query monitoring (pg_stat_statements) production mein. Heavy aggregates ke liye materialized views ya cache, aur zaroorat par read replicas."

## 11. Quick Revision

- **Measure pehle:** slow log / `pg_stat_statements` → `EXPLAIN (ANALYZE)` → fix → verify.
- Plan mein dekho: **Seq Scan, Rows Removed by Filter, estimated vs actual rows, Sort spill, loops.**
- Asli numbers: **index 75 ms → 0.1 ms**, **sargable 100 ms → 0.58 ms**, **keyset 190 ms → 0.03 ms**, **N+1 201 queries → 1**, **COPY 7.5 ms vs per-row commit 540 ms** (5000 rows).
- **Seq scan hamesha bura nahi** (low selectivity/chhoti table).
- Anti-patterns: **`SELECT *`, deep OFFSET, N+1, function on column, `NOT IN`+NULL, row-by-row writes.**
- Stats purane → **`ANALYZE`**. `EXPLAIN ANALYZE` write query ko chalata hai.

---
---

# 5.7 Transactions & ACID

> **Grouped note.** Transactions aur ACID ek hi cheez ke do roop hain: transaction ek **unit of work** hai, ACID uski **4 guarantees**. **Isolation levels, MVCC, locking, WAL ki poori detail Part 5C mein** aayegi. Yahan base, aur asli PostgreSQL demos (atomicity, isolation, lost update, deadlock).

## 1. Ye kya hai? (Simple definition)

**Transaction** kai database operations ka ek **group** hai jo **ek single unit** ki tarah treat hota hai: **ya to sab hote hain (COMMIT), ya koi nahi (ROLLBACK).**

**ACID** = wo 4 guarantees jo transactional database deta hai:
- **A**tomicity: sab ya kuch nahi.
- **C**onsistency: DB ek valid state se doosri valid state mein jaata hai.
- **I**solation: kai transactions ek saath chalein to bhi aisa lage jaise ek ke baad ek chale.
- **D**urability: commit ke baad data crash mein bhi safe.

## 2. Real-life analogy

**UPI/bank transfer ₹500 Aman → Riya:**
1. Aman ke account se ₹500 **debit**.
2. Riya ke account mein ₹500 **credit**.

- **Atomicity:** Agar step 1 ke baad server crash ho jaaye to ₹500 **hawa mein gayab** nahi ho sakte. Ya to dono hon, ya koi nahi (paise wapas).
- **Consistency:** Total paisa wahi rehna chahiye, balance negative nahi.
- **Isolation:** Usi waqt Aman ka koi aur transfer chal raha ho to dono ek doosre ka hisaab na bigaden.
- **Durability:** "Transfer successful" dikhne ke baad bijli chali jaaye, phir bhi record rahe.

## 3. Ye zaroori kyun hai? (Problem it solves)

Bina transactions ke:
- **Partial failure:** debit ho gaya, credit nahi hua → paisa gayab.
- **Concurrent users** ek hi data par kaam karein to **galat results** (do log ek hi seat book kar lein).
- **Crash** par aadhe likhe data ki halat.

## 4. Kaise kaam karta hai? (How it works)

### Basic syntax

```sql
BEGIN;                                                   -- transaction shuru
UPDATE accounts SET balance = balance - 300 WHERE id = 1;   -- debit
UPDATE accounts SET balance = balance + 300 WHERE id = 2;   -- credit
COMMIT;                                                  -- dono pakke (ya ROLLBACK; to dono undo)
```

- **Autocommit:** Zyadatar clients mein bina `BEGIN` ke har statement **apni chhoti transaction** hai. Multi-statement atomicity ke liye `BEGIN ... COMMIT` zaroori.
- **`SAVEPOINT`:** Transaction ke andar partial rollback point (`SAVEPOINT s1; ... ROLLBACK TO s1;`).

### A: Atomicity (asli demo)

Accounts: Aman 1000, Riya 500. Python (`psycopg2`) se 3 transfers (har ek transaction mein):

```
 transfer 300 (success)        : COMMIT   [(1, 700), (2, 800)]
 transfer 300 (beech mein fail): ROLLBACK (RuntimeError: debit ke baad, credit se pehle) [(1, 700), (2, 800)]
 transfer 5000 (CHECK fail)    : ROLLBACK (CheckViolation: ... violates check constraint "accounts_balance_check"
                                 DETAIL: Failing row contains (1, Aman, -4300).)   [(1, 700), (2, 800)]
```

Dhyan do: **debit ho chuka tha, phir failure aayi, to bhi balances `(700, 800)` hi rahe.** Debit **undo** ho gaya. Ye atomicity hai. (Andar: DB purane versions/undo information rakhta hai ya changes tab tak invisible rakhta hai jab tak commit na ho.)

### C: Consistency

Transaction DB ko **valid state** mein hi chhodta hai: constraints (`CHECK balance >= 0`, FK, UNIQUE) toot'ti hain to **poori transaction fail**. Upar 5000 wale transfer mein balance negative hona tha, constraint ne **poori transaction rollback** kar di.

> **Yaad rakho:** ACID ka C aur CAP ka C alag hain (note 3.7). Yahan C ka matlab "invariants bachte hain." **Invariants kaun se hain, ye application/schema tay karta hai**, DB sirf enforce karta hai.

### I: Isolation (sabse subtle aur sabse zyada poochha jaane wala)

Kai transactions ek saath chalein to **concurrency anomalies** ho sakti hain:

| Anomaly | Kya hota hai |
|---|---|
| **Dirty read** | Doosre ka **uncommitted** data padh liya (jo baad mein rollback ho sakta hai) |
| **Non-repeatable read** | Ek transaction mein **ek hi row do baar padhi, alag values** mili (beech mein kisi ne commit kiya) |
| **Phantom read** | Ek hi query dobara chalayi, **naye rows** aa gayi (beech mein kisi ne insert kiya) |
| **Lost update** | Do transactions ne same row padhi aur likhi, **ek ka update kho gaya** |
| **Write skew** | Do transactions ne alag rows update kiye par **milke invariant tod diya** (jaise 2 doctors dono on-call se hat gaye) |

**Isolation levels (SQL standard):** weak se strong:

| Level | Dirty read | Non-repeatable read | Phantom | Note |
|---|---|---|---|---|
| **READ UNCOMMITTED** | Ho sakta hai | Ho sakta hai | Ho sakta hai | Practically kam use. **PostgreSQL mein ye READ COMMITTED hi hai** |
| **READ COMMITTED** | Nahi | **Ho sakta hai** | Ho sakta hai | **PostgreSQL ka default** |
| **REPEATABLE READ** | Nahi | Nahi | Standard mein ho sakta hai (PG mein nahi, snapshot) | **MySQL InnoDB ka default** |
| **SERIALIZABLE** | Nahi | Nahi | Nahi | Sabse safe, sabse mehnga (aborts/retries) |

(**Write skew** REPEATABLE READ/snapshot isolation par bhi ho sakta hai, sirf **SERIALIZABLE** rokta hai. Poori detail aur MVCC/locks Part 5C mein.)

**Asli demo (PostgreSQL): non-repeatable read.** Reader ek transaction mein balance do baar padhta hai, beech mein doosra transaction +100 commit karta hai:

```
 READ COMMITTED  : (700, 800)   <- do alag values = non-repeatable read
 REPEATABLE READ : (700, 700)   <- dono same: transaction ko shuru ke time ka snapshot dikhta hai
```

### Lost update (asli demo): sabse common real-world bug

Balance 1000. Do log ek saath 100-100 nikalte hain. **Sahi answer: 800.**

```python
# ❌ Application mein READ, phir calculate, phir WRITE (read-modify-write)
cur.execute("SELECT balance FROM accounts WHERE id = 1"); bal = cur.fetchone()[0]    # dono ne 1000 padha
cur.execute("UPDATE accounts SET balance = %s WHERE id = 1", (bal - 100,))           # dono ne 900 likha

# ✅ Fix 1: Atomic UPDATE (DB khud row lock lekar current value par kaam karta hai)
cur.execute("UPDATE accounts SET balance = balance - 100 WHERE id = 1")

# ✅ Fix 2: Pessimistic lock (SELECT ... FOR UPDATE)
cur.execute("SELECT balance FROM accounts WHERE id = 1 FOR UPDATE")   # row lock, doosra wait karega
bal = cur.fetchone()[0]
cur.execute("UPDATE accounts SET balance = %s WHERE id = 1", (bal - 100,))
```

**Asli output:**

```
 read-modify-write (bug)            : 900   <- ek withdrawal kho gaya!
 atomic UPDATE balance=balance-100  : 800
 SELECT ... FOR UPDATE              : 800
```

**Lost update ke 4 fix (interview mein yehi poochte hain):**

| Fix | Kaise | Note |
|---|---|---|
| **Atomic UPDATE** | `SET balance = balance - 100` | Sabse simple, jahan possible ho |
| **Pessimistic locking** | `SELECT ... FOR UPDATE` (row lock) | Conflict zyada ho to achha, par waiting/deadlock |
| **Optimistic locking** | `version` column: `UPDATE ... SET ..., version = version + 1 WHERE id = ? AND version = ?`, 0 rows update hui to retry | Conflict kam ho to achha, locks nahi |
| **Higher isolation + retry** | REPEATABLE READ/SERIALIZABLE, serialization failure (SQLSTATE 40001) par retry | App ko retry logic chahiye |

### Seat booking / inventory (interview ka favourite)

Do users ek hi seat book karein to **ek hi ko mile**:

```sql
-- Atomic compare-and-set: "agar abhi available hai tabhi book karo"
UPDATE seats
SET status = 'booked', user_id = 42
WHERE id = 17 AND status = 'available';
-- rows affected = 1 → tumhe mili.  0 → kisi aur ne le li.  Koi explicit lock/race nahi.
```

### Deadlock (asli demo)

T1 row 1 phir row 2 lock karta hai, T2 row 2 phir row 1. Dono ek doosre ka wait karte hain:

```
 T1: lock(row1) ─────────► wait(row2)       ┐
 T2: lock(row2) ─────────► wait(row1)       ┘  circular wait = DEADLOCK
```

**Asli output:**

```
 T1 -> OK
 T2 -> ABORTED: deadlock detected                  ← DB ne ek transaction (victim) ko maar diya
 same lock order (1 phir 2 dono): {'T1': 'OK', 'T2': 'OK'}    ← same order mein koi deadlock nahi
```

- Database **wait-for graph** se deadlock **detect** karta hai (PostgreSQL mein ~1 second `deadlock_timeout` ke baad) aur **ek transaction abort** kar deta hai. Application ko **retry** karna chahiye.
- **Rokne ke tareeke:** **hamesha same order mein locks** lo (jaise chhoti ID pehle), **transaction chhoti rakho**, sirf zaroori rows lock karo, `lock_timeout` set karo, aur deadlock par retry.

### D: Durability

Commit ke baad data **WAL (write-ahead log)** mein disk par `fsync` ho chuka hota hai (Part 1B Topic 15, note 3.7). Crash ke baad DB WAL replay karke committed data wapas laata hai aur uncommitted ko undo karta hai. (Internals Part 5C.)

### Transactions ke best practices

| Karo | Kyun |
|---|---|
| **Transaction chhoti rakho** | Lambi transaction = lambe locks, blocking, connection pool hold (note 4.12) |
| **Transaction ke andar external API/user input mat rakho** | Lock + connection tab tak pakda rehta hai |
| **Consistent lock order** | Deadlock se bachav |
| **Deadlock/serialization failure par retry** | Ye normal hain, bug nahi |
| **Bade batch ko chunks mein** | Ek bahut badi transaction = bahut locks aur undo/WAL |
| **Zaroorat ho tabhi high isolation** | Performance aur aborts ka cost |
| **Idempotent operations** | Retry safe |

### Distributed transactions (preview)

ACID **ek database** ke andar hai. **Kai services/databases** ke across ek transaction mushkil: **2PC (two-phase commit)** (heavy, blocking) ya **Saga pattern** (compensating actions, eventual consistency). (Section 8, 12.)

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Pessimistic locking** | Pehle lock lo, phir kaam (conflict ho sakta hai maan ke) |
| **Optimistic locking** | Bina lock ke kaam, commit par check ("kisi ne badla to nahi?"), conflict par retry |
| **MVCC** | Rows ke multiple versions, readers writers ko block nahi karte (Part 5C) |
| **Row lock / table lock** | Granularity: ek row ya poori table |
| **Shared vs exclusive lock** | Padhne walon ke liye shared, likhne walon ke liye exclusive |
| **`FOR UPDATE`, `SKIP LOCKED`** | Row lock lena. `SKIP LOCKED` job queues ke liye (locked rows chhod do) |
| **Serialization failure (40001)** | SERIALIZABLE/REPEATABLE READ mein conflict, retry |
| **Savepoint** | Transaction ke andar partial rollback point |
| **2PC / Saga** | Distributed transactions |

## 6. Trade-offs

| Chuno | Fayda | Nuksan |
|---|---|---|
| **Weak isolation** (READ COMMITTED) | Zyada concurrency, kam aborts | Anomalies (non-repeatable, lost update, write skew) ka dhyan app ko |
| **Strong isolation** (SERIALIZABLE) | Anomalies nahi | Kam throughput, aborts/retries |
| **Pessimistic locking** | Conflict par safe | Blocking, deadlocks, throughput kam |
| **Optimistic locking** | Locks nahi, read-heavy mein tez | Conflict zyada ho to retries |
| **Lambi transaction** | Ek jagah sab | Locks, bloat, pool exhaustion |

## 7. Real-world usage

- **Payments, banking, orders, inventory:** hamesha transactions.
- **E-commerce stock decrement:** atomic `UPDATE ... WHERE stock >= qty`.
- **Job queues (DB-based):** `SELECT ... FOR UPDATE SKIP LOCKED`.
- **Defaults:** PostgreSQL READ COMMITTED, MySQL InnoDB REPEATABLE READ (documented). Isliye "same code" dono par alag behave kar sakta hai.

## 8. Code

Poora demo script (asli PostgreSQL par, upar ke saare outputs ka source). Mukhya hissa:

```python
import psycopg2

DSN = "dbname=shop user=postgres host=/var/run/postgresql"

def transfer(src, dst, amount, fail_midway=False):
    c = psycopg2.connect(DSN); cur = c.cursor()
    try:
        cur.execute("UPDATE accounts SET balance = balance - %s WHERE id = %s", (amount, src))   # debit
        if fail_midway:
            raise RuntimeError("debit ke baad, credit se pehle crash")
        cur.execute("UPDATE accounts SET balance = balance + %s WHERE id = %s", (amount, dst))   # credit
        c.commit()                       # dono pakke
        return "COMMIT"
    except Exception as e:
        c.rollback()                     # dono undo
        return f"ROLLBACK ({type(e).__name__})"
    finally:
        c.close()
```

**Deadlock aur retry-friendly pattern:**

```python
import psycopg2, psycopg2.errors

def run_with_retry(fn, attempts=3):
    for i in range(attempts):
        try:
            return fn()
        except (psycopg2.errors.DeadlockDetected, psycopg2.errors.SerializationFailure):
            if i == attempts - 1:
                raise                     # aakhri baar bhi fail, upar bhejo
            # chhota random backoff (jitter) phir retry
```

**Optimistic locking (version column):**

```sql
ALTER TABLE products ADD COLUMN version INT NOT NULL DEFAULT 1;

-- App ne product padha tha version = 3 ke saath. Ab update:
UPDATE products SET price = 480, version = version + 1
WHERE id = 7 AND version = 3;
-- rows affected = 0 → kisi aur ne beech mein badal diya, dobara padho aur retry
```

**Job queue pattern (`SKIP LOCKED`):**

```sql
BEGIN;
SELECT id FROM jobs WHERE status = 'pending' ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED;  -- jo locked hai wo chhod do
-- ... job process karo ...
UPDATE jobs SET status = 'done' WHERE id = <id>;
COMMIT;
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "DB transaction hai to concurrency bugs nahi" | Default isolation (READ COMMITTED) par lost update/write skew ho sakte hain |
| Read-modify-write application mein | Atomic UPDATE / FOR UPDATE / optimistic lock |
| Lambi transaction mein API call | Locks + connection pakde rehte hain |
| Deadlock ko bug maanna | Normal hai. Detect + retry, consistent lock order |
| ACID ka C = CAP ka C | Alag (invariants vs latest-read) |
| Autocommit ko transaction samajhna | Har statement alag transaction. Multi-step ke liye `BEGIN` |
| Hamesha SERIALIZABLE | Throughput kam, aborts. Zaroorat par |
| "MySQL aur PostgreSQL ka default isolation same" | PG READ COMMITTED, MySQL REPEATABLE READ |
| Retry logic ke bina high isolation | Serialization failures aayengi |
| Ek bahut badi batch transaction | Chunk karo |
| Microservices ke across ACID maanna | Saga/2PC, eventual consistency |

## 10. Interview Corner

**Q1. ACID properties samjhao.**
> "Atomicity: transaction ke saare steps ya to sab hote hain ya koi nahi, failure par rollback. Consistency: transaction DB ko ek valid state se doosri valid state mein le jaati hai, constraints bache rehte hain. Isolation: concurrent transactions ek doosre se interfere nahi karti, aisa lagta hai jaise ek ke baad ek chalein. Durability: commit ke baad data crash mein bhi safe, WAL ki wajah se."

**Q2. Isolation levels aur unke anomalies?**
> "READ UNCOMMITTED mein dirty reads ho sakte hain. READ COMMITTED mein dirty read nahi par non-repeatable read ho sakta hai (PostgreSQL ka default). REPEATABLE READ mein ek transaction ko consistent snapshot dikhta hai (MySQL InnoDB ka default). SERIALIZABLE mein transactions ka result serial execution jaisa, write skew bhi nahi, par throughput kam aur retries."

**Q3. Dirty read, non-repeatable read aur phantom read mein difference?**
> "Dirty read: doosre ka uncommitted data padhna. Non-repeatable read: ek hi row ek transaction mein do baar padhne par alag value kyunki beech mein kisi ne commit kiya. Phantom: ek hi query dobara chalane par naye rows aa jaana kyunki beech mein insert hua."

**Q4. Lost update kya hai? Kaise rokte ho?**
> "Do transactions ek hi row padhti hain, apne-apne hisaab se likhti hain, aur ek ka update kho jaata hai. Asli test mein balance 1000 se do withdrawals ke baad 800 ki jagah 900 aaya. Fix: atomic UPDATE (balance = balance - x), SELECT FOR UPDATE, optimistic locking (version column), ya higher isolation ke saath retry."

**Q5. Pessimistic vs optimistic locking kab?**
> "Pessimistic pehle lock leta hai, conflict zyada hone par achha par blocking aur deadlock ka risk. Optimistic bina lock ke kaam karke commit par version check karta hai, conflict kam ho to better, conflict par retry."

**Q5b. Do users ek hi seat book karein to kaise rokoge?**
> "Atomic conditional update: UPDATE seats SET status='booked' WHERE id=? AND status='available', rows affected check. 1 matlab seat mili, 0 matlab kisi aur ne le li. Alternatively row lock ya unique constraint."

**Q6. Deadlock kya hai? Kaise handle karte ho?**
> "Do transactions ek doosre ke locks ka circular wait karti hain. Database wait-for graph se detect karke ek transaction abort karta hai. Application deadlock par retry kare, aur rokne ke liye consistent lock order, chhoti transactions, aur kam rows lock."

**Q7. Atomicity database andar kaise implement karta hai?**
> "Changes ko commit tak invisible rakhke ya undo information se rollback karke. PostgreSQL mein MVCC se naye row versions commit tak visible nahi hote. MySQL InnoDB undo log se rollback karta hai. Durability ke liye WAL. (Detail Part 5C.)"

**Q8. Distributed transaction (kai services) mein ACID kaise?**
> "Ek DB ka ACID services ke across nahi milta. 2PC se atomic commit hota hai par blocking aur heavy hai. Microservices mein Saga pattern: har step local transaction aur failure par compensating actions, eventual consistency ke saath. (Section 8, 12.)"

**Follow-up / trap:**
- *"READ COMMITTED mein bank transfer safe hai?"* → Atomic updates (`balance = balance - x`) ke saath haan. Par read-then-write logic mein lost update ho sakta hai. Isliye atomic update ya locking.
- *"SERIALIZABLE ka matlab transactions ek ek karke chalte hain?"* → Nahi, result serial jaisa hota hai, par parallel chalte hain. PostgreSQL SSI conflict detect karke abort karta hai. MySQL locking se.
- *"Transaction mein SELECT ke baad UPDATE kar rahe ho, race kyun?"* → Beech mein doosre ne data badal diya (READ COMMITTED). `FOR UPDATE` ya atomic update.
- *"Deadlock ke baad data kharab hota hai?"* → Nahi. Victim transaction poori rollback hoti hai, data consistent rehta hai. Retry karo.

**Design mein kaise bring karein:**
> "Payments/inventory jaise critical paths ek DB transaction mein, atomic conditional updates ya optimistic locking ke saath, chhoti transactions, aur deadlock/serialization retries. Services ke across Saga + idempotency (note 4.4, Section 12)."

## 11. Quick Revision

- **Transaction** = sab ya kuch nahi. **ACID:** Atomicity (undo), Consistency (constraints), Isolation (concurrency), Durability (WAL).
- **Anomalies:** dirty read, non-repeatable read, phantom, **lost update**, **write skew**. Levels: READ COMMITTED (PG default) → REPEATABLE READ (MySQL default) → SERIALIZABLE.
- Asli demos: rollback ke baad balance wahi; **READ COMMITTED (700,800) vs REPEATABLE READ (700,700)**; **lost update 900 (galat) vs 800**; **deadlock → ek abort**.
- **Lost update fix:** atomic UPDATE, `FOR UPDATE`, **optimistic (version)**, isolation + retry. **Seat booking:** `UPDATE ... WHERE status='available'`.
- **Deadlock:** same lock order, chhoti transactions, **retry**.
- Lambi transaction/external call andar nahi. Services ke across = **Saga**.

---
---

# 5.8 Normalization & Denormalization

> **Grouped note.** Normalization aur denormalization ek hi spectrum ke do sire hain: **kitna data duplicate rakhna hai.**

## 1. Ye kya hai? (Simple definition)

- **Normalization:** Data ko aise **chhoti, related tables mein todna** ki **koi bhi fact sirf ek jagah** store ho (redundancy kam), taaki **update/insert/delete anomalies** na hon. **Normal forms (1NF, 2NF, 3NF, BCNF)** iske rules hain.
- **Denormalization:** **Jaan bujhkar redundancy wapas laana** (duplicate/precomputed data) taaki **reads tez** hon (kam joins), jiski kimat **writes/consistency** mein chukate ho.

## 2. Real-life analogy

**Dukaan ka bahi-khata:**
- **Denormalized:** Har sale ki entry mein customer ka **poora naam, address, phone** likha hua. Customer ka address badla to **sab purani entries** (50 jagah) badalni padengi. Ek chhoot gayi to inconsistency.
- **Normalized:** **Customer register** mein ek baar address. Sale entry mein sirf **customer ID**. Address badla to **ek jagah** badlo.
- **Denormalization ka fayda:** Daily ka summary ("aaj ki total sale") **pehle se joda hua** likha ho to har baar poori bahi nahi jodni padti. Par sale hone par summary bhi update karni padegi.

## 3. Ye zaroori kyun hai? (Problem it solves)

**Redundancy se anomalies hoti hain.** Maine asli PostgreSQL par ye dikhaya, ek **flat (denormalized) table**:

```
 flat_orders: order_id | customer_name | customer_city | product_name | product_price | qty
              1  | Aman | Bhopal | Laptop   | 55000 | 1
              1  | Aman | Bhopal | Mouse    |   500 | 2
              2  | Aman | Bhopal | Keyboard |  1500 | 1
              3  | Riya | Pune   | Monitor  |  9000 | 1
```

| Anomaly | Kya hua (asli run) |
|---|---|
| **Update anomaly** | Aman ka city badalna tha. Sirf ek row update hui → ab **Aman ke do cities** (`Bhopal`, `Indore`) dikhte hain. **Inconsistent.** |
| **Insert anomaly** | Naya customer jisne abhi tak order nahi kiya, use is table mein daal hi nahi sakte (order_id/product ke bina) |
| **Delete anomaly** | Order 3 delete kiya → **Riya aur Monitor ki saari info hi gayab** (`riya_rows_left = 0`) |
| **Storage waste** | "Aman, Bhopal" bar bar |

## 4. Kaise kaam karta hai? (How it works)

### Normal forms (step by step)

**Yaad rakhne ka mashhoor line:** *"Har non-key attribute **key** par depend kare, **poori key** par depend kare, aur **sirf key** par depend kare."* (1NF: key hai, 2NF: poori key, 3NF: sirf key.)

**1NF (First Normal Form):** Har cell mein **ek atomic value**, koi repeating groups/arrays nahi, aur har row unique (PK).

```
 ❌ order_id | products                 ✅ order_id | product
         1  | "Laptop, Mouse"                 1  | Laptop
                                              1  | Mouse
```

**2NF:** 1NF + **partial dependency nahi** (jab PK composite ho). Koi non-key column **PK ke sirf ek hisse** par depend na kare.

```
 order_items(order_id, product_id, qty, product_name)   PK = (order_id, product_id)
                                         ↑ product_name sirf product_id par depend karta hai (partial)
 ✅ product_name ko products(product_id, product_name) mein le jao
```

**3NF:** 2NF + **transitive dependency nahi**. Non-key column doosre **non-key column** par depend na kare.

```
 orders(order_id, customer_id, customer_city)    PK = order_id
         customer_city → customer_id par depend karta hai (order_id par nahi, transitive)
 ✅ customer_city ko customers(customer_id, city) mein le jao
```

**BCNF (Boyce-Codd):** 3NF ka thoda sakht roop: **har determinant (jo kisi aur column ko decide kare) candidate key ho.** Rare edge cases mein farak. **4NF/5NF** multi-valued/join dependencies ke liye hain, practically bahut kam zaroorat.

**Practical target: OLTP systems ke liye 3NF** (aksar BCNF bhi automatically).

### Flat se normalized (asli SQL)

```sql
CREATE TABLE n_customers (id SERIAL PRIMARY KEY, name TEXT UNIQUE, city TEXT);
CREATE TABLE n_products  (id SERIAL PRIMARY KEY, name TEXT UNIQUE, price INT);
CREATE TABLE n_orders    (id INT PRIMARY KEY, customer_id INT REFERENCES n_customers(id));
CREATE TABLE n_items     (order_id INT REFERENCES n_orders(id),
                          product_id INT REFERENCES n_products(id),
                          qty INT, unit_price INT,
                          PRIMARY KEY (order_id, product_id));
```

**Ab anomalies gayab (asli output):**

```sql
UPDATE n_customers SET city = 'Indore' WHERE name = 'Aman';     -- ek hi UPDATE
```
```
 name | city   | items
------+--------+-------
 Aman | Indore |     3      ← Aman ke teeno items ke liye city consistent
 Riya | Pune   |     1
```
```sql
DELETE FROM n_items WHERE order_id = 3; DELETE FROM n_orders WHERE id = 3;   -- order delete
SELECT name, city FROM n_customers WHERE name = 'Riya';
```
```
 name | city
------+------
 Riya | Pune            ← order delete hone par bhi customer ki info safe
```

> **Ek zaroori nuance:** `n_items.unit_price` order ke time ka **price snapshot** hai, jo `products.price` se alag rakha. Ye **denormalization nahi, sahi design** hai: order ki **historical truth** (us waqt kya price tha) badalni nahi chahiye, chahe product ka price baad mein badle. Aise "snapshot" columns alag cheez hain.

### Denormalization: kab aur kaise

**Kab:** Reads bahut zyada, joins mehnge (measured), aur thodi staleness/complexity chalegi.

| Technique | Kya | Example |
|---|---|---|
| **Duplicate column** | Joined table ka column copy | `orders.customer_name` (display ke liye, join bachane) |
| **Precomputed counter/aggregate** | Count/sum stored | `posts.like_count`, `customers.order_count` |
| **Summary table** | Daily/hourly aggregates | `daily_sales(date, total)` |
| **Materialized view** | Query ka stored result, periodic refresh | Dashboard queries |
| **Embedding (documents)** | Related data ek hi document mein | MongoDB order document mein items (Part 5B) |
| **Flat/wide tables, star schema** | Analytics warehouse | Fact + dimension tables |
| **Read models / caches** | Alag read-optimized store (CQRS) | Search index, Redis (Section 6, 12) |

**Asli SQL: counter column:**

```sql
ALTER TABLE n_customers ADD COLUMN order_count INT NOT NULL DEFAULT 0;
UPDATE n_customers c SET order_count = (SELECT count(*) FROM n_orders o WHERE o.customer_id = c.id);
```
```
 name | order_count
------+-------------
 Aman |           2
 Riya |           0         ← (order 3 delete ho chuka)
```

**Redundant data ko consistent kaise rakhein?**

| Approach | Note |
|---|---|
| **Same transaction mein update** (app code) | Strong consistency, par har writer ko yaad rakhna padega |
| **DB triggers** | Automatic, par hidden logic, testing/performance |
| **Async via events/CDC** (Change Data Capture) | Eventual consistency, decoupled (Section 9, 12) |
| **Periodic rebuild/refresh** | Materialized view/cron, staleness |
| **Reconciliation job** | Drift pakadne ke liye periodic check |

**Hot counter ka gotcha:** `UPDATE posts SET like_count = like_count + 1` jab ek viral post par lakhon likes aaye to **ek hi row par lock contention** (hotspot). Fix: sharded counters, Redis counters + periodic flush, ya approx counts (Section 10).

### Decision guide

```
 Default: NORMALIZE (3NF)  ← write correctness, kam redundancy, aasan changes
     │
     ▼ measured read bottleneck? (EXPLAIN, joins mehnge, QPS bahut zyada)
     │
     ├── Pehle: index, query tuning, cache, read replica  (sasta, safe)
     └── Phir bhi nahi: targeted DENORMALIZATION  (sirf hot path), consistency plan ke saath
```

| Setting | Approach |
|---|---|
| **OLTP** (orders, payments) | **Normalized** (3NF) |
| **OLAP / analytics** | **Denormalized** (star/snowflake schema, wide tables) |
| **Read-heavy, simple access patterns** | Selective denormalization/cache |
| **NoSQL / distributed (Cassandra, DynamoDB)** | **Denormalize by design**, query ke hisaab se (Part 5B) |
| **Sharded SQL** | Joins cross-shard mehnge, isliye related data co-locate/denormalize |

## 5. Types / Variants / Key concepts

| Concept | Ek-line |
|---|---|
| **Functional dependency** | A decide karta hai B ko (`customer_id → city`). Normalization isi par based |
| **Partial dependency** | Composite PK ke sirf ek hisse par dependency (2NF todta hai) |
| **Transitive dependency** | Non-key → non-key dependency (3NF todta hai) |
| **Anomalies** | Update, insert, delete |
| **Star schema** | Ek central fact table + dimension tables (warehouse) |
| **Snapshot column** | Historical value jaan bujh kar copy (order ka price) |
| **CDC** | Database changes ko stream karna (denormalized stores sync karne ke liye) |

## 6. Trade-offs

| | **Normalized** | **Denormalized** |
|---|---|---|
| Redundancy | **Kam** | Zyada |
| Write/Update | **Aasan, ek jagah** | Kai jagah (anomalies ka risk) |
| Consistency | **Strong, aasan** | Mushkil (sync chahiye) |
| Read speed | Joins ki wajah se **kam** | **Tez** (kam joins) |
| Storage | Kam | Zyada |
| Schema change | Aasan | Kai jagah badalna |
| Query complexity | Joins | Simple queries |
| Best for | **OLTP, correctness** | **Read-heavy, analytics, NoSQL** |

## 7. Real-world usage

- Core OLTP databases (orders, users, payments) **normalized** hote hain.
- **Data warehouses** (BigQuery, Redshift, Snowflake) **star schema/wide tables** (denormalized) use karte hain.
- **Social feeds, counters** (likes, comment_count, follower_count) denormalized/cached.
- **NoSQL** (DynamoDB, Cassandra) mein query-first, denormalized modeling standard hai.
- **Search indexes** (Elasticsearch) denormalized copy hote hain jo main DB se sync hoti hai.

## 8. Code

Upar ka poora SQL **asli PostgreSQL** par chala (anomalies aur fixes). Ek **materialized view** (denormalization ka "managed" roop):

```sql
CREATE MATERIALIZED VIEW daily_sales AS
SELECT date(created_at) AS day, count(*) AS orders, sum(amount) AS revenue
FROM big_orders
GROUP BY date(created_at);

CREATE INDEX ON daily_sales (day);
REFRESH MATERIALIZED VIEW daily_sales;                 -- periodically (cron) ya CONCURRENTLY
-- REFRESH MATERIALIZED VIEW CONCURRENTLY daily_sales;   -- reads ko block kiye bina (unique index chahiye)

SELECT * FROM daily_sales WHERE day = '2026-06-15';    -- 10 lakh rows scan ki jagah chhoti table
```

**Counter ko transaction mein sync (denormalization with consistency):**

```sql
BEGIN;
INSERT INTO n_orders (id, customer_id) VALUES (4, 1);
UPDATE n_customers SET order_count = order_count + 1 WHERE id = 1;   -- same transaction mein, to consistent
COMMIT;
```

## 9. Common mistakes / misconceptions

| Galat | Sahi |
|---|---|
| "Normalize = hamesha behtar" | OLTP ke liye default, par read-heavy/analytics mein denormalize |
| Shuru se hi denormalize | Pehle normalize, bottleneck measure karo |
| Denormalize kiya par sync plan nahi | Update path (transaction/events/CDC) pehle soch lo |
| Order ke price ko `products.price` se join karna | Historical price ka snapshot column |
| 1NF violate: comma-separated values | Alag rows/junction table |
| Over-normalization (har chhoti cheez alag table) | Joins ka overhead. 3NF kaafi |
| Hot counter row par contention | Sharded/Redis counters |
| Denormalized copy ko source of truth banana | Source of truth ek rakho, baaki derived |
| NoSQL mein bhi relational jaise normalize | Access patterns ke hisaab se denormalize |

## 10. Interview Corner

**Q1. Normalization kya hai? Kyun?**
> "Data ko aise chhoti related tables mein todna ki har fact ek hi jagah ho, taaki redundancy kam ho aur update, insert aur delete anomalies na hon. Normal forms (1NF, 2NF, 3NF, BCNF) iske rules hain."

**Q2. 1NF, 2NF aur 3NF samjhao.**
> "1NF: har cell atomic, koi repeating groups nahi. 2NF: 1NF plus koi non-key column composite key ke sirf ek hisse par depend na kare. 3NF: 2NF plus koi non-key column doosre non-key column par depend na kare. Yaad: har attribute key par, poori key par aur sirf key par depend kare."

**Q3. Normalization anomalies ka example do.**
> "Ek flat table mein customer ka city har order row ke saath. City badalte waqt ek row update ho aur baaki rah jaayein to inconsistency (update anomaly). Order delete karne par customer ki info bhi chali jaaye (delete anomaly). Naye customer ko bina order ke daal nahi sakte (insert anomaly)."

**Q4. Denormalization kab karte ho? Kaise consistent rakhte ho?**
> "Jab reads dominant hon, joins measurably mehnge hon, aur indexes/caching se kaam na bane. Techniques: duplicate columns, precomputed counters, summary tables, materialized views. Consistency: same transaction mein update, triggers, ya events/CDC se async sync, aur reconciliation jobs."

**Q5. Orders table mein product ka price kyun store karte ho, join se kyun nahi?**
> "Order ke time ka price historical record hai jo badalna nahi chahiye, chahe product ka price baad mein badle. Ye denormalization nahi balki sahi design (snapshot) hai."

**Q6. OLTP aur OLAP mein schema design alag kyun?**
> "OLTP mein bahut saare chhote writes aur correctness chahiye, to normalized (3NF). OLAP mein bade read-only analytical queries hote hain, to joins bachane ke liye denormalized star schema ya wide tables."

**Q7. NoSQL mein normalize karte hain?**
> "Aam taur par nahi. Joins nahi hote ya mehnge hote hain, to data query patterns ke hisaab se denormalize aur duplicate karte hain (jaise Cassandra mein query-per-table, MongoDB mein embedded documents)."

**Q8. Counter column (like_count) ko kaise handle karoge viral post par?**
> "Ek row par hazaaron updates se lock contention. Sharded counters (kai rows mein baanto, read par jodo), Redis mein counter aur periodic DB flush, ya approximate counts. Exact transactional guarantee zaroori nahi to async."

**Follow-up / trap:**
- *"Kya hamesha 3NF tak normalize karna chahiye?"* → OLTP ke liye achha default. Par measured read bottlenecks par targeted denormalization theek hai.
- *"Materialized view aur normal view mein farak?"* → Normal view sirf saved query (har baar chalti hai). Materialized view result ko store karta hai, refresh karna padta hai, to fast par stale ho sakta hai.
- *"Denormalize karne se performance hamesha badhti hai?"* → Reads ki haan, writes aur consistency ki cost par. Aur galat sync se data kharab. Measure karo.

**Design mein kaise bring karein:**
> "Core transactional schema 3NF mein, FK aur constraints ke saath. Read-heavy paths ke liye measured basis par counters/summary tables/materialized views ya cache aur read models (events/CDC se sync), aur analytics ke liye alag warehouse star schema."

## 11. Quick Revision

- **Normalization** = redundancy hatao → **anomalies (update/insert/delete)** hatao. **1NF** atomic, **2NF** poori key, **3NF** sirf key ("key, whole key, nothing but the key").
- Asli demo: flat table mein **Aman ke 2 cities**, order delete par **Riya gayab**. Normalized mein **ek UPDATE**, info safe.
- **Denormalization** = jaan bujhkar duplicate (counters, summary, MV, embedding) **reads ke liye**, writes/consistency ki cost par.
- **OLTP = normalized. OLAP/NoSQL = denormalized.** Pehle normalize, measure, phir targeted denormalize.
- **Order price = snapshot** (sahi design). **Hot counter** = sharded/Redis.
- Sync: **same transaction / events-CDC / refresh / reconciliation.**

---
---

# Part 5A: One-Page Master Cheat-Sheet

## SQL joins ek nazar mein

| Chahiye | Query |
|---|---|
| Sirf matching | `INNER JOIN` |
| Left ki sab + match | `LEFT JOIN` (right ka filter `ON` mein) |
| Jinka match nahi | `LEFT JOIN ... WHERE r.id IS NULL` ya `NOT EXISTS` (**`NOT IN` + NULL trap**) |
| M:N | Junction table ke through 3-table join |
| Per-user totals zero ke saath | `LEFT JOIN` + `COUNT(r.id)` + `COALESCE(SUM(...),0)` |

## Index decision flow

```
 Slow query?
   │
   ├─ EXPLAIN (ANALYZE): Seq Scan + "Rows Removed by Filter" bada?
   │       ├─ Predicate sargable hai? (column par function/cast nahi)  ── nahi → rewrite / expression index
   │       ├─ Selective hai? (kam rows) ── haan → index (composite: equality → range → sort)
   │       ├─ Sirf kuch columns chahiye? ── covering index (INCLUDE)
   │       ├─ Sirf kuch rows hamesha query hoti? ── partial index
   │       └─ 20%+ rows chahiye? ── seq scan hi theek
   └─ Estimated vs actual rows bada farak? ── ANALYZE (statistics)
```

## Asli numbers (10 lakh rows, PostgreSQL 16)

| Experiment | Pehle | Baad mein |
|---|---|---|
| Index (`user_id = 4242`) | 75 ms (seq scan) | **0.096 ms** |
| Sargable (`date(col)=` vs range) | 100 ms | **0.58 ms** |
| Covering index | table access | **Index Only Scan, 0.079 ms** |
| Keyset vs OFFSET 9 lakh | 190 ms | **0.033 ms** |
| N+1 vs JOIN (200 users) | 201 queries | **1 query** |
| Inserts 5000: per-row commit vs COPY | 540 ms | **7.5 ms** |
| B+ Tree 10 lakh keys | binary depth ~20 | **3 levels** |

## ACID aur isolation

| | |
|---|---|
| A | Rollback (asli demo: debit ke baad fail → balance wahi) |
| C | Constraints/invariants (CHECK balance ≥ 0) |
| I | READ COMMITTED (PG) · REPEATABLE READ (MySQL) · SERIALIZABLE. Anomalies: dirty, non-repeatable, phantom, **lost update**, **write skew** |
| D | WAL + fsync |
| Lost update fix | Atomic UPDATE · `FOR UPDATE` · version column · isolation + retry |
| Deadlock fix | Same lock order · short txns · retry |

## ID aur schema decisions

- PK: **BIGINT auto-increment** (single DB), **UUIDv7/ULID/Snowflake** (distributed). **UUIDv4 random = index ke liye bura.**
- FK par index (PG). `RESTRICT`/soft delete > `CASCADE`. Bade sharded systems FK hata dete hain.
- **OLTP = 3NF**, **analytics/NoSQL = denormalized.** Order price = snapshot.

## Part 5A ke 10 sabse zaroori takeaways

1. **RDBMS** = tables + relationships + SQL + constraints + ACID. Optimizer *kya chahiye* se *kaise* tay karta hai.
2. **PK/FK/constraints** DB-level integrity dete hain. **Surrogate PK**, natural key par `UNIQUE`. **Junction table** M:N ke liye.
3. **Joins:** INNER/LEFT/anti-join; **LEFT JOIN filter ON mein**; `NOT IN` + NULL trap; **N+1** hatao.
4. **Index:** 75 ms → 0.1 ms. **Composite = leftmost prefix.** **Covering/partial/expression.** **Cost: writes slow.**
5. **Sargable** predicates (column par function nahi) warna index ignore.
6. **B+ Tree:** wide nodes, height 3-4, **leaf links = range scan**, random PK (UUIDv4) = page splits. InnoDB clustered PK.
7. **Query optimization:** measure → `EXPLAIN ANALYZE` → fix. **Keyset pagination, batch/COPY, stats (`ANALYZE`).**
8. **Transactions:** chhoti, retry on deadlock/serialization failure, external calls andar nahi.
9. **Lost update** (asli: 900 vs 800) → atomic UPDATE / FOR UPDATE / optimistic. **Seat booking** = conditional UPDATE.
10. **Normalize by default (3NF)**, measured bottleneck par targeted **denormalize** with consistency plan.

## Self-check (bina dekhe jawab do)

1. M:N relationship (students–courses) ka schema banao. Junction table mein kya-kya aayega aur PK kya?
2. `orders.user_id` par FK hai. PostgreSQL aur MySQL mein index ke baare mein farak? Bade sharded system FK kyun hata dete hain?
3. "Jinhone kabhi order nahi kiya" ke teen tareeke batao aur `NOT IN` kab fail hota hai.
4. Index `(user_id, status)` par `WHERE status = 'paid'` ki query slow kyun? Column order kaise decide karoge?
5. `WHERE date(created_at) = '2026-06-15'` slow hai. Kyun aur do tareeke se kaise theek karoge?
6. 10 crore rows ke B+ Tree ki height? Random UUID PK InnoDB mein kya problem karti hai?
7. EXPLAIN ANALYZE mein kya-kya dekhoge? Estimated aur actual rows mein bada farak ka matlab?
8. Deep `OFFSET` pagination kyun slow? Keyset ke trade-off?
9. Do users ek hi seat book karne ki koshish karein. Teen safe tareeke aur lost update ka example. Deadlock kaise rokoge?
10. Flat `orders` table (customer_city har row mein) ki anomalies. 3NF mein kaise todoge, aur kab denormalize karoge (hot counter ka problem)?

---

**Part 5A complete.** ✅
**Next: Part 5B, NoSQL Databases.** (Document, Key-Value, Wide-Column, Graph databases + MongoDB / Cassandra / DynamoDB: data modeling, consistency, partitioning, kab use karein, aur kab nahi.) Part 5C mein Database Internals (storage engines, WAL, MVCC, locking, isolation levels) aur SQL vs NoSQL ke design decisions aayenge.
