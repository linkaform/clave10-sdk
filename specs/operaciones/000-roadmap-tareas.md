# Roadmap — Módulo de Tareas (Operaciones)

> **Tipo:** documento de referencia (no es una spec implementable; no lleva Status)
> **Date:** 2026-12-10
> **Fuente:** [`fuentes/modulo-tareas-clave10.md`](fuentes/modulo-tareas-clave10.md) — "SPEC: Módulo Independiente de Gestión de Tareas (Clave10)"
> **Base construida:** [`001-base-comun-y-tareas.md`](001-base-comun-y-tareas.md)

---

## Visión

Tareas es el motor único del trabajo operativo de Clave10. Recibe tareas manuales y tareas que nacen en otros módulos:

- Incidencias
- Rondines
- Auditorías e Inspecciones
- Más adelante, Ticket y Orden de Servicio

Las tareas se asignan a un empleado, a un rol (bolsa de tareas por ubicación) o a un contratista. Cada tarea tiene:
- SLA por prioridad.
- Pausas justificadas que no castigan el SLA.
- Escalamiento.
- Cierre con evidencia.
- Un historial auditable. Nunca se borra: se descarta con motivo.

La fuente original pide todo eso de una vez. Aquí se parte en specs cortas y verificables, como la 001, y se adapta a los patrones que ya existen en los repos.

## Decisiones tomadas (2026-12-10)

1. **Correctiva y Preventiva son un Tipo dentro de Tareas.**
   - Tipo: `tarea | correctiva | preventiva`, más un campo de causa raíz.
   - Por qué:
     - La pestaña Tareas de Incidencias ya trabaja así.
     - La fuente original lo pide.
     - Evita un segundo form con la misma base común.
   - **Qué cambia en el plan de la 001:**
     - Desaparece la spec de Acción Correctiva como form aparte.
     - Ticket y Orden de Servicio siguen siendo specs propias y pasan a ser *orígenes* de tareas.
2. **El Supervisor es un rol del catálogo Rol.**
   - Es el rol que ya se asigna a cada empleado en el grupo Roles de *Configuracion Areas y Empleados*.
   - Una configuración de Tareas dice qué roles son de supervisor.
   - El supervisor ve las tareas de sus ubicaciones, descarta, aprueba reprogramaciones y recibe escalamientos.
   - El mismo catálogo sirve para la bolsa por rol. Rol y ubicación son un solo modelo de permisos, y es el que ya usa el resto de Clave10.
3. **Incidencias: solo las nuevas.**
   - Las tareas nuevas de una incidencia se crean en el form Tareas con origen incidencia.
   - Las que ya viven en el grupo "Tareas" de la incidencia quedan como **solo lectura**.
   - No se migran.
4. **Se cierra la 001 como base** (lo construido funciona) y se sigue con este roadmap.
5. **Orden:**
   - La bolsa por rol va **antes** que Incidencias. El modal de Incidencias ya permite asignar a un Rol, y moverlo a Tareas sin bolsa quitaría esa opción mientras tanto.
   - Tres cosas que la fuente no trae entran como fases propias: verificación de eficacia, exportar y recurrencia.

## Adaptaciones al patrón de la casa

La fuente describe un contrato genérico. Se implementa con lo que ya usa Clave10:

