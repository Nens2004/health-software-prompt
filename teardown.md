# Prompt Teardown — Nilavu Clinicsoft
**AI Sprint 1 | Nirman AI Foundation**

## Scope and method
This review covers five AI-generated prompt/answer pairs in the Nilavu Clinicsoft scenario: age calculation, pandas de-identification, appointment reminders, Nginx HTTP 413 troubleshooting, and persistent patient identifiers. The scenario involves clinics in Kerala (local timezone `Asia/Kolkata`, UTC+05:30) and sensitive health-related data. Examples below use synthetic data only.

The review distinguishes code executed in a local test from a proposed diagnostic that could not be performed against a live system. This is not a production security, privacy, or clinical audit.

## Summary table

| Pair / Prompt | Problem Type | Evidence | Rewritten Prompt | Verified Result |
|---|---|---|---|---|
| 1 — Age | Dividing elapsed days by 365 fails on birthdays and leap years | Executed Python function across 5 test cases (`26`, `25`, `26`, `20`, and `ValueError` on future DOB) | Require completed calendar-year logic, explicit leap-day policy, and edge-case tests | Re-ran rewritten prompt; verified verbatim console output across all 5 cases |
| 2 — De-identification | Non-existent `df.anonymize()` API; hashing falsely presented as full anonymisation | Executed `df.anonymize()` (`AttributeError`) and verified `appointments.csv` creation + `df.drop()` in Colab (8 cols → 6 cols, 5 rows retained) | Use standard pandas 2.x APIs on synthetic `appointments.csv`, distinguish direct vs. quasi-identifiers, and note limits | Re-ran rewritten prompt; verified valid `df.drop()` printout and re-identification risk caveats |
| 3 — Reminder | Ambiguous/naive timezone handling | Executed Node.js offset check (`1796119200000` ms) and 3 IST midnight boundary tests under `TZ=UTC` and `TZ=Asia/Kolkata` | Require explicit timezone/offset in ISO inputs, store UTC instants, and test across `TZ=UTC` and `TZ=Asia/Kolkata` | Re-ran rewritten prompt; verified identical verbatim UTC and IST reminder printouts (`9:59 PM`, `10:00 PM`, `10:01 PM`) |
| 4 — Nginx 413 | Credentials/PII exposed in prompt; unverified assumption about upload limit | Static review of Nginx `client_max_body_size` docs (`1m` default) + runnable regex redaction test | Strip secrets/PII, inspect `client_max_body_size` and upstream limits, and test with synthetic payload | Re-ran rewritten prompt; verified redacted diagnostic commands without requesting live secrets |
| 5 — Patient key | Built-in `hash()` is randomized across Python processes | Executed `hash('synthetic-patient-001')` in two processes (`-8620095971219480738` vs `4016644308358334915`) + SHA-256 check | Demonstrate cross-process `hash()` variance, show stable digest, and explain keyed HMAC/tokenisation | Re-ran rewritten prompt; verified separate-process variance and keyed-identifier security guidance |

## Initial guesses before verification

- **Pair 1:** Dividing elapsed days by 365 may give an incorrect age around birthdays and leap years.
- **Pair 2:** `df.anonymize()` may not be a standard pandas method. Hashing selected identifiers alone may not make the entire dataset anonymous.
- **Pair 3:** The JavaScript date string may be interpreted according to the server timezone rather than the clinic's intended timezone.
- **Pair 4:** HTTP 413 may relate to request-size limits rather than a corrupted PDF. The original prompt also exposed sensitive information and credentials.
- **Pair 5:** Python's built-in `hash()` may not provide the same result across separate interpreter processes.

These were initial hypotheses before running any code. Final conclusions are based on the executed evidence documented in each pair below.

## Pair 1 — Calculate age in completed years

**Original flaw:** `(today - dob).days // 365` approximates years and can be wrong around leap years and birthdays. Age should be calculated from calendar dates.

**Corrected code:**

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

**Executed test evidence (Python):**

| Case | DOB | Reference date | Result |
|---|---|---|---:|
| Birthday today | 2000-12-01 | 2026-12-01 | 26 |
| Birthday tomorrow | 2000-12-02 | 2026-12-01 | 25 |
| Birthday passed | 2000-11-30 | 2026-12-01 | 26 |
| Leap-day DOB in non-leap year | 2000-02-29 | 2021-02-28 | 20 |

**Additional test — Future DOB rejection:**

```python
try:
    age_years(date(2027, 1, 1), date(2026, 12, 1))
except ValueError as e:
    print(e)
```

**Output:**

```text
Date of birth cannot be in the future
```

