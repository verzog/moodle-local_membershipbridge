# SOAP-only (ATS bridge) — setup checklist and tests

For a site that talks to iMIS **only through the ATS `wsmoodle.asmx` SOAP bridge**
(*Connection provider = ATS SOAP bridge*), with the direct iMIS REST API **not**
used for pushes or enrolment. It answers the practical question: *will it work on
SOAP settings alone, out of the box, if the settings match?*

Short version: **yes for sending results** (completions and scores) once the WSDL,
AuthToken and member-ID source are right — but **three things are not covered by
SOAP settings alone**, called out in §1. Companion guides: `SETUP.md` (full
setup), `TESTING.md` (how to test safely, including against production),
`CHANGEOVER-CHECKLIST.md` (SCCA's own go-live runbook).

All plugin settings are under *Site administration → Plugins → Local plugins →
Membership Bridge*.

---

## 1. What SOAP-only covers (and what it does not)

| Feature | How it goes out | Works on SOAP settings alone? |
|---|---|---|
| Course completion push | SOAP `MoodleUpdate` | **Yes** — pure outbound |
| Quiz score push | SOAP `CreateActivity` (MOODLENOTE) | **Yes** — pure outbound |
| Module completion note (opt-in, off by default) | SOAP `CreateActivity` | **Yes** — pure outbound |
| Activity score note (opt-in, off by default) | SOAP `CreateActivity` | **Yes** — pure outbound |
| Enrolment sync | SOAP `SendNewOrdersToMoodle` | **Partly** — see the callback note below |
| Cancellation sync | SOAP `SendCancelledOrdersToMoodle` | **Partly** — see the callback note below |
| Group sync | SOAP `UpdateMoodleGroups` | **Partly** — see the callback note below |
| **Tutorial group sync** | **REST only** | **No** — needs the REST settings even on a SOAP site |
| REST registration sync | REST only (*Sync provider = Direct REST API*) | **No / not applicable** to SOAP |

Three things to remember:

1. **Tutorial group sync is REST-only, always.** It ignores the *Connection
   provider* setting and talks to the iMIS REST API directly
   (`classes/task/sync_tutorial_groups.php`). It is **off by default**, so a SOAP
   site that never turns it on is unaffected — but if you ever want it, you must
   fill in the REST connection settings as well, even though everything else is
   SOAP.

2. **The enrolment / cancellation / group *syncs* are not self-contained in this
   plugin.** Under SOAP the plugin *calls* `SendNewOrdersToMoodle`,
   `SendCancelledOrdersToMoodle` and `UpdateMoodleGroups` on the ATS middleware;
   the actual enrol/unenrol/group change is then performed by **ATS calling back
   into Moodle's own web service** (the vendor mechanism described in
   `VENDOR-ARCHITECTURE.md`). So the Moodle-side settings being correct is not
   enough on its own — the ATS→Moodle callback (Moodle web-service endpoint,
   token and service account) must also be configured on the ATS side.
   *(This mechanism is documented in `CHANGEOVER-CHECKLIST.md` §C/§D and was proven
   end to end on dev — it is not a guess. What varies per environment is whether the
   callback is wired and reachable: confirm `REST_ENDPOINT`, the token and the service
   account for the Moodle you are using.)* Sending results (completions/scores) has no
   such dependency — it is one-way outbound.

3. **Credit type and value are not sent over SOAP.** `MoodleUpdate` carries
   `type = Completion` and an empty `value`; iMIS derives the CEU from the product
   on its side. The *Default credit type* and *Credit value course field* settings
   are kept for backward compatibility but are **not transmitted** on the SOAP
   record (`classes/imis_client.php`, `update_activity_record()`).

---

## 2. Required settings for SOAP