| La fuente pide | Se hace con | Referencia |
| --- | --- | --- |
| REST `/api/v1/tasks/...` | Opciones de `tareas_sdk.py` + blueprint de Sanic (mismo contrato, otra forma) | `lkf-sanic-apps/addons/operaciones/routes.py`, `lkf-sanic-apps/app/modules/operaciones/items/scripts/Operaciones/tareas_sdk.py` |
| Lock con Redis para el *claim* | `update_one` condicional en Mongo, `patch_multi_record` que confirma y reversa si falla. Ya está probado en Rondines; no hay Redis en el stack | `claim_group_rondin`, `lkf-sanic-apps/addons/accesos/service.py:7916` |
| Worker/cron de escalamiento y recordatorios | Airflow "Bob" con `LKFRunScript` hacia una opción de `tareas_sdk.py` | `close_rondines.py` (`addons/modules/accesos/items/scripts/Accesos/`), `subscribe_cron` (`linkaform_api/linkaform_api/utils.py:1720`), `lkf-claude/knowledge/patterns/airflow_linkaform_integration.md` |
| Notificaciones | Correo con la forma "Envío de correos". Bandeja y push van con la fase móvil | `send_email_by_form` (`addons/lkf_addons/addons/base/app.py:409`), `lkf-claude/knowledge/patterns/send_email.md` |
| Rol del usuario | Grupo Roles de Configuracion Areas y Empleados | `get_roles_usuario` (`lkf-sanic-apps/addons/accesos/service.py:721`) |
| Ubicaciones del usuario | Grupo Áreas de Configuracion Areas y Empleados | `get_ubicaciones_permitidas` (`lkf-sanic-apps/addons/employee/app.py:235`) |
| Ubicación / Área física | Catálogos del módulo location | `addons/lkf_addons/addons/location/items/catalogs/Ubicaciones/{ubicaciones,areas_de_las_ubicaciones}.xml` |

## Fases

| Spec | Contenido | Depende de |
| --- | --- | --- |
| [001](001-base-comun-y-tareas.md) | Base: form, lista, panel, alta, edición, estatus, comentarios, multimedia, filtros | — |
| [002](002-modelo-y-ciclo-de-vida.md) | Modelo y ciclo de vida (incluye supervisor por rol) | 001 |
| 003 | Bolsa por rol y "Tomar tarea" | 002 |
| 004 | Crear desde Incidencias y otros módulos | 003 |
| 005 | Verificación de eficacia de correctivas | 004 |
| 006 | Exportar a Excel y PDF | 004 |
| 007 | SLA y reprogramación con aprobación | 002 |
| 008 | Recurrencia (tareas programadas) | 003, 007 |
| 009 | Escalamiento y recordatorios | 007 |
| 010 | Tablero de supervisor y métricas | 003, 007 |
| 011 | Contratistas | módulo contratistas en master, 003 |
| 012 | App móvil | 003 |
| [013](013-tipos-con-campos-propios.md) | Tipos de tarea con campos propios (primer caso: solicitudes de apoyo de Seguridad) | 002 |

Cada fase se vuelve su spec `NNN-slug.md` cuando le toca, con el formato de la 001. Lo de abajo es su alcance de alto nivel y lo que ya se sabe; las preguntas abiertas se resuelven al escribir la spec.

### 002 — Modelo y ciclo de vida

Spec completa en [`002-modelo-y-ciclo-de-vida.md`](002-modelo-y-ciclo-de-vida.md):
- Campos: tipo, causa raíz, ubicación, área física y especialidad.
- Estatus: Asignada, En progreso, En espera, Completada y Descartada.
- Pausa con motivo, descarte con motivo y cierre con evidencia.
- Tiempos y eventos.
- Supervisor por rol y visibilidad por ubicación.

### 003 — Bolsa por rol y "Tomar tarea"

- **Alcance:**
  - Asignación Empleado | Rol (Contratista queda para la 011).
  - Estatus **Disponible**.
  - Bolsa = tareas Disponibles cuyo rol está entre los del usuario y cuya ubicación está entre las suyas.
  - Solo toma de la bolsa quien tiene la key `operaciones`, por la misma regla de la 002 para el Responsable.
  - Tomar tarea: claim atómico. Si otro la tomó primero, regresa **409** y la lista se refresca.
  - Liberar a la bolsa, con comentario obligatorio: desde Asignada o En progreso, solo si la tarea tiene rol.
  - Reanudar una tarea En espera de vuelta a la bolsa (el `devolver_al_pool` de la fuente), además de reanudarla con el mismo ejecutor.
  - Supervisor: asignar directo una tarea Disponible a una persona, y descartarla desde Disponible.
  - Eventos `tomada` y `liberada`, que usa la métrica de tareas liberadas (010).
  - Vistas **Disponibles** (tarjetas con "Tomar tarea") y **Mis tareas** (acciones rápidas).
  - Los tipos de solicitud de la 013 dejan de caer a un responsable por defecto y caen a la bolsa de un rol.
