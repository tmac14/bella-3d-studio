# Matriz complementaria 01 — Trazabilidad G0

Fecha: 20 diciembre 2026. Fase G0, documentación. No hay SQL, Docker de aplicación, API ni frontend.

Esta matriz **no sustituye** `docs/spec/matriz_trazabilidad.csv`. Conserva los vínculos originales y anota límites, huecos y casos nuevos. Ninguna prueba de software está ejecutada.

## Criterio de cobertura

| Estado | Significado en G0 |
| --- | --- |
| Especificada | El requisito o la prueba existen en la v3. |
| Parcial | El vínculo original existe, pero no cubre todo el requisito o falta una prueba en el CSV. |
| Propuesta | El dictamen añade criterio, prueba o cambio de contrato. No está implementado. |
| Ejecutada | Hay evidencia de software sobre PostgreSQL real. **Ninguna fila tiene este estado.** |

Los recálculos decimales de T07–T08 y T10–T12 del dictamen son aritmética independiente, no resultados del software.

Hueco del CSV original: contiene 19 requisitos y **27 pruebas distintas**. Falta **T11**. El capítulo 20 de la especificación sí define T11.

## R-01 a R-19

| ID | Descripción original | Pruebas del CSV | Cobertura G0 | Límite o complemento |
| --- | --- | --- | --- | --- |
| R-01 | IDs automáticos y permanentes | T01 | Especificada. No ejecutada. | B11 cierra prefijos y formato para documentar. El generador no existe. |
| R-02 | Clientes y alias | T02 | Parcial. No ejecutada. | T02 verifica precios e histórico, no la fusión de clientes. M3: `merged_into_id` opcional aceptado como criterio de diseño; implementación pendiente antes de CRM. |
| R-03 | Productos, variantes y categorías | T02, T05 | Parcial. No ejecutada. | T02 y T05 no cubren el alta de catálogo. X09 es la prueba futura de alta de producto, variantes, SKU automático, categoría, archivado y conservación de referencias históricas. |
| R-04 | Componentes y montaje | T05, T06 | Especificada. No ejecutada. | X06 añade reversión de consumo. X07 añade sucesión de BOM publicada y debe cerrarse antes de BOM en DB-1. |
| R-05 | Presupuestos versionados | T03 | Especificada. No ejecutada. | X01 exige congelar composición y nombre de categoría al publicar. |
| R-06 | Precio pactado e histórico | T02, T10, T12 | Parcial. No ejecutada. | El CSV omite T11. G0 vincula R-06 con T11. T11 sigue sin ejecutarse. X07 debe cerrarse antes de precios y tarifas en DB-1. |
| R-07 | Producción y fallos | T07, T08, T09 | Especificada. No ejecutada. | B7 añade `measurement_note`. B4 queda resuelta en ADR-002: la placa entra stock una vez y solo propone asignación. |
| R-08 | Stock y reservas concurrentes | T04, T05, T23 | Especificada. No ejecutada. | B10 corrige el tope de reservas de kit y componente. I05 exige suma conjunta. ADR-002: la confirmación de la propuesta revalida disponible y no desplaza reservas ajenas. |
| R-09 | Transporte propio/plataforma | T13, T21 | Parcial. No ejecutada. | El CSV omite T11. G0 vincula R-09 con T11 porque el precio completo incluye porte. T11 no sustituye T13 ni T21. |
| R-10 | Reparto de porte y compensación | T13, T22 | Especificada. No ejecutada. | M7 (tope de abonos) sigue propuesta. X02 exige no mezclar valores de tránsito. |
| R-11 | Banco, efectivo y saldos de plataforma | T14, T24 | Especificada. No ejecutada. | X08 exige bloquear también la obligación pagada. |
| R-12 | Cobros parciales y anticipos | T15, T16 | Especificada. No ejecutada. | X04: `refund_lines.order_line_id` obligatorio choca con un anticipo o transporte puro. |
| R-13 | Compras variadas y reventa | T19 | Especificada. No ejecutada. | B14 sigue parcialmente cerrado. |
| R-14 | Devolución y reposición | T17, T18 | Especificada. No ejecutada. | B10 y X03 condicionan reservas y entregas parciales. |
| R-15 | Resultados por fecha y dimensión | T15, T17, T25 | Especificada. No ejecutada. | B8 cierra la política de fechas. B9 corrige unicidad de entrega y repartos. |
| R-16 | Coste desconocido y cierre | T20 | Especificada. No ejecutada. | B6 cierra grano y estados para documentar. X05 condiciona la calidad del coste. |
| R-17 | Carga desde el inicio | T26 | Especificada. No ejecutada. | B1 elige `source_key`. El diccionario v3 aún no tiene esa columna. |
| R-18 | Trazabilidad y acceso | T27 | Parcial. No ejecutada. | T27 no cubre por sí solo la autorización de adjuntos. M5 pospone padres nuevos. |
| R-19 | Docker y continuidad | T28 | Especificada. No ejecutada. | DB-0 aún no está autorizado. T28 no se marca por pruebas de infraestructura futuras. |

