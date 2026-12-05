# Guía paso a paso: levantar y replicar el entorno

Esta guía cubre dos escenarios: desarrollar con un entorno autocontenido desde cero y ejecutar imágenes publicadas sin compilar el código.

Para comprender cómo se construyó y automatizó esta línea base, consulte también el manual técnico en `docs/manual-tecnico/`. Ese documento comenta variables, Compose, Dockerfiles, Makefile, Git, GitHub Actions, GHCR, persistencia y evidencias; esta guía permanece como referencia breve para ejecutar y replicar.

Las rutas son relativas al repositorio. En este computador el proyecto vive en `/home/ceo/Proyectos/BI`; en otra máquina puede guardarse en cualquier carpeta.

## 1. Qué se comparte y qué no

Se versionan en GitHub:

- código y configuración Compose;
- Dockerfiles de frontend, backend, PostgreSQL y SQL Server;
- scripts para crear los esquemas PostgreSQL;
- script que descarga y restaura AdventureWorks y WideWorldImporters desde los respaldos oficiales de Microsoft;
- migraciones y semillas aprobadas, idempotentes y sin secretos;
- flujos CI/CD.

Se publican en GHCR cinco imágenes propias:

- `...-frontend`;
- `...-backend`;
- `...-postgres` (PostgreSQL más inicialización de esquemas);
- `...-sqlserver` (SQL Server más restauración idempotente de AdventureWorks y WideWorldImporters).
- `...-docs` (entorno LaTeX usado para regenerar la bitácora).

No se publican volúmenes Docker ni contraseñas. Los volúmenes son estado local y no forman una imagen reproducible. Las bases demostrativas se restauran de forma idempotente; PostgreSQL se reconstruye mediante migraciones y el catálogo base `seed`. Éste es el patrón que permite repetir el entorno con control de versiones.

## 2. Requisitos en cualquier equipo

1. Instalar Docker Desktop en Windows/macOS, o Docker Engine más el complemento Compose en Linux.
2. Asignar al menos 6 GB de memoria a Docker; se recomiendan 8 GB por SQL Server. Si se usará el LLM local Ollama, disponer además de al menos 8 GB libres de disco para su imagen/modelo y, de preferencia, 16 GB de memoria total en el equipo.
3. Tener libres estos puertos o cambiarlos en `.env`:
   - `5173`: frontend de desarrollo;
   - `8080`: vista Nginx local o frontend desde imágenes publicadas;
   - `8000`: API;
   - `55432`: PostgreSQL autocontenido;
   - `51433`: SQL Server autocontenido.
   Si desarrollo y entrega completa se ejecutan a la vez, la entrega usa además `18000`, `55433` y `51434`.
4. En equipos ARM (por ejemplo Apple Silicon), Docker ejecutará SQL Server como `linux/amd64` mediante emulación; el primer inicio puede tardar más.

### Versiones y alcance de red del corte del 5 de diciembre de 2026

Las construcciones nuevas de las bases parten de `postgres:17.11-alpine` y
`mcr.microsoft.com/mssql/server:2022-CU27-ubuntu-22.04`. Se conservan las versiones
mayores PostgreSQL 17 y SQL Server 2022. Las etiquetas identifican el corte elegido,
pero no sustituyen un digest para identificar el contenido exacto de una imagen.

Los cuatro servicios principales de desarrollo publican sus puertos sólo en
`127.0.0.1`: frontend `5173`, API `8000`, PostgreSQL `55432` y SQL Server `51433`.
Se accede desde el propio equipo con `localhost`; no se usa la IP del computador
desde otra máquina de la LAN. Los contenedores continúan comunicándose por la red
Compose y sus nombres internos. En Conexiones de datos se conserva `sqlserver`
y puerto `1433`, en lugar de `localhost:51433`.

Esta restricción no se extiende por esta adenda a `frontend-delivery` ni a
`compose.release.yaml`. Sus puertos y alcance se revisan por separado. El cambio
de infraestructura no añade tablas, copia parámetros o credenciales, modifica
datos ni exige otra propuesta o ETL. `git pull` sólo actualiza archivos: no
descarga imágenes, transfiere volúmenes ni cambia contenedores en ejecución.

### Comprobar el entorno actual sin cambiarlo

Abra una terminal en la **raíz del clon que ya utiliza**, donde están
`compose.yaml` y su archivo privado `.env`. No sustituya ese archivo por el ejemplo
si la instalación ya está configurada. Ejecute cada comprobación por separado:

```bash
docker compose config --quiet
```

