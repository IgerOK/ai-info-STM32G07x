# STM32G070 vs STM32G071 — шпаргалка
> Источник: ST DS12766 Rev 3 (June 2025, STM32G070CB/KB/RB) + DS12232 Rev 5 (June 2025, STM32G071x8/xB)
> Ссылка: https://www.st.com/resource/en/datasheet/stm32g070rb.pdf , https://www.st.com/resource/en/datasheet/stm32g071rb.pdf

Оба — Arm Cortex-M0+ (до 64 МГц), 128 КБ Flash, 36 КБ SRAM (32 КБ с HW-parity), 4× USART, ADC 12-бит, DMA, RTC, TAMP, I2C×2, SPI×2 (SPI2 без NSS, SPI3 без I2S), TIM1/3/14/15/16/17, TIM6/7, CRC, WWDG/IWDG, SWD, VBAT.
Семейства: G070 = G0x0 (value line), G071 = G0x1 (mainstream). Реф. мануалы: RM0454 / RM0444.

## Ключевые отличия

| Параметр | STM32G070 (G0x0) | STM32G071 (G0x1) |
|---|---|---|
| Datasheet | DS12766 Rev 3 | DS12232 Rev 5 |
| Ref. manual | RM0454 | RM0444 |
| Errata | ES0468 | ES0418 |
| Напряжение | 2.0–3.6 В | 1.7–3.6 В |
| Температурный диапазон | -40…+85 °C | -40…+85/+105/+125 °C (по типу) |
| TIM2 | **нет** | есть |
| LPTIM1/LPTIM2 | **нет** | есть |
| LPUART1 | **нет** | есть |
| DAC 12-бит ×2 (PA4/PA5) | **нет** | есть |
| VREFBUF (внутр. буфер опорного напряжения) | **нет** | есть |
| COMP (2 компаратора) | **нет** | есть |
| AES-128 | **нет** | есть |
| RNG (генератор случайных чисел) | **нет** | есть |
| CAN-FD (FDCAN) | **нет** | есть |
| USB Type-C PD controller | **нет** | есть |
| Securable area во Flash | нет | есть (3.3.1) |
| Flash | 128 КБ (CB/KB) / … | up to 128 КБ (x8: 64 КБ; xB: 128 КБ) |

> Громкость/суммарная периферия: G071 — «полный» вариант (DAC, COMP, AES, RNG, CAN-FD, LPUART, TIM2, LPTIM есть в RM0444),
> G070 — value line: те же ядро/флэш/ADC, но без аналоговых «роскошей» и CAN-FD.

## Boot modes (оба, 3.5)
- По умолчанию загрузка из основной Flash.
- BOOT0-варианты: SWD (всегда доступен), UART System Memory Bootloader (115200 8N1) —
  в legacy-режиме (nBOOT_SEL=0) выбор определяется уровнем пина PA14/CLKSWD
  (внешний резистор ~10 кОм к GND + джампер); в новом режиме (nBOOT_SEL=1) — только SWD.
  См. `../option-bytes.md` и RM0444/RM0454, раздел Option bytes.

## Низкие режимы (3.7.4, оба)
Sleep, Stop0, Stop1, Stop2 (G071 до 3.6В: Stop2 < 2.2В), Shutdown.
Wakeup: EXTI (включая wakeup-пин PA0), RTC, COMP (G071), USB-SOF (нет, USB-физики нет).
- Stop2: VDD > 2.5 В, RAM удерживается только при включённом retention.

## Флэш (3.3)
- 128 КБ (G071x8 — 64 КБ), блоки 1 КБ + двойной bank при xB.
- Программирование 3.0–3.6 В; при 1.7–3.0 В (G071) или 2.0–3.0 В (G070) только чтение.
  (Внимание: напряжение программирования G070: 2.0–3.6 В, но медленное программирование 2.0–3.0.)
- Опции (option bytes): BOR, IWDG, RDP, nBOOT_SEL, NRST_MODE — см. `../option-bytes.md`.

## RAM (3.4)
- 36 КБ SRAM + 4 КБ (G071: с SECURABLE area; без parity).
- При включённой hardware parity: 32 КБ доступно.

## Часы (3.9)
- MSI (многоплоскостная осцилляторная), HSI14/HSE16/HSE48 (по типу), LSI (32 кГц), LSE.
- PLL до 64 МГц; USB/CAN-FD clock (G071) — 48 МГц.
