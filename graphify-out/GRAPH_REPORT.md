# Graph Report - toto  (2026-12-09)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 1645 nodes · 4580 edges · 94 communities (67 shown, 27 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 34 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `9692075c`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- api.py
- orders.py
- customer.js
- settings.py
- customers.py
- util.js
- tx
- staff.py
- read
- oauth.py
- current
- use
- ._handle
- now
- super_admin.py
- waiting.py
- auth.py
- os
- qrdesign.py
- events.py
- notifier.py
- qrs.py
- TursoConnection
- store.py
- tables.py
- stand.py
- turso_check.py
- qr.py
- smoke_test.py
- menu.js
- json
- admin.js
- settings.js
- reservations.py
- today
- online.js
- AuthError
- __init__.py
- qr.js
- staff.js
- community.py
- wait.js
- inventory.js
- super-admin.js
- portal.py
- nav.js
- Client
- reservations.js
- TursoCursor
- customers.js
- landing.js
- _session_data
- reviews.py
- TursoRow
- server.py
- revenue.js
- wait-admin.js
- PDF
- service.py
- board.js
- signup.js
- reviews.js
- tables.js
- fetch_photos.py
- has_perm
- login.js
- renderChips
- api_revenue
- community.js
- Client
- vercel.json
- handler
- pricing.js
- print.js
- api_health
- api_member_coupons
- api_member_lookup
- api_notifications_send
- api_notifications_test
- api_oauth_providers
- api_order_receipt
- api_review_for_order
- api_store_summary
- api_voice_menu
- api_voice_parse
- api_wait_notified
- api_wait_start
- run_checks.sh

## God Nodes (most connected - your core abstractions)
1. `route()` - 197 edges
2. `json_response()` - 183 edges
3. `current()` - 155 edges
4. `read()` - 114 edges
5. `now()` - 103 edges
6. `tx()` - 100 edges
7. `bump()` - 82 edges
8. `today()` - 37 edges
9. `get()` - 33 edges
10. `use` - 32 edges

## Surprising Connections (you probably didn't know these)
- `handler` --uses--> `Handler`  [INFERRED]
  api/index.py → server.py
- `main()` --indirect_call--> `tables()`  [INFERRED]
  tools/migration_check.py → app/kitchen.py
- `main()` --indirect_call--> `config()`  [INFERRED]
  tools/migration_check.py → app/waiting.py
- `main()` --calls--> `account_scope`  [EXTRACTED]
  tools/migration_check.py → app/stores.py
- `main()` --calls--> `list_orders()`  [EXTRACTED]
  tools/migration_check.py → app/orders.py

## Import Cycles
- 2-file cycle: `app/auth.py -> app/super_admin.py -> app/auth.py`
- 2-file cycle: `app/catalog.py -> app/stores.py -> app/catalog.py`
- 2-file cycle: `app/groups.py -> app/stores.py -> app/groups.py`
- 2-file cycle: `app/orders.py -> app/waiting.py -> app/orders.py`
- 2-file cycle: `app/settings.py -> app/stores.py -> app/settings.py`
- 2-file cycle: `app/staff.py -> app/stores.py -> app/staff.py`
- 2-file cycle: `app/stats.py -> app/stores.py -> app/stats.py`
- 2-file cycle: `app/stores.py -> app/tables.py -> app/stores.py`
- 3-file cycle: `app/qrs.py -> app/stores.py -> app/tables.py -> app/qrs.py`
- 3-file cycle: `app/catalog.py -> app/stores.py -> app/groups.py -> app/catalog.py`
- 3-file cycle: `app/groups.py -> app/tables.py -> app/stores.py -> app/groups.py`
- 3-file cycle: `app/groups.py -> app/settings.py -> app/stores.py -> app/groups.py`
- 3-file cycle: `app/groups.py -> app/staff.py -> app/stores.py -> app/groups.py`
- 3-file cycle: `app/groups.py -> app/stats.py -> app/stores.py -> app/groups.py`
- 3-file cycle: `app/auth.py -> app/stores.py -> app/staff.py -> app/auth.py`
- 3-file cycle: `app/staff.py -> app/tables.py -> app/stores.py -> app/staff.py`
- 3-file cycle: `app/settings.py -> app/stores.py -> app/staff.py -> app/settings.py`
- 4-file cycle: `app/qrs.py -> app/settings.py -> app/stores.py -> app/tables.py -> app/qrs.py`
- 4-file cycle: `app/groups.py -> app/tables.py -> app/qrs.py -> app/stores.py -> app/groups.py`
- 4-file cycle: `app/auth.py -> app/stores.py -> app/groups.py -> app/staff.py -> app/auth.py`

