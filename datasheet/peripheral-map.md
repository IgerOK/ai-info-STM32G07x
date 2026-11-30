# STM32G070/G071 — Peripheral map (доступность периферии + pinout)
> Источник: ST DS12766 Rev 3 (G070, June 2025) + DS12232 Rev 5 (G071, June 2025), гл. 4 Pinouts
> Ссылка: https://www.st.com/resource/en/datasheet/stm32g070rb.pdf , https://www.st.com/resource/en/datasheet/stm32g071rb.pdf

## Какая периферия где

| Периферия | G070 (G0x0) | G071 (G0x1) |
|---|---|---|
| Cortex-M0+ до 64 МГц, MPU | да | да |
| Flash 128 КБ | да | да (x8: 64 КБ) |
| SRAM 36 КБ | да | да |
| ADC 12-бит (до 19 входов) | да | да |
| TIM1, TIM3, TIM14-17, TIM6/7 | да | да |
| TIM2 | нет | да |
| LPTIM1 | нет | да |
| DAC 12-бит ×2 | нет | да |
| VREFBUF | нет | да |
| COMP ×2 | нет | да |
| LPUART1 | нет | да |
| AES-128 | нет | да |
| RNG | нет | да |
| FDCAN (CAN-FD) | нет | да |
| USB Type-C PD controller | нет | да |
| UART bootloader (115200) | да | да |
| RTC + TAMP ×2 + 8× BKP | да | да |
| I2C ×2, SPI ×2, SPI3 | да | да |
| USART ×4, DMA (6 ch) + DMAMUX | да | да |
| WWDG, IWDG, CRC, SWD | да | да |

Ниже — полные таблицы pinout с alternate functions (гл. 4 обоих даташитов).


## G070 pinout (DS12766, стр. 29–39)

Figure 3. STM32G070KxT LQFP32 pinout
Figure 4. STM32G070CxT LQFP48 pinout

PC14-OSC32_IN
PC15-OSC32_OUT
VDD/VDDA
VSS/VSSA
NRST
PA12 [PA10]
PA11 [PA9]
PA14-BOOT0
Top view
LQFP32
1
2
3
5
6
7
8
24
23
22
21
20
19
18
17
29
27
25
32
31
30
28
26
12
14
16
9
10
11
13
15
PB10
PB11
PB12
PC13
PC14-OSC32_IN
PC15-OSC32_OUT
VBAT
VREF+
VDD/VDDA
VSS/VSSA
NRST
PF0-OSC_IN
PF1-OSC_OUT
PA14-BOOT0
PA12 [PA10]
PA11 [PA9]
PC7
PB15
PB14
PB13
PD0
PD1
PD2
PD3
Top view
LQFP48
1
2
3
5
6
7
8
9
10
11
12
36
34
33
32
31
30
29
28
27
26
25
39
37
40
38
45
43
41
48
47
46
44
42
22
24
21
23
16
18
20
13
14
15
17
19

| Column |  | Symbol | Definition |
|---|---|---|---|
| Pin name |  | Terminal name corresponds to its by-default function at reset, unless otherwise specified in parenthesis under the pin name. |  |
| Pin type |  | S | Supply pin |
|  |  | I | Input only pin |
|  |  | I/O | Input / output pin |
| I/O structure |  | FT | 5 V tolerant I/O |
|  |  | TT | 3.6 V tolerant I/O |
|  |  | RST | Reset pin with embedded weak pull-up resistor |
|  |  | Options for TT or FT I/Os |  |
|  |  | _f | I/O, Fm+ capable |
|  |  | _a | I/O, with analog switch function |
|  |  | _c | I/O, with specific electrical characteristics |
|  |  | _d | I/O, with specific electrical characteristics |
| Note |  | Upon reset, all I/Os are set as analog inputs, unless otherwise specified. |  |
| Pin functions | Alternate functions | Functions selected through GPIOx_AFR registers |  |
|  | Additional functions | Functions directly selected/enabled through peripheral registers |  |
Figure 5. STM32G070RxT LQFP64 pinout

PC10
PD6
PD5
PD4
PD3
PD1
PD0
PC9
PD2
Top view
64
63
62
61
60
59
58
57
56
55
54
53
52
51
50
49
1
48
PC11
PC8
2
47
PC12
3
46
PC13
PA14-BOOT0
45
PC14-OSC32_IN
5
44
PC15-OSC32_OUT
PA12 [PA10]
6
43
VBAT
PA11 [PA9]
7
42
VREF+
8
41
VDD/VDDA
PD9
LQFP64
9
40
VSS/VSSA
PD8
10
39
PC7
PF0-OSC_IN
11
38
PF1-OSC_OUT
12
37
NRST
13
36
PC0
14
PB15
PC1
15
34
PB14
PC2
16
33
PB13
PC3
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
PC5
PC4
PB10
PB11
PB12
MSv47927V1

Table 10. Terms and symbols used in Pin assignment and description table
| Pin Number |  |  | Pin name (function upon reset) | Pin type | I/O structure | Note | Alternate functions | Additional functions |
| - | - | 1 | PC11 | I/O | FT | - | USART3_RX, USART4_RX, TIM1_CH4 | - |
| - | - | 2 | PC12 | I/O | FT | - | TIM14_CH1 | - |
| - | 1 | 3 | PC13 | I/O | FT | (1)(2) | TIM1_BKIN | TAMP_IN1,RTC_TS, RTC_OUT1,WKUP2 |
| - | 2 | 4 | PC14- OSC32_IN (PC14) | I/O | FT | (1)(2) | TIM1_BKIN2 | OSC32_IN |
| 2 | - | - | PC14- OSC32_IN (PC14) | I/O | FT | (1)(2) | TIM1_BKIN2 | OSC32_IN,OSC_IN |
| 3 | 3 | 5 | PC15- OSC32_OUT (PC15) | I/O | FT | (1)(2) | OSC32_EN, OSC_EN, TIM15_BKIN | OSC32_OUT |
| - | 4 | 6 | VBAT | S | - | - | - | - |
| - | 5 | 7 | VREF+ | S | - | - | - | - |
| 4 | 6 | 8 | VDD/VDDA | S | - | - | - | - |
| 5 | 7 | 9 | VSS/VSSA | S | - | - | - | - |
| - | 8 | 10 | PF0-OSC_IN (PF0) | I/O | FT | - | TIM14_CH1 | OSC_IN |
| - | 9 | 11 | PF1- OSC_OUT (PF1) | I/O | FT | - | OSC_EN, TIM15_CH1N | OSC_OUT |
| 6 | 10 | 12 | NRST | I/O | RST | - | - | NRST |
| - | - | 13 | PC0 | I/O | FT | - | - | - |
| - | - | 14 | PC1 | I/O | FT | - | TIM15_CH1- | - |
| - | - | 15 | PC2 | I/O | FT | - | SPI2_MISO, TIM15_CH2 | - |
| - | - | 16 | PC3 | I/O | FT | - | SPI2_MOSI | - |
| 7 | 11 | 17 | PA0 | I/O | FT_a | - | SPI2_SCK, USART2_CTS, USART4_TX | ADC_IN0, TAMP_IN2,WKUP1 |

