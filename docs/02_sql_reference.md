# SQL Reference & Data Types

jprm-BBDD supports standard ANSI SQL syntax for Data Definition Language (DDL) and Data Manipulation Language (DML), powered by a vectorized execution engine.

---

## Supported Data Types

| SQL Type | Physical Storage | Description |
| :--- | :--- | :--- |
| `INT`, `INTEGER` | 64-bit Signed Integer | Standard numeric identifiers and counts |
| `BIGINT` | 64-bit Signed Integer | Large integers |
| `FLOAT`, `REAL` | 32-bit Floating Point | Single precision floating point |
| `DOUBLE`, `DOUBLE PRECISION` | 64-bit Floating Point | Double precision coordinates, metrics |
| `DECIMAL(p, s)`, `NUMERIC(p, s)` | 128-bit Fixed-Point Decimal | Exact financial and accounting values (zero rounding loss in storage and JSON) |
| `VARCHAR`, `TEXT`, `STRING` | Variable-length UTF-8 | Textual strings |
| `BOOLEAN`, `BOOL` | 1-bit Boolean | `TRUE` / `FALSE` |
| `TIMESTAMP` | 64-bit Nanosecond Timestamp | ISO-8601 timestamps and calendar dates |

---

## Data Definition Language (DDL)

### Create Table (with Constraints)
```sql
CREATE TABLE IF NOT EXISTS customers (
    id BIGINT PRIMARY KEY,
    tenant_id VARCHAR NOT NULL,
    name VARCHAR NOT NULL,
    email VARCHAR UNIQUE NOT NULL,
    balance DECIMAL(18, 4) NOT NULL,
    is_active BOOLEAN,
    created_at TIMESTAMP,
    UNIQUE (tenant_id, email)
);
```

### Drop Table
```sql
DROP TABLE IF EXISTS customers;
```

### Secondary Indexes (`CREATE INDEX` / `DROP INDEX`)
Accelerate point lookups (`< 1ms`) on any single or composite column set, with optional uniqueness enforcement:
```sql
CREATE INDEX idx_customers_tenant_email ON customers (tenant_id, email);
CREATE UNIQUE INDEX idx_vehicles_patente ON vehicles (patente);
DROP INDEX IF EXISTS idx_customers_tenant_email;
```

### Referential Integrity (`FOREIGN KEY` & `CHECK`)
Enforce domain rules and parent-child relationships natively at the storage engine level:
```sql
CREATE TABLE wallets (
    id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    balance DECIMAL(18, 4) NOT NULL CHECK (balance >= 0),
    status VARCHAR NOT NULL CHECK (status IN ('ACTIVE', 'LOCKED')),
    FOREIGN KEY (customer_id) REFERENCES customers(id) ON DELETE RESTRICT
);
```
Supported `ON DELETE` actions: `RESTRICT` (default), `CASCADE`, and `SET NULL`.

### Show Tables
Lists all persistent tables and active external federations in the database catalog:
```sql
SHOW TABLES;
```

---

## Data Manipulation Language (DML)

### Insert & Upsert (`ON CONFLICT`)
```sql
INSERT INTO customers VALUES 
    (1, 'acme', 'Alice Corp', 'alice@corp.com', 4500.50, TRUE, '2026-01-15T08:00:00Z'),
    (2, 'acme', 'Beta Ltd', 'beta@corp.com', 1200.00, FALSE, '2026-02-01T12:30:00Z');

-- Upsert on conflict (atomic)
INSERT INTO customers VALUES (1, 'acme', 'Alice Corp', 'alice@corp.com', 5200.00, TRUE, '2026-01-15T08:00:00Z')
ON CONFLICT (id) DO UPDATE SET balance = EXCLUDED.balance;

-- Ignore conflicts
INSERT INTO customers VALUES (2, 'acme', 'Beta Ltd', 'beta@corp.com', 1200.00, FALSE, '2026-02-01T12:30:00Z')
ON CONFLICT (id) DO NOTHING;
```

### Update & Delete
Real-time transactional updates and deletes with immediate *Read-Your-Own-Writes* visibility across SQL queries and hybrid *Triangle Joins*:
```sql
UPDATE customers
SET balance = balance - 250.00
WHERE id = 1;

DELETE FROM customers
WHERE id = 2;
```

### Manual Compaction (`FLUSH TABLE`)
Compact the transactional hot layer into analytical columnar storage on demand (also runs automatically in the background):
```sql
FLUSH TABLE customers;
```

### Parameterized Queries (`$1, $2` — SQL Injection Safe)
Send structured JSON payloads to `POST /query` with native positional parameters (supported in `SELECT`, `INSERT`, `UPSERT`, `UPDATE` and `DELETE`):
```bash
curl -s -u admin-db:123456789 -X POST http://localhost:8123/query \
  -H "Content-Type: application/json" \
  -d '{
    "sql": "SELECT id, name, balance FROM customers WHERE tenant_id = $1 AND balance >= $2",
    "params": ["acme", "1000.00"]
  }'
```

### Select & Filtering
```sql
SELECT id, name, balance 
FROM customers 
WHERE balance > 1000.0 AND is_active = TRUE;
```

### Vectorized Aggregations & Grouping
```sql
SELECT 
    is_active, 
    COUNT(*) AS total_clients, 
    SUM(balance) AS total_balance, 
    AVG(balance) AS avg_balance,
    MIN(balance) AS min_balance,
    MAX(balance) AS max_balance
FROM customers
GROUP BY is_active
ORDER BY total_balance DESC;
```

### Sorting & Pagination
```sql
SELECT * FROM customers 
ORDER BY balance DESC 
LIMIT 50 OFFSET 100;
```

---

## Analytical System Introspection (`EXPLAIN`)

jprm-BBDD provides transparent plan analysis showing execution split between the tabular SIMD engine and the graph engine:

```sql
EXPLAIN SELECT * FROM customers WHERE balance > 2000;
```
Response includes execution duration in microseconds, rows evaluated, and hardware SIMD vectorization confirmation.
