# PostgreSQL Database Engineering Assignment

## Project: WorkSpace — Multi-Tenant SaaS Project Management Database

> **Level:** Beginner → Intermediate (with Advanced Challenges)  
> **Focus:** PostgreSQL, SQL, Database Design, Data Integrity, Relationships, Transactions, Indexing এবং SaaS Database Thinking  
> **কাজের ধরন:** বাস্তব Project Brief + Milestones + Requirements + Testing + Evaluation

---

## 1. Assignment Overview

তুমি একটি ছোট SaaS Product-এর Database Engineer হিসেবে কাজ করবে। তোমার কাজ হলো **WorkSpace** নামে একটি Project Management SaaS-এর Database Design ও Implementation করা।

WorkSpace-এ বিভিন্ন Company বা Team নিজেদের Workspace তৈরি করতে পারবে। একটি Workspace-এর মধ্যে একাধিক Member, Project এবং Task থাকবে। Member-দের Role অনুযায়ী Permission থাকবে। Task-এ Comment ও Label যুক্ত করা যাবে।

এটি শুধু `CREATE TABLE` অনুশীলনের Project নয়। তোমাকে এমনভাবে Database Design করতে হবে, যেন:

- Data ভুল বা অসামঞ্জস্যপূর্ণ অবস্থায় সংরক্ষিত না হয়।
- একই Email বা Workspace-এর Duplicate Membership তৈরি না হয়।
- Table-গুলোর মধ্যে সঠিক Relationship থাকে।
- একটি Workspace-এর Data অন্য Workspace-এর Data-এর সঙ্গে ভুলভাবে মিশে না যায়।
- একাধিক SQL Operation একসঙ্গে সফল বা ব্যর্থ করা যায়।
- বড় Data হলে Query Performance কীভাবে উন্নত করা যায়, তা ব্যাখ্যা করতে পারো।
- ভবিষ্যতে Subscription, Billing, Audit Log এবং API যুক্ত করার সুযোগ থাকে।

**তোমার লক্ষ্য:** শুধু Query লিখতে পারা নয়; কেন একটি Schema এভাবে Design করা হলো, কোথায় Constraint দরকার, কোন Relationship কেন তৈরি হলো এবং Data Integrity কীভাবে রক্ষা হচ্ছে—সেগুলো যুক্তিসহ ব্যাখ্যা করতে শেখা।

---

## 2. Business Requirements — Product কীভাবে কাজ করবে?

নিচের Business Rules ভালোভাবে পড়ো। Database Design করার সময় এগুলোই হবে তোমার মূল Requirement।

### 2.1 User ও Workspace

1. একজন User একটি Account তৈরি করতে পারবে।
2. একটি User একাধিক Workspace-এর Member হতে পারবে।
3. একটি Workspace-এ একাধিক User থাকতে পারবে।
4. Workspace তৈরি করা User সেই Workspace-এর প্রথম `owner` হবে।
5. একই User একই Workspace-এ একবারের বেশি Member হতে পারবে না।
6. User-এর Email Unique হতে হবে।
7. User-এর Password কখনো Plain Text হিসেবে সংরক্ষণ করা যাবে না; ভবিষ্যতে শুধু `password_hash` রাখা হবে।

### 2.2 Workspace Membership ও Roles

প্রতিটি Workspace-এ Member-এর Role থাকবে:

- `owner` — Workspace-এর সর্বোচ্চ নিয়ন্ত্রণ।
- `admin` — Member ও Project পরিচালনা করতে পারবে।
- `member` — অনুমোদিত Project ও Task নিয়ে কাজ করতে পারবে।

গুরুত্বপূর্ণ: একজন User এক Workspace-এ `admin`, অন্য Workspace-এ `member` হতে পারে। তাই Role-কে শুধু `users` Table-এ রাখবে না। Role কোন Workspace-এ প্রযোজ্য, সেটি Membership-এর সঙ্গে সম্পর্কিত।

### 2.3 Projects

1. একটি Workspace-এ একাধিক Project থাকবে।
2. প্রতিটি Project অবশ্যই একটি Workspace-এর অন্তর্ভুক্ত হবে।
3. একই Workspace-এর মধ্যে Project Slug Duplicate হতে পারবে না।
4. Project তৈরি করার সময় Creator User সংরক্ষণ করতে হবে।
5. Project-এর Status থাকবে: `active`, `archived`।

### 2.4 Tasks

1. একটি Project-এর অধীনে একাধিক Task থাকবে।
2. প্রতিটি Task-এর Title থাকতে হবে।
3. Task-এর Status হবে: `todo`, `in_progress`, `done`।
4. Task-এর Priority হবে: `low`, `medium`, `high`, `urgent`।
5. Task-এর Due Date ঐচ্ছিক হতে পারে।
6. Task-এর Creator সংরক্ষণ করতে হবে।
7. Task একজন User-কে Assign করা যেতে পারে; Assign না করলেও চলবে।
8. Task-এর `created_at` এবং `updated_at` রাখতে হবে।

### 2.5 Comments ও Labels

1. একটি Task-এ একাধিক Comment থাকতে পারবে।
2. প্রতিটি Comment-এর Author এবং Body থাকতে হবে।
3. একটি Workspace-এ একাধিক Label তৈরি করা যাবে।
4. একটি Task-এ একাধিক Label থাকতে পারবে।
5. একই Label একই Task-এ একবারের বেশি যুক্ত করা যাবে না।
6. একটি Label একাধিক Task-এ ব্যবহার করা যাবে।

---

## 3. Required Database Entities

তোমাকে নিচের ৮টি Entity/Table নিয়ে কাজ করতে হবে। Table-এর নাম `snake_case`-এ রাখবে।

