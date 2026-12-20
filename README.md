# STM32_DRIVER

## Current work

Bare-metal LED blink implementation for the STM32L152: toggling the onboard LED connected to **GPIOA Pin 5 (PA5)** by directly programming peripheral registers instead of using STM32 HAL or SPL APIs.

The current `Src/main.c` enables GPIOA through the RCC AHB peripheral clock register, sets PA5 to general-purpose output mode, and toggles it using GPIOA's BSRR register with software delay loops.

## Register pointers used

- **RCC base:** `0x40023800`
- **AHB peripheral clock register:** `RCC + 0x1C` (GPIOA enabled with bit 0)
- **GPIOA base:** `0x40020000`
- **MODER (mode register):** `GPIOA + 0x00` (PA5 set as output with bit 10)
- **BSRR (set/reset register):** `GPIOA + 0x18` (set PA5 with bit 5; reset PA5 with bit 21)

The project is an ongoing bare-metal driver exercise. Future work will expand this register-level implementation into reusable STM32 drivers.

## Resources

- [STM32L100xx, STM32L151xx, STM32L152xx and STM32L162xx Reference Manual](https://www.st.com/resource/en/reference_manual/rm0038-stm32l100xx-stm32l151xx-stm32l152xx-and-stm32l162xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)
- [Bare-metal STM32 driver tutorial playlist](https://www.youtube.com/watch?v=wk_NDPa5USI&list=PLOAfeGId0YgbJykQvD8zGG1y5WmeubdYF&index=3)
