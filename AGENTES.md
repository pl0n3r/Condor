# Condor — capa local para agentes

> **Protocolo global obligatorio:** https://github.com/pl0n3r/factory/blob/main/PLAN-AGENTES.md
>
> **Núcleo operativo Factory v1:** https://github.com/pl0n3r/factory/blob/v1/agentes/NUCLEO.md
>
> Este archivo contiene solo la capa propia de Condor. Si una regla local contradice una decisión activa de `decisiones.yml` o el protocolo global, gana la fuente de mayor precedencia.

## 1. Fuentes de verdad locales

- `decisiones.yml`: decisiones activas del dueño, normativas y verificadas por Factory.
- Código fusionado en `main` + pruebas: implementación actual.
- `ESPECIFICACIONES.md`: decisiones durables de producto y arquitectura.
- Issue #1: Roadmap canónico, cronológico y acumulativo.
- Issues/PR activos: alcance ejecutable.
- `README.md`: snapshot del deploy/candidato vigente.
- `GLOSARIO.md`: términos técnicos explicados para negocio.
- `docs/`: documentación especializada.

No convertir AGENTES.md en Roadmap, changelog ni copia del núcleo Factory.

## 2. Arranque específico de Condor

Además del arranque definido por Factory:

1. comprobar el SHA exacto de `main`;
2. revisar Issue #1 y el Issue reservado;
3. comprobar PRs abiertos y colisiones de archivos;
4. revisar `Validar`, Sonar/CodeQL/CodeRabbit y el observer del SHA relevante;
5. confirmar el estado productivo separado del estado de CI;
6. si producción deja de estar GREEN, priorizar su recuperación antes de trabajo dependiente.

La coordinación canónica se consume desde Factory v1. Las ramas normales siguen siendo `trabajo/issue-N` y una reserva stale se recupera sobre el mismo Issue/rama.

Todo Issue y todo PR que cree un agente debe nacer **clasificado en el mismo acto de creación** con exactamente una etiqueta de tipo, una de prioridad y una de estado; añade también todos los roles profesionales que apliquen. Incluye las etiquetas en el propio comando de creación (`--label` cuando uses `gh`); no crees el ítem primero para etiquetarlo después.

## 3. Contexto técnico

| Elemento | Contrato |
| --- | --- |
| Producto | Condor App / Condor |
| Dominio | https://www.condorapp.com.co |
| Mercado / locale | Colombia / es-CO |
| Moneda por defecto | COP |
| Backend | PHP 8.5 + Symfony 7.4 LTS |
| Datos | MariaDB/MySQL-compatible + Doctrine |
| Admin | React + TypeScript + Vite |
| Público/SEO | Twig/Symfony SSR |
| Hosting | Hostinger shared hosting |
| E2E | Playwright / Chromium |
| Fase actual | `construccion` |

Evitar procesos Node permanentes y Docker como requisito del runtime mientras Hostinger shared hosting sea la plataforma. Mantener portabilidad y secretos fuera del repositorio.

## 4. Arquitectura y producto

- servidor como autoridad final de validación y autorización;
- multi-tenancy como invariante testeada, no filtro de UI;
- relaciones de negocio como datos estructurados;
- Doctrine/consultas parametrizadas;
- transacciones y locking cuando varias escrituras/concurrencia puedan romper invariantes;
- migraciones explícitas, expand-compatible y seguras ante despliegues parciales;
- frontend y backend evolucionan por vertical slices reales;
- mobile-first, accesibilidad y estados loading/empty/error/permission-denied;
- superficie pública sobria, corporativa y premium, sin sacrificar SSR/SEO/rendimiento.

Las decisiones funcionales nuevas viven en `ESPECIFICACIONES.md`, no aquí.

## 5. CI: Factory común + extensión Condor

Factory v1 provee el núcleo común de:

- CI base;
- coordinación;
- etiquetas;
- política de decisiones/revisiones;
- releases.

Condor conserva como extensión local mientras sigan aportando cobertura propia:

- clasificador selectivo de cambios;
- validación documental y gobierno local;
- contratos e integración;
- TypeScript/build;
- auditorías npm/Composer;
- análisis estático PHP con PHPStan nivel 8 + baseline versionada;
- backend PHP/MariaDB;
- backup + restauración real;
- Playwright/runtime;
- observer y transición productiva hasta el slice de deploy/rollback #227.

El check agregado `Validar` debe exigir el CI Factory y los gates locales aplicables. Un check `skipped` solo cuenta cuando el clasificador o el contexto demuestra que no aplica.

Antes de un push que toque PHP o tooling:
- `vendor/bin/phpstan analyse --configuration=phpstan.neon.dist --no-progress --memory-limit=1G` debe quedar limpio contra la baseline vigente.
- `vendor/bin/rector process --dry-run --no-progress-bar` debe quedar limpio para el alcance configurado y es gate obligatorio de CI; ampliar sus paths/reglas solo en lotes pequeños, revisados y con regresión.
- La baseline de PHPStan representa deuda heredada, no permiso para añadir errores nuevos.

