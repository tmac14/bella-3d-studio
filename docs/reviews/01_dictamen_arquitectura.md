# Bella 3D Studio · Dictamen de arquitectura 01

20 de diciembre de 2026 · Revisión de fase 0 · Para el propietario y el implementador

**Decisión.** Se acepta la revisión como análisis inicial. Se devuelve el alcance DB-1 para dividirlo. Se autoriza únicamente el cambio documental G0 descrito al final. Este dictamen no autoriza ejecutar migraciones, levantar PostgreSQL, instalar dependencias ni construir la API.

## 1. Qué se comprobó

El propietario ha mostrado el repositorio en Ubuntu WSL 2, rama main, commit 34c59cb sobre a7323a6. La terminal llega a Docker Desktop. Grok comunicó que su primer comando aislado no llegó al socket y que sí funcionó fuera de ese aislamiento. Eso no demuestra que los futuros comandos aislados tengan acceso. No hace falta cambiar permisos para G0.

Se leyó la revisión de 341 líneas remitida por el propietario y se contrastó con el paquete v3.0 disponible, no con un clon remoto. La referencia de cada capítulo es la misma en el Markdown y el PDF. El informe de Grok declara lectura integral del Markdown y muestreo del PDF. Es suficiente para este análisis, sin certificar equivalencia literal de cada página.

- Los nombres, tipos, nulabilidad y referencias inspeccionados concuerdan en las 76 tablas de JSON, Markdown y DBML, considerando las enumeraciones como texto en DBML. Hay 554 campos específicos, cinco comunes por tabla y 235 referencias contando las comunes. Se han localizado los nombres de las 76 tablas y los identificadores T01–T28 en el PDF de 84 páginas. No se ha compilado DBML ni ejecutado DDL.
- El CSV contiene 19 requisitos y **27 pruebas distintas**. Falta T11. En la matriz complementaria de G0 vincular R-06 y R-09 con T11. R-02 enlaza T02, que verifica precios y no acredita la fusión de clientes. R-18 enlaza T27, que no cubre por sí solo la autorización de adjuntos. Conservar los vínculos originales y anotar límites.
- Recálculo decimal independiente de T07–T08, T10–T12. La placa cuesta 3,286464 €, dos válidas absorben 1,643232 € cada una. Con coste 5 € los precios son 9,09 / 10,00 / 11,11 / 12,50 €. En T11 el valor previo al redondeo es 12,88448 € y el precio 12,88 €. En T12 el precio es 12,50 €, la comisión 1,25 € y el beneficio 6,25 €. Son comprobaciones aritméticas, no resultados del software.
- La propuesta D.2 habla de cuatro cuentas. Los capítulos 11 y 21 exigen **cinco**. También difiere la carpeta propuesta de ADR. Usar solo docs/decisions/.

## 2. Criterio de decisión

A01–A05 siguen vigentes. Adopto D01–D05 como base de diseño del arquitecto, sujeta a las aclaraciones siguientes. No atribuir al propietario las decisiones nuevas. Ante conflicto con una regla acordada, señalarlo y detener solo la parte afectada. Mantener docs/spec/ como referencia inalterada de la v3.

| ADR | Decisión de diseño | Alternativa descartada y motivo |
|---|---|---|
| D01 | Monolito modular NestJS, TypeScript, REST /api/v1, node-postgres y SQL versionado. React con Vite después de la base. | Dividir en servicios ahora complicaría las transacciones de stock y dinero. |
| D02 | PostgreSQL 18, UUID internos y series visibles. Fijar imagen por versión menor y digest verificados en DB-0. | Una etiqueta flotante impide repetir exactamente una instalación. |
| D03 | Coste medio móvil del vendible, composición directa versionada, tránsito y cuarentena. Conservar valor de cada expedición. | Promediar de nuevo en tránsito cambia el coste de pedidos ya expedidos. |
| D04 | Resultado técnico separado de caja, conciliación de gastos reales y costes imputados. | Restar compra y consumo duplicaría el gasto. |
| D05 | Ajustes a fecha efectiva propia. Reexpresión de periodos solo tras reapertura autorizada. | Recalcular ventas antiguas con tarifas actuales destruye el histórico. |

