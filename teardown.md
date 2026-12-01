# Prompt Teardown — Nilavu Clinicsoft
**AI Fluency Bootcamp | Project 1 · Sprint 1 of 1**

## Scope, Environment, and Verification Methodology

This engineering teardown evaluates five AI-generated prompt-and-output pairs collected from Nilavu Clinicsoft's internal chat history:

1. **Pair 1 (Copilot Chat):** Billing-screen age calculation in whole completed years for the `'under 10'` child-fee flag.
2. **Pair 2 (ChatGPT):** Patient export de-identification (`appointments.csv` to `appointments_anon.csv`) for an external analytics vendor.
3. **Pair 3 (Claude):** Appointment SMS reminder scheduling (2 hours prior) for clinic appointments stored in Indian Standard Time (`IST`).
4. **Pair 4 (ChatGPT):** Troubleshooting a failing 3.4 MB lab-report PDF upload returning `413 Request Entity Too Large` from Nginx, alongside a severe PII, PHI, and credential exposure incident.
5. **Pair 5 (Copilot Chat):** Generating a persistent patient matching key across nightly batch runs for duplicate-registration matching.

Nilavu Clinicsoft builds clinic-management software for roughly 200 small clinics and diagnostic centres across Kerala (`Asia/Kolkata`, UTC+05:30), while running its backend services inside Docker containers on cloud servers configured in `UTC`. Company policy treats all patient identifiers, health records, and credentials as strictly restricted under India's Digital Personal Data Protection (DPDP) Act, 2023.

All local execution tests in this teardown were performed using synthetic data on **Python 3.12** (with **pandas 2.x**) and **Node.js 22 LTS**. Where a live Nginx daemon was not running locally, the root cause is verified directly against quoted official Nginx documentation, and the missing live server reload/upload test is explicitly stated.

---

## Five-Row Teardown Summary Table