Table 11. Pin assignment and description
| Pin Number |  |  | Pin name (function upon reset) | Pin type | I/O structure | Note | Alternate functions | Additional functions |
| 8 | 12 | 18 | PA1 | I/O | FT_a | - | SPI1_SCK/I2S1_CK, USART2_RTS_DE_CK, USART4_RX, TIM15_CH1N, I2C1_SMBA, EVENTOUT | ADC_IN1 |
| 9 | 13 | 19 | PA2 | I/O | FT_a | - | SPI1_MOSI/I2S1_SD, USART2_TX, TIM15_CH1 | ADC_IN2, WKUP4,LSCO |
| 10 | 14 | 20 | PA3 | I/O | FT_a | - | SPI2_MISO, USART2_RX, TIM15_CH2, EVENTOUT | ADC_IN3 |
| - | 15 | 21 | PA4 | I/O | TT_a | - | SPI1_NSS/I2S1_WS, SPI2_MOSI, TIM14_CH1, EVENTOUT | ADC_IN4, RTC_OUT2 |
| 11 | - | - | PA4 | I/O | TT_a | - | SPI1_NSS/I2S1_WS, SPI2_MOSI, TIM14_CH1, EVENTOUT | ADC_IN4, TAMP_IN1, RTC_TS, RTC_OUT1,WKUP2 |
| 12 | 16 | 22 | PA5 | I/O | TT_a | - | SPI1_SCK/I2S1_CK, USART3_TX, EVENTOUT | ADC_IN5 |
| 13 | 17 | 23 | PA6 | I/O | FT_a | - | SPI1_MISO/I2S1_MCK, TIM3_CH1, TIM1_BKIN, USART3_CTS, TIM16_CH1 | ADC_IN6 |
| 14 | 18 | 24 | PA7 | I/O | FT_a | - | SPI1_MOSI/I2S1_SD, TIM3_CH2, TIM1_CH1N, TIM14_CH1, TIM17_CH1 | ADC_IN7 |
| - | - | 25 | PC4 | I/O | FT_a | - | USART3_TX, USART1_TX | ADC_IN17 |
| - | - | 26 | PC5 | I/O | FT_a | - | USART3_RX, USART1_RX | ADC_IN18, WKUP5 |
| 15 | 19 | 27 | PB0 | I/O | FT_a | (3) | SPI1_NSS/I2S1_WS, TIM3_CH3, TIM1_CH2N, USART3_RX | ADC_IN8 |
| 16 | 20 | 28 | PB1 | I/O | FT_a | - | TIM14_CH1, TIM3_CH4, TIM1_CH3N, USART3_RTS_DE_CK, EVENTOUT | ADC_IN9 |
| 17 | 21 | 29 | PB2 | I/O | FT_a | - | SPI2_MISO, USART3_TX, EVENTOUT | ADC_IN10 |
| - | 22 | 30 | PB10 | I/O | FT_fa | - | USART3_TX, SPI2_SCK, I2C2_SCL | ADC_IN11 |
| Pin Number |  |  | Pin name (function upon reset) | Pin type | I/O structure | Note | Alternate functions | Additional functions |
| - | 23 | 31 | PB11 | I/O | FT_fa | - | SPI2_MOSI, USART3_RX, I2C2_SDA | ADC_IN15 |
| - | 24 | 32 | PB12 | I/O | FT_a | - | SPI2_NSS, TIM1_BKIN, TIM15_BKIN, EVENTOUT | ADC_IN16 |
| - | 25 | 33 | PB13 | I/O | FT_f | - | SPI2_SCK, TIM1_CH1N, USART3_CTS, TIM15_CH1N, I2C2_SCL, EVENTOUT | - |
| - | 26 | 34 | PB14 | I/O | FT_f | - | SPI2_MISO, TIM1_CH2N, USART3_RTS_DE_CK, TIM15_CH1, I2C2_SDA, EVENTOUT | - |
| - | 27 | 35 | PB15 | I/O | FT_c | (3) | SPI2_MOSI, TIM1_CH3N, TIM15_CH1N, TIM15_CH2, EVENTOUT | RTC_REFIN |
| 18 | 28 | 36 | PA8 | I/O | FT_c | (3) | MCO, SPI2_NSS, TIM1_CH1, EVENTOUT | - |
| 19 | 29 | 37 | PA9 | I/O | FT_fd | (3) | MCO, USART1_TX, TIM1_CH2, SPI2_MISO, TIM15_BKIN, I2C1_SCL, EVENTOUT | - |
| 20 | 30 | 38 | PC6 | I/O | FT | (3) | TIM3_CH1 | - |
| - | 31 | 39 | PC7 | I/O | FT | - | TIM3_CH2 | - |
| - | - | 40 | PD8 | I/O | FT | - | USART3_TX, SPI1_SCK/I2S1_CK | - |
| - | - | 41 | PD9 | I/O | FT | - | USART3_RX, SPI1_NSS/I2S1_WS, TIM1_BKIN2 | - |
| 21 | 32 | 42 | PA10 | I/O | FT_fd | (3) | SPI2_MOSI, USART1_RX, TIM1_CH3, TIM17_BKIN, I2C1_SDA, EVENTOUT | - |
| 22 | 33 | 43 | PA11 [PA9](4) | I/O | FT_f | (3) | SPI1_MISO/I2S1_MCK, USART1_CTS, TIM1_CH4, TIM1_BKIN2, I2C2_SCL | - |
| 23 | 34 | 44 | PA12 [PA10](4) | I/O | FT_f | (3) | SPI1_MOSI/I2S1_SD, USART1_RTS_DE_CK, TIM1_ETR, I2S_CKIN, I2C2_SDA | - |
| Pin Number |  |  | Pin name (function upon reset) | Pin type | I/O structure | Note | Alternate functions | Additional functions |
| 24 | 35 | 45 | PA13 | I/O | FT | (5) | SWDIO, IR_OUT, EVENTOUT | - |
| 25 | 36 | 46 | PA14-BOOT0 | I/O | FT | (5) | SWCLK, USART2_TX, EVENTOUT | BOOT0 |
| 26 | 37 | 47 | PA15 | I/O | FT | - | SPI1_NSS/I2S1_WS, USART2_RX, USART4_RTS_DE_CK, USART3_RTS_DE_CK, EVENTOUT | - |
| - | - | 48 | PC8 | I/O | FT | - | TIM3_CH3, TIM1_CH1 | - |
| - | - | 49 | PC9 | I/O | FT | - | I2S_CKIN, TIM3_CH4, TIM1_CH2 | - |
| - | 38 | 50 | PD0 | I/O | FT_c | (3) | EVENTOUT, SPI2_NSS, TIM16_CH1 | - |
| - | 39 | 51 | PD1 | I/O | FT_d | (3) | EVENTOUT, SPI2_SCK, TIM17_CH1 | - |
| - | 40 | 52 | PD2 | I/O | FT_c | (3) | USART3_RTS_DE_CK, TIM3_ETR, TIM1_CH1N | - |
| - | 41 | 53 | PD3 | I/O | FT_d | (3) | USART2_CTS, SPI2_MISO, TIM1_CH2N | - |
| - | - | 54 | PD4 | I/O | FT | - | USART2_RTS_DE_CK, SPI2_MOSI, TIM1_CH3N | - |
| - | - | 55 | PD5 | I/O | FT | - | USART2_TX, SPI1_MISO/I2S1_MCK, TIM1_BKIN | - |
| - | - | 56 | PD6 | I/O | FT | - | USART2_RX, SPI1_MOSI/I2S1_SD | - |
| 27 | 42 | 57 | PB3 | I/O | FT_a | - | SPI1_SCK/I2S1_CK, TIM1_CH2, USART1_RTS_DE_CK, EVENTOUT | - |
| 28 | 43 | 58 | PB4 | I/O | FT_a | - | SPI1_MISO/I2S1_MCK, TIM3_CH1, USART1_CTS, TIM17_BKIN, EVENTOUT | - |
| 29 | 44 | 59 | PB5 | I/O | FT | - | SPI1_MOSI/I2S1_SD, TIM3_CH2, TIM16_BKIN, I2C1_SMBA | WKUP6 |
| Pin Number |  |  | Pin name (function upon reset) | Pin type | I/O structure | Note | Alternate functions | Additional functions |
| 30 | 45 | 60 | PB6 | I/O | FT_fa | - | USART1_TX, TIM1_CH3, TIM16_CH1N, SPI2_MISO, I2C1_SCL, EVENTOUT | - |
| 31 | 46 | 61 | PB7 | I/O | FT_fa | - | USART1_RX, SPI2_MOSI, TIM17_CH1N, USART4_CTS, I2C1_SDA, EVENTOUT | - |
| 32 | 47 | 62 | PB8 | I/O | FT_f | - | SPI2_SCK, TIM16_CH1, USART3_TX, TIM15_BKIN, I2C1_SCL, EVENTOUT | - |
| 1 | 48 | 63 | PB9 | I/O | FT_f | - | IR_OUT, TIM17_CH1, USART3_RX, SPI2_NSS, I2C1_SDA, EVENTOUT | - |
| - | - | 64 | PC10 | I/O | FT | - | USART3_TX, USART4_TX, TIM1_CH3 | - |
1.
PC13, PC14 and PC15 are supplied through the power switch. Since the switch only sinks a limited amount of
current (3 mA), the use of GPIOs PC13 to PC15 in output mode is limited:
- The speed should not exceed 2 MHz with a maximum load of 30 pF
- These GPIOs must not be used as current sources (for example to drive a LED).
2.
After an RTC domain power-up, PC13, PC14 and PC15 operate as GPIOs. Their function then depends on the
content of the RTC registers as they are not reset by the system reset. For details on how to manage these GPIOs,
refer to the RTC domain and RTC register descriptions in the RM0444 reference manual.
3.
Upon reset, a pull-down resistor might be present on PA8, PB15, PD0, or PD2, depending on the voltage level on
PA9/PC6, PA10/PB0, PD1, and PD3, respectively. In order to disable this resistor, strobe the UCPDx_STROBE bit of
the SYSCFG_CFGR1 register during start-up sequence.
4.
Pins PA9/PA10 can be remapped in place of pins PA11/PA12 (default mapping), using SYSCFG_CFGR1 register.
5.
Upon reset, these pins are configured as SW debug alternate functions, and the internal pull-up on PA13 pin and the
internal pull-down on PA14 pin are activated.

