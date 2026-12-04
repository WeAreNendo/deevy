---
"@deevy/server": patch
---

**The server image runs on a rebuilt base with zstd's fix** (`libzstd1` 1.5.7+dfsg-1+deb13u1), closing CVE-2026-124851, an information disclosure in Zstandard. The same base moves Node to 24.23.0, OpenSSL to 3.5.9 and glibc to 2.41-12+deb13u5. Nothing to change on your side: pull the new image.
