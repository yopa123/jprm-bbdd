# High Availability, Multi-Tenant Governance & Point-in-Time Recovery (PITR)

jprm-BBDD includes enterprise-grade operational controls for multi-tenant SaaS, Fintech workloads, disaster recovery, and horizontal read scaling.

---

## 1. Resource Governance (*Noisy Neighbor* Protection)

Configure limits in `jprm-bbdd.toml` or via environment variables:

```toml
[governance]
max_execution_time_ms = 30000
max_memory_mb = 2048
slow_query_threshold_ms = 500
```

| Environment Variable | Description | Default |
| :--- | :--- | :--- |
| `JPRM_MAX_EXECUTION_TIME_MS` | Cancels queries exceeding this duration (`504 Gateway Timeout`) | `30000` |
| `JPRM_MAX_MEMORY_MB` | Memory cap for analytical execution | `2048` |
| `JPRM_SLOW_QUERY_THRESHOLD_MS` | Logs queries slower than this threshold to `logs/slow_queries.jsonl` | `500` |

Inspect recent slow queries via the authenticated admin endpoint:
```bash
curl -s -u admin-db:123456789 http://localhost:8123/admin/slow-queries
```

---

## 2. Row-Level Security (RLS) for Multi-Tenant SaaS

Enforce strict tenant isolation directly inside the database engine:

```sql
CREATE POLICY tenant_isolation ON vehicles
USING (tenant_id = current_tenant());
```

Pass the tenant identity in the `X-Tenant-Id` HTTP header on any query:
```bash
curl -s -u admin-db:123456789 -H "X-Tenant-Id: tenant_a" \
  -X POST http://localhost:8123/query \
  -d "SELECT * FROM vehicles"
```
Even without a `WHERE` clause, `tenant_a` can only read or modify rows belonging to `tenant_a`.

---

## 3. Primary → Read Replica Streaming Replication

Launch a read replica that continuously streams and applies mutations (SQL tables, graph edges, and JSON documents) from the primary node:

```bash
./jprm-bbdd-server \
  --port 8124 \
  --data-dir ./replica_data \
  --role replica \
  --primary-url http://primary-host:8123
```

---

## 4. Point-in-Time Recovery (PITR)

All committed mutations are recorded sequentially with CRC32 integrity verification and timestamps, enabling exact timestamp restoration prior to accidental `DROP TABLE` or `DELETE` events.
