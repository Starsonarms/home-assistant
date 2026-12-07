# Design note: moodfältet som router i `script.belysning_mood`

**Status:** Medveten lukt (code smell). Fungerar i dag, bör omstruktureras först när antalet stämningar växer.
**Omfattar:** `script.belysning_mood`, `scene.belysning_normal|max|tv|cosy`, dashboard `min-kontrollpanel`.

## Varför det finns

Fyra stämningar (Normal, Max, TV, Cosy) exponeras som fyra knappar i dashboarden. Varje knapp anropar
samma script med ett annat värde på fältet `mood`:

```
Normal → script.belysning_mood  data: { mood: normal }
Max    → script.belysning_mood  data: { mood: max }
TV     → script.belysning_mood  data: { mood: tv }
Cosy   → script.belysning_mood  data: { mood: cosy }
```

Scriptet har ett `select`-fält `mood` med fyra optioner, och ett `choose:`-block med en `conditions`/`sequence`
per stämning. Varje gren gör i princip samma två saker:

- **Normal** → `automation.turn_on` på `automation.match_outside_colour_temp_to_inside`, sedan `scene.turn_on scene.belysning_normal`
- **Max / TV / Cosy** → `automation.turn_off` (med `stop_actions: true`), sedan `scene.turn_on` på respektive scen

Skillnaden mellan Normal och de övriga är alltså bara *om* matcha-automationen ska vara på. Det är
programmerat som fyra separata grenar i stället för en gemensam del.

## Varför fältet är en router

Problemet är inte att fältet finns — det är att fältet **gör jobbet som en route borde göra**.
Varje ny stämning kräver samtidigt två redigeringar:

1. Lägg till en option i fältets `select.options` i `script.belysning_mood`.
2. Lägg till en ny `conditions`/`sequence`-gren i samma script.

Dessa två saker ligger i olika filer/ytor (script-config vs. dashboard-YAML) men måste hållas
synkroniserade manuellt. Det är ett klassiskt tvåställsproblem utan gemensam källa.

För fyra stämningar är detta hanterbart. Det är exakt den punkt där antalet stämningar slutar
vara en implementationsdetalj och blir en produktreqistelse.

## Konsekvenser som syns i drift

| Problem | Symtom |
|---|---|
| **Duplicering** | `automation.turn_off` + `scene.turn_on` upprepas identiskt i tre grenar. En ändring (t.ex. att lägga till `stop_actions` eller byta automation) måste göras i varje gren. |
| **Felt fel tänkt på** | Ett nytt värde i `mood`-fältet som inte matchar någon `conditions` gör att **hela scriptet är tyst** — ingen scen, ingen automation, ingen felmeddelande. Knappen "fungerar" (ingen HA-dialog visas) men inget händer. |
| **Ingen validering** | Fältet är `required: true`, men det validerar bara att *något* valts, inte att det är ett känt värde. |
| **Svår att köra från CLI** | `script.belysning_mood` med fel data ger samma tysta nollresultat. |
| **Skrivbort koppling** | Automationens på/av-läge är invävt i varje gren, så det går inte att slå på matcha-automationen *utan* att samtidigt byta scen. |

## Alternativ: ett script per stämning

```
script.belysning_normal
script.belysning_max
script.belysning_tv
script.belysning_cosy
```

Varje script har **ingen** `fields`-sektion och ingen `choose:`-gren. Det blir:

- **Ingen router.** Scriptet *är* stämningen.
- **Felt värde kan inte förekomma.** Knappen anropar `script.belysning_max` — finns den inte i HA ger
  felet "Entity not found" i frontend, inte tysthet.
- **Varje stämning kan ha egen logik.** Cosy kan t.ex. dessutom stänga av golvlampan, eller TV-läge
  kan dimma en extra grupp — utan att röra de andra stämningarna.
- **Automationen kan kopplas bort från routingen.** Ett separat `script.matcha_pa` / `script.matcha_av`
  (eller en helper `input_boolean`) kan styra automationen, så stämningarna bara väljer scen.
- **Nollt fält-parametrar.** Det är också enklare att felsöka: "den knappen fungerar inte" ⇒
  "det scriptet fungerar inte", inte "det fältvärdet matchar ingen gren".

### Kostnad

Dashboarden måste peka om till fyra service-namnen istället för ett. Det är en enda `python_transform`
på dashboarden, typiskt fem rader. Inga scen eller automationer behöver ändras — bara script-sidans
struktur.

### Rekommendation

**Gör det inte nu.** Panelen används dagligen och dagens lösning är verifierad och fungerar.
Byten är säkert men kostar en testrunda på surfplattan.

**Gör det när något av detta inträffar:**

