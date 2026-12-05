# Flujo Git del prototipo

## Objetivo

Separar el trabajo diario de las entregas demostrables:

```text
feature/*, fix/*, docs/*, chore/*
                  |
                  v  pull request + CI + revisión
               develop  (integración y rama predeterminada)
                  |
                  v  pull request de promoción + CI + revisión
                 main    (versión estable y publicación GHCR)
```

`develop` y `main` son las únicas ramas permanentes. Las ramas creadas por Dependabot son temporales y normales: cada una representa una propuesta automática de actualización y desaparece al cerrar o fusionar su pull request.

## Trabajo diario

1. Actualizar `develop` y crear una rama enfocada:

   ```bash
   git switch develop
   git pull --ff-only origin develop
   git switch -c feature/descripcion-corta
   ```

2. Antes de implementar una capacidad funcional, crear o actualizar su especificación en `docs/specs/` siguiendo [`docs/sdd-workflow.md`](sdd-workflow.md). Las correcciones puramente editoriales pueden documentar la justificación directamente en el pull request.

3. Implementar y verificar dentro de Docker:

   ```bash
   make verify
   ```

4. Registrar el cambio con Conventional Commits y publicarlo:

   ```bash
   git add .
   git commit -m "feat: descripcion breve"
   git push -u origin feature/descripcion-corta
   gh pr create --base develop --fill
   ```

5. Fusionar sólo después de CI verde, una aprobación y conversaciones resueltas. Se recomienda `Squash and merge` para las ramas de trabajo. El PR debe enlazar la especificación y declarar la evidencia ejecutada.

Prefijos admitidos:

- `feature/*`: funcionalidad nueva;
- `fix/*`: corrección;
- `docs/*`: documentación;
- `chore/*`: infraestructura, dependencias o mantenimiento;
- `hotfix/*`: corrección urgente que parte de `main`; después debe incorporarse también a `develop`.

## Promoción a una entrega

1. Confirmar que `develop` está estable y que `make verify` termina correctamente.
2. Abrir un pull request con base `main` y origen `develop`:

   ```bash
   gh pr create --base main --head develop \
     --title "release: version candidata" \
     --body "Promoción probada de develop a main."
   ```

3. Exigir CI verde, una aprobación y conversaciones resueltas.
4. Fusionar mediante un commit de merge para conservar la relación entre ambas ramas. La actualización de `main` activa CD y publica las cinco imágenes en GHCR.
5. Para una entrega formal, crear una etiqueta `vX.Y.Z` sobre el commit aprobado de `main`.

No se desarrollan funcionalidades directamente en `main` ni se fusiona una rama de trabajo saltándose `develop`.

## Desarrollo guiado por especificaciones (SDD)

SDD no sustituye Git, CI ni las revisiones. Es la regla que determina **qué debe construirse y cómo se comprobará** antes de tocar el código. Para cada capacidad nueva se crea una especificación versionada con: problema, alcance, exclusiones, actores, reglas, datos, API o interfaz afectada, seguridad, criterios de aceptación y estrategia de prueba. La especificación se revisa en el mismo PR o en un PR documental previo, según el tamaño del cambio.

La secuencia obligatoria es:

1. Crear `docs/specs/SPR-XX-nombre.md` desde la plantilla.
2. Acordar y versionar los criterios de aceptación antes de implementar.
3. Crear la rama de trabajo desde `develop` y enlazar la especificación en el PR.
4. Implementar pruebas y código para satisfacer esos criterios; actualizar arquitectura, decisiones y manual si el cambio lo requiere.
5. Ejecutar `make verify`, solicitar revisión y fusionar hacia `develop`.
6. Registrar el resultado, evidencia y cualquier desviación en la bitácora; una promoción `develop -> main` sigue siendo el único camino de entrega estable.

La guía, índice y plantilla se encuentran en [`docs/sdd-workflow.md`](sdd-workflow.md) y [`docs/specs/`](specs/README.md).

## Protecciones en GitHub

`develop` y `main` tienen protección activa: impiden force-push y eliminación, exigen pull request, una aprobación, conversaciones resueltas y ocho controles de CI con la rama actualizada. La administración conserva una excepción únicamente para recuperación; cualquier uso debe justificarse en la bitácora.

CI se ejecuta sobre pull requests y pushes a ambas ramas. El control `Validate branch flow` acepta trabajo hacia `develop` y exige que toda promoción hacia `main` tenga origen `develop`. CD se ejecuta únicamente sobre `main` y etiquetas `v*`.

## Relación entre ramas y ambientes

Las ramas controlan el ciclo del código, no crean por sí solas servidores permanentes:

