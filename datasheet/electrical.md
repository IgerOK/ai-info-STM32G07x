# STM32G070CB/KB/RB — Electrical characteristics (глава 5)
> Источник: ST DS12766 Rev 3, June 2025, гл. 5 Electrical characteristics (стр. 40–83)
> Ссылка: https://www.st.com/resource/en/datasheet/stm32g070rb.pdf

5
5.1
Parameter conditions
Unless otherwise specified, all voltages are referenced to VSS.
Parameter values defined at temperatures or in temperature ranges out of the ordering
information scope are to be ignored.
Packages used for characterizing certain electrical parameters may differ from the
commercial packages as per the ordering information.
5.1.1
Minimum and maximum values
Unless otherwise specified, the minimum and maximum values are guaranteed in the worst
conditions of ambient temperature, supply voltage and frequencies by tests in production on
100% of the devices with an ambient temperature at TA = 25 °C and TA = TA(max) (given by
the selected temperature range).
Data based on characterization results, design simulation and/or technology characteristics
are indicated in the table footnotes and are not tested in production. Based on
characterization, the minimum and maximum values refer to sample tests and represent the
mean value plus or minus three times the standard deviation (mean ±3σ).
5.1.2
Typical values
Unless otherwise specified, typical data are based on TA = 25 °C, VDD = VDDA = 3 V. They
are given only as design guidelines and are not tested.
Typical ADC accuracy values are determined by characterization of a batch of samples from
a standard diffusion lot over the full temperature range, where 95% of the devices have an
error less than or equal to the value indicated (mean ±2σ).
5.1.3
Typical curves
Unless otherwise specified, all typical curves are given only as design guidelines and are
not tested.
5.1.4
Loading capacitor
The loading conditions used for pin parameter measurement are shown in Figure 6.
5.1.5
Pin input voltage
The input voltage measurement on a pin of the device is described in Figure 7.

Figure 6. Pin loading conditions
Figure 7. Pin input voltage
MCU pin
C = 50 pF
MCU pin
VIN

5.1.6
Power supply scheme
Figure 8. Power supply scheme
Caution:
Power supply pin pair (VDD/VDDA and VSS/VSSA) must be decoupled with filtering
ceramic capacitors as shown above. These capacitors must be placed as close as possible
to, or below, the appropriate pins on the underside of the PCB to ensure the good
functionality of the device.
MSv47984V2
VDD
Backup circuitry
(LSE, RTC and
backup registers)
Kernel logic
(CPU, digital and
memories)
Level shifter
IO
logic
IN
OUT
Regulator
GPIOs
1.55 V to 3.6 V
1 x 100 nF
+ 1 x 4.7 μF
VDD/VDDA
VBAT
VCORE
Power
switch
VDDIO1
ADC
VREF+
VREF-
VSS/VSSA
VREF
100 nF
VSS
VSSA
VDDA
VDD
VREF+

| Symbol | Ratings | Min | Max | Unit |
| V DD | External supply voltage | -0.3 | 4.0 | V |
| V BAT | External supply voltage on VBAT pin | -0.3 | 4.0 | V |
| V REF+ | External voltage on VREF+ pin | -0.3 | Min(V + 0.4, 4.0) DD | V |
| V (1) IN | Input voltage on FT_xx pins except FT_c | -0.3 | V + 4.0(2)(3) DD | V |
|  | Input voltage on FT_c pins | -0.3 | 5.5 |  |
|  | Input voltage on any other pin | -0.3 | 4.0 |  |
| Symbol | Ratings | Max | Unit |
| I VDD/VDDA | Current into VDD/VDDA power pin (source)(1) | 100 | mA |
| I VSS/VSSA | Current out of VSS/VSSA ground pin (sink)(2) | 100 | mA |
| I IO(PIN) | Output current sunk by any I/O and control pin except FT_f | 15 | mA |
|  | Output current sunk by any FT_f pin | 20 |  |
|  | Output current sourced by any I/O and control pin | 15 |  |
5.1.7
Current consumption measurement
Figure 9. Current consumption measurement scheme
VBAT
IDDVBAT
VBAT
VDD/VDDA
IDD
VDD
(VDDA)
MSv47901V1
5.2
Absolute maximum ratings
Stresses above the absolute maximum ratings listed in Table 17, Table 18 and Table 19
may cause permanent damage to the device. These are stress ratings only and functional
operation of the device at these conditions is not implied. Exposure to maximum rating
conditions for extended periods may affect device reliability. The device mission profile
(application conditions) is compliant with the JEDEC JESD47 qualification standard.
All voltages are defined with respect to VSS.

Table 17. Voltage characteristics
Refer to Table 18 for the maximum allowed injected current values.
To sustain a voltage higher than 4 V the internal pull-up/pull-down resistors must be disabled.
When an FT_a pin is used by an analog peripheral such as ADC, the maximum VIN is 4 V.

Table 18. Current characteristics
| Symbol | Ratings | Max | Unit |
| ∑I IO(PIN) | Total output current sunk by sum of all I/Os and control pins | 80 | mA |
|  | Total output current sourced by sum of all I/Os and control pins | 80 |  |
| I (2) INJ(PIN) | Injected current on a FT_xx pin | -5 / NA(3) | mA |
|  | Injected current on a TT_a pin(4) | -5 / 0 |  |
| ∑|I | INJ(PIN) | Total injected current (sum of all I/Os and control pins)(5) | 25 | mA |
| Symbol | Ratings | Value | Unit |
| T STG | Storage temperature range | -65 to +150 | °C |
| T J | Maximum junction temperature | 150 | °C |
| f HCLK | Internal AHB clock frequency | - | 0 | 64 | MHz |
| f PCLK | Internal APB clock frequency | - | 0 | 64 |  |
| V DD/DDA | Supply voltage | - | 2.0(1) | 3.6 | V |
| V BAT | Backup operating voltage | - | 1.55 | 3.6 | V |
| V IN | I/O input voltage | All except RST, TT_xx and FT_c | -0.3 | Min(V + 3.6, 5.5)(2) DD | V |
|  |  | TT_xx | -0.3 | V + 0.3 DD |  |
|  |  | RST | -0.3 | V + 0.3 DD |  |
|  |  | FT_c | -0.3 | 5.0(2) |  |
| T A | Ambient temperature(3) | - | -40 | 85 | °C |
| T J | Junction temperature | - | -40 | 105 | °C |
Table 18. Current characteristics (continued)
All main power (VDD/VDDA, VBAT) and ground (VSS/VSSA) pins must always be connected to the external power
supplies, in the permitted range.
A positive injection is induced by VIN > VDDIO1 while a negative injection is induced by VIN < VSS. IINJ(PIN) must never be
exceeded. Refer also to Table 17: Voltage characteristics for the maximum allowed input voltage values.
Positive injection is not possible on these I/Os and does not occur for input voltages lower than the specified maximum
value.
On these I/Os, any current injection disturbs the analog performances of the device.
5.
When several inputs are submitted to a current injection, the maximum ∑|IINJ(PIN)| is the absolute sum of the negative
injected currents (instantaneous values).

Table 19. Thermal characteristics
5.3
Operating conditions
5.3.1
General operating conditions

Table 20. General operating conditions
When RESET is released functionality is guaranteed down to VPDR min.
For operation with voltage higher than VDD +0.3 V, the internal pull-up and pull-down resistors must be disabled.
| t VDD | V slew rate DD | V rising DD | - | ∞ | µs/V |
|  |  | V falling DD | 10 | ∞ |  |
| Symbol | Parameter | Conditions(1) | Min | Typ | Max | Unit |
| t (2) RSTTEMPO | POR temporization when V crosses V DD POR | V rising DD | - | 250 | 400 | μs |
| V (2) POR | Power-on reset threshold | - | 2.06 | 2.10 | 2.14 | V |
| V (2) PDR | Power-down reset threshold | - | 1.96 | 2.00 | 2.04 | V |
| V hyst_POR_PDR | Hysteresis of V and V POR PDR | Hysteresis in continuous mode | - | 20 | - | mV |
|  |  | Hysteresis in other mode | - | 30 | - |  |
| V REFINT | Internal reference voltage | -40°C < T < 105°C J | 1.182 | 1.212 | 1.232 | V |
| t (1) S_vrefint | ADC sampling time when reading the internal reference voltage | - | 4(2) | - | - | µs |
| t start_vrefint | Start time of reference voltage buffer when ADC is enable | - | - | 8 | 12(2) | µs |
The TA(max) applies to PD(max). At PD < PD(max) the ambient temperature is allowed to go higher than TA(max) provided
that the junction temperature TJ does not exceed TJ(max). Refer to Section 6.5: Thermal characteristics.
5.3.2
Operating conditions at power-up / power-down
The parameters given in Table 21 are derived from tests performed under the ambient
temperature condition summarized in Table 20.
Table 21. Operating conditions at power-up / power-down
5.3.3
Embedded reset and power control block characteristics
The parameters given in Table 22 are derived from tests performed under the ambient
temperature conditions summarized in Table 20.
Table 22. Embedded reset and power control block characteristics
Continuous mode means Run/Sleep modes, or temperature sensor enable in Low-power run/Low-power sleep modes.
5.3.4
Embedded voltage reference
The parameters given in Table 23 are derived from tests performed under the ambient
temperature and supply voltage conditions summarized in Table 20: General operating
conditions.
Table 23. Embedded internal voltage reference
| I DD(VREFINTBUF) | V buffer consumption from REFINT V when converted by ADC DD | - | - | 12.5 | 20(2) | µA |
| ∆V REFINT | Internal reference voltage spread over the temperature range | V = 3 V DD | - | 5 | 7.5(2) | mV |
| T Coeff_vrefint | Temperature coefficient | - | - | 30 | 50(2) | ppm/°C |
| A Coeff | Long term stability | 1000 hours, T = 25 °C | - | 300 | 1000(2) | ppm |
| V DDCoeff | Voltage coefficient | 3.0 V < V < 3.6 V DD | - | 250 | 1200(2) | ppm/V |
| V REFINT_DIV1 | 1/4 reference voltage | - | 24 | 25 | 26 | % V REFINT |
| V REFINT_DIV2 | 1/2 reference voltage |  | 49 | 50 | 51 |  |
| V REFINT_DIV3 | 3/4 reference voltage |  | 74 | 75 | 76 |  |
Table 23. Embedded internal voltage reference (continued)
The shortest sampling time can be determined in the application by multiple iterations.
Figure 10. VREFINT vs. temperature
V
1.235
1.23
1.225
1.22
1.215
1.21
1.205
1.2
1.195
1.19
1.185
°C
-40
-20
0
20
40
60
80
100
120
Mean
Min
Max
MSv40169V2
5.3.5
Supply current characteristics
The current consumption is a function of several parameters and factors such as the
operating voltage, ambient temperature, I/O pin loading, device software configuration,
operating frequencies, I/O pin switching rate, program location in memory and executed
binary code.
The current consumption is measured as described in Figure 9: Current consumption
measurement scheme.
| Symbol | Parameter | Conditions |  |  | Typ |  | Max(1) |  | Unit |
|---|---|---|---|---|---|---|---|---|---|
|  |  | General | f HCLK | Fetch from(2) | 25°C | 85°C | 25°C | 85°C |  |
| I DD(Run) | Supply current in Run mode | Range 1; PLL enabled; f = f bypass HCLK HSI (≤16 MHz), f = f HCLK PLLRCLK (>16 MHz); (3) | 64 MHz | Flash memory | 6.9 | 7.0 | 8.0 | 8.4 | mA |
|  |  |  | 56 MHz |  | 6.1 | 6.3 | 7.1 | 7.6 |  |
|  |  |  | 48 MHz |  | 5.5 | 5.6 | 6.2 | 6.8 |  |
|  |  |  | 32 MHz |  | 3.9 | 4.0 | 4.8 | 5.2 |  |
|  |  |  | 24 MHz |  | 3.1 | 3.2 | 3.7 | 4.3 |  |
|  |  |  | 16 MHz |  | 2.0 | 2.1 | 2.5 | 3.0 |  |
|  |  |  | 64 MHz | SRAM | 6.6 | 6.8 | 7.6 | 7.9 |  |
|  |  |  | 56 MHz |  | 5.8 | 6.1 | 6.7 | 7.0 |  |
|  |  |  | 48 MHz |  | 5.2 | 5.3 | 6.0 | 6.2 |  |
|  |  |  | 32 MHz |  | 3.6 | 3.7 | 4.2 | 4.6 |  |
|  |  |  | 24 MHz |  | 2.9 | 3.0 | 3.4 | 3.7 |  |
|  |  |  | 16 MHz |  | 1.9 | 1.9 | 2.3 | 2.5 |  |
|  |  | Range 2; PLL enabled; f = f bypass HCLK HSI (≤16 MHz), f = f HCLK PLLRCLK (>16 MHz); (3) | 16 MHz | Flash memory | 1.5 | 1.7 | 2.0 | 2.4 |  |
|  |  |  | 8 MHz |  | 0.9 | 1.0 | 1.4 | 1.6 |  |
|  |  |  | 2 MHz |  | 0.3 | 0.3 | 0.6 | 1.0 |  |
|  |  |  | 16 MHz | SRAM | 1.5 | 1.5 | 1.9 | 2.2 |  |
|  |  |  | 8 MHz |  | 0.8 | 0.9 | 1.3 | 1.4 |  |
|  |  |  | 4 MHz |  | 0.4 | 0.6 | 0.8 | 1.1 |  |
|  |  |  | 2 MHz |  | 0.3 | 0.3 | 0.6 | 1.0 |  |
Typical and maximum current consumption
The MCU is placed under the following conditions:
All I/O pins are in analog input mode
All peripherals are disabled except when explicitly mentioned
The flash memory access time is adjusted with the minimum wait states number,
depending on the fHCLK frequency (refer to the table “Number of wait states according
to CPU clock (HCLK) frequency” available in the RM0454 reference manual).
When the peripherals are enabled fPCLK = fHCLK
For flash memory and shared peripherals fPCLK = fHCLK = fHCLKS
Unless otherwise stated, values given in Table 24 through Table 30 are derived from tests
performed under ambient temperature and supply voltage conditions summarized in
Table 20: General operating conditions.

