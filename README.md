# Game Stick M15 Pro

## Hardware

| Componente | Detalle |
|---|---|
| **SoC** | Rockchip RK3032 (SBAUSR262 2450) |
| **Placa** | 66S-V8, fecha: 2024-08-22 |
| **Arquitectura CPU** | ARM 32-bit, ARMv7 HF (hard-float) |
| **GPU** | Mali-400 MP (Utgard) |
| **Driver GPU** | `libmali-utgard-400-r7p0-gbm.so` (r7p0, GBM backend) |
| **USB VID** | `0x2207` (Rockchip) |
| **USB Product string** | `rk3xxx` |

---

## Sistema Operativo

| Elemento | Detalle |
|---|---|
| **Base** | Buildroot 2018.02-rc3 |
| **Versión firmware** | `SEGAM_066_EM` V1.0.0 — 2024-04-18 |
| **Frontend** | EmuELEC 3.8 |
| **Init system** | BusyBox init (no systemd) |
| **Libc** | glibc 2.29 |
| **Kernel mínimo** | Linux 4.4.0 (referencia en ELF de binarios) |
| **Hostname** | `host` |
| **Shell** | BusyBox ash |

## Backup

https://archive.org/details/m-15-plus

---

## Partición Raíz `/` (`disk`)

### Árbol de directorios clave
```
/
├── bin/          # BusyBox (symlinks) + busybox 674KB, chattr, lsattr
├── sbin/         # BusyBox + e2fsprogs (mke2fs, e2fsck, tune2fs, resize2fs...)
├── etc/
│   ├── fstab
│   ├── inittab   # BusyBox init
│   ├── init.d/   # Scripts de arranque
│   ├── MiniGUI.cfg
│   └── retroarch.cfg
├── lib/          # glibc 2.29, libmali, libdrm, libudev...
├── usr/
│   ├── bin/      # Ejecutables principales
│   ├── lib/      # FFmpeg, OpenGL/EGL, Wayland, SQLite...
│   └── share/    # alsa, minigui, locale, libdrm...
├── userdata/     # vacío en reposo (se monta en runtime)
├── data -> userdata
├── emuelec -> /data/emuelec
├── emulationstation -> /mnt/sdcard/.config/emulationstation
├── sdcard -> mnt/sdcard
└── storage -> /mnt/sdcard
```

### Scripts de inicio (`/etc/init.d/`)
| Script | Función |
|---|---|
| `rcS` | Entry point de arranque |
| `rcK` | Entry point de apagado |
| `S01logging` | Syslog |
| `S10udev` | udev daemon |
| `S20urandom` | Entropía random |
| `S21mountall.sh` | Monta todas las particiones del fstab, resize automático |
| `S40network` | Red |
| `S49usbdevice` | Configura USB Gadget (ADB, MTP, UMS, RNDIS via configfs) |
| `S50dropbear` | Servidor SSH |
| `S50ui` | **Lanzador principal de UI** |

### Lógica de arranque del UI (`S50ui`)
```sh
# Prioridad de arranque:
1. Si existe /sdcard/test/   → lanza /sdcard/test/game  (modo test/desarrollo)
2. Si existe /sdcard/laohua/ → lanza retroarch con fbalpha2012 + kof97.zip
3. Por defecto:
   - Activa HDMI: echo on > /sys/class/drm/card0-HDMI-A-1/status
   - Ejecuta drm-hotplug.sh (detecta conector y modo)
   - Reproduce /mnt/sdcard/logo.mp4 con ffplay (1280x720)
   - Limpia framebuffer: dd if=/dev/zero of=/dev/fb0
   - Activa swap: swapon /sdcard/swapfile
   - Lanza /usr/bin/reboot.sh (loop infinito de emulationstation)
```

El script `reboot.sh` hace un **loop infinito** relanzando `/sdcard/emulationstation` y liberando caché entre sesiones.

---

## Ejecutables Principales (`/usr/bin/`)

