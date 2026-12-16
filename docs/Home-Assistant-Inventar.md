# Home Assistant Inventar

Automatisch erhobene Momentaufnahme der Home-Assistant-Instanz (kein Secret-Inhalt).

- Stand: 2026-12-16
- Instanz: Home (`http://127.0.0.1:8123`, HA `2026.12.2`, `Europe/Berlin`)
- Entitäten gesamt: 1153 (in 35 Domains)
- Integrationen (Config-Einträge): 92
- Automationen: 36
- Skripte: 0

> Vollständige Entitätenliste: [Home-Assistant-Entitaeten.md](./Home-Assistant-Entitaeten.md)
> Floorplan-Dashboard: [Home-Assistant-Floorplan.md](./Home-Assistant-Floorplan.md)

## Bereiche & Etagen

Etagen: 4, Bereiche: 20 (nicht zugeordnet: 4).

### Dachgeschos (Level 3)

| Bereich | area_id | Icon | Temperatur-Entity | Feuchte-Entity |
|---|---|---|---|---|
| Dachgeschoss | `dachgeschoss` | mdi:home-roof |  |  |

### Obergeschoss (Level 2)

| Bereich | area_id | Icon | Temperatur-Entity | Feuchte-Entity |
|---|---|---|---|---|
| Bad | `bad` | mdi:bathtub | `sensor.bad_temperatur` | `sensor.sensor_bad_luftfeuchtigkeit` |
| Büro | `office` | mdi:chair-rolling | `sensor.arbeitszimmer_temperatur` | `sensor.hub_3_cd_luftfeuchtigkeit` |
| Gang | `gang` | mdi:mirror-rectangle | `sensor.sensor_gang_temperatur` | `sensor.th_gang_luftfeuchtigkeit` |
| Küche | `kitchen` | mdi:chef-hat |  |  |
| Lenas Zimmer | `lenas_zimmer` | mdi:soccer | `sensor.sensor_lena_temperatur` | `sensor.sensor_lena_luftfeuchtigkeit` |
| Schlafzimmer | `bedroom` | mdi:bed | `sensor.sensor_schlafzimmer_temperatur` | `sensor.sensor_schlafzimmer_luftfeuchtigkeit` |
| Speiß | `speiss` | mdi:food-apple | `sensor.th_bad_temperatur` | `sensor.th_bad_luftfeuchtigkeit` |
| Wohnzimmer | `living_room` | mdi:sofa | `sensor.meter_pro_co2_monitor_2f_temperatur` | `sensor.meter_pro_co2_monitor_2f_luftfeuchtigkeit` |
| Balkon | `balkon` | mdi:shovel | `sensor.aussenmeter_91_temperatur` | `sensor.aussenmeter_91_luftfeuchtigkeit` |
| Idas Zimmer | `idas_zimmer` | mdi:teddy-bear | `sensor.sensor_ida_temperatur` | `sensor.sensor_ida_luftfeuchtigkeit` |
| Toilette | `toilette` | mdi:toilet |  |  |

### Erdgeschoss (Level 1)

| Bereich | area_id | Icon | Temperatur-Entity | Feuchte-Entity |
|---|---|---|---|---|
| *(keine Bereiche)* |  |  |  |  |

### Keller (Level 0)

| Bereich | area_id | Icon | Temperatur-Entity | Feuchte-Entity |
|---|---|---|---|---|
| Schlachtraum | `schlachtraum` | mdi:knife | `sensor.schlachtraum_temperatur` |  |
| Heizungsraum | `heizungsraum` | mdi:heating-coil |  |  |
| Kellerbüro | `kellerburo` | mdi:microsoft-office |  |  |
| Waschraum | `waschraum` | mdi:hand-wash |  |  |

### Nicht zugeordnet

- Car (`car`)
- Cloud (`cloud`)
- Outdoor (`outdoor`)
- Stall (`stall`)

## Integrationen (Config-Einträge)

Gesamt: 92 Einträge (76 geladen, 16 nicht geladen).