Table 24. Current consumption in Run and Low-power run modes
 at different die temperatures
| Symbol | Parameter | Conditions |  |  | Typ |  | Max(1) |  | Unit |
|---|---|---|---|---|---|---|---|---|---|
|  |  | General | f HCLK | Fetch from(2) | 25°C | 85°C | 25°C | 85°C |  |
| I DD(LPRun) | Supply current in Low-power run mode | PLL disabled; f = f bypass HCLK HSE (> 32 kHz), f = f bypass HCLK LSE (= 32 kHz); (3) | 2 MHz | Flash memory | 242 | 281 | 636 | 954 | µA |
|  |  |  | 1 MHz |  | 116 | 171 | 606 | 924 |  |
|  |  |  | 500 kHz |  | 74 | 116 | 558 | 840 |  |
|  |  |  | 125 kHz |  | 29 | 73 | 540 | 624 |  |
|  |  |  | 32 kHz |  | 19 | 62 | 450 | 570 |  |
|  |  |  | 2 MHz | SRAM | 219 | 254 | 582 | 840 |  |
|  |  |  | 1 MHz |  | 105 | 154 | 516 | 792 |  |
|  |  |  | 500 kHz |  | 67 | 105 | 438 | 750 |  |
|  |  |  | 125 kHz |  | 26 | 65 | 402 | 528 |  |
|  |  |  | 32 kHz |  | 17 | 61 | 390 | 426 |  |
| Symbol | Parameter | Conditions |  |  | Typ |  | Max(1) |  | Unit |
|---|---|---|---|---|---|---|---|---|---|
|  |  | General | Voltage scaling | f HCLK | 25°C | 85°C | 25°C | 85°C |  |
| I DD(Sleep) | Supply current in Sleep mode | Flash memory enabled; f = f bypass HCLK HSE (≤16 MHz; PLL disabled), f = f HCLK PLLRCLK (>16 MHz; PLL enabled); All peripherals disabled | Range 1 | 64 MHz | 2.0 | 2.1 | 2.2 | 2.5 | mA |
|  |  |  |  | 56 MHz | 1.8 | 1.9 | 2.0 | 2.3 |  |
|  |  |  |  | 48 MHz | 1.5 | 1.7 | 1.9 | 2.0 |  |
|  |  |  |  | 32 MHz | 1.1 | 1.2 | 1.4 | 1.6 |  |
|  |  |  |  | 24 MHz | 0.9 | 1.0 | 1.2 | 1.3 |  |
|  |  |  |  | 16 MHz | 0.6 | 0.7 | 0.7 | 0.8 |  |
|  |  |  | Range 2 | 16 MHz | 0.4 | 0.6 | 0.6 | 0.7 |  |
|  |  |  |  | 8 MHz | 0.3 | 0.3 | 0.4 | 0.6 |  |
|  |  |  |  | 2 MHz | 0.1 | 0.2 | 0.2 | 0.5 |  |
| I DD(LPSleep) | Supply current in Low-power sleep mode | Flash memory disabled; PLL disabled; f = f bypass (> 32 kHz), HCLK HSE f = f bypass (= 32 kHz); HCLK LSE All peripherals disabled |  | 2 MHz | 65 | 108 | 180 | 432 | µA |
|  |  |  |  | 1 MHz | 36 | 83 | 156 | 396 |  |
|  |  |  |  | 500 kHz | 27 | 70 | 150 | 300 |  |
|  |  |  |  | 125 kHz | 17 | 61 | 132 | 282 |  |
|  |  |  |  | 32 kHz | 15 | 58 | 132 | 270 |  |
Table 24. Current consumption in Run and Low-power run modes
 at different die temperatures (continued)
Prefetch and cache enabled when fetching from flash memory. Code compiled with high optimization for space in SRAM.
VDD = 3.0 V for values in Typ columns and 3.6 V for values in Max columns, all peripherals disabled.

Table 25. Current consumption in Sleep and Low-power sleep modes
| Symbol | Parameter | Conditions | Typ |  | Max(1) |  | Unit |
|---|---|---|---|---|---|---|---|
|  |  | V DD | 25°C | 85°C | 25°C | 85°C |  |
| I DD(Stop 0) | Supply current in Stop 0 mode | 2.4 V | 110 | 160 | 150 | 264 | µA |
|  |  | 3 V | 110 | 160 | 150 | 288 |  |
|  |  | 3.6 V | 116 | 165 | 156 | 300 |  |
| Symbol | Parameter | Conditions |  |  | Typ |  | Max(1) |  | Unit |
|---|---|---|---|---|---|---|---|---|---|
|  |  |  | RTC | V DD | 25°C | 85°C | 25°C | 85°C |  |
| I DD(Stop 1) | Supply current in Stop 1 mode | Flash memory not powered | Disabled | 2.4 V | 3.6 | 35 | 12 | 144 | µA |
|  |  |  |  | 3 V | 3.7 | 36 | 18 | 162 |  |
|  |  |  |  | 3.6 V | 4.2 | 36 | 22 | 168 |  |
|  |  |  | Enabled (clocked by LSE bypass) | 2.4 V | 4.1 | 35 | 13 | 144 |  |
|  |  |  |  | 3 V | 4.4 | 36 | 19 | 168 |  |
|  |  |  |  | 3.6 V | 4.8 | 37 | 24 | 174 |  |
| Symbol | Parameter | Conditions |  | Typ |  | Max(1) |  | Unit |
|---|---|---|---|---|---|---|---|---|
|  |  | General | V DD | 25°C | 85°C | 25°C | 85°C |  |
| I DD(Standby) | Supply current in Standby mode | RTC disabled | 2.4 V | 1.0 | 2.2 | 2.7 | 14 | µA |
|  |  |  | 3.0 V | 1.2 | 2.6 | 3.5 | 17 |  |
|  |  |  | 3.6 V | 1.4 | 3.2 | 4.1 | 19 |  |
|  |  | RTC enabled, clocked by LSI | 2.4 V | 1.5 | 2.8 | 3.5 | 17 |  |
|  |  |  | 3.0 V | 1.8 | 3.3 | 4.6 | 21 |  |
|  |  |  | 3.6 V | 2.2 | 4.1 | 6.4 | 25 |  |

Table 26. Current consumption in Stop 0 mode

Table 27. Current consumption in Stop 1 mode

Table 28. Current consumption in Standby mode
| Symbol | Parameter | Conditions |  | Typ |  | Unit |
|  |  | RTC | V BAT | 25°C | 85°C |  |
| I DD_VBAT | Supply current in VBAT mode | Enabled, clocked by LSE bypass at 32.768 kHz | 2.4 V | 286 | 391 | nA |
|  |  |  | 3.0 V | 402 | 523 |  |
|  |  |  | 3.6 V | 556 | 721 |  |
|  |  | Enabled, clocked by LSE crystal at 32.768 kHz | 2.4 V | 407 | 528 |  |
|  |  |  | 3.0 V | 517 | 660 |  |
|  |  |  | 3.6 V | 660 | 897 |  |

