# ADR-001 — Línea base de arquitectura

- **Estado:** aceptado como base de diseño del arquitecto. No es una decisión nueva del propietario.
- **Fecha:** 20 diciembre 2026.
- **Fase:** G0, documentación. Este ADR no autoriza migraciones, Compose, API ni interfaz.
- **Fuentes:** `docs/spec/especificacion_web_v3.md` (A01–A05, D01–D05), `docs/reviews/00_spec_review.md`, `docs/reviews/01_dictamen_arquitectura.md`.

A01–A05 siguen vigentes. En la especificación v3, D01–D05 figuraban como propuesta de ejecución. El dictamen 01 las adopta como base de diseño del arquitecto, con las aclaraciones de este ADR. Una alternativa equivalente exigiría un ADR nuevo, motivo explícito e invariantes de negocio intactos.

## D01 — Monolito modular

**Decisión.** Monolito modular NestJS, TypeScript, REST `/api/v1`, `node-postgres` y SQL versionado. React con Vite después de la base.

**Motivo.** Dividir en servicios ahora complicaría las transacciones de stock y dinero. A01 ya acuerda React, PostgreSQL y Docker en desarrollo.

**Consecuencias.** Una sola API escribe. React no se conecta a PostgreSQL. El worker de outbox comparte el mismo código. Redis, colas externas y microservicios quedan fuera de v1. Node.js se fijará en una línea LTS cuando se abra la fase de API.

**Sigue condicionado.** Versión menor de Node.js, lockfile e imagen. OpenAPI y contrato de API, después de aceptar DB-3.

## D02 — PostgreSQL 18, identidad y reproducibilidad

**Decisión.** PostgreSQL 18, UUID internos y series visibles. Fijar la imagen por versión menor y digest verificados en DB-0.

**Motivo.** Una etiqueta flotante impide repetir exactamente una instalación. El `compose.db.yml` del paquete fija solo la versión mayor.

**Consecuencias.** Códigos visibles permanentes, con huecos válidos; no son una serie de facturas. El dictamen cierra prefijos y formato en B11 para documentar; el generador no se implementa en G0. `schema_migrations` es infraestructura, con versión, nombre, checksum y fecha de aplicación.

**Sigue condicionado.** Digest y versión menor concretos, a verificar en DB-0. Roles de arranque, migrador y `app_runtime` (M10). El compose de `docs/spec/` no se altera en G0. X07 debe resolverse antes de implementar precios, tarifas y BOM en DB-1.

## D03 — Coste medio, composición, tránsito y cuarentena

**Decisión.** Coste medio móvil del vendible, composición directa versionada, tránsito y cuarentena. Conservar el valor de cada expedición.

**Motivo.** Promediar de nuevo en tránsito cambia el coste de pedidos ya expedidos. A03 exige producción, componentes, conjuntos y stock.

**Consecuencias.** La salida fija el coste unitario aplicado. No se recalculan salidas pasadas. Expedir mueve cantidad y valor a tránsito. El kit vale su propio valor. El valor en tránsito pertenece a la expedición y a la línea (X02). BOM plana, sin kits anidados.

**Sigue condicionado.** Propagación de calidad de coste estimado o verificado (X05). Trazabilidad para revertir una salida ya consumida o repuesta (X06). Unidad de reconocimiento si hace falta fraccionar una línea (X03).

## D04 — Resultado técnico separado de caja

**Decisión.** Resultado técnico separado de caja, con conciliación de gastos reales y costes imputados.

**Motivo.** Restar compra y consumo duplicaría el gasto. A05 separa cartera, ventas y caja, y prohíbe duplicar compras/consumos, inversión/amortización y transferencias/ventas.

**Consecuencias.** El documento de compra, el coste y el pago son hechos distintos. La transferencia suma cero y no es una venta. El resultado técnico no equivale al saldo bancario ni a una liquidación fiscal.

**Sigue condicionado.** Matriz de compras y `account_activity` (B14). Forma de la pata de apertura (M8). Tope de compensaciones de porte (M7). Política de exceso indemnizatorio, si aparece.

## D05 — Ajustes a fecha efectiva y periodos cerrados

**Decisión.** Ajustes a fecha efectiva propia. Reexpresión de periodos solo tras reapertura autorizada.

