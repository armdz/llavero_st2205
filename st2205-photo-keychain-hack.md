# Hackeo de firmware — llavero LCD de fotos (ST2205U / "buildwin")

## Objetivo
Modificar el firmware del llavero para poder enviarle píxeles en vivo por USB (en vez de solo copiar fotos con el software oficial), usando [st2205tool](https://github.com/Grazfather/st2205tool).

Objetivo ampliado: una vez hackeada la firmware, escribir una pequeña app que corra en la PC (Windows/macOS) y le mande frames en vivo al llavero (reloj, animación, texto, estadísticas, etc.). **Importante:** el ST2205U es un controlador de display/flash de función fija, no un microcontrolador de propósito general — no se le puede "instalar una app" que corra standalone en el chip. La app corre en la PC y el llavero solo pinta los píxeles que recibe por USB. Esto es justo lo que habilita el modo LCD hackeado (offset `0x4400`).

## Identificación del hardware (confirmada en Windows)

- **USB ID:** `VID_1908&PID_1320`
- **Descripción USB:** "USB Mass Storage Device" / "buildwin Photo Frame USB Device"
- **Chip:** ST2205U (o compatible) con display CSTN 128x128, controlador tipo PCF8833
- Se enumera con **dos comportamientos**:
  - Windows lo monta como unidad `D:\` de **CD-ROM emulado** (`MediaType: CD Writer`, filesystem `CDFS`, `VolumeName: DPFMate`, tamaño 215040 bytes).
  - Contenido de esa unidad falsa: `Autorun.inf`, `DPFMate.exe`, `FEnCodeUnicode.dll`, `LanguageUnicode.ini`, `StartInfoUnicode.ini`, `flashlib.dat` — es el software oficial "DPFMate" (Digital Photo Frame Mate) que se autoarranca vía Autorun.

Esto confirma que es exactamente el tipo de dispositivo al que apunta `st2205tool`.

## Por qué no se puede portar directo a Windows

Revisé `main.c` del repo: el protocolo es simple — `open()/read()/write()/lseek()` planos sobre el device node, tratándolo como bloque crudo (no usa SCSI passthrough / `SG_IO`).

- Apertura: `open(dev, O_RDWR|O_SYNC)` + `fcntl(f, F_NOCACHE, 1)`
- Sector size: 512 bytes (0x200), buffers alineados a página vía `mmap()`
- Offsets fijos usados como "mailbox" de comandos/datos:
  - Comandos: `0x6200`
  - Escritura de datos: `0x6600`
  - Lectura de datos: `0xb000`
  - LCD (con firmware hackeado): `0x4400`

**El problema no es la lógica, es el driver de Windows.** El dispositivo se enumera como clase **CD-ROM** (por eso aparece `D:\`), y `cdrom.sys` en Windows es mucho más restrictivo que el block layer genérico de Linux — no permite `WriteFile` crudo a offsets arbitrarios aunque se corra como admin y se desmonte el volumen.

Portarlo nativo a Windows implicaría reescribir toda la capa de I/O usando `DeviceIoControl` con `IOCTL_SCSI_PASS_THROUGH_DIRECT` (SCSI passthrough manual) en vez de `lseek`/`write` directo, más lidiar con locks de volumen y reemplazar la dependencia de `libgd`. Es plausible pero es una reescritura completa, no un port.

## Hallazgo: el código está pensado para macOS, no para Linux

Al revisar `main.c` en el repo (`https://raw.githubusercontent.com/Grazfather/st2205tool/master/main.c`), la apertura del device hace esto **sin ningún `#ifdef`**:

```c
f = open(dev, O_RDWR|O_SYNC);
fcntl(f, F_NOCACHE, 1);
```

`F_NOCACHE` es una constante de `fcntl` específica de **macOS/BSD** (desactiva la cache de página en un file descriptor). En Linux/glibc esa constante no existe — el código tal cual está en el repo probablemente ni compila en Linux/WSL sin parchear esa línea (reemplazarla por `O_DIRECT` o similar). No se encontró ningún header de compatibilidad en el repo que la defina para Linux.

**Conclusión:** la herramienta está escrita nativamente para macOS, no para Linux. Si hay una Mac disponible, es la vía más directa:

- macOS es BSD por debajo → acceso directo a `/dev/diskN` (o `/dev/rdiskN` para modo raw) con `sudo`, sin un filtro restrictivo tipo `cdrom.sys`.
- No hace falta WSL2, ni `usbipd-win`, ni tocar virtualización/BIOS.
- Requisitos: `Xcode Command Line Tools` (`gcc`/`make`) y `libgd` (`brew install gd`), después `make && sudo make install`.
- Único paso manual: `diskutil unmountDisk /dev/diskN` antes de correr `hackfw` (para que macOS no tenga montado el volumen "DPFMate" encima), sin desconectar el dispositivo.

Si no hay Mac a mano, se sigue con el plan de WSL2 + usbipd-win de abajo, parcheando `main.c` para sacar/reemplazar `F_NOCACHE`.

## Plan elegido: WSL2 + usbipd-win

Reusar el código de Linux (parcheado, ver hallazgo arriba) en lugar de pelear contra `cdrom.sys`.

**Estado actual (bloqueado):** se corrió `wsl --install` elevado — el feature de WSL quedó instalado, pero WSL2 no puede iniciar porque **la virtualización de hardware (SVM Mode) está deshabilitada en la BIOS** de esta máquina (ASUS ROG Zephyrus G14, GA403WR). Falta: reiniciar, entrar a la BIOS (tecla `F2` o `Esc` al arrancar) → Advanced Mode → pestaña Advanced → CPU Configuration → activar **SVM Mode** → guardar (`F10`) → reintentar `wsl --install` / `wsl --status`.

### Pasos

1. **Instalar `usbipd-win` en Windows** (requiere admin) — permite exponer un dispositivo USB físico de Windows hacia WSL2 como si estuviera conectado directo a Linux.
   ```powershell
   winget install usbipd
   ```
2. **Listar dispositivos USB y ubicar el llavero** (buscar `VID_1908&PID_1320` / "buildwin Photo Frame"):
   ```powershell
   usbipd list
   ```
3. **Vincular y adjuntar el dispositivo a WSL:**
   ```powershell
   usbipd bind --busid <BUSID>
   usbipd attach --wsl --busid <BUSID>
   ```
4. **Dentro de WSL2**, confirmar que aparece como device node:
   ```bash
   lsblk
   dmesg | tail
   # debería verse algo como /dev/sdX
   ```
5. **Instalar dependencias y compilar `st2205tool`:**
   ```bash
   sudo apt update
   sudo apt install build-essential libgd-dev git
   git clone https://github.com/Grazfather/st2205tool.git
   cd st2205tool
   make
   sudo make install   # actualiza /usr/local/lib
   sudo ldconfig       # asegurarse que /usr/local/lib esté en /etc/ld.so.conf
   ```
6. **⚠️ Antes de flashear: hacer backup del firmware original.**
   ```bash
   sudo ./hackfw /dev/sdX /home/user/backup_original.bak
   ```
   Si el comando termina bien, el dispositivo debería mostrar **"It Works"** en la pantalla.
7. Una vez hackeado, se le pueden mandar imágenes en vivo por USB (ver `setpic/` y `hackfw.sh` en el repo para los scripts de envío de píxeles).
8. Escribir una app de PC (Python u otro lenguaje) que arme frames de 128x128 y se los mande al llavero por el modo LCD en vivo (offset `0x4400`), reusando o llamando a `setpic`/`libst2205`.

## Riesgos / precauciones

- Flashear firmware siempre tiene riesgo de **brickear** el dispositivo si se interrumpe a mitad de camino (desconexión, corte de luz, USB flojo). Usar cable de datos confiable (ya se confirmó que el original hacía falso contacto).
- **Siempre correr `hackfw` con el argumento de backup** para poder revertir si algo sale mal.
- No desconectar el dispositivo ni suspender la PC/WSL mientras el comando esté corriendo.
- `usbipd attach` deja el dispositivo capturado por WSL — mientras esté attached, Windows no lo va a ver como unidad `D:\`. Para devolverlo a Windows: `usbipd detach --busid <BUSID>`.

## Historial de troubleshooting (contexto)

- Al principio el dispositivo no se detectaba en absoluto (luz prendida, pantalla negra, sin eventos USB en Windows) — causa: cable de solo-carga / mal contacto.
- Tras cambiar de cable, apareció correctamente como `USB Mass Storage Device` (`VID_1908&PID_1320`) y como unidad `D:\` (`DPFMate`, CDFS, 215040 bytes) — confirmado con `Get-PnpDevice`, `Get-CimInstance Win32_DiskDrive/Win32_CDROMDrive` y `Get-ChildItem D:\`.
- 2026-08-04: se corrió `wsl --install` elevado (`Start-Process -Verb RunAs`) en la máquina Windows (ASUS ROG Zephyrus G14, GA403WR). El feature de WSL se instaló, pero `wsl --status` reporta que WSL2 no puede iniciar: virtualización deshabilitada en firmware. `Get-CimInstance Win32_ComputerSystem` muestra `HypervisorPresent: True` (por Virtualization-Based Security de Windows), pero eso es independiente de SVM/VT-x a nivel BIOS. Pendiente: habilitar **SVM Mode** en la BIOS (Advanced → CPU Configuration) y reintentar. `usbipd-win` todavía no se instaló.
- 2026-08-04: al revisar el código fuente de `st2205tool` se encontró que usa `F_NOCACHE` (API de macOS/BSD, no existe en Linux) sin `#ifdef` — ver sección "Hallazgo" arriba. Si hay una Mac disponible, se recomienda usarla en vez de seguir con WSL2/BIOS.