**Estados de este dictamen.** Resuelto significa criterio técnico elegido para documentar. Condicionado significa que falta la evidencia o la decisión señalada antes de implementar ese dominio. Ninguna fila da permiso por sí sola para programar.

## 3. Resolución de B1–B14

### B1 · Identidad de importación — resuelto para el diseño

Capítulo 18, R-17, T26. Elegir A. Incorporar source_key estable, obligatorio y sin espacios vacíos en lote y fila. La clave identifica al origen lógico, incluida la cuenta cuando corresponda. No derivarla del nombre de fichero ni del hash. Exigir correspondencia de (batch_id, source_key) con (id, source_key) único del lote mediante FK compuesta. Índice único parcial por (source_key, entity_type, external_key) para filas aplicadas con result_id presente. Mantener UNIQUE(batch_id,row_number). Misma identidad con contenido cambiado genera conflicto revisable, nunca una segunda venta. Dos orígenes diferentes con la misma referencia externa pueden coexistir. No se deduplicará automáticamente una misma venta entre fuentes distintas.

### B2 · Envío ordinario — resuelto con condición de concurrencia

Capítulo 10, I09. Un vínculo ordinario ocupa el pedido desde draft, incluido label_purchased, dispatched, delivered, exception y returned. Solo cancelled anterior a expedición o desvinculación de borrador libera el vínculo. Una etiqueta cancelada no borra el cargo ni inventa un abono. Tras expedición, otra salida exige incidencia y propósito de reposición. Bloquear los pedidos por UUID ordenado y comprobar pertenencia, cliente y destino también al editar vínculos, propósito, estado o destino. Un trigger que solo cuente filas sin serializar no basta.

### B3 · Estados de preparación — resuelto en parte

Capítulos 6–8 y 15. Conservar los ocho valores. Prohibir un PATCH libre. ready exige cobertura total mediante reservas activas de terminados de las líneas vigentes. Reservar componentes sin montar no basta. Mantener el salto desde confirmed a dispatched si las mismas validaciones se satisfacen de forma atómica. Para in_production falta vincular el trabajo al pedido antes de disponer de salidas válidas. Documentar como propuesta un comando explícito de inicio vinculado a trabajo y línea, con cantidad objetivo, estado y liberación al cancelar. No inferir el vínculo de dos SKU iguales. Resolver la relación y la transición de vuelta tras modificación antes de DB-2. No eliminar el estado para simplificar el esquema.

### B4 · Entrada de producción y reserva — criterio propuesto al propietario

Capítulos 7–8. Mantener el registro de placa independiente de la asignación orientativa. Propuesta inicial: un comando explícito de cubrir faltantes, con previsualización, reserva solo el libre por prioridad, nunca desplaza reservas activas y se puede repetir sin duplicar. Alternativa pendiente: ejecutarlo automáticamente tras registrar cada placa. Ninguna opción puede crear una segunda entrada de stock. Aclarar con el propietario antes del flujo de taller. La reserva de confirmación y la transformación de reservas al montar siguen siendo obligatorias.

### B5 · No entregado — resuelto con separación de caja

Capítulos 6, 11, 12 y 15. Añadir al contrato POST /orders/:id/close-unfulfilled. Pedido expedido, nunca entregado, con incidencia abierta y resolución documentada por línea. En una transacción, conciliar el tránsito imputable, registrar recuperado o perdido, coste y porte no recuperable, obligación pendiente por anticipos, estado final, auditoría e idempotencia. Si un mismo paquete incluye más pedidos, no liquidar sus unidades por arrastre. No duplicar abonos ya aprobados. El pago es un movimiento separado cuando ocurra. El saldo a favor no desaparece por cerrar el pedido. Definir fecha de cierre y fuente de pérdida en DB-2. No admitir entrega anterior, ingreso de venta ni cobro ficticio.