| Domain | Titel | Status | Quelle | Deaktiviert | Optionen | Reconfigure | Subentries |
|---|---|---|---|---|---:|---:|---:|
| `analytics` | Analytics | loaded | system |  | nein | nein | 0 |
| `androidtv_remote` | Living room | loaded | zeroconf |  | ja | ja | 0 |
| `backup` | Backup | loaded | system |  | nein | nein | 0 |
| `bluetooth` | hci0 (5C:F3:70:77:1B:56) CC&C Technologies, Inc Unknown | not_loaded | ignore |  | nein | nein | 0 |
| `caldav` | triantium@mailbox.org | loaded | user |  | nein | ja | 0 |
| `cast` | Google Cast | not_loaded | ignore |  | nein | nein | 0 |
| `cloud` | Home Assistant Link | loaded | system |  | nein | nein | 0 |
| `co2signal` | CO2 Signal | loaded | user |  | nein | ja | 0 |
| `divera` | Manuel Müller | loaded | user |  | nein | ja | 0 |
| `dlna_dmr` | [TV] Living room | loaded | ssdp |  | ja | nein | 0 |
| `dlna_dmr` | KENDO TV | not_loaded | ignore |  | nein | nein | 0 |
| `dlna_dmr` | TV DG | not_loaded | ignore |  | nein | nein | 0 |
| `dlna_dms` | nas | not_loaded | ignore |  | nein | nein | 0 |
| `dwd_weather_warnings` | 809185153 | loaded | user |  | nein | nein | 0 |
| `esphome` | Home Assistant Voice 0992e1 | loaded | zeroconf |  | ja | ja | 0 |
| `fritz` | FRITZ!Repeater 3000 | loaded | ssdp |  | ja | ja | 0 |
| `fritz` | rainbowBridge | loaded | ssdp |  | ja | ja | 0 |
| `fritzbox` | FRITZ!Powerline 540E | not_loaded | ignore |  | nein | nein | 0 |
| `fritzbox` | FRITZ!Repeater 3000 | not_loaded | ignore |  | nein | nein | 0 |
| `fritzbox` | rainbowBridge | loaded | ssdp |  | nein | ja | 0 |
| `go2rtc` | go2rtc | loaded | system |  | nein | nein | 0 |
| `govee_light_local` | Govee light local | loaded | user |  | nein | nein | 0 |
| `group` | Bedroom Lights | loaded | user |  | ja | nein | 0 |
| `group` | Hallway Lights | loaded | user |  | ja | nein | 0 |
| `ha_mcp_tools` | HA-MCP Server | loaded | user |  | ja | nein | 0 |
| `hochwasserportal` | Augsburg u. d. Wertachmündung / Lech | loaded | user |  | nein | nein | 0 |
| `hochwasserportal` | Bertoldsheim KW / Donau | loaded | user |  | nein | nein | 0 |
| `hochwasserportal` | Bertoldsheim OW / Donau | loaded | user |  | nein | nein | 0 |
| `hochwasserportal` | Donauwörth / Donau | loaded | user |  | nein | nein | 0 |
| `hochwasserportal` | Neuburg / Donau | loaded | user |  | nein | nein | 0 |
| `hochwasserportal` | Rennertshofen / Ussel | loaded | user |  | nein | nein | 0 |
| `home_connect` | home assistent | loaded | user |  | nein | ja | 0 |
| `homekit_controller` | VELUX Gateway | loaded | zeroconf |  | nein | nein | 0 |
| `imou` | Imou | not_loaded | ignore |  | nein | nein | 0 |
| `imou_life` | kamera-stall-kalbebucht | loaded | user |  | ja | nein | 0 |
| `ipp` | Canon TR8500 series | loaded | zeroconf |  | nein | ja | 0 |
| `liebherr` | Liebherr SmartDevice | loaded | user |  | ja | nein | 0 |
| `listenbrainz` | triantium | loaded | user |  | nein | nein | 0 |
| `marketplace` |  | loaded | user |  | ja | ja | 0 |
| `matter` | matter | not_loaded | ignore |  | nein | nein | 0 |
| `mobile_app` | E940-2797-00 | loaded | registration |  | nein | nein | 0 |
| `mobile_app` | KT960 | loaded | registration |  | nein | nein | 0 |
| `mobile_app` | KT960 | loaded | registration |  | nein | nein | 0 |
| `mobile_app` | nothing | loaded | registration |  | nein | nein | 0 |
| `mobile_app` | U11 | loaded | registration |  | nein | nein | 0 |
| `mqtt` | nas.fritz.box | loaded | user |  | ja | ja | 0 |
| `nina` | NINA | loaded | user |  | ja | nein | 0 |
| `nut` | 192.168.19.10:3493 | loaded | zeroconf |  | nein | ja | 0 |
| `octoprint` | 192.168.19.21 | not_loaded | zeroconf | user | nein | nein | 0 |
| `onvif` | LC - 90:6a:94:87:4b:3c | loaded | user |  | ja | ja | 0 |
| `onvif` | Tapo C200 - a8-6e-84-4c-74-dd | not_loaded | user | user | nein | nein | 0 |
| `openweathermap` | OpenWeatherMap | loaded | user |  | ja | nein | 0 |
| `samsungtv` | Living room (UE32H5500) | not_loaded | ignore |  | nein | nein | 0 |
| `samsungtv` | TV DG (GQ65Q60AAUXZG) | not_loaded | ignore |  | nein | nein | 0 |
| `steam_online` | triantium | loaded | user |  | nein | ja | 0 |
| `sun` | Sun | loaded | import |  | nein | nein | 0 |
| `switchbot_cloud` | SwitchBot Cloud | loaded | user |  | nein | nein | 0 |
| `tankerkoenig` | Bertoldsheim | loaded | user |  | ja | nein | 0 |
| `telegram_bot` | Homey | loaded | import |  | ja | ja | 1 |
| `thread` | Thread | loaded | zeroconf |  | nein | nein | 0 |
| `threshold` | Trockner | loaded | user |  | ja | nein | 0 |
| `threshold` | Waschmaschine Keller | loaded | user |  | ja | nein | 0 |
| `threshold` | Waschmaschine OG | loaded | user |  | ja | nein | 0 |
| `tplink` | Tapo C200 (TP-Link) | not_loaded | ignore |  | nein | nein | 0 |
| `tplink` | Gefriertruhe | loaded | integration_discovery |  | nein | ja | 0 |
| `tplink` | Raumluftentfeuchter | loaded | user |  | nein | ja | 0 |
| `tplink` | Steckdose Schreibtisch 2 | loaded | integration_discovery |  | nein | ja | 0 |
| `tplink` | Steckdose Schreibtisch 1 | loaded | integration_discovery |  | nein | ja | 0 |
| `tplink` | 3D-Drucker | loaded | integration_discovery |  | nein | ja | 0 |
| `tplink` | Server | loaded | integration_discovery |  | nein | ja | 0 |
| `tplink` | Trockner | loaded | integration_discovery |  | nein | ja | 0 |
| `tplink` | Waschmaschine Keller | loaded | integration_discovery |  | nein | ja | 0 |
| `tplink` | Waschmaschine Bad | loaded | integration_discovery |  | nein | ja | 0 |
| `tuya` | tuya | not_loaded | ignore |  | nein | nein | 0 |
| `upnp` | InternetGatewayDeviceV2 - rainbowBridge | loaded | ssdp |  | ja | nein | 0 |
| `upnp` | rainbowBridge | not_loaded | ignore |  | nein | nein | 0 |
| `vicare` | ViCare | loaded | user |  | nein | ja | 0 |
| `waze_travel_time` | 14-1 ins Feuerwehrhaus | loaded | user |  | ja | ja | 0 |
| `waze_travel_time` | 46-1 ins Feuerwehrhaus | loaded | user |  | ja | ja | 0 |
| `waze_travel_time` | Manuel ins Feuerwehrhaus | loaded | user |  | ja | ja | 0 |
| `waze_travel_time` | Manuel nach Hause | loaded | user |  | ja | ja | 0 |
| `wiz` | Idas Zimmer Lampe 1 | loaded | integration_discovery |  | nein | ja | 0 |
| `wiz` | Idas Zimmer Lampe 2 | loaded | dhcp |  | nein | ja | 0 |
| `wiz` | Idas Zimmer Lampe 3 | loaded | dhcp |  | nein | ja | 0 |
| `wiz` | Idas Zimmer Lampe 4 | loaded | integration_discovery |  | nein | ja | 0 |
| `wiz` | Gang Lampe 2 | loaded | dhcp |  | nein | ja | 0 |
| `wiz` | Arbeitszimmer Lampe | loaded | integration_discovery |  | nein | ja | 0 |
| `wiz` | Gang Lampe 1 | loaded | dhcp |  | nein | ja | 0 |
| `wiz` | Schlafzimmer Nachttischlampe Manuela | loaded | dhcp |  | nein | ja | 0 |
| `wiz` | Schlafzimmer Nachttischlampe Manuel | loaded | integration_discovery |  | nein | ja | 0 |
| `wyoming` | faster-whisper | loaded | user |  | nein | ja | 0 |
| `xsense` | XSense Account homeautomation@triantium.de | loaded | user |  | ja | ja | 0 |