La ausencia de errores confirma que la configuración se puede interpretar;
no inicia servicios ni demuestra por sí sola que una base esté disponible.

```bash
docker compose ps -a
```

Revise salud y publicación de puertos. La columna de puertos de los cuatro
servicios debe mostrar `127.0.0.1` cuando ya se haya adoptado este corte. `migrate`
y `seed` pueden aparecer terminados con código cero: son tareas de arranque, no
servidores permanentes.

```bash
docker compose exec -T backend alembic heads
```

```bash
docker compose exec -T backend alembic current
```

Estos dos comandos consultan, respectivamente, la revisión incluida en el código
y la aplicada a PostgreSQL; no ejecutan una migración. En el corte actual ambas
deben indicar `20261125_20`. Si difieren, conserve sus salidas y prepare la
actualización antes de usar nuevas funciones. No borre volúmenes ni ejecute un
ETL para resolver una diferencia de revisión.

```bash
curl --fail http://localhost:8000/api/v1/health/live
```

```bash
curl --fail http://localhost:8000/api/v1/health/ready
```

Después abra <http://localhost:5173> y <http://localhost:8000/docs>. Si cambió
puertos en `.env`, use esos valores. Las comprobaciones requieren que el entorno
ya esté iniciado y no lo reinician. No consumen una llamada LLM.

Reconstruir y recrear las bases puede interrumpir temporalmente las conexiones.
Hágalo en una ventana de actualización acordada, conservando los volúmenes y la
raíz criptográfica. La edición de documentación y la apertura de su PR no
ejecutan esa sustitución. Véase [SPR-06-04](specs/SPR-06-04-infraestructura-local-reproducible.md).

## 3. Primera ejecución en este computador (desarrollo autocontenido)

```bash
cd "/home/ceo/Proyectos/BI"
cp .env.example .env
```

Abre `.env` y reemplaza todas las claves `ChangeMe_*`. No uses esas claves de ejemplo fuera de desarrollo. Después ejecuta:

```bash
make bootstrap
```

El comando crea contenedores, red y volúmenes exclusivos del proyecto. PostgreSQL se publica en `55432` y SQL Server en `51433`; no usa ni modifica tus contenedores actuales.

Prueba:

```bash
curl http://localhost:8000/api/v1/health/live
curl http://localhost:8000/api/v1/health/ready
```

Abre <http://localhost:5173> y <http://localhost:8000/docs>.

### Registrar una credencial LLM cloud

Las API keys de OpenAI, Gemini, Groq, Anthropic y Qwen no se escriben en `.env`. Inicia sesión como una persona con `parameters.llm.write`, abre **Preparación del entorno > Configuración LLM**, guarda el proveedor, modelo y nivel de razonamiento, y usa **Registrar credencial**. Después de guardarla, la interfaz sólo mostrará **Credencial configurada** y permitirá reemplazarla, nunca consultarla. Para continuar con baja latencia se recomienda **Groq Cloud**, URL `https://api.groq.com/openai/v1`, modelo `openai/gpt-oss-120b` y razonamiento **bajo**. Si se usará Anthropic, seleccione **Anthropic Claude**: la pantalla propone `https://api.anthropic.com`, `claude-haiku-4-5-20251001` y razonamiento **mínimo**, adecuados para administrar un saldo reducido. Registre la clave prestada sólo en su instalación, pruebe la conexión y actívela; nunca comparta la clave en Git, capturas o documentos. El identificador puede cambiarse a `claude-sonnet-4-5-20250929` si la cuenta aún lo autoriza y la tarea justifica mayor costo. Para Gemini se recomienda comenzar con razonamiento **mínimo**.

FastAPI cifra el valor en PostgreSQL y genera automáticamente la raíz criptográfica en el volumen `secret_key_data`. Ambos elementos son necesarios para recuperar la credencial después de reiniciar. No copies ese volumen entre equipos ni lo publiques; cada instalación debe registrar sus propias claves desde la web. Gemini, Groq, Anthropic y Qwen requieren una API key propia por instalación; Ollama local no requiere credencial.

### Registrar y elegir las fuentes SQL Server

Inicia sesión con una persona que disponga de `connections.read`, `connections.write` y `connections.test`. Abre **Preparación del entorno > Conexiones de datos** y registra:

- nombre visible: `AdventureWorks local`;
- servidor: `sqlserver`;
- puerto: `1433`;
- base, usuario y contraseña definidos al crear la instalación;
- cifrado de transporte y confianza del certificado local activados para el entorno Docker académico.

