# SPEC operaciones-013 — Tareas: tipos con campos propios (primer caso: solicitudes de apoyo de Seguridad)

> **Status:** Approved
> **Depends on:** operaciones-002 (implementada en la rama `operaciones-tareas`)
> **Date:** 2026-12-12
> **Fuente:** Excel "Solicitud area Investigaciones" del cliente ("Reporte solicitud apoyo de Seguridad"), transcrito en el Anexo.
> **Objective:** Que cada cuenta habilite en Tareas tipos propios con sus campos extra, y que el primer caso sea el de un cliente que hoy pide apoyo al área de Seguridad en un Excel:
> - cuatro tipos nuevos: Investigación, Análisis de zona, Análisis carretero y Otro;
> - los campos de cada uno: estados, siniestro, afectado, fechas y motivo de viaje;
> - título, prioridad y responsable por defecto, para que la oficina solo llene su solicitud;
> - un solicitante que ve su solicitud, la comenta y la corrige mientras Seguridad no la inicia;
> - un informe como archivo al cerrar;
> - una pantalla Solicitudes, además de Tareas.

> **Dónde vive cada pieza (2026-12-15):** los cuatro tipos de solicitud, sus ocho campos y "Tipos habilitados" son **del cliente Chubb**, no de lo genérico. Lo genérico (`lkf_addons` y `lkf-sanic-apps`) conserva el **mecanismo** (registro de tipos, juegos de campos, permisos del solicitante, cierre con informe, menú Solicitudes) y solo ofrece Tarea, Correctiva y Preventiva. Chubb trae sus datos: la forma en `modules/operaciones/items/forms/Operaciones/{tareas,configuracion_de_tareas}.xml` y la clase `Tareas` en `modules/operaciones/items/scripts/Operaciones/operaciones_service.py` (rama `chubb` de cada repo); `routes.py` la carga si la cuenta la tiene. Donde el texto de abajo dice "la forma" o "el backend" de los tipos de solicitud, se refiere a esas piezas.

---

## Por qué existe esta spec

Un cliente maneja las solicitudes de apoyo a Seguridad en un Excel con dos formularios:

- **Requisitos apoyo de investigación:** oficina, estado de ocurrencia, siniestro, afectado, archivos y descripción.
- **Requisitos apoyo de análisis de zona/carretero:** estado origen, estado destino, fechas del viaje, motivo del viaje y descripción.

Las oficinas lo llenan y lo mandan; Seguridad lo atiende. Es trabajo con responsable, estatus, comentarios, evidencia e historial, que es lo que ya hace Tareas. Lo que cambia son los **tipos** y los **campos** de cada uno.

**Por qué en la misma forma Tareas** (el dueño del producto preguntó si convenía una adaptación, heredar el módulo o usar formas distintas):

- El ciclo de vida, los permisos, el historial, los filtros y la lista ya existen. Una solicitud de apoyo es una tarea con un tipo nuevo.
- **No se hereda.** En el SDK un módulo nuevo no hereda de otro: usa `self.load` (`lkf-claude/knowledge/conventions/inheritance.md`). Además, `load('Operaciones')` en addons solo trae el modelo; la lógica de Tareas vive en Sanic.
- **No se copia la forma por cuenta.** Un override de `tareas.xml` en la rama de la cuenta es un fork de unas 3,177 líneas que las fases 003 a 012 seguirán cambiando, y `operaciones/routes.py:14-16` instancia `Tareas` sin gancho de subclase.
- **No se crea una forma de solicitud aparte.** Serían dos registros ligados por origen: `create_tarea` fija el origen en manual (`app.py`, alrededor de la línea 1250), habría una pantalla nueva y la sincronía entre los dos. Solo se justificaría si una solicitud generara varias tareas o pidiera folio o estatus propios.

Se parametriza Tareas: un **registro de tipos con campos propios** que cada cuenta habilita en Configuración de Tareas. Sin tipos habilitados, la cuenta ve lo mismo que hoy.

## Alcance

**Dentro:**

- **Tipos nuevos en el form Tareas:** `investigacion`, `analisis_zona`, `analisis_carretero` y `otro`. Los tres tipos base no cambian.
- **Campos nuevos en el form Tareas**, opcionales en la forma y exigidos por tipo en el backend: tres estados, Siniestro, Afectado, fechas y motivo de viaje, y Archivos de cierre.
- **Configuración por cuenta.** Configuración de Tareas suma el grupo "Tipos habilitados": qué tipos usa la cuenta, con su responsable y su prioridad por defecto.
- **Alta por defecto.** Título derivado, prioridad y responsable por defecto del tipo.
- **Permisos del solicitante.** Quien solo es el creador de una solicitud la ve, la comenta y la corrige mientras está Asignada; no la opera.
- **Cierre con informe.** Completar una solicitud pide al menos un archivo.
- **Backend.** Registro de tipos y campos, validación por tipo, `extra` en alta, edición, detalle y filas, filtro por Estado y tipos ofrecidos según la llave de menú de quien llama.
- **Front.** Campos extra en el modal y el panel de Tareas, cierre con documentos y una **pantalla Solicitudes** con su propio alta.
- **Llave de menú `solicitudes`** para la pantalla Solicitudes.
- **Pruebas automatizadas** de los tipos, los campos, los permisos y la configuración.

**Fuera de alcance (fases del roadmap u otras specs):**

- Bolsa por rol y Tomar tarea (003): hasta entonces cada tipo cae a un responsable por defecto.
- SLA y fecha objetivo (007); avisos al solicitante al cerrar y recordatorios (009).
- Exportar a Excel o PDF (006): el cliente hoy usa Excel y lo va a pedir.
- Tablero y métricas (010).
- Varias tareas por solicitud, y un folio o estatus propios de la solicitud.
- Que el solicitante cancele su solicitud.
- Cargar las oficinas del cliente como Ubicaciones y configurar a Seguridad: es carga de datos, ver los riesgos.

## Modelo de datos

### Tipos

Tipo es el radio de `tareas.xml` (`tarea | correctiva | preventiva`). Suma cuatro valores. "Solicitud" quiere decir que aplican los permisos del solicitante, el cierre con informe y los defaults de abajo.

| Valor | Etiqueta | Solicitud | Juego de campos | Título derivado |
| --- | --- | --- | --- | --- |
| `tarea`, `correctiva`, `preventiva` | los de hoy | no | — | el que escribe quien captura |
| `investigacion` | Investigación | sí | investigación | `Investigación · {siniestro} · {oficina}` |
| `otro` | Otro | sí | investigación | `Solicitud de apoyo · {oficina}` |
| `analisis_zona` | Análisis de zona | sí | viaje | `Análisis de zona · {origen} → {destino}` |
| `analisis_carretero` | Análisis carretero | sí | viaje | `Análisis carretero · {origen} → {destino}` |

El Tipo de una solicitud **no se edita**: cambiaría el juego de campos. Si se eligió mal, Seguridad la descarta y la oficina captura otra.

### Campos nuevos

Todos van en `tareas.xml` como **opcionales** (un campo requerido rompería las tareas que ya existen) con `field_id` nuevo, fijado en el XML y en `operaciones/model.py`. Lo que cada tipo exige lo valida el backend.

| Campo | Tipo de campo | Valores | Juego | Obligatorio |
| --- | --- | --- | --- | --- |
| Estado de ocurrencia | select | los 32 estados | investigación | en Investigación; en Otro no |
| Siniestro | texto | libre | investigación | en Investigación; en Otro no |
| Afectado | texto | libre | investigación | no |
| Estado origen | select | los 32 estados | viaje | sí |
| Estado destino | select | los 32 estados | viaje | sí |
| Fecha inicio de viaje | fecha | — | viaje | sí |
| Fecha término de viaje | fecha | no anterior al inicio | viaje | sí |
| Motivo de viaje | radio | Trabajo, Personal, Otro | viaje | sí |
| Archivos de cierre | archivos | documentos | solicitudes | sí, al completar |

