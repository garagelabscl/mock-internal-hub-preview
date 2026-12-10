# Especificación Funcional y de Modelo — Hub Interno (`cuotator 2000`)

> **Fuente:** Auditoría directa de `db/schema.rb`, `app/models/*`, `app/controllers/*` y `app/views/*`.
> **Principio:** Rediseño visual y reordenamiento de navegación **sin alterar modelos, flujos de negocio, campos ni permisos `Pundit` existentes**.

---

## 1. General

### 1.1 Dashboard (`home`)
- **Gate Google:** Si `!current_user.google_connected?`, muestra aviso de reconexión y solo `home/tasks`. Conectado, muestra grid de 4 columnas con lazy Turbo Frames (`auto-reload`) + banner `🐂 Toro de la semana: WeeklyToro.current.user.name` (link a `toro_path`).
- **4 paneles reales:**
  1. **Tu semana en el calendario (`GoogleCalendarClient`):** 7 días desde hoy, botón `"+"` (`new_calendar_event_path(date: day)` en `home_modal`), enlace `"Ver Feriados Garage Labs"`, eventos con hora o `"Todo el día"`.
  2. **Correos pendientes de leer (`GmailClient`, límite 5 no leídos):** botón `"+"` (compose en Gmail), `subject`, `from`, `snippet`.
  3. **Tus tareas pendientes (`Task.open_for(current_user)`, top 10):** botón `"+"` (`new_task_path` en `home_modal`), `title`, `status`, `shared/tags`.
  4. **Tus tickets pendientes (`PlaneClient.mine`):** botón `"+"` (`new_ticket_path` en `home_modal`), filtro persistido (`current_user.plane_ticket_filter`: `relations[]`, `projects[]`, `states[]`, `priorities[]`), cards con `ticket_id`, `"· Creado por ti"`, `title`, `state_name`, `assignee_names`.

### 1.2 Dashboards / Analítica (`dashboards`)
- **6 paneles colapsables condicionados por Pundit (`policy(Model).index?`):**
  1. **Facturación (`Invoice`, abierto):** KPIs (`Facturado`, `Por facturar`, `Atrasado`, `Facturado <mes>`, `IVA facturado`, `Bruto facturado`, `Ticket promedio`, `Cancelado`), filtros (`status`, `exempt`, `currency`, `overdue`, `customer_id`, `quote_id`, `owner_id`, `business_line`, `service`, `from`, `to`, `issued_from`, `issued_to`, `amount_min`, `amount_max`, `number`), `saved_filters`, gráficos (`Facturación mensual`, `Por servicio`, `Principales clientes`), tabla `Resumen mensual` (`Mes`, `Facturado`, `Por facturar`, `Total`, `Facturas`), `Por línea de negocio`, `Antigüedad de lo atrasado` (`1-30`, `31-60`, `61-90`, `+90 días`), `Pendientes de facturar`, pivote `Facturación por cliente y mes`.
  2. **Cotizaciones (`Quote`, abierto):** `saved_filters`, 11 filtros, pivote `Monto cotizado por cliente y mes`, `Cotizaciones por etapa`, `Principales clientes` (top 5), `Nuevas cotizaciones por semana`.
  3. **Tareas (`Task`, cerrado):** filtros (`status`, `assignee_id`), `Tareas por estado`, `Nuevas tareas por semana`.
  4. **Vacantes (`JobOpening`, cerrado):** filtros (`status`, `priority`, `customer_id`, `salary_min`, `salary_max`), `Vacantes por estado`, `Principales clientes`, `Nuevas vacantes por semana`.
  5. **Talentos (`Talent`, cerrado):** 11 filtros (`status`, `recruiter_id`, `customer_id`, `especialidad`, `seniority`, `stack`, `nivel_ingles`, `temperatura`, `modalidad`, `expectativa_salarial_min/max`), `Talentos por estado`, `Principales clientes`, `Nuevos talentos por semana`.
  6. **Clientes (`Customer`, cerrado):** filtros (`status`, `owner_id`), `Clientes por estado`, `Nuevos clientes por semana`.

---

## 2. Comercial y Facturación