## Communities (94 total, 27 thin omitted)

### Community 0 - "api.py"
Cohesion: 0.04
Nodes (142): api_account_password(), api_account_sessions(), api_account_update(), api_attendance_manual(), api_backup_create(), api_backup_download(), api_backup_list(), api_backup_restore() (+134 more)

### Community 1 - "orders.py"
Cohesion: 0.06
Nodes (40): api_kitchen(), api_payments(), api_state(), restore_coupon(), counts(), _elapsed(), queue(), serving() (+32 more)

### Community 2 - "customer.js"
Cohesion: 0.07
Nodes (63): apiTimeout(), applyA11y(), callStaff(), cancelOrder(), cardHTML(), cartCount(), cartTotal(), changeQty() (+55 more)

### Community 3 - "settings.py"
Cohesion: 0.07
Nodes (42): _menu_payload(), _setup(), counts(), grade_criteria_text(), create(), channel(), _clean_channel(), _clean_community() (+34 more)

### Community 4 - "customers.py"
Cohesion: 0.09
Nodes (32): api_customers_csv(), _add_event(), _agg(), balance(), birthday_label(), birthday_of(), birthday_parts(), by_phone() (+24 more)

### Community 5 - "util.js"
Cohesion: 0.08
Nodes (27): act(), card(), load(), render(), renderCalls(), renderGrouped(), renderServing(), speakOrder() (+19 more)

### Community 6 - "tx"
Cohesion: 0.08
Nodes (27): api_public_visit(), delete(), delete(), delete_ingredient(), cancel_reserved(), cancel_reserved_conn(), set_receipt_issued(), start_reserved() (+19 more)

### Community 7 - "staff.py"
Cohesion: 0.12
Nodes (28): _admin_count(), _att_row(), attendance_list(), _check_date(), _clean_password(), clock_state(), create(), get() (+20 more)

### Community 8 - "read"
Cohesion: 0.10
Nodes (21): list_groups(), owned(), read(), account(), all_staff(), _clean_sid(), comparison(), copy_menu() (+13 more)

### Community 9 - "oauth.py"
Cohesion: 0.12
Nodes (25): api_oauth_callback(), api_oauth_start(), _redirect(), authorize_url(), check_state(), clear_state_cookie(), configured(), credentials() (+17 more)

### Community 10 - "current"
Cohesion: 0.13
Nodes (28): _allergens(), categories(), _clean(), create_category(), create_item(), customer_bundle(), customer_menu(), delete_category() (+20 more)

### Community 11 - "use"
Cohesion: 0.07
Nodes (25): api_call_create(), api_calls_public(), api_menu(), api_order_cancel_customer(), api_order_transfer(), api_payment_methods(), api_print_stand_png(), api_qr_png() (+17 more)

### Community 12 - "._handle"
Cohesion: 0.11
Nodes (11): token_from_cookie(), guest_only(), NotFound, page_file(), read_file(), required_perms(), required_roles(), resolve() (+3 more)

### Community 13 - "now"
Cohesion: 0.13
Nodes (23): api_inventory(), adjust(), consume_conn(), create_ingredient(), _fmt(), get_ingredient(), list_ingredients(), _log() (+15 more)

