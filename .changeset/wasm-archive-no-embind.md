---
textmatelib: patch
---

The WebAssembly static archive (`libtml-<variant>.a`) no longer contains the embind JavaScript bindings. They now build into the browser target only, so Unity Web builds that link the archive no longer fail with undefined `_embind_*` symbols. The build now fails if the archive references any `_embind_`/`_emval_` symbol.
