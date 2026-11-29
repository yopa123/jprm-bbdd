# jprm-BBDD — Document Store (MongoDB Style)

jprm-BBDD incorpora un motor de documentos transaccional schemaless de ultra-baja latencia respaldado en un árbol B-Tree ACID (`redb`) con serialización binaria compacta (MessagePack).

Permite almacenar objetos JSON libres de esquema, consultarlos con sintaxis familiar estilo MongoDB a través de HTTP REST, y además **cruzarlos nativamente con Grafos topológicos y Tablas analíticas** usando SQL estándar.

---

## 🚀 1. Endpoints HTTP (Estilo MongoDB / Document Store)

El servidor expone rutas dedicadas para trabajar con colecciones y documentos JSON:

### 1.1. Insertar un Documento
- **Método:** `POST /collections/{coleccion}/insert`
- **Headers:** `Content-Type: application/json`
- **Body:** Cualquier objeto JSON válido. Si incluye `_id` o `id`, se usa como identificador único; si no, el motor genera un UUID v4 automáticamente.

```bash
curl -X POST http://localhost:8123/collections/agentes_ia/insert \
  -H "Content-Type: application/json" \
  -d '{
    "_id": "agente_01",
    "modelo": "llama-3-local",
    "temperatura": 0.7,
    "contexto": { "rol": "asistente", "idioma": "es-cl" },
    "tags": ["ia", "local", "chile"]
  }'
```
**Respuesta:**
```json
{
  "status": "ok",
  "collection": "agentes_ia",
  "inserted_id": "agente_01"
}
```

---

### 1.2. Obtener un Documento por ID
- **Método:** `GET /collections/{coleccion}/{id}`

```bash
curl -s http://localhost:8123/collections/agentes_ia/agente_01
```
**Respuesta:**
```json
{
  "id": "agente_01",
  "data": {
    "_id": "agente_01",
    "modelo": "llama-3-local",
    "temperatura": 0.7,
    "contexto": { "rol": "asistente", "idioma": "es-cl" },
    "tags": ["ia", "local", "chile"]
  },
  "created_at": 1795218007548,
  "updated_at": 1795218007548
}
```

---

### 1.3. Escaneo y Paginación Server-Side (`scan` / `find`)
Para colecciones con miles o millones de documentos, el motor ofrece paginación basada en desplazamiento (`skip`) y límite (`limit`) directamente en el B-Tree de disco. Solo los documentos solicitados son deserializados de MessagePack a JSON, manteniendo el consumo de memoria del servidor y del cliente constante (~50 KB por página).

- **Método:** `GET /collections/{coleccion}/scan?skip=0&limit=50` (o `GET /collections/{coleccion}/find?skip=0&limit=50`)
- **Query Params:**
  - `skip` (opcional, por defecto `0`): Cantidad de documentos a omitir en el cursor.
  - `limit` (opcional, por defecto `50`, máx `500`): Cantidad máxima de documentos a retornar por página.

```bash
# Obtener los primeros 50 documentos (Página 1)
curl -s "http://localhost:8123/collections/catalogo_productos/scan?skip=0&limit=50" \
  -H "Authorization: Bearer <TOKEN>"

# Obtener los siguientes 50 documentos (Página 2)
curl -s "http://localhost:8123/collections/catalogo_productos/scan?skip=50&limit=50" \
  -H "Authorization: Bearer <TOKEN>"
```

---

### 1.4. Búsqueda con Filtros y Paginación (`POST /find`)
- **Método:** `POST /collections/{coleccion}/find`
- **Body JSON:**
  - `filter` (objeto JSON): Clave-valor a filtrar. Si existe un índice secundario sobre la clave, la búsqueda se ejecuta en $O(\log N)$ a velocidad de disco.
  - `skip` (entero, opcional, def: 0): Paginación de resultados.
  - `limit` (entero, opcional, def: 50): Límite de resultados retornados.

```bash
curl -X POST http://localhost:8123/collections/catalogo_productos/find \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "filter": { "categoria": "Perifericos" },
    "skip": 0,
    "limit": 25
  }'
```

---

### 1.5. Listar Colecciones y Soporte de Carpetas / Namespaces
Las colecciones pueden organizarse lógicamente en carpetas o espacios de nombres separando el nombre con punto (`.`) o barra (`/`), al estilo `analytics.ventas_diarias` o `usuarios.perfiles`.

- **Método:** `GET /collections`
- **Respuesta JSON:**
```json
{
  "collections": [
    {
      "name": "analytics.ventas_diarias",
      "folder": "analytics",
      "short_name": "ventas_diarias",
      "total_documents": 1420
    },
    {
      "name": "analytics.trafico_web",
      "folder": "analytics",
      "short_name": "trafico_web",
      "total_documents": 8900
    },
    {
      "name": "usuarios.perfiles",
      "folder": "usuarios",
      "short_name": "perfiles",
      "total_documents": 520
    },
    {
      "name": "catalogo_productos",
      "folder": "root",
      "short_name": "catalogo_productos",
      "total_documents": 6
    }
  ]
}
```
> **Beneficio en el Cliente**: El frontend puede renderizar automáticamente un árbol jerárquico de carpetas (`analytics/`, `usuarios/`, `root/`) agrupando las colecciones de forma idéntica a MongoDB Compass o DBeaver.

