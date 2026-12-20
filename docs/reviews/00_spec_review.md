# Revisión 00 — Especificación Bella 3D Studio v3

Fecha de revisión: 20 diciembre 2026. Fase 0: análisis, sin implementación.

Esta nota distingue tres planos:

- **Especificado:** lo que dicen el PDF, el Markdown, el diccionario, la matriz, el compose o los diagramas.
- **Propuesta:** opción de implementación para que el arquitecto la acepte o la sustituya. No es una decisión aprobada.
- **Pendiente:** dato o regla que no está cerrada y que no debe inventarse.

No se ha generado SQL, código de aplicación ni dependencias.

## A. Archivos revisados y limitaciones

Repositorio inspeccionado: solo existe `docs/spec/`. No hay aplicación, migraciones, `AGENTS.md` ni otras instrucciones de repositorio. No se ha modificado ningún archivo de esa carpeta.

| Archivo | Uso en esta revisión |
| --- | --- |
| `docs/spec/README.md` | Contrato de lectura, compose y criterio de que DBML no basta. |
| `docs/spec/Bella_3D_Studio_Especificacion_Web_v3.pdf` | Especificación primaria. Texto extraído y leído: portada, índice, capítulo 01, capítulos 18–20 y diccionario en las páginas 45–48, 56–57, 74–75 y 82–84. Esas muestras coinciden con el Markdown. |
| `docs/spec/especificacion_web_v3.md` | Lectura completa, incluidos los capítulos 01–23. Base de las citas de reglas. |
| `docs/spec/modelo_datos.json` | 76 tablas, columnas, nullabilidad, FK y textos de integridad. |
| `docs/spec/modelo_datos.dbml` | Las mismas 76 tablas, con columnas comunes incluidas. |
| `docs/spec/matriz_trazabilidad.csv` | R-01 a R-19 y T01–T28. Las tablas citadas existen en el diccionario. |
| `docs/spec/compose.db.yml`, `.env.example`, `.gitignore` | Solo PostgreSQL local. |
| `docs/spec/diagramas/comercial.mmd`, `inventario.mmd`, `tesoreria.mmd` y los `.dot` homólogos | Subconjuntos de relaciones. Cada `.dot` coincide con su `.mmd`. |

Limitaciones explícitas:

- El PDF es legible por extracción de texto. No se hizo una comparación literal de las 84 páginas ni una revisión visual de maquetación. Donde esta nota cita reglas, la fuente de trabajo es el Markdown, contrastado con las páginas del PDF indicadas arriba. No se afirma una identidad byte a byte PDF–Markdown.
- Los SVG de `diagramas/` no se inspeccionaron como imagen. La fuente revisada son `.mmd` y `.dot`.
- JSON, DBML y el diccionario del Markdown se compararon campo a campo: mismos nombres de tabla, mismas columnas, misma nullabilidad, mismos tipos y las mismas FK. Los textos de integridad también coinciden. DBML representa los enums como `text`, igual que el contrato («TEXT con CHECK o tipo controlado equivalente»).
- Esa coincidencia estructural no cubre CHECK, exclusiones temporales, índices parciales, triggers ni comandos. El propio README y el capítulo 17 lo advierten.
- No se ejecutó Docker ni PostgreSQL. Los cálculos T07, T10, T11 y T12 se rehicieron de forma aritmética sobre el texto; no sobre una base.

## B. Arquitectura y dominios

### B.1. Qué está especificado

Aplicación interna de un taller, un solo negocio, no SaaS multiempresa. Usuario inicial: el propietario. Idioma español, EUR, cortes de calendario en `Europe/Madrid`, instantes en UTC.

Capas especificadas: React + TypeScript + Vite sin conexión a PostgreSQL; API NestJS como única escritora; PostgreSQL 18 para integridad, libros y transacciones; worker del mismo código para outbox, sin Redis ni microservicios en v1. Los secretos no entran en imagen, código, frontend ni logs.

D01–D05 están marcadas como propuesta de ejecución, no como decisión acordada. A01–A05 sí están acordadas. P01 (fecha de inicio, existencias, compras, saldos, tarifas reales) no bloquea el esquema. P02 no bloquea el desarrollo local.

Fuentes de verdad especificadas:

- `inventory_entries` y `money_legs` son libros. `inventory_balances` es proyección reconstruible y fila de bloqueo.
- `recognition_lines` es libro de resultado, no una tabla de totales editable.
- El estado de cobro del pedido no se guarda en `orders.status`.
- El stock de catálogo no es una columna manual.
- Hechos posteados: append-only. Corrección por reversión o ajuste. Los borradores se editan con `version`.
- FK con `RESTRICT`/`NO ACTION` por defecto. `CASCADE` solo para borradores eliminables y sesiones caducadas, nunca para ventas, dinero, inventario ni auditoría.
- Toda operación con varios efectos va en una sola transacción. El patrón del capítulo 14 usa `READ COMMITTED` y bloqueos explícitos, o `SERIALIZABLE` si el predicado no queda cubierto por esos bloqueos.