- **Estados:** tres `select` con las 32 opciones, no el catálogo `estados`. Una forma no puede tener el mismo catálogo dos veces (`lkf-claude/knowledge/operacion/operacion_catalogos.md:9`; ninguna de las 140 formas de `lkf_addons` con campos de catálogo lo repite). El valor que se guarda es el nombre del estado, con acentos, para que se lea en filtros y reportes. La lista es una sola constante del backend y el XML se genera de ella; una prueba compara las dos.
- **Descripción es obligatoria** en todos los tipos de solicitud. En los tipos base sigue opcional.
- **Fecha compromiso** sigue opcional y a mano: el Excel no la trae. El SLA es de la 007.

### Del Excel a Tareas

| En el Excel | En Tareas |
| --- | --- |
| Fecha y Hora (automáticas) | Fecha de creación del registro: el panel ya la muestra y la pantalla Solicitudes suma la columna Creada |
| Tipo de solicitud | Tipo |
| Solicitante | Creador: quien captura |
| Oficina | Lugar: la **Ubicación** (el Área es opcional) |
| Estado ocurrencia / origen / destino | Estado de ocurrencia / origen / destino |
| Siniestro, Afectado | Siniestro, Afectado |
| Archivos adjuntos | Evidencias y Fotos, que la tarea ya tiene |
| Descripción | Descripción |
| Fecha inicio / término viaje, Motivo de viaje | los mismos campos |

**Oficina.** Las 38 oficinas son Ubicaciones de la cuenta. El selector del modal ofrece las ubicaciones del usuario, así que una oficina solo puede elegir la o las suyas. El Excel no trae Oficina en el formulario de análisis, pero la Ubicación es obligatoria en Tareas y decide qué supervisor ve la solicitud: también se pide ahí, y por defecto es la del solicitante.

### Configuración por cuenta

Configuración de Tareas (`configuracion_de_tareas.xml`) suma el grupo **Tipos habilitados**, con un renglón por tipo:

- **Tipo:** uno de los de solicitud.
- **Responsable por defecto:** empleado del catálogo Empleados, con la key `operaciones` (la regla de la 002 para el Responsable).
- **Prioridad por defecto:** Baja, Media, Alta o Crítica; Media si queda vacío.
- **Ubicación (opcional):** vacía = renglón genérico, vale en cualquier ubicación; con valor, solo rige en esa ubicación y gana sobre el genérico.

Reglas:
- Sin renglones, la cuenta solo ofrece los tres tipos base: las demás cuentas no cambian.
- Un tipo de solicitud sin renglón, o sin responsable por defecto, no se puede crear: 400 con un mensaje que dice qué configurar.
- Si hay más de un registro de configuración, los renglones de Tipos habilitados se juntan de todos: para cada (tipo, ubicación) manda el del registro más reciente que lo tenga (si se borra un tipo del último registro, rige el del anterior). Los renglones de Roles supervisores se resuelven igual, por (rol, tipo, ubicación): cada renglón puede traer Tipo y Ubicación opcionales (vacío = todos), y Administrador = Sí vale solo donde aplica el renglón (ver el paso 15 de la spec 002).
- Al dar de alta, el responsable y la prioridad salen del renglón de la ubicación elegida y, si no hay, del genérico; si el tipo solo tiene renglones con otra ubicación, 400 ("no está habilitado para la ubicación").

### Alta de una solicitud

Quien captura elige Tipo, Oficina, los campos del tipo, Descripción y adjuntos. **No** escribe Título, Prioridad ni Responsable: el backend los pone.

- **Título:** el derivado de la tabla de Tipos. Se recalcula al editar y no se acepta uno escrito.
- **Prioridad y Responsable:** los de "Tipos habilitados". Si Seguridad da de alta desde Tareas, el modal los muestra ya llenos y puede cambiarlos; la pantalla Solicitudes no los muestra.
- Nace Asignada, con el evento `creada` y el tipo.

### Permisos de una solicitud

Quien **solo es creador** (la oficina) es el solicitante. Si además es el responsable o supervisor de esa tarea, rigen esas relaciones.

| Acción | Solicitante | Responsable | Supervisor de la ubicación | Supervisor de solo lectura |
| --- | --- | --- | --- | --- |
| Ver | sí | sí | sí | sí |
| Comentar | sí | sí | sí | no |
| Editar datos | sí, solo en Asignada | sí | sí | no |
| Iniciar, pausar, reanudar, completar | no | sí | sí | no |
| Reasignar | no | sí | sí | no |
| Descartar | no | no | **sí** | no |

- El solicitante edita los datos de la solicitud (Oficina, campos del tipo, Descripción y adjuntos), no el Tipo ni lo que el backend pone.
- En En progreso o En espera, editar responde 409 al solicitante; en Completada o Descartada, como siempre.
- Lo demás es 403 con un mensaje que lo explica.
- La visibilidad no cambia: creador, responsable y supervisor de la ubicación. Cada oficina ve las suyas; Seguridad, las de sus ubicaciones.

### Cierre con informe

Para los tipos de solicitud, **Completar** pide al menos un archivo en Archivos de cierre. Las fotos de cierre siguen siendo opcionales. El evento `completada` lleva cuántos archivos se entregaron. El panel muestra el informe en su propia sección para que la oficina lo descargue.

### Llave de menú y pantalla Solicitudes

- La pantalla **Solicitudes** (`/dashboard/operaciones/solicitudes`) usa la key `solicitudes`. Comparte con `operaciones` la forma Tareas, los catálogos y el script `tareas_sdk` (`key_permits` en `addons/modules/base/items/scripts/Base/base_utils.py`). El menú lo instala el módulo (`items/menus`); los elementos de Solicitudes, solo en la rama de la cuenta que los usa (Chubb).
- Quien solo tiene `solicitudes` no entra a Tareas ni ve los tipos base.
- **El backend lo hace cumplir**, porque hoy solo exige JWT: con solo `solicitudes`, `get_tarea_options` ofrece únicamente los tipos de solicitud habilitados y `create_tarea` rechaza con 403 cualquier otro tipo. Con `operaciones`, ofrece los base y los habilitados.
- Tareas y Solicitudes muestran los mismos registros; Solicitudes solo filtra por tipos de solicitud.
- **Elementos del menú Operaciones** (web), con el mismo contrato que los de Incidencias: `+ Nueva ...` abre el alta (`?action=`) y `Abiertas` y `Cerradas` filtran por estatus (`?status=`). Los instala `lkfaddons.py install -m operaciones -i menus`:

| Sección | Elemento | Key | Ruta |
| --- | --- | --- | --- |
| Tareas | + Nueva Tarea | `nueva_tarea` | `/dashboard/operaciones/tareas?action=nueva_tarea` |
| Tareas | Abiertas | `tareas_abiertas` | `/dashboard/operaciones/tareas?status=abierto` |
| Tareas | Cerradas | `tareas_cerradas` | `/dashboard/operaciones/tareas?status=cerrado` |
| Tareas | Todas | `operaciones` | `/dashboard/operaciones/tareas` |
| Solicitudes | + Nueva Solicitud | `nueva_solicitud` | `/dashboard/operaciones/solicitudes?action=nueva_solicitud` |
| Solicitudes | Abiertas | `solicitudes_abiertas` | `/dashboard/operaciones/solicitudes?status=abierto` |
| Solicitudes | Cerradas | `solicitudes_cerradas` | `/dashboard/operaciones/solicitudes?status=cerrado` |
| Solicitudes | Todas | `solicitudes` | `/dashboard/operaciones/solicitudes` |

  - **Abiertas** son las Asignadas, En progreso y En espera; **Cerradas**, las Completadas y Descartadas.
  - Solo `operaciones` y `solicitudes` abren permisos (`key_permits`); las otras seis son keys de navegación y se asignan junto con la de su sección.
  - El front guarda el menú en el navegador hasta que la persona cierra sesión y vuelve a entrar, como con cualquier menú nuevo.

### Rutas y opciones de `tareas_sdk.py`

Las claves de la API están en inglés, como las de la 002. Esta spec agrega o cambia:

```text
get_tarea_options  + types[] { value, label, request, fields[] }  (los habilitados, según la llave de quien llama)
                   + states[] (los 32)
list_tareas        + requests_only (solo tipos de solicitud); facet nuevo: state (cualquiera de los tres)
get_tarea          + extra { occurrence_state, origin_state, destination_state, claim, affected,
                     trip_start, trip_end, trip_reason }, closing_files[]; can.edit según el tipo y la relación
create_tarea       + extra {…}; sin title, priority ni responsible en los tipos de solicitud
update_tarea       + extra {…}
complete_tarea     + closing_files[] (obligatorio en los tipos de solicitud)
```

- Cada clave de `extra` solo aplica a los tipos de su juego; una que no corresponde al tipo se rechaza con 400.
- Hoy `routes.py` (líneas 72 a 99) y `tareas_sdk.py` (70 a 95) solo dejan pasar una lista blanca de parámetros: hay que declarar los nuevos en los dos.

## Plan de implementación

Antes del paso 3, la verificación de los criterios de la 002 debe estar cerrada: el paso 3 reinstala la forma maestra en seguridad. Los pasos 4 a 6 llevan sus unitarias; el 7 las revisa.

1. **Registro de tipos y campos en Sanic** (`lkf-sanic-apps/addons/operaciones/app.py`).
   - `TYPE_REGISTRY` (etiqueta, si es solicitud, juego de campos, título), `EXTRA_FIELDS` (clave, campo, tipo, obligatoriedad por tipo) y la lista de estados.
   - Primero un refactor sin cambio de comportamiento: `TYPES`, `EDIT_LABELS`, `FACET_KEYS` y `get_tarea_options` salen del registro y los tres tipos base se comportan igual.
   - Prueba: las 184 unitarias de la 002 siguen verdes.
   - Cómo quedó (`lkf-sanic-apps/addons/operaciones/app.py`, constantes de clase): `ESTADOS` (los 32) con `STATE_OPTIONS`, `TRIP_REASONS`, `FIELDSETS` (los juegos `investigation` y `trip`, con el orden de sus campos), `EXTRA_FIELDS` (los ocho campos con etiqueta, tipo de campo, opciones y los tipos que lo exigen; la llave es la de la API y también el nombre del campo en `fields`, que se agrega en el paso 2) y `TYPE_REGISTRY` (los siete tipos con etiqueta, si es solicitud, juego y plantilla del título, que usa las llaves de la API y `office`). `TYPES` sale del registro y **sigue siendo solo los tres base**: los de solicitud los habilita la cuenta (paso 4), así que `create_tarea` y `get_tarea_options` no cambian. `EDIT_LABELS` suma la etiqueta de cada campo propio. `FACET_KEYS` es `BASE_FACET_KEYS` más las llaves que declare un campo propio con `facet` (hoy ninguno; el de Estado se declara en el paso 5).
   - Prueba (hecha): las 184 de la 002 siguen verdes y `test_unit_tipos.py` (nuevo) suma 5, 189 en total: los tipos que ofrece toda cuenta son los tres base, las llaves de facet y las etiquetas de edición de siempre no cambian, los 32 estados y los tres motivos son los del Excel, el registro trae los tres tipos base y los cuatro de solicitud con su juego y un título que solo usa llaves de su juego, y cada campo propio está en un solo juego y lo exigen solo los tipos que lo llevan. Se rompió `app.py` a propósito 9 veces, una a la vez, y cada cambio hizo fallar al menos una prueba. `ruff` limpio y SKIPPED sin errores en el back de addons. En vivo en seguridad, con Sanic reiniciado: `get_tarea_options` ofrece los tres tipos, el facet de tipo filtra (3 correctivas) y la lista sigue en 17 tareas.
2. **XML y modelo** (`addons/lkf_addons/addons/operaciones/`).
   - `tareas.xml`: cuatro opciones de Tipo y los campos de la tabla, con `ObjectId` nuevos; versión y `updated_at` al día.
   - `configuracion_de_tareas.xml`: el grupo "Tipos habilitados"; versión al día.
   - `model.py` y `Tareas.fields`: las claves nuevas.
   - Prueba: los XML son XML válidos, sin ids repetidos, y los ids de `model.py` y de `Tareas.fields` coinciden.
   - Cómo quedó: `tareas.xml` (49 campos): el radio Tipo suma Investigación, Otro, Análisis de zona y Análisis carretero tras los tres base; ocho campos opcionales después de Especialidad (ids `6b1b95c5a34ac746015a2b1e` a `…2b25`: los tres `select` de estado con los 32 estados, cuyo valor es el nombre con acentos; Siniestro y Afectado en texto; las dos fechas de viaje; y el radio Motivo de viaje) y Archivos de cierre (`files`, `…2b26`) después de Fotos de cierre. `configuracion_de_tareas.xml` (12 campos): el grupo "Tipos habilitados" (`6b1b8c369fde6f79787f40ca`) con Tipo (select obligatorio con los cuatro tipos de solicitud), Responsable por defecto (el bloque del catálogo empleados, como Responsable en Tareas) y Prioridad por defecto (radio, Media por defecto). Versión y `updated_at` en 1797138944 en los dos. Los ids están en `model.py` (`tarea_estado_ocurrencia` a `tarea_archivos_cierre`, `config_tipos_habilitados`, `config_tipo_solicitud` y `config_tipo_prioridad`) y en `Tareas.fields` y las constantes `CONFIG_TYPES_GROUP`, `CONFIG_TYPE_FIELD` y `CONFIG_PRIORITY_FIELD` de `app.py`. Contra los XML anteriores no se quitó ni cambió ninguna línea salvo la versión: los campos de la 001 y la 002 quedan igual.
   - Prueba (hecha): `test_unit_modelo.py` (nuevo, 6 pruebas; 7 casos con la parametrizada) lee los archivos sin importar clases, por eso corre en el back de addons (en Sanic sale SKIPPED, ahí no se monta el repo de addons): los dos XML son válidos, sin ids repetidos y con `version:` igual a `updated_at`; los ocho campos propios y Archivos de cierre están en la forma, opcionales, con su tipo y etiqueta y fuera de cualquier grupo; los tres estados traen los 32 estados en orden y el motivo sus tres opciones; Tipo trae los siete valores con `tarea` por defecto; cada llave de `Tareas.fields` está en `model.py` con el mismo id, en la forma, y todo `tarea_*` de `model.py` es una llave de `fields`; y la configuración trae el grupo con sus tres campos, subcampos del responsable y los ids que usa el backend. Se rompió a propósito 9 veces, una a la vez (un id distinto en `model.py` o en `app.py`, un estado sin acento, Siniestro obligatorio en la forma, una versión que no sube, un tipo mal escrito, una llave sola en `model.py`, el Tipo de la configuración sin obligatoriedad y la prioridad fuera de su grupo), y cada cambio hizo fallar la prueba que le toca. `test_unit_tipos.py` compara además tipo y etiqueta de cada campo propio con lo que lleva la forma. Las 189 de Sanic siguen verdes y `ruff` limpio.
