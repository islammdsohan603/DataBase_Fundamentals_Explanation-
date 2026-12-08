# PostgreSQL Beginner Assignment: Student Information Management System

> **Level:** Beginner  
> **Database:** PostgreSQL  
> **Project Type:** SQL Practice Project  
> **Goal:** SQL-এর বেসিক ব্যবহার করে একটি ছোট Student Information Management Database তৈরি, পরীক্ষা এবং পরিচালনা করা।

---

## 1. Assignment-এর উদ্দেশ্য

এই Assignment-এ তুমি একটি ছোট **Student Information Management System**-এর Database তৈরি করবে। এখানে কোনো Backend, API, Authentication বা বড় SaaS Architecture তৈরি করতে হবে না। আপাতত শুধু PostgreSQL এবং SQL ব্যবহার করবে।

এই কাজ শেষ করলে তুমি অনুশীলন করতে পারবে:

- Database ও Table তৈরি করা
- উপযুক্ত Data Type নির্বাচন করা
- `PRIMARY KEY`, `NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT` ব্যবহার করা
- এক বা একাধিক Row Insert করা
- আগে থেকে তৈরি Table-এ নতুন Column যোগ করা
- `SELECT` দিয়ে Data দেখা
- `WHERE`, `ORDER BY`, `LIMIT` দিয়ে Data খোঁজা ও সাজানো
- `UPDATE` দিয়ে Data পরিবর্তন করা
- `DELETE` দিয়ে নির্দিষ্ট Data মুছে ফেলা
- ভুল Data দিয়ে Constraint পরীক্ষা করা

**গুরুত্বপূর্ণ:** প্রথমে নিজের মতো করে চেষ্টা করবে। এই Assignment-এর লক্ষ্য শুধু Query লেখা নয়—কেন লিখছ এবং Database কীভাবে সেটি যাচাই করছে, তা বোঝা।

---

## 2. Project Scenario

একটি ছোট শিক্ষা প্রতিষ্ঠানের শিক্ষার্থীদের তথ্য সংরক্ষণের জন্য Database তৈরি করতে হবে। প্রত্যেক Student-এর থাকবে:

- একটি আলাদা ID
- Username
- Email
- Age
- Active Status
- Record তৈরি হওয়ার তারিখ ও সময়
- (পরে যোগ করবে) Phone Number

প্রাথমিকভাবে শুধু একটি Table তৈরি করবে: `students`।

---

## 3. Milestone 1 — Database তৈরি

PostgreSQL-এ `student_management_db` নামে একটি Database তৈরি করো।

**তোমার কাজ:**

1. Database তৈরি করার SQL লিখবে।
2. pgAdmin অথবা `psql` দিয়ে Database-এ Connect করবে।
3. নিশ্চিত করবে যে সঠিক Database-এ কাজ করছ।

**নিজেকে প্রশ্ন করো:** Database এবং Table কি একই জিনিস? Database-এর ভিতরে Table রাখার প্রয়োজন কেন?

---

## 4. Milestone 2 — Students Table তৈরি

`students` নামে একটি Table তৈরি করো। নিচের Requirement অনুসরণ করবে:

| Column | Data Type | Rule |
|---|---|---|
| `id` | `SERIAL` | Primary Key |
| `username` | `VARCHAR(50)` | Required; NULL হবে না |
| `email` | `VARCHAR(100)` | Required এবং Unique |
| `age` | `INTEGER` | Required; ১৮-এর বেশি এবং ৫০-এর কম হতে হবে |
| `is_active` | `BOOLEAN` | Default হবে `TRUE` |
| `created_at` | `TIMESTAMPTZ` | Default হবে `CURRENT_TIMESTAMP` |

**তোমার কাজ:**

1. `CREATE TABLE` দিয়ে Table তৈরি করো।
2. প্রতিটি Column-এর Data Type কেন বেছে নিয়েছ, তা নিজের ভাষায় লিখো।
3. `CHECK`, `NOT NULL`, `UNIQUE`, `DEFAULT` Constraint কোথায় ব্যবহার করেছ, ব্যাখ্যা করো।

