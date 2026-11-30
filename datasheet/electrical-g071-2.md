# STM32G071x8/xB — Electrical characteristics (5.3.8+ I/O, ADC, comm timings)
> Источник: ST DS12232 Rev 5, June 2025, гл. 5 Electrical, стр. 82–110
> Ссылка: https://www.st.com/resource/en/datasheet/stm32g071rb.pdf

All I/Os are CMOS- and TTL-compliant (no software configuration required). Their
characteristics cover more than the strict CMOS-technology or TTL parameters, as shown
in Figure 21.
Figure 21. I/O input characteristics
Output driving current
The GPIOs (general purpose input/outputs) can sink or source up to ±8 mA, and up to
±15 mA with relaxed VOL/VOH.
In the user application, the number of I/O pins which can drive current must be limited to
respect the absolute maximum rating specified in Section 5.2:
The sum of the currents sourced by all the I/Os on VDDIO1, plus the maximum
consumption of the MCU sourced on VDD, cannot exceed the absolute maximum rating
IVDD (see Table 18: Voltage characteristics).
The sum of the currents sunk by all the I/Os on VSS, plus the maximum consumption of
the MCU sunk on VSS, cannot exceed the absolute maximum rating IVSS (see Table 18:
Voltage characteristics).
Refer to Figure 21: I/O input characteristics.
Tested in production.
This value represents the pad leakage of the I/O itself. The total product pad leakage is provided by this formula:
ITotal_Ileak_max = 10 µA + [number of I/Os where VIN is applied on the pad] ₓ Ilkg(Max).
5.
Pull-up and pull-down resistors are designed with a true resistance in series with a switchable PMOS/NMOS. This
PMOS/NMOS contribution to the series resistance is minimal (~10% order).
MSv47925V2
1.6
1.8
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
Mandatory
logic level 1 zone
Mandatory
logic level 0 zone
VIHmin = 0.7 VDDIO1          (CMOS standard requirement)
VILmax = 0.3 VDDIO1          (CMOS standard requirement)
Undefined input range
VIHmin = 0.49 VDDIO1 + 0.26
VILmax = 0.39 VDDIO1 - 0.06
VIN (V)
VDDIO1 (V)
TTL standard requirement
TTL standard requirement
Device characteristics
Test thresholds

| Symbol | Parameter | Conditions | Min | Max | Unit |
| V OL | Output low level voltage for an I/O pin | CMOS port(3) |I |= 2 mA for FT_c I/Os IO = 8 mA for other I/Os V ≥ 2.7 V DDIO1 | - | 0.4 | V |
| V OH | Output high level voltage for an I/O pin |  | V - 0.4 DDIO1 | - | V |
| V (4) OL | Output low level voltage for an I/O pin | TTL port(3) |I |= 2 mA for FT_c I/Os IO = 8 mA for other I/Os V ≥ 2.7 V DDIO1 | - | 0.4 | V |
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
Table 21: General operating conditions. All I/Os are CMOS- and TTL-compliant (FT OR TT
unless otherwise specified).

Table 52. Output voltage characteristics(1)(2)
The IIO current sourced or sunk by the device must always respect the absolute maximum rating specified in Table 18:
Voltage characteristics, and the sum of the currents sourced or sunk by all the I/Os (I/O ports and control pins) must always
respect the absolute maximum ratings ΣIIO.
As PC13, PC14 and PC15 are supplied through the power switch, the sum of currents sourced by those I/Os must not
exceed 3 mA.
TTL and CMOS outputs are compatible with JEDEC standards JESD36 and JESD52.
Output buffer timing characteristics
The definition and values of input/output AC characteristics are given in Figure 22 and
Table 53, respectively.
Unless otherwise specified, the parameters given are derived from tests performed under
the ambient temperature and supply voltage conditions summarized in Table 21: General
operating conditions.
| Speed | Symbol | Parameter | Conditions | Min | Max | Unit |
| 00 | f max | Maximum frequency | C=50 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 2 | MHz |
|  |  |  | C=50 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 0.35 |  |
|  |  |  | C=10 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 3 |  |
|  |  |  | C=10 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 0.45 |  |
|  | t/t r f | Output rise and fall time | C=50 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 100 | ns |
|  |  |  | C=50 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 225 |  |
|  |  |  | C=10 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 75 |  |
|  |  |  | C=10 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 150 |  |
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

Table 53. Non-FT_c I/O output timing characteristics(1)(2)
The I/O speed is configured with the OSPEEDRy[1:0] bitfield. The FM+ mode is configured through the SYSCFG_CFGR1
register. Refer to the reference manual RM0444 for the description of the GPIO port configuration.
This value represents the I/O capability but the maximum system frequency is limited to 64 MHz.
The fall time is defined between 70% and 30% of the output waveform, according to I2C specification.
| Speed | Symbol | Parameter | Conditions | Min | Max | Unit |
| 0 | f max | Maximum frequency | C=50 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 2 | MHz |
|  |  |  | C=50 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 1 |  |
|  | t/t r f | Output rise and fall time | C=50 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 170 | ns |
|  |  |  | C=50 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 330 |  |
| 1 | f max | Maximum frequency | C=50 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 10 | MHz |
|  |  |  | C=50 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 5 |  |
|  | t/t r f | Output rise and fall time | C=50 pF, 2.7 V ≤ V ≤ 3.6 V DDIO1 | - | 35 | ns |
|  |  |  | C=50 pF, 1.6 V ≤ V ≤ 2.7 V DDIO1 | - | 65 |  |
| V IL(NRST) | NRST input low level voltage | - | - | - | 0.3 x V DDIO1 | V |
| V IH(NRST) | NRST input high level voltage | - | 0.7 x V DDIO1 | - | - | V |
| V hys(NRST) | NRST Schmitt trigger voltage hysteresis | - | - | 200 | - | mV |

