# QA: documentación de infraestructura local

Fecha: 5 de diciembre de 2026. Rama: `docs/infra-reproducible-20261205`.
Especificación: [SPR-06-04](../specs/SPR-06-04-infraestructura-local-reproducible.md).

## Alcance

Versionar tres ajustes ya presentes localmente y completar su documentación.
No se modifica lógica BI ni se reproduce una nueva generación LLM o ETL. Las
aceptaciones anteriores mantienen sus fechas, modelos, propuestas y ejecuciones.

## Condiciones de conservación

- El árbol de partida sólo tenía cambios seguidos en `compose.yaml` y los
  Dockerfiles de las dos bases, además de `output/` sin seguimiento.
- El contenido base local coincidía con `origin/develop` y `origin/main`.
- Los servicios del usuario permanecen activos. Las comprobaciones no usan
  `up`, `down`, `restart`, `upgrade`, `seed`, escrituras SQL ni endpoints de mutación.
- Los tests usan etapas Docker; Compose se valida con `.env.example`, sin imprimir
  su configuración resuelta ni incorporar secretos al informe.

## Plan y resultados

| Caso | Comprobación | Estado |
|---|---|---|
| INF-01 | Los registros resuelven las dos etiquetas base concretas. | Aprobado: `docker manifest inspect` de ambas finalizó con código cero. |
| INF-02 | Configuración efectiva de los cuatro puertos locales, con valores de ejemplo y personalizados. | Aprobado: dos comprobaciones efectivas en contenedores temporales sin red; se comprobaron también los `FROM`. |
| INF-03 | Compose base, perfiles, release, política de ramas, backend, frontend y trece documentos mediante `make verify`. | Aprobado: proceso terminado con código cero. Etapas de código reutilizadas de caché, fuentes sin cambios. |
| INF-04 | Páginas modificadas de bitácora y manual técnico renderizadas y revisadas. | Aprobado: manual 5.3.1, 62 páginas; bitácora 0.6.11, 70 páginas. Revisión visual de portadas, adendas e historiales sin cortes ni desbordamientos. |
| INF-05 | Contenedores conservan identificador y fecha de arranque; salud y revisión Alembic se consultan sin escribir. | Aprobado: mismos cinco servicios activos y dos tareas terminadas, sin recreación. Salud correcta; web y documentación HTTP 200; ambas consultas Alembic `20261125_20`. |
| INF-06 | Índice, referencias, diff y selección de archivos para entregar. | Aprobado local: 68 destinos Markdown existentes y `git diff --check` correcto. Sólo se incluyen los archivos enumerados de infraestructura/documentación; quedan excluidos archivos privados y `output/`. |

La revisión visual cubrió páginas físicas 1, 58, 59, 61 y 62 del manual, y 1, 62,
63 y 70 de la bitácora. Se comprobaron también las versiones y la fecha del corte.
El informe describe controles locales; la base `develop`, CI y revisión humana se
comprueban en el PR de esta rama y no se dan por aprobadas a partir de la suite local.

## Límites

### Verificación ejecutada

Desde la raíz del repositorio se ejecutó:

```bash
make verify COMPOSE='docker compose --env-file .env.example -p bi-docs-check-20261205'
```

La opción Compose utiliza valores públicos de ejemplo y otro nombre de proyecto
únicamente para interpretar la configuración. No inicia un segundo entorno.
`workflow-test` usa Alpine temporal; `test` construye las etapas backend/frontend;
`docs` compila los trece documentos en contenedores temporales. No se ejecutan los
objetivos `up`, `seed`, `release-up` o `down`. Los registros completos de trabajo
permanecen en archivos temporales locales; no contienen una exportación de datos.

La comparación de puertos personalizados comprobó 15532, 15433, 18080 y 15173 sin
abrirlos: sólo inspeccionó el JSON resuelto en memoria. Se comparó además el parche
de los tres archivos de infraestructura antes/después: no se añadieron cambios
distintos a los que el usuario ya tenía. La revisión de enlaces y diff se realiza
antes del commit y la CI se verifica sobre el PR, separada de los resultados locales.

### Qué no acredita este corte

Una inspección de manifiesto no acredita un nuevo arranque de una base. No se
reconstruye ni sustituye ninguna base en esta tarea. No se afirma una migración
de datos, validación nueva de universalidad, reconstrucción de BI Portable ni
publicación de imágenes a partir del PR de documentación.