Guarda, ejecuta **Probar conexión** y activa únicamente cuando la pantalla confirme **Sólo lectura validada**. La contraseña queda cifrada y no vuelve al navegador. Cambiar host, base, usuario u opciones invalida la prueba anterior y obliga a probar nuevamente.

Repite el registro para `WideWorldImporters local`, usando la base
`WideWorldImporters` restaurada en la misma instancia y su acceso de sólo lectura.
Ambas conexiones pueden permanecer habilitadas. El selector **Cambiar fuente** elige
el contexto de trabajo; no desactiva la otra conexión ni unifica sus datos.

Con la fuente elegida, selecciona **Actualizar metadatos**. FastAPI leerá únicamente catálogos de tablas, columnas, claves y relaciones; no extrae filas de ventas. La primera ejecución crea una instantánea y las siguientes reutilizan la misma versión mientras su hash no cambie. Abre **Preparación del entorno > Explorador de esquema** para buscar por esquema, tabla o columna y consultar el detalle técnico. Una conexión con instantáneas no puede eliminarse, porque sus capturas forman parte de la trazabilidad del análisis.

### Probar el asistente supervisado del Sprint 3

Antes de entrar en **Diseño y transformación BI > Asistente de datamart**, comprueba que la fuente seleccionada esté habilitada y probada, exista una instantánea vigente y una configuración LLM activa haya superado **Probar conexión**. La página Inicio muestra estos tres prerrequisitos para el mismo contexto.

1. Selecciona **Datamart de ventas** en el catálogo. Comprueba que se muestren preguntas de negocio y varias periodicidades, pero ninguna dimensión preseleccionada.
2. Comprueba el proveedor/modelo visible y confirma el envío de la necesidad y los metadatos estructurales si autorizas esa operación. No se envían filas ni credenciales. Si cambia el destino LLM, vuelve a confirmar; un borrador restaurado no conserva esta autorización.
3. Escribe una necesidad o usa **Sugerir necesidades con esta fuente**, incluso con el objetivo vacío. Revisa explicación, evidencia y limitaciones de cada sugerencia y elige explícitamente **Usar esta necesidad**. Esta acción no modifica las preguntas del catálogo.
4. Opcionalmente usa **Ayúdame a formular la necesidad** sobre tu texto. No adoptes una reformulación que cambie el objetivo comercial. Si no es utilizable, elige **Mantener mi redacción** y revisa el original; no es obligatorio utilizar una sugerencia de IA. Selecciona preguntas y periodicidad habilitadas y revisa la viabilidad del texto definitivo.
5. Revisa requisitos directos, derivables y pendientes. La interfaz diferencia referencia estructural comprobada, derivación candidata e interpretación propuesta por IA no ejecutable. La presencia de una columna no prueba que sus valores sean correctos o que el costo sea histórico. Un precio de venta no es un costo y una fecha sirve para agrupar, no como operando monetario. Confirma únicamente límites aceptables o corrige la necesidad; revisa también las explicaciones libres, aunque las referencias sean válidas. Cambiar texto, fuente, preguntas o período obliga a revisar nuevamente antes de generar conceptos y propuesta.
6. Genera el intento inmutable y revisa los conceptos, su explicación española y el origen técnico; excluye únicamente los que no representen la necesidad.
7. En la propuesta válida, abre **Personalizar propuesta**, retira o incorpora dimensiones, medidas o KPIs ya comprobados, cambia una agregación permitida y registra una justificación. Debe crearse otra versión enlazada, sin llamar nuevamente al LLM.
8. En **Versiones generadas**, confirma que el filtro inicial priorice las versiones por revisar, cambia a otros estados y recorre la paginación cuando exista más de una página.
9. Aprueba o rechaza una versión. Aprobar registra el contrato, pero no crea tablas ni ejecuta ETL automáticamente.
10. Ejecuta **Verificar evidencia** y confirma los cuatro controles estructurales antes de materializar.

Una persona con `copilot.catalog.write` puede abrir **Diseño y transformación BI > Catálogo analítico**, comprobar la fuente y administrar preguntas de negocio y periodicidades del dominio. El objetivo se escribe o adopta directamente en el asistente para cada análisis. No se parametrizan dimensiones: el LLM debe proponerlas desde la estructura de la fuente y la aplicación debe validarlas antes de mostrarlas. Guardar el catálogo afecta sólo propuestas nuevas de esa conexión; no borra ni reescribe versiones históricas ni catálogos de otras fuentes.

