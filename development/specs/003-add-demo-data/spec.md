# Feature Specification: Full Healthcare Demo Data

**Feature Branch**: `003-add-demo-data`  
**Created**: 2025-12-31  
**Status**: Draft  
**Input**: User description: "Examine the frappe-bench/apps/healthcare/setup folder and use as a template for a full demo data set"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Seed realistic demo data via Onboarding (Priority: P1)

An administrator can run an optional onboarding step that populates the site with a realistic dataset (practitioners, patients, schedules, service units, lab templates, therapy types, clinical procedures, prescriptions, appointments, encounters, inpatient records, lab tests, vitals, medication orders and sample attachments).

Why this priority: This delivers immediate value to new deployments and evaluators by providing realistic content for demos, QA and training.

Independent Test: Run the onboarding action (modal or CLI) and verify the presence of N practitioners, M patients, and the expected supporting items.

Acceptance Scenarios:
1. Given a fresh site, when an admin runs the demo-data onboarding step, then at least 3 practitioners and 5 patients are created, and sample attachments are added (tagged `demo_data`).
2. Given demo data already exists and `force=false`, running the step returns a skipped result and does not create duplicates.
3. Given demo data exists and `force=true`, running the step recreates or refreshes the demo dataset and re-tags records.

---

### User Story 2 - Safe cleanup of demo data (Priority: P1)

An administrator can remove only demo-created records by running a cleanup action; the cleanup reports candidates in dry-run mode and only deletes when explicitly confirmed.

Why this priority: Enables safe teardown of demo data without impacting real production data.

Independent Test: Run cleanup dry-run and assert returned candidates include the seeded Patients/Practitioners/Files; then confirm deletion when `confirm=true`.

Acceptance Scenarios:
1. Given demo data tagged with `demo_data`, when admin runs cleanup with `dry_run=true`, then the service returns a candidate list but performs no deletions.
2. Given `dry_run=false` and `confirm=true`, cleanup deletes demo files and doctypes that were tagged, and removes associated Tag Link rows.

---

### User Story 3 - CLI and automated workflows (Priority: P2)

Developers can run the seeder from bench (`.specify/scripts/bash/create-new-feature.sh` or `bench execute` wrapper) as part of CI or local developer setup.

Independent Test: Execute the provided bench wrapper or script and validate it creates the same set of records as onboarding.

Acceptance Scenarios:
1. The seeder runs non-interactively and returns a summary JSON of created/ skipped resources.
2. The seeder respects `invite_users` flag (no portal invites during tests by default).

---

### Edge Cases

- Running seeder on a site with missing configuration (no `Appointment Type` or `Medical Department`) should skip related records and not fail the run.
- If some records already exist, seeder must be idempotent unless `force=true`.
- Large sites: seeder must respect reasonable limits and avoid heavy background jobs; mark as optional for production.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST provide a server-side `create_demo_data(create_attachments, force, invite_users)` method callable from onboarding and CLI.
- **FR-002**: Seeder MUST tag all created records and files with the tag `demo_data` so they are discoverable for cleanup.
- **FR-003**: Seeder MUST be idempotent when `force=false` and return `{"skipped": true, ...}` if demo tag already exists.
- **FR-004**: Seeder MUST accept `force=true` to recreate or refresh demo data.
- **FR-005**: Seeder MUST accept `invite_users` and default to `False` when running in test contexts.
- **FR-006**: System MUST provide `cleanup_demo_data(dry_run, confirm)` that enumerates and optionally deletes tagged demo records and attachments.
- **FR-007**: Seeder MUST avoid creating records dependent on missing configuration (e.g., skip appointments if no `Appointment Type`) and log skipped categories.
- **FR-008**: Provide a bench/CLI wrapper script for non-interactive execution that outputs JSON summary.
- **FR-009**: Onboarding UI MUST expose the demo-data step as optional with a modal for the three options (`create_attachments`, `force`, `invite_users`).

### Key Entities *(include if feature involves data)*

