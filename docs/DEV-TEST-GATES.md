# Final dev-test gates

A focused pre-flight for the final pre-production dev test: a **Catalyst-maintained
copy of production Moodle** paired with the **dev iMIS**, run while ASI's IQA
API-endpoint block is in effect. It complements `CHANGEOVER-CHECKLIST.md` §S (staging
rehearsal), §R (registration sync) and §T (tutorial groups) — read those for the full
procedure; this is the short list of things that bite *this* test specifically.

> Keep real hostnames, tokens and service-account names in the internal runbook, **not**
> in this repo. The placeholders below (`<dev-imis>`, `<staging-moodle>`, …) stand in
> for them.

Work top to bottom. Gates 1–3 are about not writing to the wrong place; gates 4–6 are
the checks this round of testing surfaced.

## 1. Stop the prod copy writing to production (before its first cron run)

A copy of production Moodle carries production's `local_membershipbridge` settings, and
every push toggle defaults **on** — so its first cron run can write to **production
iMIS/ATS**. It is a managed host, so **Catalyst** pins the settings in the staging
`config.php` to the **dev** iMIS/ATS and blocks mail, before cron runs:

```php
$CFG->forced_plugin_settings['local_membershipbridge'] = [
    'wsdl_url'         => '<dev ATS WSDL>',
    'service_endpoint' => '<dev ATS .asmx endpoint>',   // force even if prod leaves it blank
    'auth_token'       => '<dev ATS token>',
    'rest_base_url'    => 'https://<dev-imis>',
    'rest_username'    => '<dev service account>',
    'rest_password'    => '<dev service-account password>',
];
$CFG->noemailever = true;   // the copy holds real member emails
```

If they cannot force these, do **not** let cron run. Managed hosts may offer no shell —
ask Catalyst to enable *Run now* for scheduled tasks (needs *Path to PHP CLI*), or to run
named tasks / the CLI back-fill on request.

## 2. Endpoint alignment — both directions point at the test pair

- [ ] **Inbound (iMIS → Moodle):** the dev iMIS `MOODLE_SETTINGS` `REST_ENDPOINT` +
  `WEBSERVICE_TOKEN` point at the **Catalyst staging** Moodle
  (`https://<staging-moodle>/webservice/rest/server.php`) — not a personal dev box, and
  never production. `REST_ENDPOINT` is the real gate (§D).
- [ ] **Outbound (Moodle → iMIS):** the Moodle plugin's REST/WSDL settings point at the
  **dev** iMIS/ATS (gate 1).
- [ ] SSO URLs in `MOODLE_SETTINGS` confirm which iMIS instance the bridge is wired to.

### 2.1 `MOODLE_SETTINGS` quick-reference (the ATS-side repoint)

The keys the ATS bridge reads from its iMIS General Lookup, for repointing a bridge to
the test pair. Full detail and the gotchas are in `CHANGEOVER-CHECKLIST.md` §D and
`VENDOR-ARCHITECTURE.md`; real URLs and the token live in the runbook, not here.
`GetBridgeSettings` does **not** return `REST_ENDPOINT` or the token, so check those in
the lookup table directly.

