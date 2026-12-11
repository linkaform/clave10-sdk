# SPEC modulos-001 — Instalador de módulos en Configuración

> **Status:** Borrador
> **Depends on:** ninguna
> **Date:** 2026-11-13
> **Objective:** Pestaña Módulos en Configuración para que un admin instale, actualice y desinstale módulos de su cuenta en producción (forms, catalogs, reports, scripts), bajando el código de GitHub y ejecutándolo con scripts del módulo `base` que reportan su progreso en un formulario.

---

## Por qué existe esta spec

Hoy instalar o actualizar un módulo es un trabajo de consola: alguien entra al contenedor y corre
`lkfaddons.py install -m <mod>`, con prompts `[y/n]`, sobre un `modules/` que es un checkout de
GitHub montado desde su computadora. Eso no existe en producción: allí **no hay mini-back**, solo el
backend real de Linkaform, que ejecuta scripts en el contenedor de la cuenta, y el contenedor no
tiene ningún checkout montado.

Se quiere que un admin lo haga desde Configuración, con la cuenta y el entorno de su sesión (sin
`workwith` ni `workon`), sin saber que por debajo hay dos contenedores:

- `lkf-addons`: forms + catalogs + reports + scripts.
- `lkf-sanic-app`: scripts `*_sdk.py`.

El código de las cuentas sale de GitHub (`linkaform/modules`, una rama por cuenta), no del disco.

**Principio de diseño:** toda la lógica vive en **scripts del módulo `base`**, invocados con el mismo
contrato `scripts/run` que ya usa el front. Así el mini-back en dev y el backend real en producción
se comportan igual, y **no se agregan endpoints al mini-back**.

## Alcance

**Dentro:**

- Pestaña **Módulos** en `CONFIG_TABS` (`clave10/src/components/configuracion/config-sidebar.tsx:33-41`), con `requiredKey: "admin_modulos"` y rama nueva en `clave10/src/app/dashboard/configuracion/page.tsx:76-88`.
- Front construido con el design system de Clave10 (ver sección propia más abajo).
- Listado unificado de módulos disponibles (core del módulo en la imagen ∪ rama de la cuenta en GitHub ∪ Sanic) con estado: *No instalado*, *Instalado*, *Update available*.
- Detalle del módulo: checkboxes **Forms / Catalogs / Reports / Scripts**; acciones "Instalar todo" e "Instalar selección".
- Dependencias directas (`depends`) listadas y preseleccionadas, con opción "solo este módulo" (advierte si faltan).
- Selector de versión: **HEAD de la rama de la cuenta** (por defecto) o **`master`**.
- Descarga del código desde GitHub por tarball, sin token (repo público), a un directorio temporal del contenedor.
- Scripts nuevos dentro del módulo `base`: instalación en segundo plano que escribe su log y su avance en un formulario nuevo, que a la vez es el historial.
- Router transparente: scripts `*_sdk.py` se instalan con el CLI de `lkf-sanic-app`; todo lo demás con el de `lkf-addons`. La UI solo muestra "Scripts".
- `lkfaddons.py` (addons y sanic) no interactivo y reutilizable como librería, con la ruta de `modules/` parametrizable.
- Detección de actualización (forms por epoch `version:` en `<description>`, scripts por md5 contra `item_version` en `LKFModules`).
- Desinstalar módulo (`uninstall_modules`) con confirmación.
- Permiso `admin_modulos` y confirmación reforzada en `prod`.

**Fuera de alcance (otra spec):**

- Build y actualización de contenedores (`lkf update <preprod|prod>`): la siguiente spec.
- Cambios en el mini-back (no se tocan).
- Resolución transitiva de dependencias y restricciones de versión de módulo.
- `workwith`, `workon` y `lkf branches` desde la UI: la cuenta y el entorno salen de la sesión.
- Elegir un commit o rama arbitraria (solo rama de la cuenta o `master`).
- Descargar módulos de la plataforma hacia el repo (`download_module.py`).
- Migraciones distintas de `rename`.
- Repos de GitHub privados (se deja un token opcional por variable de entorno, sin UI).

## Cuenta, entorno y rama

- **Cuenta y entorno:** salen de la sesión (JWT del usuario logueado) y del entorno donde corre el script. El script nunca lee `current_domain` ni `current_env`.
- **Rama de la cuenta:** `branch_name` o el dominio, la misma regla que `addons/bin/workwith.py:64`. Si la rama no existe en GitHub, se ofrece solo `master` y se avisa en la UI.
- **Sin checkout compartido:** cada job baja el tarball de la rama a su propio directorio temporal (`/tmp/lkf-modules/<job_id>/`). No hay `git`, ni lock global, ni se pisan instalaciones de distintas cuentas o usuarios.

