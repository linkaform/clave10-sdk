# SPEC: Módulo Independiente de Gestión de Tareas (Clave10)

> **Propósito:** Especificación técnica (Spec Driven Development) para el diseño e implementación del módulo de Tareas en Clave10. Diseñada para ejecutarse en el ecosistema multi-repositorio de Linkaform (`addons`, `lkf-sanic-apps`, `clave10`).

---

## 1. Contexto y Arquitectura Multi-Repositorio

Clave10 es una plataforma EHS 360° (Seguridad Industrial, Patrimonial y Contratistas). El módulo de **Tareas** opera como un módulo independiente capaz de recibir tareas manuales o vinculadas a otros módulos (`Incidencias`, `Rondines`, `Auditorías`, `Inspecciones`).

### Responsabilidad por Repositorio
* **`linkaform/addons`**: Definición de Formularios y Catálogos en Linkaform, scripts de automatización (triggers `on_save`, cálculos de SLA, workers/crons de escalamiento y recordatorios de revisión).
* **`linkaform/lkf-sanic-apps`**: API BFF (Backend for Frontend) en Python/Sanic. Expone endpoints REST para Clave10, encapsula llamadas a `linkaform_api`, maneja control de concurrencia en *Claim*, resuelve filtros de "uberización" por ubicación/rol y calcula métricas agregadas.
* **`linkaform/clave10`**: Interfaz web/móvil. Vista independiente del módulo de Tareas (bandeja *"Disponibles"*, *"Mis Tareas"*, *"Tablero Supervisor"*), modal reutilizable de creación desde cualquier módulo origen, y flujo de cierre con evidencia fotográfica sugerida.

---

## 2. Modelo de Datos (Linkaform Forms & Catalogs en `addons`)

### 2.1 Formulario Principal: `Tareas` (`tasks`)
Cada registro en Linkaform representa una tarea auditable (nunca se elimina físicamente).

| Campo lógico | Tipo Linkaform | Obligatorio | Valores / Reglas |
| :--- | :--- | :--- | :--- |
| `folio` | Nativo LKF | Sí | Autogenerado (ej. `TSK-1042`). |
| `origen_tipo` | Select | Sí | `MANUAL`, `INCIDENCIA`, `RONDIN`, `AUDITORIA`, `INSPECCION`. |
| `origen_folio` / `origen_record_id` | Text | No | Referencia al registro padre (ej. incidencia `10149-10`). |
| `tipo` | Select | Sí | `TAREA`, `CORRECTIVA`, `PREVENTIVA`. |
| `descripcion` | Textarea | Sí | Acción concreta a ejecutar. |
| `causa_raiz` | Textarea | No | Campo *"¿Qué la causó?"* (clave en correctivas/preventivas). |
| `ubicacion` | Catálogo | Sí | Planta o sitio físico (heredado si viene de un origen). |
| `area_fisica` | Catálogo | No | Zona específica (ej. *Caseta Principal*, *Oficina Finanzas*). |
| `especialidad` | Catálogo | Sí | *Mantenimiento, Obra Civil, Soldadura, Pintura, Sistemas, EHS, etc.* |
| `prioridad` | Select | Sí | `CRITICA`, `ALTA`, `MEDIA`, `BAJA`. |
| `estatus` | Select | Sí | `DISPONIBLE`, `ASIGNADA`, `EN_PROGRESO`, `EN_ESPERA`, `COMPLETADA`, `DESCARTADA`. |
| `asignacion_tipo` | Select | Sí | `EMPLEADO`, `ROL`, `CONTRATISTA`. |
| `rol_asignado` | Catálogo | Condicional | Obligatorio si `asignacion_tipo == ROL`. |
| `contratista` | Catálogo | Condicional | Empresa contratista (obligatorio si `asignacion_tipo == CONTRATISTA`). |
| `ejecutor_id` / `ejecutor_nombre` | Usuario / Text | No | Empleado o contacto contratista actualmente responsable. |
| `creado_por_id` | Nativo LKF | Sí | Usuario creador. |
| `fecha_objetivo_sla` | Datetime | Sí | Calculada automáticamente al crear según `prioridad` (**inmutable**). |
| `fecha_compromiso` | Datetime | Sí | Inicialmente igual a `fecha_objetivo_sla`; ajustable con motivo/aprobación. |
| `reprogramaciones_count` | Integer | Sí | Default `0`. |
| `motivo_espera` | Select | Condicional | `CAPEX`, `COMPRAS`, `REFACCION`, `PARO_PLANTA`, `PERMISO_EXTERNO`, `OTRO`. |
| `fecha_proxima_revision` | Date | Condicional | Obligatorio cuando `estatus == EN_ESPERA`. |
| `motivo_descarte` | Select | Condicional | `RIESGO_ELIMINADO`, `DUPLICADA`, `CAMBIO_ALCANCE`, `NO_APLICA`. |
| `justificacion_descarte` | Textarea | Condicional | Obligatorio cuando `estatus == DESCARTADA`. |
| `tiene_evidencia` | Boolean | Sí | Default `false`. `true` si se adjunta al menos 1 foto en cierre. |
| `evidencia_cierre` | Image/Files | No | Fotos de respaldo al completar. |
| `tiempo_pausado_segundos` | Integer | Sí | Default `0`. Acumulado en `EN_ESPERA`. |
| `pausada_desde` | Datetime | No | Timestamp temporal para calcular delta al reactivar. |
| `tomada_en` | Datetime | No | Primer *claim* (métrica de tiempo en bolsa). |
| `completada_en` | Datetime | No | Timestamp de cierre definitivo. |
| `historial_eventos` | Grupo Repetible | Sí | Log inmutable embebido: `[timestamp, actor_id, evento, detalle_json]`. |