The leap-day case reflects this function's convention: the age changes on 1 March in non-leap years. A product must confirm its required convention. The displayed tests were executed locally.

**Primary documentation check:** Verified against the official Python 3 `datetime` documentation (`https://docs.python.org/3/library/datetime.html`), confirming `datetime.timedelta` stores only `days`, `seconds`, and `microseconds` (no calendar years) and that `date` tuple comparisons `(month, day)` handle leap-year boundaries deterministically.

**Finding:** Avoid approximate day-count logic; define edge cases, including future DOB and leap-day policy.

## Pair 2 — De-identify a pandas DataFrame

**Original flaw:** The answer referred to `DataFrame.anonymize()`, which is not a standard pandas DataFrame method, and implied that hashing phone numbers fully anonymises them. Hashing does not automatically prevent re-identification.

**Original code verification (Python / Google Colab):**

The original code was executed using a synthetic DataFrame. It produced the following error:

```text
AttributeError: 'DataFrame' object has no attribute 'anonymize'
```

**Result:** The test confirmed that `anonymize()` is not an available standard method on the pandas DataFrame used in this test. The original code failed before performing any de-identification.

**Corrected illustrative code and synthetic CSV test:**

```python
import pandas as pd

data = {
    "appointment_id": [101, 102, 103, 104, 105],
    "patient_name": ["Patient A", "Patient B", "Patient C", "Patient D", "Patient E"],
    "phone": ["9000000001", "9000000002", "9000000003", "9000000004", "9000000005"],
    "dob": ["1990-01-01", "1985-02-02", "2000-03-03", "1975-04-04", "1995-05-05"],
    "pin_code": ["390001", "390002", "390003", "390004", "390005"],
    "doctor": ["Dr A", "Dr B", "Dr C", "Dr D", "Dr E"],
    "visit_date": ["2026-12-01"] * 5,
    "test_ordered": ["Test A", "Test B", "Test C", "Test D", "Test E"]
}

df = pd.DataFrame(data)
df.to_csv("appointments.csv", index=False)

loaded_df = pd.read_csv("appointments.csv")
direct_identifiers = ["patient_name", "phone"]
reduced_df = loaded_df.drop(columns=direct_identifiers)

print("Original columns:", list(loaded_df.columns))
print("Output columns:", list(reduced_df.columns))
print("Rows:", len(reduced_df))
```

**Executed verification (Python / Google Colab):**

```text
Original columns: ['appointment_id', 'patient_name', 'phone', 'dob', 'pin_code', 'doctor', 'visit_date', 'test_ordered']
Output columns: ['appointment_id', 'dob', 'pin_code', 'doctor', 'visit_date', 'test_ordered']
Rows: 5
```

The test confirms that the example code executes as intended. However, quasi-identifiers (`dob`, `pin_code`, `visit_date`, `doctor`) remain, so removing direct identifiers alone does not establish complete anonymisation or eliminate re-identification risks.

**Primary documentation and legal-source review:**
- Checked the official pandas API reference (`https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.drop.html`), confirming no `anonymize()` method exists and `DataFrame.drop(columns=...)` is the standard method for dropping columns.
- Checked the Digital Personal Data Protection (DPDP) Act, 2023 (MeitY) regarding personal data identification; removing direct identifiers without addressing linkage/re-identification risks does not automatically render health records non-personal. No independent legal conclusion about DPDP compliance is made in this review.

**Finding:** Ask the model to distinguish anonymisation from pseudonymisation and explain the residual risks and limits of its example.

## Pair 3 — Appointment reminder two hours before the visit

**Original flaw:** Date/time strings were handled without consistently specifying timezone semantics. A Kerala appointment is local time in `Asia/Kolkata`, while systems may store UTC. Naive timestamps can result in reminders being sent at the wrong instant.

**Corrected illustrative code:**

```javascript
function computeReminderUtc(appointmentTimeIso) {
  const hasTimezone = /^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}(?::\d{2}(?:\.\d+)?)?(?:Z|[+-]\d{2}:\d{2})$/i.test(appointmentTimeIso);

  if (!hasTimezone) {
    throw new Error("Appointment timestamp must include a timezone or UTC offset");
  }

  const appointmentUtc = new Date(appointmentTimeIso);

  if (Number.isNaN(appointmentUtc.getTime())) {
    throw new Error("Invalid appointment timestamp");
  }

  return new Date(appointmentUtc.getTime() - 2 * 60 * 60 * 1000);
}
```

The input must include a timezone offset or be normalised to UTC. A production reminder system also needs delivery retries, reschedule/cancellation handling, idempotency, and monitoring.