| Key | What it is | Repoint action |
|---|---|---|
| `REST_ENDPOINT` | the write gate (enrol/unenrol callback) | **test** Moodle `/webservice/rest/server.php`; verify first |
| `WEBSERVICE_TOKEN` | token for that endpoint (secret) | a token on the **test** Moodle service account |
| `COURSE_URL` | course-link pattern only — not the gate | test Moodle `/course/view.php?id=` |
| `FN_CORE_USER_GET_USERS` | → `core_user_get_users` | verify, not transposed |
| `FN_CORE_USER_CREATE_USERS` | → `core_user_create_users` | verify |
| `FN_CORE_USER_UPDATE_USERS` | → `core_user_update_users` | verify |
| `FN_ENROL_MANUAL_ENROL_USERS` | → `enrol_manual_enrol_users` | verify |
| `FN_ENROL_MANUAL_UNENROL_USERS` | → `local_membershipbridge_cancel_enrolment` | verify (suspend-not-unenrol) |
| `GROUP_IQA_NAME` | empty → `UpdateMoodleGroups` no-op | keep empty (groups via REST) |
| `IQA_FOLDER_NAME` / `CONTACT_DATA_IQA` | bridge IQA folder / contact IQA | point at the test iMIS paths |
| `LOGIN_URL` / `*_NOT_AUTHORIZED_URL` | SSO pass-through URLs | test, if SSO in scope; confirms dev-vs-prod |
| `ROLE_ID` / `AUTH_MODE` / `ACTIVITYTYPE` | `5` / `saml2` / `MOODLE` | keep |
| `ALLOW_UPDATE_USERS` | `FALSE` | keep (mind the existing-user test) |
| `API_DELAY_MILLISECONDS` / `DEFAULT_TWO_DIGIT_COUNTRY` | `250` / `AU` | keep |
| `SSO_URL_PARAM` / `SSO_COURSEID_PARAM` / `IMIS_LOGIN_URL_PARAM` | `wstoken` / `id` / `doRedirect` | keep |
| `COOKIE_DOMAIN` / `COOKIE_NAME` / `XMLRPC_ENDPOINT` | `imiscloud.com` / `NA` / `NA` | keep |

Order: change `REST_ENDPOINT` **first** and confirm it reads the test Moodle (not
production), then `WEBSERVICE_TOKEN`, then `COURSE_URL` and the SSO URLs. A `COURSE_URL`
pointing at production is the usual tell that a bridge was cloned from prod — but it is
**not** the write gate, so it never makes a sync safe on its own; `REST_ENDPOINT` does.

## 3. Two new network allowlists

Because the Catalyst host has never talked to the dev bridge before, both legs are new:

- [ ] **ATS/iDMS egress IP → allowed on the Catalyst WAF** for
  `/webservice/rest/server.php`, or the inbound callback is blocked with a host-layer
  **403** before it reaches Moodle (§D).
- [ ] **Catalyst staging egress IP → allowed on the dev ATS `wsmoodle` bridge**, or the
  copy's outbound SOAP pushes/syncs fail with **ResultCode 2 / "WebService Access is
  denied"** (§D).
- [ ] Verify reachability **from the ATS/iDMS host**: `curl -v <REST_ENDPOINT>` should
  return HTTP 200 with `<EXCEPTION>invalidtoken</EXCEPTION>`.

## 4. REST auth uses a dedicated service account — not a person's login

- [ ] The *REST username / password* are a **dedicated iMIS service account**
  (`RemoteService` + least-privilege roles), **never** a person's login.

Why it matters, and why now: a personal login breaks the moment that person's password
is reset or MFA is enforced — which is exactly ASI's current recommended remediation for
the security event — and repeated failed password grants trip iMIS's **login rate
limiter** and look suspicious to monitoring during an active investigation. It also
attributes every integration write to that person in iMIS Change History.

How to check: in the plugin **audit log**, a `token` operation that errors with
`HTTP 400: The user name or password is incorrect … <someone@…>` shows the account in
use — confirm it is the service account, not a staff member. Also confirm the service
account is **excluded** from any Staff-site MFA that would break the password grant.
(Refs: `DIRECT-REST-ARCHITECTURE.md` §4; `CHANGEOVER-CHECKLIST.md` §T1/§R1.)

## 5. The registrations IQA must include cancelled rows

- [ ] The registrations IQA returns **active *and* cancelled** registrations, each with a
  `Status` (blank = active; a cancelled code, default `C`, = cancelled).
- [ ] **Active rows must be blank, not the word "Active".** The status match is a
  case-insensitive *substring* test against the *Cancelled status codes* setting
  (`reg_cancelled_codes`, default `C`). The word "Active" contains a `c`, so an IQA that
  returns "Active" for active rows would read them as **cancelled** and suspend them.
  Return an **empty** `Status` for active, and a value containing the code (e.g. `C`, or
  `Cancelled`) for cancelled — and match whatever iMIS actually emits to the setting.
