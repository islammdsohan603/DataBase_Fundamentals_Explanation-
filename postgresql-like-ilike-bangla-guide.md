# PostgreSQL: LIKE এবং ILIKE --- সম্পূর্ণ বাংলা গাইড

এই README-তে PostgreSQL-এর `LIKE` এবং `ILIKE` operator একদম বেসিক থেকে
ব্যবহারিক উদাহরণসহ ব্যাখ্যা করা হয়েছে। যারা SQL শিখছেন, তারা এই গাইড অনুসরণ
করে text search ও pattern matching-এর ভিত্তি তৈরি করতে পারবেন।

## শেখার লক্ষ্য

এই অধ্যায় শেষে আপনি পারবেন:

-   `LIKE` ও `ILIKE` কী এবং কেন ব্যবহার করা হয় তা বুঝতে।
-   `%` ও `_` wildcard দিয়ে search pattern তৈরি করতে।
-   কোনো text-এর শুরু, শেষ বা মাঝখানে নির্দিষ্ট শব্দ খুঁজতে।
-   `LIKE` ও `ILIKE`-এর পার্থক্য বুঝতে।
-   বাস্তব টেবিলে search query লিখতে।
-   সাধারণ ভুল শনাক্ত ও সংশোধন করতে।

------------------------------------------------------------------------

## ১. Pattern Matching কী?

ধরুন, `students` নামে একটি table আছে। সেখানে হাজারো শিক্ষার্থীর নাম সংরক্ষিত
আছে। আপনি এমন শিক্ষার্থীদের খুঁজতে চান যাদের first name `A` দিয়ে শুরু হয়েছে।

সাধারণ equality operator (`=`) দিয়ে নির্দিষ্ট সম্পূর্ণ text খোঁজা যায়:

``` sql
SELECT *
FROM students
WHERE f_name = 'Ahmed';
```

কিন্তু `A` দিয়ে শুরু হওয়া সব নাম খুঁজতে হলে pattern matching দরকার।
PostgreSQL-এ এ কাজের জন্য `LIKE` এবং `ILIKE` ব্যবহার করা হয়।

## ২. LIKE কী?

`LIKE` হলো SQL pattern matching operator। এটি কোনো text নির্দিষ্ট
pattern-এর সঙ্গে মেলে কি না তা পরীক্ষা করে।

**Syntax:**

``` sql
SELECT column_name
FROM table_name
WHERE column_name LIKE 'pattern';
```

উদাহরণ:

``` sql
SELECT *
FROM students
WHERE f_name LIKE 'A%';
```

এটি `A` দিয়ে শুরু হওয়া নাম খুঁজবে। যেমন `Ahmed`, `Arafat`, `Abir`।

### LIKE case-sensitive

PostgreSQL-এ `LIKE` বড় হাতের ও ছোট হাতের অক্ষর আলাদা হিসেবে বিবেচনা করে।

``` sql
SELECT *
FROM students
WHERE f_name LIKE 'a%';
```

এখানে lowercase `a` দিয়ে শুরু হওয়া নাম match করবে; uppercase `A` দিয়ে শুরু
হওয়া নাম match করবে না।

------------------------------------------------------------------------

## ৩. Wildcard কী?

Pattern matching-এ wildcard হলো এমন বিশেষ চিহ্ন, যা এক বা একাধিক
character-এর জায়গা নির্দেশ করে। `LIKE` এবং `ILIKE`-এর সঙ্গে প্রধানত দুটি
wildcard ব্যবহার করা হয়।

### ৩.১ Percent (`%`)

`%` শূন্য, একটি অথবা একাধিক যেকোনো character-এর সঙ্গে match করে।

  Pattern     অর্থ                               উদাহরণ
  ----------- --------------------------------- --------------------
  `'A%'`      A দিয়ে শুরু                         Ahmed, Abir
  `'%n'`      n দিয়ে শেষ                        Hasan, Imran
  `'%rah%'`   যেকোনো জায়গায় rah আছে             Rahman, Abdurrahim
  `'A%n'`     A দিয়ে শুরু এবং n দিয়ে শেষ          Arman
  `'%'`       যেকোনো text, এমনকি empty text-ও   বিভিন্ন text