| Table | দায়িত্ব |
|---|---|
| `users` | Global User Account |
| `workspaces` | Company / Team Workspace |
| `workspace_members` | User ও Workspace-এর Membership এবং Role |
| `projects` | Workspace-এর Project |
| `tasks` | Project-এর Task |
| `comments` | Task-এর Comment |
| `labels` | Workspace-এর Label |
| `task_labels` | Task ও Label-এর Junction Table |

এখানে ৮টি Table দেওয়া হয়েছে। `workspace_members` এবং `task_labels` বিশেষভাবে গুরুত্বপূর্ণ, কারণ এগুলো Many-to-Many Relationship বাস্তবায়ন করবে।

### 3.1 Suggested Columns (নিজে Schema Design করবে)

এগুলো Requirement, সম্পূর্ণ SQL Solution নয়। Data Type, NULLability, Constraint এবং Key নিজে নির্ধারণ করবে।

#### `users`

- `id`
- `full_name`
- `email`
- `password_hash`
- `created_at`
- `updated_at`

#### `workspaces`

- `id`
- `name`
- `slug`
- `created_by` — Workspace তৈরি করা User
- `created_at`
- `updated_at`

#### `workspace_members`

- `workspace_id`
- `user_id`
- `role`
- `joined_at`
- `membership_status` — যেমন `active`, `invited`, `suspended`

**Design challenge:** এখানে Composite Primary Key (`workspace_id`, `user_id`) ব্যবহার করা যায় কি না, ভেবে সিদ্ধান্ত নাও। কেন সেটি উপযুক্ত, README-তে ব্যাখ্যা করবে।

#### `projects`

- `id`
- `workspace_id`
- `name`
- `slug`
- `description`
- `status`
- `created_by`
- `created_at`
- `updated_at`

#### `tasks`

- `id`
- `project_id`
- `title`
- `description`
- `status`
- `priority`
- `assigned_to` — Optional User
- `created_by`
- `due_date`
- `created_at`
- `updated_at`

#### `comments`

- `id`
- `task_id`
- `author_id`
- `body`
- `created_at`

#### `labels`

- `id`
- `workspace_id`
- `name`
- `color` — যেমন Hex Color Code
- `created_at`

#### `task_labels`

- `task_id`
- `label_id`
- `created_at`

---

## 4. Relationship Requirements

প্রথমে কাগজে অথবা কোনো ERD Tool-এ Relationship আঁকবে। সরাসরি SQL লেখা শুরু করবে না।

| Relationship | Type | কীভাবে বুঝবে |
|---|---|---|
| Users ↔ Workspaces | Many-to-Many | Membership Table দিয়ে |
| Workspaces → Projects | One-to-Many | একটি Workspace-এ বহু Project |
| Projects → Tasks | One-to-Many | একটি Project-এ বহু Task |
| Tasks → Comments | One-to-Many | একটি Task-এ বহু Comment |
| Workspaces → Labels | One-to-Many | একটি Workspace-এ বহু Label |
| Tasks ↔ Labels | Many-to-Many | `task_labels` দিয়ে |

### ERD-তে যা অবশ্যই দেখাবে

- প্রতিটি Table-এর নাম ও গুরুত্বপূর্ণ Column।
- Primary Key এবং Foreign Key।
- One-to-One / One-to-Many / Many-to-Many Cardinality যেখানে প্রযোজ্য।
- Junction Table।
- কোন Relationship Optional এবং কোনটি Required।
- প্রতিটি Foreign Key কোন Table ও Column-কে Reference করে।

**Deliverable:** `docs/erd.png` অথবা `docs/erd.pdf`। ERD-এর সঙ্গে ১–২ অনুচ্ছেদে Design Decision ব্যাখ্যা করবে।

---

## 5. Milestone 1 — Database Setup ও SQL Environment

### Tasks

1. PostgreSQL Server Install বা Configure করো।
2. `workspace_saas_db` নামে একটি Database তৈরি করো।
3. pgAdmin অথবা `psql` দিয়ে Database-এ Connect করো।
4. PostgreSQL Version বের করো।
5. Database-এর Table List ও Table Structure দেখার Command অনুশীলন করো।

### Practice Commands

```sql
SELECT version();

SELECT current_database();

SELECT current_user;
```

`psql` ব্যবহার করলে এগুলোও অনুশীলন করো:

```text
\l       -- Database list
\c ...   -- একটি Database-এ connect
\dt      -- Table list
\d users -- Table structure
```

### Milestone 1 Acceptance Criteria

- Database তৈরি হয়েছে।
- Database-এ Connect করতে পারো।
- SQL Query কোথায় লিখবে এবং কীভাবে Execute করবে, তা জানো।
- প্রয়োজনীয় Command-এর Output Screenshot বা Notes রেখেছ।

---

## 6. Milestone 2 — ERD, Keys ও Normalization

### Tasks

1. সব Entity শনাক্ত করো।
2. প্রতিটি Table-এর Candidate Key চিহ্নিত করো।
3. Primary Key নির্বাচন করো।
4. Foreign Key Relationship নির্ধারণ করো।
5. Many-to-Many Relationship-এর জন্য Junction Table তৈরি করার কারণ ব্যাখ্যা করো।
6. Duplicate Data ও Update Anomaly কোথায় হতে পারে, উদাহরণ দাও।
7. Schema-কে অন্তত 1NF, 2NF এবং 3NF-এর দৃষ্টিতে যাচাই করো।

### তোমার Report-এ উত্তর দেবে

- User-এর Role কেন `users` Table-এ রাখছ না?
- `workspace_members` কেন আলাদা Table?
- `task_labels` না থাকলে কী সমস্যা হতো?
- একই Workspace-এর Project Slug Unique, কিন্তু সব Workspace জুড়ে Unique হওয়া প্রয়োজন কি না—কেন?
- `email`-এর Unique Constraint কোথায় দরকার?
- একটি Table-এ একাধিক Foreign Key থাকতে পারে কি?