1. En femte stämning tillkommer, **eller**
2. någon stämning får egen logik utöver "scen + automation av/på", **eller**
3. det händer att en knapp "inte gör något" — vilket är felet i rad 2 ovan, eller
4. matcha-automationen behöver kunna styras oberoende av stämningarna.

Punkt 3 är det viktigaste: den tysta felhanteringen är den egenskap som faktiskt kommer att kosta tid,
inte dupliceringen.

## Mellanläge om man vill förbereda utan att bryta

Behåll `script.belysning_mood` som en **bakväg** (den fungerar i dag) men peka om dashboarden till de
nya scripten. Då kan man rulla tillbaka genom att ändra fyra rader i dashboarden igen.

Alternativt: lägg till en `else`-gren i `choose:`-blocket som tänder en tydlig `input_boolean` eller
loggar felet, så ett okänt `mood`-varde inte är tyst. Det är en liten ändring som tar bort den
värsta egenskapen utan att splittra scripten.

## Vad som inte ska ändras

- Scenerna `scene.belysning_*` — de är korrekta och oberoende av routingen.
- Matcha-automationen `automation.match_outside_colour_temp_to_inside` — styrs av stämningarna.
  Dess **målgrupp** har ändrats (se nedan), men dess **entity_id**, **namn** och sitt läge
  `automation.turn_on`/`automation.turn_off` i stämningsgrarna är oförändrade. Routingen
  påverkas alltså inte av målgruppsbytet.
- `script.belysning_ljusare` / `script.belysning_morkare` — ±5 %-knapparna har redan egna, hårdkodade
  script utan fält och är därmed redan i "ett script per funktion"-form. De är förebilden.
- Dashboarden `min-kontrollpanel` — **det är den enda panelen**, och allt arbete sker på den.
  (`min-kontrollpanel-test` existerar inte och ska inte skapas.)

  *Uppdaterad 2026-12-06:* fyra referenser som pekade på `/min-kontrollpanel-test/...` är nu
  ompekade till `/min-kontrollpanel/...` (badge `batterier`, TV-led-kortet, dammsugaren och
  fläkten), och vyn "Vacuum" har fått den stabila pathen `vacuum` istället för att vara
  indexbunden (`/3`). Alla undervyer har nu egna path och renderas stabilt. Detta är en
  navigationsfix — stämningsknapparna och deras script berörs inte.

## Ändring 2026-12-06: målgruppen för matcha-automationen

Matcha-automationen behåller **entity_id** (`automation.match_outside_colour_temp_to_inside`),
alias och sitt läge `automation.turn_on`/`automation.turn_off` i stämningsgrarna. Det som
ändrades är **vilka lampor** den styr.

**Före:** target-template som sökte i hela `light`-domänen efter lampor som var `on` och
stödde `color_temp`. Det gjorde att *alla* matchande lampor i hemmet följde med, bl.a.
`light.led_bulb_string_lights_2` — en lampa som aldrig avsågs att ingå.

**Efter:** statisk lista på fem lampor, varje med en egen `if`-gren:

```
light.sovrum_tak          light.takplafond_matias   light.vardagsrum_tak
light.fonsterlampa        light.matias_fonster
```

**Regler i den nya varianten:**

| Regel | Före | Efter |
|---|---|---|
| Vilka lampor | Alla `on` + color_temp i hela domänen | Statisk lista på 5 |
| Avstängda lampor | Hoppades över (implicit, via `state == 'on'`) | Hoppas över explicit (`condition: state`, `state: "on"`) — ingen tändning |
| Unavailable | Skickades med i anropet → fel i loggen | Hoppas över, inga fel; tas med när enheten svarar igen |
| Color_temp-stöd | Filterkrav i template | Villkor på respektive lampa |

**Ingen brightness-grupp.** Ett initialt önskemål var att lampor utan `color_temp` skulle få
brightness i stället — men efter urvalet stöder alla fem kvarvarande lampor `color_temp`, så
regeln är overkig och det finns ingen brightness-del i automationen. `light.wled`,
`light.ikea_lampa_pilskott_lampa`, `light.vanster_fonster`, `light.hoger_fonster`,
`light.fancy_led`, `light.matiasledlist`, `light.wled_huvudsaklig` och
`light.takplafond_matias_segment_1–13` påverkas inte.

**Utanförhusberäkningen är oförändrad:** `sun.sun` elevation + `weather.smhi_home`
`cloud_coverage` → 2700 K (mörkt ute) … 4000 K (fullt dagsljus, klart väder). Gränsvärdet
`target_temp` är beräknat en gång per körning och används av alla grenar.

**Verifierat** 2026-12-06 via automationsspårning: `sovrum_tak`, `takplafond_matias` och
`vardagsrum_tak` fick `light.turn_on` med `color_temp_kelvin: 2700`, medan `fonsterlampa` och
`matias_fonster` föll bort på villkoret (`state: unavailable`) utan fel.