| Binario | Tamaño | Descripción |
|---|---|---|
| `emulationstation` | 6.0 MB | Frontend EmulationStation |
| `retroarch` | 3.0 MB | RetroArch |
| `ffplay` / `ffmpeg` | 113 KB / 240 KB | Reproductor multimedia |
| `mplayer` | 9.6 MB | Reproductor multimedia alternativo |
| `game` | 199 KB | Launcher MiniGUI propio |
| `game_nosdcard` | 63 KB | Variante de game sin sdcard |
| `lvui` | 10.9 MB | UI basada en LVGL (menú alternativo) |
| `adbd--` | 100 KB | Android Debug Bridge daemon |
| `evtest` | 26 KB | Test de input / joystick |
| `kms-steal-crtc` | 22 KB | Herramienta KMS/DRM |
| `kmstest` / `modetest` | — | Test de modos de display |
| `dropbear` (sbin) | — | SSH server |
| `sqlite3` | 1.1 MB | Base de datos SQLite |

Todos los binarios son **ELF 32-bit ARM, EABI5, linked contra ld-linux-armhf.so.3**.

---

## Stack Gráfico

| Capa | Tecnología |
|---|---|
| **Display** | KMS/DRM directo (sin X11 ni Wayland compositor) |
| **GPU driver** | Mali-400 MP Utgard, versión r7p0 |
| **OpenGL ES 1.x** | `libGLESv1_CM.so` → `libmali.so` |
| **OpenGL ES 2.x** | `libGLESv2.so` → `libmali.so` |
| **EGL** | `libEGL.so` → `libmali.so` |
| **GBM** | `libgbm.so.1` |
| **Wayland** | Libs presentes pero no usadas como compositor en producción |
| **Rockchip DRM** | `libdrm_rockchip.so.1.0.0` |
| **Output preferido** | HDMI-A-1 |
| **Modos preferidos** | 1280x720 → 1024x_ → 1280x1024 → 800x600 → 1920x1080 |

---

## EmulationStation / EmuELEC

| Elemento | Detalle |
|---|---|
| **Versión EmuELEC** | 3.8 |
| **Config principal** | `/sdcard/.config/emulationstation/` |
| **Config EmuELEC** | `.config/emuelec/configs/emuelec.conf` |
| **Boot por defecto** | EmulationStation |
| **Video mode** | 1080p60hz |
| **SSH en boot** | Habilitado (`ee_ssh.enabled=1`) |
| **Bluetooth en boot** | Habilitado (`ee_bluetooth.enabled=1`) |
| **Swap** | `/sdcard/swapfile` (1 GB) |
| **GPU maxperf** | Activado globalmente (`global.maxperf=1`) |
| **Bezels** | Desactivados |
| **Boot video** | Desactivado |

### Sistemas emulados (ROMs en `/sdcard/roms/`)
`arcade`, `atari2600`, `atari5200`, `atari7800`, `atarilynx`, `cps1`, `cps2`, `cps3`, `fbneo`, `gamegear`, `gb`, `gba`, `gbc`, `genesis`, `mame`, `megadrive`, `nes`, `nesh`, `ngpc`, `pcengine`, `psx`, `sfc`, `snes`

### Comando de lanzamiento (patrón en es_systems.cfg)
```sh
/sdcard/minigui/retroarch -y 12 -c /sdcard/minigui/gbx66.cfg -L /storage/cores/<core>_libretro.so %ROM%
```
- `-y 12` → parámetro de joystick/input
- `-c gbx66.cfg` → config específica de esta plataforma

---

## Referencias de Archivos Importantes