Para repetir la ampliación de necesidades, usa ambas fuentes y conserva por separado
la instantánea, el texto, preguntas/período, proveedor/modelo, evidencia, límites,
resultado y captura. Una revisión real exitosa acredita únicamente ese escenario.
No equivale a haber probado todos los modelos, idiomas o motores, ni sustituye un ETL
conciliado. El protocolo y los resultados están en
[`testing/auditoria-operativa-2026-10-03.md`](testing/auditoria-operativa-2026-10-03.md).

Si una propuesta anterior muestra **Compatibilidad entre versiones**, revisa los controles antes de tomar una decisión. Esa advertencia no significa que la fuente o las medidas sean incorrectas y **Verificar evidencia** nunca modifica el estado. Las aprobaciones retiradas por el comportamiento automático de versiones anteriores se restauran mediante la migración `20261001_18` sólo cuando existe una ejecución conciliada. Una retirada humana todavía puede restaurarse desde la pantalla con justificación y confirmación; no restaures una versión que muestre errores vigentes de referencias, contrato o semántica.

La interfaz separa claramente conceptos sugeridos por IA, referencias técnicas comprobadas, propuesta dimensional, personalización del analista, resultado de validación y decisión humana. No permite escribir SQL libre ni crear relaciones inexistentes.

En equipos que usan `qwen2.5:3b` por CPU, la interpretación puede tardar varios minutos. El parámetro web **Tiempo máximo del asistente** admite hasta 900 segundos y su valor inicial es 600. Los proveedores cloud suelen responder más rápido, pero **Probar conexión** realiza una generación mínima para detectar una clave válida cuyo proyecto no tenga acceso al modelo configurado.

El valor `OLLAMA_CONTEXT_LENGTH=4096` debe permanecer en `.env`. El contexto anterior de 2048 podía dejar sin terminar el JSON cuando el bloque de metadatos y la respuesta compartían la misma ventana. Después de cambiarlo se debe recrear únicamente Ollama; el volumen del modelo no se elimina.

### Probar la materialización y validación del Sprint 4

Con una propuesta aprobada y compatible, abre **Diseño y transformación BI > Datamart de ventas** en la misma fuente:

1. Confirma la versión recomendada o compara otra aprobación disponible.
2. Revisa los KPI sugeridos por IA, sus medidas, periodicidad, unidad y receta controlada.
3. Abre las transformaciones y confirma que ninguna requiera SQL libre. Las etiquetas españolas indican **Revisar en el paso 5**: no se aprueban antes de existir datos.
4. Confirma el plan y ejecuta una sola vez. La pantalla debe conservar el número de expediente y mostrar progreso o una causa recuperable.
5. En **Validar resultados**, comprueba filas de origen y destino, diferencia, tablas, KPI y calidad por tabla.
6. Si los importes muestran **moneda de origen**, usa **Comprobar divisa sin repetir el ETL**. El sistema sólo publicará un código ISO cuando encuentre una moneda única y trazable; una fuente mixta conservará la etiqueta genérica y explicará el problema.
7. Revisa la interpretación semántica. Corrige o excluye mapeos, escribe un comentario, confirma y publica. Los valores originales deben permanecer disponibles.
8. Abre el expediente desde **Expedientes recientes** y verifica que no se solicite repetir la carga. La misma propuesta y selección de KPI debe mostrar **Abrir expediente**, no otro botón de ejecución.

La primera prueba de referencia usó la propuesta 52 y la ejecución 6. La versión corregida del Sprint 5 usa la propuesta 54 y la ejecución 7: 121317 filas de origen y destino, diferencia cero, cinco tablas, 274914 unidades, 31465 pedidos, USD comprobado y 19820 clientes con nombre y tipo. Estos identificadores pertenecen a la instalación original; en otra máquina pueden cambiar, pero los controles y totales de AdventureWorks deben ser equivalentes.

### Probar la analítica, el copiloto y la reportería del Sprint 5

1. Abra **Análisis y decisiones > Analítica de ventas**. Debe aparecer una ejecución conciliada de la fuente elegida; confirme fuente, propuesta y expediente antes de comparar resultados.
2. Compruebe que **Clientes principales** muestre nombres descriptivos, no cuentas `AW...`.
3. Alterne **Vista ejecutiva** y **Vista analítica**; la segunda añade clientes, tablas de respaldo y trazabilidad.
4. Aplique año o territorio y verifique que KPIs, gráficos, hallazgos y exportaciones usen la misma selección.
5. En **Preguntar sobre estos resultados**, elija una pregunta sugerida. La respuesta debe incluir evidencia, advertencia, preguntas de seguimiento, proveedor y modelo.
6. Exporte PDF y Excel. PDF no debe cortar gráficos o tablas; Excel debe incluir Resumen y una hoja por visual visible, además de Trazabilidad en la vista analítica.