- un cambio de `feature/*` o `fix/*` se prueba mediante contenedores efímeros de CI;
- `develop` mantiene la integración candidata y puede ejecutarse localmente con `compose.yaml`;
- un pull request `develop -> main` vuelve a ejecutar CI;
- al fusionarse en `main`, CD publica cinco imágenes con etiquetas `main` y `sha-*`;
- una etiqueta `vX.Y.Z` publica una versión inmutable que puede fijarse en `.env.release`.

En una computadora pueden convivir el proyecto de desarrollo `bi-ia-prototype` y el proyecto de entrega `bi-ia-prototype-release`, porque usan redes, volúmenes y puertos anfitrión diferentes. La vista Nginx ligera (`make delivery-preview-up`) es una alternativa para probar sólo el frontend compilado sin duplicar las bases.

## Dependabot

Dependabot abre sus pull requests contra la rama predeterminada `develop`. Las actualizaciones npm menores y parches se agrupan; los saltos mayores de versión no se proponen como actualización rutinaria porque requieren revisar compatibilidad y migraciones. Las alertas de seguridad siguen tratándose por separado.

Un pull request automático se revisa igual que cualquier otro: no se fusiona si CI falla. Si un grupo mezcla versiones incompatibles, se cierra explicando la causa y se actualizan las reglas para que el problema no se repita.

### Mantenimiento de PR antiguos y comprobación de sus controles

Antes de aprobar un PR antiguo, compruebe qué versión está evaluando GitHub.
La base debe ser `develop` y el head debe corresponder al cambio actualizado,
sin perder mejoras del producto. Ejecute las consultas desde la raíz del clon.
En los ejemplos, sustituya `NUMERO_PR`, `SHA_HEAD` e `ID_EJECUCION` por los
valores comprobados; no son nombres de ramas ni valores para copiar literalmente.

```bash
gh api repos/LFXAS/prototipo-bi-ia/pulls/NUMERO_PR --jq '{base: .base.ref, base_sha: .base.sha, head: .head.sha}'
```

```bash
gh api repos/LFXAS/prototipo-bi-ia/git/ref/heads/develop --jq '.object.sha'
```

Compare `base_sha` con la referencia vigente y anote el `head` exacto. Una base
anterior puede ser normal si `develop` acaba de avanzar: primero actualice la
rama del PR, resuelva sus diferencias conservando el producto y repita las
pruebas. No restaure archivos antiguos para hacer desaparecer un conflicto.
Si, después de esa actualización, GitHub mantiene una instantánea de base antigua
que no corresponde al estado esperado, puede refrescarse explícitamente la misma
base, sin cambiar el destino ni sus protecciones:

```bash
gh api --method PATCH repos/LFXAS/prototipo-bi-ia/pulls/NUMERO_PR -f base=develop
```

Esta operación se reserva para una discrepancia comprobada; no sustituye la
actualización de la rama ni demuestra que las pruebas hayan pasado. Consulte de
nuevo base y head. Una aprobación invalidada por cambios posteriores necesita
otra revisión; no se reutiliza como aprobación vigente.

Antes de fusionar, revise tanto los controles obligatorios como el estado global:

```bash
gh pr checks NUMERO_PR --repo LFXAS/prototipo-bi-ia --required
```

```bash
gh pr view NUMERO_PR --repo LFXAS/prototipo-bi-ia --json headRefOid,mergeStateStatus,statusCheckRollup
```

```bash
gh api repos/LFXAS/prototipo-bi-ia/commits/SHA_HEAD/check-runs --jq '.check_runs[] | {nombre: .name, estado: .status, resultado: .conclusion, suite: .check_suite.id}'
```

Si aparecen suites distintas para el mismo head, identifique sus ejecuciones y
contraste en GitHub los controles marcados como obligatorios (`isRequired`).
**Una ejecución cancelada no siempre puede ignorarse.** El PR #56 tuvo dos suites
del mismo head: una correcta y otra cancelada creada después. Ocho controles
cancelados seguían siendo obligatorios y el estado global indicaba `FAILURE`,
aunque `gh pr checks --required` mostraba sólo aprobados.

En ese caso se repitió únicamente la ejecución cancelada `47575333363`, sin otro
push, cambios de protección ni fusión administrativa. Su intento 2 terminó con
ocho controles correctos, el estado agregado pasó a `SUCCESS` y el PR pudo
fusionarse normalmente. Iniciar una repetición no acredita éxito: debe comprobarse
su resultado. Para un caso equivalente, sólo después de confirmar la causa:

```bash
gh run rerun ID_EJECUCION --repo LFXAS/prototipo-bi-ia
```

```bash
gh run view ID_EJECUCION --repo LFXAS/prototipo-bi-ia --json headSha,status,conclusion,event,url
```

Vuelva a comprobar head, base, controles obligatorios y resultado global. Apruebe
cuando los requisitos vigentes correspondan al estado que se va a integrar y las
pruebas hayan terminado correctamente. Repetir un workflow sin un diagnóstico no
resuelve un fallo de código ni autoriza omitir la revisión.