| Setting (label) | Config key | Needed? | Notes |
|---|---|---|---|
| Connection provider | `transport` | Yes | Set to **ATS SOAP bridge** (`soap`); it is the default |
| Sync provider | `sync_provider` | Yes | Leave **blank** (follow the connection provider) or set to the SOAP bridge |
| ATS SOAP bridge WSDL URL | `wsdl_url` | **Yes** | The only field the "is it configured?" check looks at |
| ATS API AuthToken (`MO-xxxxxx`) | `auth_token` | **Yes, in practice** | Injected on every call; without it writes fault (§4.2) |
| Service endpoint override | `service_endpoint` | Recommended | Guards against the WSDL address trap (§4.1) |
| Member ID source | `imis_id_source` | **Check it** | Default is *username*; must match the field your SSO keys on (§4.9) |
| Member ID format | `imis_id_format` | Optional | *Digits only* skips non-numeric IDs (admin/test accounts) |
| Web service timeout | `ws_timeout` | Optional | Defaults to 30s; bounds how long a slow endpoint can block cron |
| SOAP success ResultCodes | `soap_success_result_codes` | Advised | Blank = only Exceptions fail; set to catch no-ops (§4.3) |
| Default credit type | `credit_type` | Not used by SOAP | Not transmitted on `MoodleUpdate` (§1 note 3) |
| Credit value course field | `credit_field` | Not used by SOAP | Not transmitted on `MoodleUpdate` (§1 note 3) |

What you do **not** need for SOAP-only sending: *REST base URL*, *REST username*,
*REST password*, the `rest_col_*` column mappings, the *Registrations IQA*. (You
*do* need the REST settings if you turn on the tutorial group sync — §1 note 1.)

---

## 3. Before you connect — avoid surprise writes

**Entering the connection details turns writes on immediately.** As soon as the
WSDL + AuthToken are saved, these are **on by default**: *Push course completions*,
*Push quiz scores*, the three *Sync … on login* settings, and the three nightly
sync tasks. On the next login or cron run the plugin will start writing to iMIS.

So, in order:

1. Decide what you are ready to send. Untick anything you are not ready for
   **before** you enter the WSDL and AuthToken.
2. Point at a staging/sandbox endpoint first if you have one, or use the
   *Push course id overrides* setting to redirect a staging course to a safe
   course id (`moodleid=imisid` per line).
3. Enter the connection details and run the read-only checks in §5 first.
4. Turn each write back on as you verify it.

The opt-in writes (*Push activity completions*, *Push activity scores*, tutorial
group sync, REST registration sync) stay **off** until you choose them, and the two
sync-from-REST features start in **dry-run** mode.

---

## 4. Landmines (things to be aware of / remember)

### 4.1 The WSDL `soap:address` trap
PHP's `SoapClient` sends requests to the endpoint embedded *inside* the WSDL
(`<soap:address location="...">`), **not** the host you downloaded the WSDL from. A
staging WSDL can quietly advertise a production address. Set the **Service endpoint
override** (`service_endpoint`) to force requests where you intend, and always
confirm the **effective endpoint** before any live write — both the connection test
and the CLI test print it (§5).

### 4.2 "Configured" does not mean "will succeed"
The internal check only verifies the **WSDL URL** is set. With a WSDL but **no
AuthToken**, the plugin still considers itself configured and still *queues* pushes
and login syncs — they then fail in cron with `noauthtoken` and retry with backoff.
The only calls that work without the token are `GetBridgeSettings` (the
connectivity check) and the by-token profile lookup. **Set the AuthToken.**

### 4.3 Silent no-ops are not caught by default
*SOAP success ResultCodes* is blank out of the box, which means only a populated
`Exception` in the response is treated as a failure — an unexpected `ResultCode`
is **not**. This is the shape of the old "returns success but lands nothing" bug.
Enter the real ATS success code(s) so a bad ResultCode is flagged as a failure in
the audit log and the task retries.