El chat envía al proveedor activo sólo agregados de la ejecución conciliada; no envía filas, nombres individuales como contexto libre, credenciales ni SQL. Si no existe una configuración LLM activa y probada, la pantalla conserva el dashboard y muestra un error accionable únicamente en el chat.

### Añadir la vista Nginx de entrega

Sin detener ni reemplazar los cuatro servicios de desarrollo:

```bash
make delivery-preview-up
```

Vite continúa en <http://localhost:5173> y el frontend compilado con Nginx queda en <http://localhost:8080>. Ambos usan la misma API en `8000` y los mismos volúmenes. Esta modalidad prueba la construcción del frontend, no sustituye la validación del entorno completo publicado.

### Alternativa local sin cuota cloud: Ollama

Ollama es una alternativa opcional para probar el contrato LLM sin una clave cloud. No inicia con `make bootstrap` ni `make up`; no tiene puerto publicado en el host y no reemplaza una configuración Gemini/Qwen que ya esté activa.

Desde la raíz del repositorio, en cada equipo que vaya a probarlo:

```bash
make ollama-up
make ollama-pull
make ollama-status
```

`make ollama-pull` descarga una vez `qwen2.5:3b` al volumen local `ollama_models`. Es el valor predeterminado por su agilidad y sus respuestas directas en español. Git no versiona ese volumen y CI/CD no descarga el modelo: por ello, después de clonar o actualizar el repositorio, cada programadora ejecuta el mismo comando en su equipo si desea usarlo. `qwen3:4b` queda disponible como alternativa de mayor capacidad si el equipo dispone de más recursos.

En la pantalla **Configuración LLM**, crear una configuración con:

| Campo | Valor |
|---|---|
| Nombre | Ollama local de prueba |
| Proveedor | Ollama local |
| URL de servicio | `http://ollama:11434` |
| Modelo | `qwen2.5:3b` |
| Estado inicial | Inactivo, para no sustituir otro proveedor activo |

Guardar y usar **Probar conexión**. La confirmación sólo será exitosa cuando el servicio y el modelo estén disponibles. Para detener el servicio conservando el modelo:

```bash
make ollama-down
```

No se necesita ni se debe crear `OLLAMA_API_KEY`. Las variables `OLLAMA_*` de `.env.example` sólo controlan imagen, modelo y límites locales; se pueden conservar con sus valores sugeridos.

## 4. Reproducir absolutamente todo desde cero en otra ruta

```bash
cd "/ruta/elegida/BI"
cp .env.example .env
make bootstrap
```

Durante el primer arranque, la imagen SQL Server descarga `AdventureWorks2022.bak` del release oficial de Microsoft, restaura la base y crea `bi_reader` con lectura y denegaciones explícitas de escritura. La descarga/restauración puede tomar varios minutos. Los siguientes arranques reutilizan el volumen.

Revisa el progreso:

```bash
docker compose logs -f sqlserver
```

Cuando todos los servicios estén `healthy`, prueba:

```bash
BACKEND_PORT=8000 FRONTEND_PORT=5173 ./scripts/verify-environment.sh
```

## 5. Compartir el repositorio en GitHub

Una sola vez:

```bash
cd "/home/ceo/Proyectos/BI"
gh auth status || gh auth login -h github.com
gh repo create NOMBRE_REPOSITORIO --private --source=. --remote=origin --push
```

Si las imágenes deben descargarse sin autenticación, cambia la visibilidad del repositorio y de cada paquete GHCR a pública desde GitHub. Si se mantienen privadas, cada usuario debe ejecutar `docker login ghcr.io` con un token que tenga `read:packages`.

Flujo habitual:

```bash
git switch develop
git pull --ff-only origin develop
git switch -c feature/nombre-cambio
# editar y verificar todo dentro de Docker
make verify
git add .
git commit -m "feat: descripcion breve"
git push -u origin feature/nombre-cambio
```

Abre un pull request hacia `develop`. CI valida Compose, código, pruebas y los trece PDF versionados: los entregables técnicos y de evidencia, el Capítulo III académico, la guía de formación y la adenda operativa de OpenAI. Para publicar una entrega, abre otro pull request de `develop` hacia `main`; sólo esa fusión activa CD y publica las cinco imágenes con las etiquetas `main` y `sha-*`. Una etiqueta Git `v1.0.0` produce además la imagen `v1.0.0`. Consulta `docs/git-workflow.md` para el procedimiento completo y las reglas de protección.

