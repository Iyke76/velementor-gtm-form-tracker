# Elementor Pro GTM Form Tracker

Confirmation-render-based form tracking for Elementor Pro forms in Google Tag Manager.

This standalone tracker fires dataLayer events when Elementor Pro forms produce an observable success signal, render a validation failure, redirect after a valid submit attempt, or are started and then left unsubmitted. It is built for GTM, GA4, server-side GTM, Meta CAPI, and Google Enhanced Conversions workflows where button-click tracking is too noisy.

## Why this exists

Most form tracking is wired to a submit button click or a thank-you page view.

Click tracking counts validation failures, repeated clicks, and rage clicks. Thank-you-page tracking can count refreshes, direct visits, and bookmarked URLs. This script watches Elementor Pro's actual form behavior so the dataLayer event is closer to a real form outcome.

## Files

| File | Use case |
| --- | --- |
| `elementor-form-tracker.js` | Raw JavaScript for GitHub, CDN, or custom hosting. Do not wrap this file in another `<script>` tag when loading by URL. |
| `elementor-form-tracker.gtm.html` | GTM Custom HTML paste-ready version. Includes the `<script>` wrapper. |

## Events

The tracker pushes these events to `window.dataLayer`:

```text
elementor_form_success
elementor_form_failed
elementor_form_abandon
ec_form_interaction
ec_tracker_initialized
```

### Success event

`elementor_form_success` fires when the script detects one of these success paths:

- Elementor `submit_success` jQuery event
- `.elementor-message-success`
- Inline confirmation render
- Form removal or replacement after submit
- Page redirect via `pagehide` within the submit window
- Same-domain thank-you URL recall when a recently submitted form was stored

### Failure event

`elementor_form_failed` fires when Elementor renders an observable validation failure after the visitor has interacted with the form.

By default (`failedPayload: 'minimal'`) a failed event carries no contact data, hashes or field values. It keeps the form metadata, `ec_detection_method`, `ec_failed_fields` (field names only) and `ec_failed_field_count`.

### Abandon event

