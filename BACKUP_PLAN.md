# Backup plan for the offline kit

The examples use `D:\offline-kit` on the main PC. One copy is no backup. Keep **three copies on three drives**:

| Copy | Where | Purpose |
| --- | --- | --- |
| A | `D:\offline-kit` in the main PC | Working copy. Gets refreshed. |
| B | External USB drive kept **in a different building** (family, friend, office, garage at a different address) | Survives fire, flood or theft at home. |
| C | External USB drive kept **at home, in a closed metal box** (steel cash box or ammo tin, lid closed, drive in an anti-static bag, wrapped in cloth so it does not touch the metal), unplugged | Survives a surge or lightning strike that kills the PC, and a ransomware infection, because it is never connected while unplugged. |

## What drives to buy

- The kit is roughly 1 TB (check: right-click `D:\offline-kit` > Properties). Buy drives with at least **2 TB**, so there is room to grow.
- Prefer a **portable SSD** (no moving parts, survives drops) or a 2.5" USB hard disk. Buy two different brands/models, so one bad batch does not kill both.
- Format them **NTFS** (handles files bigger than 4 GB; exFAT also works; FAT32 does NOT — several files here are over 4 GB).
- Label each drive: "OFFLINE KIT - COPY B - updated YYYY-MM-DD".

## How to copy (Windows, no extra software)

1. Plug in the backup drive. Note its drive letter, for example `E:`.
2. Open **Command Prompt** (Start, type `cmd`, Enter).
3. Run this command (change `E:` to the right letter):

   ```
   robocopy D:\offline-kit E:\offline-kit /MIR /R:2 /W:5 /XD _tmp /LOG:E:\offline-kit-copy-log.txt /TEE
   ```

   - `/MIR` makes `E:\offline-kit` an exact mirror of `D:\offline-kit`.
     **WARNING:** `/MIR` deletes files on `E:` that are not on `D:`. Always copy **from** the kit **to** the backup, never the other way round, and check the drive letter first.
   - The first copy takes a long time; later copies only send changed files.
4. When it finishes, look at the summary at the end: the "FAILED" column must be 0.
5. Check the copy: open `E:\offline-kit\START_HERE.md`, then run the checksum check from START_HERE (section "Check the kit is not damaged") on the copy.
6. Use "Safely Remove Hardware" before unplugging. Put copy C back in the metal box.

## Copy the encrypted personal container too

A VeraCrypt container for your own records is a single file. robocopy copies it like any other file, still encrypted. Close (dismount) it in VeraCrypt before copying, or the copy may be damaged.

## How often to refresh (while the internet still works)

| What | How often | How |
| --- | --- | --- |
| Copy D: to the home drive (C) | **Monthly**, and after any big change | robocopy above |
| Copy D: to the off-site drive (B) | **Every 3 months** (swap drives on a visit) | robocopy above |
| Re-run the downloader for new versions (drivers, firmware, Windows ISO, app updates, Kiwix ZIMs) | **Every 6 months** | Download the new versions, then copy to B and C |
| Check every file against its checksum | **Every 6 months** and after every copy to a new drive | See START_HERE "Check the kit is not damaged" |
| Power up each backup drive | At least **once a year** | SSDs can lose data if left unpowered for years. Plug in, run the checksum check, unplug. |
| Replace backup drives | Every 5 years, or at the first SMART warning | Check with CrystalDiskInfo (in `software\rescue\`) |

## Paper backup

Print the 20 most important documents listed in `PHYSICAL_CHECKLIST.md` (section "Paper copies") and keep them in a waterproof box. A computer failure must not stop you reading how to purify water or treat a wound.