### 2.1 Clientes (`customers`, `Customer` + `Contact`)
- **Tabla índice:** `Nombre` (link edit), `Estado` (`shared/status_select` inline), `Rubro` (`industry`), `Ejecutivo` (`owner`), `Último contacto` (`last_contacted_at`), Acciones (`shared/row_actions`). *(Sin barra de búsqueda libre en el índice actual).*
- **KPIs:** `Total de clientes`, `En embudo` (`Customer::ACTIVE_STATUSES`).
- **Filtros:** `saved_filters` + panel colapsable (`status`, `owner_id`, `date_field`, `from_date`, `to_date`) + `Ver eliminados` (`trash`) + `Carga masiva` + `Exportar CSV` + `Dashboards`.
- **Formulario (`_form.html.erb`):**
  - *General:* `name`, `rut`, `industry`, `contact_email`, `phone`, `address`, `status`, `owner_id`, `last_contacted_at`, `notes` (rich text).
  - *Logo:* `logo` (JPG/PNG) + `Eliminar logo`.
  - *Contactos (anidados):* `name`, `last_name`, `position`, `email`, `phone`, `_destroy`.
  - *Campos personalizados* + *Tags*.
- **Show:** `Portal clientes` (`customer_portal_path`), `Contactos` (`+ Agregar contacto`), `Oportunidades` (`+ Nueva oportunidad`).

### 2.2 Oportunidades (`opportunities`, `Opportunity` + `OpportunityActivity`)
- **Tabla índice:** `Oportunidad`, `Etapa` (`stage_label`), `Empresa` (`customer`), `Servicio` (`BUSINESS_LINE_LABELS[business_line]`), `Responsable` (`owner`), `Actualizada` (`updated_at`).
- **Filtros:** Barra de pills por etapa (`Todas` + `Opportunity::STAGE_LABELS` con conteos). Header: `Ver tablero` (`Kanban.opportunities_board`), `+ Nueva oportunidad`.
- **Formulario (`_form.html.erb`):**
  - *General:* `name`, `customer_id` (`searchable_select`), `contact_id` (agrupado por cliente), `business_line` (Servicio de interés), `owner_id`, `origin_channel` + `origin_channel_other` (visible si `otro`), `description` (rich text).
  - *Etapa:* `stage`, `loss_reason_note` (si `perdido`).
- **Show:** Feed `Actividades comerciales` (`kind` + `note`).