### B6 · Expectativas y cierre — resuelto para el diseño

Capítulo 13, I14, T20. Una expectativa manufacturing por línea y una por pedido para cada uno de shipping, commission, packaging y other. El detalle real sigue en las asignaciones. Si existen varios gastos de un tipo, la expectativa agrega su cobertura, sin sumarse al gasto real. Exigir generación completa al confirmar y al modificar. Nunca aceptar cierre por ausencia de filas. Línea y pedido deben coincidir. Aplicar unicidad con nulos equivalentes y CHECK de nivel. No aplicable requiere motivo.

open al iniciar o reabrir sin reconocimiento, provisional con reconocimiento y sin acta vigente, closed solo con acta vigente y todas las evidencias. Un coste desconocido impide cerrar. Solo el propietario puede cerrar con estimaciones conocidas y motivo, conservando su calidad. Un ajuste posterior que cambie el cálculo invalida el cierre vigente con reapertura auditada antes de una nueva revisión. El pedido y el periodo tienen cierres distintos. Verificar separadamente la liquidación de un pedido no entregado.

### B7 · Energía a cero — aceptado con corrección

Capítulo 8. Añadir measurement_note text nullable a production_plates y scenario_plates. Basta un CHECK local. Prohibir negativos y no finitos. Con measured_kwh = 0 exigir nullif(btrim(measurement_note),'') IS NOT NULL. NULL permite estimación con potencia conocida. Si también falta potencia, mantener pendiente. No usar 0,12 kW en datos reales.

### B8 · Mes cerrado — resuelto para la política de fechas

Capítulos 13–14, I15, T25. Bloquear el efecto, no la creación de un borrador. Fechas date se interpretan como días civiles. Para instantes usar Europe/Madrid antes de calcular el mes. La moneda y los informes internos no convierten este cierre en contabilidad fiscal.

| Efecto | Fecha controlada |
|---|---|
| Reconocimiento y ajustes | recognition_events.effective_on |
| Coste contabilizado | cost_events.occurred_on |
| Caja y stock contabilizados | money_events.occurred_at e inventory_operations.occurred_at |
| Aprobación que afecta saldo o resultado | refunds.approved_at |
| Cartera, entregas e incorporación de compra al informe | orders.confirmed_at, orders.delivered_at y purchases.purchased_on, al producir su efecto |
| Recepciones, inspección, pérdidas o devoluciones | Fecha de cada operación de stock, coste, dinero o reconocimiento que generen. Validar concordancia con el documento. |

Controlar también los hijos y los cambios de fecha con efecto sobre mes origen o destino. Conservar el histórico al actualizar estados operativos en meses posteriores. El cierre y los comandos que contabilizan deben compartir un bloqueo transaccional por mes incluso si aún no existe fila de cierre. Bloquear varios meses en orden estable. Un abono de enero referido a diciembre cerrado entra en enero. Reescribir diciembre exige reapertura del propietario con motivo. Probar carrera cierre frente a asiento y corte UTC 31/12 23:30, que corresponde a enero en Madrid.

### B9 · Unicidad económica — aceptar la entrega, corregir los repartos

I16 y capítulo 13. Una entrega ordinaria por pedido mediante índice único parcial sobre order_id para kind=delivery, que exige pedido no nulo. Conservar vínculo único de cada reembolso, recuperación y reposición a su reconocimiento. El coste vendido (COGS) nace de la salida trazable de inventario. No nace de source_cost_allocation_id.

No imponer UNIQUE global a cada FK de asignación de recognition_lines antes de decidir si hay varias líneas por origen. Un porte de 5 € imputado a un pedido con dos productos puede distribuirse en 2 € y 3 €. Exigir una sola aplicación económica por asignación y revisión, con detalle 1:N que cuadre. Propuesta de diseño para DB-2: cabecera de aplicación por origen tipado con FK, unicidad de la aplicación original, detalles dependientes y ajuste o reversión con identidad nueva vinculada. Prohibir reutilizar una revisión reconocida tras cambiar active. Una reversión no habilita otra entrega. La clave HTTP nunca sustituye la clave de negocio.