### 2.2 Catálogos y Formularios de Configuración (`addons`)
1. **`Catálogo: Políticas de SLA` (`task_sla_policies`)**:
   * Campos: `ubicacion` (opcional/global), `prioridad`, `tiempo_max_adopcion_min` (umbral para escalar si nadie la toma en `DISPONIBLE`), `tiempo_resolucion_horas`.
2. **`Catálogo: Matriz de Escalamiento` (`task_escalation_rules`)**:
   * Campos: `ubicacion` (obligatorio), `especialidad` (opcional — `null` actúa como **Fallback Nivel 2**), `nivel` (`1`, `2`, `3`), `responsable_interno_id`, `notificar_adopcion_vencida` (bool), `horas_offset_vencimiento` (ej. `-24` aviso preventivo, `+24` escalamiento vencido).
3. **`Formulario: Solicitudes de Reprogramación` (`task_reschedule_requests`)**:
   * Campos: `task_record_id`, `solicitado_por_id`, `fecha_anterior`, `fecha_propuesta`, `motivo`, `estatus` (`PENDIENTE`, `APROBADA`, `RECHAZADA`), `resuelto_por_id`.

---

## 3. Máquina de Estados y Reglas de Negocio

```mermaid
stateDiagram-v2
    [*] --> DISPONIBLE : Creada para ROL o CONTRATISTA (Empresa)
    [*] --> ASIGNADA : Creada para EMPLEADO o Contacto específico

    DISPONIBLE --> EN_PROGRESO : Claim (Tomar tarea)
    DISPONIBLE --> ASIGNADA : Asignación manual por Supervisor
    DISPONIBLE --> DESCARTADA : Descartar (motivo + justificación)

    ASIGNADA --> EN_PROGRESO : Iniciar ejecución
    ASIGNADA --> DISPONIBLE : Liberar al pool (si tiene rol_asignado)
    ASIGNADA --> EN_ESPERA : Pausar (motivo + fecha_proxima_revision)
    ASIGNADA --> DESCARTADA : Descartar (motivo + justificación)

    EN_PROGRESO --> DISPONIBLE : Liberar tarea (fin de turno / emergencia)
    EN_PROGRESO --> ASIGNADA : Reasignar a otro ejecutor
    EN_PROGRESO --> EN_ESPERA : Pausar (motivo + fecha_proxima_revision)
    EN_PROGRESO --> COMPLETADA : Completar (evidencia sugerida, no obligatoria)
    EN_PROGRESO --> DESCARTADA : Descartar (riesgo eliminado / no aplica)

    EN_ESPERA --> EN_PROGRESO : Reactivar (suma tiempo_pausado_segundos)
    EN_ESPERA --> DISPONIBLE : Reactivar y devolver al pool
    EN_ESPERA --> DESCARTADA : Descartar (proyecto cancelado)

    COMPLETADA --> [*]
    DESCARTADA --> [*]
```

### Invariantes No Negociables
1. **No borrado físico:** Prohibido exponer `DELETE` de tareas. Las tareas obsoletas pasan a `DESCARTADA`.
2. **SLA automático vs. Fecha Compromiso:** El creador solo define `prioridad`. El backend calcula `fecha_objetivo_sla` usando `task_sla_policies`. El creador no puede imponer fechas arbitrarias (salvo rol Admin/Supervisor).
3. **Control de reprogramación:**
   * Prioridad `MEDIA` o `BAJA`: el ejecutor/supervisor actualiza `fecha_compromiso` directamente con motivo obligatorio (auto-aprobado, incrementa `reprogramaciones_count`).
   * Prioridad `CRITICA` o `ALTA`: crea registro en `task_reschedule_requests` en estado `PENDIENTE`; requiere aprobación del Supervisor EHS para modificar `fecha_compromiso`.
