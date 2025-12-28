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
- 95% of onboarding attempts with demo-data enabled complete demo-data creation within 30 seconds in a standard demo environment.
- Demo data is identifiable and removable via both CLI and Admin UI cleanup methods.
- No demo data is created unless explicitly opted-in.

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