Table 29. Current consumption in VBAT mode
I/O system current consumption
The current consumption of the I/O system has two components: static and dynamic.
I/O static current consumption
All the I/Os used with internal or external pull-up or pull-down resistor generate current
consumption when the pin is externally or internally tied low or high, respectively. The value
of this current consumption can be simply computed by using the pull-up/pull-down resistor
values. For internal pull-up/pull-down resistors, the indicative values are given in Table 47:
I/O static characteristics. Any other external load must also be considered to estimate the
current consumption.
Additional I/O current consumption is due to I/Os configured as inputs if an intermediate
voltage level is externally applied. This current consumption is caused by the input Schmitt
trigger circuits used to discriminate the input value. Unless this specific configuration is
required by the application, this supply current consumption can be avoided by configuring
these I/Os in analog mode. This is notably the case of ADC input pins which should be
configured as analog inputs.
Caution:
Any floating input pin can also settle to an intermediate voltage level or switch inadvertently,
as a result of external electromagnetic noise. To avoid current consumption related to
floating pins, they must either be configured in analog mode, or forced internally to a definite
digital value. This can be done either by using pull-up/down resistors or by configuring the
pins in output mode.
I/O dynamic current consumption
In addition to the internal peripheral current consumption measured previously (see
Table 30: Current consumption of peripherals), the I/Os used by an application also
contribute to the current consumption. When an I/O pin switches, it uses the current from
the I/O supply voltage to supply the I/O pin circuitry and to charge/discharge the capacitive
load (internal and external) connected to the pin:
ISW
VDDIO1
fSW
C
×
×
=
| Peripheral | Bus | Consumption in µA/MHz |  |  |
|  |  | Range 1 | Range 2 | Low-power run and sleep |
| IOPORT Bus | IOPORT | 1.0 | 0.7 | 0.5 |
| GPIOA | IOPORT | 3.4 | 2.8 | 3.0 |
| GPIOB | IOPORT | 3.1 | 2.6 | 2.5 |
| GPIOC | IOPORT | 2.9 | 2.5 | 3.0 |
| GPIOD | IOPORT | 1.8 | 1.5 | 1.5 |
| GPIOF | IOPORT | 0.7 | 0.6 | 1.0 |
| Bus matrix | AHB | 3.2 | 2.2 | 2.8 |
| All AHB Peripherals | AHB | 15.0 | 12.5 | 14.0 |
| DMA1/DMAMUX | AHB | 4.7 | 3.8 | 4.5 |
| CRC | AHB | 0.5 | 0.4 | 0.5 |
| FLASH | AHB | 4.1 | 3.5 | 4.0 |
| All APB peripherals | APB | 46.5 | 47.5 | 48.0 |
| AHB to APB bridge(1) | APB | 0.2 | 0.2 | 0.1 |
| PWR | APB | 0.4 | 0.3 | 0.5 |
| SYSCFG | APB | 0.4 | 0.4 | 0.3 |
| WWDG | APB | 0.4 | 0.3 | 0.5 |
where
ISW is the current sunk by a switching I/O to charge/discharge the capacitive load
VDDIO1 is the I/O supply voltage
fSW is the I/O switching frequency
C is the total capacitance seen by the I/O pin: C = CINT+ CEXT + CS
CS is the PCB board capacitance including the pad pin.
The test pin is configured in push-pull output mode and is toggled by software at a fixed
frequency.
On-chip peripheral current consumption
The current consumption of the on-chip peripherals is given in the following table. The MCU
is placed under the following conditions:
All I/O pins are in Analog mode
The given value is calculated by measuring the difference of the current consumptions:
–
when the peripheral is clocked on
–
when the peripheral is clocked off
Ambient operating temperature and supply voltage conditions summarized in Table 17:
Voltage characteristics
The power consumption of the digital part of the on-chip peripherals is given in the
following table. The power consumption of the analog part of the peripherals (where
applicable) is indicated in each related section of the datasheet.

Table 30. Current consumption of peripherals
| Peripheral | Bus | Consumption in µA/MHz |  |  |
|  |  | Range 1 | Range 2 | Low-power run and sleep |
| TIM1 | APB | 7.3 | 6.1 | 6.5 |
| TIM3 | APB | 3.6 | 3.0 | 2.5 |
| TIM6 | APB | 0.7 | 0.6 | 0.5 |
| TIM7 | APB | 0.7 | 0.7 | 1.0 |
| TIM14 | APB | 1.5 | 1.2 | 1.5 |
| TIM15 | APB | 4.0 | 3.3 | 3.0 |
| TIM16 | APB | 2.3 | 2.0 | 2.0 |
| TIM17 | APB | 0.7 | 0.7 | 0.5 |
| I2C1 | APB | 3.8 | 3.1 | 3.5 |
| I2C2 | APB | 0.7 | 0.6 | 1.0 |
| SPI2 | APB | 1.5 | 1.2 | 1.0 |
| USART1 | APB | 7.2 | 6.0 | 6.5 |
| USART2 | APB | 7.2 | 6.0 | 6.0 |
| USART3 | APB | 2.0 | 1.7 | 2.0 |
| USART4 | APB | 2.0 | 1.7 | 2.0 |
| ADC | APB | 2.0 | 1.7 | 2.0 |
| Symbol | Parameter | Conditions | Typ | Max | Unit |
| t WUSLEEP | Wakeup time from Sleep to Run mode | - | 11 | 11 | CPU cycles |
| t WULPSLEEP | Wakeup time from Low-power sleep mode | Transiting to Low-power-run-mode execution in flash memory not powered in Low-power sleep mode; HCLK = HSI16 / 8 = 2 MHz | 11 | 14 | CPU cycles |
Table 30. Current consumption of peripherals (continued)
The AHB to APB Bridge is automatically active when at least one peripheral is ON on the APB.
5.3.6
Wakeup time from low-power modes and voltage scaling
transition times
The wakeup times given in Table 31 are the latency between the event and the execution of
the first user instruction.

Table 31. Low-power mode wakeup times(1)
| Symbol | Parameter | Conditions | Typ | Max | Unit |
| t WUSTOP0 | Wakeup time from Stop 0 | Transiting to Run-mode execution in flash memory not powered in Stop 0 mode; HCLK = HSI16 = 16 MHz; Regulator in Range 1 or Range 2 | 5.6 | 6 | µs |
|  |  | Transiting to Run-mode execution in SRAM or in flash memory powered in Stop 0 mode; HCLK = HSI16 = 16 MHz; Regulator in Range 1 or Range 2 | 2 | 2.4 |  |
| t WUSTOP1 | Wakeup time from Stop 1 | Transiting to Run-mode execution in flash memory not powered in Stop 1 mode; HCLK = HSI16 = 16 MHz; Regulator in Range 1 or Range 2 | 9.0 | 11.2 | µs |
|  |  | Transiting to Run-mode execution in SRAM or in flash memory powered in Stop 1 mode; HCLK = HSI16 = 16 MHz; Regulator in Range 1 or Range 2 | 5 | 7.5 |  |
|  |  | Transiting to Low-power-run-mode execution in flash memory not powered in Stop 1 mode; HCLK = HSI16/8 = 2 MHz; Regulator in low-power mode (LPR = 1 in PWR_CR1) | 22 | 25.3 |  |
|  |  | Transiting to Low-power-run-mode execution in SRAM or in flash memory powered in Stop 1 mode; HCLK = HSI16 / 8 = 2 MHz; Regulator in low-power mode (LPR = 1 in PWR_CR1) | 18 | 23.5 |  |
| t WUSTBY | Wakeup time from Standby mode | Transiting to Run mode; HCLK = HSI16 = 16 MHz; Regulator in Range 1 | 14.5 | 30 | µs |
| t WULPRUN | Wakeup time from Low-power run mode(2) | Transiting to Run mode; HSISYS = HSI16/8 = 2 MHz | 5 | 7 | µs |
| Symbol | Parameter | Conditions | Typ | Max | Unit |
| t VOST | Transition times between regulator Range 1 and Range 2(2) | HSISYS = HSI16 | 20 | 40 | µs |
Table 31. Low-power mode wakeup times(1) (continued)
Time until REGLPF flag is cleared in PWR_SR2.

Table 32. Regulator mode transition times(1)
Time until VOSF flag is cleared in PWR_SR2.
| f HSE_ext | User external clock source frequency | Voltage scaling Range 1 | - | 8 | 48 | MHz |
|  |  | Voltage scaling Range 2 | - | 8 | 26 |  |
| V HSEH | OSC_IN input pin high level voltage | - | 0.7 V DDIO1 | - | V DDIO1 | V |
| V HSEL | OSC_IN input pin low level voltage | - | V SS | - | 0.3 V DDIO1 | V |
| t w(HSEH) t w(HSEL) | OSC_IN high or low time | Voltage scaling Range 1 | 7 | - | - | ns |
|  |  | Voltage scaling Range 2 | 18 | - | - |  |
| f LSE_ext | User external clock source frequency | - | - | 32.768 | 1000 | kHz |
| V LSEH | OSC32_IN input pin high level voltage | - | 0.7 V DDIO1 | - | V DDIO1 | V |
5.3.7
External clock source characteristics
High-speed external user clock generated from an external source
In bypass mode the HSE oscillator is switched off and the input pin is a standard GPIO.
The external clock signal has to respect the I/O characteristics in Section 5.3.14. See
Figure 11 for recommended clock input waveform.

Table 33. High-speed external user clock characteristics(1)
Figure 11. High-speed external clock source AC timing diagram
tw(HSEH)
VHSEH
VHSEL
t
tr(HSE)
tf(HSE)
tw(HSEL)
THSE
MS19214V2
Low-speed external user clock generated from an external source
In bypass mode the LSE oscillator is switched off and the input pin is a standard GPIO.
The external clock signal has to respect the I/O characteristics in Section 5.3.14. See
Figure 12 for recommended clock input waveform.

Table 34. Low-speed external user clock characteristics(1)
| V LSEL | OSC32_IN input pin low level voltage | - | V SS | - | 0.3 V DDIO1 | V |
| t w(LSEH) t w(LSEL) | OSC32_IN high or low time | - | 250 | - | - | ns |
| Symbol | Parameter | Conditions(2) | Min | Typ | Max | Unit |
| f OSC_IN | Oscillator frequency | - | 4 | 8 | 48 | MHz |
| R F | Feedback resistor | - | - | 200 | - | kΩ |
Table 34. Low-speed external user clock characteristics(1) (continued)
Figure 12. Low-speed external clock source AC timing diagram
tw(LSEH)
VLSEH
VLSEL
t
tr(LSE)
tf(LSE)
tw(LSEL)
TLSE
MS19215V2
High-speed external clock generated from a crystal/ceramic resonator
The high-speed external (HSE) clock can be supplied with a 4 to 48 MHz crystal/ceramic
resonator oscillator. All the information given in this paragraph are based on design
simulation results obtained with typical external components specified in Table 35. In the
application, the resonator and the load capacitors have to be placed as close as possible to
the oscillator pins in order to minimize output distortion and startup stabilization time. Refer
to the crystal resonator manufacturer for more details on the resonator characteristics
(frequency, package, accuracy).

