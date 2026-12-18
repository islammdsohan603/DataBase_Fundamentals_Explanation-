# B8A3 · EventHive — Database Design & SQL Queries

> **Batch 8 · Assignment 3 · PostgreSQL**  
> **বাংলা শেখার গাইড | ERD Design + SQL Reports + Viva Preparation**

এই README-টি Programming Hero-এর B8A3 EventHive অ্যাসাইনমেন্টটি নিজে বুঝে সম্পন্ন করার জন্য তৈরি। এখানে অ্যাসাইনমেন্টের প্রতিটি অংশের উদ্দেশ্য, business rule-এর অর্থ, PostgreSQL-এ সেগুলো কীভাবে model করতে হবে, কোন SQL concept কোথায় ব্যবহার হবে, কীভাবে নিজের কাজ যাচাই করবেন এবং Viva-তে কীভাবে ব্যাখ্যা করবেন—ধাপে ধাপে আলোচনা করা হয়েছে।

**গুরুত্বপূর্ণ:** এখানে শেখার জন্য schema design-এর নমুনা, query-এর কাঠামো এবং reasoning দেওয়া হয়েছে। এগুলো বুঝে নিজের `schema.sql`, ERD এবং `queries.sql` তৈরি করবেন। শুধু কোড কপি করে জমা দিলে database design-এর আসল ধারণা তৈরি হবে না।

---

## সূচিপত্র

