# QA: mantenimiento controlado de dependencias

Fecha: 5 de diciembre de 2026.

Especificación: [SPR-06-05](../specs/SPR-06-05-mantenimiento-de-dependencias.md).
Estado del corte: **validación local del conjunto completada**. La CI y las
fusiones se identifican por sus commits en el registro de integración.

## 1. Alcance y conservación del entorno

Se comprobaron las actualizaciones de cinco dependencias de backend y nueve de
frontend, junto con una corrección mínima de minimatch en el archivo de bloqueo.
Se trabajó sobre el producto vigente mediante worktrees e imágenes temporales.
La base de contenido de la revisión inicial fue `develop` en `a595e90`, idéntica
a `main` en `fb795f7`; las pruebas no se hicieron sobre la aplicación antigua de
las ramas Dependabot.

Las pruebas frescas utilizaron contenedores sin red externa, sin volúmenes de las
bases, sin archivos privados `.env` y sin API keys. Se usaron fixtures,
simulaciones y valores de configuración sintéticos. No se ejecutaron migraciones,
restauraciones, semillas, llamadas reales a LLM ni cargas ETL. Tampoco se generó
una propuesta BI nueva para esta revisión.

Las instantáneas de los servicios del usuario conservan los mismos identificadores
y fechas de arranque en la comparación de cierre. La instalación activa no se
recreó para adoptar estas dependencias. No se modificaron datos ni se afirma que
el entorno en ejecución utilice ya las imágenes nuevas.

La revisión Alembic continúa siendo `20261125_20`. Este mantenimiento no incorpora
pronósticos, nuevos módulos, adaptadores de base de datos ni reglas de negocio.
Las aceptaciones BI anteriores conservan su fuente, modelo, fecha y expediente;
no se presentan como pruebas nuevas de este corte.

## 2. Versiones comprobadas

### Backend

| Dependencia | Versión anterior | Versión evaluada |
|---|---|---|
| Ruff | `0.12.10` | `0.16.8` |
| pytest-asyncio | `1.1.0` | `1.4.0` |
| pydantic-settings | `2.10.1` | `2.15.0` |
| Uvicorn | `0.35.0` | `0.53.0` |
| FastAPI | `0.116.1` | `0.141.1` |

La resolución probada con FastAPI actualizado incluyó Starlette `1.10.0`.
`pip check` no informó requisitos incompatibles. Este resultado describe la
resolución observada; los transitivos Python no tienen un lock exhaustivo que
congele todas las instalaciones futuras.

### Frontend

| Dependencia | Versión anterior | Versión evaluada |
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

El entorno Node de la comprobación final informó `v24.23.0`. El minimatch
transitivo bajo `@typescript-eslint/typescript-estree` quedó en `11.0.10`.
La corrección cambió únicamente versión, URL e integridad de esa entrada del
lock respecto del PR original. No añadió dependencias directas ni overrides.

## 3. Pruebas realizadas y resultados

La revisión individual aplicó cada actualización al código vigente. Después se
comprobó el conjunto de las cinco dependencias de backend y el frontend con su
lock corregido. No se suman las repeticiones de la misma suite como si fueran
casos distintos.

| Comprobación | Resultado observado |
|---|---|
| Revisión individual de los cinco cambios backend | Ruff, formato, Mypy y 656 pruebas aprobadas en cada configuración. |
| Frontend con las nueve actualizaciones y el lock corregido | `npm ci`, ESLint, 80 pruebas, TypeScript y Vite aprobados. |
| Ejecución fresca del backend combinado | Ruff aprobado; 100 archivos con formato correcto; Mypy sin errores en 57 fuentes; **656 pruebas aprobadas** y una advertencia, en 4,44 s de Pytest. |
| Ejecución fresca del frontend corregido | ESLint aprobado; **80 pruebas en 6 archivos**; TypeScript y Vite aprobados; 37 módulos transformados. |
| Árbol npm | Salida cero; sin errores de dependencias peer detectados. |
| Compatibilidad Python | `pip check`: `No broken requirements found.` |
| Configuración sintética | UTF-8, JSON de CORS, prioridad constructor → entorno → dotenv, ocultación de secretos, firma/verificación JWT y límites de sesión aprobados. |
| Servidor temporal con dos workers | Salud y OpenAPI correctos; 66 rutas OpenAPI; rechazo 401 sin sesión y CORS aprobados. |
| `make verify` | Salida cero: Compose base, perfiles delivery/local-llm y release; política de ramas; etapas backend/frontend; **trece PDF** de documentación. |

El servidor HTTP temporal comprobó la aplicación con FastAPI `0.141.1`, Uvicorn
`0.53.0` y Starlette `1.10.0`, sin publicar puertos del anfitrión ni conectar a las
bases reales. Su salud básica no equivale a una conciliación OLTP–datamart.

