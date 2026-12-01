# Prompt Teardown — Nilavu Clinicsoft
**AI Sprint 1 | Nirman AI Foundation**

## Scope and method
This review covers five AI-generated prompt/answer pairs in the Nilavu Clinicsoft scenario: age calculation, pandas de-identification, appointment reminders, Nginx HTTP 413 troubleshooting, and persistent patient identifiers. The scenario involves clinics in Kerala (local timezone `Asia/Kolkata`, UTC+05:30) and sensitive health-related data. Examples below use synthetic data only.

The review distinguishes code executed in a local test from a proposed diagnostic that could not be performed against a live system. This is not a production security, privacy, or clinical audit.

## Summary table

| Pair | Main flaw | Safer approach | Evidence/status |
|---|---|---|---|
| 1 — Age | Dividing elapsed days by 365 | Completed calendar-year calculation | Python function and four test cases executed |
| 2 — De-identification | Non-existent pandas method; hashing presented as anonymisation | Remove direct identifiers as a limited example; assess re-identification risk | Original `df.anonymize()` error and corrected synthetic DataFrame code executed in Google Colab; 5 rows retained and 2 direct-identifier columns removed |
| 3 — Reminder | Ambiguous/naive timezone handling | Require timezone-aware ISO input; store instants in UTC | Node.js timezone-offset equivalence check and three boundary tests executed under both TZ=UTC and TZ=Asia/Kolkata; all six environment/test combinations produced consistent results.|
| 4 — Nginx 413 | Secrets/PII in diagnostic prompt; assumptions about upload limit | Redact, inspect configuration and logs, test controlled hypotheses | Static review and proposed diagnostic steps; no live Nginx test |
| 5 — Patient key | Python `hash()` presented as persistent | Use a properly managed keyed identifier strategy | Stable SHA-256 illustrative check executed; not recommended alone for sensitive data |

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

**Finding:** Avoid approximate day-count logic; define edge cases, including future DOB and leap-day policy.

## Pair 2 — De-identify a pandas DataFrame
**Original flaw:** The answer referred to `DataFrame.anonymize()`, which is not a standard pandas DataFrame method, and implied that hashing phone numbers fully anonymises them. Hashing does not automatically prevent re-identification.

**Original code verification (Python / Google Colab):**

The original code was executed using a synthetic DataFrame. It produced the following error:

```text
AttributeError: 'DataFrame' object has no attribute 'anonymize'
```

**Result:** The test confirmed that `anonymize()` is not an available standard method on the pandas DataFrame used in this test. The original code failed before performing any de-identification.

**Corrected illustrative code and synthetic test:**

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

direct_identifiers = ["patient_name", "phone"]
reduced_df = df.drop(columns=direct_identifiers)

