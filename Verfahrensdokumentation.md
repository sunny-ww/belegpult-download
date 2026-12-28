# Verfahrensdokumentation: Rechnungen mit Belegpult

**Entwurf.** Stellen mit `[…]` bitte selbst ergänzen und das Ganze mit der Steuerberatung abstimmen. Das Dokument beschreibt
den Ablauf; es ist keine Bescheinigung und keine Steuerberatung.

| | |
|---|---|
| Unternehmen | [Name, Anschrift, Steuernummer] |
| Verantwortlich | [Name] |
| Gilt ab | [Datum] |
| Belegpult-Version | [Version, siehe Einstellungen] |
| Steuerberatung | [Name, Anschrift] |

## 1. Allgemeines

Mit Belegpult werden Angebote, Rechnungen, Rechnungskorrekturen und Mahnungen geschrieben, Zahlungseingänge erfasst und
empfangene E-Rechnungen abgelegt. Die Buchführung selbst und die Steuererklärungen macht [die Steuerberatung / wer?].

- Geräte: [z. B. ein Mac, ein Windows-PC]
- Zugriff haben: [Personen]. Die Geräte sind durch [Benutzerkonto mit Passwort, Festplattenverschlüsselung] geschützt.
- Datenordner: [Ort, z. B. Nextcloud-Ordner; wer betreibt den Server?]
- Die Datendatei selbst ist nicht verschlüsselt; die App-Sperre schützt nur das Programmfenster. Die Festplattenverschlüsselung
  (FileVault am Mac, BitLocker oder Geräteverschlüsselung unter Windows) ist eingeschaltet auf: [Geräte].
- Betreibt ein anderer den Server für den Datenordner oder für Sicherungen, verarbeitet er die Kundendaten im Auftrag. Dafür ist ein
  Auftragsverarbeitungsvertrag nötig (Art. 28 DSGVO): [Anbieter, Vertrag vom … / eigener Server, entfällt].

## 2. Ablauf bei Ausgangsrechnungen

1. Eine Rechnung entsteht als Entwurf. Entwürfe haben keine Nummer und dürfen geändert oder gelöscht werden.
2. Vor dem Abschluss prüft [wer?] Empfänger, Leistung, Zeitraum, Beträge und Steuersatz.
3. Mit **Abschließen** vergibt das Programm die nächste freie Nummer und sperrt die Rechnung. Firmen- und Kundendaten werden mit
   der Rechnung gespeichert; spätere Änderungen an den Stammdaten wirken nicht zurück.
4. PDF und, soweit möglich, E-Rechnung (XML) werden sofort im Ordner „Ausgestellt“ abgelegt.
5. Der Versand erfolgt [per E-Mail aus dem Programm / per Post / …]. Die verschickten Dateien liegen im Ordner „Versendet“;
   Empfänger und Zeitpunkt stehen bei der Rechnung.
6. Rechnungen werden [wann? z. B. spätestens eine Woche nach der Leistung] geschrieben.

**Fehler nach dem Abschluss:** Hat der Kunde die Rechnung schon, wird sie [in der Regel] mit einer Rechnungskorrektur
aufgehoben und neu geschrieben. Entsperrt wird nur, solange sie noch nicht weitergegeben wurde. Das Programm verlangt dafür
einen Grund und bewahrt die bisherige Fassung auf. Bezahlte, stornierte und korrigierte Rechnungen lassen sich nicht entsperren.

## 3. Zahlungen

Zahlungseingänge werden [täglich / wöchentlich] anhand [Bankabruf / Kontoauszug-Datei / Kontoauszug] erfasst. Der Bankabruf und eingelesene
Kontoauszüge machen nur Vorschläge, auch für Abbuchungen zu Eingangsrechnungen; gebucht wird nach Bestätigung. Zurückgenommene Zahlungen stehen mit Betrag und Datum im Änderungsprotokoll.

Geht mehr ein als offen ist (Mahngebühr, Überzahlung), weist [wer?] den Eingang der Rechnung zu und bestätigt die Aufteilung. Die Rechnung
wird nur bis zum offenen Betrag ausgeglichen; der Mehrbetrag steht ab Version 1.9.3 mit Rechnungsnummer unter *Steuerberater → Sonderposten*
und in der Rechnungsliste. Eine nach der Rechnung einzeln eingehende Mahngebühr wird ebenso zugewiesen; die bezahlte Rechnung bleibt unverändert. Rückzahlung und steuerliche Behandlung klärt [wer?] mit der Steuerberatung.

## 4. Eingangsrechnungen

- **E-Rechnungen (XRechnung, ZUGFeRD):** Die empfangene Datei wird in Belegpult abgelegt, unverändert und mit Prüfsumme.
- **Andere Rechnungen (einfaches PDF, Papier):** Belegpult nimmt sie nicht an. Sie werden abgelegt in [Ordner, Programm oder Ablage].
- Abziehbare Vorsteuer und das Datum, an dem sie zählt, prüft [wer?]; Vorgabe sind Steuer und Datum der Rechnung. Änderungen stehen im Änderungsprotokoll.
- Geprüft und bezahlt werden sie von [wer, wie?].
- E-Mails, die über den reinen Versand der Rechnung hinaus Wichtiges enthalten (z. B. Absprachen zum Preis), werden aufbewahrt in
  [Ort].

