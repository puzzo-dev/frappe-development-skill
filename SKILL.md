---
name: frappe-development
description: >
  Use this skill for ALL development tasks related to Frappe and ERPNext applications.
  It provides mandatory conventions for Backend API, Database queries, Document lifecycles,
  Frontend Javascript, REST API, Permissions, Hooks, Caching, Testing, Server/Client Scripts,
  Webhooks, File handling, Printing, Portal, Asset bundling, and Bench operations.
---

# Frappe Framework — Comprehensive Development Standards

This skill is the canonical single source of truth for developing robust Frappe/ERPNext applications.
Always adhere to these patterns to ensure security, performance, and framework compatibility.
Sources: https://docs.frappe.io/framework

---

## Table of Contents

1. [DocType Schema & Fieldtypes](#1-doctype-schema--fieldtypes)
2. [Document Lifecycle & Controllers](#2-document-lifecycle--controllers)
3. [Document API](#3-document-api)
4. [Database API (`frappe.db`)](#4-database-api-frappedb)
5. [Query Builder (`frappe.qb`)](#5-query-builder-frappeqb)
6. [REST API (v1 & v2)](#6-rest-api-v1--v2)
7. [Permissions & Security](#7-permissions--security)
8. [Hooks Reference](#8-hooks-reference)
9. [Background Jobs & Scheduler](#9-background-jobs--scheduler)
10. [Caching](#10-caching)
11. [Testing](#11-testing)
12. [Server Scripts & Client Scripts](#12-server-scripts--client-scripts)
13. [Webhooks](#13-webhooks)
14. [File Handling & Attachments](#14-file-handling--attachments)
15. [Frontend Client Scripting (`frappe.ui.form`)](#15-frontend-client-scripting-frappeuiform)
16. [Desk UI API (`frappe.ui`)](#16-desk-ui-api-frappeui)
17. [Portal, Website & Jinja](#17-portal-website--jinja)
18. [Printing & Print Formats](#18-printing--print-formats)
19. [App Architecture & Folder Structure](#19-app-architecture--folder-structure)
20. [Bench CLI Commands](#20-bench-cli-commands)
21. [Performance Antipatterns](#21-performance-antipatterns)
22. [Asset Bundling (esbuild)](#22-asset-bundling-esbuild)
23. [Naming & Naming Series](#23-naming--naming-series)
24. [Fixtures & Customization](#24-fixtures--customization)
25. [Multi-tenancy & Sites](#25-multi-tenancy--sites)
26. [Communications, Comments & Timeline](#26-communications-comments--timeline)
27. [Patches & Data Migrations](#27-patches--data-migrations)
28. [Translations & i18n](#28-translations--i18n)
29. [frappe.utils Utilities](#29-frappeutils-utilities)
30. [Logging & Error Handling](#30-logging--error-handling)
31. [Request Lifecycle & Custom Page Renderers](#31-request-lifecycle--custom-page-renderers)
32. [Reports (Query, Script, Builder)](#32-reports-query-script-builder)
33. [Notifications & Email Alerts](#33-notifications--email-alerts)
34. [Workflows](#34-workflows)
35. [Virtual DocTypes (Full Implementation)](#35-virtual-doctypes-full-implementation)
36. [Web Forms](#36-web-forms)
37. [frappe.call & Client-Server Communication](#37-frappecall--client-server-communication)
38. [frappe.qb Advanced — `get_query`](#38-frappeqb-advanced--get_query)
39. [Gotchas & Common Mistakes](#39-gotchas--common-mistakes)

---

## 1. DocType Schema & Fieldtypes

A DocType is the core building block. It describes the Model and the View of your data.
When you create a DocType, a JSON schema is created which in turn creates a database table (prefixed with `tab`, e.g. `tabArticle`).

### Conventions
- DocType names are **always singular** (e.g. `Article`, not `Articles`).
- Table names are prefixed with `tab`.

### Common Fieldtypes

| Fieldtype | Description | Options / Notes |
|-----------|-------------|-----------------|
| `Data` | Single-line text (varchar) | Max ~140 chars |
| `Small Text` | Text with higher limit than Data | Renders as textarea with 150px height |
| `Text` | Multi-line text (text) | Renders as textarea with 300px height |
| `Long Text` | Unlimited character limit | Determined by DBMS |
| `Code` | Code editor input | Set `options` to language for syntax highlighting (e.g. `Python`, `JSON`) |
| `Markdown Editor` | Markdown input with HTML preview | |
| `Int` | Integer | No decimals |
| `Float` | Float | Up to 9 decimal places |
| `Currency` | Currency value | Up to 6 decimal places; shows currency symbol |
| `Percent` | Percentage input | Stored as decimal |
| `Rating` | Star rating | Default 5 stars; set `options` to 3-10 |
| `Check` | Boolean checkbox | 0 or 1 |
| `Date` | Date picker | |
| `Datetime` | Date + time picker | |
| `Time` | Time picker | |
| `Duration` | Timespan input | Can hide days/seconds in form |
| `Color` | Hex color picker | |
| `Geolocation` | Map with polygons/lines/points | Stored as GeoJSON. Field name `location` adds a Map view. Also works with `latitude` + `longitude` |
| `Link` | Reference to another DocType | `options` = target DocType name |
| `Dynamic Link` | Link where type is determined by another field | Requires a `Link` field specifying the DocType |
| `Table` | Child table | `options` = Child DocType name |
| `Table MultiSelect` | Multi-select via Link + Table hybrid | |
| `Select` | Dropdown with fixed options | `options` = newline-separated values |
| `MultiSelect` | Multiple selections | |
| `Attach` | File attachment | Stores file URL |
| `Attach Image` | Image attachment | |
| `Image` | Render image from an Attach field | `options` = fieldname of the Attach field |
| `HTML` | Render HTML | `options` = raw HTML |
| `Signature` | Digital signature input | |
| `Barcode` | Barcode input/render | |
| `Password` | Masked password input | Encrypted in DB |
| `Read Only` | Non-editable display | |
| `Section Break` | Start a new section | |
| `Column Break` | Start a new column | |
| `Tab Break` | Start a new tab | If no Tab Break at start, default `Details` tab is created |
| `JSON` | JSON column with syntax highlighting | |
| `Autocomplete` | Autocomplete input | |
| `Button` | Action button | |

### Important Field-Level Properties
- `reqd`: Mandatory field.
- `unique`: Enforce unique constraint.
- `search_index`: Add DB index for frequent filters.
- `in_list_view`: Show in List View columns.
- `in_standard_filter`: Show as a standard filter in List View.
- `depends_on`: Show/hide field based on condition (`eval:doc.status=="Open"`).
- `mandatory_depends_on`: Make mandatory conditionally.
- `read_only_depends_on`: Make read-only conditionally.
- `fetch_from`: Auto-fetch value from a linked document (`source_doc.fieldname`).
- `fetch_if_empty`: Only fetch if the field is empty.
- `allow_on_submit`: Allow editing after submit (use with caution).
- `no_copy`: Do not copy value on duplicate.
- `set_only_once`: Value can only be set on first insert.
- `length`: Max length for `Data` fields (affects DB varchar size).
- `precision`: Decimal precision for `Float`/`Currency`.
- `non_negative`: Disallow negative values for numeric fields.
- `options`: Context-dependent — target DocType for `Link`, values for `Select`, language for `Code`, fieldname for `Image`/`Dynamic Link`.
- `bold`: Display label in bold.
- `hidden`: Hide field from form view.
- `print_hide`: Hide from print view.
- `report_hide`: Hide from report view.
- `translatable`: Mark field strings for translation.

### Important DocType-Level Properties
- `field_order`: Array of fieldnames defining display order. The `fields` array itself stays append-only; reordering is done here.
- `engine`: Database engine (`InnoDB` or `MyISAM`). Always use `InnoDB`.
- `autoname`: Naming strategy (see Naming & Naming Series section).
- `naming_rule`: Human-readable naming category (Set by user, Autoincrement, By fieldname, By Naming Series, Expression, Random, By script).
- `istable`: Child table (no separate DB table, embedded as rows in parent).
- `issingle`: Single record doctype (values stored in `tabSingles`).
- `is_tree`: Enables Nested Set Model (tree structure).
- `is_submittable`: Enables Submit/Cancel workflow (`docstatus` 0/1/2).
- `is_virtual`: v15+; no DB table is created. Data comes from custom sources.
- `track_changes`: Track field changes in the timeline.
- `track_seen`: Mark document as seen on first open.
- `track_views`: Track every document view.
- `title_field`: Field used as the human-readable title.
- `show_title_field_in_link`: Display title instead of name in Link fields.
- `search_fields`: Comma-separated fields shown in Link search results.
- `sort_field` / `sort_order`: Default List View sort.
- `default_view`: Default view (List, Report, Calendar, Gantt, Kanban, etc.).
- `has_web_view`: Enable public web page for each document.
- `allow_guest_to_view`: Allow unauthenticated users to view web pages.
- `route`: URL route template for web view.
- `is_published_field`: Fieldname controlling publication status.
- `allow_import`: Enable Data Import Tool for this DocType.
- `allow_auto_repeat`: Enable Auto Repeat feature.
- `editable_grid`: Use editable grid for child tables.
- `quick_entry`: Open a dialog with mandatory fields for fast creation.
- `max_attachments`: Limit number of file attachments.
- `image_field`: Fieldname of an `Attach Image` field used as document image.
- `timeline_field`: Link field whose target document receives timeline entries.
- `actions`: Table of `DocType Action` — custom form actions.
- `links`: Table of `DocType Link` — shown in the Connections dashboard.
- `states`: Table of `DocType State` — document state indicators.
- `permissions`: Table of `DocPerm` — default role permissions.

### Virtual DocFields (v14+)
Define computed fields that are not stored in the DB. Set `is_virtual = 1` in the field schema and compute it in the controller.

```python
class Invoice(Document):
    @property
    def outstanding_amount(self):
        return self.grand_total - self.paid_amount
```

---

## 2. Document Lifecycle & Controllers

Every DocType has a Python controller class inheriting from `Document`. Use standard hooks.

**Core Hooks**:
- `before_insert`: Before a new document is inserted.
- `validate`: Before any save. Use for logic checks and `frappe.throw`.
- `before_save`: Last hook before DB commit on save.
- `after_insert`: After a new document is inserted.
- `on_update`: After a document is saved.
- `before_submit` / `on_submit` / `on_cancel`: For submittable DocTypes.
- `on_trash`: Before a document is deleted.
- `after_delete`: After a document is deleted.
- `before_rename` / `after_rename`: When renaming.

**Example**:
```python
import frappe
from frappe.model.document import Document

class EventBooking(Document):
    def validate(self):
        if self.end_date < self.start_date:
            frappe.throw("End Date cannot be before Start Date.")
            
    def before_save(self):
        self.calculate_totals()
        
    def calculate_totals(self):
        total = sum([item.amount for item in self.get("items")])
        self.total_amount = total
```

### Controller Method Flags
- `doc.insert(ignore_permissions=True, ignore_links=True, ignore_if_duplicate=True, ignore_mandatory=True)`
- `doc.save(ignore_permissions=True, ignore_version=True)`
- `doc.delete()`
- `doc.submit()` / `doc.cancel()`

### Submittable Documents
Set `is_submittable = 1` in DocType JSON. Documents have `docstatus`:
- `0` = Draft
- `1` = Submitted
- `2` = Cancelled

---

## 3. Document API

### Getting Documents
```python
# Single document
doc = frappe.get_doc("Task", "TASK-00001")

# Last document
doc = frappe.get_last_doc("Task", filters={"status": "Open"})

# Cached document (avoids DB hit)
settings = frappe.get_cached_doc("System Settings")

# New document
doc = frappe.new_doc("Task")
doc.title = "New Task"
doc.insert()

# Get multiple document objects (with child tables)
tasks = frappe.get_docs("Task", filters={"status": "Open"}, limit=10)

# Check if exists
exists = frappe.db.exists("Task", "TASK-00001")
```

### Document Methods
```python
# Save changes (triggers validate, on_update)
doc.save()

# Reload from DB
doc.reload()

# Direct DB update (bypasses controller hooks; use carefully)
doc.db_set("status", "Closed")

# Check field change
if doc.has_value_changed("status"):
    pass

# Get previous version
old_doc = doc.get_doc_before_save()

# Permission check
doc.check_permission(permtype="write")

# Title
title = doc.get_title()

# URL
url = doc.get_url()  # e.g. /app/task/TASK-00001

# Notify realtime update
doc.notify_update()

# Append child table row
doc.append("items", {"item_code": "ABC", "qty": 5})

# Add comment
doc.add_comment("Comment", text="Note added")
doc.add_comment("Edit", "Values changed")

# Run controller method
doc.run_method("calculate_totals")

# Queue background action
doc.queue_action("my_long_method")

# Rename
frappe.rename_doc("Task", "OLD-001", "NEW-001")

# Delete
frappe.delete_doc("Task", "TASK-00001")
frappe.clear_document_cache("Task", "TASK-00001")
```

### Document Versioning
When `track_changes = 1` is set on the DocType, Frappe records every field change.

```python
# Get the latest version (most recent change)
latest_version = doc.get_latest()

# Get a specific version by name
version = frappe.get_doc("Version", "VER-00001")

# Version diff
# The Version doc stores `data` as a JSON diff of changed fields
```

Version documents are auto-created on every save when `track_changes` is enabled.

---

## 4. Database API (`frappe.db`)

**CRITICAL RULE**: Never use `frappe.db.sql` for INSERT, UPDATE, or DELETE on standard DocType tables if the Document API can be used, to ensure hooks and transaction logs fire.

### Fetching Data
```python
# Single value
value = frappe.db.get_value("Task", "TASK-00001", "status")
value = frappe.db.get_value("Task", {"status": "Open"}, "name")

# Multiple columns
row = frappe.db.get_value("Task", "TASK-00001", ["status", "priority"], as_dict=True)

# Multiple records (ignores permissions)
records = frappe.get_all(
    "Task",
    filters={"status": "Open"},
    fields=["name", "creation"],
    order_by="creation desc",
    limit_page_length=10
)

# Multiple records (respects user permissions)
records = frappe.get_list(
    "Task",
    filters={"status": "Open"},
    fields=["name", "creation"],
    order_by="creation desc",
    limit_page_length=10
)

# Count
count = frappe.db.count("Task", filters={"status": "Open"})

# Direct SQL (read-only preferred)
results = frappe.db.sql("SELECT name FROM tabTask WHERE status = %s", ("Open",), as_dict=True)

# Direct Update (bypasses controller hooks; only updates DB directly)
frappe.db.set_value("Task", "TASK-00001", "status", "Closed")
# Use update_modified=False to prevent updating the `modified` timestamp
frappe.db.set_value("Task", "TASK-00001", "status", "Closed", update_modified=False)
```

### Transactions
```python
frappe.db.begin()
frappe.db.commit()
frappe.db.rollback()
frappe.db.savepoint("savepoint_name")
frappe.db.rollback_to_savepoint("savepoint_name")
```

### Bulk Operations
```python
# Bulk insert (much faster than doc.insert() in a loop)
frappe.db.bulk_insert("Task", ["name", "subject"], [
    ("TASK-001", "Task 1"),
    ("TASK-002", "Task 2"),
])

# Delete many
frappe.db.delete("Task", filters={"status": "Cancelled"})
```

---

## 5. Query Builder (`frappe.qb`)

Use for complex SQL that `frappe.get_all` cannot handle. Prevents SQL injection and ensures MariaDB/PostgreSQL compatibility.

```python
import frappe

invoice = frappe.qb.DocType("Sales Invoice")
query = (
    frappe.qb.from_(invoice)
    .select(invoice.name, invoice.grand_total)
    .where(invoice.docstatus == 1)
    .where(invoice.grand_total > 1000)
)
results = query.run(as_dict=True)
```

---

## 6. REST API (v1 & v2)

Frappe auto-generates REST endpoints for all DocTypes.

### Headers
Always send:
```json
{ "Accept": "application/json", "Content-Type": "application/json" }
```

### Authentication

**Token Based** (recommended for integrations):
1. Go to User > Settings > API Access > Generate Keys.
2. Use header: `Authorization: token api_key:api_secret`

**Password Based** (session cookie):
```bash
curl -X POST https://<site>/api/method/login \
  -H 'Content-Type: application/json' \
  -d '{"usr":"user@example.com","pwd":"password"}'
```

**OAuth2**:
Use `Authorization: Bearer <access_token>`.

### API v1 Endpoints

| Operation | Endpoint | Method |
|-----------|----------|--------|
| List | `/api/resource/:doctype` | GET |
| List with fields | `/api/resource/:doctype?fields=["name","status"]` | GET |
| List with filters | `/api/resource/:doctype?filters=[["status","=","Open"]]` | GET |
| List with or_filters | `/api/resource/:doctype?or_filters=[["priority","=","High"]]` | GET |
| List with expand | `/api/resource/:doctype?expand=["priority"]` | GET |
| List with pagination | `/api/resource/:doctype?limit_start=0&limit_page_length=20` | GET |
| List with order | `/api/resource/:doctype?order_by=creation%20desc` | GET |
| Create | `/api/resource/:doctype` | POST |
| Read | `/api/resource/:doctype/:name` | GET |
| Read with expand_links | `/api/resource/:doctype/:name?expand_links=True` | GET |
| Update | `/api/resource/:doctype/:name` | PUT |
| Delete | `/api/resource/:doctype/:name` | DELETE |
| Call whitelisted method | `/api/method/dotted.path.to.method` | GET/POST |
| Upload file | `/api/method/upload_file` | POST (multipart/form-data) |

### API v2 (v15+)

All v2 endpoints are prefixed with `/api/v2/`.

**RPC v2**:
- `/api/v2/method/login`
- `/api/v2/method/logout`
- `/api/v2/method/ping`
- `/api/v2/method/upload_file`
- `/api/v2/method/dotted.path.to.method`
- `/api/v2/method/<doctype>/<method>`
- `/api/v2/method/run_doc_method`

**REST v2**:
- `POST /api/v2/document/{doctype}` — Create
- `GET /api/v2/document/{doctype}/{name}/` — Read
- `PATCH /api/v2/document/{doctype}/{name}/` — Update
- `DELETE /api/v2/document/{doctype}/{name}/` — Delete
- `GET /api/v2/document/{doctype}/{name}/copy` — Copy
- `GET/POST /api/v2/document/{doctype}/{name}/method/{method}` — Execute method
- `GET /api/v2/doctype/{doctype}/meta` — Get metadata
- `GET /api/v2/doctype/{doctype}/count` — Get count
- `GET /api/v2/document/{doctype}` — List documents

---

## 7. Permissions & Security

### Role-Based Permissions
Frappe uses a role-based permission system. Roles are assigned to Users, and Permissions are set on Roles via the Role Permissions Manager.

### Automatic Roles
- `Guest` — everyone including unauthenticated users.
- `All` — all registered users.
- `Administrator` — only the default admin user.
- `Desk User` (v15+) — all users with user type "System User".

### Permission Checks
```python
# Check if user has permission
if not frappe.has_permission("Task", "write"):
    frappe.throw("Not permitted", frappe.PermissionError)

# Restrict to specific roles
frappe.only_for("System Manager")
frappe.only_for(["System Manager", "Accounts Manager"])

# Check on document instance
doc.check_permission(permtype="write")

# Bypass permissions (use carefully)
doc.save(ignore_permissions=True)
doc.insert(ignore_permissions=True)
```

### User Permissions
Restrict documents containing a specific value for a Link field per user.
Example: restrict a user to only see their own Blog Posts.

### Permission Levels
Group fields by `permlevel` (default 0) and apply separate roles to each level.

### Whitelist API Methods
Only functions decorated with `@frappe.whitelist()` can be accessed via HTTP.
```python
@frappe.whitelist()
def my_api():
    return {"status": "success"}

# Allow guest access
@frappe.whitelist(allow_guest=True)
def public_api():
    return {"message": "hello"}
```

### Password Security
- Passwords are hashed with PBKDF2 and stored in the `__Auth` table.
- Password strength can be enforced via System Settings > Minimum Password Score.

### CSRF
In development, set `ignore_csrf` in site config to avoid CSRF errors for local SPAs.
```bash
bench --site mysite set-config ignore_csrf 1
```

---

## 8. Hooks Reference

`hooks.py` is the nerve center of your app. Hooks are resolved using "last writer wins" — the last installed app has highest priority.

### App Meta
```python
app_name = "myapp"
app_title = "My App"
app_publisher = "Publisher"
app_description = "Description"
app_version = "0.0.1"
app_icon = "octicon octicon-file-directory"
app_color = "grey"
```

### Assets
```python
app_include_js = "/assets/myapp/js/desk.js"
app_include_css = "/assets/myapp/css/desk.css"
web_include_js = "/assets/myapp/js/web.js"
web_include_css = "/assets/myapp/css/web.css"
web_form_include_js = {"My Web Form": "public/js/my_web_form.js"}
web_form_include_css = {"My Web Form": "public/css/my_web_form.css"}
page_js = {"my-page": "public/js/my_page.js"}
page_css = {"my-page": "public/css/my_page.css"}
```

### Install / Uninstall / Migrate
```python
after_install = "myapp.setup.after_install"
after_migrate = "myapp.setup.after_migrate"
before_uninstall = "myapp.setup.before_uninstall"
```

### DocType Hooks
```python
# Override controller class (replaces original)
override_doctype_class = {
    "ToDo": "myapp.overrides.todo.CustomToDo"
}

# Extend controller class (v16+, additive, preferred)
extend_doctype_class = {
    "Address": ["myapp.extensions.address.AddressMixin"]
}

# Override form scripts
doctype_js = {
    "ToDo": "public/js/todo.js"
}

# CRUD events
doc_events = {
    "*": {
        "after_insert": "myapp.crud_events.after_insert_all"
    },
    "ToDo": {
        "before_insert": "myapp.crud_events.before_insert_todo"
    }
}

# Override whitelisted methods
override_whitelisted_methods = {
    "frappe.client.get_count": "myapp.whitelisted.custom_get_count"
}

# Modify list query
permission_query_conditions = {
    "ToDo": "myapp.permissions.todo_query"
}

# Custom permission logic
has_permission = {
    "Event": "myapp.permissions.event_has_permission"
}

# Ignore links on delete
ignore_links_on_delete = ["Communication", "ToDo"]
```

### Website Hooks
```python
website_route_rules = [
    {"from_route": "/marketing/<path:app_path>", "to_route": "marketing"}
]

website_redirects = [
    {"source": "/old", "target": "/new"}
]

website_context = {
    "my_var": "value"
}

def get_website_settings(website_settings):
    pass
```

### Scheduler Events
```python
scheduler_events = {
    "all": ["myapp.tasks.every_minute"],
    "hourly": ["myapp.tasks.hourly"],
    "daily": ["myapp.tasks.daily"],
    "weekly": ["myapp.tasks.weekly"],
    "monthly": ["myapp.tasks.monthly"],
    "hourly_long": ["myapp.tasks.hourly_long"],
    "daily_long": ["myapp.tasks.daily_long"],
    "weekly_long": ["myapp.tasks.weekly_long"],
    "monthly_long": ["myapp.tasks.monthly_long"],
    "cron": {
        "15 18 * * *": ["myapp.tasks.evening_task"],
        "*/6 * * * *": ["myapp.tasks.frequent_task"]
    }
}
```
After changing scheduler events, run `bench migrate`.

### Fixtures
```python
fixtures = [
    {"dt": "Custom Field", "filters": [["fieldtype", "=", "Data"]]},
    {"dt": "Workspace", "filters": [["module", "=", "My App"]]},
    "Role",
    "Print Format"
]
```

### Other Useful Hooks
```python
# Add to Apps Page (v15+)
add_to_apps_screen = [{
    "name": "myapp",
    "logo": "/assets/myapp/logo.png",
    "title": "My App",
    "route": "/app",
    "has_permission": "myapp.api.check_app_permission"
}]

# Jinja filters
jinja = {
    "methods": "myapp.jinja_methods",
    "filters": "myapp.jinja_filters"
}

# Extend bootinfo
extend_bootinfo = "myapp.bootinfo.extend"

# Session hooks
on_login = "myapp.hooks.on_login"
on_session_creation = "myapp.hooks.on_session_creation"
on_logout = "myapp.hooks.on_logout"
```

---

## 9. Background Jobs & Scheduler

Avoid blocking the main web thread for long-running processes (API calls, heavy calculations, PDF generation).

### Enqueuing a Task
```python
import frappe

frappe.enqueue(
    'myapp.tasks.sync_data',
    queue='short',       # short, default, long
    timeout=300,
    job_name='sync_data_for_booking',
    booking_id='BKG-001',
    now=False            # if True, runs immediately in same process
)
```

### Queues
- `short` — quick tasks (default timeout ~300s)
- `default` — general tasks
- `long` — long-running tasks (reports, bulk operations)

### Scheduled Jobs (`hooks.py`)
See the Scheduler Events section in Hooks Reference.

### Checking Job Status
```python
from frappe.utils.background_jobs import get_jobs
jobs = get_jobs()
```

---

## 10. Caching

Frappe uses Redis for caching.

### Redis Cache API
```python
# Key-value
frappe.cache.set_value("key", "value")
frappe.cache.get_value("key")

# Hash
frappe.cache.hset("user|admin", "name", "Admin")
frappe.cache.hget("user|admin", "name")
frappe.cache.hgetall("user|admin")

# Delete
frappe.cache.delete_value("key")
frappe.cache.hdel("hash_key", "field")

# TTL
frappe.cache.set_value("key", "value", expires_in_sec=3600)
```

### Cached Documents
```python
settings = frappe.get_cached_doc("System Settings")
```
Cached documents are auto-invalidated on `doc.save` and `frappe.db.set_value`.
Manual invalidation:
```python
frappe.clear_document_cache("Task", "TASK-00001")
```

### `@redis_cache` Decorator
```python
from frappe.utils.caching import redis_cache

@redis_cache(ttl=60)
def slow_function(a, b):
    import time; time.sleep(1)
    return a + b

# Invalidate manually
slow_function.clear_cache()
```

### Redis Setup
Bench configures three Redis instances in `{bench}/config/`:
- `redis_cache.conf` — caching
- `redis_queue.conf` — RQ job queue
- `redis_socketio.conf` — real-time/WebSocket pub/sub

---

## 11. Testing

Frappe provides `FrappeTestCase` (extends `unittest.TestCase`) and supports parallel test execution.

### Writing Tests
```python
import frappe
from frappe.tests.utils import FrappeTestCase

def create_test_tasks():
    if frappe.flags.test_tasks_created:
        return
    frappe.set_user("Administrator")
    frappe.get_doc({"doctype": "Task", "subject": "_Test Task 1"}).insert()
    frappe.flags.test_tasks_created = True

class TestTask(FrappeTestCase):
    def setUp(self):
        create_test_tasks()

    def tearDown(self):
        frappe.set_user("Administrator")

    def test_task_exists(self):
        self.assertTrue(frappe.db.exists("Task", {"subject": "_Test Task 1"}))
```

### Running Tests
```bash
# All tests
bench --site sitename run-tests

# Specific app
bench --site sitename run-tests --app myapp

# Specific doctype
bench --site sitename run-tests --doctype "Task"

# Specific module
bench --site sitename run-tests --module myapp.tests.test_task

# Specific test method
bench --site sitename run-tests --module myapp.tests.test_task --test test_task_exists

# Skip test records
bench --site sitename run-tests --skip-test-records --doctype "Task"

# Profile
bench --site sitename run-tests --profile --doctype "Task"

# Verbose
bench --site sitename --verbose run-tests
```

### Development Dependencies
```bash
bench setup requirements --dev
```

### Checking Test Context
```python
if frappe.in_test:
    # running inside a test
    pass
```

---

## 12. Server Scripts & Client Scripts

### Server Scripts
Enable via site config: `server_script_enabled: true`
```bash
bench --site sitename set-config server_script_enabled true
```

Types:
- **Document Event** — trigger on DocType lifecycle events (`before_insert`, `after_insert`, `validate`, `on_update`, etc.)
- **API** — create REST endpoints on the fly. Name = API Method. Auto-prefixed with `/api/method/`.
  - Example: API Method `delete-note` → accessible at `/api/method/delete-note`
  - Use `frappe.call("delete-note")` from client side.
  - Enable `Allow Guest` for public APIs.
  - Set response via `frappe.response["message"]`.
  - Supports IP-based rate limiting.

Security: Uses RestrictedPython. Only safe, whitelisted methods are available.

### Client Scripts
Attach to DocTypes for form-level client-side logic.

```javascript
frappe.ui.form.on('Task', {
    refresh(frm) {
        if (!frm.is_new()) {
            frm.add_custom_button(__('Mark Complete'), () => {
                frappe.call({
                    method: 'myapp.api.mark_complete',
                    args: { task_id: frm.doc.name },
                    callback(r) { frm.reload_doc(); }
                });
            });
        }
    },

    status(frm) {
        // Triggered when 'status' field changes
        if (frm.doc.status === 'Overdue') {
            frm.set_df_property('priority', 'read_only', 1);
        }
    }
});
```

---

## 13. Webhooks

Webhooks send HTTP requests to external URLs on DocType events.

### Configuration
1. Go to Integrations > Webhook.
2. Select DocType (e.g. `Sales Invoice`).
3. Select Doc Event (`on_update`, `after_insert`, etc.).
4. Add optional Conditions.
5. Enter Request URL.
6. Select Request Method (`POST`, `PUT`, etc.).
7. Add HTTP Headers (e.g. `Authorization`).
8. Enable/Disable via the `Enabled` checkbox.

### Data Structure
Use the `Data` table to map document fields to JSON keys in the webhook payload.

### Security
Use webhook signatures or header-based API keys to verify requests on the receiving end.

### Request Log
All webhook requests are logged in the `Webhook Request Log` DocType for debugging.

---

## 14. File Handling & Attachments

### Uploading Files
Desk UI: Use the Attach button on an `Attach` or `Attach Image` field.

### REST API Upload
```bash
curl -X POST https://<site>/api/method/upload_file \
  -H 'Accept: application/json' \
  -H 'Authorization: token xxxx:yyyy' \
  -F file=@/path/to/file.png
```

### Programmatic Attachment
```python
# Attach file to a document
from frappe.utils.file_manager import save_file

f = save_file(
    fname="report.pdf",
    content=pdf_bytes,
    dt="Task",
    dn="TASK-00001",
    folder="Home/Attachments",
    decode=False
)
```

### File DocType
All attachments create a `File` document. Access via:
```python
files = frappe.get_all("File", filters={"attached_to_doctype": "Task", "attached_to_name": "TASK-00001"})
```

### Private vs Public
- Private files are stored in `sites/{site}/private/files/`
- Public files are stored in `sites/{site}/public/files/`
- Private files require authentication to access.

### File Manager
Navigate to File List in Desk to manage attachments, bulk import via ZIP, and organize folders.

---

## 15. Frontend Client Scripting (`frappe.ui.form`)

Frappe Desk uses jQuery and a custom form API.

### Form Events
```javascript
frappe.ui.form.on('Task', {
    refresh(frm) {
        // Runs every time form loads/refreshes
        frm.set_intro(__('This is a task.'));
    },

    onload(frm) {
        // Runs once when form is loaded
    },

    validate(frm) {
        // Runs before save; throw to block save
        if (!frm.doc.assignee) {
            frappe.throw(__('Assignee is required'));
        }
    },

    status(frm) {
        // Triggered when 'status' field changes
        frm.set_value('completed_on', frappe.datetime.now_date());
    }
});
```

### Common Form Methods
```javascript
// Field values
frm.doc.status
frm.set_value('status', 'Closed');
frm.get_field('status').get_value();

// Field properties
frm.set_df_property('status', 'read_only', 1);
frm.set_df_property('status', 'hidden', 1);
frm.set_df_property('status', 'options', ['Open', 'Closed']);

// Custom buttons
frm.add_custom_button(__('Action'), () => {}, __('Group'));
frm.clear_custom_buttons();

// Routing
frappe.set_route('Form', 'Task', 'TASK-00001');
frappe.set_route('List', 'Task');
frappe.set_route('report', 'Task');

// Database calls
frappe.db.get_value('Task', 'TASK-00001', 'status').then(r => {
    console.log(r.status);
});

frappe.db.set_value('Task', 'TASK-00001', 'status', 'Closed').then(r => {
    frm.reload_doc();
});

// Reload document
frm.reload_doc();

// Save
frm.save();
frm.save('Submit');
frm.save('Cancel');

// Dirty check
frm.is_dirty();

// New document check
frm.is_new();

// Control textarea height (Text / Small Text fields)
// Frappe sets height via CSS, not rows attribute.
if (frm.fields_dict.my_text_field && frm.fields_dict.my_text_field.$input) {
    frm.fields_dict.my_text_field.$input.css('height', '100px');
}
```

### Grid (Child Table) API
```javascript
// Add row
let row = frm.add_child('items');
row.item_code = 'ABC';
row.qty = 5;
frm.refresh_field('items');

// Remove row
frm.get_field('items').grid.get_row(0).remove();

// Grid button
frm.get_field('items').grid.add_custom_button(__('Fill'), () => {});
```

---

## 16. Desk UI API (`frappe.ui`)

### Dialogs
```javascript
let d = new frappe.ui.Dialog({
    title: 'Enter details',
    fields: [
        { label: 'First Name', fieldname: 'first_name', fieldtype: 'Data' },
        { label: 'Age', fieldname: 'age', fieldtype: 'Int' }
    ],
    size: 'small', // small, large, extra-large
    primary_action_label: 'Submit',
    primary_action(values) {
        console.log(values);
        d.hide();
    }
});
d.show();
```

### Prompt & Confirm
```javascript
frappe.prompt('Data', ({ value }) => {
    console.log(value);
}, 'Enter a value', 'Submit');

frappe.confirm('Are you sure?', () => { /* yes */ }, () => { /* no */ });
```

### Messages & Alerts
```javascript
frappe.msgprint(__('Operation completed'));
frappe.show_alert({ message: __('Saved'), indicator: 'green' });
frappe.throw(__('This is an error'));
```

### Page & List
```javascript
// Create a page
let page = frappe.ui.make_app_page({
    parent: wrapper,
    title: 'My Page',
    single_column: true
});

// List view helper
frappe.listview_settings['Task'] = {
    onload(listview) {
        listview.page.add_inner_button(__('Bulk Close'), () => {});
    },
    refresh(listview) {
        // runs on refresh
    }
};
```

### Realtime
```javascript
frappe.realtime.on('task_update', (data) => {
    console.log(data);
});

// From backend:
# frappe.publish_realtime('task_update', {'task': 'TASK-00001'})
```

---

## 17. Portal, Website & Jinja

### Portal Pages (`www` folder)
The `www` folder maps directly to website URLs:
```
myapp/www/
├── index.html          → /
├── about.html          → /about
├── about.py            → context provider for about.html
├── about.css           → page styles
├── about.js            → page scripts
└── blog/
    ├── index.html      → /blog
    └── post.html       → /blog/post
```

### Jinja Templating
```html
{% extends "templates/web.html" %}
{% block title %}{{ _("My Page") }}{% endblock %}
{% block page_content %}
  <h1>{{ title }}</h1>
  {% if items %}
    <ul>
      {% for item in items %}
        <li>{{ item.name }} — {{ item.status }}</li>
      {% endfor %}
    </ul>
  {% endif %}
{% endblock %}
```

### Python Context (`get_context`)
```python
import frappe

def get_context(context):
    context.title = "My Page"
    context.items = frappe.get_all("Task", fields=["name", "status"], limit=10)
    return context
```

### Context Keys
| Key | Effect |
|-----|--------|
| `add_breadcrumbs` | Auto-generate breadcrumbs |
| `no_breadcrumbs` | Hide breadcrumbs |
| `show_sidebar` | Show portal sidebar |
| `no_header` | Hide page header |
| `no_cache` | Disable page caching |
| `sitemap` | Include in sitemap (0 or 1) |
| `title` | Page title |
| `base_template` | Custom base template path |

### Home Page Priority
Role → Portal Settings (logged in) → `get_website_user_home_page` hook → Website Settings (guest)

### Vue SPA in Portal
Use `website_route_rules` in `hooks.py`:
```python
website_route_rules = [
    {"from_route": "/portal/<path:app_path>", "to_route": "portal"}
]
```

---

## 18. Printing & Print Formats

### Print Formats
- Created via Desk: Print Format DocType.
- Formats use Jinja + HTML + CSS.
- Can be Standard (code in app) or JS-based (created via UI).

### Jinja in Print Formats
```html
<div class="print-format">
    <h1>{{ doc.title }}</h1>
    <table>
        <tr><th>Item</th><th>Qty</th></tr>
        {% for item in doc.items %}
        <tr><td>{{ item.item_code }}</td><td>{{ item.qty }}</td></tr>
        {% endfor %}
    </table>
</div>
```

### Custom Print Format via Code
Place HTML in `myapp/myapp/print_format/my_format/my_format.html` and register via fixtures or desk.

### Letter Heads
Configure letter heads via Desk > Letter Head. Attach logo and set header/footer HTML.

### PDF Generation
Frappe uses `wkhtmltopdf` to generate PDFs from print formats.
```python
html = frappe.get_print("Task", "TASK-00001", print_format="Standard")
pdf = frappe.utils.pdf.get_pdf(html)
```

---

## 19. App Architecture & Folder Structure

```
myapp/
├── myapp/
│   ├── __init__.py
│   ├── api.py                  # Custom whitelisted APIs
│   ├── hooks.py                # App hooks
│   ├── tasks.py                # Background/scheduled tasks
│   ├── utils.py                # Shared utilities
│   ├── jinja_methods.py        # Custom Jinja filters/methods
│   ├── permissions.py          # Custom permission logic
│   ├── overrides/              # Override standard classes
│   ├── extensions/             # Extend standard classes (v16+)
│   ├── [module]/
│   │   ├── doctype/
│   │   │   └── [doctype]/
│   │   │       ├── __init__.py
│   │   │       ├── [doctype].json   # Schema
│   │   │       ├── [doctype].py     # Controller
│   │   │       └── [doctype].js     # Client script
│   │   ├── report/
│   │   │   └── [report]/
│   │   │       ├── __init__.py
│   │   │       ├── [report].json
│   │   │       ├── [report].py
│   │   │       └── [report].js
│   │   └── page/
│   │       └── [page]/
│   │           ├── __init__.py
│   │           ├── [page].json
│   │           └── [page].js
│   ├── public/
│   │   ├── js/                 # Global JS for Desk/Web
│   │   ├── css/                # Global CSS
│   │   └── images/
│   └── www/                    # Portal pages
│       └── index.html
├── patches.txt                 # Data migration patches
├── templates/                  # Jinja templates (base templates, emails)
│   └── emails/
├── translations/               # i18n CSV files
├── config/                     # Bench config overrides
├── docs/
├── requirements.txt
└── setup.py
```

---

## 20. Bench CLI Commands

Always run bench commands from the frappe-bench root.

### App & Site Management
```bash
bench get-app [repo-link]                  # Clone and install an app
bench new-app [app-name]                   # Create a new app boilerplate
bench new-site [site-name]                 # Create a new site/tenant
bench --site [site] install-app [app]      # Install app on a site
bench use [site-name]                      # Set default site
bench drop-site [site-name]                # Delete a site (DANGER)
```

### Development & Operations
```bash
bench start                                  # Start dev server and workers
bench migrate                              # Sync DocType schema to DB (MANDATORY after changes)
bench export-fixtures                      # Export fixtures to JSON
bench restart                              # Restart web/worker processes
bench clear-cache                          # Clear Redis cache
bench execute [module.method]              # Run a Python method via CLI
bench console                              # Interactive Python shell with frappe env
bench mariadb                              # Direct SQL console for active site
bench --site [site] backup                 # Backup site
bench --site [site] restore [backup.sql]   # Restore site from SQL backup
```

### Build & Assets
```bash
bench build                                # Build assets for all apps
bench build --app myapp                    # Build for one app
bench watch                                # Watch mode for asset rebuilds
bench setup requirements --dev           # Install dev dependencies
```

### Test Commands
```bash
bench --site [site] run-tests
bench --site [site] run-tests --app myapp
bench --site [site] run-tests --doctype "Task"
bench --site [site] run-tests --module myapp.tests.test_task
bench --site [site] run-tests --module myapp.tests.test_task --test test_method
```

---

## 21. Performance Antipatterns

1. **N+1 Queries**
   *BAD*:
   ```python
   for task in tasks:
       user = frappe.db.get_value("User", task.owner, "full_name")
   ```
   *GOOD*:
   ```python
   users = {u.name: u.full_name for u in frappe.get_all("User", fields=["name", "full_name"])}
   for task in tasks:
       user = users.get(task.owner)
   ```

2. **`doc.save()` inside a loop**
   Avoid saving large volumes in a loop. Use `frappe.db.set_value` or bulk updates if hooks aren't required.

3. **Missing Indexes**
   Enable `search_index` on custom fields used in frequent filters.

4. **Uncached Settings**
   Use `frappe.get_cached_doc("System Settings")` instead of `frappe.get_doc` for settings that rarely change.

5. **Heavy calculations in `validate`**
   Keep `validate` lightweight. Offload heavy work to `before_save` or background jobs.

6. **Unbounded `get_all`**
   Always use `limit_page_length` for large datasets to avoid memory issues.

---

## 22. Asset Bundling (esbuild)

Frappe v15+ uses esbuild for bundling JS/CSS.

### Bundle Files
Create `.bundle.js` or `.bundle.css` files in `public/`:
```javascript
// myapp/public/js/my_bundle.bundle.js
import MyComponent from './MyComponent.vue';
import './my_styles.css';

window.MyComponent = MyComponent;
```

### Including Bundles
In `hooks.py`:
```python
app_include_js = ["my_bundle.bundle.js"]
app_include_css = ["my_bundle.bundle.css"]
```

### Vue in Desk
See the frappe-desk skill for embedding Vue SPAs inside Desk pages.

---

## 23. Naming & Naming Series

### Auto-Naming Options
In DocType JSON (`autoname` field):
- `field:[fieldname]` — use a field value as the name. The field must exist and will be set `unique=1`.
- `autoincrement` — uses the database's auto-increment feature (v15+). No naming series needed.
- `naming_series:` — use a Naming Series field (field called `naming_series` must exist).
- `prompt` — prompt user for a name on creation.
- `[series]` — series by prefix separated by a dot; e.g. `PRE.#####`, `TASK-.YYYY.-#####`.
- `format:...` — Jinja-like format string; e.g. `format:EXAMPLE-{MM}-{fieldname}-{#####}`.
- `hash` — generate a random hash.
- `expression` / `expression (old style)` — evaluated expression.
- `Random` — random alphanumeric string.
- `By script` — custom naming via controller `autoname()` method.

**Correspondence with `naming_rule`**:
| naming_rule | autoname value |
|-------------|----------------|
| Set by user | (empty) |
| Autoincrement | `autoincrement` |
| By fieldname | `field:[fieldname]` |
| By "Naming Series" field | `naming_series:` |
| Expression | `format:...` or prefix series |
| Random | `hash` or random |
| By script | (custom controller) |

### Naming Series Placeholders
- `YYYY`, `YY`, `MM`, `DD` — date parts
- `####`, `#####` — zero-padded incrementing number

### Custom Naming in Controller
```python
class Task(Document):
    def autoname(self):
        self.name = f"TASK-{frappe.generate_hash(self, 10)}"
```

---

## 24. Fixtures & Customization

### Fixtures
Fixtures sync database records to JSON files during `bench migrate`.

```python
# hooks.py
fixtures = [
    {"dt": "Custom Field", "filters": [["fieldtype", "=", "Data"]]},
    {"dt": "Property Setter"},
    {"dt": "Workspace", "filters": [["module", "=", "My App"]]},
    "Role",
    "Print Format",
    "Email Template",
    "Notification",
    "Server Script",
    "Client Script",
    "Workflow",
    "Workflow State",
    "Workflow Action"
]
```

Export fixtures:
```bash
bench export-fixtures
```

### Custom Fields
Create via Desk > Customize Form, or programmatically via `Custom Field` DocType.

### Property Setters
Override DocType properties (label, hidden, read_only, etc.) without modifying core code.

---

## 25. Multi-tenancy & Sites

Frappe supports multi-tenancy via "Sites". Each site has its own database.

### Site Structure
```
sites/
├── site1.local/
│   ├── site_config.json      # Site-specific config
│   ├── private/
│   │   └── files/
│   └── public/
│       └── files/
└── common_site_config.json   # Shared config across sites
```

### Common Site Config
```json
{
    "db_host": "localhost",
    "db_port": 3306,
    "redis_cache": "redis://localhost:13000",
    "redis_queue": "redis://localhost:11000",
    "redis_socketio": "redis://localhost:12000",
    "server_script_enabled": true,
    "ignore_csrf": 1,
    "developer_mode": 1
}
```

### Site Commands
```bash
bench use [site]
bench --site [site] migrate
bench --site [site] backup
bench --site [site] restore [sql-file]
bench --site [site] set-config [key] [value]
```

---

## 26. Communications, Comments & Timeline

### Comments
```python
doc.add_comment("Comment", text="This looks good.")
doc.add_comment("Edit", "Changed status from Open to Closed.")
doc.add_comment("Shared", f"{user} shared this document with everyone.")
```

### Communications (Emails)
```python
comm = frappe.get_doc({
    "doctype": "Communication",
    "communication_type": "Communication",
    "subject": "Hello",
    "content": "Body text",
    "sent_or_received": "Sent",
    "reference_doctype": "Task",
    "reference_name": "TASK-00001"
}).insert()
```

### Sending Email
```python
frappe.sendmail(
    recipients=["user@example.com"],
    subject="Task Updated",
    message="<p>The task status has changed.</p>",
    reference_doctype="Task",
    reference_name="TASK-00001"
)
```

### Timeline
The Form view timeline automatically shows:
- Comments
- Communications (emails)
- Version changes
- Workflow actions
- Assignment changes
- Shared events

### Mentions
Use `@username` in comments or descriptions to notify users.

---

## 27. Patches & Data Migrations

Frappe does **not** support reverse schema migrations. DocType fields are soft-deleted (columns remain in DB). For data changes, use **patches**.

### patches.txt
Create `patches.txt` in your app root. It supports two formats:

**Old format** (all patches run before schema sync):
```
app.patches.v1_0.rename_old_field
app.patches.v1_0.fix_status_values
execute:frappe.db.set_value("System Settings", None, "enable_scheduler", 1)
```

**INI format** (recommended, v14+):
```ini
[pre_model_sync]
app.patches.v1_0.remove_deprecated_field

[post_model_sync]
app.patches.v1_0.populate_new_field
execute:frappe.db.set_value("System Settings", None, "enable_scheduler", 1)
```

**Execution order**:
1. `before_migrate` hooks
2. `pre_model_sync` patches
3. Schema sync (`bench migrate` reloads all DocType JSONs)
4. `post_model_sync` patches
5. `after_migrate` hooks

### Writing a Patch
```python
# myapp/patches/v1_0/populate_new_field.py
import frappe

def execute():
    """Populate the new 'priority' field from legacy data."""
    frappe.db.sql("""
        UPDATE tabTask
        SET priority = CASE
            WHEN status = 'Urgent' THEN 'High'
            ELSE 'Medium'
        END
        WHERE priority IS NULL
    """)
```

### Special Syntax in patches.txt
- `execute:frappe.db.set_value(...)` — inline Python statement.
- `finally:app.patches.v1_0.cleanup` — runs at the very end of migration.
- Add a unique trailing comment to force re-run: `execute:... #2024-01-01`

---

## 28. Translations & i18n

Frappe uses the `_()` function in Python and `__()` in JavaScript for translations.

### Rules for Translatable Strings
1. **Literal strings only** — the argument to `_()` must be a literal string, not a variable.
   ```python
   # GOOD
   frappe.msgprint(_('Document submitted successfully'))

   # BAD — won't be picked up by the parser
   message = 'Document submitted successfully'
   frappe.msgprint(_(message))
   ```

2. **Use positional formatters** `{0}`:
   ```python
   # GOOD
   _('Welcome {0}, get started.').format(full_name)

   # BAD
   _('Welcome %s' % full_name)
   _('Welcome {0}'.format(full_name))  # formatted before _()
   ```

3. **Don't split or concatenate**:
   ```python
   # BAD
   _('You have ') + count + _(' subscribers')
   ```

4. **JavaScript**:
   ```javascript
   // GOOD
   __('Welcome {0}, get started.', [full_name]);

   // BAD
   __(`Welcome ${full_name}`);
   ```

### Translation Files
Translations live in your app's `translations/` folder as CSV files named by language code (`de.csv`, `fr.csv`).
Format: `source_text,translated_text`

---

## 29. frappe.utils Utilities

Daily-use utilities imported from `frappe.utils`.

### Date & Time
```python
from frappe.utils import now, today, nowdate, nowtime, getdate, get_datetime

now()        # '2024-06-16 12:30:00'
today()      # '2024-06-16'
getdate('2024-06-16')  # datetime.date object
```

### Type Conversion
```python
from frappe.utils import flt, cint, cstr

flt('1,234.56')   # 1234.56 (strips commas)
cint('42')        # 42
cint('abc')       # 0 (safe fallback)
cstr(123)         # '123'
```

### Validation
```python
from frappe.utils import validate_email_address, validate_url

validate_email_address('test@example.com')           # returns email
validate_email_address('bad', throw=True)            # throws InvalidEmailAddressError
```

### User Helpers
```python
from frappe.utils import get_fullname, get_email_address

get_fullname()               # full name of current user
get_fullname('user@x.com')   # full name of specific user
get_email_address()          # email of current user
```

### Date Arithmetic
```python
from frappe.utils import add_days, add_months, date_diff, time_diff

add_days('2024-06-16', 5)     # '2024-06-21'
add_months('2024-06-16', 2)   # '2024-08-16'
date_diff('2024-06-20', '2024-06-16')  # 4
```

---

## 30. Logging & Error Handling

### Programmatic Logging
```python
# Log an error (creates Error Log document)
frappe.log_error(message="Sync failed", title="External API Error")

# Logger
logger = frappe.logger("myapp")
logger.info("Task started")
logger.error("Task failed")
```

### Site Logs
From bench root:
```
./sites/{site}/logs/
├── frappe.log          # Application errors
├── frappe.web.log      # HTTP request logs (enable via enable_frappe_logger)
├── scheduler.log       # Scheduler events
└── error-snapshots/    # JSON error snapshots for HTTP 500+
```

### Bench Logs
```
./logs/
├── bench.log
├── scheduler.log
└── worker.log
```

### Error Snapshots
When a server error (HTTP 500+) occurs, Frappe writes a JSON snapshot to `./sites/{site}/error-snapshots/{timestamp-id}.json` for debugging.

---

## 31. Request Lifecycle & Custom Page Renderers

### Lifecycle Flow
1. **Request pre-processing** — rate limiter, recorder init.
2. **Path Resolver** — checks `website_redirects`, then `website_route_rules`.
3. **Renderer Selection** — iterates page renderers until `can_render(path)` returns True.

### Built-in Page Renderers
- `StaticPage` — serves files from `www/` or `public/`.
- `TemplatePage` — renders Jinja templates from `www/`.
- `WebformPage` — handles Web Forms.
- `DocumentPage` — renders documents with `has_web_view` enabled.
- `ListPage` — renders list views for web-enabled DocTypes.
- `PrintPage` — renders print formats.
- `NotFoundPage` — 404 handler.
- `NotPermittedPage` — 403 handler.

### Custom Page Renderer
Create a class inheriting from `frappe.website.page_renderers.base_template_page.BaseTemplatePage` or `TemplatePage`, implement `can_render(path)` and `render()`, then register via the `page_renderer` hook in `hooks.py`.

---

## 32. Reports (Query, Script, Builder)

Frappe provides three built-in report types. Always use **Developer Mode** when creating standard (code-backed) reports.

### Report Builder
No-code drag-and-drop tool. Create via Desk > Reports > Report Builder. Saved as a `Report` document with `Report Type = Report Builder`. No files are created on disk.

### Query Report
For read-only reports driven by a single SQL query.

**Creating:**
1. Go to Desk > Reports > New Report.
2. Set `Report Type = Query Report`.
3. Set `Is Standard = Yes` (if shipping in an app) — creates `[report_name].json` and `[report_name].js` in the module's report folder.
4. Enter your SQL in the Query field.

**Column Format**: Use the special string format `[Label]:[Fieldtype]/[Options]:[Width]`:
```sql
SELECT
    `tabSales Invoice`.name AS "Sales Invoice:Link/Sales Invoice:200",
    `tabSales Invoice`.creation AS "Date:Date:120",
    `tabSales Invoice`.customer AS "Customer:Link/Customer:150",
    `tabSales Invoice`.grand_total AS "Grand Total:Currency:120"
FROM `tabSales Invoice`
WHERE `tabSales Invoice`.docstatus = 1
    AND `tabSales Invoice`.company = %(company)s
```

**Filters** (via JavaScript file in report folder):
```javascript
// myapp/myapp/report/my_query_report/my_query_report.js
frappe.query_reports['My Query Report'] = {
    filters: [
        {
            fieldname: 'company',
            label: __('Company'),
            fieldtype: 'Link',
            options: 'Company',
            default: frappe.defaults.get_user_default('company'),
            reqd: 1
        },
        {
            fieldname: 'from_date',
            label: __('From Date'),
            fieldtype: 'Date',
            default: frappe.datetime.add_months(frappe.datetime.get_today(), -1)
        }
    ]
};
```
Reference filters in SQL using `%(filter_fieldname)s`.

### Script Report
For complex reports with Python logic. Requires `Developer Mode`. Created in the module's `report/` folder.

**Folder structure:**
```
myapp/myapp/report/my_script_report/
├── __init__.py
├── my_script_report.json
├── my_script_report.py
└── my_script_report.js
```

**Python controller (`execute` function is mandatory):**
```python
# my_script_report.py
import frappe
from frappe import _

def execute(filters=None):
    columns = get_columns()
    data = get_data(filters)
    return columns, data

def get_columns():
    return [
        {
            'fieldname': 'account',
            'label': _('Account'),
            'fieldtype': 'Link',
            'options': 'Account',
            'width': 200
        },
        {
            'fieldname': 'currency',
            'label': _('Currency'),
            'fieldtype': 'Link',
            'options': 'Currency',
            'width': 100
        },
        {
            'fieldname': 'balance',
            'label': _('Balance'),
            'fieldtype': 'Currency',
            'options': 'currency',    # fieldname of the currency column
            'width': 150
        }
    ]

def get_data(filters):
    return frappe.db.sql("""
        SELECT name, account_currency, balance
        FROM tabAccount
        WHERE company = %(company)s
        ORDER BY name
    """, filters, as_dict=True)
```

**Summary rows (chart data):**
```python
def execute(filters=None):
    columns = get_columns()
    data = get_data(filters)
    # Optional: add chart config
    chart = get_chart_data(data)
    # Optional: add report summary (key metrics)
    report_summary = [
        {
            'value': 42000,
            'indicator': 'Green',
            'label': _('Total Profit This Year'),
            'datatype': 'Currency',
            'currency': 'INR'
        }
    ]
    return columns, data, None, chart, report_summary
```

**JavaScript filter with `depends_on` (v13+):**
```javascript
frappe.query_reports['My Script Report'] = {
    filters: [
        {
            fieldname: 'company',
            label: __('Company'),
            fieldtype: 'Link',
            options: 'Company',
            reqd: 1
        },
        {
            fieldname: 'periodicity',
            label: __('Periodicity'),
            fieldtype: 'Select',
            options: ['Monthly', 'Quarterly', 'Half-Yearly', 'Yearly'],
            default: 'Yearly',
            // Only show if specific company is selected:
            depends_on: 'eval:doc.company=="My Company"'
        }
    ]
};
```

**Running a report programmatically:**
```python
from frappe.desk.query_report import run
result = run('My Script Report', filters={'company': 'My Company'})
# result has keys: result, columns, chart, report_summary
```

---

## 33. Notifications & Email Alerts

Managed via **Desk > Settings > Notification**. No code required for basic alerts.

### Notification Triggers
| Event | Description |
|-------|-------------|
| `New` | Document is newly created |
| `Save` | Document is saved (draft) |
| `Submit` | Document is submitted |
| `Cancel` | Document is cancelled |
| `Days Before` | N days before a Date field |
| `Days After` | N days after a Date field |
| `Value Change` | A specific field value changes |
| `Method` | Triggered by a lifecycle method e.g. `before_insert` |

### Notification Configuration
- **Document Type**: Target DocType.
- **Event**: Trigger event.
- **Condition**: Python expression (e.g. `doc.status == "Open"`) — evaluated before sending.
- **Recipients**: Comma-separated emails, or a role (all users with role receive it), or a field containing an email.
- **Subject** and **Message**: Jinja2 templates with access to `doc`, `frappe.utils`, etc.

### Jinja in Notification Body
```html
<p>Dear {{ doc.contact_display or doc.lead_name }},</p>
<p>Your booking <strong>{{ doc.name }}</strong> has been confirmed.</p>
<p>Event: {{ doc.event_name }}<br>
Date: {{ frappe.format(doc.event_date, 'Date') }}<br>
Venue: {{ doc.venue }}</p>
<p>Total Amount: {{ frappe.format(doc.total_amount, 'Currency') }}</p>
```

### Email Templates
Reusable Jinja email bodies. Create via **Settings > Email Template**. Reference in Notification > Message by selecting the template.

### Sending Email Programmatically
```python
# Simple email
frappe.sendmail(
    recipients=['user@example.com', 'manager@example.com'],
    subject='Payment Due',
    message='<p>Invoice overdue.</p>',
    reference_doctype='Sales Invoice',
    reference_name='SINV-00001'
)

# Using an email template
template = frappe.get_doc('Email Template', 'Invoice Reminder')
frappe.sendmail(
    recipients=['user@example.com'],
    subject=frappe.render_template(template.subject, {'doc': doc}),
    message=frappe.render_template(template.response, {'doc': doc}),
)

# Delayed/queued email (runs in background)
frappe.sendmail(
    recipients=['user@example.com'],
    subject='Report Ready',
    message='Your report is attached.',
    attachments=[{'fname': 'report.pdf', 'fcontent': pdf_bytes}],
    now=False  # queue for background delivery
)
```

### Notifications for Failed Background Jobs
Enable via **System Settings > Send Email for Failed Scheduled Jobs**. Configure recipient email there.

---

## 34. Workflows

Workflows define a document's lifecycle as a state machine (e.g., Draft → Pending Approval → Approved → Rejected).

### Setup
Go to **Settings > Workflow**. Set:
- **Document Type**: Target DocType.
- **Workflow Name**: e.g., `Leave Application Approval`.
- **Is Active**: Enable the workflow.
- **Send Email Alert**: Optionally notify on transition.
- **Workflow State Field**: Fieldname that stores the current state (default: `workflow_state`).

### States
Define states in the `Workflow States` table:

| State | Doc Status | Color | Update Field |
|-------|-----------|-------|---|
| Draft | 0 (Saved) | grey | — |
| Pending Approval | 0 (Saved) | orange | — |
| Approved | 1 (Submitted) | green | — |
| Rejected | 2 (Cancelled) | red | — |

### Transitions
Define allowed transitions:

| State | Action | Next State | Allowed Role |
|-------|--------|------------|--------------|
| Draft | Submit for Approval | Pending Approval | Employee |
| Pending Approval | Approve | Approved | HR Manager |
| Pending Approval | Reject | Rejected | HR Manager |

### Programmatic Workflow Actions
```python
from frappe.model.workflow import apply_workflow

# Apply a transition action
apply_workflow(doc, 'Approve')  # Applies the 'Approve' action on the doc

# Get current workflow state
current_state = doc.workflow_state

# Get allowed actions for current user
from frappe.model.workflow import get_transitions
transitions = get_transitions(doc)  # List of allowed transition dicts
```

### Trigger Notifications on Workflow State Change
Create a Notification with:
- **Event**: `Value Change`
- **Value Changed**: `workflow_state` field
- **Condition**: `doc.workflow_state == "Approved"`

---

## 35. Virtual DocTypes (Full Implementation)

Virtual DocTypes have no table in the database. Data comes from any custom source (external API, files, secondary DB). All `/api/resource` endpoints work with them.

> **Added in Version 13**

### Setup
Check **Virtual** checkbox when creating the DocType in Desk > DocType.

### Required Controller Methods
Your controller **must** implement these methods:

```python
import os
import json
import frappe
from frappe.model.document import Document

class ExternalContact(Document):
    """
    Virtual DocType backed by an external JSON file.
    Replace file I/O with your actual data source
    (REST API calls, secondary DB, etc.)
    """

    DATA_FILE = '/path/to/contacts.json'

    # -------------------------
    # Class-level data helpers
    # -------------------------
    @staticmethod
    def get_current_data() -> dict:
        if not os.path.exists(ExternalContact.DATA_FILE):
            return {}
        with open(ExternalContact.DATA_FILE) as f:
            return json.load(f)

    @staticmethod
    def update_data(data: dict) -> None:
        with open(ExternalContact.DATA_FILE, 'w+') as f:
            json.dump(data, f)

    # -------------------------
    # CRUD operations (required)
    # -------------------------
    def db_insert(self, *args, **kwargs):
        """Called on doc.insert()"""
        d = self.get_valid_dict(convert_dates_to_str=True)
        data = self.get_current_data()
        data[d['name']] = d
        self.update_data(data)

    def load_from_db(self):
        """Called on frappe.get_doc(doctype, name)"""
        data = self.get_current_data()
        d = data.get(self.name)
        if not d:
            frappe.throw(f'{self.doctype} {self.name} not found')
        super(Document, self).__init__(d)

    def db_update(self, *args, **kwargs):
        """Called on doc.save()"""
        # For simple stores, insert and update can be the same
        self.db_insert(*args, **kwargs)

    def delete(self):
        """Called on frappe.delete_doc()"""
        data = self.get_current_data()
        data.pop(self.name, None)
        self.update_data(data)

    # -------------------------
    # List/count (required for API)
    # -------------------------
    @staticmethod
    def get_list(args):
        """
        Called by frappe.get_list() / /api/resource GET.
        args dict has: filters, fields, order_by, limit_start, limit_page_length
        """
        data = ExternalContact.get_current_data()
        return [frappe._dict(doc) for doc in data.values()]

    @staticmethod
    def get_count(args):
        """Called by frappe.db.count()"""
        data = ExternalContact.get_current_data()
        return len(data)

    @staticmethod
    def get_stats(args):
        """Optional stats for list sidebar"""
        return {}
```

### Important Notes
- `frappe.db.*` calls do NOT work against a virtual doctype's data store.
- `frappe.get_all()` and `frappe.get_list()` call `get_list()` static method.
- Implement filtering/sorting logic inside `get_list()` yourself.
- The virtual DocType still shows in Desk forms, List View, and responds to REST API calls.

---

## 36. Web Forms

Web Forms are DocType-backed forms published on the portal for external users.

### Creating
Desk > Web Form > New Web Form:
- **DocType**: Which DocType's data to collect.
- **Route**: URL path (e.g. `/event-registration`).
- **Login Required**: Require users to log in.
- **Allow Edit**: Let submitters edit their records.
- **Allow Delete**: Let submitters delete their records.
- **Max Attachments**: Limit file uploads.

### Adding Fields
Select which DocType fields appear in the web form. Supports conditional display via `Depends On`.

### Web Form Customization
```python
# myapp/www/event-registration.py (context provider, optional)
import frappe

def get_context(context):
    context.no_breadcrumbs = True
    context.show_sidebar = False
```

**Web form JS hooks** (`web_form_include_js` in `hooks.py`):
```python
web_form_include_js = {
    'Event Registration': 'public/js/event_registration_web_form.js'
}
```
```javascript
// public/js/event_registration_web_form.js
frappe.web_form.after_load = function() {
    // Access form controls
    frappe.web_form.set_value('status', 'Pending');
};

frappe.web_form.validate = function() {
    // Return false to prevent submit
    let data = frappe.web_form.get_values();
    if (!data.email) {
        frappe.throw('Email is required');
        return false;
    }
};

frappe.web_form.on_success = function() {
    frappe.msgprint('Registration complete!');
};
```

### Payments in Web Forms
Web Forms support Stripe and Razorpay payment gateways. Enable **Accept Payment** in the Web Form document and configure via **Payment Gateway Account**.

---

## 37. frappe.call & Client-Server Communication

### Basic `frappe.call`
```javascript
// Promise-based
frappe.call({
    method: 'myapp.api.get_event_slots',
    args: {
        event_date: frm.doc.event_date,
        venue: frm.doc.venue
    },
    freeze: true,           // Show loading overlay
    freeze_message: __('Fetching slots...'),
    callback(r) {
        if (r.message) {
            // r.message is the return value of the Python function
            console.log(r.message);
        }
    },
    error(r) {
        frappe.msgprint(r.exc || 'Something went wrong');
    }
});

// async/await style
const r = await frappe.call('myapp.api.get_event_slots', {
    event_date: '2024-12-25'
});
console.log(r.message);
```

### Calling Document Methods
```javascript
// Call a whitelisted method on a document instance
frappe.call({
    doc: frm.doc,
    method: 'send_confirmation_email',
    args: { recipient: 'user@example.com' },
    callback(r) { frm.reload_doc(); }
});
```

### Response Format
All `frappe.call` responses follow this structure:
```json
{
  "message": "<return value of python function>",
  "exc": "<Python traceback if error>",
  "exc_type": "<Exception class name if error>"
}
```

### Setting Custom Response
```python
@frappe.whitelist()
def my_api():
    # Standard: return the value directly
    return {'status': 'ok', 'count': 42}

    # Or set frappe.response directly for extra control
    frappe.response['http_status_code'] = 201
    frappe.response['message'] = 'Created'
```

### `frappe.db` in Client Scripts
```javascript
// Get a single value
frappe.db.get_value('Customer', frm.doc.customer, 'credit_limit')
    .then(r => {
        frm.set_value('credit_limit', r.message.credit_limit);
    });

// Get list (respects permissions)
frappe.db.get_list('Item', {
    filters: { item_group: 'Products' },
    fields: ['name', 'item_name', 'standard_rate'],
    order_by: 'item_name asc',
    limit: 20
}).then(items => {
    console.log(items);
});

// Count
frappe.db.count('Task', { status: 'Open' }).then(count => {
    console.log(count);
});

// Set value (fires hooks)
frappe.db.set_value('Task', 'TASK-001', 'status', 'Closed')
    .then(r => frm.reload_doc());

// Insert new document
frappe.db.insert({ doctype: 'Task', subject: 'New Task' })
    .then(doc => console.log(doc.name));
```

---

## 38. frappe.qb Advanced — `get_query`

`frappe.qb.get_query` is a higher-level abstraction that supports filters, fields, and orderby in a dict format similar to `frappe.get_all`, but returns a Query Builder object for further customization.

```python
from frappe.query_builder.utils import get_query

# Returns a pypika Query object
query = frappe.qb.get_query(
    'Sales Invoice',
    filters={'docstatus': 1, 'status': 'Paid'},
    fields=['name', 'grand_total', 'customer'],
    order_by='grand_total desc',
    limit=10
)
results = query.run(as_dict=True)
```

### Multi-table Query Builder
```python
SalesInvoice = frappe.qb.DocType('Sales Invoice')
SalesInvoiceItem = frappe.qb.DocType('Sales Invoice Item')

query = (
    frappe.qb.from_(SalesInvoice)
    .inner_join(SalesInvoiceItem)
    .on(SalesInvoiceItem.parent == SalesInvoice.name)
    .select(
        SalesInvoice.name,
        SalesInvoice.customer,
        SalesInvoiceItem.item_code,
        SalesInvoiceItem.qty,
        SalesInvoiceItem.rate
    )
    .where(SalesInvoice.docstatus == 1)
    .where(SalesInvoice.posting_date >= '2024-01-01')
    .orderby(SalesInvoice.posting_date, order=frappe.qb.desc)
    .limit(100)
)
results = query.run(as_dict=True)
```

### Aggregate Functions
```python
from frappe.query_builder.functions import Sum, Count, Avg, Max, Min

Task = frappe.qb.DocType('Task')
result = (
    frappe.qb.from_(Task)
    .select(
        Task.status,
        Count('*').as_('count'),
        Avg(Task.expected_time).as_('avg_hours')
    )
    .where(Task.docstatus < 2)
    .groupby(Task.status)
).run(as_dict=True)
```

---

## 39. Gotchas & Common Mistakes

1. **`frappe.db.set_value` vs `doc.save()`**
   - `db_set` / `frappe.db.set_value` bypass controller hooks. Use only when you intentionally want to skip validation.
   - Always prefer `doc.save()` for business logic integrity.

2. **`frappe.get_all` vs `frappe.get_list`**
   - `get_all` ignores user permissions and returns all matching records.
   - `get_list` respects user permissions (User Permissions + Role Permissions).
   - In whitelisted APIs exposed to end-users, **use `get_list`**.

3. **Transaction Isolation — `db.commit()` inside hooks**
   - Never call `frappe.db.commit()` inside a document controller hook. Frappe manages transactions automatically. Premature commits can cause partial data.

4. **`bench migrate` is mandatory**
   - Any change to a DocType JSON (field added/removed, property changed) requires `bench migrate` to sync the DB schema.
   - Skipping `bench migrate` causes schema mismatch errors that are hard to debug.

5. **Child Table vs `Table MultiSelect`**
   - `Table` fieldtype creates a child doctype with its own rows — use for complex structured data.
   - `Table MultiSelect` is a lightweight multi-select linking to an existing DocType — no separate data entry.

6. **`doc.db_set()` does not update `modified`**
   - By default, `doc.db_set('field', value)` DOES update `modified`. Pass `update_modified=False` to suppress.

7. **`is_virtual` DocType quirks**
   - Virtual DocTypes cannot use `frappe.db.*` calls against their own data.
   - `frappe.get_all()` will call your `get_list()` static method, NOT query the database.
   - Permissions still apply — implement them via `has_permission` hook if needed.

8. **`frappe.whitelist()` — never trust client input**
   - Always validate and sanitize args received in whitelisted methods.
   - Use `frappe.only_for(role)` to restrict access beyond the whitelist.

9. **Naming Series gaps**
   - Deleted documents leave gaps in naming series counters. This is by design; do not try to fill gaps.

10. **`allow_on_submit` is dangerous**
    - Avoid. Use amendment workflows instead. `allow_on_submit` fields can be changed without creating a proper audit trail.

11. **Scheduler job failures**
    - If a scheduled job raises an exception, Frappe logs it to `Error Log` and continues.
    - Always wrap risky code in try/except and use `frappe.log_error()`.

12. **`frappe.flags` is request-scoped**
    - `frappe.flags.my_flag = True` resets at the end of each request. Use for request-level state only.

13. **`bench build` is required after JS/CSS changes**
    - Changes to JS/CSS in `public/` are only picked up after `bench build` (or `bench watch` in dev mode).

14. **`frappe.db.sql` with format strings — SQL injection risk**
    - **BAD**: `frappe.db.sql(f"SELECT * FROM tabTask WHERE name = '{name}'")`
    - **GOOD**: `frappe.db.sql("SELECT * FROM tabTask WHERE name = %s", (name,))`
    - Always use parameterized queries.

15. **Auto-commit after `on_submit`**
    - Frappe auto-commits after `on_submit`. Any DB changes you make in `on_submit` are committed automatically.

---

> **End of Skill**. Always refer to official docs at https://docs.frappe.io/framework for the latest updates.