**মনে রাখুন:** `%`-এর আগে বা পরে কিছু না থাকলে pattern-এর অবস্থান বদলে যায়।

### ৩.২ Underscore (`_`)

`_` ঠিক একটি character-এর সঙ্গে match করে।

  Pattern     অর্থ                          উদাহরণ
  ----------- ---------------------------- --------------
  `'A_'`      A-এর পরে ঠিক ১টি character   Al, Am
  `'_a%'`     দ্বিতীয় character a           Rahim, Sakib
  `'_____'`   ঠিক ৫টি character            Rahim, Sohan
  `'A__'`     A-এর পরে ঠিক ২টি character   Ali

উদাহরণ:

``` sql
SELECT *
FROM students
WHERE f_name LIKE '_a%';
```

এখানে প্রথম character যেকোনো কিছু হতে পারে, দ্বিতীয় character অবশ্যই `a` হতে
হবে, এরপর শূন্য বা একাধিক character থাকতে পারে।

আরেকটি উদাহরণ:

``` sql
SELECT *
FROM students
WHERE f_name LIKE '_____';
```

এটি ঠিক পাঁচটি character-যুক্ত নাম খুঁজবে।

------------------------------------------------------------------------

## ৪. LIKE দিয়ে বাস্তব Query

ধরা যাক, `students` table-এর columns:

-   `id`
-   `f_name`
-   `l_name`
-   `age`
-   `gender`
-   `country`

### ৪.১ নির্দিষ্ট অক্ষর দিয়ে শুরু

``` sql
SELECT *
FROM students
WHERE f_name LIKE 'A%';
```

### ৪.২ নির্দিষ্ট অক্ষর দিয়ে শেষ

``` sql
SELECT *
FROM students
WHERE f_name LIKE '%n';
```

### ৪.৩ text-এর মধ্যে কোনো শব্দ বা অক্ষর আছে

``` sql
SELECT *
FROM students
WHERE f_name LIKE '%rah%';
```

এটি `rah` দিয়ে শুরু বা শেষ হওয়া বাধ্যতামূলক করে না; নামের যেকোনো জায়গায়
`rah` থাকলেই match করবে।

### ৪.৪ দ্বিতীয় character নির্দিষ্ট

``` sql
SELECT *
FROM students
WHERE f_name LIKE '_a%';
```

### ৪.৫ Last name নির্দিষ্ট অক্ষর দিয়ে শুরু

``` sql
SELECT *
FROM students
WHERE l_name LIKE 'S%';
```

------------------------------------------------------------------------

## ৫. ILIKE কী?

`ILIKE` PostgreSQL-এর case-insensitive pattern matching operator। অর্থাৎ
uppercase ও lowercase অক্ষরের পার্থক্য উপেক্ষা করে pattern match করে।

উদাহরণ:

``` sql
SELECT *
FROM students
WHERE f_name ILIKE 'a%';
```

এটি `Ahmed`, `ahmed`, `ARAFAT`, `arafat`---এ ধরনের নামের ক্ষেত্রে `a` বা
`A` দিয়ে শুরু হওয়া নাম match করতে পারে।

`ILIKE`-এর wildcard-ও `LIKE`-এর মতোই:

``` sql
-- নামের মধ্যে "rah" আছে
SELECT *
FROM students
WHERE f_name ILIKE '%rah%';

-- নাম "s" দিয়ে শুরু
SELECT *
FROM students
WHERE l_name ILIKE 's%';

-- country-এর মধ্যে "land" আছে
SELECT *
FROM students
WHERE country ILIKE '%land%';
```

**গুরুত্বপূর্ণ:** `ILIKE` PostgreSQL-এর operator। অন্য database system-এ একই
syntax নাও থাকতে পারে।