### Milestone 2 Acceptance Criteria

- ERD সম্পূর্ণ।
- প্রতিটি Relationship-এর কারণ ব্যাখ্যা করা হয়েছে।
- Junction Table-এর প্রয়োজনীয়তা পরিষ্কার।
- Normalization-এর সিদ্ধান্ত উদাহরণসহ লেখা হয়েছে।

---

## 7. Milestone 3 — DDL: Tables, Data Types ও Constraints

এখন ERD অনুযায়ী Table তৈরি করবে। DDL বলতে Data Definition Language বোঝায়—যেমন `CREATE TABLE`, `ALTER TABLE`, `DROP TABLE`।

### Required Data Type Practice

প্রয়োজন অনুযায়ী ব্যবহার করবে:

- `INTEGER` / `BIGINT`
- `VARCHAR(n)` / `TEXT`
- `BOOLEAN`
- `DATE`
- `TIMESTAMPTZ`
- `NUMERIC(p,s)` — ভবিষ্যতের Subscription Price বা Payment Amount-এর জন্য
- `UUID` — Advanced Challenge-এ

### Required Constraints

তোমার Schema-তে যুক্তিসংগত জায়গায় এগুলো ব্যবহার করতে হবে:

- `PRIMARY KEY`
- `FOREIGN KEY`
- `NOT NULL`
- `UNIQUE`
- `CHECK`
- `DEFAULT`

### Minimum Constraint Rules

1. User-এর Name ও Email Required।
2. Email Duplicate হতে পারবে না।
3. Workspace-এর Name ও Slug Required।
4. একই Workspace-এর মধ্যে Project Slug Duplicate হতে পারবে না।
5. একই User একই Workspace-এ দুইবার Member হতে পারবে না।
6. Role নির্ধারিত Allowed Value-এর বাইরে হতে পারবে না।
7. Project Status নির্ধারিত Allowed Value-এর বাইরে হতে পারবে না।
8. Task Status ও Priority নির্ধারিত Allowed Value-এর মধ্যে থাকতে হবে।
9. Comment Body ফাঁকা রাখা যাবে না।
10. একই Task-এ একই Label দ্বিতীয়বার যুক্ত করা যাবে না।

### Example Pattern — Constraint কীভাবে লিখবে

```sql
CREATE TABLE example_items (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'active',
    quantity INTEGER NOT NULL DEFAULT 0,
    CONSTRAINT chk_quantity_non_negative CHECK (quantity >= 0),
    CONSTRAINT chk_status_allowed CHECK (status IN ('active', 'inactive'))
);
```

এটি শুধু Pattern। নিজের Project-এর Table-এ উপযুক্ত Constraint নিজে তৈরি করবে।

### Identity বনাম Serial

তুমি `SERIAL` সম্পর্কে শিখেছ। এই Assignment-এ নতুন Integer Primary Key-এর জন্য PostgreSQL-এর Identity Syntax ব্যবহার করার চেষ্টা করো:

```sql
id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY
```

`SERIAL` এখনো পরিচিত ও ব্যবহারযোগ্য, তবে Identity Column হলো SQL Standard-এর কাছাকাছি আধুনিক পদ্ধতি।

### Milestone 3 Acceptance Criteria

- সব Required Table তৈরি হয়েছে।
- প্রতিটি Table-এ Primary Key আছে।
- প্রয়োজনীয় Foreign Key ও Constraints আছে।
- Data Type নির্বাচনের কারণ লিখেছ।
- Invalid Data Insert করলে Database Error দিয়ে তা আটকাচ্ছে।

---

## 8. Milestone 4 — Seed Data ও Data Integrity Testing

Database তৈরি করলেই কাজ শেষ নয়। বাস্তবসম্মত Data দিয়ে Test করতে হবে।

### Minimum Seed Data

| Entity | Minimum Records |
|---|---:|
| Users | 8 |
| Workspaces | 2 |
| Workspace Members | 8 |
| Projects | 4 |
| Tasks | 20 |
| Comments | 10 |
| Labels | 5 |
| Task Labels | 10 |

Data এমনভাবে তৈরি করবে যেন:

- কমপক্ষে ২টি আলাদা Workspace থাকে।
- কিছু User একাধিক Workspace-এ Member হয়।
- একই Workspace-এ Owner, Admin ও Member থাকে।
- কিছু Task Assigned এবং কিছু Unassigned থাকে।
- Task-এর বিভিন্ন Status ও Priority থাকে।
- কিছু Task-এর Due Date অতীতের, কিছু ভবিষ্যতের এবং কিছু NULL থাকে।
- কোনো কোনো Task-এ একাধিক Label থাকে।

### Required INSERT Practice

- Single Row Insert।
- Multiple Rows Insert।
- Default Value ব্যবহার করে Insert।
- `RETURNING` ব্যবহার করে Insert করা Row ফেরত নেওয়া।
- Foreign Key-এর Parent Row আগে Insert করা।

Example:

```sql
INSERT INTO example_items (name, quantity)
VALUES ('Notebook', 10)
RETURNING *;
```

### Required Negative Tests

প্রতিটি Test আলাদা করে চালাবে। কোনো Test ব্যর্থ হলে Error Message Notes-এ রাখবে।

1. Duplicate User Email Insert করার চেষ্টা।
2. Required Name ছাড়া Insert করার চেষ্টা।
3. Invalid Role Insert করার চেষ্টা।
4. Negative Quantity বা অন্য Invalid Numeric Value Insert করার চেষ্টা।
5. Parent Table-এ নেই এমন Foreign Key Value Insert করার চেষ্টা।
6. একই Workspace-এ Duplicate Membership তৈরি করার চেষ্টা।
7. একই Task-এ একই Label দ্বিতীয়বার যুক্ত করার চেষ্টা।

