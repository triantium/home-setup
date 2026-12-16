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
| `tplink` | 74DD C200 (192.168.19.65) | not_loaded | ignore |  | nein | nein | 0 |
| `tplink` | Gefriertruhe P115 | loaded | integration_discovery |  | nein | ja | 0 |
| `tplink` | Raumluftentfeuchter P115 | loaded | user |  | nein | ja | 0 |
| `tplink` | SB-Desk-01 P115 | loaded | integration_discovery |  | nein | ja | 0 |
| `tplink` | SP-Desk-00 P115 | loaded | integration_discovery |  | nein | ja | 0 |
| `tplink` | SP-Prusa P115 | loaded | integration_discovery |  | nein | ja | 0 |
| `tplink` | TP-Server P115 | loaded | integration_discovery |  | nein | ja | 0 |
| `tplink` | TP-Trockner P115 | loaded | integration_discovery |  | nein | ja | 0 |
| `tplink` | TP-Waschmaschine P115 | loaded | integration_discovery |  | nein | ja | 0 |
| `tplink` | TP-Waschmaschine-OG P115 | loaded | integration_discovery |  | nein | ja | 0 |
| `tuya` | tuya | not_loaded | ignore |  | nein | nein | 0 |
| `upnp` | InternetGatewayDeviceV2 - rainbowBridge | loaded | ssdp |  | ja | nein | 0 |
| `upnp` | rainbowBridge | not_loaded | ignore |  | nein | nein | 0 |
| `vicare` | ViCare | loaded | user |  | nein | ja | 0 |
| `waze_travel_time` | 14-1 ins Feuerwehrhaus | loaded | user |  | ja | ja | 0 |
| `waze_travel_time` | 46-1 ins Feuerwehrhaus | loaded | user |  | ja | ja | 0 |
| `waze_travel_time` | Manuel ins Feuerwehrhaus | loaded | user |  | ja | ja | 0 |
| `waze_travel_time` | Manuel nach Hause | loaded | user |  | ja | ja | 0 |
| `wiz` | WiZ RGBW Tunable 228064 | loaded | integration_discovery |  | nein | ja | 0 |
| `wiz` | WiZ RGBW Tunable 22832C | loaded | dhcp |  | nein | ja | 0 |
| `wiz` | WiZ RGBW Tunable 22FFEC | loaded | dhcp |  | nein | ja | 0 |
| `wiz` | WiZ RGBW Tunable 23011C | loaded | integration_discovery |  | nein | ja | 0 |
| `wiz` | WiZ RGBW Tunable EF0594 | loaded | dhcp |  | nein | ja | 0 |
| `wiz` | WiZ RGBW Tunable EF0718 | loaded | integration_discovery |  | nein | ja | 0 |
| `wiz` | WiZ RGBW Tunable EF30C2 | loaded | dhcp |  | nein | ja | 0 |
| `wiz` | WiZ RGBWW Tunable C481C6 | loaded | dhcp |  | nein | ja | 0 |
| `wiz` | WiZ RGBWW Tunable D1A407 | loaded | integration_discovery |  | nein | ja | 0 |
| `wyoming` | faster-whisper | loaded | user |  | nein | ja | 0 |
| `xsense` | XSense Account homeautomation@triantium.de | loaded | user |  | ja | ja | 0 |

## Automationen

Gesamt: 36 (27 an, 8 aus, 1 nicht verfügbar).

