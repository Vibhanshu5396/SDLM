# STM32F401RE Bootloader

Custom bootloader for the STM32F401RETx, built with STM32CubeIDE / STM32CubeMX.

## Hardware
- MCU: STM32F401RET6 (Nucleo-F401RE or custom board)
- Debugger: ST-LINK

## Build
1. Open STM32CubeIDE -> File -> Import -> Existing Projects into Workspace
2. Select this folder
3. Build with Project -> Build Project
4. Flash with Run -> Debug / Run

## Project structure
- `Core/`     application source (main, interrupts, peripherals)
- `Drivers/`  STM32 HAL and CMSIS drivers
- `docs/`     notes, memory map, protocol description
- `tools/`    host-side scripts (flash utilities, etc.)
- `Bootloader.ioc`  CubeMX configuration

## Memory layout
| Region | Address | Size |
|--------|---------|------|
| Bootloader | 0x08000000 | TBD |
| Application | TBD | TBD |

## License
See LICENSE.