### B10 · Reposición y reservas — corregido

I05, T05, T18. Aceptar índice único parcial de reservas activas por (replacement_line_id, variant_id, location_id, bom_item_id) con NULLS NOT DISTINCT. No aceptar SUM(quantity) <= cantidad solicitada mezclando piezas y kits. Aplicar también a reservas ordinarias:

- Q es la demanda todavía no servida. F es el total activo de unidades terminadas del SKU exacto en todas las ubicaciones vendibles. Exigir 0 ≤ F ≤ Q.
- Para cada componente i de la composición congelada, sumar su reserva activa en todas las ubicaciones. Límite individual = (Q − F) × cantidad de i por kit. Exigir SKU y pertenencia exactos. Para SKU simple solo se admite terminado. Bloquear demanda y balances, incluyendo las dos clases de reserva, y comprobar el estado final de la transacción.
- Ejemplo: una reposición de un kit permite reservar un holder y una figura. Son dos piezas para una unidad. Cuando se reserva el kit completo, el límite de componentes pasa a cero. La transformación de reservas debe ser atómica.
- Para reposición de un SKU distinto del original, congelar replacement_lines.bom_version_id cuando sea kit. Registrar cuándo se aprobó la reposición para aplicar prioridad. Ninguno de esos dos datos figura hoy en la línea.

### B11 · Numeración — resuelto

Capítulo 4 y T01. Prefijo fijo, guion y entero positivo de al menos seis cifras. Después de 999999, continuar con 1000000 sin truncar. No reiniciar al cambiar de año ni reutilizar códigos. Serie independiente por entidad, con alta de contador concurrente segura y actualización atómica. No generar por conteo de filas. No es una serie de facturas.

| Entidades | Prefijos en el mismo orden |
|---|---|
| customers, products, product_variants, costing_scenarios | CLI, PRD, SKU, SIM |
| quotes, orders, production_jobs, assembly_runs | PTO, PED, IMP, MON |
| inventory_operations, shipments, purchases, cost_events | MOV, ENV, COM, GAS |
| money_accounts, money_events, incidents, import_batches | CTA, DIN, INC, LOT |

SKU, SIM y LOT son decisiones técnicas nuevas. Canales, ubicaciones y máquinas usan claves de catálogo estables. El generador de altas debe entregar códigos automáticos también para nuevos maestros. Las semillas identifican los conocidos por una clave determinista y no avanzan contadores en cada ejecución.

### B12 · Borrado — aceptado

Capítulos 4 y 17. ON DELETE NO ACTION por defecto en la primera versión. Revocación de sesiones, archivo de maestros y reversión de hechos. Excepciones de borrado físico solo mediante cambio documentado, con prueba de no pérdida de históricos. No dejar una FK futura como UUID libre. Añadir la columna y su FK en la misma migración cuando el destino exista, o imponer temporalmente que la columna sea NULL.

### B13 · Datos iniciales — corregido

Capítulos 5, 9, 11 y 21. Separar configuración, ejemplos de catálogo, datos de prueba y hechos reales. No insertar una fecha histórica por conveniencia.

