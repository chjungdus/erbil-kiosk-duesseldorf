# Erbil Kiosk – Website (Nexuzo)

Eigenständiges Projekt. Ein Claude-Code-Chat pro Website: In diesem Chat geht es nur um diese Seite.

## Kunde

- Erbil Kiosk, Suitbertusstraße 2, 40223 Düsseldorf (Bilk), Eckladen
- Google Maps: https://maps.google.com/maps?cid=1806438506804261972
- Bewertung laut Google: 4,8 von 5, 30 Bewertungen (Stand Nov. 2026)
- Öffnungszeiten laut Aushang an der Tür: Mo–Do 7:30–22 Uhr, Fr 7:30–23 Uhr, Sa 9–23 Uhr, So und Feiertage 9–22 Uhr
- Deutsche Post + DHL Paketshop im Laden. Post-Zeiten laut Aushang: Mo–Fr 8–20 Uhr, Sa 9–20 Uhr, So und Feiertage geschlossen
- Kartenzahlung laut Aufkleber: girocard, Visa, V PAY, Mastercard, Apple Pay, Google Pay
- Sortiment laut Fotos und Fensterbeschriftung: Coffee to go, Getränke (Softdrinks, Energy, Wasser, Bier, Wein, Sekt, Spirituosen), Süßwaren, Snacks, Eis (Langnese, Truhe), Lebensmittel, Tabak/Zigaretten, E-Shisha/Shisha, Handyzubehör, Prepaid-Karten (Lyca Mobile), Kleinkram
- Eingang laut Google barrierefrei (rollstuhlgeeignet)

## Stil (vierte Fassung, 07.12.2026: vom echten Laden abgeleitet)

Mateo wollte Farben, Stil und Logo direkt aus den echten Ladenfotos übernehmen.
- Farben: schwarze Fassade/Decke (#0d0d0e, #161618), weiße Wände (#f5f4f1), Sonnengelb aus dem Logo (#ffd21f), Holz der Flaschenkisten (#c8975e), Neon-Magenta vom OPEN-Schild nur für den Status-Punkt.
- Schrift: Überschriften Serifen in Versalien wie das Leuchtschild (Systemschriften, Bodoni/Didot/Georgia-Stapel), Fließtext Systemschrift.
- Muster: Waben-Linien wie die Lichtleisten an der Decke auf dunklen Flächen, Kiosk-Icons (Flasche, Dose, Bonbon, Paket) auf hellen Flächen. Beide als Data-URI in `style.css`.
- Post-Sektion in Sonnengelb.
- Logo: `assets/logo.svg` (Sonne mit Doppel-Sichel, E darin, RBIL daneben, KIOSK groß, weiße Schrift für dunklen Grund), `assets/logo-erbil.svg` (nur Sonne + ERBIL), `assets/mark.svg` (Favicon). Nachgezeichnet nach dem Leuchtschild, Schrift als Pfade aus FreeSerif Bold.
- Früher verworfen: Street/Späti-Stil, rot-weiße Fassung, ruhige Profil-Fassung, minimalistische Fassung mit Unsplash-Fotos.

## Regeln (human-website-design)

- Nur HTML, CSS, JavaScript. Kein TypeScript, kein React, kein Build-Tool.
- Keine Emojis im Seiteninhalt. Icons nur als Inline-SVG im selben Strichstil.
- `border-radius` auf Karten und Buttons maximal 8px (Pillen für Status und Chips ausgenommen).
- Keine erfundenen Zahlen, Zitate oder Bewertungstexte. Nur belegte Daten (Google-Profil, Fotos, Angaben des Inhabers).
- Zentrierter Text nur in der Hero-Headline.
- Tabak und E-Zigaretten nur neutral als Sortiment nennen (Werbeverbot im Internet), keine Produktbilder davon groß zeigen.

## Bilder

Echte Fotos vom Laden (von Mateo am 07.12.2026 geschickt) in `assets/photos/`, je als `.webp` und `.jpg`. Keine Bilder mehr von fremden Servern.

## Offene Punkte

- Telefonnummer vom Inhaber holen (nicht erfunden, deshalb noch nicht auf der Seite)
- Sortiment kurz mit dem Inhaber gegenprüfen (HTML-Kommentar „SORTIMENT PRÜFEN“)
- Klären: Kopier-/Druckservice? SodaStream-Zylindertausch? (beides auf Fotos zu sehen, aber nicht eindeutig)
- Fotorechte: bestätigen, dass die Fotos verwendet werden dürfen
- Impressum und Datenschutz: Platzhalter (gelb markiert) ausfüllen, rechtlich prüfen lassen
- Footer-Hinweis entfernen, sobald der Kunde die Seite übernimmt (HTML-Kommentar „PROBE-HINWEIS“)

## Veröffentlichen (Nexuzo-Workflow)

Ein GitHub-Repo pro Prospect, Auslieferung über GitHub Pages (Account `chjungdus`). Vorschlag für den Repo-Namen: `erbil-kiosk-duesseldorf`. Danach Link als Probe-Website an den Inhaber schicken. Eigene Domain erst nach Zusage.

## Dateien

```
index.html      Startseite (alle Sektionen)
impressum.html  Platzhalter-Vorlage
datenschutz.html  Vorlage für statische Seite ohne Tracking
style.css       komplettes Styling inkl. Tokens und Hintergrundmotiven
script.js       Öffnungsstatus (HOURS oben im Skript), Karte nach Klick
assets/         logo.svg, logo-erbil.svg, mark.svg, photos/
```
