---
course_code: "CSF"
course_name: "CS Fundamentals — Placement Kit"
unit: "DBMS & SQL"
tags: [cs-fundamentals, dbms, sql, placements, interview, concept]
last_updated: "2026-11-19"
description: "DBMS theory, relational model, normalization, transactions, indexing, SQL core, and classic interview Q&A."
confidence: high
---

## For future agent

This note distills one cloned repo's DBMS + SQL placement kit. It is intended as a quick-revision sheet for campus placement interviews. The source PDFs have image‑only pages; quoted facts come from extracted text only. Re‑verify before any exam or interview use.

## Relational model & keys

A relation (table) has a fixed set of columns each with a domain. A **key** is a minimal set of columns whose values uniquely identify each row. A **superkey** is any set that uniquely identifies rows; a **candidate key** is a superkey with no proper subset that also works. The **primary key** is the candidate key chosen by the designer. A **foreign key** is a column (or set of columns) in one relation that references the primary key of another, enforcing referential integrity.

Normalisation up to BCNF: 1NF guarantees atomic values in each cell. 2NF removes partial dependency on a composite primary key. 3NF removes transitive dependency on non‑prime attributes. BCNF (Boyce‑Codd Normal Form) requires every determinant to be a candidate key. A worked example: given R(A,B,C,D) with FDs A→B, A→C, B→D, keys are {A} and {AB}, but {A} already determines B and C and via B→D also D, so {A} is the sole candidate key and the table is in BCNF.

## ER model → tables

An Entity‑Relationship diagram models real-world entities as relations. Entity sets become tables; their attributes become columns. Relationships map to foreign keys: a 1:N relationship from E1 to E2 adds E2's primary key as a foreign key in E1; an M:N relationship creates a junction table with the primary keys of both sides as foreign keys.

## Transactions & ACID

A transaction is a logical unit of work that must satisfy four properties:
- **Atomicity**: all-or-nothing — either every statement commits or the whole transaction rolls back.
- **Consistency**: the database moves from one valid state to another, preserving all invariants.
- **Isolation**: concurrent transactions cannot interfere; isolation levels (READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE) control how visible their intermediate states are to each other.
- **Durability**: once committed, the changes survive system restarts (via write‑ahead log or redo log).

A classic interview Q&A: "What happens if a transaction fails after debiting account A but before crediting account B?" Answer: the rollback undoes the debit, preserving atomicity.

## Indexing

A **B+ tree** index stores keys at internal nodes and data (or pointers) at leaf nodes, with all leaves linked in a sorted list. This range‑scan friendliness makes it the go‑to for primary keys and secondary indexes. **Clustered index** reorders the table rows to match the index; a table can have only one clustered index. **Non‑clustered index** keeps the table rows in their physical order while the index has its own B+ tree structure. Index writes pay a cost on INSERT/UPDATE/DELETE; selective indexes speed up SELECT/FETCH but hurt write throughput.

## SQL core

Standard SQL divides into DDL (CREATE, ALTER, DROP), DML (SELECT, INSERT, UPDATE, DELETE), and DCL (GRANT, REVOKE). Core joins: INNER (intersection), LEFT (all left + matching right), RIGHT (all right + matching left), FULL (union of both sides' non‑matching rows), SELF (a table joined to itself). Set operations: UNION (distinct union), UNION ALL (all rows, duplicates preserved), INTERSECT, EXCEPT. Window functions (ROW_NUMBER, RANK, DENSE_RANK, LEAD, LAG) operate on a frame defined by PARTITION BY and ORDER BY, enabling running totals, top‑N per group, and gap‑filling without self‑joins.

## Interview Q&A

- **PRIMARY KEY vs UNIQUE**: both enforce uniqueness; PRIMARY KEY disallows NULLs, a table can have only one; UNIQUE allows one NULL.
- **DELETE vs TRUNCATE vs DROP**: DELETE logs each row removal and can be rolled back; TRUNCATE de‑allocates data pages quickly but is minimally logged (cannot roll back in some DBs); DROP removes the entire table definition.
- **Views**: virtual tables defined by a SELECT statement; they reflect changes to underlying tables (unless WITH CHECK OPTION) and can restrict column/row access.
- **Subquery vs JOIN**: a subquery is nested inside another SELECT; often rewritable as a JOIN. Joins are sometimes more efficient because the optimizer can push predicates and avoid materialising intermediate results.

## Common gotchas

- **NULL three‑valued logic**: ANY comparison with NULL yields NULL (not true, not false), so `WHERE col = NULL` never rows; use `IS NULL` / `IS NOT NULL`. `GROUP BY` groups all NULLs together into a single group (SQL standard).
- **NULL vs empty string**: in most RDBMS they are different; `col = ''` matches empty string, not NULL.
- **GROUP BY + NULL**: all NULL values form one group; `HAVING` filters that group like any other.
- **OFFSET/FETCH pagination**: `OFFSET m ROWS FETCH NEXT n ROWS ONLY`; large OFFSET values are slow because the engine must scan and discard the first m rows.



## Related vault notes

- [[dsa-interview-playbook]] (DSA‑interview pattern companion)
- [[object-oriented-programming/overview]] (OOP pillars refresher)
- [[systems-design/system-design-interview]] (system‑design playbook)
- [[c-interview-revision-plain-language]] (C‑interview quick reference)


## Source coverage

- DBMS-Notes.pdf.txt and 100-DBMS-Interview-Questions.pdf.txt (primary theory + Q&A).
- Complete-SQL-Cheatsheet.pdf.txt (key SQL patterns).
- SQL-Tutorial.pdf.txt (skimmed for headings only).
- LeetCode-SQL.pdf.txt (sampled representative problems).
- DBMS-Handwritten-Notes.pdf.txt (image‑only scan; flagged (TBC)).

Repo path: raw-sources/CS-Fundamentals/DBMS-and-SQL/

## Not extractable / (TBC)

- Full body of SQL-Tutorial.pdf.txt (197 pages, huge; only headings scanned).
- LeetCode-SQL.pdf.txt complete problem list (only sampled across topics).
- Health of Drive links / date of source artifacts (all undated → TBC).
- Any value read from image-only scans (marked (TBC) if uncertain).
