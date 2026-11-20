# Changelog

## 3.5.0 (2026-11-20)

Privacy, data-minimisation and form abandonment release, straight from 3.3.0. Every change is config-controlled: `payload: 'full'`, `failedPayload: 'full'`, `piiMode: 'plain'` and `trackAbandon: false` reproduce the v3.3.0 payload, apart from the fixes marked *.

Privacy and payload (the 3.4.0 changes made on the other listeners):

- `event` is the first key in every push
- New `piiMode`: `'plain'` (default), `'hashed'` (email and phone only as SHA-256) or `'none'` (no contact data)
- Hashed mode waits up to `hashWaitMs` (300 ms) for the hash, so an instant submit still carries it
- `rawFields` accepts an array as an allowlist, e.g. `['form_fields[service]']`
- New `formNameField` (default `'form_name'`): the value of a Hidden field with that ID is sent as `form_name`. Only this one hidden input is read; other hidden inputs are still ignored
- New `failedPayload: 'minimal'` (default): failed events carry no contact data, hashes or field values, only field names, count and reason
- New `payload: 'lean'` (default): no `ec_attribution` object, compact attribution keys, no `form_url` (GA4 has `page_location`), no blank keys, `ec_tracker_version` and `ec_dedupe_basis` only with `debug: true`
- Keys left by an earlier push are reset before the next push, so GTM variables never read another form's values
- In `hashed` and `none` mode the thank-you recovery copy holds no plain contact data and lives in sessionStorage only
- Heartbeat adds `ec_pii_mode` and `ec_abandon`; `status()` lists the new options
- \* API key, secret, access/auth token, CSRF and nonce fields are always redacted (v3.3.0 could put a hidden-by-CSS API key field into `ec_name` and `ec_raw_fields`)
- \* With PII consent denied, the name and address keys added in v3.3.0 are removed too

Form abandonment:

- New `elementor_form_abandon` event when a started form is left unsubmitted: `ec_abandon_stage` (`before_submit` or `after_error`), `ec_abandon_field`, `ec_fields_completed`, `ec_fields_total`, `ec_form_step` (multi-step forms), `ec_time_on_form_s`, and `ec_detection_method` (`pagehide`, `visibility_hidden` or `spa_route`)
- Never carries field values, contact keys, hashes or raw fields, in any privacy mode
- At most one abandon per form per page load; none after a success, while a submit is waiting for its result, or with analytics consent denied
- A success after a tab-switch abandon carries `ec_resumed: true`
- New options `trackAbandon` (default `true`) and `abandonOnHidden` (default `true`)

Fixes:

- \* A success that arrives with no field values (for example Elementor's `submit_success` without a tracked submit click) no longer borrows another form's stored data. v3.3.0 credited it to the last form stored on the page, or dropped it as a duplicate of that form. It now uses the stored record only when it belongs to the same form, otherwise a minimal payload with the form's own ID, index and position
- \* A thank-you page now recalls only a form that was submitted. v3.3.0 could fire a success for a form that was only typed into
- \* `form_url` is never sent in lean mode. It is kept with `payload: 'full'`

## 3.3.0 (2026-11-06)

Rebuilt from the universal tracker v3.3.0. Existing event names and keys are unchanged, so current triggers and variables keep working.

- `ec_first_name`, `ec_last_name`, `ec_company`, `ec_street`, `ec_city`, `ec_region`, `ec_postal_code` and `ec_country`
- Phone validation to E.164, with `defaultCountryCode` and `countryCodeField`
- Consent queue: events raised while analytics consent is denied replay when it is granted
- First and last touch attribution with click IDs
- Failure diagnostics: `ec_submit_attempt`, `ec_time_to_submit_s`, `ec_fast_submit`, `ec_failed_fields`
- `strictSuccess` to drop inferred successes
- `rawFields` and `redactFields`. The GTM file now ships `rawFields: false`, so `ec_raw_fields` is off unless you turn it on
- Password, card, SSN and IBAN style field names are always stripped

## 3.0.1

Initial standalone Elementor Pro release prepared for public GitHub publishing.

### Included

- Elementor Pro-only confirmation-render-based tracking.
- `elementor_form_success` and `elementor_form_failed` dataLayer events.
- First-interaction event: `ec_form_interaction`.
- Load diagnostic event: `ec_tracker_initialized`.
- Consent detection for Google Consent Mode v2, OneTrust, and Cookiebot.
- `window.EC_FORM_CONSENT_CHECK` override hook.
- PII redaction when PII consent is denied.
- Optional SHA-256 hashing for normalized email and phone values.
- Duplicate success suppression using a 5-minute session dedupe ledger.
- SPA route-change rescanning.
- GTM Custom HTML paste-ready file and raw JavaScript file.

### Privacy hardening

- Debug logging defaults to disabled.
- Dedupe runs after PII redaction.
- Analytics-denied consent prevents event firing and storage writes.
- PII-denied consent redacts both stored and in-memory recall data.

### Fixed before public release

- Corrected heartbeat tracker version reference for the Elementor standalone.
- Removed `<script>` wrapper from the raw `.js` file.
- Added form-level Elementor error checking to the `pagehide` fallback guard.
