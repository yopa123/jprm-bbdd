# ACID Transactions & Concurrency Control

jprm-BBDD supports full **ACID multi-statement and multi-model transactions** with Snapshot Isolation, row-level locking (`SELECT ... FOR UPDATE [NOWAIT]`), and exact financial precision (`DECIMAL(18, 4)`).

---

## 1. Atomic Stateless Transactions (`POST /transaction`) — Recommended for APIs & Fintech

Execute multiple SQL statements (and graph mutations) atomically in a single HTTP request. If any statement or constraint fails, **all changes are rolled back automatically**:

```bash
curl -s -u admin-db:123456789 -X POST http://localhost:8123/transaction \
  -H "Content-Type: application/json" \
  -d '{
    "isolation": "snapshot",
    "statements": [
      { "sql": "SELECT saldo FROM cuentas WHERE id = $1 FOR UPDATE", "params": [1] },
      { "sql": "UPDATE cuentas SET saldo = saldo - $1 WHERE id = $2", "params": ["500.0000", 1] },
      { "sql": "UPDATE cuentas SET saldo = saldo + $1 WHERE id = $2", "params": ["500.0000", 2] },
      { "sql": "ADD EDGE 1, 60, 2, 500.0" }
    ]
  }'
```

**Success Response (`200 OK`):**
```json
{
  "status": "COMMITTED",
  "tx_id": 12,
  "committed_lsn": 48,
  "statements_executed": 4,
  "results": [...]
}
```

**Conflict / Rollback Response (`409 Conflict` or `400 Bad Request`):**
```json
{
  "status": "ROLLED_BACK",
  "error": "Transaction 12 aborted and rolled back: ..."
}
```

---

## 2. Explicit SQL Transaction Sessions (`BEGIN` / `COMMIT` / `ROLLBACK`)

1. Start a transaction:
```bash
curl -s -u admin-db:123456789 -X POST http://localhost:8123/query -d "BEGIN"
# Returns tx_id (e.g. Transaction 5 started)
```
2. Run statements passing the `X-Transaction-Id` header:
```bash
curl -s -u admin-db:123456789 -H "X-Transaction-Id: 5" \
  -X POST http://localhost:8123/query \
  -d "SELECT * FROM cuentas WHERE id = 1 FOR UPDATE NOWAIT"
```
3. Commit or Rollback:
```bash
curl -s -u admin-db:123456789 -H "X-Transaction-Id: 5" \
  -X POST http://localhost:8123/query -d "COMMIT"
```

---

## 3. Row-Level Locking & Deadlock Protection
- `SELECT ... FOR UPDATE`: Acquires exclusive row-level locks on matched rows to prevent double-spending and race conditions.
- `SELECT ... FOR UPDATE NOWAIT`: Fails immediately with `409 Conflict` if a row is locked by another transaction.
- Abandoned HTTP transaction sessions are automatically rolled back after 30 seconds of inactivity, releasing all locks.