Table 35. HSE oscillator characteristics(1)
| Symbol | Parameter | Conditions(2) | Min | Typ | Max | Unit |
| I DD(HSE) | HSE current consumption | During startup(3) | - | - | 5.5 | mA |
|  |  | V = 3 V, DD Rm = 30 Ω, CL = 10 pF@8 MHz | - | 0.44 | - |  |
|  |  | V = 3 V, DD Rm = 45 Ω, CL = 10 pF@8 MHz | - | 0.45 | - |  |
|  |  | V = 3 V, DD Rm = 30 Ω, CL = 5 pF@48 MHz | - | 0.68 | - |  |
|  |  | V = 3 V, DD Rm = 30 Ω, CL = 10 pF@48 MHz | - | 0.94 | - |  |
|  |  | V = 3 V, DD Rm = 30 Ω, CL = 20 pF@48 MHz | - | 1.77 | - |  |
| G m | Maximum critical crystal transconductance | Startup | - | - | 1.5 | mA/V |
| t (4) SU(HSE) | Startup time | V is stabilized DD | - | 2 | - | ms |
Table 35. HSE oscillator characteristics(1) (continued)
Resonator characteristics given by the crystal/ceramic resonator manufacturer.
This consumption level occurs during the first 2/3 of the tSU(HSE) startup time
tSU(HSE) is the startup time measured from the moment it is enabled (by software) to a stabilized 8 MHz oscillation is
reached. This value is measured for a standard crystal resonator and it can vary significantly with the crystal manufacturer
For CL1 and CL2, it is recommended to use high-quality external ceramic capacitors in the
5 pF to 20 pF range (typ.), designed for high-frequency applications, and selected to match
the requirements of the crystal or resonator (see Figure 13). CL1 and CL2 are usually the
same size. The crystal manufacturer typically specifies a load capacitance which is the
series combination of CL1 and CL2. PCB and MCU pin capacitance must be included (10 pF
can be used as a rough estimate of the combined pin and board capacitance) when sizing
CL1 and CL2.
For information on selecting the crystal, refer to the application note AN2867 “Oscillator
design guide for ST microcontrollers” available from the ST website www.st.com.
| Symbol | Parameter | Conditions(2) | Min | Typ | Max | Unit |
| I DD(LSE) | LSE current consumption | LSEDRV[1:0] = 00 Low drive capability | - | 250 | - | nA |
|  |  | LSEDRV[1:0] = 01 Medium low drive capability | - | 315 | - |  |
|  |  | LSEDRV[1:0] = 10 Medium high drive capability | - | 500 | - |  |
|  |  | LSEDRV[1:0] = 11 High drive capability | - | 630 | - |  |
| Gm critmax | Maximum critical crystal gm | LSEDRV[1:0] = 00 Low drive capability | - | - | 0.5 | µA/V |
|  |  | LSEDRV[1:0] = 01 Medium low drive capability | - | - | 0.75 |  |
|  |  | LSEDRV[1:0] = 10 Medium high drive capability | - | - | 1.7 |  |
|  |  | LSEDRV[1:0] = 11 High drive capability | - | - | 2.7 |  |
| t (3) SU(LSE) | Startup time | V is stabilized DD | - | 2 | - | s |
Figure 13. Typical application with an 8 MHz crystal
Resonator with integrated
capacitors
CL1
OSC_IN
fHSE
Bias
controlled
RF
8 MHz
resonator
gain
OSC_OUT
(1)
REXT
CL2
MS19876V1
REXT value depends on the crystal characteristics.
Low-speed external clock generated from a crystal resonator
The low-speed external (LSE) clock can be supplied with a 32.768 kHz crystal resonator
oscillator. All the information given in this paragraph are based on design simulation results
obtained with typical external components specified in Table 36. In the application, the
resonator and the load capacitors have to be placed as close as possible to the oscillator
pins in order to minimize output distortion and startup stabilization time. Refer to the crystal
resonator manufacturer for more details on the resonator characteristics (frequency,
package, accuracy).

Table 36. LSE oscillator characteristics (fLSE = 32.768 kHz)(1)
Refer to the note and caution paragraphs below the table, and to the application note AN2867 “Oscillator design guide for
ST microcontrollers”.
| f HSI16 | HSI16 Frequency | V =3.0 V, T =30 °C DD A | 15.88 | - | 16.08 | MHz |
| ∆ Temp(HSI16) | HSI16 oscillator frequency drift over temperature | T = 0 to 85 °C A | -1 | - | 1 | % |
|  |  | T = -40 to 85 °C A | -2 | - | 1.5 | % |
| ∆ VDD(HSI16) | HSI16 oscillator frequency drift over V DD | V =V (min) to 3.6 V DD DD | -0.1 | - | 0.05 | % |
| TRIM | HSI16 frequency user trimming step | From code 127 to 128 | -8 | -6 | -4 | % |
|  |  | From code 63 to 64 From code 191 to 192 | -5.8 | -3.8 | -1.8 |  |
|  |  | For all other code increments | 0.2 | 0.3 | 0.4 |  |
| D (2) HSI16 | Duty Cycle | - | 45 | - | 55 | % |
| t (2) su(HSI16) | HSI16 oscillator start-up time | - | - | 0.8 | 1.2 | μs |
 tSU(LSE) is the startup time measured from the moment it is enabled (by software) to a stabilized 32.768 kHz oscillation is
reached. This value is measured for a standard crystal and it can vary significantly with the crystal manufacturer
For information on selecting the crystal, refer to the application note AN2867 “Oscillator
design guide for ST microcontrollers” available from the ST website www.st.com.
Figure 14. Typical application with a 32.768 kHz crystal
Resonator with integrated
capacitors
CL1
OSC32_IN
fLSE
Drive
programmable
32.768 kHz
resonator
amplifier
OSC32_OUT
CL2
MS30253V2
An external resistor is not required between OSC32_IN and OSC32_OUT and it is forbidden
to add one.
5.3.8
Internal clock source characteristics
The parameters given in Table 37 are derived from tests performed under ambient
temperature and supply voltage conditions summarized in Table 20: General operating
conditions. The provided curves are characterization results, not tested in production.
High-speed internal (HSI16) RC oscillator

Table 37. HSI16 oscillator characteristics(1)
| t (2) stab(HSI16) | HSI16 oscillator stabilization time | - | - | 3 | 5 | μs |
| I (2) DD(HSI16) | HSI16 oscillator power consumption | - | - | 155 | 190 | μA |
| f LSI | LSI frequency | V = 3.0 V, T = 30 °C DD A | 31.04 | - | 32.96 | kHz |
|  |  | V = V (min) to 3.6 V, T = -40 to DD DD A 85 °C | 29.5 | - | 34 |  |
| t (2) SU(LSI) | LSI oscillator start-up time | - | - | 80 | 130 | μs |
| t (2) STAB(LSI) | LSI oscillator stabilization time | 5% of final frequency | - | 125 | 180 | μs |
| I (2) DD(LSI) | LSI oscillator power consumption | - | - | 110 | 180 | nA |
| f PLL_IN | PLL input clock frequency(2) | - | 2.66 | - | 16 | MHz |
| D PLL_IN | PLL input clock duty cycle | - | 45 | - | 55 | % |
| f PLL_P_OUT | PLL multiplier output clock P | Voltage scaling Range 1 | 3.09 | - | 122 | MHz |
|  |  | Voltage scaling Range 2 | 3.09 | - | 40 |  |
| f PLL_R_OUT | PLL multiplier output clock R | Voltage scaling Range 1 | 12 | - | 64 | MHz |
|  |  | Voltage scaling Range 2 | 12 | - | 16 |  |
| f VCO_OUT | PLL VCO output | Voltage scaling Range 1 | 96 | - | 344 | MHz |
|  |  | Voltage scaling Range 2 | 96 | - | 128 |  |
| t LOCK | PLL lock time | - | - | 15 | 40 | μs |
| Jitter | RMS cycle-to-cycle jitter | System clock 56 MHz | - | 50 | - | ±ps |
|  | RMS period jitter |  | - | 40 | - |  |
Table 37. HSI16 oscillator characteristics(1) (continued)
Low-speed internal (LSI) RC oscillator

Table 38. LSI oscillator characteristics(1)
5.3.9
PLL characteristics
The parameters given in Table 39 are derived from tests performed under temperature and
VDD supply voltage conditions summarized in Table 20: General operating conditions.

Table 39. PLL characteristics(1)
| I DD(PLL) | PLL power consumption on V (1) DD | VCO freq = 96 MHz | - | 200 | 260 | μA |
|  |  | VCO freq = 192 MHz | - | 300 | 380 |  |
|  |  | VCO freq = 344 MHz | - | 520 | 650 |  |
| Symbol | Parameter | Conditions | Typ | Max | Unit |
| t prog | 64-bit programming time | - | 85 | 125 | µs |
| t prog_row | Row (32 double word) programming time | Normal programming | 2.7 | 4.6 | ms |
|  |  | Fast programming | 1.7 | 2.8 |  |
| t prog_page | Page (2 Kbyte) programming time | Normal programming | 21.8 | 36.6 | ms |
|  |  | Fast programming | 13.7 | 22.4 |  |
| t ERASE | Page (2 Kbyte) erase time | - | 22.0 | 40.0 | ms |
| t prog_bank | Bank (128 Kbyte(2)) programming time | Normal programming | 1.4 | 2.4 | s |
|  |  | Fast programming | 0.9 | 1.4 |  |
| t ME | Mass erase time | - | 22.1 | 40.1 | ms |
| I DD(FlashA) | Average consumption from V DD | Programming | 3 | - | mA |
|  |  | Page erase | 3 | - |  |
|  |  | Mass erase | 3 | - |  |
| I DD(FlashP) | Maximum current (peak) | Programming, 2 µs peak duration | 7 | - | mA |
|  |  | Erase, 41 µs peak duration | 7 | - |  |
| Symbol | Parameter | Conditions | Min(1) | Unit |
| N END | Endurance | T = -40 to +85 °C A | 1 | kcycles |
| t RET | Data retention | 1 kcycle(2) at T = 85 °C A | 15 | Years |
Table 39. PLL characteristics(1) (continued)
Make sure to use the appropriate division factor M to obtain the specified PLL input clock values.
5.3.10
Flash memory characteristics

Table 40. Flash memory characteristics(1)
Values provided also apply to devices with less flash memory than one 128 Kbyte bank

Table 41. Flash memory endurance and data retention
Guaranteed by characterization results.
Cycling performed over the whole temperature range.
| Symbol | Parameter | Conditions | Level/ Class |
| V FESD | Voltage limits to be applied on any I/O pin to induce a functional disturbance | V = 3.3 V, T = +25 °C, DD A f = 64 MHz, LQFP64, HCLK conforming to IEC 61000-4-2 | 2B |
| V EFTB | Fast transient voltage burst limits to be applied through 100 pF on V and V pins to induce a DD SS functional disturbance | V = 3.3 V, T = +25 °C, DD A f = 64 MHz, LQFP64, HCLK conforming to IEC 61000-4-4 | 5A |
5.3.11
EMC characteristics
Susceptibility tests are performed on a sample basis during device characterization.
Functional EMS (electromagnetic susceptibility)
While a simple application is executed on the device (toggling 2 LEDs through I/O ports).
the device is stressed by two electromagnetic events until a failure occurs. The failure is
indicated by the LEDs:
Electrostatic discharge (ESD) (positive and negative) is applied to all device pins until
a functional disturbance occurs. This test is compliant with the IEC 61000-4-2 standard.
FTB: A Burst of Fast Transient voltage (positive and negative) is applied to VDD and
VSS through a 100 pF capacitor, until a functional disturbance occurs. This test is
compliant with the IEC 61000-4-4 standard.
A device reset allows normal operations to be resumed.
The test results are given in Table 42. They are based on the EMS levels and classes
defined in application note AN1709.