Table 54. FT_c I/O output timing characteristics(1)(2)
The I/O speed is configured using the OSPEEDRy[0] bit. Refer to the reference manual RM0444 for description of the
GPIO port configuration.
Figure 22. I/O AC characteristics definition
90%
10%
50%
50%
10%
90%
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
in Table 21: General operating conditions.

Table 55. NRST pin characteristics(1)
| R PU | Weak pull-up equivalent resistor(2) | V = V IN SS | 25 | 40 | 55 | kΩ |
| V F(NRST) | NRST input filtered pulse | - | - | - | 70 | ns |
| V NF(NRST) | NRST input not filtered pulse | 1.7 V ≤ V ≤ 3.6 V DD | 350 | - | - | ns |
| PLEC | Pulse length to event controller | 20 | - | - | ns |
Table 55. NRST pin characteristics(1) (continued)
The pull-up is designed with a true resistance in series with a switchable PMOS. This PMOS contribution to the series
resistance is minimal (~10% order).
Figure 23. Recommended NRST pin protection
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
level. Otherwise, the device does not exit the power-on reset. This applies to any PF2-NRST configuration
set, the GPIO mode inclusive.
The external capacitor on NRST must be placed as close as possible to the device.
5.3.16
Extended interrupt and event controller input (EXTI) characteristics
The pulse on the interrupt input must equal or exceed the minimum length, to guarantee that
it is detected by the event controller.

Table 56. EXTI input characteristics(1)
| V DD | Supply voltage | 1.62 V | - | 3.6 | V |
| t SU(BOOST) | Booster startup time | - | - | 240 | µs |
| I DD(BOOST) | Booster consumption for 1.62 V ≤ V ≤ 2.0 V DD | - | - | 250 | µA |
|  | Booster consumption for 2.0 V ≤ V ≤ 2.7 V DD | - | - | 500 |  |
|  | Booster consumption for 2.7 V ≤ V ≤ 3.6 V DD | - | - | 900 |  |
| Symbol | Parameter | Conditions(2) | Min | Typ | Max | Unit |
| V DDA | Analog supply voltage | - | 1.62 | - | 3.6 | V |
| V REF+ | Positive reference voltage | V ≥ 2 V DDA | 2 | - | V DDA | V |
|  |  | V < 2 V DDA | V DDA |  |  |  |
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

Table 57. Analog switch booster characteristics(1)
5.3.18
Analog-to-digital converter characteristics
Unless otherwise specified, the parameters given in Table 58 are preliminary values derived
from tests performed under ambient temperature, fPCLK frequency and VDDA supply voltage
conditions summarized in Table 21: General operating conditions.
Note:
It is recommended to perform a calibration after each power-up.

Table 58. ADC characteristics(1)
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
| t s | Sampling time | f = 35 MHz; ADC V > 2V DDA | 0.043 | - | 4.59 | µs |
|  |  |  | 1.5 | - | 160.5 | 1/f ADC |
|  |  | f = 35 MHz; ADC V < 2V DDA | 0.1 | - | 4.59 | µs |
|  |  |  | 3.5 |  | 160.5 | 1/f ADC |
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
Table 58. ADC characteristics(1)  (continued)
I/O analog switch voltage booster must be enabled (BOOSTEN = 1 in the SYSCFG_CFGR1) when VDDA < 2.4 V and
disabled when VDDA ≥ 2.4 V.
This requirement is granted when the incoming clock (PCLK or ADC asynchronous clock) is divided by two or more in the
ADC. For other cases, refer to the reference manual section ADC clock for information on how to fulfill this requirement.
| Resolution | Sampling cycle at 35 MHz | Sampling time at 35 MHz [ns] | Max. R (1)(2) AIN (Ω) |
|---|---|---|---|
| 12 bits | 1.5(3) | 43 | 50 |
|  | 3.5 | 100 | 680 |
|  | 7.5 | 214 | 2200 |
|  | 12.5 | 357 | 4700 |
|  | 19.5 | 557 | 8200 |
|  | 39.5 | 1129 | 15000 |
|  | 79.5 | 2271 | 33000 |
|  | 160.5 | 4586 | 50000 |
| 10 bits | 1.5(3) | 43 | 68 |
|  | 3.5 | 100 | 820 |
|  | 7.5 | 214 | 3300 |
|  | 12.5 | 357 | 5600 |
|  | 19.5 | 557 | 10000 |
|  | 39.5 | 1129 | 22000 |
|  | 79.5 | 2271 | 39000 |
|  | 160.5 | 4586 | 50000 |
| 8 bits | 1.5(3) | 43 | 82 |
|  | 3.5 | 100 | 1500 |
|  | 7.5 | 214 | 3900 |
|  | 12.5 | 357 | 6800 |
|  | 19.5 | 557 | 12000 |
|  | 39.5 | 1129 | 27000 |
|  | 79.5 | 2271 | 50000 |
|  | 160.5 | 4586 | 50000 |
VREF+ is internally connected to VDDA on some packages.Refer to Section 4: Pinouts, pin description and alternate
functions for further details.