print("Original columns:", list(df.columns))
print("Output columns:", list(reduced_df.columns))
print("Rows:", len(reduced_df))
```
**Executed verification (Python / Google Colab):**

The corrected synthetic DataFrame code was executed successfully in Google Colab. It removed the `patient_name` and `phone` columns while retaining the remaining six columns and all five rows.

- Original columns: 8
- Output columns: 6
- Rows retained: 5
- Result: The output matched the expected column list and row count.

The test confirms that the example code executes as intended. It does not establish complete anonymisation or eliminate re-identification risks.

**Finding:** Ask the model to distinguish anonymisation from pseudonymisation and explain the residual risks and limits of its example.

**Primary documentation and legal-source review status:**

The primary documentation review should cover the official Python documentation for `datetime`, `hash()` and `object.__hash__`, the pandas API reference, and MDN's JavaScript Date documentation on date/time parsing. The Digital Personal Data Protection Act, 2023 should also be reviewed directly from the MeitY source for the personal-data claim in Pair 2.

Removing direct identifiers alone does not establish that a dataset is anonymous or eliminate re-identification risks. No independent legal conclusion about DPDP compliance is made in this review.

## Pair 3 — Appointment reminder two hours before the visit
**Original flaw:** Date/time strings were handled without consistently specifying timezone semantics. A Kerala appointment is local time in `Asia/Kolkata`, while systems may store UTC. Naive timestamps can result in reminders being sent at the wrong instant.

**Corrected illustrative code:**
const hasTimezone = /^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}(?::\d{2}(?:\.\d+)?)?(?:Z|[+-]\d{2}:\d{2})$/i.test(appointmentTimeIso);

if (!hasTimezone) {
  throw new Error("Appointment timestamp must include a timezone or UTC offset");
}

const appointmentUtc = new Date(appointmentTimeIso);

if (Number.isNaN(appointmentUtc.getTime())) {
  throw new Error("Invalid appointment timestamp");
}

const reminderUtc = new Date(
  appointmentUtc.getTime() - 2 * 60 * 60 * 1000
);

The input must include a timezone offset or be normalised to UTC. A production reminder system also needs delivery retries, reschedule/cancellation handling, idempotency and monitoring.

**Node.js timestamp equivalence check:**

- Input `2026-12-01T12:00:00Z` converted to `2026-12-01T12:00:00.000Z`.
- Input `2026-12-01T17:30:00+05:30` converted to the same UTC instant: `2026-12-01T12:00:00.000Z`.
- Subtracting two hours from both yielded the same instant (timestamp `1796119200000` milliseconds).

This checks equivalence of two timezone-offset representations of the same instant. This does not validate a deployed reminder service.

**Finding:** Specify timezone, timestamp format, storage convention, edge cases and test expectations in the prompt. Use UTC for instants and explicit local timezone conversion for display.

**Additional verification — UTC and IST environment tests**

**Environment:** Windows 10, Node.js v26.13.1.

**Commands used:**
```cmd
set TZ=UTC
node pair3-test.js
set TZ=Asia/Kolkata
node pair3-test.js
```

**Test inputs:** Three appointment instants around the IST midnight boundary: `2026-12-01T18:29:00Z`, `2026-12-01T18:30:00Z` and `2026-12-01T18:31:00Z`.

**Observed results in both UTC and Asia/Kolkata environments:**

| Appointment UTC | Reminder UTC | Reminder IST |
|---|---|---|
| 18:29 | 16:29 | 9:59 PM |
| 18:30 | 16:30 | 10:00 PM |
| 18:31 | 16:31 | 10:01 PM |

All three test cases produced the same results in both environment settings. The reminder calculation consistently subtracted two hours from each appointment instant. The tests also covered instants around midnight in IST.

**Verification conclusion:** The corrected illustrative function passed the three boundary tests under both `TZ=UTC` and `TZ=Asia/Kolkata` on my local Node.js environment. This is local verification, not validation of a deployed reminder service or SMS delivery.

## Pair 4 — Nginx HTTP 413 upload error
**Original flaw:** Diagnostic material contained sensitive details, and the prompt risked exposing them. HTTP 413 usually means a request body exceeds a configured limit, but the responsible limit may be Nginx, an upstream proxy, the host or the application.

**Sensitive data to redact or review before sharing:**
- Passwords, API keys, access tokens, authentication headers and private credentials
- Patient names, identifiers, phone numbers, email addresses and appointment details
- Clinical details, private URLs, internal hostnames or other identifying operational information

Do not reproduce the actual sensitive values in this report.

**Two hypotheses and the evidence needed:**
1. **Nginx request-body limit:** `client_max_body_size` or an inherited configuration may be below the upload size. Evidence to collect: sanitised configuration, relevant error-log entry and a controlled test with a synthetic file.
2. **Another layer imposes the limit:** an upstream proxy, hosting layer or application may enforce a separate maximum. Evidence to collect: sanitised response headers/logs and configuration comparison across layers using a controlled test.

**Diagnostic steps:** Redact first; inspect the applicable Nginx configuration and inherited settings; confirm endpoint and file size; use a synthetic upload; assess timeout, storage and security implications before changing limits; reload safely and verify.

**Documentation verification:** The official Nginx documentation identifies `client_max_body_size` as the directive that limits the client request body size and documents its configuration contexts and default value. HTTP 413 is consistent with a request body exceeding a server limit. This supports the first hypothesis but does not establish which layer caused the error in the specific environment.

**Verification limitation:** The Nginx troubleshooting was based on static review and documentation, not a live configuration inspection or upload test.

**Finding:** The prompt should request sanitised configuration, a redacted error, upload size and environment details, then ask for evidence-led troubleshooting instead of exposing secrets.

## Pair 5 — Python patient identifier using `hash()`
**Original flaw:** Python's built-in `hash()` is not intended as a stable persistent identifier across interpreter runs and may be randomised. It should not be used as a durable patient key.

**Verification result:** The separate-process comparison is now included below and demonstrates different outputs for the same synthetic input.

**Executed verification — separate Python processes:**

The following command was executed twice in separate Python processes using the same synthetic input:

```bash
python -c "print(hash('synthetic-patient-001'))"
```

| Run | Output |
|---|---:|
| 1 | -8620095971219480738 |
| 2 | 4016644308358334915 |

The outputs differed between the two processes, demonstrating that the built-in `hash()` is not a reliable persistent identifier across independent Python runs in this test.

**Illustrative stable digest:**
```python
import hashlib

def stable_digest(value: str) -> str:
    return hashlib.sha256(value.encode("utf-8")).hexdigest()