### Milestone 4 Acceptance Criteria

- Minimum Seed Data তৈরি হয়েছে।
- Valid Data সফলভাবে Insert হচ্ছে।
- Invalid Data Database Constraint দ্বারা Reject হচ্ছে।
- `RETURNING` কীভাবে কাজ করে তা বোঝাতে পারো।

---

## 9. Milestone 5 — DML: SELECT, UPDATE ও DELETE

DML অর্থ Data Manipulation Language। এখন Table-এর Data পড়া ও পরিবর্তন করা অনুশীলন করবে।

### A. SELECT Practice

1. সব User দেখাও।
2. একটি নির্দিষ্ট Email দিয়ে User খুঁজে বের করো।
3. শুধু Active Membership দেখাও।
4. একটি Workspace-এর সব Project দেখাও।
5. `in_progress` Status-এর সব Task দেখাও।
6. `urgent` Priority-এর Task দেখাও।
7. যেসব Task-এর Due Date NULL, সেগুলো দেখাও।
8. যেসব Task এখনো Complete হয়নি এবং Due Date পার হয়ে গেছে, সেগুলো দেখাও।

### B. Filtering ও Sorting Practice

এই Operator ও Clause ব্যবহার করবে:

- `WHERE`
- `AND`, `OR`, `NOT`
- `IN`
- `BETWEEN`
- `LIKE` / `ILIKE`
- `IS NULL` / `IS NOT NULL`
- `ORDER BY`
- `LIMIT` / `OFFSET`
- `DISTINCT`

### C. UPDATE Practice

1. User-এর Name Update করো।
2. Task-এর Status `todo` থেকে `in_progress` করো।
3. একটি Task অন্য Member-কে Assign করো।
4. Workspace Membership Suspended করো।
5. Project Archive করো।

প্রতিটি UPDATE-এ অবশ্যই উপযুক্ত `WHERE` ব্যবহার করবে। UPDATE চালানোর আগে একই `WHERE` দিয়ে SELECT করে নিশ্চিত হবে কোন Row পরিবর্তিত হবে।

### D. DELETE Practice

1. একটি নির্দিষ্ট Task Delete করার Policy পরীক্ষা করো।
2. ব্যবহৃত নয় এমন একটি Label Delete করার চেষ্টা করো।
3. Member থাকা অবস্থায় Workspace Delete করার চেষ্টা করো।
4. Referenced Parent Row Delete করলে Foreign Key কীভাবে কাজ করছে, পরীক্ষা করো।

**সতর্কতা:** `DELETE FROM table_name;`-এ `WHERE` না থাকলে Table-এর সব Row Delete হতে পারে। Shared বা Production Database-এ কখনো পরীক্ষা করবে না। Practice-এর জন্য আলাদা Database ব্যবহার করবে।

### Milestone 5 Acceptance Criteria

- Filtering, Sorting ও Pagination-এর Basic Query লিখতে পারো।
- UPDATE-এর আগে ও পরে Data যাচাই করো।
- Foreign Key Delete Behavior বুঝতে পারো।
- `NULL` এবং সাধারণ Value-এর পার্থক্য বোঝাতে পারো।

---

## 10. Milestone 6 — JOIN ও Relational Queries

একাধিক Table থেকে সম্পর্কিত Data বের করা Database-এর অন্যতম গুরুত্বপূর্ণ দক্ষতা।

### Required JOIN Types

- `INNER JOIN`
- `LEFT JOIN`
- `RIGHT JOIN` — বোঝার জন্য অনুশীলন
- `FULL OUTER JOIN` — বোঝার জন্য অনুশীলন
- Self Join — Advanced Practice

### Query Challenges

1. প্রতিটি Workspace-এর সঙ্গে তার Creator-এর Name দেখাও।
2. একটি Workspace-এর Member-দের Name, Email ও Role দেখাও।
3. প্রতিটি Project-এর সঙ্গে তার Workspace Name দেখাও।
4. প্রতিটি Task-এর সঙ্গে Project Name ও Status দেখাও।
5. Task-এর সঙ্গে Assigned User-এর Name দেখাও।
6. যেসব Task এখনো কাউকে Assign করা হয়নি, সেগুলো দেখাও।
7. প্রতিটি Comment-এর সঙ্গে Author Name ও Task Title দেখাও।
8. প্রতিটি Task-এর সঙ্গে তার Labels দেখাও।
9. একটি নির্দিষ্ট Workspace-এর সব Task, Project ও Assigned User-এর তথ্য এক Query-তে দেখাও।
10. এমন Workspace খুঁজে বের করো যেখানে এখনো কোনো Project নেই।

### নিজেকে প্রশ্ন করবে

- INNER JOIN ও LEFT JOIN-এর Output কেন আলাদা?
- `LEFT JOIN` করার পর `WHERE`-এ Right Table-এর Condition দিলে কী ধরনের Result হতে পারে?
- JOIN করার সময় ভুল Column ব্যবহার করলে Duplicate Row কেন দেখা দিতে পারে?
- Many-to-Many Relationship-এ Junction Table কীভাবে সাহায্য করে?

### Milestone 6 Acceptance Criteria

- কমপক্ষে ১০টি JOIN Query লিখেছ।
- প্রতিটি Query-এর Output যাচাই করেছ।
- JOIN-এর Result কেন এমন হলো, ব্যাখ্যা করতে পারো।

---

## 11. Milestone 7 — Aggregate Functions ও Reporting

SaaS Product-এ Dashboard ও Analytics-এর জন্য Aggregate Query খুব গুরুত্বপূর্ণ।

### Required Functions

- `COUNT()`
- `SUM()`
- `AVG()`
- `MIN()`
- `MAX()`
- `GROUP BY`
- `HAVING`

### Reporting Challenges