Table 59. Maximum ADC RAIN .
| Resolution | Sampling cycle at 35 MHz | Sampling time at 35 MHz [ns] | Max. R (1)(2) AIN (Ω) |
|---|---|---|---|
| 6 bits | 1.5(3) | 43 | 390 |
|  | 3.5 | 100 | 2200 |
|  | 7.5 | 214 | 5600 |
|  | 12.5 | 357 | 10000 |
|  | 19.5 | 557 | 15000 |
|  | 39.5 | 1129 | 33000 |
|  | 79.5 | 2271 | 50000 |
|  | 160.5 | 4586 | 50000 |
| Symbol | Parameter | Conditions(4) | Min | Typ | Max | Unit |
| ET | Total unadjusted error | V = V = 3 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = 25 °C A | - | ±3 | ±4 | LSB |
|  |  | 2 V < V =V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | - | ±3 | ±6.5 |  |
|  |  | 1.65 V < V =V < 3.6 V; DDA REF+ T = entire range A Range 1: f = 35 MHz; f ≤ 2.2 MSps; ADC s Range 2: f = 16 MHz; f ≤ 1.1 MSps; ADC s | - | ±3 | ±7.5 |  |
| EO | Offset error | V = V = 3 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = 25 °C A | - | ±1.5 | ±2 | LSB |
|  |  | 2 V < V = V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | - | ±1.5 | ±4.5 |  |
|  |  | 1.65 V < V =V < 3.6 V; DDA REF+ T = entire range A Range 1: f = 35 MHz; f ≤ 2.2 MSps; ADC s Range 2: f = 16 MHz; f ≤ 1.1 MSps; ADC s | - | ±1.5 | ±5.5 |  |
Table 59. Maximum ADC RAIN . (continued)
I/O analog switch voltage booster must be enabled (BOOSTEN = 1 in the SYSCFG_CFGR1) when VDDA < 2.4 V and
disabled when VDDA ≥ 2.4 V.
Only allowed with VDDA > 2 V

Table 60. ADC accuracy(1)(2)(3)
| Symbol | Parameter | Conditions(4) | Min | Typ | Max | Unit |
| EG | Gain error | V = V = 3 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = 25 °C A | - | ±3 | ±3.5 | LSB |
|  |  | 2 V < V = V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | - | ±3 | ±5 |  |
|  |  | 1.65 V < V = V < 3.6 V; DDA REF+ T = entire range A Range 1: f = 35 MHz; f ≤ 2.2 MSps; ADC s Range 2: f = 16 MHz; f ≤ 1.1 MSps; ADC s | - | ±3 | ±6.5 |  |
| ED | Differential linearity error | V = V = 3 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = 25 °C A | - | ±1.2 | ±1.5 | LSB |
|  |  | 2 V < V = V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | - | ±1.2 | ±1.5 |  |
|  |  | 1.65 V < V = V < 3.6 V; DDA REF+ T = entire range A Range 1: f = 35 MHz; f ≤ 2.2 MSps; ADC s Range 2: f = 16 MHz; f ≤ 1.1 MSps; ADC s | - | ±1.2 | ±1.5 |  |
| EL | Integral linearity error | V = V = 3 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = 25 °C A | - | ±2.5 | ±3 | LSB |
|  |  | 2 V < V = V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | - | ±2.5 | ±3 |  |
|  |  | 1.65 V < V = V < 3.6 V; DDA REF+ T = entire range A Range 1: f = 35 MHz; f ≤ 2.2 MSps; ADC s Range 2: f = 16 MHz; f ≤ 1.1 MSps; ADC s | - | ±2.5 | ±3.5 |  |
| ENOB | Effective number of bits | V = V = 3 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = 25 °C A | 10.1 | 10.2 | - | bit |
|  |  | 2 V < V = V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | 9.6 | 10.2 | - |  |
|  |  | 1.65 V < V = V < 3.6 V; DDA REF+ T = entire range A Range 1: f = 35 MHz; f ≤ 2.2 MSps; ADC s Range 2: f = 16 MHz; f ≤ 1.1 MSps; ADC s | 9.5 | 10.2 | - |  |
Table 60. ADC accuracy(1)(2)(3) (continued)
| Symbol | Parameter | Conditions(4) | Min | Typ | Max | Unit |
| SINAD | Signal-to-noise and distortion ratio | V = V = 3 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = 25 °C A | 62.5 | 63 | - | dB |
|  |  | 2 V < V = V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | 59.5 | 63 | - |  |
|  |  | 1.65 V < V = V < 3.6 V; DDA REF+ T = entire range A Range 1: f = 35 MHz; f ≤ 2.2 MSps; ADC s Range 2: f = 16 MHz; f ≤ 1.1 MSps; ADC s | 59 | 63 | - |  |
| SNR | Signal-to-noise ratio | V = V = 3 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = 25 °C A | 63 | 64 | - | dB |
|  |  | 2 V < V = V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | 60 | 64 | - |  |
|  |  | 1.65 V < V = V < 3.6 V; DDA REF+ T = entire range A Range 1: f = 35 MHz; f ≤ 2.2 MSps; ADC s Range 2: f = 16 MHz; f ≤ 1.1 MSps; ADC s | 60 | 64 | - |  |
| THD | Total harmonic distortion | V = V = 3 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = 25 °C A | - | -74 | -73 | dB |
|  |  | 2 V < V = V < 3.6 V; DDA REF+ f = 35 MHz; f ≤ 2.5 MSps; ADC s T = entire range A | - | -74 | -70 |  |
|  |  | 1.65 V < V = V < 3.6 V; DDA REF+ T = entire range A Range 1: f = 35 MHz; f ≤ 2.2 MSps; ADC s Range 2: f = 16 MHz; f ≤ 1.1 MSps; ADC s | - | -74 | -70 |  |
Table 60. ADC accuracy(1)(2)(3) (continued)
ADC DC accuracy values are measured after internal calibration.
Injecting negative current on any analog input pin significantly reduces the accuracy of A-to-D conversion of signal on
another analog input. It is recommended to add a Schottky diode (pin to ground) to analog pins susceptible to receive
negative current.
I/O analog switch voltage booster enabled (BOOSTEN = 1 in the SYSCFG_CFGR1) when VDDA < 2.4 V and disabled
when VDDA ≥ 2.4 V.
Figure 24. ADC accuracy characteristics
Figure 25. ADC typical connection diagram
Refer to Table 58: ADC characteristics for the values of RAIN and CADC.
Cparasitic represents the capacitance of the PCB (dependent on soldering and PCB layout quality) plus the
pad capacitance (refer to Table 51: I/O static characteristics for the value of the pad capacitance). A high
Cparasitic value downgrades conversion accuracy. To remedy this, fADC should be reduced.
Refer to Table 51: I/O static characteristics for the values of Ilkg.
Refer to Figure 13: Power supply scheme.
General PCB design guidelines
Power supply decoupling should be performed as shown in Figure 13: Power supply
scheme. The 100 nF capacitor should be ceramic (good quality) and it should be placed as
close as possible to the chip.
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