### 2.3 Cotizaciones (`quotes`, `Quote` + `QuoteLine` + `QuoteMilestone`)
- **Tabla índice:** `Cotización` (`name`, `code` `COT-id-serial`, `legacy_code` `NV-XXXX`, `purchase_order_number` + `purchase_order_status`, `tags`), `Estado` (`status_select` + `tickets_status_icon`), `Factura` (última `invoice.status_label` o `Atrasada`), `Tipo` (`record_type`), `Cliente`, `Total` (`UF` o `$` + `margen X%`), `Creada`, `Origen` (`Formulario web` / `API` / `Carga masiva`), Acciones (`shared/row_actions`).
- **KPIs:** `Total de cotizaciones`, `Activas en el embudo`, `Valor abierto · UF`, `Valor abierto · CLP`, `Valor abierto · USD`.
- **Filtros:** `saved_filters`, búsqueda en vivo `q` (nombre, COT, NV, OC, cliente, estado, tipo, etiqueta, fecha `dd/mm/aaaa`), panel colapsable (`code`, `nv`, `status`, `record_type`, `business_line`, `service`, `frequency`, `customer_id`, `owner_id` + `"Solo las mías"`, `date_field`, `from_date`, `to_date`, `currency`, `requires_po`), `Ver eliminados`, `Carga masiva`, `Exportar CSV` (con columnas configurables + custom fields).
- **Formulario (`_form.html.erb` — 2 columnas + secciones colapsables):**
  - **General:** `name`, `legacy_code` (`readonly`, asignado al pasar a NV), `customer_id` (`searchable_select` + `Razón Social`), `logo` (`garagelabs` / `dsy`).
  - **Estado:** `status` (`borrador`, `enviada`, `en_revision`, `aprobada`, `rechazada`, `expirada`, `desierta`, `sin_ppto` + botón info `<dialog>` `"Reglas por estado"`), `loss_reason` (visible si `rechazada`: `tarifa`, `ghosting`, `candidatos_de_competencia`, `tiempo_de_respuesta`, `desestimado`, `otros`), `loss_reason_note` (si `otros`).
  - **Línea de Negocio y Servicio:** `record_type` (`venta_potencial`, `nota_de_venta`, `anteproyecto` con `<dialog>` de confirmación `NV-XXXX`), `business_line` (`Fábrica de software`, `Staff Augmentation`, `HeadHunting`, `Consultoría`), `service` (`proyectos`, `soporte_y_mantencion`, `soporte_y_mejoras_fijo`, `soporte_y_mejoras_spot`; oculto en BPO).
  - **Ítems de la cotización (Estándar — Fábrica / Consultoría):**
    - Toolbar: `Seleccionar todo`, select modo (`Por hora`, `Story points`, `Separador / Ítem`) + `Aplicar a selección`, botón **`Buscar en Plane`** (modal que consulta `/quotes/plane_search?project_code=...` e importa tickets como líneas `story_points`).
    - Por línea: `pricing_mode`, si `Por hora`: `stage`, `area`, `resource_gid` (`Resource` + `Talent` con `hourly_rate`), `hours`; si `Story points` / `Separador`: `title` (+ `plane_ticket_id`), `description`, `story_points`. Botón `+ Agregar ítem`.
  - **Ítems de la cotización (Candidatos BPO — Staff Aug / HeadHunting):**
    - Por perfil: `bpo_resource_gid` (autocompleta `role`, `seniority_level`, `gross_salary`), `role`, `seniority_level`, `foreign_resource` (Chile / Extranjero); HeadHunting: `gross_salary`, `success_multiplier`; Staff Aug: `headcount`, `rate_currency` (CLP/UF/USD), `monthly_billing_value` → calcula `hourly_rate_taas` (`TM/160`), `taas_months`, `possibility_of_extension`; `tentative_cost`. Botón `+ Agregar Perfil`.
  - **Resumen (no-BPO):** 5 tarjetas en vivo: `Costo total`, `Margen %` (editable), `A cobrar`, `UF` (auto-fetch desde `/quotes/current_uf` + editable + estado), `A cobrar UF` + tabla `Por recurso (ítems por hora)` (`Recurso`, `Horas`, `Días`, `Semanas`, `Meses`).
  - **Facturación:** `currency` (`clp`, `uf`, `usd`), `frequency` (`Por hito` / `Recurrente`), `billing_period` (mes/año), `billing_date`. Si `Por hito`: `Hitos de pago` (`stage` con datalist de etapas, `hours`, `story_points`, `percentage`, `due_date`, total `%` máx 100%). Si `Recurrente`: `recurring_start_date`, `recurring_end_date` + tabla BPO mensual.
  - **Orden de compra:** `requires_po` (`Sí`/`No`), `purchase_order_number`, `purchase_order_status` (`pendiente`/`recibida`).
  - **Comentarios / Glosa** (`rich_text_area`), **Campos personalizados**, **Tags**.

### 2.4 Notas de Venta (`invoices`, `Invoice` — sin `show`, redirect por defecto a `?status=pendiente`)
- **Tabla índice:** `ID`, `Período`, `Cotización`, `Nota de venta` (`legacy_code`), `Cliente`, `N° factura` (`⚠ Sin factura`), `Emisión`, `Monto original`, `Neto CLP`, `Bruto CLP`, `Estado` (`pendiente`/`facturada`/`cancelada`/`Atrasada`), Acciones (`Editar`).
- **KPIs:** `Facturado (neto)`, `Por facturar (neto)`, `Atrasado (neto)`, `Cancelado (neto)`.
- **Filtros:** `status`, `customer_id`, `business_line`, `from`/`to` (mes), `overdue` (`Solo atrasadas`). Header: `Dashboards`, `Exportar CSV`, `Carga masiva`, `+ Nueva factura`.
- **Formulario (`_form.html.erb`):** `quote_id` (Nota de venta), `period`, `status`, `number`, `issued_on`, `due_on`, `paid_on`, `original_amount`, `currency`, `exchange_rate`, `exempt` (Exenta de IVA), `comments`.