4. **Escalamiento en cascada (Fallback):**
   * Al vencer el umbral de adopción o de SLA, buscar regla en `task_escalation_rules` por `(ubicacion, especialidad)`.
   * Si no existe, hacer fallback automático a `(ubicacion, especialidad = null)`.
   * **Regla Contratistas:** Si `asignacion_tipo == CONTRATISTA`, el escalamiento **siempre** notifica al `responsable_interno_id` de Clave10 obtenido por esta cascada.
5. **Cálculo de SLA Neto:**
   $$\text{Tiempo Efectivo} = (\text{completada\_en} - \text{creada\_en}) - \text{tiempo\_pausado\_segundos}$$
   Se considera "En Tiempo" si $\text{Tiempo Efectivo} \le (\text{fecha\_compromiso} - \text{creada\_en})$.

---

## 4. Contratos de API (`lkf-sanic-apps`)

Todos los endpoints autentican mediante el token de sesión de Linkaform y traducen las operaciones hacia `linkaform_api`.

### 4.1 Endpoints Principales
* **`POST /api/v1/tasks`**
  * Crea tarea. Calcula `fecha_objetivo_sla`, asigna `estatus` inicial (`DISPONIBLE` o `ASIGNADA`) y registra evento `CREATED`.
* **`GET /api/v1/tasks/pool`** *(Vista Uberizada)*
  * Query params: `ubicacion_id` (obligatorio).
  * Filtra tareas donde `estatus == DISPONIBLE`, `ubicacion == ubicacion_id`, y `rol_asignado IN usuario.roles` (o `contratista == usuario.contratista_id`).
* **`GET /api/v1/tasks/my-tasks`**
  * Filtra tareas donde `ejecutor_id == usuario.id` y `estatus IN (ASIGNADA, EN_PROGRESO, EN_ESPERA)`.
* **`GET /api/v1/tasks`** *(Tablero General / Supervisor / Tab en Incidencias)*
  * Filtros: `ubicacion_id`, `area_fisica_id`, `especialidad_id`, `estatus`, `prioridad`, `origen_tipo`, `origen_id`, `asignacion_tipo`, `vencidas` (bool).
* **`POST /api/v1/tasks/{record_id}/claim`** *(Operación atómica)*
  * Valida que `estatus == DISPONIBLE` y que el usuario pertenezca al rol/contratista y ubicación.
  * **Concurrencia:** Implementar lock (ej. Redis lock por `record_id` en Sanic o verificación atómica antes de `patch_record` en Linkaform). Si ya fue tomada, retornar `409 Conflict` (`"Esta tarea ya fue tomada por otro usuario"`).
  * Setea `estatus = EN_PROGRESO`, `ejecutor_id = usuario.id`, `tomada_en = now()` (si es null), y registra evento `CLAIMED`.
* **`POST /api/v1/tasks/{record_id}/release`**
  * Body: `{ "comentario": "string (requerido)" }`.
  * Solo si la tarea tiene `rol_asignado` o `contratista`. Limpia `ejecutor_id`, setea `estatus = DISPONIBLE`, registra evento `RELEASED`.
* **`POST /api/v1/tasks/{record_id}/pause`**
  * Body: `{ "motivo_espera": "CAPEX", "fecha_proxima_revision": "YYYY-MM-DD", "comentario": "string" }`.
  * Setea `estatus = EN_ESPERA`, `pausada_desde = now()`, registra evento `PAUSED`.
* **`POST /api/v1/tasks/{record_id}/resume`**
  * Body: `{ "devolver_al_pool": false, "comentario": "string" }`.
  * Suma `(now() - pausada_desde)` a `tiempo_pausado_segundos`, limpia `pausada_desde`, cambia a `EN_PROGRESO` o `DISPONIBLE`.
* **`POST /api/v1/tasks/{record_id}/reschedule`**
  * Body: `{ "fecha_propuesta": "ISO8601", "motivo": "string" }`.
  * Aplica regla de auto-aprobación (`MEDIA`/`BAJA`) o flujo de aprobación (`CRITICA`/`ALTA`).
* **`POST /api/v1/tasks/{record_id}/complete`**
  * Body: `{ "comentario_cierre": "string", "evidencias": ["url_o_file_id"] }`.
  * Setea `estatus = COMPLETADA`, `completada_en = now()`, `tiene_evidencia = len(evidencias) > 0`.
* **`POST /api/v1/tasks/{record_id}/discard`**
  * Body: `{ "motivo_descarte": "RIESGO_ELIMINADO", "justificacion": "string" }`.
  * Restringido a Supervisores/Admin EHS.