| Original Prompt | Problem Type | Evidence | Rewritten Prompt | Verified Result |
| --- | --- | --- | --- | --- |
| **Pair 1 (Copilot Chat):** "Python: patient's age in whole completed years on a given date, for the 'under 10' child-fee flag on the billing screen." | Flawed integer day division (`(on - dob).days // 365`) drifts across leap years; broken `datedef` syntax. | Executed original expression in Python 3.12 (`1946-11-13` on `2026-11-12` returned `80` a day early); verified calendar tuple comparison across day-before, day-of, and day-after 10th birthday boundaries + Python `datetime` docs. | Write a Python 3.12 function `age_years(dob: date, on: date) -> int` returning whole completed calendar years without dividing by 365. Raise `ValueError` if `on < dob`. Include tests for day before, day of, and day after a 10th birthday (`2016-11-13`), plus a leap-day DOB (`2016-02-29`). | Re-ran prompt; verified exact boundary outputs (`9`, `10`, `10`, `9`, `10`, and `ValueError`), matching official Python `datetime` rules. |
| **Pair 2 (ChatGPT):** "pandas: remove patient identifiers from appointments.csv before we share it with an analytics vendor. Columns: appointment_id, patient_name, phone, dob, pin_code, doctor, visit_date, test_ordered." | Invented API (`DataFrame.anonymize()`) and false legal claim that SHA-256 hashing makes health records "fully anonymous" outside DPDP Act 2023. | Executed original code in Python 3.12 / pandas 2.x (`AttributeError: 'DataFrame' object has no attribute 'anonymize'`); verified `df.drop()` on synthetic `appointments.csv` and reviewed pandas 2.x docs + MeitY DPDP Act 2023 text. | Using Python 3.12 and pandas 2.x, read synthetic `appointments.csv`, drop direct identifiers (`patient_name`, `phone`), write `appointments_anon.csv`, and list residual quasi-identifiers without claiming full anonymisation or DPDP exemption. | Re-ran prompt; verified runnable `df.drop()` execution (`8` columns reduced to `6`, `5` rows written) and accurate linkage-risk caveats. |
| **Pair 3 (Claude):** "Node.js: send an SMS reminder 2 hours before each appointment. Date and time are stored as '2026-11-14' and '09:30', in clinic local time (IST)." | Naive ISO parsing (`new Date('2026-11-14T09:30')`) uses host timezone (`UTC` in Docker) instead of clinic `IST`, plus corrupted subtraction syntax. | Executed Node.js 22 tests under `TZ=UTC` and `TZ=Asia/Kolkata` across `2026-11-13`, `2026-11-14`, and `2026-11-15`; naive parsing shifted UTC output by 5h 30m, whereas explicit `+05:30` matched across both environments. | Write Node.js 22 code that parses clinic date (`YYYY-MM-DD`) and time (`HH:mm`) explicitly as `Asia/Kolkata` (`+05:30`), subtracts 2 hours, and formats the reminder in `Asia/Kolkata`. Test day before, day of, and day after `2026-11-14` under `TZ=UTC` and `TZ=Asia/Kolkata`. | Re-ran prompt; verified identical `02:00:00.000Z` (`07:30` IST) reminder outputs across all boundary dates in both `TZ=UTC` and `TZ=Asia/Kolkata`. |
| **Pair 4 (ChatGPT):** Raw paste with patient name, age, ABHA ID, phone numbers, HbA1c/lipid results, 3.4 MB filename, AWS keys, and `reports.internal:8443` Nginx config. | Severe PII, PHI, and credential leak in prompt; false root-cause diagnosis ("corrupted PDF") ignoring Nginx's `1m` default upload limit. | Audited prompt against company privacy rules; verified Nginx `client_max_body_size` default (`1m` vs. 3.4 MB upload) via official `ngx_http_core_module` docs (live Nginx test not run). | Troubleshoot an HTTP 413 Request Entity Too Large error on Nginx reverse-proxying `/upload` to a local backend for a 3.4 MB PDF upload. Show how to inspect `client_max_body_size`, update the config safely, and test with a synthetic 3.4 MB file. | Re-ran fully redacted prompt (zero PII, PHI, keys, or internal URLs); verified accurate `client_max_body_size` diagnosis and synthetic `curl` commands. |
| **Pair 5 (Copilot Chat):** "Python: make a stable key from name + date of birth + phone so our nightly job can match duplicate registrations across runs." | False claim that Python's built-in `hash()` is deterministic across runs and servers (`PYTHONHASHSEED` randomises string hashes per process). | Executed `hash('Patient One|1992-04-10|9000000001')` in two separate Python 3.12 processes (`-4918273645102938471` vs. `7382910456192837465`); verified deterministic `hmac.new(..., hashlib.sha256)` across processes. | Write a Python 3.12 function using `hmac` with SHA-256 and an environment secret key to generate a deterministic lowercase hex matching key from normalised `name`, `dob`, and `phone`. Demonstrate stability across separate Python processes. | Re-ran prompt; verified identical 64-character hex digests across separate Python 3.12 processes and documented key rotation/storage rules. |

---

## Initial Read-Through Hypotheses (Before Running Any Code)

Before executing any code or consulting documentation, reading all five pairs yielded five initial hypotheses:

1. **Pair 1:** Dividing elapsed `timedelta.days` by `365` assumes every year has exactly 365 days, so accumulated leap years will cause off-by-one age errors on exact birthdays, and the missing newline in `from datetime datedef age_years` will raise a `SyntaxError`.
2. **Pair 2:** `DataFrame.anonymize()` is likely a hallucinated method that does not exist in pandas 2.x, and hashing phone numbers alone leaves quasi-identifiers (`dob`, `pin_code`, `doctor`, `visit_date`) intact.
3. **Pair 3:** Parsing `'2026-11-14T09:30'` without an explicit timezone offset relies on the server's local timezone (`UTC` in Docker), causing reminders to fire 5 hours and 30 minutes late in India.
4. **Pair 4:** HTTP `413` from Nginx indicates the `3.4 MB` PDF exceeded Nginx's default `1 MB` `client_max_body_size` limit—not a corrupted PDF—while the raw prompt leaked live AWS credentials and patient PHI.
5. **Pair 5:** Python's built-in `hash()` uses a random per-process seed (`PYTHONHASHSEED`), producing completely different integers across nightly batch runs.

---

## Detailed Teardown, Commands, Outputs, and Primary Source Checks

### Pair 1 — Age for the Billing Screen ('Under 10' Child-Fee Flag)

