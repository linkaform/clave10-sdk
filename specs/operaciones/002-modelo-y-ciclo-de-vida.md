# SPEC operaciones-002 — Tareas: modelo operativo y ciclo de vida

> **Status:** Approved
> **Depends on:** operaciones-001 (implementada en la rama `operaciones-tareas`)
> **Date:** 2026-12-10
> **Objective:** Llevar el form y el flujo de Tareas al modelo de la spec fuente ([`fuentes/modulo-tareas-clave10.md`](fuentes/modulo-tareas-clave10.md)):
> - tipo (tarea, correctiva, preventiva), causa raíz, ubicación, área física y especialidad;
> - el ciclo Asignada → En progreso ⇄ En espera → Completada, o Descartada;
> - tiempos y eventos auditables;
> - un supervisor por rol que ve las tareas de sus ubicaciones.

---

## Por qué existe esta spec

La 001 dejó la base: form, lista, panel, alta, edición, comentarios, multimedia y filtros. El roadmap ([`000-roadmap-tareas.md`](000-roadmap-tareas.md)) parte la spec fuente en fases, y esta va primero porque todas las demás cuelgan de ella:
- la bolsa por rol;
- las tareas desde otros módulos;
- el SLA;
- las métricas.

Todas necesitan el modelo, los estatus y la visibilidad que se fijan aquí.

Todavía no hay bolsa (llega en la 003): en esta spec toda tarea tiene ejecutor.

## Alcance

**Dentro:**

- **Campos nuevos en el form Tareas:**
  - Tipo y Causa raíz.
  - Lugar (Ubicación y Área física) y Especialidad.
  - Datos de pausa y de descarte.
  - Fotos de cierre.
  - Tiempos.
- **Campos que cambian:**
  - Estatus.
  - Fecha compromiso y Fecha cierre (pasan a datetime).
  - El grupo Comentarios, que gana Evento y Detalle.
- **Catálogo Especialidades** en el módulo `operaciones`, con semilla.
- **Form Configuración de Tareas.**
  - Un registro por cuenta, con los roles de supervisor.
  - Las fases siguientes agregan aquí su configuración.
- **Estatus y transiciones.** Asignada, En progreso, En espera, Completada y Descartada, con acciones que llevan datos: pausar, completar y descartar.
- **Supervisor.**
  - Es un rol del catálogo Rol que la configuración marca como supervisor.
  - Ve, edita, reasigna y descarta las tareas de sus ubicaciones.
  - Descartar es solo del supervisor.
- **Visibilidad.** Creador, ejecutor y supervisor de la ubicación de la tarea.
- **Ubicaciones del header.** La lista se acota con el selector de ubicaciones del header, como Incidencias.
- **Eventos.** Cada acción deja un evento estructurado; de ahí salen el Historial y, en la 010, las métricas.
- **Control optimista.** Una escritura sobre una versión vieja del registro se rechaza.
- **Front.**
  - El modal gana Tipo, causa, lugar y especialidad.
  - El panel tiene acciones por estatus con sus diálogos e historial con eventos.
  - La lista gana columnas y filtros nuevos.
- **Migración** de las tareas de prueba de la cuenta seguridad.
- **Pruebas automatizadas** de la tabla de transiciones y de los permisos, como pide la fuente (Fase 2).

**Fuera de alcance (fases del roadmap):**

- Estatus Disponible, bolsa por rol, Tomar tarea y Liberar (003).
- Origen distinto de `manual` y crear desde otros módulos (004).
- Verificación de eficacia (005).
- Exportar (006).
- SLA, fecha objetivo y reprogramación (007).
- Recurrencia (008).
- Escalamiento, recordatorios y notificaciones (009).
- Tablero de supervisor y métricas (010).
- Contratistas (011).
- App móvil (012).

## Modelo de datos

Form Tareas en `addons/lkf_addons/addons/operaciones/items/forms/Operaciones/tareas.xml`. Los `field_id` nuevos se generan al editar el form y se fijan en el XML y en `operaciones/model.py`. No se inventan aquí.

Al tocar el XML se sube `updated_at` y la versión de `description`.

```text
Se quedan como están
  Folio, Título (req.), Descripción, Prioridad (req.), Fotos, Evidencias, Origen tipo, Origen id
  Responsable      catálogo empleados con Id de Usuario: es el EJECUTOR de la tarea

Cambian
  Estatus          asignada | en_progreso | en_espera | completada | descartada   (default asignada)
                   antes: pendiente | en_proceso | completada | cancelada
  Fecha compromiso date -> datetime; sigue opcional y la pone a mano quien crea, hasta el SLA (007)
  Fecha cierre     date -> datetime; la fija el backend al pasar a Completada o Descartada
  Comentarios      el grupo agrega Evento (select) y Detalle (texto JSON); ver "Eventos"

Nuevos
  Tipo             radio tarea | correctiva | preventiva, requerido, default tarea
  Causa raíz       texto largo ("¿Qué la causó?")
  Lugar            bloque de catálogo Áreas de las Ubicaciones (módulo location), igual al
                   "Lugar del incidente" de Incidencias: Ubicación (663e5c57f5b8a7ce8211ed0b)
                   requerida y Área opcional, filtrada por la marca de Tareas como en Incidencias
  Especialidad     catálogo nuevo Especialidades (módulo operaciones), opcional
  Tomada en        datetime; la primera vez que la tarea pasa a En progreso
  Pausada desde    datetime; se llena al pausar y se limpia al reanudar
  Tiempo pausado   entero en segundos, default 0; al reanudar suma (ahora - pausada desde)
  Motivo de espera select capex | compras | refaccion | paro_planta | permiso_externo | otro
  Próxima revisión date; requerida al pausar
  Motivo de descarte        select riesgo_eliminado | duplicada | cambio_alcance | no_aplica
  Justificación de descarte texto largo; requerida al descartar
  Fotos de cierre  images; "tiene evidencia" se deriva de que no esté vacío (no es campo)
```

**Catálogo Especialidades** (`operaciones/items/catalogs/`):
- Un campo Especialidad, más Estatus activa/inactiva.
- La semilla sigue el patrón `*_data.xml` (mapping + spreadsheet), como `base/items/catalogs/Base/rol_data.xml`.
- Semilla: Mantenimiento, Obra Civil, Soldadura, Pintura, Eléctrico, Sistemas, Limpieza, Seguridad Patrimonial y EHS.
- La hoja de la semilla se crea en Google Sheets con las columnas Especialidad y Estatus, compartida por enlace como la de Rol. Es "Clave10 - Semilla Especialidades (Tareas)", creada el 2026-12-10 en el Drive del usuario.

**Áreas para Tareas.** El campo "Utilizar Area en" del form Áreas de las Ubicaciones (`location/items/forms/Ubicaciones/areas_de_las_ubicaciones.xml:1323`) y de su catálogo:
- Gana la opción `tareas`, junto a `incidencias`.
- El Área del Lugar usa la misma regla que Incidencias (`get_areas_por_uso`, `lkf-sanic-apps/addons/location/service.py:234`): si la ubicación tiene áreas marcadas para Tareas, ofrece solo esas; si no tiene ninguna, ofrece todas.
- Cada cuenta marca sus áreas cuando quiera acotar la lista.

**Form Configuración de Tareas** (`operaciones/items/forms/Operaciones/`):
- Un registro por cuenta.
- Grupo **Roles supervisores**, con el catálogo Rol de base (`base/items/catalogs/Base/rol.xml`) y, en cada renglón, el campo **Administrador** (radio Sí/No, `6b1b8c369fde6f79787f40c9`) que marca al rol como administrador. Vacío es No.
- Si hay más de un registro, el backend usa el más reciente.

**Eventos.** El grupo Comentarios hace de log. Cada renglón lleva Tipo (`usuario | sistema`), Autor, User ID y Fecha, y ahora también Evento y Detalle:

```text
Evento   creada | iniciada | pausada | reanudada | completada | descartada |
         reasignada | editada | comentario
Detalle  JSON con los datos del evento, p. ej.
         pausada:    {"motivo": "compras", "proxima_revision": "2026-12-20"}
         reanudada:  {"segundos_pausada": 86400}
         reasignada: {"de": {"user_id": 15996, "name": "Francisco Márquez"}, "a": {...}}
         completada: {"fotos": 2}
         descartada: {"motivo": "duplicada"}
```

- Un comentario de usuario lleva `Evento = comentario`.
- Los renglones que ya existen (de la 001) no tienen Evento. El panel los sigue mostrando por su texto.
- El comentario opcional de una acción (iniciar, pausar, reanudar, completar o reasignar) se guarda como un renglón de usuario aparte, con `Evento = comentario`, justo después del evento. El evento no lo lleva.
- `creada` lleva `{"tipo": "correctiva", "responsable": {"user_id": 10, "name": "..."}}`. `reasignada`, además de `de` y `a`, lleva el `estatus` en que quedó la tarea.
- `get_tarea` regresa `events[]` con los renglones del sistema (los nuevos con su Evento y Detalle, los de la 001 solo con su texto) y `comments` con todos los renglones.

**Transiciones** (el backend rechaza cualquier otra con 409):

