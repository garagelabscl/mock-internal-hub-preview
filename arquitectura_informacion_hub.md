# Propuesta de Rediseño y Arquitectura de Información — Hub Interno (`cuotator 2000`)

> **Alcance de esta fase:** Propuesta de arquitectura de información + sistema visual + mockup HTML interactivo navegable. **No se modificaron vistas ni controladores Rails**; la implementación sobre ERB/Tailwind queda sujeta a aprobación.

---

## 1. Diagnóstico del estado actual

Al inspeccionar `app/views/shared/_sidebar.html.erb`, `app/views/layouts/application.html.erb`, `app/views/home/index.html.erb` y los índices principales (`quotes`, `hour_packs`):

1. **Navegación plana de 14 ítems:** `Home`, `Cotizaciones`, `Notas de Venta`, `Facturas`, `Bolsas de horas`, `Tareas`, `Talentos`, `Vacantes`, `Kanbans`, `Clientes`, `Oportunidades`, `Dashboards`, `Otras apps` y `Admin` están apilados sin jerarquía ni agrupación por dominio.
2. **Submenú de `Admin` desacoplado:** Al entrar a `admin/*`, aparece una barra horizontal secundaria (`nav` en `application.html.erb:54-65`) con 8 enlaces (`Usuarios`, `Roles`, `Recursos`, `Feriados`, `Campos personalizados`, `El Toro`, `Auditoría`, `Tarifas`) que compite con el breadcrumb y rompe la regla de barra superior única.
3. **Header superior sobrecargado:** Muestra simultáneamente los 3 botones de Google Drive (`docs.new`, `sheets.new`, `slides.new`), el email del usuario (`current_user.email`) y el botón `Cerrar sesión`, además del logo cuando no hay sesión.
4. **Tema único oscuro hardcodeado:** `application.css` define `--color-surface: #121212` y un blueprint grid fijo, sin soporte para modo claro, automático ni `light-dark()`.
5. **Tablas e interacciones:** `overflow-x-auto` simple sin `@container` queries ni headers sticky consistentes; filtros inline extensos que empujan el contenido; acciones secundarias expuestas sin `popover` / `<dialog>` nativos.

---

## 2. Mapa de navegación: Antes vs. Después

| Antes (14 ítems planos + sub-nav Admin) | Después (5 categorías colapsables + submenú Admin anidado) | Controlador(es) | Guardián Pundit / Rol |
| :--- | :--- | :--- | :--- |
| `Home` | **General → Dashboard** | `home` (`toro`, `calendar`, `emails`, `tasks`, `tickets`) | Sesión autenticada |
| `Dashboards` | **General → Dashboards / Analítica** | `dashboards` | Sesión autenticada |
| `Clientes` | **Comercial y Facturación → Clientes** | `customers` | `policy(Customer).index?` |
| `Oportunidades` | **Comercial y Facturación → Oportunidades** | `opportunities` | `policy(Opportunity).index?` |
| `Cotizaciones` | **Comercial y Facturación → Cotizaciones** | `quotes` | `policy(Quote).index?` |
| `Notas de Venta` | **Comercial y Facturación → Notas de Venta** | `invoices` | `policy(Invoice).index?` |
| `Facturas` | **Comercial y Facturación → Facturas** | `bills` | `policy(Invoice).index?` |
| `Bolsas de horas` | **Operación y Delivery → Bolsas de horas** | `hour_packs` | `policy(HourPack).index?` |
| `Tareas` | **Operación y Delivery → Tareas** | `tasks` | `policy(Task).index?` |
| `Kanbans` | **Operación y Delivery → Kanbans** | `kanbans` | Sesión autenticada |
| `Talentos` | **Personas y Talento → Talentos** | `talents` | `policy(Talent).index?` |
| `Vacantes` | **Personas y Talento → Vacantes** | `job_openings` | `policy(JobOpening).index?` |
| `Otras apps` | **Sistema → Otras apps** | `other_apps` | Sesión autenticada |
| `Admin` + barra horizontal en `application.html.erb` | **Sistema → Administración** (submenú `<details>` anidado en sidebar) | `admin/users`, `admin/roles`, `admin/resources`, `admin/garage_holidays`, `admin/custom_field_definitions`, `admin/toro`, `admin/audits`, `admin/rates` | `current_user.admin?` |

> [!IMPORTANT]
> **Regla de visibilidad por categoría:** Si un rol no tiene permiso `index?` sobre ningún ítem de una categoría (por ejemplo, un usuario sin acceso a `Talent` ni `JobOpening`), la categoría completa (**Personas y Talento**) se omite del DOM para evitar encabezados vacíos.

---

## 3. Criterios de agrupación y UX

1. **Flujo de trabajo real (de arriba hacia abajo):**
   - **General:** Punto de entrada diario (`Dashboard` unifica calendario, correos, tareas, tickets Plane y Toro de la semana) y visión ejecutiva (`Dashboards / Analítica`).
   - **Comercial y Facturación:** Ciclo completo *Lead → Venta → Cobro* (`Clientes` → `Oportunidades` → `Cotizaciones` → `Notas de Venta` → `Facturas`).
   - **Operación y Delivery:** Ejecución post-venta (`Bolsas de horas` con tabs Bolsas/Solicitudes sincronizadas con Portal Clientes, `Tareas`, `Kanbans`).
   - **Personas y Talento:** Gestión interna y reclutamiento (`Talentos`, `Vacantes`).
   - **Sistema:** Herramientas satélite (`Otras apps`) y gobierno de plataforma (`Administración` con sus 8 sub-rutas).