3. **Instalación en seguridad.**
   - Comparar la forma de la cuenta contra el XML y respaldarla, como en la 002.
   - `lkfaddons install -m operaciones -i forms -id <form_id>` primero para Tareas y luego para Configuración; nunca sin `-id`.
   - **Folio:** reinstalar Tareas deja el contador en 1 y sin sufijo. Abrir Options > Folio y guardar con Next = el último folio emitido.
   - Prueba: los campos y las opciones están en la cuenta; el folio siguiente sale consecutivo.
   - Aviso: la verificación de los criterios de la 002 no estaba cerrada al llegar aquí. Con la indicación de seguir ("puedes aprobar todos los pasos... yo te voy a hacer la revisión final"), este paso se hizo con el respaldo y la comparación de antes y después descritos abajo y con la suite de regresión; **la pasada formal de los criterios de la 002 sigue pendiente**.
   - Cómo quedó: antes de instalar se comparó la forma de la cuenta contra el XML (`comparar_tareas.py`, solo lectura) y no había nada de más ni distinto salvo lo nuevo: los 40 campos de la 002, las tres opciones de Tipo, prefijo `TA-`, sufijo vacío y contador en el último folio emitido (92: las 17 tareas visibles y 74 de pruebas ya borradas). Se respaldó la definición de las dos formas y sus registros (17 tareas con huella `2bf9322ce891eed3` y el registro de configuración). Se instaló con la misma clase del instalador (`FormResource.install_forms` con el id de la forma, igual que `-id`), una forma a la vez, Tareas (198163) y luego Configuración de Tareas (198266). Para no tener que abrir Options > Folio a mano después, la petición de Tareas llevó el folio ya arreglado (`suffix` vacío y `next` en 92): es el mismo `create_form` que usa `lkfaddons`, así que el contador no pasó por 1.
   - Prueba (hecha): la forma de la cuenta tiene los 49 campos y los siete valores de Tipo, sin diferencias contra el XML, y su folio sigue con `TA-` y sufijo vacío; Configuración trae sus 12 campos, el bloque Responsable por defecto es el del catálogo empleados de la cuenta y su registro (los cuatro roles, Admin marcado) quedó igual. Las 17 tareas siguen con la misma huella. En vivo por `tareas_sdk.py`: la lista sigue en 17, `get_tarea_options` ofrece los tres tipos base y un alta de tipo base sale con el folio **TA-00093**, el consecutivo; se borró con la API y la lista volvió a 17.
4. **Alta, edición, detalle y filas con `extra`.**
   - `create_tarea` y `update_tarea` validan por tipo (obligatorios, estado de la lista, término no anterior al inicio), ponen título, prioridad y responsable, y `update_tarea` deja el evento `editada` con las etiquetas de los campos extra.
   - `_row` y `_detail` regresan `extra`; `EDIT_LABELS.get` en lugar del índice (hoy truena con un campo nuevo).
   - `_types_enabled()` lee Configuración de Tareas como `_config_roles`.
   - Prueba: tipo no habilitado, falta de obligatorios, estado fuera de lista, fechas invertidas, alta con defaults, responsable por defecto sin la key (400), `editada` con extra y los tipos base sin cambio.
   - Cómo quedó (`app.py`): `_config_answers()` lee el registro más reciente de la configuración (lo comparte `_config_roles`); `_types_enabled()` regresa `{tipo: {responsible, priority}}` de "Tipos habilitados" (manda el primer renglón de un tipo repetido, ignora los que no son de solicitud y deja Media si la prioridad está vacía), `_offered_types()` los suma a los base en el orden del registro y `_valid_type()` rechaza uno de solicitud que la cuenta no habilitó diciendo dónde habilitarlo. `create_tarea` y `update_tarea` reciben `extra`. En el alta de una solicitud: no se acepta título (400); los datos del tipo se validan con `_valid_extra` (obligatorios por tipo, opciones, fechas AAAA-MM-DD, término no anterior al inicio, llaves del juego); la descripción es obligatoria; el título sale de `_derive_title`; el responsable y la prioridad, de la configuración (`_default_responsible` rechaza con 400 un responsable que falta, que ya no está en el catálogo o que no tiene la key). `EXTRA_FIELDS` suma `noun` (cómo se nombra el dato en un mensaje). En la edición el título se recalcula si cambió un dato propio o la oficina, el tipo no se edita (ni de base a solicitud ni al revés), un título que llega igual al guardado no cuenta, y las llaves de `extra` solo se validan las que llegaron. `_row` y `_detail` regresan `extra` (los datos del juego del tipo, con `''` los que no tiene; `{}` en los base) y el detalle `closing_files`. `EDIT_LABELS.get(n, n)` ya no truena con un campo nuevo.
   - Decisiones que la spec no fijaba (para tu revisión): (1) la oficina de una solicitud (al crearla o al editarla) debe estar entre las ubicaciones de quien captura (`actor['locations']`): 403 con el texto "no está en tu registro de Configuración de áreas y empleados", porque la pregunta abierta 8 dice que cada persona solo elige las suyas y el selector del modal no basta para hacerlo cumplir; en los tipos base no cambia nada. (2) Responsable, prioridad, fecha compromiso, causa raíz y especialidad de una solicitud solo los toma de la petición un supervisor (Seguridad desde Tareas); de cualquier otra persona se ignoran y rigen los defaults, sin error, para que un modal que los mande llenos no falle. (3) Las pruebas de los pasos 4 a 6 van en `test_unit_solicitudes.py` (nuevo) y `test_unit_modelo.py`, y `test_unit_tipos.py` queda con el registro, no en un solo archivo.
   - Prueba (hecha): `test_unit_solicitudes.py` suma 45 casos (234 en total con las de antes y las 7 estáticas en SKIPPED): el alta de cada uno de los cuatro tipos (título, prioridad y responsable de la configuración, datos propios, evento `creada`), quién elige responsable y prioridad, el título escrito, tipos no habilitados, responsable por defecto sin configurar / fuera del catálogo / sin la key, 19 casos de datos inválidos o faltantes, los tipos base sin cambio y sin consultar al solicitante, la edición (datos, título recalculado, evento `editada` con etiquetas, lo que no se puede tocar), la fila y el detalle, y la lectura de "Tipos habilitados". Se rompió `app.py` a propósito 26 veces, una a la vez, y cada cambio hizo fallar al menos una prueba. `ruff` limpio.
5. **Opciones, filtros, llave y cierre.**
   - `get_tarea_options` con los tipos y su esquema, según la llave de quien llama; `create_tarea` rechaza con 403 lo que esa llave no ofrece.
   - Facet `state`, `requests_only`, `closing_files` en `complete_tarea` y sus parámetros nuevos en `routes.py` y `tareas_sdk.py`.
   - Prueba: tipos ofrecidos por llave, 403, facet de estado y cierre sin archivo (400).
   - Cómo quedó (`app.py`, `routes.py` y `tareas_sdk.py`, este último en el repo `sdk-modules-sanic`): `_caller_keys()` dice cuáles de las keys `operaciones` y `solicitudes` tiene quien llama (con `_users_with_key`) y `_requests_only()` si tiene solo la de Solicitudes. `get_tarea_options` regresa `types[]` con `{value, label, request, fields[]}` según la llave (con `operaciones` o sin ninguna, los base y los habilitados; con solo `solicitudes`, solo los de solicitud), `states[]` (los 32, solo si se ofrece algún tipo de solicitud) y, solo a un supervisor, `defaults {priority, responsible}` por tipo; cada campo del esquema trae `key, label, type, required` (según el tipo), `options` si es radio y `source: 'states'` si es un select de estado. A quien solo tiene `solicitudes` le regresa `users` y `specialties` vacíos. `create_tarea` rechaza con 403 un tipo base si la llave es solo `solicitudes` (`_valid_type`). `list_tareas` y `count_tareas` aceptan `requests_only` (también como `'true'`) y la llave solo-solicitudes siempre lo aplica (`_visible_match`); `_get_record` responde 403 en una tarea de tipo base a quien solo tiene esa llave. `FACET_KEYS` suma `state` (declarado por los tres campos de estado: cualquiera de los tres, con `exact` por valor o "contiene") y `get_search_fields` ofrece Estado cuando la cuenta tiene tipos habilitados, el filtro de Tipo con los tipos de quien llama y, a quien solo tiene `solicitudes`, un filtro de Responsable con solo los responsables por defecto de la cuenta y sin Especialidad. `_may_use_account_jwt` presta la credencial de la cuenta también a quien tiene `solicitudes` (el responsable por defecto sale del catálogo de empleados). `complete_tarea` recibe `closing_files`: una solicitud sin al menos un archivo se rechaza con 400 ("entrega el informe"), se guardan en Archivos de cierre y el evento `completada` anota `archivos` en su detalle y en el texto (sin `archivos` en los base que no los traen). `routes.py` y `tareas_sdk.py` declaran `extra`, `closing_files` y `requests_only`.
   - Decisión que la spec no fijaba (para tu revisión): una persona sin ninguna de las dos keys queda como hoy (la API solo exigía JWT): ve y crea como siempre, y el front es quien le esconde las pantallas. Las restricciones nuevas son solo para quien tiene `solicitudes` y no `operaciones`.
   - Prueba (hecha): `test_unit_solicitudes_opciones.py` (nuevo, 11 casos) cubre las opciones por llave con el esquema de cada tipo, una cuenta con tipos parciales, los 403 de crear un tipo base con solo `solicitudes`, el 403 de abrir una tarea base, la lista y los conteos limitados a solicitudes, el filtro de Estado, el buscador por llave, la credencial de la cuenta para Solicitudes y el cierre con informe (con y sin fotos, y los tipos base sin cambio). `test_unit_modelo.py` suma una prueba estática (se corre en el back de addons) que compara, por opción, lo que lee `routes.py` contra lo que manda `tareas_sdk.py` y lo que la ruta le pasa a cada método de `Tareas` contra sus parámetros: es el fallo callado que advertía el plan. 244 pasan en Sanic y 8 estáticas en addons. Se rompieron a propósito 30 cosas, una a la vez (en `app.py`, `routes.py` y `tareas_sdk.py`), y una sobrevivió al principio (la credencial para Solicitudes); se cubrió y ya no. `ruff` limpio en lo mío (`tareas_sdk.py` ya traía un import sin uso que el runner no revisa).