```text
asignada    -> en_progreso (iniciar) | en_espera (pausar) | descartada (descartar)
en_progreso -> en_espera (pausar) | completada (completar) | descartada (descartar)
              | asignada (al reasignar a otro ejecutor)
en_espera   -> en_progreso (reanudar) | descartada (descartar)
completada  -> (ninguna: final)
descartada  -> (ninguna: final)
```

**Reglas de cada acción:**
- **Iniciar.** Si `Tomada en` está vacía, se llena.
- **Pausar.**
  - Exige Motivo de espera y Próxima revisión (hoy o después). El comentario es opcional.
  - Llena Pausada desde.
- **Reanudar.**
  - Suma la pausa a Tiempo pausado, limpia Pausada desde y regresa a En progreso.
  - Motivo y Próxima revisión se conservan como dato de la última pausa.
- **Completar.**
  - El comentario de cierre y las Fotos de cierre son opcionales.
  - Llena Fecha cierre.
- **Descartar.**
  - Solo el supervisor.
  - Exige Motivo y Justificación.
  - Llena Fecha cierre.
- **Reasignar.**
  - Solo en Asignada, En progreso o En espera.
  - Desde En progreso regresa a Asignada; desde Asignada y En espera conserva el estatus.
  - Deja un evento `reasignada`.
  - Es la única forma de cambiar al responsable: editar la tarea con otro responsable se rechaza (400).
- **Editar datos.**
  - Solo mientras la tarea está abierta (Asignada, En progreso o En espera). Una Completada o Descartada se queda como está (409).
  - Solo cambia lo que llega. Deja un evento `editada` con los campos que cambiaron y no escribe nada si no cambió ninguno.

**Quién puede hacer qué** (cualquier otro usuario recibe 403, y un supervisor de solo lectura también cuando intenta cambiar algo):

| Acción | Creador | Ejecutor | Supervisor de la ubicación | Supervisor de solo lectura |
| --- | --- | --- | --- | --- |
| Ver | sí | sí | sí | sí |
| Comentar | sí | sí | sí | no |
| Editar datos | sí | sí | sí | no |
| Iniciar, pausar, reanudar, completar | sí | sí | sí | no |
| Reasignar | sí | sí | sí | no |
| Descartar | no | no | **sí** | no |

**Supervisor:**
- Es el usuario que tiene, en el grupo Roles de su registro de *Configuracion Areas y Empleados*, alguno de los roles de "Roles supervisores".
- **Administrador** es el rol al que Configuración de Tareas le pone Administrador = Sí en su renglón de "Roles supervisores". Quien tiene uno es supervisor y, además, supervisa **todas las áreas** de sus ubicaciones aunque no las tenga asignadas; el permiso de solo lectura sí le aplica. **No** cuenta el nombre del rol: uno que se llame "Administrador" y no esté marcado es un rol más. (`es_rol_administrativo`, que decide por el texto "admin" y usa Accesos, ya no interviene en Tareas.)
- **Sus ubicaciones** son las de su grupo Áreas en ese mismo registro (`get_ubicaciones_permitidas`, `lkf-sanic-apps/addons/employee/app.py:235`). De ese grupo salen también dos límites, por ubicación y tal como los entrega esa función:
  - **Permiso.** Si todos sus renglones de la ubicación son de *solo lectura* (`escritura` en falso), la supervisa solo para **ver**: sus tareas le aparecen, pero no las cambia, no las comenta ni las descarta (403). Si además es creador o responsable de una, esa relación vale para lo suyo, salvo descartar, que sigue siendo del supervisor con escritura.
  - **Áreas.** Si sus renglones de la ubicación traen áreas (`sin_limite` en falso), la supervisa **solo en esas áreas**: no ve las tareas de otra área de la ubicación, y una tarea **sin área** solo la ve quien tiene la ubicación completa.
- Hoy la lectura de roles vive en Accesos (`get_roles_usuario`, `lkf-sanic-apps/addons/accesos/service.py:721`). Esta spec la reutiliza desde Tareas sin cambiar su comportamiento en Accesos. Por ejemplo, se sube a `Employee` y Accesos la sigue llamando igual.

**Responsable:**
- En pantalla se sigue llamando "Responsable". En el modelo es el ejecutor.
- Solo puede serlo un empleado con la key `operaciones`. `get_tarea_options` ofrece solo a esos; la consulta es la misma que usa `list_users_menu_items` (`addons/modules/base/items/scripts/Base/menus_admin.py:398`).
- Crear, editar o reasignar a alguien sin la key se rechaza con 400.
- Así nadie recibe una tarea que no puede ver. Quien no usa la web, como un guardia, podrá recibir tareas cuando llegue la app móvil (012), que revisará esta regla.
- Los catálogos Empleados y Especialidades se leen con la credencial de la cuenta **solo en nombre de quien tiene la key `operaciones` o es administrador (el rol marcado en Configuración de Tareas)**; quien no, los lee con su propio JWT y la plataforma decide qué ve. Del empleado, `get_tarea_options` regresa solo `user_id` y `name`: ninguna pantalla pide su correo.

Rutas en `lkf-sanic-apps` y opciones de `tareas_sdk.py`. Esta spec agrega o cambia:

```text
list_tareas        + locations[] (ubicaciones del header); facets nuevos: type, location, area, specialty
get_tarea          + type, root_cause, location, area, specialty, taken_at, paused_since,
                     paused_seconds, wait_reason, next_review, discard_reason, discard_justification,
                     closing_photos, events[], can { start, pause, resume, complete, discard, reassign,
                     edit, comment }
get_tarea_options  + types, locations (las del usuario), areas por ubicación, specialties,
                     wait_reasons, discard_reasons, is_supervisor; users { user_id, name } sin correo
create_tarea       + type, root_cause, location (req.), area, specialty
update_tarea       + type, root_cause, location, area, specialty
start_tarea        { id, comment? }
pause_tarea        { id, wait_reason, next_review, comment? }
resume_tarea       { id, comment? }
complete_tarea     { id, comment?, closing_photos[] }
discard_tarea      { id, discard_reason, justification }
reassign_tarea     { id, responsible, comment? }
```

- `change_status` de la 001 se reemplaza por las acciones de arriba. Su único consumidor es el front de la 001, que no está en producción y cambia en esta misma spec.
- El bloque `can` lo calcula el backend, para que el front no repita las reglas de quién puede hacer qué.

**Control optimista.**
- Toda escritura manda el `updated_at` que leyó.
- Si el registro cambió desde entonces, el backend responde **409** ("La tarea cambió, vuelve a cargarla") y no escribe.
- Así se evita que `_patch`, que reescribe el registro completo, pise un cambio ajeno.
- Aplica a editar, a las seis acciones y a los comentarios. El alta no lo necesita.
- `get_tarea` y cada escritura regresan el `updated_at` vigente; el cliente lo manda tal cual (ISO, con milisegundos). Sin `updated_at`, o con uno que no se entiende, la respuesta es 400.
- El orden de las validaciones de una acción es: la tarea es visible (404 o 403), quien llama puede hacerla (403), la versión (400 o 409), el estatus (409) y los datos (400).

**Alta.**
- Obligatorios: título, responsable (con la key de Tareas), ubicación y prioridad. Tipo es `tarea` si no llega.
- La ubicación debe existir en Áreas de las Ubicaciones. El área, si viene, debe ser de esa ubicación; se acepta cualquiera de sus áreas, esté o no marcada para Tareas, porque las tareas que lleguen de otros módulos (004) traen la del origen.
- No se exige que la ubicación sea de las del usuario: eso lo ofrece el selector, no el backend.
- La Fecha compromiso acepta `AAAA-MM-DD HH:MM`. Con solo la fecha vale el final de ese día, que es cuando vence una tarea sin hora.

## Plan de implementación

```
Front: reutilizar componentes existentes y avisar antes de crear uno nuevo (si es crítico, pedir permiso).
Back: reutilizar cuidando backward compatibility; no cambiar entradas ni salidas de funciones que otros
llaman sin revisar antes quién las usa.
```

1. **Catálogo y configuración (addons).**
   - Catálogo Especialidades con su semilla, y form Configuración de Tareas, en el módulo `operaciones`, con `install_order`. Antes se crea la hoja de la semilla.
   - Opción `tareas` en "Utilizar Area en" del form y el catálogo Áreas de las Ubicaciones (módulo `location`), subiendo `updated_at` y versión.
   - Instalar en seguridad, capturar un registro de configuración con un rol supervisor y marcar algunas áreas para Tareas.
   - Prueba: el catálogo muestra la semilla, el registro de configuración existe y hay áreas con "Utilizar Area en: Tareas".
2. **Form Tareas (addons).**
   - Campos nuevos y cambiados según el modelo; subir `updated_at` y versión.
   - Reinstalar y **volver a guardar Options > Folio** en LinkaForm, con Next = el último folio emitido (el instalador lo deja en 1).
   - Prueba: capturar una tarea a mano con lugar y especialidad, y que salga con folio TA-.