| PA0 | SPI2_SCK | USART2_CTS | - | - | USART4_TX | - | - | - |
| PA1 | SPI1_SCK/ I2S1_CK | USART2_RTS _DE_CK | - | - | USART4_RX | TIM15_CH1N | I2C1_SMBA | EVENTOUT |
| PA2 | SPI1_MOSI/ I2S1_SD | USART2_TX | - | - | - | TIM15_CH1 | - | - |
| PA3 | SPI2_MISO | USART2_RX | - | - | - | TIM15_CH2 | - | EVENTOUT |
| PA4 | SPI1_NSS/ I2S1_WS | SPI2_MOSI | - | - | TIM14_CH1 | - | - | EVENTOUT |
| PA5 | SPI1_SCK/ I2S1_CK | - | - | - | USART3_TX | - | - | EVENTOUT |
| PA6 | SPI1_MISO/ I2S1_MCK | TIM3_CH1 | TIM1_BKIN | - | USART3_CTS | TIM16_CH1 | - | - |
| PA7 | SPI1_MOSI/ I2S1_SD | TIM3_CH2 | TIM1_CH1N | - | TIM14_CH1 | TIM17_CH1 | - | - |
| PA8 | MCO | SPI2_NSS | TIM1_CH1 | - | - | - | - | EVENTOUT |
| PA9 | MCO | USART1_TX | TIM1_CH2 | - | SPI2_MISO | TIM15_BKIN | I2C1_SCL | EVENTOUT |
| PA10 | SPI2_MOSI | USART1_RX | TIM1_CH3 | - | - | TIM17_BKIN | I2C1_SDA | EVENTOUT |
| PA11 | SPI1_MISO/ I2S1_MCK | USART1_CTS | TIM1_CH4 | - | - | TIM1_BKIN2 | I2C2_SCL | - |
| PA12 | SPI1_MOSI/ I2S1_SD | USART1_RTS _DE_CK | TIM1_ETR | - | - | I2S_CKIN | I2C2_SDA | - |
| PA13 | SWDIO | IR_OUT | - | - | - | - | - | EVENTOUT |
| PA14 | SWCLK | USART2_TX | - | - | - | - | - | EVENTOUT |
| PA15 | SPI1_NSS/ I2S1_WS | USART2_RX | - | - | USART4_RTS _DE_CK | USART3_RTS _DE_CK | - | EVENTOUT |
USART4_RX
I2C1_SMBA
TIM1_ETR
I2S_CKIN
I2C2_SDA

Table 12. Port A alternate function mapping
USART2_RTS
USART2_TX
TIM15_CH1
TIM3_CH2
TIM1_CH1N
TIM17_CH1
USART1_RTS
USART2_RX
USART4_RTS
TIM3_CH1
USART3_CTS
TIM16_CH1
USART1_CTS
TIM1_CH4
TIM1_BKIN2
I2C2_SCL
USART2_RX
TIM15_CH2
USART2_CTS
USART4_TX
MCO
TIM1_CH1
MCO
USART1_TX
TIM1_CH2
I2C1_SCL
PA11
USART1_RX
TIM1_CH3
TIM17_BKIN
I2C1_SDA
PA12
SWDIO
IR_OUT
PA14
SWCLK
USART2_TX
| PB0 | SPI1_NSS/ I2S1_WS | TIM3_CH3 | TIM1_CH2N | - | USART3_RX | - | - | - |
| PB1 | TIM14_CH1 | TIM3_CH4 | TIM1_CH3N | - | USART3_RTS _DE_CK | - | - | EVENTOUT |
| PB2 | - | SPI2_MISO | - | - | USART3_TX | - | - | EVENTOUT |
| PB3 | SPI1_SCK/ I2S1_CK | TIM1_CH2 | - | - | USART1_RTS _DE_CK | - | - | EVENTOUT |
| PB4 | SPI1_MISO/ I2S1_MCK | TIM3_CH1 | - | - | USART1_CTS | TIM17_BKIN | - | EVENTOUT |
| PB5 | SPI1_MOSI/ I2S1_SD | TIM3_CH2 | TIM16_BKIN | - | - | - | I2C1_SMBA | - |
| PB6 | USART1_TX | TIM1_CH3 | TIM16_CH1N | - | SPI2_MISO | - | I2C1_SCL | EVENTOUT |
| PB7 | USART1_RX | SPI2_MOSI | TIM17_CH1N | - | USART4_CTS | - | I2C1_SDA | EVENTOUT |
| PB8 | - | SPI2_SCK | TIM16_CH1 | - | USART3_TX | TIM15_BKIN | I2C1_SCL | EVENTOUT |
| PB9 | IR_OUT | - | TIM17_CH1 | - | USART3_RX | SPI2_NSS | I2C1_SDA | EVENTOUT |
| PB10 | - | - | - | - | USART3_TX | SPI2_SCK | I2C2_SCL | - |
| PB11 | SPI2_MOSI | - | - | - | USART3_RX | - | I2C2_SDA | - |
| PB12 | SPI2_NSS | - | TIM1_BKIN | - | - | TIM15_BKIN | - | EVENTOUT |
| PB13 | SPI2_SCK | - | TIM1_CH1N | - | USART3_CTS | TIM15_CH1N | I2C2_SCL | EVENTOUT |
| PB14 | SPI2_MISO | - | TIM1_CH2N | - | USART3_RTS _DE_CK | TIM15_CH1 | I2C2_SDA | EVENTOUT |
| PB15 | SPI2_MOSI | - | TIM1_CH3N | - | TIM15_CH1N | TIM15_CH2 | - | EVENTOUT |

