# Archiv — offline genommene Landingpages

Landingpages, die vom Live- und Preview-Betrieb genommen wurden. Der Ordner wird
von Astro **nicht** gebaut und **nicht** deployed — die URLs sind offline (404).

## Offline seit 14.12.2026 (Katrina)

| Slug | Page | Anlass |
|------|------|--------|
| `wiener-kaffeehaus-thonet` | Wiener Kaffeehaus × Thonet — September 2026 | Event vorbei |
| `wintermarkt` | Wintermarkt bei Schumm & Rösch — Danke an Hersteller | Event vorbei (war ausgebucht) |
| `winterzauber-kunden` | Winterzauber bei Schumm & Rösch — Danke an unsere Kunden | Event vorbei |
| `ladies-lounge` | Ladies Lounge — Pretty in Pink × Thonet | Event vorbei |
| `bauen-im-bestand-thonet` | Bauen im Bestand × Thonet — 03.09. in Wiesbaden | Event vorbei |
| `hr-summit-wiesbaden` | Die Zukunft arbeitet anders — HR Summit Wiesbaden (Oktober 2026) | Event vorbei |
| `good-lighting` | Good Light meets Creative Work — 26.11.2026 | Event vorbei |
| `koenig-neurath-active-t` | ACTIVE.T SE Steh-Sitz-Arbeitsplatz — in ca. 15 Werktagen × K+N | Kampagne beendet (Katrina, 14.12.2026) |
| `koenig-neurath` | ASAP Schnell-Lieferprogramm — König + Neurath × Schumm & Rösch | Kampagne beendet (Katrina, 14.12.2026) |
| `hr-ticket-verlosung` | HR Ticket Verlosung | Verlosung abgeschlossen (Katrina, 14.12.2026) |

## Wieder aktivieren (z.B. Wintermarkt nächsten Dezember)

1. `git mv _archiv/wintermarkt public/wintermarkt`
2. In `src/pages/index.astro` den Slug wieder ins `EVENT_SLUGS`-Set aufnehmen.
3. Datum/Bilder im Bundle prüfen (bei jährlichen Formaten: Jahr, Termin, ggf.
   Formular-Status aktualisieren — Formular war beim Wintermarkt deaktiviert).
4. Committen auf `dev` → Preview prüfen → wie üblich nach `main` mergen.

Wichtig: Dateien in `public/` sind live, sobald sie dort liegen. Solange ein
Ordner hier in `_archiv/` liegt, ist die Seite offline.
