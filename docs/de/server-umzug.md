# Von Spoolman umziehen

Es gibt zwei Wege, von einem vorhandenen Spoolman zu FiloQ Spoolman umzuziehen.

| | Datenbank weiterverwenden | Umzugsassistent |
|---|---|---|
| Alte Instanz | wird ersetzt | bleibt, wie sie ist |
| Zurück zum originalen Spoolman | nein | ja, die alte Instanz läuft weiter |
| Anderer Host oder andere Datenbank | nein | ja |
| IDs, QR-Etiketten, aktive Spule in Moonraker | bleiben gültig | bleiben gültig |

## Datenverzeichnis oder Datenbank weiterverwenden

Lass FiloQ Spoolman auf dasselbe `data`-Volume oder dieselbe Datenbank zeigen, zum Beispiel indem du
in deiner `docker-compose.yml` nur das Image austauschst:

```yaml
    image: ghcr.io/tobiasleuschner/filoq-spoolman:latest
```

Beim Start fügen die Migrationen die Tabellen für Anmeldung, NFC-Tags und Inventuren hinzu.

> **Es gibt keinen Weg zurück.** Das originale Spoolman startet danach nicht mehr mit dieser
> Datenbank. Mach vorher ein Backup: Kopier das `data`-Verzeichnis oder sichere die Datenbank.

Nach dem Start legst du das Besitzerkonto an (die Anmeldung ist standardmäßig an) und gibst deinen
Integrationen [API-Schlüssel](server-integrationen.md).

## Umzugsassistent

Der Assistent kopiert alles aus einem laufenden Spoolman über das Netzwerk in ein frisches FiloQ
Spoolman. An der alten Instanz wird nichts verändert.

1. Starte FiloQ Spoolman mit einer **leeren** Datenbank und leg das Besitzerkonto an.
2. Öffne Einstellungen → **Von einer anderen Instanz umziehen**. Eine leere Bibliothek verlinkt auch
   dorthin („Kommst du von Spoolman? Daten übernehmen“).
3. Gib die **Adresse der alten Instanz** ein, so wie dieser Server sie erreicht, zum Beispiel
   `http://192.168.1.10:7912`. In Docker ist `localhost` der Container selbst; nimm die IP-Adresse des
   Hosts oder den Dienstnamen.
4. Verlangt die alte Instanz eine Anmeldung (ein anderes FiloQ Spoolman), hak **Die alte Instanz
   verlangt eine Anmeldung?** an und gib einen API-Schlüssel von ihr mit mindestens der Stufe *Lesen*
   ein.
5. **Quelle prüfen** zeigt die Spoolman-Version und was übernommen würde.
6. **Jetzt übernehmen.**

### Was übernommen wird

- Hersteller, Filamente und Spulen, auch archivierte, **mit ihren IDs**. Gedruckte QR-Etiketten und
  die aktive Spule in Moonraker bleiben gültig.
- Zusatzfelder und ihre Werte.
- Einstellungen, etwa die Währung.
- Aus einem anderen FiloQ Spoolman außerdem: NFC-Tags und Zusatzfelder an Lagerorten.

Nicht übernommen werden: die Basis-URL für Etiketten, Inventuren, Benutzer und API-Schlüssel und die
Einstellungen der Anmeldung. Leg Benutzer und Schlüssel auf der neuen Instanz neu an.

### Voraussetzungen

- Die neue Instanz darf noch keine Hersteller, Filamente oder Spulen haben. Wurde inzwischen etwas
  angelegt, wird nichts übernommen.
- Nur Administratoren können den Assistenten nutzen.
- Schlägt die Übernahme fehl, wird nichts verändert.

## Danach

- Stell deine Integrationen (Moonraker, OctoPrint, Home Assistant) auf die neue Instanz um und gib
  jeder einen API-Schlüssel; siehe [API-Schlüssel und Integrationen](server-integrationen.md).
- Füg in der FiloQ-App die neue Instanz mit **Spoolman-Konto** als Authentifizierung hinzu; siehe
  [Spoolman-Server verbinden](spoolman.md#anmeldung-bei-filoq-spoolman). Entferne die alte Instanz,
  sobald du sie nicht mehr brauchst.
