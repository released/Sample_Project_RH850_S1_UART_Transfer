# Sample_Project_RH850_S1_UART_Transfer

[繁體中文](README.zh-TW.md) | [English](README.md)

Independent RH850/F1KM-S1 UART transfer project for EVM R7F701684/16MHz.

| Item | Configuration |
| --- | --- |
| Image role | Standalone Transfer; independent of paired Boot/App installation |
| UART/Xmodem data | RLIN31 TX P0_5,RX P0_4,115200/8-N-1 |
| Diagnostic Log | RLIN30 TX P0_2 / RX P0_3, 115200 8-N-1, on-board UART/USB via J14 |
| Data handling | PING/ECHO/counters; no Flash erase/program commands |

- App identity and IRQ settings belong to the paired App project. image_metadata_config.h owns MCU/Flash/format;isp_transport_config.h owns the selected bus.
- CS+ / CC-RH Build or Rebuild is the normal entry; existing hooks use PowerShell.
- Optional build.ps1 runs from this project root.
- Boot uses DefaultBuild/boot0000_FFFF.hex;App uses its project-named _update.bin; Transfer uses its project-named standalone HEX.
- The build report summarizes actual linked data.
- After Smart Configurator Generate Code, run Rebuild or the same build.ps1 entry.
- Its hooks recreate owned projections and validate the linked metadata, all512 IRQ entries and RAM execution sections.
- App-only builds preserve the paired Boot.
- ENTER/END reset waits for a successfully transmitted complete reply.
- A failed reply cancels the pending protocol reset.

## Hardware connection and image roles