**শর্ত:** Age-এর জন্য এমন Condition দেবে যাতে `18` এবং `50` গ্রহণ না হয়; শুধু ১৮-এর বেশি ও ৫০-এর কম পূর্ণসংখ্যা গ্রহণযোগ্য হয়।

---

## 5. Milestone 3 — Data Insert করা

এখন `students` Table-এ Data যোগ করো।

**Task A: একটি Student Insert**

- Username: `md.sohan`
- Email: `sohan@gmail.com`
- Age: `19`

**Task B: একসঙ্গে একাধিক Student Insert**

নিজের মতো করে অন্তত আরও ৪ জন Student-এর তথ্য Insert করো। প্রত্যেকের Email আলাদা হতে হবে এবং Age অবশ্যই নির্ধারিত সীমার মধ্যে হতে হবে।

**Task C: Insert করা Data ফেরত দেখা**

- একটি Insert Query-তে `RETURNING *` ব্যবহার করো।
- আরেকটি Insert Query-তে শুধু `id` এবং `username` ফেরত নাও।

**খেয়াল রাখবে:** `id`, `is_active` এবং `created_at` নিজে থেকে তৈরি হওয়ার ব্যবস্থা রেখেছ। তাই Insert করার সময় এগুলো না দিলেও কী ঘটে, তা পরীক্ষা করো।

---

## 6. Milestone 4 — Constraint পরীক্ষা

Database-কে ভুল Data থেকে রক্ষা করতে পারছে কি না, তা পরীক্ষা করো। প্রতিটি ক্ষেত্রে আলাদা Query চালাবে এবং কী Error পেয়েছ তা নোট করবে।

| Test | কী চেষ্টা করবে | Expected Result |
|---|---|---|
| 1 | আগে ব্যবহার করা Email আবার Insert | Unique Constraint Error |
| 2 | Age `18` দিয়ে Insert | Check Constraint Error |
| 3 | Age `50` দিয়ে Insert | Check Constraint Error |
| 4 | Age `17` দিয়ে Insert | Check Constraint Error |
| 5 | Username না দিয়ে Insert | Not Null Constraint Error |
| 6 | `is_active` না দিয়ে Insert | Default `TRUE` হবে |

**নিজেকে প্রশ্ন করো:** Backend-এ Validation থাকলেও Database-এ Constraint রাখা কেন দরকার?

---

## 7. Milestone 5 — ALTER TABLE দিয়ে নতুন Column যোগ

ধরো, কিছুদিন পর প্রতিষ্ঠান সিদ্ধান্ত নিল যে Student-এর Phone Number-ও সংরক্ষণ করতে হবে। কিন্তু `students` Table আগে থেকেই তৈরি এবং তাতে Data আছে।

**তোমার কাজ:**

1. `ALTER TABLE` ব্যবহার করে `phone` নামে একটি Column যোগ করো।
2. Phone-এর জন্য উপযুক্ত Data Type নির্বাচন করো। Phone Number-এর জন্য `INTEGER` ব্যবহার করা উচিত কি না, ভেবে দেখো।
3. আগে Insert করা অন্তত ২ জন Student-এর Phone Number `UPDATE` দিয়ে যোগ করো।
4. Table থেকে Data দেখে নিশ্চিত হও যে নতুন Column যোগ হয়েছে এবং পুরোনো Data অক্ষত আছে।

**নিজেকে প্রশ্ন করো:** নতুন Column যোগ করার জন্য আবার পুরো Table তৈরি করতে হলো কি? `ALTER TABLE` কেন কাজে লাগে?

---

## 8. Milestone 6 — SELECT দিয়ে Data দেখা

এখন Table থেকে Data বের করার অনুশীলন করো।

নিচের প্রতিটি কাজের জন্য আলাদা SQL Query লিখবে:

1. সব Student-এর সব Column দেখাও।
2. শুধু `username` এবং `email` দেখাও।
3. শুধু Active Student দেখাও।
4. যেসব Student-এর Age ২৫-এর বেশি, তাদের দেখাও।
5. যেসব Student-এর Age ২০ থেকে ৩০-এর মধ্যে, তাদের দেখাও।
6. নির্দিষ্ট একটি Email দিয়ে Student খুঁজে বের করো।