- **Reutiliza:**
  - El patrón de `claim_group_rondin`.
  - `get_roles_usuario`.
  - `get_ubicaciones_permitidas`.
  - El catálogo Rol (`addons/lkf_addons/addons/base/items/catalogs/Base/rol.xml`).
- **Criterio de la fuente (CA-01):** dos usuarios con el mismo rol y ubicación toman la misma tarea a la vez. Solo uno queda como ejecutor; el otro recibe 409.
- **Preguntas:**
  - ¿También "asignar al responsable en turno", con `get_active_guards_in_location` (`service.py:495`)?
  - Al crear, ¿una tarea de rol se puede asignar directo a una persona sin pasar por la bolsa?

### 004 — Crear desde Incidencias y otros módulos

- **Alcance:**
  - Origen extendido:
    - `incidencia`, `rondin`, `auditoria`, `inspeccion` y `programada`.
    - Se conservan `ticket` y `orden_servicio`.
    - `accion_correctiva` deja de usarse.
  - Folio del origen.
  - `create_tarea` con origen: ubicación y área heredadas.
  - Listado por origen.
  - Componente reutilizable: el modal de alta con origen prellenado, más un bloque "Tareas de este registro".
  - **Incidencias web:**
    - "Nueva Tarea" crea en el form Tareas.
    - La pestaña muestra las tareas del form y, aparte y solo lectura, las del grupo viejo.
- **Reutiliza:**
  - `TareaFormModal` y `TareaPanel` (`clave10/src/components/Operaciones/`).
  - La pestaña actual (`clave10/src/components/incidencias/incidencia-detalle.tsx`) y su modal (`clave10/src/components/modals/add-accion-correctiva.tsx`).
- **Cómo convive con la app:**
  - La app móvil sigue escribiendo el grupo viejo hasta la 012 o un cambio puntual de app.
  - El web debe seguir mandando el grupo **intacto** en `update_incidence` (`service.py:15305`). Hoy reescribe la incidencia completa.
- **Preguntas:**
  - Quien ve la incidencia, ¿ve todas sus tareas o solo las suyas? La recomendación es todas, solo para leer.
  - ¿Rondines, Auditorías e Inspecciones entran en la misma spec o una por módulo?
  - Al crear desde Incidencias, ¿qué va en Título? La fuente solo tiene descripción, y el modal de Incidencias solo pide "Tarea".
  - ¿Qué pasa con el form "Acciones Correctivas" de inspección hotelera (`addons/lkf_addons/addons/inspeccion_hoteleria/items/forms/Auditorias/acciones_correctivas.xml`, sin script)?

### 005 — Verificación de eficacia de correctivas

ISO 45001 10.2: después de una acción correctiva se revisa que haya sido eficaz.

- **Alcance:**
  - Solo aplica a tipo correctiva, una vez Completada.
  - Son **campos de verificación, no un estatus nuevo**, así que no se toca la máquina de la 002:
    - estado (`pendiente | eficaz | no_eficaz`)
    - fecha programada (N días después de completar, configurable)
    - quién verificó y cuándo
    - comentario y evidencia
  - "No eficaz" genera una correctiva nueva ligada (origen = la tarea anterior).
  - Faceta o vista "Por verificar".
- **El recordatorio** de la verificación llega con la 009.
- **Preguntas:**
  - ¿Plazo por default?
  - ¿Verifica el supervisor, el creador o ambos?
  - ¿"No eficaz" reabre la tarea o siempre crea una nueva?

### 006 — Exportar a Excel y PDF

- **Alcance:**
  - **Excel** de la lista con los filtros actuales, siguiendo `clave10/src/lib/incidencias-excel.ts`.
  - **PDF** de una tarea con plantilla de LinkaForm: datos, origen, evidencias, comentarios e historial. Sigue a `get_pdf_incidencia` (`addons/lkf_addons/addons/accesos/app.py:7955`).
- **Pregunta:** ¿también un PDF de la lista?

### 007 — SLA y reprogramación