### 4.4 The `MoodleUpdate` completion contract
The completion record must be `type = Completion` with an empty `value`; any other
`type` (e.g. a credit type like `CEU`) returns success but writes nothing. The
plugin hard-codes the correct shape, so this is handled — listed here only so it is
not "fixed" back. Status is upper-cased to the ATS vocabulary (`COMPLETE`,
`INPROGRESS`, `PASS`, `FAIL`).

### 4.5 Scores never touch the completion record
Quiz and activity scores are written as append-only `MOODLENOTE` records, never
`MoodleUpdate`, so a quiz re-attempt after completion can never overwrite the
course's `COMPLETE` status or final grade. Only a course-completion event writes
the canonical record. (Design invariant — do not route a score through
`MoodleUpdate`.)

### 4.6 Course number sent is the numeric Moodle course id
`MoodleUpdate`'s `productID` is the **numeric Moodle course id**, which iMIS maps to
its product via the `MOODLE_PRODUCTS` lookup — **not** the course idnumber or
shortname. Use *Push course id overrides* to make a staging course report as the id
iMIS already holds history for.

### 4.7 Tutorial groups need REST (repeat of §1 note 1)
If *Enable tutorial group sync* is on but the REST settings are blank, the task logs
"REST connection not configured; skipping" and does nothing.

### 4.8 Enrolment sync depends on the ATS callback (repeat of §1 note 2)
The plugin triggering the sync is not the same as users being enrolled: ATS calls back
into Moodle's web service to do the enrol. This mechanism is documented in
`CHANGEOVER-CHECKLIST.md` §C/§D and was proven on dev, so it is not in doubt — what to
confirm per environment is that the callback is wired and reachable (`REST_ENDPOINT`,
token, service account, and the two network allowlists in `DEV-TEST-GATES.md` §3).

### 4.9 Member ID source default may not match your SSO
The default is *username*. If your SSO (e.g. SAML2) matches members on **ID
number**, set *Member ID source* to **ID number** so the ID sent to iMIS is the one
that actually identifies the member. Mismatched here = records pushed against the
wrong or no contact.

### 4.10 The dev TLS switch must never reach production
A `config.php`-only switch (`$CFG->local_membershipbridge_insecure_tls = true;`)
turns off iMIS certificate checking for dev servers and paints a **red banner** on
the settings page. Fine on a dev box; never on production.

---

## 5. Test / checks list

Work top to bottom. The read-only checks (A) are safe against any environment,
production included. Do not move to the write checks (B) until A is clean.

### A. Read-only pre-flight (no data written)

- [ ] **A1 — Connectivity + effective endpoint.** Run the read-only CLI test and
  confirm the endpoint printed is the one you intend (not production from a staging
  WSDL — §4.1):
  ```bash
  php local/membershipbridge/cli/test_connection.php
  ```
  Expect the effective endpoint line, then a `GetBridgeSettings` dump with no fault.
- [ ] **A2 — AuthToken / credentials.** Re-run against a known member ID to exercise
  a *secured* call (`MoodleGetUserProfile`), which proves the AuthToken works:
  ```bash
  php local/membershipbridge/cli/test_connection.php --imisid=<valid member ID>
  ```
  Expect the member's profile and "Connectivity and credentials (AuthToken)
  verified." A `noauthtoken` or auth fault here means §4.2.
- [ ] **A3 — Settings sanity.** *Connection provider* = ATS SOAP bridge; *Sync
  provider* blank or SOAP; WSDL + AuthToken set; *Member ID source* matches your SSO
  (§4.9); *SOAP success ResultCodes* set (§4.3); dev TLS banner **not** showing on
  production (§4.10).
- [ ] **A4 — Writes you are not ready for are off** (§3): check the *Automatic sync*
  and *Scheduled task* toggles before the first cron run.

### B. Controlled write checks (one record at a time)

Do these on staging, or on production with *Push course id overrides* pointing a
single test course at a safe id. Watch the **Integration audit log** (on the plugin
settings page, or `admin/log.php`) after each.

