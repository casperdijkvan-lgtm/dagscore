# Scores-apps (Dagscore, Ochtendscore)

Twee kleine web-apps om dagelijks scores in te vullen. Ze slaan op in Supabase (zie onder).
Live via GitHub Pages:

| App | URL | Apparaat | `soort` in Supabase |
|---|---|---|---|
| Dagscore | https://casperdijkvan-lgtm.github.io/dagscore/ | iPhone | `dag` |
| Ochtendscore | https://casperdijkvan-lgtm.github.io/dagscore/ochtend/ | iPhone | `ochtend` |

**Werkscore** (`werk`) stond hier vroeger ook (`werk/`), maar zit sinds december 2026 in de Mac-app
**DevBoard** (`casperdijkvan-lgtm/DevBoard`, `Sources/DevBoard/Werkscore.swift`) en gebruikt dezelfde tabel.

Het dashboard dat deze scores leest staat in een **andere repository**: `casperdijkvan-lgtm/dashboard`.

## Zo werkt deze repository

- **Bron:** `bron/dagscore.html` is de enige bron voor beide apps. De instellingen van Dagscore
  staan in `<script id="app-config">` in dat bestand; die van Ochtendscore in `APPS` in
  `bron/build_site.py`.
- **Gebouwd:** `index.html`, `ochtend/index.html` en de `apple-touch-icon.png`'s in de
  hoofdmap worden gemaakt door het bouwscript. **Nooit met de hand aanpassen.**
- **Online zetten:** GitHub Pages serveert de hoofdmap van `main`. Na een push staat het binnen ~1 minuut online.

### Een aanpassing doen (altijd deze stappen)

1. Pas `bron/dagscore.html` en/of `bron/build_site.py` aan.
2. Bouw: `python3 bron/build_site.py` (vanuit de hoofdmap). Pillow is optioneel; zonder Pillow blijven de
   bestaande iconen staan.
   De iconen staan in `ICONS` in `bron/build_site.py`: Dagscore een maan met sterren (nachtblauw, einde van de dag), Ochtendscore een opkomende
   zon (oranje). Op de iPhone verandert een icoon pas na opnieuw toevoegen
   aan het beginscherm.
3. Commit **zowel de bron als de gebouwde bestanden** en push naar `main`.
4. Controleer na een minuut dat de live pagina de nieuwe versie heeft: de `<meta name="dagscore-versie">`
   in de live HTML moet gelijk zijn aan die in de gebouwde `index.html`.

De apps verversen zichzelf: bij openen vergelijken ze hun `dagscore-versie` met de site en laden opnieuw
als die anders is.

## Wensen van de gebruiker (belangrijk)

- Alles in het **Nederlands**.
- **Scrollen mag** (sinds november 2026, toen Vrienden en Robin erbij kwamen). Houd het wel compact; Ochtendscore past nog op één iPhone 14-scherm (Safari, ca. 390×664) tot en met de opslaan-knop.
- **Eén rij per datum**: opnieuw opslaan voor dezelfde dag vervangt de scores (met waarschuwing +
  bevestiging als de dag al is opgeslagen). Bij het kiezen van een datum worden eerdere scores ingevuld.
- Standaarddatum: vóór 07:00 is het nog gisteren (`dayStartsAt`), behalve Ochtendscore (altijd vandaag).
- **Niets lokaal opslaan** behalve de login (`scores.supabase.v1`); alles komt uit Supabase.
- Waarden zijn **letterlijke teksten** per naam: halve punten met komma (`7,5`), tijden als `23:30`, `""` is niet
  ingevuld en iets anders dan `"0"`. Nooit omzetten naar getallen. De weergavevolgorde in de app regelt `"order"`.
- Lege schaalwaarden worden als `0` opgeslagen.
- Scores importeren uit een CSV (`;` als scheidingsteken) kan nog. Wat al is opgeslagen wint.

## Vragen in Dagscore