### B.2. Dominios y relaciones

76 tablas, cinco columnas comunes en todas (`id`, `created_at`, `created_by`, `updated_at`, `version`). `created_by` es nullable y apunta a `users`.

| Dominio | Tablas | Relación que hay que conservar |
| --- | --- | --- |
| Sistema | 10, de `users` a `import_rows` | Identidad, sesiones, numeración, idempotencia, auditoría append-only, outbox en la misma transacción, adjuntos con un solo padre, staging de importación. |
| CRM | `customers`, direcciones, alias, `suppliers` | Cliente reutilizable. Alias por canal. La dirección histórica vive en snapshots, no se relee del maestro. |
| Catálogo | categorías, colecciones, productos, variantes, BOM, canales, tarifas, materiales, embalaje, máquinas | `products` es el diseño. `product_variants` es el SKU con stock. Categoría principal única, copiada a la línea. Colecciones N:M, fuera de los totales. BOM plana, versionada, publicada inmutable. |
| Costes de simulación | escenarios, placas, materiales, perfiles | Calculadora y perfil comparten escenario. `saved` es inmutable. El precio sugerido, el decidido y el vendido son distintos. |
| Comercial | presupuestos, pedidos, expectativas, cierres | `quote_revisions` 1:0..1 `orders` mediante `orders.quote_revision_id` único. Aceptar copia snapshots. La primera confirmación congela importe y unidades. |
| Producción | trabajos, placas, materiales, salidas, asignaciones | El trabajo no mueve stock. La placa posteada es inmutable. Una salida tiene como máximo una operación de entrada. La asignación a pedido no crea otra entrada de stock. |
| Inventario | ubicaciones, operaciones, entradas, balances, reservas, montajes | Operación 1:N entradas. Balance único por variante y ubicación. Reservas de pedido y de reposición compiten por el vendible. El montaje consume componentes y entra el kit en el mismo commit. |
| Logística | envíos, vínculos, líneas, eventos, reparto | N:M pedido–paquete. Un ordinario activo por pedido. El propósito está en la cabecera. |
| Compras y coste | compras, líneas, `cost_events`, `cost_allocations` | El documento, el coste y el pago son hechos distintos. Un coste de paquete se reparte solo por `shipment_cost_allocations`. |
| Tesorería | cuentas, eventos, patas, aplicaciones, conciliaciones | El saldo es la suma de patas posteadas. La conciliación no sobrescribe el libro. |
| Incidencias | incidencias, reembolsos, devoluciones, reposiciones y sus reservas | La incidencia por sí sola no cambia stock, caja ni beneficio. |
| Informes | reconocimiento y `period_closures` | El ingreso nace en la entrega, no en el cobro ni en la confirmación. El mes cerrado bloquea reexpresar sin reapertura. |

Granos especificados en el capítulo 17: familia, SKU, línea de pedido, placa, grupo de piezas, entrada de stock, pata de dinero y línea de reconocimiento. Las vistas no pueden multiplicar importes por colecciones ni por otras relaciones 1:N.

### B.3. Reglas de negocio que el esquema debe poder sostener

Estas reglas están escritas y las pruebas T01–T28 dependen de ellas. El primer incremento de abajo no las implementa todavía; el esquema final no puede omitirlas.

- Precio de línea pactado, con histórico. Cambiar la tarifa no reescribe la línea (T02).
- Importe de línea = redondeo a 2 decimales de `cantidad × precio − descuento`. El descuento es importe de línea, no un porcentaje guardado.
- Reserva independiente del cobro. Disponible = físico vendible − reservas activas de pedido − reservas activas de reposición. Tránsito y cuarentena no se reservan (T04, T05).
- Coste medio móvil sobre unidades ya valoradas. No se recalculan salidas pasadas. Expedir mueve valor a tránsito. Entregar reconoce ingreso y COGS. El kit vale su propio valor, sin sumar otra vez los componentes (T06, T15, T19).
- Placa: material + amortización + mantenimiento + electricidad + otros. Modo total y desglose son excluyentes (T07–T09). Si hay piezas válidas, absorben el coste del grupo. Si no hay válidas, el coste es fallo y no entra stock.
- Precio de escenario con la fórmula del capítulo 09. Los casos T10–T12 cuadran con esa fórmula. Potencia 0,12 kW es dato de la prueba T07, no una potencia real para sembrar.
- Porte común: mayor resto, una sola vez, compensación con `direction = -1` sin borrar el cargo original (T13, T22). Lo que la plataforma cobra al cliente y Bella no ingresa no es ingreso propio (T21).
- Plataforma: cobro bruto, comisión y transferencia son hechos distintos. La transferencia suma cero y no es una venta (T14).
- Anticipo cancelado antes de expedir no es venta. Devolverlo no crea una venta negativa (T16). El reembolso de producto o transporte solo ajusta resultado si la venta ya se había reconocido (capítulo 12, T17).
- Reposición: coste adicional, ingreso 0, unidades vendidas adicionales 0 (T18).
- Cierre de pedido imposible mientras haya expectativas pendientes, salvo `accepted_estimates`, que no convierte estimaciones en reales (T20, I14).
- Mes cerrado: rechazo del ajuste hasta reapertura con motivo de owner (T25, I15).
- La misma clave HTTP no sustituye la unicidad del efecto de negocio (T03, T23, I16).
- `app_runtime` no hace DDL ni corrige libros posteados (T27).