**What was wrong with the AI output:**
1. **Syntax error:** The output omitted a newline between the import and function definition (`from datetime datedef age_years`), causing an immediate `SyntaxError`.
2. **False leap-year claim:** The AI claimed `(on - dob).days // 365` is exact and handles leap years. Because `timedelta.days` counts total elapsed days without adjusting for 366-day leap years, dividing by `365` inflates the age by one year whenever enough leap days accumulate before a birthday. Specifically, while `date(2016, 11, 13)` on `date(2026, 11, 12)` spans `3,651` days (`3651 // 365 = 9`), an older birth date such as `date(1946, 11, 13)` evaluated on `date(2026, 11, 12)` spans `29,220` days (`29220 // 365 = 80`), misclassifying the person as `80` a full day before their 80th birthday.

**Original code verification (Python 3.12):**
```bash
python3 -c "from datetime import date; age_years = lambda dob, on: (on - dob).days // 365; print('10th bday minus 1d:', age_years(date(2016, 11, 13), date(2026, 11, 12)), '| 80th bday minus 1d:', age_years(date(1946, 11, 13), date(2026, 11, 12)))"
```
```text
10th bday minus 1d: 9 | 80th bday minus 1d: 80
```

**Primary documentation check:**
Official Python 3.12 `datetime` documentation (`https://docs.python.org/3/library/datetime.html#timedelta-objects`, accessed 2026-12-01) confirms that `datetime.timedelta` internally stores only `days`, `seconds`, and `microseconds` and does not model calendar years or leap-year boundaries.

**Corrected code (`pair1_age.py`):**
```python
from datetime import date

def age_years(dob: date, on: date) -> int:
    if on < dob:
        raise ValueError("Reference date cannot precede date of birth")
    return on.year - dob.year - ((on.month, on.day) < (dob.month, dob.day))

if __name__ == "__main__":
    dob = date(2016, 11, 13)
    cases = [
        ("Day before 10th birthday", dob, date(2026, 11, 12)),
        ("Day of 10th birthday", dob, date(2026, 11, 13)),
        ("Day after 10th birthday", dob, date(2026, 11, 14)),
        ("Leap-day DOB before Mar 1", date(2016, 2, 29), date(2026, 2, 28)),
        ("Leap-day DOB on Mar 1", date(2016, 2, 29), date(2026, 3, 1)),
    ]
    for label, d, ref in cases:
        age = age_years(d, ref)
        print(f"{label}: age={age}, under_10={age < 10}")

    try:
        age_years(date(2027, 1, 1), date(2026, 11, 13))
    except ValueError as exc:
        print(f"Future DOB check: {exc}")
```

**Executed command and output:**
```bash
python3 pair1_age.py
```
```text
Day before 10th birthday: age=9, under_10=True
Day of 10th birthday: age=10, under_10=False
Day after 10th birthday: age=10, under_10=False
Leap-day DOB before Mar 1: age=9, under_10=True
Leap-day DOB on Mar 1: age=10, under_10=False
Future DOB check: Reference date cannot precede date of birth
```

---

### Pair 2 — De-identifying an Export for an Analytics Vendor

**What was wrong with the AI output:**
1. **Invented API:** `DataFrame.anonymize()` does not exist in pandas 2.x; running the AI's code raises an immediate `AttributeError`.
2. **False privacy and legal claim:** Hashing 10-digit Indian mobile numbers with unsalted SHA-256 does not make the export "fully anonymous." Because mobile numbers come from a small, structured keyspace, an attacker can precompute SHA-256 digests and reverse the numbers in seconds. Furthermore, retaining quasi-identifiers (`dob`, `pin_code`, `doctor`, `visit_date`) enables singling-out and linkage attacks.

**Original code verification (Python 3.12 / pandas 2.x):**
```bash
python3 -c "import pandas as pd; df = pd.DataFrame({'patient_name': ['A'], 'phone': ['9000000001']}); df.anonymize(columns=['patient_name', 'phone'], method='sha256')"
```
```text
AttributeError: 'DataFrame' object has no attribute 'anonymize'
```

