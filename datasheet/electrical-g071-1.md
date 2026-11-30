# STM32G071x8/xB — Electrical characteristics (5.2 Absolute max + 5.3 Operating)
> Источник: ST DS12232 Rev 5, June 2025, гл. 5 Electrical, стр. 53–81
> Ссылка: https://www.st.com/resource/en/datasheet/stm32g071rb.pdf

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
The loading conditions used for pin parameter measurement are shown in Figure 11.
5.1.5
Pin input voltage
The input voltage measurement on a pin of the device is described in Figure 12.

Figure 11. Pin loading conditions
Figure 12. Pin input voltage
MCU pin
C = 50 pF
MCU pin
VIN

5.1.6
Power supply scheme
Figure 13. Power supply scheme
Internally connected to VDDA on devices without VREF+ pin.
Only required when VREFBUF is used.
Caution:
Power supply pin pair (VDD/VDDA and VSS/VSSA) must be decoupled with filtering
ceramic capacitors as shown above. These capacitors must be placed as close as possible
to, or below, the appropriate pins on the underside of the PCB to ensure the good
functionality of the device.
MSv47900V2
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
DAC
COMPs
VREFBUF
VREF+
VREF-
VSS
VSSA
VDDA
VDD
VSS/VSSA
VREF
100 nF
+ 1 μF(2)
VREF+(1)

| Symbol | Ratings | Min | Max | Unit |
|---|---|---|---|---|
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
Figure 14. Current consumption measurement scheme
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
Stresses above the absolute maximum ratings listed in Table 18, Table 19 and Table 20
may cause permanent damage to the device. These are stress ratings only and functional
operation of the device at these conditions is not implied. Exposure to maximum rating
conditions for extended periods may affect device reliability. The device mission profile
(application conditions) is compliant with the JEDEC JESD47 qualification standard.
All voltages are defined with respect to VSS.

Table 18. Voltage characteristics
Refer to Table 19 for the maximum allowed injected current values.
To sustain a voltage higher than 4 V the internal pull-up/pull-down resistors must be disabled.
When an FT_a pin is used by an analog peripheral such as ADC, the maximum VIN is 4 V.

Table 19. Current characteristics
| Symbol | Ratings | Max | Unit |
| ∑I IO(PIN) | Total output current sunk by sum of all I/Os and control pins | 80 | mA |
|  | Total output current sourced by sum of all I/Os and control pins | 80 |  |
| I (2) INJ(PIN) | Injected current on a FT_xx pin | -5 / NA(3) | mA |
|  | Injected current on a TT_a pin(4) | -5 / 0 |  |
| ∑|I | INJ(PIN) | Total injected current (sum of all I/Os and control pins)(5) | 25 | mA |
| Symbol | Ratings | Value | Unit |
| T STG | Storage temperature range | -65 to +150 | °C |
| T J | Maximum junction temperature | 150 | °C |
| Symbol | Parameter | Conditions | Min | Max | Unit |
| f HCLK | Internal AHB clock frequency | - | 0 | 64 | MHz |
| f PCLK | Internal APB clock frequency | - | 0 | 64 |  |
| V DD | Standard operating voltage | - | 1.7(1) | 3.6 | V |
| V DDA | Analog supply voltage | For ADC and COMP operation | 1.62 | 3.6 | V |
|  |  | For DAC operation | 1.8 | 3.6 |  |
|  |  | For VREFBUF operation | 2.4 | 3.6 |  |
| V BAT | Backup operating voltage | - | 1.55 | 3.6 | V |
| V IN | I/O input voltage | All except: RST, TT_xx, FT_c | -0.3 | Min(V + 3.6, 5.5)(2) DD | V |
|  |  | RST | -0.3 | V + 0.3 DD |  |
|  |  | TT_xx | -0.3 | V + 0.3 DDA |  |
|  |  | FT_c | -0.3 | 5.0(2) |  |
Table 19. Current characteristics (continued)
All main power (VDD/VDDA, VBAT) and ground (VSS/VSSA) pins must always be connected to the external power
supplies, in the permitted range.
A positive injection is induced by VIN > VDDIO1 while a negative injection is induced by VIN < VSS. IINJ(PIN) must never be
exceeded. Refer also to Table 18: Voltage characteristics for the maximum allowed input voltage values.
Positive injection is not possible on these I/Os and does not occur for input voltages lower than the specified maximum
value.
4.
On these I/Os, any current injection disturbs the analog performances of the device.
5.
When several inputs are submitted to a current injection, the maximum ∑|IINJ(PIN)| is the absolute sum of the negative
injected currents (instantaneous values).

Table 20. Thermal characteristics
5.3
Operating conditions
5.3.1
General operating conditions

Table 21. General operating conditions
| Symbol | Parameter | Conditions | Min | Max | Unit |
| T A | Ambient temperature(3) | Suffix 6(4) | -40 | 85 | °C |
|  |  | Suffix 7(4) | -40 | 105 |  |
|  |  | Suffix 3(4) | -40 | 125 |  |
| T J | Junction temperature | Suffix 6(4) | -40 | 105 | °C |
|  |  | Suffix 7(4) | -40 | 125 |  |
|  |  | Suffix 3(4) | -40 | 130 |  |
| Symbol | Parameter | Conditions | Min | Max | Unit |
| t VDD | V slew rate DD | V rising DD | - | ∞ | µs/V |
|  |  | V falling; ULPEN = 0 DD | 10 | ∞ |  |
|  |  | V falling; ULPEN = 1 DD | 100 | ∞ | ms/V |
| Symbol | Parameter | Conditions(1) | Min | Typ | Max | Unit |
| t (2) RSTTEMPO | POR temporization when V crosses V DD POR | V rising DD | - | 250 | 400 | μs |
| V (2) POR | Power-on reset threshold | - | 1.62 | 1.66 | 1.70 | V |
| V (2) PDR | Power-down reset threshold | - | 1.60 | 1.64 | 1.69 | V |
| V BOR1 | Brownout reset threshold 1 | V rising DD | 2.05 | 2.10 | 2.18 | V |
|  |  | V falling DD | 1.95 | 2.00 | 2.08 |  |
| V BOR2 | Brownout reset threshold 2 | V rising DD | 2.20 | 2.31 | 2.38 | V |
|  |  | V falling DD | 2.10 | 2.21 | 2.28 |  |
| V BOR3 | Brownout reset threshold 3 | V rising DD | 2.50 | 2.62 | 2.68 | V |
|  |  | V falling DD | 2.40 | 2.52 | 2.58 |  |
Table 21. General operating conditions (continued)
When RESET is released functionality is guaranteed down to VPDR min.
For operation with voltage higher than VDD +0.3 V, the internal pull-up and pull-down resistors must be disabled.
The TA(max) applies to PD(max). At PD < PD(max) the ambient temperature is allowed to go higher than TA(max) provided
that the junction temperature TJ does not exceed TJ(max). Refer to Section 6.10: Thermal characteristics.
4.
Temperature range digit in the order code. See Section 7: Ordering information.
5.3.2
Operating conditions at power-up / power-down
The parameters given in Table 22 are derived from tests performed under the ambient
temperature condition summarized in Table 21.