## Modelo de datos

**`LKFModules` no cambia de esquema.** Ya guarda `module`, `item_type`, `item_name`, `item_version`, `updated_at`, etc. Un módulo está instalado si hay documentos con ese `module`; se deriva con `get_installed_modules` (`linkaform_api/linkaform_api/models/lkf_models.py:196-230`).

**Formulario nuevo `Instalaciones de módulos`** (en el módulo `base`), un registro por job. Es la fuente única de estado, log e historial:

| Campo | Tipo | Notas |
|---|---|---|
| `job_id` | texto | uuid generado al iniciar |
| `accion` | select | `install`, `update`, `uninstall` |
| `modulo` | texto | nombre del módulo |
| `tipos` | multi-select | `forms`, `catalogs`, `reports`, `scripts` |
| `con_dependencias` | sí/no | |
| `ref` | select | `cuenta` o `master` |
| `rama` | texto | rama efectivamente usada |
| `commit_sha` | texto | commit instalado |
| `estado` | select | `queued`, `running`, `done`, `error` |
| `items` | grupo repetitivo | `modulo`, `tipo`, `nombre`, `estado`, `error` por ítem |
| `log` | texto largo | salida del instalador |
| `inicio`, `fin` | fecha-hora | |
| `usuario` | texto | quien lo lanzó |

El script va actualizando el registro mientras trabaja; el front hace polling del registro. El `id` exacto del formulario y de los campos se asigna al crearlo en la plataforma (se registra en esta spec al implementar).

**Respuesta de `list_modules`:**

```text
{ name, source: core|account, depends: [..],
  kinds_available: {forms:n, catalogs:n, reports:n, scripts:n},
  installed: bool, update_available: bool, items: [...] }
```

**Front:**

| Archivo | Rol |
|---|---|
| `clave10/src/lib/modulos-sdk.ts` | `runScriptSdk("modulos_sdk.py", {option, ...})`, patrón de `lib/users-sdk.ts` |
| `clave10/src/hooks/Modulos/useModulos.ts` | react-query + sonner |
| `clave10/src/components/configuracion/modulos-section.tsx` | sección de la pestaña |
| `clave10/src/components/modulos/*` | componentes propios nuevos (ver Front) |

## Front: design system de Clave10

El front se construye con lo que ya existe y solo crea componentes nuevos cuando no hay equivalente.

- **Estructura de la sección:** `ConfigCard` (`components/configuracion/config-card.tsx`) como contenedor, igual que `sistema-section.tsx` y `mi-perfil-section.tsx`. El item entra en `CONFIG_TABS` con icono de lucide-react.
- **Componentes a reutilizar** (`clave10/src/components/ui/`): `table` (+ `@tanstack/react-table` como en `components/Users/UsersTable.tsx`), `badge` (estados), `checkbox` (tipos de ítem), `dialog` o `sheet` (detalle y confirmaciones), `tabs` (Módulos / Historial), `progress` (avance del job), `button`, `input`, `select`, `skeleton` (carga), `empty` (sin módulos o sin historial), `tooltip` y `sonner` (toasts).
- **Componentes nuevos permitidos**, en `components/modulos/`: `ModuleStatusBadge` (estado del módulo), `ModuleKindsSelector` (checkboxes Forms/Catalogs/Reports/Scripts con conteos), `DependencyList` (dependencias con estado), `JobProgress` (barra + lista de ítems con estado por ítem + log), `ConfirmByTypingDialog` (confirmar escribiendo el nombre del módulo). Si alguno resulta genérico, se mueve a `components/ui/`.
- **Colores:** solo tokens `c10-*` (`bg-c10-surface`, `text-c10-title`, `border-c10-line`, etc.) o clases normales de Tailwind remapeadas. **Nunca** hex en clases ni en `style`, según `clave10/docs/modo-oscuro.md`. El código nuevo no agrega ninguna advertencia de ESLint.
- **Modo oscuro:** la pestaña se ve correcta en ambos temas (switch en Configuración › Mi perfil).
- **Responsivo:** en pantallas chicas el menú de Configuración ya se vuelve chips (`config-sidebar.tsx`); la tabla de módulos debe usar scroll horizontal o tarjetas, sin desbordar la página.
- **Idioma:** los labels van en español, como el resto del front (no hay i18n). Los nombres técnicos (Forms, Catalogs, Reports, Scripts, Update available) se muestran en español en la UI: *Formas, Catálogos, Reportes, Scripts, Actualización disponible*.
- **Estados de UI:** cargando (`skeleton`), vacío (`empty`), error (toast + mensaje en la tarjeta), instalando (progreso), terminado con errores (resumen por ítem).