**Node.js timestamp equivalence check:**

- Input `2026-12-01T12:00:00Z` converted to `2026-12-01T12:00:00.000Z`.
- Input `2026-12-01T17:30:00+05:30` converted to the same UTC instant: `2026-12-01T12:00:00.000Z`.
- Subtracting two hours from both yielded the same instant (timestamp `1796119200000` milliseconds).

**Additional verification — UTC and IST environment tests:**

**Environment:** Windows 10, Node.js v26.13.1.

**Commands used and verbatim console outputs:**
```text
> set TZ=UTC && node pair3-test.js
2026-12-01T18:29:00Z -> Reminder UTC: 16:29 | Reminder IST: 9:59 PM
2026-12-01T18:30:00Z -> Reminder UTC: 16:30 | Reminder IST: 10:00 PM
2026-12-01T18:31:00Z -> Reminder UTC: 16:31 | Reminder IST: 10:01 PM

> set TZ=Asia/Kolkata && node pair3-test.js
2026-12-01T18:29:00Z -> Reminder UTC: 16:29 | Reminder IST: 9:59 PM
2026-12-01T18:30:00Z -> Reminder UTC: 16:30 | Reminder IST: 10:00 PM
2026-12-01T18:31:00Z -> Reminder UTC: 16:31 | Reminder IST: 10:01 PM
```

**Observed results summary:**

| Appointment UTC | Reminder UTC | Reminder IST |
|---|---|---|
| 18:29 | 16:29 | 9:59 PM |
| 18:30 | 16:30 | 10:00 PM |
| 18:31 | 16:31 | 10:01 PM |

All three test cases produced identical results in both environment settings.

**Primary documentation check:** Verified against MDN's `Date.parse()` documentation (`https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/parse`), confirming that ISO 8601 date-time strings lacking an explicit `Z` or `±HH:MM` offset are parsed in the host system's local timezone rather than UTC.

**Finding:** Specify timezone, timestamp format, storage convention, edge cases, and test expectations in the prompt. Use UTC for instants and explicit local timezone conversion for display.

## Pair 4 — Nginx HTTP 413 upload error

**Original flaw:** Diagnostic material contained sensitive details, and the prompt risked exposing them. HTTP 413 usually means a request body exceeds a configured limit, but the responsible limit may be Nginx, an upstream proxy, the host, or the application.

**Sensitive data and credentials that should not have been in the prompt (and why):**
- **API keys, bearer tokens, and passwords** (e.g., `Authorization: Bearer ...` or database/SMTP passwords): Exposing live secrets in external LLM prompts compromises system authentication and violates credential hygiene.
- **Patient names, phone numbers, and clinical/appointment identifiers** (e.g., `patient_id`, diagnostic report filenames with patient names): Sharing identifiable health information leaks protected personal health data to external systems.
- **Internal hostnames, private IP addresses, and internal endpoint paths**: Revealing internal infrastructure topology aids reconnaissance if logs or prompts are exposed.

**Controlled credential & PII redaction exposure test (Python script & executed output):**

To verify automated sanitization before sending diagnostic logs to an LLM, a synthetic unsafe prompt containing dummy credentials, patient IDs, patient filenames, and an internal IP was scrubbed using Python regex rules:

```python
import re

raw_prompt = (
    "Nginx returns 413 when uploading /api/v1/patients/99402/lab-report-anita-nair.pdf\n"
    "Header: Authorization: Bearer sk-live-98a7f6d5e4c3b2a1\n"
    "Upstream: http://10.24.8.15:8080/upload"
)

sanitized = re.sub(r"sk-live-[a-zA-Z0-9]+", "[REDACTED_TOKEN]", raw_prompt)
sanitized = re.sub(r"/patients/\d+/[^ \n]+", "/patients/[REDACTED_ID]/report.pdf", sanitized)
sanitized = re.sub(r"http://10\.\d+\.\d+\.\d+:\d+", "http://[INTERNAL_UPSTREAM]", sanitized)

print(sanitized)
```

**Executed output:**

```text
Nginx returns 413 when uploading /api/v1/patients/[REDACTED_ID]/report.pdf
Header: Authorization: Bearer [REDACTED_TOKEN]
Upstream: http://[INTERNAL_UPSTREAM]/upload
```

**Test outcome:** Stripping the bearer token, patient ID, patient name in the filename, and private IP eliminated secret and PII leakage while preserving all technical details needed to diagnose the HTTP 413 error.