| Symbol | Parameter | Conditions |  | Min | Typ | Max | Unit |
| V DDA | Analog supply voltage for DAC ON | DAC output buffer OFF, DAC_OUT pin not connected (internal connection only) |  | 1.71 | - | 3.6 | V |
|  |  | Other modes |  | 1.80 | - |  |  |
| V REF+ | Positive reference voltage | DAC output buffer OFF, DAC_OUT pin not connected (internal connection only) |  | 1.71 | - | V DDA | V |
|  |  | Other modes |  | 1.80 | - |  |  |
| R L | Resistive load | DAC output buffer ON | connected to V SSA | 5 | - | - | kΩ |
|  |  |  | connected to V DDA | 25 | - | - |  |
| R O | Output Impedance | DAC output buffer OFF |  | 9.6 | 11.7 | 13.8 | kΩ |
| R BON | Output impedance sample and hold mode, output buffer ON | V = 2.7 V DD |  | - | - | 2 | kΩ |
|  |  | V = 2.0 V DD |  | - | - | 3.5 |  |
| R BOFF | Output impedance sample and hold mode, output buffer OFF | V = 2.7 V DD |  | - | - | 16.5 | kΩ |
|  |  | V = 2.0 V DD |  | - | - | 18.0 |  |
| C L | Capacitive load | DAC output buffer ON |  | - | - | 50 | pF |
| C SH |  | Sample and hold mode |  | - | 0.1 | 1 | µF |
| V DAC_OUT | Voltage on DAC_OUT output | DAC output buffer ON |  | 0.2 | - | V REF+ – 0.2 | V |
|  |  | DAC output buffer OFF |  | 0 | - | V REF+ |  |
| t SETTLING | Settling time (full scale: for a 12-bit code transition between the lowest and the highest input codes when DAC_OUT reaches final value ±0.5LSB, ±1 LSB, ±2 LSB, ±4 LSB, ±8 LSB) | Normal mode DAC output buffer ON CL ≤ 50 pF, RL ≥ 5 kΩ | ±0.5 LSB | - | 1.7 | 3 | µs |
|  |  |  | ±1 LSB | - | 1.6 | 2.9 |  |
|  |  |  | ±2 LSB | - | 1.55 | 2.85 |  |
|  |  |  | ±4 LSB | - | 1.48 | 2.8 |  |
|  |  |  | ±8 LSB | - | 1.4 | 2.75 |  |
|  |  | Normal mode DAC output buffer OFF, ±1LSB, CL = 10 pF |  | - | 2 | 2.5 |  |
| t (2) WAKEUP | Wakeup time from off state (setting the ENx bit in the DAC Control register) until final value ±1 LSB | Normal mode DAC output buffer ON CL ≤ 50 pF, RL ≥ 5 kΩ |  | - | 4.2 | 7.5 | µs |
|  |  | Normal mode DAC output buffer OFF, CL ≤ 10 pF |  | - | 2 | 5 |  |
| PSRR | V supply rejection ratio DDA | Normal mode DAC output buffer ON CL ≤ 50 pF, RL = 5 kΩ, DC |  | - | -80 | -28 | dB |
5.3.19
Digital-to-analog converter characteristics

Table 61. DAC characteristics(1)
| Symbol | Parameter | Conditions |  | Min | Typ | Max | Unit |
| T W_to_W | Minimum time between two consecutive writes into the DAC_DORx register to guarantee a correct DAC_OUT for a small variation of the input code (1 LSB) | DAC_MCR:MODEx[2:0] = 000 or 001 CL ≤ 50 pF; RL ≥ 5 kΩ |  | 1 | - | - | µs |
|  |  | DAC_MCR:MODEx[2:0] = 010 or 011 CL ≤ 10 pF |  | 1.4 | - | - |  |
| t SAMP | Sampling time in sample and hold mode (code transition between the lowest input code and the highest input code when DACOUT reaches final value ±1LSB) | DAC_OUT pin connected | DAC output buffer ON, C = 100 nF SH | - | 0.7 | 3.5 | ms |
|  |  |  | DAC output buffer OFF, C = 100 nF SH | - | 10.5 | 18 |  |
|  |  | DAC_OUT pin not connected (internal connection only) | DAC output buffer OFF | - | 2 | 3.5 | µs |
| I leak | Output leakage current | Sample and hold mode, DAC_OUT pin connected |  | - | - | -(3) | nA |
| CI int | Internal sample and hold capacitor | - |  | 5.2 | 7 | 8.8 | pF |
| t TRIM | Middle code offset trim time | DAC output buffer ON |  | 50 | - | - | µs |
| V offset | Middle code offset for 1 trim code step | V = 3.6 V REF+ |  | - | 1500 | - | µV |
|  |  | V = 1.8 V REF+ |  | - | 750 | - |  |
| I DDA(DAC) | DAC consumption from V DDA | DAC output buffer ON | No load, middle code (0x800) | - | 315 | 500 | µA |
|  |  |  | No load, worst code (0xF1C) | - | 450 | 670 |  |
|  |  | DAC output buffer OFF | No load, middle code (0x800) | - | - | 0.2 |  |
|  |  | Sample and hold mode, C = SH 100 nF |  | - | 315 ₓ T /(T + on on T )(4) off | 670 ₓ T /(T + on on T )(4) off |  |
Table 61. DAC characteristics(1) (continued)
| DNL | Differential non linearity (2) | DAC output buffer ON | - | - | ±2 | LSB |
|  |  | DAC output buffer OFF | - | - | ±2 |  |
| - | monotonicity | 10 bits | guaranteed |  |  | LSB |
Table 61. DAC characteristics(1) (continued)
Symbol
Parameter
Conditions
Min
Typ
Max
Unit
No load, middle
code (0x800)
185
240
DAC output
buffer ON
No load, worst code
(0xF1C)
340
400
DAC output
buffer OFF
No load, middle
code (0x800)
155
205
µA
IDDV(DAC)
DAC consumption from
VREF+
185 ₓ
Ton/(Ton+
400 ₓ
Ton/(Ton+
Sample and hold mode, buffer ON,
CSH = 100 nF, worst case
Toff)(4)
Toff)(4)
155 ₓ
Ton/(Ton+
205 ₓ
Ton/(Ton+
Sample and hold mode, buffer OFF,
CSH = 100 nF, worst case
Toff)(4)
Toff)(4)
In buffered mode, the output can overshoot above the final value for low input code (starting from min value).
Refer to Table 51: I/O static characteristics.
Ton is the Refresh phase duration. Toff is the Hold phase duration. Refer to RM0444 reference manual for more details.
Figure 26. 12-bit buffered / non-buffered DAC
Buffered / non-buffered DAC
Buffer(1)
RLOAD
DAC_OUTx
12-bit
digital-to-analog
converter
CLOAD
MSv47959V1
The DAC integrates an output buffer that can be used to reduce the output impedance and to drive external loads directly
without the use of an external operational amplifier. The buffer can be bypassed by configuring the BOFFx bit in the
DAC_CR register.
          .
