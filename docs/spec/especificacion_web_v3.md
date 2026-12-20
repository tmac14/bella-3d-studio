# Bella 3D Studio - Especificación web v3.0

13 diciembre 2026. React + TypeScript / NestJS + TypeScript / PostgreSQL / Docker.

**Estado:** contrato de implementación; no aplicación ni migración ejecutada.

## 01. Encargo, alcance y criterio de entrega

Contrato funcional y técnico para construir una aplicación web de gestión interna de Bella 3D Studio. La implementación debe comenzar por PostgreSQL y sus reglas de integridad.

Esta edición 3.0 sustituye el enfoque Excel de la especificación v2 del 13/12/2026. Se conservan las decisiones de negocio, pero desaparecen hojas, celdas, VBA, dependencias de Office y límites de líneas de formularios. No se debe trasladar cada hoja a una tabla ni copiar los defectos o restricciones de la implementación anterior.

Usuario inicial: una persona, propietario del taller. Interfaz en español, EUR y zona de negocio Europe/Madrid. Se registrará la actividad desde el inicio real de Bella 3D Studio; esa fecha y los saldos históricos se introducirán con información del propietario, sin inventarlos. Se permiten nuevos usuarios y roles en el modelo, pero no se diseña un SaaS multiempresa en v1.

| Incluido en v1 | Preparado / fuera de v1 |
| --- | --- |
| Clientes, catálogo, variantes, categorías, colecciones y tarifas históricas. | Facturación, IVA y obligaciones fiscales: otra fase; no se infieren obligaciones por la situación personal del usuario. |
| Presupuestos versionados, pedidos, pagos flexibles, fabricación, montaje y stock. | Sin control obligatorio de cada bobina ni planificación automática de máquinas. |
| Envios propios/plataforma, paquetes agrupados, incidencias, compras y tesorería. | Sin compra automática de etiquetas ni integración directa con marketplaces o transportistas. |
| Calculadora, costes previstos/reales, informes, importación, auditoría y ayuda. | Sin multimoneda operativa ni conversión de divisas en v1. No borrar históricos para corregir. |

El documento y el diccionario son especificaciones, no una base de datos desplegada. El paquete contiene un modelo DBML y JSON para construir las migraciones, además de casos de aceptación. No se afirma que triggers, API o comandos Docker hayan sido ejecutados. La primera entrega del implementador será la base de datos migrada, probada y documentada; las pantallas no sustituyen esa entrega.

## 02. Decisiones y prioridades de implementación

Distinguir requisitos ya acordados de decisiones técnicas propuestas evita que el implementador tenga que adivinar reglas financieras.

| ID / estado | Decisión |
| --- | --- |
| A01 Acordado | React + PostgreSQL; Docker en desarrollo. Backend con Node.js y TypeScript propuesto por este documento a petición del usuario. |
| A02 Acordado | Control interno completo. Precio manual permitido y snapshots históricos; márgenes iniciales 45/50/55/60 %. |
| A03 Acordado | Producción con varias placas/máquinas, componentes y conjuntos; stock desde esta versión. |
| A04 Acordado | Envíos agrupados solo del mismo cliente. Un pedido no se divide de forma ordinaria. |
| A05 Acordado | Cartera por confirmación, ventas por entrega, caja por fecha efectiva. No duplicar compras/consumos, inversión/amortización ni transferencias/ventas. |
| D01 Propuesta de ejecución | Monolito modular NestJS; React + TypeScript + Vite; REST /api/v1; SQL versionado y driver node-postgres. |
| D02 Propuesta de ejecución | PostgreSQL 18 como objetivo compatible, fijando versión menor y digest al crear el repositorio. UUID internos + códigos visibles secuenciales. |
| D03 Propuesta de ejecución | Coste medio móvil del stock; BOM directa sin kits anidados; ubicación de tránsito y cuarentena. |
| D04 Propuesta de ejecución | Resultados técnicos con costes imputados; conciliación separada frente a desembolsos de material, energía, mantenimiento e inversión. |
| D05 Propuesta de ejecución | Ajustes en la fecha efectiva del ajuste; meses cerrados requieren reapertura explícita para reexpresión. |
| P01 Pendiente de datos | Fecha de inicio, existencias, compras y saldos reales; consumos eléctricos medidos, tarifas de plataformas y transporte. No bloquea crear el esquema. |
| P02 Pendiente antes de publicar | Alojamiento, dominio, política de copias/retención y proveedor de correo si se incorpora. No bloquea desarrollo local. |

Prioridad P0: integridad y reglas transaccionales. P1: operativa completa e informes. P2: mejoras visuales y automatizaciones de conveniencia. Una decisión técnica puede sustituirse por una alternativa equivalente dejando un ADR con motivo y manteniendo los invariantes de negocio. No cambiar una regla acordada sin señalar el impacto al propietario.

## 03. Arquitectura y entorno de desarrollo

Una única API controla las escrituras. React presenta y valida para comodidad; PostgreSQL y el backend vuelven a validar y son quienes autorizan los efectos.

| Capa | Responsabilidad |
| --- | --- |
| React + TypeScript + Vite | SPA interna, navegación por módulos, formularios, tablas, filtros, accesibilidad y visualización. Sin secretos ni conexión PostgreSQL en navegador. |
| NestJS + TypeScript | Módulos de dominio, autenticación, permisos, DTO, comandos transaccionales, motor decimal, REST y OpenAPI. Node.js en una línea LTS soportada; fijarla en .nvmrc e imagen. |
| PostgreSQL 18 | Integridad, claves y relaciones, restricciones, funciones/triggers críticos, transacciones, auditoría de hechos y vistas de consulta. |
| Repositorio SQL / node-postgres | Consultas parametrizadas; migraciones SQL numeradas. Un ORM, si se adopta, no sustituye constraints ni genera cambios de producción automáticamente. |
| Worker del mismo código | Procesamiento de outbox y exportaciones tras commit. No es requisito añadir Redis, colas externas ni microservicios en v1. |
| Archivos | Volumen privado en desarrollo, almacenamiento de objetos en despliegue si se decide. Metadatos en attachments; API autoriza cada descarga. |

Estructura sugerida: apps/web, apps/api, packages/contracts, packages/domain-calculations, db/migrations, db/seeds, db/tests, docs/adr e infra. El motor decimal puede compartirse para previsualizar, pero el cálculo confirmado siempre se ejecuta en servidor y conserva formula_version. No usar Number de JavaScript para dinero o costes.

Servicios de Compose: db; migrate como tarea de una sola ejecución; api después de db saludable y migrate correcto; web después de API disponible. /health/live comprueba proceso y /health/ready comprueba conexión y versión de esquema. depends_on sin healthcheck no garantiza que PostgreSQL esté listo [R4].

El compose.db.yml del paquete levanta únicamente la base para la fase inicial; no contiene una aplicación ficticia. Publica PostgreSQL en 127.0.0.1:5432, usa volumen persistente y exige POSTGRES_PASSWORD en .env local ignorado por Git. En la imagen 18 el volumen se monta en /var/lib/postgresql [R5]. Docker Compose y la imagen se fijarán por versión/digest en el repositorio definitivo.

Separar roles: migrator propietario del esquema; app_runtime con permisos mínimos; reporting de solo lectura opcional. app_runtime no tiene DDL ni UPDATE/DELETE sobre libros de hechos. No usar POSTGRES_USER administrador como credencial del backend. Los secretos de producción no se guardan en imagen, código, frontend ni logs.

## 04. Convenciones de datos y fuentes de verdad

Las reglas siguientes se aplican a todas las tablas del diccionario, salvo excepción explícita.

| Concepto | Contrato |
| --- | --- |
| Identidad | id UUID PK generado en servidor. code/SKU visible automático, único y permanente. Los huecos en secuencia son válidos; no es una serie de facturas. |
| Campos comunes | id, created_at, created_by, updated_at, version se añaden a todas las tablas; el diccionario declara tipos y nullabilidad una sola vez. No duplicarlos al generar migraciones. |
| Números | Dinero cobrado/pagado y líneas comerciales numeric(18,2); coste interno numeric(18,6), amortización/h numeric(18,8); tasas fraccionarias numeric(9,6); gramos numeric(18,3). Prohibir NaN e infinitos. |
| Unidades y tiempo | Piezas y kits: enteros. Duraciones: segundos bigint. UI permite horas/minutos; 1 h 30 min son 5400 s. Dimensiones mm, peso g, energía kWh, potencia kW. |
| Fechas | timestamptz para instantes, date para fechas civiles. Persistir instantes UTC; cortes de mes por Europe/Madrid, nunca por zona del servidor. |
| Null / cero | Null = no conocido/no aportado; cero solo valor explícito justificado. Mostrar Pendiente en vez de 0 € si falta coste. |
| Edición | Catálogo editable con baja lógica. Hechos posteados append-only; corrección mediante reversión/ajuste. Datos de borrador editables con versión optimista. |
| JSONB | Solo snapshots cerrados, personalización descriptiva, configuración validada, auditoría y staging. Importes, cantidades, FK y estados consultables no se esconden en JSON genérico. |
| Snapshots | Se conserva identidad de la fuente y copia del dato usado. Cambiar catálogo, cliente o tarifa no reescribe condiciones antiguas. |
| FK y borrado | FK reales con RESTRICT/NO ACTION por defecto. CASCADE solo para borradores eliminables y sesiones caducadas, nunca para ventas, dinero, inventario ni auditoría. |
| Escritura | Toda operación con varios efectos usa una sola transacción. No hay un endpoint público para editar saldos ni libros de movimientos directamente. |

Cada enum del diccionario se implementa como TEXT con CHECK o tipo controlado equivalente. Los valores listados son exhaustivos para v1. Salvo los campos comunes y los defaults de configuración indicados, no hay defaults implícitos: el comando proporciona los valores necesarios. Índices B-tree en todas las FK utilizadas para joins o borrados; los índices de FK no los crea PostgreSQL automáticamente [R1].

inventory_entries y money_legs son libros de origen; inventory_balances es una proyección reconstruible que sirve también para bloquear. recognition_lines es un libro de hechos económicos generado a partir de operaciones, no una tabla editable de totales. No mantener dos totales independientes que puedan divergir.

## 05. Clientes, catálogo y composición

El catálogo distingue diseño, SKU y pieza consumida para fabricar un conjunto.

Crear cliente requiere nombre o alias. Contacto y dirección se completan cuando la operación lo necesite. Un mismo cliente puede tener alias en varias plataformas. No fusionar por coincidencia de nombre; la fusión explícita repunta relaciones, conserva auditoría y no modifica las direcciones ni nombres congelados en documentos.

products representa el diseño; product_variants representa cada SKU con stock propio. Tipos: manufactured, component, kit, purchased. La categoría principal vive en el producto y se copia a cada línea comercial; las colecciones son N:M para búsqueda. Un artículo archivado deja de proponerse en altas, pero permanece consultable en históricos.

| Ejemplo real de estructura | Significado |
| --- | --- |
| Holder universal / base y varilla | Un solo SKU componente: base y varilla forman una pieza. |
| Figura Betty / negro y rojo | SKU componente con fabricación y coste propios. |
| Servilletero Betty / completo | SKU kit; BOM = 1 holder + 1 figura. Puede haber componentes sin montar y kits ya terminados. |
| Personalización de un nombre | Texto en la línea del pedido, sin obligar a crear una variante por cada nombre. Si cambia stock, geometría o coste de forma reutilizable, crear variante/perfil. |

La BOM publicada es inmutable y no se anida en v1. Una nueva composición crea una nueva versión con periodo [valid_from, valid_to). El pedido congela la versión aplicada. Un cambio futuro no altera componentes reservados ni montajes pasados. Antes de publicar, comprobar que el destino es kit, no existe autorreferencia y todos los componentes están activos.

Stock de catálogo no se introduce como un campo manual: se deriva del ledger. Mostrar físico en taller, reservado, disponible, en tránsito, cuarentena y valor de stock por separado. La capacidad potencial de montar varios kits que comparten holder no es sumable. El plan de faltantes asigna un único fondo de componentes siguiendo prioridad.

## 06. Presupuestos, pedidos y precios históricos

La aceptación del presupuesto crea una única venta potencial conservando exactamente las condiciones aceptadas.

| Flujo | Regla |
| --- | --- |
| Presupuesto | quotes identifica; quote_revisions conserva versiones; quote_lines pertenece a una revisión. Enviar/publicar la hace inmutable. Rechazo/caducidad no crean reservas ni ingreso. |
| Aceptar | Bloquear presupuesto, comprobar revisión/validez; crear orders + order_lines copiando snapshots; marcar aceptado; confirmar/reservar si así lo pide el comando. UNIQUE quote_revision_id impide duplicar. |
| Confirmar pedido | Verificar cliente, canal, líneas, precios explícitos y dirección cuando haya envío propio. Fijar confirmed_at y snapshots de total/unidades de primera confirmación. Reserva independiente de cobros. |
| Modificar antes de expedir | Nueva versión optimista del agregado, motivo si confirmado; recalcular reservas y necesidades en una transacción. Conservar auditoría. Un cambio de precio nunca procede de refrescar automáticamente el catálogo. |
| Precio | Manual pactado > canal vigente > general vigente. Si no hay tarifa, pedir precio. unit_price y discount_amount quedan guardados en línea. |
| Total negociado | Separar transporte y productos. Repartir el total de producto entre líneas por proporción del importe original o bases manuales; asignar céntimos por mayor resto. El usuario ve la asignación antes de confirmar. |
| Pago flexible | Anticipo, varios cobros, pago completo o al entregar. Las condiciones describen el acuerdo; no convierten un presupuesto en venta ni liberan stock. |

Importe de línea = round(quantity × unit_price - discount_amount, 2). discount_amount es descuento total de la línea, no porcentaje ambiguo; si la UI acepta porcentaje, lo convierte y conserva el importe final. agreed_amount se valida contra esa fórmula. La suma de líneas más shipping_charged es el total contractual.

Operación ordinaria: draft → confirmed → in_production → ready → dispatched → delivered. Se permite saltar etapas de fabricación si ya hay stock: confirmed → dispatched. Cancelled antes de expedir libera reservas; los productos ya fabricados permanecen en stock si sirven. Después de expedir, abrir incidencia; no pulsar cancelar para borrar movimientos.

Si un paquete nunca se entrega y se recupera o se liquida como perdido, el comando excepcional cierra el pedido como closed_unfulfilled. Debe resolver todo el stock en tránsito, gastos y anticipos. No genera ingresos de venta. Una entrega con posterior devolución mantiene el pedido delivered y registra ajustes mediante incidencia.

## 07. Inventario, reservas y coste medio

La suma de cantidades, reservas y valores debe ser consistente incluso con dos pestañas del mismo usuario operando a la vez.

Disponible = quantity_on_hand vendible - SUM(reservations activas) - SUM(replacement_reservations activas). Nunca restar reservas del tránsito o cuarentena porque no pueden crearse allí. No permitir disponible negativo ni stock físico negativo en la operativa normal. Toda excepción histórica se carga y concilia fuera del flujo normal, con valoración pendiente explícita.

Al confirmar, reservar primero unidades terminadas del SKU. Para el resto de un kit, recorrer su BOM congelada y reservar componentes aún libres. Las reservas parciales son válidas y el faltante se presenta como necesidad; no inventan stock. Prioridad de pedidos: confirmed_at, después code. Las reposiciones tienen prioridad explícita documentada; default por fecha de aprobación de la incidencia, sin desplazar reservas ya activas silenciosamente.