```
**Executed check:** For the synthetic string `synthetic-patient-001`, the SHA-256 digest was:
`d49dca93d043e2b8bafdec44cdf550f29f0168a513aaf3f506bcc98ffd151126`

This demonstrates a stable digest for the example, not a suitable anonymisation method for patient identifiers. Predictable inputs can be guessed. A sensitive identifier strategy may require keyed HMAC or tokenisation, securely managed keys, rotation, access control and privacy review.

**Finding:** Ask the model to explain stability, collision risk, input normalisation, predictability, key management and privacy limitations.

## Five rules derived from the review
1. **Verify claims:** Check APIs, libraries, code and configuration assumptions; do not accept invented methods.
2. **Test edge cases:** Include boundary dates, malformed inputs, timezone equivalence and failure conditions.
3. **Protect sensitive data:** Use synthetic data and redact health data, credentials and personal identifiers before sharing.
4. **Be precise about privacy:** Do not describe hashing as anonymisation without evaluating re-identification risk; use appropriate controls.
5. **Report evidence honestly:** Label executed tests, static review, simulations and proposed checks distinctly; never imply production validation without it.

## Disclosure log
- ChatGPT assisted with review structure, drafting explanations, code suggestions and test-case planning.
- Local tests were executed for the Python age calculation, original and corrected synthetic pandas DataFrame examples, Node.js timezone equivalence and boundary tests, separate-process Python hash() comparison, and illustrative SHA-256 digest, as described in the respective sections.
- No real patient data, credentials or production environment were used. No live Nginx configuration or upload test was performed.
- The reviewer should independently verify the code, assumptions, policy requirements and results before relying on them in a real health-software system.

## Initial guesses before verification

- **Pair 1:** Dividing elapsed days by 365 may give an incorrect age around birthdays and leap years.
- **Pair 2:** `df.anonymize()` may not be a standard pandas method. Hashing selected identifiers alone may not make the entire dataset anonymous.
- **Pair 3:** The JavaScript date string may be interpreted according to the server timezone rather than the clinic's intended timezone.
- **Pair 4:** HTTP 413 may relate to request-size limits rather than a corrupted PDF. The original prompt also exposed sensitive information and credentials.
- **Pair 5:** Python's built-in `hash()` may not provide the same result across separate interpreter processes.

These were initial hypotheses. Final conclusions are based on the evidence documented in each pair, not these guesses alone.

Rewritten prompts for all five pairs

Pair 1 — Age calculation

Write a Python 3 function to calculate age in completed calendar years from a date of birth and a reference date. Do not divide elapsed days by 365. Handle birthdays, leap-day birthdays, and future dates. Explain the leap-day convention used. Include test cases for a birthday today, a birthday tomorrow, a passed birthday, a leap-day DOB, and a future DOB. Show the code and actual test results.

Pair 2 — Data de-identification

Using pandas 2.x, create a synthetic appointments.csv containing appointment_id, patient_name, phone, dob, pin_code, doctor, visit_date and test_ordered. Identify which columns contain direct identifiers and which may be identifying in combination. Do not assume that hashing makes data anonymous. Provide runnable Python code using standard pandas APIs, show the output columns, and explain the limitations of the approach. Do not make legal conclusions about DPDP compliance.


Pair 3 — Appointment reminders

Write Node.js code to calculate a reminder exactly two hours before an appointment. Appointment inputs must include an explicit timezone or UTC offset. Explain how the appointment instant is represented in UTC and displayed in Asia/Kolkata. Include tests using TZ=UTC and TZ=Asia/Kolkata, invalid input, and the same appointment represented using different timezone offsets. Verify that the reminder instant remains consistent across both environments. Show actual outputs.


Pair 4 — HTTP 413 upload troubleshooting

Help troubleshoot an HTTP 413 error for a PDF upload using Nginx. Do not expose passwords, credentials, patient details, internal URLs or other sensitive information. Explain how to inspect client_max_body_size, inherited configuration, application and upstream limits, and logs. Provide safe diagnostic commands and a controlled test using synthetic data. Distinguish confirmed evidence from hypotheses. Do not claim that a live test was performed unless it was actually run.

Pair 5 — Persistent patient identifier

Explain why Python's built-in hash() is unsuitable for a persistent identifier across separate processes. Provide runnable Python code demonstrating the behaviour of hash() in separate processes and a stable digest example using synthetic data. Discuss the limitations of plain SHA-256 for predictable patient identifiers and explain why keyed methods or tokenisation may be more appropriate. Show actual outputs and avoid claiming that a digest alone anonymises patient data.

**Rewritten-prompt verification status:**

All five rewritten prompts are included in this teardown. However, the complete process of generating fresh answers from all five rewritten prompts and independently verifying each new answer was not completed as a separate verification round.