- [ ] **Do not map iMIS's active-registration flag to `IsActiveRegistration` / `IsActive`.**
  A row whose `IsActiveRegistration` is **false** is skipped *before* its status is ever
  checked (`registration_sync.php`), so a cancelled registration that iMIS flags inactive
  is **ignored, not suspended** — the opposite of what you want. Leave that column **out**
  of the IQA (or use it only to drop rows you never want processed, e.g. voided ones), and
  drive active-vs-cancelled off `Status` alone.

Why: the registration sync suspends a member only when their rows for a course are
**present and all cancelled**; a member with **no rows at all is left alone**
(`classes/registration/registration_sync.php`). So an **active-only** IQA never suspends
a cancellation — the member stays enrolled, and a "0 suspensions" dry run looks clean
while actually being blind to cancellations.

Test it correctly: pick a member whose registrations **for the mapped course are all
cancelled** — no remaining active registration for that course. The sync aggregates by
(member, course) and keeps anyone with an active row enrolled, so cancelling just one of
several for the same course *should* leave them enrolled; testing that case would wrongly
look like a failure. With registration dry-run **off**, re-run the cancellation sync and
read the task report → confirm that member is **suspended** (grades/completion kept). A
genuinely all-cancelled member left enrolled points to the IQA being active-only (no
cancelled rows surfaced — `CHANGEOVER-CHECKLIST.md` §R1).

## 6. IQA reads work under ASI's endpoint block

ASI has blocked four endpoints (`Query`, `QueryService`, `Content`, `ContentService`);
**GET-based IQA (`GET /api/iqa?QueryName=…`) still works**. The plugin uses only
GET-by-name IQA plus `/api/Activity` and GenericEntity reads — none of the blocked four.

- [ ] In the audit log, the `GET /api/iqa?QueryName=…` reads are **success**.
- [ ] Tell the error types apart: `HTTP 403` on a read = the ASI block; `HTTP 0: The URL
  is blocked` = **Moodle's own cURL security** (check `rest_base_url` and Site admin →
  Security → HTTP security → blocked hosts / allowed ports), **not** ASI; `HTTP 0:
  timed out` = transient reachability.
- [ ] Know exactly what is protected. A **detected** failure (an HTTP error, or an
  unreadable / non-JSON body) makes the read **throw**, and a **completely empty** read
  **aborts** — neither changes anything. But a *successful* `200` carrying a **silently
  incomplete** row set is **not** detected: group reconciliation could then remove members
  whose rows were dropped (the removal guard only blocks a removal of **10+** that is also
  over the guard %, so a smaller group can still be emptied), and cancellation could
  suspend a member whose active row was omitted. So during the outage treat a clean-looking
  but short result with suspicion — don't assume every short read is harmless.

## 7. Direct REST provider — staging validation sequence

Gates 1–6 are for the **SOAP (ATS bridge)** path. This section is the counterpart for
validating the **Direct iMIS REST** provider on staging — the end state that retires ATS
(`DIRECT-REST-ARCHITECTURE.md`; go-live runbook is `CHANGEOVER-CHECKLIST.md` §R). Prove it
here, then cut over by flipping the settings and switching the iDMS push off.

### 7.0 Config and pre-reqs

- [ ] **REST base URL** = the iMIS **site root** (e.g. `https://<dev-imis>`), **no** `/api`.
- [ ] **REST username / password** = a **dedicated** iMIS REST service account
  (`RemoteService` + least privilege) — gate 4; confirm the iMIS API **licence** position.
- [ ] **Member ID source = ID number**.
- [ ] **Registrations IQA** set, returning active **and** cancelled rows (gate 5), *Available
  via REST API*, no required prompts; `MoodleCourseLookup` IQA + `MOODLE_PRODUCTS` rows in place.
- [ ] **Sync provider = Direct iMIS REST API** (so the read-only checks below exercise REST;
  Transport can stay SOAP until 7.B, since the sync provider is independent of pushes).
- [ ] Start safe: push toggles **off**, both dry-runs **on**.

### 7.A Read-only / auth (safe on any environment)