Datos iniciales especificados en el capítulo 21, y solo esos: siete canales con nombre; máquinas P2S 750 €, X2D 825 € y U1 713 €, 3000 h, mantenimiento 0,05 €/h, electricidad 0,1936 €/kWh, potencia desconocida; seis categorías editables; el ejemplo Holder / figura Betty / conjunto sin stock ni precios; cuentas banco, efectivo, Etsy, Vinted y Wallapop sin saldos; ubicaciones vendible, tránsito y cuarentena; EUR, `Europe/Madrid`, márgenes 45/50/55/60 %. Comisiones de plataforma, portes por país, saldos, stock y ventas reales están en la columna «no inventar».

### B.4. Cómo encajan JSON y DBML

El diccionario procesable coincide con el Markdown. Sirve para no perder columnas. No sirve para generar la migración completa: no expresa exclusiones con nulos, unicidad parcial, checks condicionados al estado, cuadre entre filas ni el bloqueo de saldos.

Ciclos de FK que el capítulo 19 ya prevé resolver creando tablas y añadiendo la FK después: `users.created_by`; `categories.parent_id`; `app_settings.supersedes_id`; `quotes.accepted_revision_id` ↔ `quote_revisions.quote_id`; `machines.asset_purchase_line_id` → `purchase_lines`; operaciones de inventario referenciadas desde producción, montaje, compras, envíos y balances; reversiones de coste, dinero, inventario y reconocimiento; `refunds` / `return_lines` / `replacement_lines` → `recognition_events`.

## C. Hallazgos

### C.1. Bloqueantes

Impiden cerrar una base fiel al contrato. No impiden, si se acepta el corte del apartado D, un primer incremento limitado a infraestructura y maestros sin hechos.

#### B1. Unicidad de `import_rows.external_key`

- **Dónde:** capítulo 18; diccionario `import_rows`; T26; R-17.
- **Especificado:** `UNIQUE(entity_type, external_key) WHERE result_id IS NOT NULL`. A la vez: «el scope de external_key incluye la fuente» y «cada lote tiene external_key estable por entidad y fuente».
- **Consecuencia:** si la fuente forma parte de la clave y el índice no la incluye, dos orígenes legítimos con la misma clave chocan. Si el índice es el correcto y la frase solo pide prefijar la clave, una columna de más partiría en dos un hecho que debía ser único. T26 no distingue los dos casos.
- **Propuesta:** elegir una. Opción A: columna `source_key` desnormalizada desde el lote e índice único `(source_key, entity_type, external_key)` donde `result_id` no es nulo. Opción B: el importador incorpora la fuente dentro de `external_key` y el índice queda como está escrito. No crear la tabla de staging hasta elegir.

#### B2. Qué ocupa el único envío ordinario

- **Dónde:** capítulo 10; I09; diccionario `shipments` y `shipment_orders`; T21 y T23.
- **Especificado:** como máximo un paquete `ordinary` activo por pedido. El propósito está en la cabecera, así que un `UNIQUE` de `shipment_orders` no basta. Hace falta bloqueo del pedido. Estados: `draft`, `label_purchased`, `dispatched`, `delivered`, `exception`, `returned`, `cancelled`.
- **Consecuencia:** sin la lista de estados que ocupan el hueco, el trigger puede impedir un segundo envío legítimo o permitir dos paquetes ordinarios del mismo pedido.
- **Propuesta, pendiente de confirmación:** ocupa el hueco cualquier `purpose = ordinary` cuyo estado no sea `cancelled`. `delivered`, `exception` y `returned` siguen ocupándolo. Otro bulto del mismo pedido entra como `return` o `replacement` con incidencia, no como segundo ordinario. `cancelled` libera el hueco.

#### B3. `in_production` y `ready` no tienen comando

- **Dónde:** capítulo 06, flujo `draft → confirmed → in_production → ready → dispatched → delivered`, con salto permitido `confirmed → dispatched`. Capítulo 15: los comandos de pedido son accept, confirm, amend y cancel. El diccionario de `orders.status` incluye los ocho valores.
- **Consecuencia:** un procedimiento que escriba esos estados estaría inventando la transición. Dejarlos solo en el CHECK permite filas que ningún comando especificado sabe producir.
- **Propuesta:** no escribir esos dos estados en el primer esquema operativo. Pendiente: o bien son derivados (producción en curso; reserva que cubre la línea y nada pendiente de fabricar) actualizados por los comandos ya listados, o bien faltan comandos en el capítulo 15. El salto a `dispatched` cuando ya hay stock sí está especificado.

#### B4. Postear una placa no dice si reserva

