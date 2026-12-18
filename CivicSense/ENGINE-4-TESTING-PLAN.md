# Engine 4 — Testing and Validation

## Included existing validation/security code
- `ImageValidator.java` — reads uploaded images and returns an informational validity score.
- `PasswordUtil.java` — BCrypt hashing/matching and password-strength checks.
- `OtpUtil.java` — secure six-digit OTP and token generation.
- `LevenshteinUtil.java` — string distance/similarity helper.

## Important source-project finding
The uploaded ZIP contains an empty `backend/src/test/java/` directory and **no existing test classes**. Therefore this engine includes the real validation utilities plus this test plan; it does not represent unimplemented tests as completed code.

## Suggested validation checklist
1. Password: reject null/short passwords; check uppercase, lowercase and digit requirements; verify a hash matches its original password and does not match a different password.
2. OTP: verify generated OTPs are six digits; verify generated tokens are non-empty and unique across repeated calls.
3. Image: null/unreadable streams return null; valid image streams decode; null image scores 0 and a valid image scores 1.
4. Similarity: identical strings score 1; empty strings score 1; null input returns 0; known edit-distance examples return expected values.
5. Integration/security: test login for each role, role-based route restrictions, inactive-user access revocation, CSRF/origin rejection, and database persistence.
6. Upload: test allowed image types, invalid files, size limits, and storage failure paths.

## Running the existing project tests
From the complete project after combining all four engine ZIPs:
```bash
cd CivicSense/backend
mvn test
```
The project currently has no test classes, so Maven may report that there are no tests to run. Add JUnit test dependencies and test classes before treating the checklist as automated coverage.