## Plan de implementación

Cada paso deja el sistema funcional.

1. **CLI no interactivo y reutilizable.** En `addons/lkf_addons/bin/lkfaddons.py` y `lkf-sanic-apps/bin/lkfaddons.py`: extraer la lógica a funciones importables y aceptar por parámetros `-m`, `-i`, `-y`, `-e`, `--modules-path <dir>` (reemplaza la constante `MODULES_PATH`, `addons/lkf_addons/items/__init__.py:12-13`) y `--json`. Debe saltar todos los `[y/n]`, incluida la doble confirmación de `prod`, y emitir progreso por ítem. Corregir de paso el bug de dependencias (`get_module_dependencies` con variable de bucle vieja, `lkfaddons.py ~75-90`). Prueba: `docker exec lkf-addons lkfaddons.py install -m base -y --json --modules-path /tmp/x </dev/null` termina sin colgarse.
2. **Descarga desde GitHub.** Utilidad en el módulo `base` (`base_util.py`): resuelve la rama de la cuenta, descarga `https://codeload.github.com/linkaform/modules/tar.gz/refs/heads/<rama>` a `/tmp/lkf-modules/<job_id>/`, la extrae y devuelve la ruta y el commit SHA. Si la rama no existe, devuelve error claro. Prueba: descarga `master` y lista `base/items/`.
3. **Introspección.** Función `list_modules` que compara el contenido descargado (más el core de la imagen) contra `LKFModules`: módulos, `depends`, conteo por tipo y `update_available`. Reusa `get_anddons_and_modules_items` (`addons/lkf_addons/items/__init__.py:505-510`). Prueba: JSON con `base`, `accesos`, `stock` y `update_available` correcto tras cambiar la versión de un form.
4. **Formulario `Instalaciones de módulos`.** XML en el módulo `base`, instalado con el propio instalador. Prueba: el formulario existe en la cuenta y acepta un registro de prueba.
5. **Scripts en el módulo `base`.** Fast path `modulos_sdk.py` (Sanic): `list_modules`, `job_status`, `list_history`. Script de instalación en el contenedor de addons: `start_job` crea el registro, lanza un **proceso hijo desacoplado** que ejecuta el instalador de forma no interactiva (paso 1) con el código del paso 2, actualiza el registro por ítem y escribe el log; responde de inmediato con el `job_id`. Los `*_sdk.py` del módulo se instalan con el CLI de sanic. Valida permiso `admin_modulos`. Prueba: `curl` a `scripts/run` con cada `option`; el registro pasa `queued → running → done`.
6. **Front: pestaña y listado.** Item en `CONFIG_TABS`, key `admin_modulos` en el catálogo de menús (`clave10/src/config/menu-config.ts`), `modulos-section.tsx` con tabla y `ModuleStatusBadge`, usando los componentes del design system. Prueba: la pestaña solo se ve con la key, en ambos temas.
7. **Front: detalle e instalación.** Dialog/sheet con `ModuleKindsSelector`, `DependencyList`, selector de versión (rama de la cuenta / `master`), "Instalar todo / selección" y `JobProgress` con polling (`useQuery refetchInterval`). Prueba: instalar `base` desde la UI y ver ítems `ok`.
8. **Update, historial, uninstall y prod.** Botón *Actualizar* donde `update_available`; pestaña Historial (lee el formulario); botón Desinstalar con `ConfirmByTypingDialog`; en `prod`, confirmación extra. Prueba: criterios de aceptación.
9. **Docs.** Nota en el README del módulo `base` sobre el instalador y el formulario.

## Criterios de aceptación

- [ ] `docker exec lkf-addons lkfaddons.py install -m base -y --json --modules-path <dir> </dev/null` y su equivalente en `lkf-sanic-app` terminan sin leer stdin y con exit 0.
- [ ] El instalador baja el código de GitHub sin token y no usa ni modifica `addons/modules/`, `current_domain` ni `current_env`.
- [ ] `start_job` responde en menos de 5 s con un `job_id`, aunque la instalación tarde más de 120 s, y el job termina aunque la petición HTTP ya haya vuelto.
- [ ] El registro del formulario `Instalaciones de módulos` pasa por `queued → running → done` y lista cada ítem con su `estado` y el `commit_sha` instalado.
- [ ] En Configuración existe **Módulos** solo para usuarios con `admin_modulos`; sin la key el script responde 403.
- [ ] Instalar con solo "Scripts" marcado no toca forms, catalogs ni reports (verificable en `LKFModules.updated_at`).
- [ ] Un módulo con `depends` muestra sus dependencias preseleccionadas; "solo este módulo" advierte si falta alguna.
- [ ] Un script `*_sdk.py` del módulo se instala con el CLI de sanic y uno normal con el de addons, sin que la UI lo distinga.
- [ ] El admin puede elegir entre la rama de su cuenta y `master`; si la rama de la cuenta no existe, solo ofrece `master` y avisa.
- [ ] Cambiar un form en GitHub hace aparecer *Actualización disponible*; tras actualizar desaparece.
- [ ] Cada job finalizado aparece en el historial con usuario, fecha, rama, commit y resultado por ítem.
- [ ] Desinstalar exige escribir el nombre del módulo; en `prod` pide confirmación adicional.
- [ ] La pestaña se ve correcta en modo claro y oscuro y a 375 px de ancho sin scroll horizontal de página.
- [ ] El código del front nuevo no usa hex en clases ni en `style`, y `yarn lint` no agrega advertencias.
- [ ] Los commits y el PR no llevan línea `Co-Authored-By` de Claude.

