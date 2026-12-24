# STM32 Motion Detection

Infrared light barrier alarm on an STM32F0DISCOVERY board. When something breaks the beam, the buzzer sounds until the beam is clear again.

Built as a laboratory prototype for the Electronic and Medical Instrumentation specialization at the Technical University of Sofia. Written in C with the STM32 HAL.

![Sensor and buzzer on the breadboard](assets/image.jpg)

## Hardware

- STM32F0DISCOVERY (ARM Cortex-M0)
- KY-010 light barrier
- KY-012 active buzzer
- 100 Ω resistor
- Breadboard and jumper wires

## Wiring

| Component | STM32 pin | Notes |
|---|---|---|
| KY-010 signal | `PC0` | Digital input |
| KY-012 signal | `PF4` | Push-pull output, through the 100 Ω resistor |
| VCC (both modules) | `3V3` | Do not use 5 V |
| GND (both modules) | `GND` | Common ground |

The resistor limits the current from the pin and must be in series with the buzzer.

## Build and flash

Needs [PlatformIO](https://platformio.org/), either the VS Code extension or the command line. Connect the board through its ST-LINK USB port and run:

```sh
pio run --target upload
```