- [ ] **A1 — token + a read:** `php local/membershipbridge/cli/test_rest.php` → proves the
  `POST /token` password grant works for the service account and a `GET` returns.
- [ ] **A2 — registrations IQA reachable:** *Test connection* (manual sync page) with a member
  ID → lists that member's rows over `GET /api/iqa`. (Test connection runs on the **Sync
  provider**, so it only exercises REST once 7.0 set it to Direct REST API — otherwise it tests
  SOAP.) An HTTP 400 shows iMIS's reason (filter still prompting, not *Available via REST API*,
  or a mistyped path).
- [ ] **A3 — reads succeed under the ASI block:** audit log shows `GET /api/iqa` = success
  (gate 6). `403` = ASI block; `HTTP 0: URL is blocked` = Moodle cURL security.

### 7.B Outbound push — the upsert (controlled, staging only)

Set **Transport = Direct iMIS REST API**, *Push completions* on. Use the *Push completion*
test on `admin/sync.php`, and watch the audit log for the HTTP verbs.

- [ ] **B1 — update existing:** push for a member who **already has** a `MOODLE` row for that
  course → `GET /api/Activity` (find) then **`PUT /api/Activity/{SEQN}`** → confirm in iMIS the
  existing row was updated, **no duplicate**. (This proves the §11 `PUT` contract on your iMIS.)
- [ ] **B2 — create new:** push for a member with **no** row → **`POST /api/Activity`** → one row.
- [ ] **B3 — idempotent:** repeat B1 and B2 → still exactly one row each (per-(contact,course)
  lock + find-before-create).
- [ ] **B4 — score is separate:** push a quiz/activity score → `POST /api/Activity` MOODLENOTE
  (`Note2 = score`); the `MOODLE` completion row is **unchanged** (the invariant).
- [ ] **B5 — confirm the §11 edges for your iMIS:** `PRODUCT_CODE` population (today `UF_1`
  course id is always sent; on update the existing row's `PRODUCT_CODE` is preserved, not
  re-resolved), and whether credit columns are needed (`rest_col_*`). Compare a REST-written
  row against a SOAP/vendor-written one for parity.

### 7.C Inbound registration pull — dry-run, then live

Sync provider is already **Direct REST API** (set in 7.0); keep *Registration sync: dry run* **on**.

- [ ] **C1 — enrol dry-run:** run the enrolment sync (or a one-member manual sync) → report
  shows would-create / would-enrol **small** (staging already holds most accounts/enrolments),
  unmapped events are only non-Moodle, **no** "status not recognised" lines, no surprise suspensions.
- [ ] **C2 — cancel dry-run:** with cancelled (`C`) rows in the IQA (gate 5), the cancellation
  sync shows the right members would be **suspended** (all-cancelled), active ones untouched.
- [ ] **C3 — go live:** dry-run **off**, run again → spot-check a new registrant enrolled
  (account created if needed: `saml2`, `idnumber` = iMIS ID), a cancelled member **suspended**
  (grades/completion kept), and a re-registration **reactivated** without a second welcome email.
- [ ] **C4 — safety:** confirm empty-read abort, the suspension guard (% + floor), and the
  `EndDate` look-back behaviour.

### 7.D Groups (if in scope)

- [ ] Tutorial group sync is already REST regardless of transport — dry-run then live per
  `CHANGEOVER-CHECKLIST.md` §T. (`GROUP_IQA_NAME` stays empty so the ATS group path is a no-op:
  one writer.)

### 7.E Cutover readiness (retire ATS)

- [ ] Only once 7.B + 7.C pass: **switch the iDMS push off** so **one** system enrols, keep
  Direct REST. Don't run both.
- [ ] **Rollback** is config-only: set Sync provider explicitly to **ATS SOAP bridge**, or
  clear the Registrations IQA, and re-enable the iDMS push. *Same as connection provider* only
  rolls back if Transport is **also** returned to SOAP — while Transport is REST it still
  resolves to REST, leaving registration writes on (the two-writer trap).