### 2.5 Facturas (`bills`, solo `index` sobre `Invoice.facturada`)
- **Tabla índice:** `N° factura`, `Cliente`, `Cotización`, `Nota de venta`, `Emisión`, `Vencimiento` (días vencida / pagada / `⚠ Sin fecha`), `Neto CLP`, `Bruto CLP`, `Estado` (`Vencida` / `Por cobrar` / `Pagada`), Acciones (`Editar`).
- **KPIs:** `Vencido (neto)`, `Por cobrar (neto)`, `Pagado (neto)`.
- **Filtros:** `payment`, `customer_id`, `business_line`, `from`/`to` (mes).

---

## 3. Operación y Delivery

### 3.1 Bolsas de horas (`hour_packs`, `HourPack` + `HourPackConsumption` + `HourPackRequest`)
- **Tabs:** `Bolsas` y `Solicitudes (N)`.
- **Tabla `Bolsas`:** `Cliente`, `Bolsa`, `Estado` (`portal_badge`), `Contratadas`, `Saldo`, `Vigencia`, `OC`. Filtros: `customer_id` + `Configurar portal` + `Reporte mensual (PDF)`.
- **Tab `Solicitudes`:** Cards con `customer`, `hours`, `status`, `requested_by`, `needed_on`, `justification`, `comments` + form inline (`status`, `response`, `Guardar`).
- **Formulario (`_form.html.erb`):** `customer_id`, `name`, `hours`, `hourly_rate`, `currency`, `starts_on`, `expires_on`, `quote_id` (NV del cliente), `cost_center_id` (CC del cliente), `oc_number`, `oc_date`, `invoice_number`, `accounting_notes`.
- **Show:** Cards `Contratadas` / `Consumidas` / `Saldo` + form `Imputar horas` (`consumed_on`, `hours`, `estimated_hours`, `kind`, `ticket_id` Plane, `ticket_title`, `executor_id`, `cost_center_id`, `oc_number`, `invoice_number`, `accounting_notes`, `description`) + tabla `Movimientos` con edición inline de `Notas contables`.

### 3.2 Tareas (`tasks`, `Task`)
- **Tabla índice:** `Título` (+ adjuntos), `Estado` (`status_select`), `Responsable`, `Tags`, `Creada`, Acciones (`row_actions`).
- **KPIs:** `Total de tareas`, `Pendientes` (`por_hacer + haciendo`).
- **Filtros:** `saved_filters`, colapsable (`status`, `assignee_id`, `date_field`, `from_date`, `to_date`), `Ver eliminados`, `Ver en Kanban`, `Exportar CSV`.
- **Formulario (`_form.html.erb`):** `title`, `description`, `status`, `assignee_id`, `assignee_name`, `attachments` (múltiples), `custom_fields`, `labels` (tags con color).

### 3.3 Kanbans (`kanbans`, `Kanban` + `KanbanColumn` + `KanbanCard`)
- **Índice:** Secciones `Tableros principales` (badge `Principal`, `board_type`, visibilidad `Público`/`Privado`, N columnas) y `Otros tableros`.
- **Show (`_board`):** Buscador para agregar ítems (`quote-search`), columnas drag-and-drop con modales de confirmación al descartar postulación o perder oportunidad, y `+ Agregar tarea` en tablero de tareas.
- **Formulario (`_form.html.erb`):** `name`, `public`, `board_type` (`quotes`, `tasks`, `talents`, `customers`, `job_openings`, `multi`), `cardable_types[]` (si `multi`), columnas ordenables (`name` + mapeo de estado).

---

## 4. Personas y Talento