- Cinco cuentas disponibles EUR, una para banco, efectivo, Etsy, Vinted y Wallapop. No registrar aperturas, ingresos, stock, saldos retenidos ni precios ficticios. Tres ubicaciones lógicas sellable, in_transit, quarantine.
- Siete canales. Vinted y Wallapop con platform, Etsy y particular con bella. Propuesta para confirmar antes de sembrar: WhatsApp y web con bella, presencial con pickup. Son preferencias editables, no reglas de cobro.
- Seis categorías del capítulo 21. El ejemplo de servilletero va en servilleteros con dos component vendibles y un kit vendible. Holder = base y varilla como SKU indivisible. Evitar crear unidades de stock o movimientos al introducirlos. Cargar este ejemplo solo al solicitar el catálogo inicial.
- Tres máquinas activas según v3, sin fecha de puesta en servicio inventada, vida 3000 h, tarifas de amortización 0,25000000 / 0,27500000 / 0,23766667 €/h para P2S / X2D / U1. Redondear el cociente decimal una vez a ocho decimales. No excluir U1. Mantenimiento 0,05 €/h, electricidad 0,1936 €/kWh. average_kw NULL y power_quality unknown.
- PLA de referencia a 22 €/kg estimado, sin marca ni color ficticios. La potencia, tarifas comerciales y portes desconocidos siguen pendientes. Las preferencias de moneda, zona, idioma, márgenes y numeración requieren sus claves y esquemas documentados antes de introducir filas.
- valid_from es obligatorio. Antes de sembrar tarifas o publicar la composición se exigirá fecha efectiva de configuración explícita, separada de commissioned_on y de fechas de compra. Sin valor se pospone la fila temporal y se informa. En pruebas usar una fecha fija de fixture. Nunca aplicar la tarifa actual retroactivamente por defecto. Repetir la semilla no debe sobrescribir ajustes del propietario ni consumir nuevos códigos.

### B14 · Compras — parcialmente cerrado

Capítulo 11. Mantener las comprobaciones locales identificadas. El motivo de la compra y el uso económico del artículo son conceptos distintos. Toda compra de uso personal queda fuera del resultado y del stock del taller, aunque afecte a la cuenta con la que se paga. Un artículo de reventa entra al SKU recibido. Un material conserva coste de adquisición por kg. Una máquina es inversión. Separar portes de adquisición capitalizados del gasto de envío al cliente. No deducir compra y consumo a la vez.

Problema adicional: account_activity describe un motivo que puede coexistir con cualquiera de los usos anteriores. Propuesta para el propietario: indicador independiente en la línea de compra, destino real obligatorio, motivo en la compra. Hasta resolverlo no codificar una combinación por intuición. DB-2 debe presentar la matriz de estados permitidos, prohibidos y pendientes con su efecto en caja, inventario y resultado.

## 4. Observaciones M1–M13

| ID | Dictamen y condición |
|---|---|
| M1 | Aceptar coincidencia estructural. Corregir la brecha de T11 y auditar cobertura real, no solo nombres. |
| M2 | Diagramas orientativos. En inventario, el vínculo de assembly_runs con la operación es opcional mientras sea borrador. Una FK nullable no prueba por sí sola el 1:1 ni evita que dos orígenes usen la misma operación. |
| M3 | Aceptar propuesta de merged_into_id opcional antes de CRM, sin ciclos ni autoenlaces. Bloquear conflictos de alias y conservar documentos emitidos. |
| M4 | Requerir modo, alcance y corte explícitos. Dos cargas de una misma cuenta no pueden sumar apertura y los movimientos que la originaron. Un CHECK de una sola fila no cubre dos lotes. |
| M5 | Posponer nuevos padres de adjuntos. Conservar la restricción de un único padre y pruebas de autorización. |
| M6 | Mantener una fila de estado y registrar cada cierre y reapertura con actor, instante, motivo, estado previo y resumen conservado. Probar dos ciclos completos. |
| M7 | Proponer límite acumulado de abonos contra el importe original. Si hay indemnización superior, tratar el exceso por separado una vez definida su política. No convertirlo automáticamente en venta. |
| M8 | Propuesta de apertura con una sola pata firmada por cuenta y corte, sin aplicaciones ni ingresos. Validar saldos iniciales con el propietario. |
| M9 | Exigir esquemas versionados de JSON, casos válidos e inválidos y campos consultables fuera de JSON antes del dominio respectivo. |
| M10 | Separar administrador de arranque, migrador sin superusuario y ejecución restringida. No usar la cuenta creada por POSTGRES_USER para ejecutar la API ni las migraciones ordinarias. |
| M11 | Aceptar schema_migrations como infraestructura. Exigir versión, nombre, checksum y fecha de aplicación. Bloqueo de ejecución concurrente y error ante cambio de una migración aplicada. |
| M12 | Necesidades derivadas. Para kits, usar cantidades por componente tras descontar terminados, no restar piezas de unidades comerciales. |
| M13 | Aceptar separación de configuración, demo y pruebas. Ninguna clave conocida en datos iniciales. |