- **Dónde:** capítulo 08; `production_output_allocations`; comando `POST /production/plates/:id/post` del capítulo 15; prioridad de reservas del capítulo 07.
- **Especificado:** la placa entra las válidas una sola vez. La asignación a la línea es orientativa y no crea otra entrada. Las reservas son otro hecho. El montaje sí transfiere reservas de componente a terminado en el mismo commit. La producción no tiene esa frase.
- **Consecuencia:** al entrar stock, el pedido puede seguir en faltante aunque las piezas se hayan fabricado para él, o el procedimiento puede robar reservas ajenas si alguien «completa» la regla.
- **Propuesta:** el post de placa, hasta nueva decisión, solo inserta la operación de inventario y el fallo si `good_units = 0`. No crea ni reasigna reservas. Pendiente una de estas dos reglas: comando aparte de reserva, o el mismo post asigna solo stock libre a faltantes por `confirmed_at` y `code`, sin reducir reservas activas. La segunda se parece a la prioridad del capítulo 07, pero no está escrita como efecto del comando.

#### B5. `closed_unfulfilled` no está en el catálogo de comandos

- **Dónde:** capítulo 06, comando excepcional; capítulo 12, pérdida de paquete; enum de `orders.status`. El capítulo 15 no lista un `POST` equivalente.
- **Consecuencia:** el estado existe y el efecto exigido es amplio (tránsito, gastos, anticipos, sin ingreso). Implementar un procedimiento ahora fijaría un contrato de transacción que el catálogo no nombra.
- **Propuesta:** reservar el valor en el CHECK y no implementar el procedimiento hasta que el arquitecto confirme nombre, precondiciones y si la pérdida de tránsito, el abono de anticipo y el cierre van en una sola transacción. El texto del capítulo 06 pide resolver todos esos efectos; no detalla el orden ni las filas.

#### B6. `costing_status` y el grano de `cost_expectations`

- **Dónde:** `orders.costing_status` (`open`, `provisional`, `closed`); `cost_expectations`; I14; T20; `order_cost_closures`.
- **Especificado:** el cierre exige expectativas resueltas o estimaciones aceptadas con motivo. La unicidad es `UNIQUE NULLS NOT DISTINCT (order_id, order_line_id, cost_kind)`. Los tipos son `manufacturing`, `packaging`, `shipping`, `commission`, `other`. No se dice qué tipo va a línea, cuál va al pedido, ni qué escribe cada estado de `costing_status`.
- **Consecuencia:** la unicidad actual permite, para el mismo tipo, una fila de pedido y otra por línea. El cierre puede exigir dos veces el porte, o no exigirlo. Un CHECK o un comando de cierre tendría que elegir el grano.
- **Propuesta:** crear las columnas como están y no añadir otro CHECK de grano todavía. Pendiente: `shipping` y `commission` solo con `order_line_id` nulo; `manufacturing` solo con línea; `packaging` y `other` en un solo nivel. Pendiente también el significado de `provisional` (no está definido; no se propone aquí un mapeo como si lo estuviera).

#### B7. kWh medido igual a cero exige justificación y no hay dónde guardarla

- **Dónde:** capítulo 08. `production_plates.measured_kwh` y `scenario_plates.measured_kwh` son nullable. Cero es dato explícito y requiere justificación. Null significa estimar. No hay columna de nota en la placa ni en la placa de escenario. `production_jobs.notes` es de otro grano.
- **Consecuencia:** la regla no se puede cumplir ni auditar. Meter el texto en `rate_snapshot` ocultaría un dato exigible dentro de un JSON cuyo contrato son tarifas y calidad.
- **Propuesta:** columna nullable `measurement_note text` en `production_plates` y en `scenario_plates`, obligatoria por trigger solo cuando `measured_kwh = 0`. No añadirla hasta que se apruebe: es un cambio de diccionario.

#### B8. I15 no nombra las columnas que cierra el mes

- **Dónde:** I15; D05; capítulo 13; `period_closures`; T25.
- **Especificado:** un mes cerrado rechaza insertar o alterar hechos con `effective_on` / `occurred_on` que afecten al informe. La caja tiene conciliación propia y también entra en el cierre. Reapertura con permiso owner y motivo.
- **Consecuencia:** el diccionario usa `recognition_events.effective_on`, `cost_events.occurred_on`, `money_events.occurred_at`, `inventory_operations.occurred_at` y `refunds.approved_at`. I15 no dice cuáles de esas fechas, convertidas a `Europe/Madrid`, quedan bloqueadas. Un trigger sobre un subconjunto equivocado deja reexpresar un mes cerrado o impide una corrección de otro libro.
- **Propuesta:** no escribir el trigger de cierre en el primer incremento. Pendiente la lista cerrada de columnas. Como mínimo el texto obliga a mirar reconocimiento y caja; no basta para afirmar inventario, compras o reembolsos.

#### B9. Idempotencia de reconocimiento sin índices únicos donde la FK no es inversa