- Data uses RLIN31 TX P0_5 and RX P0_4, crossed to the bridge UART at 115200, 8-N-1 with common ground.
- Disconnect shared CAN/LPS branches. Remove J21 3-4 and 5-6 on BLDC Starter Kit V2; the 10 kOhm pull-down branches affect UART idle bias during reset.
- Diagnostic UART0 uses RLIN30 P0_2/P0_3 through J14, separate from binary data.
- [RH850 wiring](https://released.github.io/slide_boot_loader_for_RH850/serial-device.html#rh850-uart-wiring) owns the board pin/switch table.
- [UART operation](https://released.github.io/slide_simple_renesas_isp_tool/uart.html) owns Tool steps; [RH850 UART](https://released.github.io/slide_boot_loader_for_RH850/uart-device.html#upgrade-rh850-uart) owns paired image settings and mechanisms.

Install this project's standalone HEX. Transfer needs no App BIN and performs no Flash update. The complete 960 KiB App BIN limit belongs to the paired Boot/App contract.

```mermaid
flowchart TD
  accTitle: Standalone UART Transfer
  accDescr: Foreground framed requests are checked and answered without Flash writes.
  A[hardware_init] --> B[loop and receive frame]
  B --> C{Length and CRC32 valid?}
  C -->|No| B
  C -->|Yes| D[PING or ECHO or INFO or counters]
  D --> E[Encode and send complete reply]
  E --> B
```

## User code entry

`custom_func.c` provides `hardware_init()` for initialization and `loop()` for
foreground service. Add application initialization and foreground work through
these callbacks, retaining the existing communication service calls.
The selected main/startup adapter owns entry and handoff. Generated peripheral
files remain under `src/`; retain the project's MTPJ source selection when using
Code Generator or Smart Configurator, then rebuild to validate the image and vectors.

## Project layout and standalone build

This project includes its own source files, configuration headers and build tools.
A sibling Boot, App or Transfer checkout is not required to compile it.
Keep the project directory name aligned with its `.mtpj` filename; remove a ZIP download suffix when necessary.
Build with CS+ Rebuild, or run the local PowerShell entry:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| Location | Responsibility |
| --- | --- |
| `custom_func.c` | Project initialization in `hardware_init()` and recurring work in `loop()`; runtime orchestration stays here |
| `hal/can` | CAN service, controller driver and CAN adapter, when used by this project |
| `hal/device` | Device, clock, peripheral and CPU handoff APIs |
| `hal/image` | Metadata parser/profile, image validation and software CRC |
| `hal/flash` | Flash access/geometry APIs, when required by the selected image |
| `hal/isp` | Update/Transfer protocol and transport processing APIs |
| Root configuration headers | Local MCU/Flash, handoff and communication contract |
| `tools` and root PowerShell helpers | Local metadata/IRQ generation and linked-image checks |
| `src` | Code Generator or Smart Configurator peripheral sources |

Only the sources registered in this project's CS+ configuration are linked.
Generated main/vector implementations must not become a second active entry.
Retain the `custom_func.c` callbacks and the selected startup adapter after code generation.

- Boot and App each carry local contracts. Keep MCU, Flash layout, image format, IRQ ABI, handoff and communication settings compatible when installing a pair.
- Edit App releases in `app_image_config.h` and `app_irq_handlers.h` in the App project. Rebuild the selected App to regenerate metadata, vectors, update BIN and timing BINs.
- An App-only build does not require Boot sources and does not rewrite Boot. Optional combined-image packaging may read validated Boot artifacts when available.

## Diagnostic text output

The project-local `retarget_config.h` selects the formatter at compile time:

```c
#define TINY_PRINTF_FULL 1 /* 1: Full C99-format mode; 0: Current mode. */
```

Rebuild after changing the mode. Full is the default and supports C99 integer,
string/character, pointer, `f/F/e/E/g/G/a/A`, `n`, `hh/h/l/ll/j/z/t/L`, flags,
numeric/dynamic width and precision. Current retains the existing format subset,
finite rounding and attempted-character counts. Both retain streamed precision
and the project's finite UART0 wait; ISP data uses its independent interface.

```c
#include "retarget.h"
/* Foreground, after UART0 initialization. Use types matching each format. */
tiny_printf("counter=%lu status=0x%08lX\r\n", counter, status);
tiny_printf("voltage=%*.*f size=%zu\r\n", 12, 3, voltage, size);
```

Full uses fixed C locale and nearest/ties-to-even rounding. Its exact decimal
conversion does not delegate to the vendor `printf`. Double/long-double precision
follows the selected CC-RH `-Xdbl_size` setting (both types must match); extra
printed decimals do not add floating-point precision. `%lc`/`%ls` accept C-locale
ASCII wide characters; unrepresentable characters return a negative result.
Ordinary `%s` copies encoded bytes. `%p` uses hexadecimal `0x...`, including
`0x0` for null; pointer notation is implementation-defined by the C standard.

Full returns the count accepted by UART, or a negative result on format/count/
encoding errors or UART timeout. This is not receiver/wire acknowledgement.
`SendChar()` returns the accepted unsigned byte or -1 on its existing wait bound.
Current mode ignores the hook error and retains attempted-output counts.
Format in foreground code, not in an ISR or Flash P/E path.

Format examples and the mode table are described in the
[RH850 Log guide](https://released.github.io/slide_boot_loader_for_RH850/app-development.html#rh850-runtime-log).

## UART0 local console

- Diagnostic UART0 uses115200,8-N-1; UART1 or I2C retains binary ISP traffic.
- `z` or `Z` requests a normal MCU reset after the current reply completes; I2C includes final NACK/STOP.
- Foreground RX/TX traces show16-bit sequence, command, length and complete validated payload. `LOG_DROP` counts discarded text records.
- G16 services text from existing packet buffers for at most200ms before accepting another framed request; other MCUs use bounded snapshot queues.

## Role and startup flow

- Role: Transfer.
- [RH850 / UART Boot/App flow and platform differences](https://released.github.io/slide_boot_loader_for_RH850/architecture.html#boot-flow-rh850-uart).
- Transfer uses its own programmer HEX and has no Flash-update path.
- Boot and App must retain matching image and IRQ contracts.