## Decisiones tomadas y descartadas

- **Sí:** toda la lógica en scripts del módulo `base`, con el contrato `scripts/run`. **No:** endpoints nuevos en el mini-back (en producción no existe).
- **Sí:** el código sale de GitHub por tarball de la rama de la cuenta o de `master`. **No:** montar un checkout en el contenedor, ni `git clone` con deploy key, ni artefactos en un bucket.
- **Sí:** sin token, por ser repo público. **Pendiente:** confirmar que `linkaform/modules` es público; si no lo es, se usa un token read-only por variable de entorno.
- **Sí:** estado, log e historial en un formulario nuevo del módulo `base`. **No:** una colección Mongo aparte ni archivos en disco.
- **Sí:** proceso hijo desacoplado que sobrevive a la petición, para no depender de cómo el backend trate scripts largos. **Pendiente:** si en producción el backend ya ejecuta el script en segundo plano, el desacople sigue siendo inofensivo pero se podría simplificar.
- **Sí:** cuenta y entorno de la sesión. **No:** `workwith`/`workon`/`lkf branches` desde la UI.
- **Sí:** directorio temporal por job. **No:** checkout compartido con lock global (una cuenta bloquearía a las demás).
- **Sí:** correr el instalador dentro del contenedor de addons o sanic, igual que en producción. **No:** correrlo en el host.
- **Sí:** volver no interactivos ambos CLIs por parámetros. **No:** alimentar stdin con `yes`.
- **Sí:** dependencias de un nivel, como hoy. **No (otra spec):** transitivas y versiones.
- **Hecho:** build y actualización de contenedores (`lkf update`) queda para la siguiente spec.
- **Sí:** uninstall dentro de esta spec, con confirmación.
- **Pendiente:** cómo resuelve el script la rama de la cuenta en producción, donde no existe `accounts.ini`; hay que definir de dónde sale `branch_name` o el dominio.
- **Pendiente:** si el router sanic/addons aplica también a `item_type=report` (hoy no hay reports en sanic).

## Riesgos identificados

| Riesgo | Mitigación |
|---|---|
| GitHub no disponible o con límite de peticiones (60/h sin token) | Error claro en la UI; reintento manual; el SHA se obtiene del tarball cuando es posible, para no gastar peticiones a la API |
| Contenedor reiniciado (por ejemplo `lkf update`) a mitad de un job | Al consultar un job `running` sin latido reciente, el script lo marca `error: interrupted` |
| Dos instalaciones simultáneas del mismo módulo en la misma cuenta | Antes de iniciar, se rechaza si hay un job `running` del mismo módulo; responde 409 |
| Instalar en `prod` por error | Confirmación escribiendo el nombre del módulo, con cuenta, entorno y rama visibles en el diálogo |
| Instalar código de una rama equivocada | La UI muestra rama y commit antes de confirmar; el SHA queda en el historial |
| Falta la rama de la cuenta en GitHub | Se ofrece solo `master` y se avisa |
| `depends_on` en algunos módulos de `modules/` (el instalador lo ignora, solo lee `depends`) | `list_modules` emite warning |
| Un admin sin la key llama al script directo | El script se comparte solo a quien tiene `admin_modulos` (`key_permits`) y además valida en el servidor |
| Un tarball grande llena `/tmp` | Se borra el directorio del job al terminar; límite de tamaño en la descarga |
| Front con colores fijos rompe el modo oscuro | Solo tokens `c10-*`; ESLint avisa de hex |

## Lo que **no** está en esta spec

Build y actualización de contenedores, cambios al mini-back, dependencias transitivas, versionado de módulos, `workwith`/`workon` desde la UI, commit o rama arbitraria, descarga de módulos hacia el repo, repos privados con UI de credenciales.