**Motivo.** Recalcular ventas antiguas con tarifas actuales destruye el histórico. A02 exige snapshots. A05 fija las fechas de cartera, venta y caja.

**Consecuencias.** Un mes cerrado bloquea el efecto contabilizado, no la creación de un borrador. Instantes se convierten a `Europe/Madrid` antes de calcular el mes. El dictamen cierra la política de fechas de B8 para documentar; el trigger no se escribe en G0.

**Sigue condicionado.** Implementación del bloqueo transaccional por mes y de las pruebas de carrera y de corte UTC. Distinción entre cierre de pedido y cierre de periodo (B6). P02 (alojamiento, copias, correo) no bloquea el desarrollo local.

## Decisiones todavía condicionadas

Ninguna fila de esta lista está aprobada como implementación. G0 solo las registra.

B4 queda resuelta por decisión del propietario en `docs/decisions/ADR-002-semi-automatic-reservations.md`: reserva semiautomática, con propuesta y confirmación del usuario. Esa regla no se implementa en G0.

| ID | Qué falta | Quién debe cerrarlo |
| --- | --- | --- |
| B3 | Vínculo trabajo–pedido y comando de `in_production`; transición de vuelta tras modificar. | Arquitecto, antes de DB-2. |
| B5 | Fecha de cierre y fuente de pérdida de `closed_unfulfilled`. | DB-2, con el contrato `POST /orders/:id/close-unfulfilled`. |
| B9 | Cabecera de aplicación económica por origen, detalle 1:N y revisión. | Diseño de DB-2. |
| B10 | `replacement_lines.bom_version_id` y fecha de aprobación, hoy ausentes del diccionario. | Cambio de contrato antes de reservas de reposición. |
| B13 | Gestores por defecto de WhatsApp, web y presencial; claves y esquemas de `app_settings`; `valid_from` explícito antes de sembrar tarifas. | Confirmación antes de sembrar. |
| B14 | Indicador de `account_activity` frente al destino real; matriz de estados. | Propietario y DB-2. |
| M3 | Criterio de diseño aceptado por el arquitecto: `merged_into_id` opcional, sin ciclos ni autoenlaces. Implementación pendiente. | Antes de CRM. |
| M4 | Modo, alcance y corte de importación. | Antes de importar. |
| M5 | Padres nuevos de adjuntos. | Pospuesto. |
| M7 | Tope acumulado de abonos de porte. | Antes del procedimiento de porte. |
| M8 | Apertura con una sola pata firmada; saldos iniciales reales. | Propietario, en tesorería. |
| M9 | Esquemas JSON versionados. | Antes de cada dominio. |
| P01 | Fecha de inicio, existencias, compras, saldos, consumos y tarifas reales. | Propietario. No bloquea el esquema. |
| P02 | Alojamiento, dominio, copias y correo. | Antes de publicar. |
| X01 | Snapshots de publicación de presupuesto y aceptación única de revisión. | Antes del dominio comercial. |
| X02 | Valor en tránsito por expedición y línea. | Antes de inventario y expedición. |
| X03 | Entrega parcial y, si aplica, unidad de reconocimiento de fracción de línea. | Antes de reconocimiento y entregas. |
| X04 | Reembolso de anticipo o transporte sin imputar un SKU arbitrario. | Antes de incidencias y reembolsos. |
| X05 | Propagación de calidad de coste estimado o verificado. | Antes del cierre de costes. |
| X06 | Exclusividad y trazabilidad al revertir consumo. | Antes de producción y reversión. |
| X07 | Unicidad de versiones abiertas y sucesión sin reescribir históricos. | Antes de precios, tarifas y BOM en DB-1. |
| X08 | Unicidad de pago de una misma obligación. | Antes de tesorería. |
| X09 | Alta de producto, variantes, SKU automático, categoría, archivado y conservación de referencias históricas. Caso añadido en la corrección de auditoría G0; no forma parte del dictamen 01. | Antes del catálogo en DB-1. |

Cada decisión X se cierra antes del dominio afectado. No se aplazan en bloque a DB-2.

## Fuera de este ADR

No se reabre A01–A05. No se modifica `docs/spec/`. No se presenta como aprobado ningún pendiente de la tabla anterior.
