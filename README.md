Prompt Teardown — Nilavu Clinicsoft (AI Sprint 1)

Verified engineering review of five AI-generated code and troubleshooting prompts for Nilavu Clinicsoft (Kochi, Kerala — timezone Asia/Kolkata, UTC+05:30).

Full Report

Read the complete teardown, executed test outputs, documentation checks, rewritten prompts, and disclosure log in teardown.md.

Audited Scenarios

Pair 1 (Age Calculation): Replacing approximate days // 365 division with exact calendar-date comparison and leap-day handling.

Pair 2 (Data De-identification): Replacing non-existent DataFrame.anonymize() with standard pandas 2.x column removal on synthetic appointments.csv and evaluating quasi-identifier re-identification risks.

Pair 3 (Appointment Reminders): Enforcing explicit ISO-8601 timezone offsets and verifying consistent UTC/IST execution under TZ=UTC and TZ=Asia/Kolkata.

Pair 4 (Nginx HTTP 413 Troubleshooting): Stripping credentials and patient identifiers before LLM troubleshooting and inspecting client_max_body_size vs. upstream limits.

Pair 5 (Persistent Patient Identifiers): Demonstrating cross-process PYTHONHASHSEED randomization in Python's built-in hash() and recommending keyed HMAC/tokenisation over plain SHA-256.