------------------------------------------------------------------------

## ৬. LIKE বনাম ILIKE

  বিষয়                  LIKE        ILIKE
  --------------------- ----------- ---------------
  Pattern matching      করে         করে
  Case-sensitive        হ্যাঁ         না
  `A` ও `a`             আলাদা       একইভাবে match
  `%` wildcard          সমর্থন করে   সমর্থন করে
  `_` wildcard          সমর্থন করে   সমর্থন করে
  PostgreSQL-এ ব্যবহার   হ্যাঁ         হ্যাঁ

একই data-তে পার্থক্য:

``` sql
-- শুধু uppercase A দিয়ে শুরু হওয়া নাম
SELECT *
FROM students
WHERE f_name LIKE 'A%';

-- uppercase A অথবা lowercase a দিয়ে শুরু হওয়া নাম
SELECT *
FROM students
WHERE f_name ILIKE 'a%';
```

------------------------------------------------------------------------

## ৭. Pattern মনে রাখার সহজ কৌশল

  আপনি যা খুঁজবেন           Pattern
  ----------------------- ----------
  A দিয়ে শুরু               `'A%'`
  A দিয়ে শেষ              `'%A'`
  যেকোনো জায়গায় A আছে     `'%A%'`
  দ্বিতীয় character A      `'_A%'`
  ঠিক ৪টি character       `'____'`
  A দিয়ে শুরু, n দিয়ে শেষ   `'A%n'`

Pattern পড়ার সময় বাম দিক থেকে ডান দিকে চিন্তা করুন:

-   শুরুতে `%` থাকলে text-এর আগে যেকোনো character থাকতে পারে।
-   শেষে `%` থাকলে text-এর পরে যেকোনো character থাকতে পারে।
-   `_` যে জায়গায় থাকবে, সেখানে ঠিক একটি character থাকতে হবে।

------------------------------------------------------------------------

## ৮. Real-world Project Example

### ৮.১ Library Management System

বইয়ের title দিয়ে search:

``` sql
-- Programming দিয়ে শুরু
SELECT *
FROM books
WHERE title ILIKE 'programming%';

-- title-এর মধ্যে javascript আছে
SELECT *
FROM books
WHERE title ILIKE '%javascript%';

-- author-এর নামে rahman আছে
SELECT *
FROM books
WHERE author_name ILIKE '%rahman%';
```

### ৮.২ Student Management System

``` sql
-- A দিয়ে শুরু হওয়া first name
SELECT *
FROM students
WHERE f_name ILIKE 'a%';

-- Khan দিয়ে শেষ হওয়া last name
SELECT *
FROM students
WHERE l_name ILIKE '%khan';

-- country-এর মধ্যে land আছে
SELECT *
FROM students
WHERE country ILIKE '%land%';
```

### ৮.৩ একাধিক শর্তের সঙ্গে ব্যবহার

`LIKE` বা `ILIKE`-কে `AND` এবং `OR`-এর সঙ্গে ব্যবহার করা যায়।

``` sql
SELECT *
FROM students
WHERE country = 'Bangladesh'
  AND f_name ILIKE 'a%';
```

বাংলাদেশের এমন শিক্ষার্থী দেখাবে যাদের first name `A` বা `a` দিয়ে শুরু।

``` sql
SELECT *
FROM students
WHERE f_name ILIKE 'a%'
   OR l_name ILIKE 'khan%';
```

যাদের first name A দিয়ে শুরু অথবা last name Khan দিয়ে শুরু, তাদের দেখাবে।

------------------------------------------------------------------------

## ৯. Common Mistakes

### ভুল ১: wildcard ছাড়া শুরু হওয়া নাম খোঁজা

``` sql
SELECT *
FROM students
WHERE f_name LIKE 'A';
```

এটি শুধু `A`-এর সঙ্গে হুবহু মেলা text খুঁজবে। A দিয়ে শুরু হওয়া সব নাম নয়।

