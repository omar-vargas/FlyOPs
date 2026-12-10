# Schema: FLYops
Database: mysql
Tables: 13
Columns are NOT NULL unless marked nullable.

## Usuario
id: bigint PK auto unsigned
correo: varchar(255) unique
password_hash: varchar(255)
rol: enum
estado: enum

## Tripulante
id: bigint PK auto unsigned
nombre: varchar(150)
rol: enum
estado: varchar(20)
es_instructor: boolean
tiene_visa: boolean nullable
escalafon: int unsigned
usuario_id: bigint FK unique nullable unsigned

## ProgramacionMensual
id: bigint PK auto unsigned
mes: tinyint unsigned
estado: varchar(20)
anio: smallint unsigned
version: int unsigned

## Ruta
id: bigint PK auto unsigned
nombre: varchar(150)
recurrente: boolean
requiere_visa: boolean

## VueloRecurrente
id: bigint PK auto unsigned
ruta_id: bigint FK indexed unsigned
dia_semana: tinyint unsigned
hora_salida: time nullable
activo: boolean

## Trayecto
id: bigint PK auto unsigned
origen: varchar(3)
destino: varchar(3)
duracionEstimada: bigint
ruta_id: bigint FK indexed unsigned
orden: int unsigned

## Vuelo
id: bigint PK auto unsigned
estado: varchar(30)
salida: datetime
llegada: datetime
es_alta_exigencia: boolean
ruta_id: bigint FK indexed unsigned
programacion_id: bigint FK indexed unsigned
recurrencia_id: bigint FK indexed nullable unsigned
minutos_vuelo: int nullable unsigned
minutos_servicio: int nullable unsigned
extraordinario: boolean

## Asignacion
id: bigint PK auto unsigned
fechaAsignacion: datetime
rolOperacional: enum
estado: varchar(30)
tripulante_id: bigint FK indexed unsigned
vuelo_id: bigint FK indexed unsigned
fijada_manualmente: boolean

## Actividad
id: bigint PK auto unsigned
tipo: varchar(30)
inicio: datetime
fin: datetime
tripulante_id: bigint FK indexed unsigned
programacion_id: bigint FK indexed unsigned

## RestriccionIndividual
id: bigint PK auto unsigned
tipo: varchar(50)
valor: varchar(255)
vigencia: date nullable
tripulante_id: bigint FK indexed unsigned

## SolicitudLibre
id: bigint PK auto unsigned
fechaInicio: datetime
fechaFin: datetime
estado: varchar(30)
tripulante_id: bigint FK indexed unsigned

## RegistroServicio
id: bigint PK auto unsigned
inicioReal: datetime
finReal: datetime
minutosVuelo: bigint
minutosServicio: bigint
asignacion_id: bigint FK indexed unsigned

## ReglaOperacional
id: bigint PK auto unsigned
tipo: varchar(80)
limite: bigint
unidad: varchar(20)
version: bigint

## Relationships
Tripulante.usuario_id → Usuario.id (one-to-one)
VueloRecurrente.ruta_id → Ruta.id (many-to-one)
Trayecto.ruta_id → Ruta.id (many-to-one)
Vuelo.ruta_id → Ruta.id (many-to-one)
Vuelo.programacion_id → ProgramacionMensual.id (many-to-one)
Vuelo.recurrencia_id → VueloRecurrente.id (many-to-one)
Asignacion.tripulante_id → Tripulante.id (many-to-one)
Asignacion.vuelo_id → Vuelo.id (many-to-one)
Actividad.tripulante_id → Tripulante.id (many-to-one)
Actividad.programacion_id → ProgramacionMensual.id (many-to-one)
RestriccionIndividual.tripulante_id → Tripulante.id (many-to-one)
SolicitudLibre.tripulante_id → Tripulante.id (many-to-one)
RegistroServicio.asignacion_id → Asignacion.id (many-to-one)

## Enums
Usuario.rol: ADMINISTRADOR, TRIPULANTE
Usuario.estado: ACTIVA, INACTIVA, BLOQUEADA
Tripulante.rol: COMANDANTE, COPILOTO
Asignacion.rolOperacional: COMANDANTE, COPILOTO

## Indexes
ProgramacionMensual. (unique): anio, mes, version
Trayecto. (unique): ruta_id, orden

---
If you suggest changes to this schema, ALSO return them as a DrawSQL patch: one fenced ```json code block, so I can apply them to my diagram. If you are only answering a question, skip the patch.

Patch rules:
- One JSON object with "strategy": "merge"; combine every change into that single patch.
- Reference tables and columns by name. Only include what changes — omit unchanged columns and unused optional fields.
- Column: {"name","type","length","is_primary_key","is_auto_increment","is_nullable","is_unique_key","is_index","is_unsigned","default","enum_values"} — use exact type names for mysql as shown in the schema above.
- Relationship: {"type":"one-to-many","source_table":"users","source_column":"id","target_table":"posts","target_column":"user_id"} — for "one-to-many" the source is the "one" side; for "many-to-one" the source is the "many" (foreign-key) side. Prefer "one-to-many".
- Add "default_type" ("string" | "function" | "number" | "boolean") when a default could be misread — a literal string "CURRENT_TIMESTAMP" or "0" needs "default_type":"string".
- SET columns (MySQL) list their members in "set_values", not "enum_values".
- Index: {"indexes":[{"name":"idx_posts_user_created","type":"index","columns":["user_id","created_at"]}]} on its table — "type" is "index" or "unique"; delete via "deletions".
- Group: {"name":"Billing"}. A group never lists its members — put "parent_name":"Billing" on each table that belongs to it.
- Sticky note: {"sticky_notes":[{"content":"..."}]}.
- Delete via "deletions"; rename via "old_name". Do not include left/top coordinates.

Examples:
Add table: `{"strategy":"merge","tables":[{"name":"posts","comment":"Blog posts","columns":[{"name":"id","type":"bigint","is_primary_key":true,"is_auto_increment":true},{"name":"user_id","type":"bigint","is_index":true},{"name":"title","type":"varchar","length":255},{"name":"body","type":"text","is_nullable":true},{"name":"created_at","type":"timestamp","is_nullable":true},{"name":"updated_at","type":"timestamp","is_nullable":true}]}]}`
Rename table and column (use old_name only when renaming): `{"strategy":"merge","tables":[{"name":"articles","old_name":"posts","columns":[{"name":"content","old_name":"body"}]}]}`
Delete: `{"strategy":"merge","deletions":{"tables":["tmp"],"columns":[{"table":"users","columns":["legacy"]}],"relationships":[{"source_table":"users","source_column":"id","target_table":"posts","target_column":"user_id"}]}}`
Multiple groups with nested tables (every table sets parent_name): `{"strategy":"merge","groups":[{"name":"Auth"},{"name":"Content"}],"tables":[{"name":"users","parent_name":"Auth","columns":[{"name":"id","type":"bigint","is_primary_key":true,"is_auto_increment":true}]},{"name":"roles","parent_name":"Auth","columns":[{"name":"id","type":"bigint","is_primary_key":true,"is_auto_increment":true}]},{"name":"posts","parent_name":"Content","columns":[{"name":"id","type":"bigint","is_primary_key":true,"is_auto_increment":true}]}]}`