1. প্রতিটি Workspace-এ মোট Member কতজন?
2. প্রতিটি Workspace-এ কতটি Project আছে?
3. প্রতিটি Project-এ মোট Task কতটি?
4. প্রতিটি Project-এ `done`, `todo` ও `in_progress` Task কতটি?
5. প্রতিটি User কতটি Task-এ Assigned?
6. কোন Label সবচেয়ে বেশি Task-এ ব্যবহার হয়েছে?
7. যেসব Project-এ ৫টির বেশি Task আছে, সেগুলো দেখাও।
8. প্রতিটি Workspace-এর Total, Completed ও Pending Task দেখাও।
9. প্রতিটি Project-এর Completion Percentage বের করো।
10. এমন User দেখাও যাদের কোনো Task Assigned নেই।

**Completion Percentage-এর ধারণা:**

```text
Completion Percentage = (Completed Tasks / Total Tasks) × 100
```

Zero Task থাকলে Division by Zero যেন না হয়, সেটি SQL-এ Handle করবে। Result-এর Data Type ও Rounding নিয়েও ভাববে।

### Milestone 7 Acceptance Criteria

- কমপক্ষে ৮টি Aggregate Query লিখেছ।
- `GROUP BY` এবং `HAVING`-এর পার্থক্য বোঝাতে পারো।
- Zero Division ও NULL-এর প্রভাব Handle করেছ।

---

## 12. Milestone 8 — Subqueries, CTE ও Views

এটি Intermediate Level-এর অংশ। একই সমস্যার একাধিক সমাধান লেখার চেষ্টা করবে।

### Tasks

1. যেসব Workspace-এ Average-এর চেয়ে বেশি Project আছে, সেগুলো বের করো।
2. সর্বশেষ তৈরি হওয়া Task বের করো।
3. প্রতিটি Project-এর Completed Task Count বের করো।
4. Subquery দিয়ে এমন User বের করো যাদের অন্তত একটি Task Assigned আছে।
5. একই Query CTE (`WITH`) ব্যবহার করে আবার লেখো।
6. Workspace Dashboard-এর জন্য একটি View তৈরি করো, যেখানে Project Count ও Task Count থাকবে।
7. View থেকে Data Select করো এবং View-এর সীমাবদ্ধতা Notes-এ লেখো।

### Milestone 8 Acceptance Criteria

- অন্তত ৩টি Subquery লিখেছ।
- অন্তত ২টি CTE লিখেছ।
- অন্তত ১টি View তৈরি করেছ।

---

## 13. Milestone 9 — Transactions ও ACID

একটি SaaS Database-এ একাধিক SQL Operation পরস্পরের ওপর নির্ভর করতে পারে। মাঝখানে একটি Operation ব্যর্থ হলে Partial Data রেখে দেওয়া ঠিক নয়। এজন্য Transaction দরকার।

### ACID বুঝে অনুশীলন করবে

- **Atomicity:** Transaction-এর সব Operation সফল হবে, নতুবা সব Rollback হবে।
- **Consistency:** Transaction-এর আগে ও পরে Database Constraints ও Rules বজায় থাকবে।
- **Isolation:** একই সময়ে চলা Transaction-গুলোর পারস্পরিক প্রভাব নির্ধারিত Isolation Level অনুযায়ী নিয়ন্ত্রিত হবে।
- **Durability:** Commit সফল হলে Data স্থায়ীভাবে সংরক্ষিত থাকবে।

### Transaction Challenge 1 — Create Workspace

একটি Workspace তৈরি করার সময়:

1. `workspaces`-এ Row Insert হবে।
2. Workspace Creator-কে `workspace_members`-এ `owner` হিসেবে Insert হবে।
3. দুইটি Operation-ই সফল হলে Commit হবে।
4. যেকোনোটি ব্যর্থ হলে Rollback হবে।

### Transaction Challenge 2 — Create Task ও Label Attach

1. নতুন Task তৈরি করো।
2. সেই Task-এর সঙ্গে একাধিক Label Attach করো।
3. কোনো Label Attach ব্যর্থ হলে সম্পূর্ণ Operation Rollback করো।

### SQL Pattern

```sql
BEGIN;

-- একাধিক related SQL operation এখানে লিখবে

COMMIT;

-- কোনো সমস্যা হলে COMMIT-এর পরিবর্তে ROLLBACK করবে
```

### Extra Practice

- `SAVEPOINT` এবং `ROLLBACK TO SAVEPOINT` অনুশীলন করো।
- একই Data দুই Session থেকে পরিবর্তন করলে কী হতে পারে, তা পড়ো।
- PostgreSQL-এর Transaction Isolation Levels সম্পর্কে ধারণা নাও।

### Milestone 9 Acceptance Criteria

- BEGIN, COMMIT ও ROLLBACK দিয়ে কাজ করতে পারো।
- Partial Data কেন সমস্যা, ব্যাখ্যা করতে পারো।
- Transaction-এর প্রয়োজনীয়তা একটি বাস্তব Scenario দিয়ে বোঝাতে পারো।

---

## 14. Milestone 10 — Indexing ও Query Performance

Database বড় হলে শুধু সঠিক Query লিখলেই হয় না; Query কত দ্রুত Data খুঁজে পাচ্ছে, সেটিও গুরুত্বপূর্ণ।

### Tasks

1. Primary Key-এর Index কীভাবে তৈরি হয়, যাচাই করো।
2. Email দিয়ে User Search করার Query পরীক্ষা করো।
3. Frequently Used Foreign Key ও Filter Column-এ Index প্রয়োজন কি না, সিদ্ধান্ত নাও।
4. Task-এর `project_id` এবং `status` দিয়ে Search করার Query পরীক্ষা করো।
5. প্রয়োজন অনুযায়ী Single-column Index তৈরি করো।
6. প্রয়োজন অনুযায়ী Composite Index তৈরি করো।
7. Index তৈরি করার আগে ও পরে Query Plan তুলনা করো।