| Archivo | Descripción |
|---|---|
| `/etc/init.d/S50ui` | Lógica principal de arranque de la UI |
| `/etc/init.d/S21mountall.sh` | Montaje de particiones + resize automático |
| `/etc/init.d/S49usbdevice` | Configuración USB Gadget completa |
| `/usr/bin/drm-hotplug.sh` | Detección y configuración de display HDMI |
| `/usr/bin/reboot.sh` | Loop de relanzamiento de EmulationStation |
| `/etc/fstab` | Tabla de particiones |
| `/etc/inittab` | Configuración del init de BusyBox |
| `/usr/lib/libmali-utgard-400-r7p0-gbm.so` | Driver GPU Mali-400 (reutilizable) |
| `/sdcard/.config/emuelec/configs/emuelec.conf` | Config principal de EmuELEC |
| `/sdcard/.config/emulationstation/es_systems.cfg` | Sistemas y comandos de lanzamiento |
| `/sdcard/.config/emulationstation/EE_VERSION` | Versión EmuELEC (3.8) |

---

## Configurar EmulationStation - RetroArch

Todos los juegos se lanzan con este comando (ver `es_systems.cfg`):
```sh
/sdcard/minigui/retroarch -y 12 -c /sdcard/minigui/gbx66.cfg -L /storage/cores/<core>.so %ROM%
```

El flag `-c` le indica a RetroArch que use **exclusivamente** el archivo:
```
/sdcard/minigui/gbx66.cfg
```

### Relacion de Aspecto por el nucleo
```
/sdcard/minigui/gbx66.cfg
```

Cambiar las lineas a:

```cfg
aspect_ratio_index = "21"
video_aspect_ratio_auto = "true"
```

| Índice | Resultado |
|--------|-----------|
| `"21"` | **Core Provided** — la consola original decide (RECOMENDADO) |
| `"0"`  | Forzar 4:3 para todo |
| `"1"`  | Forzar 16:9 para todo |
| `"19"` | 1:1 pixel perfect |

> Con índice `"21"` y `video_aspect_ratio_auto = "true"`, cada core reporta su
> relación de aspecto nativa: SNES → 8:7, GBA → 3:2, PSX → variable, etc.

# Guía de Bezels

## Tres niveles de configuración

RetroArch carga la configuración en este orden (cada nivel sobreescribe al anterior):

```
1. gbx66.cfg                          ← config global (base)
2. retroarch/config/{Core}/{Core}.cfg ← core override (todos los juegos del núcleo)
3. retroarch/config/{Core}/{rom}.cfg  ← per-game config (juego específico)
```

### Nivel 1 — Core Override

Se aplica a **todos los juegos** de un núcleo. Útil para bezel o shader por defecto.

**Ruta:** `retroarch/config/{NombreCore}/{NombreCore}.cfg`

> ⚠️ La ruta correcta es `{Core}/{Core}.cfg`, **NO** `{Core}.cfg` directamente.
> Esta ruta fue descubierta usando Quick Menu → Overrides → Save Core Override.

```ini
# Ejemplo: retroarch/config/PCSX-ReARMed/PCSX-ReARMed.cfg
input_overlay = "/sdcard/retroarch/overlay/Sony-PlayStation.cfg"
input_overlay_enable = "true"
```

### Nivel 2 — Per-Game Config

Se aplica solo a un juego específico. Sobreescribe el core override.

**Ruta:** `retroarch/config/{NombreCore}/{nombre_rom_sin_extensión}.cfg`

```ini
# Ejemplo: retroarch/config/PCSX-ReARMed/Crash Bandicoot.cfg
input_overlay = "/sdcard/retroarch/overlay/PCSX-ReARMed/Crash Bandicoot (USA).cfg"
input_overlay_enable = "true"
input_overlay_opacity = "1.000000"
```

---

## Estructura de archivos

```
/sdcard/
└── retroarch/
    ├── config/
    │   └── {NombreCore}/
    │       ├── {NombreCore}.cfg      ← core override
    │       └── {nombre_rom}.cfg      ← per-game config
    └── overlay/
        ├── {descriptor}.cfg          ← descriptor del overlay
        └── {imagen}.png              ← bezel PNG 1920×1080
```

### Descriptor de overlay

```ini
# retroarch/overlay/Sony-PlayStation.cfg
overlays = 1
overlay0_overlay = "/sdcard/retroarch/overlay/Sony-PlayStation.png"
overlay0_full_screen = true
overlay0_descs = 0
```

