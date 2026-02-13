# EARLYBIRD PLATFORM — MASTER PRD \& IMPLEMENTATION BLUEPRINT

## GAS → Real App Migration \& Parity Audit

**Date:** February 14, 2026
**Version:** 1.0
**Scope:** Complete feature audit, wiring issue catalog, function-by-function comparison, and phased implementation plan

---

## TABLE OF CONTENTS

1. [Executive Summary](#1-executive-summary)
2. [Architecture Comparison](#2-architecture-comparison)
3. [GAS Function Inventory (Complete)](#3-gas-function-inventory)
4. [Real App Route Inventory (Complete)](#4-real-app-route-inventory)
5. [Function-by-Function Comparison Matrix](#5-function-by-function-comparison-matrix)
6. [Critical Wiring Issues \& Bugs](#6-critical-wiring-issues--bugs)
7. [Missing Features in Real App](#7-missing-features-in-real-app)
8. [Feature Gap Analysis by Module](#8-feature-gap-analysis-by-module)
9. [Recommendations](#9-recommendations)
10. [Phased Implementation Plan](#10-phased-implementation-plan)

---

## 1\. EXECUTIVE SUMMARY

### The Problem

The GAS (Google Apps Script) version of EarlyBird is the **production-grade, battle-tested** system with **210+ functions** across 27 service files, serving multiple user roles (ADMIN, MARKETING, DELIVERY, SUPPLIER, CUSTOMER). The Real App (Node.js/Express) was built to replicate this but currently suffers from:

* **32 duplicate route definitions** (Express only uses the first match — the rest are dead code)
* **8 critical frontend-to-backend wiring bugs** (parameter mismatches, missing endpoints)
* **2 missing API endpoints** that the frontend expects
* **Mixed database patterns** (SQL + JSON + ScopedDb used inconsistently)
* **1 unimplemented feature** (salary generation)
* **Key GAS business logic not replicated** (fuzzy matching, automated triggers, visual calendar editing)

### By The Numbers

|Metric|GAS|Real App|Gap|
|-|-|-|-|
|**Server-side functions**|210+|196 routes|~14 missing|
|**Service files**|27 .gs files|1 monolith (serve-local-v7.js)|Architecture debt|
|**HTML pages**|9 (incl. external portal)|19 (separate pages)|Real App has more pages|
|**Duplicate routes**|N/A|32|Critical cleanup needed|
|**Frontend wiring bugs**|0 (google.script.run is typed)|8 confirmed|Must fix|
|**Missing endpoints**|N/A|2|Must add|
|**Automated triggers**|6 time-driven|0 (no CRON)|Must implement|
|**Database**|Google Sheets (live)|SQLite + JSON (mixed)|Must unify|
|**Auth**|Google OAuth (native)|JWT (hardcoded admin)|Must fix|

---

## 2\. ARCHITECTURE COMPARISON

|Aspect|GAS (Production)|Real App (Current)|
|-|-|-|
|**Language**|Google Apps Script (JS)|Node.js v18+|
|**Framework**|None (custom routing)|Express.js|
|**Database**|Google Sheets (20+ sheets)|SQLite + JSON file (mixed)|
|**Auth**|Google OAuth 2.0 + cached user map|JWT tokens (partially hardcoded)|
|**API Style**|`google.script.run` (typed RPC)|RESTful HTTP (fetch-based)|
|**File Structure**|27 modular .gs files|1 monolith server file (120KB)|
|**Automation**|Time-driven triggers (6AM, 8AM, 8PM, monthly)|None — no CRON/scheduler|
|**Caching**|Dual-layer (in-memory + CacheService, 120s TTL)|None|
|**Audit Logging**|Every write operation logged to Audit\_Log sheet|Partial logging|
|**Role Scoping**|`requireRole()` + `requireAreaAccess()` on every function|Basic role check middleware|
|**Error Handling**|`errorlogchecker.gs` + `systemTestRunner.gs`|Partial try/catch|

### Key Architectural Gaps

1. **No automated delivery generation** — GAS runs `generateDailyDeliveries()` via 6AM trigger; Real App has no scheduler
2. **No automated alerts** — GAS has 6 time-driven triggers for morning/evening/monthly alerts; Real App requires manual HTTP calls
3. **No caching layer** — GAS caches sheet data for 120s with dual-layer strategy; Real App reads from disk every time
4. **No audit trail** — GAS logs every write to Audit\_Log; Real App has partial/no audit logging
5. **Monolithic server** — 120KB single file vs. 27 modular services makes Real App unmaintainable

---

## 3\. GAS FUNCTION INVENTORY (COMPLETE)

### 3.1 Core Infrastructure (main.gs, auth.gs, Config.gs) — 25 functions

|#|Function|File|Purpose|
|-|-|-|-|
|1|`doGet(e)`|main.gs|HTTP GET routing to pages|
|2|`doPost(e)`|main.gs|HTTP POST API handler|
|3|`include(filename)`|main.gs|Template-time HTML inclusion|
|4|`formatDate(d)`|main.gs|Date → YYYY-MM-DD|
|5|`todayISO()`|main.gs|Today's date string|
|6|`currentMonth()`|main.gs|Current month YYYY-MM|
|7|`getPrevMonth\_(ym)`|main.gs|Previous month calculation|
|8|`testAccess()`|main.gs|Diagnostic user info|
|9|`getCurrentUserEmail()`|auth.gs|Active user email|
|10|`getUserMap()`|auth.gs|Cached user map from Users sheet|
|11|`getCurrentUser()`|auth.gs|Full user profile|
|12|`requireRole(roles)`|auth.gs|Role-based access guard|
|13|`requirePermission(perm)`|auth.gs|Permission-based guard|
|14|`requireAreaAccess(areaId)`|auth.gs|Area-level guard|
|15|`invalidateUserCache()`|auth.gs|Clear user cache|
|16|`getSessionInfo()`|auth.gs|Safe session data for UI|
|17|`getMyRole()`|auth.gs|Simple role getter|
|18|`getConfigValue(key)`|Config.gs|Single config value|
|19|`setConfigValue(key, val)`|Config.gs|Set config (admin)|
|20|`getAllConfig()`|Config.gs|All config for settings screen|
|21|`saveConfig(obj)`|Config.gs|Bulk config save|
|22|`getSheetOrFail(name)`|Config.gs|Sheet getter with error|
|23|`\_getCachedSheet(name, ttl)`|Config.gs|Dual-layer cached sheet read|
|24|`\_invalidateSheetCache(name)`|Config.gs|Clear sheet cache|
|25|`getAdminInitData()`|Config.gs|Bundled init (areas, products, users, counts)|

**Plus utility functions in Config.gs:**

* `logAudit()`, `getProductRate()`, `assertBillOpen()`, `getAreasList()`, `getSubAreasList()`, `getDeliveryUsers()`, `getAllUsers()`, `getMarketingUsers()` — 8 more functions

### 3.2 Customer Management (CustomerService.gs, CustomerAPI.gs) — 19 functions

|#|Function|File|Purpose|
|-|-|-|-|
|1|`addCustomer()`|CustomerService.gs|Create customer with CUST\_ID|
|2|`uploadHousePhoto()`|CustomerService.gs|Save photo to Drive|
|3|`getCustomerLocation()`|CustomerService.gs|Location + photo URL|
|4|`updateCustomer()`|CustomerService.gs|Generic field updater|
|5|`searchCustomers(filters)`|CustomerService.gs|Advanced search with role filtering, balance, sorting|
|6|`getMyCustomers()`|CustomerService.gs|Delivery/Marketing filtered list|
|7|`getCustomerDetail()`|CustomerService.gs|Single customer full detail|
|8|`clearAllCustomerData()`|CustomerService.gs|Danger: delete all data|
|9|`handleApiRequest()`|CustomerAPI.gs|External API dispatcher|
|10|`apiLogin\_()`|CustomerAPI.gs|Google token login|
|11|`apiLoginById\_()`|CustomerAPI.gs|Direct ID login|
|12|`apiAuthenticate\_()`|CustomerAPI.gs|Session validation|
|13|`apiGetProducts\_()`|CustomerAPI.gs|Active products|
|14|`apiGetSubscriptions\_()`|CustomerAPI.gs|Customer subscriptions|
|15|`apiGetHistory\_()`|CustomerAPI.gs|Delivery history (mock)|
|16|`apiPlaceOrder\_()`|CustomerAPI.gs|Place order request|
|17|`apiCreateRequest\_()`|CustomerAPI.gs|Create change request|
|18|`successResponse\_()`|CustomerAPI.gs|Response helper|
|19|`errorResponse\_()`|CustomerAPI.gs|Error helper|

### 3.3 Delivery System (DeliveryBoyService.gs, DeliveryEngine.gs) — 13 functions

|#|Function|File|Purpose|
|-|-|-|-|
|1|`getMyRoute()`|DeliveryBoyService.gs|Smart route with change detection|
|2|`getMyDeliveriesByDate()`|DeliveryBoyService.gs|Flat delivery list|
|3|`markDeliveryDone()`|DeliveryBoyService.gs|Mark single delivery done|
|4|`markAllDeliveriesDone()`|DeliveryBoyService.gs|Bulk mark done|
|5|`updateDeliveryQty()`|DeliveryBoyService.gs|Update delivered qty|
|6|`getMyDashboardStats()`|DeliveryBoyService.gs|Dashboard totals|
|7|`getMyDutyStatus()`|DeliveryBoyService.gs|On-duty check|
|8|`getMyPendingBills()`|DeliveryBoyService.gs|Unpaid bills for assigned customers|
|9|`recordPaymentCollection()`|DeliveryBoyService.gs|Record payment|
|10|`getMyNotifications()`|DeliveryBoyService.gs|Recent audit entries|
|11|`getMyActivityLog()`|DeliveryBoyService.gs|Last 50 user actions|
|12|`generateDailyDeliveries()`|DeliveryEngine.gs|**CRITICAL**: Generate pending deliveries from subscriptions|
|13|`cleanupFutureDeliveries()`|DeliveryEngine.gs|Delete future pending on stop|

### 3.4 Subscription Engine (SubscriptionEngine.gs) — 14 functions

|#|Function|Purpose|
|-|-|-|
|1|`addSubscription()`|Create subscription with schedule|
|2|`getCustomerSubscriptions()`|Active/paused with product details|
|3|`updateSubscriptionSchedule()`|Update schedule type + JSON|
|4|`changeSubscriptionStatus()`|PAUSE/STOP/ACTIVE status change|
|5|`setCalendarOverride()`|Date-specific qty override|
|6|`skipDay()`|Skip single day (qty=0)|
|7|`pauseDateRange()`|Range pause with modes (FULL/REDUCE\_50/ALTERNATE)|
|8|`bulkCalendarUpdate()`|Batch date updates|
|9|`editDayQty()`|Upsert day qty|
|10|`removeCalendarOverride()`|Delete override|
|11|`getCustomerCalendar()`|Full month calendar view|
|12|`getSubQtyForDate()`|Compute qty (DAILY/WEEKDAYS/CUSTOM)|
|13|`computeCostImpact()`|Preview skip/change cost|
|14|`getOrCreateOverridesSheet\_()`|Helper: ensure sheet exists|

### 3.5 Billing \& Payments (Billing.gs, billingSnapshot.gs) — 7 functions

|#|Function|Purpose|
|-|-|-|
|1|`generateMonthlyBills()`|Create bills from snapshots|
|2|`approvePayment()`|Approve + apply to bill|
|3|`getCustomerBillSummary()`|Bill detail + snapshot items|
|4|`closeMonthlyBill()`|Lock month|
|5|`getOverdueCustomers()`|Customers unpaid >40 days|
|6|`getPrevMonth\_()`|Helper|
|7|`generateBillingSnapshot()`|SHA256 integrity snapshot|

### 3.6 MasterSheet (MasterData.gs, MasterSheetData.gs) — 17 functions

|#|Function|Purpose|
|-|-|-|
|1|`addArea()`|Create area|
|2|`deleteArea()`|Remove area|
|3|`addSubArea()`|Create sub-area|
|4|`addProduct()`|Create product|
|5|`updateProduct()`|Update product fields|
|6|`listActiveProducts()`|Active products only|
|7|`listAllProducts()`|All products (admin)|
|8|`getProductMap()`|Cached product lookup|
|9|`addUser()`|Create user with duplicate check|
|10|`listUsers()`|All users (admin)|
|11|`toggleUser()`|Activate/deactivate|
|12|`getMasterSheetGrid()`|**CORE**: 31-day paginated grid|
|13|`buildCustomerGridRow\_()`|Helper: single customer row|
|14|`editGridCell()`|Inline cell edit (past=delivery, future=override)|
|15|`getGridSummary()`|KPI totals for grid header|
|16|`exportFilteredData()`|Export with filters|
|17|`exportInExcelFormat()`|Excel-format export|

### 3.7 Supplier Management (SupplierService.gs) — 8 functions

|#|Function|Purpose|
|-|-|-|
|1|`addSupplier()`|Create supplier|
|2|`listSuppliers()`|All suppliers|
|3|`updateSupplier()`|Update details|
|4|`recordSupply()`|Log supply with batch/quality|
|5|`getSupplyLog()`|Filtered supply history|
|6|`getStockSummary()`|Supply vs delivery balance|
|7|`getSupplierPaymentSummary()`|Monthly payment summary|
|8|`getOrCreateSupplierSheets\_()`|Helper|

### 3.8 Route Management (RouteService.gs) — 6 functions

|#|Function|Purpose|
|-|-|-|
|1|`generateOptimalRoute()`|Route optimization by area|
|2|`saveRoute()`|Save/update route|
|3|`getRouteForBoy()`|Fetch delivery routes|
|4|`getRouteAnalytics()`|Route completion rate|
|5|`assignDeliveryBoyToArea()`|Area assignment|
|6|`getOrCreateRoutesSheet\_()`|Helper|

### 3.9 WhatsApp Service (WhatsAppService.gs) — 16 functions

|#|Function|Purpose|
|-|-|-|
|1|`getWhatsAppConfig()`|Current WA config|
|2|`updateWhatsAppConfig()`|Update config|
|3|`sendWhatsAppMessage()`|Send template message|
|4|`sendWhatsAppMedia()`|Send image|
|5|`sendBillMessage()`|Send bill to customer|
|6|`sendDeliveryNotification()`|Delivery done notification|
|7|`sendPaymentConfirmation()`|Payment received|
|8|`sendOverdueReminder()`|Overdue reminder|
|9|`bulkSendBills()`|Bulk bill notifications|
|10|`createWhatsAppTemplate()`|Create Meta template|
|11|`getTemplateStatus()`|Template approval status|
|12|`listWhatsAppTemplates()`|All templates|
|13|`deleteWhatsAppTemplate()`|Delete template|
|14|`getWhatsAppDeliveryStats()`|Message stats|
|15|`getWAConfig\_()`|Helper: get WA config|
|16|`waApiCall\_()`|Helper: HTTP to WA API|

### 3.10 Alerts \& Automation (AlertsService.gs) — 22 functions

|#|Function|Purpose|
|-|-|-|
|1|`createAlert\_()`|Create alert record|
|2|`getMyAlerts()`|Role-filtered alerts|
|3|`markAlertRead()`|Mark read|
|4|`dismissAlert()`|Mark actioned|
|5|`getUnreadAlertCount()`|Badge count|
|6|`alertHighBalance()`|Balance >₹1000 trigger|
|7|`alertPaymentReceived()`|Payment event|
|8|`alertOverdue40Days()`|40+ days overdue|
|9|`alertConsecutiveMisses()`|3+ missed deliveries|
|10|`alertDeliveryBoyDelayed()`|Late duty start|
|11|`alertLowStock()`|Low stock warning|
|12|`alertNewRequest()`|New request notification|
|13|`dailyMorningSummary()`|Morning delivery report|
|14|`dailyEveningSummary()`|Evening completion report|
|15|`monthlyRevenueSummary()`|Monthly financial report|
|16|`setupAlertTriggers()`|Install time-driven triggers|
|17|`runMorningAlerts()`|6AM trigger handler|
|18|`runMidMorningAlerts()`|8AM trigger handler|
|19|`runEveningAlerts()`|8PM trigger handler|
|20|`runMonthlyAlerts()`|1st of month handler|
|21|`getAlertStats()`|Stats by severity/type|
|22|`getOrCreateAlertsSheet\_()`|Helper|

### 3.11 Analytics (AnalyticsService.gs) — 6 functions

|#|Function|Purpose|
|-|-|-|
|1|`getMonthlyRevenueSummary()`|Revenue KPIs|
|2|`getProductSalesBreakdown()`|Per-product analytics|
|3|`getCustomerGrowthStats()`|Growth trend (6mo)|
|4|`getDeliveryPerformanceStats()`|By-boy performance|
|5|`getCollectionEfficiency()`|Payment breakdown|
|6|`getAreaWiseBreakdown()`|Per-area analytics|

### 3.12 Import/Export (ImportExport.gs) — 9 functions

|#|Function|Purpose|
|-|-|-|
|1|`exportAllData()`|Export sheet(s) as CSV|
|2|`getExportSummary()`|Row counts for 8 sheets|
|3|`generateImportTemplateCSV()`|Import template generation|
|4|`importAllFromCSV()`|Auto-detect CSV import|
|5|`importFromSheetData()`|Type-specific import|
|6|`exportSheetAs2DArray()`|2D array for Excel|
|7|`exportAllSheetsJSON()`|Full JSON export (17 sheets)|
|8|`getFullExportSummary()`|Row counts for 20 sheets|
|9|`sheetToCSV\_()`|Helper|

### 3.13 Smart Import (SmartImportService.gs) — 19 functions

|#|Function|Purpose|
|-|-|-|
|1|`levenshtein\_(a, b)`|**KEY**: Fuzzy string distance|
|2|`fuzzyMatchName()`|Match against existing list|
|3|`parseExcelImport()`|Parse Excel data|
|4|`validateImportRows()`|Row validation|
|5|`detectNewEntities()`|Find new customers/areas/users|
|6|`autoCreatePendingEntities()`|Bulk create PENDING entities|
|7|`detectSpellingDuplicates()`|Levenshtein-based duplicate detection|
|8|`mergeEntityNames()`|Merge duplicate names|
|9|`propagateNameCorrection()`|Update name across all sheets|
|10|`finalizePendingEntity()`|Complete PENDING entity|
|11|`commitImport()`|Commit import to DB|
|12|`getImportPreview()`|Pre-commit preview|
|13|`resolveImportError()`|Fix single row error|
|14|`bulkResolveErrors()`|Fix multiple errors|
|15|`getPendingEntities()`|List PENDING entities|
|16|`getImportHistory()`|Import log|
|17|`deleteImportRecord()`|Delete import record|
|18|`getDayCol\_()`|Helper|
|19|`getOrCreateImportLogSheet\_()`|Helper|

### 3.14 Reconciliation (ReconciliationService.gs) — 10 functions

|#|Function|Purpose|
|-|-|-|
|1|`detectBankFormat()`|Detect HDFC/ICICI/UPI/GENERIC|
|2|`parseUploadedStatement()`|Parse bank statement|
|3|`matchPaymentsToCustomers()`|Auto-match by CUST\_ID/mobile/name|
|4|`applyReconciledPayments()`|Apply matched payments|
|5|`manualMatchPayment()`|Admin manual match|
|6|`getReconciliationSummary()`|Matches for import|
|7|`getRecentReconciliations()`|Recent recon list|
|8|`exportUnmatchedTransactions()`|Unmatched export|
|9|`getColumnMap\_()`|Helper|
|10|`getOrCreateReconSheet\_()`|Helper|

### 3.15 Requests \& Approvals (RequestsAndApprovals.gs) — 9 functions

|#|Function|Purpose|
|-|-|-|
|1|`getRequestReasons()`|Predefined reasons by type|
|2|`createChangeRequest()`|Create PENDING request|
|3|`createDispute()`|Customer dispute|
|4|`listMyRequests()`|User's requests|
|5|`listPendingRequests()`|Filtered pending list|
|6|`getPendingRequestCounts()`|Count by type|
|7|`approveRequest()`|Approve + apply effect|
|8|`rejectRequest()`|Reject request|
|9|`applyRequestEffect\_()`|Helper: apply changes|

### 3.16 Other Services — 46 functions

|Service|Functions|Count|
|-|-|-|
|QRService.gs|getQRConfig, getUPIDeepLink, generateUPIQR, getCustomerQRCode, generateBulkQRCodes|5|
|BackupService.gs|dailyAutoBackup, createBackup, listBackups, restoreFromBackup|4|
|AttendanceAndMore.gs|logDutyStart, logDutyEnd, listAttendanceByDate, getAdminNotifications, generateMonthlySalary (placeholder), dailyMorningRun, dailyAttendanceRun, monthlyBillingRun, logWhatsAppEvent|9|
|AdminMonitor.gs|getDailyMonitor|1|
|TrackingService.gs|logLocation, getDeliveryBoyLocations, getMyDeliveryBoyLocation, getLocationHistory, getHeatmapData, getTrackingConfig, isDeliveryBoyNearby, getOrCreateLocationSheet\_|8|
|TemplateService.gs|createSubTemplate, listSubTemplates, applyTemplateToCustomer, updateSubTemplate, deleteSubTemplate, getOrCreateTemplatesSheet\_|6|
|errorlogchecker.gs|checkExecutionErrors, getAllProjectFunctions, logError, checkRecentExecutions, testFunction, withErrorLogging, generateErrorReport, clearOldErrors|8|
|systemTestRunner.gs|generateFullFunctionTestReport, getAllFunctionsInProject, testFunctionComprehensive, categorizeFunction + 12 helper/formatting functions|16|

### GRAND TOTAL: 210+ Functions across 27 .gs files

---

## 4\. REAL APP ROUTE INVENTORY (COMPLETE)

### Total Routes: 196 defined in `\_routes.txt` / 153 in `serve-local-v7.js`

### Duplicate Routes: 32 (Express uses only FIRST match — rest is DEAD CODE)

### Route Categories:

|Category|Routes|Endpoint Prefix|
|-|-|-|
|Auth|6|`/api/auth/\*`|
|Customers|10|`/api/customers/\*`|
|Subscriptions|13|`/api/subscriptions/\*`|
|Deliveries|9|`/api/deliveries/\*`, `/api/delivery/\*`|
|Billing|7|`/api/billing/\*`|
|MasterSheet|5|`/api/mastersheet/\*`|
|Products|3|`/api/products/\*`|
|Areas|3|`/api/areas/\*`, `/api/subareas/\*`|
|Users|5|`/api/users/\*`|
|Config|3|`/api/config/\*`|
|Admin|2|`/api/admin/\*`|
|Marketing|3|`/api/marketing/\*`|
|Suppliers|7|`/api/suppliers/\*`|
|Routes|5|`/api/routes/\*`|
|WhatsApp|12|`/api/whatsapp/\*`|
|Tracking|5|`/api/tracking/\*`|
|Import/Export|5|`/api/import-export/\*`|
|Smart Import|14|`/api/smart-import/\*`|
|Alerts|18|`/api/alerts/\*`|
|Analytics|6|`/api/analytics/\*`|
|Requests|6|`/api/requests/\*`|
|Reconciliation|8|`/api/reconciliation/\*`|
|QR|5|`/api/qr/\*`|
|Backup|4|`/api/backup/\*`|
|Attendance|6|`/api/attendance/\*`|
|Portal|4|`/api/portal/\*`|
|System/Errors|6|`/api/system/\*`, `/api/errors/\*`|
|Subscription Templates|3|`/api/subscription-templates/\*`|

---

## 5\. FUNCTION-BY-FUNCTION COMPARISON MATRIX

### Legend

* ✅ = Fully implemented and working
* ⚠️ = Implemented but has bugs/issues
* ❌ = Missing or not implemented
* 🔄 = Partially implemented

### 5.1 Core Infrastructure

|GAS Function|Real App Endpoint|Status|Issue|
|-|-|-|-|
|`doGet()` routing|Express static serving|✅|—|
|`getCurrentUser()`|`GET /api/auth/session`|⚠️|Hardcoded admin in first definition|
|`getUserMap()`|`GET /api/auth/user-map`|⚠️|Duplicate route (line 84 vs 1109)|
|`requireRole()`|Auth middleware|⚠️|Duplicate check-role (line 91 vs 1116)|
|`requireAreaAccess()`|`POST /api/auth/check-area`|⚠️|Not enforced on data queries|
|`invalidateUserCache()`|`POST /api/auth/invalidate-cache`|⚠️|Duplicate route|
|`getAdminInitData()`|`GET /api/admin/init-data`|✅|—|
|`getAllConfig()`|`GET /api/config`|✅|—|
|`setConfigValue()`|`PUT /api/config/:key`|⚠️|Duplicate route|
|`\_getCachedSheet()` (caching)|—|❌|**No caching layer in Real App**|
|`logAudit()`|—|❌|**No audit logging**|

### 5.2 Customer Management

|GAS Function|Real App Endpoint|Status|Issue|
|-|-|-|-|
|`addCustomer()`|`POST /api/customers`|⚠️|Duplicate route|
|`searchCustomers(filters)`|`GET /api/customers`|⚠️|Missing sort by balance, incomplete role filtering|
|`getCustomerDetail()`|`GET /api/customers/:id`|⚠️|Duplicate route|
|`updateCustomer()`|`PUT /api/customers/:id`|✅|—|
|`uploadHousePhoto()`|`POST /api/customers/:id/photo`|✅|—|
|`getCustomerLocation()`|`GET /api/customers/:id/location`|⚠️|Duplicate route|
|`getMyCustomers()`|`GET /api/customers/mine`|✅|—|
|`clearAllCustomerData()`|`DELETE /api/customers/clear-all`|✅|—|

### 5.3 Subscription Engine

|GAS Function|Real App Endpoint|Status|Issue|
|-|-|-|-|
|`addSubscription()`|`POST /api/subscriptions`|✅|—|
|`changeSubscriptionStatus()`|`PUT /api/subscriptions/:id/status`|✅|—|
|`updateSubscriptionSchedule()`|`PUT /api/subscriptions/:id/schedule`|✅|—|
|`setCalendarOverride()`|`POST /api/subscriptions/:id/override`|⚠️|Duplicate route|
|`skipDay()`|`POST /api/subscriptions/:id/skip-day`|✅|—|
|`pauseDateRange()`|`POST /api/subscriptions/:id/pause-range`|⚠️|Duplicate route|
|`bulkCalendarUpdate()`|`POST /api/subscriptions/:id/bulk-update`|✅|—|
|`editDayQty()`|`PUT /api/subscriptions/:id/day-qty`|⚠️|Duplicate route|
|`removeCalendarOverride()`|`DELETE /api/subscriptions/:id/override/:date`|⚠️|Duplicate route|
|`getCustomerCalendar()`|`GET /api/subscriptions/calendar/:customerId`|❌|**MISSING ENDPOINT — frontend calls it**|
|`computeCostImpact()`|`POST /api/subscriptions/:id/cost-impact`|✅|—|
|`getSubQtyForDate()`|—|❌|**Business logic not replicated**|

### 5.4 Delivery System

|GAS Function|Real App Endpoint|Status|Issue|
|-|-|-|-|
|`generateDailyDeliveries()`|`POST /api/deliveries/generate`|⚠️|Exists but NO AUTOMATED TRIGGER — must be called manually|
|`getMyRoute()`|`GET /api/delivery/my-route`|✅|—|
|`markDeliveryDone()`|`PUT /api/deliveries/:id/done`|✅|—|
|`markAllDeliveriesDone()`|`POST /api/deliveries/mark-all-done`|✅|—|
|`updateDeliveryQty()`|`PUT /api/deliveries/:id/qty`|✅|—|
|`getMyDashboardStats()`|`GET /api/delivery/dashboard`|✅|—|
|`getMyDutyStatus()`|`GET /api/delivery/duty-status`|✅|—|
|`getMyPendingBills()`|`GET /api/delivery/pending-bills`|❌|**MISSING ENDPOINT — frontend calls it**|
|`getMyNotifications()`|`GET /api/delivery/notifications`|✅|—|
|`getMyActivityLog()`|`GET /api/delivery/activity-log`|✅|—|
|`cleanupFutureDeliveries()`|`DELETE /api/deliveries/cleanup`|✅|—|

### 5.5 Billing \& Payments

|GAS Function|Real App Endpoint|Status|Issue|
|-|-|-|-|
|`generateMonthlyBills()`|`POST /api/billing/generate`|⚠️|Duplicate route|
|`generateBillingSnapshot()`|`POST /api/billing/snapshot`|✅|—|
|`approvePayment()`|`PUT /api/billing/payments/:id/approve`|✅|—|
|`recordPaymentCollection()`|`POST /api/billing/payment`|⚠️|Frontend sends `method`/`notes`, backend expects `mode`/`reference`|
|`closeMonthlyBill()`|`PUT /api/billing/close`|✅|—|
|`getOverdueCustomers()`|`GET /api/customers/overdue`|✅|—|
|`getCustomerBillSummary()`|—|❌|**Not replicated as separate endpoint**|

### 5.6 MasterSheet Grid

|GAS Function|Real App Endpoint|Status|Issue|
|-|-|-|-|
|`getMasterSheetGrid()`|`GET /api/mastersheet/grid`|⚠️|**Frontend passes filters as object; backend ignores area/shift/status/deliveryUser**|
|`editGridCell()`|`PUT /api/mastersheet/cell`|✅|—|
|`getGridSummary()`|`GET /api/mastersheet/summary`|⚠️|Duplicate route|
|`exportFilteredData()`|`GET /api/mastersheet/export`|✅|—|
|`exportInExcelFormat()`|`GET /api/mastersheet/export-excel`|✅|—|

### 5.7 WhatsApp Service

|GAS Function|Real App Endpoint|Status|Issue|
|-|-|-|-|
|`sendWhatsAppMessage()`|`POST /api/whatsapp/send`|⚠️|Duplicate route|
|`sendWhatsAppMedia()`|`POST /api/whatsapp/send-media`|⚠️|Frontend sends `url`, backend expects `mediaUrl`|
|`sendBillMessage()`|`POST /api/whatsapp/send-bill`|✅|—|
|`sendDeliveryNotification()`|`POST /api/whatsapp/send-delivery-notification`|✅|—|
|`sendPaymentConfirmation()`|`POST /api/whatsapp/send-payment-confirmation`|✅|—|
|`sendOverdueReminder()`|`POST /api/whatsapp/send-overdue-reminder`|✅|—|
|`bulkSendBills()`|`POST /api/whatsapp/bulk-send-bills`|✅|—|
|`createWhatsAppTemplate()`|`POST /api/whatsapp/templates`|⚠️|Duplicate route|
|`deleteWhatsAppTemplate()`|`DELETE /api/whatsapp/templates/:id`|✅|—|
|`getTemplateStatus()`|`GET /api/whatsapp/templates/:id/status`|✅|—|
|`listWhatsAppTemplates()`|`GET /api/whatsapp/templates`|✅|—|
|`getWhatsAppDeliveryStats()`|`GET /api/whatsapp/stats`|✅|—|
|`updateWhatsAppConfig()`|`POST /api/whatsapp/config`|✅|—|

### 5.8 Smart Import

|GAS Function|Real App Endpoint|Status|Issue|
|-|-|-|-|
|`levenshtein\_()`|—|❌|**Fuzzy matching NOT implemented**|
|`fuzzyMatchName()`|—|❌|**Uses regex/literal match instead**|
|`detectSpellingDuplicates()`|`POST /api/smart-import/detect-duplicates`|⚠️|No Levenshtein — weaker detection|
|All other Smart Import functions|Corresponding routes|✅|—|

### 5.9 Automated Triggers

|GAS Trigger|Real App Equivalent|Status|Issue|
|-|-|-|-|
|`setupAlertTriggers()`|—|❌|**No trigger system**|
|Morning 6AM (delivery gen + alerts)|—|❌|**No CRON/scheduler**|
|Mid-Morning 8AM (delayed delivery boy)|—|❌|**No CRON/scheduler**|
|Evening 8PM (summary + overdue)|—|❌|**No CRON/scheduler**|
|Monthly 1st (billing + revenue)|—|❌|**No CRON/scheduler**|
|`dailyAutoBackup()`|—|❌|**No automated backup**|

### 5.10 System Testing

|GAS Function|Real App Equivalent|Status|Issue|
|-|-|-|-|
|`systemTestRunner.gs` (16 functions)|—|❌|**No self-test suite**|
|`errorlogchecker.gs` (8 functions)|Partial `/api/errors/\*` routes|⚠️|Missing comprehensive testing|
|`generateFullFunctionTestReport()`|—|❌|**No test report generation**|

---

## 6\. CRITICAL WIRING ISSUES \& BUGS

### 6.1 SEVERITY: CRITICAL (App-Breaking)

|#|Issue|Location|Impact|Fix|
|-|-|-|-|-|
|**C1**|**32 duplicate route definitions**|serve-local-v7.js|Express uses first match; 32 routes are dead code. Different implementations may conflict.|Remove all duplicate definitions, keep only the correct/complete version|
|**C2**|**getMasterSheetGrid parameter mismatch**|mastersheet.html:605|Frontend passes `{productId, area, shift, status, deliveryUserId, search}` as object; backend expects `productId` as string. **All grid filtering is broken.**|Refactor backend to accept filter object OR fix frontend to pass individual params|
|**C3**|**getCustomerCalendar endpoint MISSING**|mastersheet.html:1098|Frontend calls `GET /api/subscriptions/calendar/:customerId` — endpoint doesn't exist. **Calendar view crashes with 404.**|Implement endpoint with GAS `getCustomerCalendar()` logic|
|**C4**|**getMyPendingBills endpoint MISSING**|delivery.html:496|Frontend calls `GET /api/delivery/pending-bills` — endpoint doesn't exist. **Delivery boy can't see unpaid bills.**|Implement endpoint with GAS `getMyPendingBills()` logic|
|**C5**|**No automated delivery generation**|DeliveryEngine.gs|GAS runs `generateDailyDeliveries()` every morning at 6AM via trigger. Real App has NO scheduler. **Deliveries must be manually triggered.**|Add node-cron or external CRON to call `/api/deliveries/generate` daily|
|**C6**|**Mixed database patterns**|serve-local-v7.js|Routes use SQL (db.prepare), JSON (readDb/writeDb), and ScopedDb (req.db) inconsistently. **Data can be written to SQL but read from JSON or vice versa.**|Unify all routes to use single database layer|

### 6.2 SEVERITY: HIGH (Feature-Breaking)

|#|Issue|Location|Impact|Fix|
|-|-|-|-|-|
|**H1**|**recordPayment field name mismatch**|customer.html + billing routes|Frontend sends `method` and `notes`; backend expects `mode` and `reference`. **Payment mode is saved as undefined.**|Align field names in frontend or add server-side mapping|
|**H2**|**sendWhatsAppMedia param mismatch**|whatsapp.html:314|Frontend sends `url`; backend expects `mediaUrl`. **Media URL is undefined on server.**|Fix frontend to send `mediaUrl`|
|**H3**|**getDeliveries date range unsupported**|customer.html:352,452|Frontend sends `start`/`end` params; backend only supports `date`. **Date range queries fail.**|Add `start`/`end` support to deliveries endpoint|
|**H4**|**getPayments wrong param type**|customer.html:413|Frontend passes string; backend expects object. **Malformed query.**|Fix frontend to pass `{ customerId: id }`|
|**H5**|**No Levenshtein fuzzy matching**|Smart Import|GAS uses `levenshtein\_()` for duplicate detection; Real App uses literal/regex. **Import deduplication is weaker.**|Port `levenshtein\_()` function to server|
|**H6**|**Undefined `daysInMonth` variable**|customer.html:351|Variable never declared. **ReferenceError crashes calendar.**|Add: `const daysInMonth = new Date(yr, mo, 0).getDate()`|
|**H7**|**No audit logging**|serve-local-v7.js|GAS logs every write operation; Real App has no equivalent. **No change history.**|Add audit logging middleware|
|**H8**|**Auth hardcoded as admin**|serve-local-v7.js:79|First `/api/auth/session` route returns hardcoded admin data. **All users appear as admin.**|Implement proper JWT-based session|

### 6.3 SEVERITY: MEDIUM (UX Degradation)

|#|Issue|Location|Impact|Fix|
|-|-|-|-|-|
|**M1**|**No caching layer**|serve-local-v7.js|GAS caches sheet reads for 120s; Real App reads from disk every time. **Slower response times.**|Add in-memory cache (node-cache or Redis)|
|**M2**|**loadPendingBills() never called**|delivery.html:494|Function defined but never invoked. **Pending bills section empty.**|Call from `init()` or navigation handler|
|**M3**|**alerts.html generic POST pattern**|alerts.html:300|Uses `API.post('/alerts/trigger/' + type)` instead of typed methods. **Works but bypasses API wrapper safety.**|Use typed API methods|
|**M4**|**Grid totals only sum DONE**|mastersheet.html|Real App ignores future predictions/overrides in totals. **Totals show 0 for future dates.**|Port GAS `buildCustomerGridRow\_()` logic|
|**M5**|**Non-interactive calendar**|mastersheet.html|GAS allows inline qty override from calendar; Real App is read-only.|Implement calendar override editing|
|**M6**|**No row-level action buttons**|mastersheet.html|GAS grid has Payment/Pause/Qty edit buttons per row.|Add action buttons to grid rows|
|**M7**|**Salary generation not implemented**|attendance routes|Returns "Phase 2 feature" error.|Implement salary calculation|

---

## 7\. MISSING FEATURES IN REAL APP

### 7.1 Completely Missing Features

|#|Feature|GAS Implementation|Real App Status|
|-|-|-|-|
|1|**Automated Triggers (CRON)**|6 time-driven triggers for alerts, delivery gen, billing|❌ Not implemented|
|2|**Dual-Layer Caching**|In-memory + CacheService with TTL|❌ Not implemented|
|3|**Comprehensive Audit Logging**|Every write logged to Audit\_Log sheet|❌ Not implemented|
|4|**System Test Runner**|Tests all 210+ functions, generates PDF report|❌ Not implemented|
|5|**Levenshtein Fuzzy Matching**|Smart Import deduplication|❌ Uses literal match only|
|6|**Customer Calendar View**|Full month calendar with overrides, costs, disputes|❌ Endpoint missing|
|7|**Pending Bills for Delivery**|Bills with unpaid balance for assigned customers|❌ Endpoint missing|
|8|**Salary Generation**|Monthly salary calculation from duty logs|❌ Placeholder only|
|9|**Auto Daily Backup**|Time-triggered backup to Drive|❌ Manual only|
|10|**External Customer Portal**|`external\_portal/index.html` - customer self-service|⚠️ Portal routes exist but no frontend|
|11|**Visual Calendar Editing**|Inline qty overrides from calendar view|❌ Calendar is read-only|
|12|**Change Detection in Routes**|Shows NEW/QTY\_CHANGE/OFF vs yesterday|❌ Not in route view|
|13|**Bill Integrity Hash**|SHA256 hash in billing snapshots|❌ Not implemented|
|14|**Group-Based Data Isolation**|Area-level scoping for Delivery/Marketing users|⚠️ Partial — not enforced on all queries|

### 7.2 Features Present But Degraded

|#|Feature|GAS Quality|Real App Quality|Gap|
|-|-|-|-|-|
|1|Grid Filtering|Area, Shift, Status, DeliveryUser, Product, Search|Only Product + Search work|Filters broken due to param mismatch|
|2|Grid Totals|Includes future predictions + overrides|Only sums DONE deliveries|Future dates show 0|
|3|Smart Import|Levenshtein fuzzy + spelling detection|Regex/literal only|Weaker deduplication|
|4|Role-Based Access|`requireRole()` + `requireAreaAccess()` on every function|Basic middleware, not enforced consistently|Data leakage risk|
|5|Payment Recording|Field mapping: mode, reference, date|Mismatched fields|mode=undefined|
|6|WhatsApp Media|mediaUrl parameter|url parameter|Media sends fail|

---

## 8\. FEATURE GAP ANALYSIS BY MODULE

### Summary Scorecard

|Module|GAS Functions|Real App Routes|Parity %|Critical Gaps|
|-|-|-|-|-|
|**Auth \& Config**|25|14|56%|Hardcoded admin, no caching, no audit|
|**Customer Mgmt**|19|10|78%|Weak search filtering, no role scoping|
|**Subscriptions**|14|13|85%|Missing calendar endpoint, missing getSubQtyForDate|
|**Delivery**|13|9|69%|Missing pending bills, no auto-generation, no change detection|
|**Billing**|7|7|85%|Payment field mismatch, no bill summary endpoint|
|**MasterSheet**|17|5|55%|Grid filtering broken, no row actions, totals wrong|
|**Suppliers**|8|7|90%|Minor|
|**Routes**|6|5|85%|Minor|
|**WhatsApp**|16|12|88%|Media param mismatch|
|**Alerts**|22|18|75%|No automated triggers|
|**Analytics**|6|6|100%|Full parity|
|**Import/Export**|9|5|70%|Missing full JSON export, template gen|
|**Smart Import**|19|14|65%|No fuzzy matching|
|**Reconciliation**|10|8|90%|Minor|
|**Requests**|9|6|80%|Minor|
|**QR Service**|5|5|100%|Full parity|
|**Backup**|4|4|75%|No auto-backup trigger|
|**Attendance**|9|6|55%|Salary not implemented|
|**Tracking**|8|5|75%|Missing heatmap|
|**Templates**|6|3|65%|Missing apply-to-customer|
|**Testing**|24|6|20%|No test runner|
|**TOTAL**|**210+**|**196**|**~76%**|**39 issues identified**|

---

## 9\. RECOMMENDATIONS

### 9.1 Immediate Actions (Before Any New Feature)

1. **Remove 32 duplicate routes** from `serve-local-v7.js` — keep the correct/complete first definition
2. **Fix all 8 frontend wiring bugs** (parameter mismatches, missing variables)
3. **Add 2 missing endpoints** (`/subscriptions/calendar/:customerId`, `/delivery/pending-bills`)
4. **Unify database layer** — choose SQL (SQLite) as single source of truth, remove JSON fallbacks
5. **Fix auth** — replace hardcoded admin with proper JWT/session-based auth

### 9.2 Short-Term (Essential for Production Parity)

6. **Add CRON/scheduler** for automated delivery generation, alerts, and backup
7. **Implement audit logging middleware** on all write operations
8. **Port Levenshtein fuzzy matching** for smart import
9. **Fix MasterSheet grid filtering** to support area/shift/status/deliveryUser
10. **Add in-memory caching** for frequently read data (products, areas, users)

### 9.3 Medium-Term (Feature Completeness)

11. **Implement interactive calendar editing** (inline qty overrides)
12. **Add row-level action buttons** to mastersheet grid
13. **Port system test runner** concepts to `/api/health` endpoint
14. **Implement salary generation** from duty logs
15. **Add data isolation** (area-level scoping) to all queries

### 9.4 Architecture Improvements

16. **Split `serve-local-v7.js`** (120KB monolith) into modular route files matching GAS structure
17. **Migrate to PostgreSQL/MySQL** for production scalability (10K customers, 100K deliveries/day)
18. **Add WebSocket** for real-time delivery tracking updates
19. **Implement rate limiting** and request validation middleware
20. **Add comprehensive error handling** with structured error responses

---

## 10\. PHASED IMPLEMENTATION PLAN

### PHASE 0: Emergency Fixes (1-2 Days)

**Goal:** Stop the bleeding — fix bugs that cause crashes and data corruption

|#|Task|Files to Modify|Priority|Effort|
|-|-|-|-|-|
|0.1|Remove 32 duplicate route definitions|serve-local-v7.js|P0|2 hrs|
|0.2|Fix hardcoded admin auth session|serve-local-v7.js:79|P0|1 hr|
|0.3|Fix `daysInMonth` undefined variable|public/customer.html:351|P0|5 min|
|0.4|Fix `recordPayment` field names (`method`→`mode`, `notes`→`reference`)|public/customer.html, public/delivery.html|P0|30 min|
|0.5|Fix `sendWhatsAppMedia` param (`url`→`mediaUrl`)|public/whatsapp.html:314|P0|5 min|
|0.6|Fix `getPayments` param type (string→object)|public/customer.html:413|P0|10 min|
|0.7|Call `loadPendingBills()` from delivery init|public/delivery.html|P0|10 min|

**Estimated Time: 4-5 hours**

---

### PHASE 1: Missing Endpoints \& Wiring (2-3 Days)

**Goal:** Make all frontend pages functional

|#|Task|Details|Priority|Effort|
|-|-|-|-|-|
|1.1|Implement `GET /api/subscriptions/calendar/:customerId`|Port GAS `getCustomerCalendar()` logic — query subscriptions, overrides, deliveries, change requests for month. Return per-day grid with expected qty, actual qty, cost, status.|P0|4 hrs|
|1.2|Implement `GET /api/delivery/pending-bills`|Port GAS `getMyPendingBills()` — query monthly bills where closing > 0 for the delivery boy's assigned customers|P0|2 hrs|
|1.3|Fix `getMasterSheetGrid` parameter passing|Option A: Modify server to accept filter object `{productId, area, shift, status, deliveryUserId, search}`. Option B: Modify frontend to pass individual query params. **Recommend Option A.**|P0|3 hrs|
|1.4|Add `start`/`end` date range support to `GET /api/deliveries`|Modify deliveries query to support date range filtering alongside single `date`|P1|2 hrs|
|1.5|Fix alerts trigger to use typed API methods|Replace `API.post('/alerts/trigger/' + type)` with individual methods|P2|30 min|

**Estimated Time: 12-15 hours**

---

### PHASE 2: Database Unification (3-4 Days)

**Goal:** Single consistent data layer

|#|Task|Details|Priority|Effort|
|-|-|-|-|-|
|2.1|Audit all routes for database pattern usage|Categorize every route as SQL/JSON/ScopedDb|P0|3 hrs|
|2.2|Choose SQLite as single database layer|All reads/writes go through `db.prepare()`|P0|Decision|
|2.3|Migrate JSON-only routes to SQLite|Convert all `readDb()`/`writeDb()` calls to SQL queries|P0|8 hrs|
|2.4|Remove `readDb`/`writeDb` functions|Delete JSON database layer|P1|2 hrs|
|2.5|Add database schema migrations|Create migration files for schema changes|P1|4 hrs|
|2.6|Verify all 22 tables exist in SQLite with correct columns|Cross-reference with GAS sheet structure|P0|3 hrs|

**Estimated Time: 20-24 hours**

---

### PHASE 3: Auth \& Security (2-3 Days)

**Goal:** Real authentication, role-based access, audit logging

|#|Task|Details|Priority|Effort|
|-|-|-|-|-|
|3.1|Implement proper JWT authentication|Login endpoint → JWT token → middleware validates on every request|P0|4 hrs|
|3.2|Add role-based middleware to all routes|Check user role before handler executes (match GAS `requireRole()`)|P0|4 hrs|
|3.3|Add area-level access scoping|Filter queries by user's assigned areas (match GAS `requireAreaAccess()`)|P0|6 hrs|
|3.4|Implement audit logging middleware|Log user, action, entity, timestamp on every POST/PUT/DELETE|P1|3 hrs|
|3.5|Add MARKETING user data isolation|MARKETING users see only their assigned customers (col 6 filter)|P0|2 hrs|
|3.6|Remove hardcoded admin session|Delete first `/api/auth/session` handler|P0|10 min|

**Estimated Time: 18-20 hours**

---

### PHASE 4: Automated Triggers \& CRON (2-3 Days)

**Goal:** Match GAS time-driven automation

|#|Task|Details|Priority|Effort|
|-|-|-|-|-|
|4.1|Install `node-cron` scheduler|Add cron dependency, create scheduler module|P0|1 hr|
|4.2|Morning 6AM trigger|Call `generateDailyDeliveries()`, `dailyMorningSummary()`, `alertLowStock()`|P0|3 hrs|
|4.3|Mid-Morning 8AM trigger|Call `alertDeliveryBoyDelayed()`|P1|1 hr|
|4.4|Evening 8PM trigger|Call `dailyEveningSummary()`, `alertConsecutiveMisses()`, `alertHighBalance()`, `alertOverdue40Days()`|P1|2 hrs|
|4.5|Monthly 1st trigger|Call `generateMonthlyBills()`, `monthlyRevenueSummary()`|P1|2 hrs|
|4.6|Daily auto-backup trigger|Call backup create at 2AM|P2|1 hr|
|4.7|Add trigger management API|`POST /api/triggers/setup`, `GET /api/triggers/status`|P2|2 hrs|

**Estimated Time: 12-15 hours**

---

### PHASE 5: MasterSheet Grid Parity (3-4 Days)

**Goal:** Grid matches GAS functionality

|#|Task|Details|Priority|Effort|
|-|-|-|-|-|
|5.1|Port `buildCustomerGridRow\_()` logic|Include future predictions, calendar overrides, subscription schedule in 31-day row|P0|6 hrs|
|5.2|Implement grid filtering backend|Support area, shift, status, deliveryUser, productId, search query params|P0|4 hrs|
|5.3|Fix grid totals to include future dates|Sum expected qty (not just DONE deliveries) for current/future dates|P0|3 hrs|
|5.4|Add row-level action buttons|Payment, Pause, Qty Edit, WhatsApp buttons per customer row|P1|4 hrs|
|5.5|Add inline calendar editing|Click date cell → override qty → save to calendar\_overrides|P1|6 hrs|
|5.6|Add pagination controls|Match GAS pagination (page, pageSize params)|P1|2 hrs|

**Estimated Time: 24-28 hours**

---

### PHASE 6: Smart Import \& Reconciliation Hardening (2-3 Days)

**Goal:** Full import/export parity

|#|Task|Details|Priority|Effort|
|-|-|-|-|-|
|6.1|Port Levenshtein distance function|Implement `levenshtein\_(a, b)` in server utils|P0|1 hr|
|6.2|Implement fuzzy name matching|`fuzzyMatchName()` with configurable threshold|P0|2 hrs|
|6.3|Upgrade `detect-duplicates` endpoint|Use Levenshtein instead of literal matching|P0|2 hrs|
|6.4|Implement `propagateNameCorrection`|Update entity name across all related tables|P1|3 hrs|
|6.5|Add full JSON export|Port `exportAllSheetsJSON()` — export all 17+ tables|P1|2 hrs|
|6.6|Add import template generation|Port `generateImportTemplateCSV()` for all entity types|P1|2 hrs|
|6.7|Add bill integrity hash (SHA256)|Generate hash in billing snapshot for tamper detection|P2|1 hr|

**Estimated Time: 14-16 hours**

---

### PHASE 7: Caching \& Performance (1-2 Days)

**Goal:** Response time parity with GAS

|#|Task|Details|Priority|Effort|
|-|-|-|-|-|
|7.1|Add `node-cache` in-memory cache|Cache products, areas, users with 120s TTL|P1|2 hrs|
|7.2|Add cache invalidation on writes|Clear relevant cache on POST/PUT/DELETE|P1|2 hrs|
|7.3|Optimize MasterSheet grid query|Add SQL indexes on date, customerId, productId|P1|2 hrs|
|7.4|Add response compression (gzip)|Express compression middleware|P2|30 min|
|7.5|Add connection pooling|SQLite WAL mode + connection pool|P2|1 hr|

**Estimated Time: 8-10 hours**

---

### PHASE 8: Architecture Refactor (3-5 Days)

**Goal:** Maintainable, modular codebase

|#|Task|Details|Priority|Effort|
|-|-|-|-|-|
|8.1|Split `serve-local-v7.js` into modules|Create route files matching GAS structure: `routes/customers.js`, `routes/subscriptions.js`, etc.|P1|8 hrs|
|8.2|Create service layer|Separate business logic from route handlers (mirror GAS service pattern)|P1|12 hrs|
|8.3|Create database access layer (DAL)|Centralized DB queries with prepared statements|P1|8 hrs|
|8.4|Add request validation middleware|Validate required fields, types, ranges on all POST/PUT|P1|4 hrs|
|8.5|Add structured error handling|Consistent error response format with error codes|P1|3 hrs|
|8.6|Add API documentation (OpenAPI/Swagger)|Document all 196 endpoints|P2|4 hrs|

**Estimated Time: 36-40 hours**

---

### PHASE 9: Testing \& Health (2-3 Days)

**Goal:** Self-testing capability matching GAS systemTestRunner

|#|Task|Details|Priority|Effort|
|-|-|-|-|-|
|9.1|Create `/api/health` endpoint|Test database connectivity, verify all tables, check scheduled tasks|P1|3 hrs|
|9.2|Create `/api/system/function-test`|Port `testFunctionComprehensive()` — validate all endpoints respond|P1|4 hrs|
|9.3|Add automated test suite (Jest)|Unit tests for all service functions|P1|8 hrs|
|9.4|Add integration tests|API endpoint tests with test database|P2|8 hrs|
|9.5|Create test report generation|Port `generateFullFunctionTestReport()` concepts|P2|3 hrs|

**Estimated Time: 24-28 hours**

---

### PHASE 10: Production Hardening (2-3 Days)

**Goal:** Production-ready deployment

|#|Task|Details|Priority|Effort|
|-|-|-|-|-|
|10.1|Implement salary generation|Calculate monthly salary from duty logs + delivery counts|P2|4 hrs|
|10.2|Add tracking heatmap endpoint|Port GAS `getHeatmapData()`|P2|2 hrs|
|10.3|Add `applyTemplateToCustomer` endpoint|Create subscriptions from template|P2|2 hrs|
|10.4|Implement customer portal frontend|Port GAS `external\_portal/index.html`|P2|6 hrs|
|10.5|Add change detection in delivery routes|Show NEW/QTY\_CHANGE/OFF vs yesterday|P2|3 hrs|
|10.6|Add rate limiting|Express rate-limit middleware|P2|1 hr|
|10.7|Add CORS configuration|Proper origin restrictions|P2|30 min|
|10.8|Add HTTPS/TLS|SSL certificate setup|P2|1 hr|

**Estimated Time: 18-22 hours**

---

## IMPLEMENTATION TIMELINE SUMMARY

|Phase|Name|Duration|Effort|Dependencies|
|-|-|-|-|-|
|**Phase 0**|Emergency Fixes|1 day|5 hrs|None|
|**Phase 1**|Missing Endpoints \& Wiring|2 days|15 hrs|Phase 0|
|**Phase 2**|Database Unification|3 days|24 hrs|Phase 0|
|**Phase 3**|Auth \& Security|3 days|20 hrs|Phase 2|
|**Phase 4**|Automated Triggers|2 days|15 hrs|Phase 2|
|**Phase 5**|MasterSheet Grid Parity|4 days|28 hrs|Phase 1, 2|
|**Phase 6**|Smart Import Hardening|2 days|16 hrs|Phase 2|
|**Phase 7**|Caching \& Performance|2 days|10 hrs|Phase 2|
|**Phase 8**|Architecture Refactor|5 days|40 hrs|Phase 1-7|
|**Phase 9**|Testing \& Health|3 days|28 hrs|Phase 8|
|**Phase 10**|Production Hardening|3 days|22 hrs|Phase 8|

### 

### 10-PHASE IMPLEMENTATION PLAN

### Phase	Focus	Duration

### Phase 0	Emergency bug fixes (8 items)	1 day

### Phase 1	Missing endpoints + wiring	2 days

### Phase 2	Database unification (SQLite only)	3 days

### Phase 3	Auth \& security	3 days

### Phase 4	CRON/automated triggers	2 days

### Phase 5	MasterSheet grid parity	4 days

### Phase 6	Smart Import hardening (Levenshtein)	2 days

### Phase 7	Caching \& performance	2 days

### Phase 8	Architecture refactor (split monolith)	5 days

### Phase 9	Testing \& health dashboard	3 days

### Phase 10	Production hardening	3 days

### 

### Total Estimated Effort: **~220 hours** (28 working days / ~6 weeks)

### Recommended Execution Order:

```
Phase 0 (Day 1)
  ↓
Phase 1 + Phase 2 (Days 2-6, parallel)
  ↓
Phase 3 + Phase 4 (Days 7-11, parallel)
  ↓
Phase 5 + Phase 6 + Phase 7 (Days 12-17, parallel)
  ↓
Phase 8 (Days 18-22)
  ↓
Phase 9 + Phase 10 (Days 23-28, parallel)
```

**With parallelization: ~4 weeks for full parity**

---

## APPENDIX A: 32 DUPLICATE ROUTES TO REMOVE

```
/api/alerts
/api/areas
/api/areas/:id
/api/auth/check-role
/api/auth/invalidate-cache
/api/auth/session
/api/auth/user-map
/api/billing/generate
/api/billing/payment
/api/config/:key
/api/customers
/api/customers/:id
/api/customers/:id/ledger
/api/customers/:id/location
/api/deliveries
/api/marketing/request
/api/mastersheet/summary
/api/products
/api/products/:id
/api/subareas
/api/subscriptions/:id/day-qty
/api/subscriptions/:id/override
/api/subscriptions/:id/override/:date
/api/subscriptions/:id/pause-range
/api/subscription-templates/:id
/api/suppliers
/api/suppliers/payments
/api/tracking
/api/users
/api/users/:email
/api/whatsapp/send
/api/whatsapp/templates
```

## APPENDIX B: ALL 22 DATABASE TABLES (GAS SHEETS → SQLite TABLES)

|#|GAS Sheet Name|SQLite Table|Row Count|Status|
|-|-|-|-|-|
|1|Customers|customers|Variable|✅ Exists|
|2|Subscriptions|subscriptions|Variable|✅ Exists|
|3|Daily\_Deliveries|deliveries|Variable|✅ Exists|
|4|Products|products|~10-50|✅ Exists|
|5|Areas|areas|~5-20|✅ Exists|
|6|SubAreas|subareas|~10-50|⚠️ Check|
|7|Users|users|~10-30|✅ Exists|
|8|Monthly\_Bills|bills|Variable|✅ Exists|
|9|Payments|payments|Variable|✅ Exists|
|10|Calendar\_Overrides|calendarOverrides|Variable|⚠️ Check|
|11|Change\_Requests|requests|Variable|✅ Exists|
|12|Suppliers|suppliers|~5-20|✅ Exists|
|13|Supply\_Log|supplyLogs|Variable|✅ Exists|
|14|Routes|routes|~5-20|⚠️ Check|
|15|Duty\_Log|dutyLogs|Variable|✅ Exists|
|16|Alerts|alerts|Variable|✅ Exists|
|17|Audit\_Log|auditLog|Variable|❌ Missing|
|18|Reconciliation\_Log|reconciliationLog|Variable|⚠️ Check|
|19|Import\_Log|importHistory|Variable|✅ Exists|
|20|Location\_Log|tracking|Variable|✅ Exists|
|21|WhatsApp\_Events|whatsappEvents|Variable|⚠️ Check|
|22|Sub\_Templates|subscriptionTemplates|~5-10|⚠️ Check|
|23|Staff\_Attendance|staffAttendance|Variable|⚠️ Check|
|24|Error\_Log|errorLog|Variable|✅ Exists|
|25|Billing\_Snapshots|billingSnapshots|Variable|⚠️ Check|

---

## APPENDIX C: GAS GOOGLE SHEETS ACCESSED

The GAS system uses **20+ Google Sheets** as its database:

**Core Data:** Customers, Subscriptions, Products, Areas, SubAreas, Users
**Operational:** Daily\_Deliveries, Calendar\_Overrides, Monthly\_Bills, Payments, Billing\_Snapshots
**Supply Chain:** Suppliers, Supply\_Log
**Workflow:** Change\_Requests, Routes, Sub\_Templates
**Tracking:** Duty\_Log, Staff\_Attendance, Location\_Log
**System:** Audit\_Log, Alerts, WhatsApp\_Events, Error\_Log, Import\_Log, Reconciliation\_Log, Test\_Report, Error\_Details, Dashboard

---

*END OF DOCUMENT*
*Generated: February 14, 2026*
*Total GAS Functions Cataloged: 210+*
*Total Real App Routes Cataloged: 196*
*Total Issues Identified: 39*
*Total Phases: 11 (0-10)*
*Estimated Implementation: ~220 hours / 4-6 weeks*

