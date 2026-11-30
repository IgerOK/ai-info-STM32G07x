# Роутинг документации для LLM-агента (STM32G070/G071)

Правило: открывай ТОЛЬКО нужный файл, не загружай весь репо в контекст.
Вариант чипа: G070 (G0x0) или G071 (G0x1) — сначала посмотри `datasheet/summary.md`,
потом выбирай файл по таблице. Конвенция имён: без суффикаса = G071 (RM0444),
суффикс `-g070` = G070 (RM0454).

| Вопрос | Открывать файл |
|---|---|
| Какой у меня чип / что за чем / отличия G070 vs G071 / флэш, RAM, такты | `datasheet/summary.md` |
| Электрика: напряжения, токи, режимы питания, тайминги | G070: `datasheet/electrical.md` • G071: `datasheet/electrical-g071-1.md` + `datasheet/electrical-g071-2.md` |
| Какая периферия на каких пинах (LQFP48 и др.), AF-таблицы | `datasheet/peripheral-map.md` |
| Часы: источники, PLL, прескалеры, переключение SYSCLK, resets | G071: `refs/rcc.md` • G070: `refs/rcc-g070.md` |
| Low-power: Stop/Standby/Shutdown, wakeup, токы режимов | G071: `refs/pwr.md` + `refs/pwr-2.md` • G070: `refs/pwr-g070.md` |
| USART / UART / LIN / Modbus / smartcard | G071: `refs/usart.md` + `refs/usart-2.md` • G070: `refs/usart-g070.md` + `refs/usart-g070-2.md` |
| LPUART (только G071!) | `refs/lpuart.md` + `refs/lpuart-2.md` |
| Таймеры: TIM1 (advanced) | G071: `refs/timers-tim1.md` • G070: `refs/timers-g070.md` (указатель в RM0454 ch.15) |
| Таймеры: TIM2/3/4 (TIM2 только в G071) | G071: `refs/timers-tim234.md` • G070: `refs/timers-g070.md` (RM0454 ch.16, TIM3/4) |
| Таймеры: TIM6/7 (basic) | G071: `refs/timers-tim67.md` • G070: `refs/timers-g070.md` (RM0454 ch.17) |
| Таймеры: TIM14 / TIM15 / TIM16 / TIM17 | G071: `refs/timers-tim14.md`, `refs/timers-tim15-17.md`, `refs/timers-tim15-17-regs.md`, `refs/timers-tim16-17-regs.md` • G070: `refs/timers-g070.md` (RM0454 ch.18-19) |
| LPTIM (только G071!) | `refs/timers-lptim.md` |
| ADC: каналы, времена выборки, режимы, watchdog, oversampling | G071: `refs/adc.md` + `refs/adc-2.md` • G070: `refs/adc-g070.md` + `refs/adc-g070-2.md` |
| DMA + DMAMUX: каналы, запросы, мультиплексирование | G071: `refs/dma.md` • G070: `refs/dma-g070.md` |
| I2C (мастер/слейв, SMBus, фильтры) | G071: `refs/spi-i2c.md` + `refs/spi-i2c-regs.md` • G070: `refs/spi-i2c-g070.md` + `refs/spi-i2c-regs-g070.md` |
| SPI / I2S | G071: `refs/spi.md` + `refs/spi-regs.md` • G070: `refs/spi-g070.md` + `refs/spi-regs-g070.md` |
| FDCAN / CAN-FD (только G071!) | `refs/canfd.md` + `refs/canfd-regs.md` |
| «Почему не работает», странные баги, silicon-ограничения | G070: `errata/errata-g070.md` (ES0468) • G071: `errata/errata-g071.md` (ES0418) |
| Option bytes: BOR/IWDG/RDP/nBOOT_SEL/CLKSWD/NRST, загрузка UART/SWD | `option-bytes.md` |
| Имена API / HAL-функции | `Drivers/` из проекта STM32Cube (НЕ этот репо) |

## Быстрый чек «есть ли периферия у меня»

| Периферия | G070 (G0x0) | G071 (G0x1) |
|---|---|---|
| TIM2, LPTIM1 | нет | да |
| LPUART1 | нет | да |
| FDCAN | нет | да |
| DAC, COMP, AES, RNG, USB-PD | нет | да |
| TIM1/3/4/6/7/14/15/16/17 | да | да |
| ADC, DMA1/2, USART1-3, SPI1/2, I2C1/2 | да | да |
