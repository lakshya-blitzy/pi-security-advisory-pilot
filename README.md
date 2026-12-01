# PI Security Advisory Pilot — Single Repository

Purpose: a small pilot to verify that the Blitzy Proactive Insights Security dependency scanner
recognizes the Python `requirements.txt` format and reports the expected advisory candidates.

## Safety
This is a static dependency-scanning fixture only. Do not install, build, execute, or deploy it.

## Contents
- `python/requirements.txt`: deliberately outdated package pins for scanner validation.
- `docs/expected-advisories.csv`: candidate advisory IDs and the reason each version was selected.

## Candidate advisory checks

| Advisory | Package/version | Evidence |
|---|---|---|
| CVE-2022-28347 | Django 2.2.0 | OSV lists Django 2.2.x affected before 2.2.28 |
| CVE-2025-64459 | Django 2.2.0 | GitHub Advisory Database includes versions below 4.2.26; official Django notice says unsupported older series were not evaluated and may also be affected |
| CVE-2025-71176 | pytest 8.3.3 | Affected pytest versions are before 9.0.3 |

Important: these are candidate expectations, not a promise that Blitzy will emit all three. Scanner database coverage, ecosystem mapping, and advisory matching can differ. CVE-2025-64459 has an especially important database-range nuance for unsupported Django 2.2.x; confirm whether the staging scanner reports it.

## Pilot procedure
1. Push this folder as a single GitHub repository.
2. Onboard the default branch in Blitzy staging.
3. Run one Proactive Insights Security scan.
4. Record total advisories, unique advisory IDs, package names/versions, and scan duration.
5. Compare the output with `docs/expected-advisories.csv`.
6. Only after this pilot succeeds, expand this same repository with additional validated package/version pairs and proper lockfiles.

## Success criteria
- Scanner recognizes `python/requirements.txt`.
- It reports the expected advisory IDs supported by its database.
- Results identify Django and pytest with the pinned versions.
- No scanner/parser errors.