- **Dónde:** `recognition_events` («efecto de entrega único por pedido; demás fuentes únicas mediante sus FK inversas»); `recognition_lines.source_cost_allocation_id` y `source_shipment_allocation_id`; I16; T15 y T23.
- **Especificado:** la entrega no se reconoce dos veces. Reembolso, recuperación y reposición apuntan al evento desde la fila de origen (`refunds`, `return_lines`, `replacement_lines`), y esa FK puede ser única. El COGS y el porte apuntan al revés: la línea de reconocimiento guarda la asignación.
- **Consecuencia:** repetir una entrega o un reparto puede duplicar ingreso o coste aunque la clave HTTP sea distinta. El diccionario no declara el único parcial que esa frase necesita.
- **Propuesta:** índices únicos parciales, si se confirman: un `recognition_events` con `kind = delivery` por `order_id` no nulo; `source_cost_allocation_id` único donde no sea nulo; `source_shipment_allocation_id` único donde no sea nulo. No darlos por aprobados: hay que confirmar si un ajuste posterior del mismo origen es una fila nueva de `cost_adjustment` (entonces el único debe excluir ese tipo) o una reversión más un evento nuevo.

#### B10. `replacement_reservations` no repite la unicidad ni el tope de cantidad

- **Dónde:** `reservations` tiene único parcial de activas por línea, variante, ubicación y `bom_item`. `replacement_reservations` dice que usa el mismo algoritmo y los mismos bloqueos, y no declara ese único ni que la suma no supere `replacement_lines.quantity`. I05 cubre el tope contra stock vendible, no contra la demanda de la reposición.
- **Consecuencia:** dos filas activas pueden comprometer dos veces la misma reposición sin violar el texto literal del diccionario, y el disponible bajaría de más.
- **Propuesta:** mismo `UNIQUE NULLS NOT DISTINCT (...) WHERE status = active` y trigger de suma activa `<= replacement_lines.quantity`. Es una ampliación del diccionario; queda pendiente de aprobación. El tope contra stock vendible de I05 se implementa igual para las dos tablas y ese sí está especificado.

#### B11. Prefijos de numeración incompletos

- **Dónde:** `number_counters.entity_kind`: «CLI, PRD, PTO, PED, IMP, ENV, GAS, MOV, INC y otros». El diccionario además nombra MON (montaje), COM (compra), CTA (cuenta) y DIN (dinero). El ejemplo del capítulo 15 muestra `PED-000123`. `product_variants.sku` y `costing_scenarios.code` son automáticos y no tienen prefijo. El ancho de relleno no está en el diccionario.
- **Consecuencia:** la función de códigos no puede crearse sin inventar prefijos o el formato. Los huecos sí están permitidos (T01).
- **Propuesta:** no implementar el generador en el primer incremento. Pendiente: prefijo y formato de SKU y de escenario, y si el ejemplo de seis dígitos es normativo para el resto. Los prefijos escritos en el diccionario no hace falta inventarlos; falta cerrar los que dicen «automático» sin sigla.

#### B12. `ON DELETE CASCADE` sin lista de FK

- **Dónde:** capítulo 04. Por defecto `RESTRICT`/`NO ACTION`. `CASCADE` solo para borradores eliminables y sesiones caducadas.
- **Consecuencia:** no está la lista de borradores que se pueden borrar físicamente ni qué hijos acompañan el borrado. Elegir `CASCADE` en sesiones, líneas de presupuesto o escenarios sería una decisión no escrita.
- **Propuesta para desbloquear el DDL:** todas las FK del primer incremento, sesiones incluidas, en `NO ACTION`/`RESTRICT`. Borrado físico de sesiones fuera de alcance; la revocación especificada es `revoked_at`. Revisar `CASCADE` solo cuando exista la lista de agregados borrables.

#### B13. Semillas cuya fila no está cerrada

No bloquean las tablas. Bloquean una semilla que pretenda cumplir el capítulo 21 entero sin inventar.

- **Canales.** Nombres especificados: particular, Etsy, Vinted, Wallapop, WhatsApp, presencial, web. `default_shipping_manager` solo está escrito para Vinted y Wallapop (`platform`) y para Etsy y particular (`bella`). WhatsApp, presencial y web no tienen gestor por defecto. Capítulo 10 frente al capítulo 21 y a `channels`.
- **Material PLA.** El capítulo 09 fija la referencia 22 €/kg como estimación. El capítulo 21 no lo pone en la tabla de semillas. Marca y color no aparecen. Sembrar PLA completa el motor de costes e ignora el silencio del capítulo 21; omitirlo deja la referencia del capítulo 09 fuera de la base.
- **Holder, figura Betty y conjunto.** El capítulo 21 pide prepararlos, sin stock ni precios. No asigna categoría ni `kind` por escrito, aunque el capítulo 05 describe holder y figura como componentes y el conjunto como kit. La categoría de cada uno no está dicha.
- **U1.** 713 / 3000 h se escribe como `0,237666…` €/h y la columna es `numeric(18,8)`. El decimal periódico no cabe exacto en ocho posiciones. P2S (0,25) y X2D (0,275) sí son exactos. T07 no usa U1.
- **`app_settings`.** El diccionario dice que ahí viven moneda, zona, márgenes y numeración, sin nombres de clave ni esquema JSON.
- **Propuesta:** el primer incremento crea las tablas y siembra solo filas cuyas columnas obligatorias están todas escritas: categorías por nombre; máquinas P2S y X2D con sus tarifas exactas; U1 con coste, vida y tarifas de mantenimiento y energía, dejando el redondeo de `depreciation_per_hour` para cuando se apruebe la escala; cuentas y ubicaciones sin saldos ni cantidades. No sembrar WhatsApp, presencial, web, PLA, los tres SKU de ejemplo ni filas de `app_settings` hasta cerrar B13. Los códigos visibles de cuentas y ubicaciones no están especificados: cualquier código concreto sería propuesta y no entra en la semilla aprobada por esta nota.

