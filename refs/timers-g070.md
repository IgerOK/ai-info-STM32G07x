# Timers — STM32G0x0 (G070, RM0454): набор таймеров и отличия от G0x1

> Источник: ST RM0454 Rev 5, гл. 15–19 (TIM1/TIM3-4/TIM6-7/TIM14/TIM15-17)
> Ссылка: sources/rm0454-stm32g0x0-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
> Полный текст регистров G0x0 — в RM0454 по указателям ниже (не дублируем, чтобы не раздувать контекст). Для G071 (G0x1) — refs/timers-tim*.md (RM0444).

## Какие таймеры есть в STM32G070 (G0x0)

| Таймер | Тип | Есть в G0x0 | Есть в G0x1 (G071) |
|---|---|---|---|
| TIM1 | advanced-control (16-бит) | да | да |
| TIM2 | general-purpose 32-бит | **НЕТ** | да |
| TIM3 | general-purpose (16-бит) | да | да |
| TIM4 | general-purpose (16-бит) | да | да |
| TIM6 | basic (16-бит) | да | да |
| TIM7 | basic (16-бит) | да | да |
| TIM14 | general-purpose (16-бит) | да | да |
| TIM15 | general-purpose (16-бит) | да | да |
| TIM16 | general-purpose (16-бит) | да | да |
| TIM17 | general-purpose (16-бит) | да | да |
| LPTIM1 | low-power timer | **НЕТ** | да |

Ключевые отличия G0x0 от G0x1: **нет TIM2** и **нет LPTIM1**. Все остальные таймеры совпадают по функциям.

## Где читать в RM0454 (G0x0)

| Тема | Глава RM0454 | Функционал (стр.) | Регистры (стр.) |
|---|---|---|---|
| TIM1 (advanced, complementary, dead-time) | 15 | 15.1–15.3, pp.335–395 | 15.4, pp.396–431 |
| TIM3/TIM4 (general-purpose) | 16 | 16.1–16.3, pp.434–478 | 16.4, pp.479–505 |
| TIM6/TIM7 (basic, DWT/DACTRG) | 17 | 17.1–17.3, pp.508–514 | 17.4, pp.515–520 |
| TIM14 (1-канал, 16-бит) | 18 | 18.1–18.3, pp.521–535 | 18.4, pp.536–545 |
| TIM15/16/17 (basic+PWM) | 19 | 19.1–19.4, pp.547–586 | 19.5 (TIM15) pp.587–609; 19.6 (TIM16/17) pp.612–632 |

Примечание: в RM0454 нет отдельных глав для TIM2 и LPTIM — этих периферийных блоков нет в G0x0. IRTIM (инфракрасный интерфейс) в G0x0 — ч.20 RM0454; в G0x1 (RM0444) — ч.27.

## Сравнение с G0x1 (что менять при переносе кода G071→G070)

- Код, использующий TIM2 или LPTIM, на G070 не скомпилируется / не заработает — замените на TIM3/TIM4 (общие) или TIM6/TIM7 (basic).
- LPTIM-функции (low-power counting, wakeup) на G070 заменяются RTC/LPTIM1 → нет; используйте TIM6/TIM7 + LSI для низких токов.
- Наборы регистров TIM1, TIM3/4, TIM14, TIM15/16/17 совпадают по адресам/битах с G0x1 (см. refs/timers-tim1.md, timers-tim234.md, timers-tim14.md, timers-tim15-17.md) — кроме того, что в G0x0 отсутствуют строки регистров, специфичные TIM2/LPTIM.
