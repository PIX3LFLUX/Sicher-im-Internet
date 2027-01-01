# Sicher im Internet – auch wenn die Betrüger jetzt künstliche Intelligenz benutzen

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Ein kurzer Leitfaden zum Schutz vor KI-gestütztem Betrug im Internet – für alle, die
wissen möchten, was wirklich hilft. Elf Seiten, eine Sache pro Seite, kostenlos.

**Direkt lesen:** [Sicher-im-Internet-Leitfaden.pdf](Sicher-im-Internet-Leitfaden.pdf)

## Worum es geht

Perfekte E-Mails, nachgeahmte Stimmen, Anrufe in Massen, mit KI erzeugte Anzeigen: Die
alten Erkennungszeichen funktionieren nicht mehr. Der Leitfaden fasst zusammen, was
laut BSI, Verbraucherzentralen, Polizei und Europäischer Bankenaufsicht dagegen hilft –
und was im Ernstfall zu tun ist.

Der Aufbau ist bewusst einfach: eine Sache pro Seite, kurze Absätze, keine Fachbegriffe
ohne Erklärung. Am Ende steht eine Quellenliste, in der im PDF die Links anklickbar sind.

## Inhalt

| Seite | Thema |
|-------|-------|
| 1 | Titel und Inhalt |
| 2 | Was sich durch KI verändert hat – und wie man KI selbst geschützt nutzt |
| 3 | Die fünf goldenen Regeln – und womit man anfängt |
| 4 | Regel 1: Passwörter und Passwort-Manager |
| 5 | Regel 2: Das zweite Schloss (Zwei-Faktor, Passkeys, Backup-Codes) |
| 6 | Regel 3 und 4: Anrufe, Links und QR-Codes |
| 7 | Regel 5: Updates, Datensicherung – und die erste Stunde zum Ankreuzen |
| 8 | Zehn Betrugsmaschen und die passende Antwort |
| 9 | Erste Hilfe, wenn es doch passiert ist |
| 10 | Hilfe und Weiterlesen |
| 11 | Quellen (21 Einträge, im PDF anklickbar) |

## Das Dokument selbst bearbeiten

Alles ist in einer einzigen LaTeX-Datei enthalten:
[`Sicher-im-Internet-Leitfaden.tex`](Sicher-im-Internet-Leitfaden.tex).

**Am einfachsten:** die `.tex`-Datei auf [Overleaf](https://www.overleaf.com) hochladen
(Compiler: pdfLaTeX) und dort bearbeiten.

**Auf dem eigenen Rechner** (TeX Live oder MiKTeX):

```sh
pdflatex Sicher-im-Internet-Leitfaden.tex
pdflatex Sicher-im-Internet-Leitfaden.tex   # zweiter Lauf, damit „Seite X von Y“ stimmt
```

oder

```sh
latexmk -pdf Sicher-im-Internet-Leitfaden.tex
```

Die Seiten sind im Quelltext durch `\clearpage` und Kommentarzeilen wie
`%  SEITE 7: REGEL 5 + CHECKLISTE` voneinander getrennt. Jede Seite muss auf eine Seite
passen, sonst rutscht Inhalt auf die nächste – wenn etwas länger wird, lieber kürzen als
die Abstände ändern.

## Quellen

Der Anhang nennt 21 Quellen. Grundlage sind überwiegend kostenlos abrufbare Materialien
von:

- Bundesamt für Sicherheit in der Informationstechnik (BSI)
- Verbraucherzentralen (Bundesverband und Landesverbände)
- Polizeiliche Kriminalprävention der Länder und des Bundes, Landeskriminalämter
- Europäische Bankenaufsicht (EBA)
- Bundeskriminalamt, Bundesnetzagentur

Die Links werden jeweils mit Stand und Datum genannt. Wenn eine Quelle verschwindet oder
ein Link nicht mehr funktioniert: gern ein Issue aufmachen.

## Mitmachen

Dieser Leitfaden soll verständlich sein. Wer an einer Stelle hängt, dem hilft es nicht,
wenn man darauf nicht reagiert – deshalb gilt: Wenn etwas unverständlich ist, ein
Schritt zu schnell geht oder ein Hinweis fehlt, ist das ein wertvoller Hinweis.

- **Issue aufmachen:** Formulierung, für die man etwas nicht versteht, oder Fehler im
  Text.
- **Pull Request:** wenn du eine Formulierung direkt ändern möchtest. Bitte vor der
  Änderung das PDF neu bauen und prüfen, dass es weiterhin elf Seiten sind.
- **Fehlende Masche?** Neue Betrugsmaschen kommen schnell. Vorschläge bitte mit Quelle.

Änderungen bitte auf Deutsch und im gleichen Ton wie der Text: direkt, ohne Fachjargon,
ohne Belehrungen.

## Lizenz

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de) – dieses Werk darf kopiert,
verbreitet und bearbeitet werden, auch kommerziell, solange der Urheber genannt wird. Der
vollständige Lizenztext steht in [LICENSE](LICENSE).

Wer den Leitfaden weitergibt oder bearbeitet, nennt bitte:

> „Sicher im Internet – auch wenn die Betrüger jetzt künstliche Intelligenz benutzen“,
> Lizenz CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/),
> Quellen: siehe Seite 11 des Leitfadens. Geändert: ja/nein.

Wer etwas ändert, sollte das in der Weitergabe vermerken – die Lizenz verlangt es.

## Haftungsausschluss

Der Leitfaden fasst öffentliche Empfehlungen zusammen und ersetzt keine Einzelberatung.
Angaben und Links sind mit Stand **Januar 2027** geprüft. Wer nach einem Vorfall Geld
verloren hat, wendet sich an Bank und Polizei; der Sperrnotruf 116 116 ist rund um die
Uhr erreichbar.