### Community 14 - "super_admin.py"
Cohesion: 0.10
Nodes (18): is_super_admin_email(), operator_super_admin_emails(), super_admin_emails(), claim_allowed(), ensure_flag(), entities(), _granted(), _log_row() (+10 more)

### Community 15 - "waiting.py"
Cohesion: 0.14
Nodes (23): _active_for_phone(), admin_list(), board(), by_phone(), by_token(), call(), cleanup(), close() (+15 more)

### Community 16 - "auth.py"
Cohesion: 0.12
Nodes (18): attempts_left(), change_password(), _check_lock(), _clear_fail(), _device(), hash_password(), LockedError, login() (+10 more)

### Community 17 - "os"
Cohesion: 0.13
Nodes (13): backup_dir(), create(), daily(), export_bytes(), _guard(), list_backups(), prune(), restore() (+5 more)

### Community 18 - "qrdesign.py"
Cohesion: 0.13
Nodes (20): _badge_center(), caption_text(), contrast(), _draw_initial(), _esc(), _finder_boxes(), _font(), _hex() (+12 more)

### Community 19 - "events.py"
Cohesion: 0.11
Nodes (19): add_points(), visit_info(), conf(), _coupon_template(), coupons(), create_coupon(), customer_coupons(), events_view() (+11 more)

### Community 20 - "notifier.py"
Cohesion: 0.12
Nodes (15): BrowserChannel, Channel, channels(), _channels_on(), history(), _log(), _mask(), _night() (+7 more)

### Community 21 - "qrs.py"
Cohesion: 0.13
Nodes (14): api_qr_config(), verify(), _chunk(), design_options(), _layout(), nfc_table_url(), online_order_url(), png() (+6 more)

### Community 22 - "TursoConnection"
Cohesion: 0.14
Nodes (7): _apply_result(), _exec_request(), _split_sql(), _turso_call(), TursoConnection, TursoError, _TursoStmt

### Community 23 - "store.py"
Cohesion: 0.12
Nodes (13): backend(), _ensure_stores(), _ensure_zones(), init(), _migrate(), _migrate_accounts(), seed(), seed_board() (+5 more)

### Community 24 - "tables.py"
Cohesion: 0.15
Nodes (17): active_tables(), bulk_create(), by_code(), _check_label(), create(), create_zone(), ensure_count(), get() (+9 more)

### Community 25 - "stand.py"
Cohesion: 0.19
Nodes (15): build_pdf(), _font(), _jpeg_pixels(), _light(), _mix(), normalize_size(), _pil(), poster_image() (+7 more)

### Community 26 - "turso_check.py"
Cohesion: 0.13
Nodes (8): _decode_value(), _encode_value(), check(), dec(), enc(), FakeTurso, Handler, main()

### Community 27 - "qr.py"
Cohesion: 0.15
Nodes (9): capacity_bytes(), encode(), _format_bits(), _gf_mul(), _make_codewords(), _Matrix, _rs_divisor(), _rs_remainder() (+1 more)

### Community 28 - "smoke_test.py"
Cohesion: 0.11
Nodes (3): login(), main(), run()

### Community 29 - "menu.js"
Cohesion: 0.20
Nodes (16): closeAll(), collectOpts(), delItem(), load(), moveItem(), openItem(), openSheet(), render() (+8 more)

### Community 30 - "json"
Cohesion: 0.20
Nodes (11): apply_settings(), assign(), _clean_kind(), copy_menu(), create(), delete(), get(), _row() (+3 more)

### Community 31 - "admin.js"
Cohesion: 0.24
Nodes (18): filtered(), load(), onAction(), openDetail(), orderHTML(), printReceipt(), receiptHTML(), render() (+10 more)

### Community 32 - "settings.js"
Cohesion: 0.19
Nodes (16): fill(), fillCommunity(), fillEvents(), fillGrades(), fillNotify(), fillOps(), fillPayments(), fillSessions() (+8 more)

### Community 33 - "reservations.py"
Cohesion: 0.22
Nodes (13): api_reservations(), by_token(), calendar(), _check_date(), _check_time(), create(), get(), list_reservations() (+5 more)

