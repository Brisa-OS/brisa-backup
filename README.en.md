[🇧🇷 Português](README.md) · 🇺🇸 English

# Brisa Backup

**One-tap backup of the tablet to a NAS or server.** Shows whether the last backup is up to date, backs up with real
progress, keeps the last 5 and restores after confirmation. Passwords are **never** included.

Native app (C + cairo + Xlib) of **[Brisa OS](https://github.com/Brisa-OS/brisa-os)**, in the Brisa store
("NAS backup", **Utilities**).

## What it does

- **Status card:** up to date / old / failed / cancelled / none, with date, "how long ago", size and destination.
- **Back up now:** real progress (files copied ÷ total) and *Cancel*, without leaving a partial file. The backup runs
  detached: closing the app does not stop it, and reopening shows the progress.
- **What goes in** (9 items, each with its size): settings, Wi-Fi, store app list, Documents, Pictures, Music, Videos,
  Games and ROMs, other personal files.
- **Schedule:** off, daily or weekly. The service backs up on its own when due, with Wi-Fi and battery ≥ 30% (or on
  the charger), and notifies the alert center.
- **Restore:** pick one of the backups at the destination, confirm, and the store apps in the list are reinstalled.
- **Destinations:** the Files app NAS, **SMB** (with domain, for AD networks), **SFTP** (password or key; needs
  `sshfs`, which comes with the Ponte app) or **WebDAV**.
- **Passwords stay out:** NAS, VPN and Ponte passwords are not backed up. The destination password stays only on the
  tablet (`/mnt/sd/backup.conf`, mode 600), is never shown back on screen and can come from the **Brisa Senhas**
  vault (🔑).

## Contents

| File | What |
|---|---|
| `src/backup-nas.c` | the touch screen and the `--agenda` (schedule) mode |
| `src/backup-nas-motor` | the work (shell): `salvar`, `testar`, `enviar`, `listar`, `restaurar`, `tamanhos` |
| `src/backup-nas-servico` | starts the schedule when the session begins |
| `src/backup-nas-teste.c` | automated on-tablet test (virtual touch, PASS/FAIL report) |
| `idiomas/en.txt` | English translation catalog |
| `Config.in`, `backup-nas.mk` | Buildroot package (BR2_EXTERNAL of `brisa-os`) |

Test without a NAS: `BACKUP_SD=/tmp/sd BACKUP_CONF=/tmp/sd/backup.conf BACKUP_TESTE_DIR=/tmp/destino backup-nas-motor enviar`.

## Build

Inside `brisa-os`, through `scripts/03-build-linux.sh`. Outside it, on Linux with X11 and cairo, with the headers
from [brisa-base](https://github.com/Brisa-OS/brisa-base):

```bash
gcc -std=gnu99 -O2 -I<path to brisa-base> src/backup-nas.c $(pkg-config --cflags --libs cairo cairo-xlib x11) -lm -o backup-nas
```

## Hardware

Brisa OS was built and tested on **one specific device**. Other hardware needs adapting (the DTS, U-Boot, drivers
and touch calibration are this tablet's), but the interface, the store and the apps do not depend on it: see
[which tablets are most likely to work](https://github.com/Brisa-OS/brisa-os/blob/main/docs/en/compatibility.md) and
[how to port it](https://github.com/Brisa-OS/brisa-os/blob/main/docs/en/porting.md).

| Item | Part |
|---|---|
| Tablet | **Ainol Novo 7 Rainbow** (7"), generic **SC3076N_V02** mainboard (revision V02, 2012; used by several brands) |
| SoC | **Allwinner A13** (sun5i): single **ARM Cortex-A8** core at 1 GHz, **Mali-400 MP1** GPU (Mesa/lima) |
| PMIC | X-Powers **AXP209** |
| RAM | **512 MB** DDR3 (2× SK Hynix H5TQ2G83EFR, 16-bit bus) |
| Storage | 4 GB **Hynix H27UBG8T2BTR** NAND (MLC, used in SLC mode = ~2 GB) + microSD |
| Display | 7" RGB LCD, **800×480**, LED backlight |
| Touch | capacitive, LT70020A1 sensor with a **Silead GSL1680** controller (I2C) |
| Wi-Fi | **Realtek RTL8188EUS** (USB, 802.11n; swapped in by the author, `rtl8xxxu` driver). Original: MediaTek MT7601U |
| Battery | 3.7 V, 2300 mAh |
| Buttons | Power, Volume −/+, Home (LRADC) |
| Ports | micro-USB OTG (also used in FEL mode for flashing), microSD, DC charger, headphones |

Details, board photos and the reverse-engineering diary (in Portuguese): [`docs/01-hardware.md`](https://github.com/Brisa-OS/brisa-os/blob/main/docs/01-hardware.md).

## Authors

Created together by **Alan Grossi** and **Claude** (Anthropic) in 2026: Alan defines the product, builds and tests
the hardware and approves every release; Claude, through Claude Code, writes the code, the build scripts and the
documentation. Commits carry both names.

## License

GPL-3.0 or later.