1. [অ্যাসাইনমেন্টের মূল উদ্দেশ্য](#1-অ্যাসাইনমেন্টের-মূল-উদ্দেশ্য)
2. [EventHive-এর গল্প ও Business Rules](#2-eventhive-এর-গল্প-ও-business-rules)
3. [Database-এর তিনটি Entity বুঝে নেওয়া](#3-database-এর-তিনটি-entity-বুঝে-নেওয়া)
4. [Relationship ও Cardinality](#4-relationship-ও-cardinality)
5. [Part 1 — ERD Design](#5-part-1--erd-design)
6. [PostgreSQL Data Type ও Constraint নির্বাচন](#6-postgresql-data-type-ও-constraint-নির্বাচন)
7. [Business Rules কীভাবে Database-এ enforce করবেন](#7-business-rules-কীভাবে-database-এ-enforce-করবেন)
8. [Part 2 — SQL Queries](#8-part-2--sql-queries)
9. [Part 3 — Viva Preparation](#9-part-3--viva-preparation)
10. [কাজ করার সঠিক Step-by-Step Workflow](#10-কাজ-করার-সঠিক-step-by-step-workflow)
11. [Common Mistakes](#11-common-mistakes)
12. [নিজের কাজ যাচাই করার Checklist](#12-নিজের-কাজ-যাচাই-করার-checklist)
13. [শেষ কথা — কী শিখতে হবে](#13-শেষ-কথা--কী-শিখতে-হবে)

---

# 1. অ্যাসাইনমেন্টের মূল উদ্দেশ্য

আপনাকে **EventHive** নামের একটি Event Booking Platform-এর database design করতে হবে। এখানে কোনো frontend, backend API বা deployment বানাতে হবে না। মূল কাজ হলো PostgreSQL database তৈরি করা, ERD আঁকা এবং নির্দিষ্ট চারটি report query লেখা।

অ্যাসাইনমেন্টে মোট তিনটি অংশ আছে:

| অংশ | কী করতে হবে | নম্বর |
|---|---|---:|
| Part 1 — ERD Design | `users`, `events`, `bookings` টেবিল ও তাদের relationship ERD-তে দেখানো | ২৪ |
| Part 2 — SQL Queries | চারটি নির্দিষ্ট report query লেখা | ১৮ |
| Part 3 — Viva Video | Database concept নিয়ে চারটি প্রশ্নের উত্তর ভিডিওতে দেওয়া | ১৮ |
| **মোট** | | **৬০** |

অ্যাসাইনমেন্টের নম্বরবণ্টনে ERD-এর গুরুত্ব অনেক বেশি। তাই আগে database-এর structure ও relationship পরিষ্কার করুন। তারপর query লিখুন।

## এই অ্যাসাইনমেন্টে যেসব ধারণা কাজে লাগবে

আপনি আগে যেসব বিষয় শিখেছেন, সেগুলোর অনেকগুলো এখানে বাস্তবে ব্যবহার হবে:

- `CREATE TABLE`, PostgreSQL data types
- `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `DEFAULT`, `CHECK`
- One-to-Many এবং Many-to-Many relationship
- `INNER JOIN`
- `NOT EXISTS` এবং correlated subquery
- `WHERE`, `AND`, `ORDER BY`
- Aggregate functions: `COUNT()` ও `SUM()`
- `GROUP BY` এবং `HAVING`
- `TIMESTAMPTZ` দিয়ে date-time comparison
- `UPDATE` ও transaction-এর ধারণা
- Trigger এবং PL/pgSQL-এর প্রাথমিক ধারণা

---

# 2. EventHive-এর গল্প ও Business Rules

প্রথমে SQL না লিখে পুরো গল্পটি বুঝুন। একটি EventHive platform-এ দুই ধরনের account আছে: attendee এবং organizer। Organizer event তৈরি/পরিচালনা করে। Attendee event-এ ticket book করে। তবে organizer account-ও অন্য organizer-এর event-এ ticket book করতে পারে। নিজের event-এ নিজে booking করতে পারে না।

একটি booking-এ একাধিক ticket থাকতে পারে। উদাহরণ:

- একটি event-এর মোট seat: 100
- শুরুতে available seat: 100
- একজন user 3টি ticket book করল
- booking confirmed হলে available seat হবে 97
- পরে booking cancelled হলে available seat আবার 100 হবে

এখানে booking record মুছে ফেলা হবে না। Status `cancelled` হবে, যাতে booking history সংরক্ষিত থাকে।

## Business rule বনাম Database rule

**Business rule** হলো application-এর নিয়ম—যেমন confirmed booking হলে seat কমবে।  
**Database constraint** হলো database নিজে যে নিয়ম ভাঙতে দেবে না—যেমন `available_seats` কখনো 0-এর নিচে হতে পারবে না।

সব business rule শুধু `CHECK` constraint দিয়ে enforce করা যায় না। কিছু নিয়মের জন্য trigger, transaction অথবা application logic লাগে। যেহেতু এই assignment-এ backend তৈরি করতে বলা হয়নি, তাই database design-এ কোন নিয়ম constraint দিয়ে enforce হবে এবং কোনটি trigger/transaction logic চাইবে—এটা বুঝতে হবে।

---

# 3. Database-এর তিনটি Entity বুঝে নেওয়া

এই database-এ তিনটি প্রধান table থাকবে:

1. `users`
2. `events`
3. `bookings`

## 3.1 `users` — কারা EventHive ব্যবহার করছে?

এই টেবিলে platform-এর সব account থাকবে। Attendee এবং organizer আলাদা table নয়; একই `users` table-এ `role` দিয়ে account-এর ধরন চেনা হবে।

Assignment-এ দেওয়া তথ্য:

| Field-এর ধারণা | অর্থ |
|---|---|
| `id` | প্রতিটি user-এর আলাদা পরিচয় |
| `name` | User-এর নাম |
| `email` | Login/contact email; duplicate হওয়া চলবে না |
| `password` | Plain password নয়, hashed password সংরক্ষণ করতে হবে |
| `role` | `attendee` অথবা `organizer` |
| `created_at` | Account কখন তৈরি হয়েছে |
| `updated_at` | Account সর্বশেষ কখন update হয়েছে |

### কেন attendee ও organizer একই table-এ?

দুই ধরনের account-এর common information একই: name, email, password, timestamps। তাই একটি `users` table এবং একটি `role` column ব্যবহার করলে duplicate table তৈরি করতে হয় না।

উদাহরণ:

| id | name | email | role |
|---:|---|---|---|
| 1 | Rahim | rahim@example.com | attendee |
| 2 | Karim | karim@example.com | organizer |
| 3 | Nila | nila@example.com | organizer |

`role`-এর default হবে `attendee`। অর্থাৎ নতুন account তৈরির সময় role আলাদা করে না দিলে attendee হবে। তবে `organizer`-ও বৈধ role। অন্য কোনো value গ্রহণযোগ্য নয়।

**Password বিষয়ে:** database-এ plain text password রাখা যাবে না। `password_hash`-এর মতো column name ব্যবহার করতে পারেন, অথবা assignment-এর naming অনুসরণ করে `password` রাখলেও সেখানে hash-ই রাখতে হবে। বাস্তব application-এ password hashing সাধারণত bcrypt/Argon2-এর মতো algorithm দিয়ে করা হয়।

## 3.2 `events` — কী কী event আয়োজন করা হচ্ছে?

একটি event-এর তথ্য এখানে থাকবে। প্রতিটি event ঠিক একজন organizer-এর অধীনে থাকবে।

| Field-এর ধারণা | অর্থ |
|---|---|
| `id` | Event-এর unique ID |
| `title` | Event-এর নাম |
| `description` | Event সম্পর্কে বিস্তারিত |
| `category` | Event-এর category, যেমন Tech, Music, Sports |
| `event_date` | Event কখন শুরু হবে—date ও time |
| `location` | Event কোথায় হবে |
| `total_seats` | Event-এর সর্বমোট seat/capacity |
| `available_seats` | এখনো কতটি seat বুক করা যায় |
| `price` | প্রতি ticket-এর মূল্য |
| `organizer_id` | কোন user এই event আয়োজন করছে |
| `created_at`, `updated_at` | Record তৈরি ও সর্বশেষ update হওয়ার সময় |

`organizer_id` হলো `users.id`-এর foreign key। এর অর্থ event-এর organizer হিসেবে এমন user-ই থাকতে পারবে, যার record `users` table-এ আছে। তবে শুধু foreign key দিয়ে নিশ্চিত হয় না যে user-এর role সত্যিই `organizer`; সেই business rule আলাদাভাবে enforce করতে হবে।

### Capacity এবং available seat-এর পার্থক্য

- `total_seats`: event-এর স্থায়ী মোট capacity।
- `available_seats`: booking/cancellation অনুযায়ী পরিবর্তিত হয়।

ধরা যাক `total_seats = 80`। তাহলে `available_seats` হতে পারে 80, 50, 1 বা 0; কিন্তু 80-এর বেশি কিংবা 0-এর কম কখনো হতে পারবে না।

তাই এখানে দুটি condition দরকার:

- `total_seats > 0`
- `available_seats >= 0 AND available_seats <= total_seats`

আরেকটি বিষয়: event তৈরি হওয়ার সময় সব seat available থাকবে। অর্থাৎ নতুন event insert করার সময় `available_seats`-এর value `total_seats`-এর সমান দিতে হবে। সাধারণ column `DEFAULT` expression দিয়ে অন্য column-এর value সরাসরি পড়তে পারে না। তাই insert statement-এ দুই field-এ একই value দিতে পারেন, অথবা database trigger দিয়ে automatic করতে পারেন।

## 3.3 `bookings` — কে কোন event-এর কতটি ticket কিনেছে?

একটি booking একটি নির্দিষ্ট user-এর, একটি নির্দিষ্ট event-এর জন্য। একই user একই event-এ একাধিকবার booking করতে পারবে। একটি booking-এ একাধিক ticket থাকতে পারবে।

| Field-এর ধারণা | অর্থ |
|---|---|
| `id` | প্রতিটি booking-এর unique ID |
| `event_id` | কোন event-এর জন্য booking হয়েছে |
| `attendee_id` | কোন user booking করেছে |
| `tickets_booked` | এই booking-এ কতটি ticket নেওয়া হয়েছে |
| `total_price` | booking-এর সময়কার মোট মূল্য |
| `status` | `confirmed` অথবা `cancelled` |
| `created_at`, `updated_at` | Record তৈরি ও সর্বশেষ update হওয়ার সময় |

### `total_price` কেন আলাদা করে সংরক্ষণ করতে হবে?

ধরুন, ১০ জানুয়ারি একটি event-এর ticket price ছিল 500 টাকা। একজন user 2টি ticket book করল। তার booking total হলো 1000 টাকা। পরে organizer ticket price 700 টাকা করল। পুরোনো booking-এর total কিন্তু 1400 টাকা হয়ে যাবে না; সেটি 1000 টাকাই থাকবে।

অতএব `total_price` হলো **booking করার সময়কার price snapshot**। Report-এর revenue বের করার সময় event-এর বর্তমান `price` দিয়ে পুরোনো booking পুনরায় হিসাব না করে booking table-এর `total_price` ব্যবহার করতে হবে।

### একই user একই event-এ একাধিকবার booking করতে পারবে

এ কারণে `(event_id, attendee_id)` জোড়াটিকে `UNIQUE` করা যাবে না। Composite unique constraint দিলে একজন user একই event-এ দ্বিতীয় booking করতে পারবে না, যা assignment-এর নিয়মের বিপরীত।

### `confirmed` ও `cancelled`-এর অর্থ

- `confirmed`: booking কার্যকর; ticket sale ও revenue-তে গণনা হবে; seat কমানো থাকবে।
- `cancelled`: booking history-তে থাকবে, কিন্তু ticket sale ও revenue-তে গণনা হবে না; seat ফেরত দেওয়া হবে।

শুধু cancelled record আছে এমন event-ও **booking history আছে** বলে গণ্য হবে। এটি Query 2-এর জন্য খুব গুরুত্বপূর্ণ।

---

# 4. Relationship ও Cardinality

Relationship মানে এক table-এর record-এর সঙ্গে আরেক table-এর record কীভাবে যুক্ত।

## 4.1 One-to-Many (1:N)

একটি record-এর সঙ্গে অন্য table-এর অনেক record যুক্ত হতে পারে। যেমন একজন organizer অনেকগুলো event চালাতে পারে।

## 4.2 Many-to-One (N:1)

একই relationship উল্টো দিক থেকে দেখলে অনেক record একটি record-এর অধীনে থাকে। যেমন অনেক event একজন organizer-এর হতে পারে।

## 4.3 এই assignment-এর তিনটি relationship

| Relationship | Forward | Reverse | সহজ অর্থ |
|---|---|---|---|
| User organizes Events | User `1:N` Events | Event `N:1` User | একজন organizer অনেক event চালাতে পারে; প্রতিটি event-এর একজন organizer |
| User makes Bookings | User `1:N` Bookings | Booking `N:1` User | একজন user অনেক booking করতে পারে; প্রতিটি booking একজন user-এর |
| Event receives Bookings | Event `1:N` Bookings | Booking `N:1` Event | একটি event অনেক booking পেতে পারে; প্রতিটি booking একটি event-এর |

### Foreign key কোন table-এ থাকবে?

সাধারণ নিয়ম: One-to-Many relationship-এ **Many side-এর table-এ foreign key থাকে**।

- `events.organizer_id` → `users.id`
- `bookings.attendee_id` → `users.id`
- `bookings.event_id` → `events.id`

কারণ অনেক event একজন user-এর হতে পারে, তাই `organizer_id` থাকবে `events` table-এ। একইভাবে অনেক booking একজন user বা একটি event-এর হতে পারে, তাই booking table-এ দুটি foreign key থাকবে।

## 4.4 Many-to-Many (M:N) কীভাবে তৈরি হচ্ছে?

একজন attendee অনেক event-এ যেতে পারে। আবার একটি event-এ অনেক attendee থাকতে পারে। এটি হলো Many-to-Many relationship:

`users (attendee) M:N events`

Relational database-এ সরাসরি M:N relation না রেখে একটি junction/bridge table ব্যবহার করা হয়। এখানে `bookings` সেই junction table।

- `bookings.attendee_id` user-কে নির্দেশ করে।
- `bookings.event_id` event-কে নির্দেশ করে।
- একেকটি booking হলো user ও event-এর মধ্যে একটি সম্পর্কের record।

**খুব গুরুত্বপূর্ণ:** Organizer relationship আলাদা। `events.organizer_id` দিয়ে event-এর organizer নির্ধারিত হবে। `bookings` দিয়ে attendee-র booking/attendance-এর সম্পর্ক তৈরি হবে। Organizer-কে attendee relationship-এর সঙ্গে গুলিয়ে ফেলবেন না।

---

# 5. Part 1 — ERD Design

**নম্বর: ২৪ | মোট নম্বরের ৪০%**

আপনাকে Lucidchart, diagrams.net (draw.io) বা অন্য ERD tool-এ তিনটি table দেখাতে হবে। ERD অর্থ Entity Relationship Diagram—database-এর table, field, key, constraint এবং relationship-এর visual map।

## 5.1 প্রতিটি table-এর মধ্যে কী কী দেখাবেন?

প্রতিটি entity box-এ নিচের বিষয়গুলো স্পষ্ট থাকা উচিত:

1. Table name
2. সব field/column name
3. প্রতিটি field-এর PostgreSQL data type
4. Primary key (PK)
5. Foreign key (FK)
6. `NOT NULL` বা required field
7. `UNIQUE`
8. `DEFAULT`
9. `CHECK` বা valid range/value

শুধু তিনটি box ও connector আঁকলেই পূর্ণ ERD হবে না। Assignment-এ বলা হয়েছে field name, suitable PostgreSQL data type এবং constraint-গুলোও দেখাতে হবে।

## 5.2 প্রস্তাবিত field ও data type

নিচের type-গুলো একটি উপযুক্ত design suggestion। Assignment কিছু field-এর exact SQL type নির্দিষ্ট করেনি; তাই type বাছাইয়ের যুক্তি বুঝে একই naming ধারাবাহিকভাবে ব্যবহার করুন।

### `users` table

| Column | প্রস্তাবিত type | Constraint / Rule | কেন? |
|---|---|---|---|
| `id` | `INTEGER GENERATED ALWAYS AS IDENTITY` | PK | Auto-generated unique ID |
| `name` | `VARCHAR(100)` | NOT NULL | সীমিত দৈর্ঘ্যের নাম |
| `email` | `VARCHAR(255)` | NOT NULL, UNIQUE | Email duplicate হওয়া যাবে না |
| `password_hash` | `VARCHAR(255)` | NOT NULL | Hashed password রাখার জন্য |
| `role` | `VARCHAR(20)` | NOT NULL, DEFAULT `'attendee'`, CHECK | শুধু attendee/organizer অনুমোদিত |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT `CURRENT_TIMESTAMP` | Time zone-aware creation time |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT `CURRENT_TIMESTAMP` | Time zone-aware update time |

### `events` table

| Column | প্রস্তাবিত type | Constraint / Rule | কেন? |
|---|---|---|---|
| `id` | `INTEGER GENERATED ALWAYS AS IDENTITY` | PK | Auto-generated unique ID |
| `title` | `VARCHAR(200)` | NOT NULL | Event title |
| `description` | `TEXT` | NOT NULL | বিবরণ বড়/পরিবর্তনশীল হতে পারে |
| `category` | `VARCHAR(50)` | NOT NULL | Tech, Music ইত্যাদি |
| `event_date` | `TIMESTAMPTZ` | NOT NULL | Event-এর date ও time এবং timezone offset সংরক্ষণ |
| `location` | `VARCHAR(200)` | NOT NULL | Event-এর স্থান |
| `total_seats` | `INTEGER` | NOT NULL, CHECK `> 0` | মোট capacity পূর্ণসংখ্যা |
| `available_seats` | `INTEGER` | NOT NULL, CHECK `BETWEEN 0 AND total_seats` | Available seat capacity-এর মধ্যে থাকতে হবে |
| `price` | `NUMERIC(10,2)` | NOT NULL, CHECK `>= 0` | টাকার মতো decimal money value |
| `organizer_id` | `INTEGER` | NOT NULL, FK → `users(id)` | Event-এর organizer কে তা নির্দেশ করে |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT `CURRENT_TIMESTAMP` | Creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT `CURRENT_TIMESTAMP` | Update timestamp |

### `bookings` table

| Column | প্রস্তাবিত type | Constraint / Rule | কেন? |
|---|---|---|---|
| `id` | `INTEGER GENERATED ALWAYS AS IDENTITY` | PK | Auto-generated unique ID |
| `event_id` | `INTEGER` | NOT NULL, FK → `events(id)` | কোন event-এর booking |
| `attendee_id` | `INTEGER` | NOT NULL, FK → `users(id)` | কোন user booking করেছে |
| `tickets_booked` | `INTEGER` | NOT NULL, CHECK `> 0` | অন্তত একটি ticket থাকতে হবে |
| `total_price` | `NUMERIC(10,2)` | NOT NULL, CHECK `>= 0` | Booking-এর সময়কার মোট টাকা |
| `status` | `VARCHAR(20)` | NOT NULL, DEFAULT `'confirmed'`, CHECK | শুধু confirmed/cancelled |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT `CURRENT_TIMESTAMP` | Booking তৈরির সময় |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT `CURRENT_TIMESTAMP` | Booking সর্বশেষ update হওয়ার সময় |

**Naming consistency:** Assignment-এ field-এর ধারণা দেওয়া হয়েছে, সব ক্ষেত্রে exact SQL column name বাধ্যতামূলক বলা হয়নি। আপনি `event_date` বা `date` যেটাই বেছে নেন, ERD, `CREATE TABLE`, trigger ও query—সব জায়গায় একই নাম ব্যবহার করবেন। এখানে বোঝার সুবিধার জন্য `event_date` ব্যবহার করা হয়েছে।

## 5.3 PK, FK ও constraint ERD-তে কীভাবে দেখাবেন?

- `PK`: প্রতিটি table-এর `id` field-এর পাশে PK লিখুন।
- `FK`: `events.organizer_id`, `bookings.event_id`, `bookings.attendee_id`-এর পাশে FK লিখুন।
- `UNIQUE`: `users.email`-এ UNIQUE লিখুন।
- `NOT NULL`: assignment অনুযায়ী সব listed field required, তাই প্রতিটি field-এ NN/NOT NULL দেখান।
- `DEFAULT`: `users.role = 'attendee'`, `bookings.status = 'confirmed'`, timestamps `CURRENT_TIMESTAMP`।
- `CHECK`: role, status, capacity, ticket quantity এবং price-এর valid range/value দেখান।

ERD tool-এ সব constraint-এর লেখা জায়গা না হলে field-এর পাশে সংক্ষিপ্ত notation দিন এবং diagram-এর পাশে একটি **Constraints / Notes** section রাখুন।

## 5.4 ERD-তে connector আঁকার নিয়ম

Connector-গুলো এভাবে বসবে:

```text
users.id       1 ─────────< N events.organizer_id
users.id       1 ─────────< N bookings.attendee_id
events.id      1 ─────────< N bookings.event_id
```

এখানে crow's foot বা তিনটি শাখার মতো চিহ্ন `many` বোঝায়। প্রতিটি connector-এর দুই প্রান্তে cardinality label দিন:

- `users` পাশে `1`
- `events` বা `bookings` পাশে `0..many` / `0..N` (কারণ user/event-এর booking বা event নাও থাকতে পারে)
- প্রতিটি event-এর organizer-side-এ ঠিক `1`
- প্রতিটি booking-এর user ও event-side-এ ঠিক `1`

যদি ERD tool optionality notation সমর্থন করে, তাহলে “এক user-এর শূন্য বা অনেক event/booking হতে পারে”, কিন্তু “প্রতিটি event-এর একজন organizer এবং প্রতিটি booking-এর একজন attendee ও একটি event থাকা বাধ্যতামূলক”—এই পার্থক্য দেখান।

## 5.5 ERD তৈরি করার ধাপ

1. তিনটি entity box তৈরি করুন: `users`, `events`, `bookings`।
2. প্রতিটি box-এ উপরের field ও data type লিখুন।
3. প্রথমে তিনটি `id`-কে PK হিসেবে চিহ্নিত করুন।
4. `events.organizer_id`-কে `users.id`-এর FK করুন।
5. `bookings.attendee_id`-কে `users.id`-এর FK করুন।
6. `bookings.event_id`-কে `events.id`-এর FK করুন।
7. প্রতিটি relation-এর দুই প্রান্তে cardinality label দিন।
8. UNIQUE, NOT NULL, DEFAULT ও CHECK rules দেখান।
9. Table box-গুলো এমনভাবে সাজান যাতে connector একে অপরকে অযথা cross না করে। সাধারণভাবে `users` বামে, `events` ডানে এবং `bookings` নিচে রাখলে diagram পরিষ্কার হয়।
10. Diagram-এর title দিন: `EventHive — Database ERD`।
11. PNG/PDF export করার আগে সব field ও connector পড়া যাচ্ছে কি না zoom করে পরীক্ষা করুন।

---

# 6. PostgreSQL Data Type ও Constraint নির্বাচন

এই অংশে বুঝবেন কেন কোন data type বা constraint ব্যবহার করবেন।

## 6.1 `INTEGER` / Identity

`id`, seat count, ticket count—এগুলো পূর্ণসংখ্যা। তাই `INTEGER` উপযুক্ত।

`GENERATED ALWAYS AS IDENTITY` PostgreSQL-এ auto-generated numeric ID তৈরির আধুনিক পদ্ধতি। `SERIAL`-ও অনেক tutorial-এ দেখা যায়; তবে নতুন schema-তে Identity ব্যবহার করা ভালো। Primary key-এর কাজ হলো row-কে uniquely identify করা।

## 6.2 `VARCHAR` বনাম `TEXT`

- `VARCHAR(100)`: সর্বোচ্চ 100 character-এর মতো সীমা দিতে চান এমন field—যেমন name।
- `TEXT`: বড় বা নির্দিষ্ট দৈর্ঘ্য-সীমা দরকার নেই এমন description।

দুই ক্ষেত্রেই `NOT NULL` দিলে value ফাঁকা/অনুপস্থিত রাখা যাবে না। `NOT NULL` নিজে empty string (`''`) আটকায় না; empty string আটকাতে হলে আলাদা `CHECK` দরকার হতে পারে। Assignment-এ empty string নিষিদ্ধ বলা হয়নি, তাই অযথা নতুন rule যোগ করবেন না।

## 6.3 `NUMERIC(10,2)` কেন?

Price ও total amount-এর জন্য floating-point (`REAL`, `DOUBLE PRECISION`) না নিয়ে `NUMERIC(10,2)` ব্যবহার করুন।

- মোট digit সর্বোচ্চ 10
- decimal point-এর পরে 2 digit
- উদাহরণ: `250.00`, `1299.50`

Money হিসাবের ক্ষেত্রে fixed precision গুরুত্বপূর্ণ, তাই `NUMERIC` উপযুক্ত।

## 6.4 `TIMESTAMPTZ` কেন?

Event-এর date এবং time দুটোই দরকার। শুধু `DATE` নিলে সময় থাকবে না। শুধু `TIME` নিলে দিন থাকবে না। তাই `TIMESTAMPTZ` (timestamp with time zone) ব্যবহার করা উপযুক্ত।

এটি timezone-aware instant সংরক্ষণ করে। Dhaka offset `+06` দিয়ে fixed cutoff তুলনা করা যাবে। PostgreSQL internally timestamp-কে নির্দিষ্ট instant হিসেবে handle করে এবং display session timezone অনুযায়ী হতে পারে।

## 6.5 `PRIMARY KEY`

Primary key হলো প্রতিটি row-এর unique পরিচয়। এর বৈশিষ্ট্য:

- Duplicate হতে পারে না।
- `NULL` হতে পারে না।
- একটি table-এ একটি primary key constraint থাকে; সেটি এক বা একাধিক column নিয়ে হতে পারে।
- অন্য table-এর foreign key এই key-কে reference করতে পারে।

এই assignment-এ প্রতিটি table-এর `id` আলাদা primary key।

## 6.6 `FOREIGN KEY`

Foreign key এক table-এর value-কে অন্য table-এর referenced key-এর সঙ্গে যুক্ত করে। যেমন `bookings.event_id`-তে এমন event ID থাকতে হবে যা `events.id`-তে আছে। এতে nonexistent event-এর booking তৈরি করা যায় না।

Foreign key relationship valid রাখে, কিন্তু সব business rule বোঝে না। যেমন `organizer_id`-এর user সত্যিই `organizer` role-এর কি না—সাধারণ FK একা সেটি নিশ্চিত করে না।

## 6.7 `UNIQUE`

`users.email` unique হতে হবে, কারণ দুই account একই email ব্যবহার করতে পারবে না। `UNIQUE` duplicate value আটকায়। Assignment অনুযায়ী email required, তাই `NOT NULL`-ও লাগবে।

## 6.8 `DEFAULT`

`DEFAULT` value না দিলে database কোন value বসাবে তা নির্ধারণ করে।

- নতুন user-এর role: `attendee`
- নতুন booking-এর status: `confirmed`
- timestamp: `CURRENT_TIMESTAMP`

`DEFAULT` কোনো validation rule নয়। কেউ explicit invalid value দিলে `CHECK` constraint সেটি reject করবে।

## 6.9 `CHECK`

`CHECK` একটি row-এর value-এর valid condition নিশ্চিত করে। এই assignment-এর উদাহরণ:

```sql
CHECK (total_seats > 0)
CHECK (available_seats >= 0 AND available_seats <= total_seats)
CHECK (price >= 0)
CHECK (tickets_booked > 0)
CHECK (role IN ('attendee', 'organizer'))
CHECK (status IN ('confirmed', 'cancelled'))
```

মনে রাখবেন, `CHECK` constraint সাধারণত একই row-এর column-এর ওপর condition যাচাই করে। অন্য table-এর role যাচাই বা booking-এর কারণে event-এর seat update করার কাজ শুধু সাধারণ `CHECK` দিয়ে হবে না।

---

# 7. Business Rules কীভাবে Database-এ enforce করবেন

এই অংশটি assignment বুঝতে খুব গুরুত্বপূর্ণ। সব নিয়ম column design-এ শেষ হয় না। কিছু নিয়ম record insert/update হওয়ার সময় অতিরিক্ত কাজ করতে বলে।

## 7.1 কোন rule কী দিয়ে enforce হবে?

| Business rule | উপযুক্ত database mechanism |
|---|---|
| প্রতিটি table-এর ID unique | `PRIMARY KEY` |
| Email unique ও required | `UNIQUE` + `NOT NULL` |
| Role শুধু attendee/organizer | `CHECK` + `DEFAULT` |
| প্রতি event-এর capacity positive | `CHECK (total_seats > 0)` |
| Available seat 0 ও capacity-এর মধ্যে | `CHECK` |
| Price negative নয় | `CHECK (price >= 0)` |
| Booking-এ অন্তত 1 ticket | `CHECK (tickets_booked > 0)` |
| Booking status নির্দিষ্ট দুইটির একটি | `CHECK` + `DEFAULT` |
| Event-এর organizer/user ও booking-এর user/event বাস্তবে আছে | `FOREIGN KEY` |
| প্রতিটি table-এ creation/update timestamp | `DEFAULT` + `UPDATE TRIGGER` |
| Event শুরুতে সব seat available | Insert logic বা `BEFORE INSERT` trigger |
| Booking confirm হলে seat কমবে | Transaction-safe trigger/logic |
| Seat কম থাকলে booking reject | Atomic conditional update / trigger |
| Booking cancel হলে seat ফেরত | Status transition trigger/transaction |
| পুরোনো booking total অপরিবর্তিত থাকবে | Booking-এর সময় `total_price` snapshot সংরক্ষণ |
| Organizer নিজের event-এ booking করতে পারবে না | Cross-table validation trigger বা application logic |

## 7.2 `created_at` ও `updated_at` একই জিনিস নয়

- `created_at`: row প্রথম তৈরি হওয়ার সময়। সাধারণত পরবর্তী update-এ বদলানো উচিত নয়।
- `updated_at`: row সর্বশেষ কখন update হয়েছে। প্রতিবার `UPDATE` হলে নতুন timestamp বসবে।

দুটি field-এ `DEFAULT CURRENT_TIMESTAMP` দিলে insert-এর সময় value বসবে। কিন্তু `DEFAULT` নিজে update হওয়ার সময় আবার value বসায় না। তাই `updated_at`-এর জন্য trigger প্রয়োজন।

একটি common trigger function-এর ধারণা:

```sql
CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$;
```

এরপর তিনটি table-এই `BEFORE UPDATE FOR EACH ROW` trigger তৈরি করে একই function ব্যবহার করা যায়। `NEW` হলো update হওয়ার পর row-এর নতুন version। এখানে `NEW.updated_at` set করে `RETURN NEW` করতে হয়।

নিজে করার সময় মনে রাখবেন: function তৈরি করলেই তিন table-এ trigger তৈরি হয় না। প্রতিটি table-এ আলাদা trigger attach করতে হবে।

## 7.3 Booking হলে seat কমানোর logic

ধরা যাক event-এ `available_seats = 5`, user `tickets_booked = 3` book করতে চায়। Booking confirmed হলে available seat 2 হবে।

কিন্তু available seat 2 হলে 3টি ticket-এর booking reject করতে হবে। শুধু আগে `SELECT available_seats` করে পরে আলাদা `UPDATE` দিলে একাধিক user একই সময়ে booking করার ক্ষেত্রে race condition হতে পারে।

সঠিক ধারণা হলো transaction-এর মধ্যে এমন atomic update করা, যার শর্ত:

```sql
UPDATE events
SET available_seats = available_seats - requested_tickets
WHERE id = target_event_id
  AND available_seats >= requested_tickets;
```

এরপর update-এ কোনো row পরিবর্তিত না হলে বুঝতে হবে event নেই অথবা seat যথেষ্ট নেই; booking reject করতে হবে। বাস্তব implementation-এ event ID valid কিনা আলাদা করে error message দেওয়া যায়।

এটি trigger-এর মধ্যে বা transaction-ভিত্তিক database procedure/application flow-তে করা যায়। গুরুত্বপূর্ণ বিষয়: seat কমানো ও booking insert একই transaction-এর অংশ হতে হবে, যাতে booking insert fail করলে seat update-ও rollback হয়।

## 7.4 Cancellation হলে seat ফেরত

Booking `confirmed` থেকে `cancelled` হলে:

1. পুরোনো status `confirmed` ছিল কি না দেখুন।
2. নতুন status `cancelled` হলে event-এর available seat-এ `tickets_booked` যোগ করুন।
3. Booking row মুছবেন না। শুধু status update করুন।
4. Seat update ও status update একই transaction-এ হবে।

যদি একই booking দ্বিতীয়বার cancel করা হয়, তাহলে আবার seat যোগ করা যাবে না। তাই শুধু status value নয়, **old status → new status transition** যাচাই করা জরুরি।

Assignment-এ `cancelled` booking আবার `confirmed` করার অনুমতি বলা হয়নি। তাই নিজের design-এ cancelled থেকে confirmed পুনরায় চালু করার নিয়ম ধরে নেবেন না; প্রয়োজন হলে সেই transition reject করুন।

## 7.5 Booking total কীভাবে স্থির থাকবে?

Booking তৈরি হওয়ার সময়:

`total_price = tickets_booked × সেই মুহূর্তের event price`

যেমন:

- Booking-এর সময় প্রতি ticket price 300.00
- Ticket সংখ্যা 4
- `total_price = 1200.00`

পরে event-এর price 400.00 হলেও আগের booking total 1200.00 থাকবে। তাই Query 4-এর revenue-তে booking table-এর `total_price` যোগ করতে হবে; current event price দিয়ে আবার হিসাব করা যাবে না।

এটি database trigger-এ price read করে `NEW.total_price` set করার মাধ্যমে enforce করা যায়। অথবা transaction-এর মধ্যে event price পড়ে total calculate করে insert করা যায়। যেটাই করেন, booking ও price read একই consistent transaction-এর মধ্যে রাখার বিষয়টি বুঝবেন।

## 7.6 Organizer নিজের event-এ booking করতে পারবে না

`bookings.attendee_id` একজন user-কে নির্দেশ করে এবং `bookings.event_id` event-কে নির্দেশ করে। Event-এর `organizer_id` দিয়ে event owner পাওয়া যায়। Booking করার সময় যাচাই করতে হবে:

- booking করা user-এর role `attendee` হলে সে booking করতে পারবে;
- role `organizer` হলে event-এর `organizer_id` তার নিজের ID হতে পারবে না;
- organizer অন্য organizer-এর event-এ booking করতে পারবে।

শুধু `FOREIGN KEY` দিয়ে এই cross-table condition enforce হয় না। এটি trigger বা application/procedure logic দিয়ে যাচাই করতে হবে। Assignment-এ backend নেই, তাই database design-এ এই rule কীভাবে enforce করা যায় তা অন্তত ব্যাখ্যা করতে প্রস্তুত থাকুন।

---

# 8. Part 2 — SQL Queries

**নম্বর: ১৮ | মোট নম্বরের ৩০%**

চারটি query `queries.sql` ফাইলে লিখতে হবে। প্রতিটি query-তে output column-এর নাম ও order একদম assignment-এর মতো হতে হবে। Column alias ভুল হলে query-এর result data ঠিক থাকলেও নম্বর হারাতে পারেন।

প্রথমে table alias ব্যবহার করার অভ্যাস করুন:

- `users` → `u`
- `events` → `e`
- `bookings` → `b`

এতে query পড়া সহজ হয়।

## Query 1 — Booking History

**নম্বর: ৫**  
**Concept: `INNER JOIN` across all three tables**

### প্রশ্নটি কী চায়?

প্রতিটি booking-এর জন্য দেখাতে হবে:

1. Booking ID
2. Attendee-এর নাম
3. Event ID
4. Event title
5. কতটি ticket বুক হয়েছে
6. Booking-এর original total price
7. Booking status

এখানে confirmed ও cancelled—দুই ধরনের booking-ই দেখাতে হবে। তাই status দিয়ে filter করবেন না। Record order হবে booking ID ছোট থেকে বড়।

### কোন table থেকে কোন data আসবে?

| Output column | Source |
|---|---|
| `booking_id` | `bookings.id` |
| `attendee_name` | `users.name` |
| `event_id` | `events.id` |
| `event_title` | `events.title` |
| `tickets_booked` | `bookings.tickets_booked` |
| `total_price` | `bookings.total_price` |
| `status` | `bookings.status` |

### কেন দুইটি JOIN লাগবে?

`bookings` table-এ attendee-এর ID আছে, নাম নেই। তাই user-এর নাম পেতে `users` table join করতে হবে। একইভাবে booking-এর event ID থেকে event title পেতে `events` table join করতে হবে।

Relationship:

```text
bookings.attendee_id = users.id
bookings.event_id    = events.id
```

প্রতিটি booking-এর জন্য user এবং event অবশ্যই থাকতে হবে—এ কারণে `INNER JOIN` ব্যবহার উপযুক্ত।

### Query লেখার চিন্তার ধাপ

1. `FROM bookings b` দিয়ে শুরু করুন, কারণ report-এর প্রতিটি row একটি booking।
2. `INNER JOIN users u ON b.attendee_id = u.id` যোগ করুন।
3. `INNER JOIN events e ON b.event_id = e.id` যোগ করুন।
4. প্রয়োজনীয় সাতটি column `SELECT` করুন।
5. `b.id`-কে `booking_id` নামে alias দিন; `u.name`-কে `attendee_name`; `e.id`-কে `event_id`; `e.title`-কে `event_title` দিন।
6. `ORDER BY b.id ASC` দিন।

### Expected column names — হুবহু লিখবেন

```text
booking_id, attendee_name, event_id, event_title,
tickets_booked, total_price, status
```

### Common mistake

- `WHERE status = 'confirmed'` দেওয়া যাবে না, কারণ cancelled booking-ও দেখাতে হবে।
- `INNER JOIN` বাদ দিয়ে শুধু booking table থেকে name/title পাওয়া যাবে না।
- Output-এ `id` বা `name` নামে column রাখবেন না; required alias ব্যবহার করুন।
- `ORDER BY attendee_name` নয়; booking ID ascending হতে হবে।

---

## Query 2 — Events with No Booking History

**নম্বর: ৪**  
**Concept: `NOT EXISTS`**

### প্রশ্নটি কী চায়?

যেসব event-এর জন্য bookings table-এ কোনো booking row নেই, শুধু সেগুলো বের করতে হবে।

এখানে প্রশ্নটি “যেসব event-এ এখন কোনো confirmed booking নেই” তা নয়। প্রশ্নটি হলো “যেসব event কখনো booking পায়নি”।

তাই কোনো event-এর সব booking cancelled হলেও সেটি **no booking history** নয়। কারণ booking table-এ তার record আছে।

### `NOT EXISTS` কী করে?

`EXISTS` subquery-তে অন্তত একটি matching row থাকলে true দেয়। `NOT EXISTS` তার উল্টো—একটিও matching row না থাকলে true দেয়।

এটি correlated subquery: inner query বাইরের query-এর current event ID ব্যবহার করে।

ধারণাগতভাবে:

```sql
SELECT ...
FROM events e
WHERE NOT EXISTS (
    SELECT 1
    FROM bookings b
    WHERE b.event_id = e.id
);
```

এটি সম্পূর্ণ submission query হিসেবে নয়, structure বোঝার জন্য দেওয়া হয়েছে। এখন নিজে required তিনটি output column ও ordering যুক্ত করুন।

### কেন `SELECT 1` লেখা হয়?

`EXISTS` শুধু matching row আছে কি না দেখে; subquery-র actual output value দরকার হয় না। তাই convention হিসেবে `SELECT 1` লেখা হয়। `SELECT *` লিখলেও EXISTS-এর logic বদলাবে না, কিন্তু `SELECT 1` বেশি পরিষ্কার।

### Query লেখার ধাপ

1. `events` থেকে শুরু করুন—কারণ সব event পরীক্ষা করতে হবে।
2. প্রতিটি event-এর ID দিয়ে `bookings`-এ matching row খুঁজুন।
3. `NOT EXISTS` দিয়ে এমন event রাখুন যার matching booking নেই।
4. `e.id`, `e.title`, `e.category` select করুন।
5. `ORDER BY e.id ASC` দিন।

### Expected column names

```text
event_id, title, category
```

`events.id`-কে `event_id` alias দিতে ভুলবেন না।

### Common mistake

এভাবে লিখলে ভুল ফল আসবে:

```sql
WHERE NOT EXISTS (
    SELECT 1
    FROM bookings b
    WHERE b.event_id = e.id
      AND b.status = 'confirmed'
)
```

কারণ এখানে cancelled booking-গুলো উপেক্ষা করা হচ্ছে। ফলে শুধু cancelled booking থাকা event-ও ভুল করে “booking history নেই” বলে দেখাবে। এই task-এ subquery-তে status filter দেবেন না।

---

## Query 3 — Available Tech Events

**নম্বর: ৩**  
**Concept: `WHERE`, `AND`, `ORDER BY` এবং date-time comparison**

### প্রশ্নটি কী চায়?

এমন event দেখাতে হবে যেগুলো সব শর্ত পূরণ করে:

1. Category হলো tech।
2. অন্তত একটি seat available আছে।
3. Event start হবে ১ ফেব্রুয়ারি ২০২৭, সকাল ৯টা Dhaka time বা তার পরে।

Cutoff fixed; query অন্য দিনে run করলেও এই তারিখই ব্যবহার করতে হবে।

### শর্তগুলো আলাদা করে বুঝুন

**শর্ত ১ — Tech category**  
আপনার data-তে category value `Tech` না `tech`—সেটি আগে বুঝুন। Consistent lowercase convention রাখলে `category = 'tech'` সহজ। Sample data-তে uppercase/lowercase মিশ্র থাকলে case-insensitive comparison ব্যবহার করা যায়, তবে প্রত্যাশিত data convention মেনে চলুন।

**শর্ত ২ — Available seat আছে**  
`available_seats > 0` হলে অন্তত একটি seat খালি আছে। `= 0` হলে event sold out, তাই বাদ যাবে।

**শর্ত ৩ — Fixed date-time cutoff**  
সকাল ৯টা Dhaka time-এ `+06` offset উল্লেখ আছে। PostgreSQL-এ এটি `TIMESTAMPTZ` literal হিসেবে লিখতে পারেন:

```sql
TIMESTAMPTZ '2027-02-01 09:00:00+06'
```

এখানে `>=` লাগবে, কারণ ঠিক ১ ফেব্রুয়ারি ২০২৭ সকাল ৯টায় শুরু হওয়া event-ও অন্তর্ভুক্ত।

### সব condition কীভাবে যুক্ত হবে?

সব শর্ত একসঙ্গে সত্য হতে হবে, তাই `AND` ব্যবহার করবেন:

```sql
WHERE condition_1
  AND condition_2
  AND condition_3
```

### Sort কীভাবে হবে?

প্রথমে event start time ascending; একই start time হলে event ID ascending। অর্থাৎ:

```sql
ORDER BY e.event_date ASC, e.id ASC
```

### Query লেখার ধাপ

1. `FROM events e` ব্যবহার করুন; অন্য table প্রয়োজন নেই।
2. `SELECT`-এ চারটি required column রাখুন।
3. `e.id`-কে `event_id` alias দিন।
4. `WHERE`-এ category condition দিন।
5. `AND` দিয়ে `available_seats > 0` দিন।
6. আরেকটি `AND` দিয়ে event timestamp fixed cutoff-এর সমান বা পরে কি না পরীক্ষা করুন।
7. `ORDER BY`-এ প্রথমে event date/time, পরে ID ascending দিন।

### Expected column names

```text
event_id, title, available_seats, price
```

### Common mistake

- `CURRENT_DATE` বা `NOW()` ব্যবহার করবেন না। Assignment fixed cutoff দিয়েছে।
- শুধু `DATE` comparison করবেন না; time 09:00-ও গুরুত্বপূর্ণ।
- `>` দিলে ঠিক 09:00:00-তে শুরু হওয়া event বাদ পড়বে; assignment অনুযায়ী `>=` দরকার।
- শুধু `ORDER BY event_date` দিলে একই সময়ের event-গুলোর order নির্দিষ্ট থাকে না; দ্বিতীয় sort key হিসেবে ID লাগবে।
- `available_seats >= 0` ভুল; sold-out event-ও তখন ঢুকে যাবে। `> 0` লাগবে।

---

## Query 4 — Ticket Sales and Revenue

**নম্বর: ৬**  
**Concept: `WHERE`, `GROUP BY`, `HAVING`, `COUNT()`, `SUM()`**

চারটি query-এর মধ্যে এটি সবচেয়ে বেশি concept একসঙ্গে ব্যবহার করে। ধীরে ধীরে বুঝুন।

### প্রশ্নটি কী চায়?

প্রতিটি event-এর জন্য report করতে হবে:

- Event ID
- Event title
- Confirmed booking-এর সংখ্যা
- Confirmed booking-এ মোট বিক্রি হওয়া ticket-এর সংখ্যা
- Confirmed booking থেকে revenue

তবে শুধু সেই event দেখাবেন যার **confirmed booking সংখ্যা ২-এর বেশি**। Revenue বেশি থেকে কম হবে। Revenue সমান হলে ছোট event ID আগে থাকবে। একই title-এর আলাদা event-কে আলাদা row হিসেবে দেখাতে হবে।

### প্রথমে তিনটি metric বুঝুন

ধরুন Event ID 10-এর confirmed booking তিনটি:

| booking_id | tickets_booked | total_price | status |
|---:|---:|---:|---|
| 1 | 2 | 500.00 | confirmed |
| 2 | 1 | 250.00 | confirmed |
| 3 | 4 | 1000.00 | confirmed |
| 4 | 2 | 500.00 | cancelled |

এই event-এর জন্য:

- `confirmed_bookings = 3` — confirmed row-এর সংখ্যা।
- `tickets_sold = 2 + 1 + 4 = 7` — confirmed booking-গুলোর ticket quantity যোগফল।
- `revenue = 500 + 250 + 1000 = 1750.00` — confirmed booking-এর saved total price যোগফল।

Cancelled row-এর 2 ticket এবং 500 টাকা কোনোটিই sales/revenue-তে যুক্ত হবে না।

### `COUNT()` কী করবে?

`COUNT(*)` group-এর row সংখ্যা গণনা করবে। যেহেতু `WHERE status = 'confirmed'` দিয়ে confirmed booking-ই আগে রাখা হবে, তাই `COUNT(*)` হবে confirmed booking-এর সংখ্যা।

### `SUM()` কী করবে?

- `SUM(b.tickets_booked)` → মোট ticket sold
- `SUM(b.total_price)` → confirmed revenue

Revenue-এর জন্য `SUM(event.price * tickets_booked)` ব্যবহার না করে `SUM(b.total_price)` ব্যবহার করার কারণ হলো পুরোনো booking-এর original price সংরক্ষণ করা হয়েছে।

### `WHERE` বনাম `HAVING` এখানে কীভাবে কাজ করবে?

- `WHERE b.status = 'confirmed'`: grouping-এর আগে cancelled booking বাদ দেবে।
- `HAVING COUNT(*) > 2`: group তৈরি হওয়ার পরে যেসব event-এর confirmed booking count ২-এর বেশি, শুধু সেগুলো রাখবে।

`WHERE` row filter করে। `HAVING` group filter করে।

### কেন `GROUP BY`?

প্রতিটি event-এর অনেক booking থাকতে পারে। কিন্তু report-এ প্রতি event-এর জন্য একটি row চাই। তাই `event_id` ও `title` ধরে booking row-গুলোকে group করতে হবে।

একই title-এর event আলাদা রাখতে `event_id` অবশ্যই group key হিসেবে রাখবেন। শুধু title দিয়ে group করলে একই নামের দুইটি event একত্র হয়ে যেতে পারে।

### Query লেখার logical plan

```text
1. events এবং bookings join করুন
2. WHERE দিয়ে শুধু confirmed booking রাখুন
3. event ID ও title অনুযায়ী GROUP BY করুন
4. COUNT এবং SUM দিয়ে aggregate বের করুন
5. HAVING দিয়ে confirmed booking count > 2 নিশ্চিত করুন
6. revenue DESC, event ID ASC অনুযায়ী ORDER BY করুন
```

### SQL structure hint

```sql
SELECT
    -- event id alias
    -- event title
    -- COUNT(*) AS confirmed_bookings
    -- SUM(tickets_booked) AS tickets_sold
    -- SUM(total_price) AS revenue
FROM events e
INNER JOIN bookings b
    ON ...
WHERE ...
GROUP BY ...
HAVING ...
ORDER BY ...;
```

এখন প্রতিটি `...` নিজে পূরণ করুন।

### Expected column names

```text
event_id, title, confirmed_bookings, tickets_sold, revenue
```

### Common mistake

- `HAVING status = 'confirmed'` দিয়ে কাজটি না করে `WHERE`-এ confirmed filter দিন।
- `COUNT(*) > 2`-কে `WHERE`-এ লেখা যাবে না, কারণ count grouping-এর পরে তৈরি হয়। এটি `HAVING`-এ যাবে।
- `SUM(price)` করলে শুধু event-এর প্রতি ticket price যোগ হবে; ticket quantity প্রতিফলিত হবে না।
- `SUM(price * tickets_booked)` করলে price update হওয়ার পর historical revenue ভুল হতে পারে। `total_price` snapshot ব্যবহার করুন।
- শুধু `GROUP BY title` করলে একই title-এর আলাদা event এক group হয়ে যেতে পারে। Event ID-সহ group করুন।
- `ORDER BY revenue ASC` দিলে কম revenue আগে আসবে। এখানে `DESC` লাগবে।
- Tie হলে `event_id ASC` দ্বিতীয় sort key হতে হবে।

---

## 8.5 SQL-এর Logical Processing Order

Query লেখার সময় আপনি `SELECT` আগে লিখলেও SQL-এর logical processing-এ সাধারণভাবে clause-গুলোর কাজের ক্রম এমন:

```text
FROM / JOIN
    ↓
WHERE
    ↓
GROUP BY
    ↓
HAVING
    ↓
SELECT
    ↓
ORDER BY
```

এটি Query 4 বুঝতে বিশেষভাবে সাহায্য করবে। আগে table join হয়, তারপর `WHERE` row filter করে, তারপর group তৈরি হয়, তারপর `HAVING` group filter করে, এরপর output column তৈরি ও sort হয়।

## 8.6 `queries.sql` ফাইল সাজানোর পরামর্শ

প্রতিটি query-এর আগে comment দিয়ে task number লিখুন:

```sql
-- Query 1: Booking History

-- আপনার Query 1 এখানে


-- Query 2: Events with No Booking History

-- আপনার Query 2 এখানে


-- Query 3: Available Tech Events

-- আপনার Query 3 এখানে


-- Query 4: Ticket Sales and Revenue

-- আপনার Query 4 এখানে
```

এক ফাইলে চারটি query রাখুন। প্রতিটি query আলাদাভাবে run করে output যাচাই করুন।

---

# 9. Part 3 — Viva Preparation

**নম্বর: ১৮ | মোট নম্বরের ৩০%**

চারটি প্রশ্নের উত্তর ভিডিওতে দিতে হবে। প্রতিটি উত্তরের সময় **২ থেকে ৪ মিনিট**। ২ মিনিটের কম বা ৪ মিনিটের বেশি হলে ওই প্রশ্নের জন্য শূন্য নম্বর হবে—তাই recording-এর আগে timer দিয়ে practice করবেন।

Assignment অনুযায়ী:

- Camera চালু থাকবে এবং পুরো উত্তরে মুখ দেখা যাবে।
- Screen share করা যাবে না।
- শান্ত ও আলোযুক্ত জায়গায় রেকর্ড করবেন।
- আগে test recording করে voice পরীক্ষা করবেন।
- Bangla বা English—যেকোনো ভাষায় বলা যাবে; English preferable বলা হয়েছে।
- প্রশ্নের উত্তর শুরু করার আগে question number বলবেন।
- এক ভিডিওতে চারটি উত্তর বা প্রতিটি প্রশ্নের জন্য আলাদা ভিডিও—দুইভাবেই করা যাবে।

## Viva 1 — Primary Key (৪ নম্বর)

**প্রশ্ন:** What is a primary key? What properties must it have, and why do they matter when identifying a row?

### কী কী বলতে হবে?

1. Primary key-এর সংজ্ঞা: table-এর প্রতিটি row-কে uniquely identify করে।
2. Duplicate হতে পারবে না—প্রতিটি row আলাদা হবে।
3. NULL হতে পারবে না—প্রতিটি row-এর পরিচয় থাকতে হবে।
4. একটি table-এ একটি primary key constraint থাকে; সেটি single-column অথবা composite হতে পারে।
5. কেন দরকার: নির্দিষ্ট row খুঁজে পাওয়া, update/delete করা, এবং অন্য table থেকে FK দিয়ে reference করা।
6. EventHive-এর উদাহরণ: `users.id`, `events.id`, `bookings.id`।

### মনে রাখার মতো উত্তর কাঠামো

- প্রথম ২০–৩০ সেকেন্ড: Primary key কী।
- পরের ৪০–৬০ সেকেন্ড: Unique ও NOT NULL property ব্যাখ্যা।
- পরের ৩০–৫০ সেকেন্ড: কেন row identify করতে দরকার।
- শেষ ২০–৩০ সেকেন্ড: EventHive-এর table থেকে উদাহরণ।

### English key terms

`uniquely identifies a row`, `unique`, `cannot be NULL`, `referenced by a foreign key`, `reliable identification`.

## Viva 2 — Foreign Key (৪ নম্বর)

**প্রশ্ন:** What is a foreign key? How does it help maintain valid relationships between tables?

### কী কী বলতে হবে?

1. Foreign key হলো একটি table-এর column/column set, যা অন্য table-এর primary key বা unique key reference করে।
2. এটি referential integrity বজায় রাখে।
3. এমন ID insert করা যাবে না যা parent table-এ নেই।
4. EventHive উদাহরণ:
   - `events.organizer_id` → `users.id`
   - `bookings.attendee_id` → `users.id`
   - `bookings.event_id` → `events.id`
5. এটি ভুল বা orphan relationship আটকায়।
6. Foreign key একা সব business rule নিশ্চিত করে না—যেমন organizer role যাচাই বা seat সংখ্যা update।

### ছোট উদাহরণ

ধরুন `users` table-এ ID 10 নেই। তাহলে `bookings.attendee_id = 10` insert করলে foreign key violation হবে। কারণ booking এমন user-এর হতে পারে না যার record নেই।

### English key terms

`references`, `referential integrity`, `parent table`, `child table`, `orphan record`, `valid relationship`.

## Viva 3 — Filtering: WHERE বনাম HAVING (৫ নম্বর)

**প্রশ্ন:** How do WHERE and HAVING differ? Explain what each clause filters and when it applies in a grouped query.

### মূল পার্থক্য

| বিষয় | WHERE | HAVING |
|---|---|---|
| কী filter করে? | Individual rows | Grouped/aggregate result |
| কখন কাজ করে? | `GROUP BY`-এর আগে | `GROUP BY`-এর পরে |
| Aggregate function condition? | সাধারণভাবে aggregate result সরাসরি filter করার জন্য নয় | `COUNT()`, `SUM()` ইত্যাদির result filter করতে পারে |
| EventHive example | `status = 'confirmed'` | `COUNT(*) > 2` |

### EventHive-এর Query 4 দিয়ে বোঝান

প্রথমে `WHERE status = 'confirmed'` ব্যবহার করে cancelled booking বাদ দেওয়া হয়। এরপর event অনুযায়ী booking group করা হয়। তারপর `HAVING COUNT(*) > 2` দিয়ে যেসব event-এর confirmed booking তিনটি বা তার বেশি, সেগুলো রাখা হয়।

এটাই মূল কথা: WHERE row filter করে; HAVING group filter করে।

### English key terms

`filters individual rows`, `before grouping`, `filters groups`, `after GROUP BY`, `aggregate functions`, `COUNT` and `SUM`.

## Viva 4 — Joins: INNER JOIN বনাম LEFT JOIN (৫ নম্বর)

**প্রশ্ন:** How do INNER JOIN and LEFT JOIN differ? Explain what each returns when a row in the left table has no match in the right table.

### INNER JOIN

দুই table-এ join condition অনুযায়ী matching row থাকলেই result-এ আসে। Left table-এর কোনো row-এর right table-এ match না থাকলে সেটি result-এ আসবে না।

### LEFT JOIN

Left table-এর সব row result-এ থাকবে। Right table-এ match পাওয়া গেলে তার column value আসবে; match না থাকলে right table-এর column-গুলো `NULL` হবে।

### সহজ উদাহরণ

ধরুন সব event দেখতে চান, এমন event-ও দেখতে চান যেগুলোতে এখনো কোনো booking নেই:

- `events` হবে left table।
- `bookings` হবে right table।
- `LEFT JOIN` দিলে booking না থাকা event-ও থাকবে; booking-related field `NULL` হবে।
- `INNER JOIN` দিলে booking নেই এমন event বাদ পড়ে যাবে।

### EventHive-এর Query 1-এর সঙ্গে সম্পর্ক

Query 1-এ প্রতিটি booking-এর জন্য user এবং event record থাকা বাধ্যতামূলক—তাই `INNER JOIN` উপযুক্ত। কিন্তু সব event দেখাতে চাইলে, booking থাকুক বা না থাকুক, `LEFT JOIN` বেশি উপযুক্ত।

### English key terms

`matching rows`, `all rows from the left table`, `unmatched rows`, `NULL values`, `join condition`.

## Viva practice করার কৌশল

- প্রতিটি প্রশ্নের উত্তর bullet মুখস্থ না করে নিজের ভাষায় ব্যাখ্যা করুন।
- সংজ্ঞা বলার পরে EventHive থেকে একটি উদাহরণ দিন।
- ২ মিনিটের নিচে যেন না হয়—ধীরে, স্পষ্টভাবে কথা বলুন।
- ৪ মিনিট অতিক্রম করবেন না।
- প্রতিটি উত্তরের শুরুতে বলুন: `Question 1 — Primary Key` ইত্যাদি।
- English-এ বললে ছোট, পরিচিত sentence ব্যবহার করুন; জটিল শব্দ জোর করে ব্যবহার করার দরকার নেই।

---

# 10. কাজ করার সঠিক Step-by-Step Workflow

এভাবে কাজ করলে একসঙ্গে সবকিছু নিয়ে বিভ্রান্ত হবেন না।

## Step 1 — Requirement mark করুন

Assignment থেকে সব field ও rule আলাদা করে লিখুন। কোনটি column, কোনটি relationship, কোনটি validation, কোনটি query requirement—এভাবে ভাগ করুন।

## Step 2 — ERD আঁকুন

প্রথমে তিনটি table, তারপর PK/FK, তারপর cardinality। সবশেষে unique/default/check/timestamp note যুক্ত করুন। ERD পরিষ্কার না হওয়া পর্যন্ত SQL শুরু করবেন না।

## Step 3 — নতুন PostgreSQL database তৈরি করুন

যেমন `eventhive_db` নামে fresh database তৈরি করুন। Assignment fresh database বলেছে, তাই পুরোনো unrelated practice table-এর ওপর কাজ করবেন না।

## Step 4 — Table তৈরির order ঠিক করুন

Foreign key dependency অনুযায়ী:

1. আগে `users`
2. এরপর `events`, কারণ `organizer_id` users-কে reference করে
3. শেষে `bookings`, কারণ এটি users ও events—দুই table-কে reference করে

এই dependency না বুঝে উল্টো order-এ table বানালে foreign key add করতে সমস্যা হতে পারে।

## Step 5 — Constraint দিন

প্রতিটি table create করার সময় PK, FK, NOT NULL, UNIQUE, DEFAULT ও CHECK যুক্ত করুন। পরে `ALTER TABLE` দিয়েও করা যায়, কিন্তু design পরিষ্কার থাকলে `CREATE TABLE`-এর সময়ই constraint দেওয়া সুবিধাজনক।

## Step 6 — Timestamp trigger তৈরি করুন

প্রথমে common trigger function; তারপর users, events, bookings—প্রতিটি table-এ update trigger। Insert-এর সময় `DEFAULT` কাজ করছে কি না এবং update-এর পর `updated_at` বদলাচ্ছে কি না পরীক্ষা করুন।

## Step 7 — Business logic যাচাই করুন

বিশেষভাবে পরীক্ষা করুন:

- নতুন event-এর `available_seats = total_seats` হচ্ছে কি না।
- যত seat আছে তার বেশি booking reject হচ্ছে কি না।
- confirmed booking-এ seat কমছে কি না।
- cancellation-এ seat ফেরত আসছে কি না।
- একই booking দুইবার cancel করলে seat double restore হচ্ছে কি না।
- cancelled booking history-তে থাকছে কি না।
- booking-এর original total price পরবর্তী event price পরিবর্তনেও অপরিবর্তিত থাকছে কি না।
- organizer নিজের event-এ booking করতে পারছে না, কিন্তু অন্যের event-এ পারছে কি না।

## Step 8 — Sample data insert করুন

Assignment-এর official sample data ব্যবহার করুন। Parent table আগে insert করবেন:

1. users
2. events
3. bookings

Foreign key-এর কারণে event insert-এর আগে organizer user থাকতে হবে। Booking insert-এর আগে সংশ্লিষ্ট user ও event থাকতে হবে।

Event insert করার সময় শুরুতে `available_seats`-এ `total_seats`-এর সমান value দিন, যদি trigger দিয়ে automatic না করেন।

## Step 9 — চারটি query আলাদা করে লিখুন

প্রতিটি query-র আগে output column name-এর তালিকা লিখে নিন। তারপর source table, join/subquery, filter, grouping এবং ordering ঠিক করুন। একসঙ্গে চারটি query না লিখে একেকটি query run ও verify করুন।

## Step 10 — Expected result মিলিয়ে দেখুন

Assignment-এর sample data এবং expected results দিয়ে যাচাই করুন:

- Column name exact কি না
- Column order exact কি না
- Row order exact কি না
- Cancelled booking ঠিকভাবে অন্তর্ভুক্ত/বাদ পড়ছে কি না
- Same title-এর আলাদা event পৃথক আছে কি না
- Date-time cutoff সঠিক কি না
- Revenue booking snapshot থেকে আসছে কি না

**নোট:** এখানে পাঠানো assignment text-এ “Sample data and expected results” শিরোনাম আছে, কিন্তু sample rows বা expected output table যুক্ত নেই। আপনার Programming Hero-এর মূল assignment page/attachment-এ সেগুলো থাকলে সেখানকার data ও output দিয়ে অবশ্যই final verification করবেন।

## Step 11 — Submission files গুছিয়ে রাখুন

প্রস্তাবিত folder structure:

```text
B8A3-EventHive/
│
├── README.md              # চাইলে নিজের project overview ও design note
├── schema.sql             # CREATE TABLE, constraints, trigger/function
├── queries.sql            # Assignment-এর চারটি report query
├── erd/
│   └── eventhive-erd.png  # Export করা ERD image
└── viva-notes.md          # Viva-র নিজের practice notes (ঐচ্ছিক)
```

যদি Programming Hero নির্দিষ্ট submission format দিয়ে থাকে, সেটিই অনুসরণ করবেন। উপরের structure কেবল কাজ গুছিয়ে রাখার পরামর্শ।

---

# 11. Common Mistakes

1. **Organizer এবং attendee-কে আলাদা user table বানানো:** assignment-এ একই account table-এ `role` দিয়ে পার্থক্য করতে বলা হয়েছে।
2. **`organizer_id` ভুল table-এ রাখা:** এটি `events` table-এ থাকবে, কারণ প্রতিটি event-এর একজন organizer থাকে।
3. **`bookings` table-এ FK বাদ দেওয়া:** `attendee_id` এবং `event_id` দুটোই FK হবে।
4. **এক user-এর এক event-এ একাধিক booking বন্ধ করে দেওয়া:** `(event_id, attendee_id)` unique করবেন না।
5. **`available_seats`-এ negative value অনুমোদন:** `CHECK` দিয়ে 0 থেকে `total_seats` range নিশ্চিত করুন।
6. **নতুন event-এ available seat শূন্য রাখা:** শুরুতে সব seat available থাকতে হবে।
7. **Cancelled booking delete করা:** history রাখতে status update করতে হবে।
8. **Query 1-এ cancelled booking বাদ দেওয়া:** Query 1-এ status filter থাকবে না।
9. **Query 2-এ শুধু confirmed booking খোঁজা:** cancelled booking থাকলেও booking history আছে।
10. **Query 3-এ `NOW()` ব্যবহার:** cutoff fixed, তাই নির্দিষ্ট timestamp literal ব্যবহার করুন।
11. **Query 3-এ `available_seats >= 0`:** sold-out event বাদ দিতে `> 0` দরকার।
12. **Query 4-এ `WHERE COUNT(*) > 2`:** aggregate condition `HAVING`-এ হবে।
13. **Query 4-এ current event price দিয়ে historical revenue বের করা:** booking-এর `total_price` snapshot sum করতে হবে।
14. **একই title-এর event একত্র করা:** Query 4-এ event ID-ও `GROUP BY` করতে হবে।
15. **Expected alias ভুল করা:** output column name exact রাখতে হবে।
16. **`updated_at`-এ শুধু DEFAULT দেওয়া:** update-এর সময় refresh করতে trigger দরকার।
17. **Foreign key-কে সব business rule-এর সমাধান ভাবা:** FK reference validate করে; seat logic/role condition আলাদা।
18. **Query test না করা:** syntax error না থাকলেই expected output ঠিক—এমন নয়।

---

# 12. নিজের কাজ যাচাই করার Checklist

## ERD checklist

- [ ] `users`, `events`, `bookings`—তিনটি table আছে।
- [ ] প্রতিটি table-এর `id` PK হিসেবে চিহ্নিত।
- [ ] সব field-এর PostgreSQL data type লেখা আছে।
- [ ] `users.email` UNIQUE ও NOT NULL।
- [ ] Role default attendee এবং শুধু attendee/organizer valid।
- [ ] `events.organizer_id` হলো FK to `users.id`।
- [ ] `bookings.attendee_id` হলো FK to `users.id`।
- [ ] `bookings.event_id` হলো FK to `events.id`।
- [ ] Capacity, available seat, price ও ticket quantity-র valid rule দেখানো আছে।
- [ ] Booking status শুধু confirmed/cancelled এবং default confirmed।
- [ ] সব table-এ created_at ও updated_at আছে।
- [ ] তিনটি relationship-এর cardinality দুই প্রান্তে label করা।
- [ ] Bookings-এর মাধ্যমে User–Event M:N বোঝানো হয়েছে।
- [ ] Organizer relationship আলাদা দেখানো হয়েছে।
- [ ] Diagram পরিষ্কার ও readable।

## SQL Query checklist

- [ ] Query 1 তিনটি table-কে INNER JOIN করে।
- [ ] Query 1 confirmed ও cancelled—দুই status দেখায়।
- [ ] Query 1-এর ৭টি column name ও order exact।
- [ ] Query 2 `NOT EXISTS` ব্যবহার করে।
- [ ] Query 2 cancelled booking-সহ যেকোনো booking history গণ্য করে।
- [ ] Query 2-এর ৩টি column name ও order exact।
- [ ] Query 3 শুধু tech category এবং `available_seats > 0` রাখে।
- [ ] Query 3 fixed cutoff `2027-02-01 09:00:00+06` ব্যবহার করে।
- [ ] Query 3 event time ও event ID—দুইটি key দিয়ে ascending sort করে।
- [ ] Query 3-এর ৪টি column name ও order exact।
- [ ] Query 4 শুধু confirmed booking গণনা করে।
- [ ] Query 4 `COUNT`, `SUM`, `WHERE`, `GROUP BY`, `HAVING` ব্যবহার করে।
- [ ] Query 4 `HAVING COUNT(*) > 2` শর্ত প্রয়োগ করে।
- [ ] Query 4 `total_price` sum করে revenue বের করে।
- [ ] Query 4 event ID-সহ group করে।
- [ ] Query 4 revenue DESC ও event ID ASC sort করে।
- [ ] Query 4-এর ৫টি column name ও order exact।

## Viva checklist

- [ ] Primary key-এর definition, uniqueness, NOT NULL ও use case বলতে পারি।
- [ ] Foreign key ও referential integrity বলতে পারি।
- [ ] WHERE বনাম HAVING-এর পার্থক্য উদাহরণসহ বলতে পারি।
- [ ] INNER JOIN বনাম LEFT JOIN-এর unmatched row আচরণ বলতে পারি।
- [ ] প্রতিটি answer ২–৪ মিনিটের মধ্যে।
- [ ] Camera ও voice পরিষ্কার; screen share নেই।
- [ ] নিজের ভাষায় ব্যাখ্যা করতে পারি, শুধু মুখস্থ নয়।

---

# 13. শেষ কথা — কী শিখতে হবে

এই assignment-এর আসল শেখার জায়গা শুধু চারটি query লেখা নয়। একটি real-world booking system-এর data model কীভাবে তৈরি হয়, সেটি বোঝা।

আপনি যদি assignment নিজে করতে পারেন, তাহলে আপনার ধারণা আরও পরিষ্কার হবে:

- Entity কীভাবে table-এ রূপ নেয়।
- Relationship অনুযায়ী foreign key কোথায় বসে।
- Primary key ও foreign key data integrity কীভাবে বজায় রাখে।
- Business rule-এর কোন অংশ `CHECK`, `UNIQUE`, `DEFAULT` দিয়ে enforce করা যায়।
- কোন ক্ষেত্রে trigger বা transaction দরকার হয়।
- `INNER JOIN` দিয়ে related data কীভাবে একসঙ্গে আনা হয়।
- `NOT EXISTS` দিয়ে absence বা “কোনো matching record নেই” কীভাবে খুঁজে বের করা হয়।
- `WHERE` ও `HAVING`-এর কাজের পার্থক্য।
- Aggregate function দিয়ে real report তৈরি করা।
- Historical financial data কেন snapshot হিসেবে সংরক্ষণ করতে হয়।

**নিজের জন্য লক্ষ্য রাখুন:** ERD দেখে যেন আপনি table তৈরি করতে পারেন, table দেখে যেন relationship ব্যাখ্যা করতে পারেন, এবং query দেখে যেন প্রতিটি clause কেন ব্যবহার করা হয়েছে তা বলতে পারেন। তাহলেই এই assignment থেকে প্রকৃত database-engineering skill তৈরি হবে।

---

**Document:** B8A3 EventHive — Bangla Learning Guide  
**Technology:** PostgreSQL  
**Scope:** Database design, SQL reporting, and viva preparation
