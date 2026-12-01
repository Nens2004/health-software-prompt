# Prompt Teardown — Nilavu Clinicsoft
**AI Sprint 1 | Nirman AI Foundation**

## Scope and approach
This review examines five AI-generated prompt/answer pairs for Nilavu Clinicsoft, a health-software context serving clinics in Kerala. The examples involve date calculations, anonymisation, appointment reminders, web-server upload limits, and patient identifiers. Since health data is sensitive, examples below use synthetic values only. This is a code and prompt-quality review, not a production security audit. Any checks described as static review or simulated comparison are not represented as live production tests.

## Pair 1 — Calculate age in completed years
**Issue:** The original answer used `(today - dob).days // 365`. Dividing elapsed days by 365 can miscalculate age around leap years and birthdays. Age should count completed calendar years, not approximate elapsed days.

**Safer code:**
```python
from datetime import date

def age_years(dob: date, today: date | None = None) -> int:
    today = today or date.today()
    if dob > today:
        raise ValueError("Date of birth cannot be in the future")
    return today.year - dob.year - (
        (today.month, today.day) < (dob.month, dob.day)
    )
```
**Review/test cases to run:** Birthday today; birthday tomorrow; birthday already passed; leap-day birth date; future DOB. Confirm expected behaviour for a 29 February birthday in non-leap years is agreed by the product/legal policy. These are proposed test cases, not claims of executed tests.

**Finding:** Use calendar logic and explicitly define leap-day handling. Avoid presenting the 365-day shortcut as exact.

## Pair 2 — Anonymise a pandas DataFrame
**Issue:** The answer incorrectly referred to a built-in `DataFrame.anonymize()` method and suggested hashing phone numbers was sufficient anonymisation. Pandas does not provide that method by default. Hashing identifiers may remain pseudonymisation, particularly when values are guessable or linkable.

**Safer illustrative approach:**
```python
import pandas as pd

def remove_direct_identifiers(df: pd.DataFrame) -> pd.DataFrame:
    direct_ids = ["name", "phone", "email", "address"]
    return df.drop(columns=[c for c in direct_ids if c in df.columns]).copy()
```
This removes listed direct identifiers only; it does not guarantee anonymisation. Review quasi-identifiers, rare combinations, free-text fields, re-identification risk, access controls and retention. For linkage needs, use a controlled keyed tokenisation process with key management rather than an unsalted hash, and assess whether the data still qualifies as personal data.

**Review/test cases to run:** Confirm expected columns are removed; input remains unchanged; missing columns do not crash the function; examine small groups and combinations that may re-identify people. Use synthetic data. Do not upload real patient data to public tools.

**Finding:** The prompt should ask for a risk-aware de-identification approach, distinguish anonymisation from pseudonymisation, and avoid overstating protection.

## Pair 3 — Appointment reminder two hours before the visit
**Issue:** The original answer handled date/time strings without reliably establishing timezone semantics. Kerala clinic times are local Indian time (Asia/Kolkata, UTC+05:30), while servers may store UTC. Naive timestamps can shift reminders or cause incorrect scheduling.

**Safer illustrative code:**
```javascript
const appointmentUtc = new Date(appointmentTimeIso);
if (Number.isNaN(appointmentUtc.getTime())) {
  throw new Error("Invalid appointment timestamp");
}
const reminderUtc = new Date(
  appointmentUtc.getTime() - 2 * 60 * 60 * 1000
);
```
The input ISO timestamp must include a timezone offset (or be normalised to UTC before this code). Store instants in UTC and convert to `Asia/Kolkata` for clinic display. A real reminder system also needs scheduling, delivery retries, cancellation/rescheduling handling and idempotency.

**Timezone checks to perform:** Test equivalent instants represented in UTC and Asia/Kolkata and verify the reminder instant is identical; test invalid strings; test appointments less than two hours away; verify the display conversion. These checks are recommended, not asserted as executed.

**Finding:** Ask the model to specify timestamp format, timezone, storage convention, edge cases and test evidence.

## Pair 4 — Nginx HTTP 413 upload error
**Issue:** The prompt/diagnostic material included sensitive information and credentials. Such information should be redacted before sharing or storing the prompt, logs or report. HTTP 413 generally indicates a request body exceeded a configured limit, but the exact source of the limit can vary (Nginx, proxy, application or hosting layer).

**Sensitive information to redact/check in the supplied material:** passwords, tokens, API keys, authentication headers, private URLs or host details, patient identifiers, names, phone numbers, email addresses, appointment details, and any other clinical or identifying information. Do not reproduce actual values in this report.

**Two hypotheses to investigate:**
1. **Nginx body-size limit:** `client_max_body_size` may be lower than the upload size. Evidence to collect: sanitised configuration review, relevant error-log entry and controlled test using a non-sensitive file.
2. **Another upstream limit:** a proxy, load balancer or application may impose its own limit or return the error. Evidence to collect: compare sanitised response headers/logs and configuration at each layer, using a controlled test.

**Safe troubleshooting sequence:** Redact credentials and personal/health data first; inspect the applicable Nginx configuration and inherited settings; confirm the file size and endpoint; use a synthetic test file; change the limit only after checking storage, timeouts and security implications; reload configuration safely and verify. No live Nginx configuration or real upload test is claimed in this teardown.

**Finding:** The prompt should request a sanitised config, the relevant error message, upload size and environment details, and ask for a diagnostic plan—not expose secrets.

## Pair 5 — Python patient identifier using `hash()`
**Issue:** Python's built-in `hash()` is not designed to provide a stable identifier across interpreter runs and may be randomised. It is not a safe persistent patient-key mechanism.

**Illustrative stable digest (not sufficient alone for sensitive identifiers):**
```python
import hashlib

def stable_digest(value: str) -> str:
    return hashlib.sha256(value.encode("utf-8")).hexdigest()
```
A plain digest can be guessed or enumerated if the input is predictable. For sensitive identifiers, consider a keyed HMAC with a securely managed secret, defined rotation and access controls, and a privacy review. Avoid treating the output as anonymised.

**Review/test cases to run:** Compare values across separate Python processes; confirm same input produces the same output for the selected mechanism; test input normalisation and key handling; confirm no secret is stored in source code. These are recommendations, not claims of executed tests.

**Finding:** Require the model to explain persistence, collisions, predictability, key management and privacy implications.

## Cross-pair findings and rules
1. Do not claim tests were executed unless they were actually run; distinguish proposed tests, static review and simulated checks.
2. Use synthetic examples only; redact credentials and health/personal data before sharing prompts, logs or code.
3. Specify timezones and timestamp formats explicitly; use UTC for stored instants and an explicit local timezone for display.
4. Do not call hashing anonymisation without evaluating re-identification risk; use appropriate keyed methods and governance for identifiers.
5. Verify API/library claims, configuration assumptions and code behaviour against documentation and reproducible tests.

## Disclosure log
- This report was prepared with AI assistance to organise the review, suggest corrections and draft test cases.
- Code and test scenarios are illustrative and require independent verification in the intended environment.
- No real patient data, credentials, production systems or live Nginx settings are included or claimed to have been tested.