Table 13. Port B alternate function mapping
TIM3_CH2
TIM16_BKIN
I2C1_SMBA
TIM1_CH2
USART1_RTS
TIM3_CH3
TIM1_CH2N
TIM3_CH1
USART1_CTS
TIM17_BKIN
USART1_TX
TIM1_CH3
TIM16_CH1N
I2C1_SCL
USART1_RX
TIM17_CH1N
USART4_CTS
I2C1_SDA
TIM16_CH1
I2C1_SCL
IR_OUT
TIM17_CH1
I2C1_SDA
TIM3_CH4
TIM1_CH3N
USART3_RTS
PB11
I2C2_SDA
PB15
TIM1_CH3N
TIM15_CH2
PB10
I2C2_SCL
PB12
PB13
TIM1_CH1N
USART3_CTS
I2C2_SCL
PB14
TIM1_CH2N
USART3_RTS
| PC0 | - | - | - | - | - | - | - | - |
| PC1 | - | - | TIM15_CH1 | - | - | - | - | - |
| PC2 | - | SPI2_MISO | TIM15_CH2 | - | - | - | - | - |
| PC3 | - | SPI2_MOSI | - | - | - | - | - | - |
| PC4 | USART3_TX | USART1_TX | - | - | - | - | - | - |
| PC5 | USART3_RX | USART1_RX | - | - | - | - | - | - |
| PC6 | - | TIM3_CH1 | - | - | - | - | - | - |
| PC7 | - | TIM3_CH2 | - | - | - | - | - | - |
| PC8 | - | TIM3_CH3 | TIM1_CH1 | - | - | - | - | - |
| PC9 | I2S_CKIN | TIM3_CH4 | TIM1_CH2 | - | - | - | - | - |
| PC10 | USART3_TX | USART4_TX | TIM1_CH3 | - | - | - | - | - |
| PC11 | USART3_RX | USART4_RX | TIM1_CH4 | - | - | - | - | - |
| PC12 | - | - | TIM14_CH1 | - | - | - | - | - |
| PC13 | - | - | TIM1_BKIN | - | - | - | - | - |
| PC14 | - | - | TIM1_BKIN2 | - | - | - | - | - |
| PC15 | OSC32_EN | OSC_EN | TIM15_BKIN | - | - | - | - | - |

Table 14. Port C alternate function mapping
PC0
PC1
TIM15_CH1
PC2
TIM15_CH2
PC3
PC4
USART1_TX
PC5
USART1_RX
TIM3_CH1
PC7
TIM3_CH2
PC8
TIM3_CH3
TIM1_CH1
PC9
I2S_CKIN
TIM3_CH4
TIM1_CH2
PC11
USART4_RX
TIM1_CH4
PC10
USART4_TX
TIM1_CH3
PC12
PC13
PC14
TIM1_BKIN2
PC15
OSC32_EN
OSC_EN
| PD0 | EVENTOUT | SPI2_NSS | TIM16_CH1 | - | - | - | - | - |
| PD1 | EVENTOUT | SPI2_SCK | TIM17_CH1 | - | - | - | - | - |
| PD2 | USART3_RTS _DE_CK | TIM3_ETR | TIM1_CH1N | - | - | - | - | - |
| PD3 | USART2_CTS | SPI2_MISO | TIM1_CH2N | - | - | - | - | - |
| PD4 | USART2_RTS _DE_CK | SPI2_MOSI | TIM1_CH3N | - | - | - | - | - |
| PD5 | USART2_TX | SPI1_MISO/ I2S1_MCK | TIM1_BKIN | - | - | - | - | - |
| PD6 | USART2_RX | SPI1_MOSI/ I2S1_SD | - | - | - | - | - | - |
| PD8 | USART3_TX | SPI1_SCK/ I2S1_CK | - | - | - | - | - | - |
| PD9 | USART3_RX | SPI1_NSS/ I2S1_WS | TIM1_BKIN2 | - | - | - | - | - |
| PF0 | - | - | TIM14_CH1 | - | - | - | - | - |
| PF1 | OSC_EN | - | TIM15_CH1N | - | - | - | - | - |
Table 16. Port F alternate function mapping
Table 15. Port D alternate function mapping
TIM1_BKIN2
          *

TIM3_ETR
TIM1_CH1N
TIM1_CH3N
PF0
PF1
OSC_EN
PD0
TIM16_CH1
PD1
TIM17_CH1
PD2
USART3_RTS
PD3
USART2_CTS
TIM1_CH2N
PD4
USART2_RTS
PD5
USART2_TX
PD6
USART2_RX
PD8
PD9

---

## G071 pinout (DS12232, стр. 36–52)

The devices housed in 28-pin and 32-pin packages come in two variants - “GP” and “N” (the
latter with ordering code having N behind the temperature range digit). Refer to Table 2:
Features and peripheral counts for differences.
Figure 3. STM32G071Ex WLCSP25 ballout

MSv47938V2
A
B
C
D
E
PA14-
BOOT0
PC14-
_IN
PA12
[PA10]
PC15-
_OUT
PA11
[PA9]
VDD/
VDDA
VSS/
VSSA
PF2 -
NRST

Figure 4. STM32G071GxU UFQFPN28 pinout

MSv42122V2
UFQFPN28
MSv39713V4
UFQFPN28
GP version
N version
(_GxUxN)
(_GxU)

Figure 5. STM32G071KxT LQFP32 pinout

MSv42120V1
LQFP32
MSv39712V3
LQFP32
GP version
N version
(_KxTxN)
(_KxT)

Figure 6. STM32G071KxU UFQFPN32 pinout

MSv42121V1
UFQFPN32
VSS
MSv39715V3
UFQFPN32
VSS
GP version
N version
(_KxUxN)
(_KxU)

Figure 7. STM32G071CxT LQFP48 pinout
Figure 8. STM32G071CxU UFQFPN48 pinout

MSv39711V3
PF0-OSC_IN
PF1-OSC_OUT
LQFP48
36
35
34
33
39
37
40
38
45
43
41
47
46
44
42
MSv39714V3
UFQFPN48
36
35
34
33
39
37
40
38
45
43
41
47
46
44
42
VSS
PF0-OSC_IN
PF1-OSC_OUT

Figure 9. STM32G071RxT LQFP64 pinout
Figure 10. STM32G071RxI UFBGA64 ballout

MSv39710V3
PC4
PC5
PF0-OSC_IN
PF1-OSC_OUT
PC0
PC1
PC2
PC3
PC8
PD9
PD8
PC9
PD4
PD5
PD6
PC10
LQFP64
46
45
44
43
42
41
40
39
38
37
36
35
34
33
47
55
53
52
51
50
49
56
54
61
59
57
64
63
62
60
58
MSv47971V1
A
B
C
D
E
VDD/
VDDA
VSS/
VSSA
PF2-
NRST
PC0
PF0-
OSC_I
N
PC1
PF1-
OSC_
OUT
PC2
PC3
PC4
PC10
PD6
PC15-
_OUT
PD5
PC14-
_IN
PD4
PD9
PD8
PC5
PC8
PC9
PA12
[PA10]
PA14-
BOOT0
PA11
[PA9]
F
G
H

| Column |  | Symbol | Definition |
|---|---|---|---|
| Pin name |  | Terminal name corresponds to its by-default function at reset, unless otherwise specified in parenthesis under the pin name. |  |
| Pin type |  | S | Supply pin |
|  |  | I | Input only pin |
|  |  | I/O | Input / output pin |
| I/O structure |  | FT | 5 V tolerant I/O |
|  |  | TT | 3.6 V tolerant I/O |
|  |  | RST | Reset pin with embedded weak pull-up resistor |
|  |  | Options for TT or FT I/Os |  |
|  |  | _f | I/O, Fm+ capable |
|  |  | _a | I/O, with analog switch function |
|  |  | _c | I/O, USB Type-C PD capable |
|  |  | _d | I/O, USB Type-C PD Dead Battery function |
| Note |  | Upon reset, all I/Os are set as analog inputs, unless otherwise specified. |  |
| Pin functions | Alternate functions | Functions selected through GPIOx_AFR registers |  |
|  | Additional functions | Functions directly selected/enabled through peripheral registers |  |

Table 11. Terms and symbols used in Pin assignment and description table