## T01 a T28

Ninguna prueba está ejecutada. El estado de software de todas es **no ejecutada**.

| ID | En CSV v3 | Qué acredita el texto v3 | Estado G0 | Nota |
| --- | --- | --- | --- | --- |
| T01 | Sí | UUID y códigos distintos; anular no reutiliza. | Especificada. No ejecutada. | B11 documenta formato; no hay generador. |
| T02 | Sí | Precio histórico 10 € frente a tarifa 12 €. | Especificada. No ejecutada. | No acredita fusión de clientes (R-02). |
| T03 | Sí | Una aceptación, un pedido; sin reserva duplicada. | Especificada. No ejecutada. | X01 añade aceptación concurrente de revisiones distintas. |
| T04 | Sí | Dos reservas sobre una unidad; disponible nunca −1. | Especificada. No ejecutada. | Requiere dos conexiones. |
| T05 | Sí | Kits que comparten holder; no presentar 2 kits. | Especificada. No ejecutada. | B10 precisa reserva de terminado y de componente. El holder es ejemplo; la regla de ADR-002 es genérica. |
| T06 | Sí | Montaje conserva valor; el kit no duplica componentes. | Especificada. No ejecutada. | ADR-002 conserva la transformación de reservas al montar. |
| T07 | Sí | Coste de placa 3,286464 €. | Especificada. No ejecutada. | 0,12 kW es dato de prueba, no semilla real. El dictamen recalculó la aritmética. |
| T08 | Sí | Dos válidas a 1,643232 €; cero válidas no entran stock. | Especificada. No ejecutada. | Recálculo aritmético del dictamen, no software. ADR-002: entrar stock no crea reservas. |
| T09 | Sí | Modo total y desglose excluyentes. | Especificada. No ejecutada. | |
| T10 | Sí | PVP sugeridos 9,09 / 10,00 / 11,11 / 12,50 € para coste 5 € y márgenes 45/50/55/60 %. | Especificada. No ejecutada. | Recálculo aritmético del dictamen, no software. |
| T11 | **No** | Fabricación 3,286464 €, embalaje 1 €, porte 5 €, S=4 €, m=45 % → 12,88 €. | Especificada en el capítulo 20. Ausente del CSV. No ejecutada. | G0 la vincula a R-06 y R-09. Valor previo al redondeo según dictamen: 12,88448 €. |
| T12 | Sí | P=12,50 €; comisión 1,25 €; beneficio 6,25 €. | Especificada. No ejecutada. | Recálculo aritmético del dictamen, no software. |
| T13 | Sí | Porte 8 € → 3,20 / 4,80; mayor resto; post idempotente. | Especificada. No ejecutada. | |
| T14 | Sí | Cobro 20, comisión 2, transferencia 18; venta 20. | Especificada. No ejecutada. | |
| T15 | Sí | Cartera y caja en diciembre; venta y COGS en enero. | Especificada. No ejecutada. | |
| T16 | Sí | Anticipo cancelado: ventas 0; saldo a favor; reembolso no crea venta negativa. | Especificada. No ejecutada. | X04 condiciona la línea de reembolso. |
| T17 | Sí | Reembolso en mes siguiente; cuarentena no recupera coste; restock sí. | Especificada. No ejecutada. | |
| T18 | Sí | Reposición: coste adicional; ingreso 0; unidades vendidas 0. | Especificada. No ejecutada. | |
| T19 | Sí | Compra 22 y consumo 2,20 no se suman como 24,20. | Especificada. No ejecutada. | |
| T20 | Sí | Coste desconocido: provisional; no cerrar ni mostrar beneficio definitivo. | Especificada. No ejecutada. | |
| T21 | Sí | Porte cobrado por Vinted: ingreso propio 0. | Especificada. No ejecutada. | |
| T22 | Sí | Abono 2 € sobre porte 8 €: neto 6; no es venta. | Especificada. No ejecutada. | |
| T23 | Sí | Doble dispatch y doble refund: un solo efecto. | Especificada. No ejecutada. | La clave HTTP no basta. |
| T24 | Sí | Fallo a mitad de transferencia o kit: rollback íntegro. | Especificada. No ejecutada. | |
| T25 | Sí | Ajuste en mes cerrado: rechazo; reapertura owner con motivo. | Especificada. No ejecutada. | B8 amplía las fechas controladas. |
| T26 | Sí | Misma `external_key` no duplica; apertura más movimientos bloquea. | Especificada. No ejecutada. | B1 y M4 condicionan la identidad y el modo. |
| T27 | Sí | `app_runtime` no borra venta, no edita hecho posteado ni escribe saldo. | Especificada. No ejecutada. | No cubre autorización de adjuntos (R-18). Las pruebas futuras de DB-0 no completan T27. |
| T28 | Sí | Backup y restore: mismos saldos, stock, totales y hash de archivos. | Especificada. No ejecutada. | Las pruebas futuras de DB-0 no completan T28. |