Table 62. DAC accuracy(1)
| Symbol | Parameter | Conditions |  | Min | Typ | Max | Unit |
| INL | Integral non linearity(3) | DAC output buffer ON CL ≤ 50 pF, RL ≥ 5 kΩ |  | - | - | ±4 | LSB |
|  |  | DAC output buffer OFF CL ≤ 50 pF, no RL |  | - | - | ±4 |  |
| Offset | Offset error at code 0x800(3) | DAC output buffer ON CL ≤ 50 pF, RL ≥ 5 kΩ | V = 3.6 V REF+ | - | - | ±12 | LSB |
|  |  |  | V = 1.8 V REF+ | - | - | ±25 |  |
|  |  | DAC output buffer OFF CL ≤ 50 pF, no RL |  | - | - | ±8 |  |
| Offset1 | Offset error at code 0x001(4) | DAC output buffer OFF CL ≤ 50 pF, no RL |  | - | - | ±5 | LSB |
| OffsetCal | Offset Error at code 0x800 after calibration | DAC output buffer ON CL ≤ 50 pF, RL ≥ 5 kΩ | V = 3.6 V REF+ | - | - | ±5 | LSB |
|  |  |  | V = 1.8 V REF+ | - | - | ±7 |  |
| Gain | Gain error(5) | DAC output buffer ON CL ≤ 50 pF, RL ≥ 5 kΩ |  | - | - | ±0.5 | % |
|  |  | DAC output buffer OFF CL ≤ 50 pF, no RL |  | - | - | ±0.5 |  |
| TUE | Total unadjusted error | DAC output buffer ON CL ≤ 50 pF, RL ≥ 5 kΩ |  | - | - | ±30 | LSB |
|  |  | DAC output buffer OFF CL ≤ 50 pF, no RL |  | - | - | ±12 |  |
| TUECal | Total unadjusted error after calibration | DAC output buffer ON CL ≤ 50 pF, RL ≥ 5 kΩ |  | - | - | ±23 | LSB |
| SNR | Signal-to-noise ratio | DAC output buffer ON CL ≤ 50 pF, RL ≥ 5 kΩ 1 kHz, BW 500 kHz |  | - | 71.2 | - | dB |
|  |  | DAC output buffer OFF CL ≤ 50 pF, no RL, 1 kHz BW 500 kHz |  | - | 71.6 | - |  |
| THD | Total harmonic distortion | DAC output buffer ON CL ≤ 50 pF, RL ≥ 5 kΩ, 1 kHz |  | - | -78 | - | dB |
|  |  | DAC output buffer OFF CL ≤ 50 pF, no RL, 1 kHz |  | - | -79 | - |  |
| SINAD | Signal-to-noise and distortion ratio | DAC output buffer ON CL ≤ 50 pF, RL ≥ 5 kΩ, 1 kHz |  | - | 70.4 | - | dB |
|  |  | DAC output buffer OFF CL ≤ 50 pF, no RL, 1 kHz |  | - | 71 | - |  |
Table 62. DAC accuracy(1) (continued)
| ENOB | Effective number of bits | DAC output buffer ON CL ≤ 50 pF, RL ≥ 5 kΩ, 1 kHz | - | 11.4 | - | bits |
|  |  | DAC output buffer OFF CL ≤ 50 pF, no RL, 1 kHz | - | 11.5 | - |  |
| Symbol | Parameter | Conditions |  | Min | Typ | Max | Unit |
| V DDA | VREFBUF operating voltage | VRS= 0 |  | 2.4 | - | 3.6 | V |
|  |  | VRS= 1 |  | 2.8 | - | 3.6 |  |
| V REFBUF_ OUT | Voltage reference output | I = load 100 µA T = 30 °C | VRS= 0 | 2.038(2) | 2.042 | 2.046 | V |
|  |  |  | VRS= 1 | 2.497(2) | 2.5 | 2.503 |  |
| TRIM | Trim step resolution | - |  | - | ±0.05 | ±0.1 | % |
| CL | Load capacitor | - |  | 0.5 | 1 | 1.5 | µF |
| esr | Equivalent Serial Resistor of C load | - |  | - | - | 2 | Ω |
| I load | Static load current | - |  | - | - | 4 | mA |
| I line_reg | Line regulation | 2.8 V ≤ V ≤ 3.6 V DDA | I = 500 µA load | - | 200 | 1000 | ppm/V |
|  |  |  | I = 4 mA load | - | 100 | 500 |  |
| I load_reg | Load regulation | 500 μA ≤ I ≤4 mA load | Normal mode | - | 50 | 500 | ppm/mA |
| T Coeff_vrefbuf | Temperature coefficient of VREFBUF(3) | -40 °C < T < +125 °C J |  | - | - | 50 | ppm/ °C |
| PSRR | Power supply rejection | DC |  | 40 | 60 | - | dB |
|  |  | 100 kHz |  | 25 | 40 | - |  |
| t START | Start-up time | CL = 0.5 µF(4) |  | - | 300 | 350 | µs |
|  |  | CL = 1.1 µF(4) |  | - | 500 | 650 |  |
|  |  | CL = 1.5 µF(4) |  | - | 650 | 800 |  |
Table 62. DAC accuracy(1) (continued)
Difference between two consecutive codes - 1 LSB.
Difference between measured value at Code i and the value at Code i on a line drawn between Code 0 and last Code 4095.
Difference between the value measured at Code (0x001) and the ideal value.
5.
Difference between ideal slope of the transfer function and measured slope computed from code 0x000 and 0xFFF when
buffer is OFF, and from code giving 0.2 V and (VREF+ – 0.2) V when buffer is ON.
5.3.20
Voltage reference buffer characteristics

