# P-NUCLEO-IHM03 embedded target

- This repository targets the NUCLEO-G431RB controller in the P-NUCLEO-IHM03 kit.
- Root CMake builds ST's GPIO baseline. Keep the vendor sources in third_party/STM32CubeG4 at their pinned revision.
- Motor Control Workbench exports and factory flash dumps belong under .local/. See README.md for source provenance and the bench workflow.
- Treat flashing as an explicit hardware operation. The sibling workbench's STM32N6 flash command is specific to its external flash and signed images.