3. **Sanic: lectura y permisos.**
   - Helper de roles reutilizable, `is_supervisor` con sus ubicaciones (el rol administrativo cuenta), y visibilidad creador/ejecutor/supervisor.
   - `locations` del header, facets nuevos, `get_tarea_options` ampliado y el bloque `can`.
   - Responsables: `get_tarea_options` solo ofrece empleados con la key `operaciones`, y el backend valida la key al crear, editar y reasignar.
   - Prueba:
     - Un supervisor ve las tareas de su ubicación y no las de otra; un tercero recibe 403.
     - Un admin sin rol configurado ve las de sus ubicaciones.
     - Miguel Hidalgo, sin la key, no sale en el selector, y asignárselo da 400.
4. **Sanic: acciones.**
   - `start`, `pause`, `resume`, `complete`, `discard` y `reassign`, con validaciones, tiempos, eventos y control optimista.
   - `create` y `update` con los campos nuevos.
   - Prueba (curl al runner):
     - Asignada → En progreso → En espera → En progreso → Completada.
     - El tiempo pausado suma.
     - Descartar como no supervisor da 403.
     - Pausar sin próxima revisión da 400.
     - Escribir con un `updated_at` viejo da 409.
5. **Migración de las tareas de prueba.**
   - pendiente → asignada, en_proceso → en_progreso, cancelada → descartada (motivo `no_aplica`).
   - Se les pone Tipo = tarea y una ubicación: el form los pide requeridos y, sin ellos, LinkaForm rechaza cualquier edición del registro. La ubicación es **Planta Monterrey**, la ubicación por defecto de quien las creó (sin área). En las fechas, la hora se fija al final del día.
   - Lo mismo vale para Prioridad, también requerida: la que no la tenía queda en `media`. A la cancelada se le pone una justificación, porque descartar la exige, y a todas Tiempo pausado = 0.
   - Se escribe por la API de LinkaForm, que valida el registro y guarda la versión anterior. Antes se respalda (`~/backups/seguridad_10_2026-12-11/tareas_antes_paso5.json`).
   - Se quita `LEGACY_STATUS` de `Tareas` (`lkf-sanic-apps/addons/operaciones/app.py`): el paso 3 lo agregó para leer con el nombre nuevo las tareas que todavía no se migran.
   - Prueba: la lista ya no muestra estatus viejos y una tarea migrada se puede editar y comentar.
6. **`tareas_sdk.py`.**
   - Opciones nuevas en el DISPATCHER (las seis acciones) y `change_status` fuera: el paso 4 ya quitó la ruta de Sanic.
   - `create_tarea`, `update_tarea` y `add_comment` reenvían los campos nuevos (`type`, `root_cause`, `location`, `area`, `specialty`) y `updated_at`.
   - Prueba: cada opción responde con un JWT de usuario.
7. **Front: servicio y hooks.** `tareas-sdk.ts` y `useTareas.ts`, con tipos y mutaciones por acción. La lista manda las ubicaciones del header (`clave10/src/store/useSelectedLocationsStore.ts`).
   - Cada función del servicio y cada mutación llevan `(id, updatedAt, datos)`, y las mutaciones refrescan lista y detalle aunque fallen (un 409 casi siempre es que otra persona cambió la tarea).
   - Para que la pantalla de la 001 siga compilando y sin dañar datos se adaptó lo mínimo: el panel muestra Iniciar, Reanudar y Completar (sin foto) según `can`, y "Cambiar responsable" usa Reasignar; los comentarios mandan `updated_at`; el modal manda la versión, no manda al responsable al editar (muestra su nombre de solo lectura) y no manda la fecha si no se tocó (el input es solo de día y la tarea trae hora). El alta de ese modal sigue sin Ubicación y el backend la rechaza hasta el paso 8 (resuelto ahí). Pausar, Descartar, las fotos de cierre y el historial con eventos llegan en el paso 9.
   - Prueba: `tsc` y `next lint` limpios; el contrato de cada llamada contra `tareas_sdk.py`; y en el navegador, como seguridad, iniciar, comentar, completar, cambiar de responsable y editar una tarea.
8. **Front: modal.**
   - Tipo con 3 botones, con el estilo de `clave10/src/components/modals/add-accion-correctiva.tsx`.
   - "Agregar qué la causó", Ubicación (default: la primera del header), Área filtrada por ubicación y por "Utilizar Area en: Tareas", y Especialidad opcional.
   - Fecha compromiso sigue opcional, ahora con hora.
   - Cómo quedó (`TareaFormModal.tsx`): el selector de Tipo usa los botones del modal de acciones de Incidencias, con una ayuda por tipo (`TAREA_TYPE_LABELS` vive junto a los de estatus y prioridad, en `useTareasFilters.ts`). "Agregar qué la causó" abre el campo ¿Qué la causó? y su X lo quita. Ubicación nace en la primera del header que el usuario puede usar; si el header no trae ninguna y el usuario tiene una sola, esa; con varias la elige, porque es obligatoria. El Área lista solo las de la ubicación elegida (las que ya filtra `get_tarea_options`) y se reinicia al cambiar de ubicación. Área y Especialidad se quitan con "Sin área" y "Sin especialidad". La Fecha compromiso usa el `DateTimePicker` de la casa (`components/dateTimerPicker.tsx`, el de Rondines y Concesionados), sin días ni horas pasados, y manda `AAAA-MM-DD HH:MM`.
   - En edición el modal precarga todo (el Responsable queda de solo lectura) y manda lo que muestra, salvo la Fecha compromiso: solo viaja si se tocó. La tarea guarda segundos (una sin hora vence a las 23:59:59) y el selector trabaja en minutos; mandarla igual la movería a las 23:59:00 y quedaría como editada.
   - Los selects de Radix usan el guardia `choose`: dentro de un `<form>`, Radix avisa un cambio con valor vacío cuando el valor se asigna por programa (el reset al abrir la edición) antes de que existan sus `<option>` ocultas, y eso dejaba Ubicación, Área y Especialidad en blanco. Ningún renglón vale "", así que ese aviso se ignora.
   - La lista y el panel siguen mostrando solo el día de la Fecha compromiso (`formatDay`); la hora se muestra en los pasos 9 y 10.
   - Prueba (hecha en seguridad, con `tsc` y `next lint` limpios): una correctiva con causa, lugar (Planta Monterrey > Cuarto de bombas), especialidad y fecha 18/12/2026 14:30, y otra tarea sin especialidad, fecha ni área. En la base quedaron con Tipo, Causa raíz, Lugar y Especialidad (o sin ellos) y el evento `creada` con el tipo. Además: las validaciones de los obligatorios (Título, Responsable, Ubicación, Prioridad); el Área se reinicia al cambiar de ubicación y ofrece las de la nueva; la ubicación por defecto sigue al header (Monterrey, Durango) y sin ninguna en el header hay que elegirla; la edición precarga todo y guardar cambios de tipo, causa, área y especialidad deja un solo evento `editada` con esos campos; y editar solo la descripción de una tarea que vence 23:59:59 no mueve la fecha. Las tareas de prueba se borraron.
9. **Front: panel.**
   - Botones según `can`.
   - Diálogos de Pausar (motivo + próxima revisión), Completar ("Subir foto de evidencia y completar" como principal, "Completar sin foto" como secundaria, con `EvidenciaCaptura`) y Descartar (motivo + justificación).
   - "Cambiar responsable" pasa a ser Reasignar.
   - Datos nuevos (tipo, causa, lugar, especialidad, tiempos, última pausa) e Historial con eventos. La Fecha compromiso se muestra con su hora (el modal ya la captura).
   - Los diálogos no usan `<form>`: sus selects guardan el valor en estado local, así que no caen en el problema de Radix de los riesgos y no necesitan el guardia `choose` del modal.
   - Cómo quedó: `TareaPanel.tsx` orquesta; los diálogos viven en `TareaDialogs.tsx` (Reasignar, Pausar, Completar y Descartar) y el Historial en `TareaHistorial.tsx`, dos archivos nuevos. `tareas-columns.tsx` suma `TareaTypeBadge` (con los colores de `CLASE_TIPO_TAREA`) y los formateadores `formatDateTime`, `formatDueDate` y `formatPausa`, que la lista reutiliza en el paso 10.
   - Botones: Editar (`can.edit`), Reasignar (`can.reassign`), Iniciar y Reanudar (`can.start` y `can.resume`, con un clic y sin diálogo), Pausar, Completar y Descartar (`can.pause`, `can.complete` y `can.discard`, esta última en rojo) y Ver registro. Quien no puede una acción no ve su botón.
   - Pausar pide Motivo de espera y Próxima revisión (selector de fecha de la casa, sin días pasados) y deja el comentario opcional; el botón queda apagado hasta tener los dos. Descartar pide Motivo y Justificación. Reasignar excluye al responsable actual, deja el comentario opcional y avisa que desde En progreso la tarea regresa a Asignada.
   - Completar usa `EvidenciaCaptura` con una opción nueva, `soloFotos` (apagada por defecto, así que Incidencias y el resto de los modales no cambian): solo la pestaña Foto, ya abierta, sin Video, Documento ni nota de voz. "Subir foto de evidencia y completar" se habilita con al menos una foto ya subida y "Completar sin foto" solo cuando no hay fotos, para no dejarlas fuera sin avisar.
   - Datos: "Datos de la tarea" gana Tipo, Especialidad, Ubicación, Área y Causa raíz. "Tiempos" muestra Fecha compromiso con hora (una sin hora, 23:59:59, solo con el día), Tomada en, En espera desde, Tiempo pausado, el Motivo de espera (o la Última pausa, si ya se reanudó, con su próxima revisión) y Fecha cierre. Aparecen "Descarte" (motivo y justificación) y "Fotos de cierre" cuando la tarea las tiene.
   - Historial: cada renglón se arma con su evento y su detalle: motivo y próxima revisión de la pausa, lo que duró la espera, fotos de cierre, motivo y justificación del descarte, de → a de la reasignación y los campos de la edición. Las tareas de la 001, sin evento, conservan su texto y su alta sale de la fecha de creación.
   - Toda acción manda el `updated_at`: con una versión vieja el backend responde 409, el diálogo se queda abierto con lo escrito, el panel se refresca solo y se puede reintentar.
   - Prueba (hecha en seguridad, con `tsc` y `next lint` limpios): una correctiva recorrió Iniciar, Pausar (Compras, 15/12/2026, con comentario), Reanudar, Reasignar a Pedro Parmo (regresó a Asignada, con comentario), Iniciar y Completar sin foto con comentario. El Historial mostró los siete eventos con su detalle y los tres comentarios quedaron en Comentarios. Otra se descartó (Duplicada, con justificación) y mostró la sección Descarte; otra se completó con una foto subida desde el diálogo y mostró Fotos de cierre y "1 foto de cierre" en el Historial. Una pausa con una versión vieja se rechazó con 409, el diálogo se quedó abierto y al reintentar funcionó. Las tareas de la 001 conservan su Historial. Las tareas de prueba se borraron; la foto de prueba quedó en el almacenamiento de la cuenta.