#### B14. Matrices de compra y de coste no tabuladas

- **Dónde:** `purchase_lines.destination` y `line_kind`; `cost_events.kind` y `recognition_treatment`; capítulos 11 y 13.
- **Especificado, y solo esto debe convertirse en CHECK de momento:** `material` exige `material_id` y unidad `kg`; `stock` exige `variant_id` y cantidad entera; `personal` no entra en la valoración del taller; el coste de un envío no tiene además `cost_allocations`; `requires_payment = false` impide un pago; posted exige importe conocido; `direction` es +1 o −1 y `amount` es absoluto.
- **Consecuencia:** un CHECK de todas las combinaciones destino/tipo o tipo/tratamiento inventaría política (por ejemplo, si `account_activity` puede ser `asset`).
- **Propuesta:** CHECK únicamente de las frases ya citadas. La matriz completa queda pendiente y no se rellena por simetría.

### C.2. Mejoras y observaciones que no bloquean el DDL

#### M1. Alineación de diccionario

Markdown, JSON y DBML coinciden en las 76 tablas. No hay columnas huérfanas ni FK a tablas inexistentes. La matriz no cita tablas ausentes. Esto no cierra los bloqueantes de reglas.

#### M2. Los diagramas son subconjuntos coherentes

Las aristas que dibujan no contradicen el diccionario. No muestran `replacement_reservations`, trabajos de producción, expectativas, cierres ni el padre `recognition_events`. No deben usarse como lista de FK. Mejora posterior: ER por dominio generado desde el esquema real, que es el paso 9 del capítulo 19.

#### M3. Fusión de clientes

El capítulo 05 pide fusión explícita, auditoría y snapshots intactos. No hay `merged_into_id`. La auditoría polimórfica puede sostenerlo. Una FK haría la fusión consultable sin depender del JSON de auditoría. Es mejora, no un requisito escrito.

#### M4. Modo de importación

El capítulo 18 define dos modos excluyentes por tramo. `import_batches` no tiene columna de modo. T26 se puede detectar buscando un `opening` junto con movimientos anteriores. Una columna de modo haría la exclusión estructural. Mejora ligada a B1; no sustituye la decisión de la clave.

#### M5. Adjuntos

`attachments` exige exactamente uno de cliente, producto, pedido, compra o incidencia. No hay padre envío, máquina ni presupuesto. Una etiqueta de paquete no tiene sitio propio. Mejora si el arquitecto quiere ese padre; el capítulo 16 habla de fotos y archivos de catálogo, que sí caben en `product_id`.

#### M6. Historial de reapertura de mes

`period_closures` es una fila por `month_start`, y reapertura actualiza estado y motivo. El historial de ciclos depende de `audit_events`. Coherente con lo escrito. Una tabla de actos de cierre conservaría cada motivo sin apoyarse solo en el JSON de auditoría.

#### M7. Tope de compensaciones

Una compensación apunta a `adjusts_cost_event_id` y puede haber varias. El texto no dice que la suma de abonos no supere el cargo. No se añade ese tope como si estuviera especificado. Conviene decidirlo antes del procedimiento de porte, no antes de crear la columna.

#### M8. Forma de la pata de apertura

`money_legs` detalla receipt, payment, refund, supplier_refund, contribution, withdrawal y transfer. De opening y reversal dice «según contrato documentado». La reversión sí está descrita: copia las patas con signo contrario y no es un segundo cobro. La apertura no dice si es una sola pata ni si el signo puede ser negativo. Pendiente del procedimiento de tesorería, no de la existencia de la tabla.

#### M9. Esquemas JSON

Hace falta validar, no dejar JSON libre, en personalización, snapshots de dirección, tarifa, comisión y de cierre. Las claves están esbozadas y no hay JSON Schema. Cabe en procedimientos cuando existan los comandos. No impide columnas `jsonb`.

#### M10. Imagen Docker

`compose.db.yml` fija `postgres:18` y el volumen en `/var/lib/postgresql`, coherente con el README y con R5. D02 y el README piden fijar versión menor y digest al hacer reproducible el repositorio. Es trabajo del incremento de infraestructura, no un defecto de regla de negocio. El rol `bella_migrator` que crea la imagen oficial es superusuario. El capítulo 03 pide un rol de ejecución distinto, sin DDL y sin UPDATE/DELETE sobre libros. Ese rol todavía no existe: es entregable, no contradicción.