> **Nota:** Usar siempre rutas absolutas (`/sdcard/...`) en `overlay0_overlay`.
> Las rutas relativas pueden fallar dependiendo del directorio de trabajo del proceso.

---

## Nombres de núcleo por archivo .so

El nombre de la carpeta en `retroarch/config/` debe coincidir **exactamente** con el `corename` del núcleo.

| Archivo .so | Nombre de núcleo (carpeta) | Arquitectura |
|---|---|---|
| `fbalpha_libretro.so` | `FB Alpha` | ARMv7 NEON ✓ |
| `fbalpha2012_libretro.so` | `FB Alpha 2012` | ARMv7 NEON ✓ |
| `pcsx_rearmed_libretro.so` | `PCSX-ReARMed` | ARMv7 NEON ✓ |
| `mame2003_plus_libretro.so` | `MAME 2003-Plus` | ARMv7 ✓ |
| `mame2016_libretro.so` | `MAME 2016` | ARMv7 ⚠️ muy pesado |
| `nestopia_libretro.so` | `Nestopia` | ARMv7 ✓ |
| `genesis_plus_gx_libretro.so` | `Genesis Plus GX` | ARMv7 ✓ |
| `mgba_libretro.so` | `mGBA` | ARMv7 ✓ |
| `gearsystem_libretro.so` | `Gearsystem` | ARMv7 ✓ |
| `mednafen_wswan_libretro.so` | `Beetle WonderSwan` | ARMv7 ✓ |
| `mednafen_ngp_libretro.so` | `Beetle NeoPop` | ARMv7 ✓ |
| `mednafen_pce_fast_libretro.so` | `Beetle PCE Fast` | ARMv7 ✓ |
| `mednafen_vb_libretro.so` | `Beetle VB` | ARMv7 ✓ |
| `mednafen_supergrafx_libretro.so` | `Beetle SuperGrafx` | ARMv7 ✓ |
| `mednafen_pcfx_libretro.so` | `Beetle PC-FX` | ARMv7 ✓ |
| `stella_libretro.so` | `Stella` | ARMv7 ✓ |
| `snes9x_libretro.so` | `Snes9x` | ARMv7 ✓ |
| `gambatte_libretro.so` | `Gambatte` | ARMv7 ✓ |
| `vbam_libretro.so` | `VBA-M` | ARMv7 ✓ |
| `picodrive_libretro.so` | `PicoDrive` | ARMv7 ✓ |
| `mupen64plus_libretro.so` | `Mupen64Plus-Next` | ARMv7 ⚠️ pesado |
| `flycast_libretro.so` | `Flycast` | ARMv7 ✓ |
| `ppsspp_libretro.so` | `PPSSPP` | ARMv7 ✓ |
| `yabasanshiro_libretro.so` | `Yaba Sanshiro` | ARMv7 ✓ |
| `neocd_libretro.so` | `NeoCD` | ARMv7 ✓ |
| `bluemsx_libretro.so` | `blueMSX` | ARMv7 ✓ |
| `cap32_libretro.so` | `Caprice32` | ARMv7 ✓ |
| `handy_libretro.so` | `Handy` | ARMv7 ✓ |
| `hatari_libretro.so` | `Hatari` | ARMv7 ✓ |
| `fuse_libretro.so` | `Fuse` | ARMv7 ✓ |
| `81_libretro.so` | `81` | ARMv7 ✓ |
| `a5200_libretro.so` | `a5200` | ARMv7 ✓ |
| `prosystem_libretro.so` | `ProSystem` | ARMv7 ✓ |
| `o2em_libretro.so` | `O2EM` | ARMv7 ✓ |
| `vecx_libretro.so` | `vecx` | ARMv7 ✓ |
| `pokemini_libretro.so` | `PokeMini` | ARMv7 ✓ |
| `dosbox_svn_libretro.so` | `DOSBox-SVN` | ARMv7 ✓ |
| `nekop2_libretro.so` | `Neko Project II` | ARMv7 ✓ |
| `px68k_libretro.so` | `PX68k` | ARMv7 ✓ |
| `puae_libretro.so` | `PUAE` | ARMv7 ✓ |
| `uae4arm_libretro.so` | `UAE4ARM` | ARMv7 ✓ |
| `vice_x64_libretro.so` | `VICE x64` | ARMv7 ✓ |
| `vice_x128_libretro.so` | `VICE x128` | ARMv7 ✓ |
| `vice_xplus4_libretro.so` | `VICE xplus4` | ARMv7 ✓ |
| `vice_xvic_libretro.so` | `VICE xvic` | ARMv7 ✓ |
| `daphne_libretro.so` | `Daphne` | ARMv7 ✓ |
| `fbneo_libretro.so` | `FinalBurn Neo` | ❌ ARMv8 — incompatible RK3032 |