সঠিক:

``` sql
SELECT *
FROM students
WHERE f_name LIKE 'A%';
```

### ভুল ২: text-এর মধ্যে শব্দ খুঁজতে `%` দুই পাশে না দেওয়া

``` sql
WHERE f_name LIKE '%rah';
```

এটি `rah` দিয়ে শেষ হওয়া নাম খুঁজবে।

নামের যেকোনো জায়গায় `rah` খুঁজতে:

``` sql
WHERE f_name LIKE '%rah%';
```

### ভুল ৩: `=` দিয়ে wildcard ব্যবহার

``` sql
WHERE f_name = '%A%';
```

`=` wildcard pattern matching করে না। ব্যবহার করুন:

``` sql
WHERE f_name LIKE '%A%';
```

### ভুল ৪: LIKE ও ILIKE-এর case sensitivity ভুলে যাওয়া

``` sql
WHERE f_name LIKE 'a%';
```

এটি uppercase `A`-এর সঙ্গে একইভাবে match করবে না। দুই case-ই খুঁজতে:

``` sql
WHERE f_name ILIKE 'a%';
```

### ভুল ৫: ভুল column ব্যবহার

যদি প্রশ্নে `f_name` বলা হয়, তাহলে `l_name` ব্যবহার করলে query syntax ঠিক
হলেও ফলাফল ভুল হবে। Query লেখার আগে কোন column search করতে বলা হয়েছে তা
মিলিয়ে নিন।

------------------------------------------------------------------------

## ১০. NULL সম্পর্কে গুরুত্বপূর্ণ কথা

যদি `f_name`-এর মান `NULL` হয়, তাহলে `LIKE` বা `ILIKE` দিয়ে সেই row
match হবে না। কারণ `NULL` সাধারণ text value নয়।

NULL value খুঁজতে আলাদা করে লিখতে হয়:

``` sql
SELECT *
FROM students
WHERE f_name IS NULL;
```

NULL বাদ দিয়ে non-NULL নাম খুঁজতে:

``` sql
SELECT *
FROM students
WHERE f_name IS NOT NULL;
```

------------------------------------------------------------------------

## ১১. Performance ও Project Tips

`LIKE` ও `ILIKE` search API তৈরিতে কাজে লাগে। তবে বড় database-এ search
query-এর performance বিবেচনা করতে হবে।

উদাহরণ:

``` sql
SELECT *
FROM books
WHERE title ILIKE '%javascript%';
```

শুরুতে `%` থাকলে সাধারণ B-tree index অনেক ক্ষেত্রে কার্যকরভাবে ব্যবহার করা যায়
না। বড় dataset-এ PostgreSQL-এর `pg_trgm` extension এবং trigram index
substring search দ্রুত করতে সাহায্য করতে পারে।

প্রয়োজন হলে:

``` sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE INDEX books_title_trgm_idx
ON books
USING GIN (title gin_trgm_ops);
```

তারপর query:

``` sql
SELECT *
FROM books
WHERE title ILIKE '%javascript%';
```

Index ব্যবহার হবে কি না তা PostgreSQL query planner এবং table-এর আকারসহ
বিভিন্ন বিষয়ের ওপর নির্ভর করে। `EXPLAIN ANALYZE` দিয়ে query plan পরীক্ষা
করা যায়।

**শুরুতে index নিয়ে চিন্তা না করে pattern matching ভালোভাবে বুঝুন।** বাস্তব
project বড় হলে performance optimization শিখবেন।

------------------------------------------------------------------------

## ১২. Express + PostgreSQL Search API Example

Node.js, Express, TypeScript এবং `pg` ব্যবহার করে user-এর দেওয়া search
text দিয়ে বই খোঁজার একটি নিরাপদ উদাহরণ:

``` ts
const searchTerm = "javascript";

const result = await pool.query(
  `SELECT *
   FROM books
   WHERE title ILIKE $1`,
  [`%${searchTerm}%`]
);

console.log(result.rows);
```

