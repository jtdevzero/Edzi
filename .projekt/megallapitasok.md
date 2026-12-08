# Megállapítások – Edzi

- A fő termék a `mobile/` Expo app; weben az AsyncStorage localStorage-ba ír. A `backend/` régi prototípus, az élő app nem hívja.
- A helyi séma `version: 4`, a `normalizeState()` tölti ki a hiányzó mezőket; külön migrációs függvény nincs, a régi mentések normalizálással olvashatók.
- Sérült helyi adatnál az app nem írja felül üressel a tárolót (`storageBlocked`), helyreállító képernyőt mutat. Ezt minden változtatásnál meg kell őrizni.
- A felhős funkciók (Supabase Vault, céh, AI) csak `EXPO_PUBLIC_*` környezeti változókkal kapcsolnak be; a GitHub Pages buildben nincsenek beállítva.
- A PR-CI erős (teszt, build, Expo Doctor, Playwright 390/320px, offline), de a Deploy web workflow ezek nélkül élesít a main pushra.
- A „cinematic” képek nagyon kis felbontásúak (110–205px), blurRadius-szal elmosva jelennek meg.
- A README több ütem leírását halmozza, a címe még „Anime Fitness”.
- Nyitott PR 2026-12-08-án nem volt; nyitott issue-k: #2, #7, #9.
- Döntés: a TV-nézetet egyelőre nem tekintjük kiadási feltételnek, amíg JT nem dönt róla (telefonos edzéskövető).
