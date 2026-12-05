# SPR-06-05: mantenimiento controlado de dependencias

- Estado: implementada y verificada; los seis PR están integrados en `develop`.
- Fecha: 5 de diciembre de 2026.
- Tipo: mantenimiento del Sprint 6; no añade módulos ni un sprint funcional.
- Destino: integración por PR a `develop`; promoción posterior y separada a `main`.

## 1. Necesidad y alcance

Los PR de Dependabot pendientes se originaron sobre versiones antiguas del
repositorio. Sus comprobaciones históricas no demuestran compatibilidad con el
producto actual. Se autoriza actualizar sus ramas con `develop`, preservar los
cambios funcionales vigentes y entregar las actualizaciones de manera secuencial.

La revisión previa se ejecutó sobre el código actual más el cambio individual de
cada PR, mediante imágenes y contenedores temporales. Sus resultados no se
confundirán con una prueba de la combinación final ni con un despliegue.

### Backend

| Dependencia | Versión previa | Versión prevista | PR |
|---|---|---|---|
| Ruff | `0.12.10` | `0.16.8` | #24 |
| pytest-asyncio | `1.1.0` | `1.4.0` | #26 |
| pydantic-settings | `2.10.1` | `2.15.0` | #25 |
| Uvicorn | `0.35.0` | `0.53.0` | #23 |
| FastAPI | `0.116.1` | `0.141.1` | #22 |

Ruff y pytest-asyncio pertenecen a las herramientas de desarrollo. Las otras tres
dependencias forman parte de la aplicación. El cambio se declara en
`backend/pyproject.toml`; los requisitos transitivos efectivos se registran en QA.

### Frontend: PR #56

| Dependencia | Versión previa | Versión prevista |
|---|---|---|
| Vite | `7.3.6` | `7.3.8` |
| React | `19.2.8` | `19.3.1` |
| React DOM | `19.2.8` | `19.3.1` |
| Testing Library React | `16.3.2` | `16.3.3` |
| Tipos Node | `24.13.3` | `24.19.4` |
| Tipos React | `19.2.18` | `19.3.3` |
| Tipos React DOM | `19.2.4` | `19.3.0` |
| ESLint React Refresh | `0.5.4` | `0.5.8` |
| typescript-eslint | `8.67.0` | `8.74.0` |

Se actualizan `frontend/package.json` y su archivo de bloqueo. La resolución
transitiva de minimatch introducida por la actualización debe usar `11.0.10`
en lugar de la versión vulnerable `11.0.9`. Esto no exige sustituir las ramas
compatibles de minimatch utilizadas por otras herramientas del árbol.

## 2. Conservación del producto y de los datos

1. No se modifican recetas BI, catálogos, propuestas aprobadas, fórmulas, permisos,
   proveedores LLM ni datos de AdventureWorks o WideWorldImporters.
2. No se introduce una migración Alembic. La revisión del corte continúa siendo
   `20261125_20`; no se ejecutan `upgrade`, semillas, ETL ni restauraciones.
3. No se añaden pronósticos, nuevos motores, pantallas ni módulos de negocio.
   La actualización no acredita mayor universalidad del sistema.
4. Las pruebas se realizan mediante Docker, sin montar volúmenes del usuario,
   transmitir sus credenciales o arrancar/recrear los servicios de su entorno.
5. La aprobación de un PR no sustituye contenedores locales. El despliegue y la
   reconstrucción de un BI Portable son operaciones posteriores y separadas.
6. La configuración web de duración de sesión, las credenciales cifradas y la
   separación de contextos por fuente conservan sus contratos existentes.

## 3. Criterios de aceptación

| Código | Condición comprobable |
|---|---|
| DEP-01 | Cada rama de mantenimiento incorpora el `develop` vigente antes de su revisión; no revierte cambios del producto. |
| DEP-02 | Backend pasa Ruff, formato, Mypy y las 656 pruebas de referencia dentro de su etapa Docker. La combinación final se comprueba además de cada cambio individual. |
| DEP-03 | Frontend instala con `npm ci` y pasa ESLint, las 80 pruebas de referencia y la compilación estricta de TypeScript/Vite en Docker. |
| DEP-04 | `pip check` no informa requisitos rotos en las imágenes comprobadas; QA registra las versiones transitivas resueltas. |
| DEP-05 | Una prueba aislada con configuración sintética conserva UTF-8, CORS JSON, prioridad de fuentes de configuración, ocultación de secretos, firma/verificación JWT y límites de sesión. |
| DEP-06 | Uvicorn arranca con dos workers y responde HTTP en un contenedor temporal sin dependencias de datos del usuario. El caso no se presenta como una prueba nueva de ETL o conciliación. |
| DEP-07 | La auditoría npm compara el árbol anterior y el actualizado. El resultado no introduce el aviso de minimatch identificado por `GHSA-3924-r96c-gp9w`; se verifica la resolución corregida `11.0.10`. |
| DEP-08 | Los avisos que ya existían se informan con severidad y alcance; no se ocultan con exclusiones ni se afirma que la aplicación queda libre de vulnerabilidades por superar pruebas funcionales. |
| DEP-09 | La comprobación final incluye `make verify`, documentación compilada y revisión del diff; se declaran por separado caché, comprobaciones nuevas, fallos y límites de evidencia. |
| DEP-10 | Los contenedores activos y los archivos privados del usuario no se cambian. El commit no incluye `.env`, claves, volúmenes, copias de bases ni salidas locales ajenas a esta entrega. |

No se cambian endpoints ni recorridos visuales, por lo que no se define un flujo
UI/UX nuevo. Se mantienen las pruebas existentes de autorización, navegación,
accesibilidad y contexto multifuente dentro de las regresiones correspondientes.

## 4. Flujo de entrega

La secuencia ejecutada fue #24, #26, #25, #23, #22 y #56. Cada PR conserva un
cambio temático y se actualiza con la integración que lo precede. Su CI y revisión
deben completarse antes de fusionar. Un resultado individual anterior no se
atribuye automáticamente a un commit de integración posterior.

Después de las actualizaciones se entregan el informe QA y el cierre documental,
incluidas la bitácora y las referencias de esta especificación. Sólo entonces se
prepara la promoción `develop` → `main`, sujeta a la aprobación y CI pertinentes.
El CD de imágenes se mantiene en el flujo existente; no se publica un nuevo
contenedor de release por el solo hecho de abrir los PR de mantenimiento.

## 5. Evidencia y límites

El informe de verificación es
[QA de dependencias del 5 de diciembre](../testing/qa-dependencias-2026-12-05.md).
Allí se registran base de revisión, versiones, comandos, resultados individuales
y combinados, advertencias y commits de los seis PR fusionados. La ejecución
conjunta aprobó 656 pruebas backend y 80 frontend frescas, las comprobaciones HTTP
y de configuración, y `make verify`. El aviso nuevo de minimatch quedó eliminado;
los ocho paquetes señalados que ya existían se conservan como limitación explícita.
La promoción a `main` se prepara por separado y no se considera fusionada aquí.

Los tests aislados no demuestran un recorrido nuevo con llamadas reales a cada
proveedor LLM ni una ejecución nueva contra las dos fuentes SQL Server. Tampoco
sustituyen la auditoría de seguridad o garantizan ausencia de fallos. No deben
repetirse operaciones BI que escriban datos únicamente para validar este
mantenimiento.