Table 63. VREFBUF characteristics(1)
| I INRUSH | Control of maximum DC current drive on VREFBUF_OUT during start-up phase (5) | - | - | 8 | - | mA |
| I DDA(VREFBU F) | VREFBUF consumption from V DDA | I = 0 µA load | - | 16 | 25 | µA |
|  |  | I = 500 µA load | - | 18 | 30 |  |
|  |  | I = 4 mA load | - | 35 | 50 |  |
| Symbol | Parameter | Conditions |  | Min | Typ | Max | Unit |
| V DDA | Analog supply voltage | - |  | 1.62 | - | 3.6 | V |
| V IN | Comparator input voltage range | - |  | 0 | - | V DDA | V |
| V (2) BG | Scaler input voltage | - |  | V REFINT |  |  | V |
| V SC | Scaler offset voltage | - |  | - | ±5 | ±10 | mV |
| I DDA(SCALER) | Scaler static consumption from V DDA | BRG_EN=0 (bridge disable) |  | - | 200 | 300 | nA |
|  |  | BRG_EN=1 (bridge enable) |  | - | 0.8 | 1 | µA |
| t START_SCALER | Scaler startup time | - |  | - | 100 | 200 | µs |
| t START | Comparator startup time to reach propagation delay specification | High-speed mode |  | - | - | 5 | µs |
|  |  | Medium-speed mode |  | - | - | 15 |  |
| t D | Propagation delay | 200 mV step; 100 mV overdrive | High-speed mode | - | 30 | 50 | ns |
|  |  |  | Medium-speed mode | - | 0.3 | 0.6 | µs |
|  |  | >200 mV step; 100 mV overdrive | High-speed mode | - | - | 70 | ns |
|  |  |  | Medium-speed mode | - | - | 1.2 | µs |
| V offset | Comparator offset error | Full common mode range |  | - | ±5 | ±20 | mV |
Table 63. VREFBUF characteristics(1) (continued)
If the VDDA is below the VREFBUF operating voltage, the voltage reference buffer can not maintain accurately the output
voltage and it could drop down to VDDA - 150mV.
The temperature coefficient at VREF+ output is the sum of TCoeff_vrefint and TCoeff_vrefbuf.
The capacitive load must include a 100 nF capacitor in order to cut-off the high frequency noise.
5.
To correctly control the VREFBUF inrush current during start-up phase and scaling change, the VDDA voltage should be in
the range [2.4 V to 3.6 V] and [2.8 V to 3.6 V] respectively for VRS = 0 and VRS = 1.
5.3.21
Comparator characteristics

Table 64. COMP characteristics(1)
| Symbol | Parameter | Conditions |  | Min | Typ | Max | Unit |
| V hys | Comparator hysteresis | No hysteresis |  | - | 0 | - | mV |
|  |  | Low hysteresis |  | - | 10 | - |  |
|  |  | Medium hysteresis |  | - | 20 | - |  |
|  |  | High hysteresis |  | - | 30 | - |  |
| I DDA(COMP) | Comparator consumption from V DDA | Medium-speed mode | Static | - | 5 | 7.5 | µA |
|  |  |  | With 50 kHz and ±100 mV overdrive square signal | - | 6 | - |  |
|  |  | High-speed mode | Static | - | 250 | 400 |  |
|  |  |  | With 50 kHz and ±100 mV overdrive square signal | - | 250 | - |  |
| T (1) L | V linearity with temperature TS | - | ±1 | ±2 | °C |
| Avg_Slope(2) | Average slope | 2.3 | 2.5 | 2.7 | mV/°C |
| V 30 | Voltage at 30°C (±5 °C)(3) | 0.742 | 0.76 | 0.785 | V |
| t (1) START(TS_BUF) | Sensor Buffer Start-up time in continuous mode(4) | - | 8 | 15 | µs |
| t (1) START | Start-up time when entering in continuous mode(4) | - | 70 | 120 | µs |
| t (1) S_temp | ADC sampling time when reading the temperature | 5 | - | - | µs |
| I (1) DD(TS) | Temperature sensor consumption from V , when DD selected by ADC | - | 4.7 | 7 | µA |
| R | Resistor bridge for V BAT | - | 39 | - | kΩ |
| Q | Ratio on V measurement BAT | - | 3 | - | - |
Table 64. COMP characteristics(1) (continued)
Refer to Table 24: Embedded internal voltage reference.
5.3.22
Temperature sensor characteristics

