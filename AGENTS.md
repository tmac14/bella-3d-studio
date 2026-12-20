# AGENTS.md — Bella 3D Studio

Instrucciones permanentes para cualquier implementador. El contrato de negocio v3 vive en `docs/spec/` y no se modifica. El dictamen vigente es `docs/reviews/01_dictamen_arquitectura.md`. Las decisiones de diseño D01–D05 están en `docs/decisions/ADR-001-architecture-baseline.md`. La reserva semiautomática aprobada por el propietario (B4) está en `docs/decisions/ADR-002-semi-automatic-reservations.md`. La cobertura de requisitos y pruebas está en `docs/reviews/01_traceability_addendum.md`.

## Autoridad y alcance

- A01–A05 son reglas acordadas con el propietario. D01–D05 son base de diseño del arquitecto; no se atribuyen al propietario. B4 es decisión de negocio del propietario: reserva semiautomática, sin lógica específica de producto, categoría, personaje o modelo.
- Las decisiones posteriores expresamente aprobadas y documentadas en ADR prevalecen sobre los puntos anteriores que sustituyen explícitamente.
- Un ADR técnico nunca puede modificar por sí solo una regla de negocio del propietario.
- Ante contradicciones no resueltas, detener únicamente el trabajo afectado y comunicarlo. No inventar una solución.
- No inventar reglas de negocio, importes, fechas, saldos, tarifas, potencias, comisiones, portes ni datos históricos. P01 y P02 siguen pendientes. Null significa desconocido; cero solo es un valor explícito justificado.
- `docs/spec/` permanece como referencia inalterada de la v3. Las desviaciones aprobadas se documentan aparte, sin reescribir los originales.
- Solo se trabaja la fase autorizada por el arquitecto. G0 es documentación. DB-0, DB-1, DB-2, DB-3, API e interfaz requieren autorización expresa posterior.
- No avanzar de fase sin revisión del arquitecto.

## Arquitectura y stack

- Aplicación interna de un taller. Idioma español, EUR, cortes de calendario en `Europe/Madrid`, instantes en UTC.
- Monolito modular: React + TypeScript + Vite; NestJS + TypeScript; REST `/api/v1`; `node-postgres` y SQL versionado. PostgreSQL 18. Worker del mismo código para outbox. Sin Redis ni microservicios en v1.
- React no se conecta a PostgreSQL. La API es la única escritora. PostgreSQL sostiene integridad, libros y transacciones.
- Desarrollo en Ubuntu WSL2 con Docker Compose y Docker Desktop. No relajar el socket de Docker ni desactivar el aislamiento para obtener un resultado.
- Secretos fuera de imagen, código, frontend y logs. `.env` local ignorado por Git.

## PostgreSQL primero

- El orden es base de datos, integridad y pruebas; después API; después interfaz. No construir API ni React antes de aceptar DB-3.
- Migraciones SQL numeradas e inmutables una vez aplicadas. Prohibido `synchronize` y la reconstrucción automática del esquema.
- JSON, DBML y diagramas no bastan para generar el esquema: CHECK, exclusiones, índices parciales, triggers y comandos son obligatorios cuando el contrato los exige.
- Roles separados: administrador de arranque, migrador sin superusuario, `app_runtime` restringido. No usar `POSTGRES_USER` para la API ni para migraciones ordinarias.
- `ON DELETE NO ACTION` por defecto. No dejar una FK futura como UUID libre.

## Integridad, precisión, históricos e idempotencia

- Toda operación con varios efectos va en una sola transacción. Hechos posteados: append-only; corrección por reversión o ajuste.
- `inventory_entries` y `money_legs` son libros. Los saldos y `inventory_balances` son proyecciones reconstruibles. El estado de cobro no vive en `orders.status`.
- Precisión: dinero y líneas `numeric(18,2)`; coste interno `numeric(18,6)`; amortización/h `numeric(18,8)`. No usar `Number` de JavaScript para dinero o costes. Los decimales viajan como strings.
- Conservar snapshots. Un cambio de tarifa, catálogo o cliente no reescribe hechos anteriores. Los ajustes usan su fecha efectiva. Un mes cerrado solo se reexpresa tras reapertura autorizada.
- La clave HTTP no sustituye la unicidad del efecto de negocio. Un reintento no duplica venta, stock, dinero ni reconocimiento.

## Pruebas y evidencias

- Las invariantes se prueban contra PostgreSQL real, no solo con mocks ni SQLite. La concurrencia exige dos conexiones independientes.
- No declarar una prueba T01–T28 ni un caso X01–X09 como ejecutado sin evidencia real. Un recálculo aritmético no es un resultado del software.
- Separar semilla de configuración, catálogo de ejemplo, datos de prueba y hechos reales. Ninguna clave conocida en datos iniciales.
- Si un comando aislado no llega al socket de Docker, informar del bloqueo. No inventar el resultado.

## Git, documentación y auditoría

- Documentación en español; nombres técnicos en inglés.
- No hacer `git add`, commit, push ni merge sin autorización expresa.
- No eliminar ni sobrescribir trabajo ajeno. No modificar `docs/spec/` ni los informes originales de revisión.
- Cada entrega informa de archivos, diferencias, cobertura efectiva, decisiones condicionadas y verificaciones reales.
- Detenerse para auditoría cuando el encargo lo pida.
