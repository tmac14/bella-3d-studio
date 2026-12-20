# ADR-002 — Reserva semiautomática tras producción

- **Estado:** decisión de negocio aprobada por el propietario. Cierra B4.
- **Fecha:** 20 diciembre 2026.
- **Fase:** G0, documentación. Este ADR no autoriza SQL, Docker, API ni interfaz.
- **Fuentes:** decisión del propietario en la ampliación G0; `docs/reviews/01_dictamen_arquitectura.md` (B4); `docs/spec/especificacion_web_v3.md` capítulos 07 y 08; ADR-001.

El dictamen 01 dejó B4 pendiente de elección entre un comando explícito de cubrir faltantes y una reserva automática al registrar cada placa. El propietario aprueba una tercera regla: reserva semiautomática.

## Decisión

Al registrar una producción, las unidades válidas entran en inventario **una sola vez**. El sistema genera una **propuesta** de asignación a necesidades pendientes según prioridad. La propuesta no crea reservas.

El usuario puede modificar, confirmar, aplazar o descartar la propuesta. El sobrante queda como stock libre.

La confirmación es transaccional, idempotente y revalida disponibilidad y demanda. No desplaza reservas activas de otros pedidos.

La regla es transversal y genérica para cualquier SKU, componente, producto terminado o composición BOM.

## Motivo

El capítulo 08 exige que la placa entre las válidas una sola vez y que la asignación a pedido no cree otra entrada. El dictamen prohibía una segunda entrada de stock y el desplazamiento de reservas activas. Reservar en silencio al postear la placa, o dejar el faltante sin propuesta, no cubre el flujo de taller aprobado.

## Consecuencias

- Postear producción y reservar quedan separados. El post aumenta stock físico vendible; la reserva nace solo si el usuario confirma la propuesta.
- Una propuesta aplazada o descartada no compromete stock. Las unidades siguen disponibles.
- Confirmar relee demanda y disponible después de bloquear. Una necesidad ya cubierta, un stock ya reservado o una demanda cambiada invalidan la asignación propuesta; no se fuerza.
- Las reservas activas de otros pedidos y las de reposición no se reducen ni se reasignan para satisfacer la propuesta.
- Siguen vigentes, sin cambio:
  - al confirmar un pedido, reservar primero terminados del SKU y, para el resto de un kit, componentes libres de la BOM congelada;
  - prioridad de pedidos por `confirmed_at` y después `code`;
  - prioridad de reposición según la regla ya especificada, sin desplazar reservas activas;
  - en el montaje, transformar en el mismo commit las reservas de componente a terminado, sin apropiarse de reservas ajenas.
- Los servilleteros y su holder son ejemplos de negocio. Queda prohibida cualquier lógica específica dependiente de nombres de productos, categorías, personajes o modelos concretos.

## Relación con v3

`docs/spec/` no se modifica. Esta decisión se documenta aparte porque el capítulo 15 no nombra el comando de propuesta ni el de confirmación, y el diccionario no describe una entidad de propuesta.

La asignación orientativa de `production_output_allocations` sigue sin crear una segunda entrada de inventario.

## Qué no cierra este ADR

G0 no inventa el contrato que el propietario no ha fijado. Queda para la fase autorizada de producción e inventario, sin tratarlo como aprobado ahora:

- nombre REST, persistencia y ciclo de vida de la propuesta;
- si la propuesta se guarda o solo se calcula al presentarla;
- efecto exacto de aplazar frente a descartar, más allá de no crear reservas y dejar el sobrante libre.

Hasta esa documentación, no se implementa el flujo.

## Fuera de este ADR

No se reabre A01–A05 ni D01–D05. No se altera la reserva de confirmación ni la transformación de montaje. No se implementa código ni base de datos en G0.