## 5. Hallazgos adicionales del arquitecto y pruebas que faltan

Los siguientes cambios de contrato se documentan aparte de la v3. No se modificarán los originales para simular que ya estaban contemplados.

| ID | Riesgo y decisión | Prueba mínima |
|---|---|---|
| X01 | Cap. 5–6, I04. quote_lines no conserva versión de composición ni nombre de categoría. Congelar ambos en la publicación, junto al escenario guardado cuando exista. Verificar que la revisión aceptada es de ese presupuesto y que solo puede convertirse una revisión del mismo presupuesto. | Publicar A, cambiar categoría, tarifa y composición a B y aceptar A. El pedido conserva A. Aceptar revisiones distintas en dos sesiones produce un solo pedido. |
| X02 | Cap. 7 y 10. El valor en tránsito pertenece a la expedición y línea. No mezclarlo con el coste medio de otros bultos. Exigir vínculo entre salida, cantidad y coste recuperado, también para entrega parcial excepcional. | Dos pedidos del mismo SKU salen a 2 € y 5 €. Entregar en orden inverso conserva 5 € y 2 €. Una devolución del segundo recupera exactamente 5 €. |
| X03 | Cap. 10–13. Un evento de entrega por pedido no permite por sí solo dos entregas parciales del mismo pedido. Resolver por separado entrega parcial de pedidos completos dentro del mismo paquete y fracciones de línea. | Paquete con dos pedidos. Una incidencia deja el segundo pendiente. El primero se contabiliza una vez. No reconocer unidades ni ingresos del pendiente. Si se requiere fraccionar una línea, decidir antes de DB-2 la unidad de reconocimiento. |
| X04 | Cap. 11–12. refund_lines.order_line_id obligatorio fuerza a imputar un anticipo o transporte puro a un producto arbitrario. Proponer línea opcional para importes solo de pedido, con unicidad que trate NULL como equivalente. | Reembolsar anticipo de 10 € en pedido de tres SKU. No reducir ventas de ningún SKU. Dos pagos concurrentes contra el mismo reembolso no pueden superar lo aprobado. |
| X05 | Cap. 7, 12 y 13. El saldo guarda cantidades desconocidas pero no distingue cuánto valor sigue estimado. Antes de cerrar, definir propagación de calidad a salida, kit, devolución y reconocimiento. | Mezclar inventario estimado y verificado no puede generar una salida íntegramente verificada sin evidencia. Un ajuste posterior es trazable y no reescribe ventas. |
| X06 | Cap. 8 y 14. control de consumo y reversión. Una FK de salida a operación no garantiza exclusividad y un saldo positivo de un SKU no prueba que siga disponible el lote original. | Fabricar, expedir, reponer con otra placa e intentar anular la primera. Bloquear reversión sin trazabilidad suficiente y usar ajuste documentado. |
| X07 | Cap. 4–5. Unicidad de versiones abiertas y transición al sucesor sin reescribir datos históricos. | Dos intervalos contiguos son válidos. Dos precios generales solapados fallan incluso con canal NULL. Un sucesor no modifica cantidades de la composición publicada anterior. |
| X08 | Cap. 11, I10 e I16. El límite por evento de dinero no impide pagar dos veces la misma obligación. Bloquear también el destino y definir duplicidad de referencias externas por ámbito. | Dos sesiones intentan pagar 8 € cada una contra coste de 8 €. Solo una aplicación efectiva. Permitir sobrecobro de cliente como saldo a favor, no como ventas. |

## 6. Secuencia de entrega y criterio para avanzar