Cada comando que afecte stock crea previamente las filas inventory_balances inexistentes con UPSERT y bloquea SELECT ... FOR UPDATE en orden estable (variant_id, location_id). Bloquea también las reservas afectadas. Relee cantidades después del bloqueo; no decide sobre un saldo leído antes. Los dos tipos de reserva participan en el mismo cálculo. Reintenta conflictos serializables/deadlocks de forma acotada con la misma clave idempotente [R2].

### Valoración propuesta para v1

Coste medio móvil antes de una salida = valor disponible conocido / unidades valoradas. Las entradas suman cantidad y coste; la salida fija el coste unitario aplicado. Si la salida consume todas las unidades valoradas, absorber el residuo de precisión para dejar cantidad y valor a cero. No recalcular salidas pasadas con compras futuras. El redondeo interno se conserva a seis decimales; la presentación monetaria se hace a céntimos.

La operativa normal de expedición/montaje exige valoración conocida o estimada explícitamente. Si existen unidades de coste desconocido, resolverlas mediante ajuste de valoración documentado antes de consumir; no dividir un valor parcial entre todas las unidades y llamarlo coste real. Las importaciones históricas pueden conservar costes pendientes y ventas provisionales sin inventar COGS.

inventory_entries.unknown_quantity_delta permite reconstruir unknown_units incluso cuando se corrige solo la valoración sin cambiar la cantidad física. Un ajuste de valoración tiene quantity_delta=0, valor de diferencia y reducción de unknown_units. Toda proyección debe poder reconstruirse y compararse con su ledger; una divergencia bloquea el cierre.

Expedir mueve vendible → tránsito, misma cantidad y valor, sin venta económica aún. Entregar retira tránsito y reconoce ingreso y coste de venta. La entrega en mano ejecuta expedición y entrega en una sola transacción. El coste comercial del kit es el valor del kit, no se vuelven a añadir sus componentes.

## 08. Producción, fallos y montaje

Un trabajo puede contener varias placas y máquinas; cada placa registra sus consumos reales y reparte su coste de forma visible.

production_jobs agrupa; production_plates ejecuta; plate_materials registra gramos y precio aplicado; production_outputs define grupos de piezas por SKU. Una pieza válida puede destinarse a un pedido o stock. La asignación a pedido no vuelve a crear otra entrada: el ledger registra una sola producción, y las reservas representan su compromiso.

Entrada de material: modo total admite un total por material que ya incluye todo lo indicado por el laminador. Modo breakdown admite part/purge/tower. Un trigger impide mezclar ambos modos o duplicar el mismo componente/material. Si el laminador no desglosa varios colores, el usuario puede introducir una referencia equivalente y marcar estimación con explicación; nunca sumar dos veces la torre.

Por placa: coste material + amortización + mantenimiento estimado + electricidad + otros costes de fabricación. Electricidad = kWh medidos × tarifa si se aporta medición; si no, duración_h × kW estimados × tarifa. kWh medidos=0 es un dato explícito que requiere justificación; null significa usar estimación. Sin potencia ni medición, energía pendiente y cierre bloqueado hasta estimar o medir.

El cierre exige: estado finished/failed; duración y consumos válidos; launched=good+failed por salida; bases de reparto positivas; suma costes repartidos igual al coste de placa. Base por defecto: peso total del grupo. Una base manual requiere motivo. Repartir con precisión interna de 6 decimales y asignar residuo determinísticamente; nunca perder coste por redondeo.

Si un grupo tiene válidas, soportan todo el coste de ese grupo: coste unitario=coste asignado/good. Si good=0, no entra stock y se genera coste de fallo asociado a pedido o taller. El fallo conserva coste interno a 6 decimales y se presenta/reconoce a céntimos en informes. requires_payment=false impide crear un pago: la compra de material/energía ya se paga en tesorería. Si no se conoce qué pedido causó el fallo, se registra como fallo del taller, sin asignación arbitraria.

Postear dos veces una placa devuelve el resultado original. Corregir una placa posteada exige una reversión controlada, solo si los productos no han sido consumidos; si lo han sido, ajustar los costes posteriores con trazabilidad. No cambiar sus gramos y recalcular silenciosamente ventas ya entregadas.

Montar: bloquear componentes y kit, verificar BOM y reservas propias. Consumir componentes al coste medio guardado, sumar coste de montaje explícito (cero inicial) y entrar conjuntos. Transferir las reservas de componentes a terminado en el mismo commit. Si otro pedido tiene reservados esos componentes, el montaje no puede apropiárselos; debe seleccionar la demanda correcta o usar stock libre.

## 09. Motor de costes y calculadora

Una sola lógica de cálculo se reutiliza en calculadora independiente, perfiles de producto y previsión del pedido.

| Parámetro aportado | Valor inicial / calidad |
| --- | --- |
| P2S Combo con AMS | 750 € / 3000 h = 0,25 €/h; activa. |
| X2D Combo con AMS | 825 € / 3000 h = 0,275 €/h; activa. |
| Snapmaker U1 | 713 € / 3000 h = 0,237666… €/h; activa. |
| Mantenimiento | 0,05 €/h por máquina, estimado. |
| Electricidad | 0,1936 €/kWh. La potencia media no se conoce de forma confirmada. |
| PLA | Referencia 22 €/kg = 0,022 €/g; coste estimado si no se usa compra conocida/media. |
| Fallos y mano de obra | Recargo preventivo de fallos: 0 %. Mano de obra no imputada inicialmente. Fallos reales siempre conservan su coste. |
| Márgenes | 45 %, 50 %, 55 %, 60 % sobre ingresos; editables. |

No se adopta automáticamente 0,12 kW como potencia real por aparecer en un prototipo anterior. Si el propietario desea usarla provisionalmente, se registra con quality=estimated, fecha y fuente. La vida útil, inversión y tarifas se versionan; los consumos guardan sus snapshots y no dependen de la versión actual.

Media de material hasta fecha t = suma coste de adquisición de compras elegibles recibidas hasta t / suma kilos correspondientes. Incluir cargos capitalizados repartidos a esas compras; excluir compras personales, canceladas, duplicadas y no recibidas. Usar precisión de seis decimales y registrar price_as_of. Una compra conocida prevalece si se selecciona y pertenece al material correcto. Si no hay historial, referencia con aviso de estimación.

### Precio que incorpora comisiones y transporte

Sean q las unidades completas; P el precio del producto por unidad; S el transporte cobrado; C el coste total de fabricación + embalaje + transporte pagado + otros costes de venta + comisión fija; rp la comisión sobre producto; rs la comisión sobre transporte; m el margen objetivo sobre todo el ingreso del escenario.

```text
Ingreso = q × P + S
Comisión variable = rp × q × P + rs × S
Beneficio = (1-rp) × q × P + (1-rs) × S - C
P = [C - (1-rs-m) × S] / [q × (1-rp-m)]
Margen efectivo = Beneficio / Ingreso
```

Exigir q>0 y 1-rp-m>0. Calcular P con decimales y redondear a 2 decimales, sin terminación .90/.95 impuesta. Recalcular margen efectivo sobre ese precio: puede diferir unas centésimas del objetivo. Si el precio algebraico es negativo, proponer cero como suelo comercial y explicar que el transporte ya cubre el objetivo; nunca mostrar precio negativo.

Con S=0 la fórmula cubre cálculo de producto sin envío. Si C=5 €, sin comisiones, los precios son 9,09 / 10,00 / 11,11 / 12,50 €. Embalaje y comisiones deben figurar en el escenario aunque sean cero explícito. Tarifas de plataforma desconocidas impiden presentar un precio sugerido como definitivo; sí se puede guardar una simulación provisional identificada.

Una simulación saved conserva placas, materiales, tasas, bases, calidad y formula_version. Guardar como perfil enlaza el escenario; crear presupuesto copia condiciones y precio definido. Precio sugerido, definido y realmente vendido son campos/conceptos distintos. No estimar un lote de 10 multiplicando sin aviso el tiempo de una unidad: cada lote puede tener su perfil.

## 10. Transporte y expediciones agrupadas

Cobrar transporte, contratar un porte y pagar al transportista son tres hechos diferentes.

| Caso | Comportamiento |
| --- | --- |
| Vinted / Wallapop | Default manager=platform. Lo que la plataforma cobra directamente al cliente por envío no es ingreso propio. Solo costes efectivamente asumidos por Bella. Se puede sobrescribir el gestor si el caso real es distinto. |
| Etsy / particular | Default manager=bella. Pedido guarda transporte cobrado; cost_event guarda porte y suplementos; money_event registra pago anticipado. Ninguno sustituye a otro. |
| Envío gratuito | shipping_charged=0 conocido; conservar el coste pagado. |
| Tarifa | País y prefijo postal, canal y vigencia; prioridad definida en shipping_rates. Propuesta editable por acuerdo manual con motivo. |
| Agrupado | Varios pedidos del mismo cliente y destino compatible en un único shipment. Una etiqueta, un porte; no repetir importe completo en cada pedido. |
| Recogida | Sin transportista ni etiqueta. Entrega en mano genera movimientos y reconocimiento una sola vez. |
| Incidencia | Paquete adicional con purpose=return/replacement y vínculo a incidente; conserva pedido original, sin segunda venta. |

shipment_orders fija bases de reparto al preparar el paquete. Default: importe neto de productos de cada pedido, excluido transporte. Si una base es cero y hay otras positivas, su reparto es cero; si todas son cero, solicitar bases manuales. Un criterio manual puede ser peso/cantidad, pero el valor usado y su motivo quedan guardados.

Los cargos monetarios de un envío tienen como máximo 2 decimales aunque cost_events admita 6 para costes técnicos. Repartir cada cost_event común por separado; sumar exactamente los céntimos del cargo mediante método de mayor resto. Ejemplo: porte 8 €, bases 20 y 30 → 3,20 y 4,80 €. No asignar el mismo cargo por cost_allocations y shipment_cost_allocations. Si se añaden suplementos después, crear otro evento y repartirlo sobre las bases congeladas o una nueva revisión justificada.

Contratar etiqueta no descuenta stock. Expedir valida contenido completo, realiza traslado a tránsito y libera reservas. Entregar un paquete ordinario marca entregados todos sus pedidos vinculados de forma atómica; la entrega parcial excepcional requiere incidencia y no un cambio manual de estado que desajuste las cantidades.

Para no dividir pedidos ordinarios, al vincular comprobar que no existe otro shipment ordinary activo para ese pedido. No basta una UNIQUE sobre shipment_orders porque el propósito vive en la cabecera: implementar trigger/procedimiento con bloqueo del pedido. En borrador se puede retirar el vínculo; tras expedir queda histórico y la excepción se documenta.

Compensación del transportista: cost_event nuevo con direction=-1 y adjusts_cost_event_id al cargo original; el reparto usa importe absoluto y el signo del evento. El dinero recuperado es supplier_refund asociado al abono, no una nueva venta. No borrar el pago ni el porte original.

## 11. Compras, gastos, pagos y saldos

El modelo separa el documento de compra, el coste económico y la salida de dinero para que cada importe se cuente una sola vez.

purchases agrupa el justificante; purchase_lines describe artículos/cargos y su destino; cost_events reconoce cada coste con tratamiento; money_events/money_legs representa cobro o pago real. payment_applications relaciona el flujo con pedidos, costes o reembolsos. No crear dos gastos al registrar una compra y después su pago.

Destinos de compras: workshop, resale, account_activity, personal. El motivo de mantener actividad en una cuenta puede registrarse, pero el uso real del artículo determina si es material, reventa, inversión, gasto o personal. Un artículo comprado para revender entra al SKU comprado al recibirlo. Si se destina a uso personal, no entra en valoración del taller ni reduce su resultado técnico.

Los portes de adquisición pueden capitalizarse en el material o producto mediante cost_allocations a purchase_line. El importe no se vuelve a reconocer como gasto de venta. Material comprado y consumido son bases distintas: la compra afecta caja/adquisición; el consumo entra en el coste técnico de producción y finalmente en COGS al entregar.

Cuentas iniciales: banco taller, efectivo, Etsy, Vinted y Wallapop, EUR. Si una plataforma retiene fondos, crear subcuenta restricted y moverlos a available cuando se liberen; esa liberación tampoco es venta. El saldo disponible se presenta aparte del total incluyendo retenido. No inventar importes iniciales.

```text
Venta cobrada en Etsy: 20 €
1. receipt: pata +20 € Etsy; aplicación 20 € al pedido.
2. commission: coste 2 €; payment: pata -2 € Etsy; aplicación al coste.
3. transfer: pata -18 € Etsy y +18 € Banco.
Resultado: Etsy 0 €, Banco +18 €. Ventas: 20 €, no 38 €.
```

El evento de transferencia tiene exactamente dos patas en cuentas distintas y suma cero. El gasto de comisión es independiente aunque la plataforma lo descuente antes de transferir. Los movimientos se registran en la fecha efectiva y con referencia externa para conciliar. No contabilizar como cobro de cliente una liquidación neta del marketplace si ya se registraron los cobros brutos.

Aplicaciones de receipt solo a pedidos; payment a costes con requires_payment=true; refund a refunds aprobados; supplier_refund a costes con direction=-1. contribution/withdrawal/transfer/opening no aplican a ventas. Una reversión copia patas con signo contrario y neutraliza las aplicaciones del original en consultas; no se registra un segundo cobro positivo. Un mismo evento puede aplicar a varios pedidos/costes hasta su importe absoluto, sin excederlo.

Saldo de una cuenta a t = SUM money_legs.amount_delta de eventos posted con occurred_at<=t. No hay saldo editable. Conciliar guarda corte, saldo observado y saldo calculado. Toda diferencia se investiga o se corrige con evento y motivo, nunca sobrescribiendo el ledger.

### Saldo del cliente

Importe exigible = total contractual vigente menos reembolsos comerciales aprobados; en cancelled/closed_unfulfilled es cero. Caja neta del cliente = cobros aplicados - devoluciones efectivamente pagadas. Pendiente de cobro=max(0,exigible-caja neta). Saldo a favor=max(0,caja neta-exigible). Los reembolsos de anticipo/sobrecobro (advance_amount) no reducen otra vez la venta. Mostrar también aprobado pendiente de pagar, sin confundirlo con saldo neto.

## 12. Incidencias, devoluciones y reposiciones

Una incidencia por sí sola no cambia stock, caja ni beneficio. Cada efecto se registra y se puede seguir hasta su origen.

Reembolso acordado: refund approved con líneas que separan producto, transporte y devolución de anticipo. Si la venta ya se entregó, producto/transporte producen ajuste de resultado en approved_at. Si no se entregó, devolver un anticipo reduce la obligación con el cliente, pero no anula un ingreso que todavía no existía. El pago efectivo es un money_event refund posterior o simultáneo, con aplicación al refund.

El total comercial aprobado no puede superar lo aún reembolsable por línea y por transporte. returned_units permite distinguir devolución comercial de simple descuento: reducción de precio sin retorno usa cero unidades. El acumulado de unidades comerciales devueltas y físicas recibidas se controla por separado. Un sobrecobro se clasifica como advance_amount, no como pérdida de ventas.

Recepción física: return_line expected → received crea cuarentena con cantidad real y valor cero recuperado. Conserva coste de salida original como valoración potencial. Inspección: restocked mueve a vendible y recupera ese coste, con evento cost_recovery; scrapped da de baja cuarentena y no recupera coste. Nunca reingresar automáticamente al aprobar dinero a devolver. Una devolución cancelada no puede ejecutarse.