`elementor_form_abandon` fires when a visitor started a form and left without submitting it. See [Form abandonment](#form-abandonment).

### Diagnostic events

`ec_form_interaction` fires once per form after the first real input. It carries metadata only, no PII.

`ec_tracker_initialized` fires once per page load so you can confirm the script loaded before a test submission.

## Payload example

Default settings (`piiMode: 'plain'`, `payload: 'lean'`):

```js
{
  event: "elementor_form_success",
  ec_name: "Jane Doe",
  ec_email: "jane@example.com",
  ec_phone: "+15551234567",
  form_cta: "Send",
  form_platform: "elementor",
  form_position: "top",
  form_index: 1,
  form_id: "a1b2c3d",
  ec_event_id: "uuid-v4",
  ec_detection_method: "confirmation_event",
  ec_submit_attempt: 1,
  ec_time_to_submit_s: 42,
  ec_fast_submit: false,
  ec_first_source: "google",
  ec_first_medium: "cpc",
  ec_last_source: "google",
  ec_last_medium: "cpc",
  ec_click_id: "Cj0K...",
  ec_click_id_type: "gclid"
}
```

- `event` is always the first key.
- Empty values are left out. `form_url` is not sent (GA4 already records the page as `page_location`). `ec_tracker_version` and `ec_dedupe_basis` are only sent with `debug: true`.
- `payload: 'full'` restores the v3.3.0 key set, including `form_url`, the `ec_attribution` object, `ec_first_landing`, `ec_first_referrer`, `ec_first_ts` and `ec_time_to_submit_ms`.
- With `rawFields: true`, `ec_raw_fields` is added with every captured field and its `_bucket` classification. Pass an array instead (`rawFields: ['form_fields[service]']`) to send only those fields. Elementor field keys are the input names, `form_fields[<field ID>]`.
- With `hashPii: true`, `ec_email_sha256` and `ec_phone_sha256` are added.
- If the form has a **Hidden** field with the ID `form_name`, its default value is sent as `form_name`. A stable label per form purpose keeps GTM triggers working when a form is rebuilt and gets a new ID.
- `ec_resumed: true` is added to a success that follows a tab-switch abandon on the same page load (see Form abandonment).
- Before each push, keys left in the dataLayer by an earlier push that this payload does not set are reset to `undefined`, so a GTM variable never reads another form's values.

When PII consent is denied, contact keys, hashes and raw fields are removed and `ec_pii_redacted: true` is added.

## Privacy modes

`piiMode` controls contact data in the payload:

| Mode | Payload | Browser storage |
| --- | --- | --- |
| `plain` (default) | Normalized name, email, phone and address keys, as in v3.3.0 | Full form copy in localStorage and sessionStorage for thank-you page recall |
| `hashed` | No plain contact keys. Email and phone only as `ec_email_sha256` / `ec_phone_sha256` | sessionStorage only, with choice fields, allowlisted fields and the hashes. No plain contact data |
| `none` | No contact keys and no hashes | sessionStorage only, no contact data |

In `hashed` mode the tracker waits up to `hashWaitMs` (300 ms) for the hash before pushing, so an instant submit still gets its hashes. In `hashed` and `none` mode without a `rawFields` allowlist, `ec_raw_fields` keeps only select, radio and checkbox values.

Recommended for GA4-connected setups that do not need plain contact data in the browser:

```js
window.EC_FORM_CONFIG = {
  piiMode: 'hashed',
  rawFields: ['form_fields[service]', 'form_fields[location]'],
  strictSuccess: true
};
```

## Form abandonment

`elementor_form_abandon` shows who started a form and left without submitting, which field they stopped on, how far they got and how long they spent. **It never sends what was typed**: no field values, contact keys, hashes or raw fields, in any privacy mode.

- **Started** means a visitor typed into, picked or autofilled a field. Focus alone does not count. Hidden, honeypot, reCAPTCHA, password and redacted fields, and the `form_name` field, are not counted.
- **Exit signals**: the page being left (`pagehide`), the tab going hidden (`visibility_hidden`, on by default because mobile browsers often skip `pagehide` when the app is closed), or an SPA route change to another path (`spa_route`). The first signal wins, and each form sends at most one abandon per page load.
- **Never fires** when the form was not started, a success already fired, a submit is still waiting for its result (redirect in progress), or analytics consent is denied.
- **Stages**: `before_submit` (never submitted) or `after_error` (submitted, hit a validation error, then left).
- Multi-step forms send `ec_form_step`, the step the visitor left on.
- If the visitor switches tabs (abandon fires with `visibility_hidden`), comes back and submits on the same page load, the success carries `ec_resumed: true`.

```js
{
  event: "elementor_form_abandon",
  form_id: "a1b2c3d",
  form_name: "quote_request",
  form_platform: "elementor",
  form_position: "top",
  form_index: 1,
  ec_detection_method: "pagehide",
  ec_abandon_stage: "before_submit",
  ec_abandon_field: "form_fields[phone]",
  ec_fields_completed: 2,
  ec_fields_total: 5,
  ec_form_step: 1,
  ec_time_on_form_s: 47,
  ec_event_id: "uuid-v4"
}
```

`ec_abandon_field` is the last field the visitor focused or filled, using the same key as `ec_failed_fields`. `ec_form_step` is only sent for multi-step forms.

Turn it off with `trackAbandon: false`. Set `abandonOnHidden: false` to ignore tab switches (fewer false positives from people who come back, but some mobile exits are missed). With tracking on, nothing changes in your container until you add a trigger for the new event. Do not send abandons to Google Ads or Meta as conversions.

## Quick start in GTM

1. Open Google Tag Manager and create a **Custom HTML** tag.
2. Paste the full contents of `elementor-form-tracker.gtm.html`.
3. Trigger it on **All Pages (Page View)**, or **Consent Initialization** if your consent setup needs the tracker early.
4. Create a **Custom Event** trigger with regex `^elementor_form_(success|failed)$`, or event name `elementor_form_success` for leads only.
5. Create Data Layer Variables for the keys you need (`form_id`, `form_name`, `ec_detection_method`, `ec_event_id`, `ec_email`, `ec_phone`, ...).
6. Attach your GA4, Google Ads, Meta or server-side GTM tags to the trigger.
7. For abandonment, add a second Custom Event trigger on `elementor_form_abandon` and a GA4 event tag named `form_abandon` (see GA4 reporting).
8. Preview, submit a real test form, confirm one `elementor_form_success`, then publish.

Retire any old click or thank-you trigger for the same form, otherwise each lead is counted twice.

## Platform notes

- Field keys are the Elementor input names (`form_fields[name]`, `form_fields[email]`), so they match the field IDs in the form editor.
- Hidden inputs are not collected, except the one Hidden field whose ID matches `formNameField` (default `form_name`).
- Elementor Pro multi-step forms are supported; abandon events report the step the visitor left on.
- Uses its own storage key `ec_elementor_form_data`. Safe alongside other standalone listeners; do not run it on the same page as the universal tracker.

## Loading as raw JavaScript

If you host `elementor-form-tracker.js` yourself, load it like this:

```html
<script src="https://your-domain.example/elementor-form-tracker.js"></script>
```

Do not use `elementor-form-tracker.gtm.html` as a hosted JavaScript file. It is only for GTM Custom HTML paste-in use.

## Configuration

Edit the config block at the top of the GTM file, or define `window.EC_FORM_CONFIG` before the raw `.js` loads.

| Option | Default | What it does |
| --- | --- | --- |
| `debug` | `false` | `[EC]` console logs. Testing only |
| `piiMode` | `'plain'` | `'plain'`, `'hashed'` or `'none'`. See Privacy modes |
| `hashPii` | `false` | Add SHA-256 hashes of email and phone (HTTPS only). Forced on by `piiMode: 'hashed'` |
| `hashWaitMs` | `300` | Hashed mode: how long to wait for a hash before pushing |
| `rawFields` | `false` | `true` adds `ec_raw_fields` with every field. An array adds only the named fields. Keep plain values out of GA4 |
| `payload` | `'lean'` | `'lean'` sends only keys with a use. `'full'` sends the v3.3.0 key set |
| `failedPayload` | `'minimal'` | `'minimal'` keeps contact data, hashes and field values off failed events. `'full'` restores v3.3.0 behavior |
| `formNameField` | `'form_name'` | ID of a Hidden field whose value is sent as `form_name` |
| `trackAbandon` | `true` | Push `elementor_form_abandon` when a started form is left unsubmitted |
| `abandonOnHidden` | `true` | Also treat the tab going hidden as an exit. `false` uses only page exits and SPA route changes |
| `dedupe` | `true` | Suppress a repeat success for the same form and person within 5 minutes |
| `allowRecoverySuccess` | `true` | A failed attempt followed by a corrected resubmit fires both failure and success |
| `strictSuccess` | `false` | Drop inferred successes (`pagehide`, `form_removed`) |
| `defaultCountryCode` | `"1"` | Phone fallback when the form has no country field |
| `countryCodeField` | `""` | Exact field name holding an ISO2 or dial code |
| `redactFields` | `[]` | Extra field names (strings or RegExps) to strip |
| `extraThankYouPatterns` | `[]` | Extra thank-you URL substrings |
| `queueOnDenied` | `true` | Queue events while consent is denied and replay them on grant |
| `submitWindowMs` | `15000` | How long after submit a success signal is accepted |
| `ttlMs` | `600000` | Freshness window for thank-you recall |

Password, card, SSN, IBAN, API key, secret, token, CSRF, nonce and similar field names are always redacted.

To reproduce the v3.3.0 payload exactly, set `payload: 'full'`, `failedPayload: 'full'` and `trackAbandon: false`, and keep `piiMode: 'plain'`. Only the fixes marked with * in `CHANGELOG.md` remain.

## GA4 reporting

GA4 only shows event parameters in reports after you register them in Admin > Custom definitions:

| Parameter (example GA4 name) | Source key | Register as |
| --- | --- | --- |
| `form_id`, `form_name`, `form_cta`, `form_position` | same | Custom dimension (event scope) |
| `failure_reason` | `ec_detection_method` (failed events) | Custom dimension (event scope) |
| `failed_fields` | `ec_failed_fields` joined with commas | Custom dimension (event scope) |
| `failed_field_count` | `ec_failed_field_count` | **Custom metric** (event scope, unit: Standard) |
| `abandon_stage` | `ec_abandon_stage` | Custom dimension (event scope) |
| `abandon_field` | `ec_abandon_field` | Custom dimension (event scope) |
| `abandon_trigger` | `ec_detection_method` (abandon events) | Custom dimension (event scope) |
| `form_step` | `ec_form_step` | Custom dimension (event scope), multi-step forms only |
| `fields_completed`, `fields_total` | `ec_fields_completed`, `ec_fields_total` | **Custom metric** (event scope, unit: Standard) |
| `time_on_form` | `ec_time_on_form_s` | **Custom metric** (event scope, unit: Seconds or Standard) |

Counts and times are numbers, so register them as custom metrics, not dimensions, or GA4 can't sum or average them. `ec_failed_fields` is an array; join it into a string (for example with a Custom JavaScript variable) before sending it to GA4.

For abandonment, send a GA4 event named `form_abandon` from a Custom Event trigger on `elementor_form_abandon`. In a Funnel exploration, go from `ec_form_interaction` (form start) to `form_abandon` or your lead event, broken down by `abandon_field` and `abandon_stage`. Filter out `abandon_trigger = visibility_hidden` when comparing against later successes.

## Consent

Auto-detected: Google Consent Mode v2, OneTrust, Cookiebot.

For anything else, define this before the tracker loads:

```html
<script>
window.EC_FORM_CONSENT_CHECK = function () {
  return { analytics: true, pii: false };
};
</script>
```

| Consent state | Behavior |
| --- | --- |
| `analytics: false` | Nothing fires and nothing is stored. Success and failed events queue and replay on grant; abandons are not sent |
| `pii: false` | Events fire without contact keys, hashes or raw fields, and with `ec_pii_redacted: true` |

If no CMP or override is found, the tracker assumes full consent. Match that to your own legal requirements.

## PII warning

`ec_name`, `ec_email`, `ec_phone`, the address keys and `ec_raw_fields` are for Enhanced Conversions, Meta CAPI and first-party CRM workflows. **Do not send them to GA4.** GA4's terms prohibit PII in event parameters. Send `form_id`, `form_name`, `form_platform` and `ec_detection_method` to GA4 instead. Do not put personal data in the `form_name` field value.

If nothing on the site needs plain contact data, use `piiMode: 'hashed'` (or `'none'`) so it never reaches the dataLayer or browser storage at all.

## Detection methods

Every success, failure and abandon event includes `ec_detection_method`.

Success:

```text
confirmation_event
confirmation_class
confirmation_render
form_removed
stored_recall
pagehide
```

Failure:

```text
error_class
error_render
```

Abandon:

```text
pagehide
visibility_hidden
spa_route
```

`pagehide` is the weakest success method. It exists because Elementor can redirect after submission, but it can fire if someone clicks submit and leaves the page within the submit window. Segment or QA those events separately if you use them for paid-media optimization.

## Debugging

Console logs are disabled by default for privacy. To enable logs in GTM Preview, set `debug: true` in the config block.

You can also inspect tracker status in the browser console:

```js
window._ecFormTrackers.elementor.status()
```

Returns version, consent state, forms attached, the last event, the active config and each form's abandonment state (started, stage, fired).

## Browser support

The script uses standard browser APIs including `MutationObserver`, `localStorage`, `sessionStorage`, `history.pushState`, the Page Visibility API, `jQuery` event hooks when jQuery is present, `crypto.randomUUID` with fallback, and `crypto.subtle` for optional hashing.

Optional SHA-256 hashing requires a secure context, usually HTTPS.

## Known limitations

- `pagehide` is a fallback, not a perfect confirmation signal.
- Cross-domain redirects cannot use same-domain stored recall after navigation.
- Bot or spam submissions that pass Elementor validation can still count as success. Use `ec_fast_submit` to filter.
- Abandon events depend on the browser reporting the exit. Some mobile exits are only caught by `visibility_hidden`.
- Phone normalization is best-effort.
- Elementor and WordPress plugins can customize markup. Always test on a real page before publishing GTM changes.

## Version

Current version: `3.5.0`

## License

MIT. See `LICENSE`.

## Author

Iyke Abel  
LinkedIn: https://www.linkedin.com/in/iykeabel/  
Email: abeliyke05@gmail.com