#### M11. `schema_migrations` no está en el diccionario

El capítulo 19 la exige, con checksum. Es infraestructura, no una entidad de negocio. Propuesta de columnas cuando se implemente: versión, nombre, checksum, aplicada en. No forma parte del diccionario de 76 tablas y no debe mezclarse con él.

#### M12. Faltantes de producción

No hay tabla de necesidades. El capítulo 07 las define como presentación del hueco, no como stock inventado. Deben salir de una vista (demanda − reservas). No es una omisión respecto del diccionario.

#### M13. Parámetros que no deben colarse en la semilla real

Especificado y fácil de violar: comisiones de los ejemplos, 0,12 kW, importes T01–T28, saldos de apertura no comunicados, recargo de fallos distinto de cero y mano de obra imputada. El dataset de pruebas y el demo van separados de la semilla de configuración y de cualquier base real.

## D. Plan de fases y primer incremento

El orden especificado es el del capítulo 19. API y React quedan fuera hasta el paso 9. Esta revisión es el paso 1 solo en la parte de lectura: los ADR de D01–D05 se escribirían al empezar a implementar, no en esta fase.

### D.1. Fases propuestas después de esta revisión

| Fase | Contenido | Depende de |
| --- | --- | --- |
| 0 | Esta revisión. | Hecho al aceptar el documento. |
| 1 | Incremento de abajo: infraestructura y maestros sin hechos económicos. | B12 y B13 solo en el borde de la semilla. No espera B1–B11. |
| 2 | Hechos comerciales editables: presupuestos, pedidos, líneas, expectativas y cierres. CHECK locales y FK. Sin procedimientos de aceptar, reservar ni cerrar. | Decisión de B3 y B6 antes de los procedimientos, no antes de las tablas. |
| 3 | Inventario: operaciones, entradas, balances, reservas de pedido, ubicaciones ya sembradas. Procedimientos de reserva, bloqueo `FOR UPDATE` e I05–I06. | B10 si entran reservas de reposición. |
| 4 | Producción y montaje, con inmutabilidad de placa posteada e I07–I08. | B4 y B7 antes de los procedimientos. |
| 5 | Envíos, reparto de porte e I09–I11. | B2 y M7. |
| 6 | Compras, costes, tesorería e I10. | B14 y M8. |
| 7 | Incidencias, devoluciones, reposiciones. | B5 y B10. |
| 8 | Reconocimiento, cierres de mes, vistas de informe e I14–I16. | B6, B8 y B9. |
| 9 | Importación, semillas que sigan pendientes, demo separado, T01–T28, backup/restore, diccionario generado desde el esquema. | B1 y B11. |
| 10 | API NestJS y después React. | Fase 9 aceptada. |

Propuesta de lectura de D01–D05, todavía no aprobada: la base puede seguirlas porque los capítulos 07, 13 y 14 y las pruebas T06–T08, T17 y T25 ya describen coste medio, BOM plana, tránsito, cuarentena, resultado técnico separado de la caja y ajustes en fecha efectiva. Sustituirlas exigiría cambiar esas pruebas. El ADR correspondiente se redacta al abrir la fase 1, con el motivo y sin presentarlas como decisión del propietario distinta de lo que el contrato ya somete a prueba.

La numeración de migraciones es inmutable una vez aplicada. No se usa `synchronize`. Cada migración va en transacción cuando PostgreSQL lo permita. `CREATE INDEX CONCURRENTLY` no aplica al primer esquema vacío.

Estructura de repositorio propuesta, sin tocar `docs/spec/`:

- `db/migrations/`
- `db/seeds/`
- `db/tests/`
- `docs/adr/` cuando empiece la implementación
- más adelante `apps/api`, `apps/web`, `packages/contracts`, `packages/domain-calculations`

El compose del paquete sigue siendo el de desarrollo de la base. Fijar digest es un cambio de ese ejemplo o un compose de repositorio que lo referencie; no se decide aquí el mecanismo.

Extensiones previstas cuando haga falta la regla, no antes: `btree_gist` para exclusiones de vigencia. `gen_random_uuid()` está en el núcleo de PostgreSQL 18. Los intervalos de tarifa y BOM son semiabiertos `[valid_from, valid_to)`. Un `EXCLUDE` no trata dos `NULL` como el mismo canal general: la regla I03 pide controlarlo expresamente. Propuesta técnica, no de negocio: restricción de exclusión parcial para canal no nulo y otra para canal nulo, o un trigger con bloqueo del SKU. Lo mismo para prefijo postal y canal en `shipping_rates`.

### D.2. Primer incremento propuesto

Nombre de trabajo: **DB-1, infraestructura y maestros**. No incluye pedidos, stock, dinero, producción, envíos, incidencias ni reconocimiento. No incluye generador de códigos (B11), triggers de mes (B8), importación (B1) ni procedimientos de comando.

