---
'@mastra/server': patch
---

Fixed `mastra build` tree-shaking away the client-disconnect fix for streaming custom routes. `retainRequestWhileBodyIsOpen` now keeps its retained request reachable from the returned response body, so bundlers can no longer see the argument as unused and drop it.

Fixes #31937.