### Example Index Pattern

```sql
CREATE INDEX idx_example_status
ON example_items (status);
```

Composite Index Pattern:

```sql
CREATE INDEX idx_example_project_status
ON example_tasks (project_id, status);
```

এগুলো উদাহরণ। তোমার Query Pattern দেখে Index নির্বাচন করবে। অকারণে সব Column-এ Index তৈরি করবে না।

### EXPLAIN ও EXPLAIN ANALYZE

```sql
EXPLAIN
SELECT *
FROM example_items
WHERE status = 'active';
```

```sql
EXPLAIN ANALYZE
SELECT *
FROM example_items
WHERE status = 'active';
```

দ্বিতীয় Command Query Execute করে Actual Timing ও Plan-এর তথ্য দেখায়। তাই শুধু নিরাপদ SELECT Query দিয়ে অনুশীলন করবে।

### কী লক্ষ্য করবে?

- Sequential Scan
- Index Scan
- Bitmap Scan
- Estimated Rows বনাম Actual Rows
- Execution Time

**গুরুত্বপূর্ণ:** ছোট Table-এ PostgreSQL Index ব্যবহার না করে Sequential Scan বেছে নিতে পারে। এটি সবসময় সমস্যা নয়। Index সব Query-কে দ্রুত করবে—এমন নিশ্চয়তা নেই। Index Read-এ সাহায্য করলেও INSERT, UPDATE ও DELETE-এর সময় অতিরিক্ত কাজ তৈরি করে এবং Storage নেয়।

### Milestone 10 Acceptance Criteria

- Index কী এবং কেন ব্যবহার হয়, ব্যাখ্যা করতে পারো।
- EXPLAIN ANALYZE-এর Output-এর Basic অংশ পড়তে পারো।
- Query Pattern-এর ভিত্তিতে Index নির্বাচন করার কারণ লিখেছ।
- অপ্রয়োজনীয় Index তৈরি করোনি।

---

## 15. Milestone 11 — SaaS Multi-Tenancy ও Data Isolation

এটি Assignment-এর সবচেয়ে গুরুত্বপূর্ণ Database Engineering অংশগুলোর একটি।

একটি Multi-Tenant SaaS Product-এ অনেক Company একই Application ও Database ব্যবহার করে। কিন্তু এক Company-এর Data যেন অন্য Company দেখতে না পারে।

### Core Rule

**একটি Workspace-এর Data Query করার সময় সেই Workspace-এর Scope নিশ্চিত করতে হবে।**

উদাহরণস্বরূপ, শুধু Task ID দিয়ে Query না করে, Application Context থেকে Workspace ID যাচাই করে Query করবে।

```sql
SELECT t.*
FROM tasks AS t
JOIN projects AS p ON p.id = t.project_id
WHERE p.workspace_id = $1
  AND t.id = $2;
```

এখানে `$1` হলো Workspace ID এবং `$2` হলো Task ID। Backend-এ এগুলো Parameterized Query দিয়ে পাঠাতে হবে।

### Required Isolation Tests

1. Workspace A-এর User দিয়ে Workspace B-এর Project Query করার চেষ্টা করো।
2. অন্য Workspace-এর Task ID জানা থাকলেও অনুমোদন ছাড়া Data পাওয়া যাচ্ছে কি না পরীক্ষা করো।
3. কোনো User Workspace-এর Member না হলে সে Workspace-এর Data Query করতে পারছে কি না পরীক্ষা করো।
4. একটি Workspace-এর Project-এ অন্য Workspace-এর Member-কে Assign করা যায় কি না যাচাই করো।
5. Cross-Workspace Label ভুল করে Task-এর সঙ্গে যুক্ত হতে পারে কি না যাচাই করো।

### Database-Level Integrity Challenge

শুধু Backend Logic-এর ওপর নির্ভর না করে Composite Foreign Key বা উপযুক্ত Schema Design ব্যবহার করে Cross-Workspace Relationship আটকানো যায় কি না, গবেষণা করে Implement করো।

**Challenge:** `workspace_members`-এর `(workspace_id, user_id)` Key ব্যবহার করে নিশ্চিত করার চেষ্টা করো—একটি Workspace-এর Project বা Task-এ Assigned User যেন সেই Workspace-এর বৈধ Member হয়। প্রয়োজন হলে Referenced Table-এ উপযুক্ত UNIQUE Key এবং Composite Foreign Key Design করো।

### Advanced Challenge — Row-Level Security (RLS)

PostgreSQL-এর Row-Level Security সম্পর্কে পড়বে। একটি Practice Table-এ Policy তৈরি করে Session/Transaction Context অনুযায়ী Workspace-এর Data সীমাবদ্ধ করার চেষ্টা করবে। RLS কীভাবে কাজ করে, Owner ও Superuser-এর আচরণ কী, এবং Connection Pool ব্যবহার করলে Session Context কীভাবে নিরাপদে Handle করতে হয়—এসব না বুঝে Production-এ RLS ব্যবহার করবে না।

### Milestone 11 Acceptance Criteria

- Multi-Tenancy কী, ব্যাখ্যা করতে পারো।
- Workspace Scope কেন গুরুত্বপূর্ণ, বুঝতে পারো।
- Cross-Tenant Data Leak-এর Test Case তৈরি করেছ।
- Database Constraint ও Backend Authorization-এর দায়িত্ব আলাদা করে ব্যাখ্যা করতে পারো।

---

## 16. Milestone 12 — Schema Changes ও Database Maintenance

একটি SaaS Product ক্রমাগত পরিবর্তিত হয়। তাই Database Schema-ও নিরাপদভাবে পরিবর্তন করতে জানতে হবে।

### Tasks