Table 22. Operating conditions at power-up / power-down
5.3.3
Embedded reset and power control block characteristics
The parameters given in Table 23 are derived from tests performed under the ambient
temperature conditions summarized in Table 21: General operating conditions.

Table 23. Embedded reset and power control block characteristics
| Symbol | Parameter | Conditions(1) | Min | Typ | Max | Unit |
| V BOR4 | Brownout reset threshold 4 | V rising DD | 2.80 | 2.91 | 3.00 | V |
|  |  | V falling DD | 2.70 | 2.81 | 2.90 |  |
| V PVD0 | Programmable voltage detector threshold 0 | V rising DD | 2.05 | 2.15 | 2.22 | V |
|  |  | V falling DD | 1.95 | 2.05 | 2.12 |  |
| V PVD1 | PVD threshold 1 | V rising DD | 2.20 | 2.30 | 2.37 | V |
|  |  | V falling DD | 2.10 | 2.20 | 2.27 |  |
| V PVD2 | PVD threshold 2 | V rising DD | 2.35 | 2.46 | 2.54 | V |
|  |  | V falling DD | 2.25 | 2.36 | 2.44 |  |
| V PVD3 | PVD threshold 3 | V rising DD | 2.50 | 2.62 | 2.70 | V |
|  |  | V falling DD | 2.40 | 2.52 | 2.60 |  |
| V PVD4 | PVD threshold 4 | V rising DD | 2.65 | 2.74 | 2.87 | V |
|  |  | V falling DD | 2.55 | 2.64 | 2.77 |  |
| V PVD5 | PVD threshold 5 | V rising DD | 2.80 | 2.91 | 3.03 | V |
|  |  | V falling DD | 2.70 | 2.81 | 2.93 |  |
| V PVD6 | PVD threshold 6 | V rising DD | 2.90 | 3.01 | 3.14 | V |
|  |  | V falling DD | 2.80 | 2.91 | 3.04 |  |
| V hyst_POR_PDR | Hysteresis of V and V POR PDR | Hysteresis in continuous mode | - | 20 | - | mV |
|  |  | Hysteresis in other mode | - | 30 | - |  |
| V hyst_BOR_PVD | Hysteresis of V and V BORx PVDx | - | - | 100 | - | mV |
| I (2) DD(BOR_PVD) | BOR and PVD consumption | - | - | 1.1 | 1.6 | µA |
| V REFINT | Internal reference voltage | -40°C < T < 130°C J | 1.182 | 1.212 | 1.232 | V |
| t (1) S_vrefint | ADC sampling time when reading the internal reference voltage | - | 4(2) | - | - | µs |
| t start_vrefint | Start time of reference voltage buffer when ADC is enable | - | - | 8 | 12(2) | µs |
Table 23. Embedded reset and power control block characteristics (continued)
Continuous mode means Run/Sleep modes, or temperature sensor enable in Low-power run/Low-power sleep modes.
5.3.4
Embedded voltage reference
The parameters given in Table 24 are derived from tests performed under the ambient
temperature and supply voltage conditions summarized in Table 21: General operating
conditions.

Table 24. Embedded internal voltage reference
| I DD(VREFINTBUF) | V buffer consumption from REFINT V when converted by ADC DD | - | - | 12.5 | 20(2) | µA |
| ∆V REFINT | Internal reference voltage spread over the temperature range | V = 3 V DD | - | 5 | 7.5(2) | mV |
| T Coeff_vrefint | Temperature coefficient | - | - | 30 | 50(2) | ppm/°C |
| A Coeff | Long term stability | 1000 hours, T = 25 °C | - | 300 | 1000(2) | ppm |
| V DDCoeff | Voltage coefficient | 3.0 V < V < 3.6 V DD | - | 250 | 1200(2) | ppm/V |
| V REFINT_DIV1 | 1/4 reference voltage | - | 24 | 25 | 26 | % V REFINT |
| V REFINT_DIV2 | 1/2 reference voltage |  | 49 | 50 | 51 |  |
| V REFINT_DIV3 | 3/4 reference voltage |  | 74 | 75 | 76 |  |
Table 24. Embedded internal voltage reference (continued)
The shortest sampling time can be determined in the application by multiple iterations.
Figure 15. VREFINT vs. temperature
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
The current consumption is measured as described in Figure 14: Current consumption
measurement scheme.
| Symbol | Parameter | Conditions |  |  | Typ |  |  | Max(1) |  |  | Unit |
|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  | General | f HCLK | Fetch from(2) | 25 °C | 85 °C | 125 °C | 25 °C | 85 °C | 130 °C |  |
| I DD(Run) | Supply current in Run mode | Range 1; PLL enabled; f = f HCLK HSE_bypass (≤16 MHz), f = f HCLK PLLRCLK (>16 MHz); (3) | 64 MHz | Flash memory | 6.3 | 6.4 | 6.8 | 6.7 | 7.0 | 7.7 | mA |
|  |  |  | 56 MHz |  | 5.5 | 5.7 | 5.9 | 5.9 | 6.3 | 6.8 |  |
|  |  |  | 48 MHz |  | 5.0 | 5.1 | 5.4 | 5.2 | 5.7 | 6.3 |  |
|  |  |  | 32 MHz |  | 3.5 | 3.6 | 3.8 | 4.0 | 4.3 | 4.7 |  |
|  |  |  | 24 MHz |  | 2.8 | 2.9 | 3.1 | 3.1 | 3.6 | 4.0 |  |
|  |  |  | 16 MHz |  | 1.8 | 1.9 | 2.1 | 2.1 | 2.5 | 3.0 |  |
|  |  |  | 64 MHz | SRAM | 6.0 | 6.2 | 6.4 | 6.3 | 6.6 | 7.0 |  |
|  |  |  | 56 MHz |  | 5.3 | 5.5 | 5.7 | 5.6 | 5.8 | 6.2 |  |
|  |  |  | 48 MHz |  | 4.7 | 4.8 | 5.0 | 5.0 | 5.2 | 5.6 |  |
|  |  |  | 32 MHz |  | 3.3 | 3.4 | 3.5 | 3.5 | 3.8 | 4.1 |  |
|  |  |  | 24 MHz |  | 2.6 | 2.7 | 2.9 | 2.8 | 3.1 | 3.4 |  |
|  |  |  | 16 MHz |  | 1.7 | 1.7 | 1.9 | 1.9 | 2.1 | 2.7 |  |
|  |  | Range 2; PLL enabled; f = f HCLK HSE_bypass (≤16 MHz), f = f HCLK PLLRCLK (>16 MHz); (3) | 16 MHz | Flash memory | 1.4 | 1.5 | 1.7 | 1.7 | 2.0 | 2.6 |  |
|  |  |  | 8 MHz |  | 0.8 | 0.9 | 1.0 | 1.2 | 1.3 | 1.8 |  |
|  |  |  | 2 MHz |  | 0.3 | 0.3 | 0.5 | 0.5 | 0.8 | 1.4 |  |
|  |  |  | 16 MHz | SRAM | 1.4 | 1.4 | 1.6 | 1.6 | 1.8 | 2.2 |  |
|  |  |  | 8 MHz |  | 0.7 | 0.8 | 1.0 | 1.1 | 1.2 | 1.6 |  |
|  |  |  | 4 MHz |  | 0.4 | 0.5 | 0.6 | 0.7 | 0.9 | 1.5 |  |
|  |  |  | 2 MHz |  | 0.3 | 0.3 | 0.5 | 0.5 | 0.8 | 1.2 |  |
Typical and maximum current consumption
The MCU is placed under the following conditions:
All I/O pins are in analog input mode
All peripherals are disabled except when explicitly mentioned
The flash memory access time is adjusted with the minimum wait states number,
depending on the fHCLK frequency (refer to the table “Number of wait states according
to CPU clock (HCLK) frequency” available in the RM0444 reference manual).
When the peripherals are enabled fPCLK = fHCLK
For flash memory and shared peripherals fPCLK = fHCLK = fHCLKS
Unless otherwise stated, values given in Table 25 through Table 33 are derived from tests
performed under ambient temperature and supply voltage conditions summarized in
Table 21: General operating conditions.