6. **Permisos del solicitante.**
   - `_can` y `_acts` consideran el tipo; el solicitante edita solo en Asignada.
   - Prueba: la tabla de permisos por relación para un tipo de solicitud y para uno base, y el creador que además es responsable.
   - Cómo quedó (`app.py`): `_requester_only(rel)` dice si quien llama solo creó la tarea (ni la tiene a su cargo ni la supervisa) y `_can(status, rel, type_)` recibe el tipo: en una solicitud el solicitante comenta siempre y edita solo en Asignada, y no inicia, pausa, reanuda, completa, reasigna ni descarta; en un tipo base, o sin tipo, la tabla es la de siempre. `_guard` responde 403 al solicitante en cualquiera de esas acciones con `_requester_denied` ("la atiende su responsable... puedes editar sus datos mientras esté Asignada y comentar"), antes de la versión y del estatus; descartar sigue diciendo "solo un supervisor". `update_tarea` responde 409 al solicitante con una solicitud En progreso o En espera ("la solicitud ya está En progreso: sus datos ya no se pueden editar. Agrega un comentario...") y 403 si cambia prioridad, fecha compromiso, causa raíz o especialidad (`REQUESTER_LOCKED`; si llegan iguales a lo guardado no cuentan). Quien creó la solicitud y además la tiene a su cargo o la supervisa rige por esa relación; el supervisor de solo lectura que la creó sigue siendo solicitante. `get_tarea` trae `can` según el tipo.
   - Prueba (hecha): `test_unit_solicitudes_permisos.py` (nuevo, 27 casos): la tabla completa por relación para una solicitud y para un tipo base, el creador que además atiende (responsable, supervisor y supervisor de solo lectura), el solicitante solo edita en Asignada y comenta siempre, el 403 de cada acción en tres estatus distintos, lo que el solicitante no puede cambiar, el 409 con su mensaje, los comentarios en los cinco estatus y el `can` del detalle. 271 pasan en Sanic. Se rompió `app.py` 12 veces y una sobrevivió: pasarle el tipo a `_can` dentro de `_guard` no cambiaba nada (el solicitante ya se rechaza antes), así que se quitó esa redundancia. `ruff` limpio.
7. **Revisión de las pruebas.**
   - `test_unit_tipos.py` nuevo (`test_unit_cases.py` ya tiene sus 10), ampliar `C10_TRIGGERS`, mutaciones a mano como en la 002, SKIPPED sin errores en el back de addons y `ruff`.
   - Cómo quedó: las pruebas de la spec están en cinco archivos nuevos de `unit/` (los de la 002 siguen igual y se corren a mano, como dice el docstring de `test_unit_cases.py`): `test_unit_tipos.py` (el registro, 5), `test_unit_solicitudes.py` (alta, edición, fila y detalle, configuración, 45), `test_unit_solicitudes_opciones.py` (opciones, llave, lista, filtros, cierre, 12), `test_unit_solicitudes_permisos.py` (27) y `test_unit_modelo.py` (7 estáticas que corren en el back de addons). `C10_TRIGGERS` suma `_config_answers` y `_is_request`, las dos funciones nuevas que los 10 principales sí recorren; el resto de lo nuevo se prueba en los archivos nuevos. `lkf test` sobre lo nuevo no corre esos archivos solo: se corren a mano con `lkf test sanic -m unit` (y `lkf test addons -m unit` para las estáticas).
   - Prueba (hecha): Sanic 271 pasan; addons 8 pasan y 271 SKIPPED sin errores de colección; `ruff` con las reglas del runner y además F401 y F841, limpio en lo nuevo. Las mutaciones se hicieron paso a paso: 9 sobre los XML y `model.py`, 26 en el paso 4, 30 en el 5 y 12 en el 6; cada una hizo fallar al menos una prueba (las dos que sobrevivieron se cubrieron o se simplificaron). Además, en vivo en seguridad (con Sanic reiniciado): por el puente real, un alta de cada tipo con acentos, rechazos, edición con título recalculado, filtros por Estado, conteos, cierre con y sin informe y el borrado de lo creado (20 de 20; en dos de diez corridas el paso de iniciar falló una vez con la versión desactualizada, ver "Riesgos"); y con el servicio real dentro de Sanic, el ciclo completo de una solicitud entre solicitante y responsable y el comportamiento de quien solo tiene `solicitudes` (19 de 19). Para esto se habilitaron en la configuración de seguridad los cuatro tipos con Pedro Parmo como responsable por defecto (parte de lo que pide el paso 10).
8. **Front: tipos, campos extra y cierre** (`clave10/src`).
   - `lib/tareas-sdk.ts`: tipo abierto y `extra`.
   - `CamposExtra.tsx` nuevo (texto, select con búsqueda para los estados, fecha y radio), usado en el modal y el panel.
   - `TareaFormModal.tsx` con los tipos de `options.types`; el panel con "Datos de la solicitud" e "Informe de cierre"; `CompletarDialog` con documentos para estos tipos.
   - Columnas, filtros e Historial con las etiquetas nuevas.
   - Prueba: `tsc` y `next lint` limpios; se ve en el navegador.
   - Cómo quedó (`clave10/src`): `lib/tareas-sdk.ts` (el tipo de tarea es abierto, con `TareaBaseType` para los tres de siempre; `TareaExtra`, `TareaTypeOption` y `TareaTypeField` del esquema que manda `get_tarea_options`; `extra` en la fila, `closing_files` en el detalle, `states` en las opciones; `requestsOnly` en los filtros; `TareaRequestValues` para el alta sin título). `CamposExtra.tsx` (nuevo): `CamposExtra` pinta los campos del tipo (texto, select con búsqueda, fecha del `DateTimePicker` sin hora y radio de botones), con `extraErrors`, `extraValuesOf` y `extraPayload`, y `DatosDeLaSolicitud` los muestra en el panel. `TareaFormModal.tsx`: los tipos salen de `options.types` (con los tres de siempre se ve el selector segmentado de antes; con más, botones que pasan al siguiente renglón); una solicitud no pide título (el sistema lo arma; el modal lo avisa), la ubicación se llama Oficina, trae los datos del tipo y la descripción es obligatoria; responsable, prioridad y fecha compromiso solo los ve quien los puede definir (un supervisor al crear, con los de la cuenta ya llenos; quien la atiende al editar) y el solicitante edita solo Oficina, datos, descripción y adjuntos; el tipo de una solicitud se muestra sin poder cambiarlo. `TareaPanel.tsx`: "Datos de la solicitud" (Solicitante, Oficina, los datos propios y la descripción, sin Especialidad ni Causa raíz) e "Informe de cierre". `CompletarDialog`: en una solicitud pide el informe (Documento) y no deja completar sin él. Historial: "Se creó la solicitud", los datos propios en "Cambió: ..." y los archivos de cierre. Columnas, etiquetas y colores de los cuatro tipos, y el filtro de Estado como selección múltiple con buscador.
   - Decisión de diseño: el select con búsqueda de los estados no usa un Popover: dentro del modal de la tarea el foco del diálogo regresaba al botón y el buscador no recibía lo que se escribía (se probó también con el Popover modal); la lista va en el mismo contenedor y se cierra con clic fuera o Escape.
   - Prueba (hecha): `tsc` y `next lint` limpios. En el navegador, en seguridad: el modal ofrece los siete tipos; Investigación pide Oficina, estado, siniestro y descripción, muestra los mensajes de lo que falta, trae a Pedro Parmo y Alta de la configuración y el buscador de estados filtra al escribir ("nuev" deja Nuevo León); se creó una solicitud, el panel la muestra con sus datos, se editó el siniestro y el título y el Historial se recalcularon ("Cambió: Siniestro, Título"), y el diálogo de Completar no deja entregar sin informe; Análisis de zona muestra los dos estados, las dos fechas y el motivo; una tarea base se creó y se abrió para editar con el formulario de siempre. No se probó en el navegador: subir el archivo del informe, la vista del solicitante sin permisos (hace falta otro usuario) ni el ancho de teléfono.