1. Existing Table-এ নতুন Column যোগ করো।
2. Column Rename করো।
3. প্রয়োজন হলে Data Type পরিবর্তন করো।
4. Existing Data Backfill করো।
5. নতুন Constraint যোগ করার আগে Existing Data Validate করো।
6. Migration-এর আগে ও পরে Schema যাচাই করো।
7. Backup ও Restore সম্পর্কে ধারণা নাও।

### Example — Add Column

```sql
ALTER TABLE users
ADD COLUMN display_name VARCHAR(100);
```

### Example — Rename Column

```sql
ALTER TABLE users
RENAME COLUMN display_name TO public_name;
```

### Migration Safety Rule

Existing Table-এ নতুন `NOT NULL` Column যোগ করার আগে পুরোনো Row-গুলোর Value কী হবে, সেটি পরিকল্পনা করবে। প্রয়োজনে ধাপে ধাপে Column যোগ, Backfill, Validation এবং Constraint Apply করবে।

### Milestone 12 Acceptance Criteria

- ALTER TABLE ব্যবহার করতে পারো।
- Existing Data-এর ওপর Schema Change-এর প্রভাব বুঝতে পারো।
- Migration Script সংরক্ষণ করেছ।

---

## 17. Optional Advanced SaaS Challenges

Core Assignment শেষ করার পর নিচের Feature-গুলো নিয়ে Database Design Extend করো। এগুলো বাধ্যতামূলক নয়, কিন্তু SaaS Product ও Database Engineering-এর জন্য উপকারী।

### A. Subscription & Plans

নতুন Table Design করো:

- `plans`
- `subscriptions`

Business Rules:

- একটি Plan-এর Price থাকবে।
- একটি Workspace-এর Subscription থাকবে।
- Subscription-এর Status থাকবে: `trialing`, `active`, `past_due`, `cancelled`।
- Subscription-এর Start ও End Time থাকবে।
- Price-এর জন্য `NUMERIC`, Floating-point নয়।

### B. Audit Logs

নতুন `audit_logs` Table তৈরি করো।

- কে Action করেছে?
- কোন Workspace-এ Action হয়েছে?
- কী Action হয়েছে?
- কোন Entity পরিবর্তিত হয়েছে?
- কখন হয়েছে?

### C. Soft Delete

কোনো Record সরাসরি Delete না করে `deleted_at` Column ব্যবহার করার সুবিধা ও অসুবিধা পরীক্ষা করো। Unique Constraint এবং Soft Delete-এর সম্পর্ক নিয়েও গবেষণা করো।

### D. Case-insensitive Email

PostgreSQL-এ Email Comparison Case-sensitive কি না পরীক্ষা করো। Case-insensitive uniqueness-এর জন্য `LOWER(email)`-এর ওপর Unique Index বা `citext` Extension কীভাবে কাজ করে, পড়ো।

### E. Database Roles & Permissions

একটি Application Database Role তৈরি করো, যার প্রয়োজনের বাইরে অতিরিক্ত Permission থাকবে না। Owner/Admin Role এবং Application Connection Role-এর পার্থক্য বুঝে অনুশীলন করো।

---

## 18. Required GitHub Repository Structure

তোমার Repository এমনভাবে সাজাবে, যেন অন্য Developer সহজে বুঝতে পারে কোথায় Schema, Seed Data, Query ও Documentation আছে।

```text
workspace-saas-database/
│
├── README.md
├── docs/
│   ├── erd.png
│   ├── database-design.md
│   ├── normalization.md
│   ├── constraints.md
│   ├── query-analysis.md
│   └── decisions.md
│
├── sql/
│   ├── 01_create_database.sql
│   ├── 02_create_tables.sql
│   ├── 03_add_constraints.sql
│   ├── 04_seed_data.sql
│   ├── 05_basic_queries.sql
│   ├── 06_joins.sql
│   ├── 07_aggregations.sql
│   ├── 08_subqueries_cte_views.sql
│   ├── 09_transactions.sql
│   ├── 10_indexes.sql
│   └── 11_test_constraints.sql
│
├── migrations/
│   └── README.md
│
└── .gitignore
```

প্রয়োজন অনুযায়ী File ভাগ করতে পারো। সব SQL এক File-এ রাখবে না। `README.md`-এ Project Overview, Setup Instructions, ERD এবং কীভাবে SQL Script Execute করতে হবে, তা লিখবে।

---

## 19. Submission Requirements

GitHub Repository-তে নিচের Deliverable জমা দিতে হবে:

- [ ] Project Overview ও Setup Instructions-সহ README.md।
- [ ] সম্পূর্ণ ER Diagram।
- [ ] Table ও Relationship Design-এর ব্যাখ্যা।
- [ ] সব Required Table তৈরির SQL Script।
- [ ] Primary Key, Foreign Key ও অন্যান্য Constraint।
- [ ] Minimum Seed Data।
- [ ] INSERT, SELECT, UPDATE ও DELETE Query।
- [ ] JOIN ও Aggregate Query।
- [ ] Subquery, CTE ও View-এর Practice।
- [ ] Transaction-এর দুটি Practical Example।
- [ ] Index ও EXPLAIN ANALYZE-এর Analysis।
- [ ] Multi-Tenant Isolation Test।
- [ ] Common Errors এবং কীভাবে সমাধান করেছ তার Notes।
- [ ] অন্তত ৫টি Design Decision-এর ব্যাখ্যা।

প্রতিটি SQL File পরিষ্কারভাবে Comment করবে। Query-এর নিচে ছোট Comment দিয়ে Query-এর উদ্দেশ্য লিখবে।

---

## 20. Evaluation Rubric — 100 Marks