Table 25. Current consumption in Run and Low-power run modes
 at different die temperatures
| Symbol | Parameter | Conditions |  |  | Typ |  |  | Max(1) |  |  | Unit |
|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  | General | f HCLK | Fetch from(2) | 25 °C | 85 °C | 125 °C | 25 °C | 85 °C | 130 °C |  |
| I DD(LPRun) | Supply current in Low-power run mode | PLL disabled; f = f HCLK HSE bypass (> 32 kHz), f = f HCLK LSE bypass (= 32 kHz); (3) | 2 MHz | Flash memory | 220 | 255 | 420 | 530 | 795 | 1255 | µA |
|  |  |  | 1 MHz |  | 105 | 155 | 320 | 505 | 770 | 1200 |  |
|  |  |  | 500 kHz |  | 67 | 105 | 265 | 465 | 700 | 1110 |  |
|  |  |  | 125 kHz |  | 26 | 66 | 230 | 450 | 520 | 1045 |  |
|  |  |  | 32 kHz |  | 17 | 56 | 220 | 375 | 475 | 1035 |  |
|  |  |  | 2 MHz | SRAM | 199 | 231 | 380 | 485 | 700 | 1220 |  |
|  |  |  | 1 MHz |  | 95 | 140 | 290 | 430 | 660 | 1140 |  |
|  |  |  | 500 kHz |  | 61 | 95 | 240 | 365 | 625 | 1100 |  |
|  |  |  | 125 kHz |  | 24 | 59 | 225 | 335 | 440 | 970 |  |
|  |  |  | 32 kHz |  | 15 | 55 | 220 | 325 | 355 | 940 |  |
Table 25. Current consumption in Run and Low-power run modes
 at different die temperatures (continued)
Prefetch and cache enabled when fetching from flash memory. Code compiled with high optimization for space in SRAM.
VDD = 3.0 V for values in Typ columns and 3.6 V for values in Max columns, all peripherals disabled.
| Symbol | Parameter | Conditions |  |  | Typ | Unit | Typ | Unit |
|---|---|---|---|---|---|---|---|---|
|  |  | General | Code | Fetch from(1) | 25 °C |  | 25 °C |  |
| I DD(Run) | Supply current in Run mode | Range 1; f = f = HCLK PLLRCLK 64 MHz; (2) | Reduced code(3) | Flash memory | 6.4 | mA | 100 | μA/MHz |
|  |  |  | Coremark |  | 6.2 |  | 97 |  |
|  |  |  | Dhrystone 2.1 |  | 5.9 |  | 92 |  |
|  |  |  | Fibonacci |  | 4.6 |  | 71 |  |
|  |  |  | While(1) loop |  | 4.6 |  | 71 |  |
|  |  |  | Reduced code(3) | SRAM | 6.2 |  | 96 |  |
|  |  |  | Coremark |  | 6.2 |  | 97 |  |
|  |  |  | Dhrystone 2.1 |  | 6.0 |  | 93 |  |
|  |  |  | Fibonacci |  | 6.2 |  | 96 |  |
|  |  |  | While(1) loop |  | 4.8 |  | 75 |  |
|  |  | Range 2; f = f = HCLK HSI16 16 MHz, PLL disabled, (2) | Reduced code(3) | Flash memory | 1.5 |  | 94 |  |
|  |  |  | Coremark |  | 1.5 |  | 94 |  |
|  |  |  | Dhrystone 2.1 |  | 1.5 |  | 91 |  |
|  |  |  | Fibonacci |  | 1.1 |  | 69 |  |
|  |  |  | While(1) loop |  | 1.1 |  | 69 |  |
|  |  |  | Reduced code(3) | SRAM | 1.5 |  | 91 |  |
|  |  |  | Coremark |  | 1.4 |  | 88 |  |
|  |  |  | Dhrystone 2.1 |  | 1.4 |  | 84 |  |
|  |  |  | Fibonacci |  | 1.5 |  | 91 |  |
|  |  |  | While(1) loop |  | 1.1 |  | 69 |  |
| I DD(LPRun) | Supply current in Low-power run mode | f = f /8 = HCLK HSI16 2 MHz; PLL disabled, (2) | Reduced code(3) | Flash memory | 380 | uA | 190 | uA/MHz |
|  |  |  | Coremark |  | 395 |  | 198 |  |
|  |  |  | Dhrystone 2.1 |  | 405 |  | 203 |  |
|  |  |  | Fibonacci |  | 385 |  | 193 |  |
|  |  |  | While(1) loop |  | 400 |  | 200 |  |
|  |  |  | Reduced code(3) | SRAM | 250 |  | 125 |  |
|  |  |  | Coremark |  | 245 |  | 123 |  |
|  |  |  | Dhrystone 2.1 |  | 240 |  | 120 |  |
|  |  |  | Fibonacci |  | 250 |  | 125 |  |
|  |  |  | While(1) loop |  | 230 |  | 115 |  |