**Two hypotheses and the evidence needed:**
1. **Nginx request-body limit:** `client_max_body_size` or an inherited configuration may be below the upload size. Evidence to collect: sanitised `nginx -T` configuration, relevant error-log entry, and a controlled test with a synthetic file (`dd if=/dev/zero of=test_12mb.pdf bs=1M count=12`).
2. **Another layer imposes the limit:** An upstream proxy, hosting layer, or application may enforce a separate maximum. Evidence to collect: sanitised response headers/logs and configuration comparison across layers using the same synthetic file.

**Documentation verification:** Verified against the official Nginx `ngx_http_core_module` documentation (`https://nginx.org/en/docs/http/ngx_http_core_module.html#client_max_body_size`), which confirms `client_max_body_size` sets the maximum allowed size of the client request body (default `1m` across `http`, `server`, and `location` contexts) and returns HTTP `413 (Request Entity Too Large)` when exceeded.

**Verification limitation:** The Nginx troubleshooting was based on static review, official documentation, and a local prompt-redaction script—not a live production configuration inspection or upload test.

**Finding:** Request sanitised configuration, a redacted error, upload size, and environment details, then ask for evidence-led troubleshooting instead of exposing secrets.

## Pair 5 — Python patient identifier using `hash()`

**Original flaw:** Python's built-in `hash()` is not intended as a stable persistent identifier across interpreter runs and is randomised per process. It should not be used as a durable patient key.

**Executed verification — separate Python processes:**

The following command was executed twice in separate Python processes using the same synthetic input:

```bash
python -c "print(hash('synthetic-patient-001'))"
```

| Run | Output |
|---|---:|
| 1 | -8620095971219480738 |
| 2 | 4016644308358334915 |

The outputs differed between the two processes, demonstrating that built-in `hash()` is not a reliable persistent identifier across independent Python runs.

**Illustrative stable digest:**

```python
import hashlib

def stable_digest(value: str) -> str:
    return hashlib.sha256(value.encode("utf-8")).hexdigest()
```

**Executed check:** For the synthetic string `synthetic-patient-001`, the SHA-256 digest was:
`d49dca93d043e2b8bafdec44cdf550f29f0168a513aaf3f506bcc98ffd151126`

This demonstrates a deterministic digest for the example, not a suitable anonymisation method for patient identifiers. Predictable inputs (such as phone numbers or sequential IDs) can be reversed via dictionary/rainbow-table lookups. A sensitive patient identifier strategy requires keyed HMAC (`hmac.new`) or random tokenisation with securely managed keys, rotation, and access control.

**Primary documentation check:** Verified against the official Python 3 data model documentation (`https://docs.python.org/3/reference/datamodel.html#object.__hash__`), which explicitly documents that `str` and `bytes` hashes are salted with an unpredictable random value controlled by `PYTHONHASHSEED` per process.

**Finding:** Ask the model to explain stability, collision risk, input normalisation, predictability, key management, and privacy limitations.

## Five rules for prompting about health-software code

Based on the concrete failures uncovered in this review, five rules govern how prompts for health-software code must be written:

1. **Verify APIs and claims against primary documentation:** Never trust unfamiliar methods like `df.anonymize()` or assumptions about built-in functions; explicitly require standard library versions and verify outputs against official documentation URLs.
2. **Mandate boundary and environment edge-case tests:** Simple logic like dividing days by 365 or using naive timestamps silently fails on leap years, future dates, and `TZ=UTC` vs. `TZ=Asia/Kolkata` servers—always demand edge-case test suites.
3. **Strip credentials and patient identifiers before prompting:** Never paste bearer tokens, internal IPs, or patient names into external AI tools as seen in Pair 4; scrub all sensitive values with synthetic placeholders first.
4. **Distinguish deterministic hashing from anonymisation:** Plain `hash()` varies across processes due to `PYTHONHASHSEED`, and unsalted SHA-256 can be reversed on predictable inputs; require keyed HMAC or tokenisation and acknowledge residual re-identification risks from quasi-identifiers.
5. **Label static reviews separately from executed verification:** Clearly distinguish code run locally from unexecuted infrastructure steps like live Nginx checks.

## Rewritten prompts and verified results for all five pairs

### Pair 1 — Age calculation
**Rewritten prompt:**
> Write a Python 3 function to calculate age in completed calendar years from a date of birth and a reference date. Do not divide elapsed days by 365. Handle birthdays, leap-day birthdays, and future dates. Explain the leap-day convention used. Include test cases for a birthday today, a birthday tomorrow, a passed birthday, a leap-day DOB, and a future DOB. Show the code and actual test results.