Las construcciones pueden reutilizar capas Docker cuando sus entradas no cambian.
Por ello, las etapas cacheadas de `make verify` se distinguen de las ejecuciones
frescas posteriores de Ruff, Mypy, Pytest, ESLint, Vitest y compilación. Los
manifiestos SHA-256 comparados confirmaron que las fuentes dentro de las imágenes
probadas coincidían con el worktree: 100 archivos de backend y 22 de frontend.
La evidencia estructurada conserva los hashes de esos manifiestos y de los logs.

## 4. Auditoría npm: mejora y hallazgos que permanecen

Se comparó el mismo tipo de auditoría antes del cambio, con el PR original y
después de corregir el lock. Los recuentos siguientes son **paquetes señalados
por npm**, no ocho fallos reproducidos ni una medición de explotación.

| Corte | Bajo | Moderado | Alto | Crítico | Total |
|---|---:|---:|---:|---:|---:|
| Base vigente | 0 | 8 | 5 | 3 | 16 |
| PR #56 original | 1 | 1 | 4 | 3 | 9 |
| PR #56 con minimatch `11.0.10` | 0 | 1 | 4 | 3 | 8 |

El aviso nuevo
[GHSA-3924-r96c-gp9w](https://github.com/advisories/GHSA-3924-r96c-gp9w), asociado
a minimatch `11.0.9`, no aparece en la auditoría corregida. Se preservaron las
nueve actualizaciones originales. No se ejecutó `npm audit fix --force` ni se
ocultó la salida distinta de cero: **npm audit terminó con salida 1 por los
hallazgos residuales**, mientras lint, pruebas y build terminaron con salida 0.

Los ocho paquetes que siguen señalados ya estaban presentes en la base:

| Paquete | Severidad | Identificadores del informe |
|---|---|---|
| `@vitest/mocker` | Moderada | [GHSA-82fw-gwwq-j7x9](https://github.com/advisories/GHSA-82fw-gwwq-j7x9), [GHSA-qxg6-89mg-rqv8](https://github.com/advisories/GHSA-qxg6-89mg-rqv8) |
| `brace-expansion` | Alta | [GHSA-q2hr-2g5m-vwhr](https://github.com/advisories/GHSA-q2hr-2g5m-vwhr), [GHSA-qhr7-859c-m2p7](https://github.com/advisories/GHSA-qhr7-859c-m2p7), [GHSA-6j4f-fj2g-mc7p](https://github.com/advisories/GHSA-6j4f-fj2g-mc7p) |
| `cross-spawn` | Crítica | [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m), [GHSA-m6qr-m48x-3xhh](https://github.com/advisories/GHSA-m6qr-m48x-3xhh), [GHSA-w3gc-668g-rf8f](https://github.com/advisories/GHSA-w3gc-668g-rf8f) |
| `js-yaml` | Alta | [GHSA-2883-xcg3-v3hh](https://github.com/advisories/GHSA-2883-xcg3-v3hh) |
| `source-map-js` | Alta | [GHSA-68fv-2mgg-jv7q](https://github.com/advisories/GHSA-68fv-2mgg-jv7q) |
| `tinypool` | Crítica | [GHSA-5gmw-xhrv-c9v3](https://github.com/advisories/GHSA-5gmw-xhrv-c9v3), [GHSA-85c8-ppgw-ccpr](https://github.com/advisories/GHSA-85c8-ppgw-ccpr) |
| `vitest` | Crítica | [GHSA-82fw-gwwq-j7x9](https://github.com/advisories/GHSA-82fw-gwwq-j7x9) |
| `ws` | Alta | [GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr) |

No se declara que esos avisos sean explotables en esta aplicación ni que estén
resueltos. Requieren una evaluación separada de su ruta y condiciones de uso.
La imagen frontend de release Nginx copia `dist`; las herramientas de desarrollo
y pruebas sí utilizan `node_modules`. Esa diferencia de empaquetado no elimina
los avisos de este informe.

## 5. Criterios de aceptación de SPR-06-05

| Criterio | Resultado y evidencia |
|---|---|
| DEP-01 — base actual y preservación del producto | Los parches se revisaron sobre el código vigente. Los heads, CI y fusiones se consignan en el registro por PR. |
| DEP-02 — regresión backend | Aprobado: revisión individual y ejecución fresca del conjunto con 656 pruebas, Ruff, formato y Mypy. |
| DEP-03 — regresión frontend | Aprobado: instalación limpia del lock corregido, ESLint, 80 pruebas, TypeScript y Vite. |
| DEP-04 — requisitos Python | Aprobado: `pip check` sin requisitos rotos; versiones observadas registradas. |
| DEP-05 — configuración y sesión | Aprobado con valores sintéticos y sin credenciales reales. |
| DEP-06 — servidor con dos workers | Aprobado: salud, 66 rutas OpenAPI, rechazo 401 y CORS. |
| DEP-07 — aviso nuevo de minimatch | Aprobado: minimatch `11.0.10`; GHSA-3924-r96c-gp9w ausente del informe corregido. |
| DEP-08 — transparencia de auditoría | Cumplido: los ocho paquetes señalados, su severidad y los avisos se conservan; npm audit mantiene salida 1. |
| DEP-09 — validación y documentación | `make verify` con salida cero y trece PDF; ejecución fresca diferenciada de caché y evidencia local estructurada disponible. |
| DEP-10 — datos y entorno protegidos | Los servicios conservan identificadores y fechas de arranque; las pruebas no montaron sus bases ni usaron archivos privados o credenciales. |

## 6. Incidencia del PR #24 y trazabilidad de integración

Durante la actualización del PR #24, GitHub conservó una instantánea de base
antigua (`a8e…`) frente al `develop` vigente del corte (`a595e90`). Esto dejó
controles o revisiones asociados a un estado anterior. Se actualizó expresamente
la base del PR mediante `PATCH` con `base=develop` y se verificaron de nuevo el
head y sus controles. Las aprobaciones invalidadas no se reutilizaron como si
siguieran vigentes.

La corrección conservó las reglas de revisión y CI. No se redujeron protecciones
ni se utilizó una fusión administrativa para omitir requisitos. El registro
siguiente identifica los commits y los controles efectivos de cada entrega;
un resultado local no sustituye la CI de un head distinto.

Los seis PR quedaron fusionados en `develop`, sin bypass. **Head** identifica el
commit probado; **fusión** identifica el commit que lo incorpora a la integración.

| PR | Head probado | Fusión en develop | CI efectiva |
|---|---|---|---|
| [#24 — Ruff](https://github.com/LFXAS/prototipo-bi-ia/pull/24) | `430d08f` | `0579106` | [8/8 correctos](https://github.com/LFXAS/prototipo-bi-ia/actions/runs/47572265320) |
| [#26 — pytest-asyncio](https://github.com/LFXAS/prototipo-bi-ia/pull/26) | `f19c0bb` | `4909a59` | [8/8 correctos](https://github.com/LFXAS/prototipo-bi-ia/actions/runs/47573894053) |
| [#25 — pydantic-settings](https://github.com/LFXAS/prototipo-bi-ia/pull/25) | `f0f43d2` | `e25c043` | [8/8 correctos](https://github.com/LFXAS/prototipo-bi-ia/actions/runs/47574215450) |
| [#23 — Uvicorn](https://github.com/LFXAS/prototipo-bi-ia/pull/23) | `1818e89` | `5f2db19` | [8/8 correctos](https://github.com/LFXAS/prototipo-bi-ia/actions/runs/47574616863) |
| [#22 — FastAPI](https://github.com/LFXAS/prototipo-bi-ia/pull/22) | `b57a655` | `18e83be` | [8/8 correctos](https://github.com/LFXAS/prototipo-bi-ia/actions/runs/47574946909) |
| [#56 — Frontend corregido](https://github.com/LFXAS/prototipo-bi-ia/pull/56) | `a3606f1` | `ffd880e` | [8/8 iniciales](https://github.com/LFXAS/prototipo-bi-ia/actions/runs/47575333365) y [8/8 en repetición requerida](https://github.com/LFXAS/prototipo-bi-ia/actions/runs/47575333363/attempts/2) |

En el PR #56 se identificó otra incidencia: una suite cancelada del mismo head
tenía un identificador posterior al de la suite correcta. Sus ocho controles
seguían marcados como `isRequired=true`; el estado agregado era `FAILURE`, aunque
la consulta resumida de controles mostraba resultados correctos. Se repitió sólo
el run cancelado `47575333363`, sin push ni cambio de código, permisos o reglas.
El intento 2 aprobó sus ocho controles; el estado agregado pasó a `SUCCESS`, el
PR quedó `APPROVED/CLEAN` y se fusionó normalmente. La repetición está justificada
por esa causa comprobada, no se utiliza para ocultar un fallo de aplicación.

Las ejecuciones iniciales canceladas durante el refresco de otras ramas fueron
sustituidas por las CI vigentes de la tabla. No se consideran pruebas aprobadas
por el hecho de haberse cancelado; la referencia válida es el run completo del
head integrado.

## 7. Evidencia y límites de la conclusión

La [evidencia estructurada local](evidencias/dependencias-20261205/resultados-locales.json)
registra versiones, resultados frescos, restricciones, manifiestos de fuentes,
recuentos de auditoría, identificadores de avisos y hashes de los logs. El informe
conserva por separado la revisión individual, la comprobación conjunta y el
registro remoto por commit.

Permanece una advertencia `StarletteDeprecationWarning`: el uso de `httpx` con
`starlette.testclient` está obsoleto y la biblioteca recomienda `httpx2`. La suite
aprobó con esa advertencia; no se presenta como corregida ni se cambia de cliente
de pruebas dentro de este mantenimiento.

El resultado acredita compatibilidad con las comprobaciones ejecutadas y una
reducción del inventario de paquetes señalado por npm. No acredita ausencia de
vulnerabilidades, igualdad absoluta de futuras resoluciones transitivas ni un
recorrido nuevo con las bases de datos y proveedores reales.

La publicación o fusión de los PR de dependencias no demuestra un despliegue del
entorno del usuario, la fusión de una promoción a `main` ni la reconstrucción de
un paquete BI Portable. Esas entregas se verifican por sus propios registros.