- **Patient**: demographic attributes (first_name, last_name, dob, sex, email, mobile), status (Active).
- **Healthcare Practitioner**: name, department, schedule, consulting charges.
- **Practitioner Schedule**: day, time ranges for appointments.
- **Patient Appointment**: patient, practitioner, date/time, appointment_type, duration.
- **Healthcare Service Unit**: name, type, allow_appointments.
- **Lab Test Template**: test name, code, rate, normal ranges.
- **File**: attachments created and linked to Patient; must be tagged.
- **Tag Link**: tag rows linking `demo_data` to created documents.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: After running seeder (non-force) on a fresh site, at least 3 practitioners and 5 patients exist and are tagged `demo_data`.
- **SC-002**: `cleanup_demo_data(dry_run=true)` returns candidates including the same patient/practitioner counts created by the seeder.
- **SC-003**: Re-running seeder with `force=false` returns skipped result if demo tag present; with `force=true` it recreates or refreshes records.
- **SC-004**: Running the seeder with `invite_users=false` must not create website user records or send invites (especially during tests).
- **SC-005**: The onboarding UI shows an optional step labeled "Create Demo Data (optional)" with a modal containing the three options.

---

## Assumptions

- Reasonable defaults are acceptable for demo values (names, charges, rates) and must be documented in `specs/003-add-demo-data/assets`.
- Demo data is intended for dev/test/demo sites only, not production. Cleanup removes only records tagged `demo_data`.
- Onboarding visibility is limited to `Healthcare Administrator` and `System Manager` roles.

## Test Plan / Acceptance Tests

1. Fresh-site smoke: Run the server-side `create_demo_data` method (see developer guide at `specs/003-add-demo-data/implementation.md`) and assert returned JSON contains expected counts (>=5 patients, >=3 practitioners).
2. Dry-run cleanup: Call `cleanup_demo_data(dry_run=True)` and assert candidates include created patients and files.
3. Confirm deletion: Call `cleanup_demo_data(dry_run=False, confirm=True)` and assert tagged docs and files removed and Tag Link rows cleaned.
4. Onboarding UI: Open Module Onboarding > Healthcare and verify the optional demo step appears and the modal controls send the expected args.
# Add demo data to Healthcare onboarding

**Summary**

Add an optional step to the Healthcare app onboarding flow to create realistic demo data. This step is opt-in and, when chosen, populates the site with example records (patients, practitioners, appointments, imaging orders) plus small sample imaging attachments to help new users explore the app without manual setup.

**Background & Why**

New adopters learning the Healthcare app often need sample data to understand flows (patient intake, appointment scheduling, imaging orders). Providing an opt-in demo-data step during onboarding accelerates evaluation, training, and demos.

**Actors**

- System Administrator (user running onboarding)
- New user evaluating the app

**User Value**

- Faster evaluation and training with realistic sample records
- Reduced manual setup time for demo environments

**User Scenarios & Testing**

1. Happy path: Admin runs onboarding, selects "Create demo data", completes onboarding, and sees 5 demo patients, 3 practitioners, 8 appointments, and 4 imaging orders present in lists and sample dashboards. At least 2 imaging orders include small example attachments.
   - Test: After onboarding completes, search for demo patient names and verify counts and attachments.

2. Opt-out path: Admin runs onboarding, leaves "Create demo data" unchecked, completes onboarding. No demo records or attachments are created.
   - Test: Confirm no demo patients, practitioners, appointments, imaging orders, or attachments exist after onboarding.

3. Idempotence path: Re-running demo-data creation detects existing demo markers/tags and does not create duplicate entities.
   - Test: Re-run demo creation and assert no duplicate demo entities are present.

4. Partial failure / rollback: If creation fails mid-way, the system either rolls back created demo data or surfaces a clear partial-failure state with remediation steps.
   - Test: Simulate a failure and verify rollback or clear error reporting with remediation guidance.

**Functional Requirements (testable)**

1. Onboarding UI: Present an optional checkbox/toggle: "Create demo data (sample patients, appointments, imaging orders, and sample images)" with a short description. Default: unchecked.
   - Acceptance: Toggle exists and defaults to off.

2. Demo dataset contents: When chosen, create the following minimum dataset:
   - 5 Patients with distinct names, DOBs, and contact fields.
   - 3 Practitioners with specialties.
   - 8 Appointments spread across the practitioners and patients within upcoming 30 days.
   - 4 Imaging Orders linked to at least 2 patients and referencing at least one practitioner per order.
   - At least 2 imaging orders include small example attachments (e.g., PNG or small DICOM sample files).
   - Acceptance: Counts, relationships, and attachments match the above after creation.

