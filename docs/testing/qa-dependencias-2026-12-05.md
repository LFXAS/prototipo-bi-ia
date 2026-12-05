# QA: mantenimiento controlado de dependencias

Fecha: 5 de diciembre de 2026.
Especificación: [SPR-06-05](../specs/SPR-06-05-mantenimiento-de-dependencias.md).

## Alcance y protección del entorno

Se integran actualizaciones ya revisadas, mediante PR hacia `develop`, sin
modificar la instalación en ejecución. Se utilizan worktrees y contenedores
temporales, sin montar volúmenes del usuario, copiar archivos privados de entorno,
usar API keys o generar propuestas/ETL. El estado inicial de los contenedores se
conserva para comparar identificadores y fechas de arranque al cierre.

Este informe separa la revisión local previa, CI por head actualizado, integración
y verificación final. No atribuye a los PR antiguos pruebas sobre código posterior.

## Revisión local previa: ejecutada

Base de contenido: `develop` en `a595e90`, idéntica a `main` en `fb795f7`.
Los parches individuales se aplicaron al código vigente, no se ejecutó la
aplicación antigua de las ramas Dependabot.

| PR | Versión evaluada | Resultado local previo |
|---|---|---|
| 24 | Ruff 0.16.8 | Análisis, formato, Mypy y 656 pruebas correctos. |
| 26 | pytest-asyncio 1.4.0 | Análisis, formato, Mypy y 656 pruebas correctos; sin conflictos de bucle. |
| 25 | pydantic-settings 2.15.0 | Análisis, formato, Mypy y 656 pruebas correctos; prueba sintética de configuración aprobada. |
| 23 | Uvicorn 0.53.0 | Análisis, formato, Mypy y 656 pruebas correctos; servidor HTTP con dos procesos aprobado. |
| 22 | FastAPI 0.141.1 | Análisis, formato, Mypy y 656 pruebas correctos; servidor HTTP con dos procesos aprobado. |
| 56 | Nueve versiones directas de frontend | ESLint, 80 pruebas, TypeScript, Vite y árbol npm correctos; requiere corregir el lock antes de integrar. |
| Conjunto backend | Las cinco versiones anteriores | 656 pruebas, análisis, formato, Mypy y `pip check` correctos. |

Las pruebas HTTP, individuales y combinadas, consultaron salud, 66 rutas OpenAPI,
rechazo 401 sin sesión y CORS en contenedores `--network none`, sin puertos de
host ni bases montadas. La configuración sintética comprobó UTF-8, JSON de CORS,
prioridad de variables, ocultación de secretos y límites de sesión. Estos controles
no sustituyen una nueva aceptación operativa sobre datos reales ni suman nuevos
casos de negocio por cada ejecución de la misma suite.

## Corrección del PR 56

El lock original introduce `minimatch 11.0.9`, afectado por
[GHSA-3924-r96c-gp9w](https://github.com/advisories/GHSA-3924-r96c-gp9w), de severidad
baja, corregido en `11.0.10`. Se exige un cambio mínimo de versión, URL e integridad
de ese transitivo, con instalación limpia y repetición de frontend. No se añaden
overrides generales ni saltos mayores mediante `audit fix --force`.

La auditoría previa detectó 16 paquetes señalados en la base y 9 en el PR original.
Los avisos críticos de Vitest/tinypool/cross-spawn ya estaban presentes. El cierre
debe informar por separado el resultado tras el parche y las limitaciones que
permanezcan; una suite aprobada no equivale a una auditoría de seguridad sin avisos.

## Integración: por completar

Orden previsto: 24, 26, 25, 23, 22 y 56. Para cada uno se registrará el SHA de
head probado y el commit de fusión en `develop`. Cada PR se actualiza contra la
base vigente y requiere CI y aprobación antes de fusionarse. No se utilizará una
revisión descartada por un push posterior ni un bypass administrativo.

## Cierre del conjunto: por completar

- `make verify` sobre las seis actualizaciones y la documentación final.
- `pip check`, pruebas HTTP/configuración y auditoría npm del lock corregido.
- Comprobación de archivos admitidos y ausencia de secretos/volúmenes en el diff.
- Compilación y revisión visual de la bitácora PDF.
- Comparación de identificadores y fechas de arranque de los servicios actuales.
- PR de promoción `develop` a `main`; su creación no equivale a fusión o despliegue.

## Riesgos residuales conocidos

FastAPI actualizado resuelve Starlette 1.10.0 en este ensayo. La suite informa una
obsolescencia del cliente de pruebas basado en `httpx`; pasó, pero no se presenta
la advertencia como resuelta. Los transitorios Python no tienen un lock exhaustivo;
`pip check` valida la resolución observada y no congela futuras resoluciones.
La actualización no modifica las bases ni cambia la revisión `20261125_20`.