## X01 a X09

X01–X08 proceden del dictamen 01 y conservan ese origen. X09 se añade en la corrección de auditoría G0 para cubrir el alta de catálogo de R-03. Ninguno está ejecutado. No se modifican los originales de `docs/spec/` para simular que ya estaban contemplados. Cada caso se cierra antes del dominio afectado.

| ID | Relación con v3 | Cambio o riesgo documentado | Prueba mínima propuesta | Estado |
| --- | --- | --- | --- | --- |
| X01 | Cap. 5–6, I04, R-05, T02, T03 | `quote_lines` guarda `category_id` y no conserva versión de composición ni nombre de categoría. `order_lines` sí tiene `category_name_snapshot` y `bom_version_id`. Congelar ambos al publicar, junto al escenario guardado. La revisión aceptada debe ser de ese presupuesto y solo una revisión del mismo presupuesto puede convertirse. | Publicar A, cambiar categoría, tarifa y composición a B y aceptar A. El pedido conserva A. Aceptar revisiones distintas en dos sesiones produce un solo pedido. | Propuesta. No ejecutada. |
| X02 | Cap. 7 y 10, D03, R-10 | El valor en tránsito pertenece a la expedición y a la línea. No mezclarlo con el coste medio de otros bultos. | Dos pedidos del mismo SKU salen a 2 € y 5 €. Entregar en orden inverso conserva 5 € y 2 €. Una devolución del segundo recupera exactamente 5 €. | Propuesta. No ejecutada. |
| X03 | Cap. 10–13, A04, I16 | Un evento de entrega por pedido no permite por sí solo dos entregas parciales del mismo pedido. A04 prohíbe dividir un pedido de forma ordinaria. La entrega parcial excepcional ya exige incidencia. | Paquete con dos pedidos. Una incidencia deja el segundo pendiente. El primero se contabiliza una vez. No reconocer unidades ni ingresos del pendiente. | Propuesta. No ejecutada. **Pendiente:** si se requiere fraccionar una línea, decidir la unidad de reconocimiento antes de DB-2. |
| X04 | Cap. 11–12, R-12, T16 | `refund_lines.order_line_id` es obligatorio y UNIQUE con `refund_id`. Eso fuerza a imputar un anticipo o un transporte puro a un producto. | Reembolsar anticipo de 10 € en pedido de tres SKU. No reducir ventas de ningún SKU. Dos pagos concurrentes contra el mismo reembolso no pueden superar lo aprobado. | Propuesta. No ejecutada. La línea opcional no está aprobada como cambio aplicado al diccionario v3. |
| X05 | Cap. 7, 12 y 13, D03 | El saldo guarda cantidades desconocidas y no distingue cuánto valor sigue estimado. | Mezclar inventario estimado y verificado no puede generar una salida íntegramente verificada sin evidencia. Un ajuste posterior es trazable y no reescribe ventas. | Propuesta. No ejecutada. Definir propagación antes de cerrar. |
| X06 | Cap. 8 y 14, I06 | Una FK de salida a operación no garantiza exclusividad. Un saldo positivo de un SKU no prueba que siga disponible el lote original. | Fabricar, expedir, reponer con otra placa e intentar anular la primera. Bloquear reversión sin trazabilidad suficiente y usar ajuste documentado. | Propuesta. No ejecutada. |
| X07 | Cap. 4–5, I03 | Unicidad de versiones abiertas y transición al sucesor sin reescribir históricos. Debe resolverse antes de implementar precios, tarifas y BOM en DB-1. | Dos intervalos contiguos son válidos. Dos precios generales solapados fallan incluso con canal NULL. Un sucesor no modifica cantidades de la composición publicada anterior. | Propuesta. No ejecutada. |
| X08 | Cap. 11, I10, I16, R-11 | El límite por evento de dinero no impide pagar dos veces la misma obligación. | Dos sesiones intentan pagar 8 € cada una contra un coste de 8 €. Solo una aplicación efectiva. Permitir sobrecobro de cliente como saldo a favor, no como ventas. | Propuesta. No ejecutada. |
| X09 | Cap. 05, R-03, R-01 | Alta de catálogo no cubierta por T02 ni T05. Origen: corrección de auditoría G0, no el dictamen 01. | Alta de producto y variantes; SKU automático, único y permanente; categoría principal; archivado que deja de proponer el artículo en altas; las referencias históricas y snapshots siguen consultables. | Propuesta. No ejecutada. Antes del catálogo en DB-1. |