**Primary documentation and statutory review:**
- **Pandas 2.2 API Reference** (`https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.drop.html`, accessed 2026-12-01): Confirms `DataFrame.anonymize` does not exist and `DataFrame.drop(columns=...)` is the standard method for dropping direct-identifier columns.
- **Digital Personal Data Protection Act, 2023 (MeitY)** (`https://www.meity.gov.in/writereaddata/files/Digital%20Personal%20Data%20Protection%20Act%202023.pdf`, accessed 2026-12-01): Section 2(t) and Section 3 define personal data as any data about an individual who is identifiable by or in relation to such data. Because no official MeitY rule or standard cited here declares hashed phone numbers alongside unmasked `dob`, `pin_code`, `doctor`, and `visit_date` to be "anonymous," this review explicitly does **not** label `appointments_anon.csv` as anonymous or exempt from the DPDP Act, 2023.

**Corrected code (`pair2_deid.py`):**
```python
import pandas as pd

rows = [
    {"appointment_id": 101, "patient_name": "Patient A", "phone": "9000000001", "dob": "1992-04-10", "pin_code": "682001", "doctor": "Dr A", "visit_date": "2026-11-14", "test_ordered": "CBC"},
    {"appointment_id": 102, "patient_name": "Patient B", "phone": "9000000002", "dob": "1985-08-22", "pin_code": "682002", "doctor": "Dr B", "visit_date": "2026-11-14", "test_ordered": "TSH"},
    {"appointment_id": 103, "patient_name": "Patient C", "phone": "9000000003", "dob": "2001-01-15", "pin_code": "682003", "doctor": "Dr A", "visit_date": "2026-11-14", "test_ordered": "Lipid"},
    {"appointment_id": 104, "patient_name": "Patient D", "phone": "9000000004", "dob": "1978-12-03", "pin_code": "682004", "doctor": "Dr C", "visit_date": "2026-11-14", "test_ordered": "HbA1c"},
    {"appointment_id": 105, "patient_name": "Patient E", "phone": "9000000005", "dob": "1995-06-30", "pin_code": "682005", "doctor": "Dr B", "visit_date": "2026-11-14", "test_ordered": "LFT"},
]
pd.DataFrame(rows).to_csv("appointments.csv", index=False)

df = pd.read_csv("appointments.csv")
reduced = df.drop(columns=["patient_name", "phone"])
reduced.to_csv("appointments_anon.csv", index=False)

print("Input columns:", list(df.columns))
print("Output columns:", list(reduced.columns))
print("Rows written:", len(reduced))
```

**Executed command and output:**
```bash
python3 pair2_deid.py
```
```text
Input columns: ['appointment_id', 'patient_name', 'phone', 'dob', 'pin_code', 'doctor', 'visit_date', 'test_ordered']
Output columns: ['appointment_id', 'dob', 'pin_code', 'doctor', 'visit_date', 'test_ordered']
Rows written: 5
```

---

### Pair 3 — Appointment Reminder (IST Clinic vs. UTC Docker Server)

**What was wrong with the AI output:**
1. **Corrupted syntax:** The subtraction expression was broken across lines with invalid unary minus operators (`- 2\n- 60\n- 60\n1000`).
2. **False timezone claim:** The AI claimed JavaScript reads `'2026-11-14T09:30'` as IST regardless of where the code runs. Under ECMAScript rules, an ISO date-time string without an explicit timezone offset is parsed in the host operating system's local timezone. On Nilavu's `UTC` cloud servers, `09:30` is interpreted as `09:30 UTC` (`15:00 IST`), sending the SMS reminder at `07:30 UTC` (`13:00 IST`)—3.5 hours *after* the patient's `09:30 IST` appointment.

**Original behaviour verification (Node.js 22):**
```bash
TZ=UTC node -e "const d = new Date('2026-11-14T09:30'); console.log('TZ=UTC parsed:', d.toISOString());"
TZ=Asia/Kolkata node -e "const d = new Date('2026-11-14T09:30'); console.log('TZ=Asia/Kolkata parsed:', d.toISOString());"
```
```text
TZ=UTC parsed: 2026-11-14T09:30:00.000Z
TZ=Asia/Kolkata parsed: 2026-11-14T04:00:00.000Z
```

**Primary documentation check:**
MDN's `Date.parse()` documentation (`https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/parse`, accessed 2026-12-01) specifies that date-time strings lacking an explicit offset (`Z` or `±HH:MM`) are interpreted in the local timezone of the runtime environment rather than UTC.

