# Belegpult

Ein einfaches Rechnungsprogramm für Mac und Windows – ohne Abo, ohne Cloud, ohne Schnickschnack.

![Übersicht](screenshots/uebersicht.png)

## Funktionen

- Rechnungen, Angebote, Abschläge und Korrekturen mit fortlaufender Nummer
- E-Rechnungen erzeugen (ZUGFeRD, XRechnung) und empfangen
- Zahlungen, Skonto, Überzahlungen und Mahnungen; Bankabruf (FinTS, nur lesend) mit Buchungsvorschlägen
- Berichte, Umsatzsteuer-Übersicht, DATEV-Export und Jahrespaket für die Steuerberatung
- Zeiterfassung, wiederkehrende Rechnungen, Versand per E-Mail
- Tägliche Sicherung; gemeinsamer Datenordner für mehrere Rechner, auch Mac und Windows gemischt

![Rechnung](screenshots/rechnung.png)

![Berichte](screenshots/berichte.png)

![Steuerberater](screenshots/steuerberater.png)

## Installieren

Dateien unter [Releases](../../releases/latest):

- **Mac** (Apple-Chip, ab macOS 14): `Belegpult.dmg` öffnen und die App nach *Programme* ziehen.
- **Windows** (10 ab Version 1809 oder 11): `Belegpult-Setup-x64.exe` starten, bei ARM-Prozessor `Belegpult-Setup-arm64.exe`.
  Erscheint „Der Computer wurde durch Windows geschützt“: *Weitere Informationen* → *Trotzdem ausführen*. Das Programm
  trägt kein Microsoft-Zertifikat.

Updates bietet Belegpult beim Start an.

## Datenschutz

- Alle Daten liegen auf deinem Rechner oder in dem Ordner, den du wählst. Liegt dieser in einer Cloud (z. B. Nextcloud),
  gilt für die Dateien dort der Datenschutz dieses Anbieters.
- Der Herausgeber erhält keine Daten: kein Konto, keine Werbung, keine Nutzungsstatistik, keine Fehlerberichte, keine KI-Dienste.
- Ins Internet geht Belegpult nur dafür:
  - **Updates:** höchstens einmal täglich automatisch eine Anfrage an GitHub, das dabei deine IP-Adresse sieht. Neue
    Installationen fragen beim ersten Start danach; umschalten unter *Einstellungen → Allgemein → Updates*.
  - **Bankabruf**, wenn du ihn einrichtest: direkt zu deiner Bank.
  - **E-Mail-Versand**, wenn du ihn nutzt: über deinen eigenen Mailserver oder dein Mail-Programm.
- PIN und Passwörter speichert Belegpult nur auf Wunsch, im Schlüsselbund (Mac) oder in der Anmeldeinformationsverwaltung (Windows).
- Für die Daten deiner Kunden bist du selbst verantwortlich, auch für Zugriffsschutz und Sicherungen.

## Steuerfälle

- 19 %, 7 % und 0 % mit Begründung: steuerfrei (§ 4), Photovoltaik (§ 12 Abs. 3), Reverse Charge (§ 13b und EU-Dienstleistungen),
  innergemeinschaftliche Lieferung, Ausfuhr
- Kleinunternehmerregelung (§ 19), Ist- oder Sollversteuerung
- Nicht abgebildet: nicht steuerbare sonstige Leistungen an Drittländer, Differenzbesteuerung (§ 25a), Durchschnittssätze (§ 24)

Die Wahl des richtigen Steuerfalls bleibt eine steuerliche Entscheidung.

## Gut zu wissen

- Bei gemeinsamem Datenordner immer nur an einem Rechner zur Zeit arbeiten.
- Belegpult ist keine Buchhaltung und nicht GoBD-zertifiziert. Abläufe und Aufbewahrung bitte mit der Steuerberatung klären.
- Für die Unterlagen gibt es eine [Vorlage zur Verfahrensdokumentation](Verfahrensdokumentation.md) zum Ausfüllen.

Hier liegen nur die fertigen Programme, kein Quellcode. Die Screenshots zeigen Beispieldaten.