Table 65. TS characteristics
Measured at VDDA = 3.0 V ±10 mV. The V30 ADC conversion result is stored in the TS_CAL1 byte.
 Continuous mode means Run/Sleep modes, or temperature sensor enable in Low-power run/Low-power sleep modes.
5.3.23
VBAT monitoring characteristics

Table 66. VBAT monitoring characteristics
| Er(1) | Error on Q | -10 | - | 10 | % |
| t (1) S_vbat | ADC sampling time when reading the VBAT | 12 | - | - | µs |
| R BC | Battery charging resistor | VBRS = 0 | - | 5 | - | kΩ |
|  |  | VBRS = 1 | - | 1.5 | - |  |
| Symbol | Parameter | Conditions | Min | Max | Unit |
| t res(TIM) | Timer resolution time | - | 1 | - | t TIMxCLK |
|  |  | f = 64 MHz TIMxCLK | 15.625 | - | ns |
| f EXT | Timer external clock frequency on CH1 to CH4 | - | 0 | f /2 TIMxCLK | MHz |
|  |  | f = 64 MHz TIMxCLK | 0 | 40 |  |
| Res TIM | Timer resolution | TIMx (except TIM2) | - | 16 | bit |
|  |  | TIM2 | - | 32 |  |
| t COUNTER | 16-bit counter clock period | - | 1 | 65536 | t TIMxCLK |
|  |  | f = 64 MHz TIMxCLK | 0.015625 | 1024 | µs |
| t MAX_COUNT | Maximum possible count with 32-bit counter | - | - | 65536 × 65536 | t TIMxCLK |
|  |  | f = 64 MHz TIMxCLK | - | 67.10 | s |
Table 66. VBAT monitoring characteristics (continued)

Table 67. VBAT charging characteristics
5.3.24
Timer characteristics
The parameters given in the following tables are specified by design and not tested in
production. Refer to Section 5.3.14: I/O port characteristics for details on the input/output
alternate function characteristics (output compare, input capture, external clock, PWM
output).

Table 68. TIMx(1) characteristics
TIMx is used as a general term to refer to a timer (for example, TIM1).
| Prescaler divider | PR[2:0] bits | Min timeout RL[11:0]= 0x000 | Max timeout RL[11:0]= 0xFFF | Unit |
|---|---|---|---|---|
| /4 | 0 | 0.125 | 512 | ms |
| /8 | 1 | 0.250 | 1024 |  |
| /16 | 2 | 0.500 | 2048 |  |
| /32 | 3 | 1.0 | 4096 |  |
| /64 | 4 | 2.0 | 8192 |  |
| /128 | 5 | 4.0 | 16384 |  |
| /256 | 6 or 7 | 8.0 | 32768 |  |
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

Table 69. IWDG min/max timeout period at 32 kHz LSI clock(1)
The exact timings further depend on the phase of the APB interface clock versus the LSI clock, which causes an
uncertainty of one RC period.
5.3.25
Characteristics of communication interfaces
I2C-bus interface characteristics
The I2C-bus interface meets timing requirements of the I2C-bus specification and user
manual rev. 03 for:
Standard-mode (Sm): with a bit rate up to 100 kbit/s
Fast-mode (Fm): with a bit rate up to 400 kbit/s
Fast-mode Plus (Fm+): with a bit rate up to 1 Mbit/s.
The timings are ensured by design as long as the I2C peripheral is properly configured
(refer to the reference manual RM0444) and when the I2CCLK frequency is greater than the
minimum shown in the following table.

Table 70. Minimum I2CCLK frequency
The SDA and SCL I/O requirements are met with the following restrictions: the SDA and
SCL I/O pins are not “true” open-drain. When configured as open-drain, the PMOS
connected between the I/O pin and VDDIO1 is disabled, but is still present. Only FT_f I/O pins
| Symbol | Parameter | Min | Max | Unit |
|---|---|---|---|---|
| t AF | Limiting duration of spikes suppressed by the filter(2) | 50 | 260 | ns |
| f SCK 1/t c(SCK) | SPI clock frequency | Master mode 1.65 < V < 3.6 V DD Range 1 | - | - | 32 | MHz |
|  |  | Master transmitter 1.65 < V < 3.6 V DD Range 1 |  |  | 32 |  |
|  |  | Slave receiver 1.65 < V < 3.6 V DD Range 1 |  |  | 32 |  |
|  |  | Slave transmitter/full duplex 2.7 < V < 3.6 V DD Range 1 |  |  | 32 |  |
|  |  | Slave transmitter/full duplex 1.65 < V < 3.6 V DD Range 1 |  |  | 23 |  |
|  |  | 1.65 < V < 3.6 V DD Range 2 |  |  | 8 |  |
| t su(NSS) | NSS setup time | Slave mode, SPI prescaler = 2 | 4 ₓ T PCLK | - | - | ns |
| t h(NSS) | NSS hold time | Slave mode, SPI prescaler = 2 | 2 ₓ T PCLK | - | - | ns |
support Fm+ low-level output current maximum requirement. Refer to Section 5.3.14: I/O
port characteristics for the I2C I/Os characteristics.
All I2C SDA and SCL I/Os embed an analog filter. Refer to the following table for its
characteristics:

Table 71. I2C analog filter characteristics(1)
Spikes shorter than the limiting duration are suppressed.
SPI/I2S characteristics
Unless otherwise specified, the parameters given in Table 72 for SPI are derived from tests
performed under the ambient temperature, fPCLKx frequency and supply voltage conditions
summarized in Table 21: General operating conditions. The additional general conditions
are:
OSPEEDRy[1:0] set to 11 (output speed)
capacitive load C = 30 pF
measurement points at CMOS levels: 0.5 x VDD
Refer to Section 5.3.14: I/O port characteristics for more details on the input/output alternate
function characteristics (NSS, SCK, MOSI, MISO for SPI).

