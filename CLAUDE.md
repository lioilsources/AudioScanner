# AudioScanner

## Účel
Flutter appka (iOS, Android) pro akustickou mapu místnosti z mikrofonu telefonu: RTA, AR body s heatmapou,
impulzní odezva (Farinův sweep), export FRD pro REW/VituixCAD a návrh umístění beden. Relativní nástroj, ne
náhrada kalibrovaného mikrofonu. Backend žádný, vše zůstává v telefonu.

## Build a test
```
flutter pub get
flutter analyze --no-fatal-infos     # gate, stejně jako CI (.github/workflows/ci.yml)
flutter test                         # test/*.dart, čistý Dart DSP a analýza
flutter run                          # iOS potřebuje podepisování; Team ID není v repu
```
Flutter 3.50.x (připnuto v CI). Vydání: `.github/workflows/release-{ios,android}.yml`.

## Mapa
- `lib/dsp/`, `lib/signal/` — FFT, pásma, dekonvoluce, vyhlazování, sweep, WAV (čistý Dart)
- `lib/analysis/`, `lib/model/` — heatmapa (IDW), prostorový průměr, session, kalibrace mikrofonu
- `lib/room/` — geometrie z RoomPlan, módy, umístění beden a sub, Dolby úhly, zpráva návrhu
- `lib/export/` — FRD, nastavení AV receiveru; `lib/store/` — JSON session na disk
- `lib/audio/`, `lib/ar/` — platform channels; `lib/ui/` — obrazovky
- `ios/Runner/` (`AudioCapture`, `ARTracker`, `RoomScanner` .swift), `android/app/src/main/kotlin/.../` (`AudioCapture`, `ArTracker`)
- `lib/l10n/` — 45 jazyků, čeština je šablona (`l10n.yaml`)
- `ROOMSCAN_PLAN.md`, `ROOMSCAN_PLAN_2.md` — plány; `README.md` — fáze a architektura

## Invarianty
- Měření jsou v dBFS relativně k referenčnímu bodu; `calibrationOffsetDb` se ukládá, nikdy nevpisuje do dat. Appka netvrdí absolutní SPL.
- Ukládá se jen pozice telefonu, nikdy orientace jako směr zvuku (jeden mikrofon, žádná lokalizace).
- Nativní vrstva hlásí, co systém skutečně povolil (AGC, potlačení šumu); appka při zpracování varuje, nemlčí.
- `firstReflectionIndex` vrací `null`, když odraz nejde oddělit od vyzvánění; do FRD z pásmových dat se fáze nevymýšlí (píše se 0).
- Heatmapa: buňka dál než `maxDistance` od měření zůstává prázdná, ne vyplněná.
- Přehrávání signálu z telefonu je vědomě vynechané; signály se exportují jako WAV.
- Team ID ani podpisové údaje se do repa nevrací (viz commit „move the Apple team id out").

## Kam dál
`README.md` (omezení telefonu, fáze 1–6, architektura), `ROOMSCAN_PLAN_2.md` (etapy 1–8), `.github/workflows/`