Reposición: replacement_lines especifica SKU y cantidad, replacement_reservations compromete stock propio y shipment purpose=replacement documenta el envío. El coste adicional del artículo se reconoce al entregarse la reposición; no genera ingresos ni nuevas unidades vendidas. Si se fabrica el reemplazo, su coste entra primero en stock como cualquier producción; no cargar a la vez la impresión y la salida de ese mismo artículo.

Pérdida de paquete no entregado: cerrar tránsito con ajuste documentado de pérdida, reconocer coste y porte no recuperable, devolver anticipo si procede y cerrar pedido closed_unfulfilled. Si se recupera posteriormente, registrar recuperación vinculada. No fabricar una entrega ficticia para cuadrar los informes.

## 13. Resultado financiero, fechas e indicadores

Los informes deben explicar la base usada y advertir qué parte del resultado es provisional.

| Indicador | Fuente y fecha |
| --- | --- |
| Pedidos confirmados | orders.confirmed_at y snapshots iniciales de total/unidades. Las modificaciones posteriores se muestran como cambios de cartera, no reescriben la primera confirmación. |
| Cartera pendiente | Pedidos confirmados no entregados/cancelados, con importe contractual vigente y faltantes de producción. |
| Ventas realizadas | recognition_lines product_revenue + shipping_revenue, evento delivery por fecha de entrega local. |
| Ventas netas | Ingresos de venta menos product_refund y shipping_refund aprobados en el periodo, conservando su signo. Anticipos devueltos no afectan ventas. |
| Contribución de pedidos | Ventas netas - COGS - selling_cost - replacement_cost + cost_recovery; incluir ajustes del pedido en su fecha efectiva. |
| Resultado técnico del taller | Contribución - overhead - failure de taller no capitalizado ni ya imputado al pedido. No equivale al saldo de banco ni a una liquidación fiscal. |
| Unidades | Brutas entregadas; netas comerciales después de devoluciones acordadas. Las unidades reingresadas físicamente se muestran aparte. |
| Caja | Cobros, pagos, reembolsos y aportaciones/retiradas por money_events.occurred_at. Transferencias excluidas del flujo externo, incluidas en saldos de cuentas. |
| Stock | Físico, reservas, disponible, tránsito, cuarentena, valor conocido/estimado y unidades sin valorar. |
| Taller | Horas por máquina, placas, porcentaje fallido por unidades, coste de fallos y desviación previsto/real por perfil o pedido. |

Resultado provisional = suma de importes conocidos y estimados, mostrando por separado número/importe de costes pendientes. No afirmar beneficio definitivo si faltan comisiones, porte, embalaje o coste de fabricación. Un dato pendiente no se compensa con cero ni con un valor de catálogo actual. El propietario puede cerrar técnicamente un pedido con estimaciones conocidas aceptadas y motivo; closure_basis=accepted_estimates conserva la etiqueta estimada. Cierre operativo no significa precisión real de todos los costes.

Los COGS y costes técnicos de 6 decimales se redondean al total del evento a 2 y se distribuye el residuo entre líneas por mayor resto; mantener trazabilidad del valor técnico y no volver a redondear cada sumando antes de totalizar. Cada cost_event de venta se reconoce cuando se entrega el pedido al que corresponde; si llega después, genera cost_adjustment en la fecha efectiva del ajuste. En un envío con pedidos que se entregan en meses diferentes por incidencia, cada parte se reconoce una sola vez en el mes de su pedido o ajuste. El reparto no se duplica al combinar dimensiones.

Filtros: rango de fechas, año/mes, canal, cliente, categoría, producto/SKU y calidad. Sumar primero recognition_lines al grano necesario; añadir relaciones N:M mediante EXISTS o subconsulta agregada. Colecciones no multiplican resultados. Un filtro por producto no debe filtrar por accidente el saldo global de banco: etiquetar alcance de cada panel.

Rankings con criterio visible y empates por código estable: producto más vendido (unidades brutas/netas seleccionables), mayor ingreso neto, mayor contribución, pedido de mayor importe contractual, pedido de mayor contribución acumulada y clientes por compra. Cliente nuevo: primera entrega; recurrente: al menos dos pedidos entregados, no dos pagos del mismo pedido. Margen = contribución / ventas netas; si denominador<=0, mostrar no aplicable.

La compra de máquina/material, los pagos reales de energía/mantenimiento y los costes técnicos imputados no se restan dos veces. Informe de conciliación separado: desembolsos por naturaleza frente a imputación y stock. No sumar automáticamente una diferencia de mantenimiento o electricidad al resultado técnico: requiere política explícita y ajuste auditado, porque parte puede corresponder a stock no vendido.

## 14. Invariantes y dónde hacerlos cumplir

El siguiente contrato distingue restricciones locales de comprobaciones entre filas/tablas. CHECK no sustituye una validación de sumas entre registros [R1].

| ID | Invariante / implementación exigida |
| --- | --- |
| I01 | UUID/PK, códigos únicos y FK no huérfanas: PostgreSQL PK/UNIQUE/FK; no solo validación en React. |
| I02 | Importes finitos, tasas, cantidades y fechas coherentes: dominios/CHECK locales; FK/trigger para coherencia entre objetos. |
| I03 | Sin intervalos de tarifa/BOM solapados: EXCLUDE con rangos y btree_gist o trigger con lock del ámbito. Null de canal significa ámbito general y se controla expresamente. |
| I04 | Quote aceptada una vez y líneas de la misma revisión: UNIQUE + función transaccional + trigger de pertenencia. |
| I05 | Reservas normales y de reposición sumadas <=vendible: bloqueo de balances y verificación conjunta antes de commit; no dos chequeos aislados. |
| I06 | Ledger de stock y balances coinciden: escritura exclusiva por procedimiento/servicio y reconciliación independiente; impedir DML directo del rol app. |
| I07 | Material total/desglose exclusivo: trigger sobre plate_materials/scenario_materials y bloqueo de cabecera. |
| I08 | Repartos de producción, dinero y portes cuadran: constraint triggers diferidos al cierre de transacción; no exigir sumas mientras un borrador incompleto se edita. |
| I09 | Un envío ordinary por pedido, mismo cliente y líneas correctas: trigger/procedimiento bloqueando orders y shipment; UNIQUE simple no basta. |
| I10 | Transferencia suma cero y tipos de aplicaciones válidos: trigger diferido en money_events posted/legs/applications. Reversión enlazada y signo opuesto. |
| I11 | Coste común por envío no tiene además cost_allocations: constraint trigger; suma por destino e importe absoluto, signo en cost_event.direction. |
| I12 | Cantidad devuelta/repuesta y reembolsos dentro de límites: lock de pedido/líneas/incidencia y sumas vigentes; las anuladas no cuentan. |
| I13 | Snapshots y libros posteados inmutables: permisos DML y triggers UPDATE/DELETE; correcciones por nuevos eventos. |
| I14 | Cierre de costes válido: sin expectations pending; importes verificados, no aplicables justificados o estimaciones conocidas aceptadas expresamente por owner. Stock valorado y acta de cierre; las estimaciones conservan su etiqueta y nunca pasan a reales por cerrar. |
| I15 | Mes cerrado: trigger sobre effective_on/occurred_on que afectan al informe; reapertura con permiso owner y razón. Caja tiene su propia conciliación y también se controla en cierre. |
| I16 | Idempotencia: UNIQUE clave de comando + unicidad del efecto de negocio (por ejemplo delivery por pedido), incluso si caduca la clave HTTP. |

Los CHECK que dependen del estado deben permitir borradores incompletos sin permitir postearlos. Ningún endpoint puede evitar el servicio de dominio para insertar directamente un posted. Las invariantes transaccionales se prueban contra PostgreSQL real; no solo mocks ni SQLite.

### Patrón de transacción

```text
BEGIN;
-- Registrar/bloquear clave de idempotencia.
-- Bloquear agregado y balances en orden estable.
-- Releer datos; comprobar version y precondiciones.
-- Insertar hechos, actualizar proyecciones y estados.
-- Insertar auditoría, outbox y respuesta idempotente.
-- Forzar/validar constraints diferidas cuando proceda.
COMMIT;
```

Usar READ COMMITTED con bloqueos explícitos para operaciones definidas; SERIALIZABLE si se implementa una regla con predicados no protegidos por esos bloqueos. Reintentos acotados de SQLSTATE 40001/40P01, misma clave de comando, nunca duplicar efectos externos. Un error revierte todos los efectos, incluida la reserva y el estado. No hacer llamadas a transportistas dentro de la transacción.

## 15. Contratos de comandos y API

Las operaciones de negocio son comandos explícitos. Cambiar status con PATCH no puede sustituir confirmar, montar, expedir o reconocer una venta.

| Comando REST /api/v1 | Efectos en una transacción |
| --- | --- |
| POST /quotes/:id/accept | Valida revisión; copia pedido/líneas; marca aceptación; reserva si se confirma. Devuelve pedido existente ante repetición. |
| POST /orders/:id/confirm | Fija primera confirmación y snapshots, crea reservas y necesidades sin reconocer ingresos. |
| POST /orders/:id/amend | Valida versión, estado anterior a expedición y cambios; ajusta reservas; auditoría de condiciones previas. |
| POST /orders/:id/cancel | Antes de expedir: libera reservas, anula cartera, conserva producción y saldo de anticipos. |
| POST /production/plates/:id/post | Fija consumos/costes, entra válidas, registra fallo no capitalizado y cierra la placa. |
| POST /assemblies/:id/post | Consume componentes permitidos, entra kits con coste y transforma reservas. |
| POST /shipments/:id/dispatch | Valida cliente/contenido; traslada stock a tránsito, consume reservas, marca todos los pedidos. |
| POST /shipments/:id/deliver | Retira tránsito; fija entrega; crea hechos de ingreso/COGS/costes de venta de todos los pedidos una vez. |
| POST /money-events/:id/post | Valida patas y aplicaciones; modifica saldos derivados, nunca crea ventas. |
| POST /refunds/:id/approve | Valida límites por concepto; ajusta resultado solo si existió venta; genera obligación de devolución. |
| POST /returns/:id/receive, /inspect | Recepción a cuarentena; inspección repone o da de baja y recupera coste cuando proceda. |
| POST /replacements/:id/fulfil | Reserva/expide/entrega por flujo de incidencia; coste adicional sin nuevo ingreso. |
| POST /orders/:id/close-costs | Valida evidencias de completeness; guarda cierre y referencia de hechos. |
| POST /periods/:month/close, /reopen | Comprueba conciliaciones y pendientes; controla ajustes retroactivos con permiso owner. |
| POST /imports/:id/validate, /apply | Validación dry-run y aplicación idempotente de lotes; salida de conciliación. |

Todos los comandos reciben Idempotency-Key UUID y version del agregado. Respuestas: 201 creado, 200 consulta/reintento o actualización, 409 conflicto de versión/idempotencia/stock, 422 incumplimiento de regla, 401/403 autenticación/permisos. Cuerpo de error: code estable, message en español, fieldErrors y requestId. No filtrar SQL ni stack al usuario.

Dinero/costes decimales viajan como strings: "12.90", no float JSON. Fechas date como YYYY-MM-DD e instantes ISO8601 con offset. No aceptar totales calculados por el navegador como autoridad. Listados paginados, filtros whitelist, orden estable e índices. Las consultas de resumen indican periodo, zona, formula_version y calidad del resultado.

```text
POST /orders/{id}/confirm
Headers: Idempotency-Key: <uuid>
Body: { "version": 4 }
Respuesta: { "id": "...", "code": "PED-000123",
  "version": 5, "status": "confirmed",
  "reservationStatus": "partial", "missingUnits": 2 }
```

Consultas mínimas: cliente con historial; ficha SKU con stock/perfiles/precios; pedido con líneas/cobros/envíos/costes/incidencias; taller con faltantes; tesorería y conciliación; finanzas mensual y rankings. OpenAPI debe documentar campos, ejemplos, enums y códigos de error de todos los comandos.

## 16. Pantallas, navegación y experiencia de uso

Una operativa profesional debe permitir entender qué falta y qué efecto tendrá una acción antes de ejecutarla.

| Pantalla | Contenido y acciones mínimas |
| --- | --- |
| Inicio / Taller | Pendientes por entregar, fabricar y montar, stock comprometido, pedidos vencidos, incidencias, cobros y costes pendientes. Accesos a nueva operación. |
| Clientes | Búsqueda por nombre/alias; direcciones y canales; historial de pedidos, compras netas y saldo. Baja lógica y fusión controlada. |
| Catálogo | Productos/variantes/categorías/colecciones; stock por estado, BOM versionada, perfiles, tarifas y fotos/archivos. |
| Calculadora | Placas y materiales, desglose de coste, márgenes comparables, precio decidido y avisos de estimación. Guardar/duplicar/crear presupuesto. |
| Presupuestos / Pedidos | Formulario sin límite arbitrario de líneas; selección de cliente/SKU; personalización, descuento, envío, cobros y ficha de preparación imprimible. |
| Producción / Montaje | Tiempo y material, válidas/fallidas, reparto visible, destino y efecto de stock antes de postear. |
| Envíos | Crear paquete, agrupar pedidos compatibles, etiqueta/expedición/entrega diferenciadas, seguimiento y coste/reparto/pago. |
| Compras / Dinero | Destino real del gasto, material/precio de adquisición, reventa, pagos parciales, transferencias y conciliación. |
| Finanzas | Mes/año y filtros, ingreso/coste/resultado/caja separados, comparativas y rankings con definición accesible. |
| Configuración / Ayuda | Parámetros, tarifas vigentes, cuentas, usuarios, importación y manual con escenarios completos. |

Diseño basado en el logotipo facilitado: ciruela #580442, violeta #86179C y rosa #E71254 como acento, fondos claros, tipografía legible y jerarquía uniforme. No depender solo del color para indicar estado; incluir texto e icono. Formularios con teclado, foco visible, etiquetas, errores junto al campo y confirmación de acciones con efecto irreversible.

La libertad de edición que se pidió para Excel se traduce en formularios de alta/edición, exportaciones y correcciones auditadas. No se ofrece un editor directo de tablas PostgreSQL al usuario. Mostrar quién, cuándo y por qué ajustó un dato; conservar históricos y permitir exportar el negocio sin bloqueo de proveedor.

Ayuda contextual en cada concepto; manual con alta de primer cliente, primer producto, presupuesto, venta en stock, kit, impresión fallida, envío agrupado, liquidación de plataforma, devolución, conciliación y carga histórica. Ejemplos siempre en dataset demo separado de producción.

## 17. Modelo relacional y diccionario de implementación

El anexo de tablas define entidades, campos, nullabilidad, relaciones y reglas. Es la base de las migraciones; no es una traducción de pestañas del Excel.

Granos esenciales: producto=familia, variante=SKU, order_line=unidad comercial agrupada, production_plate=ejecución física, production_output=grupo de piezas, inventory_entry=efecto por SKU/ubicación, money_leg=efecto por cuenta y recognition_line=hecho de informe. El implementador debe conservar estos granos al construir joins y agregaciones.

Todos los campos marcados obligatorios son NOT NULL, salvo borradores donde el diccionario los declara opcionales y el comando exige completarlos. Las FK apuntan al id de la tabla referenciada. Los códigos de negocio no sustituyen las FK. Todos los borrados de dominio son restrictivos; archivado en maestros y reversión en hechos.