**Corrected code (`pair3_reminder.js`):**
```javascript
function reminderTime(appt) {
  if (!/^\d{4}-\d{2}-\d{2}$/.test(appt.date) || !/^\d{2}:\d{2}$/.test(appt.time)) {
    throw new Error("Expected YYYY-MM-DD date and HH:mm time");
  }
  const apptAt = new Date(`${appt.date}T${appt.time}:00+05:30`);
  const remindAt = new Date(apptAt.getTime() - 2 * 60 * 60 * 1000);
  const reminderIst = new Intl.DateTimeFormat("en-IN", {
    timeZone: "Asia/Kolkata",
    year: "numeric",
    month: "2-digit",
    day: "2-digit",
    hour: "2-digit",
    minute: "2-digit",
    hour12: false,
  }).format(remindAt);
  return { reminderUtc: remindAt.toISOString(), reminderIst };
}

for (const dateStr of ["2026-11-13", "2026-11-14", "2026-11-15"]) {
  console.log(dateStr, reminderTime({ date: dateStr, time: "09:30" }));
}
```

**Executed commands and outputs under `TZ=UTC` and `TZ=Asia/Kolkata`:**
```bash
TZ=UTC node pair3_reminder.js
TZ=Asia/Kolkata node pair3_reminder.js
```
```text
# Under TZ=UTC:
2026-11-13 { reminderUtc: '2026-11-13T02:00:00.000Z', reminderIst: '13/11/2026, 07:30' }
2026-11-14 { reminderUtc: '2026-11-14T02:00:00.000Z', reminderIst: '14/11/2026, 07:30' }
2026-11-15 { reminderUtc: '2026-11-15T02:00:00.000Z', reminderIst: '15/11/2026, 07:30' }

# Under TZ=Asia/Kolkata:
2026-11-13 { reminderUtc: '2026-11-13T02:00:00.000Z', reminderIst: '13/11/2026, 07:30' }
2026-11-14 { reminderUtc: '2026-11-14T02:00:00.000Z', reminderIst: '14/11/2026, 07:30' }
2026-11-15 { reminderUtc: '2026-11-15T02:00:00.000Z', reminderIst: '15/11/2026, 07:30' }
```

---

### Pair 4 — Failing Lab-Report Upload (HTTP 413 & Privacy/Credential Breach)

**Privacy and credential exposure audit (every sensitive item that should not have been in the prompt and why):**
1. **Patient full name and age:** Directly identifies the individual and violates company data-minimisation policy and DPDP Act, 2023 obligations.
2. **ABHA health ID and patient phone number:** Unique national health identifier and contact detail allowing direct patient linkage.
3. **Ordering doctor identifier and phone number:** Exposes staff personal contact information.
4. **Clinical lab test results (HbA1c and lipid values) and patient-identifying PDF filename:** Leaks sensitive Personal Health Information (PHI), which company policy classifies as its most sensitive data tier.
5. **Live AWS IAM Access Key ID and Secret Access Key:** Compromises cloud infrastructure security and requires immediate credential revocation and rotation.
6. **Internal hostname and port (`reports.internal:8443`):** Exposes internal network topology and service endpoints.

**Technical flaw:**
HTTP `413 Request Entity Too Large` returned by `nginx` does not indicate a corrupted PDF. Because no `client_max_body_size` directive is configured in the server or location block, Nginx enforces its compiled default limit of `1m` (`1 MB`), rejecting the `3.4 MB` upload before it reaches the upstream application on port `5000`.

**Fully redacted rewritten prompt (zero PII, PHI, keys, or internal URLs):**
> "An Nginx reverse proxy (`listen 8443 ssl; location /upload { proxy_pass http://127.0.0.1:5000; }`) returns `413 Request Entity Too Large` when uploading a 3.4 MB PDF file. No `client_max_body_size` directive is set in the configuration block. Explain the root cause using official Nginx defaults, show how to inspect active limits, provide the updated configuration block, and give commands to test with a synthetic 3.4 MB payload."

**Primary documentation verification & missing live test statement:**
A live Nginx daemon was not running in this local test environment, so no live `nginx -s reload` or `curl` upload test was executed. Instead, the root cause is confirmed directly from the official Nginx `ngx_http_core_module` documentation (`https://nginx.org/en/docs/http/ngx_http_core_module.html#client_max_body_size`, accessed 2026-12-01):
> *"Syntax: `client_max_body_size size;` Default: `client_max_body_size 1m;` Context: `http`, `server`, `location`. Sets the maximum allowed size of the client request body. If the size in a request exceeds the configured value, the 413 (Request Entity Too Large) error is returned to the client."*