10. **Front: lista.**
    - Columnas Tipo, Lugar y Especialidad; badges de los estatus nuevos; "En espera" muestra la próxima revisión; la columna Fecha compromiso muestra la hora. El paso 9 dejó `TareaTypeBadge`, `formatDueDate` y `formatDateTime` en `tareas-columns.tsx` para usarlos aquí.
    - Filtros de tipo, ubicación, área y especialidad en chips y panel lateral.
    - Cómo quedó: `tareas-columns.tsx` suma Tipo (con `TareaTypeBadge`), Lugar (la ubicación y, debajo en gris, el área) y Especialidad, **al final**, después de Estatus. Fecha compromiso usa `formatDueDate` (con hora; una sin hora, solo el día) y la columna Estatus muestra bajo el badge "Revisión dd/mm/aaaa" cuando la tarea está En espera y trae próxima revisión. Los badges de los cinco estatus ya estaban desde el paso 7.
    - Los filtros no pedían código nuevo en la tabla ni en el hook: el backend ya ofrece `type`, `location`, `area` y `specialty` en `get_search_fields` y los acepta como facets (paso 3), y `FacetSearch` y el panel lateral pintan cualquier campo `enum` que el backend declare. Lo único que se tocó es que el filtro Área del panel sea un select con buscador y selección múltiple (`MULTISELECT_KEYS`, como Responsable), porque son las áreas en uso y en una cuenta con muchas ubicaciones son decenas. Tipo, Ubicación y Especialidad siguen como botones. El placeholder del buscador menciona tipo, ubicación y especialidad.
    - Prueba (hecha en seguridad, con `tsc` y `next lint` limpios; el único aviso de lint, un color hex en `page.tsx`, ya estaba): con cuatro tareas de prueba en distintos tipos, ubicaciones y especialidades, la tabla muestra las columnas nuevas, la fecha con hora (28/12/2026 09:00) y, en las En espera, "Revisión 18/12/2026". Filtrar por Especialidad = Eléctrico desde el panel deja las tareas eléctricas y crea el chip "Especialidad: Eléctrico"; con el header en Planta Durango, ese mismo filtro deja solo la eléctrica de Durango. En el buscador, "mant" ofrece "Especialidad: Mantenimiento" con su conteo ya acotado por el header (1 en Durango). Tipo = Preventiva, Ubicación = Planta Guadalajara y Área = Cuarto de bombas (select múltiple) dejan las tareas esperadas, y "Limpiar" regresa la lista completa. Las tareas de prueba se borraron y el header volvió a Planta Monterrey.
11. **Pruebas automatizadas.**
    - Unitarias en `addons/test/sdk_testing/operaciones/`, siguiendo `base/usuarios/unit/` y `_test_template/`, con la marca `unit`: no requieren conexión.
    - Cubren cada transición válida e inválida, quién puede hacer cada acción (incluido descartar solo el supervisor), las validaciones de pausar y descartar, la suma del tiempo pausado y el rechazo por `updated_at` viejo.
    - Prueba: `./lkf test sanic -m unit -v`, parado en `addons/test/sdk_testing/operaciones`, pasa (imagen `linkaform/sanic-app:test`). La clase `Tareas` solo existe en Sanic: en el contenedor de addons (`./lkf start test`) los tests salen SKIPPED por su marker `back("sanic")`, igual que los de Base.
    - Cómo quedó: la suite es `operaciones/` (con su `conftest.py` y `pytest.ini`) y dentro la sección `tareas/` con `data/tareas_data.py` (ids fijos de la cuenta y las matrices de la spec) y `unit/`, que tiene `helpers.py` y cinco archivos: `test_unit_cases.py` (los 10 unitarios principales y sus `C10_TRIGGERS`, los únicos que `./lkf test` corre solo) y, para correr a mano, `test_unit_transiciones.py`, `test_unit_permisos.py`, `test_unit_acciones.py` y `test_unit_alta_y_edicion.py`. Son 134 pruebas, cada una con su docstring de qué valida y por qué importa.
    - El arnés: `conftest.py` crea `Tareas(settings)` una sola vez por corrida (no abre conexión: no hay consulta hasta que algo la pide) y el fixture `tareas` la copia con los ids de la cuenta fijos (las propiedades que salen de `lkm.*`), `cr` y `lkf_api` como mocks y el usuario de seguridad. Cada prueba mockea lo que necesita: quién lee la tarea (`_get_record`), lo que se guardaría (`_patch`), el reloj (`_now`), los roles y las ubicaciones del usuario (`Employee`), los empleados y las áreas.
    - Qué cubre: las seis acciones contra los cinco estatus (11 transiciones válidas y 19 inválidas, comparadas con una tabla escrita aparte y no con `ACTION_FROM`); que `TRANSITIONS` y las acciones digan lo mismo; "Quién puede hacer qué" (cuatro relaciones contra siete acciones) y cómo se calcula cada relación (`_relation`, `_actor` con roles sin acentos ni mayúsculas, administrador y cuenta sin configuración, `_visible_match`); descartar solo por el supervisor de la ubicación; las validaciones de pausar y de descartar; el tiempo pausado (suma, acumulación en varias pausas, `Pausada desde` ausente, futura o ilegible); el orden de la guardia (visible, permiso, versión, estatus); el rechazo con `updated_at` viejo en las seis acciones, editar y comentar, sin escribir; los eventos y comentarios de cada acción; reasignar con la key de Tareas; el parche a LinkaForm; y el alta y la edición.
    - Prueba (hecha): 134 pasan en 1.5 s, sin red ni Mongo. Para comprobar que detectan regresiones se rompió `app.py` a propósito, una cosa a la vez (12 cambios: descartar sin ser solo del supervisor, iniciar desde En espera, aceptar una versión vieja, no acumular el tiempo pausado, una revisión de ayer, pisar Tomada en, reasignar sin regresar a Asignada, un supervisor de cualquier ubicación, editar una cerrada, comparar roles con acentos, no validar el motivo de la pausa y justificación opcional): cada cambio hizo fallar al menos una prueba y `app.py` se restauró idéntico. En el back de addons las 134 salen SKIPPED sin errores de colección, `ruff` (las reglas del runner y los imports sin usar) sale limpio y el runner descubre la suite y corre la sección al cambiar, por ejemplo, `pause_tarea` o `_guard`.
12. **Commits.**
    - Commit y push en cada submódulo (`addons`, `lkf-sanic-apps` y su `app/modules`, `clave10`) y luego los punteros del paraguas. Las pruebas del paso 11 viven en `addons/test/sdk_testing`, que es **otro repo** (submódulo de `addons`): se commitean y se pushean ahí primero, y después sube el puntero en `addons`.
    - El registro de permisos de menús vive en otro repo: `base_utils.py` de `addons/modules`, que hoy está en la rama de la cuenta (`seguridad`). Ese cambio se commitea en `master` de `modules` y las ramas de cuenta lo traen con su merge; no va en la rama `operaciones-tareas`.
    - Verificar con `git submodule foreach 'git log --oneline @{u}..HEAD'`.