## 6. Versionado y entrega

Fuente canónica: `config/version.php`.

- cada deploy productivo identificable usa versión humana;
- incremento normal pre-1.0: patch;
- no reutilizar una versión para dos deploys distintos;
- 1.0.0 requiere decisión explícita del dueño;
- versión y SHA son identidades complementarias;
- una PR deploy-bound contiene su versión objetivo antes de gates finales.

Estados: IMPLEMENTADO → VALIDADO EN CÓDIGO → DESPLEGADO → VALIDADO EN PRODUCCIÓN. Merge/CI verde nunca equivalen automáticamente a producción.

README representa solo el candidato/deploy vigente y se actualiza cuando el PR es el siguiente candidato serial.

## 7. Producción en Hostinger

Condor está en **CONSTRUCCIÓN** mientras no existan usuarios finales o datos reales a conservar como operación de negocio.

D-054 gobierna la convergencia de esquema:

- solo migraciones versionadas, aditivas/expand-compatible;
- dry-run/allowlist;
- backup exitoso previo;
- opt-out `CONDOR_AUTO_MIGRATE=0`;
- migrate + recheck antes de tocar caché;
- si backup o validación fallan, se falla cerrado.

Hostinger preserva `var/cache/prod` entre builds y no ofrece post-deploy nativo (Issue #144). `public/index.php` usa `ContainerRecovery` para la primera solicitud afectada y el cron `*/5 * * * * scripts/post-deploy.sh` cubre el resto.

Antes de OPERACIÓN REAL, el dueño debe declarar explícitamente el cambio y `CONDOR_PRODUCTION_STAGE=live`.

Siempre requieren autorización explícita: SQL/migraciones destructivas, borrado irreversible, rotación de secretos reales y cambios DNS/infra irreversibles o sin rollback razonable.

## 8. Carga y coordinación con varios agentes

- No hacer polling de checks, comentarios ni workflows: una lectura del CI tras entregar el PR y nuevos chequeos solo por hito verificable.
- Agrupar los pushes por bloque lógico y evitar comentarios de progreso sin resultado.
- La capacidad se decide por **claims de archivo disjuntos** y **reserva V3 válida**: **sin tope fijo de agentes por repo**. Se pueden despachar simultáneamente tantas hojas elegibles como tengan claims de archivos concretos sin solapamiento; nunca reservar un directorio completo ni un archivo ya reclamado. Cada trabajo mantiene su reserva y sigue las puertas de Coordinación.
- Pausar el despacho de trabajo nuevo cuando el **cupo restante de la API de GitHub** sea inferior a **1200 solicitudes** o si el **PLAN-AGENTES global** fija un **límite menor**, que **prevalece**. No usar el cupo como excusa para saltar el interruptor global, límites operativos ni los gates de CI.
- La telemetría CI se muestrea una vez por hora; no dispara una corrida por cada CI ni duplica artifacts para el mismo run.
- Relay de Sonar exclusivamente manual: SonarCloud ya publica Quality Gate nativo.

## 9. Roadmap, incidentes y handoff

Issue #1 es el único Roadmap activo; los comentarios registran hitos macro, no micro-logs.

Ante fallo productivo o CI determinista: separar código, deploy, esquema, configuración, caché/container y estado persistente; empezar read-only; confirmar causa antes de mutar; corregir mínimo; repetir la superficie fallida; añadir regresión cuando exista un límite estable.

Antes de transferir trabajo:

- dejar Issue/PR con estado, evidencia y siguiente acción;
- conservar/transferir/liberar el UUID correctamente;
- indicar el SHA relevante de `main`;
- no afirmar producción validada sin observer/smoke real.

<!-- factory-principios-sync:start -->
## Principios de construcción de la fábrica

> Guía declarativa derivada de Factory #1082. Prevalecen el núcleo v1, `PLAN-AGENTES.md`, las reglas locales más estrictas y las puertas de autoridad vigentes. Esta plantilla no otorga permisos de ejecución ni certifica su propagación a consumidores.

### Regla 0 — paralelismo seguro y demostrable

Maximizar paralelismo seguro: descomponer en hojas con dependencias reales y claims de archivos concretos. La Coordinación debe comprobar reservas V3, rutas disjuntas, dependencias y SHA; una lease ajena mantiene exclusividad. Un diff momentáneo, una promesa de editar otro hunk o un snapshot incompleto no autorizan claims solapados.

### Principio 1 — cola saludable sin fabricar trabajo

Si la cola de los siete repositorios no tiene hojas `estado: disponible`, inventariar bloqueos y aplicar la escalera de despacho: nunca crear readiness ficticio, reservas ficticias ni `NO_WORK` sin evidencia global. Mantener distintos `disponible`, `reservado`, `bloqueado`, `planificado`, `en revisión` y `requiere recuperación`, y conservar causas y condiciones de salida verificables.

### Principio 2 — hojas pequeñas, acotadas y reversibles

Dividir los épicos en hojas por archivo con AC ejecutables, bajo riesgo y reversión explícita. Preparar módulos puros build-ahead y fakes deterministas cuando un gate real impida avanzar; un fake no demuestra producción, accesos, cifrado real ni operación de un proveedor.

### Principio 3 — arbitraje por archivo y colisiones verdaderas

Declarar claims exactos por archivo, nunca dar por libre un directorio o un archivo por observar solo parte del diff. `README.md`, `config/version.php`, `package.json`, `package-lock.json` y demás lockfiles son colisiones reales hasta demostrar una integración serializada con autorización. Ante diff incompleto, SHA cambiado, leases desconocidas o conflicto: UNKNOWN y fallar cerrado; ni los hunks disjuntos habilitan escrituras paralelas en un mismo archivo.

### Principio 4 — estados, gates y evidencia terminal

`planificado` no equivale a `bloqueado`, una puerta humana no es un bloqueo técnico y `available` no equivale automáticamente a ready. `UNKNOWN` nunca es `GREEN`; un PR abierto o un workflow `success` no demuestran agentes activos ni disponibilidad de producción. Verificar CI exact-HEAD y la evidencia terminal de gates operativos, incluida `VALIDATED_IN_PRODUCTION` cuando el protocolo D-043 la exige.

### Principio 5 — autonomía de construcción, no autoridad de producción

En fase `construccion`, el agente titular implementa y **fusiona por squash su propio PR** cuando esté listo, sin aprobación independiente ni segunda cuenta, solo si el PR no es `DRAFT`, conserva la reserva V3 y claims legítimos, el `HEAD exacto` y `main` están reconciliados, todos los checks obligatorios están terminales verdes y no existen `CHANGES_REQUESTED` ni hilos bloqueantes. La puerta `freeze` de Factory#921, los gates operativos Factory#912/D-043/D-059, las protecciones de rama y cualquier estado `UNKNOWN` prevalecen sobre el verde parcial; un bloqueo exige motivo concreto y no una prohibición genérica de merge. En fase `live` no se fusiona automáticamente. La preparación por sí sola no autoriza merges, activación, go-live ni publicación automática; el squash solo se ejecuta tras verificar todos los requisitos de D-069. Esta regla también aplica a PRs de código de release/seguridad/política en construcción, pero no abre la puerta de publicación ni mueve `Factory@v1`.

Las puertas humanas para gasto/dinero, nuevas credenciales o secretos, datos reales de clientes, proveedores/condiciones legales, privacidad vigente, borrados irreversibles, publicación de releases y salida a live permanecen vigentes. No usar `--admin`, saltar tests ni deducir producción verde de un merge.

### Principio 6 — contrato canónico antes de reservar

Antes de `/tomar`, definir `### Contexto`, `### Alcance`, `### Fuera de alcance`, `### Criterios de aceptación` y `### Contrato ejecutable`, con `[AC-NN]`, pruebas o checks ejecutables y marcador `factory-acceptance` coherente. Un `factory-plan-task` declara owner, roles, paths exactos y `depends_on`; no se escribe código antes de recibir UUID V3 y rama canónica de Coordinación.

### Principio 7 — presupuesto de API compartido

Los agentes comparten presupuesto GitHub y deben usar lecturas acotadas, snapshots frescos y evitar polling de CI. Consultar `rate_limit`: con menos del 20 % disponible, aplazar sondeos prescindibles y no suponer que las 5.000 solicitudes/hora siguen libres. El presupuesto desconocido nunca se interpreta como permiso de gasto o lectura ilimitada.

### Principio 8 — verificar código y evidencia antes de declarar brechas

Antes de reabrir, duplicar, liberar o cerrar trabajo, leer `main` exacto, criterios, paths, PRs integrados y carreras; si el contrato ya está satisfecho, reconciliarlo sin fabricar tareas. No inventar `APPROVED`, HEALTH, porcentajes de utilización, backup restaurado, READY ni go-live: ante prueba ausente o contradictoria, UNKNOWN y fail-closed.

### Límite explícito del template

Este texto no sincroniza ni modifica consumidores, no constituye aprobación humana o revisión independiente y no activa el orquestador. Ningún cambio queda listo para merge sin checks terminales verdes del HEAD exacto, reserva V3, protección de rama y autoridad comprobadas; en `construccion` no se exige revisión independiente ni segunda cuenta según D-069. Release, `Factory@v1`, despliegue y live conservan sus puertas propias. Se prohíben acceso a datos reales, gasto, compra, credenciales, permisos nuevos y borrados irreversibles sin su puerta legítima.
<!-- factory-principios-sync:end -->
