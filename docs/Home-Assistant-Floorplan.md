# Home Assistant Floorplan (Obergeschoss)

## Überblick

Der Grundriss für das Obergeschoss wird als natives Lovelace-`picture-elements`-Dashboard in Home Assistant angezeigt (kein `ha-floorplan`-Custom-Card, obwohl `ha-floorplan` als Ressource installiert ist).

- Dashboard (Storage): `Grundriss OG`
- URL: `/floorplan-og/og` (Sidebar, Icon `mdi:floor-plan`)
- Hintergrundbild: `/local/floorplan/obergeschoss.svg?v=1`
- Karte: `picture-elements` (Panel-Ansicht), 65 Elemente (Lichter/Schalter, Klima, Rollläden, Fenster/Binary-Sensoren, Szenen, Medien, Alarm, Temperatur-/Status-Labels)

## Hintergrund-SVG (Repo & Deployment)

Quelle (SweetHome 3D Export, 1618×1204 px):

- `/home/triantium/Dokumente/CAD-Modelle/sweethome/obergeschoss_plan_leer_wo_measurements.svg`

Im Repo abgelegt als:

- `roles/docker-compose/home-assistant/files/www/floorplan/obergeschoss.svg`

Deployment über die bestehende Home-Assistant-Rolle (`roles/docker-compose/home-assistant/`):

- `tasks/main.yml` legt `/opt/{{ domain }}/home-assistant/www/floorplan` an und kopiert die SVG dorthin.
- `files/docker-compose.yml` bind-mountet das Verzeichnis read-only in den Container:
  - `./www/floorplan:/config/www/floorplan:ro` → im Container `/config/www/floorplan`
- Dadurch ist die Datei in HA als `/local/floorplan/obergeschoss.svg` erreichbar.

Ausrollen (produktiv, Ziel `qnap`):

```bash
ansible-playbook -i inventories/production/production.yaml playbooks/deployments/10_home-assistant.yaml --limit qnap
```

Hinweis: Das Playbook wendet Änderungen per `docker compose up -d` an und startet den Container bei Änderungen neu (kurzer HA-Neustart).

## Dashboard-Konfiguration

Das Dashboard ist ein **Storage-Dashboard** (wie die bestehenden Dashboards) und wird über die HA-Lovelace-API gepflegt, nicht als YAML-Datei im Repo.

- `url_path`: `floorplan-og` (enthält Bindestrich, wie von der Dashboard-API gefordert)
- View: `title: Obergeschoss`, `path: og`, `type: panel`, `icon: mdi:home-floor-2`
- Bild: `/local/floorplan/obergeschoss.svg?v=1`

### Elemente / Verhalten

- Lichter & Schalter (`light.*`, `switch.*`): `state-icon`, Tap = Toggle, Hold = More-Info.
- Klima (`climate.*`): `state-icon` (`mdi:radiator`), More-Info.
- Rollläden (`cover.*`): `state-icon` (`mdi:window-shutter`), More-Info.
- Fenster/Präsenz/Rauch/Wasser/Alarm/Medien: `state-icon`, More-Info.
- Temperaturen/Status: `state-label` (Temperaturen mit ` °`, Betriebszustände mit Präfix).
- Szenen: `icon`-Element, Tap führt `scene.turn_on` für die jeweilige Szene aus.

Abgedeckte Bereiche (Obergeschoss): Lena, Schlafzimmer, Balkon, Wohnen/Essen, Büro, Gang, Ida, WC, Bad, Treppenhaus, Küche, Speis.

## Aktualisieren

### Hintergrund aktualisieren

1. Neue SVG ersetzen: `roles/docker-compose/home-assistant/files/www/floorplan/obergeschoss.svg`
2. Playbook auf `qnap` ausrollen (siehe oben). Die Datei wird nach `/opt/{{ domain }}/home-assistant/www/floorplan/obergeschoss.svg` kopiert.
3. Bei Bedarf Cache-Buster im Dashboard-Bild erhöhen (`/local/floorplan/obergeschoss.svg?v=2`).

### Elemente/Positionen aktualisieren

- Positionen sind Prozentwerte (`left`/`top`) relativ zur SVG-Größe (1618×1204). Zum Neupositionieren die SVG-Koordinate in Prozent umrechnen: `left = x/1618*100`, `top = y/1204*100`.
- Änderungen am Dashboard über die HA-Config-API (`ha_config_set_dashboard` / `ha_config_get_dashboard` mit `config_hash` bzw. `python_transform`) vornehmen; nicht `.storage` direkt editieren.
- Nach Änderungen prüfen, dass alle referenzierten Entities existieren (z. B. per Template: Entity-IDs gegen `states` prüfen).

### Bekannte Zuordnung

- Schlafzimmer-Hauptlicht: `light.schlafzimmer_deckenleuchte` (Govee, im Grundriss an der Position der ehemaligen `light.h60a1` platziert, da `light.h60a1` nicht in der State-Machine vorhanden war).
