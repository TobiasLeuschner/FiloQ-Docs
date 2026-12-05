# Mindestbestand und Einkaufsliste

Leg einen Mindestbestand für die Filamente fest, die du immer dahaben willst, und FiloQ sagt dir, wann
du nachkaufen solltest.

## Einrichten

Im Filament-Formular oder in den Details: **Mindestbestand** (in Gramm) und **Kauflink**. Die
Filament-Details zeigen den aktuellen Bestand, **Shop öffnen** öffnet den Link.

Beide Werte liegen in FiloQ-Feldern (`filoq_min_stock`, `filoq_shop_url`), sodass die
Spoolman-Weboberfläche, deine anderen Geräte und der iCloud-Sync sie teilen. Auf einem Spoolman-Server
legt FiloQ die Felder erst an, nachdem es dich gefragt hat (Einstellungen → **FiloQ-Felder** oder in
den Filament-Details).

**Bestand** = Restgewicht aller nicht archivierten Spulen des Filaments. Ein Filament ohne Spulen zählt
als 0 g.

## Einkaufsliste

Alle Filamente unter ihrem Mindestbestand, größter Fehlbetrag zuerst, mit „… fehlen“ und „… von …“.
**Liste teilen** schickt sie als Text, etwa an einen Messenger oder eine Notizen-App.

Das Dashboard zeigt einen Bereich **Nachkaufen**, sobald ein Filament einen Mindestbestand hat. Eine
[Mitteilung](mitteilungen.md) meldet, wenn ein Filament darunter fällt.
