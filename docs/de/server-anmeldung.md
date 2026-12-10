# Anmeldung und Benutzer

FiloQ Spoolman fragt nach Benutzername und Passwort, bevor jemand den Bestand sehen oder ändern
kann. Drucker, Skripte und die FiloQ-App nutzen statt eines Passworts
[API-Schlüssel](server-integrationen.md).

Die Anmeldung ist standardmäßig an. Zum Abschalten setz `SPOOLMAN_AUTH_ENABLED=FALSE`. FiloQ
Spoolman verhält sich dann wie das originale Spoolman: Jeder, der es erreicht, kann alles ändern.

> Die Anmeldung ist die noch nicht veröffentlichte Anmeldung des originalen Spoolman, die API ist
> also dieselbe.

## Erster Start: das Besitzerkonto

Auf einer neuen Instanz zeigt die Weboberfläche **Diese FiloQ-Spoolman-Instanz einrichten**. Wer das
ausfüllt, wird **Besitzer**: ein Administrator mit der Stufe *Verwalten*, der alle anderen Benutzer
verwaltet.

- Mach das gleich nach dem ersten Start, bevor die Instanz für andere erreichbar ist. Bis dahin kann
  jeder, der sie öffnet, sie übernehmen.
- Das Server-Log hält fest, wer die Instanz eingerichtet hat und von welcher Adresse.
- Auch die FiloQ-App kann das Besitzerkonto anlegen, wenn du sie mit einer noch nicht eingerichteten
  Instanz verbindest.

## Berechtigungsstufen

Jedes Konto und jeder API-Schlüssel hat eine von drei Stufen:

| Stufe | Darf |
|---|---|
| **Lesen** | Alles ansehen, nichts ändern. |
| **Bearbeiten** | Vorhandene Einträge ändern, auch Filamentverbrauch buchen. |
| **Verwalten** | Alles, einschließlich Anlegen und Löschen. |

Für einen Drucker reicht *Bearbeiten*: Moonraker und OctoPrint buchen damit Verbrauch, können aber
nichts löschen.

Unabhängig von der Stufe kann ein Konto **Administrator** sein. Administratoren verwalten Benutzer
und lesen das Audit-Log. Der Besitzer ist immer Administrator und kann von anderen Administratoren
nicht geändert werden.

## Benutzer

Konto → Administration → **Benutzer** (nur Administratoren).

- **Neuer Benutzer**: Benutzername, optional Anzeigename, Stufe, Administrator ja/nein. Lässt du das
  Passwort leer, wird eins erzeugt. Es wird nur einmal angezeigt, gib es also gleich weiter.
- **Passwortänderung bei der nächsten Anmeldung verlangen**: Der Benutzer wählt dann zuerst ein
  eigenes Passwort.
- **Passwort zurücksetzen**: setzt ein neues Passwort und beendet alle Sitzungen des Kontos. Das ist
  der Weg zurück für jemanden, der sein Passwort vergessen hat.
- **Überall abmelden**: beendet alle Sitzungen des Kontos, ohne das Passwort zu ändern.
- **Aktiviert**: Ein deaktiviertes Konto kann sich nicht anmelden, und seine API-Schlüssel
  funktionieren nicht mehr.
- **Benutzer löschen**: entfernt das Konto, seine Sitzungen und seine API-Schlüssel. Seine Einträge im
  Audit-Log bleiben.

Deine eigene Rolle kannst du nicht ändern; frag einen anderen Administrator.

## Dein Konto

Konto (oben rechts):

- **Passwort ändern.** Mindestens 10 Zeichen. Deine anderen Geräte bleiben angemeldet.
- **API-Schlüssel.** Eigene Schlüssel anlegen und widerrufen; siehe
  [API-Schlüssel und Integrationen](server-integrationen.md).

### Sitzungen

- Ohne **Angemeldet bleiben** endet die Sitzung, wenn der Browser geschlossen wird, oder nach
  12 Stunden ohne Aktivität.
- Mit bleibst du bis zu 90 Tage angemeldet.

### Fehlgeschlagene Anmeldungen

Nach fünf falschen Passwörtern hintereinander wird das Konto für eine Minute gesperrt. Jeder weitere
Fehlversuch verdoppelt die Sperre, bis zu 15 Minuten. Unabhängig vom Konto kann eine Adresse höchstens
20 Versuche in 15 Minuten machen. Beides steht im Audit-Log.

## Audit-Log

Konto → Administration → **Audit-Log** (nur Administratoren) listet Anmeldungen, fehlgeschlagene
Anmeldungen und Sperren, und alles, was ändert, wer was darf: Benutzer angelegt, geändert oder
gelöscht, Passwörter geändert oder zurückgesetzt, API-Schlüssel erstellt, widerrufen oder gelöscht,
Sitzungen beendet.

Änderungen an Spulen, Filamenten und Herstellern stehen nicht darin.

**Einträge aufbewahren für**: Ältere Einträge werden jede Nacht entfernt. Standard sind 90 Tage; 0
behält alles.

## Ausgesperrt

Kann sich niemand mehr anmelden (Passwort des Besitzers vergessen, alle Administratoren
deaktiviert), hilft die Kommandozeile im Container. Sie spricht direkt mit der Datenbank und
funktioniert auch bei abgeschalteter Anmeldung.

```bash
docker exec -it <container> python -m spoolman.cli <befehl>
```

| Befehl | Macht |
|---|---|
| `auth status` | Zeigt, ob die Anmeldung an ist und wem die Instanz gehört. |
| `user list` | Listet alle Konten. |
| `user create <name> [--level read\|edit\|manage] [--admin] [--owner]` | Legt ein Konto an und gibt ein erzeugtes Passwort aus. |
| `user reset-password <name>` | Setzt ein neues Einmalpasswort und beendet die Sitzungen des Kontos. |
| `user set-level <name> <stufe>` | Ändert die Stufe. |
| `user enable <name>` / `user disable <name>` | Aktiviert ein Konto (und hebt eine Sperre auf) oder deaktiviert es. |
| `session revoke-all [--user <name>]` | Meldet alle ab, oder einen Benutzer. |

Unter Unraid öffnest du die Konsole des Containers und führst dort `python -m spoolman.cli …` aus.