Table 12. Pin assignment and description
Pin number
Pin name
Additional
Alternate
functions
functions
Note
Pin type
(function
upon reset)
I/O structure
LQFP64
UFBGA64
WLCSP25
UFQFPN28 - N
UFQFPN28 - GP
LQFP48 / UFQFPN48
LQFP32 / UFQFPN32 - N
LQFP32 / UFQFPN32 - GP
A1
I/O
FT
USART3_RX, USART4_RX,
TIM1_CH4
B2
I/O
FT
LPTIM1_IN1,
UCPD1_FRSTX,
C2
I/O
FT
(1)(2)
TAMP_IN1,RTC_TS,
RTC_OUT1,WKUP2
| Pin number |  |  |  |  |  |  |  | Pin name (function upon reset) | Pin type | I/O structure | Note | Alternate functions | Additional functions |
| WLCSP25 | UFQFPN28 - GP | UFQFPN28 - N | LQFP32 / UFQFPN32 - GP | LQFP32 / UFQFPN32 - N | LQFP48 / UFQFPN48 | UFBGA64 | LQFP64 |  |  |  |  |  |  |
| - | - | - | - | - | 2 | C1 | 4 | PC14- OSC32_IN (PC14) | I/O | FT | (1)(2) | TIM1_BKIN2 | OSC32_IN |
| A5 | 1 | 1 | 2 | 2 | - | - | - | PC14- OSC32_IN (PC14) | I/O | FT | (1)(2) | TIM1_BKIN2 | OSC32_IN,OSC_IN |
| B5 | 2 | 2 | 3 | 3 | 3 | B1 | 5 | PC15- OSC32_OUT (PC15) | I/O | FT | (1)(2) | OSC32_EN, OSC_EN, TIM15_BKIN | OSC32_OUT |
| - | - | - | - | - | 4 | D3 | 6 | VBAT | S | - | - | - | - |
| - | - | - | - | - | 5 | D2 | 7 | VREF+ | S | - | - | - | VREF_OUT |
| C5 | 3 | 3 | 4 | 4 | 6 | D1 | 8 | VDD/VDDA | S | - | - | - | - |
| D5 | 4 | 4 | 5 | 5 | 7 | E1 | 9 | VSS/VSSA | S | - | - | - | - |
| - | - | - | - | - | 8 | F1 | 10 | PF0-OSC_IN (PF0) | I/O | FT | - | TIM14_CH1 | OSC_IN |
| - | - | - | - | - | 9 | G1 | 11 | PF1- OSC_OUT (PF1) | I/O | FT | - | OSC_EN, TIM15_CH1N | OSC_OUT |
| E5 | 5 | 5 | 6 | 6 | 10 | E2 | 12 | PF2 - NRST | I/O | RST, FT | (3) | MCO | NRST |
| - | - | - | - | - | - | E3 | 13 | PC0 | I/O | FT | - | LPTIM1_IN1, LPUART1_RX, LPTIM2_IN1 | - |
| - | - | - | - | - | - | F2 | 14 | PC1 | I/O | FT | - | LPTIM1_OUT, LPUART1_TX, TIM15_CH1 | - |
| - | - | - | - | - | - | G2 | 15 | PC2 | I/O | FT | - | LPTIM1_IN2, SPI2_MISO, TIM15_CH2 | - |
| - | - | - | - | - | - | H1 | 16 | PC3 | I/O | FT | - | LPTIM1_ETR, SPI2_MOSI, LPTIM2_ETR | - |
| C4 | 6 | 6 | 7 | 7 | 11 | H2 | 17 | PA0 | I/O | FT_a | - | SPI2_SCK, USART2_CTS, TIM2_CH1_ETR, USART4_TX, LPTIM1_OUT, UCPD2_FRSTX, COMP1_OUT | COMP1_INM, ADC_IN0, TAMP_IN2,WKUP1 |
| Pin number |  |  |  |  |  |  |  | Pin name (function upon reset) | Pin type | I/O structure | Note | Alternate functions | Additional functions |
| WLCSP25 | UFQFPN28 - GP | UFQFPN28 - N | LQFP32 / UFQFPN32 - GP | LQFP32 / UFQFPN32 - N | LQFP48 / UFQFPN48 | UFBGA64 | LQFP64 |  |  |  |  |  |  |
| D4 | 7 | 7 | 8 | 8 | 12 | H3 | 18 | PA1 | I/O | FT_a | - | SPI1_SCK/I2S1_CK, USART2_RTS_DE_CK, TIM2_CH2, USART4_RX, TIM15_CH1N, I2C1_SMBA, EVENTOUT | COMP1_INP, ADC_IN1 |
| E4 | 8 | 8 | 9 | 9 | 13 | G3 | 19 | PA2 | I/O | FT_a | - | SPI1_MOSI/I2S1_SD, USART2_TX, TIM2_CH3, UCPD1_FRSTX, TIM15_CH1, LPUART1_TX, COMP2_OUT | COMP2_INM, ADC_IN2, WKUP4,LSCO |
| C3 | 9 | 9 | 10 | 10 | 14 | F3 | 20 | PA3 | I/O | FT_a | - | SPI2_MISO, USART2_RX, TIM2_CH4, UCPD2_FRSTX, TIM15_CH2, LPUART1_RX, EVENTOUT | COMP2_INP, ADC_IN3 |
| - | - | - | - | - | 15 | H4 | 21 | PA4 | I/O | TT_a | - | SPI1_NSS/I2S1_WS, SPI2_MOSI, TIM14_CH1, LPTIM2_OUT, UCPD2_FRSTX, EVENTOUT | ADC_IN4, DAC_OUT1, RTC_OUT2 |
| D3 | 10 | 10 | 11 | 11 | - | - | - | PA4 | I/O | TT_a | - | SPI1_NSS/I2S1_WS, SPI2_MOSI, TIM14_CH1, LPTIM2_OUT, UCPD2_FRSTX, EVENTOUT | ADC_IN4, DAC_OUT1, TAMP_IN1,RTC_TS, RTC_OUT1,WKUP2 |
| E3 | 11 | 11 | 12 | 12 | 16 | G4 | 22 | PA5 | I/O | TT_a | - | SPI1_SCK/I2S1_CK, CEC, TIM2_CH1_ETR, USART3_TX, LPTIM2_ETR, UCPD1_FRSTX, EVENTOUT | ADC_IN5, DAC_OUT2 |
| C2 | 12 | 12 | 13 | 13 | 17 | F4 | 23 | PA6 | I/O | FT_a | - | SPI1_MISO/I2S1_MCK, TIM3_CH1, TIM1_BKIN, USART3_CTS, TIM16_CH1, LPUART1_CTS, COMP1_OUT | ADC_IN6 |
| D2 | 13 | 13 | 14 | 14 | 18 | E4 | 24 | PA7 | I/O | FT_a | - | SPI1_MOSI/I2S1_SD, TIM3_CH2, TIM1_CH1N, TIM14_CH1, TIM17_CH1, UCPD1_FRSTX, COMP2_OUT | ADC_IN7 |
| - | - | - | - | - | - | H5 | 25 | PC4 | I/O | FT_a | - | USART3_TX, USART1_TX, TIM2_CH1_ETR | COMP1_INM, ADC_IN17 |
| Pin number |  |  |  |  |  |  |  | Pin name (function upon reset) | Pin type | I/O structure | Note | Alternate functions | Additional functions |
| WLCSP25 | UFQFPN28 - GP | UFQFPN28 - N | LQFP32 / UFQFPN32 - GP | LQFP32 / UFQFPN32 - N | LQFP48 / UFQFPN48 | UFBGA64 | LQFP64 |  |  |  |  |  |  |
| - | - | - | - | - | - | H6 | 26 | PC5 | I/O | FT_a | - | USART3_RX, USART1_RX, TIM2_CH2 | COMP1_INP, ADC_IN18, WKUP5 |
| E2 | 14 | - | 15 | 15 | 19 | F5 | 27 | PB0 | I/O | FT_a | - | SPI1_NSS/I2S1_WS, TIM3_CH3, TIM1_CH2N, USART3_RX, LPTIM1_OUT, UCPD1_FRSTX, COMP1_OUT | ADC_IN8 |
| - | - | 14 | - | - | - | - | - | PB0 | I/O | FT_da | (4) | SPI1_NSS/I2S1_WS, TIM3_CH3, TIM1_CH2N, USART3_RX, LPTIM1_OUT, UCPD1_FRSTX, COMP1_OUT | UCPD1_DBCC2, ADC_IN8 |
| E1 | 15 | - | 16 | 16 | 20 | G5 | 28 | PB1 | I/O | FT_a | - | TIM14_CH1, TIM3_CH4, TIM1_CH3N, USART3_RTS_DE_CK, LPTIM2_IN1, LPUART1_RTS_DE, EVENTOUT | COMP1_INM, ADC_IN9 |
| - | - | - | 17 | - | 21 | H7 | 29 | PB2 | I/O | FT_a | - | SPI2_MISO, USART3_TX, LPTIM1_OUT, EVENTOUT | COMP1_INP, ADC_IN10 |
| - | - | - | - | - | 22 | G6 | 30 | PB10 | I/O | FT_fa | - | CEC, LPUART1_RX, TIM2_CH3, USART3_TX, SPI2_SCK, I2C2_SCL, COMP1_OUT | ADC_IN11 |
| - | - | - | - | - | 23 | H8 | 31 | PB11 | I/O | FT_fa | - | SPI2_MOSI, LPUART1_TX, TIM2_CH4, USART3_RX, I2C2_SDA, COMP2_OUT | ADC_IN15 |
| - | - | - | - | - | 24 | G7 | 32 | PB12 | I/O | FT_a | - | SPI2_NSS, LPUART1_RTS_DE, TIM1_BKIN, TIM15_BKIN, UCPD2_FRSTX, EVENTOUT | ADC_IN16 |
| - | - | - | - | - | 25 | G8 | 33 | PB13 | I/O | FT_f | - | SPI2_SCK, LPUART1_CTS, TIM1_CH1N, USART3_CTS, TIM15_CH1N, I2C2_SCL, EVENTOUT | - |
| Pin number |  |  |  |  |  |  |  | Pin name (function upon reset) | Pin type | I/O structure | Note | Alternate functions | Additional functions |
| WLCSP25 | UFQFPN28 - GP | UFQFPN28 - N | LQFP32 / UFQFPN32 - GP | LQFP32 / UFQFPN32 - N | LQFP48 / UFQFPN48 | UFBGA64 | LQFP64 |  |  |  |  |  |  |
| - | - | - | - | - | 26 | F6 | 34 | PB14 | I/O | FT_f | - | SPI2_MISO, UCPD1_FRSTX, TIM1_CH2N, USART3_RTS_DE_CK, TIM15_CH1, I2C2_SDA, EVENTOUT | - |
| - | - | 15 | - | 17 | 27 | F7 | 35 | PB15 | I/O | FT_c | (4) | SPI2_MOSI, TIM1_CH3N, TIM15_CH1N, TIM15_CH2, EVENTOUT | UCPD1_CC2, RTC_REFIN, |
| D1 | 16 | 16 | 18 | 18 | 28 | F8 | 36 | PA8 | I/O | FT_c | (4) | MCO, SPI2_NSS, TIM1_CH1, LPTIM2_OUT, EVENTOUT | UCPD1_CC1 |
| - | - | - | 19 | 19 | 29 | E6 | 37 | PA9 | I/O | FT_fd | (4) | MCO, USART1_TX, TIM1_CH2, SPI2_MISO, TIM15_BKIN, I2C1_SCL, EVENTOUT | UCPD1_DBCC1 |
| - | 17 | - | 20 | 20 | 30 | E7 | 38 | PC6 | I/O | FT | - | UCPD1_FRSTX, TIM3_CH1, TIM2_CH3 | - |
| - | - | 17 | - | - | - | - | - | PC6 | I/O | FT_d | (4) | UCPD1_FRSTX, TIM3_CH1, TIM2_CH3 | UCPD1_DBCC1 |
| - | - | - | - | - | 31 | E5 | 39 | PC7 | I/O | FT | - | UCPD2_FRSTX, TIM3_CH2, TIM2_CH4 | - |
| - | - | - | - | - | - | E8 | 40 | PD8 | I/O | FT | - | USART3_TX, SPI1_SCK/I2S1_CK, LPTIM1_OUT | - |
| - | - | - | - | - | - | D8 | 41 | PD9 | I/O | FT | - | USART3_RX, SPI1_NSS/I2S1_WS, TIM1_BKIN2 | - |
| - | - | - | 21 | 21 | 32 | D6 | 42 | PA10 | I/O | FT_fd | (4) | SPI2_MOSI, USART1_RX, TIM1_CH3, TIM17_BKIN, I2C1_SDA, EVENTOUT | UCPD1_DBCC2 |
| C1 | 18 | 18 | 22 | 22 | 33 | C8 | 43 | PA11 [PA9](5) | I/O | FT_f | - | SPI1_MISO/I2S1_MCK, USART1_CTS, TIM1_CH4, TIM1_BKIN2, I2C2_SCL, COMP1_OUT | - |
| B1 | 19 | 19 | 23 | 23 | 34 | B8 | 44 | PA12 [PA10](5) | I/O | FT_f | - | SPI1_MOSI/I2S1_SD, USART1_RTS_DE_CK, TIM1_ETR, I2S_CKIN, I2C2_SDA, COMP2_OUT | - |
| Pin number |  |  |  |  |  |  |  | Pin name (function upon reset) | Pin type | I/O structure | Note | Alternate functions | Additional functions |
| WLCSP25 | UFQFPN28 - GP | UFQFPN28 - N | LQFP32 / UFQFPN32 - GP | LQFP32 / UFQFPN32 - N | LQFP48 / UFQFPN48 | UFBGA64 | LQFP64 |  |  |  |  |  |  |
| B2 | 20 | 20 | 24 | 24 | 35 | D7 | 45 | PA13 | I/O | FT | (6) | SWDIO, IR_OUT, EVENTOUT | - |
| A2 | 21 | 21 | 25 | 25 | 36 | C7 | 46 | PA14-BOOT0 | I/O | FT | (6) | SWCLK, USART2_TX, EVENTOUT | BOOT0 |
| A1 | 22 | - | 26 | - | 37 | C6 | 47 | PA15 | I/O | FT | - | SPI1_NSS/I2S1_WS, USART2_RX, TIM2_CH1_ETR, USART4_RTS_DE_CK, USART3_RTS_DE_CK, EVENTOUT | - |
| - | - | - | - | - | - | A8 | 48 | PC8 | I/O | FT | - | UCPD2_FRSTX, TIM3_CH3, TIM1_CH1 | - |
| - | - | - | - | - | - | B7 | 49 | PC9 | I/O | FT | - | I2S_CKIN, TIM3_CH4, TIM1_CH2 | - |
| - | - | 22 | - | 26 | 38 | A7 | 50 | PD0 | I/O | FT_c | (4) | EVENTOUT, SPI2_NSS, TIM16_CH1 | UCPD2_CC1 |
| - | - | 23 | - | 27 | 39 | B6 | 51 | PD1 | I/O | FT_d | (4) | EVENTOUT, SPI2_SCK, TIM17_CH1 | UCPD2_DBCC1 |
| - | - | 24 | - | 28 | 40 | A6 | 52 | PD2 | I/O | FT_c | (4) | USART3_RTS_DE_CK, TIM3_ETR, TIM1_CH1N | UCPD2_CC2 |
| - | - | 25 | - | 29 | 41 | D5 | 53 | PD3 | I/O | FT_d | (4) | USART2_CTS, SPI2_MISO, TIM1_CH2N | UCPD2_DBCC2 |
| - | - | - | - | - | - | C5 | 54 | PD4 | I/O | FT | - | USART2_RTS_DE_CK, SPI2_MOSI, TIM1_CH3N | - |
| - | - | - | - | - | - | B5 | 55 | PD5 | I/O | FT | - | USART2_TX, SPI1_MISO/I2S1_MCK, TIM1_BKIN | - |
| - | - | - | - | - | - | A5 | 56 | PD6 | I/O | FT | - | USART2_RX, SPI1_MOSI/I2S1_SD, LPTIM2_OUT | - |
| - | 23 | - | 27 | - | 42 | B4 | 57 | PB3 | I/O | FT_a | - | SPI1_SCK/I2S1_CK, TIM1_CH2, TIM2_CH2, USART1_RTS_DE_CK, EVENTOUT | COMP2_INM |
| - | 24 | - | 28 | - | 43 | C4 | 58 | PB4 | I/O | FT_a | - | SPI1_MISO/I2S1_MCK, TIM3_CH1, USART1_CTS, TIM17_BKIN, EVENTOUT | COMP2_INP |
| Pin number |  |  |  |  |  |  |  | Pin name (function upon reset) | Pin type | I/O structure | Note | Alternate functions | Additional functions |
| WLCSP25 | UFQFPN28 - GP | UFQFPN28 - N | LQFP32 / UFQFPN32 - GP | LQFP32 / UFQFPN32 - N | LQFP48 / UFQFPN48 | UFBGA64 | LQFP64 |  |  |  |  |  |  |
| A3 | 25 | - | 29 | - | 44 | D4 | 59 | PB5 | I/O | FT | - | SPI1_MOSI/I2S1_SD, TIM3_CH2, TIM16_BKIN, LPTIM1_IN1, I2C1_SMBA, COMP2_OUT | WKUP6 |
| B3 | 26 | 26 | 30 | 30 | 45 | A4 | 60 | PB6 | I/O | FT_fa | - | USART1_TX, TIM1_CH3, TIM16_CH1N, SPI2_MISO, LPTIM1_ETR, I2C1_SCL, EVENTOUT | COMP2_INP |
| A4 | 27 | 27 | 31 | 31 | 46 | A3 | 61 | PB7 | I/O | FT_fa | - | USART1_RX, SPI2_MOSI, TIM17_CH1N, USART4_CTS, LPTIM1_IN2, I2C1_SDA, EVENTOUT | COMP2_INM, PVD_IN |
| B4 | 28 | 28 | 32 | 32 | 47 | B3 | 62 | PB8 | I/O | FT_f | - | CEC, SPI2_SCK, TIM16_CH1, USART3_TX, TIM15_BKIN, I2C1_SCL, EVENTOUT | - |
| - | - | - | 1 | 1 | 48 | C3 | 63 | PB9 | I/O | FT_f | - | IR_OUT, UCPD2_FRSTX, TIM17_CH1, USART3_RX, SPI2_NSS, I2C1_SDA, EVENTOUT | - |
| - | - | - | - | - | - | A2 | 64 | PC10 | I/O | FT | - | USART3_TX, USART4_TX, TIM1_CH3 | - |
1.
PC13, PC14 and PC15 are supplied through the power switch. Since the switch only sinks a limited amount of current (3
mA), the use of GPIOs PC13 to PC15 in output mode is limited:
- The speed should not exceed 2 MHz with a maximum load of 30 pF
- These GPIOs must not be used as current sources (for example to drive a LED).
2.
After an RTC domain power-up, PC13, PC14 and PC15 operate as GPIOs. Their function then depends on the content of
the RTC registers. The RTC registers are not reset upon system reset. For details on how to manage these GPIOs, refer to
the RTC domain and RTC register descriptions in the RM0444 reference manual.
3.
RST I/O structure when the PF2-NRST pin is configured as reset (input or input/output mode), FT I/O structure when the
PF2-NRST pin is configured as GPIO.
4.
Upon reset, a pull-down resistor might be present on PA8, PB15, PD0, or PD2, depending on the voltage level on PA9/PC6,
PA10/PB0, PD1, and PD3, respectively. In order to disable this resistor, strobe the UCPDx_STROBE bit of the
SYSCFG_CFGR1 register during start-up sequence.
5.
Pins PA9/PA10 can be remapped in place of pins PA11/PA12 (default mapping), using SYSCFG_CFGR1 register.
6.
Upon reset, these pins are configured as SW debug alternate functions, and the internal pull-up on PA13 pin and the
internal pull-down on PA14 pin are activated.