El archivo modelo_datos.json es un diccionario procesable. modelo_datos.dbml representa estructura y FK; no codifica automáticamente cada CHECK, índice parcial, exclusión temporal, trigger ni contrato de comando. Las reglas escritas en cada tabla y el capítulo de invariantes son igualmente obligatorias. Una migración generada solo desde DBML es insuficiente.

| Grupo | Relaciones clave |
| --- | --- |
| Comercial | customers 1:N orders; orders 1:N order_lines; products 1:N product_variants; quote_revision 1:0..1 order. |
| Producción | production_job 1:N plates; plate 1:N materials/outputs; output 1:N allocations a líneas; output 0..1 operación de entrada. |
| Inventario | operation 1:N entries; variant+location 1:1 balance; línea 1:N reservas; BOM versión 1:N items; montaje consume items y crea kit. |
| Logística | shipment N:M orders mediante shipment_orders; vínculo 1:N shipment_lines; shipment 1:N cargos y cada cargo N:M pedidos por reparto. |
| Dinero | money_event 1:N legs; evento N:M obligaciones mediante applications; coste y dinero se relacionan sin ser el mismo hecho. |
| Resultado | recognition_event 1:N lines; cada línea conserva dimensiones; fuentes enlazadas e idempotentes, sin joins multiplicadores. |

Diseñar índices al grano de las consultas: orders(status,promised_on), orders(customer_id,delivered_at), production_plates(status,machine_id), inventory_entries(variant_id,location_id,operation_id), reservas activas por SKU/ubicación, money_events(occurred_at), recognition_events(effective_on), recognition_lines por dimensiones usadas. Confirmar con EXPLAIN ANALYZE sobre datos de prueba; no crear un índice por cada columna indiscriminadamente.

## 18. Carga histórica, seguridad y continuidad

La aplicación debe poder reconstruir el negocio desde el inicio, conservando qué datos son reales, estimados o todavía desconocidos.

Importar primero maestros y equivalencias; después compras/inversión/aportaciones, producción/stock, presupuestos/pedidos y finalmente envíos, entrega, dinero e incidencias. Aplicar movimientos de inventario por orden cronológico antes de calcular medias. La importación se prepara en staging con preview, duplicados, errores y correspondencias; el usuario revisa un resumen antes de aplicar.

Dos modos de inicio, mutuamente excluyentes por tramo: reconstrucción completa desde la primera operación, o apertura a una fecha de corte con cantidades/valores/saldos y operaciones posteriores. No registrar simultáneamente todo el pasado y un saldo inicial que ya lo incluye. Las operaciones históricas sin coste no reciben cero: cost_expectations pendiente y valoración desconocida hasta resolución.

Cada lote tiene external_key estable por entidad y fuente. Repetir el mismo lote no duplica filas. Registrar origen/fecha efectiva y fecha de importación por separado. Antes de aplicar, comprobar no huérfanos, sumas, stock no negativo, códigos/alias duplicados, fechas de entrega y coherencia de saldos. Si una corrección histórica afecta costes ya consumidos, reconstruir en entorno de validación y generar ajustes aprobados, no editar el balance en vivo.

Autenticación con contraseña hasheada y sesiones revocables; roles owner/operator/read_only. API valida autorización por acción, archivos y exportaciones. Protección de sesiones con cookies HttpOnly/SameSite y HTTPS en despliegue; CSRF cuando corresponda a cookies. Consultas parametrizadas, límites de carga, logs sin credenciales ni datos de contacto innecesarios. Configuración de secretos separada del repositorio.

No es necesario definir una política fiscal en v1; sí proteger datos de clientes y poder exportarlos/corregirlos. Cualquier anonimización debe preservar la integridad económica y snapshots mínimos necesarios conforme a la política que se acuerde antes de publicar. No establecer aquí plazos legales de conservación no verificados.

Copias: pg_dump en formato custom y copia de archivos, con frecuencia/retención documentada en el despliegue. Prueba de restore en una base vacía, verificando cantidades de registros, saldos y adjuntos. Docker down no elimina el volumen; down -v es destructivo y no forma parte del flujo habitual. Prohibido probar importaciones o resets sobre la base real.

## 19. Construcción de la base de datos antes de React

La fase 1 termina con una base reproducible y pruebas de integridad, aunque todavía no exista ninguna pantalla.

| Orden | Entregable obligatorio |
| --- | --- |
| 1. Contrato | Revisar decisiones D01-D05 y registrar alternativas en ADR. Confirmar nombres, tipos, reglas y diagramas. |
| 2. Infraestructura | Compose local; roles, esquema y tabla schema_migrations con checksum. Un comando levanta la base y espera readiness. |
| 3. Maestros | Crear tablas base y FK. Para ciclos de referencias, crear tablas primero y añadir FK con ALTER TABLE después. |
| 4. Hechos | Comercial, producción, inventario, logística, costes, dinero, incidencias y reconocimiento. PK/UNIQUE/CHECK/FK e índices. |
| 5. Integridad | Funciones/triggers de invariantes, guardas de inmutabilidad, transacciones de comandos y permisos reales del rol app. |
| 6. Datos iniciales | Seeds idempotentes de canales/categorías/máquinas/parámetros/ubicaciones; ninguna venta ni saldo ficticio. Dataset demo separado. |
| 7. Vistas | Saldos, disponibilidad, cartera, pendientes, costes y base de informes; sin unión multiplicadora ni doble gasto. |
| 8. Pruebas | Casos funcionales y concurrencia contra PostgreSQL real. Migration-from-empty, upgrade, reversión de negocio, backup/restore. |
| 9. Revisión | Diccionario generado desde esquema real y comparado con este contrato. Informe de diferencias. Solo entonces API y React. |

No usar synchronize=true ni reconstrucción automática del esquema en cada arranque. Migraciones inmutables una vez aplicadas, con transacción cuando la operación lo permita. Un cambio destructivo exige migración de datos y copia verificada. Las migraciones se prueban en base vacía y con datos representativos existentes.

Criterio de aceptación de fase 1: un implementador distinto clona el repositorio, configura secretos locales, arranca Docker, ejecuta migraciones/seeds y tests y obtiene el mismo esquema y resultados. Debe poder crear operaciones de prueba mediante comandos/SQL controlados sin React. El propietario no tiene que inventar IDs ni reparar relaciones manualmente.

## 20. Pruebas de aceptación verificables

Todos los importes siguientes son casos sintéticos. No deben mezclarse con los datos reales del taller.

| Caso | Entrada y resultado esperado |
| --- | --- |
| T01 IDs | Crear dos pedidos simultáneos: UUID y códigos distintos. Anular uno no reutiliza su código. |
| T02 Histórico | Vender a 10 €, cambiar tarifa a 12 €. La línea original conserva 10 €, categoría, BOM y coste previsto originales. |
| T03 Quote | Repetir aceptación con la misma clave y con otra clave: un único pedido por revisión; ninguna reserva duplicada. |
| T04 Dos clientes / un stock | Hay 1 unidad; dos transacciones intentan reservar 1. Solo una reserva activa, otra necesidad pendiente/409 según comando. Disponible nunca -1. |
| T05 Kits compartidos | 1 holder, 1 figura A, 1 figura B; dos pedidos de kit A/B. Un solo holder reservado. La capacidad potencial de 1+1 no se presenta como 2 kits disponibles. |
| T06 Montaje | Holder coste 2 €, figura coste 3 €, un kit. Salen componentes por 5 €, entra kit por 5 €; valor total no cambia, unidades comerciales futuras=1. |
| T07 Placa | 2 h P2S, 120 g a 22 €/kg, potencia de prueba 0,12 kW, energía 0,1936, mant. 0,05/h: coste 3,286464 €. |
| T08 Fallo parcial | T07, grupo 3 lanzadas, 2 válidas, 1 fallida: entran 2 unidades a 1,643232 € cada una. Si 0 válidas, stock 0 y pérdida 3,286464 €. |
| T09 Material exclusivo | Total 120 g más fila de purga 20 g en modo total: rechazo. En desglose 100+20=120 g: acepta y calcula una sola vez. |
| T10 Precio | C=5 €, S=0, sin comisiones: márgenes 45/50/55/60 → 9,09/10,00/11,11/12,50 €. |
| T11 Precio completo | Fabricación 3,286464 €, embalaje 1 €, porte 5 €, S=4 €, q=1, comisiones 0, m=45 % → P=12,88 €. |
| T12 Comisión variable | C=5 €, S=0, q=1, rp=10 %, m=50 % → P=12,50 €; comisión 1,25 €, beneficio 6,25 €. |
| T13 Envío agrupado | Cargo 8 €, bases 20/30 → 3,20/4,80. Suma exacta 8; repetir post no duplica gasto. Tres bases iguales y cargo 1 € → 0,34/0,33/0,33 según orden estable. |
| T14 Plataforma | 20 € cobro Etsy, comisión/pago 2 €, transferencia 18 € banco → Etsy 0, banco +18, ingreso de venta 20. |
| T15 Meses | Confirmar/cobrar 20 € en diciembre, entregar enero: cartera/caja diciembre, ventas/COGS enero. Sin doble ingreso en enero. |
| T16 Anticipo cancelado | Anticipo 10 € y cancelación antes de expedir: ventas 0, pendiente cobrar 0, saldo a favor 10. Tras refund de anticipo 10: saldo 0, ventas siguen 0. |
| T17 Devolución | Venta 10 €, coste original 3 €. Reembolso aprobado 10 en mes siguiente: ingreso neto -10 ese mes. Recibir cuarentena no recupera coste; restock recupera +3 y stock 1, una sola vez. |
| T18 Reposición | Reponer unidad de coste 3 €, porte 2 €: coste adicional 5, ingreso adicional 0, unidades vendidas adicionales 0. |
| T19 Compra/consumo | Comprar material por 22 y pagar 22; consumir 2,20 en artículo entregado. Caja -22; coste técnico venta 2,20, no 24,20. |
| T20 Coste desconocido | Entrega histórica sin coste: reporte provisional y COGS pendiente. No cerrar costes ni mostrar beneficio definitivo. |
| T21 Transporte ajeno | Cliente paga a Vinted 5 € de envío que Bella no cobra: ingreso propio envío 0. Embalaje asumido 1 € sí es coste. |
| T22 Compensación | Porte 8 €, abono transportista 2 €: coste neto 6; cobro supplier_refund 2 concilia dinero sin añadir ventas. |
| T23 Concurrencia | Dos dispatch simultáneos del mismo paquete y doble refund: una salida y una aprobación, incluso con distintas claves HTTP. |
| T24 Atomicidad | Fallo al insertar segunda pata de transferencia o entrada de kit: rollback íntegro; no saldo ni componentes consumidos a medias. |
| T25 Periodo cerrado | Intentar insertar ajuste con effective_on en mes cerrado: rechazo. Reabrir con owner/motivo permite operación y deja auditoría. |
| T26 Importación | Aplicar mismo external_key dos veces: no duplica. Carga con saldo inicial más todos los movimientos previos alerta y bloquea conciliación. |
| T27 Restricciones | Borrar venta, editar hecho posteado o escribir saldo con rol app_runtime: rechazo de PostgreSQL, no solo del frontend. |
| T28 Restauración | Backup + restore en base vacía: iguales saldos, stock y totales; archivos descargables y hash correcto. |

Añadir pruebas de borde: cantidades cero/negativas, NaN, descuentos mayores que total, canal sin comisiones, m+rp>=1, costes/ventas en cambio de horario, SKU archivado, mezcla de clientes en paquete, BOM cíclica/anidada, tarifas que solapan y devolución mayor que cantidad expedida. Para concurrencia usar dos conexiones independientes con barreras; un test secuencial no demuestra exclusión mutua.

## 21. Datos iniciales y criterios de cierre de proyecto

Los datos de configuración se pueden preparar; los hechos del negocio requieren información real.

| Preparar en seeds | No inventar |
| --- | --- |
| Canales: particular, Etsy, Vinted, Wallapop, WhatsApp, presencial, web. | Comisiones de plataformas: pending hasta introducir tarifas aplicables; no copiar porcentajes de ejemplos. |
| Máquinas P2S 750 €, X2D 825 €, U1 713 €, 3000 h, activas; mantenimiento y energía aportados. | Fechas exactas de compra/puesta en servicio y potencia media real. |
| Categorías iniciales editables: servilleteros, soportes móvil, decoración, llaveros, personalizados, reventa. | Ventas, cobros, saldos iniciales, stock y costes de productos. |
| Holder, figura Betty y conjunto como ejemplo de catálogo real pendiente de costes/precios. | No crear unidades de stock ni ingresos solo por crear esos SKU. |
| Cuentas banco, efectivo, Etsy, Vinted y Wallapop; ubicaciones vendible, tránsito, cuarentena. | Saldos retenidos si el usuario no los ha comunicado. |
| EUR, Europe/Madrid, márgenes 45/50/55/60 %, idioma español. | Tarifas de transporte por país ni impuestos o numeración fiscal. |

Entrega final de la aplicación: migraciones y fuentes, manual de instalación, .env.example sin secretos, pruebas y resultados, OpenAPI, diagramas actualizados desde esquema real, manual operativo, copia/restauración demostrada, exportación completa y revisión de los flujos con el propietario. Cualquier diferencia frente a este documento debe aparecer en una lista explícita de cambios, no quedar como limitación oculta.

La aplicación estará lista para el uso real cuando el recorrido cliente → producto/perfil → presupuesto/pedido → producción/stock → envío/entrega → cobro/coste → informe y devolución funcione con datos de prueba revisables, y cuando la importación histórica concilie saldos y existencias. No basta con que las pantallas permitan guardar formularios.

## 22. Referencias y límites de este documento

Las decisiones de negocio proceden de la conversación y del PDF v2; las referencias técnicas primarias sustentan la implementación propuesta.

R1. PostgreSQL 18: Constraints. https://www.postgresql.org/docs/18/ddl-constraints.html

R2. PostgreSQL 18: Explicit locking. https://www.postgresql.org/docs/18/explicit-locking.html

R3. PostgreSQL 18: Numeric types. https://www.postgresql.org/docs/18/datatype-numeric.html

R4. Docker Compose: Startup order. https://docs.docker.com/compose/how-tos/startup-order/

R5. Imagen oficial PostgreSQL. https://hub.docker.com/_/postgres

R6. NestJS: documentación oficial. https://docs.nestjs.com/

R7. React: aplicación desde cero con herramientas como Vite. https://react.dev/learn/build-a-react-app-from-scratch

R8. Node.js: versiones y soporte. https://nodejs.org/en/about/previous-releases

Consulta técnica: 13/12/2026. Elegir versiones menores soportadas al iniciar y fijarlas en lockfile/imágenes. PostgreSQL 18 se propone como objetivo del proyecto, no como afirmación de ser la versión más reciente. El diseño no depende de usar la última versión de cada dependencia.

Validación de esta entrega: consistencia estructural de campos y referencias del modelo, coherencia documental y revisión visual del PDF. No se ha ejecutado PostgreSQL ni Docker en este entorno ni se han implementado los comandos del backend. El hito de base de datos exige ejecutar las pruebas T01-T28 y documentar sus resultados sobre el esquema real.

## 23. Diccionario completo de datos

Los cinco campos comunes se añaden a todas las tablas. `!` = NOT NULL; `?` = nullable. FK siempre a `.id`.