## 5. Was im Datenordner liegt

| Ort | Inhalt |
|---|---|
| `belegpult.json` | alle Daten: Kunden, Artikel, Belege, Zahlungen, Einstellungen |
| `Ausgestellt/` | PDF und XML jeder abgeschlossenen Fassung (ab Version 1.8) |
| `Versendet/` | die verschickten Dateien |
| `Frühere Fassungen/` | Fassungen vor einer Änderung |
| `Eingangsrechnungen/` | empfangene E-Rechnungen im Original; aus der Liste genommene unter `Entfernt` |
| `Anhänge/` | Dateien zu Belegen und Kunden |
| `Backups/` | tägliche Sicherungen der Datendatei |
| `protokoll.log` | Änderungsprotokoll |

## 6. Änderungsprotokoll

Protokolliert werden mit Zeitpunkt unter anderem: Abschluss, Entsperren mit Grund, Versand, Zahlungen und ihre Rücknahme,
Mahnstufen, Änderungen an Kunden, Artikeln und Einstellungen mit altem und neuem Wert, Eingangsrechnungen, Anhänge und
Wiederherstellungen. Bei jedem Eintrag stehen das Benutzerkonto des Rechners und der Gerätename (ab Version 1.9). Arbeiten
mehrere Personen, meldet sich jede mit ihrem eigenen Benutzerkonto an: [ja / nur eine Person].

Wird ein Entwurf gelöscht, steht das ab Version 1.9.2 mit Empfänger und Betrag im Protokoll. Änderungen an Entwürfen werden nicht protokolliert: Ein Entwurf hat keine Nummer, ist nicht gebucht und nicht verschickt. Verbindlich
wird er erst mit dem Abschluss, und ab dann wird jede Änderung festgehalten.

Jeder neue Eintrag trägt eine Prüfsumme, die auf der vorigen aufbaut. Ab Version 1.9 merkt sich jedes Gerät zusätzlich seinen letzten Eintrag; fehlt
er später, wurde das Protokoll gekürzt, ersetzt oder neu geschrieben. Das **Jahrespaket** prüft Protokoll, abgelegte und
versendete Dateien sowie Eingangsrechnungen und nennt Abweichungen.

Ab Version 1.9.2 lässt sich zusätzlich ein **Protokollschlüssel** einrichten (*Einstellungen → Daten → Änderungsprotokoll*): [ja, seit … / nein].
Alle Geräte des Datenordners verwenden denselben Schlüssel; er wird auf jedem weiteren Gerät einmal eingegeben und liegt dort im
Schlüsselspeicher des Betriebssystems, nicht im Datenordner. Ohne ihn lassen sich neue Einträge nicht unbemerkt fälschen. Der
ausgedruckte Schlüssel liegt [Ort].

**Grenzen:** Die Dateien liegen in einem gewöhnlichen Ordner. Prüfsummen machen Eingriffe sichtbar, verhindern sie aber nicht;
wer das Verfahren kennt, den Protokollschlüssel hat (falls eingerichtet) und auch den gemerkten Stand auf den Geräten ändert, kann das umgehen. Deshalb kommt es
zusätzlich auf den Zugriffsschutz (Abschnitt 1) und die getrennten Sicherungen (Abschnitt 7) an.

## 7. Sicherung

- Das Programm sichert die Datendatei an jedem Tag, an dem etwas geändert wird. Aufbewahrt werden 30 Tage und danach je Monat die erste Sicherung.
- Vollsicherung des ganzen Datenordners (verschlüsselt): [wöchentlich automatisch / von Hand], abgelegt auf [Ort außerhalb des Datenordners].
- Vollsicherungen ab Version 1.9.2 lassen sich nur mit Version 1.9.2 oder neuer öffnen; ältere Sicherungen bleiben lesbar.
- Der Wiederherstellungsschlüssel liegt [Ort].
- Die Wiederherstellung wurde zuletzt geprüft am [Datum].

## 8. Aufbewahrung und Prüfung durch das Finanzamt

- Nichts wird automatisch gelöscht. Die Übersicht unter *Steuerberater → Aufbewahrung* rechnet einheitlich mit zehn Jahren. Für Rechnungen
  reichen inzwischen meist acht Jahre (§ 147 Abs. 3 AO); die längere Frist gilt hier bewusst für alles, weil Bücher und
  Aufzeichnungen zehn Jahre aufzubewahren sind und offene Steuerjahre die Frist verlängern können.
- Jährlich nach Jahresende wird das Jahrespaket erzeugt, auf Hinweise geprüft und [an die Steuerberatung gegeben / abgelegt in …].
- Für eine Prüfung stehen bereit: Lesen im Programm, Rechnungsliste als Excel, DATEV-Export sowie PDF und XML im Jahrespaket.
- Vor einem Wechsel des Programms wird sichergestellt, dass die alten Daten lesbar bleiben.
- Diese Verfahrensdokumentation wird mit allen früheren Fassungen aufbewahrt, solange die beschriebenen Unterlagen aufzubewahren sind.

## 9. Änderungen an diesem Dokument

| Datum | Änderung | Name |
|---|---|---|
| [Datum] | erste Fassung | [Name] |
