---
'@solana/subscribable': patch
---

Fix `bridgeStoreToAsyncIterable` on Node 20, where it threw `Promise.withResolvers is not a function`.