## Automationen

Gesamt: 37 (29 an, 7 aus, 1 nicht verfügbar, Stand nach dieser Änderung).

**Kurz erklärt:** Eine Automation ist eine automatische Regel nach dem Muster: „Wenn etwas passiert, dann macht Home Assistant etwas.“
**Status:** „An“ = Regel ist aktiv. „Aus“ = Regel ist vorhanden, läuft aber gerade nicht automatisch. „Nicht verfügbar“ = Home Assistant kann die Regel aktuell nicht ausführen (z. B. fehlendes Gerät/Entität).

### Home-Button (schnelle Szenen per Taste)

Diese Automationen reagieren auf einen MQTT-Home-Button (`Home Buttons 8B9583`). Je nach Taste/Druckart wird eine passende Szene geschaltet.

| Automation | Entity-ID | Status | Was sie macht (einfach erklärt) |
|---|---|---|---|
| Home Button Nachtlicht ein | `automation.adends` | an | Taste 2: Schaltet die Szene „Ruhe“ ein (sanftes Nachtlicht), mit 30 Sekunden Übergang. |
| Standard Szene | `automation.standard_szene` | an | Taste 1: Schaltet die normale Alltagsbeleuchtung („Standard“-Szene). |
| Arbeitsstart | `automation.arbeitsstart` | an | Taste 6: Schaltet die Szene „Arbeitsstart“ für den Arbeitsplatz. |
| Button Off | `automation.button_off` | an | Taste 3 oder Doppelklick auf Taste 1 oder 2: Schaltet die Szene „Off“ (Lichter aus). |
| Home Button Küche Licht an | `automation.kuche_home_butten_button_kuche_einfach` | an | Taste 4: Schaltet das normale Küchenlicht ein. |
| Home Button Küche Aus | `automation.home_button_kuche_aus` | an | Taste 4 doppelt: Schaltet das Küchenlicht aus. |
| Home Button Küche Nachtlicht | `automation.home_button_kuche_nachtlicht` | an | Taste 4 dreifach: Schaltet ein gedimmtes Küchen-Nachtlicht ein. |
| Home Button Gang Licht an | `automation.home_button_gang_licht_an` | an | Taste 5: Schaltet das normale Ganglicht ein. |
| Home Button Gang Licht aus | `automation.home_button_gang_licht_aus` | an | Taste 5 doppelt: Schaltet das Ganglicht aus. |
| Home Button Gang Nachtlicht | `automation.home_button_gang_nachtlicht` | an | Taste 5 dreifach: Schaltet das Gang-Nachtlicht ein. |