---

## Tabla de sistemas → directorio de bezels

| Sistema (ES) | Carpeta ROMs | Núcleo activo | Directorio config bezels |
|---|---|---|---|
| Final Burn Neo | `roms/fbneo` | FB Alpha | `retroarch/config/FB Alpha/` |
| Arcade Vertical TATE | `roms/tate` | FB Alpha 2012 | `retroarch/config/FB Alpha 2012/` |
| Arcade MAME | `roms/mame` | MAME 2003-Plus | `retroarch/config/MAME 2003-Plus/` |
| PlayStation | `roms/psx` | PCSX-ReARMed | `retroarch/config/PCSX-ReARMed/` |
| NES / Famicom | `roms/nes`, `roms/fc` | Nestopia | `retroarch/config/Nestopia/` |
| SNES / SFC | `roms/snes`, `roms/sfc` | Snes9x | `retroarch/config/Snes9x/` |
| Game Boy | `roms/gb` | mGBA | `retroarch/config/mGBA/` |
| Game Boy Color | `roms/gbc` | mGBA | `retroarch/config/mGBA/` |
| Game Boy Advance | `roms/gba` | mGBA | `retroarch/config/mGBA/` |
| Genesis / Mega Drive | `roms/genesis`, `roms/megadrive` | Genesis Plus GX | `retroarch/config/Genesis Plus GX/` |
| Sega CD | `roms/segacd` | Genesis Plus GX | `retroarch/config/Genesis Plus GX/` |
| Game Gear | `roms/gamegear` | Genesis Plus GX | `retroarch/config/Genesis Plus GX/` |
| Master System | `roms/mastersystem` | Gearsystem | `retroarch/config/Gearsystem/` |
| SG-1000 | `roms/sg-1000` | Gearsystem | `retroarch/config/Gearsystem/` |
| Sega 32X | `roms/sega32x` | PicoDrive | `retroarch/config/PicoDrive/` |
| Sega Saturn | `roms/saturn` | Yaba Sanshiro | `retroarch/config/Yaba Sanshiro/` |
| Sega Naomi | `roms/naomi` | Flycast | `retroarch/config/Flycast/` |
| Dreamcast | `roms/dreamcast` | Flycast | `retroarch/config/Flycast/` |
| SNK Neo-Geo | `roms/neogeo` | FB Alpha | `retroarch/config/FB Alpha/` |
| SNK Neo-Geo CD | `roms/neocd` | NeoCD | `retroarch/config/NeoCD/` |
| SNK Neo-Geo Pocket | `roms/ngp`, `roms/ngpc` | Beetle NeoPop | `retroarch/config/Beetle NeoPop/` |
| WonderSwan / WSC | `roms/wonderswan`, `roms/wonderswancolor` | Beetle WonderSwan | `retroarch/config/Beetle WonderSwan/` |
| TurboGrafx-16 CD | `roms/tg16cd` | Beetle PCE Fast | `retroarch/config/Beetle PCE Fast/` |
| Atari 2600 | `roms/atari2600` | Stella | `retroarch/config/Stella/` |
| Atari 5200 | `roms/atari5200` | a5200 | `retroarch/config/a5200/` |
| Atari 7800 | `roms/atari7800` | ProSystem | `retroarch/config/ProSystem/` |
| Atari Lynx | `roms/atarilynx` | Handy | `retroarch/config/Handy/` |
| Atari ST | `roms/atarist` | Hatari | `retroarch/config/Hatari/` |
| Nintendo 64 | `roms/n64` | Mupen64Plus-Next | `retroarch/config/Mupen64Plus-Next/` |
| Virtual Boy | `roms/virtualboy` | Beetle VB | `retroarch/config/Beetle VB/` |
| Pokemon Mini | `roms/pokemini` | PokeMini | `retroarch/config/PokeMini/` |
| MSX / MSX2 | `roms/msx`, `roms/msx2` | blueMSX | `retroarch/config/blueMSX/` |
| ColecoVision | `roms/coleco` | blueMSX | `retroarch/config/blueMSX/` |
| Amstrad CPC | `roms/amstradcpc` | Caprice32 | `retroarch/config/Caprice32/` |
| Amiga | `roms/amiga`, `roms/amiga1200` | PUAE | `retroarch/config/PUAE/` |
| Amiga CD32 | `roms/amigacd32` | UAE4ARM | `retroarch/config/UAE4ARM/` |
| Commodore 64 | `roms/c64` | VICE x64 | `retroarch/config/VICE x64/` |
| Commodore 128 | `roms/c128` | VICE x128 | `retroarch/config/VICE x128/` |
| Commodore Plus/4 | `roms/c16` | VICE xplus4 | `retroarch/config/VICE xplus4/` |
| Commodore VIC-20 | `roms/vic20` | VICE xvic | `retroarch/config/VICE xvic/` |
| DOS | `roms/pc` | DOSBox-SVN | `retroarch/config/DOSBox-SVN/` |
| NEC PC-9800 | `roms/pc98` | Neko Project II | `retroarch/config/Neko Project II/` |
| Sharp X68000 | `roms/x68000` | PX68k | `retroarch/config/PX68k/` |
| ZX Spectrum | `roms/zxspectrum` | Fuse | `retroarch/config/Fuse/` |
| ZX81 | `roms/zx81` | 81 | `retroarch/config/81/` |
| Daphne | `roms/daphne` | Daphne | `retroarch/config/Daphne/` |
| PSP | `roms/psp` | PPSSPP | `retroarch/config/PPSSPP/` |