9. **Pantalla Solicitudes.**
   - `SolicitudFormModal.tsx` (tipo, Oficina, campos, descripción y adjuntos; sin prioridad ni responsable), ruta `operaciones/solicitudes` sobre los mismos `TareasTable` y `TareaPanel` con las columnas Folio, Tipo, Oficina, Resumen, Solicitante, Responsable, Estatus y Creada, y su guard por la key `solicitudes`.
   - `key_permits['solicitudes']` en `addons/modules/base/items/scripts/Base/base_utils.py` (repo `modules`, rama `operaciones-tareas`, fuera del paraguas).
   - Cómo quedó: `SolicitudFormModal.tsx` es un envoltorio delgado de `TareaFormModal` con `mode="solicitudes"` (solo los tipos de solicitud y nunca prioridad, responsable ni fecha) en lugar de un modal nuevo: evita duplicar medio millar de líneas y los dos se mantienen juntos. `app/dashboard/operaciones/solicitudes/` (`layout.tsx` con `RequireMenuAccess requiredKey="solicitudes"` y `page.tsx`) usa `TareasTable` con la variante `solicitudes` (`getSolicitudesColumns`: Folio, Tipo, Oficina, Resumen, Solicitante, Responsable, Estatus y Creada), el mismo `TareaPanel` y `useFacetSection` con `requestsOnly` (los conteos mandan `requests_only`, `FacetCountsBase` lo declara); los filtros son los de Tareas con el Tipo limitado a las solicitudes, Ubicación llamada Oficina y sin Especialidad. En el repo `modules` (rama `operaciones-tareas`, commit local `ab779fa7`, hecho en un worktree sin tocar el checkout `seguridad` de quien lo usa), `key_permits['solicitudes']` comparte la forma Tareas, el script `tareas_sdk` y los catálogos Empleados y Áreas de las Ubicaciones: el alta la escribe el JWT de quien pide (para que el creador sea él) y los dos catálogos son los de los bloques Responsable y Lugar que el backend le pone al registro. No se comparte Especialidades (una solicitud no la lleva).
   - Menús restantes (2026-12-13): `hooks/Operaciones/useTareasMenu.ts` (nuevo) lee de la URL lo que mandan los elementos de menú, y lo usan las páginas de Tareas y de Solicitudes: `?action=nueva_tarea` / `nueva_solicitud` abre el alta (y al cerrarla se quita de la URL para que el mismo menú vuelva a abrirla) y `?status=abierto` / `cerrado` pone el filtro de estatus (Asignada, En progreso y En espera, o Completada y Descartada), que se quita al volver a "Todas". En seguridad se crearon los seis elementos que faltaban y se renombraron y reordenaron los dos que ya había (`operaciones` y `solicitudes`, ahora "Todas"), con la tabla de la sección "Llave de menú"; las keys nuevas se asignaron a quien ya tenía la de su sección (el usuario de pruebas y Pedro Parmo, que tiene `operaciones`). Probado en el navegador con el menú recargado: el menú Operaciones muestra las dos secciones con sus cuatro elementos, "Abiertas" deja 12 tareas sin ninguna cerrada, "Cerradas" deja solo las 2 cerradas y reemplaza el filtro anterior, "+ Nueva Tarea" abre el modal de Tareas y "+ Nueva Solicitud" lleva a Solicitudes y abre el de solicitud con sus cuatro tipos, y cerrar el modal limpia la URL; la pantalla Solicitudes recién cargada con `?status=cerrado` trae el filtro puesto.
   - Pendiente de verificar con un usuario real: que la plataforma acepte el alta de quien solo tiene esta key y que el catálogo de Empleados sea de verdad necesario para ello (un repaso automático de seguridad lo señaló como una concesión amplia; si no lo es, se quita de la lista). Quien da de alta con su JWT necesita la forma, y la credencial de la cuenta (que solo se presta a quien tiene alguna de las dos keys) lee los catálogos para el backend.
   - Prueba (hecha): `tsc` y `next lint` limpios. En seguridad, con el elemento de menú y la key asignados al usuario de pruebas: la pantalla lista solo solicitudes con sus ocho columnas y los filtros de Tareas ajustados (Oficina, Estado, sin Especialidad); "Nueva solicitud" ofrece solo los cuatro tipos y no muestra título, prioridad, responsable ni fecha; se creó una solicitud de tipo Otro (la atendió Pedro Parmo por defecto) y la lista pasó de una a dos.
10. **Datos de prueba en seguridad.**
    - Unas oficinas como Ubicaciones con al menos un área, la configuración de "Tipos habilitados" con su responsable por defecto, y un usuario de prueba con solo la key `solicitudes`.
    - Cómo quedó: la configuración de seguridad habilita los cuatro tipos con Pedro Parmo (usuario 15823, con la key `operaciones`) como responsable por defecto y prioridad Alta para Investigación, Media para Otro y Análisis de zona y vacía (Media) para Análisis carretero; el registro de configuración conserva sus roles. Se creó el elemento de menú Operaciones > Solicitudes (key `solicitudes`, `/dashboard/operaciones/solicitudes`) y se asignó al usuario de pruebas. Como oficinas se usaron las cuatro ubicaciones que ya tiene la cuenta (Litoprocess, Planta Durango, Planta Guadalajara y Planta Monterrey), cada una con sus áreas.
    - No se hizo, y queda para quien lo revise: el usuario de prueba con solo la key `solicitudes` (hace falta un usuario con contraseña, que no se crea sin pedírtelo ni se escribe aquí) y cargar las 38 oficinas del cliente como Ubicaciones (es carga de datos, ver Riesgos). Su comportamiento está cubierto con pruebas unitarias y con el servicio real en vivo simulando a quien llama (`_users_with_key`), no con un login real.
11. **Verificación de punta a punta.**
    - Una solicitud de cada tipo por la pantalla Solicitudes y otra desde Tareas; el solicitante edita, comenta y no opera; Seguridad completa con informe; filtros; los tipos base como antes; se borra lo creado.
    - Cómo se hizo: por el puente real (`tareas_sdk.py`, con el usuario de la cuenta como supervisor), una solicitud de cada uno de los cuatro tipos, sus rechazos, la edición con el título recalculado, los filtros y conteos por Estado y por tipo, el cierre sin informe (400) y con informe, y el borrado de lo creado (20 de 20, repetido cuatro veces seguidas); con el servicio real dentro de Sanic, el ciclo completo entre solicitante (usuario sin rol de supervisor) y responsable —edita, no cambia la prioridad (403), no inicia ni pausa ni reasigna (403), comenta, deja de poder editar al iniciarla (409), ve el informe y comenta ya cerrada— y quien solo tiene `solicitudes` (opciones, 403 al crear una tarea base y al abrirla, lista y buscador acotados) (19 de 19); y en el navegador, el alta de una Investigación desde Tareas y de una Otro desde Solicitudes, su edición, el panel y el Historial, y el alta y la edición de una tarea base. Cada corrida borró lo que creó y la cuenta quedó con sus 17 tareas de antes y la misma huella (`2bf9322c…`).
    - Incidente durante la prueba (ya resuelto): una limpieza mía con un filtro demasiado amplio borró 11 de las 17 tareas viejas de seguridad (la API de borrado conserva el registro pero le vacía las respuestas). Se restauraron desde el respaldo que se había sacado antes de instalar las formas (`_id`, folio y respuestas) y se confirmó con la huella; quedó anotado en la memoria de trabajo que se borra solo por ids que la corrida creó.