* **`GET /api/v1/tasks/metrics`**
  * Retorna métricas agregadas por dos vistas:
    * **Individual (`by_employee`):** completadas, % en tiempo (SLA neto), tiempo promedio de ejecución, % con evidencia, tareas liberadas.
    * **Operativa (`by_role_location_specialty`):** tiempo promedio en bolsa (`tomada_en - creada_en`), tareas vencidas sin tomar, distribución por `motivo_espera` (ej. % detenido por CAPEX/Compras).

---

## 5. Requerimientos de Frontend (`clave10`)

1. **Modal Reutilizable `<CreateTaskModal />`:**
   * Se invoca desde el módulo independiente de Tareas o embebido en Incidencias, Rondines y Auditorías (recibiendo `origen_tipo`, `origen_id`, `ubicacion_id` y `area_fisica_id` prellenados).
   * Selector de Responsable con 3 pestañas: **`Empleado` | `Rol` | `Contratista`**.
   * Campo `Área física` separado del selector de responsable (opcional).
   * Campo `Especialidad` obligatorio.
   * Muestra la `Fecha objetivo SLA` calculada como solo lectura al elegir la `Prioridad`.
2. **Vistas del Módulo Independiente:**
   * **Disponibles (Pool):** Tarjetas con botón destacado **"Tomar tarea"** (manejo gracioso de error `409` refrescando la lista).
   * **Mis Tareas:** Acciones rápidas de *Pausar (En espera)*, *Liberar*, *Reprogramar* y *Completar*.
   * **Tablero Supervisor:** Filtros por especialidad/ubicación, alertas de tareas sin tomar y bandeja de aprobaciones de reprogramación.
3. **UX de Cierre con Evidencia:**
   * CTA primario destacado: **"Subir foto de evidencia y completar"**.
   * Acción secundaria discreta: **"Completar sin foto"**.

---

## 6. Criterios de Aceptación (Given / When / Then)

* **CA-01 (Uberización y Concurrencia):**
  * *Given* una tarea en `DISPONIBLE` asignada al rol `Guardia` en `Planta Monterrey`.
  * *When* dos guardias en `Planta Monterrey` presionan "Tomar tarea" simultáneamente.
  * *Then* solo el primero recibe `200 OK` y pasa a ser `ejecutor_id` en `EN_PROGRESO`; el segundo recibe `409 Conflict` y la tarea desaparece de su pool.
* **CA-02 (Pausa por CAPEX sin castigo de SLA):**
  * *Given* una tarea en `EN_PROGRESO` con SLA de 72 horas.
  * *When* el técnico la pausa a las 24h con motivo `CAPEX` y `fecha_proxima_revision` en 15 días, y la reactiva 15 días después completándola en 10h.
  * *Then* `tiempo_pausado_segundos` registra los 15 días, el tiempo efectivo es 34h ($\le 72\text{h}$) y la métrica la marca **En Tiempo**.
* **CA-03 (Escalamiento en Cascada para Contratistas):**
  * *Given* una tarea asignada al contratista `Constructora X`, especialidad `Obra Civil`, en `Planta Monterrey`, sin regla específica para `Obra Civil`.
  * *When* vence su umbral de adopción sin ser tomada.
  * *Then* el worker hace fallback a la regla `(Planta Monterrey, especialidad=null)` y notifica al responsable interno de Clave10.
* **CA-04 (Descarte Auditable):**
  * *Given* una tarea de colocar señalización temporal cuyo riesgo ya fue eliminado.
  * *When* el Supervisor EHS la marca como `DESCARTADA` con motivo `RIESGO_ELIMINADO`.
  * *Then* el registro permanece consultable en auditoría con su historial, pero no afecta negativamente el % de cumplimiento de SLA.

---

## 7. Plan de Implementación Sugerido para Claude Code

1. **Fase 1 (`addons`):** Definir esquemas de formularios/catálogos (`Tareas`, `task_sla_policies`, `task_escalation_rules`, `task_reschedule_requests`) y script de cálculo de SLA.
2. **Fase 2 (`lkf-sanic-apps`):** Implementar capa de servicio sobre `linkaform_api`, endpoints CRUD + transiciones de estado (`claim` con lock, `release`, `pause`, `resume`, `complete`, `discard`) y tests unitarios de la máquina de estados.
3. **Fase 3 (`addons` / `lkf-sanic-apps`):** Implementar job/cron de escalamiento en cascada y recordatorios de `fecha_proxima_revision`.
4. **Fase 4 (`clave10`):** Refactorizar `<CreateTaskModal />` en Incidencias para consumir el nuevo contrato y construir las vistas del módulo independiente (*Pool*, *Mis Tareas*, *Supervisor* y *Métricas*).