### Campos comunes

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| id | uuid | ! | - | PK. Generado en servidor con gen_random_uuid(); no se reutiliza. |
| created_at | timestamptz | ! | - | Fecha técnica UTC, DEFAULT now(). |
| created_by | uuid | ? | users | Actor; null solo seeds/procesos de sistema auditados. |
| updated_at | timestamptz | ! | - | DEFAULT now(); cambia en entidades editables, nunca en hechos inmutables. |
| version | integer | ! | - | DEFAULT 1; control optimista en entidades editables. |

### Sistema

#### users

Usuarios de la aplicación; inicialmente un propietario.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| email | text | ! | - | Correo normalizado; único sin distinguir mayúsculas. |
| display_name | text | ! | - | Nombre visible. |
| password_hash | text | ! | - | Hash de contraseña; nunca contraseña en claro. |
| role | enum:owner,operator,read_only | ! | - | Permiso inicial owner; otros roles preparados. |
| active | boolean | ! | - | Desactivar sin borrar histórico. |

**Integridad:** UNIQUE lower(email). Ningún seed incluye una contraseña conocida. Crear el propietario mediante comando interactivo.

#### user_sessions

Sesiones revocables del backend.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| user_id | uuid | ! | users | Usuario autenticado. |
| token_hash | text | ! | - | Solo hash del identificador de sesión. |
| expires_at | timestamptz | ! | - | Caducidad absoluta. |
| revoked_at | timestamptz | ? | - | Revocación explícita. |

**Integridad:** UNIQUE token_hash. Índice user_id y expires_at. El cliente recibe cookie segura, no el hash.

#### app_settings

Configuración de un único taller.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| name | text | ! | - | Clave estable. |
| value | jsonb | ! | - | Valor validado contra esquema por clave. |
| effective_from | timestamptz | ! | - | Vigencia inicial. |
| supersedes_id | uuid | ? | app_settings | Valor anterior, si existe. |

**Integridad:** UNIQUE(name,effective_from). Registro versionado. Aquí solo preferencias: moneda, zona horaria, márgenes y numeración; tarifas financieras en sus tablas.

#### number_counters

Numeración visible permanente.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| entity_kind | text | ! | - | CLI, PRD, PTO, PED, IMP, ENV, GAS, MOV, INC y otros. |
| last_value | bigint | ! | - | Último número asignado, >=0. |

**Integridad:** UNIQUE entity_kind. Incrementar con UPDATE ... RETURNING bajo bloqueo. No MAX(id)+1. Los huecos son admisibles; no es numeración fiscal.

#### idempotency_requests

Protección frente a doble clic y reintentos.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| user_id | uuid | ! | users | Solicitante. |
| operation | text | ! | - | Comando lógico, no solo URL. |
| request_key | uuid | ! | - | Clave enviada por cliente. |
| payload_hash | text | ! | - | Hash canónico del cuerpo. |
| status | enum:running,completed | ! | - | Se confirma junto a efectos. |
| response_status | integer | ? | - | Código HTTP final. |
| response_body | jsonb | ? | - | Respuesta sin secretos. |
| expires_at | timestamptz | ? | - | Política de conservación; no eliminar la unicidad del efecto de negocio. |

**Integridad:** UNIQUE(user_id,operation,request_key). Misma clave y distinto hash devuelve 409; misma clave completada devuelve respuesta original.

#### audit_events

Trazabilidad inmutable de cambios y comandos.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| actor_id | uuid | ? | users | Null solo para procesos identificados como sistema. |
| request_id | uuid | ! | - | Correlación técnica. |
| entity_type | text | ! | - | Nombre de entidad auditada. |
| entity_id | uuid | ! | - | Identidad histórica, referencia polimórfica solo de auditoría. |
| action | text | ! | - | Acción efectuada. |
| before_data | jsonb | ? | - | Valores anteriores, con datos sensibles minimizados. |
| after_data | jsonb | ? | - | Valores posteriores. |
| reason | text | ? | - | Obligatorio para correcciones y reversiones. |

**Integridad:** INSERT solamente para el rol de ejecución. Sin cascadas ni edición de auditoría. Índice(entity_type,entity_id,created_at).

#### outbox_events

Eventos fiables para trabajos posteriores al commit.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| event_type | text | ! | - | Tipo y versión de evento. |
| aggregate_id | uuid | ! | - | Entidad del evento, no relación de negocio. |
| payload | jsonb | ! | - | Carga mínima validada. |
| processed_at | timestamptz | ? | - | Acuse de procesamiento. |
| attempts | integer | ! | - | Intentos, >=0. |
| next_attempt_at | timestamptz | ? | - | Reintento programado. |

**Integridad:** Se inserta dentro de la transacción de negocio. Consumidor idempotente. No ejecutar correo ni exportaciones antes de confirmar.

#### attachments

Metadatos de archivos; binarios fuera de PostgreSQL.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| storage_key | text | ! | - | Clave interna, nunca ruta proporcionada por el navegador. |
| original_name | text | ! | - | Nombre informativo. |
| mime_type | text | ! | - | Tipo comprobado. |
| byte_size | bigint | ! | - | Tamaño >=0. |
| sha256 | text | ! | - | Integridad del archivo. |
| customer_id | uuid | ? | customers | Destino alternativo. |
| product_id | uuid | ? | products | Destino alternativo. |
| order_id | uuid | ? | orders | Destino alternativo. |
| purchase_id | uuid | ? | purchases | Destino alternativo. |
| incident_id | uuid | ? | incidents | Destino alternativo. |

**Integridad:** CHECK num_nonnulls(customer_id,product_id,order_id,purchase_id,incident_id)=1. UNIQUE storage_key. Descarga autorizada por API.

#### import_batches

Control de reconstrucción histórica.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | Código de lote, único. |
| source_name | text | ! | - | Procedencia y nombre del fichero. |
| file_hash | text | ! | - | Evita reprocesar la misma fuente sin decisión. |
| status | enum:staged,validated,applied,failed | ! | - | No aplicar filas rechazadas. |
| applied_at | timestamptz | ? | - | Fin de aplicación. |
| report | jsonb | ? | - | Resumen de conciliación. |

**Integridad:** UNIQUE code. El hash avisa de repetición; external_key en filas impide duplicar un hecho.

#### import_rows

Staging, correspondencia y errores de importación.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| batch_id | uuid | ! | import_batches | Lote. |
| row_number | integer | ! | - | Fila >0. |
| entity_type | text | ! | - | Tipo de dato importado. |
| external_key | text | ! | - | Clave estable en la fuente. |
| raw_data | jsonb | ! | - | Datos originales. |
| normalized_data | jsonb | ? | - | Datos normalizados. |
| errors | jsonb | ! | - | Lista de errores; [] si no hay. |
| result_id | uuid | ? | - | Identidad creada; trazabilidad técnica. |

**Integridad:** UNIQUE(batch_id,row_number). UNIQUE(entity_type,external_key) WHERE result_id IS NOT NULL. El scope de external_key incluye la fuente.


### CRM

#### customers

Persona o cliente reutilizable.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | CLI automático, único. |
| display_name | text | ! | - | Nombre o alias suficiente para empezar. |
| email | text | ? | - | No forzar unicidad: puede compartirse. |
| phone | text | ? | - | Texto normalizado; conservar prefijo. |
| notes | text | ? | - | Notas internas. |
| archived_at | timestamptz | ? | - | Baja lógica. |

**Integridad:** No deduplicar solo por nombre. Avisar coincidencias de email/teléfono/alias y permitir fusión explícita, auditada, preservando snapshots.

#### customer_addresses

Direcciones editables del cliente.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| customer_id | uuid | ! | customers | Titular. |
| recipient | text | ! | - | Destinatario. |
| line1 | text | ! | - | Dirección principal. |
| line2 | text | ? | - | Complemento. |
| postal_code | text | ? | - | Texto: conserva ceros iniciales. |
| city | text | ! | - | Localidad. |
| region | text | ? | - | Provincia o región. |
| country_code | char(2) | ! | - | País ISO en mayúsculas. |
| is_default | boolean | ! | - | Dirección predeterminada. |
| archived_at | timestamptz | ? | - | No borrar direcciones históricamente utilizadas. |

**Integridad:** Índice único parcial customer_id WHERE is_default AND archived_at IS NULL. Copiar dirección al pedido/envío; nunca consultar la actual para reconstruir uno antiguo.

#### customer_aliases

Identidades del mismo cliente por canal.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| customer_id | uuid | ! | customers | Cliente. |
| channel_id | uuid | ! | channels | Plataforma o canal. |
| handle | text | ! | - | Alias mostrado. |
| external_customer_id | text | ? | - | ID externo si se conoce. |

**Integridad:** UNIQUE(channel_id,lower(handle)); UNIQUE(channel_id,external_customer_id) cuando no es null. Permite reutilizar cliente entre canales.

#### suppliers

Proveedores y vendedores de compras.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| name | text | ! | - | Nombre o alias. |
| channel_id | uuid | ? | channels | Canal de la compra, si procede. |
| external_handle | text | ? | - | Alias del vendedor. |
| contact | text | ? | - | Contacto. |
| archived_at | timestamptz | ? | - | Baja lógica. |

**Integridad:** No confundir proveedor con cliente ni canal de compra con canal de venta.


### Catálogo

#### categories

Categoría principal para informes sin duplicación.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| name | text | ! | - | Nombre visible. |
| parent_id | uuid | ? | categories | Jerarquía opcional. |
| archived_at | timestamptz | ? | - | Baja lógica. |

**Integridad:** UNIQUE NULLS NOT DISTINCT(parent_id,name). Trigger impide ciclos. Cada producto tiene exactamente una categoría principal.

#### collections

Agrupación comercial adicional.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| name | text | ! | - | Nombre único. |
| archived_at | timestamptz | ? | - | Baja lógica. |

**Integridad:** Una colección no duplica ventas en el sumario por categoría. Filtro adicional de pertenencia.

#### products

Diseño o familia comercial.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | Código PRD automático único. |
| name | text | ! | - | Nombre del diseño. |
| category_id | uuid | ! | categories | Categoría principal. |
| description | text | ? | - | Descripción general. |
| is_custom | boolean | ! | - | Encargo personalizado no necesariamente público. |
| archived_at | timestamptz | ? | - | Retirada del catálogo. |

**Integridad:** Un producto agrupa variantes. No tiene cantidad de stock propia; no sumar el producto y sus variantes.

#### product_variants

SKU: unidad mínima vendible, producible o almacenable.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| product_id | uuid | ! | products | Familia. |
| sku | text | ! | - | SKU automático único. |
| name | text | ! | - | Variante por color, tamaño o configuración. |
| kind | enum:manufactured,component,kit,purchased | ! | - | Naturaleza operativa. |
| attributes | jsonb | ! | - | Propiedades descriptivas; no cantidades/costes. |
| minimum_stock | integer | ! | - | Umbral >=0. |
| sellable | boolean | ! | - | Un componente puede venderse por separado. |
| archived_at | timestamptz | ? | - | Baja lógica. |

**Integridad:** Stock siempre por SKU. Holder base+varilla es un único SKU. La figura es otro; el conjunto completo es un tercer SKU de tipo kit.

#### product_collection_links

Pertenencia de productos a colecciones.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| product_id | uuid | ! | products | Familia. |
| collection_id | uuid | ! | collections | Colección. |

**Integridad:** UNIQUE(product_id,collection_id). No usar este JOIN directamente sobre importes al totalizar sin DISTINCT o EXISTS.

#### bom_versions

Composición versionada de conjuntos.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| kit_variant_id | uuid | ! | product_variants | SKU conjunto. |
| revision | integer | ! | - | Versión >0. |
| valid_from | timestamptz | ! | - | Inicio de vigencia. |
| valid_to | timestamptz | ? | - | Fin exclusivo. |
| status | enum:draft,published,retired | ! | - | Publicado queda inmutable. |

**Integridad:** UNIQUE(kit_variant_id,revision). Sin solapamientos publicados por SKU. Kit como destino; componentes directos, sin conjuntos anidados en v1.

#### bom_items

Cantidades necesarias por conjunto terminado.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| bom_version_id | uuid | ! | bom_versions | Versión. |
| component_variant_id | uuid | ! | product_variants | Componente. |
| quantity | integer | ! | - | Unidades >0 por conjunto. |

**Integridad:** UNIQUE(bom_version_id,component_variant_id). Trigger: no mismo SKU ni componente de tipo kit. No modificar líneas de BOM publicado.

#### channels

Procedencia comercial configurable.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | Clave única. |
| name | text | ! | - | Particular, Etsy, Vinted, Wallapop, WhatsApp, presencial, web. |
| default_shipping_manager | enum:bella,platform,pickup | ! | - | Propuesta; se copia y se puede cambiar en cada operación. |
| active | boolean | ! | - | Permite ocultar sin perder histórico. |

**Integridad:** El canal no fija tarifas ni fiscalidad universal. Solo valores de la cuenta del usuario, documentados.

#### price_versions

Tarifas de venta con vigencia.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| variant_id | uuid | ! | product_variants | SKU. |
| channel_id | uuid | ? | channels | Null = precio general. |
| unit_price | numeric(18,2) | ! | - | Precio >=0. |
| valid_from | timestamptz | ! | - | Inicio inclusivo. |
| valid_to | timestamptz | ? | - | Fin exclusivo. |
| reason | text | ? | - | Motivo del cambio. |

**Integridad:** No solapamiento por SKU y canal, incluyendo canal null. Prioridad: precio manual > tarifa de canal vigente > general vigente. Sin tarifa: precio pendiente, nunca cero implícito.

#### channel_fee_versions

Regla de comisión conocida y versionada.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| channel_id | uuid | ! | channels | Canal. |
| valid_from | timestamptz | ! | - | Vigencia inclusiva. |
| valid_to | timestamptz | ? | - | Fin exclusivo. |
| product_rate | numeric(9,6) | ? | - | Fracción sobre venta de producto. |
| shipping_rate | numeric(9,6) | ? | - | Fracción sobre transporte cobrado. |
| fixed_order_fee | numeric(18,2) | ? | - | Importe fijo por pedido. |
| configuration_status | enum:pending,configured | ! | - | Configurado exige los tres valores, incluidos ceros explícitos. |
| source_note | text | ! | - | Origen/fecha de la tarifa. |

**Integridad:** Sin solapamiento por canal. Tasas entre 0 y <1. Las tarifas complejas no representables exigen comisión manual documentada; no inventar un porcentaje universal.

#### shipping_rates

Transporte cobrado al cliente; distinto del coste del transportista.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| country_code | char(2) | ! | - | País de destino. |
| postal_prefix | text | ? | - | Excepción por prefijo; null = país completo. |
| channel_id | uuid | ? | channels | Excepción por canal; null = todos. |
| amount | numeric(18,2) | ! | - | Importe >=0, incluido envío gratuito. |
| valid_from | timestamptz | ! | - | Inicio. |
| valid_to | timestamptz | ? | - | Fin exclusivo. |
| notes | text | ? | - | Condiciones de aplicación. |

**Integridad:** Mismo ámbito sin solapamiento. Gana prefijo más largo; después canal concreto; después vigencia. Empate no resoluble es error de configuración. Permitir sustitución manual con motivo.

#### materials

Referencias de filamento sin control obligatorio de bobinas.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| name | text | ! | - | PLA u otro material futuro. |
| brand | text | ? | - | Marca opcional. |
| color | text | ? | - | Color. |
| pricing_method | enum:reference,weighted_purchases,known_purchase | ! | - | Criterio propuesto de coste. |
| active | boolean | ! | - | Disponible en formularios. |