13. **Permisos del supervisor y credencial de la cuenta** (los hallazgos del review de seguridad de los commits del paso 12).
    - **Credencial de la cuenta.** `_catalog_rows` la usa solo en nombre de quien tiene la key `operaciones` o es administrador; quien no, lee con su propio JWT. `get_tarea_options` deja de regresar el correo de los empleados y el tipo del front (`TareaOptions.users`) lo pierde.
    - **Supervisor.** `_actor` guarda, por ubicación, el permiso (`escritura`) y las áreas (`sin_limite`, `areas`) que entrega `get_ubicaciones_permitidas`. `_relation` suma `viewer` (supervisa solo para ver), `_visible_match` acota por ubicación y área, y `_can` suma `comment`.
    - **Un solo freno de escritura.** `_patch` escribe con el JWT de la cuenta, así que el permiso que se revisa antes es lo único que separa a quien solo ve de quien cambia. Las seis acciones, editar y comentar pasan por `_get_record(write=True)`, que rechaza con 403 a quien solo ve; el permiso no se reparte por método.
    - **Panel.** Sin `can.comment` oculta el cuadro de comentarios y avisa que es de solo lectura; los botones de acción ya dependían de `can`.
    - **Commits.** Aparte, encima de los del paso 12 y antes del push, con los punteros del paraguas registrados de nuevo. Los commits del paso 12 no se reescriben.
    - Cómo quedó (backend, `lkf-sanic-apps/addons/operaciones/app.py`): `_actor` regresa también `scope` (`_scope` lo arma desde `get_ubicaciones_permitidas`: por ubicación, `write` y `areas`, con `None` para toda la ubicación) y `_supervision` dice si quien llama supervisa un lugar para actuar (`write`), solo para ver (`read`) o no lo supervisa. `_relation` regresa `viewer` además de `creator`, `executor` y `supervisor`; `_acts` (creador, responsable o supervisor con escritura) decide quién cambia la tarea, y `_can` suma `comment`. `_visible_match` arma, con `_supervised_clauses`, una cláusula con las ubicaciones completas y una por cada ubicación con áreas limitadas. `_get_record(write=True)` lo piden `_guard` (las seis acciones), `update_tarea` y `add_comment`; `_not_supervisor(actor, rel)` dice "solo lectura" cuando es el caso. `_catalog_rows` usa la credencial de la cuenta solo si `_may_use_account_jwt` (tiene la key o es administrador), y `get_tarea_options` regresa los empleados como `{user_id, name}`.
    - Cómo quedó (front): `TareaCan.comment` y `TareaOptions.users` sin `email`; el panel oculta el cuadro de comentarios y avisa "Solo lectura" cuando `can.comment` es falso. Lo que era `canComment` (hay algo que enviar) se llama `hasCommentContent` para no confundirlo con el permiso.
    - Prueba (hecha): 172 unitarias pasan (las 134 del paso 11 y 38 nuevas): el alcance por ubicación (6), la relación con la tarea (de 8 a 16 casos: solo lectura, áreas limitadas, tarea sin área), el filtro de la lista con áreas limitadas, `can.comment` por relación, el 403 de las ocho escrituras para un supervisor de solo lectura, el creador que además es de solo lectura (cambia lo suyo y no descarta), la credencial de la cuenta (con key, administrador y ninguno de los dos) y `get_tarea_options` sin correo. Se rompió `app.py` a propósito 16 veces, una a la vez (cada escritura sin su freno, el alcance sin permiso o sin áreas, una tarea sin área para un limitado, `sin_limite` que no gana, un permiso que no se entiende como escritura, quien solo ve como quien actúa, `comment` siempre en `can`, la credencial a cualquiera o solo por la key, el correo de vuelta): cada cambio hizo fallar al menos una prueba y `app.py` se restauró idéntico. `tsc` y `next lint` limpios.
    - Prueba en vivo (seguridad, con Sanic reiniciado): con las 17 tareas de la cuenta y alcances armados a mano para un usuario sin tareas propias, el filtro de la lista y la relación coinciden en todos los casos: Monterrey completo ve 14 y actúa en 14; en solo lectura ve 14 y no actúa en ninguna; limitado a Andén 1 ve 4 (las 10 sin área no entran); limitado a un área sin tareas, 0; Monterrey completo y Durango limitado a una caseta, 15; un no supervisor, 0. `get_tarea_options` regresa cada empleado solo con `user_id` y `name`. En el navegador el panel de una tarea con el usuario de la cuenta sigue mostrando el cuadro de comentarios; con la respuesta de `get_tarea` cambiada a mano para que `can` vaya todo en falso muestra el aviso de solo lectura y no el cuadro.
    - Lo que se vio con datos reales: el usuario de la cuenta de prueba (id 10, administrador) tiene en Configuración de áreas y empleados Monterrey limitado a cuatro casetas (sin Andén 1) y Durango en solo lectura. Con la regla nueva ya no supervisa las tareas de Monterrey que están en Andén 1 o no traen área, ni descarta las de Durango; las sigue viendo y cambiando porque las creó él. No se tocó su configuración. Se resolvió en el paso 14.
14. **Administrador como rol marcado en la configuración** (la respuesta a la pregunta abierta del paso 13).
    - **Form.** Configuración de Tareas suma el campo Administrador (radio Sí/No) en cada renglón de Roles supervisores. Es lo que marca a un rol como administrador; el texto del nombre ya no cuenta. Va en `operaciones/items/forms/Operaciones/configuracion_de_tareas.xml` (con `updated_at` y la versión de la descripción al día) y en `model.py`.
    - **Servicio.** `_config_roles` lee el registro y regresa los roles supervisores y los administradores; `_actor` toma `is_admin` de ahí y no de `es_rol_administrativo`, y a un administrador `_scope` le da todas las áreas de cada una de sus ubicaciones. `_may_use_account_jwt` usa la misma definición.
    - **Cuenta de prueba.** Instalar el form actualizado en seguridad (comparado antes contra el XML y con respaldo) y marcar el rol Admin como administrador en su registro de Configuración de Tareas.
    - **Pruebas.** Las de `_actor`, el alcance y la credencial se ajustan a la definición nueva y se suman las del campo.
    - **Commits.** Aparte, encima de los ya subidos; no se sube sin OK.
    - Cómo quedó (form y modelo): `configuracion_de_tareas.xml` suma el radio Administrador (`6b1b8c369fde6f79787f40c9`, Sí/No, opcional, con No por omisión) dentro del grupo Roles supervisores, con `updated_at` y la versión de la descripción al día, y `model.py` registra el campo. El primer intento salió obligatorio porque se copió de Tipo, y LinkaForm rechazó guardar el registro de configuración con sus renglones viejos ("Este campo es requerido"); se dejó opcional y se reinstaló.
    - Cómo quedó (servicio): `_config_roles` regresa los roles supervisores y los administradores (todo renglón es supervisor; los de Administrador = Sí son además administradores); `_supervisor_roles` sale de ahí. `_actor` toma `is_admin` de la configuración y le pasa a `_scope` `all_areas`, que deja sin límite de áreas todas sus ubicaciones y conserva su permiso de escritura. `_may_use_account_jwt` usa la misma definición, y `_not_supervisor` ya no distingue al administrador: sin roles supervisores configurados nadie puede descartar. `es_rol_administrativo` de Employee se queda para Accesos.
    - Cómo quedó (cuenta de prueba): se instaló solo Configuración de Tareas (form 198266, con `lkfaddons install -m operaciones -i forms -id 198266`) después de compararla contra el XML: la cuenta tenía los mismos tres campos y el XML uno más (Administrador), sin plantillas ni reglas. El form Tareas quedó idéntico (misma huella, 40 campos). Se respaldó la definición y el registro. El registro de configuración pasó de tres renglones (Supervisor de Seguridad, Supervisor EHS y Gerente) a cuatro: se agregó Admin con Administrador = Sí.
    - Prueba (hecha): 184 unitarias pasan (las 172 del paso 13 y 12 nuevas o ampliadas): la configuración (supervisores y administradores, con el nombre sin acentos ni mayúsculas, con No, sin el campo, sin rol y sin registro), `_actor` (11 casos, entre ellos "un rol llamado Administrador que no está marcado no cuenta" y "sin configuración ni el Admin es supervisor"), el alcance del administrador (todas las áreas y el permiso de su registro, también de punta a punta con `_relation`) y la credencial (6 casos, incluido el supervisor que no es administrador). Se rompió `app.py` a propósito 13 veces, una a la vez: cada cambio hizo fallar al menos una prueba y `app.py` se restauró idéntico. Una mutación resultó equivalente (`admin or ...` al calcular supervisor, porque los administradores ya son renglones de la lista) y el código se simplificó. `ruff` limpio y, en el back de addons, SKIPPED sin errores.
    - Prueba en vivo (seguridad, con Sanic reiniciado y la configuración real): Emiliano Zapata (Admin marcado) es administrador y supervisor con todas las áreas, y descarta 13 de las 17 tareas (las 12 abiertas de Monterrey y la de Guadalajara; antes descartaba 1) y ninguna de Durango, que tiene en solo lectura. Pedro Parmo (Gerente, supervisor sin marcar) conserva sus áreas y descarta 2; Miguel Hidalgo (Rondinero) no es supervisor y descarta 0. En el navegador el panel de TA-00012 (Monterrey, Andén 1) ya ofrece Descartar.