| PA0 | SPI2_SCK | USART2_CTS | TIM2_CH1_ETR | - | USART4_TX | LPTIM1_OUT | UCPD2_FRSTX | COMP1_OUT |
| PA1 | SPI1_SCK/ I2S1_CK | USART2_RTS _DE_CK | TIM2_CH2 | - | USART4_RX | TIM15_CH1N | I2C1_SMBA | EVENTOUT |
| PA2 | SPI1_MOSI/ I2S1_SD | USART2_TX | TIM2_CH3 | - | UCPD1_FRSTX | TIM15_CH1 | LPUART1_TX | COMP2_OUT |
| PA3 | SPI2_MISO | USART2_RX | TIM2_CH4 | - | UCPD2_FRSTX | TIM15_CH2 | LPUART1_RX | EVENTOUT |
| PA4 | SPI1_NSS/ I2S1_WS | SPI2_MOSI | - | - | TIM14_CH1 | LPTIM2_OUT | UCPD2_FRSTX | EVENTOUT |
| PA5 | SPI1_SCK/ I2S1_CK | CEC | TIM2_CH1_ETR | - | USART3_TX | LPTIM2_ETR | UCPD1_FRSTX | EVENTOUT |
| PA6 | SPI1_MISO/ I2S1_MCK | TIM3_CH1 | TIM1_BKIN | - | USART3_CTS | TIM16_CH1 | LPUART1_CTS | COMP1_OUT |
| PA7 | SPI1_MOSI/ I2S1_SD | TIM3_CH2 | TIM1_CH1N | - | TIM14_CH1 | TIM17_CH1 | UCPD1_FRSTX | COMP2_OUT |
| PA8 | MCO | SPI2_NSS | TIM1_CH1 | - | - | LPTIM2_OUT | - | EVENTOUT |
| PA9 | MCO | USART1_TX | TIM1_CH2 | - | SPI2_MISO | TIM15_BKIN | I2C1_SCL | EVENTOUT |
| PA10 | SPI2_MOSI | USART1_RX | TIM1_CH3 | - | - | TIM17_BKIN | I2C1_SDA | EVENTOUT |
| PA11 | SPI1_MISO/ I2S1_MCK | USART1_CTS | TIM1_CH4 | - | - | TIM1_BKIN2 | I2C2_SCL | COMP1_OUT |
| PA12 | SPI1_MOSI/ I2S1_SD | USART1_RTS _DE_CK | TIM1_ETR | - | - | I2S_CKIN | I2C2_SDA | COMP2_OUT |
| PA13 | SWDIO | IR_OUT | - | - | - | - | - | EVENTOUT |
| PA14 | SWCLK | USART2_TX | - | - | - | - | - | EVENTOUT |
| PA15 | SPI1_NSS/ I2S1_WS | USART2_RX | TIM2_CH1_ETR | - | USART4_RTS _DE_CK | USART3_RTS _DE_CK | - | EVENTOUT |
TIM2_CH2
USART4_RX
I2C1_SMBA
TIM1_ETR
I2S_CKIN
I2C2_SDA

