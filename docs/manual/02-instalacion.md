# 02. Instalación

Cuatro cosas que grabar, en este orden: el **core** en la flash de la Tang, el **pack de
BIOS** detrás de él, el **firmware del RP2040**, y —solo si lo montas— el del **ESP**. Y
unos pocos cables.

## 1. El core (`.fs`)

Herramienta: **Gowin Programmer** (viene con el
[Gowin EDA](https://www.gowinsemi.com/en/support/download_eda/); basta la edición
Education). **No** uses openFPGALoader: no maneja bien la flash externa de esta placa.

| Qué | Fichero | Dirección | Modo del Programmer |
|---|---|---|---|
| Core | `msxnano_v2.1.1.fs` (de la [release](https://github.com/Papipapito/MSXnano/releases/tag/v2.1.1)) | `0x000000` | *External Flash Mode* |

Al terminar, la placa reinicia sola con el core cargado. Sin pack todavía no arranca nada
útil: falta la BIOS.

## 2. El pack de BIOS

El pack es un fichero de **512 KB** que concatena la BIOS MSX2+, la sub-ROM, Nextor, la
ROM de kanji, la ROM WiFi, el logo, el menú y el bloque de configuración. La FPGA lo lee
de la flash por streaming al arrancar.

| Qué | Fichero | Dirección | Modo del Programmer |
|---|---|---|---|
| Pack | `pack_bios_msxnano.bin` | `0x200000` | *exFlash C Bin Erase, Program thru GAO-Bridge* |

Hay cuatro packs en la release: **`pack_bios_msxnano.bin`** (Nextor 2.1.4, el recomendado),
`pack_bios_msxnano_nextor3.bin` (Nextor 3.0) y los mismos en inglés (`_en`). Ver [03. La tarjeta SD](03-tarjeta-sd.md)
para las diferencias.

> Los packs llevan ROMs de sistema con derechos de autor de sus dueños; van en la release
> por decisión del autor. Las herramientas que los montan (`tools/hacer_packs.py`) viven en
> su repositorio de BIOS, `bios-msxnano-msximus`, que es **privado**. La anatomía completa
> está en [tecnica/04-pack-bios.md](../tecnica/04-pack-bios.md).

## 3. El host USB (teclado, joystick y ratón)

El core es el mismo (`.fs` 2.1.1) en los dos montajes; cambia el firmware de la RP2040-Zero:

| Montaje | Host USB | Qué grabar |
|---|---|---|
| **A mano** | RP2040-Zero cableada al pin 31 | `rp2040_keyboard_zero.uf2` |
| **Placa MSXnano** | RP2040-Zero en su zócalo | `rp2040_keyboard_placa.uf2` |

La **RP2040** lleva un firmware propio que hace de host USB y le cuenta al FPGA qué teclas
hay pulsadas por **un solo hilo**. El core no tiene camino BL616 desde la v2.0: el `.ini` y
el firmware de [`fpga/bl616/`](../../fpga/bl616/README.md) solo valen para la v1.9 y anteriores.

**Firmware** (en [`fpga/rp2040/`](../../fpga/rp2040/), fuente incluido):

| Placa | Fichero en el repo | Fichero en la release |
|---|---|---|
| Waveshare **RP2040-Zero** cableada a mano | `rp2040_keyboard.uf2` | `rp2040_keyboard_zero.uf2` |
| RP2040-Zero en la **Placa MSXnano** | `rp2040_keyboard_placa.uf2` | `rp2040_keyboard_placa.uf2` |

Los dos firmwares de la Zero **no son intercambiables**: el de a mano usa el USB-C de la
Zero como host; el de la Placa MSXnano usa los tres USB-A de la placa.

Para grabarlo: mantén pulsado **BOOTSEL** mientras enchufas la Zero al PC, aparece una
unidad `RPI-RP2`, arrastra el `.uf2` encima. Se reinicia sola.

**Cableado** (tres hilos):

| RP2040-Zero | Tang Nano 20K | Qué es |
|---|---|---|
| **GP15** | **pin 31** | datos, UART 115200 8N1 (salida de la Zero) |
| GND | GND | masa común |
| VBUS | 5V | alimentación de la Zero |

El teclado, el mando o el ratón se enchufan al **USB-C de la propia Zero**. Un hub funciona
(teclado + mando a la vez está probado), y un hub **con alimentación propia** evita
sorpresas.

Con la **Placa MSXnano** ([MSXnano-Boards/carrier](https://github.com/Papipapito/MSXnano-Boards/tree/main/carrier), rev B)
no hay cables: la RP2040-Zero va en su zócalo y lleva **`rp2040_keyboard_placa.uf2`**.
Los dispositivos se enchufan a los tres USB-A de la placa (J1 y J2 detrás, J5 dentro de la
caja), uno por toma y **sin hub**; el USB-C de la Zero ya no es host. El WiFi va en el
conector J4 (ESP32-C6) o en J6 (ESP-01S).

## 4. WiFi: ESP-01S o ESP32-C6 (opcional)

Los dos hablan el mismo protocolo (MSX UNAPI, firmware de ducasp) por la misma UART a
859372 baudios; el core no sabe cuál tiene enchufado. El C6 añade una **pantalla de
estado** y un hilo más para el indicador de turbo.

### ESP-01S (solo WiFi)

| ESP-01S | Tang Nano 20K |
|---|---|
| RX | **pin 27** |
| TX | **pin 28** |
| VCC | 3,3 V |
| GND | GND |

Firmware: el [ESP8266-UNAPI de ducasp](https://github.com/ducasp/ESP8266-UNAPI-Firmware),
compilado para 859372 baudios (soportado de serie).

### ESP32-C6-LCD-1.3 (WiFi + pantalla)

| ESP32-C6 | Tang Nano 20K | Señal |
|---|---|---|
| **GPIO17** (RX) | **pin 27** | FPGA → C6 |
| **GPIO16** (TX) | **pin 28** | C6 → FPGA |
| **GPIO3** | **pin 29** | indicador de turbo, FPGA → C6 |
| GND | GND | masa común |

**Con la Placa MSXnano** (conector J4 `5V · GND · NC · TX · RX · TURBO`): el pin **TX** de la
placa va al **GPIO17** de la C6 y el **RX** al **GPIO16**; **TURBO** al **GPIO3**, **5V** al 5V y
**GND** a GND. TX y RX de la placa son los del FPGA: no hay que cruzarlos.

Firmware: [ESP32-for-FPGA](https://github.com/Papipapito/ESP32-for-FPGA)
(`firmware_esp32c6_v3.8_merged.bin` en la release). La pantalla enseña el logo al arrancar,
el estado de la WiFi, la hora y si el turbo está activo.

Placa: Waveshare **ESP32-C6-LCD-1.3** (240×240). Se alimenta por su propio USB-C.

## 5. Primer arranque

1. HDMI al televisor, Zero con teclado, SD en la ranura, alimentación por el USB-C de la Tang.
2. Sale el **logo de MSX Barcelona** y, según el ajuste, el menú o directamente MSX-DOS.
3. Si sale el menú y quieres arrancar directo a MSX: **S** (Ajustes) → desmarcar *Menu al
   arrancar* → *Save & Restart*. Ver [04. El menú](04-menu.md).

## Actualizar

**Sin PC, desde la v2.1.1:** con `MXUPDATE.COM` en la SD, desde MSX-DOS 2 o Nextor:

```
MXUPDATE /N               baja la ultima version de msx.barcelona y la graba (necesita WiFi)
MXUPDATE fichero.UPD      graba un fichero .UPD de la SD
MXUPDATE /C fichero.UPD   solo lo comprueba
MXUPDATE MSXNANO.UPD /R   graba el fichero que dejo /N y vuelve a los ajustes de fabrica
MXUPDATE /H               la ayuda
```

Graba el core y el pack juntos, comprueba todo antes de borrar nada y relee la flash al
final. Después, apagar y encender. MXUPDATE se actualiza solo cuando va a internet. Todo está
en el manual de MXUPDATE 1.10 (PDF): [castellano](../mxupdate/MXUPDATE_manual_ES.pdf) ·
[inglés](../mxupdate/MXUPDATE_manual_EN.pdf).

**Con el PC:**

Cada versión nueva son los mismos pasos 1 y 2. **El core y el pack van emparejados**: el
menú **no** lo comprueba (solo enseña la versión del `.fs` en Ajustes, leída del puerto
0x2F), así que graba siempre el core y el pack de la misma release.

## Resumen de pines de la Tang Nano 20K

| Pin | Señal | Companion |
|---|---|---|
| 27 | UART TX (FPGA → ESP) | ESP-01S / C6 |
| 28 | UART RX (ESP → FPGA) | ESP-01S / C6 |
| 29 | turbo_status | C6 |
| 31 | teclado/joystick/ratón (Zero → FPGA) | RP2040 |

Todos en la zona libre 26-32 de la placa; la 26, 30 y 32 quedan sin usar. Nivel lógico
3,3 V en todos: conexión directa, sin adaptación.