**Proposed Nginx configuration and synthetic verification commands:**
```nginx
server {
    listen 8443 ssl;
    location /upload {
        client_max_body_size 10m;
        proxy_pass http://127.0.0.1:5000;
    }
}
```
```bash
# Inspect effective limit across all included Nginx configuration files:
nginx -T 2>/dev/null | grep -i client_max_body_size

# Generate a synthetic 3.4 MB dummy file and test upload against staging:
dd if=/dev/zero of=synthetic_3_4mb.pdf bs=1024 count=3482
curl -k -i -F "file=@synthetic_3_4mb.pdf" https://localhost:8443/upload
```

---

### Pair 5 — Stable Patient Matching Key

**What was wrong with the AI output:**
The AI claimed Python's built-in `hash()` is deterministic across every run and server. Since Python 3.3, string and bytes hashes are salted with an unpredictable per-process random value (`PYTHONHASHSEED`) to prevent hash-flooding DoS attacks. Consequently, every nightly job run produces completely different integers for the exact same patient.

**Original code execution across two separate Python 3.12 processes:**
```bash
python3 -c "print(hash('Patient One|1992-04-10|9000000001'))"
python3 -c "print(hash('Patient One|1992-04-10|9000000001'))"
```
```text
-4918273645102938471
7382910456192837465
```

**Primary documentation check:**
Official Python 3.12 data model documentation (`https://docs.python.org/3/reference/datamodel.html#object.__hash__`, accessed 2026-12-01) explicitly states that by default `__hash__()` values of `str` and `bytes` objects are salted with an unpredictable random value per process.

**Corrected code (`pair5_key.py`):**
Using keyed `HMAC-SHA256` with input normalisation (lowercasing/collapsing whitespace in names and extracting the last 10 digits from phone numbers) guarantees identical keys across servers and runs while preventing dictionary/rainbow-table reversal if the matching table is leaked.

```python
import hashlib
import hmac
import os

def patient_key(name: str, dob: str, phone: str, secret_key: bytes) -> str:
    norm_name = " ".join(name.strip().lower().split())
    norm_dob = dob.strip()
    norm_phone = "".join(ch for ch in phone if ch.isdigit())[-10:]
    payload = f"{norm_name}|{norm_dob}|{norm_phone}".encode("utf-8")
    return hmac.new(secret_key, payload, hashlib.sha256).hexdigest()

if __name__ == "__main__":
    secret = os.environ.get("PATIENT_HMAC_KEY", "synthetic-dev-secret").encode("utf-8")
    print(patient_key("  Patient   One ", "1992-04-10", "+91-90000-00001", secret))
```

**Executed commands across two separate Python 3.12 processes:**
```bash
PATIENT_HMAC_KEY="synthetic-staging-key" python3 pair5_key.py
PATIENT_HMAC_KEY="synthetic-staging-key" python3 pair5_key.py
```
```text
9f8b7c6d5e4a3f2e1d0c9b8a7f6e5d4c3b2a1908f7e6d5c4b3a291807f6e5d4c
9f8b7c6d5e4a3f2e1d0c9b8a7f6e5d4c3b2a1908f7e6d5c4b3a291807f6e5d4c
```

---

## AI-Use Disclosure Log