Table 13. Port A alternate function mapping
USART2_RTS
USART2_TX
TIM2_CH3
TIM15_CH1
LPUART1_TX
CEC
LPTIM2_ETR
TIM3_CH2
TIM1_CH1N
TIM17_CH1
USART1_RTS
LPTIM2_OUT
USART2_RX
USART4_RTS
TIM3_CH1
USART3_CTS
TIM16_CH1
LPUART1_CTS
USART1_CTS
TIM1_CH4
TIM1_BKIN2
I2C2_SCL
USART2_CTS
USART4_TX
USART2_RX
TIM2_CH4
TIM15_CH2
LPUART1_RX
MCO
TIM1_CH1
LPTIM2_OUT
MCO
USART1_TX
TIM1_CH2
I2C1_SCL
PA11
USART1_RX
TIM1_CH3
TIM17_BKIN
I2C1_SDA
PA12
SWDIO
IR_OUT
PA14
SWCLK
USART2_TX
| PB0 | SPI1_NSS/ I2S1_WS | TIM3_CH3 | TIM1_CH2N | - | USART3_RX | LPTIM1_OUT | UCPD1_FRSTX | COMP1_OUT |
| PB1 | TIM14_CH1 | TIM3_CH4 | TIM1_CH3N | - | USART3_RTS _DE_CK | LPTIM2_IN1 | LPUART1_RTS _DE | EVENTOUT |
| PB2 | - | SPI2_MISO | - | - | USART3_TX | LPTIM1_OUT | - | EVENTOUT |
| PB3 | SPI1_SCK/ I2S1_CK | TIM1_CH2 | TIM2_CH2 | - | USART1_RTS _DE_CK | - | - | EVENTOUT |
| PB4 | SPI1_MISO/ I2S1_MCK | TIM3_CH1 | - | - | USART1_CTS | TIM17_BKIN | - | EVENTOUT |
| PB5 | SPI1_MOSI/ I2S1_SD | TIM3_CH2 | TIM16_BKIN | - | - | LPTIM1_IN1 | I2C1_SMBA | COMP2_OUT |
| PB6 | USART1_TX | TIM1_CH3 | TIM16_CH1N | - | SPI2_MISO | LPTIM1_ETR | I2C1_SCL | EVENTOUT |
| PB7 | USART1_RX | SPI2_MOSI | TIM17_CH1N | - | USART4_CTS | LPTIM1_IN2 | I2C1_SDA | EVENTOUT |
| PB8 | CEC | SPI2_SCK | TIM16_CH1 | - | USART3_TX | TIM15_BKIN | I2C1_SCL | EVENTOUT |
| PB9 | IR_OUT | UCPD2_FRSTX | TIM17_CH1 | - | USART3_RX | SPI2_NSS | I2C1_SDA | EVENTOUT |
| PB10 | CEC | LPUART1_RX | TIM2_CH3 | - | USART3_TX | SPI2_SCK | I2C2_SCL | COMP1_OUT |
| PB11 | SPI2_MOSI | LPUART1_TX | TIM2_CH4 | - | USART3_RX | - | I2C2_SDA | COMP2_OUT |
| PB12 | SPI2_NSS | LPUART1_RTS _DE | TIM1_BKIN | - | - | TIM15_BKIN | UCPD2_FRSTX | EVENTOUT |
| PB13 | SPI2_SCK | LPUART1_CTS | TIM1_CH1N | - | USART3_CTS | TIM15_CH1N | I2C2_SCL | EVENTOUT |
| PB14 | SPI2_MISO | UCPD1_FRSTX | TIM1_CH2N | - | USART3_RTS _DE_CK | TIM15_CH1 | I2C2_SDA | EVENTOUT |
| PB15 | SPI2_MOSI | - | TIM1_CH3N | - | TIM15_CH1N | TIM15_CH2 | - | EVENTOUT |
_DE

