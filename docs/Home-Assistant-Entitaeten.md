# Home Assistant Entitäten

Vollständige Entitätenliste der laufenden Home-Assistant-Instanz (Momentaufnahme, kein Secret-Inhalt).

- Stand: 2026-12-16
- Instanz: Home (`http://127.0.0.1:8123`, HA `2026.12.2`, `Europe/Berlin`)
- Entitäten gesamt: 1153
- Domains: 35

> Integrationen/Automationen/Bereiche: [Home-Assistant-Inventar.md](./Home-Assistant-Inventar.md)
> Floorplan-Dashboard: [Home-Assistant-Floorplan.md](./Home-Assistant-Floorplan.md)

## Namensbereinigung 2026-12-16

| Kategorie | Vorher (Beispiel) | Jetzt (Beispiel) |
|---|---|---|
| MAC-/Modellnamen | `light.wiz_rgbw_tunable_22832c`, `device_tracker.p115_4` | `light.idas_zimmer_lampe_2`, `device_tracker.waschmaschine_bad_netzwerk` |
| Generische Lichtnamen | `light.deckenleuchte`, `light.klo`, `light.lena` | `light.bad_deckenleuchte`, `light.toilette_deckenleuchte`, `light.lenas_zimmer_deckenleuchte` |
| FRITZ!DECT-Tastensperren | vertauschte Anzeigenamen (`am Gerät` zeigte `über UI`) | raumbezogene, korrekt zugeordnete Anzeigenamen |
| Doppelte Geräte | `device_tracker.c200`, `device_tracker.wiz_ef0718` | `device_tracker.tapo_c200_netzwerk`, `device_tracker.arbeitszimmer_lampe_netzwerk` |

Aktualisierte Verbraucher: `automation.divera_alarm_light_on`, `automation.buro_verlassen`,
`scene.arbeitsstart`, `scene.gang_licht_aus`, `scene.gang_nacht`, `scene.gang_standard`,
die Light-Gruppen `Bedroom Lights` / `Hallway Lights` sowie das Dashboard `floorplan-og`.
Die Integrationstitel der betroffenen WiZ-/TP-Link-Geräte wurden ebenfalls bereinigt.

## Übersicht nach Domain

| Domain | Anzahl |
|---|---:|
| `alarm_control_panel` | 1 |
| `assist_satellite` | 1 |
| `automation` | 36 |
| `binary_sensor` | 156 |
| `button` | 46 |
| `calendar` | 4 |
| `camera` | 2 |
| `climate` | 11 |
| `conversation` | 1 |
| `cover` | 6 |
| `device_tracker` | 80 |
| `event` | 3 |
| `image` | 9 |
| `input_select` | 1 |
| `light` | 21 |
| `media_player` | 4 |
| `notify` | 6 |
| `number` | 76 |
| `person` | 3 |
| `remote` | 1 |
| `scene` | 11 |
| `select` | 29 |
| `sensor` | 456 |
| `siren` | 1 |
| `stt` | 2 |
| `sun` | 1 |
| `switch` | 157 |
| `text` | 7 |
| `timer_list` | 1 |
| `todo` | 1 |
| `tts` | 1 |
| `update` | 13 |
| `water_heater` | 2 |
| `weather` | 1 |
| `zone` | 2 |

## alarm_control_panel (1)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `alarm_control_panel.gang_basisstation_alarm` | Basisstation Alarm | unavailable | Gang |

## assist_satellite (1)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `assist_satellite.home_assistant_voice_0992e1_assist_satellit` | Home Assistant Voice 0992e1 Assist-Satellit | idle | Gang |

## automation (36)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `automation.adends` | Home Button Nachtlicht ein | on |  |
| `automation.arbeitsstart` | Arbeitsstart | on |  |
| `automation.bad_offen` | Bad Offen | on |  |
| `automation.buro_verlassen` | Büro verlassen | on |  |
| `automation.button_off` | Button Off | on |  |
| `automation.dekolichter_um_23_30_aus` | Dekolichter um 23:30 aus  | on |  |
| `automation.dekolichter_um_4_45_ein` | Dekolichter um 4:45 ein | on |  |
| `automation.divera_alarm_light_on` | Divera alarm Light On | off |  |
| `automation.gang_besetzt` | Gang besetzt | on |  |
| `automation.gang_unbesetzt` | Gang unbesetzt | on |  |
| `automation.home_button_gang_licht_an` | Home Button Gang Licht an | on | Gang |
| `automation.home_button_gang_licht_aus` | Home Button Gang Licht aus | on | Gang |
| `automation.home_button_gang_nachtlicht` | Home Button Gang Nachtlicht | on | Gang |
| `automation.home_button_kuche_aus` | Home Button Küche Aus | on | Küche |
| `automation.home_button_kuche_nachtlicht` | Home Button Küche Nachtlicht | on | Küche |
| `automation.homekomming` | Manuela kommt nach Hause | off |  |
| `automation.im_buro` | Im Büro | on |  |
| `automation.kuche_home_butten_button_kuche_einfach` | Home Button Küche Licht an | on | Küche |
| `automation.lena_kommt_nach_hause` | Lena kommt nach Hause | off |  |
| `automation.manu_beschaftigt` | Manu Beschäftigt | on |  |
| `automation.manu_bitte_nicht_storen` | Manu Bitte nicht stören | on |  |
| `automation.manu_frei` | Manu Frei | on |  |
| `automation.manu_off_work` | Manu Off Work | on |  |
| `automation.manu_on_call` | Manu On Call | on |  |
| `automation.manu_pause` | Manu Pause | on |  |
| `automation.manuel_ist_zuhause` | Manuel ist zuhause | off |  |
| `automation.octoprint_ist_fertig` | Octoprint ist fertig | off |  |
| `automation.octoprint_lauft_langer_nicht_mehr` | Octoprint läuft länger nicht mehr | off |  |
| `automation.rauchmelder` | Rauchmelder | on |  |
| `automation.schlafzimmer_offen` | Schlafzimmer offen | on |  |
| `automation.sonnenaufgang` | Sonnenaufgang | on |  |
| `automation.sonnenuntergang` | Sonnenuntergang | on |  |
| `automation.standard_szene` | Standard Szene | on |  |
| `automation.trockner_arbeitet` | Trockner arbeitet | off |  |
| `automation.waschmaschine_arbeitet` | Waschmaschine arbeitet | off |  |
| `automation.waschmaschinen_und_trockner_update` | Waschmaschinen und Trockner Update | unavailable |  |