Table 42. EMS characteristics
Designing hardened software to avoid noise problems
EMC characterization and optimization are performed at component level with a typical
application environment and simplified MCU software. It should be noted that good EMC
performance is highly dependent on the user application and the software in particular.
Therefore it is recommended that the user applies EMC software optimization and
prequalification tests in relation with the EMC level requested for his application.
Software recommendations
The software flowchart must include the management of runaway conditions such as:
corrupted program counter
unexpected reset
critical data corruption (for example control registers)
| Symbol | Parameter | Conditions | Monitored frequency band | Value | Unit |
| S EMI | Peak(1) | f = 8 MHz HSE f = 64 MHz HCLK V = 3.6 V, T = 25 °C, DD A LQFP64 package compliant with IEC 61967-2 | 0.1 MHz to 30 MHz | 7 | dBµV |
|  |  |  | 30 MHz to 130 MHz | -1 |  |
|  |  |  | 130 MHz to 1 GHz | 8 |  |
|  |  |  | 1 GHz to 2 GHz | 7 |  |
|  | Level(2) |  | 0.1 MHz to 2 GHz | 2.5 | - |
| Symbol | Ratings | Conditions | Class | Maximum value(1) | Unit |
| V ESD(HBM) | Electrostatic discharge voltage (human body model) | T = +25 °C, conforming to A ANSI/ESDA/JEDEC JS-001 | 2 | 2000 | V |
| V ESD(CDM) | Electrostatic discharge voltage (charge device model) | T = +25 °C, conforming to A ANSI/ESDA/JEDEC JS-002 | C2a | 500 | V |
Prequalification trials
Most of the common failures (unexpected reset and program counter corruption) can be
reproduced by manually forcing a low state on the NRST pin or the Oscillator pins for 1
second.
To complete these trials, ESD stress can be applied directly on the device, over the range of
specification values. When unexpected behavior is detected, the software can be hardened
to prevent unrecoverable errors occurring (see application note AN1015).
Electromagnetic Interference (EMI)
The electromagnetic field emitted by the device are monitored while a simple application is
executed (toggling 2 LEDs through the I/O ports). This emission test is compliant with
IEC 61967-2 standard which specifies the test board and the pin loading.

Table 43. EMI characteristics
Refer to AN1709 “EMI radiated test” section.
Refer to AN1709 “EMI level classification” section
5.3.12
Electrical sensitivity characteristics
Based on three different tests (ESD, LU) using specific measurement methods, the device is
stressed in order to determine its performance in terms of electrical sensitivity.
Electrostatic discharge (ESD)
Electrostatic discharges (a positive then a negative pulse separated by 1 second) are
applied to the pins of each sample according to each pin combination. The sample size
depends on the number of supply pins in the device (3 parts × (n+1) supply pins). This test
conforms to the ANSI/JEDEC standard.

Table 44. ESD absolute maximum ratings
| Symbol | Parameter | Conditions | Class |
| LU | Static latch-up class | T = +85 °C conforming to JESD78 A | II Level A |
| Symbol | Description |  | Functional susceptibility |  | Unit |
|  |  |  | Negative injection | Positive injection |  |
| I INJ | Injected current on pin | All except PA4, PA5, PA6, PB0, PB3, and PC0 | -5 | N/A | mA |
|  |  | PA4, PA5 | -5 | 0 | mA |
|  |  | PA6, PB0, PB3, and PC0 | 0 | N/A | mA |
Static latch-up
Two complementary static tests are required on six parts to assess the latch-up
performance:
A supply overvoltage is applied to each power supply pin.
A current is injected to each input, output and configurable I/O pin.
These tests are compliant with EIA/JESD 78A IC latch-up standard.

Table 45. Electrical sensitivity
5.3.13
I/O current injection characteristics
As a general rule, current injection to the I/O pins, due to external voltage below VSS or
above VDDIO1 (for standard, 3.3 V-capable I/O pins) should be avoided during normal
product operation. However, in order to give an indication of the robustness of the
microcontroller in cases when abnormal injection accidentally happens, susceptibility tests
are performed on a sample basis during device characterization.
Functional susceptibility to I/O current injection
While a simple application is executed on the device, the device is stressed by injecting
current into the I/O pins programmed in floating input mode. While current is injected into
the I/O pin, one at a time, the device is checked for functional failures.
The failure is indicated by an out-of-range parameter: ADC error above a certain limit
(higher than 5 LSB TUE), induced leakage current on adjacent pins out of conventional
limits (-5 µA/+0 µA range) or other functional failure (for example reset occurrence or
oscillator frequency deviation).
Negative induced leakage current is caused by negative injection and positive induced
leakage current is caused by positive injection.

Table 46. I/O current injection susceptibility(1)
| Symbol | Parameter | Conditions |  | Min | Typ | Max | Unit |
|---|---|---|---|---|---|---|---|
| V (1) IL | I/O input low level voltage | All except FT_c | V (min) < V < 3.6 V DD DDIO1 | - | - | 0.3 x V DDIO1 (2) | V |
|  |  |  |  |  |  | 0.39 x V DDIO1 - 0.06 (3) |  |
|  |  | FT_c | V < 3.6 V DDIO1 | - | - | 0.3 x V DDIO1 |  |
|  |  |  | V (min) < V < 2.7 V DD DDIO1 | - | - | 0.25 x V DDIO1 |  |
| V (1) IH | I/O input high level voltage | All except FT_c | V (min) < V < 3.6 V DD DDIO1 | 0.7 x V (2) DDIO1 | - | - | V |
|  |  |  |  | 0.49 x V DDIO1 + 0.26(3) | - | - |  |
|  |  | FT_c | V (min) < V < 3.6 V DD DDIO1 | 0.7 x V DDIO1 | - | 5 |  |
| V (3) hys | I/O input hysteresis | TT_xx, FT_xx, RST | V (min) < V < 3.6 V DD DDIO1 | - | 200 | - | mV |
| I lkg | Input leakage current(3) | FT_c | 0 < V ≤ V IN DDIO1 | - | - | 2000 | nA |
|  |  |  | V < V ≤ 5 V DDIO1 IN | - | - | 3000(4) |  |
|  |  | FT_d | 0 < V ≤ V IN DDIO1 | - | - | 4500 |  |
|  |  |  | V < V ≤ 5.5 V DDIO1 IN | - | - | 9000(4) |  |
|  |  | Other FT_xx | 0 < V ≤ V IN DDIO1 | - | - | ±70 |  |
|  |  |  | V ≤ V ≤ V + 1 V DDIO1 IN DDIO1 | - | - | 600(4) |  |
|  |  |  | V +1 V < V ≤ 5.5 V DDIO1 IN | - | - | 150(4) |  |
|  |  | TT_a | 0 < V ≤ V IN DDIO1 | - | - | ±150 |  |
|  |  |  | V < V ≤ DDIO1 IN V + 0.3 V DDIO1 | - | - | 2000(4) |  |
| R PU | Weak pull-up equivalent resistor (5) | V = V IN SS |  | 25 | 40 | 55 | kΩ |
| R PD | Weak pull-down equivalent resistor(5) | V = V IN DDIO1 |  | 25 | 40 | 55 | kΩ |
| C IO | I/O pin capacitance | - |  | - | 5 | - | pF |
5.3.14
I/O port characteristics
General input/output characteristics
Unless otherwise specified, the parameters given in Table 47 are derived from tests
performed under the conditions summarized in Table 20: General operating conditions. All
I/Os are designed as CMOS- and TTL-compliant.
For information on GPIO configuration, refer to the application note AN4899 “STM32 GPIO
configuration for hardware settings and low-power consumption” available from the ST
website www.st.com.

Table 47. I/O static characteristics
All I/Os are CMOS- and TTL-compliant (no software configuration required). Their
characteristics cover more than the strict CMOS-technology or TTL parameters, as shown
in Figure 15.
Figure 15. I/O input characteristics
Output driving current
The GPIOs (general purpose input/outputs) can sink or source up to ±6 mA, and up to
±15 mA with relaxed VOL/VOH.
In the user application, the number of I/O pins which can drive current must be limited to
respect the absolute maximum rating specified in Section 5.2:
The sum of the currents sourced by all the I/Os on VDDIO1, plus the maximum
consumption of the MCU sourced on VDD, cannot exceed the absolute maximum rating
IVDD (see Table 17: Voltage characteristics).
The sum of the currents sunk by all the I/Os on VSS, plus the maximum consumption of
the MCU sunk on VSS, cannot exceed the absolute maximum rating IVSS (see Table 17:
Voltage characteristics).
Refer to Figure 15: I/O input characteristics.
Tested in production.
This value represents the pad leakage of the I/O itself. The total product pad leakage is provided by this formula:
ITotal_Ileak_max = 10 µA + [number of I/Os where VIN is applied on the pad] ₓ Ilkg(Max).
5.
Pull-up and pull-down resistors are designed with a true resistance in series with a switchable PMOS/NMOS. This
PMOS/NMOS contribution to the series resistance is minimal (~10% order).
MSv47926V1
2.0
2.2
2.4
2.6
2.8
3.0
3.2
3.4
3.6
0
0.5
1
1.5
2
2.5
3
Minimum required
logic level 1 zone
Minimum required
logic level 0 zone
VIHmin = 0.7 VDDIO          (CMOS standard requirement)
VILmax = 0.3 VDDIO          (CMOS standard requirement)
Undefined input range
VIHmin = 0.49 VDDIO + 0.26
VILmax = 0.39 VDDIO - 0.06
VIN (V)
VDDIO (V)
TTL standard requirement
TTL standard requirement
Device characteristics
Test thresholds

| V OL | Output low level voltage for an I/O pin | CMOS port(3) |I |= 2 mA for FT_c I/Os IO = 6 mA for other I/Os V ≥ 2.7 V DDIO1 | - | 0.4 | V |
| V OH | Output high level voltage for an I/O pin |  | V - 0.4 DDIO1 | - | V |
| V (4) OL | Output low level voltage for an I/O pin | TTL port(3) |I |= 2 mA for FT_c I/Os IO = 6 mA for other I/Os V ≥ 2.7 V DDIO1 | - | 0.4 | V |
| V (4) OH | Output high level voltage for an I/O pin |  | 2.4 | - | V |
| V (4) OL | Output low level voltage for an I/O pin | All I/Os except FT_c |I |= 15 mA IO V ≥ 2.7 V DDIO1 | - | 1.3 | V |
| V (4) OH | Output high level voltage for an I/O pin |  | V - 1.3 DDIO1 | - | V |
| V (4) OL | Output low level voltage for an I/O pin | |I |= 1 mA for FT_c I/Os IO = 3 mA for other I/Os V ≥ V (min) DDIO1 DD | - | 0.4 | V |
| V (4) OH | Output high level voltage for an I/O pin |  | V - 0.45 DDIO1 | - | V |
| V OLFM+ (4) | Output low level voltage for an FT I/O pin in FM+ mode (FT I/O with _f option) | |I |= 20 mA IO V ≥ 2.7 V DDIO1 | - | 0.4 | V |
|  |  | |I |= 9 mA IO V ≥ V (min) DDIO1 DD | - | 0.4 |  |
Output voltage levels
Unless otherwise specified, the parameters given in the table below are derived from tests
performed under the ambient temperature and supply voltage conditions summarized in
Table 20: General operating conditions. All I/Os are CMOS- and TTL-compliant (FT OR TT
unless otherwise specified).

