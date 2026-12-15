---
'@factiii/auth': minor
---

Sign-in and 2FA recovery no longer tell a stranger anything about an account, and every code check has a cap.

- `login` checks the password before saying anything about the account. A missing account, a wrong password and an account that signs in another way (Google, Apple, a passkey, email) all get `FORBIDDEN` "Invalid credentials.", in about the same time. "Your account has been banned." / "deactivated." now come only after the right password. The old "This account uses Google sign-in…" and passkey hints are gone, because they named how a stranger's account signs in.
- `twoFaReset` answers a missing account, a wrong password, an account with no password and one without 2FA the same way (`FORBIDDEN` "Invalid credentials."). It used to answer `UNAUTHORIZED` for some and `BAD_REQUEST` "Social login accounts cannot use 2FA reset." for others.
- `twoFaResetVerify` allows 5 tries per username per 15 minutes, then answers `TOO_MANY_REQUESTS`. An unknown username and a wrong code both get `FORBIDDEN` "Invalid or expired code." (was `NOT_FOUND` "User not found" and "Invalid or expired OTP").
- The per-account cap on 2FA codes (10 per 15 minutes) now applies to password login too, where it used to apply only to email sign-in, magic links and OAuth.
- Both caps use `emailLogin.rateLimit` when the app configures it. Without it they count in the server process, which still caps a brute force but counts each process on its own; apps running several processes should configure the shared limiter.
