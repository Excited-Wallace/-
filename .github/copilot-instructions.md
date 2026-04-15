## Repository quick guide for coding agents

This is an embedded STM32 (Cortex-M3, STM32F103C8) firmware project built with Keil uVision (Project.uvprojx). Use these notes to be productive quickly.

- Big picture
  - Target: STM32F103C8 (Keil toolchain ARM-ADS / ARMCC). See `Project.uvprojx` target settings (Device, Include paths, defines).
  - Structure: modules grouped under `Start`, `Library` (STM32 peripheral sources), `System` (timers, USART, flash, watchdog), `Hardware` (sensor drivers, OLED, Relay, Motor), `Gizwits` (cloud/data-point glue), `Utils` (ring buffer, md5, datapoint tools), and `User` (application `main.c`).
  - Runtime flow: `main.c` initializes peripherals, periodically runs `SensorScan()`, updates `userHandle()` and `gizwitsHandle()` to sync data points to Gizwits cloud (`Gizwits/` folder).

- Key files to reference when changing behavior
  - Application flow / UI: `User/main.c` (menu, OLED pages, sensor scan, thresholds, flash read/write).
  - Cloud integration: `Gizwits/gizwits_product.c`, `Gizwits/gizwits_protocol.c/.h` and `Utils/dataPointTools.c` — these implement datapoint serialization and OTA/MD5 helpers (`Utils/gagent_md5.c`).
  - Hardware drivers: `Hardware/*.c` (e.g., `Relay.c`, `Motor.c`, `DHT11.c`, `YL_69.c`, `OLED.c`) and system glue in `System/*` (timers, usart, ADCX.c).

- Build / run / debug
  - Primary build is with Keil uVision using `Project.uvprojx` (ARMCC v5.x). The project includes include paths and defines (e.g. `USE_STDPERIPH_DRIVER`, device pack `Keil.STM32F1xx_DFP.2.4.1`).
  - There is no cross-platform Makefile; to compile outside Keil you'd need to port settings (CPU flags, include paths, and linker/ scatter settings). `Project.uvprojx` shows compiler/linker flags and output directories (`Objects/`, `Listings/`).
  - Cleaning helper: `keilkill.bat` deletes build artefacts (obj, axf, map, listings) — use it to fully clean the repository on Windows.

- Conventions & patterns
  - Peripheral init functions named like `Xxx_Init()` (e.g., `LCD_Init()` style): check `User/main.c` for initialization order (ADC, timers, UARTs, watchdog first). Follow the same naming and init order when adding new modules.
  - Sensor data flow: `SensorScan()` fills `SensorModules sensorData` struct (declared in `Hardware/SensorModules.h`), threshold values stored in `SensorThresholdValue Sensorthreshold` and persisted to flash via `Flash.c` functions (`FLASH_W`, `FLASH_R`) at `0x0801f000`.
  - UI: OLED rendering uses Chinese character helper `OLED_ShowChinese()`; positions are fixed indexes (see `User/main.c`). When changing UI, update page fixed content and number rendering functions (`OLED_ShowNum`, `OLED_ShowString`).
  - Cloud datapoints: `gizwits_product.c` defines datapoint mapping — modify it when adding new remotely-controllable fields. MD5/OTA code lives in `Utils/gagent_md5.c` and is invoked from `Gizwits/gizwits_protocol.c`.

- Editing guidance for AI agents
  - Make minimal scope changes: prefer adding new functions in the existing `Hardware/` or `System/` groups and register them in `User/main.c` init sequence.
  - When touching cloud code, keep datapoint format stable — mirror changes both in `Gizwits/gizwits_product.h` and `Utils/dataPointTools.c`.
  - Persisted layout and magic addresses: flash storage uses hard-coded address `0x0801f000`; do not change without updating references across `User/main.c` and `System/Flash.c`.
  - Naming and style: C with STM32 StdPeriph conventions; keep ISR and timer callback signatures unchanged.

- Quick examples to cite
  - Read thresholds from flash: `Sensorthreshold.tempValue = FLASH_R(FLASH_START_ADDR+4);` in `User/main.c`.
  - Push datapoints: `gizwitsHandle((dataPoint_t *)&currentDataPoint);` in the main loop.
  - MD5 usage for OTA: `GAgent_MD5Init(&romUpdate.ctx);` in `Gizwits/gizwits_protocol.c`.

If any runtime commands or CI steps are missing from this repo, tell me what you'd like to automate (build script, export for GCC/Make, or CI on Windows) and I'll add concrete tasks. Anything unclear or missing in these notes? Please point to areas to expand.
