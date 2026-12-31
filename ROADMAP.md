# ROADMAP — AudioScanner

Flutter appka: akustická mapa místnosti z mikrofonu + ARKit/ARCore, impulzní odezva, export FRD a návrh beden.

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: hotové (fáze 1–6 v kódu), udržované
- Poslední commit 2026-12-15
- Sdílené balíčky: žádné; chybí Ol1n Pass, telemetrie, žádost o hodnocení

## Zbývá

- [ ] 3D mrak bodů není (vědomě 2D); přehrávač testovacího signálu z telefonu vědomě chybí (`README.md`)
- [ ] Fáze ve FRD z pásmových dat a RoomPlan na Androidu (jen ARCore roviny) – omezení, ne plán (`README.md`)
- [ ] Vydání do obchodů: pubspec 1.0.0+1, release workflows jsou; stav review neověřen (`.github/workflows/release-*.yml`)
- [ ] Reálné ověření na zařízeních (měření v místnosti, Android UNPROCESSED) – neověřeno (`ROOMSCAN_PLAN_2.md`)

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
