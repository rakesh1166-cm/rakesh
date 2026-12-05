# SUBJECT 4: DBMS, SQL AND TRANSACTIONS

How each answer is written: Definition -> 1 to 3 simple lines (the line you can say directly in interview) Example    -> a real-life example that connects to the definition Then code / calculation / table wherever the question asks for it.

## INDEX - ALL QUESTIONS AND FOLLOW-UP FAQs

- **Q17.** Draw an ER diagram for a college course-registration system with students, courses, and enrollments. Identify cardinalities and map the relationships to relational tables.

- **Q18.** Explain 1NF, 2NF, and 3NF using an enrollment table that initially stores student, course, and instructor details together. State the functional dependencies you assume and show the decomposition.
  - **FAQ 18.1** -- Explain 1NF, 2NF, and 3NF with simple real-life scenarios that are easy to understand.
  - **FAQ 18.2** -- When do we actually need normalization, and when do we NOT normalize? How do I quickly check which normal form is broken?
  - **FAQ 18.3** -- Give real-life examples of OLTP and OLAP. Why is OLAP needed in today's era?
  - **FAQ 18.4** -- What is normalization in a simple way? Define insertion, update, and deletion anomalies with an example in a simple way. How does normalization handle these anomalies, and how do 1NF, 2NF, and 3NF each help remove them?
  - **FAQ 18.5** -- What are super keys, primary keys, candidate keys, and foreign keys in a database? Use a real-life example to explain a composite key and what "depends on the whole key" means in 2NF.

- **Q19.** Given Booking(id, customer_id, city, amount, status), write SQL to show each city's confirmed booking count and total confirmed revenue. Include only cities with at least five confirmed bookings. Explain WHERE versus HAVING.

- **Q20.** Explain ACID using a seat-booking transaction. Show how rollback and concurrency control help when two customers attempt to book the same seat.

- **Q21.** Explain dirty reads, non-repeatable reads, and phantom reads using transaction timelines. Discuss how isolation levels address them.

- **Q22.** Explain how a B-tree index can speed up a database lookup. For a composite index on (city, booking_date), discuss which queries can benefit and what the index costs on writes.

- **Q23.** What is indexing? What are the types of indexes? Why do we need clustered and non-clustered indexing if we already have "normal" indexing? Explain simply with a real-life example, and compare normal / clustered / non-clustered indexing.

- **Q24.** Practically, step by step, how do you CREATE a normal index, then a clustered index, then a non-clustered index - and how do you CHECK, with a query, whether each one was actually applied? (MySQL/MariaDB + InnoDB, the engine used throughout)
  - **FAQ 24.1** -- When creating a clustered index in InnoDB, can you use a column other than id as the primary key? What conditions must that column's values satisfy?
  - **FAQ 24.2** -- When creating a normal index on the bookings table, should I choose id, city, or another column? How do I decide?
  - **FAQ 24.3** -- When creating a non-clustered index, what criteria should I use to choose the column or columns?

- **Q25.** What is the difference between DELETE, TRUNCATE, and DROP?

### Q17. Draw an ER diagram for a college course-registration system with students, courses, and enrollments. Identify cardinalities and map the relationships to relational tables.

#### ER (Entity-Relationship) diagram

**Definition:** A picture of the database design showing entities (things), their attributes (details), and the relationships between them.
**Example:** Before building a college ERP, we draw Student, Course, and how they are connected - like an architect's plan before construction.

#### Entity

**Definition:** A real-world object about which we store data. Drawn as a rectangle.
**Example:** STUDENT, COURSE.

#### Attribute

**Definition:** A property of an entity. Drawn as an oval; the primary key is underlined.
**Example:** student_id, name, email for a student.

#### Relationship

**Definition:** An association between entities. Drawn as a diamond.
**Example:** A student ENROLLS IN a course.

#### Cardinality

**Definition:** How many instances of one entity can be related to how many of another: 1:1, 1:N, or M:N.
**Example:** One student enrolls in many courses, and one course has many students -> M:N.

ER diagram:

```text
      (student_id) (name) (email) (dept)        (course_id) (title) (credits)
            \        |      |      /                  \        |      /
          +-------------------------+             +----------------------+
          |         STUDENT         |             |        COURSE        |
          +-------------------------+             +----------------------+
                      |  M                                N  |
                      |          /-----------------\         |
                      +---------<    ENROLLS IN     >--------+
                                 \-----------------/
                                   (semester) (grade)
```

Optional extension:  INSTRUCTOR  1 ---< TEACHES >--- N  COURSE

Cardinalities: STUDENT  - ENROLLS IN - COURSE  : M:N (many-to-many) ENROLLS IN has its own attributes: semester, grade (they belong to the pair student + course, not to either one alone). Participation: a course may have zero students (partial); every enrollment must have one student and one course (total).
**INSTRUCTOR - TEACHES - COURSE:** 1:N (one instructor, many courses).