Table 26. Typical current consumption in Run and Low-power run modes,
depending on code executed
Prefetch and cache enabled when fetching from flash memory. Code compiled with high optimization for space in SRAM.
VDD = 3.3 V, all peripherals disabled, cache enabled, prefetch disabled for execution in flash memory and enabled in SRAM
| Symbol | Parameter | Conditions |  |  | Typ |  |  | Max(1) |  |  | Unit |
|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  | General | Voltage scaling | f HCLK | 25 °C | 85 °C | 125 °C | 25 °C | 85 °C | 130 °C |  |
| I DD(Sleep) | Supply current in Sleep mode | Flash memory enabled; f = f bypass HCLK HSE (≤16 MHz; PLL disabled), f = f HCLK PLLRCLK (>16 MHz; PLL enabled); All peripherals disabled | Range 1 | 64 MHz | 1.8 | 1.9 | 2.1 | 1.8 | 2.1 | 2.9 | mA |
|  |  |  |  | 56 MHz | 1.6 | 1.7 | 1.9 | 1.7 | 1.9 | 2.8 |  |
|  |  |  |  | 48 MHz | 1.4 | 1.5 | 1.7 | 1.6 | 1.7 | 2.7 |  |
|  |  |  |  | 32 MHz | 1.0 | 1.1 | 1.3 | 1.2 | 1.3 | 2.3 |  |
|  |  |  |  | 24 MHz | 0.8 | 0.9 | 1.1 | 1.0 | 1.1 | 1.9 |  |
|  |  |  |  | 16 MHz | 0.5 | 0.6 | 0.8 | 0.6 | 0.7 | 1.7 |  |
|  |  |  | Range 2 | 16 MHz | 0.4 | 0.5 | 0.7 | 0.5 | 0.6 | 1.4 |  |
|  |  |  |  | 8 MHz | 0.3 | 0.3 | 0.5 | 0.3 | 0.5 | 1.2 |  |
|  |  |  |  | 2 MHz | 0.1 | 0.2 | 0.4 | 0.2 | 0.4 | 1.1 |  |
| I DD(LPSleep) | Supply current in Low-power sleep mode | Flash memory disabled; PLL disabled; f = f bypass (> 32 kHz), HCLK HSE f = f bypass (= 32 kHz); HCLK LSE All peripherals disabled |  | 2 MHz | 60 | 99 | 265 | 150 | 360 | 1110 | µA |
|  |  |  |  | 1 MHz | 33 | 75 | 240 | 130 | 330 | 1010 |  |
|  |  |  |  | 500 kHz | 25 | 64 | 230 | 125 | 250 | 870 |  |
|  |  |  |  | 125 kHz | 16 | 55 | 220 | 110 | 235 | 715 |  |
|  |  |  |  | 32 kHz | 14 | 53 | 215 | 110 | 225 | 645 |  |
| Symbol | Parameter | Conditions |  | Typ |  |  | Max(1) |  |  | Unit |
|---|---|---|---|---|---|---|---|---|---|---|
|  |  | HSI kernel | V DD | 25°C | 85°C | 125°C | 25°C | 85°C | 130°C |  |
| I DD(Stop 0) | Supply current in Stop 0 mode | Enabled | 1.8 V | 275 | 305 | 430 | 330 | 425 | 750 | µA |
|  |  |  | 2.4 V | 280 | 310 | 435 | 330 | 450 | 850 |  |
|  |  |  | 3 V | 280 | 315 | 435 | 350 | 490 | 950 |  |
|  |  |  | 3.6 V | 285 | 315 | 440 | 375 | 500 | 1020 |  |
|  |  | Disabled | 1.8 V | 95 | 140 | 270 | 120 | 180 | 490 |  |
|  |  |  | 2.4 V | 100 | 145 | 275 | 125 | 220 | 610 |  |
|  |  |  | 3 V | 100 | 145 | 280 | 125 | 240 | 720 |  |
|  |  |  | 3.6 V | 105 | 150 | 285 | 130 | 250 | 840 |  |
Reduced code used for characterization results provided in Table 25.

Table 27. Current consumption in Sleep and Low-power sleep modes

Table 28. Current consumption in Stop 0 mode
| Symbol | Parameter | Conditions |  |  | Typ |  |  | Max(1) |  |  | Unit |
|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  | Flash memory | RTC(2) | V DD | 25°C | 85°C | 125°C | 25°C | 85°C | 130°C |  |
| I DD(Stop 1) | Supply current in Stop 1 mode | Not powered | Disabled | 1.8 V | 3.2 | 32 | 150 | 8 | 100 | 480 | µA |
|  |  |  |  | 2.4 V | 3.3 | 32 | 150 | 10 | 120 | 535 |  |
|  |  |  |  | 3 V | 3.4 | 33 | 155 | 15 | 135 | 620 |  |
|  |  |  |  | 3.6 V | 3.8 | 33 | 155 | 18 | 140 | 705 |  |
|  |  |  | Enabled | 1.8 V | 3.4 | 32 | 150 | 9 | 100 | 480 |  |
|  |  |  |  | 2.4 V | 3.7 | 32 | 155 | 11 | 120 | 540 |  |
|  |  |  |  | 3 V | 4.0 | 33 | 155 | 16 | 140 | 630 |  |
|  |  |  |  | 3.6 V | 4.4 | 34 | 160 | 20 | 145 | 720 |  |
|  |  | Powered | Disabled | 1.8 V | 6.9 | 36 | 155 | 12 | 100 | 575 |  |
|  |  |  |  | 2.4 V | 7.3 | 36 | 160 | 14 | 110 | 600 |  |
|  |  |  |  | 3 V | 7.3 | 37 | 160 | 18 | 120 | 645 |  |
|  |  |  |  | 3.6 V | 7.8 | 38 | 160 | 23 | 135 | 665 |  |
| Symbol | Parameter | Conditions |  | Typ |  |  | Max(1) |  |  | Unit |
|---|---|---|---|---|---|---|---|---|---|---|
|  |  | General | V DD | 25°C | 85°C | 125°C | 25°C | 85°C | 130°C |  |
| I DD(Standby) | Supply current in Standby mode(2) | RTC disabled | 1.8 V | 0.07 | 1.7 | 6.7 | 0.7 | 9 | 34 | µA |
|  |  |  | 2.4 V | 0.13 | 2.1 | 8.1 | 0.8 | 12 | 38 |  |
|  |  |  | 3.0 V | 0.20 | 2.5 | 10.0 | 0.9 | 14 | 46 |  |
|  |  |  | 3.6 V | 0.34 | 3.0 | 12.0 | 1.0 | 16 | 55 |  |
|  |  | RTC enabled, clocked by LSI; | 1.8 V | 0.35 | 2.0 | 7.0 | 0.8 | 10 | 35 |  |
|  |  |  | 2.4 V | 0.49 | 2.4 | 8.4 | 1.0 | 12 | 40 |  |
|  |  |  | 3.0 V | 0.66 | 2.9 | 10.5 | 1.3 | 15 | 47 |  |
|  |  |  | 3.6 V | 0.90 | 3.5 | 12.5 | 2.2 | 18 | 56 |  |
|  |  | IWDG enabled, clocked by LSI | 1.8 V | 0.26 | 1.9 | 6.8 | 0.8 | 10 | 34 |  |
|  |  |  | 2.4 V | 0.37 | 2.3 | 8.3 | 1.0 | 12 | 39 |  |
|  |  |  | 3.0 V | 0.49 | 2.7 | 10.3 | 1.4 | 15 | 45 |  |
|  |  |  | 3.6 V | 0.69 | 3.3 | 12.3 | 2.1 | 18 | 52 |  |
|  |  | ENB_ULP = 0 | 1.8 V | 0.70 | 1.6 | 6.6 | - | - | - |  |
|  |  |  | 2.4 V | 0.89 | 2.0 | 8.0 | - | - | - |  |
|  |  |  | 3.0 V | 1.10 | 2.4 | 9.8 | - | - | - |  |
|  |  |  | 3.6 V | 1.30 | 2.9 | 11.8 | - | - | - |  |