## binary_sensor (156)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `binary_sensor.agip_eni_munchner_strasse_28_status` | AGIP ENI Münchner Strasse 28 Status | on | Car |
| `binary_sensor.anwesenheitssensor_buro_bewegung` | Anwesenheitssensor Bewegung | on | Büro |
| `binary_sensor.anwesenheitssensor_d2_bewegung` | Anwesenheitsensor Bewegung | on | Gang |
| `binary_sensor.arbeitszimmer_offenes_fenster_erkannt` | Heizkörper Offenes Fenster erkannt | off | Büro |
| `binary_sensor.arbeitszimmer_sommermodus` | Heizkörper Sommermodus | off | Büro |
| `binary_sensor.arbeitszimmer_tastensperre_am_gerat` | Heizkörper Arbeitszimmer Tastensperre am Gerät | on | Büro |
| `binary_sensor.arbeitszimmer_tastensperre_uber_ui` | Heizkörper Arbeitszimmer Tastensperre über UI | on | Büro |
| `binary_sensor.arbeitszimmer_urlaubsmodus` | Heizkörper Urlaubsmodus | off | Büro |
| `binary_sensor.avia_neuburger_strasse_9_status` | AVIA XPress Neuburger Straße 9 Status | on | Car |
| `binary_sensor.backofen_fernstart` | Backofen Fernstart | on | Küche |
| `binary_sensor.backofen_fernsteuerung` | Backofen Fernsteuerung | on | Küche |
| `binary_sensor.backofen_innenbeleuchtung_aktiv` | Backofen Innenbeleuchtung aktiv | off | Küche |
| `binary_sensor.backofen_konnektivitat` | Backofen Konnektivität | on | Küche |
| `binary_sensor.backofen_lokale_steuerung` | Backofen Lokale Steuerung | off | Küche |
| `binary_sensor.bad_fenstersensor_alarm` | Fenster Alarm | off | Bad |
| `binary_sensor.bad_offenes_fenster_erkannt` | Heizkörper Offenes Fenster erkannt | off | Bad |
| `binary_sensor.bad_sommermodus` | Heizkörper Sommermodus | off | Bad |
| `binary_sensor.bad_tastensperre_am_gerat` | Heizkörper Bad Tastensperre am Gerät | on | Bad |
| `binary_sensor.bad_tastensperre_uber_ui` | Heizkörper Bad Tastensperre über UI | on | Bad |
| `binary_sensor.bad_urlaubsmodus` | Heizkörper Urlaubsmodus | off | Bad |
| `binary_sensor.bad_waschmaschine_cloud_verbindung` | Waschmaschine Cloud-Verbindung | on | Bad |
| `binary_sensor.bad_waschmaschine_uberladen` | Waschmaschine Überladen | off | Bad |
| `binary_sensor.basisstation_connected` | Basisstation Verbunden | on | Gang |
| `binary_sensor.baywa_am_bahndamm_1_status` | BayWa Am Bahndamm 1 Status | on | Car |
| `binary_sensor.baywa_bahnhofstr_38_status` | BayWa Bahnhofstr. 38 Status | on | Car |
| `binary_sensor.baywa_neuburger_str_15_status` | BayWa Neuburger Str. 15 Status | on | Car |
| `binary_sensor.buro_steckdose_schreibtisch_1_cloud_verbindung` | Steckdose Schreibtisch 1 Cloud-Verbindung | on | Büro |
| `binary_sensor.buro_steckdose_schreibtisch_1_uberladen` | Steckdose Schreibtisch 1 Überladen | off | Büro |
| `binary_sensor.buro_steckdose_schreibtisch_2_cloud_verbindung` | Steckdose Schreibtisch 2 Cloud-Verbindung | on | Büro |
| `binary_sensor.buro_steckdose_schreibtisch_2_uberladen` | Steckdose Schreibtisch 2 Überladen | off | Büro |
| `binary_sensor.e3_vitodens_300_0419_brenner` | E3 Vitodens 300 0419 Brenner | on | Heizungsraum |
| `binary_sensor.e3_vitodens_300_0419_einmalige_ladung` | E3 Vitodens 300 0419 Einmalige Ladung | off | Heizungsraum |
| `binary_sensor.e3_vitodens_300_0419_frostschutz` | E3 Vitodens 300 0419 Frostschutz | off | Heizungsraum |
| `binary_sensor.e3_vitodens_300_0419_frostschutz_2` | E3 Vitodens 300 0419 Frostschutz | off | Heizungsraum |
| `binary_sensor.e3_vitodens_300_0419_interne_pumpe` | E3 Vitodens 300 0419 Interne Pumpe | on | Heizungsraum |
| `binary_sensor.e3_vitodens_300_0419_urlaub` | E3 Vitodens 300 0419 Urlaub | off | Heizungsraum |
| `binary_sensor.e3_vitodens_300_0419_urlaub_zuhause` | E3 Vitodens 300 0419 Urlaub zuhause | off | Heizungsraum |
| `binary_sensor.e3_vitodens_300_0419_warmwasser_zirkulationspumpe` | E3 Vitodens 300 0419 WW-Zirkulationspumpe | off | Heizungsraum |
| `binary_sensor.e3_vitodens_300_0419_warmwasserpumpe` | E3 Vitodens 300 0419 WW-Pumpe | off | Heizungsraum |
| `binary_sensor.e3_vitodens_300_0419_zirkulationspumpe` | E3 Vitodens 300 0419 Heizkreisumwälzpumpe | on | Heizungsraum |
| `binary_sensor.e3_vitodens_300_0419_zirkulationspumpe_2` | E3 Vitodens 300 0419 Heizkreisumwälzpumpe | on | Heizungsraum |
| `binary_sensor.e940_2797_00_music_active` | E940-2797-00 Music active | off |  |
| `binary_sensor.ffw_bertoldsheim_aktiver_alarm` | FFW Bertoldsheim Aktiver Alarm | off |  |
| `binary_sensor.freie_ortlfinger_str_1a_status` | Freie Ortlfinger Str.  1a Status | on | Car |
| `binary_sensor.freie_tankstelle_bottcher_neuburger_str_22_status` | Freie Tankstelle Böttcher Neuburger Str.  22 Status | on | Car |
| `binary_sensor.fritz_dect_302_10_tastensperre_am_gerat` | Heizkörper Idas Zimmer Tastensperre am Gerät | on | Idas Zimmer |
| `binary_sensor.fritz_dect_302_10_tastensperre_uber_ui` | Heizkörper Idas Zimmer Tastensperre über UI | on | Idas Zimmer |
| `binary_sensor.fritz_dect_302_7_tastensperre_am_gerat` | Heizkörper rechts Schlafzimmer Tastensperre am Gerät | on | Schlafzimmer |
| `binary_sensor.fritz_dect_302_7_tastensperre_uber_ui` | Heizkörper rechts Schlafzimmer Tastensperre über UI | on | Schlafzimmer |
| `binary_sensor.fritz_dect_302_8_tastensperre_am_gerat` | Heizkörper links Schlafzimmer Tastensperre am Gerät | on | Schlafzimmer |
| `binary_sensor.fritz_dect_302_8_tastensperre_uber_ui` | Heizkörper links Schlafzimmer Tastensperre über UI | on | Schlafzimmer |
| `binary_sensor.fritz_dect_302_9_tastensperre_am_gerat` | Heizkörper Lenas Zimmer Tastensperre am Gerät | on | Lenas Zimmer |
| `binary_sensor.fritz_dect_302_9_tastensperre_uber_ui` | Heizkörper Lenas Zimmer Tastensperre über UI | on | Lenas Zimmer |
| `binary_sensor.fritz_dect_350_13_alarm` | Fenster Alarm | off | Schlafzimmer |
| `binary_sensor.fritz_dect_350_14_alarm` | Fenster Alarm | off | Lenas Zimmer |
| `binary_sensor.gang_basisstation_alarm_drill_active` | Basisstation Alarmübung aktiv | off | Gang |
| `binary_sensor.gang_basisstation_alarm_status` | Basisstation Alarmstatus | off | Gang |
| `binary_sensor.gang_rm_1_og_gang_is_life_end` | Rauchmelder Ende der Lebensdauer | off | Gang |
| `binary_sensor.gang_rm_eg_gang_is_life_end` | Rauchmelder Erdgeschoß Ende der Lebensdauer | off |  |
| `binary_sensor.gang_server_cloud_verbindung` | Server Cloud-Verbindung | on | Gang |
| `binary_sensor.gang_server_uberladen` | Server Überladen | off | Gang |
| `binary_sensor.geschirrspuler_fernstart` | Geschirrspüler Fernstart | off | Küche |
| `binary_sensor.geschirrspuler_fernsteuerung` | Geschirrspüler Fernsteuerung | on | Küche |
| `binary_sensor.geschirrspuler_innenbeleuchtung_aktiv` | Geschirrspüler Innenbeleuchtung aktiv | on | Küche |
| `binary_sensor.geschirrspuler_konnektivitat` | Geschirrspüler Konnektivität | on | Küche |
| `binary_sensor.hub_3_cd_bewegung` | Hub 3 CD Bewegung | off | Büro |
| `binary_sensor.kamera_stall_kalbebucht_motionalarm` | kamera-stall-kalbebucht Motion Alarm | unknown | Stall |
| `binary_sensor.kamera_stall_kalbebucht_online` | kamera-stall-kalbebucht Online | on | Stall |
| `binary_sensor.kinderzimmer_offenes_fenster_erkannt` | Heizkörper Offenes Fenster erkannt | off | Idas Zimmer |
| `binary_sensor.kinderzimmer_sommermodus` | Heizkörper Sommermodus | off | Idas Zimmer |
| `binary_sensor.kinderzimmer_urlaubsmodus` | Heizkörper Urlaubsmodus | off | Idas Zimmer |
| `binary_sensor.lc_global_scene_change` | LC | off | Stall |
| `binary_sensor.lc_motion_alarm` | LC | off | Stall |
| `binary_sensor.lenas_zimmer_offenes_fenster_erkannt` | Heizkörper Offenes Fenster erkannt | off | Lenas Zimmer |
| `binary_sensor.lenas_zimmer_sommermodus` | Heizkörper Sommermodus | off | Lenas Zimmer |
| `binary_sensor.lenas_zimmer_urlaubsmodus` | Heizkörper Urlaubsmodus | off | Lenas Zimmer |
| `binary_sensor.nothing_high_accuracy_mode` | nothing High accuracy mode | unknown |  |
| `binary_sensor.rainbowbridge_verbinden` | rainbowBridge Verbindung | on |  |
| `binary_sensor.rainbowbridge_verbindung` | rainbowBridge Verbindung | on |  |
| `binary_sensor.rainbowbridge_wan_status_2` | rainbowBridge WAN-Status | on |  |
| `binary_sensor.remote_ui` | Remote UI | unavailable |  |
| `binary_sensor.rm_1_og_gang_alarm_status` | Rauchmelder Alarmstatus | off | Gang |
| `binary_sensor.rm_1_og_gang_mute_status` | Rauchmelder Gerät stummgeschaltet | off | Gang |
| `binary_sensor.rm_eg_gang_alarm_status` | Rauchmelder Erdgeschoß Alarmstatus | off |  |
| `binary_sensor.rm_eg_gang_mute_status` | Rauchmelder Erdgeschoß Gerät stummgeschaltet | off |  |
| `binary_sensor.rm_keller_alarm_status` | Rauchmelder Alarmstatus | off | Heizungsraum |
| `binary_sensor.rm_keller_is_life_end` | Rauchmelder Ende der Lebensdauer | off | Heizungsraum |
| `binary_sensor.rm_keller_mute_status` | Rauchmelder Gerät stummgeschaltet | off | Heizungsraum |
| `binary_sensor.rm_treppenhaus_alarm_status` | Rauchmelder Alarmstatus | off | Dachgeschoss |
| `binary_sensor.rm_treppenhaus_mute_status` | Rauchmelder Gerät stummgeschaltet | off | Dachgeschoss |
| `binary_sensor.schlachtraum_3d_drucker_cloud_verbindung` | 3D-Drucker Cloud-Verbindung | on | Schlachtraum |
| `binary_sensor.schlachtraum_3d_drucker_uberladen` | 3D-Drucker Überladen | off | Schlachtraum |
| `binary_sensor.schlachtraum_offenes_fenster_erkannt` | Heizkörper Offenes Fenster erkannt | off | Schlachtraum |
| `binary_sensor.schlachtraum_sommermodus` | Heizkörper Sommermodus | off | Schlachtraum |
| `binary_sensor.schlachtraum_urlaubsmodus` | Heizkörper Urlaubsmodus | off | Schlachtraum |
| `binary_sensor.schlafzimmer_links_offenes_fenster_erkannt` | Heizkörper links Offenes Fenster erkannt | off | Schlafzimmer |
| `binary_sensor.schlafzimmer_links_sommermodus` | Heizkörper links Sommermodus | off | Schlafzimmer |
| `binary_sensor.schlafzimmer_links_urlaubsmodus` | Heizkörper links Urlaubsmodus | off | Schlafzimmer |
| `binary_sensor.schlafzimmer_offenes_fenster_erkannt` | Heizkörper Offenes Fenster erkannt | off | Schlafzimmer |
| `binary_sensor.schlafzimmer_rechts_offenes_fenster_erkannt` | Heizkörper rechts Offenes Fenster erkannt | off | Schlafzimmer |
| `binary_sensor.schlafzimmer_rechts_sommermodus` | Heizkörper rechts Sommermodus | off | Schlafzimmer |
| `binary_sensor.schlafzimmer_rechts_urlaubsmodus` | Heizkörper rechts Urlaubsmodus | off | Schlafzimmer |
| `binary_sensor.schlafzimmer_sommermodus` | Heizkörper Sommermodus | off | Schlafzimmer |
| `binary_sensor.schlafzimmer_tastensperre_am_gerat` | Heizkörper Schlafzimmer 1 Tastensperre am Gerät | on | Schlachtraum |
| `binary_sensor.schlafzimmer_tastensperre_am_gerat_2` | Heizkörper Schlafzimmer 2 Tastensperre am Gerät | on | Schlafzimmer |
| `binary_sensor.schlafzimmer_tastensperre_uber_ui` | Heizkörper Schlafzimmer 1 Tastensperre über UI | on | Schlachtraum |
| `binary_sensor.schlafzimmer_tastensperre_uber_ui_2` | Heizkörper Schlafzimmer 2 Tastensperre über UI | on | Schlafzimmer |
| `binary_sensor.schlafzimmer_urlaubsmodus` | Heizkörper Urlaubsmodus | off | Schlafzimmer |
| `binary_sensor.shell_neuhofweg_status` | Shell Neuhofweg  Status | on | Car |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000003_battery_status` | Smoke Alarm(SBS501399FCB4_00000003) Battery Status | off |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000003_end_of_life` | Smoke Alarm(SBS501399FCB4_00000003) End of Life | off |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000003_online_status` | Smoke Alarm(SBS501399FCB4_00000003) Online Status | on |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000003_smoke_fault_status` | Smoke Alarm(SBS501399FCB4_00000003) Smoke Fault Status | off |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000003_smoke_status` | Smoke Alarm(SBS501399FCB4_00000003) Smoke Status | off |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000004_battery_status` | Smoke Alarm(SBS501399FCB4_00000004) Battery Status | off |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000004_end_of_life` | Smoke Alarm(SBS501399FCB4_00000004) End of Life | off |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000004_online_status` | Smoke Alarm(SBS501399FCB4_00000004) Online Status | on |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000004_smoke_fault_status` | Smoke Alarm(SBS501399FCB4_00000004) Smoke Fault Status | off |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000004_smoke_status` | Smoke Alarm(SBS501399FCB4_00000004) Smoke Status | off |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000005_battery_status` | Smoke Alarm(SBS501399FCB4_00000005) Battery Status | off |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000005_end_of_life` | Smoke Alarm(SBS501399FCB4_00000005) End of Life | off |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000005_online_status` | Smoke Alarm(SBS501399FCB4_00000005) Online Status | on |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000005_smoke_fault_status` | Smoke Alarm(SBS501399FCB4_00000005) Smoke Fault Status | off |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000005_smoke_status` | Smoke Alarm(SBS501399FCB4_00000005) Smoke Status | off |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000006_battery_status` | Smoke Alarm(SBS501399FCB4_00000006) Battery Status | off |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000006_end_of_life` | Smoke Alarm(SBS501399FCB4_00000006) End of Life | off |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000006_online_status` | Smoke Alarm(SBS501399FCB4_00000006) Online Status | on |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000006_smoke_fault_status` | Smoke Alarm(SBS501399FCB4_00000006) Smoke Fault Status | off |  |
| `binary_sensor.smoke_alarm_sbs501399fcb4_00000006_smoke_status` | Smoke Alarm(SBS501399FCB4_00000006) Smoke Status | off |  |
| `binary_sensor.speiss_gefriertruhe_cloud_verbindung` | Gefriertruhe Cloud-Verbindung | on | Speiß |
| `binary_sensor.speiss_gefriertruhe_uberladen` | Gefriertruhe Überladen | off | Speiß |
| `binary_sensor.speiss_raumluftentfeuchter_cloud_verbindung` | Raumluftentfeuchter Cloud-Verbindung | on | Speiß |
| `binary_sensor.speiss_raumluftentfeuchter_uberladen` | Raumluftentfeuchter Überladen | off | Speiß |
| `binary_sensor.th_aussen_alarm_status` | Thermometer Alarmstatus | off | Outdoor |
| `binary_sensor.th_bad_alarm_status` | Thermometer Alarmstatus | off | Speiß |
| `binary_sensor.th_gang_alarm_status` | Thermometer Alarmstatus | off | Gang |
| `binary_sensor.trockner` | Trockner | off | Waschraum |
| `binary_sensor.ts_karmann_tanken_mehr_donauworther_str_40_status` | TS Karmann tanken & mehr Donauwörther Str. 40 Status | on | Car |
| `binary_sensor.warning_rennertshofen_m_neuburg_schrobenhausen_bayern_1` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Warnung 1 | off | Outdoor |
| `binary_sensor.warning_rennertshofen_m_neuburg_schrobenhausen_bayern_2` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Warnung 2 | off | Outdoor |
| `binary_sensor.warning_rennertshofen_m_neuburg_schrobenhausen_bayern_3` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Warnung 3 | off | Outdoor |
| `binary_sensor.warning_rennertshofen_m_neuburg_schrobenhausen_bayern_4` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Warnung 4 | off | Outdoor |
| `binary_sensor.warning_rennertshofen_m_neuburg_schrobenhausen_bayern_5` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Warnung 5 | off | Outdoor |
| `binary_sensor.waschmaschine_keller` | Waschmaschine Keller | off | Waschraum |
| `binary_sensor.waschmaschine_og` | Waschmaschine OG | unknown |  |
| `binary_sensor.waschraum_trockner_cloud_verbindung` | Trockner Cloud-Verbindung | on | Waschraum |
| `binary_sensor.waschraum_trockner_uberladen` | Trockner Überladen | off | Waschraum |
| `binary_sensor.waschraum_waschmaschine_cloud_verbindung` | Waschmaschine Cloud-Verbindung | on | Waschraum |
| `binary_sensor.waschraum_waschmaschine_uberladen` | Waschmaschine Überladen | off | Waschraum |
| `binary_sensor.wassermelder_kuche_mute_status` | Wassermelder Gerät stummgeschaltet | off | Küche |
| `binary_sensor.wassermelder_kuche_rauch` | Wassermelder Alarmstatus | off | Küche |
| `binary_sensor.wassermelder_mute_status` | Wassermelder Gerät stummgeschaltet | off | Bad |
| `binary_sensor.wassermelder_rauch` | Wassermelder Alarmstatus | off | Bad |
| `binary_sensor.gang_lampe_2_belegung` | Gang Lampe 2 Belegung | on | Gang |
| `binary_sensor.gang_lampe_1_belegung` | Gang Lampe 1 Belegung | on | Gang |
| `binary_sensor.workshop_rm_treppenhaus_is_life_end` | Rauchmelder Ende der Lebensdauer | off | Dachgeschoss |

## button (46)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `button.aussen_mute` | Thermometer Stumm | unknown | Outdoor |
| `button.aussen_test` | Thermometer Gerätetest | unknown | Outdoor |
| `button.backofen_programm_fortsetzen` | Backofen Programm fortsetzen | unavailable | Küche |
| `button.backofen_programm_pausieren` | Backofen Programm pausieren | unknown | Küche |
| `button.backofen_programm_stoppen` | Backofen Programm stoppen | unknown | Küche |
| `button.bad_speiss_mute` | Thermometer Stumm | unknown | Speiß |
| `button.e3_vitodens_300_0419_einmalige_ladung_deaktivieren` | E3 Vitodens 300 0419 Einmalige Ladung deaktivieren | unknown | Heizungsraum |
| `button.fritz_repeater_3000_aufraumen` | FRITZ!Repeater 3000 Aufräumen | unavailable |  |
| `button.fritz_repeater_3000_firmware_update` | FRITZ!Repeater 3000 Firmware-Update | unavailable |  |
| `button.fritz_repeater_3000_neu_starten` | FRITZ!Repeater 3000 Neu starten | unknown |  |
| `button.fritz_repeater_3000_neu_verbinden` | FRITZ!Repeater 3000 Neu verbinden | unknown |  |
| `button.gang_gang_mute` | Thermometer Stumm | unknown | Gang |
| `button.gang_rm_1_og_gang_fire_drill` | Rauchmelder Alarmübung | unknown | Gang |
| `button.gang_rm_1_og_gang_mute` | Rauchmelder Stumm | unknown | Gang |
| `button.gang_rm_eg_gang_fire_drill` | Rauchmelder Erdgeschoß Alarmübung | unknown |  |
| `button.gang_rm_eg_gang_mute` | Rauchmelder Erdgeschoß Stumm | unknown |  |
| `button.gang_test` | Thermometer Gerätetest | unknown | Gang |
| `button.geschirrspuler_programm_stoppen` | Geschirrspüler Programm stoppen | unknown | Küche |
| `button.homeoffice` | Homeoffice | unknown |  |
| `button.kamera_stall_kalbebucht_refreshalarm` | kamera-stall-kalbebucht Refresh alarm | unknown | Stall |
| `button.kamera_stall_kalbebucht_refreshdata` | kamera-stall-kalbebucht Refresh all data | unknown | Stall |
| `button.kamera_stall_kalbebucht_restartdevice` | kamera-stall-kalbebucht Restart device | unknown | Stall |
| `button.lc_reboot` | LC Reboot | 2023-12-18T13:01:40.734585+00:00 | Stall |
| `button.lc_set_system_date_and_time` | LC Set System Date and Time | unknown | Stall |
| `button.rainbowbridge_aufraumen` | rainbowBridge Aufräumen | unavailable |  |
| `button.rainbowbridge_firmware_update` | rainbowBridge Firmware-Update | unavailable |  |
| `button.rainbowbridge_neu_starten` | rainbowBridge Neu starten | unknown |  |
| `button.rainbowbridge_neu_verbinden` | rainbowBridge Neu verbinden | unknown |  |
| `button.rm_1_og_gang_test` | Rauchmelder Gerätetest | unknown | Gang |
| `button.rm_eg_gang_test` | Rauchmelder Erdgeschoß Gerätetest | unknown |  |
| `button.rm_keller_fire_drill` | Rauchmelder Alarmübung | unknown | Heizungsraum |
| `button.rm_keller_mute` | Rauchmelder Stumm | unknown | Heizungsraum |
| `button.rm_keller_test` | Rauchmelder Gerätetest | unknown | Heizungsraum |
| `button.rm_treppenhaus_test` | Rauchmelder Gerätetest | unknown | Dachgeschoss |
| `button.speiss_test` | Thermometer Gerätetest | unknown | Speiß |
| `button.velux_external_cover_identify` | VELUX External Cover Identifizieren | unknown | Dachgeschoss |
| `button.velux_external_cover_identify_2` | VELUX External Cover Identifizieren | unknown | Dachgeschoss |
| `button.velux_external_cover_identify_3` | VELUX External Cover Identifizieren | unknown | Dachgeschoss |
| `button.velux_external_cover_identify_4` | VELUX External Cover Identifizieren | unknown | Dachgeschoss |
| `button.velux_external_cover_identify_5` | VELUX External Cover Identifizieren | unknown | Dachgeschoss |
| `button.velux_external_cover_identify_6` | VELUX External Cover Identifizieren | unknown | Dachgeschoss |
| `button.velux_gateway_identify` | VELUX Gateway Identifizieren | unknown | Dachgeschoss |
| `button.wassermelder_kuche_test` | Wassermelder Gerätetest | unknown | Küche |
| `button.wassermelder_test` | Wassermelder Gerätetest | unknown | Bad |
| `button.workshop_rm_treppenhaus_fire_drill` | Rauchmelder Alarmübung | unknown | Dachgeschoss |
| `button.workshop_rm_treppenhaus_mute` | Rauchmelder Stumm | unknown | Dachgeschoss |

## calendar (4)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `calendar.ffw_bertoldsheim_termine` | FFW Bertoldsheim Termine | off |  |
| `calendar.geburtstage` | Geburtstage | off |  |
| `calendar.kalender` | Kalender | off |  |
| `calendar.mullabfuhr` | Müllabfuhr | off |  |

## camera (2)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `camera.kamera_stall_kalbebucht_camera` | kamera-stall-kalbebucht Camera (HD) | idle | Stall |
| `camera.lc_profile000` | Stall Kalbebucht | idle | Stall |

## climate (11)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `climate.arbeitszimmer_2` | Heizkörper | heat | Büro |
| `climate.bad` | Heizkörper | heat | Bad |
| `climate.e3_vitodens_300_0419_heizung` | E3 Vitodens 300 0419 Heizung | auto | Heizungsraum |
| `climate.e3_vitodens_300_0419_heizung_2` | E3 Vitodens 300 0419 Heizung | auto | Heizungsraum |
| `climate.fritz_dect_302_10` | Heizkörper | heat | Idas Zimmer |
| `climate.fritz_dect_302_7` | Heizkörper rechts | heat | Schlafzimmer |
| `climate.fritz_dect_302_8` | Heizkörper links | heat | Schlafzimmer |
| `climate.fritz_dect_302_9` | Heizkörper | heat | Lenas Zimmer |
| `climate.kuche_kuhlschrank_temperature_top` | Kühlschrank Temperature top | cool | Küche |
| `climate.schlachtraum` | Heizkörper | heat | Schlachtraum |
| `climate.schlafzimmer_2` | Heizkörper | heat | Schlafzimmer |

## conversation (1)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `conversation.home_assistant` | Home Assistant | 2026-12-15T15:35:29.994048+00:00 |  |

## cover (6)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `cover.velux_external_cover_roller_shutter` | Wohnzimmer 2 | open | Dachgeschoss |
| `cover.velux_external_cover_roller_shutter_2` | Wohnzimmer 1 | open | Dachgeschoss |
| `cover.velux_external_cover_roller_shutter_3` | Esszimmer | open | Dachgeschoss |
| `cover.velux_external_cover_roller_shutter_4` | Schlafzimmer | open | Dachgeschoss |
| `cover.velux_external_cover_roller_shutter_5` | Arbeitszimmer | open | Dachgeschoss |
| `cover.velux_external_cover_roller_shutter_6` | Bad | open | Dachgeschoss |

## device_tracker (80)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `device_tracker.a25_von_manu_6` | A25-von-Manu | unavailable |  |
| `device_tracker.amazon_0924a7a70` | amazon-0924a7a70 | home |  |
| `device_tracker.amazon_5c9d99c9e658c4bd` | amazon-5c9d99c9e658c4bd | home |  |
| `device_tracker.amazon_875e8d707` | amazon-875e8d707 | home |  |
| `device_tracker.android_3` | fed9572d-499b-d97f-df57-2fdef6b60564 | home |  |
| `device_tracker.avm1220_b87398a` | AVM1220-b87398a | unavailable |  |
| `device_tracker.avm1220_b87398c` | FRITZ1220-87398c | home |  |
| `device_tracker.balder` | anthias-00 | unavailable |  |
| `device_tracker.berserker` | berserker | home |  |
| `device_tracker.berserker_3` | berserker | home | Büro |
| `device_tracker.tapo_c200_netzwerk` | Tapo C200 (Netzwerk) | unavailable | Outdoor |
| `device_tracker.chromecast` | Chromecast | unavailable |  |
| `device_tracker.cmf_by_nothing_phone_2_pro` | nothing-for-triantium | not_home |  |
| `device_tracker.drucker_keller` | drucker-keller | home |  |
| `device_tracker.entfeuchter` | Entfeuchter | unavailable | Schlafzimmer |
| `device_tracker.eufy_robovac` | eufy-RoboVac | not_home |  |
| `device_tracker.eva_q3acf0500080` | EVA-Q3ACF0500080 | not_home |  |
| `device_tracker.fili` | fili | unavailable |  |
| `device_tracker.freifunk_waschlbauer` | freifunk-waschlbauer | home |  |
| `device_tracker.freki` | freki | unavailable |  |
| `device_tracker.fritz_repeater` | fritz.repeater | unavailable |  |
| `device_tracker.galaxy_a20e_von_manu` | Galaxy-A20e-von-Manu Galaxy-A20e-von-Manuela | unavailable |  |
| `device_tracker.geri` | geri | unavailable |  |
| `device_tracker.gl_s200` | GL-S200 | home |  |
| `device_tracker.gl_s200_2` | GL-S200 | home |  |
| `device_tracker.gloin` | gloin | home |  |
| `device_tracker.gloin_2` | gloin | home |  |
| `device_tracker.hama_wecker` | hama-wecker | unavailable |  |
| `device_tracker.hannibal` | hannibal | unavailable |  |
| `device_tracker.heimdall` | heimdall | home |  |
| `device_tracker.heimdall_2` | heimdall | home |  |
| `device_tracker.home_assistant_voice_0992e1` | home-assistant-voice-0992e1 | home | Büro |
| `device_tracker.inkycal` | inkycal | home |  |
| `device_tracker.iphone_11` | iphonevonlena | not_home |  |
| `device_tracker.kendo_tv` | KENDO-TV | home |  |
| `device_tracker.kt960` | KT960 | unknown |  |
| `device_tracker.kt960_2` | KT960 | unknown |  |
| `device_tracker.laptop_11v5t0mo` | LAPTOP-11V5T0MO | unavailable |  |
| `device_tracker.laptop_qo57gcaq` | LAPTOP-QO57GCAQ | not_home |  |
| `device_tracker.meshtastic_5ced68` | meshtastic-5CED68 | unavailable |  |
| `device_tracker.meshtastic_triantium_04` | meshtastic-triantium-04 | home |  |
| `device_tracker.minint_c864t62` | minint-c864t62 ODIN | unavailable |  |
| `device_tracker.nas` | nas | home |  |
| `device_tracker.nbtm` | NBTM | unavailable |  |
| `device_tracker.stall_kamera_netzwerk` | Stall Kamera (Netzwerk) | home | Stall |
| `device_tracker.nothing` | nothing | home |  |
| `device_tracker.octopi` | octopi | unavailable |  |
| `device_tracker.waschmaschine_keller_netzwerk` | Waschmaschine Keller (Netzwerk) | home |  |
| `device_tracker.trockner_netzwerk` | Trockner (Netzwerk) | home |  |
| `device_tracker.server_netzwerk` | Server (Netzwerk) | home | Büro |
| `device_tracker.waschmaschine_bad_netzwerk` | Waschmaschine Bad (Netzwerk) | home |  |
| `device_tracker.steckdose_schreibtisch_1_netzwerk` | Steckdose Schreibtisch 1 (Netzwerk) | home | Büro |
| `device_tracker.steckdose_schreibtisch_2_netzwerk` | Steckdose Schreibtisch 2 (Netzwerk) | home | Büro |
| `device_tracker.druck_3d_netzwerk` | 3D-Drucker (Netzwerk) | home |  |
| `device_tracker.gefriertruhe_netzwerk` | Gefriertruhe (Netzwerk) | home | Speiß |
| `device_tracker.pc_192_168_19_106` | iPhone | not_home |  |
| `device_tracker.pc_50_e6_36_ec_04_cb` | PC-50-E6-36-EC-04-CB fritz.powerline | unavailable |  |
| `device_tracker.prusa_tapo_smart_plug` | Prusa TP-Prusa | unavailable |  |
| `device_tracker.ps4_manu` | PS4-Manu | unavailable |  |
| `device_tracker.ps4_tom` | PS4-Tom | unavailable |  |
| `device_tracker.redmi_note_14_pro` | Redmi von Thomas | home |  |
| `device_tracker.samsung` | TV-DG | home |  |
| `device_tracker.sbs50_99fcb4` | X-SENSE-SBS50-99FCB4 | home |  |
| `device_tracker.steamdeck` | steamdeck | not_home |  |
| `device_tracker.steamdeck_3` | steamdeck | unavailable |  |
| `device_tracker.stromversorgung_schreibtisch` | Stromversorgung Schreibtisch | home | Wohnzimmer |
| `device_tracker.tablet_manuel` | U11 | home |  |
| `device_tracker.tl_sg605e` | TL-SG605E | home |  |
| `device_tracker.aussenbeleuchtung_netzwerk` | Außenbeleuchtung Netzwerk | unavailable | Outdoor |
| `device_tracker.tv_grundig` | tv-grundig tv-grundig | unavailable |  |
| `device_tracker.u11` | U12 | not_home |  |
| `device_tracker.velux_gateway` | VELUX-Gateway | home |  |
| `device_tracker.wd114` | sa180 | home |  |
| `device_tracker.idas_zimmer_lampe_1_netzwerk` | Idas Zimmer Lampe 1 (Netzwerk) | not_home | Schlafzimmer |
| `device_tracker.idas_zimmer_lampe_2_netzwerk` | Idas Zimmer Lampe 2 (Netzwerk) | not_home | Schlafzimmer |
| `device_tracker.idas_zimmer_lampe_3_netzwerk` | Idas Zimmer Lampe 3 (Netzwerk) | not_home | Schlafzimmer |
| `device_tracker.idas_zimmer_lampe_4_netzwerk` | Idas Zimmer Lampe 4 (Netzwerk) | not_home | Schlafzimmer |
| `device_tracker.schlafzimmer_nachttischlampe_manuela_netzwerk` | Schlafzimmer Nachttischlampe Manuela (Netzwerk) | home | Schlafzimmer |
| `device_tracker.schlafzimmer_nachttischlampe_manuel_netzwerk` | Schlafzimmer Nachttischlampe Manuel (Netzwerk) | home | Schlafzimmer |
| `device_tracker.arbeitszimmer_lampe_netzwerk` | Arbeitszimmer Lampe (Netzwerk) | not_home |  |

## event (3)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `event.backup_automatisches_backup` | Backup Automatisches Backup | 2026-12-16T04:45:57.668+00:00 |  |
| `event.home_assistant_voice_0992e1_button_press` | Home Assistant Voice 0992e1 Button press | unknown | Gang |
| `event.homey_ereignis_aktualisieren` | Homey Ereignis aktualisieren | 2026-05-08T07:10:57.359+00:00 |  |

## image (9)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `image.cloud_triantium_bibliothekskapsel` | triantium Bibliothekskapsel | unavailable | Cloud |
| `image.cloud_triantium_hauptkapsel` | triantium Hauptkapsel | unavailable | Cloud |
| `image.cloud_triantium_heldenkapsel_fur_bibliothek` | triantium Heldenkapsel für Bibliothek | unavailable | Cloud |
| `image.cloud_triantium_logo_fur_bibliothek` | triantium Logo für Bibliothek | unavailable | Cloud |
| `image.cloud_triantium_seitenhintergrund` | triantium Seitenhintergrund | unavailable | Cloud |
| `image.cloud_triantium_titelbereichskapsel` | triantium Titelbereichskapsel | unavailable | Cloud |
| `image.cloud_triantium_vertikale_kapsel` | triantium Vertikale Kapsel | unavailable | Cloud |
| `image.fritz_repeater_3000_rainbowbridge_gastzugang` | FRITZ!Repeater 3000 rainbowBridge Gastzugang | 2026-12-15T16:53:42.832502+00:00 |  |
| `image.rainbowbridge_rainbowbridge_gastzugang` | rainbowBridge rainbowBridge Gastzugang | 2026-12-15T16:53:44.307868+00:00 |  |

## input_select (1)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `input_select.work_status` | work.status | Frei |  |

## light (21)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `light.bedroom_lights` | Ida | unavailable | Idas Zimmer |
| `light.bad_deckenleuchte` | Bad Deckenleuchte | unavailable | Bad |
| `light.essbereich` | Essbereich | on | Wohnzimmer |
| `light.h6810` | Lichterkette | unavailable | Balkon |
| `light.hallway_lights` | Gang Lichter | on | Gang |
| `light.home_assistant_voice_0992e1_led_ring` | Home Assistant Voice 0992e1 LED Ring | off | Gang |
| `light.idas_zimmer_lampe_1` | Idas Zimmer Lampe 1 | unavailable | Idas Zimmer |
| `light.toilette_deckenleuchte` | Toilette Deckenleuchte | unavailable | Toilette |
| `light.kuche` | Küche | unavailable | Küche |
| `light.lenas_zimmer_deckenleuchte` | Lenas Zimmer Deckenleuchte | unavailable | Lenas Zimmer |
| `light.randlicht` | Randlicht | off | Bad |
| `light.schlafzimmer_deckenleuchte` | Schlafzimmer Deckenleuchte | unavailable | Schlafzimmer |
| `light.idas_zimmer_lampe_2` | Idas Zimmer Lampe 2 | unavailable | Idas Zimmer |
| `light.idas_zimmer_lampe_3` | Idas Zimmer Lampe 3 | unavailable | Idas Zimmer |
| `light.idas_zimmer_lampe_4` | Idas Zimmer Lampe 4 | unavailable | Idas Zimmer |
| `light.gang_lampe_2` | Gang Lampe 2 | on | Gang |
| `light.arbeitszimmer_lampe` | Arbeitszimmer Lampe | unavailable | Büro |
| `light.gang_lampe_1` | Gang Lampe 1 | on | Gang |
| `light.schlafzimmer_nachttischlampe_manuela` | Schlafzimmer Nachttischlampe Manuela | off | Schlafzimmer |
| `light.schlafzimmer_nachttischlampe_manuel` | Schlafzimmer Nachttischlampe Manuel | off | Schlafzimmer |
| `light.wohnbereich` | Wohnbereich | on | Wohnzimmer |

## media_player (4)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `media_player.home_assistant_voice_0992e1_media_player` | Home Assistant Voice 0992e1 Media Player | idle | Gang |
| `media_player.listenbrainz_triantium_currently_playing` | ListenBrainz triantium Currently Playing | idle | Cloud |
| `media_player.living_room_3` | TV | off | Wohnzimmer |
| `media_player.tv_living_room` | DLNA\| [TV] Living room | unavailable | Wohnzimmer |

## notify (6)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `notify.e940_2797_00` | E940-2797-00 | unknown |  |
| `notify.kt960` | KT960 | unknown |  |
| `notify.kt960_2` | KT960 | unknown |  |
| `notify.nothing` | nothing | unknown |  |
| `notify.tablet_manuel` | U11 | unknown |  |
| `notify.telegram_bot_7558481929_320105306` | triantium | 2026-05-08T07:10:57.298551+00:00 |  |

## number (76)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `number.aussen_alarm_volume` | Thermometer Alarmlautstärke | 0.0 | Outdoor |
| `number.aussen_humidity_adjustment` | Thermometer Kalibrierung der relativen Luftfeuchtigkeit | 0.0 | Outdoor |
| `number.aussen_humidity_maximum` | Thermometer Maximaler Bereich der relativen Luftfeuchtigkeit | 100.0 | Outdoor |
| `number.aussen_humidity_minimum` | Thermometer Minimaler Bereich der relativen Luftfeuchtigkeit | 0.0 | Outdoor |
| `number.aussen_temperature_adjustment` | Thermometer Temperaturkalibrierung | 0.0 | Outdoor |
| `number.aussen_temperature_maximum` | Thermometer Maximaler Temperaturbereich | 20.0 | Outdoor |
| `number.aussen_temperature_minimum` | Thermometer Temperaturbereich Minimum | -20.0 | Outdoor |
| `number.backofen_dauer` | Backofen Dauer | unavailable | Küche |
| `number.backofen_solltemperatur` | Backofen Solltemperatur | unavailable | Küche |
| `number.backofen_start_in_relativ` | Backofen Start in relativ | unavailable | Küche |
| `number.backofen_wecker` | Backofen Wecker | 0 | Küche |
| `number.bad_speiss_alarm_volume` | Thermometer Alarmlautstärke | 75.0 | Speiß |
| `number.bad_speiss_humidity_adjustment` | Thermometer Kalibrierung der relativen Luftfeuchtigkeit | 0.0 | Speiß |
| `number.bad_speiss_humidity_maximum` | Thermometer Maximaler Bereich der relativen Luftfeuchtigkeit | 100.0 | Speiß |
| `number.bad_speiss_humidity_minimum` | Thermometer Minimaler Bereich der relativen Luftfeuchtigkeit | 0.0 | Speiß |
| `number.bad_speiss_temperature_adjustment` | Thermometer Temperaturkalibrierung | 0.0 | Speiß |
| `number.bad_speiss_temperature_maximum` | Thermometer Maximaler Temperaturbereich | 60.0 | Speiß |
| `number.bad_speiss_temperature_minimum` | Thermometer Temperaturbereich Minimum | -20.0 | Speiß |
| `number.bad_waschmaschine_ausschalten_in` | Waschmaschine Ausschalten in | 120 | Bad |
| `number.bad_waschmaschine_stromschutz` | Waschmaschine Stromschutz | 0 | Bad |
| `number.buro_steckdose_schreibtisch_1_ausschalten_in` | Steckdose Schreibtisch 1 Ausschalten in | 120 | Büro |
| `number.buro_steckdose_schreibtisch_1_stromschutz` | Steckdose Schreibtisch 1 Stromschutz | 0 | Büro |
| `number.buro_steckdose_schreibtisch_2_ausschalten_in` | Steckdose Schreibtisch 2 Ausschalten in | 120 | Büro |
| `number.buro_steckdose_schreibtisch_2_stromschutz` | Steckdose Schreibtisch 2 Stromschutz | 0 | Büro |
| `number.e3_vitodens_300_0419_komforttemperatur` | E3 Vitodens 300 0419 Komforttemperatur | 20 | Heizungsraum |
| `number.e3_vitodens_300_0419_komforttemperatur_2` | E3 Vitodens 300 0419 Komforttemperatur | 18 | Heizungsraum |
| `number.e3_vitodens_300_0419_normaltemperatur` | E3 Vitodens 300 0419 Normaltemperatur | 20 | Heizungsraum |
| `number.e3_vitodens_300_0419_normaltemperatur_2` | E3 Vitodens 300 0419 Normaltemperatur | 18 | Heizungsraum |
| `number.e3_vitodens_300_0419_reduzierte_temperatur` | E3 Vitodens 300 0419 Reduzierte Temperatur | 10 | Heizungsraum |
| `number.e3_vitodens_300_0419_reduzierte_temperatur_2` | E3 Vitodens 300 0419 Reduzierte Temperatur | 16 | Heizungsraum |
| `number.e3_vitodens_300_0419_steigung_der_heizkurve` | E3 Vitodens 300 0419 Steigung der Heizkurve | 1 | Heizungsraum |
| `number.e3_vitodens_300_0419_steigung_der_heizkurve_2` | E3 Vitodens 300 0419 Steigung der Heizkurve | 0.5 | Heizungsraum |
| `number.e3_vitodens_300_0419_verschiebung_der_heizkurve` | E3 Vitodens 300 0419 Verschiebung der Heizkurve | 18 | Heizungsraum |
| `number.e3_vitodens_300_0419_verschiebung_der_heizkurve_2` | E3 Vitodens 300 0419 Verschiebung der Heizkurve | 5 | Heizungsraum |
| `number.e3_vitodens_300_0419_ww_temperatur` | E3 Vitodens 300 0419 WW-Temperatur | 55 | Heizungsraum |
| `number.gang_basisstation_alarm_volume` | Basisstation Alarmlautstärke | 75.0 | Gang |
| `number.gang_basisstation_voice_volume` | Basisstation Sprachlautstärke | 75.0 | Gang |
| `number.gang_gang_alarm_volume` | Thermometer Alarmlautstärke | 75.0 | Gang |
| `number.gang_gang_humidity_adjustment` | Thermometer Kalibrierung der relativen Luftfeuchtigkeit | 0.0 | Gang |
| `number.gang_gang_humidity_maximum` | Thermometer Maximaler Bereich der relativen Luftfeuchtigkeit | 100.0 | Gang |
| `number.gang_gang_humidity_minimum` | Thermometer Minimaler Bereich der relativen Luftfeuchtigkeit | 0.0 | Gang |
| `number.gang_gang_temperature_adjustment` | Thermometer Temperaturkalibrierung | 0.0 | Gang |
| `number.gang_gang_temperature_maximum` | Thermometer Maximaler Temperaturbereich | 60.0 | Gang |
| `number.gang_gang_temperature_minimum` | Thermometer Temperaturbereich Minimum | -20.0 | Gang |
| `number.gang_rm_1_og_gang_alarm_volume` | Rauchmelder Alarmlautstärke | 75.0 | Gang |
| `number.gang_rm_eg_gang_alarm_volume` | Rauchmelder Erdgeschoß Alarmlautstärke | 75.0 |  |
| `number.gang_server_ausschalten_in` | Server Ausschalten in | 120 | Gang |
| `number.gang_server_stromschutz` | Server Stromschutz | 0 | Gang |
| `number.geschirrspuler_start_in_relativ` | Geschirrspüler Start in relativ | 0 | Küche |
| `number.home_buttons_8b9583_schedule_wakeup` | Home Buttons 8B9583 Schedule wakeup | unknown | Wohnzimmer |
| `number.home_buttons_8b9583_sensor_interval` | Home Buttons 8B9583 Sensor interval | 30 | Wohnzimmer |
| `number.idas_zimmer_lampe_1_effekt_geschwindigkeit` | Idas Zimmer Lampe 1 Effekt-Geschwindigkeit | unavailable | Idas Zimmer |
| `number.rm_keller_alarm_volume` | Rauchmelder Alarmlautstärke | 75.0 | Heizungsraum |
| `number.schlachtraum_3d_drucker_ausschalten_in` | 3D-Drucker Ausschalten in | 120 | Schlachtraum |
| `number.schlachtraum_3d_drucker_stromschutz` | 3D-Drucker Stromschutz | 0 | Schlachtraum |
| `number.speiss_gefriertruhe_ausschalten_in` | Gefriertruhe Ausschalten in | 120 | Speiß |
| `number.speiss_gefriertruhe_stromschutz` | Gefriertruhe Stromschutz | 0 | Speiß |
| `number.speiss_raumluftentfeuchter_ausschalten_in` | Raumluftentfeuchter Ausschalten in | 120 | Speiß |
| `number.speiss_raumluftentfeuchter_stromschutz` | Raumluftentfeuchter Stromschutz | 0 | Speiß |
| `number.waschraum_trockner_ausschalten_in` | Trockner Ausschalten in | 120 | Waschraum |
| `number.waschraum_trockner_stromschutz` | Trockner Stromschutz | 0 | Waschraum |
| `number.waschraum_waschmaschine_ausschalten_in` | Waschmaschine Ausschalten in | 120 | Waschraum |
| `number.waschraum_waschmaschine_stromschutz` | Waschmaschine Stromschutz | 0 | Waschraum |
| `number.wassermelder_alarm_volume` | Wassermelder Alarmlautstärke | 75.0 | Bad |
| `number.wassermelder_kuche_alarm_volume` | Wassermelder Alarmlautstärke | 75.0 | Küche |
| `number.idas_zimmer_lampe_2_effekt_geschwindigkeit` | Idas Zimmer Lampe 2 Effekt-Geschwindigkeit | unavailable | Idas Zimmer |
| `number.idas_zimmer_lampe_3_effekt_geschwindigkeit` | Idas Zimmer Lampe 3 Effekt-Geschwindigkeit | unavailable | Idas Zimmer |
| `number.idas_zimmer_lampe_4_effekt_geschwindigkeit` | Idas Zimmer Lampe 4 Effekt-Geschwindigkeit | unavailable | Idas Zimmer |
| `number.gang_lampe_2_effekt_geschwindigkeit` | Gang Lampe 2 Effekt-Geschwindigkeit | unavailable | Gang |
| `number.arbeitszimmer_lampe_effekt_geschwindigkeit` | Arbeitszimmer Lampe Effekt-Geschwindigkeit | unavailable | Büro |
| `number.gang_lampe_1_effekt_geschwindigkeit` | Gang Lampe 1 Effekt-Geschwindigkeit | unavailable | Gang |
| `number.schlafzimmer_nachttischlampe_manuela_doppelkopfverhaltnis` | Schlafzimmer Nachttischlampe Manuela Doppelkopfverhältnis | unavailable | Schlafzimmer |
| `number.schlafzimmer_nachttischlampe_manuela_effekt_geschwindigkeit` | Schlafzimmer Nachttischlampe Manuela Effekt-Geschwindigkeit | unavailable | Schlafzimmer |
| `number.schlafzimmer_nachttischlampe_manuel_doppelkopfverhaltnis` | Schlafzimmer Nachttischlampe Manuel Doppelkopfverhältnis | unavailable | Schlafzimmer |
| `number.schlafzimmer_nachttischlampe_manuel_effekt_geschwindigkeit` | Schlafzimmer Nachttischlampe Manuel Effekt-Geschwindigkeit | unavailable | Schlafzimmer |
| `number.workshop_rm_treppenhaus_alarm_volume` | Rauchmelder Alarmlautstärke | 75.0 | Dachgeschoss |

## person (3)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `person.manuel_muller` | Manuel Müller | home |  |
| `person.manuela` | Manuela | unknown |  |
| `person.tablet_u12` | tablet_u12 | home |  |

## remote (1)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `remote.living_room` | TV | off | Wohnzimmer |

## scene (11)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `scene.arbeitsstart` | Arbeitsstart | 2026-12-15T08:17:33.606911+00:00 | Büro |
| `scene.dekolicht_an` | Dekolicht an | 2026-12-01T17:26:32.860956+00:00 |  |
| `scene.gang_licht_aus` | Gang Licht aus | 2026-12-16T07:56:36.664304+00:00 | Gang |
| `scene.gang_nacht` | Gang Nachtlicht | 2026-12-16T04:05:11.320550+00:00 | Gang |
| `scene.gang_standard` | Gang Licht an | 2026-12-16T08:09:47.418395+00:00 | Gang |
| `scene.kuche_licht_an` | Küche Licht an | 2026-12-15T19:32:53.972249+00:00 | Küche |
| `scene.kuche_licht_aus` | Küche Licht aus | 2026-12-11T12:09:05.069827+00:00 | Küche |
| `scene.kuche_nachtlicht` | Küche Nachtlicht | 2026-12-15T18:33:37.136873+00:00 | Küche |
| `scene.off` | Wohnzimmer Licht aus | 2026-12-15T19:32:49.173991+00:00 | Wohnzimmer |
| `scene.ruhe` | Wohnzimmer Nachtlicht | 2026-12-15T19:32:47.245617+00:00 | Wohnzimmer |
| `scene.standard` | Wohnzimmer Licht an | 2026-12-16T06:18:01.678325+00:00 | Wohnzimmer |

## select (29)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `select.aussen_alarm_tone` | Thermometer Alarmton | 3 | Outdoor |
| `select.aussen_temperature_unit` | Thermometer Temperatureinheit | 1 | Outdoor |
| `select.backofen_aktives_programm` | Backofen Aktives Programm | unknown | Küche |
| `select.backofen_ausgewahltes_programm` | Backofen Ausgewähltes Programm | unknown | Küche |
| `select.bad_speiss_alarm_tone` | Thermometer Alarmton | 3 | Speiß |
| `select.bad_speiss_temperature_unit` | Thermometer Temperatureinheit | 1 | Speiß |
| `select.e3_vitodens_300_0419_betriebsart` | E3 Vitodens 300 0419 Betriebsart | heating | Heizungsraum |
| `select.e3_vitodens_300_0419_betriebsart_2` | E3 Vitodens 300 0419 Betriebsart | heating | Heizungsraum |
| `select.e3_vitodens_300_0419_warmwasser_betriebsart` | E3 Vitodens 300 0419 Warmwasser-Betriebsart | balanced | Heizungsraum |
| `select.ffw_bertoldsheim_benutzer_status` | FFW Bertoldsheim Benutzer Status | 10 Minuten |  |
| `select.gang_basisstation_alarm_tone` | Basisstation Alarmton | 1 | Gang |
| `select.gang_basisstation_led_brightness` | Basisstation LED-Helligkeit | 8 | Gang |
| `select.gang_gang_alarm_tone` | Thermometer Alarmton | 3 | Gang |
| `select.gang_gang_temperature_unit` | Thermometer Temperatureinheit | 1 | Gang |
| `select.gang_rm_1_og_gang_alarm_tone` | Rauchmelder Alarmton | 1 | Gang |
| `select.gang_rm_eg_gang_alarm_tone` | Rauchmelder Erdgeschoß Alarmton | 1 |  |
| `select.geschirrspuler_aktives_programm` | Geschirrspüler Aktives Programm | unknown | Küche |
| `select.geschirrspuler_ausgewahltes_programm` | Geschirrspüler Ausgewähltes Programm | dishcare_dishwasher_program_eco_50 | Küche |
| `select.home_assistant_voice_0992e1_aktivierungswort_2` | Home Assistant Voice 0992e1 Aktivierungswort 2 | no_wake_word | Gang |
| `select.home_assistant_voice_0992e1_aktivierungswort_index` | Home Assistant Voice 0992e1 Aktivierungswort | Okay Nabu | Gang |
| `select.home_assistant_voice_0992e1_assistent_2` | Home Assistant Voice 0992e1 Assistent 2 | preferred | Gang |
| `select.home_assistant_voice_0992e1_assistent_index` | Home Assistant Voice 0992e1 Assistent | Home Assistant | Gang |
| `select.home_assistant_voice_0992e1_sprechpausen_erkennung` | Home Assistant Voice 0992e1 Sprechpausen-Erkennung | default | Gang |
| `select.home_assistant_voice_0992e1_wake_word_sensitivity` | Home Assistant Voice 0992e1 Wake word sensitivity | Slightly sensitive | Gang |
| `select.kamera_stall_kalbebucht_nightvisionmode` | kamera-stall-kalbebucht Night vision mode | Intelligent | Stall |
| `select.rm_keller_alarm_tone` | Rauchmelder Alarmton | 1 | Heizungsraum |
| `select.wassermelder_alarm_tone` | Wassermelder Alarmton | 3 | Bad |
| `select.wassermelder_kuche_alarm_tone` | Wassermelder Alarmton | 1 | Küche |
| `select.workshop_rm_treppenhaus_alarm_tone` | Rauchmelder Alarmton | 1 | Dachgeschoss |

## sensor (456)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `sensor.agip_eni_munchner_strasse_28_diesel` | AGIP ENI Münchner Strasse 28 Diesel | 2.029 | Car |
| `sensor.agip_eni_munchner_strasse_28_super` | AGIP ENI Münchner Strasse 28 Super | 1.799 | Car |
| `sensor.agip_eni_munchner_strasse_28_super_e10` | AGIP ENI Münchner Strasse 28 Super E10 | 1.739 | Car |
| `sensor.anwesenheitssensor_buro_batterie` | Anwesenheitssensor Batterie | 100 | Büro |
| `sensor.anwesenheitssensor_buro_lichtstarke` | Anwesenheitssensor Lichtstärke | 2 | Büro |
| `sensor.anwesenheitssensor_d2_batterie` | Anwesenheitsensor Batterie | 60 | Gang |
| `sensor.anwesenheitssensor_d2_lichtstarke` | Anwesenheitsensor Lichtstärke | 3 | Gang |
| `sensor.arbeitszimmer_aktuelle_geplante_voreinstellung` | Heizkörper Aktuelle geplante Voreinstellung | unknown | Büro |
| `sensor.arbeitszimmer_batterie` | Heizkörper Batterie | 100 | Büro |
| `sensor.arbeitszimmer_eco_temperatur` | Heizkörper Eco-Temperatur | 19.0 | Büro |
| `sensor.arbeitszimmer_komfort_temperatur` | Heizkörper Komfort-Temperatur | 20.0 | Büro |
| `sensor.arbeitszimmer_nachste_geplante_anderungszeit` | Heizkörper Nächste geplante Änderungszeit | unknown | Büro |
| `sensor.arbeitszimmer_nachste_geplante_temperatur` | Heizkörper Nächste geplante Temperatur | unknown | Büro |
| `sensor.arbeitszimmer_nachste_geplante_voreinstellung` | Heizkörper Nächste geplante Voreinstellung | unknown | Büro |
| `sensor.arbeitszimmer_temperatur` | Heizkörper Temperatur | 21.0 | Büro |
| `sensor.augsburg_u_d_wertachmundung_lech_abfluss` | Augsburg u. d. Wertachmündung / Lech Abfluss | 79.1 | Outdoor |
| `sensor.augsburg_u_d_wertachmundung_lech_pegelstand` | Augsburg u. d. Wertachmündung / Lech Pegelstand | 76.0 | Outdoor |
| `sensor.augsburg_u_d_wertachmundung_lech_warnstufe` | Augsburg u. d. Wertachmündung / Lech Warnstufe | 0 | Outdoor |
| `sensor.aussen_last_self_test` | Thermometer Gerätetestergebnis | not_run | Outdoor |
| `sensor.aussen_last_self_test_time` | Thermometer Gerätetestzeit | unknown | Outdoor |
| `sensor.aussen_report_time` | Thermometer Meldezeit | 2026-12-16T08:11:14+00:00 | Outdoor |
| `sensor.aussenmeter_91_batterie` | Thermometer Batterie | 60 | Balkon |
| `sensor.aussenmeter_91_luftfeuchtigkeit` | Thermometer Luftfeuchtigkeit | 93 | Balkon |
| `sensor.aussenmeter_91_temperatur` | Thermometer Temperatur | 1.7 | Balkon |
| `sensor.avia_neuburger_strasse_9_diesel` | AVIA XPress Neuburger Straße 9 Diesel | 2.109 | Car |
| `sensor.avia_neuburger_strasse_9_super` | AVIA XPress Neuburger Straße 9 Super | 1.949 | Car |
| `sensor.avia_neuburger_strasse_9_super_e10` | AVIA XPress Neuburger Straße 9 Super E10 | 1.889 | Car |
| `sensor.backofen_aktuelle_garraumtemperatur` | Backofen Aktuelle Garraumtemperatur | 20 | Küche |
| `sensor.backofen_betriebszustand` | Backofen Betriebszustand | inactive | Küche |
| `sensor.backofen_programm_endzeit` | Backofen Programm-Endzeit | unavailable | Küche |
| `sensor.backofen_programm_fortschritt` | Backofen Programm-Fortschritt | unavailable | Küche |
| `sensor.backofen_tur` | Backofen Tür | closed | Küche |
| `sensor.backup_backup_manager_zustand` | Backup Backup-Manager-Zustand | idle |  |
| `sensor.backup_grosse_des_letzten_erfolgreichen_automatischen_backups` | Backup Größe des letzten erfolgreichen automatischen Backups | 233.427734375 |  |
| `sensor.backup_letztes_erfolgreiches_automatisches_backup` | Backup Letztes erfolgreiches automatisches Backup | 2026-12-16T04:45:55+00:00 |  |
| `sensor.backup_nachstes_geplantes_automatisches_backup` | Backup Nächstes geplantes automatisches Backup | 2026-12-17T04:43:36+00:00 |  |
| `sensor.backup_zuletzt_versuchtes_automatisches_backup` | Backup Letztes versuchtes automatisches Backup | 2026-12-16T04:42:00+00:00 |  |
| `sensor.bad_aktuelle_geplante_voreinstellung` | Heizkörper Aktuelle geplante Voreinstellung | unknown | Bad |
| `sensor.bad_batterie` | Heizkörper Batterie | 70 | Bad |
| `sensor.bad_eco_temperatur` | Heizkörper Eco-Temperatur | 21.0 | Bad |
| `sensor.bad_komfort_temperatur` | Heizkörper Komfort-Temperatur | 22.0 | Bad |
| `sensor.bad_nachste_geplante_anderungszeit` | Heizkörper Nächste geplante Änderungszeit | unknown | Bad |
| `sensor.bad_nachste_geplante_temperatur` | Heizkörper Nächste geplante Temperatur | unknown | Bad |
| `sensor.bad_nachste_geplante_voreinstellung` | Heizkörper Nächste geplante Voreinstellung | unknown | Bad |
| `sensor.bad_speiss_last_self_test` | Thermometer Gerätetestergebnis | not_run | Speiß |
| `sensor.bad_speiss_last_self_test_time` | Thermometer Gerätetestzeit | unknown | Speiß |
| `sensor.bad_speiss_report_time` | Thermometer Meldezeit | 2026-12-16T08:11:10+00:00 | Speiß |
| `sensor.bad_temperatur` | Heizkörper Temperatur | 23.5 | Bad |
| `sensor.bad_waschmaschine_automatische_abschaltung_um` | Waschmaschine Automatische Abschaltung um | unknown | Bad |
| `sensor.bad_waschmaschine_der_verbrauch_dieses_monats` | Waschmaschine Der Verbrauch dieses Monats | 14.589 | Bad |
| `sensor.bad_waschmaschine_derzeitiger_verbrauch` | Waschmaschine Derzeitiger Verbrauch | 164.2 | Bad |
| `sensor.bad_waschmaschine_heutiger_verbrauch` | Waschmaschine Heutiger Verbrauch | 0.661 | Bad |
| `sensor.bad_waschmaschine_signalpegel` | Waschmaschine Signalpegel | 1 | Bad |
| `sensor.bad_waschmaschine_spannung` | Waschmaschine Spannung | 230.8 | Bad |
| `sensor.bad_waschmaschine_stromstarke` | Waschmaschine Stromstärke | 2.86 | Bad |
| `sensor.basisstation_ip_address` | Basisstation IP-Adresse | 192.168.19.37 | Gang |
| `sensor.basisstation_signalstarke` | Basisstation Wi-Fi Signalstärke | -73 | Gang |
| `sensor.basisstation_ssid` | Basisstation SSID | rainbowBridge | Gang |
| `sensor.baywa_am_bahndamm_1_diesel` | BayWa Am Bahndamm 1 Diesel | 2.209 | Car |
| `sensor.baywa_am_bahndamm_1_super` | BayWa Am Bahndamm 1 Super | 1.939 | Car |
| `sensor.baywa_am_bahndamm_1_super_e10` | BayWa Am Bahndamm 1 Super E10 | 1.889 | Car |
| `sensor.baywa_bahnhofstr_38_diesel` | BayWa Bahnhofstr. 38 Diesel | 2.019 | Car |
| `sensor.baywa_bahnhofstr_38_super` | BayWa Bahnhofstr. 38 Super | 1.789 | Car |
| `sensor.baywa_bahnhofstr_38_super_e10` | BayWa Bahnhofstr. 38 Super E10 | 1.739 | Car |
| `sensor.baywa_neuburger_str_15_diesel` | BayWa Neuburger Str. 15 Diesel | 2.209 | Car |
| `sensor.baywa_neuburger_str_15_super` | BayWa Neuburger Str. 15 Super | 1.939 | Car |
| `sensor.baywa_neuburger_str_15_super_e10` | BayWa Neuburger Str. 15 Super E10 | 1.879 | Car |
| `sensor.bertoldsheim_kw_donau_abfluss` | Bertoldsheim KW / Donau Abfluss | 252.0 | Outdoor |
| `sensor.bertoldsheim_ow_donau_pegelstand` | Bertoldsheim OW / Donau Pegelstand | 392.01 | Outdoor |
| `sensor.buro_steckdose_schreibtisch_1_automatische_abschaltung_um` | Steckdose Schreibtisch 1 Automatische Abschaltung um | unknown | Büro |
| `sensor.buro_steckdose_schreibtisch_1_der_verbrauch_dieses_monats` | Steckdose Schreibtisch 1 Der Verbrauch dieses Monats | 2.743 | Büro |
| `sensor.buro_steckdose_schreibtisch_1_derzeitiger_verbrauch` | Steckdose Schreibtisch 1 Derzeitiger Verbrauch | 8.8 | Büro |
| `sensor.buro_steckdose_schreibtisch_1_heutiger_verbrauch` | Steckdose Schreibtisch 1 Heutiger Verbrauch | 0.066 | Büro |
| `sensor.buro_steckdose_schreibtisch_1_signalpegel` | Steckdose Schreibtisch 1 Signalpegel | 2 | Büro |
| `sensor.buro_steckdose_schreibtisch_1_spannung` | Steckdose Schreibtisch 1 Spannung | 234.7 | Büro |
| `sensor.buro_steckdose_schreibtisch_1_stromstarke` | Steckdose Schreibtisch 1 Stromstärke | 0.08 | Büro |
| `sensor.buro_steckdose_schreibtisch_2_automatische_abschaltung_um` | Steckdose Schreibtisch 2 Automatische Abschaltung um | unknown | Büro |
| `sensor.buro_steckdose_schreibtisch_2_der_verbrauch_dieses_monats` | Steckdose Schreibtisch 2 Der Verbrauch dieses Monats | 2.012 | Büro |
| `sensor.buro_steckdose_schreibtisch_2_derzeitiger_verbrauch` | Steckdose Schreibtisch 2 Derzeitiger Verbrauch | 54.3 | Büro |
| `sensor.buro_steckdose_schreibtisch_2_heutiger_verbrauch` | Steckdose Schreibtisch 2 Heutiger Verbrauch | 0.066 | Büro |
| `sensor.buro_steckdose_schreibtisch_2_signalpegel` | Steckdose Schreibtisch 2 Signalpegel | 2 | Büro |
| `sensor.buro_steckdose_schreibtisch_2_spannung` | Steckdose Schreibtisch 2 Spannung | 234.6 | Büro |
| `sensor.buro_steckdose_schreibtisch_2_stromstarke` | Steckdose Schreibtisch 2 Stromstärke | 0.46 | Büro |
| `sensor.canon_tr8500_series` | Canon TR8500 series | idle | Kellerbüro |
| `sensor.canon_tr8500_series_black_bk` | Canon TR8500 series Black(BK) | 100 | Kellerbüro |
| `sensor.canon_tr8500_series_black_pgbk` | Canon TR8500 series Black(PGBK) | 50 | Kellerbüro |
| `sensor.canon_tr8500_series_cyan` | Canon TR8500 series Cyan | 90 | Kellerbüro |
| `sensor.canon_tr8500_series_magenta` | Canon TR8500 series Magenta | 90 | Kellerbüro |
| `sensor.canon_tr8500_series_yellow` | Canon TR8500 series Yellow | 100 | Kellerbüro |
| `sensor.cloud_triantium_level` | triantium Level | 83 | Cloud |
| `sensor.cloud_triantium_spielt_gerade` | triantium Spielt gerade | unknown | Cloud |
| `sensor.cloud_triantium_zuletzt_online` | triantium Zuletzt online | 2026-12-16T07:36:04+00:00 | Cloud |
| `sensor.donauworth_donau_abfluss` | Donauwörth / Donau Abfluss | 151.0 | Outdoor |
| `sensor.donauworth_donau_pegelstand` | Donauwörth / Donau Pegelstand | 89.0 | Outdoor |
| `sensor.donauworth_donau_warnstufe` | Donauwörth / Donau Warnstufe | 0 | Outdoor |
| `sensor.e3_vitodens_300_0419_aussentemperatur` | E3 Vitodens 300 0419 Außentemperatur | 8.6 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_brenner_modulation` | E3 Vitodens 300 0419 Brennermodulation | 44.4 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_brennerbetriebsstunden` | E3 Vitodens 300 0419 Brennerbetriebsstunden | 35965 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_brennerstarts` | E3 Vitodens 300 0419 Brennerstarts | 34525 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_energieverbrauch_heute` | E3 Vitodens 300 0419 Stromverbrauch heute | 1.5 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_gasverbrauch_heizung_heute` | E3 Vitodens 300 0419 Heizung-Gasverbrauch heute | 8.5 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_gasverbrauch_heizung_heute_cost` | E3 vitodens 300 0419 gasverbrauch heizung heute Kosten | 0.0 |  |
| `sensor.e3_vitodens_300_0419_heizenergieverbrauch_heute` | E3 Vitodens 300 0419 Heizung-Stromverbrauch heute | 1.4 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_heizgasverbrauch_heute` | E3 Vitodens 300 0419 Heizung-Gasverbrauch heute | 8.5 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_kesselvorlauftemperatur` | E3 Vitodens 300 0419 Kesselvorlauftemperatur | 54.3 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_soll_modulation_der_internen_pumpe` | E3 Vitodens 300 0419 Soll-Modulation der internen Pumpe | 90.0 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_urlaub_beginn` | E3 Vitodens 300 0419 Urlaub - Beginn | unknown | Heizungsraum |
| `sensor.e3_vitodens_300_0419_urlaub_ende` | E3 Vitodens 300 0419 Urlaub - Ende | unknown | Heizungsraum |
| `sensor.e3_vitodens_300_0419_urlaub_zuhause_beginn` | E3 Vitodens 300 0419 Urlaub zuhause - Beginn | unknown | Heizungsraum |
| `sensor.e3_vitodens_300_0419_urlaub_zuhause_ende` | E3 Vitodens 300 0419 Urlaub zuhause - Ende | unknown | Heizungsraum |
| `sensor.e3_vitodens_300_0419_volumenstrom` | E3 Vitodens 300 0419 Volumenstrom | 0.983 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_vorlaufdruck` | E3 Vitodens 300 0419 Vorlaufdruck | 1.7 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_vorlauftemperatur` | E3 Vitodens 300 0419 Vorlauftemperatur | 54.3 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_vorlauftemperatur_2` | E3 Vitodens 300 0419 Vorlauftemperatur | 43.9 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_warmeerzeugung_fur_heizung_heute` | E3 Vitodens 300 0419 Wärmeerzeugung für Heizung heute | 90.0 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_warmeerzeugung_fur_warmwasser_heute` | E3 Vitodens 300 0419 Wärmeerzeugung für Warmwasser heute | 11.0 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_warmwasser_energieverbrauch_heute` | E3 Vitodens 300 0419 WW-Stromverbrauch heute | 0.1 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_warmwasser_gasverbrauch_heute` | E3 Vitodens 300 0419 WW-Gasverbrauch heute | 0.6 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_warmwassergasverbrauch_heute` | E3 Vitodens 300 0419 WW-Gasverbrauch heute | 0.6 | Heizungsraum |
| `sensor.e3_vitodens_300_0419_ww_speichertemperatur` | E3 Vitodens 300 0419 WW-Speichertemperatur | 57.9 | Heizungsraum |
| `sensor.e940_2797_00_audio_mode` | E940-2797-00 Audio mode | normal |  |
| `sensor.e940_2797_00_battery_level` | E940-2797-00 Battery level | 89 |  |
| `sensor.e940_2797_00_battery_state` | E940-2797-00 Battery state | discharging |  |
| `sensor.e940_2797_00_battery_temperature` | E940-2797-00 Battery temperature | 24.0 |  |
| `sensor.e940_2797_00_charger_type` | E940-2797-00 Charger type | none |  |
| `sensor.e940_2797_00_do_not_disturb_sensor` | E940-2797-00 Do Not Disturb sensor | off |  |
| `sensor.e940_2797_00_next_alarm` | E940-2797-00 Next alarm | unavailable |  |
| `sensor.eaton_akku_ladung` | UPS Batterie-Ladung | 100 | Gang |
| `sensor.eaton_alarme` | UPS Alarme | unknown | Gang |
| `sensor.eaton_ausgangsspannung` | UPS Ausgangsspannung | 230.0 | Gang |
| `sensor.eaton_last` | UPS Last | 10 | Gang |
| `sensor.eaton_status` | UPS Status | Online | Gang |
| `sensor.eaton_statusdaten` | UPS Statusdaten | OL | Gang |
| `sensor.electricity_maps_anteil_fossiler_brennstoffe_im_netz` | Electricity Maps Anteil fossiler Energieträger | 35.73 |  |
| `sensor.electricity_maps_co2_intensitat` | Electricity Maps CO₂-Intensität | 333.0 |  |
| `sensor.ffw_bertoldsheim_alarm` | FFW Bertoldsheim letzter Alarm | unknown |  |
| `sensor.ffw_bertoldsheim_fahrzeug_status_florian_bertoldsheim_14_1` | Status 14-1 | 2 |  |
| `sensor.ffw_bertoldsheim_fahrzeug_status_florian_bertoldsheim_46_1` | Status 46-1 | 2 |  |
| `sensor.freie_ortlfinger_str_1a_diesel` | Freie Ortlfinger Str.  1a Diesel | 2.149 | Car |
| `sensor.freie_ortlfinger_str_1a_super` | Freie Ortlfinger Str.  1a Super | 1.839 | Car |
| `sensor.freie_ortlfinger_str_1a_super_e10` | Freie Ortlfinger Str.  1a Super E10 | 1.809 | Car |
| `sensor.freie_tankstelle_bottcher_neuburger_str_22_diesel` | Freie Tankstelle Böttcher Neuburger Str.  22 Diesel | 2.079 | Car |
| `sensor.freie_tankstelle_bottcher_neuburger_str_22_super` | Freie Tankstelle Böttcher Neuburger Str.  22 Super | 1.799 | Car |
| `sensor.freie_tankstelle_bottcher_neuburger_str_22_super_e10` | Freie Tankstelle Böttcher Neuburger Str.  22 Super E10 | unavailable | Car |
| `sensor.fritz_dect_302_10_aktuelle_geplante_voreinstellung` | Heizkörper Aktuelle geplante Voreinstellung | unknown | Idas Zimmer |
| `sensor.fritz_dect_302_10_batterie` | Heizkörper Batterie | 100 | Idas Zimmer |
| `sensor.fritz_dect_302_10_eco_temperatur` | Heizkörper Eco-Temperatur | 20.0 | Idas Zimmer |
| `sensor.fritz_dect_302_10_komfort_temperatur` | Heizkörper Komfort-Temperatur | 20.0 | Idas Zimmer |
| `sensor.fritz_dect_302_10_nachste_geplante_anderungszeit` | Heizkörper Nächste geplante Änderungszeit | unknown | Idas Zimmer |
| `sensor.fritz_dect_302_10_nachste_geplante_temperatur` | Heizkörper Nächste geplante Temperatur | unknown | Idas Zimmer |
| `sensor.fritz_dect_302_10_nachste_geplante_voreinstellung` | Heizkörper Nächste geplante Voreinstellung | unknown | Idas Zimmer |
| `sensor.fritz_dect_302_7_aktuelle_geplante_voreinstellung` | Heizkörper rechts Aktuelle geplante Voreinstellung | unknown | Schlafzimmer |
| `sensor.fritz_dect_302_7_batterie` | Heizkörper rechts Batterie | 70 | Schlafzimmer |
| `sensor.fritz_dect_302_7_eco_temperatur` | Heizkörper rechts Eco-Temperatur | 20.0 | Schlafzimmer |
| `sensor.fritz_dect_302_7_komfort_temperatur` | Heizkörper rechts Komfort-Temperatur | 21.0 | Schlafzimmer |
| `sensor.fritz_dect_302_7_nachste_geplante_anderungszeit` | Heizkörper rechts Nächste geplante Änderungszeit | unknown | Schlafzimmer |
| `sensor.fritz_dect_302_7_nachste_geplante_temperatur` | Heizkörper rechts Nächste geplante Temperatur | unknown | Schlafzimmer |
| `sensor.fritz_dect_302_7_nachste_geplante_voreinstellung` | Heizkörper rechts Nächste geplante Voreinstellung | unknown | Schlafzimmer |
| `sensor.fritz_dect_302_8_aktuelle_geplante_voreinstellung` | Heizkörper links Aktuelle geplante Voreinstellung | unknown | Schlafzimmer |
| `sensor.fritz_dect_302_8_batterie` | Heizkörper links Batterie | 90 | Schlafzimmer |
| `sensor.fritz_dect_302_8_eco_temperatur` | Heizkörper links Eco-Temperatur | 20.0 | Schlafzimmer |
| `sensor.fritz_dect_302_8_komfort_temperatur` | Heizkörper links Komfort-Temperatur | 21.0 | Schlafzimmer |
| `sensor.fritz_dect_302_8_nachste_geplante_anderungszeit` | Heizkörper links Nächste geplante Änderungszeit | unknown | Schlafzimmer |
| `sensor.fritz_dect_302_8_nachste_geplante_temperatur` | Heizkörper links Nächste geplante Temperatur | unknown | Schlafzimmer |
| `sensor.fritz_dect_302_8_nachste_geplante_voreinstellung` | Heizkörper links Nächste geplante Voreinstellung | unknown | Schlafzimmer |
| `sensor.fritz_dect_302_9_aktuelle_geplante_voreinstellung` | Heizkörper Aktuelle geplante Voreinstellung | unknown | Lenas Zimmer |
| `sensor.fritz_dect_302_9_batterie` | Heizkörper Batterie | 60 | Lenas Zimmer |
| `sensor.fritz_dect_302_9_eco_temperatur` | Heizkörper Eco-Temperatur | 21.0 | Lenas Zimmer |
| `sensor.fritz_dect_302_9_komfort_temperatur` | Heizkörper Komfort-Temperatur | 21.0 | Lenas Zimmer |
| `sensor.fritz_dect_302_9_nachste_geplante_anderungszeit` | Heizkörper Nächste geplante Änderungszeit | unknown | Lenas Zimmer |
| `sensor.fritz_dect_302_9_nachste_geplante_temperatur` | Heizkörper Nächste geplante Temperatur | unknown | Lenas Zimmer |
| `sensor.fritz_dect_302_9_nachste_geplante_voreinstellung` | Heizkörper Nächste geplante Voreinstellung | unknown | Lenas Zimmer |
| `sensor.fritz_dect_350_13_batterie` | Fenster Batterie | 90 | Schlafzimmer |
| `sensor.fritz_dect_350_14_batterie` | Fenster Batterie | 100 | Lenas Zimmer |
| `sensor.fritz_dect_350_6_batterie` | Fenster Batterie | 90 | Bad |
| `sensor.fritz_repeater_3000_cpu_temperatur` | FRITZ!Repeater 3000 CPU-Temperatur | 62 |  |
| `sensor.fritz_repeater_3000_letzter_neustart` | FRITZ!Repeater 3000 Betriebszeit | 2026-06-25T23:59:34+00:00 |  |
| `sensor.fritz_smart_energy_250_11_energie` | Stromzähler Energie | 14144.0 |  |
| `sensor.fritz_smart_energy_250_11_energie_cost` | Fritz smart energy 250 11 energie Kosten | 4.2132 |  |
| `sensor.fritz_smart_energy_250_11_leistung` | Stromzähler Leistung | unknown |  |
| `sensor.fritz_smart_energy_250_11_spannung` | Stromzähler Spannung | unknown |  |
| `sensor.fritz_smart_energy_250_11_stromstarke` | Stromzähler Stromstärke | unknown |  |
| `sensor.fritz_smart_energy_250_batterie` | Stromzähler Batterie | 40 |  |
| `sensor.gang_basisstation_safe_mode` | Basisstation Sicherheitsmodus | Disarmed | Gang |
| `sensor.gang_basisstation_zone_name` | Basisstation Gerätezeitzone |  | Gang |
| `sensor.gang_gang_last_self_test` | Thermometer Gerätetestergebnis | not_run | Gang |
| `sensor.gang_gang_last_self_test_time` | Thermometer Gerätetestzeit | unknown | Gang |
| `sensor.gang_gang_report_time` | Thermometer Meldezeit | 2026-12-16T08:11:11+00:00 | Gang |
| `sensor.gang_rm_1_og_gang_device_status` | Rauchmelder Gerätestatus | normal | Gang |
| `sensor.gang_rm_1_og_gang_last_self_test` | Rauchmelder Gerätetestergebnis | not_run | Gang |
| `sensor.gang_rm_1_og_gang_last_self_test_time` | Rauchmelder Gerätetestzeit | unknown | Gang |
| `sensor.gang_rm_1_og_gang_report_time` | Rauchmelder Meldezeit | 2026-11-23T11:16:04+00:00 | Gang |
| `sensor.gang_rm_eg_gang_device_status` | Rauchmelder Erdgeschoß Gerätestatus | normal |  |
| `sensor.gang_rm_eg_gang_last_self_test` | Rauchmelder Erdgeschoß Gerätetestergebnis | not_run |  |
| `sensor.gang_rm_eg_gang_last_self_test_time` | Rauchmelder Erdgeschoß Gerätetestzeit | unknown |  |
| `sensor.gang_rm_eg_gang_report_time` | Rauchmelder Erdgeschoß Meldezeit | 2026-11-23T11:16:03+00:00 |  |
| `sensor.gang_server_automatische_abschaltung_um` | Server Automatische Abschaltung um | unknown | Gang |
| `sensor.gang_server_der_verbrauch_dieses_monats` | Server Der Verbrauch dieses Monats | 26.297 | Gang |
| `sensor.gang_server_derzeitiger_verbrauch` | Server Derzeitiger Verbrauch | 83.4 | Gang |
| `sensor.gang_server_heutiger_verbrauch` | Server Heutiger Verbrauch | 0.672 | Gang |
| `sensor.gang_server_signalpegel` | Server Signalpegel | 2 | Gang |
| `sensor.gang_server_spannung` | Server Spannung | 230.4 | Gang |
| `sensor.gang_server_stromstarke` | Server Stromstärke | 0.44 | Gang |
| `sensor.gemeinde_rennertshofen_aktuelle_warnstufe` | Gemeinde Rennertshofen Aktuelle Warnstufe | 1 |  |
| `sensor.gemeinde_rennertshofen_vorwarnstufe` | Gemeinde Rennertshofen Vorwarnstufe | 0 |  |
| `sensor.geschirrspuler_betriebszustand` | Geschirrspüler Betriebszustand | ready | Küche |
| `sensor.geschirrspuler_programm_endzeit` | Geschirrspüler Programm-Endzeit | unavailable | Küche |
| `sensor.geschirrspuler_programm_fortschritt` | Geschirrspüler Programm-Fortschritt | unavailable | Küche |
| `sensor.geschirrspuler_tur` | Geschirrspüler Tür | closed | Küche |
| `sensor.home_buttons_8b9583_battery` | Home Buttons 8B9583 Battery | 61 | Wohnzimmer |
| `sensor.home_buttons_8b9583_humidity` | Home Buttons 8B9583 Humidity | 58.63 | Wohnzimmer |
| `sensor.home_buttons_8b9583_temperature` | Home Buttons 8B9583 Temperature | 21.92 | Wohnzimmer |
| `sensor.hub_3_cd_lichtstarke` | Hub 3 CD Lichtstärke | 3 | Büro |
| `sensor.hub_3_cd_luftfeuchtigkeit` | Hub 3 CD Luftfeuchtigkeit | 58 | Büro |
| `sensor.hub_3_cd_temperatur` | Hub 3 CD Temperatur | 21 | Büro |
| `sensor.idas_zimmer_lampe_1_leistung` | Idas Zimmer Lampe 1 Leistung | unavailable | Idas Zimmer |
| `sensor.internetgatewaydevicev2_rainbowbridge_kib_s_received` | rainbowBridge Downloadgeschwindigkeit | 1274.43063470557 |  |
| `sensor.internetgatewaydevicev2_rainbowbridge_kib_s_sent` | rainbowBridge Uploadgeschwindigkeit | 61.9665269954719 |  |
| `sensor.kamera_stall_kalbebucht_callbackurl` | kamera-stall-kalbebucht Callback url |  | Stall |
| `sensor.kamera_stall_kalbebucht_status` | kamera-stall-kalbebucht Status | Online | Stall |
| `sensor.kamera_stall_kalbebucht_storageused` | kamera-stall-kalbebucht Storage used | 73 | Stall |
| `sensor.kinderzimmer_temperatur` | Heizkörper Temperatur | 20.5 | Idas Zimmer |
| `sensor.kt960_battery_level` | KT960 Battery level | 1 |  |
| `sensor.kt960_battery_level_2` | KT960 Battery level | 1 |  |
| `sensor.kt960_battery_state` | KT960 Battery state | not_charging |  |
| `sensor.kt960_battery_state_2` | KT960 Battery state | not_charging |  |
| `sensor.kt960_charger_type` | KT960 Charger type | none |  |
| `sensor.kt960_charger_type_2` | KT960 Charger type | none |  |
| `sensor.kuche_backofen_laufzeit_des_programms` | Backofen Laufzeit des Programms | unavailable | Küche |
| `sensor.lenas_zimmer_temperatur` | Heizkörper Temperatur | 23.5 | Lenas Zimmer |
| `sensor.listenbrainz_triantium_total_listens` | ListenBrainz triantium Total Listens | 141775 | Cloud |
| `sensor.manuel_nach_hause` | Waze Manuel nach Hause | 0.0333333333333333 | Outdoor |
| `sensor.meter_pro_co2_monitor_2f_batterie` | CO2 Batterie | 39 | Wohnzimmer |
| `sensor.meter_pro_co2_monitor_2f_kohlendioxid` | CO2 Kohlendioxid | 2366 | Wohnzimmer |
| `sensor.meter_pro_co2_monitor_2f_luftfeuchtigkeit` | CO2 Luftfeuchtigkeit | 56 | Wohnzimmer |
| `sensor.meter_pro_co2_monitor_2f_temperatur` | CO2 Temperatur | 21.8 | Wohnzimmer |
| `sensor.neuburg_donau_abfluss` | Neuburg / Donau Abfluss | 234.0 | Outdoor |
| `sensor.neuburg_donau_pegelstand` | Neuburg / Donau Pegelstand | 201.0 | Outdoor |
| `sensor.neuburg_donau_warnstufe` | Neuburg / Donau Warnstufe | 0 | Outdoor |
| `sensor.nothing_battery_level` | nothing Battery level | 72 |  |
| `sensor.nothing_battery_state` | nothing Battery state | discharging |  |
| `sensor.nothing_charger_type` | nothing Charger type | none |  |
| `sensor.nothing_do_not_disturb_sensor` | nothing Do Not Disturb sensor | off |  |
| `sensor.nothing_media_session` | nothing Media session | None |  |
| `sensor.openweathermap_cloud_coverage` | OpenWeatherMap Bewölkung | 100 | Outdoor |
| `sensor.openweathermap_condition` | OpenWeatherMap Bedingung | fog | Outdoor |
| `sensor.openweathermap_dew_point` | OpenWeatherMap Taupunkt-Temperatur | -0.97 | Outdoor |
| `sensor.openweathermap_feels_like_temperature` | OpenWeatherMap Gefühlte Temperatur | -1.92 | Outdoor |
| `sensor.openweathermap_forecast_cloud_coverage` | OpenWeatherMap Forecast Cloud coverage | unavailable | Outdoor |
| `sensor.openweathermap_forecast_condition` | OpenWeatherMap Forecast Condition | unavailable | Outdoor |
| `sensor.openweathermap_forecast_precipitation` | OpenWeatherMap Forecast Precipitation | unavailable | Outdoor |
| `sensor.openweathermap_forecast_precipitation_probability` | OpenWeatherMap Forecast Precipitation probability | unavailable | Outdoor |
| `sensor.openweathermap_forecast_pressure` | OpenWeatherMap Forecast Pressure | unavailable | Outdoor |
| `sensor.openweathermap_forecast_temperature` | OpenWeatherMap Forecast Temperature | unavailable | Outdoor |
| `sensor.openweathermap_forecast_temperature_low` | OpenWeatherMap Forecast Temperature Low | unavailable | Outdoor |
| `sensor.openweathermap_forecast_time` | OpenWeatherMap Forecast Time | unavailable | Outdoor |
| `sensor.openweathermap_forecast_wind_bearing` | OpenWeatherMap Forecast Wind bearing | unavailable | Outdoor |
| `sensor.openweathermap_forecast_wind_speed` | OpenWeatherMap Forecast Wind speed | unavailable | Outdoor |
| `sensor.openweathermap_humidity` | OpenWeatherMap Luftfeuchtigkeit | 93 | Outdoor |
| `sensor.openweathermap_precipitation_kind` | OpenWeatherMap Niederschlagsart | None | Outdoor |
| `sensor.openweathermap_pressure` | OpenWeatherMap Druck | 1027 | Outdoor |
| `sensor.openweathermap_rain` | OpenWeatherMap Regenintensität | 0 | Outdoor |
| `sensor.openweathermap_snow` | OpenWeatherMap Schneeintensität | 0 | Outdoor |
| `sensor.openweathermap_temperature` | OpenWeatherMap Temperatur | -0.09 | Outdoor |
| `sensor.openweathermap_uv_index` | OpenWeatherMap UV-Index | 0.13 | Outdoor |
| `sensor.openweathermap_visibility` | OpenWeatherMap Sichtweite | 200 | Outdoor |
| `sensor.openweathermap_weather` | OpenWeatherMap Wetter | fog | Outdoor |
| `sensor.openweathermap_weather_code` | OpenWeatherMap Wetter-Code | 741 | Outdoor |
| `sensor.openweathermap_wind_bearing` | OpenWeatherMap Windrichtung | 230 | Outdoor |
| `sensor.openweathermap_wind_gust` | OpenWeatherMap Windböengeschwindigkeit | unknown | Outdoor |
| `sensor.openweathermap_wind_speed` | OpenWeatherMap Windgeschwindigkeit | 5.544 | Outdoor |
| `sensor.rainbowbridge_cpu_temperatur` | rainbowBridge CPU-Temperatur | 62 |  |
| `sensor.rainbowbridge_download_durchsatz` | rainbowBridge Download-Durchsatz | 1897.2 |  |
| `sensor.rainbowbridge_externe_ip` | rainbowBridge Externe IP | 79.212.160.47 |  |
| `sensor.rainbowbridge_externe_ip_2` | rainbowBridge Externe IP | 79.212.160.47 |  |
| `sensor.rainbowbridge_externe_ipv6` | rainbowBridge Externe IPv6 | 2003:d6:7ff:11c7:cece:1eff:fead:4e75 |  |
| `sensor.rainbowbridge_gb_empfangen` | rainbowBridge GB empfangen | 106.4 |  |
| `sensor.rainbowbridge_gb_gesendet` | rainbowBridge GB gesendet | 8.8 |  |
| `sensor.rainbowbridge_letzter_neustart` | rainbowBridge Betriebszeit | 2026-12-13T00:28:17+00:00 |  |
| `sensor.rainbowbridge_link_download_durchsatz` | rainbowBridge Link-Download-Durchsatz | 66322.0 |  |
| `sensor.rainbowbridge_link_download_leistungsdampfung` | rainbowBridge Download-Leitungsdämpfung | 21.0 |  |
| `sensor.rainbowbridge_link_upload_durchsatz` | rainbowBridge Link-Upload-Durchsatz | 20399.0 |  |
| `sensor.rainbowbridge_link_upload_leistungsdampfung` | rainbowBridge Upload-Leitungsdämpfung | 29.0 |  |
| `sensor.rainbowbridge_maximaler_download_durchsatz_der_verbindung` | rainbowBridge Maximaler Download-Durchsatz der Verbindung | 58163.0 |  |
| `sensor.rainbowbridge_maximaler_upload_durchsatz_der_verbindung` | rainbowBridge Maximaler Upload-Durchsatz der Verbindung | 19404.0 |  |
| `sensor.rainbowbridge_rauschabstand_zum_link_download` | rainbowBridge Link-Download-Rauschabstand | 8.0 |  |
| `sensor.rainbowbridge_rauschabstand_zum_link_upload` | rainbowBridge Link-Upload-Rauschabstand | 7.0 |  |
| `sensor.rainbowbridge_upload_durchsatz` | rainbowBridge Upload-Durchsatz | 89.0 |  |
| `sensor.rainbowbridge_verbindungsverfugbarkeit` | rainbowBridge Verbindungsverfügbarkeit | 2026-12-16T06:25:48+00:00 |  |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_absender_1` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Absender 1 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_absender_2` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Absender 2 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_absender_3` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Absender 3 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_absender_4` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Absender 4 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_absender_5` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Absender 5 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_betroffene_regionen_1` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Betroffene Regionen 1 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_betroffene_regionen_2` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Betroffene Regionen 2 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_betroffene_regionen_3` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Betroffene Regionen 3 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_betroffene_regionen_4` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Betroffene Regionen 4 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_betroffene_regionen_5` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Betroffene Regionen 5 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_schweregrad_1` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Schweregrad 1 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_schweregrad_2` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Schweregrad 2 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_schweregrad_3` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Schweregrad 3 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_schweregrad_4` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Schweregrad 4 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_schweregrad_5` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Schweregrad 5 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_uberschrift_1` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Überschrift 1 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_uberschrift_2` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Überschrift 2 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_uberschrift_3` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Überschrift 3 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_uberschrift_4` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Überschrift 4 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_uberschrift_5` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Überschrift 5 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_weitere_informationen_url_1` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Weitere Informationen (URL) 1 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_weitere_informationen_url_2` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Weitere Informationen (URL) 2 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_weitere_informationen_url_3` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Weitere Informationen (URL) 3 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_weitere_informationen_url_4` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Weitere Informationen (URL) 4 | unavailable | Outdoor |
| `sensor.rennertshofen_m_neuburg_schrobenhausen_bayern_weitere_informationen_url_5` | Rennertshofen, M (Neuburg-Schrobenhausen - Bayern) Weitere Informationen (URL) 5 | unavailable | Outdoor |
| `sensor.rennertshofen_ussel_abfluss` | Rennertshofen / Ussel Abfluss | 1.26 | Outdoor |
| `sensor.rennertshofen_ussel_pegelstand` | Rennertshofen / Ussel Pegelstand | 74.0 | Outdoor |
| `sensor.rm_1_og_gang_batterie` | Rauchmelder Batterie | 100 | Gang |
| `sensor.rm_1_og_gang_rf_level` | Rauchmelder Signalstärke | good | Gang |
| `sensor.rm_eg_gang_batterie` | Rauchmelder Erdgeschoß Batterie | 100 |  |
| `sensor.rm_eg_gang_rf_level` | Rauchmelder Erdgeschoß Signalstärke | good |  |
| `sensor.rm_keller_batterie` | Rauchmelder Batterie | 100 | Heizungsraum |
| `sensor.rm_keller_device_status` | Rauchmelder Gerätestatus | normal | Heizungsraum |
| `sensor.rm_keller_last_self_test` | Rauchmelder Gerätetestergebnis | not_run | Heizungsraum |
| `sensor.rm_keller_last_self_test_time` | Rauchmelder Gerätetestzeit | unknown | Heizungsraum |
| `sensor.rm_keller_report_time` | Rauchmelder Meldezeit | 2026-11-23T11:16:05+00:00 | Heizungsraum |
| `sensor.rm_keller_rf_level` | Rauchmelder Signalstärke | good | Heizungsraum |
| `sensor.rm_treppenhaus_batterie` | Rauchmelder Batterie | 100 | Dachgeschoss |
| `sensor.rm_treppenhaus_rf_level` | Rauchmelder Signalstärke | good | Dachgeschoss |
| `sensor.schlachtraum_3d_drucker_automatische_abschaltung_um` | 3D-Drucker Automatische Abschaltung um | unknown | Schlachtraum |
| `sensor.schlachtraum_3d_drucker_der_verbrauch_dieses_monats` | 3D-Drucker Der Verbrauch dieses Monats | 3.031 | Schlachtraum |
| `sensor.schlachtraum_3d_drucker_derzeitiger_verbrauch` | 3D-Drucker Derzeitiger Verbrauch | 0.0 | Schlachtraum |
| `sensor.schlachtraum_3d_drucker_heutiger_verbrauch` | 3D-Drucker Heutiger Verbrauch | 0.0 | Schlachtraum |
| `sensor.schlachtraum_3d_drucker_signalpegel` | 3D-Drucker Signalpegel | 1 | Schlachtraum |
| `sensor.schlachtraum_3d_drucker_spannung` | 3D-Drucker Spannung | 230.9 | Schlachtraum |
| `sensor.schlachtraum_3d_drucker_stromstarke` | 3D-Drucker Stromstärke | 0.0 | Schlachtraum |
| `sensor.schlachtraum_temperatur` | Heizkörper Temperatur | 16.0 | Schlachtraum |
| `sensor.schlafzimmer_aktuelle_geplante_voreinstellung` | Heizkörper Aktuelle geplante Voreinstellung | unknown | Schlachtraum |
| `sensor.schlafzimmer_aktuelle_geplante_voreinstellung_2` | Heizkörper Aktuelle geplante Voreinstellung | unknown | Schlafzimmer |
| `sensor.schlafzimmer_batterie` | Heizkörper Batterie | 40 | Schlachtraum |
| `sensor.schlafzimmer_eco_temperatur` | Heizkörper Eco-Temperatur | 8.0 | Schlachtraum |
| `sensor.schlafzimmer_eco_temperatur_2` | Heizkörper Eco-Temperatur | 20.0 | Schlafzimmer |
| `sensor.schlafzimmer_komfort_temperatur` | Heizkörper Komfort-Temperatur | 8.0 | Schlachtraum |
| `sensor.schlafzimmer_komfort_temperatur_2` | Heizkörper Komfort-Temperatur | 21.0 | Schlafzimmer |
| `sensor.schlafzimmer_links_temperatur` | Heizkörper links Temperatur | 20.5 | Schlafzimmer |
| `sensor.schlafzimmer_nachste_geplante_anderungszeit` | Heizkörper Nächste geplante Änderungszeit | unknown | Schlachtraum |
| `sensor.schlafzimmer_nachste_geplante_anderungszeit_2` | Heizkörper Nächste geplante Änderungszeit | unknown | Schlafzimmer |
| `sensor.schlafzimmer_nachste_geplante_temperatur` | Heizkörper Nächste geplante Temperatur | unknown | Schlachtraum |
| `sensor.schlafzimmer_nachste_geplante_temperatur_2` | Heizkörper Nächste geplante Temperatur | unknown | Schlafzimmer |
| `sensor.schlafzimmer_nachste_geplante_voreinstellung` | Heizkörper Nächste geplante Voreinstellung | unknown | Schlachtraum |
| `sensor.schlafzimmer_nachste_geplante_voreinstellung_2` | Heizkörper Nächste geplante Voreinstellung | unknown | Schlafzimmer |
| `sensor.schlafzimmer_rechts_temperatur` | Heizkörper rechts Temperatur | 20.5 | Schlafzimmer |
| `sensor.sensor_bad_batterie` | Thermometer Batterie | 100 | Bad |
| `sensor.sensor_bad_luftfeuchtigkeit` | Thermometer Luftfeuchtigkeit | 68 | Bad |
| `sensor.sensor_bad_temperatur` | Thermometer Temperatur | 24.8 | Bad |
| `sensor.sensor_gang_batterie` | Thermometer Batterie | 100 | Gang |
| `sensor.sensor_gang_luftfeuchtigkeit` | Thermometer Luftfeuchtigkeit | 54 | Gang |
| `sensor.sensor_gang_temperatur` | Thermometer Temperatur | 23.6 | Gang |
| `sensor.sensor_ida_batterie` | Thermometer Batterie | 100 | Idas Zimmer |
| `sensor.sensor_ida_luftfeuchtigkeit` | Thermometer Luftfeuchtigkeit | 60 | Idas Zimmer |
| `sensor.sensor_ida_temperatur` | Thermometer Temperatur | 21.8 | Idas Zimmer |
| `sensor.sensor_lena_batterie` | CO2 Batterie | 100 | Lenas Zimmer |
| `sensor.sensor_lena_kohlendioxid` | CO2 Kohlendioxid | 4142 | Lenas Zimmer |
| `sensor.sensor_lena_luftfeuchtigkeit` | CO2 Luftfeuchtigkeit | 61 | Lenas Zimmer |
| `sensor.sensor_lena_temperatur` | CO2 Temperatur | 22.8 | Lenas Zimmer |
| `sensor.sensor_schlafzimmer_batterie` | CO2 Batterie | 100 | Schlafzimmer |
| `sensor.sensor_schlafzimmer_kohlendioxid` | CO2 Kohlendioxid | 3947 | Schlafzimmer |
| `sensor.sensor_schlafzimmer_luftfeuchtigkeit` | CO2 Luftfeuchtigkeit | 63 | Schlafzimmer |
| `sensor.sensor_schlafzimmer_temperatur` | CO2 Temperatur | 21.4 | Schlafzimmer |
| `sensor.sensor_speiss_batterie` | Thermometer Batterie | 100 | Speiß |
| `sensor.sensor_speiss_luftfeuchtigkeit` | Thermometer Luftfeuchtigkeit | 54 | Speiß |
| `sensor.sensor_speiss_temperatur` | Thermometer Temperatur | 17.6 | Speiß |
| `sensor.shell_neuhofweg_diesel` | Shell Neuhofweg  Diesel | 2.039 | Car |
| `sensor.shell_neuhofweg_super` | Shell Neuhofweg  Super | 1.809 | Car |
| `sensor.shell_neuhofweg_super_e10` | Shell Neuhofweg  Super E10 | 1.749 | Car |
| `sensor.speiss_gefriertruhe_automatische_abschaltung_um` | Gefriertruhe Automatische Abschaltung um | unknown | Speiß |
| `sensor.speiss_gefriertruhe_der_verbrauch_dieses_monats` | Gefriertruhe Der Verbrauch dieses Monats | 4.724 | Speiß |
| `sensor.speiss_gefriertruhe_derzeitiger_verbrauch` | Gefriertruhe Derzeitiger Verbrauch | 0.0 | Speiß |
| `sensor.speiss_gefriertruhe_heutiger_verbrauch` | Gefriertruhe Heutiger Verbrauch | 0.121 | Speiß |
| `sensor.speiss_gefriertruhe_signalpegel` | Gefriertruhe Signalpegel | 1 | Speiß |
| `sensor.speiss_gefriertruhe_spannung` | Gefriertruhe Spannung | 231.2 | Speiß |
| `sensor.speiss_gefriertruhe_stromstarke` | Gefriertruhe Stromstärke | 0.0 | Speiß |
| `sensor.speiss_raumluftentfeuchter_automatische_abschaltung_um` | Raumluftentfeuchter Automatische Abschaltung um | unknown | Speiß |
| `sensor.speiss_raumluftentfeuchter_der_verbrauch_dieses_monats` | Raumluftentfeuchter Der Verbrauch dieses Monats | 33.481 | Speiß |
| `sensor.speiss_raumluftentfeuchter_derzeitiger_verbrauch` | Raumluftentfeuchter Derzeitiger Verbrauch | 140.8 | Speiß |
| `sensor.speiss_raumluftentfeuchter_heutiger_verbrauch` | Raumluftentfeuchter Heutiger Verbrauch | 0.75 | Speiß |
| `sensor.speiss_raumluftentfeuchter_signalpegel` | Raumluftentfeuchter Signalpegel | 1 | Speiß |
| `sensor.speiss_raumluftentfeuchter_spannung` | Raumluftentfeuchter Spannung | 230.5 | Speiß |
| `sensor.speiss_raumluftentfeuchter_stromstarke` | Raumluftentfeuchter Stromstärke | 1.16 | Speiß |
| `sensor.steam_76561197998950202` | triantium | offline | Cloud |
| `sensor.sun_next_dawn` | Sonne Nächste Morgendämmerung | 2026-12-17T06:21:32+00:00 |  |
| `sensor.sun_next_dusk` | Sonne Nächste Abenddämmerung | 2026-12-16T16:02:08+00:00 |  |
| `sensor.sun_next_midnight` | Sonne Nächste Mitternacht | 2026-12-16T23:12:02+00:00 |  |
| `sensor.sun_next_noon` | Sonne Nächster Höchststand | 2026-12-16T11:11:18+00:00 |  |
| `sensor.sun_next_rising` | Sonne Nächster Aufgang | 2026-12-17T07:00:14+00:00 |  |
| `sensor.sun_next_setting` | Sonne Nächster Untergang | 2026-12-16T15:23:27+00:00 |  |
| `sensor.th_aussen_batterie` | Thermometer Batterie | 100 | Outdoor |
| `sensor.th_aussen_luftfeuchtigkeit` | Thermometer Luftfeuchtigkeit | 99.2 | Outdoor |
| `sensor.th_aussen_rf_level` | Thermometer Signalstärke | good | Outdoor |
| `sensor.th_aussen_temperatur` | Thermometer Temperatur | 1.5 | Outdoor |
| `sensor.th_bad_batterie` | Thermometer Batterie | 0 | Speiß |
| `sensor.th_bad_luftfeuchtigkeit` | Thermometer Luftfeuchtigkeit | 58.4 | Speiß |
| `sensor.th_bad_rf_level` | Thermometer Signalstärke | good | Speiß |
| `sensor.th_bad_temperatur` | Thermometer Temperatur | 17.8 | Speiß |
| `sensor.th_gang_batterie` | Thermometer Batterie | 100 | Gang |
| `sensor.th_gang_luftfeuchtigkeit` | Thermometer Luftfeuchtigkeit | 51.2 | Gang |
| `sensor.th_gang_rf_level` | Thermometer Signalstärke | good | Gang |
| `sensor.th_gang_temperatur` | Thermometer Temperatur | 24.1 | Gang |
| `sensor.ts_karmann_tanken_mehr_donauworther_str_40_diesel` | TS Karmann tanken & mehr Donauwörther Str. 40 Diesel | 2.138 | Car |
| `sensor.ts_karmann_tanken_mehr_donauworther_str_40_super` | TS Karmann tanken & mehr Donauwörther Str. 40 Super | 1.818 | Car |
| `sensor.ts_karmann_tanken_mehr_donauworther_str_40_super_e10` | TS Karmann tanken & mehr Donauwörther Str. 40 Super E10 | 1.788 | Car |
| `sensor.u11_battery_level` | U11 Battery level | 55 |  |
| `sensor.u11_battery_state` | U11 Battery state | discharging |  |
| `sensor.u11_charger_type` | U11 Charger type | none |  |
| `sensor.waschraum_trockner_automatische_abschaltung_um` | Trockner Automatische Abschaltung um | unknown | Waschraum |
| `sensor.waschraum_trockner_der_verbrauch_dieses_monats` | Trockner Der Verbrauch dieses Monats | 70.227 | Waschraum |
| `sensor.waschraum_trockner_derzeitiger_verbrauch` | Trockner Derzeitiger Verbrauch | 2.1 | Waschraum |
| `sensor.waschraum_trockner_heutiger_verbrauch` | Trockner Heutiger Verbrauch | 0.019 | Waschraum |
| `sensor.waschraum_trockner_signalpegel` | Trockner Signalpegel | 2 | Waschraum |
| `sensor.waschraum_trockner_spannung` | Trockner Spannung | 231.3 | Waschraum |
| `sensor.waschraum_trockner_stromstarke` | Trockner Stromstärke | 0.03 | Waschraum |
| `sensor.waschraum_waschmaschine_automatische_abschaltung_um` | Waschmaschine Automatische Abschaltung um | unknown | Waschraum |
| `sensor.waschraum_waschmaschine_der_verbrauch_dieses_monats` | Waschmaschine Der Verbrauch dieses Monats | 11.734 | Waschraum |
| `sensor.waschraum_waschmaschine_derzeitiger_verbrauch` | Waschmaschine Derzeitiger Verbrauch | 0.0 | Waschraum |
| `sensor.waschraum_waschmaschine_heutiger_verbrauch` | Waschmaschine Heutiger Verbrauch | 0.0 | Waschraum |
| `sensor.waschraum_waschmaschine_signalpegel` | Waschmaschine Signalpegel | 2 | Waschraum |
| `sensor.waschraum_waschmaschine_spannung` | Waschmaschine Spannung | 234.4 | Waschraum |
| `sensor.waschraum_waschmaschine_stromstarke` | Waschmaschine Stromstärke | 0.0 | Waschraum |
| `sensor.wassermelder_batterie` | Wassermelder Batterie | 100 | Bad |
| `sensor.wassermelder_kuche_batterie` | Wassermelder Batterie | 100 | Küche |
| `sensor.wassermelder_kuche_last_self_test` | Wassermelder Gerätetestergebnis | not_run | Küche |
| `sensor.wassermelder_kuche_last_self_test_time` | Wassermelder Gerätetestzeit | unknown | Küche |
| `sensor.wassermelder_kuche_report_time` | Wassermelder Meldezeit | 2026-11-23T11:16:08+00:00 | Küche |
| `sensor.wassermelder_kuche_rf_level` | Wassermelder Signalstärke | good | Küche |
| `sensor.wassermelder_kuche_silence_time` | Wassermelder Stummschaltdauer | 0 | Küche |
| `sensor.wassermelder_last_self_test` | Wassermelder Gerätetestergebnis | not_run | Bad |
| `sensor.wassermelder_last_self_test_time` | Wassermelder Gerätetestzeit | unknown | Bad |
| `sensor.wassermelder_report_time` | Wassermelder Meldezeit | 2026-11-23T11:16:07+00:00 | Bad |
| `sensor.wassermelder_rf_level` | Wassermelder Signalstärke | good | Bad |
| `sensor.wassermelder_silence_time` | Wassermelder Stummschaltdauer | 0 | Bad |
| `sensor.waze_14_1_ins_feuerwehrhaus` | Waze 14-1 ins Feuerwehrhaus | 0.0 | Outdoor |
| `sensor.waze_manuel_ins_feuerwehrhaus` | Waze Manuel ins Feuerwehrhaus | 1.08333333333333 |  |
| `sensor.waze_travel_time` | Waze 46-1 ins Feuerwehrhaus | 0.0 | Outdoor |
| `sensor.idas_zimmer_lampe_2_leistung` | Idas Zimmer Lampe 2 Leistung | unavailable | Idas Zimmer |
| `sensor.idas_zimmer_lampe_3_leistung` | Idas Zimmer Lampe 3 Leistung | unavailable | Idas Zimmer |
| `sensor.idas_zimmer_lampe_4_leistung` | Idas Zimmer Lampe 4 Leistung | unavailable | Idas Zimmer |
| `sensor.gang_lampe_2_leistung` | Gang Lampe 2 Leistung | unknown | Gang |
| `sensor.arbeitszimmer_lampe_leistung` | Arbeitszimmer Lampe Leistung | unavailable | Büro |
| `sensor.gang_lampe_1_leistung` | Gang Lampe 1 Leistung | unknown | Gang |
| `sensor.schlafzimmer_nachttischlampe_manuela_leistung` | Schlafzimmer Nachttischlampe Manuela Leistung | unknown | Schlafzimmer |
| `sensor.schlafzimmer_nachttischlampe_manuel_leistung` | Schlafzimmer Nachttischlampe Manuel Leistung | unknown | Schlafzimmer |
| `sensor.workshop_eaton_steckdose_powershare_outlet_1_beschreibung` | UPS Steckdose PowerShare Outlet 1 Beschreibung | PowerShare Outlet 1 | Gang |
| `sensor.workshop_eaton_steckdose_powershare_outlet_2_beschreibung` | UPS Steckdose PowerShare Outlet 2 Beschreibung | PowerShare Outlet 2 | Gang |
| `sensor.workshop_rm_treppenhaus_device_status` | Rauchmelder Gerätestatus | normal | Dachgeschoss |
| `sensor.workshop_rm_treppenhaus_last_self_test` | Rauchmelder Gerätetestergebnis | not_run | Dachgeschoss |
| `sensor.workshop_rm_treppenhaus_last_self_test_time` | Rauchmelder Gerätetestzeit | unknown | Dachgeschoss |
| `sensor.workshop_rm_treppenhaus_report_time` | Rauchmelder Meldezeit | 2026-11-23T11:16:05+00:00 | Dachgeschoss |

## siren (1)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `siren.kamera_stall_kalbebucht_siren` | kamera-stall-kalbebucht Activate siren | off | Stall |

## stt (2)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `stt.faster_whisper` | faster-whisper | 2026-12-15T15:35:24.001558+00:00 |  |
| `stt.home_assistant_cloud` | Home Assistant Link | unknown |  |

## sun (1)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `sun.sun` | Sun | above_horizon |  |

## switch (157)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `switch.a25_von_manu_internetzugang` | A25-von-Manu Internetzugang | on |  |
| `switch.a25_von_manu_internetzugang_5` | A25-von-Manu Internetzugang | unavailable |  |
| `switch.a26_von_thomas_internetzugang` | A26-von-Thomas Internetzugang | on |  |
| `switch.amazon_0924a7a70_internet_access` | amazon-0924a7a70 Internetzugang | on |  |
| `switch.amazon_5c9d99c9e658c4bd_internet_access` | amazon-5c9d99c9e658c4bd Internetzugang | on |  |
| `switch.amazon_875e8d707_internet_access` | amazon-875e8d707 Internetzugang | on |  |
| `switch.android_internet_access_3` | fed9572d-499b-d97f-df57-2fdef6b60564 Internetzugang | on |  |
| `switch.aussen_alarm_enabled` | Thermometer Alarm aktiviert | off | Outdoor |
| `switch.aussen_continued_alarm` | Thermometer Fortgesetzter Alarm | off | Outdoor |
| `switch.avm1220_b87398a_internet_access` | AVM1220-b87398a Internet Access | unavailable |  |
| `switch.avm1220_b87398c_internet_access` | FRITZ1220-87398c Internetzugang | on |  |
| `switch.backofen_einschalter` | Backofen Einschalter | off | Küche |
| `switch.backofen_kindersicherung` | Backofen Kindersicherung | off | Küche |
| `switch.bad_speiss_alarm_enabled` | Thermometer Alarm aktiviert | on | Speiß |
| `switch.bad_speiss_continued_alarm` | Thermometer Fortgesetzter Alarm | off | Speiß |
| `switch.bad_waschmaschine` | Waschmaschine | on | Bad |
| `switch.bad_waschmaschine_automatische_abschaltung_aktiviert` | Waschmaschine Automatische Abschaltung aktiviert | off | Bad |
| `switch.bad_waschmaschine_automatisches_update_aktiviert` | Waschmaschine Automatisches Update aktiviert | on | Bad |
| `switch.bad_waschmaschine_led` | Waschmaschine LED | on | Bad |
| `switch.balder_internet_access` | anthias-00 Internetzugang | unavailable |  |
| `switch.berserker_internet_access` | berserker Internetzugang | on |  |
| `switch.berserker_internet_access_3` | berserker Internetzugang | on | Büro |
| `switch.buro_steckdose_schreibtisch_1` | Steckdose Schreibtisch 1 | on | Büro |
| `switch.buro_steckdose_schreibtisch_1_automatische_abschaltung_aktiviert` | Steckdose Schreibtisch 1 Automatische Abschaltung aktiviert | off | Büro |
| `switch.buro_steckdose_schreibtisch_1_automatisches_update_aktiviert` | Steckdose Schreibtisch 1 Automatisches Update aktiviert | on | Büro |
| `switch.buro_steckdose_schreibtisch_1_led` | Steckdose Schreibtisch 1 LED | on | Büro |
| `switch.buro_steckdose_schreibtisch_2` | Steckdose Schreibtisch 2 | on | Büro |
| `switch.buro_steckdose_schreibtisch_2_automatische_abschaltung_aktiviert` | Steckdose Schreibtisch 2 Automatische Abschaltung aktiviert | off | Büro |
| `switch.buro_steckdose_schreibtisch_2_automatisches_update_aktiviert` | Steckdose Schreibtisch 2 Automatisches Update aktiviert | on | Büro |
| `switch.buro_steckdose_schreibtisch_2_led` | Steckdose Schreibtisch 2 LED | on | Büro |
| `switch.tapo_c200_internetzugang` | Tapo C200 (Netzwerk) Internetzugang | unavailable | Outdoor |
| `switch.chromecast_internet_access` | Chromecast Internet Access | unavailable |  |
| `switch.cmf_by_nothing_phone_2_pro_internet_access` | nothing-for-triantium Internetzugang | on |  |
| `switch.drucker_keller_internet_access` | drucker-keller Internetzugang | on |  |
| `switch.entfeuchter_internet_access` | Entfeuchter Internet Access | unavailable | Schlafzimmer |
| `switch.eufy_robovac_internet_access` | eufy-RoboVac Internetzugang | on |  |
| `switch.eva_q3acf0500080_internet_access` | EVA-Q3ACF0500080 Internetzugang | on |  |
| `switch.fili_internet_access` | fili Internet Access | unavailable |  |
| `switch.freifunk_waschlbauer_internetzugang` | freifunk-waschlbauer Internetzugang | on |  |
| `switch.freki_internet_access` | freki Internet Access | unavailable |  |
| `switch.fritz_repeater_internet_access` | fritz.repeater Internetzugang | unavailable |  |
| `switch.galaxy_a20e_von_manu_internet_access` | Galaxy-A20e-von-Manu Galaxy-A20e-von-Manuela Internet Access | unavailable |  |
| `switch.gang_gang_alarm_enabled` | Thermometer Alarm aktiviert | on | Gang |
| `switch.gang_gang_continued_alarm` | Thermometer Fortgesetzter Alarm | off | Gang |
| `switch.gang_rm_1_og_gang_led_light` | Rauchmelder LED-Anzeige | on | Gang |
| `switch.gang_rm_eg_gang_led_light` | Rauchmelder Erdgeschoß LED-Anzeige | on |  |
| `switch.gang_server_automatische_abschaltung_aktiviert` | Server Automatische Abschaltung aktiviert | off | Gang |
| `switch.gang_server_automatisches_update_aktiviert` | Server Automatisches Update aktiviert | on | Gang |
| `switch.gang_server_led` | Server LED | on | Gang |
| `switch.geri_internet_access` | geri Internet Access | unavailable |  |
| `switch.geschirrspuler_einschalter` | Geschirrspüler Einschalter | off | Küche |
| `switch.geschirrspuler_halbe_beladung` | Geschirrspüler Halbe Beladung | off | Küche |
| `switch.geschirrspuler_hygiene` | Geschirrspüler Hygiene + | off | Küche |
| `switch.geschirrspuler_intensivzone` | Geschirrspüler Intensivzone | off | Küche |
| `switch.geschirrspuler_stille_auf_abruf` | Geschirrspüler Stille auf Abruf | unavailable | Küche |
| `switch.geschirrspuler_vario_speed` | Geschirrspüler Vario-Speed + | off | Küche |
| `switch.gl_s200_internet_access` | GL-S200 Internetzugang | on |  |
| `switch.gl_s200_internet_access_2` | GL-S200 Internetzugang | on |  |
| `switch.gloin_internet_access` | gloin Internetzugang | on |  |
| `switch.gloin_internet_access_2` | gloin Internetzugang | on |  |
| `switch.hama_wecker_internet_access` | hama-wecker Internet Access | unavailable |  |
| `switch.hannibal_internet_access` | hannibal Internetzugang | unavailable |  |
| `switch.heimdall_internet_access` | heimdall Internetzugang | on |  |
| `switch.heimdall_internet_access_2` | heimdall Internetzugang | on |  |
| `switch.home_assistant_voice_0992e1_internet_access` | home-assistant-voice-0992e1 Internetzugang | on | Büro |
| `switch.home_assistant_voice_0992e1_mute` | Home Assistant Voice 0992e1 Mute | off | Gang |
| `switch.home_assistant_voice_0992e1_wake_sound` | Home Assistant Voice 0992e1 Wake sound | on | Gang |
| `switch.home_buttons_8b9583_awake_mode` | Home Buttons 8B9583 Awake mode | unavailable | Wohnzimmer |
| `switch.inkycal_internet_access` | inkycal Internetzugang | on |  |
| `switch.iphone_internetzugang_11` | iphonevonlena Internetzugang | on |  |
| `switch.kamera_stall_kalbebucht_breathinglight` | kamera-stall-kalbebucht Status indicator | on | Stall |
| `switch.kamera_stall_kalbebucht_headerdetect` | kamera-stall-kalbebucht Human detection | off | Stall |
| `switch.kamera_stall_kalbebucht_linkdevalarm` | kamera-stall-kalbebucht Siren Armed | off | Stall |
| `switch.kamera_stall_kalbebucht_motiondetect` | kamera-stall-kalbebucht Motion detection | off | Stall |
| `switch.kamera_stall_kalbebucht_pushnotifications` | kamera-stall-kalbebucht Push notifications | off | Stall |
| `switch.kamera_stall_kalbebucht_smarttrack` | kamera-stall-kalbebucht Smart Tracking | off | Stall |
| `switch.kamera_stall_kalbebucht_whitelight` | kamera-stall-kalbebucht White Light | off | Stall |
| `switch.kendo_tv_internet_access` | KENDO-TV Internetzugang | on |  |
| `switch.kuche_backofen_schnelles_vorheizen` | Backofen Schnelles Vorheizen | unavailable | Küche |
| `switch.kuche_kuhlschrank_nightmode` | Kühlschrank Nightmode | off | Küche |
| `switch.kuche_kuhlschrank_partymode` | Kühlschrank Partymode | off | Küche |
| `switch.kuche_kuhlschrank_supercool_top` | Kühlschrank Supercool top | off | Küche |
| `switch.laptop_11v5t0mo_internet_access` | LAPTOP-11V5T0MO Internetzugang | unavailable |  |
| `switch.laptop_qo57gcaq_internet_access` | LAPTOP-QO57GCAQ Internetzugang | on |  |
| `switch.lc_autofocus` | LC Autofokus | unknown | Stall |
| `switch.lc_ir_lamp` | LC IR-Lampe | unknown | Stall |
| `switch.lc_wiper` | LC Wischer | unknown | Stall |
| `switch.meshtastic_5ced68_internet_access` | meshtastic-5CED68 Internet Access | unavailable |  |
| `switch.meshtastic_triantium_04_internet_access` | meshtastic-triantium-04 Internetzugang | on |  |
| `switch.minint_c864t62_internet_access` | minint-c864t62 ODIN Internet Access | unavailable |  |
| `switch.nas_internet_access` | nas Internetzugang | on |  |
| `switch.nbtm_internet_access` | NBTM Internetzugang | unavailable |  |
| `switch.stall_kamera_internetzugang` | Stall Kamera (Netzwerk) Internetzugang | on | Stall |
| `switch.octopi_internet_access` | octopi Internetzugang | unavailable |  |
| `switch.waschmaschine_keller_internetzugang` | Waschmaschine Keller (Netzwerk) Internetzugang | on |  |
| `switch.trockner_internetzugang` | Trockner (Netzwerk) Internetzugang | on |  |
| `switch.server_internetzugang` | Server (Netzwerk) Internetzugang | on | Büro |
| `switch.waschmaschine_bad_internetzugang` | Waschmaschine Bad (Netzwerk) Internetzugang | on |  |
| `switch.steckdose_schreibtisch_1_internetzugang` | Steckdose Schreibtisch 1 (Netzwerk) Internetzugang | on | Büro |
| `switch.steckdose_schreibtisch_2_internetzugang` | Steckdose Schreibtisch 2 (Netzwerk) Internetzugang | on | Büro |
| `switch.druck_3d_internetzugang` | 3D-Drucker (Netzwerk) Internetzugang | on |  |
| `switch.gefriertruhe_internetzugang` | Gefriertruhe (Netzwerk) Internetzugang | on | Speiß |
| `switch.pc_192_168_19_106_internetzugang` | iPhone Internetzugang | on |  |
| `switch.pc_50_e6_36_ec_04_cb_internet_access` | PC-50-E6-36-EC-04-CB Internetzugang | unavailable |  |
| `switch.prusa_tapo_smart_plug_internet_access` | Prusa TP-Prusa Internet Access | unavailable |  |
| `switch.ps4_manu_internet_access` | PS4-Manu Internetzugang | unavailable |  |
| `switch.ps4_tom_internet_access` | PS4-Tom Internet Access | unavailable |  |
| `switch.rainbowbridge_call_deflection_0` | rainbowBridge Call deflection 0 | off |  |
| `switch.rainbowbridge_call_deflection_1` | rainbowBridge Call deflection 1 | off |  |
| `switch.rainbowbridge_port_forward_git` | rainbowBridge Port forward git | on |  |
| `switch.rainbowbridge_port_forward_mqtt` | rainbowBridge Port forward mqtt | on |  |
| `switch.rainbowbridge_wi_fi_rainbowbridge_2_4ghz` | rainbowBridge WLAN-Haupt (2,4 GHz) | on |  |
| `switch.rainbowbridge_wi_fi_rainbowbridge_5ghz` | rainbowBridge WLAN-Haupt (5 GHz) | on |  |
| `switch.rainbowbridge_wi_fi_rainbowbridge_gastzugang` | rainbowBridge WLAN-Gast | on |  |
| `switch.redmi_note_14_pro_internet_access` | Redmi von Thomas Internetzugang | on |  |
| `switch.rm_keller_led_light` | Rauchmelder LED-Anzeige | on | Heizungsraum |
| `switch.samsung_internet_access` | TV-DG Internetzugang | on |  |
| `switch.saugroboter` | Saugroboter | unavailable |  |
| `switch.sbs50_99fcb4_internet_access` | X-SENSE-SBS50-99FCB4 Internetzugang | on |  |
| `switch.schlachtraum_3d_drucker` | 3D-Drucker | off | Schlachtraum |
| `switch.schlachtraum_3d_drucker_automatische_abschaltung_aktiviert` | 3D-Drucker Automatische Abschaltung aktiviert | off | Schlachtraum |
| `switch.schlachtraum_3d_drucker_automatisches_update_aktiviert` | 3D-Drucker Automatisches Update aktiviert | on | Schlachtraum |
| `switch.schlachtraum_3d_drucker_led` | 3D-Drucker LED | on | Schlachtraum |
| `switch.speiss_gefriertruhe` | Gefriertruhe | on | Speiß |
| `switch.speiss_gefriertruhe_automatische_abschaltung_aktiviert` | Gefriertruhe Automatische Abschaltung aktiviert | off | Speiß |
| `switch.speiss_gefriertruhe_automatisches_update_aktiviert` | Gefriertruhe Automatisches Update aktiviert | on | Speiß |
| `switch.speiss_gefriertruhe_led` | Gefriertruhe LED | on | Speiß |
| `switch.speiss_raumluftentfeuchter` | Raumluftentfeuchter | on | Speiß |
| `switch.speiss_raumluftentfeuchter_automatische_abschaltung_aktiviert` | Raumluftentfeuchter Automatische Abschaltung aktiviert | off | Speiß |
| `switch.speiss_raumluftentfeuchter_automatisches_update_aktiviert` | Raumluftentfeuchter Automatisches Update aktiviert | on | Speiß |
| `switch.speiss_raumluftentfeuchter_led` | Raumluftentfeuchter LED | on | Speiß |
| `switch.steamdeck_internet_access` | steamdeck Internetzugang | on |  |
| `switch.steamdeck_internet_access_3` | steamdeck Internetzugang | unavailable |  |
| `switch.stromversorgung_schreibtisch_internet_access` | Stromversorgung Schreibtisch Internet Access | on | Wohnzimmer |
| `switch.tl_sg605e_internet_access` | TL-SG605E Internetzugang | on |  |
| `switch.toniebox_internetzugang` | Toniebox Internetzugang | unavailable |  |
| `switch.aussenbeleuchtung_internetzugang` | Außenbeleuchtung Internetzugang | unavailable | Outdoor |
| `switch.tv_grundig_internet_access` | tv-grundig Internetzugang | unavailable |  |
| `switch.u11_internetzugang` | U12 Internetzugang | on |  |
| `switch.velux_gateway_internet_access` | VELUX-Gateway Internetzugang | on |  |
| `switch.waschraum_trockner` | Trockner | on | Waschraum |
| `switch.waschraum_trockner_automatische_abschaltung_aktiviert` | Trockner Automatische Abschaltung aktiviert | off | Waschraum |
| `switch.waschraum_trockner_automatisches_update_aktiviert` | Trockner Automatisches Update aktiviert | on | Waschraum |
| `switch.waschraum_trockner_led` | Trockner LED | on | Waschraum |
| `switch.waschraum_waschmaschine` | Waschmaschine | on | Waschraum |
| `switch.waschraum_waschmaschine_automatische_abschaltung_aktiviert` | Waschmaschine Automatische Abschaltung aktiviert | off | Waschraum |
| `switch.waschraum_waschmaschine_automatisches_update_aktiviert` | Waschmaschine Automatisches Update aktiviert | on | Waschraum |
| `switch.waschraum_waschmaschine_led` | Waschmaschine LED | on | Waschraum |
| `switch.wd114_internet_access` | sa180 Internetzugang | on |  |
| `switch.idas_zimmer_lampe_1_internetzugang` | Idas Zimmer Lampe 1 (Netzwerk) Internetzugang | on | Schlafzimmer |
| `switch.idas_zimmer_lampe_2_internetzugang` | Idas Zimmer Lampe 2 (Netzwerk) Internetzugang | on | Schlafzimmer |
| `switch.idas_zimmer_lampe_3_internetzugang` | Idas Zimmer Lampe 3 (Netzwerk) Internetzugang | on | Schlafzimmer |
| `switch.idas_zimmer_lampe_4_internetzugang` | Idas Zimmer Lampe 4 (Netzwerk) Internetzugang | on | Schlafzimmer |
| `switch.schlafzimmer_nachttischlampe_manuela_internetzugang` | Schlafzimmer Nachttischlampe Manuela (Netzwerk) Internetzugang | on | Schlafzimmer |
| `switch.schlafzimmer_nachttischlampe_manuel_internetzugang` | Schlafzimmer Nachttischlampe Manuel (Netzwerk) Internetzugang | on | Schlafzimmer |
| `switch.arbeitszimmer_lampe_internetzugang` | Arbeitszimmer Lampe (Netzwerk) Internetzugang | on |  |
| `switch.workshop_rm_treppenhaus_led_light` | Rauchmelder LED-Anzeige | on | Dachgeschoss |

## text (7)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `text.home_buttons_8b9583_button_1_label` | Home Buttons 8B9583 Button 1 label | mdi:lightbulb | Wohnzimmer |
| `text.home_buttons_8b9583_button_2_label` | Home Buttons 8B9583 Button 2 label | mdi:lightbulb-night | Wohnzimmer |
| `text.home_buttons_8b9583_button_3_label` | Home Buttons 8B9583 Button 3 label | mdi:lightbulb-off | Wohnzimmer |
| `text.home_buttons_8b9583_button_4_label` | Home Buttons 8B9583 Button 4 label | mdi:countertop | Wohnzimmer |
| `text.home_buttons_8b9583_button_5_label` | Home Buttons 8B9583 Button 5 label | mdi:wardrobe-outline | Wohnzimmer |
| `text.home_buttons_8b9583_button_6_label` | Home Buttons 8B9583 Button 6 label | mdi:desk | Wohnzimmer |
| `text.home_buttons_8b9583_show_message` | Home Buttons 8B9583 Show message | - | Wohnzimmer |

## timer_list (1)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `timer_list.buro_home_assistant_voice_0992e1_timer` | Home Assistant Voice 0992e1 Timer | 0 | Gang |

## todo (1)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `todo.aufgaben` | Aufgaben | 10 |  |

## tts (1)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `tts.home_assistant_cloud` | Home Assistant Link | 2025-11-14T00:14:49.352016+00:00 |  |

## update (13)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `update.card_mod_update` | card-mod | off |  |
| `update.divera_24_7_update` | Divera 24/7 | unavailable |  |
| `update.fritz_mesh_topology_visualization_update` | FRITZ! Mesh Topology visualization | off |  |
| `update.fritz_repeater_3000_fritz_os` | FRITZ!Repeater 3000 FRITZ!OS | off |  |
| `update.ha_floorplan_your_imagination_almost_defines_the_limits_update` | ha-floorplan 🖌🎨 \| Your imagination (almost) defines the limits | off |  |
| `update.ha_mcp_manage_home_assistant_with_ai` | HA-MCP — Manage Home Assistant with AI | off |  |
| `update.home_assistant_voice_0992e1` | Home Assistant Voice 0992e1 | off | Gang |
| `update.imou_life_update` | Imou Life | off |  |
| `update.landerubergreifendes_hochwasser_portal_update` | Länderübergreifendes Hochwasser Portal | off |  |
| `update.liebherr_update` | Liebherr | off |  |
| `update.listenbrainz_update` | ListenBrainz | off |  |
| `update.rainbowbridge_fritz_os` | rainbowBridge FRITZ!OS | off |  |
| `update.xsense_update` | X-Sense Home Security | off |  |

## water_heater (2)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `water_heater.e3_vitodens_300_0419_warmwasser` | E3 Vitodens 300 0419 Warmwasser | on | Heizungsraum |
| `water_heater.e3_vitodens_300_0419_warmwasser_2` | E3 Vitodens 300 0419 Warmwasser | on | Heizungsraum |

## weather (1)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `weather.openweathermap` | OpenWeatherMap | fog | Outdoor |

## zone (2)

| Entity-ID | Name | Status | Bereich |
|---|---|---|---|
| `zone.feuerwehrhaus` | Feuerwehrhaus | 0 |  |
| `zone.home` | Home | 2 |  |
