# Plan: Återställ Home Assistant (HA Green)

**Datum:** 2026-08-02 | **Status:** Felsökt och reparerad 2026-08-02

## Situation
- Enhet: Home Assistant Green, `homeassistant.local` = 192.168.10.107.
- Symptom: HA startar inte. Enheten svarar på ping (OS bootar), men port 8123 stängd, inga andra portar öppna, inget mDNS.
- Strömåterställning gav ingen förändring.

## Diagnos (konsol)
- Konsolen (HDMI + tangentbord) visade: **"Waiting for Home Assistant CLI to be ready"** – ingen login-prompt på tty1.
- Vägen in: **Ctrl+Alt+F2** → logga in som `root` (shell hittades trots att tty1 hängde sig).
- `blkid` visade **två** partitioner märkta `hassos-data-old`:
  - `/dev/mmcblk0p8` – intern eMMC (`PARTLABEL="hassos-data"`, ursprunglig)
  - `/dev/sda1` – extern disk (`PARTLABEL="hassos-data-external"`)

## Rotorsak
Känd HA OS-bugg (#2272, #40458): datapartitionen har omdöpts från `hassos-data` till `hassos-data-old`. Utan partition med `LABEL="hassos-data"` hänger booten och supervisorn/CLI startar inte.

## Åtgärd som löste det
Datadisken är den externa (`/dev/sda1` – intern var nästan full, data flyttad till extern tidigare).
1. `e2label /dev/sda1 hassos-data` (endast den externa – intern eMMC orörd)
2. `reboot`
3. Port 8123 öppnades, HA uppe.

## Nuvarande datadisklayout
| Enhet | Partition | Label | Roll |
|-------|-----------|-------|------|
| `/dev/sda1` | extern disk | `hassos-data` | Aktiv datadisk |
| `/dev/mmcblk0p8` | intern eMMC | `hassos-data-old` | Gammal data, fallback |
| `/dev/mmcblk0p1-7` | intern eMMC | – | OS/system (alltid kvar) |

## Hantering av gammal data-partition (hassos-data-old)
- Intern eMMC är **fastlödd** – kan inte tas bort fysiskt. Bara datapartitionen `mmcblk0p8` kan rensas, aldrig system-partitionerna.
- **Rekommendation:** behåll `hassos-data-old` intakt i minst några veckor som fallback om extern disk kopplas ur.
- Innan eventuell rensning:
  1. Verifiera att extern disk har allt (jämför `.storage/`, inställningar i UI).
  2. Ta en snapshot/backup i HA-UI (Settings > System > Backups).
  3. Rensa endast datapartitionen:
     `mkfs.ext4 -L hassos-data-old /dev/mmcblk0p8`
- Efter radering faller systemet inte längre tillbaka på intern data.

## Verifiering
- `nc -z -w 2 192.168.10.107 8123` → exit 0.
- `curl -I http://192.168.10.107:8123` → HTTP 200.
- HA-loggen utan fel: `grep -iE "error|fatal" /mnt/data/supervisor/homeassistant/home-assistant.log | tail`.