---

### 1.6. Creación y Consulta de Índices Secundarios
Acelera búsquedas por propiedades específicas sin escanear toda la colección.
- **Crear índice:** `POST /collections/{coleccion}/indexes` con body `{"field": "categoria"}`
- **Listar índices:** `GET /collections/{coleccion}/indexes`

```bash
curl -X POST http://localhost:8123/collections/catalogo_productos/indexes \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{ "field": "categoria" }'
```

---

### 1.7. Operaciones por Lote (Batch Insert & Delete)
Permite insertar o eliminar miles de documentos en una sola transacción ACID sin sobrecarga de red:
- **Insertar lote:** `POST /collections/{coleccion}/insert_batch` (body: array de documentos JSON)
- **Eliminar lote:** `POST /collections/{coleccion}/delete_batch` (body: `{"ids": ["id1", "id2", ...]}`)

---

### 1.8. Eliminar Documentos Individuales
- **Eliminar por ID:** `DELETE /collections/{coleccion}/{id}`

---

## ⚡ 2. Funciones JSON en Consultas SQL

Puedes extraer propiedades de documentos JSON directamente en cualquier consulta SQL:

| Función SQL | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `json_extract(json_str, path)` | Extrae un valor o sub-objeto JSON como texto | `json_extract(data, '$.contexto.rol')` |
| `json_extract_float(json_str, path)` | Extrae un número flotante para cálculos matemáticos | `json_extract_float(data, '$.temperatura')` |
| `json_array_contains(json_str, path, elem)` | Verifica si un array contiene un elemento determinado | `json_array_contains(data, 'tags', 'chile')` |

```sql
SELECT 
    _id,
    json_extract(data, '$.modelo') AS modelo,
    json_extract_float(data, '$.temperatura') AS temp
FROM COLLECTION('agentes_ia')
WHERE json_array_contains(data, 'tags', 'chile');
```

---

## 🔺 3. El Triángulo Híbrido: Documentos ↔ Grafos ↔ Tablas

El verdadero poder surge cuando cruzas los tres motores en una sola sentencia SQL sin mover datos de servidor:

```sql
-- Caso de uso: Recomendar productos a un cliente basándose en:
-- 1. Metadata y preferencias del cliente (Documento JSON)
-- 2. Conexiones en la red social de amigos (Grafo Topológico)
-- 3. Historial de compras masivas (Tabla Columnar Parquet)

SELECT 
    d._id AS cliente_id,
    json_extract(d.data, '$.nombre') AS nombre,
    json_extract(d.data, '$.preferencias.plan') AS plan,
    SUM(v.monto_compra) AS total_gastado
FROM clientes_ia d
JOIN recomendados_grafo g ON CAST(d._id AS BIGINT) = g.node_id
JOIN ventas v ON d._id = v.customer_id
GROUP BY d._id, d.data;
```

---

## ⚡ 4. Soporte para Millones de Registros: Arquitectura de Paginación B-Tree

### 4.1 ¿Por qué no colapsa con 1.000.000+ de Documentos?
En un diseño ingenuo, consultar una colección con 1.000.000 de documentos provocaría que el servidor lea 1 GB de disco, deserialice 1.000.000 de estructuras MessagePack a memoria heap y envíe 1 GB de texto JSON a través de HTTP, colapsando el navegador con un error *Out Of Memory (OOM)*.

El motor `jprm-BBDD` implementa una arquitectura de **paginación server-side de costo constante**:

```
Motor redb (Disco B-Tree)             Servidor Axum (Rust)             Cliente Web / Desktop
┌─────────────────────────┐           ┌──────────────────────┐          ┌──────────────────────┐
│ 1.000.000 de llaves     │ ────────> │ doc_table.range()    │ ───────> │ Payload HTTP: ~50 KB │
│ B-Tree ordenado en redb │           │ .skip(skip)          │          │ (solo 50 registros)  │
└─────────────────────────┘           │ .take(limit)         │          │ Render DOM fluido    │
                                      │ Deserializa SOLO 50  │          │ Memoria estable      │
                                      └──────────────────────┘          └──────────────────────┘
```

1. **Salto de cursor sin deserialización (`Lazy Deserialization`)**:
   El método `scan_documents_paged` ejecuta `.skip(skip)` sobre el iterador de claves del B-Tree. Los documentos descartados no son parseados ni cargados a memoria RAM.
2. **Transferencia de Red Reducida**:
   Para páginas estándar de 50 documentos, la carga de red es de apenas ~40-60 KB, resolviéndose en 1 a 3 milisegundos.
3. **Escalabilidad en el Cliente**:
   El frontend solo renderiza en el DOM la página actual (ej. 25, 50 o 100 documentos), permitiendo navegar colecciones gigantescas con la misma agilidad y bajo consumo de memoria que herramientas profesionales como MongoDB Compass o DBeaver.