| Area | Marks |
|---|---:|
| ERD ও Relationship Design | 15 |
| Data Types, Primary Key ও Foreign Key | 10 |
| Constraints ও Data Integrity | 15 |
| Normalization ও Design Explanation | 10 |
| Seed Data ও DML Operations | 10 |
| JOIN, Aggregate ও Reporting Queries | 15 |
| Transactions ও ACID Understanding | 10 |
| Indexing ও Query Plan Analysis | 5 |
| Multi-Tenant Data Isolation | 5 |
| GitHub Documentation ও Code Organization | 5 |
| **Total** | **100** |

### Quality Expectations

- **90–100:** শক্তিশালী Schema, ভালো Data Integrity, Query ও Design Decision পরিষ্কার।
- **75–89:** অধিকাংশ Requirement পূরণ, কিছু Query বা Design Improvement প্রয়োজন।
- **60–74:** Basic Database কাজ হয়েছে, কিন্তু Relationship, Testing বা Explanation দুর্বল।
- **Below 60:** Core Requirement অসম্পূর্ণ; Schema ও Constraint পুনরায় Review করা প্রয়োজন।

Marks-এর চেয়ে গুরুত্বপূর্ণ হলো তুমি নিজের Design Decision ব্যাখ্যা করতে পারছ কি না।

---

## 21. Database Engineer Mindset — কাজ করার সময় যে প্রশ্নগুলো করবে

প্রতিটি Table তৈরি করার আগে নিজেকে প্রশ্ন করবে:

1. এই Table কেন প্রয়োজন?
2. এই Table-এর প্রতিটি Row কোন Entity বা Fact Represent করছে?
3. Primary Key কী এবং কেন?
4. কোন Column Required, কোনটি Optional?
5. Duplicate Data ঢোকা কীভাবে আটকাব?
6. Data-এর ওপর কোন Business Rule Database Enforce করবে?
7. অন্য Table-এর সঙ্গে Relationship কী?
8. Parent Row Delete হলে Child Row-এর কী হবে?
9. NULL-এর অর্থ কী হবে?
10. Query Pattern অনুযায়ী কোন Index দরকার হতে পারে?
11. এক Workspace-এর User অন্য Workspace-এর Data Access করতে পারবে কি?
12. মাঝপথে Transaction ব্যর্থ হলে Database কী অবস্থায় থাকবে?
13. ভবিষ্যতে নতুন Feature যোগ করলে বর্তমান Schema কতটা পরিবর্তন করতে হবে?
14. Data বড় হলে Query-এর Performance কীভাবে পরীক্ষা করব?
15. Backup বা Restore প্রয়োজন হলে কীভাবে করব?

Database Engineer-এর কাজ শুধু Table বানানো নয়। Data-কে সঠিক, Consistent, Secure, Maintainable এবং প্রয়োজন অনুযায়ী Efficient রাখা।

---

## 22. Recommended Learning Order

সব Milestone একসঙ্গে করার চেষ্টা করবে না। এই ক্রমে এগোবে:

1. Database Setup ও SQL Environment।
2. ERD, Keys ও Normalization।
3. CREATE TABLE, Data Types ও Constraints।
4. INSERT ও Seed Data।
5. SELECT, WHERE, ORDER BY, LIMIT।
6. UPDATE ও DELETE।
7. JOIN ও Many-to-Many।
8. Aggregate Functions ও Reporting।
9. Subqueries, CTE ও Views।
10. Transactions ও ACID।
11. Indexing ও EXPLAIN ANALYZE।
12. Multi-Tenant Isolation।
13. Schema Migration ও Maintenance।
14. Optional Advanced SaaS Features।

**একটি Milestone শেষ না করে পরেরটিতে যাবে না।** প্রতিটি Milestone-এর SQL Script, Test Result এবং Explanation GitHub-এ Commit করবে।

---

## 23. Final Completion Checklist

Assignment সম্পন্ন হয়েছে বলে তখনই ধরে নেবে, যখন তুমি:

- [ ] ERD না দেখে নিজের ভাষায় Database Structure ব্যাখ্যা করতে পারো।
- [ ] কেন Junction Table প্রয়োজন, উদাহরণ দিতে পারো।
- [ ] PRIMARY KEY, FOREIGN KEY, UNIQUE ও CHECK-এর পার্থক্য বোঝাতে পারো।
- [ ] Valid ও Invalid Data দিয়ে Constraint Test করতে পারো।
- [ ] একাধিক Table JOIN করে প্রয়োজনীয় Report তৈরি করতে পারো।
- [ ] GROUP BY ও HAVING দিয়ে Summary তৈরি করতে পারো।
- [ ] Transaction Commit ও Rollback করতে পারো।
- [ ] Index কেন তৈরি করেছ, Query Plan দিয়ে ব্যাখ্যা করতে পারো।
- [ ] Multi-Tenant Data Isolation-এর ঝুঁকি বুঝতে পারো।
- [ ] Schema Change ও Migration-এর Basic Process বুঝতে পারো।
- [ ] নিজের Database Design-এর Trade-off ব্যাখ্যা করতে পারো।

---

## Closing Note

এই Assignment-এর উদ্দেশ্য দ্রুত সব SQL Command শেষ করা নয়। উদ্দেশ্য হলো Database কীভাবে চিন্তা করে Design করতে হয়, সেই দক্ষতা তৈরি করা।

প্রথমে Requirement পড়বে, তারপর ERD তৈরি করবে, এরপর Schema Design করবে, Constraint দিয়ে Data Protect করবে, বাস্তব Data Insert করবে, Query লিখবে, Test করবে এবং Performance Analyse করবে।

**Golden Rule:** Application-এর Validation গুরুত্বপূর্ণ, কিন্তু Data Integrity-এর শেষ ভরসা হিসেবে শুধু Backend Code-এর ওপর নির্ভর করবে না। Database-Level Constraint, Transaction এবং সঠিক Relationship Design-ও ব্যবহার করবে।

শুভকামনা — Build it carefully, test it deeply, and understand every design decision.