3. Demo marker (tag-based): Use the app's tagging system to attach a consistent tag `demo_data` to every created demo record and attachment (no schema changes required to individual DocTypes).
   - Acceptance: All demo records and attachments are queryable by the `demo_data` tag.

4. Non-destructive default: No demo data or attachments are created unless the admin opts in during onboarding.
   - Acceptance: If toggle is off, nothing is created.

5. Idempotent behavior: Demo creation is idempotent; before creating records the process checks for existing `demo_data` tags and skips creation for already-present demo entities.
   - Acceptance: Re-running produces no duplicates.

6. Cleanup path (CLI + Admin UI): Provide both a CLI command (for automated resets) and an Admin UI action (for non-technical admins) to remove all demo data and attachments by deleting entities tagged with `demo_data`.
   - Acceptance: Both cleanup methods remove demo-tagged records and attachments and are documented.

7. Minimal performance impact: Demo creation should complete quickly (target under 30 seconds for the dataset above in a typical demo environment).
   - Acceptance: Creation completes within the target time in a demo environment.

8. Error handling: On any failure, surface a clear error and ensure system is left in a consistent state or marked for manual cleanup.
   - Acceptance: Errors are reported and documented with remediation guidance.

**Assets**

- Include small example imaging files under `specs/003-add-demo-data/assets/` (if available). If attachments cannot be bundled, document how to download or reference lightweight sample files for demos.

**Success Criteria**

- Users can opt-in to create demo data during onboarding and see the dataset and sample attachments immediately after onboarding.
-- 95% of onboarding attempts with demo-data enabled complete demo-data creation within 30 seconds in a standard demo environment (implementation target: <30s in a single-node demo environment; actual times may vary).
- Demo data is identifiable and removable via both CLI and Admin UI cleanup methods.
- No demo data is created unless explicitly opted-in.

## Clarifications — Decisions

The product-level clarification questions have been resolved as follows (responses provided by product):

- **Q1 — Invite behavior default**: **B — Default OFF (recommended)**
   - Decision: `invite_users` defaults to `False` unless explicitly enabled by the admin. The onboarding modal will show the "Invite users" option unchecked by default. Seeder and CLI defaults respect this.

- **Q2 — Attachments distribution**: **B — Reference external hosted samples**
   - Decision: Small sample attachments will be hosted externally. The implementation guide (`specs/003-add-demo-data/implementation.md`) documents download URLs and fallback behavior. The repository will not include binary sample files to keep repo size small.

- **Q3 — Appointment creation default**: **B — Only create appointments if site has required config**
   - Decision: The seeder will only create appointments when required site configuration (appointment types, schedules) exists; otherwise it will skip appointments and log skipped categories. No separate `create_appointments` flag will be added to the onboarding modal.

**Key Entities**

- Patient: name, dob, contact, tags (includes `demo_data`)
- Practitioner: name, specialty, tags (includes `demo_data`)
- Appointment: patient_id, practitioner_id, datetime, tags (includes `demo_data`)
- Imaging Order: patient_id, practitioner_id, order_type, status, tags (includes `demo_data`)
- Attachment: file reference, mimetype, tags (includes `demo_data`)

**Assumptions**

- The Healthcare app supports tagging of records and attachments.
- The onboarding flow can present an optional step and trigger server-side creation with sufficient permissions.
- Small sample attachments are permissible in the demo repository or can be hosted externally.

**Dependencies**

- Onboarding module extensibility.
- Tagging system available for DocTypes and attachments.
- Storage for sample attachments (local or external host).

**Acceptance Criteria (summary)**

- Onboarding shows an optional "Create demo data" toggle (default off).
- When opted-in, the dataset and small attachments described above are created and tagged with `demo_data`.
- Re-running demo creation does not create duplicates.
- Admin can remove demo data via both CLI and Admin UI cleanup.

**Implementation Notes (for planners)**

- Use the existing tagging system to avoid schema changes.
- If attachments are included, keep them small and documented; provide fallback to metadata-only if storage is constrained.

**Spec Author**: automated-spec-bot