2. **Sidebar limpio y funcional:**
   - **Cabecera:** Logo oficial `shared/_garage_labs_logo` centrado (`mark_only: true` cuando está colapsado).
   - **Acción rápida Drive:** Botón `+ Crear en Drive` con `[popover]` nativo que agrupa `Documento` (`docs.new`), `Hoja de cálculo` (`sheets.new`) y `Presentación` (`slides.new`), liberando el header superior.
   - **Pie del sidebar:** Selector de tema en píldora (**Sol / Luna / Auto**), enlace al perfil (`current_user.email`) y botón `Cerrar sesión`.
3. **Header superior minimalista (`52px`):**
   - Solo contiene: botón hamburguesa en móvil, **Breadcrumbs** de contexto y el botón **Acción Primaria** de la vista actual (ej. `+ Nueva cotización`). Sin email, sin botón de cierre de sesión, sin sub-barra de Admin apilada.

---

## 4. Sistema Visual y Tokens CSS (`light-dark()`)

Se adopta exactamente el estándar del Portal de Clientes con soporte nativo para `Claro`, `Oscuro` y `Automático`:

| Token | Modo Claro (`light`) | Modo Oscuro (`dark`) | Uso |
| :--- | :--- | :--- | :--- |
| `--gl-canvas` | `#F6F8FA` | `#06080B` | Fondo base del viewport |
| `--gl-surface` | `#FFFFFF` | `#141922` | Cards, tablas, popovers, dialogs |
| `--gl-subtle` | `#EFF3F6` | `#1E2633` | Cabeceras de tabla (`thead`), hover, sidebar activo suave |
| `--gl-border` | `#DDE4EC` | `#334155` | Bordes de cards, inputs, divisores y badges |
| `--gl-text` | `#0F172A` | `#FFFFFF` | Texto principal |
| `--gl-muted` | `#526071` | `#CBD5E1` | Subtítulos, labels, breadcrumbs, metadata |
| `--gl-accent` | `#0F766E` | `#2DD4BF` | Acento primario, links activos, foco |
| `--gl-accent-soft` | `#CCFBF1` | `rgba(45, 212, 191, 0.14)` | Fondo de badges/pills activos |

### Patrones `modern-web-guidance` aplicados
- **`dark-mode` + `dark-mode-toggle`:** `<meta name="color-scheme" content="light dark">`, script inline anti-FOUC inmediato sin `defer` ni `type="module"`, y mapeo CSS con `:root:has(> head > meta[name="color-scheme"][content="..."])` + `light-dark()`.
- **`content-first-noise-reduction`:** Barra superior compacta (`<= 52px`), filtros secundarios colapsados en `[popover]` / `<details>`, y sin barras apiladas.
- **`declarative-dialog-popover-control`:** Uso de `commandfor` + `command` (`toggle-popover`, `show-modal`, `close`) para el menú `+ Crear en Drive`, filtros avanzados, menús de acciones por fila y modales de confirmación, con carga condicional de polyfills si faltan `commandForElement` o `popover`.
- **`responsive-table`:** Contenedor `.table-wrapper` con `container-type: inline-size`, `tabindex="0"`, `role="region"`, `thead` y `tbody th` sticky, y transformación automática a tarjetas apiladas bajo `@container (width < 640px)` con etiquetas inyectadas vía `::before` y `var(--label-N)`.

---

## 5. Integración Portal Clientes ↔ Fokkus Factory (N2) ↔ Hub (`Cotizaciones`)

Flujo lineal aprobado (**Opción 1 — Bandeja de seguimiento sin ping-pong manual**):

1. **Portal Clientes → Hub → Fokkus Factory:** Las solicitudes de cotización creadas en el Portal se registran en el Hub para trazabilidad y se despachan automáticamente al embudo N2 de **Fokkus Factory** (donde convergen con requerimientos de Correo/Slack).
2. **Pestaña `Bandeja de solicitudes` en `Cotizaciones`:** Funciona exclusivamente como **espejo de seguimiento** (`En Fokkus Factory N2` → `Cotizada · COT-xxx`). Al hacer clic en una solicitud se abre **Fokkus Factory en una nueva pestaña** con esa bandeja/solicitud abierta para gestionar aprobaciones N2 y crear historias en Plane.
3. **Fokkus Factory → Hub (`origin: :api`):** Al completarse el paso 2 en Fokkus Factory, esta crea la cotización en `borrador` dentro del Hub vía API y actualiza el estado de la solicitud en la Bandeja (con enlace directo al `COT-xxx` resultante).

---

## 6. Plan de implementación en Rails (cuando apruebes el diseño)

1. **`app/views/layouts/application.html.erb`:** Agregar `<meta name="color-scheme">`, script anti-FOUC, eliminar sub-barra horizontal de `admin/*`, limpiar header (solo breadcrumbs + trigger móvil).
2. **`app/assets/tailwind/application.css`:** Definir tokens `--gl-*` con `light-dark()`, reglas `:root:has(...)`, estilos `.table-wrapper` con `@container`, y estilos para `[popover]` / `<dialog>`.
3. **`app/views/shared/_sidebar.html.erb` + `sidebar_controller.js` + `theme_controller.js`:** Reemplazar la lista plana por las 5 categorías colapsables con `<details>`, submenú anidado de `Administración`, popover `+ Crear en Drive`, selector Sol/Luna/Auto y footer de usuario.
4. **Vistas índice y parciales compartidos:** Estandarizar `shared/_table_wrapper` y migrar gradualmente `quotes`, `invoices`, `bills`, `hour_packs`, `customers`, `opportunities`, `tasks`, `talents`, `job_openings` y `admin/*`.