Table 48. Output voltage characteristics(1)(2)
The IIO current sourced or sunk by the device must always respect the absolute maximum rating specified in Table 17:
Voltage characteristics, and the sum of the currents sourced or sunk by all the I/Os (I/O ports and control pins) must always
respect the absolute maximum ratings ΣIIO.
As PC13, PC14 and PC15 are supplied through the power switch, the sum of currents sourced by those I/Os must not
exceed 3 mA.
TTL and CMOS outputs are compatible with JEDEC standards JESD36 and JESD52.
Output buffer timing characteristics
The definition and values of input/output AC characteristics are given in Figure 16 and
Table 49, respectively.
Unless otherwise specified, the parameters given are derived from tests performed under
the ambient temperature and supply voltage conditions summarized in Table 20: General
operating conditions.
| Speed | Symbol | Parameter | Conditions | Min | Max | Unit |
| 00 | f max | Maximum frequency | C=50 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 2 | MHz |
|  |  |  | C=50 pF, 2.0 V ≤ V ≤ 2.7 V DDIO1 | - | 0.35 |  |
|  |  |  | C=10 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 3 |  |
|  |  |  | C=10 pF, 2.0 V ≤ V ≤ 2.7 V DDIO1 | - | 0.45 |  |
|  | t/t r f | Output rise and fall time | C=50 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 100 | ns |
|  |  |  | C=50 pF, 2.0 V ≤ V ≤ 2.7 V DDIO1 | - | 225 |  |
|  |  |  | C=10 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 75 |  |
|  |  |  | C=10 pF, 2.0 V ≤ V ≤ 2.7 V DDIO1 | - | 150 |  |
| 01 | f max | Maximum frequency | C=50 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 10 | MHz |
|  |  |  | C=50 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 2 |  |
|  |  |  | C=10 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 15 |  |
|  |  |  | C=10 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 2.5 |  |
|  | t/t r f | Output rise and fall time | C=50 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 30 | ns |
|  |  |  | C=50 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 60 |  |
|  |  |  | C=10 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 15 |  |
|  |  |  | C=10 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 30 |  |
| 10 | f max | Maximum frequency | C=50 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 30 | MHz |
|  |  |  | C=50 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 15 |  |
|  |  |  | C=10 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 60 |  |
|  |  |  | C=10 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 30 |  |
|  | t/t r f | Output rise and fall time | C=50 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 11 | ns |
|  |  |  | C=50 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 22 |  |
|  |  |  | C=10 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 4 |  |
|  |  |  | C=10 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 8 |  |
| 11 | f max | Maximum frequency | C=30 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 60 | MHz |
|  |  |  | C=30 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 30 |  |
|  |  |  | C=10 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 80(3) |  |
|  |  |  | C=10 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 40 |  |
|  | t/t r f | Output rise and fall time | C=30 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 5.5 | ns |
|  |  |  | C=30 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 11 |  |
|  |  |  | C=10 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 2.5 |  |
|  |  |  | C=10 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 5 |  |
| Fm+ | f max | Maximum frequency | C=50 pF, 1.6 V ≤ V ≤ 3.6 V DDIO1 | - | 1 | MHz |
|  | t f | Output fall time(4) |  | - | 5 | ns |

Table 49. Non-FT_c I/O output timing characteristics(1)(2)
The I/O speed is configured with the OSPEEDRy[1:0] bitfield. The FM+ mode is configured through the SYSCFG_CFGR1
register. Refer to the reference manual RM0454 for the description of the GPIO port configuration.
This value represents the I/O capability but the maximum system frequency is limited to 64 MHz.
The fall time is defined between 70% and 30% of the output waveform, according to I2C specification.
| Speed | Symbol | Parameter | Conditions | Min | Max | Unit |
| 0 | f max | Maximum frequency | C=50 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 2 | MHz |
|  |  |  | C=50 pF, 2.0 V ≤ V ≤ 2.7 V DDIO1 | - | 1 |  |
|  | t/t r f | Output rise and fall time | C=50 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 170 | ns |
|  |  |  | C=50 pF, 2.0 V ≤ V ≤ 2.7 V DDIO1 | - | 330 |  |
| 1 | f max | Maximum frequency | C=50 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 10 | MHz |
|  |  |  | C=50 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 5 |  |
|  | t/t r f | Output rise and fall time | C=50 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 35 | ns |
|  |  |  | C=50 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 65 |  |
| V IL(NRST) | NRST input low level voltage | - | - | - | 0.3 x V DDIO1 | V |
| V IH(NRST) | NRST input high level voltage | - | 0.7 x V DDIO1 | - | - | V |
| V hys(NRST) | NRST Schmitt trigger voltage hysteresis | - | - | 200 | - | mV |

Table 50. FT_c I/O output timing characteristics(1)(2)
The I/O speed is configured using the OSPEEDRy[0] bit. Refer to the reference manual RM0454 for description of the
GPIO port configuration.
Figure 16. I/O AC characteristics definition
50%
50%
r(IO)out
t
f(IO)out
t
T
Maximum frequency is achieved with a duty cycle at (45 - 55%) when loaded by the
specified capacitance.
MS32132V4
5.3.15
NRST input characteristics
The NRST input driver uses CMOS technology. It is connected to a permanent
pull-up resistor, RPU.
Unless otherwise specified, the parameters given in the following table are derived from
tests performed under the ambient temperature and supply voltage conditions summarized
in Table 20: General operating conditions.

Table 51. NRST pin characteristics(1)
| R PU | Weak pull-up equivalent resistor(2) | V = V IN SS | 25 | 40 | 55 | kΩ |
| V F(NRST) | NRST input filtered pulse | - | - | - | 70 | ns |
| V NF(NRST) | NRST input not filtered pulse | 2.0 V ≤ V ≤ 3.6 V DD | 350 | - | - | ns |
| Symbol | Parameter | Min | Typ | Max | Unit |
| PLEC | Pulse length to event controller |  | - | - | ns |
Table 51. NRST pin characteristics(1) (continued)
The pull-up is designed with a true resistance in series with a switchable PMOS. This PMOS contribution to the series
resistance is minimal (~10% order).
Figure 17. Recommended NRST pin protection
VDD
External
reset circuit(1)
RPU
Internal reset
NRST(2)
Filter
0.1 μF(3)
MS19878V4
The reset network protects the device against parasitic resets.
The user must ensure that, upon power-on, the level on the NRST pin can exceed the minimum VIH(NRST)
level. Otherwise, the device does not exit the power-on reset.
The external capacitor on NRST must be placed as close as possible to the device.
5.3.16
Extended interrupt and event controller input (EXTI) characteristics
The pulse on the interrupt input must equal or exceed the minimum length, to guarantee that
it is detected by the event controller.

Table 52. EXTI input characteristics(1)
| Symbol | Parameter | Min | Typ | Max | Unit |
| V DD | Supply voltage | V (min) DD | - | 3.6 | V |
| t SU(BOOST) | Booster startup time | - | - | 240 | µs |
| I DD(BOOST) | Booster consumption for V ≤ 2.7 V DD | - | - | 500 | µA |
|  | Booster consumption for 2.7 V ≤ V ≤ 3.6 V DD | - | - | 900 |  |
| Symbol | Parameter | Conditions(2) | Min | Typ | Max | Unit |
| V DDA | Analog supply voltage | - | 2.0 | - | 3.6 | V |
| V REF+ | Positive reference voltage | - | 2 | - | V DDA | V |
| f ADC | ADC clock frequency | Range 1 | 0.14 | - | 35 | MHz |
|  |  | Range 2 | 0.14 | - | 16 |  |
| D (3) ADC | ADC analog clock duty cycle | - | 45 | - | 55 | % |
| f s | Sampling rate | 12 bits | - | - | 2.50 | MSps |
|  |  | 10 bits | - | - | 2.92 |  |
|  |  | 8 bits | - | - | 3.50 |  |
|  |  | 6 bits | - | - | 4.38 |  |
| f TRIG | External trigger frequency | f = 35 MHz; 12 bits ADC | - | - | 2.33 | MHz |
|  |  | 12 bits | - | - | f /15 ADC |  |
| V (4) AIN | Conversion voltage range | - | V SSA | - | V REF+ | V |
| R AIN | External input impedance | - | - | - | 50 | kΩ |
| C ADC | Internal sample and hold capacitor | - | - | 5 | - | pF |
5.3.17
Analog switch booster

Table 53. Analog switch booster characteristics(1)
5.3.18
Analog-to-digital converter characteristics
Unless otherwise specified, the parameters given in Table 54 are preliminary values derived
from tests performed under ambient temperature, fPCLK frequency and VDDA supply voltage
conditions summarized in Table 20: General operating conditions.
It is recommended to perform a calibration after each power-up.

Table 54. ADC characteristics(1)
| Symbol | Parameter | Conditions(2) | Min | Typ | Max | Unit |
| t STAB | ADC power-up time | - | 2 |  |  | Conversion cycle |
| t CAL | Calibration time | f = 35 MHz ADC | 2.35 |  |  | µs |
|  |  | - | 82 |  |  | 1/f ADC |
| W LATENCY | ADC_DR register write latency | CKMODE[1:0] = 00 | 1.5 fADC + 2 fPCLK cycles | - | 1.5 fADC + 3 fPCLK cycles | - |
|  |  | CKMODE[1:0] = 01 | - | 4.5 | - | 1/f PCLK |
|  |  | CKMODE[1:0] = 10 | - | 8.5 | - |  |
|  |  | CKMODE[1:0] = 11 | - | 2.5 | - |  |
| t LATR | Trigger conversion latency | CKMODE[1:0] = 00 | 2 | - | 3 | 1/f ADC |
|  |  | CKMODE[1:0] = 01 | 6.5 |  |  | 1/f PCLK |
|  |  | CKMODE[1:0] = 10 | 12.5 |  |  |  |
|  |  | CKMODE[1:0] = 11 | 3.5 |  |  |  |
| t s | Sampling time | f = 35 MHz ADC | 0.043 | - | 4.59 | µs |
|  |  |  | 1.5 | - | 160.5 | 1/f ADC |
| t ADCVREG_STUP | ADC voltage regulator start-up time | - | - | - | 20 | µs |
| t CONV | Total conversion time (including sampling time) | f = 35 MHz ADC Resolution = 12 bits | 0.40 | - | 4.95 | µs |
|  |  | Resolution = 12 bits | t + 12.5 cycles for successive s approximation = 14 to 173 |  |  | 1/f ADC |
| t IDLE | Laps of time allowed between two conversions without rearm | - | - | - | 100 | µs |
| I DDA(ADC) | ADC consumption from V DDA | f = 2.5 MSps s | - | 410 | - | µA |
|  |  | f = 1 MSps s | - | 164 | - |  |
|  |  | f = 10 kSps s | - | 17 | - |  |
| I DDV(ADC) | ADC consumption from V REF+ | f = 2.5 MSps s | - | 65 | - | µA |
|  |  | f = 1 MSps s | - | 26 | - |  |
|  |  | f = 10 kSps s | - | 0.26 | - |  |
Table 54. ADC characteristics(1)  (continued)
I/O analog switch voltage booster must be enabled (BOOSTEN = 1 in the SYSCFG_CFGR1) when VDDA < 2.4 V and
disabled when VDDA ≥ 2.4 V.
This requirement is granted when the incoming clock (PCLK or ADC asynchronous clock) is divided by two or more in the
ADC. For other cases, refer to the reference manual section ADC clock for information on how to fulfill this requirement.
VREF+ is internally connected to VDDA on some packages.Refer to Section 4: Pinouts, pin description and alternate
functions for further details.
| Resolution | Sampling cycle at 35 MHz | Sampling time at 35 MHz [ns] | Max. R (1)(2) AIN (Ω) |
| 12 bits | 1.5 | 43 | 50 |
|  | 3.5 | 100 | 680 |
|  | 7.5 | 214 | 2200 |
|  | 12.5 | 357 | 4700 |
|  | 19.5 | 557 | 8200 |
|  | 39.5 | 1129 | 15000 |
|  | 79.5 | 2271 | 33000 |
|  | 160.5 | 4586 | 50000 |
| 10 bits | 1.5 | 43 | 68 |
|  | 3.5 | 100 | 820 |
|  | 7.5 | 214 | 3300 |
|  | 12.5 | 357 | 5600 |
|  | 19.5 | 557 | 10000 |
|  | 39.5 | 1129 | 22000 |
|  | 79.5 | 2271 | 39000 |
|  | 160.5 | 4586 | 50000 |
| 8 bits | 1.5 | 43 | 82 |
|  | 3.5 | 100 | 1500 |
|  | 7.5 | 214 | 3900 |
|  | 12.5 | 357 | 6800 |
|  | 19.5 | 557 | 12000 |
|  | 39.5 | 1129 | 27000 |
|  | 79.5 | 2271 | 50000 |
|  | 160.5 | 4586 | 50000 |
| 6 bits | 1.5 | 43 | 390 |
|  | 3.5 | 100 | 2200 |
|  | 7.5 | 214 | 5600 |
|  | 12.5 | 357 | 10000 |
|  | 19.5 | 557 | 15000 |
|  | 39.5 | 1129 | 33000 |
|  | 79.5 | 2271 | 50000 |
|  | 160.5 | 4586 | 50000 |

