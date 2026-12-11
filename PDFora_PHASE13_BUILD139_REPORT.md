# PDFora Phase 13 — Build 139

## Scope

Continued from the consolidated Build 138 source. This batch repairs two concrete certificate-signing workflow issues without replacing the existing PDFora architecture.

## Code changes

### 1. Correct pyHanko certificate validity parsing
- pyHanko uses `asn1crypto.x509.Certificate` for the signing certificate.
- Build 138 attempted to read validity dates using `cryptography`-style attributes, which do not match pyHanko's ASN.1 certificate representation.
- Added `_certificate_validity_window()` to read `tbs_certificate.validity.not_before/not_after` and normalize both values to timezone-aware UTC datetimes.
- Kept a compatibility fallback for cryptography-style certificate objects.

### 2. Existing signature-field handling
- Added PDF widget inspection before signing.
- If the requested field name already belongs to a signature widget, the signer reuses the existing field and calls pyHanko with `existing_fields_only=True`; it does not ask pyHanko to create a duplicate field.
- If the name belongs to a text or other non-signature widget, signing is rejected with a clear validation error.
- New field names containing periods are rejected because pyHanko's `SigFieldSpec` does not permit periods. Existing fully-qualified signature field names are preserved.
- Repeated widgets for the same logical signature field are allowed.

### 3. Regression tests
- ASN.1 certificate validity parsing and UTC normalization.
- Existing signature widget detection and reuse boundary.
- Non-signature field-name collision rejection.
- New dotted field-name rejection and existing dotted field-name preservation.
- Repeated widgets for one signature field.

## Verification

- Focused PDF processing, editor, OCR, OCR resource-safety and signing tests: **128 passed**.
- `python -m compileall -q app tests`: **passed**.
- Full backend suite: collection is blocked in this environment by missing `psycopg` for six PostgreSQL-dependent test modules; this is not reported as a passing full-suite run.
- pyHanko 0.25.3 could not be downloaded because package-index DNS/network access is unavailable. Therefore, a real PKCS#12-to-CMS/PAdES signing and independent validation run remains unverified here.

## Production status

This batch improves the signing implementation but does **not** certify PAdES as production-ready. A deployment/CI environment with the pinned pyHanko dependency must still run a real certificate-backed signing test and validate the resulting PDF signature, trust chain, revocation status and timestamp policy.