1. **G0, documentación del repositorio.** Es el único paso autorizado. Conservar las 76 tablas como línea base, registrar desviaciones y no programar.
2. **DB-0, infraestructura aislada.** Compose del repositorio, roles, migrador y pruebas de infraestructura. Ninguna tabla de negocio. Primer hito técnico tras revisar G0.
3. **DB-1, sistema y maestros.** Identidad, numeración, CRM y catálogo con integridad local y temporal, sin hechos económicos. Resolver B11–B13 aplicables antes de introducir datos. Importación y adjuntos se incorporan con sus dependencias. No abrir una ventana en que machines.asset_purchase_line_id acepte huérfanos.
4. **DB-2, modelo de hechos y dependencias.** Documentar antes de migrar las ampliaciones de esquema, estados y pruebas de cada dominio afectado. Crear las tablas relacionadas y sus FK reales en un orden que soporte ciclos. Construir después comandos por incrementos. Un comando que depende de stock, costes y reconocimiento no se declara terminado mientras falte alguno.
5. **DB-3, operaciones, vistas y entrega.** Probar de forma incremental y repetir la suite integrada T01–T28 más casos nuevos, con concurrencia real en dos conexiones, actualización de una base existente y restauración en otra vacía. Comparar diccionario generado con v3 y cambios aprobados. API después de esta aceptación, interfaz después del contrato de API.

### Condiciones de DB-0 para el futuro prompt

- Compose de desarrollo independiente de docs/spec, PostgreSQL 18 fijado, puerto local, volumen persistente, espera de salud y tarea de migración que termina. Versionar el ejemplo sin secretos. Aislar nombre, volumen y conexión de pruebas. Nunca borrar recursos ajenos.
- El usuario administrativo solo prepara roles, base y permisos. Migrador propietario del esquema, sin superusuario. app_runtime no es propietario, no hereda migrador, no puede crear objetos de aplicación ni modificar el historial. Revisar privilegios heredados de PUBLIC, incluidos CREATE y EXECUTE de funciones. Probar con conexiones reales de cada rol.
- Una migración de infraestructura crea la base técnica de seguimiento de forma explícita. Verificar arranque vacío, segunda ejecución sin cambios, checksum alterado en copia de prueba, rollback ante error, exclusión de carreras entre dos migradores y persistencia tras reinicio. No marcar T27 o T28 completos solo por estas pruebas.
- Si el agente aislado no llega al socket, informar del comando bloqueado. El propietario puede ejecutar el mismo comando puntual en la terminal WSL verificada. No relajar permisos del socket, desactivar globalmente el aislamiento ni inventar resultados.

### Entrega G0 que se solicita a Cursor

Rama chore/project-governance desde 34c59cb limpio, incluyendo como única excepción local este dictamen pendiente de añadir. Conservar el informe original y la especificación. Crear AGENTS.md conciso, una regla de proyecto .cursor/rules/00-project.mdc con alwaysApply: true que remita a AGENTS.md, un ADR único para D01–D05 en docs/decisions/ y una matriz complementaria en docs/reviews/. Informar de los archivos nuevos, diferencias, cobertura efectiva, decisiones condicionadas y verificaciones reales. Sin commit ni publicación en esta revisión.

En G0 la matriz incluirá los 19 requisitos R-01 a R-19, las 28 pruebas T01 a T28 y la relación de X01–X08 con casos adicionales, distinguiendo cobertura parcial, propuesta y ejecutada. Sin marcar como ejecutadas pruebas futuras. El ADR mantendrá expresamente condicionadas las políticas y cambios de contrato pendientes de decisión.

Referencias técnicas oficiales consultadas para evaluar el diseño, además de los capítulos y tablas citados:

- https://www.postgresql.org/docs/18/ddl-constraints.html
- https://www.postgresql.org/docs/18/sql-createindex.html
- https://www.postgresql.org/docs/18/ddl-priv.html
- https://hub.docker.com/_/postgres