---

# Remapeo de Controles

## Cómo funciona el sistema de remapeo

RetroArch usa un nivel de abstracción llamado **RetroPad** entre el mando físico y el sistema emulado.
El flujo es:

```
Botón físico (M15 Pro)
  → RetroPad (abstracción RetroArch, botones 0-15)
    → Botón emulado (Cruz PSX, B SNES, Botón 1 Arcade, etc.)
```

Un **remap** permite cambiar el paso del RetroPad al botón emulado, sin afectar al mando físico.

---

## Mapa del mando físico M15 Pro

El mando registra cada botón como una tecla HID de teclado:

| Botón físico | Tecla HID | Índice RetroPad | Nombre RetroArch |
|---|---|---|---|
| Botón sur (✕/B) | KEY_A (30) | 0 | B |
| Botón este (○/A) | KEY_B (48) | 8 | A |
| Botón oeste (□/Y) | KEY_Y (21) | 1 | Y |
| Botón norte (△/X) | KEY_X (45) | 9 | X |
| L1 | KEY_L (38) | 10 | L |
| R1 | KEY_R (19) | 11 | R |
| L2 | KEY_Z (44) | 12 | L2 |
| R2 | KEY_C (46) | 13 | R2 |
| Select | KEY_RSHIFT (54) | 2 | Select |
| Start | KEY_ENTER (28) | 3 | Start |
| D-pad ↑ | KEY_UP (103) | 4 | Up |
| D-pad ↓ | KEY_DOWN (108) | 5 | Down |
| D-pad ← | KEY_LEFT (105) | 6 | Left |
| D-pad → | KEY_RIGHT (106) | 7 | Right |
| L3 (click) | — | 14 | L3 |
| R3 (click) | — | 15 | R3 |