| Automation | Entity-ID | Status | Modus | Trigger | Aktionen (Auszug) | Beschreibung |
|---|---|---|---|---|---|---|
| Home Button Nachtlicht ein | `automation.adends` | on | single | mqtt | scene.turn_on |  |
| Arbeitsstart | `automation.arbeitsstart` | on | single | mqtt | scene.turn_on |  |
| Bad Offen | `automation.bad_offen` | on | single | state | repeat |  |
| Büro verlassen | `automation.buro_verlassen` | on | single | motion.cleared | climate.set_temperature, light.turn_off |  |
| Button Off | `automation.button_off` | on | single | mqtt, mqtt, mqtt | scene.turn_on |  |
| Dekolichter um 23:30 aus  | `automation.dekolichter_um_23_30_aus` | on | single | time | type |  |
| Dekolichter um 4:45 ein | `automation.dekolichter_um_4_45_ein` | on | single | time | type |  |
| Divera alarm Light On | `automation.divera_alarm_light_on` | off | single |  |  |  |
| Gang besetzt | `automation.gang_besetzt` | on | single | device | choose |  |
| Gang unbesetzt | `automation.gang_unbesetzt` | on | single | device | scene.turn_on |  |
| Home Button Gang Licht an | `automation.home_button_gang_licht_an` | on | single | mqtt | scene.turn_on |  |
| Home Button Gang Licht aus | `automation.home_button_gang_licht_aus` | on | single | mqtt | scene.turn_on |  |
| Home Button Gang Nachtlicht | `automation.home_button_gang_nachtlicht` | on | single | mqtt | scene.turn_on |  |
| Home Button Küche Aus | `automation.home_button_kuche_aus` | on | single | mqtt | scene.turn_on |  |
| Home Button Küche Nachtlicht | `automation.home_button_kuche_nachtlicht` | on | single | mqtt | scene.turn_on |  |
| Manuela kommt nach Hause | `automation.homekomming` | off | single | state | assist_satellite.announce |  |
| Im Büro | `automation.im_buro` | on | single | motion.detected | climate.set_temperature |  |
| Home Button Küche Licht an | `automation.kuche_home_butten_button_kuche_einfach` | on | single | mqtt | scene.turn_on |  |
| Lena kommt nach Hause | `automation.lena_kommt_nach_hause` | off | single | state | assist_satellite.announce |  |
| Manu Beschäftigt | `automation.manu_beschaftigt` | on | single | state | light.turn_on |  |
| Manu Bitte nicht stören | `automation.manu_bitte_nicht_storen` | on | single | state | light.turn_on |  |
| Manu Frei | `automation.manu_frei` | on | single | state | light.turn_on |  |
| Manu Off Work | `automation.manu_off_work` | on | single | state | light.turn_off |  |
| Manu On Call | `automation.manu_on_call` | on | single | state | light.turn_on |  |
| Manu Pause | `automation.manu_pause` | on | single | state | light.turn_on |  |
| Manuel ist zuhause | `automation.manuel_ist_zuhause` | off | single | zone | assist_satellite.announce |  |
| Octoprint ist fertig | `automation.octoprint_ist_fertig` | off | single | state | assist_satellite.announce |  |
| Octoprint läuft länger nicht mehr | `automation.octoprint_lauft_langer_nicht_mehr` | off | single | state | assist_satellite.announce, device_id |  |
| Rauchmelder | `automation.rauchmelder` | on | single | device, device, device, device | light.turn_on, scene.turn_on, scene.turn_on, scene.turn_on |  |
| Schlafzimmer offen | `automation.schlafzimmer_offen` | on | single | device | repeat |  |
| Sonnenaufgang | `automation.sonnenaufgang` | on | single | sun | type |  |
| Sonnenuntergang | `automation.sonnenuntergang` | on | single | sun | light.turn_on |  |
| Standard Szene | `automation.standard_szene` | on | single | mqtt | scene.turn_on |  |
| Trockner arbeitet | `automation.trockner_arbeitet` | off | single |  |  |  |
| Waschmaschine arbeitet | `automation.waschmaschine_arbeitet` | off | single |  |  |  |
| Waschmaschinen und Trockner Update | `automation.waschmaschinen_und_trockner_update` | unavailable | single | device, device, device | notify.send_message |  |

## Hinweise

- Diese Datei ist eine Inventar-Momentaufnahme aus der laufenden HA-Instanz; der maßgebliche Live-Zustand steht in Home Assistant.
- Integrations-Optionen/Secrets werden hier nicht wiedergegeben.
- Die vollständige Entitätenliste (alle Domains/Entitäten inkl. Area/Status) steht in [Home-Assistant-Entitaeten.md](./Home-Assistant-Entitaeten.md).
