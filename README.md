# ESP32-S3-Touch-LCD-4.3

This GIT(hub) project contains several Arduino IDE/CLI or PIOARDUINO demo projects.

Demos are for Waveshare's  ***ESP32-S3-Touch-LCD-4.3*** board.

* https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3
* https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3/Resources-And-Documents
* https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3/Arduino#2-installing-libraries

Original demos are converted to build with tool chains Arduino IDE/CLI or PIOARDUINO.

* https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3/Arduino#example-08_DrawColorBar (DrawColorBar)
* https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3/Arduino#example-09_lvgl_v8_demo (lvgl_v8_demo)

LVGL documentation

* https://lvgl.io/docs/open
* https://lvgl.io/docs/open/examples/get_started* (visual animations with source code)
* https://github.com/lvgl/lvgl/blob/release/v9.6/docs/src/index.mdx

Current demos are:

- **08\_DrawColorBar**  (Arduino IDE/CLI, Arduino IDE v2.3.11, PIOARDUINO 1.4.14)
- **09\_lvgl\_Porting** (Arduino IDE/CLI, Arduino IDE v2.3.11)


### Arduino IDE/CLI vs PIOARDUINO vs PlatformIO

Under construction...

PlatformIO and Pioarduono are ESP(32) development environment blugins to Visual Code Studio.
Pioarduino is newer fork from PlatformIO and keep better in sync with "original" Arduino IDE/CLI
world's versions and libraries. It is suggested to use Pioarduino instead of PlatformIO.
Pioarduino is much more professional ESP application development environment than Arduino IDE/CLI !!!
- https://github.com/pioarduino/pioarduino-vscode-ide
- https://randomnerdtutorials.com/vs-code-pioarduino-ide-esp32/
- https://marketplace.visualstudio.com/items?itemName=pioarduino.pioarduino-ide
- https://github.com/pioarduino/


### Arduino IDE Config

Pioarduino (and PlarformIO) can use Arduino libraries.
- https://lvgl.io/docs/open/integration/frameworks/platformio

**Important:** *09\_lvgl\_porting* demo
- https://lvgl.io/docs/open/integration/frameworks/arduino

Due to some limitations of Arduino's build system you need to copy directories
*lvgl/examples* to *lvgl/src/examples*. Similarly for the demos *lvgl/demos* to *lvgl/src/demos*.

- *C:\\users\\<username>\\Documents\\Arduino\\libraries\\lvgl\\examples* to
  - *C:\\users\\<username>\\Documents\\Arduino\\libraries\\lvgl\\src\\examples*
- *C:\\users\\<username>\\Documents\\Arduino\\libraries\\lvgl\\demos* to
  - *C:\\users\\<username>\\Documents\\Arduino\\libraries\\lvgl\\src\\demos*

**Add following libraries** using Arduino IDE tool (LIBRARY MANAGER)

- **ESP32\_Display\_Panel**
  * Published by: ***espressif***
  * Version: ***1.0.0***
  
- **ESP32\_IO\_Expander** ("automagic" included by ESP32\_Display\_Panel installation)
  * Published by: ***espressif***
  * Version: ***1.0.1***
  
- **esp-lib-utils** ("automagic" included by ESP32\_Display\_Panel installation)
  * Published by: ***espressif***
  * Version: ***0.1.2***
  
- **lvgl**
  * Published by: ***kisvegabor***
  * Version: ***8.4.0***

Even Arduino IDE contain board selection for "Waveshare ESP32-Touch-LCD-4.3" documenting show to select from menus

- Tools / Board: "**ESP32S3 Dev Module**"
- Tools / USB CDC On Boot: "**Enabled**"
- Tools / Flash Size: "**16 MB (128Mb)**"
- Tools / PSRAM: "**OPI PSRAM**"


### Dual Mode Demos  08_DrawColorBar & 09_lvgl_Porting

Demo *08_DrawColorBar* is modified for dual mode build. Same project can build using **Arduino IDE/CLI** and
**VSCode + PIOARDUINO**. Here is list of tricks:

- Original **08_DrawColorBar.ino** is moved to **src/main.cpp**
- Original **09_lvgl_Porting.ino** is moved to **src/main.cpp**
- All other (\*.cpp and \*.h) source files are moved to sub directory **src**
- Original **08_DrawColorBar.ino** is replaced with dummy formal INO file
- Original **09_lvgl_Porting.ino** is replaced with dummy formal INO file
- Added **platformio.ini** project configuration file for pioarduino
- Added required tagged (Github) Arduino ZIP libraries into **zip_libs** directory (see *platformio.ini* file)

**NOTE(s):**

- *09_lvgl_Porting/platformio.ini* file contains extra item *build_src_filter* enable to build demo widgets.
  Remove build_src_filter item when developing your own application (see also *https* reference just before item). 

### Restore Original Default Firmware

Read the guide

* https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3/Firmware-Flashing

Give following commands (replace "**PORT**" with proper port like COM10)

* python -m esptool --chip esp32s3 --port PORT erase-flash
* python -m esptool --chip esp32s3 --port PORT write-flash 0x0 ESP32-S3-Touch-LCD-4.3\_FactoryOnly\_20260224.bin


### Read Partitioning Info (PLATFORMIO Application)

Read partitioning info from ESP32 target with command
- python -m esptool --chip=esp32s3 --port=COM10 read-flash 0x8000 0xc00 partitions_08_DrawColorBar.img

Convert partitioning info to human readable format
- C:\Users\mattihirvonen\.platformio\packages\framework-arduinoespressif32\tools\gen_esp32part.exe partitions_08_DrawColorBar.img

Result:
- \# ESP-IDF Partition Table
- \# Name, Type, SubType, Offset, Size, Flags
- nvs,data,nvs,0x9000,20K,
- otadata,data,ota,0xe000,8K,
- app0,app,ota_0,0x10000,3264K,
- app1,app,ota_1,0x340000,3264K,
- spiffs,data,spiffs,0x670000,1536K,
- coredump,data,coredump,0x7f0000,64K,