Table 55. Maximum ADC RAIN .
I/O analog switch voltage booster must be enabled (BOOSTEN = 1 in the SYSCFG_CFGR1) when VDDA < 2.4 V and
disabled when VDDA ≥ 2.4 V.
| Symbol | Parameter | Conditions(4) | Min | Typ | Max | Unit |
| ET | Total unadjusted error | V =V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | - | 3 | 6.5 | LSB |
| EO | Offset error | V =V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | - | 1.5 | 4.5 | LSB |
| EG | Gain error | V =V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | - | 3 | 5 | LSB |
| ED | Differential linearity error | V =V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | - | 1.2 | 1.5 | LSB |
| EL | Integral linearity error | V =V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | - | 2.5 | 3 | LSB |
| ENOB | Effective number of bits | V =V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | 9.6 | 10.2 | - | bit |
| SINAD | Signal-to-noise and distortion ratio | V =V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | 59.5 | 63 | - | dB |
| SNR | Signal-to-noise ratio | V =V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | 60 | 64 | - | dB |
| THD | Total harmonic distortion | V =V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | - | -74 | -70 | dB |

Table 56. ADC accuracy(1)(2)(3)
ADC DC accuracy values are measured after internal calibration.
Injecting negative current on any analog input pin significantly reduces the accuracy of A-to-D conversion
of signal on another analog input. It is recommended to add a Schottky diode (pin to ground) to analog pins
susceptible to receive negative current.
I/O analog switch voltage booster enabled (BOOSTEN = 1 in the SYSCFG_CFGR1) when VDDA < 2.4 V
and disabled when VDDA ≥ 2.4 V.
Figure 18. ADC accuracy characteristics
Figure 19. ADC typical connection diagram
Refer to Table 54: ADC characteristics for the values of RAIN and CADC.
Cparasitic represents the capacitance of the PCB (dependent on soldering and PCB layout quality) plus the
pad capacitance (refer to Table 47: I/O static characteristics for the value of the pad capacitance). A high
Cparasitic value downgrades conversion accuracy. To remedy this, fADC should be reduced.
Refer to Table 47: I/O static characteristics for the values of Ilkg.
Refer to Figure 8: Power supply scheme.
General PCB design guidelines
Power supply decoupling should be performed as shown in Figure 8: Power supply scheme.
The 100 nF capacitor should be ceramic (good quality) and it should be placed as close as
possible to the chip.
MSv19880V6
(1) Example of an actual transfer curve
(2) Ideal transfer curve
(3) End-point correlation line
n = ADC resolution
ET = total unadjusted error: maximum deviation
between the actual and ideal transfer curves
EO = offset error: maximum deviation between the first
actual transition and the first ideal one
EG = gain error: deviation between the last ideal
transition and the last actual one
ED = differential linearity error: maximum deviation
between actual steps and the ideal one
EL = integral linearity error: maximum deviation between
any actual transition and the end point correlation line
2n-1
7
6
5
4
3
2
1
0
(1/2n)*VREF+
Output code
EO
VSSA
2n-2
2n-3
VREF+ (VDDA)
ET
EL
ED
1 LSB ideal
EG
(1)
(2)
(3)
(or                 )]
[1LSB =
VDDA
2n
VREF+
2n
(2/2n)*VREF+
(3/2n)*VREF+
(4/2n)*VREF+
(5/2n)*VREF+
(6/2n)*VREF+
(7/2n)*VREF+
(2n-3/2n)*VREF+
(2n-2/2n)*VREF+
(2n-1/2n)*VREF+
(2n/2n)*VREF+
MSv67871V3
Sample-and-hold ADC converter
Converter
Cparasitic
(2)
Ilkg
(3)
CADC
VDDA
(4)
RAIN
(1)
VAIN
RADC
VREF+
(4)
VSSA
I/O
analog
switch
Sampling
switch with
multiplexing
VSS
VSS

| Symbol | Parameter | Min | Typ | Max | Unit |
| T (1) L | V linearity with temperature TS | - | ±1 | ±2 | °C |
| Avg_Slope(2) | Average slope | 2.3 | 2.5 | 2.7 | mV/°C |
| V 30 | Voltage at 30°C (±5 °C)(3) | 0.742 | 0.76 | 0.785 | V |
| t (1) START(TS_BUF) | Sensor Buffer Start-up time in continuous mode(4) | - | 8 | 15 | µs |
| t (1) START | Start-up time when entering in continuous mode(4) | - | 70 | 120 | µs |
| t (1) S_temp | ADC sampling time when reading the temperature | 5 | - | - | µs |
| I (1) DD(TS) | Temperature sensor consumption from V , when DD selected by ADC | - | 4.7 | 7 | µA |
| Symbol | Parameter | Min | Typ | Max | Unit |
| R | Resistor bridge for V BAT | - | 39 | - | kΩ |
| Q | Ratio on V measurement BAT | - | 3 | - | - |
| Er(1) | Error on Q | -10 | - | 10 | % |
| t (1) S_vbat | ADC sampling time when reading the VBAT | 12 | - | - | µs |
| R BC | Battery charging resistor | VBRS = 0 | - | 5 | - | kΩ |
|  |  | VBRS = 1 | - | 1.5 | - |  |
5.3.19
Temperature sensor characteristics

Table 57. TS characteristics
Measured at VDDA = 3.0 V ±10 mV. The V30 ADC conversion result is stored in the TS_CAL1 byte.
 Continuous mode means Run/Sleep modes, or temperature sensor enable in Low-power run/Low-power sleep modes.
5.3.20
VBAT monitoring characteristics

Table 58. VBAT monitoring characteristics

Table 59. VBAT charging characteristics
5.3.21
Timer characteristics
The parameters given in the following tables are specified by design and not tested in
production. Refer to Section 5.3.14: I/O port characteristics for details on the input/output
alternate function characteristics (output compare, input capture, external clock, PWM
output).
| t res(TIM) | Timer resolution time | - | 1 | - | t TIMxCLK |
|  |  | f = 64 MHz TIMxCLK | 15.625 | - | ns |
| f EXT | Timer external clock frequency on CH1 to CH4 | - | 0 | f /2 TIMxCLK | MHz |
|  |  | f = 64 MHz TIMxCLK | 0 | 40 |  |
| Res TIM | Timer resolution | TIMx | - | 16 | bit |
| t COUNTER | 16-bit counter clock period | - | 1 | 65536 | t TIMxCLK |
|  |  | f = 64 MHz TIMxCLK | 0.015625 | 1024 | µs |
| t MAX_COUNT | Maximum possible count with 32-bit counter | - | - | 65536 × 65536 | t TIMxCLK |
|  |  | f = 64 MHz TIMxCLK | - | 67.10 | s |
| Prescaler divider | PR[2:0] bits | Min timeout RL[11:0]= 0x000 | Max timeout RL[11:0]= 0xFFF | Unit |
| /4 | 0 | 0.125 | 512 | ms |
| /8 | 1 | 0.250 | 1024 |  |
| /16 | 2 | 0.500 | 2048 |  |
| /32 | 3 | 1.0 | 4096 |  |
| /64 | 4 | 2.0 | 8192 |  |
| /128 | 5 | 4.0 | 16384 |  |
| /256 | 6 or 7 | 8.0 | 32768 |  |

Table 60. TIMx(1) characteristics
TIMx is used as a general term to refer to a timer (for example, TIM1).

Table 61. IWDG min/max timeout period at 32 kHz LSI clock(1)
The exact timings further depend on the phase of the APB interface clock versus the LSI clock, which causes an
uncertainty of one RC period.
5.3.22
Characteristics of communication interfaces
I2C-bus interface characteristics
The I2C-bus interface meets timing requirements of the I2C-bus specification and user
manual rev. 03 for:
Standard-mode (Sm): with a bit rate up to 100 kbit/s
Fast-mode (Fm): with a bit rate up to 400 kbit/s
Fast-mode Plus (Fm+): with a bit rate up to 1 Mbit/s.
The timings are ensured by design as long as the I2C peripheral is properly configured
(refer to the reference manual RM0454) and when the I2CCLK frequency is greater than the
minimum shown in the following table.
| Symbol | Parameter | Condition |  | Typ | Unit |
| f I2CCLK(min) | Minimum I2CCLK frequency for correct operation of I2C peripheral | Standard-mode |  | 2 | MHz |
|  |  | Fast-mode | Analog filter enabled | 9 |  |
|  |  |  | DNF = 0 |  |  |
|  |  |  | Analog filter disabled | 9 |  |
|  |  |  | DNF = 1 |  |  |
|  |  | Fast-mode Plus | Analog filter enabled | 18 |  |
|  |  |  | DNF = 0 |  |  |
|  |  |  | Analog filter disabled | 16 |  |
|  |  |  | DNF = 1 |  |  |
| Symbol | Parameter | Min | Max | Unit |
| t AF | Limiting duration of spikes suppressed by the filter(2) | 50 | 260 | ns |

Table 62. Minimum I2CCLK frequency
The SDA and SCL I/O requirements are met with the following restrictions: the SDA and
SCL I/O pins are not “true” open-drain. When configured as open-drain, the PMOS
connected between the I/O pin and VDDIO1 is disabled, but is still present. Only FT_f I/O pins
support Fm+ low-level output current maximum requirement. Refer to Section 5.3.14: I/O
port characteristics for the I2C I/Os characteristics.
All I2C SDA and SCL I/Os embed an analog filter. Refer to the following table for its
characteristics:

Table 63. I2C analog filter characteristics(1)
Spikes shorter than the limiting duration are suppressed.
SPI/I2S characteristics
Unless otherwise specified, the parameters given in Table 64 for SPI are derived from tests
performed under the ambient temperature, fPCLKx frequency and supply voltage conditions
summarized in Table 20: General operating conditions. The additional general conditions
are:
OSPEEDRy[1:0] set to 11 (output speed)
capacitive load C = 30 pF
measurement points at CMOS levels: 0.5 x VDD
Refer to Section 5.3.14: I/O port characteristics for more details on the input/output alternate
function characteristics (NSS, SCK, MOSI, MISO for SPI).
| f SCK 1/t c(SCK) | SPI clock frequency | Master mode V (min) < V < 3.6 V DD DD Range 1 | - | - | 32 | MHz |
|  |  | Master transmitter V (min) < V < 3.6 V DD DD Range 1 |  |  | 32 |  |
|  |  | Slave receiver V (min) < V < 3.6 V DD DD Range 1 |  |  | 32 |  |
|  |  | Slave transmitter/full duplex 2.7 < V < 3.6 V DD Range 1 |  |  | 32 |  |
|  |  | Slave transmitter/full duplex V (min) < V < 3.6 V DD DD Range 1 |  |  | 23 |  |
|  |  | V (min) < V < 3.6 V DD DD Range 2 |  |  | 8 |  |
| t su(NSS) | NSS setup time | Slave mode, SPI prescaler = 2 | 4 ₓ T PCLK | - | - | ns |
| t h(NSS) | NSS hold time | Slave mode, SPI prescaler = 2 | 2 ₓ T PCLK | - | - | ns |
| t w(SCKH) | SCK high time | Master mode | T PCLK - 1.5 | T PCLK | T PCLK + 1.5 | ns |
| t w(SCKL) | SCK low time | Master mode | T PCLK - 1.5 | T PCLK | T PCLK + 1.5 | ns |
| t su(MI) | Master data input setup time | - | 1 | - | - | ns |
| t su(SI) | Slave data input setup time | - | 1 | - | - | ns |
| t h(MI) | Master data input hold time | - | 5 | - | - | ns |
| t h(SI) | Slave data input hold time | - | 1 | - | - | ns |
| t a(SO) | Data output access time | Slave mode | 9 | - | 34 | ns |
| t dis(SO) | Data output disable time | Slave mode | 9 | - | 16 | ns |
| t v(SO) | Slave data output valid time | 2.7 < V < 3.6 V DD Range 1 | - | 9 | 14 | ns |
|  |  | V (min) < V < 3.6 V DD DD Range 1 | - | 9 | 21 |  |
|  |  | V (min) < V < 3.6 V DD DD Voltage Range 2 | - | 11 | 24 |  |
| t v(MO) | Master data output valid time | - | - | 3 | 5 | ns |

Table 64. SPI characteristics(1)
| t h(SO) | Slave data output hold time | - | 5 | - | - | ns |
| t h(MO) | Master data output hold time | - | 1 | - | - | ns |
Table 64. SPI characteristics(1) (continued)
Figure 20. SPI timing diagram - slave mode and CPHA = 0
NSS input
tc(SCK)
th(NSS)
tsu(NSS)
tw(SCKH)
SCK input
th(SO)
tw(SCKL)
ta(SO)
tv(SO)
tdis(SO)
MISO output
First bit OUT
Next bits OUT
Last bit OUT
tsu(SI)
th(SI)
MOSI input
First bit IN
Next bits IN
Last bit IN
MSv41658V2
Figure 21. SPI timing diagram - slave mode and CPHA = 1
NSS input
th(NSS)
tsu(NSS)
tc(SCK)
tw(SCKH)
CPHA=1
SCK input
CPHA=1
tw(SCKL)
ta(SO)
tv(SO)
tdis(SO)
th(SO)
MISO output
First bit OUT
Next bits OUT
Last bit OUT
tsu(SI)
th(SI)
First bit IN
Last bit IN
Next bits IN
MOSI input
MSv41659V2
| f MCK | I2S main clock output | f = 256 x Fs; (Fs = audio sampling MCK frequency) Fs = 8 kHz; Fs = 192 kHz; min max | 2.048 | 49.152 | MHz |
| f CK | I2S clock frequency | Master data | - | 64xFs | MHz |
|  |  | Slave data | - | 64xFs |  |
| D CK | I2S clock frequency duty cycle | Slave receiver | 30 | 70 | % |
| t v(WS) | WS valid time | Master mode | - | 8 | ns |
| t h(WS) | WS hold time | Master mode | 2 | - | ns |
| t su(WS) | WS setup time | Slave mode | 4 | - | ns |
| t h(WS) | WS hold time | Slave mode | 2 | - | ns |
| t su(SD_MR) | Data input setup time | Master receiver | 4 | - | ns |
| t su(SD_SR) |  | Slave receiver | 5 | - | ns |
| t h(SD_MR) | Data input hold time | Master receiver | 4.5 | - | ns |
| t h(SD_SR) |  | Slave receiver | 2 | - | ns |
| t v(SD_ST) | Data output valid time - slave transmitter | after enable edge; 2.7 < V < 3.6V DD | - | 16 | ns |
|  |  | after enable edge; V (min) < V < 3.6V DD DD |  | 23 |  |
Figure 22. SPI timing diagram - master mode
High
NSS input
tc(SCK)
tw(SCKH)
SCK output
tw(SCKL)
CPHA=1
SCK output
CPHA=1
th(MI)
tsu(MI)
MISO input
First bit IN
Last bit IN
Next bits IN
First bit OUT
Last bit OUT
Next bits OUT
MOSI output
tv(MO)
th(MO)
MSv72626V1

Table 65. I2S characteristics(1)
| t v(SD_MT) | Data output valid time - master transmitter | after enable edge | - | 5.5 | ns |
| t h(SD_ST) | Data output hold time - slave transmitter | after enable edge | 8 | - | ns |
| t h(SD_MT) | Data output hold time - master transmitter | after enable edge | 1 | - | ns |
Table 65. I2S characteristics(1) (continued)
Figure 23. I2S slave timing diagram (Philips protocol)
tc(CK)
CPOL = 0
CK Input
CPOL = 1
th(WS)
tw(CKH)
tw(CKL)
WS input
tsu(WS)
tv(SD_ST)
th(SD_ST)
LSB transmit(2)
MSB transmit
Bitn transmit
SDtransmit
tsu(SD_SR)
th(SD_SR)
LSB receive(2)
MSB receive
Bitn receive
LSB receive
SDreceive
MSv39721V1
Measurement points are done at CMOS levels: 0.3 VDDIO1 and 0.7 VDDIO1.
LSB transmit/receive of the previously transmitted byte. No LSB transmit/receive is sent before the first
byte.
| f CK | USART clock frequency | Master mode | - | - | 8 | MHz |
|  |  | Slave mode | - | - | 21 |  |
| t su(NSS) | NSS setup time | Slave mode | T (1) + 2 ker | - | - | ns |
| t h(NSS) | NSS hold time | Slave mode | 2 | - | - | ns |
Figure 24. I2S master timing diagram (Philips protocol)
tf(CK)
tr(CK)
tc(CK)
CPOL = 0
tw(CKH)
CK output
CPOL = 1
tv(WS)
th(WS)
tw(CKL)
WS output
tv(SD_MT)
th(SD_MT)
SDtransmit
LSB transmit(2)
MSB transmit
Bitn transmit
LSB transmit
th(SD_MR)
tsu(SD_MR)
SDreceive
LSB receive(2)
MSB receive
Bitn receive
LSB receive
MSv39720V1
LSB transmit/receive of the previously transmitted byte. No LSB transmit/receive is sent before the first
byte.
USART (SPI mode) characteristics
Unless otherwise specified, the parameters given in Table 66 for USART are derived from
tests performed under the ambient temperature, fPCLKx frequency and supply voltage
conditions summarized in Table 20: General operating conditions. The additional general
conditions are:
OSPEEDRy[1:0] set to 10 (output speed)
capacitive load C = 30 pF
measurement points at CMOS levels: 0.5 x VDD
Refer to Section 5.3.14: I/O port characteristics for more details on the input/output alternate
function characteristics (NSS, CK, TX, and RX for USART).

Table 66. USART characteristics in SPI mode
| Symbol Parameter |  |  | Conditions |  |  |  |  | Min |  |  |  |  | Typ | Max | Unit |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| t CK high time w(CKH) t CK low time w(CKL) |  |  | Master mode |  |  |  |  | 1 / f / 2 CK - 1 |  |  |  |  | 1 / f / 2 CK | 1 / f / 2 CK + 1 | ns ns |
| t Data input setup su(RX) | time |  | Master mode Slave mode |  |  |  |  | T ker | (1) 4 | + 2 |  |  | - - | - - | ns ns |
| t Data input hold time h(RX) |  |  | Master mode Slave mode |  |  |  |  | 1 0.5 |  |  |  |  | - - | - - | ns ns |
| t Data output valid v(TX) | time |  | Master mode Slave mode |  |  |  |  |  | - - |  |  |  | 0.5 10 | 1 19 | ns ns |
| t Data output hold h(TX) | time |  | Master mode Slave mode |  |  |  |  |  | 0 7 |  |  |  | - - | - - | ns ns |
| T ker is the usart_ker_ck_pres clock period |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Figure 25. |  | USART timing |  |  |  | diagram in |  |  | SPI |  | master mode |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | 1/f CK |  |  |  |  |  |  |  |  |  |  |  |  |
| CPHA=0 output CPOL=0 CK CPHA=0 CPOL=1 |  |  | ) H K C ( tw |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | ) L K C ( tw |  |  |  |  |  |  |  |  |  |  |  |  |
| CPHA=1 output CPOL=0 CPHA=1 CK CPOL=1 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | t su(RX) |  | h (t R X ) |  |  |  |  |  |  |  |  |  |  |  |  |
| RX input |  |  | MSB IN |  |  |  |  | BIT6 IN |  |  |  |  | LSB IN |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| TX output |  |  | MSB OUT |  |  |  | BIT1 OUT |  |  |  |  |  | LSB OUT |  |  |
|  |  |  | t v(TX) |  |  |  |  |  |  | t h(TX) |  |  |  |  | MSv65386V6 |
Table 66. USART characteristics in SPI mode
Tker is the usart_ker_ck_pres clock period
Figure 26. USART timing diagram in SPI slave mode
MSv65387V6
NSS input
CK input
TX output
RX input
th(RX)
tw(CKL)
tw(CKH)
1/fCK
th(NSS)
tsu(NSS)
tv(TX)
Next bits IN
Last bit OUT
First bit IN
First bit OUT
Next bits OUT
th(TX)
Last bit IN
tsu(RX)