- [ ] **Welcome email** (`CHANGEOVER-CHECKLIST.md` §R4): decide per course before the first full
  sync, which can enrol many at once.

> Why this is worth doing: direct REST deletes the failure class you hit on SOAP — no inbound
> `WEBSERVICE_TOKEN` to delete, no ATS↔Moodle callback, no WSDL/endpoint or dev→prod-ATS tangle.
> Inbound becomes a Moodle-side pull, so nothing calls into Moodle.

## Reading the results

- A **success** row in the audit log means the HTTP call worked, **not** that an event
  code mapped to a course. Read the **dry-run / task report** for `no Moodle course
  mapped` skips — important given the dev-iMIS vs prod-copy course-id question.
- Watch **both** logs: the plugin audit log (outbound pushes) **and** Moodle's
  web-service / event logs (inbound create/enrol, which bypass the plugin log).
- Dry-run everything first; confirm records land **in iMIS**, not just a green audit row
  (set *SOAP success ResultCodes* so a bad `ResultCode` counts as a failure).

## Run log

### 2026-12-08 — Staging SOAP end-to-end pass

Catalyst staging Moodle (prod copy) paired with the upgraded dev iMIS. SOAP transport
exercised from the plugin's manual sync page; all paths confirmed:

| Check | Result |
|---|---|
| Completion push → iMIS (`MoodleUpdate`) | pass |
| Score note → iMIS (`MOODLENOTE`) | pass |
| New order → create **new** user + enrol (`SendNewOrdersToMoodle`) | pass |
| New order → enrol **existing** user, no create-collision strand | pass (2nd order) |
| Cancellation → suspend, data kept (`SendCancelledOrdersToMoodle`) | pass |
| Group sync (`UpdateMoodleGroups`) | pass |
| Idempotent re-sync (already-sent order not re-pushed) | pass |

Two gotchas cost real time — note them for prod cutover:

1. **The inbound token must be on the hand-built service, not the plugin's own.** The ATS
   `WEBSERVICE_TOKEN` was on the plugin's locked **Membership bridge** service (only
   `get_completions_since` + `cancel_enrolment`), so `core_user_create_users` returned
   `webservice_access_exception` however many functions were added to **ATS iMIS Bridge**.
   The function list is edited on the hand-built service; the token must also be issued on
   **that** service (§C). Capabilities (incl. ★ `webservice/rest:use`) live on the account's
   **role**, never on the service's function list.
2. **The target course must exist and be mapped in Moodle before its orders flow.** ATS
   resolves each order's product to a Moodle course by ID number (e.g. `DERM_OCT26`). No
   course, or an unmatched ID number, means nothing to enrol into. Launch sequence: create +
   map the Moodle course first, then let its orders sync.

Parity decision 3 (existing user + new order) passed: core create throws on an existing
user, but ATS's get-then-create/enrol sequencing enrolled into the second course without
stranding — the old vendor outage pattern did **not** recur.

Still outstanding from this run: move the inbound service account off **Manager** to a
least-privilege role before go-live; keep **one writer** per course (don't run SOAP orders
and the REST registration pull against the same courses).

### 2026-12-08 — Staging REST registration-pull validation + two vendor blockers

Direct REST transport exercised against the upgraded dev iMIS (the staging instance). Authentication,
the registrations IQA read, and the registration pull end-to-end all pass; two
environment-side blockers are logged for the vendors, neither a plugin fault.

| Check | Result |
|---|---|
| REST auth (OAuth password grant → bearer token) | pass (service account) |
| Registrations IQA read, all pages | pass |
| Registration pull dry-run: read → map → enrol logic → report, no writes | pass |
| Course mapping by **ID number** (same basis as SOAP) | pass |
| Parameterised lookup IQA (`&Parameter=` prompt) | fail — HTTP 400 on upgraded iMIS |
| REST call from the Catalyst staging server | fail — HTTP 500 (egress IP) |

Findings, for prod cutover:

1. **Authenticate with the dedicated service account, not a named user login.** The pull uses
   the iMIS service account; a named user login (even a valid one) is the wrong choice and
   muddied diagnosis. Error-code map, since iMIS does not return a clean 401: a bad credential
   on the token grant is **HTTP 400 "username or password is incorrect"**, while **HTTP 500
   "unexpected exception"** means the request failed *before* the auth check — so a 500 never
   means the account or password is wrong.

2. **Parameterised IQA calls return HTTP 400 on the upgraded iMIS.** Any `/api/iqa` call that
   carries an `&Parameter=` prompt (the course-lookup IQAs) returns 400, while the unprompted
   registrations IQA succeeds — the upgrade changed prompt handling or dropped the prompt.
   Workaround in place: **Course mapping = ID number**, so the pull resolves codes to Moodle
   course ID numbers locally and never calls the lookup IQA. Revisit IQA mapping only once
   the iMIS integrator confirms the correct query and prompt on the upgraded iMIS.

3. **The Catalyst staging server's egress IP is not accepted by the dev iMIS.** The identical
   request + service account succeeds from another server, but the Catalyst server gets HTTP
   500 *before* the auth check (see the error-code map above). Catalyst egresses from a pool;
   its staging egress IPs were supplied to the iMIS integrator for allow-listing on the staging iMIS, framed as a
   network/allow-list request. Re-test the connection once applied.

Still outstanding: the Catalyst REST path is blocked until the iMIS integrator allow-lists the staging
egress IPs; confirm the parameterised-IQA course lookup is not needed in prod (ID-number
mapping covers it). One-writer rule still stands — don't run SOAP orders and the REST
registration pull against the same courses.

### 2026-12-10 — ASI API-block advisory reviewed; plugin endpoints clear

ASI Tech Alert update ("API Access Blocked", under investigation, no patch yet) blocks the
**Query**, **QueryService**, **Content** and **ContentService** endpoints; GET-based IQA
queries continue to work. The plugin's REST calls use only `GET /api/iqa`, `/api/Activity`,
a custom entity panel (e.g. `/api/MoodleTutorialGroup`) and `/token` — none on the blocked
list, and the `/api/iqa` read was confirmed working on 2026-12-08. **No plugin change needed.**

This is separate from the two REST blockers above: the Catalyst egress-IP **500** (a caller
allow-list) and the parameterised-IQA **400** (a bad request from a renamed/changed lookup
IQA, not an endpoint block). If being thorough, confirm ATS's middleware doesn't itself rely
on the blocked endpoints for the SOAP path — an ATS-internals question, outside this plugin.

### 2026-12-14 — Staging SOAP per-contact pass (after connection fix); SSO isolated to the staging instance

Catalyst staging Moodle (prod copy) + upgraded dev iMIS. The SOAP per-contact path was
re-confirmed end-to-end after a connection-target fix; the nightly-batch timeout root cause
was found; and the SSO failure was narrowed to a staging-only instance problem.

**SOAP per-contact flow — all pass**

| Check | Result |
|---|---|
| Test connection (`GetBridgeSettings`) + `MoodleGetUserProfile` | pass |
| New order → enrol (`SendNewOrdersToMoodle`, `NumOrders 1`) | pass |
| Cancellation → suspend, data kept (`SendCancelledOrdersToMoodle`) | pass (confirmed **Suspended**) |
| Group sync (`UpdateMoodleGroups`) | pass |
| Completion push idempotent / score note | pass (re-confirmed) |

Findings, for prod cutover:

1. **Connection target, not credentials.** An enrol create returned Moodle `invalidtoken`
   because the ATS→Moodle callback was pointed at the **old dev Moodle**, where that
   `WEBSERVICE_TOKEN` doesn't exist — not a bad token. Repointing `MOODLE_SETTINGS`
   (`REST_ENDPOINT` / `COURSE_URL`) at the Catalyst staging Moodle cleared it. `CourseURL`
   in `GetBridgeSettings` is the quick tell of which Moodle a bridge is wired to.

