# Rendita

**Dein Depot auf dem eigenen PC: Wert, Dividenden, Steuern und Krypto – ohne Konto, ohne Cloud.**

Rendita ist ein Portfolio-Tracker für Windows. Du legst deine Broker-Belege (PDF oder CSV) in einen
Ordner, Rendita bucht sie und rechnet daraus Bestand, Dividenden und die Zahlen für die
Steuererklärung. Alle Daten bleiben verschlüsselt auf deinem Rechner.

> **Version 0.9.4 ist da:** Vorabversion zum Ausprobieren vor 1.0.0, neu mit Aktiensplit und
> Depotübertrag aus comdirect-Belegen, Bison-Import und Fortschrittsanzeige. Download unter
> **[Releases](../../releases/latest)**.

![Übersicht](screenshots/uebersicht.png)

## Was Rendita kann

- **Übersicht:** Depotwert, Verlauf, Verteilung nach Anlageklasse, Land und Branche (bei ETFs bis
  auf die Bestandteile), mehrere Personen und Depots, Filter je Person oder Depot.
- **Import:** Ordner wird überwacht. PDF-Belege von **comdirect** und **Trade Republic** werden
  automatisch erkannt (Kauf, Verkauf, Sparplan, Dividende, Steuermitteilung, Finanzreport bzw.
  Vermögensübersicht, Jahressteuerbescheinigung, Kosteninformation), dazu der Transaktionsexport
  (CSV) von Trade Republic, ebenfalls mit Vorschau. **Portfolio Performance:** „Alle Buchungen“ als CSV übernehmen, mit
  Vorschau vor dem Buchen. Andere Broker: CSV mit eigener
  Spaltenzuordnung oder manuelle Buchung. comdirect-Kunden können Belege auch per Bankzugang abrufen.
  Optional ein eigener Eingangsordner je Depot; fehlerhafte Belege mit einem Klick erneut einlesen.
- **Buchungen:** alle Buchungen als Liste, filterbar nach Person, Depot, Art und Jahr, mit Suche;
  einzelne Buchungen löschen oder Zurücksetzen für alles, eine Person oder ein Depot (mit automatischer Sicherung vorher).
- **Kapitalmaßnahmen:** Splits, Abspaltungen, Zusammenlegungen, Umtausch, Bezugsrechte, wertlose
  Ausbuchung und Depotübertrag; bei comdirect Abspaltung, Zusammenlegung, Split und
  Depotübertrag direkt aus dem Beleg. Hinweis, wenn ein Aktiensplit noch nicht gebucht ist.
- **Dividenden:** gebuchte und erwartete Ausschüttungen nach Monat, Quartal oder Jahr, netto oder
  brutto, mit Terminen und Prognose; je Wertpapier, wie viele Zahlungen im Jahr schon eingegangen
  sind (z. B. „2 von 4 erhalten“).
- **Steuern:** Jahresübersicht je Person und Depot wie bei einer deutschen Bank (Verlusttöpfe,
  Freistellungsauftrag, Teilfreistellung, Vorabpauschale, Quellensteuer), Zeilen der Anlage KAP,
  Verteilung der Freistellungsaufträge, Jahresende-Tipp, Kostenübersicht, Export als CSV oder PDF.
- **Krypto:** Tagebuch mit Käufen, Verkäufen und Tauschen, FIFO, Haltefrist von einem Jahr,
  Freigrenze, Gewinnermittlung; Import per CSV, Bison wird erkannt; Bestand mit Kurs und Wert auch auf der Übersicht.
- **Planung:** Ziele und FIRE-Rechner, Beobachtungsliste, Sparpläne.
- **Sicherung:** verschlüsselte Sicherungen (manuell und automatisch, auch auf ein zweites Ziel),
  Wiederherstellung auf einem neuen Rechner, optionales App-Passwort.
- **Datenfreigabe:** Du bestimmst, welche Online-Dienste Rendita abrufen darf – oder schaltest
  komplett offline.

![Dividenden](screenshots/dividenden.png)
![Steuern](screenshots/steuern.png)
![Krypto](screenshots/krypto.png)
![Planung](screenshots/planung.png)

*Alle Bilder zeigen erfundene Demo-Daten.*

## Download und Installation

1. Öffne die Seite **[Releases](../../releases/latest)** und lade die neueste Datei
   `Rendita_<Version>_x64-setup.exe` herunter.
2. Starte die Datei. Die Installation gilt nur für dein Windows-Konto, Administratorrechte sind
   nicht nötig.
3. **Windows-Warnung (SmartScreen):** Weil der Installer nicht kostenpflichtig signiert ist, kann
   Windows beim ersten Start warnen („Der Computer wurde durch Windows geschützt“). Klicke auf
   **„Weitere Informationen“** und dann auf **„Trotzdem ausführen“**.
4. Starte Rendita und folge der Einrichtung (Personen, Depots, Freistellungsaufträge, Ordner).

![Einrichtung](screenshots/einrichtung.png)

## Updates

Rendita meldet neue Versionen selbst (höchstens einmal am Tag, nur wenn du die Update-Prüfung in
der Datenfreigabe erlaubst) und zeigt nur einen Hinweis an. Zum Aktualisieren lädst du den neuen
Installer und startest ihn **über die alte Version**. Deine Daten bleiben erhalten; vor dem ersten
Start der neuen Version legt Rendita automatisch eine Sicherung an. Du kannst jederzeit unter
Einstellungen › Updates „Jetzt prüfen“ wählen.

## Datenschutz

- Keine Konten, keine Anmeldung, **keine Telemetrie**.
- Alle Depotdaten liegen **verschlüsselt** in einer Datei auf deinem PC.
- Archiv-, Fehler- und Duplikate-Ordner der Belege sind **verschlüsselt, solange Rendita
  geschlossen ist**. Der Wiederherstellungsschlüssel öffnet Datenbank und Belege – gut aufbewahren.
- Online ruft Rendita nur ab, was du erlaubst: Kurse, Dividendentermine, ETF-Bestandteile,
  Wertpapierkennungen, die Update-Prüfung – und gesendet werden dabei nur Kennungen wie ISIN oder
  Börsensymbol, **nie** Beträge, Stückzahlen, Namen oder Depotdaten.
- Mit „Komplett offline“ geht keine einzige Anfrage raus.
- Dienste mit eigenem Zugangsschlüssel (Twelve Data, Finnhub, Financial Modeling Prep) sind
  standardmäßig aus.

Die vollständige Liste der Dienste steht in der App unter Einstellungen › Über Rendita.

## Haftungsausschluss

Rendita ist ein privates Hilfsprogramm. Es ist **keine Steuer-, Rechts- oder Anlageberatung**.
Alle Berechnungen (Steuern, Pauschbetrag, Krypto-Fristen, FIRE-Planung) sind **ohne Gewähr**.
Maßgeblich sind immer deine Bankbelege und dein Steuerbescheid. Die Nutzung erfolgt auf eigenes
Risiko. Alle Daten bleiben lokal auf deinem PC.

## Problem melden

Etwas klappt nicht oder du hast eine Idee? Nutze in der App „Problem melden“ (Hilfe oder
Einstellungen › Über Rendita) oder eröffne direkt ein
**[Issue](../../issues/new)**. Dafür brauchst du ein kostenloses GitHub-Konto.

> **Bitte keine Kontoauszüge, Beträge, ISIN-Listen oder persönlichen Daten anhängen.**
> Beschreibe lieber, was du gemacht hast, was passiert ist und was du erwartet hast.

