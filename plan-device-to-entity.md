# Plan: Byt device_id → entity_id för lampor

**Mål:** Ersätt alla `light.*`-mål + WLED-palett via `device_id` med `entity_id` i automations/script. Ej switch-mål.

**Metod:** Per objekt: `ha_config_get_*` (färsk config + `config_hash`) → `ha_config_set_*` med `python_transform` (byter `target.device_id`→`target.entity_id`, och `{"type":"turn_on","device_id":...,"entity_id":"<uuid>","domain":"light"}` → `{"action":"light.turn_on","target":{"entity_id":...}}`). Skickar `BestPracticeKey=I-HAVE-READ-THE-BEST-PRACTICES-GUIDE-d483bcc6` + `MandatoryBPS=false`.

## Mappningstabell (device_id → light.entity)

| device_id | → entity |
|---|---|
| a3da3842876708c36044aa0689e05615 | `light.matias_fonster` |
| 600e0b057266c392bddb944116332a8c | `light.hoger_fonster` |
| b796d41fed87ba360c92585805e9a6b4 | `light.fonsterlampa` |
| b1d4027aaa98530c481aca503e444bb0 | `light.ikea_lampa_pilskott_lampa` |
| e8c9b171b37afee763822797a1241e70 | `light.vanster_fonster` |
| f1b1ff4ac0a1c993f7a610a19ec1f62c | `light.sovrum_tak` |
| **14d4249f304a68fba63f3ac5f1256dcb** | **`light.taklampan_i_matias_rum`** (takplafonden, bekräftat) |
| 3b5fae9cf48c4a71081c779241a80f5d | `light.matiasledlist` (+ `select.matiasledlist_fargpalett`) |
| **1aea728e41863b094619972d95259740** (avaktiverad) | **`light.taklampan_i_matias_rum`** |
| 245a63780e801986f9345467adb2959d | `light.vardagsrum_tak` |
| 2720a6754157d7d13ce1421ee33b7cd0 | `light.fancy_led` |
| f95303e14748f3ad4fb850a8ed7eed8e | `light.dimmer_underskap_lampa` |
| baece4a284540111744b9f157465566f | `light.ikea_stoftmoln_lampa` |
| 380fd4dbe0e24312044e080fe1c21183 | `light.sp620e_strip` (inert, enhet avaktiverad) |

## Automations (30)

tand_vid_solnedgang · tand_nar_jag_kommer_hem · tand_nar_gast_anlander_efter_slack · slack_allt_nar_jag_laddar · slack_allt_nar_jag_laddar_webhook · slack_allt_om_jag_ar_borta · morning_lights · turn_on_accent_lights · diskbanksbelysning · fancylightsoffonmusicstop · tv_ledlist_av · tv_ledlist_pa2 · **vack_matias / vack_matias_10** (trasigt mål → `light.taklampan_i_matias_rum`) · vack_mig_helg · vack_mig_vardag · vack_mig_och_matias · laggdags · ljus_pa_9_00 · fadetest · matias_fade_in_morgon · matias_ledlist_pa · ts0202_test · motion_sensor_matias_rum_matias_borta · nattbelysning · smart_button_matias_rum (endast light-mål) · tand_sovrum_tak_nar_jag_slutar_ladda · tand_vardagsrum_tak_vid_solnedgang · activate_light_color_temp · garderobljus_pa_test (blueprint-input → `{"entity_id":"light.ikea_stoftmoln_lampa"}`)

## Script (10)

test_dimmer · test_sovrum_tak_50 · test_sovrum_tak_off · wled_sunrise · yellow_led · green_led · red_led · colorloop · solid_blue_nightlight · ripple_rainbow

## Lämnas orörda

luftrenare_pa · activate_sonos_7_00/7_30 · led_hylla_pa · julbelysning · tand_julbelysning · slack_julgranen_och_julstjarnorna · turn_off_daily_automations

## Verifiering

`ha_search` per device_id → noll kvarvarande light/select-referenser; stickprov med `ha_get_state`.
