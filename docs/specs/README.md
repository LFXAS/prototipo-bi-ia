# Especificaciones del producto

Este directorio conserva las especificaciones funcionales del prototipo. Cada archivo describe una capacidad antes de implementarla y se versiona junto con el código que la satisface.

## Convención de nombres

Usar `SPR-XX-nombre-corto.md`, donde `XX` es el sprint. Cuando un sprint tenga capacidades independientes, usar además un sufijo numérico (`SPR-02-01-seguridad-rbac.md`) y mantener un archivo índice del sprint.

## Uso rápido

1. Copiar `TEMPLATE.md`.
2. Completar todos los apartados aplicables y marcar el estado `borrador`.
3. Acordar los criterios de aceptación antes de abrir el PR de código.
4. Definir también el flujo UI/UX, la adaptación responsive, los estados y la accesibilidad de la capacidad; no se acepta dejar la interfaz como un detalle posterior.
5. Enlazar el archivo desde el PR y actualizar el estado durante el ciclo.
6. Conservar el documento después de la entrega; no se sustituye por el README ni por la bitácora.

Consulta [`../sdd-workflow.md`](../sdd-workflow.md) para el proceso completo.

## Índice inicial

| Especificación | Estado | Propósito |
|---|---|---|
| [SPR-02-rbac-y-parametros.md](SPR-02-rbac-y-parametros.md) | revisión correctiva | Índice y alcance integrado del módulo administrativo del Sprint 2. |
| [SPR-02-01-seguridad-rbac.md](SPR-02-01-seguridad-rbac.md) | revisión correctiva | Usuarios, roles, permisos, menús, auditoría y protecciones de recuperación. |
| [SPR-02-02-navegacion-y-experiencia.md](SPR-02-02-navegacion-y-experiencia.md) | implementada y verificada | Navegación profesional por flujo, iconografía accesible, permisos, responsive, paginación y aislamiento de estado. |
| [SPR-02-03-parametros-y-llm.md](SPR-02-03-parametros-y-llm.md) | implementada y verificada | Configuración web de proveedores LLM con credenciales cifradas, sin edición cotidiana de `.env`; OpenAI se amplía en SPR-06-02. |
| [SPR-02-04-identidad-visual-y-shell-bi.md](SPR-02-04-identidad-visual-y-shell-bi.md) | borrador para aprobación | Dirección visual y cascarón común del prototipo BI asistido por IA. |
| [SPR-02-matriz-correcciones.md](SPR-02-matriz-correcciones.md) | pendiente de evidencia | Trazabilidad entre observaciones funcionales, requisito y prueba. |
| [SPR-03-metadatos-y-propuesta-bi.md](SPR-03-metadatos-y-propuesta-bi.md) | implementada; pendiente aceptación usuaria | Configuración web, introspección, necesidades fundamentadas e interpretación BI supervisada; evidencia de la ampliación en la auditoría del 3 de octubre. |
| [SPR-03-01-conexion-e-introspeccion-adventureworks.md](SPR-03-01-conexion-e-introspeccion-adventureworks.md) | implementada y verificada | Adaptador SQL Server, sólo lectura e instantáneas canónicas; AdventureWorks como validación. |
| [SPR-03-02-propuesta-bi-asistida-por-ia.md](SPR-03-02-propuesta-bi-asistida-por-ia.md) | implementada; pendiente aceptación usuaria | Sugerencia/reformulación desde metadatos, revisión previa persistida IA/reglas, consentimiento, contrato LLM, validación y aprobación. |
| [SPR-03-03-explorador-esquema-y-trazabilidad.md](SPR-03-03-explorador-esquema-y-trazabilidad.md) | implementada y verificada | Asistente para negocio y explorador técnico de sólo lectura con experiencia responsive. |
| [SPR-03-04-configuracion-web-conexiones-y-secretos.md](SPR-03-04-configuracion-web-conexiones-y-secretos.md) | implementada y verificada | Una conexión SQL Server, secretos cifrados y parámetros operativos mínimos desde la web. |
| [SPR-03-05-ui-ux-profesional.md](SPR-03-05-ui-ux-profesional.md) | implementada; pendiente aceptación usuaria | Arquitectura de información, pantallas, consulta histórica, continuidad de trabajo, responsive y accesibilidad profesional del Sprint 3. |
| [SPR-04-01-seleccion-propuesta-y-validacion-etl.md](SPR-04-01-seleccion-propuesta-y-validacion-etl.md) | implementada y conciliada | Selección explícita de una propuesta aprobada, comparación, trazabilidad de ejecución y conciliación OLTP-datamart. |
| [SPR-04-02-kpis-controlados-y-calculables.md](SPR-04-02-kpis-controlados-y-calculables.md) | implementada y conciliada | KPI variables sugeridos por IA, recetas determinísticas, límites semánticos y evidencia de conciliación. |
| [SPR-04-03-ui-ux-materializacion-y-validacion.md](SPR-04-03-ui-ux-materializacion-y-validacion.md) | implementada y verificada | Recorrido profesional del analista para seleccionar, ejecutar, validar y recuperar un datamart. |
| [SPR-04-04-limpieza-y-transformaciones-controladas.md](SPR-04-04-limpieza-y-transformaciones-controladas.md) | implementada y verificada | Perfilado, limpieza, tipos, nulos, deduplicación y columnas calculadas mediante recetas auditables. |
| [SPR-05-analitica-reporteria-y-calidad.md](SPR-05-analitica-reporteria-y-calidad.md) | implementada y verificada localmente | Índice del dashboard, reportería, calidad semántica, compatibilidad LLM y copiloto del Sprint 5. |
| [SPR-05-01-dashboard-ejecutivo-explicable.md](SPR-05-01-dashboard-ejecutivo-explicable.md) | implementada y verificada | Vista ejecutiva y analítica con filtros, KPI, gráficos interactivos accesibles y hallazgos reproducibles. |
| [SPR-05-02-reporteria-fiel-pdf-excel.md](SPR-05-02-reporteria-fiel-pdf-excel.md) | implementada y verificada | Exportaciones PDF y Excel fieles a vista, filtros, permisos y trazabilidad. |
| [SPR-05-03-calidad-semantica-y-resolucion-de-entidades.md](SPR-05-03-calidad-semantica-y-resolucion-de-entidades.md) | implementada y verificada | Detección relacional de atributos descriptivos y resolución visual sin SQL externo. |
| [SPR-05-04-capacidades-y-compatibilidad-llm.md](SPR-05-04-capacidades-y-compatibilidad-llm.md) | implementada y verificada | Capacidades por proveedor, Anthropic Messages API, traducción de razonamiento y tratamiento accionable de incompatibilidades. |
| [SPR-05-05-copiloto-analitico-contextual.md](SPR-05-05-copiloto-analitico-contextual.md) | implementada y verificada | Conversación guiada sobre datos agregados visibles con evidencia, límites y auditoría. |
| [SPR-05-06-endurecimiento-integral-asistente-bi.md](SPR-05-06-endurecimiento-integral-asistente-bi.md) | implementada y verificada | Contrato transversal para viabilidad, cobertura, relaciones, métricas, copiloto seguro, sesión, continuidad histórica y regresión. |
| [SPR-06-01-contexto-multifuente-sqlserver.md](SPR-06-01-contexto-multifuente-sqlserver.md) | implementada y conciliada | Contexto explícito por fuente, catálogo y revisión de necesidades aislados, evidencia técnica automática y ciclo completo sobre AdventureWorks y WideWorldImporters. |
| [SPR-06-02-continuidad-operativa-y-openai.md](SPR-06-02-continuidad-operativa-y-openai.md) | implementada; alcance de pruebas documentado | Navegación, sesión parametrizable, selección vigente por catálogo y OpenAI Responses; recorridos completos con Sol y prueba breve con Luna separados. |
| [SPR-06-03-preservacion-contexto-y-cobertura-analitica.md](SPR-06-03-preservacion-contexto-y-cobertura-analitica.md) | implementada; evidencia por corte | Contexto revisado, cobertura de métricas, selección por fuente y unidades monetarias demostradas. |
| [SPR-06-04-infraestructura-local-reproducible.md](SPR-06-04-infraestructura-local-reproducible.md) | documentada y verificada localmente; pendiente de revisión PR | Versiones concretas de las bases, cuatro puertos de desarrollo locales y entrega sin recrear servicios ni modificar datos. |
| [SPR-06-05-mantenimiento-de-dependencias.md](SPR-06-05-mantenimiento-de-dependencias.md) | aprobado para implementar; integración pendiente de verificar | Actualización secuencial de dependencias backend/frontend, regresión Docker, auditoría comparada y conservación del entorno y los datos. |

Los estados históricos se conservan por especificación; una ampliación posterior
no convierte en ejecutada una prueba que quedó pendiente en un corte anterior.
El mantenimiento de infraestructura de diciembre no cambia los contratos BI ni
la revisión Alembic y se comprueba en su propio informe QA.

La revisión previa de necesidades es una ampliación correctiva del Sprint 3 y del
aislamiento del Sprint 6, no un motor ni dominio nuevo. El resultado estructural sigue
siendo condicionado: no acredita calidad de filas, costos históricos ni conciliación.
El ensayo real obtuvo aceptación funcional supervisada de la puerta previa en ambas
fuentes, sin generar nuevos contratos o ETL. Las reformulaciones pueden quedar no
utilizables y no se garantiza que toda explicación libre del LLM sea correcta.
`need-review-2` incorpora roles semánticos ES/EN y obliga a revalidar evaluaciones
anteriores antes de generar.
La regresión automatizada y el ensayo real autorizado se informan separadamente en
[`../testing/auditoria-operativa-2026-10-03.md`](../testing/auditoria-operativa-2026-10-03.md).