**Integridad:** Misma referencia comprada a diferentes precios no crea un material distinto. La media se calcula por kilos de compras válidas, nunca promedio simple de precios.

#### material_rate_versions

Precio estándar para estimaciones.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| material_id | uuid | ! | materials | Material. |
| valid_from | timestamptz | ! | - | Inicio. |
| valid_to | timestamptz | ? | - | Fin exclusivo. |
| price_per_kg | numeric(18,6) | ! | - | Precio >0. |
| quality | enum:estimated,verified | ! | - | Referencia inicial 22 €/kg: estimación. |
| source_note | text | ! | - | Justificación. |

**Integridad:** Sin solapamiento por material. No actualizar consumos pasados cuando cambia esta tarifa.

#### packaging_items

Referencias de embalaje para presupuestar y registrar gastos.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| name | text | ! | - | Caja, burbuja, pegatina, etc. |
| unit_cost | numeric(18,6) | ? | - | Coste propuesto; null = desconocido. |
| quality | enum:unknown,estimated,verified | ! | - | Fiabilidad. |
| active | boolean | ! | - | Referencia disponible. |

**Integridad:** Control detallado de unidades de embalaje fuera de v1; su gasto real sí se incluye. Copiar el coste aplicado en escenario/gasto, no enlazar cálculos antiguos a este valor mutable.

#### machines

Equipos del taller.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | Código único P2S, X2D, U1. |
| name | text | ! | - | Nombre exacto aportado por el usuario. |
| acquisition_cost | numeric(18,2) | ! | - | Inversión >=0. |
| useful_life_hours | numeric(12,2) | ! | - | Vida útil >0. |
| commissioned_on | date | ? | - | Fecha real si se conoce; no inventar. |
| active | boolean | ! | - | Las tres máquinas están activas. |
| asset_purchase_line_id | uuid | ? | purchase_lines | Enlace a inversión real sin duplicar coste. |

**Integridad:** La inversión no se vuelve a restar como gasto si ya se imputa amortización. Sin fecha histórica no asumir fecha de puesta en marcha.

#### machine_rate_versions

Tarifas técnicas por equipo y fecha.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| machine_id | uuid | ! | machines | Equipo. |
| valid_from | timestamptz | ! | - | Inicio. |
| valid_to | timestamptz | ? | - | Fin exclusivo. |
| depreciation_per_hour | numeric(18,8) | ! | - | Inversión / vida útil, precisión conservada. |
| maintenance_per_hour | numeric(18,6) | ! | - | Inicial 0,05 €/h. |
| average_kw | numeric(12,6) | ? | - | Potencia media; null hasta conocer o estimar explícitamente. |
| electricity_per_kwh | numeric(18,6) | ! | - | Inicial 0,1936 €/kWh. |
| power_quality | enum:unknown,estimated,measured | ! | - | La potencia no es un dato oficial asumido. |

**Integridad:** Sin solapamiento por máquina. Si no hay potencia ni kWh medidos, coste energético pendiente; no usar cero.


### Costes

#### costing_scenarios

Simulación guardada, base compartida de calculadora y perfiles.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | Código automático. |
| variant_id | uuid | ? | product_variants | Opcional hasta guardar nuevo producto. |
| channel_id | uuid | ! | channels | Canal del escenario. |
| finished_units | integer | ! | - | Unidades comerciales completas >0. |
| packaging_total | numeric(18,6) | ? | - | Coste total de embalaje. |
| shipping_charged | numeric(18,2) | ! | - | Ingreso de transporte; cero explícito posible. |
| shipping_cost | numeric(18,6) | ? | - | Coste real o estimado. |
| other_selling_cost | numeric(18,6) | ? | - | Otros costes, cero explícito permitido. |
| fee_version_id | uuid | ? | channel_fee_versions | Regla utilizada. |
| fee_snapshot | jsonb | ! | - | product_rate, shipping_rate, fixed_order_fee y fuente, como decimales string. |
| defined_unit_price | numeric(18,2) | ? | - | Precio decidido por el usuario. |
| status | enum:draft,saved | ! | - | Saved inmutable; duplicar para cambiar. |
| formula_version | text | ! | - | Versión del motor reproducible. |

**Integridad:** No sumar mano de obra ni recargo de fallos por defecto. Guardar campos explícitamente a cero cuando proceda. Los márgenes son entradas del motor, no recargo sobre coste.

#### scenario_plates

Placas estimadas del escenario; admite varias máquinas.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| scenario_id | uuid | ! | costing_scenarios | Escenario. |
| machine_rate_version_id | uuid | ! | machine_rate_versions | Tarifa de máquina. |
| sequence_no | integer | ! | - | Orden >0. |
| duration_seconds | bigint | ! | - | Duración >=0; horas/minutos en UI. |
| measured_kwh | numeric(18,6) | ? | - | Sustituye potencia × tiempo. |
| rate_snapshot | jsonb | ! | - | amort/h, mant/h, kW, €/kWh, calidad; esquema cerrado. |
| other_cost | numeric(18,6) | ! | - | Otros costes de fabricación >=0. |
| material_input_mode | enum:total,breakdown | ! | - | Una sola base de gramos por placa. |

**Integridad:** UNIQUE(scenario_id,sequence_no). Tiempo de lote explícito; no escalar automáticamente el de una pieza.

#### scenario_materials

Material de una placa estimada.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| scenario_plate_id | uuid | ! | scenario_plates | Placa. |
| material_id | uuid | ! | materials | Referencia. |
| component_kind | enum:total,part,purge,tower | ! | - | Según modo de placa. |
| grams | numeric(18,3) | ! | - | Gramos >=0. |
| price_per_kg | numeric(18,6) | ? | - | Tarifa aplicada. |
| quality | enum:unknown,estimated,verified | ! | - | Fiabilidad. |
| source_note | text | ? | - | Tarifa, compra conocida o media a fecha. |

**Integridad:** En modo total solo filas total, una por material. En breakdown solo part/purge/tower. UNIQUE(placa,material,component_kind).

#### cost_profiles

Perfil reproducible por SKU y tamaño de lote.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| variant_id | uuid | ! | product_variants | SKU. |
| scenario_id | uuid | ! | costing_scenarios | Escenario saved. |
| name | text | ! | - | Nombre identificable. |
| is_preferred | boolean | ! | - | Propuesta en ficha del producto. |
| archived_at | timestamptz | ? | - | Retirar sin borrar cálculos. |

**Integridad:** UNIQUE scenario_id. Un preferido activo por SKU. Un perfil puede incluir varias máquinas/placas; no reducirlo a un único tiempo universal.


### Comercial

#### quotes

Identidad estable de un presupuesto.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | PTO automático único. |
| customer_id | uuid | ! | customers | Cliente. |
| status | enum:draft,sent,accepted,rejected,expired | ! | - | Ciclo comercial. |
| accepted_revision_id | uuid | ? | quote_revisions | Versión aceptada. |
| accepted_at | timestamptz | ? | - | Instante de aceptación. |

**Integridad:** Aceptación única, atómica e idempotente. No reserva, no venta y no saldo de cliente antes de convertirse en pedido.

#### quote_revisions

Versión exacta de condiciones propuestas.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| quote_id | uuid | ! | quotes | Presupuesto. |
| revision | integer | ! | - | Número >0. |
| channel_id | uuid | ! | channels | Canal. |
| valid_until | date | ? | - | Caducidad comercial. |
| shipping_amount | numeric(18,2) | ! | - | Transporte cobrado >=0. |
| shipping_manager | enum:bella,platform,pickup | ! | - | Responsable. |
| address_snapshot | jsonb | ? | - | Dirección inmutable con esquema de customer_addresses. |
| payment_policy | enum:flexible,full_before,deposit,on_delivery | ! | - | Acuerdo de pago; no controla reserva. |
| deposit_amount | numeric(18,2) | ? | - | Anticipo concreto, si aplica. |
| notes | text | ? | - | Condiciones. |
| published_at | timestamptz | ? | - | Desde aquí inmutable; crear nueva revisión. |

**Integridad:** UNIQUE(quote_id,revision). Un depósito exigido debe ser >=0 y <=total. La revisión aceptada pertenece al mismo presupuesto.

#### quote_lines

Artículos y condiciones de una revisión.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| quote_revision_id | uuid | ! | quote_revisions | Versión. |
| position | integer | ! | - | Orden >0. |
| variant_id | uuid | ! | product_variants | SKU. |
| description_snapshot | text | ! | - | Nombre y variante propuestos. |
| category_id | uuid | ! | categories | Categoría en ese momento. |
| quantity | integer | ! | - | Unidades >0. |
| unit_price | numeric(18,2) | ! | - | Precio >=0. |
| discount_amount | numeric(18,2) | ! | - | Descuento total de línea >=0. |
| customization | jsonb | ! | - | Personalización validada: texto, color, notas, referencia de diseño. |
| scenario_id | uuid | ? | costing_scenarios | Coste previsto guardado. |

**Integridad:** UNIQUE(revision,position). Descuento <= cantidad × precio. Importe = round(cantidad×precio-descuento,2). No editar tras publicar revisión.

#### orders

Pedido: cabecera comercial y estados independientes.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | PED automático único. |
| customer_id | uuid | ! | customers | Cliente. |
| channel_id | uuid | ! | channels | Procedencia. |
| quote_revision_id | uuid | ? | quote_revisions | Aceptación de origen única. |
| external_order_ref | text | ? | - | Referencia de plataforma. |
| status | enum:draft,confirmed,in_production,ready,dispatched,delivered,cancelled,closed_unfulfilled | ! | - | Estado operativo. |
| confirmed_at | timestamptz | ? | - | Determina cartera confirmada. |
| confirmed_amount_snapshot | numeric(18,2) | ? | - | Total congelado en la primera confirmación, para serie histórica de entradas. |
| confirmed_units_snapshot | integer | ? | - | Unidades comerciales de la primera confirmación. |
| promised_on | date | ? | - | Fecha prevista. |
| dispatched_at | timestamptz | ? | - | Salida ordinaria. |
| delivered_at | timestamptz | ? | - | Reconocimiento de venta. |
| cancelled_at | timestamptz | ? | - | Anulación antes de expedir. |
| shipping_charged | numeric(18,2) | ! | - | Ingreso propio de transporte >=0. |
| shipping_manager | enum:bella,platform,pickup | ! | - | Se conserva por pedido. |
| shipping_rate_id | uuid | ? | shipping_rates | Origen de propuesta, si se usó. |
| address_snapshot | jsonb | ? | - | Destino acordado. |
| payment_policy | enum:flexible,full_before,deposit,on_delivery | ! | - | Condición de pago. |
| deposit_amount | numeric(18,2) | ? | - | Anticipo pactado. |
| costing_status | enum:open,provisional,closed | ! | - | Cierre económico separado. |
| notes | text | ? | - | Observaciones. |

**Integridad:** UNIQUE code; UNIQUE quote_revision_id no null; UNIQUE(channel_id,external_order_ref) no null. Estado pagado se deriva, nunca se mezcla en status. Cerrar requiere evidencias y no solo booleano.

#### order_lines

Unidad comercial e histórico de cada precio acordado.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| order_id | uuid | ! | orders | Pedido. |
| position | integer | ! | - | Orden >0. |
| variant_id | uuid | ! | product_variants | SKU. |
| quote_line_id | uuid | ? | quote_lines | Origen, si existe. |
| description_snapshot | text | ! | - | Descripción conservada. |
| category_id | uuid | ! | categories | Categoría de venta congelada. |
| category_name_snapshot | text | ! | - | Etiqueta histórica. |
| quantity | integer | ! | - | Unidades >0. |
| unit_price | numeric(18,2) | ! | - | Precio pactado >=0. |
| discount_amount | numeric(18,2) | ! | - | Descuento total de línea. |
| price_source | enum:manual,channel,general,quote | ! | - | Procedencia. |
| price_version_id | uuid | ? | price_versions | Tarifa usada, no fórmula viva. |
| customization | jsonb | ! | - | Personalización de este pedido. |
| scenario_id | uuid | ? | costing_scenarios | Previsión inmutable. |
| bom_version_id | uuid | ? | bom_versions | Composición congelada para kit. |
| agreed_amount | numeric(18,2) | ! | - | Importe final validado por servidor. |

**Integridad:** UNIQUE(order_id,position); UNIQUE quote_line_id no null. agreed_amount = cantidad×precio-descuento. Tras expedición no se editan cantidades/precios: usar incidencia y ajustes.

#### cost_expectations

Lista explícita de costes esperados y su calidad.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| order_id | uuid | ! | orders | Pedido. |
| order_line_id | uuid | ? | order_lines | Línea opcional. |
| cost_kind | enum:manufacturing,packaging,shipping,commission,other | ! | - | Concepto a revisar. |
| status | enum:pending,estimated,verified,not_applicable | ! | - | Ausencia distinta de cero. |
| estimated_amount | numeric(18,6) | ? | - | Previsión. |
| justification | text | ? | - | Obligatoria en not_applicable y cero verificado. |
| verified_at | timestamptz | ? | - | Momento de revisión. |

**Integridad:** UNIQUE NULLS NOT DISTINCT(order_id,order_line_id,cost_kind). Línea, si existe, debe pertenecer al pedido. Un coste desconocido bloquea cierre definitivo.

#### order_cost_closures

Evidencia del cierre económico y reaperturas.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| order_id | uuid | ! | orders | Pedido. |
| revision | integer | ! | - | Cierre sucesivo >0. |
| closed_at | timestamptz | ! | - | Instante. |
| closed_by | uuid | ! | users | Responsable. |
| closure_basis | enum:verified,accepted_estimates | ! | - | Cierre con costes verificados o estimaciones conocidas aceptadas expresamente. |
| accepted_estimates_note | text | ? | - | Obligatorio si closure_basis=accepted_estimates; no cambia quality de los hechos. |
| summary_snapshot | jsonb | ! | - | Totales por concepto, calidad, IDs de hechos y formula_version. |
| reopened_at | timestamptz | ? | - | Reapertura auditada. |
| reason | text | ! | - | Motivo de cierre o revisión. |

**Integridad:** UNIQUE(order_id,revision). Un solo cierre no reabierto por pedido. No reemplaza los hechos normalizados que justifican el resultado.


### Producción

#### production_jobs

Trabajo con varias placas y máquinas.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | IMP automático único. |
| name | text | ! | - | Descripción. |
| status | enum:planned,running,completed,cancelled | ! | - | Resumen operativo. |
| planned_on | date | ? | - | Planificación. |
| notes | text | ? | - | Contexto. |

**Integridad:** No crea stock al planificar. Estado completed exige todas sus placas cerradas o canceladas sin consumos pendientes.

#### production_plates

Ejecución física concreta de una placa.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| job_id | uuid | ! | production_jobs | Trabajo. |
| sequence_no | integer | ! | - | Orden >0. |
| machine_id | uuid | ! | machines | Equipo real. |
| rate_version_id | uuid | ! | machine_rate_versions | Tarifa elegida a fecha. |
| status | enum:planned,running,finished,failed,cancelled,posted | ! | - | Posted = consumos y salidas registrados. |
| started_at | timestamptz | ? | - | Inicio. |
| finished_at | timestamptz | ? | - | Final. |
| duration_seconds | bigint | ? | - | Duración real >=0, obligatoria al cerrar. |
| measured_kwh | numeric(18,6) | ? | - | Sustituye la estimación. |
| rate_snapshot | jsonb | ! | - | Tarifas y calidad aplicadas, schema cerrado. |
| material_input_mode | enum:total,breakdown | ! | - | Evita duplicar purga/torre. |
| other_cost | numeric(18,6) | ! | - | Costes adicionales >=0. |
| actual_cost | numeric(18,6) | ? | - | Calculado y fijado al postear. |
| posted_at | timestamptz | ? | - | Cierre irreversible por edición simple. |