## 6. Levantar el entorno publicado en otra máquina (sin compilar)

La persona puede clonar el repositorio o descargar únicamente `compose.release.yaml` y `.env.release.example`. El proyecto de entrega tiene otro nombre, red, puertos y volúmenes, de modo que no reemplaza el ambiente de desarrollo.

```bash
cp .env.release.example .env.release
```

En `.env.release`, cambia todos los secretos `ChangeMe_*` y confirma:

```dotenv
IMAGE_PREFIX=ghcr.io/lfxas/prototipo-bi-ia
IMAGE_TAG=main
```

Luego:

```bash
make release-up
docker compose --env-file .env.release -f compose.release.yaml ps
```

La aplicación quedará en <http://localhost:8080> y su API aislada en <http://localhost:18000>. PostgreSQL y SQL Server de entrega se publican en `55433` y `51434`. Desarrollo puede seguir activo en `5173`, `8000`, `55432` y `51433`.

Ejecutar ambos ambientes completos duplica PostgreSQL, SQL Server y sus volúmenes; se recomienda disponer de memoria suficiente. Si sólo se necesita revisar el frontend compilado, usa `make delivery-preview-up` en lugar de iniciar el entorno GHCR completo.

Para fijar una entrega académica reproducible, usa una etiqueta inmutable:

```dotenv
IMAGE_TAG=v1.0.0
```

## 7. Detener, conservar o reiniciar datos

Detener conservando bases:

```bash
docker compose down
make release-down
```

Volver a levantar conserva los volúmenes y no restaura de nuevo.

Para reiniciar desde cero, primero confirma que no necesitas ningún dato y luego elimina sólo los volúmenes de este proyecto:

```bash
docker compose down --volumes
make bootstrap
```

La opción `--volumes` borra de forma irreversible las bases del proyecto Compose actual.

## 8. Actualizar otra máquina

Con código fuente:

```bash
git pull --ff-only
docker compose up --build -d
```

Con imágenes GHCR:

```bash
make release-up
```

Las migraciones se ejecutan como un paso controlado antes de iniciar una nueva versión del backend. La ampliación de necesidades requiere `20261003_19`, que agrega `app.business_need_reviews` sin cambiar propuestas ni datamarts existentes. Después se ejecuta el servicio `seed`, que actualiza sin duplicar el catálogo protegido de permisos, menús, rol administrador y cuenta inicial. Las cuentas temporales, auditoría, claves, configuraciones cloud y datos de negocio permanecen locales: nunca se copiará un volumen manualmente como mecanismo normal de despliegue.

La corrección del 4 al 6 de noviembre no añade migración de tablas ni exige
reiniciar volúmenes. Despliegue el backend de la versión aprobada por el flujo habitual;
repita la revisión previa de una necesidad nueva con `need-review-6`. Las evaluaciones
anteriores se conservan como evidencia pero no autorizan otra generación. Las propuestas
nuevas declaran `sales-bi-v8` y `compilation_rules_version=5`; las persistidas sin marcador
se verifican con reglas históricas 1; las que declaran 2, 3 o 4 conservan esas reglas. No agregue manualmente el marcador a un documento,
no cambie su huella ni repita un ETL sólo por actualizar el motor. La verificación y
repetición de aceptación se registran en
[QA del 4–5 de noviembre](testing/qa-postcierre-2026-11-04.md) y en la
[adenda del 6 de noviembre](testing/qa-postcierre-2026-11-06.md), cuyo cierre final
se registra por separado. El corte intermedio de reglas 4 preservó fuentes dimensionales seguras y
la fecha revisada, bloquean identidades dimensionales compuestas no admitidas o
fechas ambiguas y comprueban el denominador de promedios por documento. La cantidad
de KPI continúa siendo variable y su selección permanece supervisada. No se
modifican comandos, puertos ni volúmenes para esta corrección. Las reglas 5 añaden
la ruta exacta de FK custodiada por dimensión: expansión, ejecutor y procedencia
no pueden elegir roles distintos por el orden de metadatos o la longitud del camino.
Una ambigüedad requiere una elección explícita compatible con la necesidad revisada.
Los datos y huellas de versiones 1–4 no se migran ni se vuelven a materializar
sólo por actualizar. Los casos de aceptación nuevos bajo reglas 5 son AW 129/21
y WWI 131/22 en la instalación de auditoría; los IDs pueden variar en otra máquina.
Un nuevo ensayo de reglas 5 requiere propuesta y ETL propios.
Una propuesta o expediente preparado con reglas anteriores conserva su consulta,
pero no puede preparar o ejecutar otra carga: cree y apruebe una versión derivada
actual; no cambie manualmente el marcador ni elimine el historial.