12. **Commits y punteros.**
    - Commit en cada repo y en el paraguas; push solo con OK. Verificar con `git submodule foreach 'git log --oneline @{u}..HEAD'`.
    - Cómo quedó (todo local, **nada subido**; sin línea de coautoría): `sdk_testing` `49f8f13` (pruebas); `lkf-sanic-apps/app/modules` (`sdk-modules-sanic`) `52b0c4b` (`tareas_sdk.py`); `lkf-sanic-apps` `aed420f` (`app.py`, `routes.py` y el puntero de `app/modules`); `addons` `b33bda4` (los dos XML y `model.py`) y `fe5cc79` (puntero de `sdk_testing`, sin el de `modules`); `clave10` `4644db3a` (front); `modules` `ab779fa7` en la rama `operaciones-tareas` (`key_permits['solicitudes']`), hecho en un worktree sin tocar el checkout `seguridad`; y el paraguas con la spec, el roadmap y los punteros de `addons`, `lkf-sanic-apps` y `clave10` (sin `clave10-app`, `linkaform_api` ni `specs/modulos/`).
    - Para subirlo: primero los repos internos (`sdk_testing`, `sdk-modules-sanic`, `modules`), luego `lkf-sanic-apps`, `addons` y `clave10`, y al final el paraguas, verificando antes que cada commit al que apunta exista en su remoto. El repo `modules` y `sdk_testing` siguen su propio flujo de PR (el tuyo); `clave10` no lleva PR sin doble confirmación.

## Criterios de aceptación

- [ ] La cuenta de prueba tiene "Tipos habilitados" con los cuatro tipos y un responsable por defecto con la key `operaciones`; una cuenta sin renglones solo ofrece los tipos base.
- [ ] Una Investigación con oficina, estado de ocurrencia, siniestro y descripción se crea Asignada, con título derivado, prioridad y responsable por defecto, y el evento `creada`.
- [ ] En Investigación, faltar Estado de ocurrencia, Siniestro o Descripción se rechaza con 400 y el nombre del campo; en Otro solo se exige la Descripción.
- [ ] En Análisis de zona y Análisis carretero se exigen origen, destino, fecha de inicio, fecha de término y motivo; un término anterior al inicio o un estado fuera de la lista se rechazan con 400.
- [ ] Una clave de `extra` que no es del juego del tipo se rechaza con 400.
- [ ] Un tipo no habilitado en la cuenta, o sin responsable por defecto, se rechaza con 400 y un mensaje que dice qué configurar; un responsable por defecto sin la key `operaciones` también.
- [ ] El título se recalcula al editar los datos que lo forman y no se acepta uno escrito.
- [ ] El solicitante ve su solicitud, la comenta y la edita mientras está Asignada; en En progreso o En espera editar da 409, y iniciar, pausar, reanudar, completar, reasignar y descartar dan 403.
- [ ] Si el creador es también el responsable o supervisor, rigen esos permisos y no los del solicitante.
- [ ] Completar una solicitud sin archivo de cierre se rechaza con 400; con archivo queda Completada, el informe está en Archivos de cierre y el evento `completada` dice cuántos archivos.
- [ ] El evento `editada` lista, con su etiqueta, los campos extra que cambiaron.
- [ ] Un usuario con solo la key `solicitudes` no recibe los tipos base y no puede crear uno (403).
- [ ] La lista y los filtros funcionan por Tipo, Oficina (Ubicación) y Estado (cualquiera de los tres).
- [ ] El panel muestra "Datos de la solicitud" con los campos del tipo y "Informe de cierre"; el modal de Tareas ofrece solo los tipos habilitados y los campos del tipo elegido.
- [ ] La pantalla Solicitudes lista solo solicitudes, y su alta no pide prioridad ni responsable.
- [ ] Los tres tipos base se comportan igual que antes: las 184 unitarias de la 002 siguen verdes.
- [ ] La lista de estados del XML, la del backend y la del front son la misma.
- [ ] Las pruebas unitarias de esta spec pasan (`./lkf test sanic -m unit`), con `tsc` y `next lint` limpios.
- [ ] `git submodule foreach 'git log --oneline @{u}..HEAD'` regresa vacío antes de pushear el paraguas.

## Decisiones tomadas y descartadas

- **Sí (2026-12-12):** las solicitudes son **tipos de la misma forma Tareas**, con campos propios que cada cuenta habilita. **No** heredar el módulo (el SDK compone con `self.load`), **no** un override por cuenta de `tareas.xml` (un fork de unas 3,177 líneas que se desfasa con cada fase) y **no** una forma de solicitud aparte con la tarea ligada (dos registros y origen en `create_tarea`, que hoy es manual); esa se reserva para cuando una solicitud genere varias tareas o pida folio o estatus propios.
- **Sí (2026-12-12):** cuatro valores de tipo, como el Excel, y dos juegos de campos: investigación (Investigación y Otro) y viaje (Análisis de zona y Análisis carretero).
- **Sí (2026-12-12):** **Oficina es la Ubicación** de la tarea. **No** un catálogo Oficinas aparte: la visibilidad de Seguridad ya se resuelve por ubicación.
- **Sí (2026-12-12):** capturan las oficinas, y Seguridad también puede desde Tareas.
- **Sí (2026-12-12):** cada tipo cae a un **responsable por defecto** configurado por cuenta, que luego reasigna. **No** esperar la bolsa por rol (003); cuando llegue, el responsable por defecto pasa a ser un rol.
- **Sí (2026-12-12):** **dos pantallas**: Solicitudes, para las oficinas, y Tareas, que también ofrece los tipos habilitados.
- **Sí (2026-12-12):** el solicitante puede **corregir sus datos** mientras la solicitud está Asignada, y comentar. **No** cancelarla: descartar sigue siendo del supervisor.
- **Sí (2026-12-12):** Seguridad entrega un **informe como archivo** al cerrar, y el cierre de Tareas lo admite para estos tipos (hoy solo fotos).
- **Sí (2026-12-12):** los estados son **tres `select` con 32 opciones**. **No** el catálogo `estados`: una forma no puede repetir un catálogo. El valor guardado es el nombre del estado.
- **Sí (2026-12-12):** los tipos se **habilitan por cuenta** en Configuración de Tareas; sin renglones, solo los base. **No** mostrarlos en todas las cuentas.
- **Sí (2026-12-12):** una llave de menú propia, `solicitudes`, que comparte forma y script con `operaciones`, y un backend que ofrece y permite los tipos según la llave de quien llama. **No** confiar en que el front esconda lo que la llave no debe ver.
- **No (2026-12-12):** guardar los campos extra como un JSON en un solo campo de texto. Se pierden los tipos de dato, los filtros y los reportes de LinkaForm.
- **No (2026-12-12):** editar el Tipo de una solicitud: cambiaría el juego de campos.
- **Sí (2026-12-13):** los menús de Operaciones siguen el contrato de los de Incidencias (`+ Nueva ...`, Abiertas, Cerradas y Todas, con `?action=` y `?status=`), con keys de navegación aparte de las que abren permisos. **No** una key por tipo de solicitud ni más elementos que esos cuatro por sección.
- **Sí (2026-12-15):** las solicitudes de apoyo son de Chubb y se mudan a su cuenta: **sí** un override de `tareas.xml` y de `configuracion_de_tareas.xml` en `modules` (rama `chubb`) y una subclase de `Tareas` en `operaciones_service.py`, con un gancho mínimo en `routes.py` que la carga. Esto **sustituye** la primera decisión de esta lista (no hacer override por cuenta): un cliente no debe cargar la forma de los demás, y los ocho campos y los cuatro tipos son suyos. El mecanismo sigue genérico y los ids se conservan, así que la forma de Chubb es la genérica de antes más lo suyo. "Otro" también sale de lo genérico.