**Integridad:** UNIQUE(job_id,sequence_no). Posted inmutable. Un trabajo cancelado tras consumir se cierra con su consumo/fallo; no desaparece el coste.

#### plate_materials

Consumo real de material con precio histórico.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| plate_id | uuid | ! | production_plates | Placa. |
| material_id | uuid | ! | materials | Material. |
| component_kind | enum:total,part,purge,tower | ! | - | Modo exclusivo. |
| grams | numeric(18,3) | ! | - | Consumo >=0. |
| price_per_kg | numeric(18,6) | ? | - | Precio aplicado; null si desconocido. |
| pricing_method | enum:reference,weighted_purchases,known_purchase,manual | ! | - | Método utilizado. |
| purchase_line_id | uuid | ? | purchase_lines | Compra conocida si aplica. |
| price_as_of | timestamptz | ! | - | Corte de media de compras. |
| quality | enum:unknown,estimated,verified | ! | - | Calidad. |
| source_note | text | ? | - | Justificación. |

**Integridad:** UNIQUE(plate_id,material_id,component_kind). Aplicar exclusión total/desglose. Coste gramos × precio/kg / 1000. No recalcular cuando llega una compra posterior.

#### production_outputs

Grupo de piezas iguales y su parte del coste de una placa.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| plate_id | uuid | ! | production_plates | Placa. |
| variant_id | uuid | ! | product_variants | SKU realmente producido. |
| launched_units | integer | ! | - | Unidades >0. |
| good_units | integer | ! | - | Válidas >=0. |
| failed_units | integer | ! | - | Fallidas >=0. |
| allocation_basis | numeric(18,6) | ! | - | Peso del grupo o base manual >0. |
| allocation_method | enum:weight,manual | ! | - | Criterio visible. |
| allocated_cost | numeric(18,6) | ? | - | Parte de coste fijada al cerrar. |
| inventory_operation_id | uuid | ? | inventory_operations | Entrada de válidas, única. |
| failure_cost_event_id | uuid | ? | cost_events | Pérdida si válidas=0. |
| notes | text | ? | - | Motivo del reparto manual. |

**Integridad:** Al postear good+failed=launched y suma allocated_cost=coste placa. Con válidas, coste unitario=coste grupo/válidas; sin válidas, gasto de fallo. No añadir recargo preventivo.

#### production_output_allocations

Destino previsto de las válidas, sin duplicar entrada de stock.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| output_id | uuid | ! | production_outputs | Grupo de piezas. |
| order_line_id | uuid | ! | order_lines | Destino comercial. |
| quantity | integer | ! | - | Unidades asignadas >0. |

**Integridad:** UNIQUE(output_id,order_line_id). Suma <=good_units. El sobrante es stock libre. Asignación orientativa: reservas y expedición son hechos separados.


### Inventario

#### stock_locations

Ámbitos físicos y de disponibilidad.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | Clave única. |
| name | text | ! | - | Nombre. |
| kind | enum:sellable,quarantine,in_transit | ! | - | Solo sellable admite reserva. |
| active | boolean | ! | - | Disponible para entradas. |

**Integridad:** Seed de una ubicación por kind. El tránsito conserva valor hasta entrega; cuarentena de devoluciones no es stock vendible.

#### inventory_operations

Documento atómico de movimiento, montaje o reversión.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | MOV automático único. |
| kind | enum:opening,purchase,production,assembly,dispatch,delivery,return_intake,return_release,replacement,adjustment,reversal | ! | - | Naturaleza del movimiento. |
| occurred_at | timestamptz | ! | - | Fecha efectiva. |
| posted_at | timestamptz | ! | - | Confirmación en sistema. |
| reversal_of_id | uuid | ? | inventory_operations | Operación que se revierte, única. |
| reason | text | ? | - | Obligatorio para ajuste/reversión. |
| import_batch_id | uuid | ? | import_batches | Origen histórico. |

**Integridad:** Solo append una vez posted. UNIQUE reversal_of_id no null. Revertir genera líneas opuestas; no elimina la operación original.

#### inventory_entries

Libro de cantidades y valores por SKU/ubicación.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| operation_id | uuid | ! | inventory_operations | Operación. |
| variant_id | uuid | ! | product_variants | SKU. |
| location_id | uuid | ! | stock_locations | Ubicación. |
| quantity_delta | integer | ! | - | Entrada positiva; salida negativa; cero solo ajuste de valoración. |
| unknown_quantity_delta | integer | ! | - | Variación de unidades sin coste; permite resolver una valoración mediante ajuste sin cambiar stock. |
| value_delta | numeric(18,6) | ! | - | Variación de valor técnico; puede ser cero conocido. |
| unit_cost_snapshot | numeric(18,6) | ? | - | Coste aplicado, null si desconocido. |
| valuation_quality | enum:unknown,estimated,verified | ! | - | Fiabilidad de valoración. |
| order_line_id | uuid | ? | order_lines | Atribución de salida/entrada comercial. |
| sequence_no | integer | ! | - | Posición en operación. |

**Integridad:** UNIQUE(operation_id,sequence_no). Valor y cantidad compatibles salvo ajustes de valoración. No usar cero como sustituto de coste desconocido: quality=unknown impide cierre y se excluye de resultado definitivo.

#### inventory_balances

Proyección reconstruible y fila de bloqueo por SKU/ubicación.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| variant_id | uuid | ! | product_variants | SKU. |
| location_id | uuid | ! | stock_locations | Ubicación. |
| quantity_on_hand | integer | ! | - | Suma de cantidades, >=0 en operativa normal. |
| carrying_value | numeric(18,6) | ! | - | Suma de valores conocidos/estimados. |
| unknown_units | integer | ! | - | Unidades con valoración desconocida >=0. |
| last_operation_id | uuid | ? | inventory_operations | Última operación aplicada. |

**Integridad:** UNIQUE(variant_id,location_id). Solo servicio transaccional actualiza. Trigger/procedimiento garantiza coherencia con ledger. No fuente alternativa editable de stock.

#### reservations

Compromiso de unidades físicas disponibles.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| order_line_id | uuid | ! | order_lines | Necesidad comercial. |
| variant_id | uuid | ! | product_variants | Terminado o componente. |
| location_id | uuid | ! | stock_locations | Ubicación vendible. |
| bom_item_id | uuid | ? | bom_items | Componente según BOM congelada; null para terminado. |
| kind | enum:finished,component | ! | - | Tipo de reserva. |
| quantity | integer | ! | - | Unidades >0. |
| status | enum:active,consumed,released | ! | - | Conservar histórico. |
| released_at | timestamptz | ? | - | Liberación. |
| reason | text | ? | - | Cancelación, cambio o consumo. |

**Integridad:** UNIQUE NULLS NOT DISTINCT(order_line_id,variant_id,location_id,bom_item_id) WHERE status=active. SUM activas <=stock físico vendible. Prioridad por confirmed_at y code; nunca duplica componentes comunes.

#### assembly_runs

Transformación de componentes en conjuntos.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | MON automático único. |
| bom_version_id | uuid | ! | bom_versions | Composición exacta. |
| quantity | integer | ! | - | Conjuntos >0. |
| order_line_id | uuid | ? | order_lines | Destino opcional. |
| status | enum:draft,posted,reversed | ! | - | Estado. |
| performed_at | timestamptz | ! | - | Fecha real. |
| inventory_operation_id | uuid | ? | inventory_operations | Movimiento de componentes y conjuntos, único. |
| assembly_extra_cost | numeric(18,6) | ! | - | Coste adicional explícito >=0; inicialmente cero. |

**Integridad:** Bloquear componentes y kit. No consumir reserva ajena. Entrada del kit = suma valores consumidos + coste adicional. Reservas de componentes pasan a terminado en la misma transacción.

#### assembly_components

Consumo real y coste de cada componente.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| assembly_run_id | uuid | ! | assembly_runs | Montaje. |
| bom_item_id | uuid | ! | bom_items | Componente esperado. |
| quantity | integer | ! | - | Unidades consumidas >0. |
| unit_cost_snapshot | numeric(18,6) | ! | - | Coste medio aplicado. |
| inventory_entry_id | uuid | ! | inventory_entries | Salida exacta. |

**Integridad:** UNIQUE(assembly_run_id,bom_item_id). Cantidad = BOM×conjuntos salvo desviación explícita futura; no sustituciones silenciosas.


### Logística

#### shipments

Paquete físico: uno o varios pedidos del mismo cliente.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | ENV automático único. |
| customer_id | uuid | ! | customers | Destinatario común. |
| purpose | enum:ordinary,return,replacement | ! | - | Distingue expedición ordinaria e incidencia. |
| incident_id | uuid | ? | incidents | Obligatorio para return/replacement. |
| manager | enum:bella,platform,pickup | ! | - | Gestión. |
| intermediary | text | ? | - | Packlink u otro. |
| carrier | text | ? | - | Transportista real. |
| service_name | text | ? | - | Servicio. |
| address_snapshot | jsonb | ? | - | Destino concreto, obligatorio salvo recogida. |
| weight_g | numeric(18,3) | ? | - | Peso >=0. |
| length_mm | numeric(12,2) | ? | - | Dimensión >0 cuando se indica. |
| width_mm | numeric(12,2) | ? | - | Dimensión >0. |
| height_mm | numeric(12,2) | ? | - | Dimensión >0. |
| tracking_code | text | ? | - | Localizador. |
| tracking_url | text | ? | - | URL https válida. |
| status | enum:draft,label_purchased,dispatched,delivered,exception,returned,cancelled | ! | - | Etiqueta no equivale a expedición. |
| label_purchased_at | timestamptz | ? | - | Compra etiqueta. |
| dispatched_at | timestamptz | ? | - | Entrega al transportista. |
| delivered_at | timestamptz | ? | - | Recepción cliente. |
| dispatch_operation_id | uuid | ? | inventory_operations | Salida a tránsito, única. |
| delivery_operation_id | uuid | ? | inventory_operations | Salida de tránsito, única. |

**Integridad:** Un solo paquete ordinario activo por pedido; excepción solo con purpose e incidencia. Los pedidos agrupados deben tener mismo cliente y destino compatible verificado.

#### shipment_orders

Agrupación de pedidos en un paquete.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| shipment_id | uuid | ! | shipments | Paquete. |
| order_id | uuid | ! | orders | Pedido. |
| allocation_basis | numeric(18,6) | ! | - | Base >=0; valor neto productos por defecto. |
| allocation_method | enum:net_sales,manual | ! | - | Método. |
| reason | text | ? | - | Obligatorio si manual. |

**Integridad:** UNIQUE(shipment_id,order_id). Trigger valida cliente y unicidad de paquete ordinary mediante join al propósito. Si todos los productos son gratis, pedir bases manuales positivas.

#### shipment_lines

Contenido físico exacto del paquete.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| shipment_order_id | uuid | ! | shipment_orders | Vínculo del pedido. |
| order_line_id | uuid | ! | order_lines | Línea del mismo pedido. |
| quantity | integer | ! | - | Unidades >0. |
| replacement_line_id | uuid | ? | replacement_lines | Solo reposición. |
| return_line_id | uuid | ? | return_lines | Solo devolución. |

**Integridad:** UNIQUE(shipment_order_id,order_line_id,replacement_line_id,return_line_id) con NULLS NOT DISTINCT. Ordinary contiene todas las unidades del pedido, sin división habitual. No confundir kit con piezas de fabricación.

#### shipment_events

Historial manual de seguimiento.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| shipment_id | uuid | ! | shipments | Paquete. |
| event_type | text | ! | - | Etiqueta, recogida, tránsito, incidencia, entrega. |
| occurred_at | timestamptz | ! | - | Fecha de evento. |
| notes | text | ? | - | Detalle. |

**Integridad:** El registro de texto no mueve stock: solo comandos de expedición/entrega. Integraciones de seguimiento fuera de v1.

#### shipment_cost_allocations

Reparto definitivo de cada coste común.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| cost_event_id | uuid | ! | cost_events | Cargo de envío/embalaje asociado al paquete. |
| shipment_order_id | uuid | ! | shipment_orders | Pedido destinatario. |
| amount | numeric(18,2) | ! | - | Parte monetaria >=0. |
| basis_snapshot | numeric(18,6) | ! | - | Base aplicada. |
| revision | integer | ! | - | Versión >0. |
| active | boolean | ! | - | Versión vigente. |

**Integridad:** UNIQUE(cost_event_id,shipment_order_id,revision). Una versión activa por pareja. Suma del reparto activo = cargo. Redondeo por mayor resto; empates por código de pedido.


### Compras

#### purchases

Documento de compra o grupo de gastos.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | COM automático único; distinto de composición BOM. |
| supplier_id | uuid | ? | suppliers | Vendedor. |
| channel_id | uuid | ? | channels | Canal de compra. |
| purchased_on | date | ! | - | Fecha de compra. |
| external_ref | text | ? | - | Justificante externo. |
| status | enum:draft,posted,cancelled | ! | - | Confirmación. |
| purpose_note | text | ? | - | Motivo, incluida actividad de cuenta. |
| notes | text | ? | - | Observaciones. |

**Integridad:** El motivo de comprar no determina destino económico. No afirmar que una compra evita restricciones de una plataforma. No genera un pago automáticamente.

#### purchase_lines

Artículo/cargo y destino económico real.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| purchase_id | uuid | ! | purchases | Documento. |
| position | integer | ! | - | Orden. |
| description | text | ! | - | Artículo o cargo. |
| destination | enum:workshop,resale,account_activity,personal | ! | - | Destino real. |
| line_kind | enum:material,stock,asset,expense,personal | ! | - | Tratamiento. |
| variant_id | uuid | ? | product_variants | SKU de reventa/stock. |
| material_id | uuid | ? | materials | Filamento. |
| quantity | numeric(18,3) | ! | - | Cantidad >0. |
| unit | enum:unit,kg,service | ! | - | Unidad. |
| base_amount | numeric(18,2) | ! | - | Importe >=0. |
| received_on | date | ? | - | Recepción. |
| inventory_operation_id | uuid | ? | inventory_operations | Entrada de stock una sola vez. |
| quality | enum:estimated,verified | ! | - | Precio de compra documentado o estimado. |

**Integridad:** UNIQUE(purchase_id,position). material exige material_id y kg; stock exige variant_id y cantidad entera; personal excluye valoración de taller. Recepción de filamento no obliga a gestionar bobinas.

#### cost_events

