# Dagscore en Ochtendscore: verhuisd

Sinds 30 december 2026 zitten Dagscore en Ochtendscore in het dashboard, op het tabblad **Invullen**. Alle code staat in
de repository `casperdijkvan-lgtm/dashboard` (`bron/dashboard.html`). **Pas vragen daar aan, niet hier.**

Deze repository stuurt alleen de oude adressen door, zodat bestaande iconen op het beginscherm blijven werken:

| Oud adres | Gaat naar |
|---|---|
| https://casperdijkvan-lgtm.github.io/dagscore/ | `/dashboard/#dag` |
| https://casperdijkvan-lgtm.github.io/dagscore/ochtend/ | `/dashboard/#ochtend` |

- Laat `<meta name="dagscore-versie" content="verhuisd">` staan: een nog geopende oude app ziet daaraan dat er iets
  veranderd is, laadt opnieuw en komt dan in het dashboard uit.
- De oude bron staat in de git-geschiedenis (tot en met commit `3442403`).
- Deze repository is openbaar: zet er nooit scores, sleutels of wachtwoorden in.