### Community 34 - "today"
Cohesion: 0.22
Nodes (11): summary(), _bounds(), dashboard(), _is_paid(), period(), resolve_period(), revenue_csv(), _rows() (+3 more)

### Community 35 - "online.js"
Cohesion: 0.24
Nodes (17): add(), apiTimeout(), applyStore(), bindTabs(), boot(), cartTotal(), closeSheet(), loadMenu() (+9 more)

### Community 36 - "AuthError"
Cohesion: 0.15
Nodes (8): AuthError, ForbiddenError, require(), require_perm(), switch_store(), account_scope, is_super(), require()

### Community 37 - "__init__.py"
Cohesion: 0.16
Nodes (8): estimate(), for_customer(), _items_map(), pairs(), reorder(), _start_day(), summary(), _via()

### Community 38 - "qr.js"
Cohesion: 0.26
Nodes (15): designPayload(), fillDesign(), fillStand(), init(), loadScans(), previewDesign(), refresh(), renderNfc() (+7 more)

### Community 39 - "staff.js"
Cohesion: 0.21
Nodes (13): load(), loadAttendance(), loadSchedule(), openAttendance(), openSched(), openSheet(), openStaff(), payText() (+5 more)

### Community 40 - "community.py"
Cohesion: 0.26
Nodes (11): create(), get(), _kind(), list_posts(), public(), _row(), _store_names(), summary() (+3 more)

### Community 41 - "wait.js"
Cohesion: 0.28
Nodes (15): boot(), fetchTicket(), initNotify(), loadSeen(), maybeNotify(), notify(), refresh(), requestNotify() (+7 more)

### Community 42 - "inventory.js"
Cohesion: 0.27
Nodes (13): bindRecipeRows(), load(), openIngredient(), openMove(), openSheet(), recipeRow(), renderIngredients(), renderLogs() (+5 more)

### Community 43 - "super-admin.js"
Cohesion: 0.29
Nodes (13): badgeFor(), entityRow(), init(), loadEntities(), loadKpi(), loadOrders(), loadPosts(), miniCard() (+5 more)

### Community 44 - "portal.py"
Cohesion: 0.27
Nodes (11): add_comment(), create_inquiry(), create_post(), get_post(), list_inquiries(), list_posts(), _post_row(), public_stores() (+3 more)

### Community 45 - "nav.js"
Cohesion: 0.32
Nodes (11): bindClock(), bindStoreSwitch(), can(), clockButtonHTML(), me(), NAV_ITEMS, renderNav(), renderNavRefresh() (+3 more)

### Community 46 - "Client"
Cohesion: 0.22
Nodes (3): Client, NoRedirect, raw_redirect()

### Community 47 - "reservations.js"
Cohesion: 0.35
Nodes (8): fillTableOptions(), load(), renderCalendar(), renderDay(), renderStats(), renderUpcoming(), rowsForDay(), setStatus()

### Community 49 - "customers.js"
Cohesion: 0.38
Nodes (8): cardHTML(), gradeBadge(), load(), openCust(), openSheet(), render(), rowHTML(), updateSendBar()

### Community 50 - "landing.js"
Cohesion: 0.38
Nodes (9): boardNext(), boardSetRunning(), boardStart(), boardStop(), money(), paint(), paintBoard(), restart() (+1 more)

### Community 51 - "_session_data"
Cohesion: 0.25
Nodes (8): api_login(), api_logout(), api_me(), api_signup(), api_store_switch(), _session_data(), _super_admin_hint(), cookie_header()

### Community 52 - "reviews.py"
Cohesion: 0.28
Nodes (5): for_order(), list_reviews(), _open_order(), _row(), summary()

### Community 54 - "server.py"
Cohesion: 0.36
Nodes (3): banner(), lan_ip(), main()

### Community 55 - "revenue.js"
Cohesion: 0.42
Nodes (8): load(), qs(), renderCats(), renderDays(), renderHours(), renderItems(), renderMethods(), renderTotals()