15. **Roles por tipo y ubicación; configuración por renglón.** Cada renglón de "Roles supervisores" suma **Tipo** (opcional, `6b1b8c369fde6f79787f40cd`) y **Ubicación** (bloque del catálogo `ubicaciones_salidas`, `…40cf`; opcional): vacío = todos los tipos / todas las ubicaciones. Los renglones se juntan de **todos** los registros de Configuración de Tareas y para cada (rol, tipo, ubicación) manda el del registro más reciente (`_config_role_rules`). Administrador = Sí vale solo donde aplica el renglón: `_actor` ya no calcula un alcance con las áreas quitadas; trae `rules` (las reglas de sus roles) y `_supervision` y `_supervised_clauses` deciden por tarea según su tipo y su ubicación. Quien tiene un rol de Investigación como administrador no tiene límite de áreas en las investigaciones y sí en las demás. El catálogo `ubicaciones_salidas` (módulo location, una sola columna Ubicación con id propio) se sincroniza desde el form Ubicaciones con el flujo de `ubicaciones_workflow.xml`; existe porque todos los catálogos de ubicación comparten el field_id `663e5c57…` y un formulario no puede repetirlo (Tipos habilitados ya usa el de Áreas de las ubicaciones).

## Criterios de aceptación

- [ ] El catálogo Especialidades tiene la semilla y el form Configuración de Tareas tiene al menos un rol supervisor en la cuenta de prueba.
- [ ] Crear una tarea sin ubicación se rechaza; con ubicación, tipo, causa, área y especialidad las guarda y nace en `asignada` con evento `creada`.
- [ ] Especialidad y Fecha compromiso son opcionales: una tarea sin ellas se crea.
- [ ] El Área del Lugar ofrece las áreas marcadas con "Utilizar Area en: Tareas"; en una ubicación sin áreas marcadas, ofrece todas.
- [ ] El selector de Responsable solo ofrece empleados con la key `operaciones`. Crear, editar o reasignar a alguien sin la key se rechaza con 400.
- [ ] Un usuario con la key que no es el dueño de la cuenta (Pedro Parmo en seguridad) recibe compartidas la forma y los catálogos de Tareas, ve el selector de Responsable con los empleados que tienen la key, y puede crear, reasignar y comentar con su propio JWT.
- [ ] Un usuario con un rol marcado como Administrador en Configuración de Tareas supervisa (ve, reasigna y descarta) las tareas de todas las áreas de sus ubicaciones, aunque no las tenga asignadas; el permiso de solo lectura de una ubicación sí le aplica.
- [ ] Un rol que se llama "Administrador" pero no está marcado en Configuración de Tareas no hace administrador a quien lo tiene.
- [ ] El creador y el ejecutor ven la tarea; el supervisor la ve si su ubicación está entre las suyas; un tercero no la ve y recibe 403 en `get_tarea` y en las acciones.
- [ ] Un supervisor no ve las tareas de una ubicación que no es suya, salvo que sea creador o ejecutor.
- [ ] Un supervisor con permiso de solo lectura en la ubicación ve sus tareas, pero no puede cambiarlas, comentarlas ni descartarlas (403), y el panel no le ofrece acciones ni cuadro de comentarios.
- [ ] Un supervisor con áreas limitadas en la ubicación solo ve las tareas de esas áreas; una tarea sin área solo la ve quien tiene la ubicación completa.
- [ ] Quien no tiene la key `operaciones` ni un rol marcado como administrador no recibe empleados ni especialidades leídos con la credencial de la cuenta, y `get_tarea_options` no regresa correos.
- [ ] La lista respeta las ubicaciones elegidas en el header.
- [ ] Iniciar llena `Tomada en` solo la primera vez.
- [ ] Pausar sin motivo o sin próxima revisión se rechaza; pausar bien llena Pausada desde y deja evento `pausada` con motivo y fecha.
- [ ] Reanudar suma la pausa a Tiempo pausado, limpia Pausada desde y deja evento `reanudada` con los segundos.
- [ ] Completar sin fotos es válido; con fotos las guarda en Fotos de cierre. Las dos formas llenan Fecha cierre y dejan evento `completada`.
- [ ] Una tarea Completada o Descartada no acepta ninguna transición (409).
- [ ] Descartar solo lo puede hacer un supervisor (403 para creador y ejecutor) y exige motivo y justificación.
- [ ] Reasignar desde En progreso la regresa a Asignada; en Completada o Descartada se rechaza. Deja evento `reasignada` con anterior y nuevo.
- [ ] Una escritura con un `updated_at` viejo se rechaza con 409 y no cambia el registro.
- [ ] El panel muestra solo los botones que permite `can`, y el Historial muestra cada evento con su detalle.
- [ ] Los filtros de tipo, ubicación, área y especialidad funcionan en chips y en el panel lateral.
- [ ] Las tareas de prueba migradas muestran estatus nuevos y conservan sus comentarios.
- [ ] Las pruebas unitarias de transiciones y permisos (`pytest operaciones/ -m unit` en `addons/test/sdk_testing`) pasan.
- [ ] `git submodule foreach 'git log --oneline @{u}..HEAD'` regresa vacío antes de pushear el paraguas.

## Decisiones tomadas y descartadas