---

## Rutas de archivos de remap

### Por núcleo (aplica a todos los juegos del núcleo)

```
retroarch/config/remaps/{NombreNúcleo}/{NombreNúcleo}.rmp
```

### Por juego (solo para ese ROM)

```
retroarch/config/remaps/{NombreNúcleo}/{nombre_rom_sin_extensión}.rmp
```

### Tabla de rutas por sistema

| Sistema | Núcleo activo | Ruta del remap de núcleo |
|---|---|---|
| Final Burn Neo (fbn) | FB Alpha | `retroarch/config/remaps/FB Alpha/FB Alpha.rmp` |
| Arcade Vertical (tate) | FB Alpha 2012 | `retroarch/config/remaps/FB Alpha 2012/FB Alpha 2012.rmp` |
| Arcade MAME (mame) | MAME 2003-Plus | `retroarch/config/remaps/MAME 2003-Plus/MAME 2003-Plus.rmp` |
| PlayStation (psx) | PCSX-ReARMed | `retroarch/config/remaps/PCSX-ReARMed/PCSX-ReARMed.rmp` |
| NES / Famicom | Nestopia | `retroarch/config/remaps/Nestopia/Nestopia.rmp` |
| SNES | Snes9x | `retroarch/config/remaps/Snes9x/Snes9x.rmp` |
| Game Boy / GBC / GBA | mGBA | `retroarch/config/remaps/mGBA/mGBA.rmp` |
| Genesis / Mega Drive | Genesis Plus GX | `retroarch/config/remaps/Genesis Plus GX/Genesis Plus GX.rmp` |
| Master System / Game Gear | Gearsystem | `retroarch/config/remaps/Gearsystem/Gearsystem.rmp` |
| WonderSwan / WSC | Beetle WonderSwan | `retroarch/config/remaps/Beetle WonderSwan/Beetle WonderSwan.rmp` |
| Neo-Geo Pocket | Beetle NeoPop | `retroarch/config/remaps/Beetle NeoPop/Beetle NeoPop.rmp` |
| Atari 2600 | Stella | `retroarch/config/remaps/Stella/Stella.rmp` |

---

## Formato del archivo .rmp

```ini
# Comentarios con # son soportados
# Variable = índice del botón RetroPad que activará esa función

input_player1_btn_b      = "0"   # botón sur
input_player1_btn_a      = "8"   # botón este
input_player1_btn_y      = "1"   # botón oeste
input_player1_btn_x      = "9"   # botón norte
input_player1_btn_l      = "10"
input_player1_btn_r      = "11"
input_player1_btn_l2     = "12"
input_player1_btn_r2     = "13"
input_player1_btn_l3     = "14"
input_player1_btn_r3     = "15"
input_player1_btn_select = "2"
input_player1_btn_start  = "3"
input_player1_btn_up     = "4"
input_player1_btn_down   = "5"
input_player1_btn_left   = "6"
input_player1_btn_right  = "7"
```

**Para intercambiar dos botones**, se intercambian sus valores. Ejemplo: poner Cruz en A y Círculo en B:

```ini
input_player1_btn_b = "8"   # B del mando → Círculo ○
input_player1_btn_a = "0"   # A del mando → Cruz ✕
```

---

## Remaps activos (estado actual)

### PCSX-ReARMed — núcleo PSX

**Archivo:** `retroarch/config/remaps/PCSX-ReARMed/PCSX-ReARMed.rmp`

Cambios respecto al default:

| Variable | Valor | Efecto |
|---|---|---|
| `input_player1_btn_y` | `"9"` | Botón oeste (□ físico) → activa **Triángulo △** |
| `input_player1_btn_x` | `"1"` | Botón norte (△ físico) → activa **Cuadrado □** |

Los demás botones mantienen el mapeo estándar.
