---
"@factiii/stack": patch
---

`@factiii/auth` moved to its own repository, github.com/factiii/auth, and is no longer a hard dependency of `@factiii/stack`. The auth addon still loads `@factiii/auth` when the project has it installed, and uses its inline fallback when it does not. Installing `@factiii/stack` no longer pulls in the auth library and its dependencies.

This is the last planned release. `@factiii/stack` has been unmaintained since 2026-07.