Table 29. Current consumption in Stop 1 mode
Clocked by LSI

Table 30. Current consumption in Standby mode
| Symbol | Parameter | Conditions |  | Typ |  |  | Max(1) |  |  | Unit |
|---|---|---|---|---|---|---|---|---|---|---|
|  |  | General | V DD | 25°C | 85°C | 125°C | 25°C | 85°C | 130°C |  |
| ∆I DD(SRAM) | Extra supply current to retain SRAM content(3) | SRAM retention enabled | 1.8 V | 0.49 | 3.0 | 14.8 | 0.6 | 16 | 58 | µA |
|  |  |  | 2.4 V | 0.57 | 3.1 | 14.9 | 1.1 | 17 | 63 |  |
|  |  |  | 3.0 V | 0.67 | 3.2 | 15.0 | 1.5 | 17 | 67 |  |
|  |  |  | 3.6 V | 0.77 | 3.3 | 15.0 | 1.9 | 18 | 71 |  |
| Symbol | Parameter | Conditions |  | Typ |  |  | Max(1) |  |  | Unit |
|---|---|---|---|---|---|---|---|---|---|---|
|  |  | RTC | V DD | 25 °C | 85 °C | 125 °C | 25 °C | 85 °C | 130 °C |  |
| I DD(Shutdown) | Supply current in Shutdown mode | Disabled | 1.8 V | 17 | 515 | 4500 | 250 | 3000 | 32600 | nA |
|  |  |  | 2.4 V | 23 | 600 | 5150 | 450 | 3500 | 33600 |  |
|  |  |  | 3.0 V | 33 | 730 | 6450 | 1075 | 4250 | 37400 |  |
|  |  |  | 3.6 V | 53 | 940 | 7700 | 1250 | 5300 | 43600 |  |
|  |  | Enabled, clocked by LSE bypass at 32.768 kHz | 1.8 V | 205 | 710 | 4700 | 900 | 4500 | 27300 |  |
|  |  |  | 2.4 V | 300 | 890 | 5500 | 1550 | 5500 | 34800 |  |
|  |  |  | 3.0 V | 420 | 1150 | 6800 | 2475 | 6000 | 40900 |  |
|  |  |  | 3.6 V | 565 | 1450 | 8100 | 3250 | 7000 | 48500 |  |
| Symbol | Parameter | Conditions |  | Typ |  |  | Unit |
|---|---|---|---|---|---|---|---|
|  |  | RTC | V DD | 25°C | 85°C | 125°C |  |
| I DD(VBAT) | Supply current in VBAT mode | Enabled, clocked by LSE bypass at 32.768 kHz | 1.8 V | 165 | 170 | 620 | nA |
|  |  |  | 2.4 V | 260 | 355 | 970 |  |
|  |  |  | 3.0 V | 365 | 475 | 1200 |  |
|  |  |  | 3.6 V | 505 | 655 | 2070 |  |
|  |  | Enabled, clocked by LSE crystal at 32.768 kHz | 1.8 V | 290 | 390 | 960 |  |
|  |  |  | 2.4 V | 370 | 480 | 1150 |  |
|  |  |  | 3.0 V | 470 | 600 | 1650 |  |
|  |  |  | 3.6 V | 600 | 815 | 2250 |  |
|  |  | Disabled | 1.8 V | 1 | 80 | 660 |  |
|  |  |  | 2.4 V | 2 | 90 | 750 |  |
|  |  |  | 3.0 V | 2 | 105 | 1200 |  |
|  |  |  | 3.6 V | 6 | 200 | 1700 |  |
Table 30. Current consumption in Standby mode (continued)
Without SRAM retention and with ULPEN bit set
To be added to IDD(Standby) as appropriate

Table 31. Current consumption in Shutdown mode

Table 32. Current consumption in VBAT mode
I/O system current consumption
The current consumption of the I/O system has two components: static and dynamic.
I/O static current consumption
All the I/Os used with internal or external pull-up or pull-down resistor generate current
consumption when the pin is externally or internally tied low or high, respectively. The value
of this current consumption can be simply computed by using the pull-up/pull-down resistor
values. For internal pull-up/pull-down resistors, the indicative values are given in Table 51:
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
Table 33: Current consumption of peripherals), the I/Os used by an application also
contribute to the current consumption. When an I/O pin switches, it uses the current from
the I/O supply voltage to supply the I/O pin circuitry and to charge/discharge the capacitive
load (internal and external) connected to the pin:
where
ISW is the current sunk by a switching I/O to charge/discharge the capacitive load
VDDIO1 is the I/O supply voltage
fSW is the I/O switching frequency
C is the total capacitance seen by the I/O pin: C = CINT+ CEXT + CS
CS is the PCB board capacitance including the pad pin.
The test pin is configured in push-pull output mode and is toggled by software at a fixed
frequency.
ISW
VDDIO1
fSW
C
×
×
=

| Peripheral | Bus | Consumption in µA/MHz |  |  |
|---|---|---|---|---|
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
| SYSCFG/VREFBUF/COMP | APB | 0.4 | 0.4 | 0.3 |
| WWDG | APB | 0.4 | 0.3 | 0.5 |
| TIM1 | APB | 7.3 | 6.1 | 6.5 |
| TIM2 | APB | 4.7 | 3.8 | 5.0 |
| TIM3 | APB | 3.6 | 3.0 | 2.5 |
| TIM6 | APB | 0.7 | 0.6 | 0.5 |
| TIM7 | APB | 0.7 | 0.7 | 1.0 |
| TIM14 | APB | 1.5 | 1.2 | 1.5 |
| TIM15 | APB | 4.0 | 3.3 | 3.0 |
| TIM16 | APB | 2.3 | 2.0 | 2.0 |
On-chip peripheral current consumption
The current consumption of the on-chip peripherals is given in the following table. The MCU
is placed under the following conditions:
All I/O pins are in Analog mode
The given value is calculated by measuring the difference of the current consumptions:
–
when the peripheral is clocked on
–
when the peripheral is clocked off
Ambient operating temperature and supply voltage conditions summarized in Table 18:
Voltage characteristics
The power consumption of the digital part of the on-chip peripherals is given in the
following table. The power consumption of the analog part of the peripherals (where
applicable) is indicated in each related section of the datasheet.

