# Spoolman-Server verbinden

[Spoolman](https://github.com/Donkie/Spoolman) ist eine kostenlose, quelloffene, selbst gehostete
Filamentverwaltung. FiloQ ist ein mobiler Client dafür. Alles, was du in FiloQ änderst, liegt auf
deinem Server und erscheint in der Spoolman-Weboberfläche, und umgekehrt.

Empfohlen: Spoolman **0.27** oder neuer. FiloQ funktioniert auch mit älteren Versionen. Es erkennt,
was der Server kann (globale Suche, Zusammenfassungen, NFC-Tags), und blendet Fehlendes aus oder
ersetzt es.

## Verbinden

Willkommensbildschirm → **Mein Spoolman verbinden** (oder später: Mehr → Instanzen → **Instanz
hinzufügen**).

1. **Serveradresse**, zum Beispiel `192.168.1.10:7912`, `spoolman.local:7912` oder
   `https://spoolman.example.com`.
   - Ohne `http://` oder `https://` probiert FiloQ zuerst HTTPS und dann HTTP.
   - Leitet der Server auf HTTPS um, nimmt FiloQ die sichere Adresse.
   - Ein Unterpfad (`SPOOLMAN_BASE_PATH`) geht, eine eingefügte Adresse mit `/api/v1` am Ende auch.
2. **Authentifizierung** (optional). Spoolman selbst hat keine Anmeldung. Nur nötig, wenn dein Server
   hinter einem Reverse Proxy steht, der sie verlangt:
   - HTTP Basic Auth (Benutzername und Passwort)
   - Bearer-Token
   - Eigene Header, zum Beispiel `CF-Access-Client-Id` und `CF-Access-Client-Secret` für Cloudflare
     Access
3. **Verbindung testen.** FiloQ zeigt die Spoolman-Version und den Datenbanktyp. Es sagt, wenn ein
   Update verfügbar ist oder der Server älter als empfohlen ist.
4. Der Instanz einen **Namen** geben (zum Beispiel „Werkstatt“) → **FiloQ verwenden**.

Zugangsdaten werden verschlüsselt im iOS-Schlüsselbund bzw. Android Keystore gespeichert, nur auf
diesem Gerät. Sie gehen mit jeder Anfrage mit, auch bei Live-Updates und Exporten.

### Selbstsignierte Zertifikate

Nutzt der Server ein Zertifikat, dem dein Gerät nicht vertraut, zeigt FiloQ dessen
**SHA-256-Fingerabdruck**, Inhaber und Ablaufdatum. Vertrau ihm nur, wenn der Fingerabdruck zu deinem
Server passt. FiloQ **pinnt** dann genau dieses Zertifikat („Trust on first use“). Ändert sich das
Zertifikat, schlägt die Verbindung fehl, bis du dem neuen vertraust. Der Pin lässt sich in den
Einstellungen der Instanz entfernen.

## FiloQ-Felder

Manche Funktionen brauchen Daten, für die Spoolman kein Feld hat, etwa den Mindestbestand oder das
letzte Trocknungsdatum. FiloQ speichert sie in Spoolman-**Zusatzfeldern**, deren Schlüssel mit
`filoq_` beginnen.

- Beim Verbinden legt FiloQ alle seine Felder auf einmal an, nachdem es dich gefragt hat.
- Bringt ein Update neue Felder, fragt FiloQ beim nächsten Start einmal, welche es anlegen soll, und
  nennt jedes. Überspringst du das, fragt FiloQ erneut, wenn du die Funktion zum ersten Mal nutzt.
- Ein vorhandenes Feld mit demselben Schlüssel, aber anderem Typ wird nie geändert.

Die Felder sind in der Spoolman-Weboberfläche sichtbar und bearbeitbar. Die Liste steht in der
[Referenz](zusatzfelder.md#filoq-felder).

## Live-Updates

Solange FiloQ offen ist, hört es auf Spoolmans Websocket. Änderungen aus der Weboberfläche oder von
anderen Clients (Klipper, OctoPrint, andere Handys) erscheinen sofort, ohne neu zu laden. Der Tab
**Mehr** zeigt, ob Live-Updates aktiv sind.

## Offline

- **Lesen:** FiloQ behält die zuletzt geladenen Daten auf dem Gerät, getrennt je Server. Ist der Server
  nicht erreichbar, kannst du trotzdem alles ansehen (nur lesend, mit Banner).
- **Offline buchen:** Verbrauch, der gebucht wird, während der Server nicht erreichbar ist, wird auf
  dem Gerät gespeichert. FiloQ sendet ihn automatisch, sobald der Server wieder antwortet, auch beim
  App-Start und bei der Rückkehr in die App.
  - Die Spule zeigt das erwartete Restgewicht, `≈ … (ausstehend)`.
  - Mehr → **Ausstehende Buchungen** listet die Warteschlange: **Jetzt senden**, **Verwerfen**.
  - **Keine Doppelbuchungen:** Ist unklar, ob eine Buchung den Server erreicht hat (keine Antwort),
    prüft FiloQ die Spule, bevor es erneut sendet. Hat jemand anderes die Spule inzwischen geändert,
    entscheidest du (**Trotzdem buchen** / **Verwerfen**), statt dass FiloQ rät.
  - Wiegen wird nicht gepuffert: Ein absolutes Gewicht würde Verbrauch überschreiben, den andere
    inzwischen gebucht haben.
- Wird eine Instanz entfernt, werden ihre Offline-Daten und ausstehenden Buchungen gelöscht.

## Mehrere Server

Du kannst beliebig viele Instanzen anlegen: Spoolman-Server, eine Bibliothek auf diesem Gerät und die
Demo. Gewechselt wird unter Mehr → Instanzen oder mit langem Druck auf den Titel. Jede Instanz hat
ihren eigenen Cache.

## Server-Einstellungen und Server-Info

- Einstellungen → **Server-Einstellungen**: Währung (ISO-Code wie EUR) und Rundung der Preise. Sie
  liegen auf dem Spoolman-Server und gelten für alle Clients.
- Mehr → **Server-Info**: Spoolman-Version, neueste Version, Datenbank, Daten- und Backup-Verzeichnis,
  automatische Backups und ob Live-Updates verbunden sind.

## Wenn Klipper/Moonraker oder OctoPrint schon Verbrauch melden

Spoolman-Integrationen in Klipper/Moonraker oder OctoPrint buchen Verbrauch selbst. Buche denselben
Druck dann nicht noch einmal in FiloQ (aus einer Druckdatei oder von einem Bambu-Drucker). FiloQ
erinnert dich daran, wenn du aus einer Druckdatei buchst.