- **Alcance:**
  - Catálogo de políticas de SLA:
    - ubicación (opcional, si no aplica a todas)
    - prioridad
    - tiempo máximo de adopción (min)
    - tiempo de resolución (h)
  - Fechas:
    - **Fecha objetivo SLA**: calculada al crear e inmutable. El modal la muestra en solo lectura en cuanto se elige la prioridad.
    - Fecha compromiso: arranca igual a la objetivo.
    - El creador no impone fechas; un supervisor sí.
  - Reprogramación:
    - Media/baja: automática con motivo, suma `reprogramaciones_count`.
    - Alta/crítica: solicitud que aprueba el supervisor (form de solicitudes de reprogramación y bandeja de aprobaciones).
  - **SLA neto** = (completada − creada) − tiempo pausado.
- **Criterio de la fuente (CA-02):** una pausa por CAPEX de 15 días no castiga el SLA.
- **Preguntas:**
  - ¿Qué pasa si una cuenta no tiene políticas? ¿Hay defaults por prioridad?
  - ¿Cuentan horas hábiles o naturales?

### 008 — Recurrencia (tareas programadas)

- **Alcance:**
  - Plantillas de tareas programadas:
    - tipo (típicamente preventiva), ubicación, área, especialidad
    - asignación a empleado o rol
    - prioridad
    - frecuencia y anticipación
  - Pausar y reanudar la programación.
  - Origen `programada` + id de la plantilla.
- **Reutiliza el motor existente:**
  - Forma "Programar Tareas" (`addons/lkf_addons/addons/base/items/forms/Base/Config/programar_tareas.xml`, su workflow corre `addons/modules/base/items/scripts/Base/schedule.py`).
  - `Schedule.get_schedule_config` y `Schedule.schedule_task` (`addons/lkf_addons/addons/base/app.py:2969`, `:3131`).
  - Airflow Bob y `update_cron`.
  - Así lo hace Rondines.
- **Diseño:**
  - El DAG usa `LKFRunScript` hacia una opción de `tareas_sdk.py` que crea la tarea con todas las reglas (SLA, eventos, visibilidad), en lugar de `CreateRecord` directo.
  - Bob descarta sin avisar los parámetros que no estén declarados (`lkf-claude/knowledge/patterns/airflow_script_params.md`).
- **Preguntas:**
  - ¿Se reutiliza el form "Programar Tareas" de base o se hace uno propio de operaciones?
  - Si la ocurrencia anterior sigue abierta, ¿se crea igual o se salta?

### 009 — Escalamiento y recordatorios

- **Alcance:**
  - Matriz de escalamiento:
    - ubicación (obligatoria) y especialidad (opcional; vacía = fallback)
    - nivel 1-3 y responsable interno
    - avisos: adopción vencida, y ± horas alrededor del vencimiento
  - Cron en Airflow que busca la regla con fallback y avisa.
  - Recordatorios:
    - "fecha próxima revisión" de las tareas en espera
    - verificación de eficacia (005)
  - Avisos por correo.
- **Criterio de la fuente (CA-03):** sin regla para la especialidad, se usa la de la ubicación sin especialidad.
- **Pregunta:** ¿hace falta SMS (Twilio ya existe: `send_sms`, `linkaform_api/linkaform_api/utils.py:1522`)?

### 010 — Tablero de supervisor y métricas

- **Tablero:** filtros por ubicación y especialidad, alertas de tareas sin tomar y bandeja de aprobaciones de reprogramación.
- **Métricas individuales:**
  - completadas
  - % en tiempo (SLA neto)
  - tiempo promedio de ejecución
  - % con evidencia
  - tareas liberadas
- **Métricas operativas:**
  - tiempo promedio en bolsa
  - vencidas sin tomar
  - distribución por motivo de espera
- **Criterio de la fuente (CA-04):** una descartada no afecta el % de cumplimiento. Las métricas salen de los eventos de la 002.

### 011 — Contratistas

- **Alcance:**
  - Asignar a una empresa contratista, que sus usuarios puedan tomar.
  - El escalamiento **siempre** avisa al responsable interno (CA-03).
- **Depende del módulo contratistas:**
  - Hoy está en `staging`, sin catálogo de empresas.
  - Sus empleados pueden tener usuario de LinkaForm con `empresa_id` (`lkf-sanic-apps/addons/accesos/contratistas_empleados.py`).
  - Los menús de usuario contratista siguen pendientes.