### Community 56 - "wait-admin.js"
Cohesion: 0.44
Nodes (7): act(), load(), notifyTicket(), openSeat(), render(), rowHTML(), statusLabel()

### Community 58 - "service.py"
Cohesion: 0.36
Nodes (5): _elapsed(), open_calls(), _row(), table_state(), today_summary()

### Community 59 - "board.js"
Cohesion: 0.54
Nodes (7): chip(), load(), openPost(), renderChips(), renderList(), sendComment(), when()

### Community 60 - "signup.js"
Cohesion: 0.36
Nodes (4): bindProvider(), loadProviders(), note(), showOauthError()

### Community 61 - "reviews.js"
Cohesion: 0.62
Nodes (6): load(), renderList(), renderStats(), renderTrend(), saveReply(), toggleHidden()

### Community 62 - "tables.js"
Cohesion: 0.52
Nodes (5): load(), openTable(), render(), renderZones(), rowHTML()

### Community 63 - "fetch_photos.py"
Cohesion: 0.52
Nodes (5): commons(), download(), get_json(), main(), openverse()

### Community 64 - "has_perm"
Cohesion: 0.33
Nodes (6): api_item_update(), api_order_payment(), api_order_status(), _dispatch(), handle(), has_perm()

### Community 65 - "login.js"
Cohesion: 0.67
Nodes (5): bindProvider(), init(), loadProviders(), note(), showOauthError()

### Community 66 - "renderChips"
Cohesion: 0.67
Nodes (5): chip(), load(), matched(), render(), renderChips()

### Community 67 - "api_revenue"
Cohesion: 0.30
Nodes (4): api_revenue(), api_revenue_csv(), _period_args(), Response

### Community 68 - "community.js"
Cohesion: 0.60
Nodes (3): load(), openPost(), render()

### Community 70 - "vercel.json"
Cohesion: 0.40
Nodes (4): includeFiles, functions, api/index.py, rewrites

## Knowledge Gaps
- **27 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `current()` connect `current` to `api.py`, `orders.py`, `settings.py`, `customers.py`, `tx`, `staff.py`, `read`, `use`, `now`, `waiting.py`, `events.py`, `notifier.py`, `qrs.py`, `tables.py`, `reservations.py`, `today`, `__init__.py`, `community.py`, `reviews.py`, `service.py`?**
  _High betweenness centrality (0.045) - this node is a cross-community bridge._
- **Should `api.py` be split into smaller, more focused modules?**
  _Cohesion score 0.039232131208647845 - nodes in this community are weakly interconnected._
- **Why does `read()` connect `read` to `orders.py`, `settings.py`, `customers.py`, `tx`, `staff.py`, `oauth.py`, `current`, `now`, `super_admin.py`, `waiting.py`, `auth.py`, `events.py`, `notifier.py`, `store.py`, `tables.py`, `turso_check.py`, `json`, `reservations.py`, `today`, `__init__.py`, `community.py`, `portal.py`, `reviews.py`, `service.py`, `api_health`?**
  _High betweenness centrality (0.045) - this node is a cross-community bridge._
- **Should `orders.py` be split into smaller, more focused modules?**
  _Cohesion score 0.05662862159789289 - nodes in this community are weakly interconnected._
- **Why does `now()` connect `now` to `orders.py`, `settings.py`, `customers.py`, `tx`, `staff.py`, `read`, `oauth.py`, `current`, `use`, `super_admin.py`, `waiting.py`, `auth.py`, `events.py`, `notifier.py`, `store.py`, `tables.py`, `turso_check.py`, `json`, `reservations.py`, `today`, `community.py`, `portal.py`, `api_health`?**
  _High betweenness centrality (0.027) - this node is a cross-community bridge._
- **Should `customer.js` be split into smaller, more focused modules?**
  _Cohesion score 0.06826923076923076 - nodes in this community are weakly interconnected._
- **Should `settings.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06696428571428571 - nodes in this community are weakly interconnected._