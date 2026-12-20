# Bella 3D Studio - contrato de implementación web v3

13 diciembre 2026. React + TypeScript, API NestJS + TypeScript, PostgreSQL, Docker en desarrollo.

Leer primero `Bella_3D_Studio_Especificacion_Web_v3.pdf`. La especificación sustituye el diseño basado en Excel.

## Contenido

- PDF: requisitos, reglas de negocio, cálculos, comandos, seguridad, fases, pruebas y diccionario de datos.
- `especificacion_web_v3.md`: contenido editable equivalente, con diccionario.
- `modelo_datos.json`: tablas, campos comunes, tipos, nullabilidad, FK y reglas.
- `modelo_datos.dbml`: estructura para herramientas de diagramado; NO implementa por sí solo todos los constraints y triggers.
- `diagramas/*.mmd`: diagramas de relaciones por dominio.
- `matriz_trazabilidad.csv`: relación requisito / tablas / prueba.
- `compose.db.yml`: entorno inicial SOLO PostgreSQL. No contiene frontend ni API todavía.
- `.env.example` y `.gitignore`: configuración local sin secretos.

## Primera entrega requerida al implementador

Crear migraciones SQL, índices, checks, triggers, procedimientos/comandos transaccionales y vistas; seeds idempotentes; pruebas sobre PostgreSQL real; backup/restore demostrado. Después construir API y React. No considerar completo el trabajo por generar tablas desde DBML.

## Arranque local de la base

1. Copiar `.env.example` a `.env` y definir una contraseña local propia.
2. Ejecutar `docker compose -f compose.db.yml up -d --wait`.
3. Verificar `docker compose -f compose.db.yml exec db pg_isready -U bella_migrator -d bella_dev`.
4. El implementador añade y ejecuta el runner de migraciones, que aún no forma parte de este paquete.
5. Crear un rol de ejecución limitado distinto de bella_migrator antes de conectar la API.

El puerto solo escucha en localhost. PostgreSQL 18 usa el volumen en `/var/lib/postgresql`. Fijar versión menor/digest al iniciar el repositorio reproducible; este ejemplo fija solo la versión mayor. No ejecutar `down -v` como operación habitual: elimina los datos del volumen.

## Estado y validación

Esta entrega es un contrato de diseño, NO una aplicación ni una migración SQL ejecutada. Se validó que las referencias de tablas/campos del modelo existen y que JSON/DBML coinciden. El PDF se revisó visualmente. No había Docker/PostgreSQL disponibles en el entorno de creación; el implementador debe ejecutar todos los casos T01-T28 y documentar los resultados.

Los importes de prueba son ficticios. Los únicos valores iniciales de negocio son los comunicados por el propietario; los costes/precios/saldos/tarifas desconocidos se mantienen pendientes.