Si se necesita repetir el catálogo sin reiniciar PostgreSQL, desde la raíz del repositorio se puede ejecutar:

```bash
make seed
```

La operación es idempotente. Para datos de demostración adicionales se incorporará una semilla opcional y anonimizada junto con la especificación del módulo que los consume; no se exportará una base de datos personal de una integrante del equipo.

Si se actualiza documentación o una especificación SDD, el procedimiento es el mismo: obtener la rama aprobada, ejecutar `make docs` si se modificó LaTeX y comprobar que `git status` sólo muestra los archivos esperados. No se vuelve a clonar el repositorio para cada cambio; se usa `git pull --ff-only` cuando no existen modificaciones locales pendientes.

## 9. Diagnóstico rápido

```bash
docker compose ps
docker compose logs --tail=200 backend
docker compose logs --tail=200 frontend
docker compose logs --tail=200 postgres sqlserver
docker compose --profile local-llm logs --tail=200 ollama
```

- API viva pero `ready` falla: revisa PostgreSQL, credenciales y puerto.
- SQL Server nunca queda saludable: revisa memoria, política de la clave SA y acceso a GitHub para descargar el `.bak`.
- Puerto ocupado: cambia `*_PORT` o `LOCAL_*_PORT` en `.env`.
- `5173` funciona y `8080` no responde: inicia la vista con `make delivery-preview-up` o la entrega completa con `make release-up`.
- GHCR responde `denied`: el paquete es privado o falta `docker login ghcr.io`.
- En ARM el inicio es lento: verifica que la emulación `linux/amd64` esté habilitada.
- La prueba de Ollama indica que falta el modelo: ejecuta `make ollama-pull` desde la raíz del repositorio y repite la prueba; el valor predeterminado es `qwen2.5:3b`, elegido para una respuesta local ágil. No copies el volumen de otra máquina.
- La asesoría pide confirmar el proveedor actual: revisa la configuración visible y renueva el consentimiento; no reutilices una autorización de otro destino.
- La generación pide revisar nuevamente la necesidad: el texto, preguntas, período o instantánea ya no coinciden con la evaluación guardada. Repite la revisión sobre el estado actual; no recuperes una huella antigua.
- Después de actualizar reglas a `need-review-6`, una evaluación anterior también requiere repetirse. Su registro se conserva, y esta revisión no cambia aprobaciones ni datamarts previos.
- Una cautela como «sin asumir moneda, utilidad ni composición fiscal» no solicita margen. Revisa también las preguntas seleccionadas: si una pide positivamente ese indicador, resuelve la contradicción editando la necesidad o desmarcando la pregunta pertinente; no aceptes un requisito falso sólo para continuar.
- Un ranking de sumas por producto, cliente o territorio es una operación sobre una medida, una dimensión y una ruta verificadas; no necesita una columna llamada ranking. Comprueba esas dependencias y no aceptes como disponible una operación sólo por su etiqueta. Percentiles y puntuaciones arbitrarias siguen fuera del contrato.
- Al aprobar, HTTP 409 puede indicar que el borrador usa un prompt o reglas anteriores. Regenera o personaliza para obtener una versión hija con las reglas actuales; conserva el original. No añadas un marcador manual ni edites huellas. Consultar una propuesta ya aprobada no exige repetir su ETL.
- Un requisito usa precio de venta como costo o mezcla fecha e importe en una derivación: no lo aceptes como resuelto. El asesor puede pedir una corrección acotada al mismo proveedor; si no la resuelve, conserva la limitación y modifica o excluye sólo el requisito que no quieras analizar.
- El paquete de metadatos supera el presupuesto: no se envía un esquema truncado. Ajusta el alcance admitido o documenta la limitación; no presupongas que un proveedor diferente elimina el límite del producto.

## 10. Evidencias para la tesis

Conserva por versión:

- SHA del commit y etiqueta Git;
- etiquetas/digest de las cinco imágenes GHCR;
- salida de CI;
- versión de AdventureWorks (`AdventureWorks2022`);
- hash del respaldo descargado, cuando se congele la beta;
- resultados de pruebas y migraciones aplicadas.
- para la asesoría de necesidades: fuente/instantánea, objetivo final, preguntas,
  periodicidad, proveedor/modelo, clasificación, referencias, límites y resultado real
  separado de las pruebas simuladas; nunca una credencial o fila de negocio.

## 11. Cerrar el ciclo CI/CD en Azure