Objetivo comprobable por otra persona: clonar, copiar `.env.example` a `.env`, levantar `compose.db.yml`, aplicar migraciones y semillas, y obtener siempre el mismo esquema de maestros, sin filas de negocio.

#### Alcance incluido

1. Tabla de control `schema_migrations` con checksum, fuera del diccionario de negocio (M11).
2. Rol `app_runtime` sin `SUPERUSER`, sin `CREATEDB` y sin DDL. En este incremento no recibe `INSERT`/`UPDATE`/`DELETE` sobre nada: todavía no hay libros, y el capítulo 03 prohíbe usar el superusuario de Compose como credencial de la API. La API no se conecta.
3. Extensión `btree_gist`.
4. Tablas de sistema salvo las que arrastran bloqueantes: `users`, `user_sessions`, `app_settings`, `number_counters`, `idempotency_requests`, `audit_events`, `outbox_events`. Columnas comunes una sola vez, tal como pide el capítulo 04. `audit_events` solo insertable, ya en este incremento, para el rol que exista; ningún rol de aplicación recibe `UPDATE`/`DELETE`.
5. CRM y catálogo completos en columnas: `customers`, `customer_addresses`, `customer_aliases`, `suppliers`, `categories`, `collections`, `products`, `product_variants`, `product_collection_links`, `bom_versions`, `bom_items`, `channels`, `price_versions`, `channel_fee_versions`, `shipping_rates`, `materials`, `material_rate_versions`, `packaging_items`, `machines`, `machine_rate_versions`.
6. `machines.asset_purchase_line_id` nullable y **sin FK** hasta que exista `purchase_lines`.
7. CHECK locales ya escritos: enums, importes no negativos donde el diccionario lo dice, tasas de comisión en `[0, 1)`, cantidades de BOM `> 0`, email único por `lower(email)`, un único `is_default` vigente por cliente, nombres de categoría `UNIQUE NULLS NOT DISTINCT (parent_id, name)`, ciclos de categoría, BOM sin autorreferencia y sin componente `kit`, solapes de tarifa publicada y de precios con el tratamiento de `NULL` de I03.
8. Índice B-tree en cada FK de estas tablas.
9. Semilla idempotente mínima, solo filas completas según B13: las seis categorías por nombre; canales particular y Etsy con `bella`, Vinted y Wallapop con `platform`; tres máquinas activas con los importes y horas especificados; tarifas de máquina con mantenimiento 0,05, electricidad 0,1936, `average_kw` null y `power_quality = unknown`; `commissioned_on` null; cuatro cuentas EUR `available` sin evento de apertura; tres ubicaciones, una por `kind`, sin cantidades. La depreciación de U1 no se inserta hasta cerrar el redondeo: se puede insertar la máquina y dejar la fila de tarifa de U1 pendiente, o aplazar las tres tarifas de máquina si se prefiere una semilla homogénea. Propuesta preferida: sembrar tarifas de P2S y X2D, y no la de U1, y dejarlo escrito en el informe del incremento.

`stock_locations` y `money_accounts` son maestros de inventario y tesorería. Entran aquí porque el capítulo 21 los siembra y porque no contienen saldos. No entran `inventory_balances`, `money_events` ni `money_legs`.

#### Alcance excluido

- `attachments` e `import_batches` / `import_rows` (FK futuras y B1).
- Escenarios de coste: sus columnas están definidas, pero el JSON de snapshots no tiene esquema (M9) y no hacen falta para probar maestros. Van al inicio de la fase 4 o en un incremento propio anterior a la calculadora.
- Cualquier pedido, reserva, placa, compra, envío, asiento o reconocimiento.
- Vistas de negocio, T01–T28 (salvo las pruebas de maestros de abajo), backup restaurado con datos de negocio, API y React.
- Dataset demo y contraseña de propietario. El diccionario prohíbe una contraseña conocida en semillas. El usuario owner se crea después, por un medio explícito, no en `db/seeds`.

#### Pruebas de este incremento

Contra PostgreSQL 18 real, base vacía:

- La migración aplicada dos veces no duplica semillas ni cambia checksums.
- No existen filas en tablas de hechos porque esas tablas no existen.
- Categoría cíclica rechazada.
- Dos precios generales solapados del mismo SKU rechazados; un precio de canal puede coexistir con el general.
- BOM con componente kit o autorreferencia rechazada.
- Segundo `is_default` activo del mismo cliente rechazado.
- `app_runtime` no crea tablas ni inserta en `audit_events` si no se le concedió, y no es propietario del esquema.
- Las tarifas sembradas de P2S y X2D son 0,25 y 0,275 €/h. No aparece 0,12 kW. No hay `money_legs` ni `inventory_entries`.

#### Criterio para pasar al siguiente incremento

El arquitecto acepta este corte y resuelve, antes de la fase que corresponda, B1–B11 y las filas abiertas de B13. B12 queda desbloqueado solo si se acepta `NO ACTION` en todo el DDL inicial.

No se considera terminada la base del capítulo 19 por haber creado estos maestros.
