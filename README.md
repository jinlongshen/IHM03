# P-NUCLEO-IHM03 firmware

This target repository follows the sibling STM32N6 layout with a root CMake build, an Arm toolchain file under `tool/`, and ST sources under `third_party/`. Open `IHM03.code-workspace` to see this target alongside `../embedded_orchestration`.

The kit combines a NUCLEO-G431RB controller, an X-NUCLEO-IHM16M1 power board, and a GBM2804H-100T motor. [ST kit documentation](https://www.st.com/en/evaluation-tools/p-nucleo-ihm03.html)

## Build the ST controller-board baseline

Install CMake and the GNU Arm Embedded toolchain with newlib. From the repository root:

```sh
cmake -S . -B .build -DCMAKE_TOOLCHAIN_FILE=tool/arm-none-eabi-gcc.cmake
cmake --build .build --parallel
```

The build produces `.build/ihm03_gpio.elf` and `.build/ihm03_gpio.map` from ST’s NUCLEO-G431RB `GPIO_IOToggle` example. The example toggles the user LED. Use the bare Nucleo board for any GPIO smoke test and back up the working kit firmware first.

## Factory-style motor firmware

ST identifies the factory firmware as a version of its `P-IHM03-Potentiometer` example. In [X-CUBE-MCSDK](https://www.st.com/en/embedded-software/x-cube-mcsdk.html), open the Motor Control Workbench example **Speed ramp with Potentiometer on P-NUCLEO-IHM03 kit**, follow the example’s instructions, and generate the project for STM32CubeIDE under `.local/`. Build the generated project in CubeIDE. Record the MCSDK and CubeMX versions for reproducibility. The exact factory revision has not been established here. [ST’s confirmation](https://community.st.com/stm32-mcus-motor-control-34/p-nucleo-ihm03-not-working-as-described-in-the-getting-started-3173)

Before programming a generated image, stop the motor and read the full 128 KiB of internal flash via ST-LINK. Run from the repository root with only the intended probe connected:

```sh
mkdir -p .local
STM32_Programmer_CLI -c port=SWD -u 0x08000000 0x20000 .local/factory.hex
```

Keep the backup locally. Confirm that CubeProgrammer reports a successful read before programming. After programming an MCSDK image, verify start and stop with the blue user button and speed control with the potentiometer. [ST kit user manual](https://www.st.com/resource/en/user_manual/dm00594259-stm32-motorcontrol-pack-using-the-foc-algorithm-for-threephase-lowvoltage-and-lowcurrent-motor-evaluation-stmicroelectronics.pdf)

## Shared workbench

The sibling workbench accepts a target repository override. Start it from the sibling checkout:

```sh
cd ../embedded_orchestration
TARGET_REPOSITORY="$(realpath ../IHM03)" .venv/bin/python main.py
```

Use the CMake build gate for the GPIO baseline. Check the build exit code and the IHM03 ELF and map above. The existing UI, signed-image audit, agent profiles, ST Sidekick queries, and flash action are still STM32N6-specific. Use Motor Control Workbench, CubeIDE, and CubeProgrammer for the G431 motor project and hardware workflow.

## Third-party source provenance

The files under `third_party/STM32CubeG4` are the unmodified source subset needed to build ST’s GPIO example. The target Git repository uses SHA-256 and the vendor repository uses SHA-1, so the baseline is tracked as files. The vendor license files travel with the source.

| Component | Upstream revision |
| --- | --- |
| [STM32CubeG4](https://github.com/STMicroelectronics/STM32CubeG4) | `140db648b016ba49b05ca790b5b66e3477807839` |
| [STM32G4 HAL](https://github.com/STMicroelectronics/stm32g4xx_hal_driver) | `a6001282dfacfff57e9710250f15e4333b578865` |
| [STM32G4 CMSIS device](https://github.com/STMicroelectronics/cmsis_device_g4) | `25664ddc3a7624ae9627ae8c4c672073dc5b2539` |
| [STM32G4 Nucleo BSP](https://github.com/STMicroelectronics/stm32g4xx-nucleo-bsp) | `33045a8df151b6a63565f2b5e1800f4358c396a1` |