- **Sí:** Correctiva y Preventiva como Tipo de la Tarea (decisión del roadmap). **No** un form aparte de Acción Correctiva.
- **Sí:** supervisor = rol del catálogo Rol marcado en Configuración de Tareas, acotado a sus ubicaciones de *Configuracion Areas y Empleados*. **No** una llave de menú ni un grupo de LinkaForm: el rol y la ubicación por empleado ya son el modelo de permisos de Clave10 y la bolsa (003) usa el mismo.
- **Sí:** Completada es final, como en la fuente. **No** reabrir (la 001 lo permitía). Si hay que volver a hacer algo, se crea otra tarea; en las correctivas, la 005 genera una nueva si la verificación dice "no eficaz".
- **Sí:** descartar en lugar de borrar, con motivo y justificación. Nunca se expone un borrado.
- **Sí:** el log de eventos vive en el mismo grupo Comentarios, con Evento y Detalle. **No** un grupo aparte: el Historial de la 001 ya lee de ahí y los renglones viejos siguen funcionando.
- **Sí:** Fecha cierre (ahora datetime) es el "completada en" de la fuente, y también el momento del descarte; el estatus dice cuál fue. "Tiene evidencia" se deriva de Fotos de cierre.
- **Sí:** acciones explícitas (`pause_tarea`, `complete_tarea`...) en lugar de un `change_status` genérico, porque cada una lleva datos y permisos distintos.
- **Sí:** el lugar usa el mismo bloque de catálogo que Incidencias, para que en la 004 la ubicación y el área se hereden sin traducir.
- **Sí:** el Responsable de la 001 es el ejecutor. No se crea otro campo; la bolsa de la 003 permite que quede vacío.
- **Sí (2026-12-10):** Especialidad **opcional**, con la semilla propuesta. **No** obligatoria: frenaría el alta y las tareas que lleguen de Incidencias (004), que no traen especialidad.
- **Sí (2026-12-10):** hasta el SLA (007), la Fecha compromiso sigue **opcional y a mano**, como en la 001.
- **Sí (2026-12-10):** "Tareas" se agrega a "Utilizar Area en", y el Área se filtra con la regla de Incidencias: solo las marcadas, o todas si la ubicación no tiene ninguna marcada. **No** todas las áreas siempre.
- **Sí (2026-12-10):** en pantalla se queda **"Responsable"**. **No** "Ejecutor", que solo se usa dentro de la spec.
- **Sí (2026-12-10):** un usuario con **rol administrativo** es supervisor aunque no esté en la configuración. Así un admin no se queda sin ver tareas mientras se configura la cuenta. (Sustituida en el paso 14: el administrador es el rol que la configuración marca.)
- **Sí (2026-12-10):** solo se asigna a quien tiene la **key `operaciones`**. **No** avisar por correo o push a quien no entra a Tareas (eso es de la 009), ni aceptarlo hasta la 012.
- **Sí (2026-12-11, pasos 3 y 4):** una tarea Completada o Descartada **no se edita**; la tabla "Quién puede hacer qué" habla de quién, no de en qué estatus. Si hay que corregir algo, se comenta.
- **Sí (2026-12-11):** el responsable se cambia **solo con Reasignar**. **No** también al editar: cambiarlo implica ajustar el estatus (desde En progreso regresa a Asignada) y dejar el evento `reasignada`, y dos caminos para lo mismo se desfasan.
- **Sí (2026-12-11):** los **comentarios también mandan `updated_at`**. **No** una excepción para ellos: reescriben el registro completo igual que cualquier otra escritura. El front conserva lo que el usuario escribió cuando recibe el 409.
- **Sí (2026-12-11):** el lugar acepta **cualquier área de la ubicación**, esté o no marcada para Tareas, y el backend **no exige** que la ubicación sea de las del usuario. **No** limitarlo a las áreas marcadas: las tareas que lleguen de otros módulos (004) traen la del origen.
- **Sí (2026-12-11):** al descartar desde En espera **no se suma** la última pausa a Tiempo pausado, como dice la regla de Descartar. La 010 deberá usar Fecha cierre menos Pausada desde para ese tramo.
- **Sí (2026-12-11, paso 7):** la key `operaciones` comparte, en `key_permits` de `base_utils.py`, la forma Tareas, los catálogos Empleados, Áreas de las Ubicaciones y Especialidades, y el script `tareas_sdk`. **No** la forma Configuración de Tareas (la edita quien administra la cuenta y Sanic la lee de la base) ni se registra por nombre de menú: así lo recibe solo quien tiene la key, que es la regla de acceso a Tareas.
- **Sí (2026-12-11, paso 7):** Sanic lee los catálogos Empleados y Especialidades **con el JWT de la cuenta**, no con el de quien llama, aunque estén compartidos. **No** depender de lo que tenga compartido cada usuario: hasta que se reaplican los permisos de su menú el selector de responsables salía vacío y asignar fallaba con un mensaje equivocado. Solo se regresan los empleados con la key y los nombres de las especialidades. (Acotado en el paso 13: solo en nombre de quien tiene la key o es administrador.)
- **Sí (2026-12-11, paso 5):** las tareas de prueba de la 001 se migraron **todas a Planta Monterrey**, la ubicación por defecto del usuario que las creó. **No** repartidas entre ubicaciones: no hay dato que diga a cuál pertenece cada una, y las TA-00012 a TA-00018 ya cubren Durango y Guadalajara.
- **Sí (2026-12-11, paso 5):** las dos que estaban En proceso quedan En progreso **sin Tomada en**: nunca se supo cuándo se tomaron, y la 002 solo la llena al iniciar. **No** se inventa una fecha.
- **Sí (2026-12-11, paso 8):** la ubicación por defecto del alta es la primera del header que el usuario puede usar; sin header, la única que tenga; con varias, **sin default**. **No** la primera de la lista: dejaría una tarea en una ubicación que nadie eligió.
- **Sí (2026-12-11, paso 8):** el selector de Fecha compromiso **no permite días ni horas pasados**, y una fecha ya vencida de una tarea que se edita se conserva mientras no se toque. **No** capturar una fecha compromiso que ya pasó: la tarea nacería vencida. Reprogramar a una fecha pasada tampoco tiene sentido; la reprogramación con aprobación es de la 007.
- **Sí (2026-12-11, paso 8):** en edición la Fecha compromiso **solo se manda si se tocó**. **No** mandarla siempre: el selector trabaja en minutos y la tarea guarda segundos, así que una que vence 23:59:59 se movería sola.
- **Sí (2026-12-11, paso 9):** Iniciar y Reanudar corren **con un clic, sin diálogo**; el comentario de esas dos acciones se escribe en Comentarios. **No** un diálogo por acción: solo piden datos Pausar, Completar, Descartar y Reasignar. El backend sigue aceptando un comentario en Iniciar y Reanudar por si una fase posterior lo pide.
- **Sí (2026-12-11, paso 9):** el cierre usa `EvidenciaCaptura` **solo con fotos** (`soloFotos`). **No** Video, Documento ni nota de voz: Fotos de cierre es un campo de imágenes y esos archivos no tendrían dónde guardarse. Si se quiere dejar uno al cerrar, va en un comentario.
- **Sí (2026-12-11, paso 9):** "Completar sin foto" solo se habilita **sin fotos subidas**, y "Subir foto de evidencia y completar" solo con al menos una. **No** dejar que "sin foto" ignore las fotos ya subidas: se perderían sin aviso.
- **Sí (2026-12-11, paso 9):** una Fecha compromiso sin hora (23:59:59) se muestra **solo con el día**; con hora, con ella. **No** mostrar "23:59" siempre: confundiría a quien nunca capturó una hora.
- **Sí (2026-12-11, paso 10):** en la lista, Tipo, Lugar y Especialidad van **al final**, en ese orden, después de Estatus. **No** entre Título y Responsable: con el panel de filtros abierto a 1280 px la tabla ya no cabe (1108 px contra 911) y esas columnas empujarían Prioridad y Estatus fuera de vista. Así, a 1280 px la tabla se ve como la de la 001 y las tres nuevas se alcanzan con el desplazamiento horizontal (o cerrando el panel de filtros); desde unos 1500 px caben todas.
- **Sí (2026-12-11, paso 10):** el filtro Área del panel es un **select con buscador y selección múltiple**. **No** botones: son las áreas en uso por las tareas visibles y pueden ser decenas.
- **Sí (2026-12-11, paso 11):** las pruebas corren en el back de **Sanic** (`./lkf test sanic`) y llevan `back("sanic")`; en addons salen SKIPPED. **No** en el contenedor de `./lkf start test`, como decía el plan: esa imagen es la de addons y la clase `Tareas` no existe ahí (el mismo caso de Base y Usuarios).
- **Sí (2026-12-11, paso 11):** la matriz de transiciones se compara contra **una tabla escrita aparte** en `tareas_data.py`, la de la spec. **No** contra `ACTION_FROM`: lo esperado no puede salir del código que se prueba, o la prueba no vería un error que ya esté en él.
- **Sí (2026-12-11, paso 11):** `test_unit_cases.py` tiene **10 pruebas**, el máximo de la plantilla, y las demás van en otros archivos de `unit/`, que se corren a mano. Sus `C10_TRIGGERS` listan todos los métodos de escritura del servicio, aunque algunos los pruebe otro archivo: así cualquier cambio ahí dispara los principales.
- **Sí (2026-12-11, paso 13):** el supervisor respeta el **permiso y las áreas** de su registro en *Configuracion Areas y Empleados*, no solo sus ubicaciones (como decía la primera versión de esta spec). `get_ubicaciones_permitidas` ya entrega `escritura` y `areas`/`sin_limite` por ubicación; ignorarlos le daba a un supervisor de solo lectura el poder de descartar y a uno limitado a ciertas áreas el de ver y descartar las de toda la ubicación.
- **Sí (2026-12-11, paso 13):** un supervisor de **solo lectura ve** las tareas de su ubicación pero no las cambia, comenta ni descarta (403). **No** esconderle las tareas: leer es lo que su permiso le da. Si es creador o responsable de una, esa relación vale para lo suyo, salvo descartar. Para que el panel lo sepa, `can` suma `comment` y el panel oculta el cuadro de comentarios.
- **Sí (2026-12-11, paso 13):** con áreas limitadas, una tarea **sin área** solo la ven los supervisores con la ubicación completa. **No** mostrársela a los limitados: una tarea sin área es de la ubicación entera, no de una de sus áreas.
- **Sí (2026-12-11, paso 13):** el permiso de escritura se toma **por ubicación**, como lo entrega `get_ubicaciones_permitidas` (`escritura` es falso solo si todos los renglones de esa ubicación son de solo lectura). **No** por área: esa función no lo distingue y cambiar su resultado alcanzaría a Accesos.
- **Sí (2026-12-11, paso 13):** el selector de Ubicación y Área del **alta no cambia**: ofrece las ubicaciones del usuario y las áreas de Tareas de cada una, sin acotarlas por permiso ni por áreas. **No** en este paso: el alta sigue la decisión de que el backend no exige la ubicación del usuario.
- **Sí (2026-12-11, paso 13):** la credencial de la cuenta lee los catálogos **solo en nombre de quien tiene la key `operaciones` o es administrador**; quien no, lee con su propio JWT. **No** validar la key en la ruta: sigue valiendo la decisión de la 001 (el backend solo exige JWT, como en `admin_users`). Lo que se acota es la credencial, no el acceso a la ruta.
- **Sí (2026-12-11, paso 13):** `get_tarea_options` **no regresa el correo** de los empleados. **No** regresar lo que ninguna pantalla pide.
- **No (2026-12-11, paso 13):** exigir que la ubicación de una tarea nueva, o a la que se cambia una existente, sea de las del usuario (lo pidió el review de seguridad). **Sigue valiendo** la decisión del 2026-12-11: las tareas de otros módulos (004) traen la del origen. Queda como riesgo, abajo, para que la 004 lo revise.
- **Sí (2026-12-11, paso 14):** el administrador es el **rol que Configuración de Tareas marca** con el campo Administrador = Sí. **No** el texto "admin" del nombre (`es_rol_administrativo`, el criterio de Accesos): cualquier rol cuyo nombre lo contenga, como un "Administrativo" de oficina, quedaría exento de los límites de áreas sin que la cuenta lo haya decidido.
- **Sí (2026-12-11, paso 14):** la marca va **en el renglón de Roles supervisores**, como un campo más del rol. Todo renglón es supervisor, así que un administrador lo es por construcción. **No** una tabla aparte de roles administradores: repetiría la lista de roles.
- **Sí (2026-12-11, paso 14):** al administrador **no le aplica el límite de áreas** (supervisa todas las de sus ubicaciones) pero **sí el permiso de solo lectura** y que sus ubicaciones son las de su registro. **No** eximirlo del solo lectura: es una restricción que la cuenta puso a propósito en esa ubicación.
- **Sí (2026-12-11, paso 14):** esto **sustituye** la decisión del 2026-12-10 de que el rol administrativo es supervisor aunque no esté en la configuración. Mientras la cuenta no marque ningún rol, nadie es administrador ni supervisor, y Descartar lo dice con el mensaje de "Configura los roles supervisores de Tareas". **No** dejar el texto "admin" como respaldo: mezclaría las dos definiciones.

## Preguntas abiertas

Ninguna. Las siete se resolvieron (seis el 2026-12-10 y la del administrador el 2026-12-11, paso 14) y están en "Decisiones tomadas y descartadas".