### 4.1 Talentos (`talents`, `Talent` + `OfferLetter` + `InterviewNote`)
- **Tabla índice:** `Talento` (avatar + nombre + adjuntos), `Estado` (`status_select`), `Rol/Área`, `Cliente`, `Reclutador`, `Creado`, Acciones.
- **KPIs:** `Total de talentos`, `En proceso`.
- **Filtros:** `saved_filters`, colapsable (`especialidad`, `seniority`, `stack`, `nivel_ingles`, `status`, `recruiter_id`, `customer_id`, `temperatura`, `modalidad`, `expectativa_salarial_min/max`, `date_field`, `from_date`, `to_date`), `Ver eliminados`, `Carga masiva`, `Exportar CSV`.
- **Formulario (`_form.html.erb`):** *General* (`nombre`, `apellido_paterno`, `apellido_materno`, `rut`, `email`, `linkedin_url`, `status`, `recruiter_id`, `customer_id`, `especialidad`, `rango_salarial`, `seniority`, `currency`, `hourly_rate`, `gross_salary`, `expectativa_salarial`, `especialidades_adicionales[]`, `nivel_ingles`, `modalidad`, `temperatura`, `pais`, `industrias[]`, `activo_en_proceso`, `activo_en_cliente`, `stack[]`), *Avatar*, *Adjuntos*, *Cartas de oferta*, *Notas de entrevista*, *Campos personalizados*, *Tags*.

### 4.2 Vacantes (`job_openings`, `JobOpening` + `JobApplication` + `ShortlistSubmission`)
- **Tabla índice:** `Prioridad`, `Vacante` (título + código), `Cliente`, `Rango salarial`, `Candidatos`, `Días abiertos`, `Estado` (`status_select`), Acciones.
- **KPIs:** `Total de vacantes`, `Activas`, `Ganadas`, `Perdidas`.
- **Filtros:** `saved_filters`, colapsable (`status`, `priority`, `customer_id`, `date_field`, `from_date`, `to_date`, `year`, `salary_min`, `salary_max`), `Ver eliminados`, `Carga masiva`, `Exportar CSV`.
- **Formulario (`_form.html.erb`):** *General* (`title`, `customer_id`, `status`, `priority`, `service_line`, `location`), *Detalle del puesto* (`role_requested`, `currency`, `salary_min`, `salary_max`, `opened_at`, `closed_at`, `opening_reason`, `closing_reason`, `tech_requirements`, `job_description`), *Campos personalizados*.

---

## 5. Sistema

### 5.1 Otras apps (`other_apps`)
- 2 cards externas: **Garage Plane** (`https://plane.garagelabs.cl`) y **Garage Docs** (`https://docs.garagelabs.cl`).

### 5.2 Administración (`admin/*`, `current_user.admin?`)
1. **Usuarios (`admin/users`):** Tabla de usuarios internos (`Usuario`, `Rol` select inline, `Activo`, `Admin`, `Facturación`, `SuperAdmin` toggles, `Último acceso`) + `show` con API Token.
2. **Roles (`admin/roles`):** Cards con nombre, conteo usuarios, badge `rol por defecto`; form con matriz `Role::SECTIONS × Role::ACTIONS`.
3. **Recursos (`admin/resources`):** `code`, `name`, `role`, `hourly_rate`, `gross_monthly`, `language`, `framework`.
4. **Feriados (`admin/garage_holidays`):** `name`, `start_date`, `holiday_type`, `repeat_unit`, `repeat_interval`, `custom_unit`, `repeat_ends_on`.
5. **Campos personalizados (`admin/custom_field_definitions`):** Agrupados por `MODEL_TYPES`; form: `model_type`, `name`, `field_type`, `options`, `position`, `required`.
6. **El Toro (`admin/toro`):** Tabs `Toro de la semana` (form `week_start`, `user_id`, `chosen_by_id`, `reason` + historial) y `Toro del mes` (ruleta SVG + historial con toggle `BUK`).
7. **Auditoría (`admin/audits`):** Filtro `type` (`Todo`, `Cotizaciones`, `Facturas`), listado paginado + `show` con tabla `Campo / Antes / Después`.
8. **Tarifas (`admin/rates`):** Form único con tabla `Tarifas por hora` de `Resource`s, `Story points` (`story_point_rate_uf`, `hours_per_story_point`, `hourly_rate_uf`) y `nv_notification_emails`.