**নতুন শেখার বিষয়:** `SELECT`, `FROM`, `WHERE`, `AND`, `OR`, `BETWEEN`।

---

## 9. Milestone 7 — ORDER BY এবং LIMIT

এখন Data সাজানো এবং Result-এর সংখ্যা সীমিত করার অনুশীলন করো।

1. Age ছোট থেকে বড় ক্রমে দেখাও।
2. Age বড় থেকে ছোট ক্রমে দেখাও।
3. Username A থেকে Z ক্রমে সাজাও।
4. সবচেয়ে বেশি বয়সী ৩ জন Student দেখাও।
5. প্রথম ২টি Record দেখাও।

**নতুন শেখার বিষয়:** `ORDER BY`, `ASC`, `DESC`, `LIMIT`।

---

## 10. Milestone 8 — UPDATE এবং DELETE

### Task A: UPDATE

1. একটি Student-এর Username পরিবর্তন করো।
2. একটি Student-এর Phone Number পরিবর্তন করো।
3. একজন Student-কে Inactive করো (`is_active = FALSE`)।
4. পরিবর্তনের পর `SELECT` দিয়ে Result যাচাই করো।

### Task B: DELETE

1. একটি নির্দিষ্ট Student-কে তার `id` ব্যবহার করে Delete করো।
2. Delete করার আগে `SELECT` দিয়ে নিশ্চিত হও যে সঠিক Student নির্বাচন করেছ।
3. Delete-এর পর আবার `SELECT` চালিয়ে যাচাই করো।

**সতর্কতা:** `UPDATE` বা `DELETE` করার সময় সাধারণত `WHERE` ব্যবহার করবে। `WHERE` ছাড়া চালালে Table-এর সব Row পরিবর্তিত বা Delete হয়ে যেতে পারে।

---

## 11. Milestone 9 — ছোট Data Summary (নতুন সহজ বিষয়)

এখন কয়েকটি Aggregate Function অনুশীলন করো:

1. মোট কতজন Student আছে, বের করো (`COUNT`)।
2. Student-দের গড় বয়স বের করো (`AVG`)।
3. সর্বোচ্চ Age বের করো (`MAX`)।
4. সর্বনিম্ন Age বের করো (`MIN`)।

এগুলো ব্যবহার করে একটি ছোট Summary তৈরি করো।

---

## 12. Optional Challenge — Departments Table ও Foreign Key

উপরের Milestone-গুলো শেষ করার পরেই এই অংশ করবে। এটি বাধ্যতামূলক নয়।

এখন Student-দের Department সংরক্ষণ করতে চাও। প্রতিটি Student একটি Department-এর অন্তর্ভুক্ত হবে।

**তোমার কাজ:**

1. `departments` নামে একটি Table তৈরি করো।
2. সেখানে `id` এবং `department_name` Column রাখো।
3. অন্তত ৩টি Department Insert করো—যেমন CSE, EEE, BBA।
4. `students` Table-এ `department_id` নামে Column যোগ করো।
5. `department_id`-কে `departments(id)`-এর সঙ্গে Foreign Key হিসেবে যুক্ত করো।
6. Student-দের Department ID Update করো।
7. এমন একটি Invalid Department ID দেওয়ার চেষ্টা করো, যেটি `departments` Table-এ নেই। কী ঘটে দেখো।

**এই Challenge-এর লক্ষ্য:** একটি Table-এর সঙ্গে অন্য Table-এর সম্পর্ক কীভাবে তৈরি ও যাচাই করা হয়, তা বোঝা।

---

## 13. Final Checklist

Assignment শেষ হয়েছে কি না, নিজে যাচাই করো:

- [ ] Database তৈরি করেছি।
- [ ] `students` Table তৈরি করেছি।
- [ ] উপযুক্ত Data Type ব্যবহার করেছি।
- [ ] Primary Key, NOT NULL, UNIQUE, CHECK এবং DEFAULT ব্যবহার করেছি।
- [ ] Single এবং Multiple Row Insert করেছি।
- [ ] `RETURNING` ব্যবহার করেছি।
- [ ] ভুল Data Insert করে Constraint পরীক্ষা করেছি।
- [ ] `ALTER TABLE` দিয়ে নতুন Column যোগ করেছি।
- [ ] `UPDATE` দিয়ে Data পরিবর্তন করেছি।
- [ ] `SELECT` এবং `WHERE` দিয়ে Data খুঁজেছি।
- [ ] `ORDER BY` এবং `LIMIT` ব্যবহার করেছি।
- [ ] `DELETE` দিয়ে নির্দিষ্ট Record মুছেছি।
- [ ] Aggregate Function দিয়ে Summary তৈরি করেছি।
- [ ] (Optional) Department Table এবং Foreign Key তৈরি করেছি।

---

## 14. GitHub-এ কীভাবে জমা রাখবে

নিজের Repository-তে এভাবে সাজাতে পারো:

```text
postgresql-practice/
│
├── README.md
├── assignment/
│   └── student-management-assignment.md
│
├── sql/
│   ├── 01_create_database.sql
│   ├── 02_create_tables.sql
│   ├── 03_insert_data.sql
│   ├── 04_constraints_tests.sql
│   ├── 05_alter_table.sql
│   ├── 06_select_queries.sql
│   ├── 07_update_delete.sql
│   └── 08_aggregate_functions.sql
│
└── screenshots/
    └── query-results.png
```

প্রতিটি Milestone-এর Query আলাদা `.sql` File-এ রাখলে পরে খুঁজে পাওয়া এবং অন্যকে শেখানো সহজ হবে।

Commit Message-এর উদাহরণ:

```bash
git add .
git commit -m "feat: create students table with constraints"
git push origin main
```

---

## 15. নিজের শেখা যাচাই করার প্রশ্ন

Assignment শেষ হলে নিজের ভাষায় উত্তর লেখো:

1. `PRIMARY KEY` এবং `UNIQUE`-এর মধ্যে পার্থক্য কী?
2. `NOT NULL` এবং `CHECK` কীভাবে আলাদা কাজ করে?
3. `DEFAULT` Value কখন ব্যবহৃত হয়?
4. `SERIAL` কীভাবে ID তৈরি করে?
5. `ALTER TABLE` কেন প্রয়োজন?
6. `WHERE` ছাড়া `UPDATE` চালালে কী হতে পারে?
7. `DELETE` এবং `DROP TABLE`-এর পার্থক্য কী?
8. Phone Number সংরক্ষণের জন্য `VARCHAR` কেন `INTEGER`-এর চেয়ে উপযুক্ত হতে পারে?
9. Backend Validation-এর পাশাপাশি Database Constraint কেন দরকার?
10. Foreign Key কীভাবে দুইটি Table-এর মধ্যে সম্পর্ক নিশ্চিত করে?

---

## 16. কাজ করার নিয়ম

- একবারে সব Milestone করার চেষ্টা করবে না; একটি শেষ করে পরেরটিতে যাবে।
- প্রতিটি Query নিজে লিখবে এবং PostgreSQL-এ Execute করবে।
- Error হলে সেটি শুধু ঠিক করে ফেলবে না—কেন হয়েছে, তা বোঝার চেষ্টা করবে।
- প্রতিটি Constraint-এর জন্য অন্তত একটি Valid এবং একটি Invalid Test করবে।
- নিজের ভাষায় প্রতিটি Milestone-এর নিচে ২–৩ লাইনের Learning Note লিখবে।
- Optional Challenge-এ যাওয়ার আগে মূল Assignment শেষ করবে।

**এই Assignment-এর লক্ষ্য:** একটি ছোট Database নিজে তৈরি ও পরিচালনা করার মতো আত্মবিশ্বাস অর্জন করা। এটি শেষ হলে পরবর্তী ধাপে Table Relationships, JOIN এবং Normalization আরও ভালোভাবে শেখার ভিত্তি তৈরি হবে।

**You build it. You test it. You understand it.**