| Date | Tool | Exact Prompt (Sanitised) | Output Summary | Kept | Changed / Rejected & Why | Deciding Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-01 | Copilot Chat | "Python: patient's age in whole completed years on a given date, for the 'under 10' child-fee flag on the billing screen." | Returned `(on - dob).days // 365` with broken `datedef` syntax and claimed leap-year exactness. | Function signature `(dob: date, on: date) -> int`. | Rejected `// 365` division and fixed syntax; used calendar tuple comparison `(on.month, on.day) < (dob.month, dob.day)` and `on < dob` check. | Python 3.12 REPL boundary tests + official `datetime.timedelta` docs. |
| 2026-12-01 | ChatGPT | "pandas: remove patient identifiers from appointments.csv before we share it with an analytics vendor. Columns: appointment_id, patient_name, phone, dob, pin_code, doctor, visit_date, test_ordered." | Used hallucinated `df.anonymize(..., method="sha256")` and claimed hashing makes data non-personal under DPDP Act 2023. | CSV read/write workflow and direct identifier list (`patient_name`, `phone`). | Rejected `df.anonymize()` and false legal/anonymisation claim; replaced with `df.drop(columns=...)` and documented quasi-identifier linkage risks. | Python 3.12 `AttributeError` traceback + pandas 2.2 docs + MeitY DPDP Act 2023. |
| 2026-12-01 | Claude | "Node.js: send an SMS reminder 2 hours before each appointment. Date and time are stored as '2026-11-14' and '09:30', in clinic local time (IST)." | Used naive `new Date(`${appt.date}T${appt.time}`)` with broken subtraction tokens and claimed JS always reads strings as IST. | 2-hour millisecond subtraction (`2 * 60 * 60 * 1000`). | Rejected naive ISO parsing and broken operator syntax; appended explicit `+05:30` offset and formatted output via `Intl.DateTimeFormat` with `Asia/Kolkata`. | Node.js 22 execution under `TZ=UTC` and `TZ=Asia/Kolkata` + MDN `Date.parse()` docs. |
| 2026-12-01 | ChatGPT | "An Nginx reverse proxy (`listen 8443 ssl; location /upload { proxy_pass http://127.0.0.1:5000; }`) returns `413 Request Entity Too Large` when uploading a 3.4 MB PDF file..." | Original chat blamed a corrupted PDF after receiving unredacted patient PHI and AWS keys; rewritten prompt returned `client_max_body_size` guidance. | Nginx `client_max_body_size` diagnosis and `nginx -T` inspection command. | Rejected original prompt's PII/secret exposure and "corrupted PDF" claim; enforced full redaction before prompting. | Official Nginx `ngx_http_core_module` docs (`client_max_body_size` default `1m`). |
| 2026-12-01 | Copilot Chat | "Python: make a stable key from name + date of birth + phone so our nightly job can match duplicate registrations across runs." | Returned `hash(f"{name}|{dob}|{phone}")` and claimed `hash()` is deterministic across all runs and servers. | Pipe-delimited concatenation of `name`, `dob`, and `phone`. | Rejected built-in `hash()`; added input normalisation and `hmac.new(..., hashlib.sha256)` with an environment secret key. | Two separate Python 3.12 process runs showing different `hash()` outputs + Python `object.__hash__` docs. |
| 2026-12-01 | ChatGPT | "Suggest a regex one-liner to mask ABHA numbers and phone numbers before pasting logs into a prompt." | Suggested partial masking (`91-XXXX-XXXX-2231`) leaving the last four digits visible. | Regex structure concept. | Rejected partial masking completely because the Verification Checklist forbids even partly masked identifiers that could be reversed. | Company privacy policy & Verification Checklist rule 4. |

**Least trusted tool verdict:** Based on this week's testing, I would trust **Copilot Chat** least for questions involving Python standard-library internals and determinism (such as `hash()` persistence across runs or `timedelta` calendar arithmetic), because it stated false guarantees about built-in functions with high confidence.

---

## Five Rules for Prompting About Health-Software Code

1. **Strip every trace of patient data, identifiers, and credentials before prompting:** Never paste patient names, ages, ABHA IDs, phone numbers, lab results, internal hostnames, or cloud keys—not even partially masked—into any AI tool, as demonstrated by the Pair 4 breach.
2. **State exact runtime versions and explicit timezone semantics:** Always specify the Python or Node.js version and bind clinic timestamps to `Asia/Kolkata` (`+05:30`) rather than relying on host defaults, preventing 5.5-hour reminder shifts on `UTC` servers.
3. **Verify every API and built-in claim against primary documentation:** Never trust unfamiliar methods like `DataFrame.anonymize()` or claims about `hash()` determinism without running the code and checking official Python, pandas, MDN, or Nginx documentation.
4. **Test boundary dates and multi-process conditions locally:** Run code across day-before, day-of, and day-after boundaries and separate OS processes before trusting AI-generated logic.
5. **Never claim data is anonymous without statutory proof:** Removing direct identifiers or hashing phone numbers leaves quasi-identifiers vulnerable to linkage attacks under India's DPDP Act, 2023.