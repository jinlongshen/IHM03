cmake_minimum_required(VERSION 3.20)
project(IHM03 LANGUAGES C ASM)

set(cube "${CMAKE_CURRENT_SOURCE_DIR}/third_party/STM32CubeG4")
set(example "${cube}/Projects/NUCLEO-G431RB/Examples/GPIO/GPIO_IOToggle")
set(hal "${cube}/Drivers/STM32G4xx_HAL_Driver")
set(device "${cube}/Drivers/CMSIS/Device/ST/STM32G4xx")
set(bsp "${cube}/Drivers/BSP/STM32G4xx_Nucleo")

if(NOT EXISTS "${example}/Src/main.c"
   OR NOT EXISTS "${hal}/Inc/stm32g4xx_hal.h"
   OR NOT EXISTS "${device}/Include/stm32g431xx.h"
   OR NOT EXISTS "${bsp}/stm32g4xx_nucleo.h")
    message(FATAL_ERROR "The vendored STM32CubeG4 source is incomplete. Restore third_party/STM32CubeG4 from Git.")
endif()

set(ide "${example}/STM32CubeIDE")
set(linker_script "${ide}/STM32G431RBTX_FLASH.ld")
set(cpu_flags -mcpu=cortex-m4 -mthumb -mfpu=fpv4-sp-d16 -mfloat-abi=hard)

add_executable(ihm03_gpio.elf
    "${example}/Src/main.c"
    "${example}/Src/stm32g4xx_hal_msp.c"
    "${example}/Src/stm32g4xx_it.c"
    "${example}/Src/system_stm32g4xx.c"
    "${ide}/Application/Startup/startup_stm32g431rbtx.s"
    "${ide}/Application/User/syscalls.c"
    "${ide}/Application/User/sysmem.c"
    "${hal}/Src/stm32g4xx_hal.c"
    "${hal}/Src/stm32g4xx_hal_cortex.c"
    "${hal}/Src/stm32g4xx_hal_gpio.c"
    "${hal}/Src/stm32g4xx_hal_pwr.c"
    "${hal}/Src/stm32g4xx_hal_pwr_ex.c"
    "${hal}/Src/stm32g4xx_hal_rcc.c"
)
target_include_directories(ihm03_gpio.elf PRIVATE
    "${example}/Inc"
    "${hal}/Inc"
    "${device}/Include"
    "${cube}/Drivers/CMSIS/Include"
    "${bsp}"
)
target_compile_definitions(ihm03_gpio.elf PRIVATE STM32G431xx USE_HAL_DRIVER USE_NUCLEO_64)
target_compile_options(ihm03_gpio.elf PRIVATE ${cpu_flags} -ffunction-sections -fdata-sections)
target_link_options(ihm03_gpio.elf PRIVATE
    ${cpu_flags}
    --specs=nano.specs
    --specs=nosys.specs
    "-T${linker_script}"
    "-Wl,--gc-sections,-Map,${CMAKE_CURRENT_BINARY_DIR}/ihm03_gpio.map"
)
set_property(TARGET ihm03_gpio.elf APPEND PROPERTY LINK_DEPENDS "${linker_script}")
add_custom_command(TARGET ihm03_gpio.elf POST_BUILD
    COMMAND "${CMAKE_SIZE}" "$<TARGET_FILE:ihm03_gpio.elf>"
    VERBATIM
)