### Licht & Bewegung im Gang

| Automation | Entity-ID | Status | Was sie macht (einfach erklärt) |
|---|---|---|---|
| Gang besetzt | `automation.gang_besetzt` | an | Wenn im Gang Bewegung erkannt wird: nachts (21:30–06:30) geht das Nachtlicht an, sonst das normale Ganglicht. |
| Gang unbesetzt | `automation.gang_unbesetzt` | an | Wenn im Gang keine Bewegung mehr erkannt wird, wird das Ganglicht ausgeschaltet. |

### Büro: Heizung und Licht

| Automation | Entity-ID | Status | Was sie macht (einfach erklärt) |
|---|---|---|---|
| Im Büro | `automation.im_buro` | an | Wenn im Büro 10 Minuten Bewegung erkannt wird, stellt Home Assistant die Arbeitszimmer-Heizung auf 20 °C. |
| Büro verlassen | `automation.buro_verlassen` | an | Wenn im Büro 45 Minuten keine Bewegung mehr erkannt wird, wird die Heizung auf 8 °C runtergestellt und die Arbeitszimmer-Lampe ausgeschaltet. |

### Fenster-Erinnerungen

| Automation | Entity-ID | Status | Was sie macht (einfach erklärt) |
|---|---|---|---|
| Bad Offen | `automation.bad_offen` | an | Wenn das Badfenster 30 Minuten offen ist, sagt der Sprachassistent alle 5 Minuten: „Bad Fenster ist offen“ – solange, bis das Fenster wieder zu ist. |
| Schlafzimmer offen | `automation.schlafzimmer_offen` | an | Wenn das Schlafzimmerfenster 30 Minuten offen ist, sagt der Sprachassistent alle 5 Minuten: „Schlafzimmer Fenster ist offen“ – solange, bis es wieder zu ist. |