## B4 — Reserva semiautomática

Decisión de negocio aprobada por el propietario. Detalle en `docs/decisions/ADR-002-semi-automatic-reservations.md`. Estado: **resuelta en documentación**. No ejecutada. No implementada.

| Relación | Qué queda cubierto | Qué sigue sin ejecutarse |
| --- | --- | --- |
| Cap. 07–08, R-07, R-08, T04, T05, T06, T08 | Post de producción: una sola entrada de válidas. Propuesta de asignación por prioridad, sin reservas hasta confirmar. El usuario modifica, confirma, aplaza o descarta. Sobrante libre. Confirmación transaccional, idempotente, con revalidación y sin desplazar reservas activas ajenas. Reserva al confirmar pedido y transformación al montar se mantienen. | No hay prueba de software. El CSV v3 no nombra este flujo. |
| Genericidad | Aplica a cualquier SKU, componente, terminado o BOM. | Prohibida la lógica por nombre de producto, categoría, personaje o modelo. |
| Contrato v3 | `docs/spec/` no se reescribe. | Nombre REST, persistencia de la propuesta y diferencia operativa entre aplazar y descartar no están fijados; no se inventan en G0. |

Prueba mínima propuesta, no ejecutada: postear una placa con válidas; comprobar una sola entrada de stock y ninguna reserva nueva; confirmar la propuesta y ver reservas solo del libre; repetir la confirmación sin duplicar; con otra sesión que reserve el mismo libre, la confirmación revalida y no desplaza esa reserva; aplazar o descartar deja el stock libre; el mismo flujo vale para un SKU simple y para un componente de kit, sin ramas por nombre de producto.

