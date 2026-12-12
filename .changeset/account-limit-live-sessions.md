---
'@factiii/auth': patch
---

The per-device account limit (`maxAccounts`) counts only live sessions. Before, it counted every session id in the cookie, including revoked or deleted ones. So signing back in to an account on a full device was refused, because that account's old session, just revoked by the re-login, still took a slot, and the refusal came after the old session was already gone. A refused sign-in now also revokes the session made for it, which nothing would ever use. This replaces the factiii app's local patch (`patches/@factiii__auth@1.0.1.patch`).