Table 33. Current consumption of peripherals
| Peripheral | Bus | Consumption in µA/MHz |  |  |
|---|---|---|---|---|
|  |  | Range 1 | Range 2 | Low-power run and sleep |
| TIM17 | APB | 0.7 | 0.7 | 0.5 |
| LPTIM1 | APB | 3.2 | 2.7 | 3.0 |
| LPTIM2 | APB | 3.1 | 2.5 | 3.0 |
| I2C1 | APB | 3.8 | 3.1 | 3.5 |
| I2C2 | APB | 0.7 | 0.6 | 1.0 |
| SPI2 | APB | 1.5 | 1.2 | 1.0 |
| USART1 | APB | 7.2 | 6.0 | 6.5 |
| USART2 | APB | 7.2 | 6.0 | 6.0 |
| USART3 | APB | 2.0 | 1.7 | 2.0 |
| USART4 | APB | 2.0 | 1.7 | 2.0 |
| LPUART1 | APB | 4.3 | 3.5 | 4.0 |
| CEC | APB | 0.4 | 0.3 | 0.5 |
| UCPD1 | APB | 4.0 | 7.7 | NA(2) |
| UCPD2 | APB | 4.0 | 7.7 | NA(2) |
| ADC | APB | 2.0 | 1.7 | 2.0 |
| DAC | APB | 2.2 | 1.8 | 2.0 |
| t WUSLEEP | Wakeup time from Sleep to Run mode | - | 11 | 11 | CPU cycles |
| t WULPSLEEP | Wakeup time from Low-power sleep mode | Transiting to Low-power-run-mode execution in flash memory not powered in Low-power sleep mode; HCLK = HSI16 / 8 = 2 MHz | 11 | 14 | CPU cycles |
Table 33. Current consumption of peripherals (continued)
The AHB to APB Bridge is automatically active when at least one peripheral is ON on the APB.
UCPDx are always clocked by HSI16.
5.3.6
Wakeup time from low-power modes and voltage scaling
transition times
The wakeup times given in Table 34 are the latency between the event and the execution of
the first user instruction.

Table 34. Low-power mode wakeup times(1)
| t WUSTOP0 | Wakeup time from Stop 0 | Transiting to Run-mode execution in flash memory not powered in Stop 0 mode; HCLK = HSI16 = 16 MHz; Regulator in Range 1 or Range 2 | 5.6 | 6 | µs |
|  |  | Transiting to Run-mode execution in SRAM or in flash memory powered in Stop 0 mode; HCLK = HSI16 = 16 MHz; Regulator in Range 1 or Range 2 | 2 | 2.4 |  |
| t WUSTOP1 | Wakeup time from Stop 1 | Transiting to Run-mode execution in flash memory not powered in Stop 1 mode; HCLK = HSI16 = 16 MHz; Regulator in Range 1 or Range 2 | 9.0 | 11.2 | µs |
|  |  | Transiting to Run-mode execution in SRAM or in flash memory powered in Stop 1 mode; HCLK = HSI16 = 16 MHz; Regulator in Range 1 or Range 2 | 5 | 7.5 |  |
|  |  | Transiting to Low-power-run-mode execution in flash memory not powered in Stop 1 mode; HCLK = HSI16/8 = 2 MHz; Regulator in low-power mode (LPR = 1 in PWR_CR1) | 22 | 25.3 |  |
|  |  | Transiting to Low-power-run-mode execution in SRAM or in flash memory powered in Stop 1 mode; HCLK = HSI16 / 8 = 2 MHz; Regulator in low-power mode (LPR = 1 in PWR_CR1) | 18 | 23.5 |  |
| t WUSTBY | Wakeup time from Standby mode | Transiting to Run mode; HCLK = HSI16 = 16 MHz; Regulator in Range 1 | 14.5 | 30 | µs |
| t WUSHDN | Wakeup time from Shutdown mode | Transiting to Run mode; HCLK = HSI16 = 16 MHz; Regulator in Range 1 | 258 | 340 | µs |
| t WULPRUN | Wakeup time from Low-power run mode(2) | Transiting to Run mode; HSISYS = HSI16/8 = 2 MHz | 5 | 7 | µs |
| t VOST | Transition times between regulator Range 1 and Range 2(2) | HSISYS = HSI16 | 20 | 40 | µs |
Table 34. Low-power mode wakeup times(1) (continued)
Time until REGLPF flag is cleared in PWR_SR2.

Table 35. Regulator mode transition times(1)
Time until VOSF flag is cleared in PWR_SR2.
| t WULPUART | Wakeup time needed to calculate the maximum LPUART baud rate allowing to wakeup up from Stop mode when LPUART clock source is HSI16 | Stop mode 0 | - | 1.7 | µs |
|  |  | Stop mode 1 | - | 8.5 |  |
| f HSE_ext | User external clock source frequency | Voltage scaling Range 1 | - | 8 | 48 | MHz |
|  |  | Voltage scaling Range 2 | - | 8 | 26 |  |
| V HSEH | OSC_IN input pin high level voltage | - | 0.7 V DDIO1 | - | V DDIO1 | V |
| V HSEL | OSC_IN input pin low level voltage | - | V SS | - | 0.3 V DDIO1 | V |
| t w(HSEH) t w(HSEL) | OSC_IN high or low time | Voltage scaling Range 1 | 7 | - | - | ns |
|  |  | Voltage scaling Range 2 | 18 | - | - |  |

Table 36. Wakeup time using LPUART(1)
5.3.7
External clock source characteristics
High-speed external user clock generated from an external source
In bypass mode the HSE oscillator is switched off and the input pin is a standard GPIO.
The external clock signal has to respect the I/O characteristics in Section 5.3.14. See
Figure 16 for recommended clock input waveform.

Table 37. High-speed external user clock characteristics(1)
Figure 16. High-speed external clock source AC timing diagram
tw(HSEH)
VHSEH
90%
10%
VHSEL
t
tr(HSE)
tf(HSE)
tw(HSEL)
THSE
MS19214V2
| f LSE_ext | User external clock source frequency | - | - | 32.768 | 1000 | kHz |
| V LSEH | OSC32_IN input pin high level voltage | - | 0.7 V DDIO1 | - | V DDIO1 | V |
| V LSEL | OSC32_IN input pin low level voltage | - | V SS | - | 0.3 V DDIO1 | V |
| t w(LSEH) t w(LSEL) | OSC32_IN high or low time | - | 250 | - | - | ns |
| Symbol | Parameter | Conditions(2) | Min | Typ | Max | Unit |
| f OSC_IN | Oscillator frequency | - | 4 | 8 | 48 | MHz |
| R F | Feedback resistor | - | - | 200 | - | kΩ |
Low-speed external user clock generated from an external source
In bypass mode the LSE oscillator is switched off and the input pin is a standard GPIO.
The external clock signal has to respect the I/O characteristics in Section 5.3.14. See
Figure 17 for recommended clock input waveform.

Table 38. Low-speed external user clock characteristics(1)
Figure 17. Low-speed external clock source AC timing diagram
tw(LSEH)
VLSEH
90%
10%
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
simulation results obtained with typical external components specified in Table 39. In the
application, the resonator and the load capacitors have to be placed as close as possible to
the oscillator pins in order to minimize output distortion and startup stabilization time. Refer
to the crystal resonator manufacturer for more details on the resonator characteristics
(frequency, package, accuracy).