## Desviaciones de contrato registradas y no aplicadas

Estas diferencias respecto de `docs/spec/` quedan anotadas. G0 no altera el diccionario, el CSV ni el Markdown v3.

- B1: `source_key` y unicidad por origen, frente a `UNIQUE(entity_type, external_key)` del diccionario.
- B4: reserva semiautomática aprobada en ADR-002; el capítulo 15 no nombra esos comandos.
- B7: `measurement_note` en placas, ausente hoy.
- B10: `bom_version_id` y fecha de aprobación en `replacement_lines`, ausentes hoy.
- B11: prefijos SKU, SIM y LOT, no escritos en v3.
- B12: `NO ACTION` en todo el DDL inicial; `CASCADE` solo con cambio documentado.
- X01–X09: cada caso se cierra antes del dominio afectado. X07 y X09, antes de DB-1. No se aplazan en bloque a DB-2.

## Contradicciones o huecos no resueltos

No se inventa solución para estos puntos:

1. **T11 ausente del CSV.** El capítulo 20 la define. El CSV no. G0 solo añade el vínculo en esta matriz complementaria.
2. **R-02 y T02.** El CSV asocia clientes y alias a una prueba de precios. El dictamen pide conservar el vínculo y anotar el límite. M3 acepta `merged_into_id` como criterio de diseño; la fusión sigue sin prueba ejecutada y la implementación queda pendiente antes de CRM.
3. **R-18 y T27.** T27 no demuestra autorización de descarga de adjuntos.
4. **X03.** Sigue sin decidirse la unidad de reconocimiento si una línea debe fraccionarse. A04 y el capítulo 10 cubren el caso ordinario y la excepción por incidencia, no ese fraccionamiento.
5. **X04.** El capítulo 12 separa anticipo, producto y transporte; el diccionario exige `order_line_id`. El dictamen propone línea opcional. Hasta aceptarlo, no se reescribe v3 ni se elige un SKU arbitrario.
6. **B14.** `account_activity` como motivo coexistente con el destino real sigue en propuesta al propietario.
7. **B13.** Gestores por defecto de WhatsApp, web y presencial son propuesta pendiente de confirmar antes de sembrar.
8. **B4, detalle de contrato.** La regla de negocio está resuelta en ADR-002. Siguen sin fijarse el nombre REST, la persistencia de la propuesta y el efecto distinto de aplazar frente a descartar. No se inventan en G0.

## Verificaciones de esta fase

- Lectura de `docs/reviews/00_spec_review.md`, `docs/reviews/01_dictamen_arquitectura.md`, `docs/spec/matriz_trazabilidad.csv`, capítulos 02, 14, 19, 20 y 21, y contraste puntual de `quote_lines`, `order_lines`, `refund_lines`, `replacement_lines` e `import_rows`.
- No se ejecutó PostgreSQL, Compose de aplicación, T01–T28 ni X01–X09.
- No se modificaron `docs/spec/`, `docs/reviews/00_spec_review.md` ni `docs/reviews/01_dictamen_arquitectura.md`.
- Ampliación G0: B4 registrada como resuelta por decisión del propietario en ADR-002. Sin código ni base de datos.
- Correcciones finales de auditoría G0-01 a G0-05. ADR-002 no se modifica.