Happiness, Energie, Privestress (0–5), Levenscontentheid, Vrienden (0–3: 0 geen contact, 1 berichtje, 2 gebeld of
kort gezien, 3 samen iets leuks), Robin (1–10: hoe ik naar Robin was), Alcohol, Ziek, Drugs, Ontspannen naar bed
(naam `Ontspannen`, 1–10: hoe ontspannen ik me voel op het moment dat ik naar bed ga), Comment. Vrienden, Robin en
Ontspannen hebben bewust geen standaardwaarde: ze moeten elke dag gekozen worden. Oude dagen hebben daar `0`;
het dashboard negeert die (Robin en Ontspannen 0 vallen buiten 1–10, Vrienden heeft `zero: 'after-first'`).

## Vraagtypes in de config

- `scale`: knoppen `min`…`max`, labels `low`/`high`, optioneel `default`, `compact: true` (twee compacte
  vragen naast elkaar).
- `slider`: `min`, `max`, `step` (bv. 0.5), optioneel `default` (Ochtendscore: Wakker staat standaard op 0,5).
  Met `time: true` is het een tijdschuif: waarden zijn uren van de dag, voorbij middernacht doorgeteld
  (`min: 21, max: 30` is 21:00–06:00); `default` als tijd (`"22:30"`), opgeslagen als `23:30`.
- `calc`: geen invoer maar een berekende waarde: `calc: {from, to, minus}` geeft de uren tussen twee
  tijdschuiven min een derde schuif, met halve uren en een komma (Ochtendscore: Slaap = opgestaan − naar
  bed − wakker gelegen). Is de uitkomst negatief, dan kan er niet worden opgeslagen.
- `text`: commentaarveld.
- `short` is de korte naam in het overzicht; `label` is de vraag en tevens de naam in Supabase (zonder `?`),
  tenzij `col` een andere naam geeft (Ochtendscore: "Uren wakker gelegen?" schrijft naar `Wakker`).
- Ochtendscore: vragen Naar bed (21:00–06:00, standaard 22:30), Opgestaan (04:00–12:00, standaard 07:30), Uren wakker gelegen, Geslapen
  (berekend, naam `Slaap`) en Gevoel. Namen: `Slaap`, `Wakker`, `Gevoel`, `Naar bed`, `Opgestaan`.

## Supabase

- Project **personal-apps** (gedeeld met DevBoard en andere apps van de gebruiker). URL en publishable key staan in
  `SUPABASE` in `bron/build_site.py`; die key mag openbaar zijn. **Nooit een secret- of service_role-key gebruiken.**
- Tabel `scores`: één rij per account, `soort` en `datum`, met alle antwoorden in `waarden` (jsonb). Je ziet alleen je
  eigen rijen (RLS) en de apps kunnen niets verwijderen. Het schema staat in de repository DevBoard: `supabase/scores.sql`.
- **Opslaan gaat altijd via `rpc/score_opslaan`**, nooit met een gewone upsert: de functie voegt samen, zodat oude
  antwoorden die niet meer gevraagd worden blijven staan. De vorige versie van een dag komt in `scores_versies`.
- Inloggen met e-mailadres en wachtwoord, één keer per app. Beide apps delen de login van hetzelfde adres; het token
  wordt vanzelf vernieuwd. Zonder werkende login verschijnt een inlogscherm, behalve na "Later" of als je al iets invulde.
- Konden de dagen niet worden opgehaald, dan wordt er niet opgeslagen: anders ontbreekt de waarschuwing voor vervangen.
- Een naam wijzigen: `"renamed"` in de config leest de oude naam als de nieuwe.
- Tot december 2026 stonden de scores als CSV in Dropbox (Apps › Scores). Die map is alleen nog een archief.

## Samenhang met het dashboard

Het dashboard (`casperdijkvan-lgtm/dashboard`) leest deze waarden op naam, met vaste
schalen. **Voeg je een vraag toe, hernoem je er een of verander je een schaal, dan moet het dashboard
ook aangepast worden** (metriek-register `M` in `bron/dashboard.html` daar). Zeg dat tegen de gebruiker als
je in deze sessie alleen bij deze repository kunt.

## Testen

Er is geen testsuite. Test in een browser met een nagebootste Supabase (`/auth/v1/token`, `/rest/v1/scores`,
`/rest/v1/rpc/score_opslaan`), nooit met het echte account. Zet testbestanden nooit in de repository.

## Veiligheid

Deze repository is openbaar. Zet er nooit scores, geheime sleutels of wachtwoorden in (de intervals.icu-sleutel van het
dashboard staat alleen in de browser van de gebruiker).
