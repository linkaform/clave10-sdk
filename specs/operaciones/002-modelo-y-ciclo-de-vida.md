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
                   requerida y Área opcional, solo de las áreas marcadas para Tareas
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
- La hoja de la semilla se crea en Google Sheets con las columnas Especialidad y Estatus, compartida por enlace como la de Rol.

**Áreas para Tareas.** El campo "Utilizar Area en" del form Áreas de las Ubicaciones (`location/items/forms/Ubicaciones/areas_de_las_ubicaciones.xml:1323`) y de su catálogo:
- Gana la opción `tareas`, junto a `incidencias`.
- El Área del Lugar solo ofrece las áreas marcadas para Tareas, igual que Incidencias con las suyas.
- Cada cuenta marca sus áreas. Si no marca ninguna, el selector de Área sale vacío; como el Área es opcional, no bloquea el alta.

**Form Configuración de Tareas** (`operaciones/items/forms/Operaciones/`):
- Un registro por cuenta.
- Grupo **Roles supervisores**, con el catálogo Rol de base (`base/items/catalogs/Base/rol.xml`).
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

**Quién puede hacer qué** (cualquier otro usuario recibe 403):

| Acción | Creador | Ejecutor | Supervisor de la ubicación |
| --- | --- | --- | --- |
| Ver, comentar | sí | sí | sí |
| Editar datos | sí | sí | sí |
| Iniciar, pausar, reanudar, completar | sí | sí | sí |
| Reasignar | sí | sí | sí |
| Descartar | no | no | **sí** |

**Supervisor:**
- Es el usuario que tiene, en el grupo Roles de su registro de *Configuracion Areas y Empleados*, alguno de los roles de "Roles supervisores".
- Un usuario con rol administrativo (`es_rol_administrativo`, `lkf-sanic-apps/addons/accesos/service.py:6987`) también es supervisor, aunque su rol no esté en la configuración.
- **Sus ubicaciones** son las de su grupo Áreas en ese mismo registro (`get_ubicaciones_permitidas`, `lkf-sanic-apps/addons/employee/app.py:235`).
- Hoy la lectura de roles vive en Accesos (`get_roles_usuario`, `lkf-sanic-apps/addons/accesos/service.py:721`). Esta spec la reutiliza desde Tareas sin cambiar su comportamiento en Accesos. Por ejemplo, se sube a `Employee` y Accesos la sigue llamando igual.

**Responsable:**
- En pantalla se sigue llamando "Responsable". En el modelo es el ejecutor.
- Solo puede serlo un empleado con la key `operaciones`. `get_tarea_options` ofrece solo a esos; la consulta es la misma que usa `list_users_menu_items` (`addons/modules/base/items/scripts/Base/menus_admin.py:398`).
- Crear, editar o reasignar a alguien sin la key se rechaza con 400.
- Así nadie recibe una tarea que no puede ver. Quien no usa la web, como un guardia, podrá recibir tareas cuando llegue la app móvil (012), que revisará esta regla.

Rutas en `lkf-sanic-apps` y opciones de `tareas_sdk.py`. Esta spec agrega o cambia:

```text
list_tareas        + locations[] (ubicaciones del header); facets nuevos: type, location, area, specialty
get_tarea          + type, root_cause, location, area, specialty, taken_at, paused_since,
                     paused_seconds, wait_reason, next_review, discard_reason, discard_justification,
                     closing_photos, events[], can { start, pause, resume, complete, discard, reassign, edit }
get_tarea_options  + types, locations (las del usuario), areas por ubicación, specialties,
                     wait_reasons, discard_reasons, is_supervisor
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
   - Reinstalar y **volver a guardar Options > Folio** en LinkaForm.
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
   - Se les pone una ubicación; en las fechas, la hora se fija al final del día.
   - Prueba: la lista ya no muestra estatus viejos.
6. **`tareas_sdk.py`.**
   - Opciones nuevas en el DISPATCHER y `change_status` fuera.
   - Prueba: cada opción responde con un JWT de usuario.
7. **Front: servicio y hooks.** `tareas-sdk.ts` y `useTareas.ts`, con tipos y mutaciones por acción. La lista manda las ubicaciones del header (`clave10/src/store/useSelectedLocationsStore.ts`).
8. **Front: modal.**
   - Tipo con 3 botones, con el estilo de `clave10/src/components/modals/add-accion-correctiva.tsx`.
   - "Agregar qué la causó", Ubicación (default: la primera del header), Área filtrada por ubicación y por "Utilizar Area en: Tareas", y Especialidad opcional.
   - Fecha compromiso sigue opcional, ahora con hora.
   - Prueba: crear una correctiva con causa, lugar y especialidad, y otra sin especialidad ni fecha.
9. **Front: panel.**
   - Botones según `can`.
   - Diálogos de Pausar (motivo + próxima revisión), Completar ("Subir foto de evidencia y completar" como principal, "Completar sin foto" como secundaria, con `EvidenciaCaptura`) y Descartar (motivo + justificación).
   - "Cambiar responsable" pasa a ser Reasignar.
   - Datos nuevos (tipo, causa, lugar, especialidad, tiempos, última pausa) e Historial con eventos.
   - Prueba: recorrer el ciclo desde el panel y ver cada evento en Historial.
10. **Front: lista.**
    - Columnas Tipo, Lugar y Especialidad; badges de los estatus nuevos; "En espera" muestra la próxima revisión.
    - Filtros de tipo, ubicación, área y especialidad en chips y panel lateral.
    - Prueba: filtrar por especialidad y por ubicación del header.
11. **Pruebas automatizadas.**
    - Unitarias en `addons/test/sdk_testing/operaciones/`, siguiendo `base/usuarios/unit/` y `_test_template/`, con la marca `unit`: no requieren conexión.
    - Cubren cada transición válida e inválida, quién puede hacer cada acción (incluido descartar solo el supervisor), las validaciones de pausar y descartar, la suma del tiempo pausado y el rechazo por `updated_at` viejo.
    - Prueba: `pytest operaciones/ -m unit -v` pasa dentro del contenedor de pruebas (`./lkf start test`).
12. **Commits.**
    - Commit y push en cada submódulo (`addons`, `lkf-sanic-apps` y su `app/modules`, `clave10`) y luego los punteros del paraguas.
    - Verificar con `git submodule foreach 'git log --oneline @{u}..HEAD'`.

## Criterios de aceptación

- [ ] El catálogo Especialidades tiene la semilla y el form Configuración de Tareas tiene al menos un rol supervisor en la cuenta de prueba.
- [ ] Crear una tarea sin ubicación se rechaza; con ubicación, tipo, causa, área y especialidad las guarda y nace en `asignada` con evento `creada`.
- [ ] Especialidad y Fecha compromiso son opcionales: una tarea sin ellas se crea.
- [ ] El Área del Lugar solo ofrece áreas marcadas con "Utilizar Area en: Tareas".
- [ ] El selector de Responsable solo ofrece empleados con la key `operaciones`. Crear, editar o reasignar a alguien sin la key se rechaza con 400.
- [ ] Un usuario con rol administrativo supervisa (ve, reasigna y descarta) las tareas de sus ubicaciones sin estar en la configuración.
- [ ] El creador y el ejecutor ven la tarea; el supervisor la ve si su ubicación está entre las suyas; un tercero no la ve y recibe 403 en `get_tarea` y en las acciones.
- [ ] Un supervisor no ve las tareas de una ubicación que no es suya, salvo que sea creador o ejecutor.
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
- **Sí (2026-12-10):** "Tareas" se agrega a "Utilizar Area en", y el Área solo ofrece las áreas marcadas, como Incidencias. **No** todas las áreas de la ubicación.
- **Sí (2026-12-10):** en pantalla se queda **"Responsable"**. **No** "Ejecutor", que solo se usa dentro de la spec.
- **Sí (2026-12-10):** un usuario con **rol administrativo** es supervisor aunque no esté en la configuración. Así un admin no se queda sin ver tareas mientras se configura la cuenta.
- **Sí (2026-12-10):** solo se asigna a quien tiene la **key `operaciones`**. **No** avisar por correo o push a quien no entra a Tareas (eso es de la 009), ni aceptarlo hasta la 012.

## Preguntas abiertas

Ninguna. Las seis se resolvieron el 2026-12-10 y están en "Decisiones tomadas y descartadas".

## Riesgos identificados

| Riesgo | Mitigación |
| --- | --- |
| Reinstalar el form deja el folio sin contador | Re-guardar Options > Folio en LinkaForm tras el paso 2 (riesgo transversal del roadmap) |
| Cambiar Fecha compromiso y Fecha cierre de date a datetime con el mismo `field_id` deja valores viejos con otro formato | Solo hay tareas de prueba: la migración del paso 5 los reescribe |
| Una ubicación sin renglones en el catálogo de áreas no aparece en el selector de Ubicación (el bloque sale de Áreas de las Ubicaciones) | Igual que en Incidencias; se documenta y se prueba con una ubicación con áreas |
| Si la cuenta no tiene registro de Configuración de Tareas, nadie es supervisor y nadie puede descartar | El backend responde con un mensaje claro ("Configura los roles supervisores de Tareas") y el panel oculta Descartar |
| Subir `get_roles_usuario` a un lugar compartido puede alterar a Accesos | Accesos sigue llamando la misma función con la misma firma y resultado; se prueba un check-in de turno después del cambio |
| El grupo de eventos crece con cada acción y se reescribe completo | El volumen por tarea es bajo; el control optimista evita que dos escrituras se pisen |
| Una cuenta que no marca áreas para Tareas ve el selector de Área vacío | El Área es opcional y no bloquea el alta; en seguridad se marcan áreas en el paso 1 |
| Tocar "Utilizar Area en" del módulo `location` puede afectar a Incidencias | Solo se agrega una opción; las áreas ya marcadas para Incidencias no cambian y se prueba el modal de Incidencias después |
| Si la cuenta no tiene configuración de menús, nadie tiene la key y el selector de Responsable sale vacío | Sin la key tampoco se entra a Tareas, así que no hay a quién mostrarle el selector; se documenta |

## Lo que **no** está en esta spec

- Bolsa por rol, Disponible, Tomar tarea y Liberar (003).
- Crear tareas desde otros módulos y el origen extendido (004).
- Verificación de eficacia (005), exportar (006), SLA (007), recurrencia (008), escalamiento y notificaciones (009), tablero y métricas (010), contratistas (011) y móvil (012).