La alternativa recomendada para la demostración académica es Azure for Students: aporta crédito temporal sin exigir tarjeta a estudiantes elegibles. No equivale a alojamiento gratuito permanente; se debe configurar presupuesto, alertas y apagado automático.

Flujo previsto:

1. crear por infraestructura como código una VM Ubuntu x64 de 2 vCPU y 8 GiB;
2. instalar Docker y el complemento Compose mediante inicialización reproducible;
3. crear el ambiente protegido `production` en GitHub;
4. autenticar GitHub Actions con Azure mediante OIDC, sin secreto de cliente persistente;
5. después de CI y aprobación, desplegar una etiqueta `vX.Y.Z` de GHCR;
6. ejecutar sondas HTTP y conservar SHA, digest y evidencia del despliegue;
7. apagar o desasignar la VM cuando no se use para proteger el crédito.

La activación de la cuenta, creación de recursos y configuración OIDC están pendientes. No se incorporará un workflow que falle por secretos inexistentes antes de completar esos prerrequisitos.

## Configurar OpenAI desde la plataforma

1. Abrir Preparación del entorno > Configuración LLM con permiso de administración.
2. Crear una configuración de proveedor **OpenAI**, URL
   `https://api.openai.com/v1`, modelo `gpt-6-luna`, razonamiento **Bajo**.
   Es el preset económico final; Sol medio se usó en los dos ensayos completos.
   Consulte la tabla de costos y evidencia antes de cambiar a un modelo más caro.
3. Registrar la API key directamente en el panel de credencial. No pegarla en
   documentación, terminales compartidos, Git, capturas o chats.
4. Probar conexión: se realiza una solicitud mínima sin datos del negocio. La
   credencial configurada por sí sola no demuestra acceso al modelo ni saldo.
5. Activar cuando la prueba sea satisfactoria. Esta acción sustituye al proveedor
   activo para toda la aplicación; las propuestas y datamarts existentes se conservan.
6. En el asistente, autorizar de nuevo el destino y validar la necesidad con los
   metadatos de la fuente seleccionada antes de generar.

El modelo se puede editar según acceso de la organización. `gpt-6.2-astra` es una
alternativa de mayor capacidad y costo; no se activa automáticamente tras un error.
El uso de Responses no requiere Assistants API, embeddings, un índice vectorial ni
acceso de escritura al origen. Los créditos de suscripción elegibles deben estar
vinculados a la organización de esa API key. Revisar saldo, vencimiento y consumo
en el panel de OpenAI: la aplicación BI no consulta información de facturación.

La sesión nueva dura 60 minutos por defecto. Desde **Parámetros > Duración de la
sesión (minutos)** una persona autorizada puede elegir de 15 a 240 minutos. El
valor se consulta en cada inicio de sesión y sólo afecta tokens nuevos. No hay
renovación por actividad. `JWT_ACCESS_TOKEN_MINUTES=60` es el respaldo de entorno;
el parámetro web activo tiene precedencia. No hace falta editar el archivo privado
de entorno para operar esta opción.

La incorporación de OpenAI y duración de sesión del 25 de noviembre sí incluye la
migración `20261125_20`, a diferencia de la corrección del 4 al 6 de noviembre.
Primero compare `alembic heads` y `alembic current` mediante las comprobaciones
anteriores. Si coinciden, no hace falta aplicar otra migración. Si PostgreSQL
está atrasado, programe la actualización de la versión aprobada: el servicio
`migrate` aplica las revisiones antes del backend. Esta revisión documental no
ejecuta `upgrade`, `seed` ni recreación alguna. La revisión `20261125_20` sólo
agrega el parámetro si no existe y conserva el valor elegido previamente; el
seed contiene la misma definición para instalaciones limpias. No se borran
volúmenes ni se reemplazan claves. Los tokens ya emitidos conservan su vencimiento
anterior; cerrar e iniciar sesión permite usar la duración nueva.

### Capacitación y sustitución de una instalación portable

El [manual completo de 272 páginas](manual-usuario/edicion-20261125/LEEME_PRIMERO.md)
incorpora los cambios del 25 de noviembre. Para un traslado limpio posterior, usar
la [guía de comandos manuales](instalacion/portable-20261125/Guia_actualizacion_BI_portable.pdf)
y los TXT separados de Ubuntu y Windows/WSL. Se distinguen imágenes, código montado,
volúmenes, cifrado y configuración privada; las retiradas se limitan al BI antiguo
del equipo receptor identificado. La guía no construye el paquete ni acredita una
instalación remota. El paquete del 17 de noviembre conserva su corte anterior.
