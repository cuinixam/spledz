# SPLed on Zephyr

spledz builds the SPLed product line with plain Zephyr. It is one leg of a
three-way comparison of software product line (SPL) approaches. The other two
are [avengineers/SPLed](https://github.com/avengineers/SPLed) (spl-core) and
[yanga-project/spledy](https://github.com/yanga-project/spledy) (yanga). All
three build the same product, so the differences come from the framework and
not from the software.

This repository contains no product code and no yanga. The components and the
feature model stay in `yanga-project/spledy`, which west pulls in as a project
at a pinned commit. Everything here is what it costs to put that product line
on Zephyr.

## Installing the tools

You need Git, Python 3 and [pypeline](https://github.com/cuinixam/pypeline).
pypeline installs everything else: a venv with west, and through
[poks](https://github.com/cuinixam/poks) (see `poks.json`) cmake, ninja and the
`riscv64-zephyr-elf` cross toolchain. No Zephyr SDK is needed.

```bash
pipx install pypeline-runner
```

On Ubuntu the prerequisites are one apt line:

```bash
sudo apt-get install -y git python3 python3-venv pipx libc6-dev picocom
```

`libc6-dev` is what the host compiler links against for the `sim` platform.
`picocom` reads the serial console.

The `sim` platform (`native_sim`) builds and runs only on Linux. On macOS and
Windows use the dev container in `.devcontainer/` or a Linux VM for it. The
`esp32h2` platform builds anywhere, macOS included. Do not use the container
and the host on the same clone at the same time: they share `.venv`, and its
binaries are platform specific.

The first `pypeline run` creates the venv, installs the tools, sets up the west
workspace (Zephyr, spledy and the Espressif HAL under `deps/` and `modules/`),
fetches the ESP32-H2 radio blobs, and then builds.

## Building a variant

A build is one variant for one platform:

```bash
pypeline run -i platform=<platform> -i variant=<variant>
```

For example `pypeline run -i platform=esp32h2 -i variant=disco`. The output goes
to `build/<platform>/<variant>/`.

Variants (one `app/prj_<variant>.conf` each):

- `disco`: the LED blinks green, and up/down change the blink rate.
- `sleep`: constant purple light, and up/down change the brightness.
- `spa`: brightness pulsates, and the light alternates purple and green.

Platforms (declared in `pypeline.yaml`, step `ZephyrBuild`):

- `sim`: board `native_sim/native/64`, host compiler, Linux only.
- `esp32h2`: board `esp32h2_devkitm/esp32h2`, `riscv64-zephyr-elf` from poks.

Without arguments, `pypeline run` builds `disco` for `esp32h2`.

You can also call west directly, after a first `pypeline run` and with its
environment loaded:

```bash
source .venv/bin/activate
source build/install/env_setup.sh
west build -b native_sim/native/64 -d build/sim/disco app -- -DFILE_SUFFIX=disco
```

For `esp32h2` the toolchain flags are needed as well (`ZEPHYR_TOOLCHAIN_VARIANT`,
`CROSS_COMPILE`, `CROSS_COMPILE_TOOLCHAIN_PATH`, `SYSROOT_DIR`). See
`steps/zephyr_build.py` for how the build step sets them.

## Adding a variant

1. Create `app/prj_<variant>.conf`. Copy an existing one: the first block is
   the Zephyr settings every variant repeats (Zephyr's `FILE_SUFFIX` replaces
   `prj.conf`, it does not extend it). The second block is the product
   features, taken from spledy's `variants/<Name>/config.txt`. The symbols are
   defined in spledy's `KConfig`.
2. If the variant needs a component that no variant used before, add its
   source to `app/CMakeLists.txt` with `target_sources_ifdef` on the feature
   symbol that selects it, and its `src` folder to `target_include_directories`.
   `brightness_controller` is the existing example.
3. Add the variant name to the `variant` list of the CI matrix in
   `.github/workflows/build.yml`.
4. Build it for each platform: `pypeline run -i platform=<p> -i variant=<variant>`.

Hardware-specific settings do not belong in the variant. They go in
`app/boards/<board>.conf` (Kconfig) and `app/boards/<board>.overlay`
(devicetree). Zephyr picks these up by board name and merges them on top of the
variant. The file name is the board target with `/` replaced by `_`, for example
`native_sim_native_64.conf`. A name that matches no board is silently ignored.

## Flashing and running

The application boots powered off. You switch it on and drive it with shell
commands, which replace the keyboard of SPLed's `pc_terminal` platform:

```
uart:~$ spled power     # on, and again for off
uart:~$ spled up        # faster blinking (disco) or brighter (sleep)
uart:~$ spled down
uart:~$ spled state
```

Each command presses the emulated or real button pin for twenty task periods,
long enough for the debouncing in the power button component.

### On the ESP32-H2 board

```bash
pypeline run -i variant=disco --command "west flash -d build/esp32h2/disco"
picocom /dev/ttyACM1 -b 115200        # Ctrl-A Ctrl-X to quit
```

`--command` runs `west flash` after the build, with the tools pypeline
installed on the PATH. `west flash` uses esptool, which is already in the venv.
It picks the port itself, or you pass `--esp-device <port>`. The board enters
download mode on its own, so no button press is needed. The LED is the onboard WS2812 on GPIO8.

On Linux the board shows up as two `/dev/ttyACM*` devices. The console is on
the one with USB vendor ID `1a86` (the CH343 bridge), not `303a` (the SoC's own
USB). The wrong one opens fine but stays silent. To check:

```bash
for d in /dev/ttyACM*; do echo "== $d"; udevadm info -q property -n "$d" | grep -E 'ID_VENDOR_ID|ID_MODEL='; done
```

On Linux your user also needs the `dialout` group:
`sudo usermod -aG dialout $USER`, then log in again.

Physical buttons are optional. They are active low with the internal pull-up,
so a button connects its pin to ground:

- Power: GPIO10
- Up: GPIO11
- Down: GPIO12

Buttons and shell commands work together, in any order. GPIO9 (BOOT) is left
alone because flashing uses it. The pins are set in
`app/boards/esp32h2_devkitm.overlay`.

### On the simulator (Linux)

```bash
./build/sim/disco/zephyr/zephyr.exe
```

The shell runs in the terminal that started the binary. The LED is drawn on a
second UART. On startup the binary prints a line like
`uart connected to pseudotty: /dev/pts/3`. Open that device in a second
terminal to see the LED as a coloured block:

```bash
picocom /dev/pts/3        # the number changes every run
```

Use `picocom`, not `screen`: `screen` drops the 24-bit colour, so the block
stays grey. The RGB values are printed next to the block as well.

## What the port costs

What carries over for free:

- **The feature model.** SPLed uses KConfig and so does Zephyr, so `app/Kconfig`
  sources spledy's `KConfig` and the whole model appears.
- **The components.** They compile unmodified. They include `autoconf.h` by
  name, and Zephyr generates a header with that name.

What does not:

- **The variant model.** SPLed lists its variants under `variants/`. Zephyr has
  no place for that, so each variant is a `prj_<name>.conf` chosen with
  `FILE_SUFFIX`. Nothing in the source tree lists the valid names except the CI
  matrix and this README.
- **Shared variant configuration.** `FILE_SUFFIX` replaces `prj.conf`, so every
  variant file repeats the same Zephyr settings.
- **Per-variant component lists.** In SPLed a variant names its components.
  Here the selection is derived again from a feature symbol with
  `target_sources_ifdef`.
- **The platform layer.** Zephyr describes hardware in devicetree, so the LED
  and button adapters were rewritten against `gpio-leds`, `gpio-keys` and
  `led_strip`. The interface headers stayed unchanged.
- **The word "platform".** Zephyr has a board, a toolchain and Kconfig
  fragments, but no name for the combination. The `ZephyrBuild` step config in
  `pypeline.yaml` is where SPLed's platform went.
- **The way a person drives it.** `pc_terminal` is also a keyboard simulator.
  Here that became a shell command that drives a GPIO
  (`app/src/buttons_shell.c`).
- **Compiler settings from the platform.** SPLed's toolchain files define
  `SPLE_TESTABLE_STATIC`. Here `app/CMakeLists.txt` defines it.
- **Tool provisioning.** Zephyr has no answer for installing a toolchain, so
  pypeline and poks do it, as in the yanga leg. This layer is not part of the
  comparison.

Not ported:

- **The Arduino platforms.** Zephyr has no AVR architecture.
- **The gtest platform.** Zephyr tests use twister, with its own matrix.
- **The Base/Dev variant.** It holds example components, not the product.

## How the workspace is laid out

This repository is the west workspace root. `pypeline run` configures it
directly instead of with `west init -l`, which would put `.west` one level up:

```
spledz/
├── .west/           workspace marker and local config
├── app/             the Zephyr application
├── deps/
│   ├── spledy/      the product line, unmodified
│   └── zephyr/
└── modules/hal/espressif/
```

Zephyr sits in `deps/zephyr` and not at the root, because Zephyr would treat
this repository as a module and the Kconfig parse would recurse. As a result
Zephyr cannot find itself, so the `ZephyrSetup` step sets `ZEPHYR_BASE` and
writes it into `build/install/env_setup.sh`. The cloned trees are in
`.gitignore`.
