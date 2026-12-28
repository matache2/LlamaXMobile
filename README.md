# LlamaX Mobile 1.0 Beta 🦙
## Español (Spanish)

**Linux Legacy All-In-One Modification eXtras | Mobile**

Debian 13 con XFCE adaptado a tablet. Funciona sobre el kernel de Android sin flashear nada más: al salir vuelves a LineageOS.

> ⚠️ Beta experimental. Úsala bajo tu responsabilidad.

## Requisitos

- **Lenovo Tab M11 (TB330FU)** con el bootloader desbloqueado.
- **GSI de LineageOS (Android 17)** con root por ADB activado.
- PC con Linux, o Windows con WSL (con `adb` instalado en Windows).
- 6 GB libres en la tablet, cable USB y wifi WPA2/WPA3.

## Instalación

Descarga el ZIP desde **Releases** y descomprímelo.

### Linux

Instala las herramientas:

```bash
# Arch
sudo pacman -S --needed android-tools debootstrap debian-archive-keyring unzip
# Debian / Ubuntu
sudo apt install adb debootstrap debian-archive-keyring unzip
```

Con la tablet conectada, dentro de la carpeta:

```bash
bash instalar.sh
bash activar.sh
```

### Windows (sin probar)

En WSL: `sudo apt install debootstrap debian-archive-keyring`. Después haz doble clic en `instalar.bat` y luego en `activar.bat`.

El instalador te pide los datos de tu wifi, que se guardan solo en tu tablet.

## Uso

| Acción | Cómo |
|---|---|
| Entrar en LlamaX | Volumen abajo 3 segundos |
| Volver a Android | Botón del dock, o volumen arriba 5 segundos |
| Bloquear / desbloquear | Botón de encendido |
| Brillo | Botones de volumen |
| Clic derecho | Mantener el dedo quieto 1 segundo |

**Después de cada reinicio** hay que ejecutar `activar.sh` desde el PC.

## Desinstalar

`bash desinstalar.sh` (borra LlamaX y todos los archivos que hayas guardado dentro).

## Fallos conocidos

- Sin sonido ni Bluetooth.
- Sin aceleración gráfica.
- La pantalla de bloqueo no pide contraseña: no protege tus datos.

## Créditos

Debian, XFCE, Onboard, Papirus, fuente Ubuntu y fastfetch.

## Inglés (English)

Debian 13 with XFCE tailored for tablets, running on top of the Android kernel without flashing anything else—when you exit, you're back in LineageOS.

> ⚠ Experimental beta. Use at your own risk.

## Requirements

- **Lenovo Tab M11 (TB330FU)** with an unlocked bootloader.
- **LineageOS GSI (Android 17)** with root over ADB enabled.
- A PC running Linux, or Windows with WSL (with `adb` installed on Windows).
- 6 GB of free space on the tablet, a USB cable, and WPA2/WPA3 Wi-Fi.

## Installation

Download the ZIP from **Releases** and extract it.

### Linux

Install the tools:

```bash
# Arch
sudo pacman -S --needed android-tools debootstrap debian-archive-keyring unzip
# Debian / Ubuntu
sudo apt install adb debootstrap debian-archive-keyring unzip
```

With the tablet connected, run from inside the folder:

```bash
bash instalar.sh
bash activar.sh
```

### Windows (untested)

In WSL: `sudo apt install debootstrap debian-archive-keyring`. Then double-click `instalar.bat` and then `activar.bat`.

The installer asks for your Wi-Fi credentials, which are stored only on your tablet.

## Usage

| Action | How |
|---|---|
| Enter LlamaX | Volume down for 3 seconds |
| Return to Android | Dock button, or volume up for 5 seconds |
| Lock / unlock | Power button |
| Brightness | Volume buttons |
| Right-click | Hold your finger still for 1 second |

**After every reboot**, you need to run `activar.sh` from the PC.

## Uninstall

`bash desinstalar.sh` (deletes LlamaX and all files you saved inside it).

## Known issues

- No sound or Bluetooth.
- No hardware graphics acceleration.
- The lock screen doesn't ask for a password: it does not protect your data.

## Credits

Debian, XFCE, Onboard, Papirus, Ubuntu font, and fastfetch.