Hecho económico de coste independiente de su pago.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | GAS automático único. |
| purchase_line_id | uuid | ? | purchase_lines | Una línea genera como máximo un coste base. |
| kind | enum:material,stock,asset,packaging,shipping,commission,overhead,maintenance,electricity,failure,other,personal | ! | - | Naturaleza. |
| recognition_treatment | enum:inventory,asset,selling,overhead,technical_reconciliation,personal | ! | - | Evita doble imputación. |
| occurred_on | date | ! | - | Fecha económica. |
| amount | numeric(18,6) | ? | - | Importe >=0; desconocido=null. Facturas/portes monetarios a 2 decimales; fallos técnicos pueden usar 6. |
| requires_payment | boolean | ! | - | False para costes técnicos imputados (p. ej. fallo); impide inventar un pago. |
| quality | enum:unknown,estimated,verified | ! | - | Fiabilidad. |
| shipment_id | uuid | ? | shipments | Cargo común de paquete. |
| status | enum:draft,posted,reversed | ! | - | Estado. |
| reversal_of_id | uuid | ? | cost_events | Reversión única. |
| adjusts_cost_event_id | uuid | ? | cost_events | Cargo original para suplemento o compensación parcial. |
| direction | smallint | ! | - | +1 cargo; -1 abono/compensación. Importe absoluto en amount. |
| reason | text | ? | - | Descripción y ajustes. |

**Integridad:** UNIQUE purchase_line_id no null; UNIQUE reversal_of_id no null. Posted exige importe conocido (aunque estimado). Coste provisional debe identificarse; ajuste posterior por diferencia, no duplicación.

#### cost_allocations

Atribución directa o capitalización de un coste.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| cost_event_id | uuid | ! | cost_events | Coste. |
| order_line_id | uuid | ? | order_lines | Coste directo a una línea. |
| purchase_line_id | uuid | ? | purchase_lines | Cargo capitalizado en coste de adquisición. |
| workshop_scope | boolean | ! | - | Gasto del taller sin producto. |
| amount | numeric(18,6) | ! | - | Importe >=0; misma precisión que coste técnico de origen. |
| reason | text | ? | - | Criterio. |

**Integridad:** Exactamente un destino: línea, compra o workshop_scope=true. Si cost_event.shipment_id no null, usar shipment_cost_allocations y prohibir estas filas. Suma al cerrar = importe, sin doble reparto.


### Tesorería

#### money_accounts

Banco, efectivo y saldos de plataformas.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | CTA automático único. |
| name | text | ! | - | Nombre. |
| kind | enum:bank,cash,platform | ! | - | Tipo. |
| channel_id | uuid | ? | channels | Plataforma si aplica. |
| availability | enum:available,restricted | ! | - | Saldo utilizable o retenido. |
| currency | char(3) | ! | - | EUR en v1. |
| active | boolean | ! | - | Cuenta activa. |

**Integridad:** Saldo se deriva de money_legs. Apertura se registra como evento, no como campo que se suma dos veces. Bizum utiliza la cuenta bancaria.

#### money_events

Cobro/pago/transferencia o corrección.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | DIN automático único. |
| kind | enum:receipt,payment,refund,supplier_refund,transfer,contribution,withdrawal,opening,reversal | ! | - | Tipo de flujo. |
| occurred_at | timestamptz | ! | - | Fecha efectiva. |
| status | enum:draft,posted | ! | - | Solo posted cuenta en saldo. |
| external_ref | text | ? | - | Referencia de extracto/plataforma. |
| reversal_of_id | uuid | ? | money_events | Corrección mediante reversión única. |
| reason | text | ? | - | Motivo obligatorio en opening/reversal. |
| import_batch_id | uuid | ? | import_batches | Origen histórico. |

**Integridad:** UNIQUE code y reversal_of_id no null. No crear ingresos al transferir. Fechas de cobro independientes de entrega. Es control interno, no libro contable fiscal.

#### money_legs

Efectos de un evento sobre cuentas.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| money_event_id | uuid | ! | money_events | Evento. |
| account_id | uuid | ! | money_accounts | Cuenta. |
| amount_delta | numeric(18,2) | ! | - | Entrada positiva; salida negativa; !=0. |

**Integridad:** UNIQUE(money_event_id,account_id). Receipt/contribution/supplier_refund: una pata positiva; payment/refund/withdrawal: una negativa; transfer: dos cuentas distintas, suma cero; opening/reversal según contrato documentado.

#### payment_applications

Aplicación de dinero a pedidos, gastos o reembolsos.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| money_event_id | uuid | ! | money_events | Evento de cobro/pago. |
| order_id | uuid | ? | orders | Cobro de cliente. |
| cost_event_id | uuid | ? | cost_events | Pago de gasto. |
| refund_id | uuid | ? | refunds | Devolución al cliente. |
| amount | numeric(18,2) | ! | - | Importe positivo aplicado. |

**Integridad:** CHECK num_nonnulls(order_id,cost_event_id,refund_id)=1. Suma aplicaciones <=valor absoluto del flujo externo. Transferencias/aportaciones/retiradas no admiten aplicaciones. Un anticipo sí se aplica a pedido.

#### account_reconciliations

Contraste de saldo real con libro de movimientos.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| account_id | uuid | ! | money_accounts | Cuenta. |
| as_of | timestamptz | ! | - | Corte exacto. |
| observed_balance | numeric(18,2) | ! | - | Saldo leído. |
| calculated_snapshot | numeric(18,2) | ! | - | Saldo calculado al conciliar. |
| status | enum:open,reconciled | ! | - | Reconciled exige diferencia cero o ajuste enlazado. |
| adjustment_event_id | uuid | ? | money_events | Ajuste explícito, si existe. |
| notes | text | ? | - | Justificación. |

**Integridad:** UNIQUE(account_id,as_of). No sustituir el saldo del ledger por el observado; investigar o registrar corrección auditada.


### Incidencias

#### incidents

Reclamación que agrupa devolución, reembolso o reposición.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| code | text | ! | - | INC automático único. |
| order_id | uuid | ! | orders | Venta original. |
| kind | enum:return,damage,refund,replacement,cancellation,other | ! | - | Motivo. |
| status | enum:open,investigating,resolved,cancelled | ! | - | Flujo. |
| opened_at | timestamptz | ! | - | Apertura. |
| resolved_at | timestamptz | ? | - | Cierre. |
| description | text | ! | - | Hechos. |

**Integridad:** Incidencia no modifica por sí sola precio, dinero ni stock. Cada efecto tiene entidad y comando propio.

#### refunds

Importe acordado a devolver, distinto del pago.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| incident_id | uuid | ! | incidents | Incidencia. |
| status | enum:draft,approved,cancelled | ! | - | Approved genera ajuste económico. |
| approved_at | timestamptz | ? | - | Fecha del ajuste. |
| reason | text | ! | - | Motivo. |
| recognition_event_id | uuid | ? | recognition_events | Ajuste financiero único. |

**Integridad:** Total = suma líneas. Acumulado aprobado no supera importe disponible del pedido; sobrecobros se tratan como devolución de anticipo, sin nueva pérdida de ventas.

#### refund_lines

Reparto del reembolso por producto y transporte.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| refund_id | uuid | ! | refunds | Cabecera. |
| order_line_id | uuid | ! | order_lines | Línea del pedido de la incidencia. |
| product_amount | numeric(18,2) | ! | - | Reembolso de producto >=0. |
| shipping_amount | numeric(18,2) | ! | - | Parte de transporte >=0. |
| advance_amount | numeric(18,2) | ! | - | Anticipo/sobrecobro a devolver sin anular ingreso aún no reconocido. |
| returned_units | integer | ! | - | Unidades comerciales afectadas >=0; no implica entrada física. |

**Integridad:** UNIQUE(refund_id,order_line_id). Al menos un importe positivo o unidades afectadas justificadas. No superar importes/unidades pendientes de devolver por concepto.

#### return_lines

Recepción y revisión física del artículo devuelto.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| incident_id | uuid | ! | incidents | Incidencia. |
| order_line_id | uuid | ! | order_lines | Artículo original. |
| quantity | integer | ! | - | Unidades >0. |
| status | enum:expected,received,restocked,scrapped | ! | - | Solo restocked recupera stock vendible. |
| received_at | timestamptz | ? | - | Entrada en cuarentena. |
| inspected_at | timestamptz | ? | - | Revisión. |
| original_unit_cost | numeric(18,6) | ? | - | Coste de salida original, no tarifa actual. |
| valuation_quality | enum:unknown,estimated,verified | ! | - | Origen de la valoración recuperable. |
| intake_operation_id | uuid | ? | inventory_operations | Entrada cuarentena, única. |
| release_operation_id | uuid | ? | inventory_operations | Reingreso vendible o baja, único. |
| recovery_event_id | uuid | ? | recognition_events | Recuperación económica única. |
| condition_note | text | ? | - | Obligatorio al revisar. |

**Integridad:** Suma devuelta <=unidades expedidas no devueltas. Cuarentena a valor cero hasta revisión; coste recuperable se conserva en original_unit_cost. Reingreso recupera ese coste una sola vez.

#### replacement_lines

Reposición sin crear una segunda venta.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| incident_id | uuid | ! | incidents | Incidencia. |
| original_order_line_id | uuid | ! | order_lines | Venta original. |
| variant_id | uuid | ! | product_variants | SKU a reponer, puede variar con motivo. |
| quantity | integer | ! | - | Unidades >0. |
| status | enum:planned,reserved,dispatched,delivered,cancelled | ! | - | Cumplimiento. |
| reason | text | ! | - | Justificación del reemplazo. |
| recognition_event_id | uuid | ? | recognition_events | Coste adicional reconocido, no ingreso. |

**Integridad:** La reserva para reposición se registra mediante demanda específica descrita en contrato; ver replacement_reservations. Envío con purpose=replacement e incidencia obligatorios.

#### replacement_reservations

Reserva específica de stock para reposiciones.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| replacement_line_id | uuid | ! | replacement_lines | Demanda. |
| variant_id | uuid | ! | product_variants | SKU final o componente. |
| location_id | uuid | ! | stock_locations | Vendible. |
| bom_item_id | uuid | ? | bom_items | Si es componente. |
| quantity | integer | ! | - | Unidades >0. |
| status | enum:active,consumed,released | ! | - | Reserva. |

**Integridad:** Cuenta junto a reservations al calcular disponible. Mismo algoritmo y bloqueos. Una reposición no reutiliza la cantidad vendida como nueva venta.


### Informes

#### recognition_events

Hecho económico del resultado interno por fecha.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| kind | enum:delivery,refund,cost_adjustment,cost_recovery,overhead,failure,replacement,reversal | ! | - | Tipo. |
| effective_on | date | ! | - | Fecha de reconocimiento en Europe/Madrid. |
| order_id | uuid | ? | orders | Pedido afectado. |
| cost_event_id | uuid | ? | cost_events | Coste de origen. |
| reversal_of_id | uuid | ? | recognition_events | Reversión única. |
| reason | text | ? | - | Motivo de ajuste. |
| formula_version | text | ! | - | Método utilizado. |

**Integridad:** Solo append. Efecto de entrega único por pedido; demás fuentes únicas mediante sus FK inversas. No se genera al cobrar ni confirmar.

#### recognition_lines

Hechos normalizados para informes y rankings.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| recognition_event_id | uuid | ! | recognition_events | Evento. |
| order_line_id | uuid | ? | order_lines | Línea, si atribuible. |
| variant_id | uuid | ? | product_variants | SKU histórico. |
| category_id | uuid | ? | categories | Categoría de la venta. |
| channel_id | uuid | ? | channels | Canal. |
| customer_id | uuid | ? | customers | Cliente. |
| metric | enum:product_revenue,shipping_revenue,cogs,selling_cost,product_refund,shipping_refund,cost_recovery,overhead,failure,replacement_cost | ! | - | Componente del resultado. |
| signed_amount | numeric(18,2) | ! | - | Ingresos/recuperación positivos; costes/reembolsos negativos; reversión invierte signo. |
| units_delta | integer | ! | - | Solo producto vendido/devuelto; resto cero. |
| quality | enum:estimated,verified | ! | - | Calidad del importe conocido. |
| source_cost_allocation_id | uuid | ? | cost_allocations | Trazabilidad de coste directo. |
| source_shipment_allocation_id | uuid | ? | shipment_cost_allocations | Trazabilidad de coste compartido. |

**Integridad:** No unir tablas 1:N directamente sobre ventas al informar. Unidades comerciales en product_revenue/product_refund; componentes y kits no duplican unidades. Pendientes desconocidos se consultan aparte.

#### period_closures

Cierre interno mensual para evitar reescritura silenciosa.

| Campo | Tipo | Null | FK | Significado |
| --- | --- | --- | --- | --- |
| month_start | date | ! | - | Primer día del mes. |
| status | enum:closed,reopened | ! | - | Estado. |
| closed_at | timestamptz | ! | - | Cierre. |
| closed_by | uuid | ! | users | Responsable. |
| reason | text | ! | - | Cierre o reapertura. |
| summary_snapshot | jsonb | ! | - | Totales y conciliación del periodo. |

**Integridad:** UNIQUE month_start. Trigger impide insertar/alterar hechos efectivos en mes cerrado salvo reapertura autorizada. Ajustes actuales conservan referencia al pedido antiguo.

## Diagramas por dominio

### Comercial y catálogo

```mermaid
flowchart TD
  customers["Clientes"]
  quotes["Presupuestos"]
  quote_revisions["Versiones"]
  quote_lines["Líneas propuestas"]
  orders["Pedidos"]
  order_lines["Líneas de pedido"]
  products["Diseños"]
  product_variants["SKU / variantes"]
  customers -->|"1:N"| quotes
  quotes -->|"1:N"| quote_revisions
  quote_revisions -->|"1:N"| quote_lines
  quote_revisions -->|"1:0..1"| orders
  customers -->|"1:N"| orders
  orders -->|"1:N"| order_lines
  products -->|"1:N"| product_variants
  product_variants -->|"1:N"| quote_lines
  product_variants -->|"1:N"| order_lines
```

### Producción e inventario

```mermaid
flowchart TD
  production_plates["Placas"]
  plate_materials["Material consumido"]
  production_outputs["Piezas válidas / fallidas"]
  inventory_operations["Operación de stock"]
  inventory_entries["Entradas / salidas"]
  inventory_balances["Balance reconstruible"]
  reservations["Reservas de pedidos"]
  assembly_runs["Montajes"]
  bom_versions["BOM versionada"]
  production_plates -->|"1:N"| plate_materials
  production_plates -->|"1:N"| production_outputs
  production_outputs -->|"0..1"| inventory_operations
  assembly_runs -->|"1:1"| inventory_operations
  bom_versions -->|"1:N"| assembly_runs
  inventory_operations -->|"1:N"| inventory_entries
  inventory_entries -->|"proyección"| inventory_balances
  inventory_balances -->|"límite conjunto"| reservations
```

### Transporte, costes y dinero

```mermaid
flowchart TD
  orders["Pedidos"]
  shipments["Paquetes"]
  shipment_orders["Pedidos del paquete"]
  cost_events["Costes / abonos"]
  shipment_cost_allocations["Reparto de porte"]
  money_events["Movimientos de dinero"]
  money_legs["Patas por cuenta"]
  payment_applications["Aplicaciones"]
  recognition_lines["Hechos de resultado"]
  orders -->|"1:N"| shipment_orders
  shipments -->|"1:N"| shipment_orders
  shipments -->|"1:N"| cost_events
  cost_events -->|"1:N"| shipment_cost_allocations
  shipment_orders -->|"1:N"| shipment_cost_allocations
  money_events -->|"1:N"| money_legs
  money_events -->|"1:N"| payment_applications
  cost_events -->|"1:N"| payment_applications
  orders -->|"1:N"| payment_applications
  shipment_cost_allocations -->|"traza"| recognition_lines
```