2. **DEV-refresh left production values in `MOODLE_SETTINGS`.** After the dev iMIS DB refresh,
   SSO URLs (`LOGIN_URL`, `*_NOT_AUTHORIZED_URL`) still pointed at the production SSO site,
   which broke `GetBridgeSettings` / ATS reads with a 404. SAML metadata is unchanged by a
   refresh (per ASI), but `MOODLE_SETTINGS` and the SSO URLs must be re-pointed to DEV.
   Correcting them returned `ResultCode 0`.

3. **Nightly all-users batch times out at ~60s even with `ws_timeout = 300`.** The SoapClient
   *response read* is bounded by PHP `default_socket_timeout` (default 60s), not the plugin's
   stream-context timeout or `connection_timeout`. `SendNewOrdersToMoodle` with an empty
   `contactId` processes the **whole cohort** in one call, and against a fresh prod-copy with
   no `MOODLE` receipts the unsynched-orders anti-join returns the maximum rows — worst case.
   Single-contact sync and Test connection are unaffected. Fix options: raise
   `default_socket_timeout` in the Catalyst **CLI** php.ini, or add a one-line
   `ini_set('default_socket_timeout', $timeout)` in the client constructor (today it sets only
   the stream-context timeout + `connection_timeout`). The durable fix for the backlog is the
   REST registration pull (§7), which chunks instead of one giant call.

**SSO (SAML) — isolated to the staging instance**

Staging SSO fails with the saml2 generic error page (`samlref`), but the **identical account
and identical saml2 config log in successfully on production** — so it is not a data, config,
or user problem. Established from a `config_plugins` (`auth_saml2`) dump diff plus matching
`{user}` rows on both sites:

- Match is on **`idnumber ← UNIQUEID`** (not email). `idpattr = UNIQUEID`,
  `mdlattr = idnumber`; the prod SAML query aliases `vBoCsContact.ID AS UNIQUEID`, so
  **UNIQUEID is the iMIS contact/member ID**. The `Username` attribute (`vBoUser.UserId`) is
  not the match key. (Earlier email/idnumber-mismatch guesses were wrong — both accounts are
  identical: `username 22366`, `idnumber 22366`, `auth saml2`.)
- The two saml2 configs are identical except `duallogin` (staging `3` / prod `2`) and plugin
  **version** (staging newer) — both about login *initiation*, not matching.
- The ACS receives and consumes the assertion; the failure is **post-consumption**.

Leading suspect: **SimpleSAMLphp session state lost across staging's containers**
(`tempdir = /tmp/simplesaml`; staging is multi-container ECS). If the login starts on one
container and the ACS response lands on another with no shared session store / no sticky
sessions, the in-flight state is lost → this error. Secondary: the newer auth_saml2 version on
staging (the `Undefined property: $testendpoint` warning). **Production SSO is unaffected** —
parked; a note went to Catalyst (samlref detail, container/session handling, version align).

Data / go-live items surfaced:

- **Anonymised dev emails.** An empty email blocks `core_user_create_users`
  (`Email address is invalid`). Non-issue at prod cutover — production iMIS holds real emails.
  Residual edge: a genuine duplicate email → `email already exists` on create.
- **SSO requires an iMIS web login.** The SAML query's `INNER JOIN vBoUser ON ContactMaster = ID`
  means only contacts with a `vBoUser` login release a `UNIQUEID`; a member without one cannot
  SSO. Confirm with the iMIS integrator that every member who must log in is returned by that query, given
  iMIS Cloud's login storage.
- **`TOP 10000 ORDER BY ID`** in the SAML query is a latent ceiling: beyond 10k web-login
  contacts, high-ID members fall off the list. Fine today; raise with the iMIS integrator.
- **Rotate the dev inbound `WEBSERVICE_TOKEN`** — it was echoed in ATS error output during this
  run (vendor error text always includes the token).

Still outstanding: raise `default_socket_timeout` (Catalyst) so the nightly batch completes, or
clear the backlog via the REST registration pull once the staging egress IPs are allow-listed
(ASI); Catalyst to confirm production keeps SAML session state across containers (sticky sessions
/ shared store) and runs the production auth_saml2 version; rotate the exposed dev token.
One-writer rule still stands.