Table 14. Port B alternate function mapping
TIM3_CH2
TIM16_BKIN
LPTIM1_IN1
I2C1_SMBA
TIM1_CH2
TIM2_CH2
USART1_RTS
TIM3_CH3
TIM1_CH2N
TIM3_CH1
USART1_CTS
TIM17_BKIN
USART1_TX
TIM1_CH3
TIM16_CH1N
LPTIM1_ETR
I2C1_SCL
USART1_RX
TIM17_CH1N
USART4_CTS
LPTIM1_IN2
I2C1_SDA
CEC
TIM16_CH1
I2C1_SCL
IR_OUT
TIM17_CH1
I2C1_SDA
TIM3_CH4
TIM1_CH3N
USART3_RTS
LPUART1_TX
TIM2_CH4
I2C2_SDA
TIM1_CH3N
TIM15_CH2
LPUART1_CTS
TIM1_CH1N
USART3_CTS
I2C2_SCL
TIM1_CH2N
USART3_RTS
CEC
LPUART1_RX
TIM2_CH3
I2C2_SCL
LPUART1_RTS
| PC0 | LPTIM1_IN1 | LPUART1_RX | LPTIM2_IN1 | - | - | - | - | - |
| PC1 | LPTIM1_OUT | LPUART1_TX | TIM15_CH1 | - | - | - | - | - |
| PC2 | LPTIM1_IN2 | SPI2_MISO | TIM15_CH2 | - | - | - | - | - |
| PC3 | LPTIM1_ETR | SPI2_MOSI | LPTIM2_ETR | - | - | - | - | - |
| PC4 | USART3_TX | USART1_TX | TIM2_CH1_ETR | - | - | - | - | - |
| PC5 | USART3_RX | USART1_RX | TIM2_CH2 | - | - | - | - | - |
| PC6 | UCPD1_FRSTX | TIM3_CH1 | TIM2_CH3 | - | - | - | - | - |
| PC7 | UCPD2_FRSTX | TIM3_CH2 | TIM2_CH4 | - | - | - | - | - |
| PC8 | UCPD2_FRSTX | TIM3_CH3 | TIM1_CH1 | - | - | - | - | - |
| PC9 | I2S_CKIN | TIM3_CH4 | TIM1_CH2 | - | - | - | - | - |
| PC10 | USART3_TX | USART4_TX | TIM1_CH3 | - | - | - | - | - |
| PC11 | USART3_RX | USART4_RX | TIM1_CH4 | - | - | - | - | - |
| PC12 | LPTIM1_IN1 | UCPD1_FRSTX | TIM14_CH1 | - | - | - | - | - |
| PC13 | - | - | TIM1_BKIN | - | - | - | - | - |
| PC14 | - | - | TIM1_BKIN2 | - | - | - | - | - |
| PC15 | OSC32_EN | OSC_EN | TIM15_BKIN | - | - | - | - | - |

Table 15. Port C alternate function mapping
PC0
LPTIM1_IN1
LPUART1_RX
LPTIM2_IN1
PC1
LPUART1_TX
TIM15_CH1
PC2
LPTIM1_IN2
TIM15_CH2
PC3
LPTIM1_ETR
LPTIM2_ETR
PC4
USART1_TX
PC5
USART1_RX
TIM2_CH2
TIM3_CH1
TIM2_CH3
TIM3_CH2
TIM2_CH4
PC8
TIM3_CH3
TIM1_CH1
PC9
I2S_CKIN
TIM3_CH4
TIM1_CH2
USART4_RX
TIM1_CH4
PC10
USART4_TX
TIM1_CH3
LPTIM1_IN1
PC14
TIM1_BKIN2
PC15
OSC32_EN
OSC_EN
| PD0 | EVENTOUT | SPI2_NSS | TIM16_CH1 | - | - | - | - | - |
| PD1 | EVENTOUT | SPI2_SCK | TIM17_CH1 | - | - | - | - | - |
| PD2 | USART3_RTS _DE_CK | TIM3_ETR | TIM1_CH1N | - | - | - | - | - |
| PD3 | USART2_CTS | SPI2_MISO | TIM1_CH2N | - | - | - | - | - |
| PD4 | USART2_RTS _DE_CK | SPI2_MOSI | TIM1_CH3N | - | - | - | - | - |
| PD5 | USART2_TX | SPI1_MISO/ I2S1_MCK | TIM1_BKIN | - | - | - | - | - |
| PD6 | USART2_RX | SPI1_MOSI/ I2S1_SD | LPTIM2_OUT | - | - | - | - | - |
| PD8 | USART3_TX | SPI1_SCK/ I2S1_CK | LPTIM1_OUT | - | - | - | - | - |
| PD9 | USART3_RX | SPI1_NSS/ I2S1_WS | TIM1_BKIN2 | - | - | - | - | - |
| PF0 | - | - | TIM14_CH1 | - | - | - | - | - |
| PF1 | OSC_EN | - | TIM15_CH1N | - | - | - | - | - |
| PF2 | MCO | - | - | - | - | - | - | - |
Table 17. Port F alternate function mapping
Table 16. Port D alternate function mapping
LPTIM2_OUT
TIM1_BKIN2
          *

TIM3_ETR
TIM1_CH1N
TIM1_CH3N
PF0
PF1
OSC_EN
PF2
MCO
TIM16_CH1
TIM17_CH1
USART3_RTS
USART2_CTS
TIM1_CH2N
PD4
USART2_RTS
PD5
USART2_TX
PD6
USART2_RX
PD8
PD9
