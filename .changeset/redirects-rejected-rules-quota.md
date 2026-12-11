---
"@cloudflare/workers-shared": patch
---

Stop rejected `_redirects` rules from counting towards the static and dynamic rule limits

Lines rejected for an invalid destination, status code, proxy target or duplicate path no longer use up the rule limits, so they can no longer push valid rules later in the file over the limit.
