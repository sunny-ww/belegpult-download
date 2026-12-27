# Belegpult

Ein einfaches Rechnungsprogramm für Mac und Windows: Rechnungen und Angebote schreiben, Zahlungen verfolgen, E-Rechnungen
erzeugen und der Steuerberatung die Unterlagen für das Jahr übergeben – ohne Abo, ohne Cloud, ohne Schnickschnack.

![Übersicht](screenshots/uebersicht.png)

## Eckdaten

| | |
|---|---|
| **Mac** | Apple-Chip, macOS 14 oder neuer |
| **Windows** | Windows 10 (ab Version 1809) oder Windows 11, 64 Bit (x64 oder ARM64) |
| **Daten** | Liegen lokal auf deinem Rechner (Ordner wählbar, z. B. in einer Nextcloud). Kein Konto, keine Cloud, keine KI-Dienste |
| **Installation** | Siehe [Installieren](#installieren-und-aktualisieren) |
| **Sicherheit** | Mac: signiert und von Apple notarisiert. Windows: ohne Microsoft-Zertifikat, deshalb erscheint beim ersten Start ein Hinweis. Updates sind auf beiden Systemen mit dem Schlüssel des Herausgebers unterschrieben und werden vor der Installation geprüft |
| **Updates** | Suche höchstens einmal täglich beim Start (abschaltbar), Installation auf Knopfdruck, kein Konto nötig |
| **Sprache** | Deutsch |

## Was Belegpult kann

**Rechnungen und Angebote**
- Entwurf, dann Abschluss mit fortlaufender Nummer; abgeschlossene Belege sind gesperrt
- Änderungen nur mit Begründung, frühere Fassungen bleiben erhalten
- Angebote mit einem Klick zur Rechnung, Abschlags- und Schlussrechnungen, Rechnungskorrektur
- Wiederkehrende Rechnungen (es entstehen nur Entwürfe, verschickt wird nie automatisch)
- PDF mit Logo und GiroCode, Versand per E-Mail (SMTP oder installiertes Mail-Programm)

![Rechnung](screenshots/rechnung.png)

**Zahlungen und Mahnwesen**
- Zahlungseingang mit Datum, Teilzahlungen, Skonto
- Drei Mahnstufen (Zahlungserinnerung, 2. und 3. Mahnung), Vorschläge auf der Übersicht
- Bankabruf (FinTS, nur lesend): Kontoumsätze werden Rechnungen als Vorschlag zugeordnet; gebucht wird erst auf deine Bestätigung

**E-Rechnung**
- Erzeugen: ZUGFeRD (PDF/A-3, Profil EN 16931) und XRechnung (CII) bei Kunden mit Leitweg-ID
- Empfangen: XRechnung und ZUGFeRD lesbar anzeigen, Originaldatei unverändert ablegen

**Umsatzsteuer**
- 19 %, 7 % und 0 % mit den passenden Gründen (steuerfrei, Reverse Charge, innergemeinschaftliche Lieferung u. a.)
- Kleinunternehmerregelung (§ 19), Ist- oder Sollversteuerung, Umsatzsteuer-Übersicht als reine Anzeige

**Auswertung und Steuerberatung**
- Berichte: Umsatz und Zahlungseingänge je Monat mit Vorjahr, offene Posten nach Alter, Zahlungsdauer, Top-Kunden
- Rechnungsliste je Jahr als Excel
- Jahrespaket als ZIP: Excel-Liste, Rechnungen (PDF, XML) und Eingangsrechnungen

![Berichte](screenshots/berichte.png)

![Steuerberater](screenshots/steuerberater.png)

**Außerdem**
- Zeiterfassung je Kunde und Excel-Assistent: Tätigkeitsnachweis einfügen, Rechnungsentwurf erzeugen
- Kunden und Artikel, Textbausteine, Anhänge an Belegen
- Tägliche automatische Sicherung, Wiederherstellung mit Schutz der bereits ausgestellten Belege
- Änderungsprotokoll mit Prüfsummen; ausgestellte PDF und XML werden schon beim Abschluss abgelegt
- Mehrere Rechner mit gemeinsamem Datenordner, auch Mac und Windows gemischt (immer nur an einem Rechner arbeiten)

## Grenzen

- Keine Buchhaltung und keine Normprüfung der E-Rechnung
- Keine GoBD-Zertifizierung; Abläufe und Aufbewahrung bitte mit der Steuerberatung abstimmen
- Nicht abgebildet: nicht steuerbare sonstige Leistungen an Drittländer, Differenzbesteuerung (§ 25a), Durchschnittssätze (§ 24)
- Die Wahl des richtigen Steuerfalls bleibt eine steuerliche Entscheidung
- Intel-Macs, iPhone und iPad werden nicht unterstützt
- Windows: Die Übergabe an Outlook und eM Client ist noch nicht auf vielen Rechnern erprobt; der Versand per SMTP hängt nicht davon ab

## Update-Suche und Verbindung zu GitHub

Belegpult fragt beim Start bei GitHub nach neuen Versionen (voreingestellt, höchstens einmal täglich). Dabei erhält
GitHub Verbindungsdaten wie deine IP-Adresse; Belegdaten werden nicht mitgesendet. Die automatische Suche lässt sich
unter *Einstellungen → Allgemein → Updates* abschalten, die Suche von Hand bleibt möglich. Die Suche lädt kein
Programmpaket herunter; Download und Installation startest du selbst.

## Installieren und aktualisieren

**Mac**

1. Unter [Releases](../../releases/latest) die Datei `Belegpult.dmg` laden.
2. Öffnen und **Belegpult** in den Ordner **Programme** ziehen, dann starten.

**Windows**

1. Unter [Releases](../../releases/latest) die Datei `Belegpult-Setup-x64.exe` laden (für Geräte mit ARM-Prozessor `Belegpult-Setup-arm64.exe`).
2. Datei starten. Zeigt Windows „Der Computer wurde durch Windows geschützt“, über *Weitere Informationen* → *Trotzdem ausführen*
   fortfahren. Der Hinweis erscheint, weil das Programm kein Microsoft-Zertifikat trägt.
3. Installiert wird nur für dein Benutzerkonto, ohne Administratorrechte und ohne weitere Software.

**Vorhandene Daten:** Auf einem weiteren Rechner im Einrichtungsassistenten *Vorhandene Daten verwenden …* wählen und den gemeinsamen
Datenordner angeben. Vorher auf allen Rechnern dieselbe Version installieren.

**Updates:** *Einstellungen → Allgemein → Updates*, oder einfach die Meldung beim Start bestätigen.

Auf diesem Repository liegen nur die fertigen Programmpakete, kein Quellcode und keine Daten. Die Screenshots zeigen Beispieldaten.