Table 39. HSE oscillator characteristics(1)
| Symbol | Parameter | Conditions(2) | Min | Typ | Max | Unit |
| I DD(HSE) | HSE current consumption | During startup(3) | - | - | 5.5 | mA |
|  |  | V = 3 V, DD Rm = 30 Ω, CL = 10 pF@8 MHz | - | 0.44 | - |  |
|  |  | V = 3 V, DD Rm = 45 Ω, CL = 10 pF@8 MHz | - | 0.45 | - |  |
|  |  | V = 3 V, DD Rm = 30 Ω, CL = 5 pF@48 MHz | - | 0.68 | - |  |
|  |  | V = 3 V, DD Rm = 30 Ω, CL = 10 pF@48 MHz | - | 0.94 | - |  |
|  |  | V = 3 V, DD Rm = 30 Ω, CL = 20 pF@48 MHz | - | 1.77 | - |  |
| G m | Maximum critical crystal transconductance | Startup | - | - | 1.5 | mA/V |
| t (4) SU(HSE) | Startup time | V is stabilized DD | - | 2 | - | ms |
Table 39. HSE oscillator characteristics(1) (continued)
Resonator characteristics given by the crystal/ceramic resonator manufacturer.
This consumption level occurs during the first 2/3 of the tSU(HSE) startup time
4.
tSU(HSE) is the startup time measured from the moment it is enabled (by software) to a stabilized 8 MHz oscillation is
reached. This value is measured for a standard crystal resonator and it can vary significantly with the crystal manufacturer
For CL1 and CL2, it is recommended to use high-quality external ceramic capacitors in the
5 pF to 20 pF range (typ.), designed for high-frequency applications, and selected to match
the requirements of the crystal or resonator (see Figure 18). CL1 and CL2 are usually the
same size. The crystal manufacturer typically specifies a load capacitance which is the
series combination of CL1 and CL2. PCB and MCU pin capacitance must be included (10 pF
can be used as a rough estimate of the combined pin and board capacitance) when sizing
CL1 and CL2.
Note:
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
Figure 18. Typical application with an 8 MHz crystal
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
obtained with typical external components specified in Table 40. In the application, the
resonator and the load capacitors have to be placed as close as possible to the oscillator
pins in order to minimize output distortion and startup stabilization time. Refer to the crystal
resonator manufacturer for more details on the resonator characteristics (frequency,
package, accuracy).

Table 40. LSE oscillator characteristics (fLSE = 32.768 kHz)(1)
Refer to the note and caution paragraphs below the table, and to the application note AN2867 “Oscillator design guide for
ST microcontrollers”.
| f HSI16 | HSI16 Frequency | V =3.0 V, T =30 °C DD A | 15.88 | - | 16.08 | MHz |
| ∆ Temp(HSI16) | HSI16 oscillator frequency drift over temperature | T = 0 to 85 °C A | -1 | - | 1 | % |
|  |  | T = -40 to 125 °C A | -2 | - | 1.5 | % |
| ∆ VDD(HSI16) | HSI16 oscillator frequency drift over V DD | V =1.62 V to 3.6 V DD | -0.1 | - | 0.05 | % |
| TRIM | HSI16 frequency user trimming step | From code 127 to 128 | -8 | -6 | -4 | % |
|  |  | From code 63 to 64 From code 191 to 192 | -5.8 | -3.8 | -1.8 |  |
|  |  | For all other code increments | 0.2 | 0.3 | 0.4 |  |
| D (2) HSI16 | Duty Cycle | - | 45 | - | 55 | % |
| t (2) su(HSI16) | HSI16 oscillator start-up time | - | - | 0.8 | 1.2 | μs |
 tSU(LSE) is the startup time measured from the moment it is enabled (by software) to a stabilized 32.768 kHz oscillation is
reached. This value is measured for a standard crystal and it can vary significantly with the crystal manufacturer
Note:
For information on selecting the crystal, refer to the application note AN2867 “Oscillator
design guide for ST microcontrollers” available from the ST website www.st.com.
Figure 19. Typical application with a 32.768 kHz crystal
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
Note:
An external resistor is not required between OSC32_IN and OSC32_OUT and it is forbidden
to add one.
5.3.8
Internal clock source characteristics
The parameters given in Table 41 are derived from tests performed under ambient
temperature and supply voltage conditions summarized in Table 21: General operating
conditions. The provided curves are characterization results, not tested in production.
High-speed internal (HSI16) RC oscillator

Table 41. HSI16 oscillator characteristics(1)
| t (2) stab(HSI16) | HSI16 oscillator stabilization time | - | - | 3 | 5 | μs |
| I (2) DD(HSI16) | HSI16 oscillator power consumption | - | - | 155 | 190 | μA |
| f LSI | LSI frequency | V = 3.0 V, T = 30 °C DD A | 31.04 | - | 32.96 | kHz |
|  |  | V = 1.62 V to 3.6 V, T = -40 to DD A 125 °C | 29.5 | - | 34 |  |
| t (2) SU(LSI) | LSI oscillator start-up time | - | - | 80 | 130 | μs |
| t (2) STAB(LSI) | LSI oscillator stabilization time | 5% of final frequency | - | 125 | 180 | μs |
| I (2) DD(LSI) | LSI oscillator power consumption | - | - | 110 | 180 | nA |
Table 41. HSI16 oscillator characteristics(1) (continued)
Figure 20. HSI16 frequency vs. temperature
MHz
16.4
+2 %
16.3
+1.5 %
16.2
+1 %
16.1
16
15.9
-1 %
15.8
-1.5 %
15.7
-2 %
15.6
-40
-20
0
20
40
60
80
100
120
°C
Mean
min
max
MSv39299V2
Low-speed internal (LSI) RC oscillator

Table 42. LSI oscillator characteristics(1)
| f PLL_IN | PLL input clock frequency(2) | - | 2.66 | - | 16 | MHz |
| D PLL_IN | PLL input clock duty cycle | - | 45 | - | 55 | % |
| f PLL_P_OUT | PLL multiplier output clock P | Voltage scaling Range 1 | 3.09 | - | 122 | MHz |
|  |  | Voltage scaling Range 2 | 3.09 | - | 40 |  |
| f PLL_Q_OUT | PLL multiplier output clock Q | Voltage scaling Range 1 | 12 | - | 128 | MHz |
|  |  | Voltage scaling Range 2 | 12 | - | 33 |  |
| f PLL_R_OUT | PLL multiplier output clock R | Voltage scaling Range 1 | 12 | - | 64 | MHz |
|  |  | Voltage scaling Range 2 | 12 | - | 16 |  |
| f VCO_OUT | PLL VCO output | Voltage scaling Range 1 | 96 | - | 344 | MHz |
|  |  | Voltage scaling Range 2 | 96 | - | 128 |  |
| t LOCK | PLL lock time | - | - | 15 | 40 | μs |
| Jitter | RMS cycle-to-cycle jitter | System clock 56 MHz | - | 50 | - | ±ps |
|  | RMS period jitter |  | - | 40 | - |  |
| I DD(PLL) | PLL power consumption on V (1) DD | VCO freq = 96 MHz | - | 200 | 260 | μA |
|  |  | VCO freq = 192 MHz | - | 300 | 380 |  |
|  |  | VCO freq = 344 MHz | - | 520 | 650 |  |
| t prog | 64-bit programming time | - | 85 | 125 | µs |
| t prog_row | Row (32 double word) programming time | Normal programming | 2.7 | 4.6 | ms |
|  |  | Fast programming | 1.7 | 2.8 |  |
| t prog_page | Page (2 Kbyte) programming time | Normal programming | 21.8 | 36.6 | ms |
|  |  | Fast programming | 13.7 | 22.4 |  |
| t ERASE | Page (2 Kbyte) erase time | - | 22.0 | 40.0 | ms |
| t prog_bank | Bank (128 Kbyte(2)) programming time | Normal programming | 1.4 | 2.4 | s |
|  |  | Fast programming | 0.9 | 1.4 |  |
| t ME | Mass erase time | - | 22.1 | 40.1 | ms |
5.3.9
PLL characteristics
The parameters given in Table 43 are derived from tests performed under temperature and
VDD supply voltage conditions summarized in Table 21: General operating conditions.

