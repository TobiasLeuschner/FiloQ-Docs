# FiloQ-Dokumentation

FiloQ ist eine Filamentverwaltung für den 3D-Druck auf iPhone, iPad und Android. Es gibt zwei Wege:

- **Auf diesem Gerät:** ohne Server, ohne Konto. Deine Spulen liegen in der App, iPhone und iPad
  gleichen sie über deine private iCloud ab.
- **Mit Spoolman:** FiloQ ist ein mobiler Client für deinen selbst gehosteten
  [Spoolman](https://github.com/Donkie/Spoolman)-Server.

Beide Wege haben denselben Funktionsumfang. FiloQ hat keine eigenen Server, kein Tracking und keine
Werbung.

> FiloQ ist ein inoffizieller Client und steht in keiner Verbindung zum Spoolman-Projekt.

Website: [filoq.de](https://www.filoq.de) · Kontakt: info@filoq.de

## Inhalt

**Einstieg**

1. [Erste Schritte](erste-schritte.md): Installation, Modus wählen, Demo-Modus
2. [Bibliothek auf diesem Gerät und iCloud-Sync](bibliothek-auf-dem-geraet.md)
3. [Spoolman-Server verbinden](spoolman.md): Adresse, Reverse Proxy, Zertifikate, mehrere Server,
   offline

**Im Alltag**

4. [Dashboard](dashboard.md)
5. [Spulen, Filamente und Hersteller](bestand.md): Bibliothek, Verbrauch buchen, Wiegen, Formulare,
   Suche
6. [Spulen anlegen: Anlege-Assistent und SpoolmanDB](assistent.md)
7. [Lagerorte](lagerorte.md)
8. [Scannen: QR-Codes und Barcodes](scannen.md)
9. [Etiketten drucken](etiketten.md)
10. [NFC-Tags](nfc-tags.md)

**Drucken**

11. [Bambu-Lab-Drucker](drucker.md): fertige und abgebrochene Drucke buchen, Spulen in AMS-Fächer
    legen
12. [Aus Druckdateien buchen](druckdateien.md): G-Code und 3MF

**Pflege und Bestand**

13. [Trocknungsprotokoll](trocknung.md)
14. [Mindestbestand und Einkaufsliste](nachkauf.md)
15. [Sensoren: Luftfeuchtigkeit und Temperatur](sensoren.md): Home Assistant und Node-RED
16. [Mitteilungen](mitteilungen.md)

**Einstellungen und Daten**

17. [Einstellungen](einstellungen.md)
18. [Zusatzfelder und FiloQ-Felder](zusatzfelder.md)
19. [Export und Backup](export-backup.md)

**Referenz**

20. [Formate und Integration](referenz.md): QR-Formate, Aufbau der NFC-Tags, Links, FiloQ-Felder
21. [Datenschutz](datenschutz.md)
22. [FAQ und Fehlerbehebung](faq.md)
23. [Changelog (Englisch)](changelog.md)

## Voraussetzungen

| | |
|---|---|
| iOS / iPadOS | ab 15 (iCloud-Sync: ab 17) |
| Android | ab 8.0 (API 26) |
| Spoolman (optional) | 0.27.x empfohlen; ältere Versionen gehen, fehlende Funktionen werden ausgeblendet |
| Bambu-Lab-Drucker (optional) | X1, X1 Carbon, X1E, P1P, P1S, A1, A1 mini, im selben lokalen Netzwerk |
| NFC (optional) | ab iPhone XS für Tags, die FiloQ auch bei geschlossener App öffnen; Android mit NFC |

Sprachen: Deutsch und Englisch.