Mapping rules:
- Each strong entity -> its own table.
- 1:N relationship   -> put the primary key of the "1" side as a foreign key in the "N" side.
- M:N relationship   -> create a separate table whose key is made of both primary keys (plus the relationship's attributes).

Relational tables: STUDENT(student_id PK, name, email, dept) INSTRUCTOR(instructor_id PK, name, dept) COURSE(course_id PK, title, credits, instructor_id FK -> INSTRUCTOR) ENROLLMENT(student_id FK -> STUDENT, course_id  FK -> COURSE, semester, grade, PRIMARY KEY (student_id, course_id, semester))

SQL: CREATE TABLE enrollment ( student_id INT REFERENCES student(student_id), course_id  VARCHAR(10) REFERENCES course(course_id), semester   VARCHAR(10), grade      CHAR(2), PRIMARY KEY (student_id, course_id, semester) );

Key point: the M:N relationship becomes two 1:N relationships
(STUDENT 1:N ENROLLMENT and COURSE 1:N ENROLLMENT).

### Q18. Explain 1NF, 2NF, and 3NF using an enrollment table that initially stores student, course, and instructor details together. State the functional dependencies you assume and show the decomposition.

#### Normalization

**Definition:** Organising tables to remove duplicate data and avoid insert, update, and delete anomalies.
**Example:** If an instructor's name is stored in 500 enrollment rows, changing it means updating 500 rows - normalization stores it once.

#### Functional dependency (FD)

**Definition:** A -> B means if you know A, you know exactly one value of B.
**Example:** roll_no -> student_name (one roll number = one name).

Starting (unnormalized) table: ENROLL(student_id, student_name, course_id, course_title, instructor_id, instructor_name, grade)

| 101 | Ravi | CS101, CS102 | DBMS, OS | I1, I2 | Rao, Devi | A, B |
|---|---|---|---|---|---|---|
| 102 | Priya | CS101 | DBMS | I1 | Rao | A |

Assumed functional dependencies: student_id            -> student_name course_id             -> course_title, instructor_id instructor_id         -> instructor_name (student_id,course_id)-> grade Candidate key: (student_id, course_id) (Assumption: each course is taught by one instructor.)

Anomalies in this design:
**Update:** Rao's name is repeated - change it in one row, forget others.
**Insert:** Cannot add a new course until some student enrolls.
**Delete:** If the last student drops CS102, we lose who teaches it.

1NF — Each cell holds one value, and the table has no repeating groups.
2NF — Be in 1NF. Each non-key column (a column outside the key) must depend on the whole key (all columns of the primary key).
3NF — Be in 2NF. Each non-key column must depend directly on the primary key, without depending on another non-key column.

#### 1NF (First Normal Form)

**Definition:** Every cell holds a single (atomic) value - no lists or repeating groups.
**Example:** "CS101, CS102" in one cell breaks 1NF; give each course its own row.

```text
   ENROLL(student_id, student_name, course_id, course_title,
          instructor_id, instructor_name, grade)
   101 | Ravi  | CS101 | DBMS | I1 | Rao  | A
   101 | Ravi  | CS102 | OS   | I2 | Devi | B
   102 | Priya | CS101 | DBMS | I1 | Rao  | A
```

#### 2NF (Second Normal Form)

**Definition:** In 1NF, and every non-key column depends on the WHOLE primary key, not just part of it (no partial dependency).
**Example:** student_name depends only on student_id (part of the key), so it must move to its own table.

Partial dependencies: student_id -> student_name                   (part of key) course_id  -> course_title, instructor_id, instructor_name                (part of key)
Decompose: STUDENT(student_id PK, student_name) COURSE(course_id PK, course_title, instructor_id, instructor_name) ENROLLMENT(student_id, course_id, grade)   PK = (student_id, course_id)

#### 3NF (Third Normal Form)

**Definition:** In 2NF, and no non-key column depends on another non-key column (no transitive dependency).
**Example:** In COURSE, course_id -> instructor_id -> instructor_name; instructor_name depends on the key only through instructor_id.

Decompose COURSE: COURSE(course_id PK, course_title, instructor_id FK) INSTRUCTOR(instructor_id PK, instructor_name)

Final 3NF schema: STUDENT(student_id PK, student_name) COURSE(course_id PK, course_title, instructor_id FK) INSTRUCTOR(instructor_id PK, instructor_name) ENROLLMENT(student_id FK, course_id FK, grade, PK(student_id, course_id))

Easy way to remember: every non-key column must depend on
"the key (1NF), the whole key (2NF), and nothing but the key (3NF)".

##### Q18 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 18.1** -- Explain 1NF, 2NF, and 3NF with simple real-life scenarios that are easy to understand.

#### Why normalize at all (one-line idea)

**Definition:** Store each fact in ONLY ONE place, so it can never become different in two places.
**Simple:** Don't repeat the same information again and again.
**Example:** Your college address is printed once on the ID card design, not hand-written separately on every student's card - if the address changes, only one design changes.

--- 1NF - one value per cell ---------------------------------------------------

#### 1NF (First Normal Form)

**Definition:** Every cell must hold ONE value. No lists, no comma-separated values, no repeating columns like phone1, phone2, phone3.
**Simple:** One box = one value.
**Example:** Phone contacts - you save each number as a separate entry, not "9876543210, 9123456780" squeezed into one field.

Scenario - college club members:

NOT in 1NF:
```text
   member_id | name  | phones
   ----------+-------+--------------------------
   1         | Ravi  | 9876543210, 9123456780
   2         | Sita  | 9000011111
```

**Problem:** "Find who owns 9123456780" needs string searching (LIKE '%..%'); you cannot sort, index, or update one number easily.

In 1NF (separate row / table for each phone):
MEMBER(member_id, name)          MEMBER_PHONE(member_id, phone)
1 | Ravi                         1 | 9876543210
2 | Sita                         1 | 9123456780 2 | 9000011111

When needed: whenever a column holds a LIST of things (skills, phone
numbers, subjects, tags, items in an order).

--- 2NF - depend on the WHOLE key ---------------------------------------------

#### 2NF (Second Normal Form)

**Definition:** Table is in 1NF, and every non-key column depends on the WHOLE primary key - not on just one part of a composite key.
**Simple:** If the key has two parts, each column must need BOTH parts.
**Example:** In a food-delivery order, "quantity" needs both the order and the item (how many Biryanis in order 1?), but "item price" needs only the item - so price does not belong in the order line.

Scenario - Swiggy/Zomato style order lines (key = order_id + item_id):

```text
   NOT in 2NF:
   order_id | item_id | item_name | price | qty
   ---------+---------+-----------+-------+-----
   1        | I1      | Biryani   | 250   | 2
   1        | I2      | Coke      | 40    | 1
   2        | I1      | Biryani   | 250   | 1
   3        | I1      | Biryani   | 250   | 3
```

Partial dependency: item_id -> item_name, price  (only PART of the key)
**Problem:** "Biryani, 250" repeats in every order. Restaurant raises the price to 270 -> must update every row; miss one row and the menu shows two prices.

In 2NF:
ITEM(item_id PK, item_name, price)    ORDER_ITEM(order_id, item_id, qty)
I1 | Biryani | 250                    1 | I1 | 2
I2 | Coke    | 40                     1 | I2 | 1 2 | I1 | 1 3 | I1 | 3

Tested in SQLite - price change Biryani 250 -> 270:
**Not normalized:** UPDATE touched 3 rows (one per order line)
**Normalized:** UPDATE touched 1 row  (ITEM table only)

Interviewer bonus point: in a real order system, the price PAID is stored
in the order line as "price_at_order_time" - that is a different fact
(history), so it is allowed. The CURRENT menu price lives only in ITEM.

When needed: only when the table has a COMPOSITE primary key (two or more
columns). A 1NF table with a single-column key is automatically in 2NF.

--- 3NF - nothing but the key -------------------------------------------------

#### 3NF (Third Normal Form)

**Definition:** Table is in 2NF, and no non-key column depends on ANOTHER non-key column (no transitive dependency: key -> A -> B).
**Simple:** Every column must describe the KEY directly, not describe some other column.
**Example:** A customer's city is decided by their PIN code, not by the customer - so city should be stored with the PIN code, not with every customer.

Scenario - e-commerce customers (key = customer_id):

```text
   NOT in 3NF:
   customer_id | name  | pincode | city      | state
   ------------+-------+---------+-----------+-----------
   C1          | Ravi  | 500075  | Hyderabad | Telangana
   C2          | Sita  | 500075  | Hyderabad | Telangana
   C3          | Arun  | 560001  | Bengaluru | Karnataka
```

Transitive dependency: customer_id -> pincode -> city, state
**Problems:** - "Hyderabad, Telangana" repeats for every customer of 500075.
- Someone types "Hydrabad" for one customer -> same PIN code, two city names (inconsistent data).
- Cannot store a new PIN code's city until a customer from there signs up.

In 3NF:
CUSTOMER(customer_id PK, name, pincode FK)   PINCODE(pincode PK, city, state)
C1 | Ravi | 500075                           500075 | Hyderabad | Telangana
C2 | Sita | 500075                           560001 | Bengaluru | Karnataka
C3 | Arun | 560001

Another common 3NF example: EMPLOYEE(emp_id, name, dept_id, dept_name)
-> dept_name depends on dept_id, not on emp_id -> move it to
DEPARTMENT(dept_id, dept_name).

When needed: whenever one non-key column decides another non-key column
(pincode -> city, dept_id -> dept_name, product_id -> category_name).

```text
Summary table:
   Form | Rule (simple words)                 | Problem it removes        | Real-life scenario
   -----+-------------------------------------+---------------------------+---------------------------
   1NF  | One value per cell; no lists        | Can't search / update one | Many phone numbers in one
        |                                     | value inside a list       | field
   2NF  | Columns depend on the WHOLE         | Same item details repeated| Item name & price repeated
        | composite key                       | in every order line       | in every order
   3NF  | Columns depend ONLY on the key, not | Same city repeated per    | City/state stored with
        | on another non-key column           | customer; typos differ    | every customer instead of
        |                                     |                           | with the PIN code
```

**FAQ 18.2** -- When do we actually need normalization, and when do we NOT normalize? How do I quickly check which normal form is broken?

#### When normalization is needed

**Definition:** Normalize when the database is mainly used to INSERT, UPDATE, and DELETE data (day-to-day transactions), because repeated data causes wrong and inconsistent results there.
**Simple:** If data changes often, store each fact once - normalize.
**Example:** Banking, college ERP, railway booking, hospital records, e-commerce orders - data is updated every second, so a mistake in one copy is dangerous.

```text
   Symptom you see in a table                       | Broken form | Fix
   -------------------------------------------------+-------------+-----------------------------
   A cell has a list: "Java, Python, SQL"           | 1NF         | One row per value / child
                                                    |             | table
   Columns like subject1, subject2, subject3        | 1NF         | Separate table with one row
                                                    |             | per subject
   Key has 2 parts and a column needs only one part | 2NF         | Move that column to a table
   (item price in order lines)                      |             | of that part (ITEM)
   A non-key column decides another non-key column  | 3NF         | Move them to their own table
   (pincode -> city, dept_id -> dept_name)          |             | (PINCODE, DEPARTMENT)
   Changing one fact needs updating many rows       | 2NF / 3NF   | Store the fact once
   Can't add X until Y exists (new course without   | 2NF / 3NF   | Give X its own table
   a student)                                       |             |
   Deleting one row loses unrelated information     | 2NF / 3NF   | Give that information its
   (last student drops -> instructor info lost)     |             | own table
```

Quick 3-question check:
1. Does any cell contain more than one value?           -> fix 1NF
2. Is the key made of 2+ columns, and does any column depend on only part of it?                           -> fix 2NF
3. Does any non-key column depend on another non-key column?                                              -> fix 3NF

#### When we do NOT normalize (denormalization) - frequently asked

**Definition:** Denormalization means intentionally keeping some repeated data to make READS faster by avoiding many JOINs.
**Simple:** For reports and dashboards that are mostly read, a little repetition is acceptable for speed.
**Example:** A monthly sales dashboard stores "city" and "product_name" directly in a big sales table, so the report runs without joining 5 tables every time.

```text
   Normalize (OLTP - transactions)           | Denormalize (OLAP - analytics)
   ------------------------------------------+------------------------------------------
   Many inserts / updates / deletes          | Mostly reads, large reports
   Data must always be consistent            | Speed of queries matters more
   Banking, booking, ERP, orders             | Data warehouse, dashboards, BI reports,
                                             | caching, search indexes
   More tables, more JOINs                   | Fewer tables, fewer JOINs, more storage
```

Interview one-liner: "1NF removes lists from cells, 2NF removes columns
that depend on only part of a composite key, and 3NF removes columns that
depend on another non-key column. I normalize transactional databases to
avoid update, insert, and delete anomalies, and I denormalize carefully
for read-heavy reporting where JOINs become too slow."

**FAQ 18.3** -- Give real-life examples of OLTP and OLAP. Why is OLAP needed in today's era?

#### OLTP (Online Transaction Processing)

**Definition:** A system that handles many small, fast, day-to-day transactions - insert, update, delete one record at a time - and must always be correct and up to date.
**Simple:** OLTP = RUNNING the business, one transaction at a time.
**Example:** Paying Rs.50 to a tea stall by UPI - your balance is checked, Rs.50 is deducted, the shop gets Rs.50 - all in about a second, and it must never go wrong.

Real-life OLTP examples:
- UPI / Google Pay / PhonePe payment
- ATM cash withdrawal, bank fund transfer
- IRCTC train ticket booking, BookMyShow seat booking
- Swiggy / Zomato placing an order and updating its status
- Flipkart / Amazon "Add to cart" and "Place order"
- College ERP: fee payment, attendance entry, exam registration
- Hospital: registering a patient, booking an appointment

#### OLAP (Online Analytical Processing)

**Definition:** A system that analyses LARGE amounts of historical data to answer business questions - summaries, trends, comparisons - using big read-only queries (GROUP BY, SUM, AVG).
**Simple:** OLAP = UNDERSTANDING the business, by looking at all the data together.
**Example:** At month end, the bank asks "Which city had the most UPI transactions this year, and on which days?" - this scans crores of past transactions; nobody is paying anything now.

Real-life OLAP examples:
- Flipkart Big Billion Days: sales by city, category, hour; which products to stock more next year
- Banks: fraud patterns, loan default trends, branch performance
- Netflix / YouTube / Spotify: what users watch, to recommend and to decide which shows to make
- Swiggy / Zomato: which cuisine sells most in which area and time -> offers and restaurant partnerships
- College: 5-year pass percentage by subject, faculty, and section (NAAC / NBA reports)
- Hospitals / government: disease trends by district and season
- Retail (DMart, Reliance): festival demand forecast, store-wise sales

#### Same company, two systems - Swiggy example

OLTP query (one customer, right now):

BEGIN;
INSERT INTO orders VALUES (10001, 'C42', 'Hyderabad', 'Biryani', 'Fri', 320, 'PLACED');
UPDATE orders SET status = 'OUT_FOR_DELIVERY' WHERE order_id = 10001;
COMMIT;
-- touches 1 row, takes milliseconds

OLAP query (whole business, past data):

SELECT city, cuisine, COUNT(*) AS orders, SUM(amount) AS revenue
FROM orders
WHERE day = 'Fri' AND status = 'DELIVERED'
GROUP BY city, cuisine
ORDER BY revenue DESC
LIMIT 3;
-- scans ALL orders; tested on 10,000 sample orders in SQLite:
-- ('Chennai',   'Biryani', 404, 149548)
-- ('Bengaluru', 'Pizza',   383, 146746)
-- ('Hyderabad', 'Dosa',    397, 145583)
-- (sample data was random - real numbers would differ)

Business use: "Friday Biryani offer in Chennai" - a decision taken from
OLAP, and every order placed under that offer is then an OLTP
transaction.

```text
OLTP vs OLAP:
   Point            | OLTP                            | OLAP
   -----------------+---------------------------------+-------------------------------
   Purpose          | Run daily operations            | Analyse and decide
   Users            | Customers, cashiers, clerks     | Managers, analysts, data
                    | (lakhs of users)                | scientists (fewer users)
   Query type       | Small: INSERT/UPDATE/SELECT one | Big: SELECT with GROUP BY,
                    | row                             | SUM, AVG over millions of rows
   Data             | Current, latest                 | Historical (months / years)
   Speed measured   | Transactions per second,        | Query time on huge data
   as               | milliseconds                    | (seconds to minutes)
   Design           | Normalized (3NF), many tables   | Denormalized - star / snowflake
                    |                                 | schema (fact + dimension tables)
   Storage          | Row-based                       | Often column-based (reads only
                    |                                 | needed columns)
   Data size        | GBs                             | TBs to PBs
   Backup / ACID    | Critical - every transaction    | Data reloaded from OLTP;
                    | must be safe                    | mostly read-only
   Tools            | MySQL, PostgreSQL, Oracle,      | Snowflake, Google BigQuery,
                    | SQL Server                      | Amazon Redshift, Power BI,
                    |                                 | Tableau
   Real life        | UPI payment, IRCTC booking,     | Yearly sales report, fraud
                    | Swiggy order                    | trends, recommendations
```

How data flows from OLTP to OLAP:

```text
   UPI app / website / ERP           (OLTP databases - live transactions)
             |
             |  ETL / ELT every night or in real time
             |  (Extract -> clean & combine -> Load)
             v
   Data warehouse / data lake        (OLAP - history from ALL systems)
             |
             v
   Dashboards, reports, ML models    (Power BI, Tableau, Python)
```

#### Why OLAP is needed in today's era

**Definition:** Today every click, payment, and app action creates data. Companies win by making decisions from that data quickly - and OLAP is the system built to analyse huge data fast without disturbing live transactions.
**Simple:** Data is now the biggest asset; OLAP turns it into decisions.
**Example:** A kirana shop owner remembers what sells; a company with crores of customers cannot - it needs OLAP to "remember" and analyse everything.

Reasons:
1. Data explosion UPI alone handles crores of transactions daily; apps log every click. Such volume cannot be understood with Excel or simple queries.
2. Data-driven decisions Pricing, stock, offers, and hiring are decided from trends - not guesswork (e.g. stocking more umbrellas before monsoon in Mumbai).
3. Protect the live system A 10-minute report on the OLTP database would slow down payments and bookings for real customers. OLAP runs on a separate copy.
4. Combine many sources Sales (MySQL) + website clicks (logs) + marketing (Excel) + payments (API) are combined in one warehouse for a full picture.
5. History and trends OLTP keeps current data; OLAP keeps years of history for comparison (this Diwali vs last Diwali).
6. Real-time dashboards Managers watch live sales, delivery delays, and fraud alerts on dashboards instead of waiting for monthly reports.
7. AI / ML needs it Recommendation systems, demand forecasting, and fraud models are trained on historical data stored in OLAP systems / data lakes.
8. Personalisation and competition "Customers who bought this also bought ..." and personalised offers come from analysing millions of past purchases.
9. Compliance and reporting Banks report to RBI, colleges to NAAC/NBA, companies to auditors - these reports are OLAP queries over past data.
10. Cloud made it affordable BigQuery, Snowflake, and Redshift let even small startups analyse TBs of data, paying only for what they use.

Interview one-liner: "OLTP runs the business - many small, fast, correct
transactions like a UPI payment or a train booking. OLAP understands the
business - big analytical queries over historical data, like yearly sales
by city. Today OLAP is essential because data volume is huge, decisions
and AI models depend on it, and heavy analysis must not slow down the live
OLTP system."

**FAQ 18.4** -- What is normalization in a simple way? Define insertion, update, and deletion anomalies with an example in a simple way. How does normalization handle these anomalies, and how do 1NF, 2NF, and 3NF each help remove them?

#### 1. Normalization - simple definition

**Definition:** The process of organising a table's columns into smaller, well-structured tables so that each fact is stored in only ONE place, which removes insertion, update, and deletion anomalies.
**Simple:** means splitting a large table into smaller, related tables so each fact is stored once. For example, store instructor details in the instructors table and reference them from enrollments using instructor_id as a foreign key.
**Simple:** Split one messy, repeating table into clean small tables so nothing has to be written twice.
**Example:** Instead of writing the instructor's name in every row of an enrollment table, store it once in an INSTRUCTOR table and just point to it - like saving a contact once in your phone instead of retyping the number every time you message them.

Advantage of normal forms:
- Greater data integrity - a fact lives in one place, so it can't disagree with itself across rows.
- Further reduces redundancy - the same value is not stored over and over on every repeating row.
- Prevents anomalies - insertion, update, and deletion anomalies (section 2 below) become structurally impossible, not just unlikely.

#### 2. Insertion, update, and deletion anomalies - simple definition + example

Use one unnormalized table:
ENROLL(student_id, student_name, course_id, course_title, instructor_id, instructor_name, grade)

| 101 | Ravi | CS101 | DBMS | I1 | Rao | A |
|---|---|---|---|---|---|---|
| 102 | Priya | CS101 | DBMS | I1 | Rao | A |

Insertion anomaly
**Definition:** You are forced to add unrelated/unknown data, or you cannot add a fact at all, because the table mixes different things together.
**Simple:** Can't add one thing without being forced to add another.
**Example:** A new course "CS103" cannot be stored until some student actually enrolls in it - the course row has no place to exist on its own.

Update anomaly
**Definition:** The same fact is repeated in many rows, so updating it means changing every row - missing even one leaves inconsistent data.
**Simple:** One change, but many places to fix - easy to miss one.
**Example:** Instructor Rao changes his name - it must be updated in every enrollment row of CS101; forgetting one row leaves two different names for the same instructor.

Deletion anomaly
**Definition:** Deleting one row accidentally deletes another fact that had no table of its own to live in.
**Simple:** Removing one thing wrongly wipes out another thing too.
**Example:** If Ravi and Priya both drop CS101 and their rows are deleted, the fact "CS101 is taught by Rao" disappears completely, even though that information is still valid.

#### 3. How normalization handles these anomalies

**Definition:** Normalization removes anomalies by giving every independent fact its own table (STUDENT, COURSE, INSTRUCTOR), connected only by keys, so a fact is stored once and tables don't depend on unrelated data to exist.
**Simple:** One fact, one table, one copy - so there is nothing to repeat, nothing to miss, and nothing unrelated to lose.
**Example:** INSTRUCTOR(instructor_id, instructor_name) lets "CS103 -> taught by I1" be added with no student, "Rao" be renamed in one row, and all students drop a course without losing who teaches it.

#### 4. How 1NF, 2NF, 3NF each help remove these anomalies

1NF (atomic cells, no repeating groups)
**Helps with:** Insertion / update anomaly caused by lists in one cell.
**Example:** A "phones" column holding "9876543210, 9123456780" can't get a new number added cleanly or have one number corrected without touching the whole list; splitting into one row per phone fixes it.

2NF (remove partial dependency on part of a composite key)
**Helps with:** Update / insertion anomaly from repeating whole-key- independent data on every line.

**Partial dependency - simple definition:** If a table's primary key is made of two or more columns, say (A, B), and a non-key column C can be determined by only A or only B, then C is partially dependent on the key.
**Formally:** if (A, B) -> C but also A -> C (or B -> C), then C is partially dependent on (A, B).

**Example:** Consider an Enrollment table with composite primary key (StudentID, CourseID):
```text
     StudentID | CourseID | StudentName | CourseFee | Grade
     ----------+----------+-------------+-----------+------
     S1        | C10      | Riya        | 5000      | A
     S1        | C20      | Riya        | 3000      | B
     S2        | C10      | Arjun       | 5000      | A
```
- `Grade` depends on BOTH `StudentID` and `CourseID` - full dependency.
- `StudentName` depends only on `StudentID` - partial dependency.
- `CourseFee` depends only on `CourseID` - partial dependency.

So this table is NOT in 2NF.

**How to fix it:** split the table so each non-key attribute depends on the full key of its own table:
```text
     STUDENT                       COURSE                     ENROLL
     StudentID | StudentName       CourseID | CourseFee       StudentID | CourseID | Grade
     ----------+-------------      ---------+---------        ----------+----------+------
     S1        | Riya              C10      | 5000            S1        | C10      | A
     S2        | Arjun             C20      | 3000            S1        | C20      | B
                                                                S2        | C10      | A
```
Now every non-key column depends on the complete primary key of its own table, so the design is in 2NF - renaming Riya touches one row in STUDENT, and a course fee change touches one row in COURSE, instead of every enrollment line.

A second example with the same idea: item_name and price repeat on every ORDER_ITEM line (depend only on item_id, not the full order_id + item_id key); moving them to their own ITEM table means a price change updates 1 row, not every past order line, and a new item can be added with no order yet.

```text
     NOT in 2NF (key = order_id + item_id):
     order_id | item_id | item_name | price | qty
     ---------+---------+-----------+-------+-----
     1        | I1      | Biryani   | 250   | 2
     1        | I2      | Coke      | 40    | 1
     2        | I1      | Biryani   | 250   | 1
```

In 2NF:
ITEM(item_id PK, item_name, price)    ORDER_ITEM(order_id, item_id, qty)
I1 | Biryani | 250                    1 | I1 | 2
I2 | Coke    | 40                     1 | I2 | 1 2 | I1 | 1

3NF (remove transitive dependency between non-key columns)
**Helps with:** Update / deletion anomaly from one non-key column deciding another.
**Simple definition:** 3NF removes transitive dependencies, where one non-key column depends on another non-key column instead of directly on the primary key.
**Example:** instructor_name depends on instructor_id, not directly on the enrollment key; moving it to INSTRUCTOR means renaming Rao touches 1 row, and deleting the last enrollment in CS101 no longer deletes the fact that Rao teaches it.

Interview one-liner: "Normalization means storing each fact once so insert,
update, and delete operations stay safe. 1NF fixes problems caused by
multi-valued cells, 2NF fixes problems caused by columns depending on only
part of a composite key, and 3NF fixes problems caused by one non-key
column depending on another - together they remove insertion, update, and
deletion anomalies."

**FAQ 18.5** -- What are super keys, primary keys, candidate keys, and foreign keys in a database? Use a real-life example to explain a composite key and what "depends on the whole key" means in 2NF.

#### Super key

**Definition:** ANY column, or any set of columns, that can uniquely identify every row - even if it has extra columns that aren't actually needed for uniqueness.
**Simple:** Any combination that works to tell rows apart, even with some useless extra columns thrown in.
**Example:** For a student, (student_id, name) is a super key - student_id alone is already enough, name is just extra baggage riding along; (student_id, name, dept) is also a super key, and so on - endless combinations are possible.

#### Candidate key

**Definition:** Any column, or smallest group of columns, that can by itself uniquely identify every row in a table.
**Simple:** Any ID that could be used to tell rows apart - there can be more than one such ID.
**Example:** For a student, both aadhaar_number and roll_no can uniquely identify them - both are candidate keys, like how both your Aadhaar number and your passport number can each uniquely identify you.

Super key vs candidate key: a candidate key is a super key with NO
extra, unnecessary columns - the smallest (minimal) super key.
student_id is a candidate key; (student_id, name) is a super key but
NOT a candidate key, because removing "name" still keeps it unique.

#### Primary key

**Definition:** The ONE candidate key actually chosen to identify rows in the table; it cannot be NULL and cannot repeat.
**Simple:** The one ID the table officially uses, picked from the candidate keys available.
**Example:** A college chooses roll_no as the official student ID on every form, even though Aadhaar number could also have worked - roll_no becomes the primary key, Aadhaar number stays an unused candidate key.

#### Foreign key

**Definition:** A column in one table that points to the primary key of another table, linking the two tables together.
**Simple:** A column that says "this row belongs to / refers to that row in another table."
**Example:** A COURSE table has instructor_id as a foreign key pointing to INSTRUCTOR(instructor_id) - like writing a roll number on a library card to say which student the card belongs to.

#### Composite key - real-life example

**Definition:** A primary key made of TWO OR MORE columns together, used when no single column is unique by itself but the combination is.
**Simple:** Neither column alone is enough to tell rows apart - only the pair together is.
**Example:** A Swiggy/Zomato ORDER_ITEM table - item_id alone repeats (Biryani appears in many orders) and order_id alone repeats (one order has many items); only (order_id, item_id) together is unique.

ORDER_ITEM(order_id, item_id, qty)   PRIMARY KEY (order_id, item_id)
```text
   order_id | item_id | qty
   ---------+---------+-----
   1        | I1      | 2        <- order 1's Biryani
   1        | I2      | 1        <- order 1's Coke
   2        | I1      | 1        <- order 2's Biryani (same item_id as above)
```

#### "Depends on the whole key" (2NF) - what it really means

**Definition:** A column depends on the WHOLE composite key when its value needs BOTH columns of the key together to be known - not just one part of it.
**Simple:** Ask "can I know this value using only HALF the key?" - if yes, it is a partial dependency and breaks 2NF.
**Example:** In ORDER_ITEM(order_id, item_id, qty):
- qty needs BOTH order_id AND item_id ("how many Biryanis in THIS order") -> depends on the whole key -> allowed to stay.
- item_name and price need only item_id ("what is a Biryani, what does it cost") -> depends on just PART of the key -> partial dependency -> must move out to its own ITEM table to satisfy 2NF.

```text
Difference - candidate key vs composite key vs "whole key" (easy to confuse):
   Term          | Simple meaning                               | Example
   --------------+-----------------------------------------------+------------------------------------
   Candidate key | A column (or set of columns) that uniquely   | In STUDENT, both student_id and
                 | identifies a row by itself; a table can have | aadhaar_number are separate
                 | more than one.                                | candidate keys.
   Composite key | A key made of TWO OR MORE columns together - | In ENROLLMENT, (student_id,
                 | one single multi-column key, not two keys.    | course_id) together is one
                 |                                                | composite key.
   Whole key     | Not a key type - a PHRASE used in 2NF for ALL | grade depends on the whole key
                 | columns of the key taken together, to check    | because it needs BOTH student_id
                 | whether another column needs every part of it.| AND course_id; student_name
                 |                                                | depends only on student_id (part
                 |                                                | of the key), not the whole key.
```

Tabular comparison (table used: STUDENT(student_id, name, email, dept)
where student_id alone is already unique, and email is also unique alone):

```text
   Key type      | How many per  | Minimal (no   | Can repeat? | Example on STUDENT                    | Purpose
                 | table?        | extra cols)?  |             |                                        |
   --------------+---------------+---------------+-------------+----------------------------------------+---------------------------------
   Super key     | Many          | NO - may      | No (must    | student_id            <- minimal       | Any column(s) that uniquely
                 | (unlimited    | carry useless | be unique)  | (student_id, name)    <- has extra col | identify a row; extra "just in
                 | combinations) | extra columns |             | (student_id, dept)    <- has extra col | case" columns are allowed
                 |               |               |             | (student_id, name, dept, email) <- lots|
                 |               |               |             |   of extra columns, still a super key  |
   Candidate key | MORE THAN ONE | YES - exactly | No (must    | student_id   <- minimal, qualifies     | The SHORTLIST of super keys
                 | is normal -   | the minimum   | be unique)  | email        <- also minimal, qualifies| with zero wasted columns -
                 | every minimal | needed, zero  |             | (student_id, name) is NOT a candidate  | these are the only ones worth
                 | super key is  | extra         |             |   key - "name" is unnecessary weight   | choosing a primary key from
                 | a candidate   |               |             |                                        |
   Primary key   | EXACTLY ONE - | YES (it IS a  | No          | student_id   <- the ONE candidate key  | The single candidate key
                 | only one of   | candidate key)|             |   officially picked to identify rows   | actually used/declared
                 | the candidate |               |             |                                        |
                 | keys is       |               |             |                                        |
                 | chosen as PK  |               |             |                                        |
   Composite key | Can be either | Can be either | No          | (order_id, item_id) in ORDER_ITEM -     | A key (primary or candidate)
                 | PK or a       | - just means  |             |   minimal AND made of 2+ columns, so   | made of 2+ columns because no
                 | candidate key | "2+ columns"  |             |   it is composite                       | single column alone is unique
   Foreign key   | Many          | Not relevant  | Yes, can    | COURSE.instructor_id -> pointing to    | Links a row to the primary
                 |               | (not about    | repeat      | INSTRUCTOR.instructor_id               | key of another table
                 |               | uniqueness)   |             |                                        |
```

One-line test to tell super key from candidate key: remove one column
from the set - if it is STILL unique, you had a super key (with waste);
if removing any column breaks uniqueness, it was already a candidate key.

Quick nesting to remember:  Super key  ⊇  Candidate key  ⊇  Primary key
(every primary key is a candidate key; every candidate key is a super
key; but not every super key is a candidate key, because a super key is
allowed to carry extra, unnecessary columns).

### Q19. Given Booking(id, customer_id, city, amount, status), write SQL to show each city's confirmed booking count and total confirmed revenue. Include only cities with at least five confirmed bookings. Explain WHERE versus HAVING.

#### GROUP BY

**Definition:** Groups rows that have the same value in a column so we can apply aggregate functions (COUNT, SUM, AVG) to each group.
**Example:** Total sales per city.

SQL: SELECT   city, COUNT(*)    AS confirmed_bookings, SUM(amount) AS confirmed_revenue FROM     Booking WHERE    status = 'confirmed'          -- filter ROWS first GROUP BY city HAVING   COUNT(*) >= 5                 -- filter GROUPS after counting ORDER BY confirmed_revenue DESC;

#### WHERE

**Definition:** Filters individual ROWS before grouping. Cannot use aggregate functions.
**Example:** Remove cancelled / pending bookings before counting.

#### HAVING

**Definition:** Filters GROUPS after GROUP BY, using aggregate results.
**Example:** Keep only cities whose confirmed count is 5 or more.

Logical order of execution: FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> ORDER BY

Small example: Hyderabad: 6 confirmed, 2 cancelled -> WHERE keeps 6 -> 6 >= 5 -> shown
**Pune:** 4 confirmed, 3 cancelled -> WHERE keeps 4 -> 4 <  5 -> hidden
(Without WHERE, Pune would count 7 and wrongly appear.)

Common mistakes:
- WHERE COUNT(*) >= 5          -> error, aggregates not allowed in WHERE.
- HAVING status = 'confirmed'  -> wrong place; row filters belong in WHERE (also slower, because it filters late).

### Q20. Explain ACID using a seat-booking transaction. Show how rollback and concurrency control help when two customers attempt to book the same seat.

#### Transaction

**Definition:** A group of database operations that must be treated as one single unit of work.
**Alternative definition:** A transaction in a Database Management System (DBMS) is a single logical unit of work made up of one or more database operations (such as read, write, insert, update, or delete) that must execute completely or not at all.
**Example:** Booking a movie seat = mark seat booked + record payment + create ticket.

#### Atomicity

**Definition:** All steps happen, or none happen.
**Example:** If payment fails after the seat is marked booked, the seat is released - no "booked but unpaid" seat.

#### Consistency

**Definition:** A transaction takes the database from one valid state to another, obeying all rules and constraints.
**Example:** A seat can never belong to two customers; wallet balance can never go negative.

#### Isolation

**Definition:** Transactions running at the same time do not see each other's half-finished work; the result is as if they ran one after another.
**Example:** Two people booking seat 12A at the same second cannot both succeed.

#### Durability

**Definition:** Once a transaction is committed, its result survives crashes and power failures (stored using logs on disk).
**Example:** After "Booking confirmed" appears, a server restart does not lose the ticket.

Seat-booking transaction: BEGIN; SELECT status FROM seats WHERE show_id = 10 AND seat_no = '12A' FOR UPDATE;                        -- lock this seat row -- if status = 'FREE': UPDATE seats SET status = 'BOOKED', customer_id = 101 WHERE show_id = 10 AND seat_no = '12A'; INSERT INTO payments(customer_id, amount) VALUES (101, 250); COMMIT; -- on any error (payment failed, seat not free):  ROLLBACK;

#### Rollback

**Definition:** Undoing all changes made by a transaction that has not committed, using the undo log.
**Example:** Payment gateway times out -> ROLLBACK -> seat 12A becomes FREE again.

#### Concurrency control

**Definition:** Techniques (locks, timestamps, versioning) that make simultaneous transactions behave correctly.
**Example:** Only one booking can hold the lock on seat 12A at a time.

Problem without concurrency control (lost update / double booking): Time | Customer A (T1)           | Customer B (T2) -----+---------------------------+--------------------------- t1  | reads 12A = FREE          | t2  |                           | reads 12A = FREE t3  | books 12A, COMMIT         | t4  |                           | books 12A, COMMIT   <- double booking!

With locking (SELECT ... FOR UPDATE): Time | Customer A (T1)                | Customer B (T2) -----+--------------------------------+-------------------------------- t1  | locks 12A, reads FREE          | t2  |                                | tries to lock 12A -> WAITS t3  | books 12A, COMMIT (lock freed) | t4  |                                | gets lock, reads BOOKED t5  |                                | "Seat unavailable", ROLLBACK

Other safe options:
- UNIQUE constraint on (show_id, seat_no) in the tickets table - the second insert fails.
- Optimistic update:  UPDATE seats SET status='BOOKED', customer_id=102 WHERE seat_no='12A' AND status='FREE'; If 0 rows were updated, someone else got the seat first.

#### Concurrency control techniques - locks vs timestamp ordering vs versioning

```text
   Technique           | Simple rule                                          | What happens to the second request?
   ---------------------+-------------------------------------------------------+---------------------------------------------------------
   Locks                | Give one transaction exclusive access to update the  | It waits for the lock, then checks the updated seat
                        | row.                                                  | count.
   Timestamp ordering    | Assign transactions an order and reject operations    | A conflicting transaction may be rolled back and
                        | that would violate it.                                | retried.
   Versioning           | Update the row only if its version still matches the | The update fails if another request already changed
                        | version you read.                                     | the row.
```

**1. Locks - "Wait until I finish"**
1. Anjali's transaction locks the trip row using `SELECT ... FOR UPDATE` and sees 1 seat.
2. Ravi's transaction tries to lock the same row and waits.
3. Anjali's transaction saves the booking, sets the seat count to 0, and commits. The lock is released.
4. Ravi's transaction acquires the lock, sees 0 seats, and returns "Sold out."

The seat check and booking happen inside the same transaction.

**Query example (Laravel - pessimistic row locking with `lockForUpdate()`):**
```php
use Illuminate\Support\Facades\DB;

$booking = [
    'departure_id' => $departureId,
    'user_id' => $userId,
];

$result = DB::transaction(function () use ($departureId, $booking) {
    $departure = DB::table('trip_departures')
        ->where('id', $departureId)
        ->lockForUpdate()
        ->first();

    if ($departure === null || $departure->available_seats < 1) {
        return 'unavailable';
    }

    DB::table('trip_departures')
        ->where('id', $departureId)
        ->decrement('available_seats');

    DB::table('bookings')->insert($booking);

    return 'booked';
});
```
What happens: Anjali locks the row and sees one seat. Ravi's request waits for that lock. After Anjali commits, Ravi reads the updated row, sees zero seats, and returns `unavailable`.

**2. Timestamp ordering - "Follow the assigned order"**
1. Anjali's transaction gets timestamp 100. Ravi's gets 101. These numbers represent the database's assigned transaction order.
2. Both read 1 seat, but Ravi's transaction reaches the write first and commits the booking.
3. Anjali's older transaction then tries to write. Under basic timestamp ordering, the database rejects the write because a newer transaction has already written that row.
4. If Anjali's transaction retries, it reads 0 seats and returns "Sold out."

An earlier timestamp establishes the ordering rule. It gives no guarantee that the earlier request gets the seat.

**Query example (Laravel - reject an older request after a newer write):** For this single-row booking example, use an increasing database-generated number as a logical timestamp. Create a `booking_attempts` table with an auto-increment `id` and a `departure_id`, and add `last_write_ts` to `trip_departures` with a default of 0.
```php
// Allocate the request's logical timestamp before the booking transaction.
$attemptTs = DB::table('booking_attempts')->insertGetId([
    'departure_id' => $departureId,
]);

$result = DB::transaction(function () use ($departureId, $attemptTs, $booking) {
    $updated = DB::table('trip_departures')
        ->where('id', $departureId)
        ->where('available_seats', '>', 0)
        ->where('last_write_ts', '<', $attemptTs)
        ->decrement('available_seats', 1, [
            'last_write_ts' => $attemptTs,
        ]);

    if ($updated === 0) {
        return 'recheck_availability';
    }

    DB::table('bookings')->insert($booking);

    return 'booked';
});
```
What happens: Anjali gets timestamp 100 and Ravi gets 101. If Ravi's update succeeds first, the row records `last_write_ts = 101`. Anjali's older request fails the timestamp check even if another seat is still available. If you retry an older request, allocate a fresh timestamp and recheck availability.

This example enforces write ordering for one departure row. A full timestamp-ordering protocol also tracks reads and checks conflicts across all records the transaction touches.

**3. Versioning - "Has the row changed since I read it?"**
1. Both requests read 1 seat, version 5.
2. Anjali's request updates the row only if the version is still 5. It succeeds and sets the row to 0 seats, version 6.
3. Ravi's request also expects version 5. The database updates zero rows because the current version is 6.
4. Ravi's request reads the latest row and returns "Sold out."

This is optimistic locking with a version column. The version check and update happen in one database statement, so both requests cannot succeed with the same version.

**Query example (Laravel - optimistic locking with a `version` column):** Add a `version` column to `trip_departures` with a default of 0. Read the version, then save only if the row still has that version.
```php
$departure = DB::table('trip_departures')
    ->where('id', $departureId)
    ->first(['available_seats', 'version']);

if ($departure === null || $departure->available_seats < 1) {
    $result = 'unavailable';
} else {
    $result = DB::transaction(function () use ($departureId, $departure, $booking) {
        $updated = DB::table('trip_departures')
            ->where('id', $departureId)
            ->where('available_seats', '>', 0)
            ->where('version', $departure->version)
            ->decrement('available_seats', 1, [
                'version' => $departure->version + 1,
            ]);

        if ($updated === 0) {
            return 'recheck_availability';
        }

        DB::table('bookings')->insert($booking);

        return 'booked';
    });
}
```
What happens: Both requests read version 5. Anjali's update deducts the seat and advances the row to version 6. Ravi's update affects zero rows because it still expects version 5. Ravi's request then reloads the departure to check whether any seats remain.

**Quick reference - the Laravel code that does the real work, per method:**
```text
   Method                         | Main Laravel code
   --------------------------------+---------------------------------------------------------------
   1. Pessimistic locking          | ->lockForUpdate()->first()
   2. Timestamp ordering            | ->where('last_write_ts', '<', $attemptTs)->decrement('available_seats', 1, ['last_write_ts' => $attemptTs])
   3. Optimistic locking (versioning) | ->where('version', $oldVersion)->decrement('available_seats', 1, ['version' => $oldVersion + 1])
```

### Q21. Explain dirty reads, non-repeatable reads, and phantom reads using transaction timelines. Discuss how isolation levels address them.

#### Dirty read

**Definition:** A transaction reads data written by another transaction that has NOT committed yet, and that data may later be rolled back.
**Example:** You see a discount price that the shop owner typed but then cancelled.

```text
   Time | T1                             | T2
   -----+--------------------------------+------------------------------
    t1  | UPDATE price = 400 (was 500)   |
    t2  |                                | SELECT price -> 400  (dirty)
    t3  | ROLLBACK (price back to 500)   |
    t4  |                                | uses 400 - a value that never
        |                                | officially existed
```

**Real-life example (HolidayLandmark trip booking):** The trip starts with 1 available seat.

| Step | Transaction T1 | Transaction T2 |
|---|---|---|
| 1 | | Updates available seats to 0. The transaction is still open. |
| 2 | Reads 0 seats and sees the trip as sold out. | |
| 3 | | Rolls back. Available seats return to 1. |

T1 read a temporary change that T2 later rolled back. Read Committed prevents this by allowing T1 to read only committed data.

#### Non-repeatable read

**Definition:** A transaction reads the SAME row twice and gets different values, because another transaction updated and committed in between.
**Example:** You check your balance (Rs.1000), and a moment later it shows Rs.500 because a payment went through.

```text
   Time | T1                             | T2
   -----+--------------------------------+------------------------------
    t1  | SELECT balance -> 1000         |
    t2  |                                | UPDATE balance = 500; COMMIT
    t3  | SELECT balance -> 500 (changed)|
```

**Real-life example (HolidayLandmark trip booking):** Booking 501 starts with status `pending`.

| Step | Transaction T1 | Transaction T2 |
|---|---|---|
| 1 | Reads booking 501 -> `pending`. | |
| 2 | | Updates booking 501 to `confirmed` and commits. |
| 3 | Reads booking 501 again -> `confirmed`. | |

T1 read the same row twice in one transaction and got different values. Repeatable Read prevents this - for example, with InnoDB, repeated plain `SELECT` queries in the same transaction can keep reading the same snapshot.

#### Phantom read

**Definition:** A transaction runs the same query twice and gets a different SET of rows, because another transaction inserted or deleted matching rows.
**Example:** A report counts Hyderabad bookings twice and gets 5, then 6.

```text
   Time | T1                                   | T2
   -----+--------------------------------------+---------------------------
    t1  | SELECT COUNT(*) WHERE city='Hyd' -> 5|
    t2  |                                      | INSERT booking city='Hyd';
        |                                      | COMMIT
    t3  | SELECT COUNT(*) WHERE city='Hyd' -> 6|  <- a new "phantom" row
```

**Real-life example (HolidayLandmark trip booking):** Trip 42 starts with two confirmed bookings, 501 and 502.

| Step | Transaction T1 | Transaction T2 |
|---|---|---|
| 1 | Reads all confirmed bookings for trip 42 -> 501, 502. | |
| 2 | | Inserts confirmed booking 503 for trip 42 and commits. |
| 3 | Runs the same query again -> 501, 502, 503. | |

T1 ran the same filtered query twice in one transaction and got an extra row the second time - a new row "appeared" that matched the same `WHERE` condition, without T1 changing anything itself.

#### Isolation level

**Definition:** A setting that decides how much one transaction is protected from the effects of other concurrent transactions. Higher isolation = safer, but less concurrency (slower).
**Example:** A banking report needs high isolation; a "views count" on a video can live with low isolation.

```text
   Isolation level   | Dirty read | Non-repeatable read | Phantom read
   ------------------+------------+---------------------+-------------
   Read Uncommitted  | Possible   | Possible            | Possible
   Read Committed    | Prevented  | Possible            | Possible
   Repeatable Read   | Prevented  | Prevented           | Possible*
   Serializable      | Prevented  | Prevented           | Prevented
   (* per the SQL standard; MySQL InnoDB also blocks most phantoms using
      gap locks.)
```

How they work (simple view): Read Committed  - read only committed versions of rows. Repeatable Read - keep the same snapshot (or keep read locks) for the whole transaction, so rows read once don't change. Serializable    - also lock ranges / check conflicts, so results equal some one-by-one order of transactions. Defaults: PostgreSQL, Oracle, SQL Server -> Read Committed; MySQL InnoDB -> Repeatable Read. SQL: SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

### Q22. Explain how a B-tree index can speed up a database lookup. For a composite index on (city, booking_date), discuss which queries can benefit and what the index costs on writes.

#### Index

**Definition:** A separate sorted data structure that lets the database find rows quickly without scanning the whole table.
**Example:** The index at the back of a textbook - go straight to page 245 instead of reading every page.

#### B-tree (B+ tree) index

**Definition:** A balanced, multi-way search tree where keys are kept sorted and all leaves are at the same depth; databases use the B+ tree variant whose leaves are linked for range scans. Search, insert, delete are O(log n).
**Example:** A phone directory - jump to section "S", then page "Sh", then the exact name.

Why it is fast: Each node is one disk page holding hundreds of keys (high fan-out). So even 1 crore (10 million) rows need only about 3-4 levels:
**Without index:** full table scan - read every page.
**With index:** root -> internal -> leaf -> row = about 3-4 page reads.

[ Delhi | Mumbai ]                       <- root
/        |         \
[Agra..]  [Hyd | Jaipur]  [Pune..]            <- internal | leaf: (Hyd,2026-01-02) -> (Hyd,2026-01-05) -> ...  <- linked leaves

#### Composite index on (city, booking_date)

**Definition:** One index on two columns, sorted first by city and then by booking_date within each city.
**Example:** A phone book sorted by surname, then first name.

Leftmost-prefix rule: the index helps only when the query uses the
leading column (city) first.

```text
   Query                                              | Uses index?
   ---------------------------------------------------+-----------------------
   WHERE city = 'Hyd'                                 | Yes
   WHERE city = 'Hyd' AND booking_date = '2026-11-01' | Yes (best)
   WHERE city = 'Hyd' AND booking_date BETWEEN        | Yes (range in one city)
         '2026-11-01' AND '2026-11-30'                |
   WHERE city = 'Hyd' ORDER BY booking_date           | Yes, no extra sort
   SELECT city, booking_date ... WHERE city = 'Hyd'   | Yes, covering index
                                                      | (no table lookup)
   WHERE booking_date = '2026-11-01'  (no city)       | Usually NO - skips the
                                                      | leading column
   WHERE city LIKE '%bad'                             | No - leading wildcard
   WHERE UPPER(city) = 'HYD'                          | No - function on column
```

Costs on writes:
- INSERT  : a new entry must also be added to the index in sorted position; a full page may split -> extra disk writes.
- UPDATE  : changing city or booking_date moves the index entry.
- DELETE  : the entry must be removed from the index too.
- Extra disk space and memory for the index pages.
- More locking work under heavy concurrent writes.
Example: a table with 6 indexes does about 7 writes for every insert.
Rule: index columns that are frequently searched, joined, or sorted; avoid
indexing write-heavy tables unnecessarily.

### Q23. What is indexing? What are the types of indexes? Why do we need clustered and non-clustered indexing if we already have "normal" indexing? Explain simply with a real-life example, and compare normal / clustered / non-clustered indexing.

#### Indexing (the general idea - this is the "normal indexing" people mean)

**Definition:** Indexing means building a separate, sorted lookup structure on one or more columns so the database can jump straight to the matching rows, instead of scanning the entire table row by row (a "full table scan").
**Simple way to say it:** Indexing means keeping an extra, ordered copy of just a few columns, with a note on each one saying where to find the full row - so the database can go straight to what it wants instead of checking every row one by one.
**Simple way to say it:** Indexing means organizing or classifying information, data, or values so they  can be found quickly, compared easily, or tracked accurately. 
**Example:** The index pages at the back of a textbook - to find "Mitochondria" you don't read every page, you look it up in the index and go straight to page 245.

**Important nuance (frequently asked):** "normal index" isn't a separate, third kind of index - it's just the everyday word people use for "an index" in general. Under the hood, EVERY index in a relational database is actually built as either CLUSTERED or NON-CLUSTERED (or a specialised variant of one of these, like bitmap or full-text). So the real question is not "why do we need clustered/non-clustered instead of normal indexing" - it is "why does an index need two different physical designs (clustered vs non-clustered) instead of just one."

#### Types of indexes - quick comparison table

```text
   Type                  | What it actually is                              | Typical use
   ------------------------+----------------------------------------------------+-----------------------------------------
   Clustered index        | The table's rows themselves are physically stored | The default index on the primary key in
                          | on disk in sorted key order - there is only ONE    | most engines (always true for InnoDB/MySQL)
   Non-clustered index    | A separate sorted structure of (key, pointer to    | Any extra column you search/join/sort by
                          | the real row) - the table's rows are NOT moved     | often (email, city, status, etc.)
   Unique index           | Guarantees no duplicate values in the column(s);  | Enforcing business rules (e.g. unique email)
                          | can be built as clustered or non-clustered         |
   Composite index        | Built on more than one column together (Q22)      | Queries that filter/sort on several columns
   Covering index         | A non-clustered index that already contains every | Lets the engine answer the query from the
                          | column the query needs                            | index alone, with no extra row lookup
   Bitmap index           | A bitmap per distinct value, not a B-tree         | Low-cardinality columns in analytics/
                          |                                                     | data-warehousing (e.g. gender, status flag)
   Full-text index        | Built for searching words/phrases inside text     | Search bars, "find articles containing X"
```

#### In simple words - why not just stick with "normal indexing"?

Think of it like this:
- "Normal indexing" is just the IDEA: keep an extra sorted list so you don't have to check every row.
- But once you actually try to BUILD that idea, there are only TWO physical ways to do it:
  1. Actually arrange the table's rows on disk in that sorted order - this is a CLUSTERED index. Since the rows can only sit in ONE physical order, you can only do this once per table.
  2. Leave the table's rows exactly where they are, and build a small separate sorted list (on the side) that just points back to each row - this is a NON-CLUSTERED index. You can build as many of these side-lists as you want, on any column.

In short: "normal indexing" is the plan; clustered and non-clustered are the only two ways that plan can actually be built. You need BOTH because one table is searched by many different columns, but its rows can physically sit in only one order - so one column gets the "real" sorted order (clustered), and every other searched column gets its own side-list (non-clustered) instead.

#### Why clustered AND non-clustered are both needed - real-life example

**Definition:** A table's physical rows can only be arranged in ONE sorted order at a time - that single arrangement is the CLUSTERED index. But real applications need to search the SAME table by many different columns, so the database builds separate, additional NON-CLUSTERED indexes that point back to the real rows, without physically rearranging the table again for every one of them.

**Real-life analogy - a library:**
- **Clustered index:** The books are physically placed on the shelf in order by, say, ISBN/subject number. Walking the shelf front to back already gives you sorted order - no separate card is needed to know the order, because the BOOKS THEMSELVES sit that way. But the shelf can only be arranged ONE way at a time.
- **Non-clustered index:** A separate card catalog (or computer catalog) sorted by AUTHOR NAME, where each card just says "go to shelf location X". The books are NOT physically moved - only the catalog is sorted, and it points you to where the real book sits. You can keep as many separate catalogs as you like (by author, by title, by genre), because none of them touches the physical shelf.

**Why you need both:** the shelf (clustered) gives you the single best, fastest order for ONE access pattern (usually the primary key); the catalogs (non-clustered) let you search by every OTHER column you actually query by, without re-shelving the whole library each time.

#### Comparison table: normal / clustered / non-clustered indexing

```text
   Aspect                         | "Normal" index (the general concept)        | Clustered index                               | Non-clustered index
   ---------------------------------+------------------------------------------------+---------------------------------------------------+------------------------------------------------
   What it is                      | Any sorted lookup structure on a column(s)    | The table's own rows, physically stored sorted | A separate sorted structure of key + pointer,
                                   | - a generic term covering BOTH kinds below    | by the index key                               | the table rows stay where they are
   How many per table               | N/A (just describes the concept)             | Only ONE (rows can only be sorted one way)     | Many (one per column/combination you index)
   What a lookup returns            | Depends which kind it actually is            | The row itself, directly, at the leaf level    | A pointer/row-ID; an EXTRA lookup to the real
                                   |                                                |                                                 | row is needed, unless it's a covering index
   Speed for range scans on the key | Depends which kind it actually is            | Fastest - matching rows are physically next to | Slower than clustered for ranges, since matching
                                   |                                                | each other on disk                              | rows can be scattered across the table
   Created automatically?           | N/A                                           | Often yes - most engines cluster the table by   | No - created explicitly by the developer/DBA
                                   |                                                | its PRIMARY KEY by default                      | with CREATE INDEX
   Write/insert cost                | Depends which kind it actually is            | Can be costly if the clustering key isn't       | Each extra non-clustered index adds its own
                                   |                                                | sequential (rows must be inserted in the        | write overhead (Q22) but never forces the
                                   |                                                | "right" physical slot - possible page splits)   | table's physical row order to change
```

#### Clustered vs Non-Clustered index - extra comparison points

```text
   Aspect              | Clustered index                                     | Non-clustered index
   ----------------------+---------------------------------------------------------+--------------------------------------------------------
   Data storage          | Data rows are physically sorted and stored in the      | Index and data rows are stored SEPARATELY - the index
                         | SAME order as the index                                 | is its own structure, pointing back to the data
   Key columns           | Usually created on just ONE column - typically the     | Can be created on ANY column, or set of columns, that
                         | table's primary key                                     | is frequently used in queries
   Leaf nodes contain     | The actual table data itself                           | Index key values plus pointers (row locators) back to
                         |                                                          | the actual data rows
   Index size             | Typically LARGER, because it includes every data row  | Usually SMALLER - only holds the key values and
                         |                                                          | pointers, not the full row
   Memory for operations  | Requires LESS memory to operate (no separate lookup    | Requires ADDITIONAL storage/memory for the extra
                         | structure to maintain beyond the table itself)          | index structure
   Maintenance            | If the clustering key (e.g. primary key) changes, the | Only the affected index PAGES need updating - the
                         | entire index may need to be rebuilt                     | actual table data is untouched
   Best for               | Range-based queries, sorting, and retrieving LARGE     | Specific/point lookups, and retrieving SMALL sets of
                         | ranges of sequential data in order                      | data, or optimizing searches/filters/joins on
                         |                                                          | non-primary columns
```

**Interview one-liner (extra):** "A clustered index IS the table, stored in key order - so it's great for range scans and large sequential reads, but costly to rebuild if the key changes. A non-clustered index is a lighter, separate structure of just key values and pointers - cheaper to maintain and better suited to quick point lookups, filters, and sorting on columns other than the primary key."

**Engine-specific reality check (frequently asked):** in MySQL's InnoDB, every table is ALWAYS clustered by its primary key (or a hidden row-id if no PK is defined) - you cannot opt out. In SQL Server, you can choose whether the primary key is clustered or not. In PostgreSQL, tables are stored as an unordered "heap" and EVERY index - including the one on the primary key - is technically non-clustered; a CLUSTER command exists, but it only reorders the table ONCE and is not kept sorted automatically afterward.

**SQL example:**
```sql
-- InnoDB: id is automatically the clustered index (rows stored in id order)
CREATE TABLE bookings (id INT PRIMARY KEY, city VARCHAR(50), booking_date DATE);

-- a separate, non-clustered index: rows are NOT moved, only this
-- lookup structure is built and kept sorted by city
CREATE INDEX idx_city ON bookings(city);
```

**Interview one-liner:** "Indexing in general just means building a sorted lookup structure so the database avoids scanning every row; under the hood, every index is either clustered - the table's own rows are physically stored in that sorted order, so there can be only one - or non-clustered - a separate key+pointer structure that leaves the real rows untouched, so you can have many. We need both because a table's rows can only be physically sorted one way, but applications need fast lookups on several different columns."

#### 5 real-life situations where a NON-CLUSTERED index helps

**Definition:** In MariaDB/MySQL with InnoDB, a non-clustered index is called a SECONDARY index. Use one whenever people need to find records by something OTHER than the table's primary key.
**Simple:** Think of the primary key as the number on each file folder. A secondary (non-clustered) index is a separate list organized by whatever someone actually asks for instead - a reference code, a vehicle, a doctor, a cart, a delivery area.

```text
   Real-life situation                            | Query pattern                                         | Secondary index to consider | How it helps
   --------------------------------------------------+-----------------------------------------------------------+---------------------------------+---------------------------------------------------
   HolidayLandmark - find a booking from a support   | WHERE booking_reference = 'HL-815'                    | UNIQUE (booking_reference)      | Finds the booking from the reference the tourist
   call. A tourist reads out the public reference     |                                                        |                                  | has. The unique index also prevents two bookings
   from their confirmation email; the primary key is |                                                        |                                  | from sharing that reference.
   the internal booking ID.                           |                                                        |                                  |
   MotoShare - show a bike's latest rentals. A        | WHERE vehicle_id = 25 ORDER BY rented_at DESC LIMIT 10| (vehicle_id, rented_at)         | Finds that bike's rental records, reads them
   partner clicks a bike and wants its last 10        |                                                        |                                  | newest first, and can stop after 10 - no need to
   rentals; each rental has its own primary key.      |                                                        |                                  | scan every rental row.
   Hospital - show a doctor's appointments during a  | WHERE doctor_id = 18 AND starts_at >= '2026-12-05     | (doctor_id, starts_at)          | Finds the doctor's entries, then reads the
   shift. A receptionist opens Dr. Mehta's schedule   | 09:00:00' AND starts_at < '2026-12-05 12:00:00'       |                                  | relevant time range within that doctor's schedule
   for 9 a.m. to noon; appointments are stored by      |                                                        |                                  | only, not the whole appointments table.
   appointment ID.                                     |                                                        |                                  |
   Online shop - load the items in a cart. A shopper | WHERE cart_id = 510                                   | (cart_id) on cart_items          | Finds all rows belonging to that cart directly -
   opens their cart; every cart item has its own row  |                                                        |                                  | the same cart_id can appear in several index
   ID, and one cart can contain many items.           |                                                        |                                  | entries, all grouped together by the index.
   Courier office - count parcels for a delivery     | SELECT COUNT(*) FROM parcels WHERE delivery_pin =     | (delivery_pin, status)          | Finds the matching PIN code and status together -
   area. A dispatcher wants to know how many parcels  | '560038' AND status = 'queued'                        |                                  | the database can count matching index entries
   are queued for a PIN code before assigning a       |                                                        |                                  | without fetching the full parcel records at all.
   driver.                                             |                                                        |                                  |
```

**Interview one-liner:** "A non-clustered (secondary) index is the right tool whenever the lookup isn't by the primary key - a reference code, a foreign key like vehicle/doctor/cart ID combined with a sort column, or a pair of filter columns for a COUNT - it lets the database go straight to the matching entries instead of scanning the whole table."

#### 5 real-life situations where a CLUSTERED index helps

**Definition:** In MariaDB/MySQL with InnoDB, the clustered index holds the FULL table rows, organized in the order of the primary key (when one is defined). Use it (or design the primary key around it) whenever the main access pattern is "give me the full record(s) for this key, or this key range, in key order."
**Simple:** Think of a hotel's booking register, where the complete records are physically filed in order by booking number - opening the register at booking 815 lands you directly on the full record, no separate list to consult first.

```text
   Real-life situation                            | Clustered primary key           | Query pattern                                              | How it helps
   --------------------------------------------------+-------------------------------------+----------------------------------------------------------------+---------------------------------------------------
   HolidayLandmark - verify a booking at check-in.   | (booking_id)                        | WHERE booking_id = 815                                      | The database finds the booking by ID and reads
   A tourist shows booking 815; the organizer opens  |                                      |                                                                  | the full record directly - no extra lookup step.
   it to check the trip date, guest count, and       |                                      |                                                                  |
   confirmation status.                               |                                      |                                                                  |
   Bank - review a range of ledger entries. An       | (entry_id)                          | WHERE entry_id BETWEEN 10001 AND 10100 ORDER BY entry_id     | The database finds the start of the range and
   auditor needs entries 10001 through 10100 to      |                                      |                                                                  | reads the requested entries in key order, since
   reconcile a batch.                                 |                                      |                                                                  | they sit physically next to each other.
   School - open a student's report card. A teacher  | (exam_id, student_id, subject_id)   | WHERE exam_id = 8 AND student_id = 42                        | All subject rows for that exam and student are
   selects exam 8 and student 42 to see marks for     |                                      |                                                                  | grouped together in the index, so the query
   every subject.                                     |                                      |                                                                  | retrieves them as one contiguous group.
   Warehouse - check stock at a specific branch. A   | (warehouse_id, product_id)          | WHERE warehouse_id = 3 AND product_id = 250                  | The two IDs together identify one stock row -
   manager wants to know how many units of product    |                                      |                                                                  | the database can read its quantity directly,
   250 are available at warehouse 3; the same product|                                      |                                                                  | with no separate pointer lookup.
   is stocked at several warehouses.                  |                                      |                                                                  |
   Weather station - investigate a temperature spike.| (sensor_id, recorded_at)            | WHERE sensor_id = 7 AND recorded_at >= '2026-12-05 09:00:00' | The database finds the starting time for sensor 7
   An engineer needs sensor 7's readings from         |                                      | AND recorded_at < '2026-12-05 10:00:00'                      | and reads that sensor's entries straight through
   9 a.m. up to 10 a.m.                               |                                      |                                                                  | to the end of the requested window.
```

**Interview one-liner:** "A clustered index earns its keep whenever the query wants the FULL row(s) for a key or a key range, in key order - a direct lookup by primary key, a BETWEEN range scan, or a composite key where the leading columns group related rows together - because the data you want is already sitting right there at the index, with no extra pointer chase needed."

### Q24. Practically, step by step, how do you CREATE a normal index, then a clustered index, then a non-clustered index - and how do you CHECK, with a query, whether each one was actually applied? (MySQL/MariaDB + InnoDB, the engine used throughout)

#### The key fact first

**Definition:** In InnoDB there is only ONE kind of index you build directly with the `CREATE INDEX` statement - a secondary (non-clustered) B-tree. The clustered index is never created with that statement; InnoDB builds it automatically from whatever you declare as the table's `PRIMARY KEY` (or, if there is no primary key, the first `UNIQUE NOT NULL` column it finds, or - if neither exists - a hidden, invisible 6-byte row ID called `GEN_CLUST_INDEX`). So "create a normal index" and "create a non-clustered index" end up being the SAME SQL statement; the only index that needs a different step is the clustered one, and that step is "define a primary key," not `CREATE INDEX`.
**Simple way to say it:** You never ask MySQL for a clustered index by name - you get one for free the moment the table has a primary key. Every `CREATE INDEX` you write after that is automatically non-clustered.

#### Setup - a table with no primary key yet (on purpose)

```sql
CREATE TABLE bookings (
    id            INT NOT NULL,
    customer_id   INT NOT NULL,
    city          VARCHAR(50) NOT NULL,
    booking_date  DATE NOT NULL,
    amount        DECIMAL(10,2) NOT NULL,
    status        VARCHAR(20) NOT NULL
) ENGINE=InnoDB;

INSERT INTO bookings (id, customer_id, city, booking_date, amount, status) VALUES
  (5, 101, 'Hyderabad', '2026-01-10', 4200.00, 'confirmed'),
  (2, 102, 'Pune',      '2026-01-12', 3100.00, 'confirmed'),
  (9, 103, 'Hyderabad', '2026-02-01', 2800.00, 'pending'),
  (1, 104, 'Mumbai',    '2026-02-05', 5600.00, 'confirmed'),
  (7, 105, 'Hyderabad', '2026-02-20', 1200.00, 'cancelled');
```
`id` is inserted out of order (5, 2, 9, 1, 7) on purpose - that is needed later to prove clustering actually happened. Since no `PRIMARY KEY` and no `UNIQUE NOT NULL` column exists yet, InnoDB is silently using its own hidden `GEN_CLUST_INDEX` as the clustered index right now.

Confirm there is no index of our own yet:
```sql
SHOW INDEX FROM bookings;            -- returns an empty result set
```

#### Step 1 - CREATE a "normal" index

**Definition:** A plain `CREATE INDEX` - no `UNIQUE`, single column, added after the table already exists. This is what most people mean by "a normal index," and in InnoDB it is physically a non-clustered (secondary) B-tree.

```sql
CREATE INDEX idx_city ON bookings (city);
```

**Check it was created (structure exists):**
```sql
SHOW INDEX FROM bookings WHERE Key_name = 'idx_city';
```
Expect one row: `Key_name = idx_city`, `Column_name = city`, `Non_unique = 1`, `Index_type = BTREE`.

Equivalent check via the catalog:
```sql
SELECT index_name, column_name, seq_in_index, non_unique
FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'bookings' AND index_name = 'idx_city';
```

**Check it was actually USED by a query (not just that it exists):**
```sql
EXPLAIN SELECT * FROM bookings WHERE city = 'Hyderabad';
```
Look at the `key` column - it should read `idx_city` (not `NULL`), and `type` should read `ref` (not `ALL`, which would mean InnoDB ignored the index and did a full table scan).

#### Step 2 - CREATE the clustered index

**Definition:** You don't call `CREATE INDEX` for this one - you add (or declare) the `PRIMARY KEY`, and InnoDB rebuilds the table so its rows are physically stored in that key's order.

```sql
ALTER TABLE bookings ADD PRIMARY KEY (id);
```

**Check it was created:**
```sql
SHOW INDEX FROM bookings WHERE Key_name = 'PRIMARY';
```
Expect `Key_name = PRIMARY`, `Column_name = id`, `Non_unique = 0`.

**Check it is really CLUSTERED (physically sorted), not just a unique index:** rows were inserted out of id order (5, 2, 9, 1, 7). Ask for them back with no `ORDER BY` and no `WHERE`:
```sql
SELECT id FROM bookings;
```
Result comes back `1, 2, 5, 7, 9` - sorted by `id` - even though nothing asked for sorting and they were inserted out of order. That is only possible because the rows themselves are physically stored in primary-key order; a plain secondary index could never produce that for free.

A second, more direct check - look up one row by the primary key and confirm there is no extra pointer chase:
```sql
EXPLAIN SELECT * FROM bookings WHERE id = 7;
```
`key = PRIMARY`, `type = const` (single-row, direct hit) - the row data comes back from the same structure the key was found in, with no second lookup.

#### Step 3 - CREATE a non-clustered (secondary) index, explicitly, on a composite key

**Definition:** Same statement as Step 1, just naming two columns - this makes the point that "normal index" and "non-clustered index" are not two different CREATE statements, only a difference in how many/which columns you list.

```sql
CREATE INDEX idx_city_date ON bookings (city, booking_date);
```

**Check it was created:**
```sql
SHOW INDEX FROM bookings WHERE Key_name = 'idx_city_date';
```
Expect TWO rows for this one index: `Seq_in_index = 1, Column_name = city` and `Seq_in_index = 2, Column_name = booking_date`.

**Check it was actually USED:**
```sql
EXPLAIN SELECT city, booking_date FROM bookings
WHERE city = 'Hyderabad'
ORDER BY booking_date;
```
`key = idx_city_date`. Since the query only asks for the two columns the index itself holds, `Extra` should also show `Using index` - proof the engine answered the whole query straight from the secondary index, without visiting the clustered rows at all (a "covering index").

#### Everything in one glance - what proves each kind was applied

```text
   Index type          | Statement that creates it         | Query that proves it exists        | Query that proves it is being USED
   --------------------+------------------------------------+--------------------------------------+---------------------------------------------
   Normal / secondary   | CREATE INDEX idx_city              | SHOW INDEX FROM bookings             | EXPLAIN ... WHERE city = 'Hyderabad';
                        | ON bookings (city);                | WHERE Key_name = 'idx_city';         | key = idx_city, type = ref
   Clustered            | ALTER TABLE bookings               | SHOW INDEX FROM bookings             | SELECT id FROM bookings; (no ORDER BY)
                        | ADD PRIMARY KEY (id);               | WHERE Key_name = 'PRIMARY';          | comes back id-sorted -> rows are physically
                        |                                      |                                       | ordered, not just indexed
   Non-clustered        | CREATE INDEX idx_city_date          | SHOW INDEX FROM bookings             | EXPLAIN ... WHERE city='Hyderabad'
   (composite/covering) | ON bookings (city, booking_date);   | WHERE Key_name = 'idx_city_date';    | ORDER BY booking_date;
                        |                                      |                                       | key = idx_city_date, Extra = Using index
```

Two more all-purpose checks worth knowing:
- `SHOW CREATE TABLE bookings;` - prints the full `CREATE TABLE` statement with every index listed at the bottom, in one shot.
- `EXPLAIN FORMAT=JSON SELECT ...;` - same information as plain `EXPLAIN`, but spells out `"key"`, `"used_key_parts"`, and `"rows_examined_per_scan"` explicitly, useful when a composite index is only partially used.

**Interview one-liner:** "In InnoDB, `CREATE INDEX` only ever builds a non-clustered (secondary) index - whether you call it 'normal' or explicitly composite is just a naming choice, not a different statement. The clustered index is never requested directly; it's whatever the primary key is, and you prove it's really clustered - not just unique - by reading rows back with no ORDER BY and seeing them come out in key order. For all of them, `SHOW INDEX` proves the structure exists, and `EXPLAIN`'s `key` / `type` / `Extra` columns prove a given query is actually using it."

#### FAQ 24.1 -- When creating a clustered index in InnoDB, can you use a column other than id as the primary key? What conditions must that column's values satisfy?

**Definition:** Yes. In MariaDB/MySQL with InnoDB, any column can be the primary key, as long as its values are UNIQUE and never NULL. InnoDB then uses that column as the clustered index - `id` is just the usual convention, not a requirement.
**Simple way to say it:** InnoDB doesn't care what the key is called - it only checks that every row has a value there, and no two rows have the same one.

**Example:** In HolidayLandmark, `PRIMARY KEY (booking_reference)` works if every booking has a distinct reference such as `HL-815`:
```sql
CREATE TABLE bookings (
    booking_reference VARCHAR(20) NOT NULL,
    customer_id       INT NOT NULL,
    city              VARCHAR(50) NOT NULL,
    booking_date      DATE NOT NULL,
    PRIMARY KEY (booking_reference)
) ENGINE=InnoDB;
```
`city` would fail this requirement - several bookings can share `Hyderabad`, so it is not unique and cannot be the clustered key by itself (it could still be the leading column of a non-clustered composite index, as in Q23's `(city, booking_date)` example, just not the primary key).

**Interview one-liner:** "The clustered key can be any column, or combination of columns, that is unique and NOT NULL for every row - `id` is just the common default; a natural key like a booking reference works exactly the same way, while a repeating column like `city` is disqualified by the uniqueness requirement alone."

#### FAQ 24.2 -- When creating a normal index on the bookings table, should I choose id, city, or another column? How do I decide?

**Definition:** Choose the column your queries actually filter, join, or sort on most often - not the primary key, and not a column just because it looks important. If queries frequently run `WHERE city = 'Hyderabad'`, index `city`:
```sql
CREATE INDEX idx_city ON bookings (city);
```
**Simple way to say it:** Index whatever shows up after `WHERE`, `JOIN ... ON`, or `ORDER BY` in the queries that actually run - not a column just because it's unique or looks important.

**Example:** `city` is a good fit here even though it repeats - a normal (non-unique) index is built exactly for that case, so the index on `city` happily holds all three Hyderabad bookings side by side, letting the engine jump straight to them instead of scanning every row. `id` does not need a separate normal index for lookups like `WHERE id = 9`, because it is already the primary key - that query already has the clustered index to use, and adding another index on the same column would just be wasted write cost for no benefit.

**Interview one-liner:** "Pick the index column by looking at the query, not the table - whatever column shows up in `WHERE`/`JOIN`/`ORDER BY` most often is the one worth indexing; a normal index is fine with duplicate values, and there's no point indexing a column that's already covered by the primary key."

#### FAQ 24.3 -- When creating a non-clustered index, what criteria should I use to choose the column or columns?

**Definition:** Start with a query the application actually runs often, then look at which columns it uses to filter (`WHERE`), join (`JOIN`), or sort (`ORDER BY`). Pick an index that lets the database find a small set of matching rows, or read them in the order the query already needs - rather than indexing a column just because it exists.
**Simple way to say it:** Follow the query, not the table - the columns that show up in `WHERE`/`JOIN`/`ORDER BY` tell you exactly what to index.

**Example:**
```text
   HolidayLandmark query                                      | Index to consider           | Why
   -------------------------------------------------------------+-------------------------------+---------------------------------------------------------
   WHERE city = 'Hyderabad'                                      | (city)                        | Helps find bookings for that city; duplicate city values
                                                                   |                                | are allowed.
   WHERE customer_id = 101 ORDER BY booking_date DESC LIMIT 10    | (customer_id, booking_date)   | Finds the customer's bookings first, then can read the
                                                                   |                                | latest 10 in date order, with no extra sort step.
   WHERE id = 9                                                    | existing PRIMARY KEY (id)     | The primary key already handles this lookup - no new
                                                                   |                                | index needed.
```

Before adding one, check what already exists:
```sql
SHOW INDEX FROM bookings;
```
Then confirm the engine actually picks the new index for that real query:
```sql
EXPLAIN SELECT * FROM bookings WHERE customer_id = 101 ORDER BY booking_date DESC LIMIT 10;
```
and check the `key` column of the output - it should name the index just created, not come back `NULL`.

**Interview one-liner:** "Design a non-clustered index around a real query's `WHERE`/`JOIN`/`ORDER BY` columns, in that order of priority - check `SHOW INDEX` first so you don't duplicate one that already exists, and confirm with `EXPLAIN` that the query's `key` column actually names the index afterward."

### Q25. What is the difference between DELETE, TRUNCATE, and DROP?

#### DELETE

**Definition:** A DML (data-manipulation) statement that removes rows from a table one at a time, logging each removed row so the operation can be rolled back; an optional `WHERE` clause lets you remove only some rows.
**Simple way to say it:** Erase specific lines from a notebook page, crossing each one out individually - slow, but you can still undo it before you close the notebook.
**Example:**
```sql
DELETE FROM bookings WHERE status = 'cancelled';
```
Only the cancelled bookings disappear; confirmed ones stay untouched, and the deletion can still be undone with `ROLLBACK` if it's inside a transaction that hasn't committed yet.

**Command to roll back a DELETE:** wrap it in a transaction, then say `ROLLBACK` instead of `COMMIT` before closing it:
```sql
START TRANSACTION;

DELETE FROM bookings WHERE id = 9;

-- Returns no rows because the booking is deleted in this transaction.
SELECT * FROM bookings WHERE id = 9;

ROLLBACK;

-- Booking 9 is back, because ROLLBACK undid the DELETE above.
SELECT * FROM bookings WHERE id = 9;
```
`ROLLBACK` only works here because `DELETE` is DML and the change was never `COMMIT`-ted; the same `ROLLBACK` would do nothing for `TRUNCATE` or `DROP`, since both auto-commit the instant they run.

#### TRUNCATE

**Definition:** A statement that removes ALL rows from a table at once by deallocating the data pages rather than deleting row by row - much faster than `DELETE`, but it cannot take a `WHERE` clause and, in MySQL/InnoDB, auto-commits immediately (cannot be rolled back) and resets the `AUTO_INCREMENT` counter back to its start.
**Simple way to say it:** Rip out and throw away the whole notebook page at once instead of crossing out lines one by one - much faster, but it's gone the instant you do it, and the page numbering restarts from 1.
**Example:**
```sql
TRUNCATE TABLE bookings;
```
Every booking is gone instantly, the table itself still exists and keeps its columns/indexes, and the very next inserted row gets `id = 1` again - there is no way to roll this back afterward.

#### DROP

**Definition:** A DDL (data-definition) statement that removes the entire table - its structure, data, indexes, constraints, and triggers - as if it never existed; like `TRUNCATE`, it auto-commits and cannot be rolled back.
**Simple way to say it:** Tear the whole notebook page out AND burn the page itself, not just what was written on it - the page (table) no longer exists at all.
**Example:**
```sql
DROP TABLE bookings;
```
The `bookings` table is gone completely - querying it afterward gives "table doesn't exist," not zero rows.

#### Comparison table

```text
   Aspect                | DELETE                        | TRUNCATE                         | DROP
   -----------------------+--------------------------------+-----------------------------------+--------------------------------------
   Command type            | DML                            | DDL (but affects rows, not        | DDL
                           |                                | structure)                        |
   What disappears         | Only the matched rows          | All rows                          | The table itself (structure + data)
   WHERE clause allowed?   | Yes                            | No                                | N/A
   Table structure after   | Unchanged, still exists        | Unchanged, still exists           | Gone - table no longer exists
   Speed                   | Slow - logged row by row       | Fast - deallocates pages at once  | Fast - removes the whole object
   Rollback possible?      | Yes, inside a transaction      | No (auto-commits in MySQL/InnoDB) | No (auto-commits)
   Fires triggers?         | Yes                            | No                                | N/A (nothing left to trigger on)
   AUTO_INCREMENT counter  | Unaffected                     | Reset back to the start           | Removed along with the table
```

**Interview one-liner:** "`DELETE` removes chosen rows, can be filtered with `WHERE`, and can be rolled back because it's DML; `TRUNCATE` wipes every row instantly by deallocating pages, resets `AUTO_INCREMENT`, and auto-commits so it can't be undone; `DROP` goes one step further and removes the table itself - structure, data, indexes, and all - leaving nothing behind to query."