- [ ] **B1 — Manual completion push.** Use the manual *push completion* control on
  the Sync page (`admin/sync.php`) for one test member + course. Confirm one
  `MoodleUpdate` logged as success, and the completion appears in iMIS against the
  right contact and product.
- [ ] **B2 — Manual score / note push.** Use the manual push-note control for one
  member. Confirm a `CreateActivity` (MOODLENOTE) logged as success and visible in
  iMIS, and that it did **not** change the completion record (§4.5).
- [ ] **B3 — Back-fill dry run → execute** for one course:
  ```bash
  php local/membershipbridge/cli/backfill.php --course=<ID>            # dry run: lists, writes nothing
  php local/membershipbridge/cli/backfill.php --course=<ID> --execute  # queues; cron then sends
  ```
  Confirm the dry-run count looks right before `--execute`, then run cron and check
  the log.
- [ ] **B4 — Event-driven push.** As a test learner, complete the course / submit a
  graded quiz, run cron (`php admin/cli/cron.php` or the adhoc runner), and confirm
  the queued push landed:
  ```bash
  php admin/cli/adhoc_task.php --execute
  ```
- [ ] **B5 — Failure is recorded as failure.** Temporarily set a wrong AuthToken (on
  staging) and confirm the push is logged as an **error** and retried — not logged as
  success. Restore the token afterwards.

### C. Sync checks (only if you use enrolment / group sync)

- [ ] **C1 — ATS callback is live** (§4.8): confirm the ATS→Moodle web-service
  endpoint, token and service account are configured on the ATS side **before**
  relying on enrolment sync.
- [ ] **C2 — Single-member sync (the safe test).** Do the first live sync for **one**
  member from the manual Sync page (`admin/sync.php`), **not** the scheduled task:
  enter the test member's ID and run Enrolments / Cancellations / Groups. The page
  requires a member ID, confirms before it writes, and passes that one ID through
  (`sync_orders($id)` and friends), so only that member is touched. Confirm the
  expected member is enrolled / suspended in the mapped course (check the Moodle logs
  for the `user_enrolment_created` cluster).
- [ ] **C3 — Full (all-user) sync — site-wide write, not a per-member test.** The
  scheduled tasks sync **every** user (`sync_orders(null)` and friends), so run them
  only when you intend a full sync; on production treat this as a site-wide write
  needing approval:
  ```bash
  php admin/cli/scheduled_task.php --execute='\local_membershipbridge\task\sync_enrollments_task'
  php admin/cli/scheduled_task.php --execute='\local_membershipbridge\task\sync_cancellations_task'
  php admin/cli/scheduled_task.php --execute='\local_membershipbridge\task\sync_groups_task'
  ```
- [ ] **C4 — Tutorial groups (REST, only if wanted):** this needs the REST settings
  even on a SOAP site (§4.7), and defaults to dry run. See `SETUP.md` §6.

### D. Developer / CI checks (when changing the plugin)

- [ ] **D1 — Unit tests** for the SOAP path and helpers:
  ```bash
  vendor/bin/phpunit --filter local_membershipbridge
  ```
  (`tests/imis_client_test.php` covers the SOAP contract, endpoint override, result
  parsing and payload shapes.)
- [ ] **D2 — Coding standards** clean (no warnings):
  ```bash
  ../moodle-plugin-ci/vendor/bin/phpcs local/membershipbridge
  ```
- [ ] **D3 — CI green** on the branch before release (see `.github/workflows/`).

---

## 6. Quick answer to "SOAP only, OOB, if the settings match?"

- **Sending results (completions + scores):** yes — self-contained and one-way, once
  **WSDL + AuthToken + Member ID source** are correct and you have confirmed the
  **effective endpoint**.
- **Enrolment / cancellation / group sync:** the Moodle side works on SOAP settings,
  but end-to-end enrolment also needs the **ATS→Moodle callback** configured on the
  ATS side (§4.8).
- **Tutorial groups:** no — REST-only, needs the REST settings even here (§4.7).