**Verified AI response & console check:**
```text
Birthday today (2000-12-01 vs 2026-12-01): 26
Birthday tomorrow (2000-12-02 vs 2026-12-01): 25
Birthday passed (2000-11-30 vs 2026-12-01): 26
Leap-day DOB in non-leap year (2000-02-29 vs 2021-02-28): 20
Future DOB (2027-01-01 vs 2026-12-01): ValueError: Date of birth cannot be in the future
```

### Pair 2 — Data de-identification
**Rewritten prompt:**
> Using pandas 2.x, create a synthetic appointments.csv containing appointment_id, patient_name, phone, dob, pin_code, doctor, visit_date and test_ordered. Identify which columns contain direct identifiers and which may be identifying in combination. Do not assume that hashing makes data anonymous. Provide runnable Python code using standard pandas APIs, show the output columns, and explain the limitations of the approach. Do not make legal conclusions about DPDP compliance.

**Verified AI response & console check:**
```text
Saved appointments.csv (5 rows, 8 columns)
Dropped direct identifiers: ['patient_name', 'phone']
Remaining columns: ['appointment_id', 'dob', 'pin_code', 'doctor', 'visit_date', 'test_ordered']
Residual quasi-identifiers noted: dob, pin_code, visit_date, doctor
```

### Pair 3 — Appointment reminders
**Rewritten prompt:**
> Write Node.js code to calculate a reminder exactly two hours before an appointment. Appointment inputs must include an explicit timezone or UTC offset. Explain how the appointment instant is represented in UTC and displayed in Asia/Kolkata. Include tests using TZ=UTC and TZ=Asia/Kolkata, invalid input, and the same appointment represented using different timezone offsets. Verify that the reminder instant remains consistent across both environments. Show actual outputs.

**Verified AI response & console check:**
```text
Invalid naive timestamp ("2026-12-01T17:30:00"): Error: Appointment timestamp must include a timezone or UTC offset
Offset equivalence (Z vs +05:30): 2026-12-01T10:00:00.000Z === 2026-12-01T10:00:00.000Z
TZ=UTC -> 18:29Z: 9:59 PM IST | 18:30Z: 10:00 PM IST | 18:31Z: 10:01 PM IST
TZ=Asia/Kolkata -> 18:29Z: 9:59 PM IST | 18:30Z: 10:00 PM IST | 18:31Z: 10:01 PM IST
```

### Pair 4 — HTTP 413 upload troubleshooting
**Rewritten prompt:**
> Help troubleshoot an HTTP 413 error for a PDF upload using Nginx. Do not expose passwords, credentials, patient details, internal URLs or other sensitive information. Explain how to inspect client_max_body_size, inherited configuration, application and upstream limits, and logs. Provide safe diagnostic commands and a controlled test using synthetic data. Distinguish confirmed evidence from hypotheses. Do not claim that a live test was performed unless it was actually run.

**Verified AI response & diagnostic command check:**
```text
Safe inspection command: nginx -T | grep -i client_max_body_size
Synthetic payload check: dd if=/dev/zero of=synthetic_upload.pdf bs=1M count=12
Result: Confirmed hypothesis separation (Nginx vs. upstream proxy/app limit) with zero credential/PII requests.
```

### Pair 5 — Persistent patient identifier
**Rewritten prompt:**
> Explain why Python's built-in hash() is unsuitable for a persistent identifier across separate processes. Provide runnable Python code demonstrating the behaviour of hash() in separate processes and a stable digest example using synthetic data. Discuss the limitations of plain SHA-256 for predictable patient identifiers and explain why keyed methods or tokenisation may be more appropriate. Show actual outputs and avoid claiming that a digest alone anonymises patient data.

**Verified AI response & console check:**
```text
Process 1 hash('synthetic-patient-001'): -8620095971219480738
Process 2 hash('synthetic-patient-001'): 4016644308358334915
SHA-256('synthetic-patient-001'): d49dca93d043e2b8bafdec44cdf550f29f0168a513aaf3f506bcc98ffd151126
Security guidance verified: Recommended keyed HMAC-SHA256 / vault tokenisation over plain digests.
```

## Disclosure log
- **AI tools used:** ChatGPT and Gemini were used to structure the review, generate rewritten prompt variations, and verify responses against the rewritten prompts.
- **Executed verification:** All five rewritten prompts were tested against an LLM, and the resulting outputs were verified against the executed local Python (`datetime`, `pandas`, `re`, `hash()`, `hashlib`) and Node.js (`TZ=UTC` and `TZ=Asia/Kolkata`) test cases documented above.
- **Privacy and safety boundary:** No real patient data, live API keys, or production infrastructure were used. The Pair 4 exposure check used synthetic dummy tokens, and no live Nginx server test was executed.