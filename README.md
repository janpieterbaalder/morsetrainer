# Morsetrainer

Webapp om morsecode te leren volgens de Koch-methode met Farnsworth-spatiëring, gericht op directe tekenherkenning. Signaal via geluid, een signaallamp (licht) of trillen (Android).

Onderdelen:

- **Leren · Tekens**: Koch-volgorde (LCWO), start met K en M. Adaptief: zwakke en trage tekens komen vaker. Een nieuw teken komt erbij als elk teken de laatste 10 keer ≥ 90% goed is en de mediane reactietijd onder het doel ligt (standaard 1000 ms).
- **Leren · Groepen**: 5 groepen van 5 tekens overnemen; 90% is het Koch-criterium.
- **Passief**: letter tonen/uitspreken, dan het signaal (naar Georgia Tech, Seim e.a. 2016).
- **Seinen**: seinsleutel op het scherm of spatiebalk, met adaptieve decoder.
- **Methode**: onderbouwing en bronnen.

**Tempo**: onder de lamp (bij Leren en Passief) en bij Instellingen staat een tempo-schuif met vijf standen: Heel rustig (6 wpm), Rustig (10), Gemiddeld (15, standaard), Vlot (20) en Snel (25). Die zet de tekensnelheid, de Farnsworth-spatiëring en de pauze na elk antwoord in één keer. Fijnafstelling in wpm en de pauze zijn los te regelen bij Instellingen.

## Op het iPhone-beginscherm

De app is een PWA (`manifest.webmanifest`, `sw.js`, iconen in `icons/`). Live via GitHub Pages: https://janpieterbaalder.github.io/morsetrainer/ — open die link in Safari en kies Deel → Zet op beginscherm. Daarna werkt hij offline.

Safari op iPhone ondersteunt geen trillen voor websites; gebruik daar licht.

## Lokaal draaien

```sh
python3 -m http.server 8000
```

Open daarna http://localhost:8000 in de browser.

Voortgang staat in `localStorage` van de browser. Gebruik Instellingen → Kopieer back-up om hem te bewaren.