Table 72. SPI characteristics(1)
| t w(SCKH) | SCK high time | Master mode | T PCLK - 1.5 | T PCLK | T PCLK + 1.5 | ns |
| t w(SCKL) | SCK low time | Master mode | T PCLK - 1.5 | T PCLK | T PCLK + 1.5 | ns |
| t su(MI) | Master data input setup time | - | 1 | - | - | ns |
| t su(SI) | Slave data input setup time | - | 1 | - | - | ns |
| t h(MI) | Master data input hold time | - | 5 | - | - | ns |
| t h(SI) | Slave data input hold time | - | 1 | - | - | ns |
| t a(SO) | Data output access time | Slave mode | 9 | - | 34 | ns |
| t dis(SO) | Data output disable time | Slave mode | 9 | - | 16 | ns |
| t v(SO) | Slave data output valid time | 2.7 < V < 3.6 V DD Range 1 | - | 9 | 14 | ns |
|  |  | 1.65 < V < 3.6 V DD Range 1 | - | 9 | 21 |  |
|  |  | 1.65 < V < 3.6 V DD Voltage Range 2 | - | 11 | 24 |  |
| t v(MO) | Master data output valid time | - | - | 3 | 5 | ns |
| t h(SO) | Slave data output hold time | - | 5 | - | - | ns |
| t h(MO) | Master data output hold time | - | 1 | - | - | ns |
Table 72. SPI characteristics(1) (continued)
Figure 27. SPI timing diagram - slave mode and CPHA = 0
Figure 28. SPI timing diagram - slave mode and CPHA = 1
MSv41658V2
NSS input
SCK input
MISO output
MOSI input
tsu(SI)
th(SI)
tw(SCKL)
tw(SCKH)
tc(SCK)
th(NSS)
tdis(SO)
tsu(NSS)
ta(SO)
tv(SO)
Next bits IN
Last bit OUT
First bit IN
First bit OUT
Next bits OUT
th(SO)
Last bit IN
MSv41659V2
th(SI)
tc(SCK)
tw(SCKH)
tw(SCKL)
tsu(NSS)
ta(SO)
tv(SO)
th(NSS)
tdis(SO)
tsu(SI)
NSS input
CPHA=1
CPHA=1
MISO output
MOSI input
SCK input
First bit OUT
Next bits OUT
Last bit OUT
First bit IN
Last bit IN
Next bits IN
th(SO)

| Symbol | Parameter | Conditions | Min | Max | Unit |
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
|  |  | after enable edge; 1.65 < V < 3.6V DD |  | 23 |  |
| t v(SD_MT) | Data output valid time - master transmitter | after enable edge | - | 5.5 | ns |
Figure 29. SPI timing diagram - master mode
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

Table 73. I2S characteristics(1)
| Symbol | Parameter | Conditions | Min | Max | Unit |
| t h(SD_ST) | Data output hold time - slave transmitter | after enable edge | 8 | - | ns |
| t h(SD_MT) | Data output hold time - master transmitter | after enable edge | 1 | - | ns |
Table 73. I2S characteristics(1) (continued)
Figure 30. I2S slave timing diagram (Philips protocol)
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
Figure 31. I2S master timing diagram (Philips protocol)
90%
10%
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
Unless otherwise specified, the parameters given in Table 74 for USART are derived from
tests performed under the ambient temperature, fPCLKx frequency and supply voltage
conditions summarized in Table 21: General operating conditions. The additional general
conditions are:
OSPEEDRy[1:0] set to 10 (output speed)
capacitive load C = 30 pF
measurement points at CMOS levels: 0.5 x VDD
Refer to Section 5.3.14: I/O port characteristics for more details on the input/output alternate
function characteristics (NSS, CK, TX, and RX for USART).

Table 74. USART characteristics in SPI mode
| Symbol Parameter |  |  | Conditions |  |  |  |  | Min |  |  |  |  | Typ | Max | Unit |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| t CK high time w(CKH) t CK low time w(CKL) |  |  | Master mode |  |  |  |  | 1 / f / 2 CK - 1 |  |  |  |  | 1 / f / 2 CK | 1 / f / 2 CK + 1 | ns ns |
| t Data input setup su(RX) | time |  | Master mode Slave mode |  |  |  |  | T ker | (1) 4 | + 2 |  |  | - - | - - | ns ns |
| t Data input hold time h(RX) |  |  | Master mode Slave mode |  |  |  |  | 1 0.5 |  |  |  |  | - - | - - | ns ns |
| t Data output valid v(TX) | time |  | Master mode Slave mode |  |  |  |  |  | - - |  |  |  | 0.5 10 | 1 19 | ns ns |
| t Data output hold h(TX) | time |  | Master mode Slave mode |  |  |  |  |  | 0 7 |  |  |  | - - | - - | ns ns |
| T ker is the usart_ker_ck_pres clock period |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Figure 32. |  | USART timing |  |  |  | diagram in |  |  | SPI |  | master mode |  |  |  |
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
Table 74. USART characteristics in SPI mode
Tker is the usart_ker_ck_pres clock period
| V DD | UCPD operating supply voltage | Sink mode only | 3.0 | 3.3 | 3.6 | V |
|  |  | Sink and source mode | 3.135 | 3.3 | 3.465 |  |
| V swing | Output voltage swing | - | 1.05 | - | 1.2 | V |
| Z DRV | Output driver impedance | Driving high or low | 33 | - | 75 | Ω |
Figure 33. USART timing diagram in SPI slave mode
NSS input
1/fCK
th(NSS)
tsu(NSS)
tw(CKH)
CK input
th(TX)
tv(TX)
tw(CKL)
First bit OUT
Next bits OUT
Last bit OUT
TX output
tsu(RX)
th(RX)
First bit IN
Next bits IN
Last bit IN
RX input
MSv65387V6
UCPD characteristics
UCPD1 and UCPD2 controllers comply with USB Type-C Rev.2 and USB Power Delivery
Rev. 3.0 specifications.

Table 75. UCPD operating conditions