### Deko-Lichter nach Zeit und Sonne

| Automation | Entity-ID | Status | Was sie macht (einfach erklärt) |
|---|---|---|---|
| Dekolichter um 4:45 ein | `automation.dekolichter_um_4_45_ein` | an | Schaltet täglich um 04:45 Uhr das Deko-Licht und die Wohnzimmer-Deko-Steckdose ein. |
| Dekolichter um 23:30 aus  | `automation.dekolichter_um_23_30_aus` | an | Schaltet täglich um 23:30 Uhr das Deko-Licht und die Wohnzimmer-Deko-Steckdose aus. |
| Sonnenuntergang | `automation.sonnenuntergang` | an | Bei Sonnenuntergang schaltet Home Assistant das Außen-/Deko-Licht (`light.h6810`) und die Wohnzimmer-Deko ein. |
| Sonnenaufgang | `automation.sonnenaufgang` | an | 10 Minuten nach Sonnenaufgang werden Deko-Licht und Wohnzimmer-Deko wieder ausgeschaltet. |

### Anwesenheit und Sprachansagen

| Automation | Entity-ID | Status | Was sie macht (einfach erklärt) |
|---|---|---|---|
| Manuela kommt nach Hause | `automation.homekomming` | aus | Wenn Manuelas Handy 30 Sekunden als „zu Hause“ erkannt wird, sagt der Sprachassistent: „Manuela ist zuhause“. |
| Lena kommt nach Hause | `automation.lena_kommt_nach_hause` | aus | Wenn Lenas Handy 30 Sekunden als „zu Hause“ erkannt wird, sagt der Sprachassistent: „Lena ist zuhause“. |
| Manuel ist zuhause | `automation.manuel_ist_zuhause` | aus | Wenn Manuel die Home-Zone betritt, sagt der Sprachassistent: „Manuel ist zuhause“. |

### Arbeitsstatus-Anzeige (Status-Licht)

Diese Regeln zeigen Manus Arbeitsstatus über farbige Status-Lichter an. Auslöser ist die Auswahl `input_select.work_status`.

| Automation | Entity-ID | Status | Was sie macht (einfach erklärt) |
|---|---|---|---|
| Manu Frei | `automation.manu_frei` | an | Status „Frei“: Status-Lichter leuchten gedimmt grün. |
| Manu Beschäftigt | `automation.manu_beschaftigt` | an | Status „Beschäftigt“: Status-Lichter leuchten gedimmt rot. |
| Manu Bitte nicht stören | `automation.manu_bitte_nicht_storen` | an | Status „DND“ (nicht stören): Status-Lichter leuchten gedimmt gelb. |
| Manu On Call | `automation.manu_on_call` | an | Status „On Call“ (im Anruf/Bereitschaft): Status-Lichter leuchten gedimmt lila. |
| Manu Pause | `automation.manu_pause` | an | Status „Pause“: Status-Lichter leuchten gedimmt blau. |
| Manu Off Work | `automation.manu_off_work` | an | Status „Off Work“ (Feierabend): Status-Lichter werden ausgeschaltet. |

