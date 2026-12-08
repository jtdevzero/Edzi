# PROJEKT – Edzi

> Vázlat a projektvezető ügynöktől (2026-12-08). A kiadási definíciót JT hagyja jóvá; ezt a fájlt soha nem merge-eljük automatikusan.

## Mi ez

Az **Edzi** egy telefonra optimalizált, offline-first edzés-, tanulás- és naplókövető PWA anime RPG játékelemekkel (XP, szintek, streak, questek, bossok, Hunter World térkép). Expo / React Native Web alapú, a `main` ágról GitHub Action buildeli és teszi ki a `gh-pages` ágra: https://jtdevzero.github.io/Edzi/

A repó részei:
- `mobile/` – **a fő termék** (Expo app, a webes build ez).
- `backend/` – régi, egyfelhasználós Node/Express prototípus (Claude-alapú coach). Az élő app nem használja.
- `supabase/` – opcionális Cloud Vault, online céh és AI Sensei SQL/Edge Function. Alapértelmezetten nincs bekapcsolva (#7, #9 issue).

## Kiadás definíciója (vázlat, JT jóváhagyására vár)

- [ ] A https://jtdevzero.github.io/Edzi/ betölt konzolhiba nélkül 390px-es mobil- és 1440px-es asztali nézetben.
- [ ] Fő út végigjárható újratöltéssel együtt: karakter létrehozása → edzés naplózása (súlyzós sorozattal) → XP/szint frissül → quest teljesítése → Statisztika fül mutatja az adatot → újratöltés után minden megmarad.
- [ ] Exportált mentés visszatölthető; sérült helyi adat esetén nincs csendes felülírás (helyreállító képernyő jelenik meg).
- [ ] Minden tárolóművelet try/catch-ben van, privát módban/letiltott tárolóval az app nem omlik össze, figyelmeztetést mutat.
- [ ] Offline újratöltés működik (service worker), személyes adat nem kerül a Cache API-ba.
- [ ] 320px-es keskeny nézetben nincs vízszintes görgetés, a gombok legalább 44px-esek.
- [ ] A PR-CI zöld: `npm test`, `npm run build:web`, Expo Doctor, Playwright mobil smoke.
- [ ] Élesítés (Deploy web) csak ugyanazok után az ellenőrzések után történik, amelyek a PR-en futnak.
- [ ] Nincs kritikus npm audit jelzés; a magas jelzések triage-elve (#2).
- [ ] Billentyűzettel (Tab/Enter) a fő út asztali böngészőben végigjárható, látható fókusszal.
- [ ] ❓ JT döntése: kell-e TV-nézet (1920px, nyilas/Enter navigáció)? Edzéskövetőnél valószínűleg nem kiadási feltétel.
- [ ] ❓ JT döntése: fizikai iPhone Safari és Android teszt kiadási feltétel-e, vagy elég a Chromium mobil smoke?
- [ ] ❓ JT döntése: a felhős funkciók (Cloud Vault, online céh, AI Sensei) a kiadás részei, vagy maradnak kikapcsolva (külön kiadás)?
- [ ] ❓ JT döntése: natív iOS (EAS → TestFlight) része-e az 1.0 kiadásnak, vagy csak a PWA?

## Hátralévő lépések

1. **Fontos hiba – piros PR-CI:** az `expo-doctor@latest` 9 lemaradt Expo SDK 58-csomagot jelez (pl. `expo` 58.0.16 → ~58.1.1, `react-native` 0.88.0 → 0.88.1), ezért minden PR `validate` jobja piros. Javítás: `cd mobile && npx expo install --fix`, majd teszt, build és smoke (függőség- és lockfile-változás, ezért jóváhagyással megy).
2. **Fontos hiba – élesítési kapu:** a `deploy-web.yml` csak `npm test`-et futtat élesítés előtt; vegye át a PR-CI ellenőrzéseit (build + Playwright smoke), vagy csak sikeres CI után fusson.
3. **Kiadást blokkoló – függőségi biztonság:** npm audit magas/közepes jelzéseinek triage-e és javítása (#2 issue), egy PR-ben.
4. **Kiadást blokkoló – billentyűzetes navigáció:** asztali böngészőben látható fókusz és Tab/Enter használhatóság a fő úton (onboarding, naplózás, alsó menü).
5. **Fontos hiba – független QA alapfelmérés javításai:** az első teljes QA (mobil/asztal, konzol, tárolás) hibalistájának legsúlyosabb pontja.
6. **Csiszolás – képek felbontása:** a `mobile/assets/art/*.jpg` képek nagyon kis felbontásúak (110–205px szélesek), teljes szélességre nyújtva elmosódnak; nagyobb felbontású változat vagy vektoros elem.
7. **Csiszolás – README rendbetétele:** a cím még „Anime Fitness”, a „Következő ütemek” szakasz elavult, az ütemleírások egymásra torlódnak; rövid, aktuális README.
8. **Döntés után – `backend/` mappa sorsa:** archiválás/eltávolítás vagy megtartás (❓ JT döntése), mert az élő app nem használja.
9. **Döntés után – felhős funkciók aktiválása** (#7, #9): csak JT döntése és élő adatvédelmi/jogosultsági teszt után.

## Ismert hibák

Még nincs független QA; a kódátnézés alapján:
- `.github/workflows/deploy-web.yml:29-31` – élesítés előtt csak `npm test` és export fut, a Playwright smoke és az Expo Doctor nem; a README szerint „a GitHub Pages csak zöld teszt után frissülhet”, ezt semmi nem kényszeríti ki.
- `mobile/src/components/CinematicArt.jsx:20-25` – a háttérképek 205×177, 150×140 és 110×230 px-esek, `resizeMode="cover"`-rel teljes szélességre nyújtva; elmosódott, pixeles megjelenés várható.
- `README.md:1` – a cím „Anime Fitness”, az app neve Edzi; `README.md:31` – a „Következő ütemek” szakasz elavult (pl. az Expo SDK, a Supabase és a sablonok már megvannak).
- `backend/data/user.json` – verziókövetett egyfelhasználós állapotfájl (jelenleg üres értékekkel). Titok nincs benne, de a backend nem többfelhasználós.
- Nyitott issue-k: #2 (függőségi jelzések), #7 (Cloud Vault aktiválás), #9 (AI Sensei és online céh éles backend).
- Titkos kulcsot, jelszót vagy tokent a kódban nem találtam (a Supabase/Anthropic kulcsok környezeti változóból jönnek).

## Utolsó QA-ítélet

2026-12-08 – **Élesíthető** (a PROJEKT.md-PR, csak dokumentáció). Az app állapota: az app betölt 0 konzolhibával, build és teszt zöld, fő onboarding-út és tárolás rendben; kritikus/fontos új hiba nincs, apró: fókusz Enter után elvész, félrevezető üzenet letiltott tárolónál, 8–10 px díszítő címkék. Részletek: a PR #13 QA-kommentje.

## Mentett adatok formátuma

Ezek módosítása **tiltja az automatikus merge-et**. Weben az AsyncStorage a `localStorage`-ba ír.

| Kulcs / fájl | Hol | Tartalom |
|---|---|---|
| `animefitness:state` | `mobile/src/game/store.js:3` | Fő állapot, `version: 4`: `character`, `activities`, `questCompletions`, `settings.weeklyGoals`, `program`, `programDays`, `bodyMeasurements`, `recoveryEntries`, `trainingPlan`, `guild`, `supersets`, `preferences.appMode`, `profile.goalWeightKg`, `lastBackupAt`. Normalizálás: `normalizeState()`. |
| `animefitness:session` | `mobile/src/game/GameContext.jsx:20` | Folyamatban lévő edzés (újratöltés-biztos edzésmód). |
| `animefitness:pomodoro` | `mobile/src/components/Pomodoro.jsx:12` | Futó pomodoro időzítő állapota. |
| Mentésfájl (JSON export) | `mobile/src/game/backup.js` | `{ app: "edzi", exportedAt, state }`; az import szigorúan validál (`parseBackup`). |
| Supabase táblák | `supabase/*.sql` | `edzi_snapshots`, `edzi_guilds`, `edzi_guild_members`, `edzi_guild_contributions`, `edzi_ai_usage` (opcionális, alapból kikapcsolva). |
| `backend/data/user.json` | `backend/` | A régi backend állapotfájlja (az élő app nem használja). |
| Service worker cache | `mobile/public/sw.js:2` | `edzi-cinematic-v7` – csak statikus app-shell, személyes adat nincs benne. |

A Cloud Vault munkamenet-tokenje szándékosan nincs tárolva (`mobile/src/cloud/session.jsx`).