## Preguntas abiertas

Son propuestas de esta spec. Se confirman al revisarla.

1. **Obligatorios.** Investigación: Estado de ocurrencia, Siniestro y Descripción, con Afectado opcional. Otro: solo la Descripción. Zona y carretero: todos los de viaje. El Excel no dice cuáles son obligatorios.
2. **Oficina en el análisis.** Se pide también, aunque el Excel no la trae en ese formulario, porque la Ubicación es obligatoria y decide quién la ve. Por defecto, la del solicitante.
3. **Título derivado y no editable.** El Excel no tiene título.
4. **Fecha compromiso.** Opcional y a mano.
5. **Informe obligatorio al cerrar.** Para todo tipo de solicitud.
6. **Nombres.** "Análisis de Zona" y "Analisis carretero" pasan a "Análisis de zona" y "Análisis carretero", y los "OF." de las oficinas a "Of.", como el resto de la lista.
7. **Un responsable por defecto por tipo**, el mismo para todas las oficinas. Si Seguridad reparte por región, es la 003 (rol y ubicación).
8. **Oficinas de cada solicitante.** Cada persona solo puede elegir las ubicaciones de su registro en Configuración de áreas y empleados. Quien capture por varias oficinas las necesita todas ahí.

## Riesgos identificados

| Riesgo | Mitigación |
| --- | --- |
| Reinstalar la forma Tareas deja el contador de folio en 1 y sin sufijo, y repetiría folios | Re-guardar Options > Folio con Next = el último folio emitido, como en la 002. Conviene hacerlo en seguridad antes de que otra cuenta tenga la forma (no se verificó si alguna la tiene) |
| Las 38 oficinas deben existir como Ubicaciones con al menos un área (una ubicación sin renglón en Áreas de las Ubicaciones no sale en el selector) y estar en el registro de Seguridad en Configuración de áreas y empleados; si no, ningún supervisor ve esas solicitudes | Es carga de datos, no código: un script que crea las ubicaciones y sus áreas y una lista de quién de Seguridad las tiene. Se documenta en la spec de la cuenta |
| La forma maestra crece de 40 a unos 49 campos y cada cliente nuevo suma más | Los campos son opcionales y solo se ven en las cuentas que habilitan el tipo. Si el crecimiento molesta, el camino es la forma de solicitud aparte con origen, que reserva esta spec |
| Los ids viven en dos lugares: `model.py` y `Tareas.fields` | Una prueba compara los dos |
| Las 32 opciones de Estado viven en el XML, el backend y el front | Una sola lista en el backend, el XML se genera de ella y una prueba las compara; el front las recibe en `get_tarea_options` |
| No se verificó que `post_forms_answers` imponga las reglas de LinkaForm por tipo (`tareas_rules.xml`) | El backend valida igual: las reglas serían una segunda capa y quedan fuera de esta spec |
| Quien solo tiene `solicitudes` llama el mismo `tareas_sdk` que quien tiene `operaciones`, y el backend solo exige JWT | El backend ofrece y permite los tipos según la llave de quien llama, con pruebas de 403 |
| El creador de una tarea puede operarla; para una solicitud sería la oficina cerrando su propia solicitud | El permiso del solicitante depende del tipo (`_can`, `_acts`), con la tabla de arriba como prueba |
| `EDIT_LABELS[n]` truena con un campo que no conoce | `.get` con la etiqueta del registro, y una prueba que edita cada campo extra |
| El cierre solo admite fotos (`EvidenciaCaptura` con `soloFotos`) | Archivos de cierre es un campo nuevo de archivos y el diálogo de Completar muestra documentos para estos tipos |
| En el humo en vivo por el puente, dos de unas diez corridas fallaron en el paso de iniciar una solicitud recién creada (la versión que leyó `get_tarea` ya no era la guardada: el control de versión respondió 409 como está diseñado) y no se repitió en las siguientes (20 de 20 en cuatro corridas seguidas con diagnóstico). No se encontró la causa: puede ser un proceso de LinkaForm que toca el registro poco después de crearlo | El front siempre vuelve a cargar la tarea ante un 409, así que un usuario lo vería como un "vuelve a cargar". Conviene mirarlo en la verificación de punta a punta (paso 11) y, si se repite, buscar quién escribe el registro después del alta |

## Lo que **no** está en esta spec

- Bolsa por rol, Disponible, Tomar tarea y Liberar (003); cuando llegue, sustituye al responsable por defecto.
- Crear tareas desde otros módulos y el origen extendido (004).
- SLA, fecha objetivo y reprogramación (007); avisos y recordatorios (009).
- Exportar a Excel o PDF (006), que el cliente va a pedir porque hoy trabaja en Excel.
- Tablero y métricas (010), contratistas (011) y móvil (012).
- Varias tareas por solicitud, folio o estatus propios de la solicitud, y que el solicitante cancele.
- Cargar las oficinas como Ubicaciones y configurar a Seguridad en la cuenta del cliente.

## Anexo: listas del Excel

Transcritas de "Solicitud area Investigaciones(1).xlsx" (una hoja).

**Tipo de solicitud:** Investigación, Análisis de Zona, Analisis carretero, Otro.

**Motivo de viaje:** Trabajo, Personal, Otro.

**Estados (32):** Aguascalientes, Baja California, Baja California Sur, Campeche, Chiapas, Chihuahua, Ciudad de México, Coahuila, Colima, Durango, Estado de México, Guanajuato, Guerrero, Hidalgo, Jalisco, Michoacán, Morelos, Nayarit, Nuevo León, Oaxaca, Puebla, Querétaro, Quintana Roo, San Luis Potosí, Sinaloa, Sonora, Tabasco, Tamaulipas, Tlaxcala, Veracruz, Yucatán, Zacatecas. El Excel los trae con un espacio y "<<" al final de cada uno; se limpian.

**Oficinas (38), ya con "Of." en todas:**

| # | Oficina | # | Oficina |
| --- | --- | --- | --- |
| 1 | Of. Morelia | 20 | CV. Morones |
| 2 | Ed. Capital Reforma | 21 | Ed. Torres Moradas |
| 3 | CV. Sur | 22 | Ed. Equus |
| 4 | Of. Puerto Vallarta | 23 | CV. Saltillo |
| 5 | Ed. WTC. Guadalajara | 24 | Of. Reynosa |
| 6 | Of. Texcoco | 25 | Of. Tampico |
| 7 | Of. Toluca | 26 | Of. Monclova |
| 8 | CV. Querétaro | 27 | Of. Torreón |
| 9 | Of. Cuernavaca | 28 | CV. Chihuahua |
| 10 | Of. Tepic | 29 | CV. Culiacán |
| 11 | CV. Puebla | 30 | Of. Los Mochis |
| 12 | Of. Puebla Nativo | 31 | Of. Mexicali |
| 13 | Of. Villahermosa | 32 | Of. CD. Obregón |
| 14 | Of. León | 33 | Of. Nuevo Laredo |
| 15 | CV. Mérida | 34 | Of. CD. Victoria |
| 16 | Of. Aguascalientes | 35 | Of. CD. Juarez |
| 17 | Of. Querétaro Orvit | 36 | Of. La Paz |
| 18 | CV. Vallarta | 37 | Of. Mazatlán |
| 19 | Of. Tuxtla | 38 | Of. Hermosillo |

Cuatro venían como "OF." (Tepic, Aguascalientes, Querétaro Orvit y Mexicali). "Of." es oficina; "CV." y "Ed." se dejan como vienen. "Of. CD. Juarez" se queda sin acento, como en el Excel, hasta que el cliente diga cómo se llama.
