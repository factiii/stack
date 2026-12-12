---
'@factiii/auth': patch
---

The emailed 2FA reset (`twoFaReset`, `twoFaResetVerify`) refuses an account whose email is not confirmed, when the app uses email verification (`features.emailVerification`, on by default). A code sent to an unconfirmed address could reach someone else, who could then turn 2FA off. The refusal comes after the password check, so it reveals nothing to someone without the password. A blocked user gets out by resetting their password: using the emailed link confirms the address. Apps with email verification off are unchanged.