### 012 — App móvil

- **Alcance:**
  - En clave10-app: Disponibles, Mis tareas, cierre con foto.
  - Llegada por la Bandeja (CouchDB), como Rondines.
  - Claim sin conexión con su manejo de conflictos (`claim_group_on_sync`, `split_group_rondin` en `service.py`).
  - La pestaña Tareas de Incidencias en la app pasa al form Tareas.
- **Lo que ya existe:**
  - Bandeja (`clave10-app/app/db/syncDatabase.ts`).
  - Bolsa de rondines por grupo.
- **No existe:** push propio de la app; el hook de Expo no está conectado.

### 013 — Tipos de tarea con campos propios

Spec en [`013-tipos-con-campos-propios.md`](013-tipos-con-campos-propios.md) (aprobada; implementada en la rama `operaciones-tareas` y pendiente de la verificación de sus criterios). Nace de un cliente (Chubb) que pide apoyo a Seguridad en un Excel y no sale del orden de las demás fases. Desde 2026-12-15 los tipos de solicitud y sus campos viven en la cuenta de ese cliente (forma en `modules` y clase `operaciones_service.py`, rama `chubb`); lo genérico conserva solo el mecanismo.

- **Alcance:**
  - Tipos nuevos de Tarea con campos propios que cada cuenta habilita en Configuración de Tareas. Primer caso: Investigación, Análisis de zona, Análisis carretero y Otro.
  - Responsable, prioridad y título por defecto; el solicitante edita mientras la solicitud está Asignada y no la opera.
  - Informe como archivo al cerrar.
  - Pantalla Solicitudes con la llave `solicitudes`, además de Tareas.
- **Por qué en la misma forma:** el SDK no hereda entre módulos, un override por cuenta de `tareas.xml` es un fork que estas fases seguirán cambiando, y una forma de solicitud aparte con la tarea por origen duplica registros y pantallas.
- **Con la 003:** el responsable por defecto de cada tipo pasa a ser un rol (la bolsa).
- **Con la 004:** si una solicitud llegara a generar varias tareas o a pedir folio o estatus propios, el camino es la forma de solicitud aparte con origen.

## Backlog (sin fase todavía)

- Centro de notificaciones en la web (hoy solo hay toasts).
- Escanear el QR del área al cerrar una tarea (Áreas ya tiene TagId/QR).
- Ticket y Orden de Servicio como specs propias (orígenes de tareas).
- Unificar con Tareas otros conceptos parecidos:
  - El form "Acciones Correctivas" de inspección hotelera.
  - `mantenimientos_de_activos` de contratistas.
  - El seguimiento de Fallas.

## Riesgos transversales

| Riesgo | Mitigación |
| --- | --- |
| Cada instalación o reinstalación del form Tareas deja el folio sin contador: `xml_to_json` convierte `<suffix />` en None y LinkaForm solo arma el folio con suffix vacío. Varias fases cambian el form | Mientras tanto, re-guardar Options > Folio en LinkaForm tras cada instalación, con Next = el último folio emitido (el instalador lo deja en 1 y se repetirían los folios que ya existen). Arreglar el instalador es una tarea aparte, porque cambia a todos los forms con folio configurado (por ejemplo, `pase_de_entrada` empezaría a numerar) |
| `_patch` de Tareas reescribe el registro completo sin comparar versión; con más acciones (pausar, liberar, aprobar) crece el riesgo de pisarse | Control optimista contra `updated_at` desde la 002; el claim usa el patrón atómico de Rondines |
| Incidencias convive con la app vieja, que sigue escribiendo el grupo "Tareas" de la incidencia | El web manda el grupo intacto; el grupo se muestra solo lectura; la app cambia en la 012 o en un ajuste puntual |
| Escribir directo a Mongo (claim) no dispara workflows ni deja versión | Igual que `claim_group_rondin`: el `update_one` solo reserva, y el `patch` por API confirma (y reversa si falla) |
| Las políticas de SLA, roles de supervisor y matriz son datos por cuenta | Cada spec define qué pasa cuando faltan (defaults o error claro) |