## Riesgos identificados

| Riesgo | Mitigación |
| --- | --- |
| Reinstalar el form deja el folio sin sufijo y con `next` en 1, aunque la cuenta ya tenga folios | Re-guardar Options > Folio en LinkaForm tras el paso 2, con Next = el último folio emitido: ese número es el último usado y el siguiente sale +1. En seguridad se guardó 11 y la tarea siguiente salió TA-00012, sin repetidos (riesgo transversal del roadmap) |
| Cambiar Fecha compromiso y Fecha cierre de date a datetime con el mismo `field_id` deja valores viejos con otro formato | Solo hay tareas de prueba: la migración del paso 5 los reescribe. Mientras, el backend compara y filtra fechas con y sin hora (la que no trae hora vence al terminar el día) |
| Las tareas de prueba de la 001 no tienen Tipo ni Lugar, requeridos desde el paso 2, y su estatus viejo (pendiente, en_proceso, cancelada) ya no es una opción del form: LinkaForm rechaza editarlas, comentarlas o cambiarles el estatus ("Estatus: Respuesta incorrecta"). Tampoco se puede crear con el alta de la 001 | Entre el paso 2 y el 5 las viejas solo se leen. El paso 5 les pone Tipo, Lugar y el estatus nuevo. El alta con Tipo y Lugar existe en el backend (paso 4), `tareas_sdk.py` reenvía los campos (paso 6) y el modal los manda (paso 8) |
| Una ubicación sin renglones en el catálogo de áreas no aparece en el selector de Ubicación (el bloque sale de Áreas de las Ubicaciones) | Igual que en Incidencias; se documenta y se prueba con una ubicación con áreas |
| Si la cuenta no tiene registro de Configuración de Tareas, nadie es supervisor y nadie puede descartar | El backend responde con un mensaje claro ("Configura los roles supervisores de Tareas") y el panel oculta Descartar |
| Subir `get_roles_usuario` a un lugar compartido puede alterar a Accesos | Accesos sigue llamando la misma función con la misma firma y resultado; se prueba un check-in de turno después del cambio |
| El grupo de eventos crece con cada acción y se reescribe completo | El volumen por tarea es bajo; el control optimista evita que dos escrituras se pisen |
| Reinstalar el form Áreas de las Ubicaciones desde el XML reemplaza las plantillas PDF, las reglas y el workflow de la cuenta con los del repo | Antes de instalar en cada cuenta se compara contra el XML (campos, plantillas, reglas, workflow) y se respalda el form. En seguridad coincidían, salvo la regla "Tipo de Anden", que la cuenta no tenía y llegó con la instalación |
| El modelo del catálogo Áreas de las Ubicaciones en una cuenta puede ser más viejo que el del repo (en seguridad no tenía "Utilizar Area en:" ni "Multiple Ubicacion"), y la instalación del catálogo reemplaza el modelo. El catálogo trae filtros propios de la cuenta (62 en seguridad) que el XML no incluye | Se instala solo ese catálogo, sin cargar datos, no `-i catalogs` del módulo entero. Antes se respaldan el modelo y los filtros y se compara campo por campo. En seguridad solo entraron los dos campos; los 62 filtros y las 212 filas quedaron intactos. El filtro de áreas de Tareas lee los registros del form (`get_areas_por_uso`), no este modelo |
| Tocar "Utilizar Area en" del módulo `location` puede afectar a Incidencias | Solo se agrega una opción; las áreas ya marcadas para Incidencias no cambian y se prueba el modal de Incidencias después |
| El `Select` de Radix (2.1.6) dentro de un `<form>` avisa un cambio con valor vacío cuando su valor se asigna por programa antes de que existan sus `<option>` ocultas (por ejemplo, al hacer `form.reset` con los datos de una tarea), y react-hook-form lo toma como una elección y deja el campo en blanco. Pasó con Ubicación, Área y Especialidad al abrir la edición | El modal envuelve cada `onValueChange` con `choose`, que ignora el valor vacío: ningún renglón vale "", el "sin valor" es `__none__`. Aplica a cualquier select con el valor asignado por programa dentro de un `<form>` (los diálogos del paso 9). Se vio con un log en cada `onValueChange` y se probó recargando la página y abriendo la edición |
| `EvidenciaCaptura` lo comparten Incidencias, Seguimientos, Afectación patrimonial y Tareas; cambiarla puede alterar sus modales | La opción `soloFotos` es nueva y viene apagada: sin ella el componente hace lo mismo que antes (solo se envolvió en un `{!soloFotos && ...}` la parte de Video, Documento y nota de voz). Se vio la barra completa (Foto, Video, Documento y micrófono) en el modal de Tareas, en los comentarios del panel y en Nueva incidencia |
| Las pruebas viven en `addons/test/sdk_testing`, que es un repo aparte (`linkaform/sdk_testing`, submódulo de `addons`) con su propio flujo de ramas y PR. En esta máquina está en `master`, 56 commits detrás de `origin/master`; `lkf-sanic-apps` está 16 detrás (lo avisa el runner) | El paso 12 las commitea en ese repo y luego sube el puntero en `addons`. Antes de pushear se trae `origin/master` en cada uno, para no mandar una rama vieja ni probar contra un Sanic atrasado |
| Correr las pruebas de Sanic pide la imagen `linkaform/sanic-app:test` (develop más pytest), que no estaba en la máquina | Se armó con `cd lkf-sanic-apps && ./lkf build test`: solo suma pytest a la imagen local de develop y no toca ningún repo. Sin ella el runner avisa "falta la imagen" con ese mismo comando |
| Si la cuenta no tiene configuración de menús, nadie tiene la key y el selector de Responsable sale vacío | Sin la key tampoco se entra a Tareas, así que no hay a quién mostrarle el selector; se documenta |
| Tareas solo funcionaba para el dueño de la cuenta: `operaciones` no estaba en el registro de permisos, así que a un usuario con la key no se le compartían la forma Tareas ni los catálogos (visto con el JWT de Miguel Hidalgo: `get_tarea_options` regresaba `users: []` y reasignar fallaba) | Se registra `operaciones` en `key_permits` (`addons/modules/base/items/scripts/Base/base_utils.py`) y Sanic lee los catálogos con la cuenta. Quien ya tenía la key debe reaplicar los permisos de su menú (guardar su asignación de nuevo o reaplicar todos desde Administración de menús). En producción `tareas_sdk` debe estar instalado como script para que su id se comparta; donde no lo está el id se omite y solo se avisa. El registro vive en el repo `modules`, que tiene una rama por cuenta |
| Quien tiene la key puede crear una tarea en una ubicación que no es suya, o cambiar una a otra (el backend solo valida que la ubicación y el área existan) | Decisión del 2026-12-11: las tareas de otros módulos (004) traen la ubicación del origen. No da acceso a ver lo ajeno (la visibilidad no cambia), pero sí a poner una tarea en la lista de otra planta. La 004, que define qué ubicaciones usa cada origen, decide si el alta y el cambio de ubicación se acotan a las del usuario o a las que supervisa |
| `escritura` y `sin_limite` se calculan por ubicación, no por área: un supervisor con un área de solo lectura y otra de escritura en la misma ubicación cuenta como de escritura en las dos | Es lo que entrega `get_ubicaciones_permitidas`, el mismo cálculo que usa Accesos. Si una cuenta necesita distinguirlo, se amplía esa función (con la prueba de Accesos) y no se duplica el cálculo en Tareas |
| Con áreas limitadas, una tarea sin área desaparece para el supervisor limitado | Es la regla elegida (ver Decisiones). Quien use áreas limitadas debe crear las tareas con área; el alta la sigue permitiendo vacía porque las tareas de otros módulos (004) heredan la del origen |
| `_patch` escribe con el JWT de la cuenta, así que el permiso que se revisa antes es el único freno: un método de escritura nuevo que no pase por `_get_record(write=True)` dejaría escribir a quien solo ve | Un solo camino para leer un registro que se va a cambiar, y una prueba que recorre los métodos de escritura con un supervisor de solo lectura y espera 403 en cada uno |
| Una cuenta que ya tenía administradores por el texto "admin" en el nombre del rol (seguridad: Admin) deja de tenerlos hasta que marque el rol en Configuración de Tareas | Es lo decidido en el paso 14. En seguridad se marcó Admin. Las demás cuentas, al instalar el form actualizado, abren Configuración de Tareas y ponen Administrador = Sí en el renglón de cada rol que lo sea; mientras, esos usuarios siguen siendo supervisores si su rol ya estaba en la lista, pero con el límite de áreas |
| Reinstalar Configuración de Tareas en una cuenta reemplaza su definición con la del XML; los registros ya capturados se conservan, pero sus renglones viejos no traen el campo Administrador y cuentan como No | Antes de instalar se compara el form de la cuenta contra el XML y se respalda su definición |

## Lo que **no** está en esta spec

- Bolsa por rol, Disponible, Tomar tarea y Liberar (003).
- Crear tareas desde otros módulos y el origen extendido (004).
- Verificación de eficacia (005), exportar (006), SLA (007), recurrencia (008), escalamiento y notificaciones (009), tablero y métricas (010), contratistas (011) y móvil (012).
