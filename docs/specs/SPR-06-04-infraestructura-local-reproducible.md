# SPR-06-04: versiones de bases y acceso local reproducible

- Estado: documentada y verificada localmente; pendiente de revisión del PR.
- Fecha: 5 de diciembre de 2026.
- Tipo: mantenimiento de infraestructura del Sprint 6; no añade un sprint funcional.
- Rama: `docs/infra-reproducible-20261205`, desde `develop`.

## 1. Problema y objetivo

La configuración local ya fijaba versiones de PostgreSQL y SQL Server y publicaba
cuatro puertos de desarrollo exclusivamente en la interfaz local. Estos cambios
no estaban registrados en las specs ni en GitHub. El objetivo es versionar esa
misma configuración, explicar su alcance y conservar el entorno que está activo.

## 2. Alcance y exclusiones

Se incluyen los tres archivos de infraestructura que ya tenían cambios locales:

| Archivo | Decisión vigente |
|---|---|
| `infra/postgres/Dockerfile` | Base `postgres:17.11-alpine`. |
| `infra/sqlserver/Dockerfile` | Base `mcr.microsoft.com/mssql/server:2022-CU27-ubuntu-22.04`. |
| `compose.yaml` | Puertos de `postgres`, `sqlserver`, `backend` y `frontend` vinculados a `127.0.0.1`. |

No se cambian módulos BI, proveedores LLM, reglas de propuestas, permisos, fórmulas,
datos, volúmenes, claves ni migraciones. No se modifica `compose.release.yaml`, el
perfil `delivery` ni el servicio Ollama. Las etiquetas de base concretan la versión;
no equivalen a fijar un digest inmutable de toda la cadena de construcción.

## 3. Contrato de operación

1. Con las variables de ejemplo, desarrollo publica `127.0.0.1:5173` (web),
   `127.0.0.1:8000` (API), `127.0.0.1:55432` (PostgreSQL) y
   `127.0.0.1:51433` (SQL Server). Las variables de puerto existentes siguen
   permitiendo elegir otros números; no permiten cambiar la interfaz local.
2. El acceso desde otra computadora mediante la IP LAN del anfitrión deja de
   estar publicado para esos cuatro servicios. Cada réplica utiliza su propio
   `localhost`; una publicación remota futura requiere una decisión separada.
3. Dentro de Compose se conservan `postgres:5432`, `sqlserver:1433` y
   `backend:8000`. El cambio no obliga a editar las conexiones guardadas del BI.
4. Las bases siguen en PostgreSQL 17 y SQL Server 2022. Esta entrega no introduce
   una migración de versión mayor ni una nueva revisión Alembic. La revisión de
   aplicación vigente continúa siendo `20261125_20`.
5. Obtener código o construir una imagen no actualiza por sí solo un contenedor
   que está ejecutándose. Aplicar posteriormente una imagen requiere una
   actualización planificada; no se realiza como parte de esta entrega documental.
6. No se ejecutan arranques, paradas ni recreaciones de los servicios del entorno
   actual, ni semillas, migraciones o ETL. Sólo se crean contenedores temporales
   de verificación y documentación. No se copian volúmenes o credenciales a Git.
7. Release mantiene su Compose y sus imágenes GHCR. Un PR a `develop` no publica
   por sí solo una nueva imagen de release: se requiere la promoción aprobada a
   `main` y CD satisfactorio en el flujo habitual. El workflow también admite
   etiquetas `v*` autorizadas. No se atribuye este corte a un portable anterior.

## 4. API, interfaz y seguridad

No cambian endpoints, tablas ni pantallas. Se conservan RBAC en FastAPI, lectores
SQL Server y supervisión de propuestas. El enlace local limita la exposición de
red; no sustituye autenticación, autorización ni protección de secretos.

No hay un flujo visual nuevo que requiera criterios responsive adicionales.
README, arquitectura, guía de réplica y manual técnico deben distinguir los puertos
del anfitrión de los internos y explicar que `localhost` es la máquina que abre
el navegador. No debe indicarse acceso LAN a los cuatro servicios de desarrollo.

## 5. Criterios de aceptación

- La configuración efectiva de desarrollo conserva los cuatro destinos internos
  y resuelve `host_ip=127.0.0.1`, tanto con puertos de ejemplo como personalizados.
- Los dos Dockerfiles contienen las etiquetas concretas y los registros permiten
  resolverlas. Esto no se presenta como una prueba nueva de arranque de bases.
- Compose base, perfiles `delivery` y `local-llm`, y release pasan validación
  sintáctica sin levantar servicios.
- Las specs 06-02, 06-03 y 06-04 aparecen en el índice con su alcance real.
- Se ejecuta `make verify`; se regeneran bitácora y manual técnico y se inspeccionan
  sus páginas modificadas. Un fallo o una comprobación pendiente se registra como tal.
- Los contenedores del entorno actual conservan identificador y fecha de arranque
  antes y después de la verificación; no se ejecutan operaciones de escritura de datos.
- El commit excluye `.env`, credenciales, volúmenes, respaldos y la carpeta local
  `output/`; el PR tiene como base `develop` y queda sujeto a CI y revisión.

## 6. Evidencia y riesgos

Resultados en [QA de infraestructura del 5 de diciembre](../testing/qa-infraestructura-2026-12-05.md).
La bitácora y el manual técnico explican los límites de esta entrega.

Las pruebas de compilación o inspección de etiquetas no demuestran una instalación
nueva sobre un volumen vacío ni autorizan un cambio de versión mayor. Una etiqueta
puede actualizar su digest en el registro; para congelar una entrega deben
registrarse también los digests efectivos. No se promete compatibilidad con otros
motores ni con cualquier proveedor por este mantenimiento.

## 7. Entrega

`make verify` terminó con código cero: Compose, política de ramas, etapas de
prueba de backend/frontend y trece PDF. Las etapas de código se reutilizaron desde
la caché de Docker al no cambiar sus fuentes. Las comprobaciones de puertos
predeterminados y personalizados se ejecutaron de nuevo en contenedores temporales.
La revisión Alembic y las sondas se consultaron sin escritura; no cambiaron los
identificadores ni las fechas de arranque de los servicios actuales.

El informe QA conserva el detalle y los límites. La publicación del PR no equivale
a su aprobación o fusión, ni a la promoción a `main`.