### Alarm und Sicherheit

| Automation | Entity-ID | Status | Was sie macht (einfach erklärt) |
|---|---|---|---|
| Divera alarm Light On | `automation.divera_alarm_light_on` | aus | Bei Feuerwehr-Alarm (Divera): speichert erst den aktuellen Lichtzustand, schaltet dann Alarm-Lichter auf 100 % hell, sagt den Alarmtext über den Sprachassistenten an, wartet 3 Minuten und stellt danach den vorherigen Lichtzustand langsam wieder her. |
| Rauchmelder | `automation.rauchmelder` | nicht verfügbar | Wenn ein Rauchmelder auslöst: schaltet Alarm-Lichter hell weiß und aktiviert zusätzlich Gang-, Küchen- und Standard-Szene zur Orientierung. Aktuell nicht verfügbar (Gerät/Entität fehlt oder ist nicht bereit). |

### Haushalt und 3D-Drucker

Für Trockner und beide Waschmaschinen gibt es jetzt einfache Status-Anzeigen:
- `binary_sensor.trockner_lauft` („Trockner läuft“)
- `binary_sensor.waschmaschine_keller_lauft` („Waschmaschine Keller läuft“)
- `binary_sensor.waschmaschine_bad_lauft` („Waschmaschine Bad läuft“)

Die Automationen schalten diese Status automatisch auf „läuft/nicht laufend“ (über interne Helfer).

| Automation | Entity-ID | Status | Was sie macht (einfach erklärt) |
|---|---|---|---|
| Trockner arbeitet | `automation.trockner_arbeitet` | an | Erkennt anhand des Stromverbrauchs des Trockners, wann ein Programm startet/fertig ist (Blueprint). Setzt zusätzlich `binary_sensor.trockner_lauft` auf „läuft“ bzw. „nicht laufend“. Telegram-Benachrichtigungen sind weiterhin deaktiviert. |
| Waschmaschine Keller arbeitet | `automation.waschmaschine_arbeitet` | an | Erkennt anhand des Stromverbrauchs der Keller-Waschmaschine Start und Ende (Blueprint). Setzt zusätzlich `binary_sensor.waschmaschine_keller_lauft` auf „läuft“ bzw. „nicht laufend“. Telegram ist deaktiviert, persistente Benachrichtigung bleibt aktiv. |
| Waschmaschine Bad arbeitet | `automation.waschmaschine_bad_arbeitet` | an | Überwacht den Stromverbrauch der Bad-Waschmaschine: bei >30 W für 2 Minuten gilt sie als „läuft“, bei <10 W für 5 Minuten als „nicht laufend“. Setzt `binary_sensor.waschmaschine_bad_lauft`. |
| Maschinen fertig | `automation.maschinen_fertig` | an | Wenn Trockner, Waschmaschine Keller oder Waschmaschine Bad von „läuft“ auf „nicht laufend“ wechselt, sendet Home Assistant eine Telegram-Nachricht und erstellt zusätzlich eine dauerhafte Benachrichtigung in Home Assistant. |
| Octoprint ist fertig | `automation.octoprint_ist_fertig` | aus | Wenn der 3D-Druck aufhört zu drucken, sagt der Sprachassistent, dass der Drucker abgeräumt werden möchte. |
| Octoprint läuft länger nicht mehr | `automation.octoprint_lauft_langer_nicht_mehr` | aus | Wenn der 3D-Drucker seit 1 Stunde nicht mehr druckt: Sprachansage zum Abräumen und zusätzlich wird der Heizmodus des Drucker-Geräts ausgeschaltet. |

## Hinweise

- Diese Datei ist eine Inventar-Momentaufnahme aus der laufenden HA-Instanz; der maßgebliche Live-Zustand steht in Home Assistant.
- Integrations-Optionen/Secrets werden hier nicht wiedergegeben.
- Die vollständige Entitätenliste (alle Domains/Entitäten inkl. Area/Status) steht in [Home-Assistant-Entitaeten.md](./Home-Assistant-Entitaeten.md).