এখানে `$1` হলো parameter placeholder। User input সরাসরি SQL string-এর
মধ্যে বসানো হয়নি, তাই parameterized query ব্যবহার করা হয়েছে।

**সতর্কতা:** Parameterized query SQL injection ঝুঁকি কমায়, কিন্তু `%` এবং `_`
user input-এ থাকলে সেগুলো wildcard হিসেবেই কাজ করবে। User input-কে
literal text হিসেবে খুঁজতে চাইলে এই wildcard character-গুলো escape করার
আলাদা ব্যবস্থা করতে হবে।

------------------------------------------------------------------------

## ১৩. Practice Assignment

নিচের প্রতিটি কাজের জন্য নিজে SQL query লিখুন। ধরে নেওয়া হয়েছে `students`
table-এ `f_name`, `l_name` এবং `country` column আছে।

1.  যেসব শিক্ষার্থীর `f_name` `A` দিয়ে শুরু হয়েছে তাদের বের করুন।
2.  যেসব শিক্ষার্থীর `f_name` `n` দিয়ে শেষ হয়েছে তাদের বের করুন।
3.  যাদের `f_name`-এর মধ্যে `rah` রয়েছে তাদের বের করুন।
4.  যাদের `f_name`-এর দ্বিতীয় character `a` তাদের বের করুন।
5.  যাদের `l_name` `S` দিয়ে শুরু হয়েছে, `LIKE` ব্যবহার করে বের করুন।
6.  যাদের `f_name` `a` দিয়ে শুরু হয়েছে, `ILIKE` ব্যবহার করে বের করুন।
7.  যাদের `country`-এর মধ্যে `land` রয়েছে, `ILIKE` ব্যবহার করে বের করুন।
8.  যাদের `f_name`-এ ঠিক ৫টি character রয়েছে, wildcard ব্যবহার করে বের
    করুন।

### নিজেকে যাচাই করার জন্য Quiz

**প্রশ্ন ১:** `LIKE 'A%'` কী খুঁজবে?

**প্রশ্ন ২:** `LIKE '%A'` এবং `LIKE '%A%'`-এর পার্থক্য কী?

**প্রশ্ন ৩:** `_` wildcard কয়টি character match করে?

**প্রশ্ন ৪:** `LIKE` এবং `ILIKE`-এর মূল পার্থক্য কী?

**প্রশ্ন ৫:** `ILIKE '%book%'` কী ধরনের text খুঁজবে?

### Assignment-এর উত্তর যাচাই করার নিয়ম

-   প্রথমে নিজে query লিখুন।
-   তারপর query চালিয়ে ফলাফল দেখুন।
-   pattern-এর প্রতিটি অংশ কী বোঝায় তা ব্যাখ্যা করার চেষ্টা করুন।
-   ভুল হলে শুধু syntax নয়, pattern-এর অর্থও পরীক্ষা করুন।

------------------------------------------------------------------------

## ১৪. Quick Revision

-   `LIKE` = case-sensitive pattern matching।
-   `ILIKE` = case-insensitive pattern matching (PostgreSQL)।
-   `%` = শূন্য বা একাধিক character।
-   `_` = ঠিক একটি character।
-   `'A%'` = A দিয়ে শুরু।
-   `'%A'` = A দিয়ে শেষ।
-   `'%A%'` = যেকোনো জায়গায় A আছে।
-   `'_A%'` = দ্বিতীয় character A।
-   `'_____'` = ঠিক পাঁচটি character।

## উপসংহার

`LIKE` এবং `ILIKE` হলো PostgreSQL-এ text search শেখার গুরুত্বপূর্ণ ভিত্তি।
এগুলো বুঝতে পারলে Student Search, Book Search, User Search এবং অন্যান্য
search feature তৈরি করা সহজ হবে।

শুধু pattern মুখস্থ না করে `%` ও `_` কীভাবে কাজ করে তা বুঝে query অনুশীলন করুন।