Table 43. PLL characteristics(1)
Make sure to use the appropriate division factor M to obtain the specified PLL input clock values.
5.3.10
Flash memory characteristics

Table 44. Flash memory characteristics(1)
| I DD(FlashA) | Average consumption from V DD | Programming | 3 | - | mA |
|  |  | Page erase | 3 | - |  |
|  |  | Mass erase | 3 | - |  |
| I DD(FlashP) | Maximum current (peak) | Programming, 2 µs peak duration | 7 | - | mA |
|  |  | Erase, 41 µs peak duration | 7 | - |  |
| Symbol | Parameter | Conditions | Min(1) | Unit |
|---|---|---|---|---|
| N END | Endurance | T = -40 to +105 °C A | 10 | kcycles |
| t RET | Data retention | 1 kcycle(2) at T = 85 °C A | 30 | Years |
|  |  | 1 kcycle(2) at T = 105 °C A | 15 |  |
|  |  | 1 kcycle(2) at T = 125 °C A | 7 |  |
|  |  | 10 kcycles(2) at T = 55 °C A | 30 |  |
|  |  | 10 kcycles(2) at T = 85 °C A | 15 |  |
|  |  | 10 kcycles(2) at T = 105 °C A | 10 |  |
Table 44. Flash memory characteristics(1) (continued)
Values provided also apply to devices with less flash memory than one 128 Kbyte bank

Table 45. Flash memory endurance and data retention
Evaluated by characterization. Not tested in production.
Cycling performed over the whole temperature range.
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
The test results are given in Table 46. They are based on the EMS levels and classes
defined in application note AN1709.
| Symbol | Parameter | Conditions | Level/ Class |
| V FESD | Voltage limits to be applied on any I/O pin to induce a functional disturbance | V = 3.3 V, T = +25 °C, DD A f = 64 MHz, LQFP64, HCLK conforming to IEC 61000-4-2 | 2B |
| V EFTB | Fast transient voltage burst limits to be applied through 100 pF on V and V pins to induce a DD SS functional disturbance | V = 3.3 V, T = +25 °C, DD A f = 64 MHz, LQFP64, HCLK conforming to IEC 61000-4-4 | 5A |
| Symbol | Parameter | Conditions | Monitored frequency band | Value | Unit |
| S EMI | Peak(1) | f = 8 MHz HSE f = 64 MHz HCLK V = 3.6 V, T = 25 °C, DD A LQFP64 package compliant with IEC 61967-2 | 0.1 MHz to 30 MHz | 7 | dBµV |
|  |  |  | 30 MHz to 130 MHz | -1 |  |
|  |  |  | 130 MHz to 1 GHz | 8 |  |
|  |  |  | 1 GHz to 2 GHz | 7 |  |
|  | Level(2) |  | 0.1 MHz to 2 GHz | 2.5 | - |

Table 46. EMS characteristics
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

Table 47. EMI characteristics
Refer to AN1709 “EMI radiated test” section.
| Symbol | Ratings | Conditions | Class | Maximum value(1) | Unit |
| V ESD(HBM) | Electrostatic discharge voltage (human body model) | T = +25 °C, conforming to A ANSI/ESDA/JEDEC JS-001 | 2 | 2000 | V |
| V ESD(CDM) | Electrostatic discharge voltage (charge device model) | T = +25 °C, conforming to A ANSI/ESDA/JEDEC JS-002 | C2a | 500 | V |
| Symbol | Parameter | Conditions | Class |
| LU | Static latch-up class | T = +125 °C conforming to JESD78 A | II Level A |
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

Table 48. ESD absolute maximum ratings
Static latch-up
Two complementary static tests are required on six parts to assess the latch-up
performance:
A supply overvoltage is applied to each power supply pin.
A current is injected to each input, output and configurable I/O pin.
These tests are compliant with EIA/JESD 78A IC latch-up standard.

Table 49. Electrical sensitivity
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
| Symbol | Description |  | Functional susceptibility |  | Unit |
|  |  |  | Negative injection | Positive injection |  |
| I INJ | Injected current on pin | All except PA4, PA5, PA6, PB0, PB3, and PC0 | -5 | N/A | mA |
|  |  | PA4, PA5 | -5 | 0 | mA |
|  |  | PA6, PB0, PB3, and PC0 | 0 | N/A | mA |
The failure is indicated by an out-of-range parameter: ADC error above a certain limit
(higher than 5 LSB TUE), induced leakage current on adjacent pins out of conventional
limits (-5 µA/+0 µA range) or other functional failure (for example reset occurrence or
oscillator frequency deviation).
Negative induced leakage current is caused by negative injection and positive induced
leakage current is caused by positive injection.

Table 50. I/O current injection susceptibility(1)
| Symbol | Parameter | Conditions |  | Min | Typ | Max | Unit |
|---|---|---|---|---|---|---|---|
| V (1) IL | I/O input low level voltage | All except FT_c | 1.62 V < V < 3.6 V DDIO1 | - | - | 0.3 x V DDIO1 (2) | V |
|  |  |  |  |  |  | 0.39 x V DDIO1 - 0.06 (3) |  |
|  |  | FT_c | 2.7 V < V < 3.6 V DDIO1 | - | - | 0.3 x V DDIO1 |  |
|  |  |  | 1.62 V < V < 2.7 V DDIO1 | - | - | 0.25 x V DDIO1 |  |
| V (1) IH | I/O input high level voltage | All except FT_c | 1.62 V < V < 3.6 V DDIO1 | 0.7 x V (2) DDIO1 | - | - | V |
|  |  |  |  | 0.49 x V DDIO1 + 0.26(3) | - | - |  |
|  |  | FT_c | 1.62 V < V < 3.6 V DDIO1 | 0.7 x V DDIO1 | - | 5 |  |
| V (3) hys | I/O input hysteresis | TT_xx, FT_xx, RST | 1.62 V < V < 3.6 V DDIO1 | - | 200 | - | mV |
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
Unless otherwise specified, the parameters given in Table 51 are derived from tests
performed under the conditions summarized in Table 21: General operating conditions. All
I/Os are designed as CMOS- and TTL-compliant.
Note:
For information on GPIO configuration, refer to the application note AN4899 “STM32 GPIO
configuration for hardware settings and low-power consumption” available from the ST
website www.st.com.

Table 51. I/O static characteristics
