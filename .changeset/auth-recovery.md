---
'@factiii/auth': patch
---

Two account-recovery hardenings:

- New TOTP secrets are 160 bits (32 Base32 characters), the key size RFC 4226 recommends, up from 80 bits (16). `generateTotpSecret()` defaults to 32; existing 16-character secrets keep verifying.
- Using a password-reset link marks the account's email confirmed (`emailVerificationStatus: 'VERIFIED'`, `otpForEmailVerification` cleared), since the link only goes to that inbox. `hooks.onEmailVerified` fires when the address was not already confirmed.
