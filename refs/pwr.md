# PWR — Power control (STM32G0x1, RM0444), ч.1/2
> Источник: ST RM0444 Rev 6, ch.4 Power control (PWR), pp.114-136 (функциональное описание)
> Ссылка: sources/rm0444-stm32g0x1-advanced-armbased-32bit-mcus-stmicroelectronics.pdf

4
4.1
Power supplies
The STM32G0x1 devices require a 1.7 V to 3.6 V operating supply voltage (VDD). Several
different power supplies are provided to specific peripherals:
VDD = 1.7 V (1.60 V) to 3.6 V
VDD is the external power supply for the internal regulator and the system analog such
as reset, power management and internal clocks. It is provided externally through
VDD/VDDA pin.
Note that the minimum voltage of 1.7 V corresponds to power-on reset release
threshold VPOR(MAX). Once this threshold is crossed and power-on reset is released,
the functionality is guaranteed down to power-down reset threshold VPDR(MIN).
VDDA = 1.62 V (ADC and COMP) / 1.8 V (DAC) / 2.4 V (VREFBUF) to 3.6 V
VDDA is the analog power supply for the A/D converter, D/A converters, voltage
reference buffer and comparators. VDDA voltage level is identical to VDD voltage as it is
provided externally through VDD/VDDA pin.
VDDIO1 = VDD
VDDIO1 is the power supply for the I/Os. VDDIO1 voltage level is identical to VDD voltage
as it is provided externally through VDD/VDDA pin.
VDDIO2 = 1.6 to 3.6 V (only available on STM32G0B1xx and STM32G0C1xx)
VDDIO2 is the power supply from VDDIO2 pin for selected I/Os. Although VDDIO2 is
independent of VDD or VDDA, it must not be applied without valid VDD.
VBAT = 1.55 V to 3.6 V
VBAT is the power supply (through a power switch) for RTC, TAMP, low-speed external
32.768 kHz oscillator and backup registers when VDD is not present. VBAT is provided
externally through VBAT pin. When this pin is not available on the package, it is
internally bonded to VDD/VDDA.
VREF+ is the input reference voltage for the ADC and DAC, or the output of the internal
voltage reference buffer (when enabled). When VDDA < 2 V, VREF+ must be equal to
VDDA. When VDDA ≥ 2 V, VREF+ must be between 2 V and VDDA. It can be grounded
when the ADC and DAC are not active.
The internal voltage reference buffer supports two output voltages, which is configured
with VRS bit of the VREFBUF_CSR register:
VREF+ around 2.048 V (requiring VDDA equal to or higher than 2.4 V)
VREF+ around 2.5 V (requiring VDDA equal to or higher than 2.8 V)
VREF+ is delivered through VREF+ pin. On packages without VREF+ pin, VREF+ is
internally connected with VDD, and the internal voltage reference buffer must be kept
disabled (refer to datasheets for package pinout description).
VCORE is an internal supply for digital peripherals, SRAM and flash memory. It is
produced by an embedded linear voltage regulator. On top of VCORE, the flash memory
is also powered from VDD.

Figure 5. Power supply overview
4.1.1
ADC and DAC reference voltage
To ensure a better accuracy on low-voltage inputs and outputs, the user can connect to
VREF+ a separate reference voltage lower than VDDA. VREF+ is the highest voltage,
represented by the full scale value, for an analog input (ADC) or output (DAC) signal.
VREF+ can be provided either by an external reference of by an internal buffered voltage
reference (VREFBUF).
The internal buffered voltage reference is enabled by setting the ENVR bit in the VREFBUF
control and status register (VREFBUF_CSR). The internal buffered voltage reference is set
to 2.5 V when the VRS bit is set and to 2.048 V when the VRS bit is cleared. The internal
buffered voltage reference can also provide the voltage to external components through
VREF+ pin. Refer to the device datasheet and to Section 17: Voltage reference buffer
(VREFBUF) for further information.
4.1.2
Battery backup of RTC domain
To retain the content of the backup registers and supply the RTC and TAMP functions when
VDD is turned off, the VBAT pin can be connected to an optional backup voltage supplied by
a battery or by another source.
The VBAT pin powers the RTC and TAMP units, the LSE oscillator and the PC13 to PC15
I/Os, allowing the RTC and TAMP to operate even when the main power supply is turned off.
The switch to the VBAT supply is controlled by the power-down reset embedded in the Reset
block.
MSv63104V1
VDDA domain
RTC domain
D/A converter
A/D converter
Standby circuitry
(Wakeup, IWDG)
Voltage
regulator
Core
SRAM
Digital
peripherals
Low-voltage
detector
LSE crystal 32.768 kHz osc
BKP registers
RCC BDCR register
RTC and TAMP
Comparators
Voltage reference buffer
I/O ring
VCORE domain
Temp. sensor
Reset block
PLL, HSI
Flash memory
VDDIO1
VREF+
VDD domain
VCORE
VSS/VSSA
VDD/VDDA
VBAT
VDDA
VREF+
VSSA
VSS
VDD
VDDIO1 domain
I/O ring
VDDIO2 domain
VDDIO2
VDDIO2

Warning:
During tRSTTEMPO (temporization at VDD startup) or after a PDR
has been detected, the power switch between VBAT and VDD
remains connected to VBAT.
During the startup phase, if VDD is established in less than
tRSTTEMPO (refer to the datasheet for the value of tRSTTEMPO)
and VDD > VBAT + 0.6 V, a current may be injected into VBAT
through an internal diode connected between VDD and the
power switch (VBAT).
If the power supply/battery connected to the VBAT pin cannot
support this current injection, it is recommended to connect
an external low-drop diode between this power supply and
the VBAT pin.
If no external battery is used in the user application, it is recommended to connect VBAT pin
externally to VDD/VDDA pin with a 100 nF external ceramic decoupling capacitor.
When the RTC domain is supplied by VDD (power switch connected to VDD), all the related
pin functions are available:
When the RTC domain is supplied by VBAT (power switch connected to VBAT because VDD
is not present), only the following functions are available:
PC13, PC14 and PC15 can be controlled only by RTC, TAMP or LSE (refer to
Section 30.3: RTC functional description)
RTC_OUT1 function on PC13
RTC_TS function on PC13 or PA4
TAMP_IN1 function on PC13 or PA4 and TAMP_IN2 function on PA0
Note:
Due to the fact that the power switch can transfer only a limited amount of current (3 mA),
the use of GPIO PC13 to PC15 in output mode is restricted: the speed has to be limited to
2 MHz with a maximum load of 30 pF and these I/Os must not be used as a current source
(e.g. to drive a LED).
RTC domain access
After a system reset, the RTC domain (RTC registers and backup registers) is protected
against possible unwanted write accesses. To enable access to the RTC domain, proceed
as follows:
Enable the power interface clock by setting the PWREN bits of the APB peripheral
clock enable register 1 (RCC_APBENR1).
Set the DBP bit of the Power control register 1 (PWR_CR1) to enable access to the
RTC domain.
Select the RTC clock source in the RTC domain control register (RCC_BDCR).
4.
Enable the RTC clock by setting the RTCEN bit in the RTC domain control register
(RCC_BDCR).

VBAT battery charging
When VDD is present, it is possible to charge the external battery on VBAT through an
internal resistance.
The VBAT charging is done either through a 5 kΩ resistor or through a 1.55 kΩ resistor
depending on the VBRS bit value in the PWR_CR4 register.
The battery charging is enabled by setting VBE bit in the PWR_CR4 register. It is
automatically disabled in VBAT mode.
4.1.3
Voltage regulator
Two embedded linear voltage regulators supply all the digital circuitries, except for the
Standby circuitry and the RTC domain. The main regulator output voltage (VCORE) can be
programmed by software to two different power ranges (Range 1 and Range 2) in order to
optimize the consumption depending on the system maximum operating frequency (refer to
Section 5.2.8: Clock source frequency versus voltage scaling and to Section 3.3.4: FLASH
read access latency.
The voltage regulators are always enabled after a reset. Depending on the user application
modes, the VCORE supply is provided either by the main regulator (MR) or by the low-power
regulator (LPR).
In Run, Sleep and Stop 0 modes, both regulators are enabled and the main regulator
(MR) supplies full power to the VCORE domain (core, memories and digital peripherals).
In Low-power run and Low-power sleep modes, the main regulator is off and the low-
power regulator (LPR) supplies low-power to the VCORE domain, preserving the
contents of the registers and SRAM.
In Stop 1 mode, the main regulator is off and the low-power regulator (LPR) supplies
low-power to the VCORE domain, preserving the contents of the registers and SRAM.
In Standby mode with SRAM content preserved (RRS bit is set in the PWR_CR3
register), the main regulator (MR) is off and the low-power regulator (LPR) provides the
supply to SRAM only. The core and digital peripherals (except Standby circuitry and
RTC domain) are powered off.
In Standby mode, both regulators are powered off. The contents of the registers and
SRAM is lost except for the Standby circuitry and the RTC domain.
In Shutdown mode, both regulators are powered off. When exiting Shutdown mode, a
power-on reset is generated. Consequently, the contents of the registers and SRAM is
lost, except for the RTC domain.

4.1.4
Dynamic voltage scaling management
The dynamic voltage scaling is a power management technique which consists in
increasing or decreasing the voltage used for the digital peripherals (VCORE), according to
the application performance and power consumption needs.
Dynamic voltage scaling to increase VCORE is known as overvolting. It allows to improve the
device performance.
Dynamic voltage scaling to decrease VCORE is known as undervolting. It is performed to
save power, particularly in laptop and other mobile devices where the energy comes from a
battery and is thus limited.
Two voltage ranges are available:
Range 1: High-performance range
The main regulator provides a typical output voltage at 1.2 V. The system clock
frequency can be up to 64 MHz. The flash memory access time for read access is
minimum, write and erase operations are possible.
Range 2: Low-power range
The main regulator provides a typical output voltage at 1.0 V. The system clock
frequency can be up to 16 MHz.The flash memory access time for a read access is
increased as compared to Range 1; write and erase operations are not possible.
The voltage scaling is selected through the VOS bit in the PWR_CR1 register.
The sequence to go from Range 1 to Range 2 is:
Reduce the system frequency to a value lower than 16 MHz
Adjust number of wait states according new frequency target in Range 2 (LATENCY
bits in the FLASH_ACR).
Program the VOS[1:0] bits to 10 in the Power control register 1 (PWR_CR1).
The sequence to go from Range 2 to Range 1 is:
Program the VOS[1:0] bits to 01 in the Power control register 1 (PWR_CR1).
Wait until the VOSF flag is cleared in the Power status register 2 (PWR_SR2).
Adjust number of wait states according new frequency target in Range 1 (LATENCY
bits in the FLASH access control register (FLASH_ACR).
4.
Increase the system frequency.

4.2
Power supply supervisor
4.2.1
Power-on reset (POR) / power-down reset (PDR) / brown-out reset
(BOR)
The device features an integrated power-on reset (POR) / power-down reset (PDR),
coupled with a brown-out reset (BOR) circuitry. The POR/PDR is active in all power modes.
The BOR can be enabled or disabled only through option bytes. It is not available in
Shutdown mode.
When the BOR is enabled, four BOR levels can be selected through option bytes, with
independent configuration for rising and falling thresholds. During power-on, the BOR keeps
the device under reset until the VDD supply voltage reaches the specified BOR rising
threshold (VBORRx). At this point, the device reset is released and the system can start.
During power-down, when VDD drops below the selected BOR falling threshold (VBORFx),
the device is put under reset again.
Warning:
It is not allowed to configure BOR falling threshold (VBORFx)
to a value higher than BOR rising threshold (VBORRx).
Figure 6. POR, PDR, and BOR thresholds
The reset temporization tRSTTEMPO starts when VDD crosses VPOR threshold, indifferently from the
configuration of the BOR Option bits.
MSv45389V4
VDD
VBORR4
VBORF4
VBORR3
VBORF3
VBORR2
VBORF2
VBORR1
VBORF1
VPOR
VPDR
t
tRSTTEMPO
Reset with BOR off
Reset with BOR on
(VBORR4 VBORF1)
POR/BOR rising thresholds
PDR/BOR falling thresholds
tRSTTEMPO

For more details on the brown-out reset thresholds, refer to the electrical characteristics
section in the datasheet.
4.2.2
Programmable voltage detector (PVD)
The PVD can be used to monitor the VDD power supply by comparing it to the thresholds
selected through PVDRT[2:0] bits (rising thresholds) and PVDFT[2:0] bits (falling
thresholds) in the Power control register 2 (PWR_CR2). VPVDFx should always be set to a
lower voltage level than VPVDRx.
The PVD is enabled by setting the PVDE bit.
A PVDO flag is available in the Power status register 2 (PWR_SR2). It indicates if VDD is
higher or lower than the PVD threshold. This event is internally connected to the EXTI line16
and can generate an interrupt if enabled through the EXTI registers. The PVD output
interrupt can be generated when VDD drops below the PVD threshold and/or when VDD
rises above the PVD threshold depending on EXTI line16 rising/falling edge configuration.
As an example, the service routine could perform emergency shutdown tasks.
Figure 7. PVD thresholds
MSv45390V2
VDD
PVD output
VPVDRx
VPVDFx
Configurable
hysteresis

4.3
Low-power modes
By default, the microcontroller is in Run mode after a system or a power Reset. Several low-
power modes are available to save power when the CPU does not need to be kept running,
for example when waiting for an external event. It is up to the user to select the mode that
gives the best compromise between low-power consumption, short startup time and
available wake-up sources.
The device features seven low-power modes:
Sleep mode: CPU clock off, all peripherals including Cortex®-M0+ core peripherals
such as NVIC, SysTick, etc. can run and wake up the CPU when an interrupt or an
event occurs. Refer to Section 4.3.4: Sleep mode.
Low-power run mode: This mode is achieved when the system clock frequency is
reduced below 2 MHz. The code is executed from the SRAM or the flash memory. The
regulator is in low-power mode to minimize the regulator's operating current. Refer to
Section 4.3.2: Low-power run mode (LP run).
Low-power sleep mode: This mode is entered from the Low-power run mode: Cortex®-
M0+ is off. Refer to Section 4.3.5: Low-power sleep mode (LP sleep).
Stop 0 and Stop 1 modes: SRAM and all registers content are retained. All clocks in the
VCORE domain are stopped, the PLL, the HSI16 and the HSE are disabled. The LSI
and the LSE can be kept running.
The RTC and TAMP can remain active (Stop mode with RTC, Stop mode without RTC).
Some peripherals with the wake-up capability can enable the HSI16 RC during the
Stop mode to detect their wake-up condition.
In Stop 0 mode, the main regulator remains ON, which allows the fastest wake-up time
but with higher consumption. The active peripherals and wake-up sources are the
same as in Stop 1 mode.
The system clock, when exiting Stop 0 or Stop 1 mode, is the HSISYS clock. If the
device is configured to wake up in Low-power run mode, the HSIDIV bits in RCC_CR
register must be configured prior to entering Stop mode to provide a frequency not
greater than 2 MHz.
Refer to Section 4.3.6: Stop 0 mode for details on Stop 0 mode.
Standby mode: VCORE domain is powered off.
However, it is possible to preserve SRAM content:
Standby mode with SRAM retention when the bit RRS is set in PWR_CR3 register.
In this case, SRAM is supplied by the low-power regulator.
Standby mode when the bit RRS is cleared in PWR_CR3 register. In this case the
main regulator and the low-power regulator are powered off.
All clocks in the VCORE domain are stopped and the PLL, the HSI16, and the HSE
oscillators are disabled. The LSI and the LSE oscillators can be kept running.
The RTC can remain active (Standby mode with RTC, Standby mode without RTC).
The system clock, when exiting Standby mode, is the HSI16 oscillator clock.
Refer to Section 4.3.8: Standby mode.
Shutdown mode: VCORE domain is powered off. All clocks in the VCORE domain are
stopped, the PLL, the HSI16, the LSI and the HSE oscillators are disabled. The LSE
can be kept running. The system clock, when exiting Shutdown mode, is the HSI16
oscillator clock. In this mode, the supply voltage monitoring is disabled and the product

behavior is not guaranteed in case of a power voltage drop. Refer to Section 4.3.9:
Shutdown mode.
In addition, the power consumption in Run mode can be reduced by one of the following
means:
Slowing down the system clocks
Gating the clocks to the APB and AHB peripherals when they are unused.
Peripheral clock gating
In Run mode, the HCLK and PCLK for individual peripherals and memories can be stopped
at any time to reduce the power consumption.
To further reduce the power consumption in Sleep/Stop modes, the peripheral clocks can be
disabled prior to executing the WFI or WFE instructions.
The peripheral clock gating is controlled by the RCC_AHBENR and RCC_APBENRx
registers.
Disabling the peripherals clocks in Sleep/Stop modes can be performed automatically by
resetting the corresponding bit in the RCC_AHBSMENR and RCC_APBSMENRx registers.
Debug mode
By default, the debug connection is lost if the user application puts the device in Stop 0,
Stop1, Shutdown, or Standby mode while the debug features are used. This is due to the
fact that the Cortex®-M0+ core is no longer clocked.
However, by setting some configuration bits in the DBG_CR register, the software can be
debugged even when using the low-power modes extensively. For more details, refer to
Section 40.9.1: Debug support for low-power modes.
Figure 8. Low-power modes state diagram
MSv45391V2
Run mode
Low-power run mode
Low-power sleep mode
Stop 1 mode
Shutdown mode
Standby mode
Stop 0 mode
Sleep mode

| Mode name | Entry | Wake-up source(1) | Wake-up system clock | Effect on clocks | Voltage regulators |  |
|---|---|---|---|---|---|---|
|  |  |  |  |  | MR | LPR |
| Sleep (Sleep-now or Sleep-on-exit) | WFI or Return from ISR | Any interrupt | Same as before entering Sleep mode | CPU clock OFF no effect on other clocks or analog clock sources | ON | ON |
|  | WFE | Wake-up event |  |  |  |  |
| Low-power run | Set LPR bit | Clear LPR bit | No change | None | OFF |  |
| Low-power sleep | Set LPR bit + WFI or Return from ISR | Any interrupt | Same as before entering Low- power sleep mode | CPU clock OFF no effect on other clocks or analog clock sources |  |  |
|  | Set LPR bit + WFE | Wake-up event |  |  |  |  |
| Stop 0 | LPMS=”000” + SLEEPDEEP bit + WFI or Return from ISR or WFE | Any EXTI line (configured in the EXTI registers) Specific peripherals events | HSISYS | All clocks OFF except LSI and LSE | ON |  |
| Stop 1 | LPMS=”001” + SLEEPDEEP bit + WFI or Return from ISR or WFE |  |  |  | OFF |  |
| Standby with SRAM | LPMS=”011”+ Set RRS bit + SLEEPDEEP bit + WFI or Return from ISR or WFE | WKUP pin edge, RTC event, TAMP event, external reset on NRST pin, IWDG reset |  |  |  |  |
| Standby | LPMS=”011” + Clear RRS bit + SLEEPDEEP bit + WFI or Return from ISR or WFE |  |  |  |  | OFF |
| Shutdown | LPMS=”1--” + SLEEPDEEP bit + WFI or Return from ISR or WFE | WKUP pin edge, RTC event, TAMP event, external reset on NRST pin |  | All clocks OFF except LSE |  |  |

Table 26. Low-power mode summary
1. Refer to Table 27: Functionalities depending on the working mode.
| Function | Run | Sleep | Low-power run | Low-power sleep | Stop 0/1 |  | Standby |  | Shutdown |  | VBAT |
|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  | - | Wake-up capability | - | Wake-up capability | - | Wake-up capability |  |
| CPU | Y | - | Y | - | - | - | - | - | - | - | - |
| Flash memory | Y | Y | O(2) | O(2) | O(2) | - | - | - | - | - | - |
| SRAM | Y | Y(3) | Y | Y(3) | Y | - | O(4) | - | - | - | - |
| Backup Registers | Y | Y | Y | Y | Y | - | Y | - | Y | - | Y |
| BOR | Y | Y | Y | Y | Y | Y | Y | Y | - | - | - |
| PVD | O | O | O | O | O | O | - | - | - | - | - |
| DMA1/2 | O | O | O | O | - | - | - | - | - | - | - |
| HSI16 | O | O | O | O | (5) | - | - | - | - | - | - |
| HSI48 | O | O | - | - | - | - | - | - | - | - | - |
| HSE | O | O | O | O | - | - | - | - | - | - | - |
| LSI | O | O | O | O | O | - | O | - | - | - | - |
| LSE | O | O | O | O | O | - | O | - | O | - | O |
| PLL | O | O | - | - | - | - | - | - | - | - | - |
| CSS | O | O | O(6) | O(6) | - | - | - | - | - | - | - |
| CSS on LSE | O | O | O | O | O | O | O | O | - | - | - |
| RTC / Auto wake-up | O | O | O | O | O | O | O | O | O | O | O |
| TAMP1/2/3 | O | O | O | O | O | O | O | O | O | O | O |
| USART (FULL(7)) | O | O | O | O | O(8) | O(8) | - | - | - | - | - |
| USART (BASIC(7)) | O | O | O | O | - | - | - | - | - | - | - |
| LPUART1/2 | O | O | O | O | O(8) | O(8) | - | - | - | - | - |
| I2C1 | O | O | O | O | O(9) | O(9) | - | - | - | - | - |
| I2C2 | O | O | O | O | O(9)(10) | O(9)(10) | - | - | - | - | - |
| I2C3 | O | O | O | O | - | - | - | - | - | - | - |
| SPI1/2/3 | O | O | O | O | - | - | - | - | - | - | - |
| ADC | O | O | O | O | - | - | - | - | - | - | - |
| DAC | O | O | O | O | O | - | - | - | - | - | - |
| VREFBUF | O | O | O | O | O | - | - | - | - | - | - |

Table 27. Functionalities depending on the working mode(1)
| Function | Run | Sleep | Low-power run | Low-power sleep | Stop 0/1 |  | Standby |  | Shutdown |  | VBAT |
|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  | - | Wake-up capability | - | Wake-up capability | - | Wake-up capability |  |
| COMP1/2/3 | O | O | O | O | O | O | - | - | - | - | - |
| Temperature sensor | O | O | O | O | - | - | - | - | - | - | - |
| TIMx | O | O | O | O | - | - | - | - | - | - | - |
| LPTIM1/2 | O | O | O | O | O | O | - | - | - | - | - |
| IWDG | O | O | O | O | O | O | O | O | - | - | - |
| WWDG | O | O | O | O | - | - | - | - | - | - | - |
| SysTick timer | O | O | O | O | - | - | - | - | - | - | - |
| RNG | O | O | O | O | - | - | - | - | - | - | - |
| AES | O | O | O | O | - | - | - | - | - | - | - |
| CRC | O | O | O | O | - | - | - | - | - | - | - |
| USB | O | O | - | - | - | O(11) | - | - | - | - | - |
| FDCAN1/2 | O | O | - | - | - | - | - | - | - | - | - |
| GPIOs | O | O | O | O | O | O | (12) | up to 5 pins (13) | (14) | up to 5 pins (13) | - |
Table 27. Functionalities depending on the working mode(1) (continued)
Legend: Y = Yes (Enable). O = Optional (Disable by default. Can be enabled by software). - = Not available.
The flash memory can be configured in power-down mode. By default, it is not in power-down mode.
The SRAM clock can be gated ON or OFF.
4.
SRAM content is preserved when the bit RRS is set in PWR_CR3 register.
5.
Some peripherals with wake-up from Stop capability can request HSI16 to be enabled. In this case, HSI16 is woken up by
the peripheral, and only feeds the peripheral which requested it. HSI16 is automatically put OFF when the peripheral does
not need it anymore.
6.
If CSS is used on HSE clock in Low power run or Low power sleep modes, configure HSIDIV such as not to drive SYSCLK
clock above the maximum frequency for either mode, in case of external clock failure detection.
7.
Refer to Table 183: Instance implementation on STM32G0x1 for USART instances supporting FULL and BASIC feature
set.
8.
USART and LPUART reception is functional in Stop mode, and generates a wake-up interrupt on Start, address match or
received frame event.
9.
I2C address detection is functional in Stop mode, and generates a wake-up interrupt in case of address match.
10. Only for STM32G0B1xx and STM32G0C1xx. Refer to Table 165: I2C implementation for more detail.
11. USB bus state monitoring is functional in Stop mode. It generates a wake-up interrupt upon resume from USB suspend.
12. I/Os can be configured with internal pull-up, pull-down or floating in Standby mode.
13. I/Os with wake-up from Standby/Shutdown mode capability (WKUPx).
4.3.1
Run mode
Slowing down system clocks
In Run mode, the speed of the system clocks (SYSCLK, HCLK, PCLK) can be reduced by
programming the prescaler registers. These prescalers can also be used to slow down the
peripherals before entering Sleep mode.
For more details, refer to Clock configuration register (RCC_CFGR).
4.3.2
Low-power run mode (LP run)
To further reduce the consumption when the system is in Run mode, the regulator can be
configured in low-power mode. In this mode, the system frequency should not exceed
2 MHz.
Refer to the product datasheet for more details on voltage regulator and peripherals
operating conditions.
I/O states in Low-power run mode
In Low-power run mode, all I/O pins keep the same state as in Run mode.
Entering Low-power run mode
To enter Low-power run mode, proceed as follows:
Optional: Jump into the SRAM and power-down the flash memory by setting the
FPD_LPRUN bit in the Power control register 1 (PWR_CR1).
Decrease the system clock frequency below 2 MHz.
Force the regulator in low-power mode by setting the LPR bit in the PWR_CR1 register.
Refer to Table 28: Low-power run on how to enter Low-power run mode.
Exiting Low-power run mode
To exit Low-power run mode, proceed as follows:
Force the regulator in main mode by clearing the LPR bit in the Power control register 1
(PWR_CR1).
Wait until REGLPF bit is cleared in the Power status register 2 (PWR_SR2).
Increase the system clock frequency.
Refer to Table 28: Low-power run on how to exit Low-power run mode.
14. I/Os can be configured with internal pull-up, pull-down or floating in Shutdown mode but the configuration is lost when
exiting Shutdown mode.

| Low-power run mode | Description |
| Mode entry | Decrease the system clock frequency below 2 MHz LPR = 1 |
| Mode exit | LPR = 0 Wait until REGLPF = 0 Increase the system clock frequency |
| Wake-up latency | Regulator wake-up time from low-power mode |

Table 28. Low-power run
4.3.3
Low-power modes
Entering low-power modes
The device enters low-power modes by executing the WFI (wait for interrupt), or WFE (wait
for event) instructions, or when the SLEEPONEXIT bit in the Cortex®-M0+ system control
register is set on return from ISR.
Entering low-power mode through WFI or WFE is executed only if no interrupt is pending or
no event is pending.
Exiting low-power modes
The device exits Sleep and Stop low-power modes in a way depending on how the low-
power mode was entered:
If the WFI instruction or Return from ISR was used to enter low-power mode, any
peripheral interrupt acknowledged by the NVIC can wake up the device.
If the WFE instruction is used to enter low-power mode, the device exits low-power
mode as soon as an event occurs. The wake-up event can be generated either by:
NVIC IRQ interrupt.
When SEVONPEND = 0 in the Cortex®-M0+ system control register: by enabling
an interrupt in the peripheral control register and in the NVIC. When the device
resumes from WFE, the peripheral interrupt pending bit and the NVIC peripheral
IRQ channel pending bit (in the NVIC interrupt clear pending register) have to be
cleared.
When SEVONPEND = 1 in the Cortex®-M0+ system control register: by enabling
an interrupt in the peripheral control register and optionally in the NVIC. When the
device resumes from WFE, the peripheral interrupt pending bit and when enabled
the NVIC peripheral IRQ channel pending bit (in the NVIC interrupt clear pending
register) have to be cleared.
All NVIC interrupts wake the device up, even the disabled ones.
Event
Configuring a EXTI line in event mode. When the CPU resumes from WFE, it is
not necessary to clear the EXTI peripheral interrupt pending bit or the NVIC IRQ
channel pending bit as the pending bits corresponding to the event line is not set.
It may be necessary to clear the interrupt flag in the peripheral.
The device exits Standby and Shutdown low-power modes upon an external reset (NRST
pin), a rising or falling edge on one of enabled WKUPx pins, or upon an RTC or TAMP
event. On top of these, it exits Standby mode also upon an IWDG reset. See Figure 282:
| Mode entry | WFI (Wait for Interrupt) or WFE (Wait for Event) while: – SLEEPDEEP = 0 – No interrupt (for WFI) or event (for WFE) is pending Refer to the Cortex®-M0+ system control register. |
|  | On return from ISR while: – SLEEPDEEP = 0 and – SLEEPONEXIT = 1 – No interrupt is pending Refer to the Cortex®-M0+ system control register. |
| Mode exit | If WFI or return from ISR was used for entry Interrupt: refer to Table 61: Vector table If WFE was used for entry and SEVONPEND = 0: Wake-up event: refer to Section 13.3.2: EXTI direct event input wake-up If WFE was used for entry and SEVONPEND = 1: Interrupt even when disabled in NVIC: refer to Table 61: Vector table or Wake-up event: refer to Section 13.3.2: EXTI direct event input wake-up |
| Wake-up latency | None |
RTC block diagram.
After waking up from Standby or Shutdown mode, program execution restarts in the same
way as after a reset (boot pin sampling, option bytes loading, reset vector is fetched, etc.).
4.3.4
Sleep mode
I/O states in Sleep mode
In Sleep mode, all I/O pins keep the same state as in Run mode.
Entering Sleep mode
The device enters Sleep mode according to section Entering low-power modes, when the
SLEEPDEEP bit in the Cortex®-M0+ System Control register is clear.
Refer to Table 29: Sleep mode summary for details on how to enter Sleep mode.
Exiting Sleep mode
The device exits Sleep mode according to Exiting low-power modes.
Refer to Table 29: Sleep mode summary for more details on how to exit Sleep mode.

Table 29. Sleep mode summary
4.3.5
Low-power sleep mode (LP sleep)
Refer to the product datasheet for more details on voltage regulator and peripherals
operating conditions.
I/O states in Low-power sleep mode
In Low-power sleep mode, all I/O pins keep the same state as in Run mode.
| Mode entry | Low-power sleep mode is entered from the Low-power run mode. WFI (Wait for Interrupt) or WFE (Wait for Event) while: – SLEEPDEEP = 0 – No interrupt (for WFI) or event (for WFE) is pending Refer to the Cortex®-M0+ System Control register. |
|  | Low-power sleep mode is entered from the Low-power run mode. On return from ISR while: – SLEEPDEEP = 0 and – SLEEPONEXIT = 1 – No interrupt is pending Refer to the Cortex®-M0+ System Control register. |
| Mode exit | If WFI or Return from ISR was used for entry Interrupt: refer to Table 61: Vector table If WFE was used for entry and SEVONPEND = 0: Wake-up event: refer to Section 13.3.2: EXTI direct event input wake-up If WFE was used for entry and SEVONPEND = 1: Interrupt even when disabled in NVIC: refer to Table 61: Vector table Wake-up event: refer to Section 13.3.2: EXTI direct event input wake-up After exiting Low-power sleep mode, the device is in Low-power run mode. |
| Wake-up latency | None |
Entering Low-power sleep mode
The device enters Low-power sleep mode from Low-power run mode according to Entering
low-power modes, when the SLEEPDEEP bit in the Cortex®-M0+ System Control register is
clear.
Refer to Table 30: Low-power sleep mode summary for details on how to enter Low-power
sleep mode.
Exiting Low-power sleep mode
The device exits Low-power sleep mode according to Exiting low-power modes. When
exiting Low-power sleep mode by issuing an interrupt or an event, the device is in Low-
power run mode.
Refer to Table 30: Low-power sleep mode summary for details on how to exit Low-power
sleep mode.

Table 30. Low-power sleep mode summary
4.3.6
Stop 0 mode
The Stop 0 mode is based on the Cortex®-M0+ deepsleep mode combined with the
peripheral clock gating. The voltage regulator is configured in main regulator mode. In Stop
0 mode, all clocks in the VCORE domain are stopped; the PLL, the HSI16 and the HSE
oscillators are disabled. Some peripherals with the wake-up capability (I2C1, USART1,
USART2, and LPUART1) can switch on the HSI16 to receive a frame, and switch off the
HSI16 after receiving the frame if it is not a wake-up frame. In this case, the HSI16 clock is
propagated only to the peripheral requesting it.
SRAM and register contents are preserved.
The BOR is available in Stop 0 mode.
The BOR and PDR can be activated to sample periodically the supply voltage. This option
enabled by setting the ENB_ULP bit of the PWR_CR3 register allows decreasing the
current consumption in this mode, but any drop of the voltage below the operating
conditions between two active periods of the supply detector results in a non-generation of
PDR reset.
I/O states in Stop 0 mode
In the Stop 0 mode, all I/O pins keep the same state as in the Run mode.
Entering Stop 0 mode
The device enters Stop 0 mode according to section Entering low-power modes, when the
SLEEPDEEP bit in the Cortex®-M0+ System Control register is set.
Refer to Table 31: Stop 0 mode summary for details on how to enter Stop 0 mode.
If the flash memory programming is ongoing, the Stop 0 mode entry is delayed until the
memory access is finished.
If an access to the APB domain is ongoing, The Stop 0 mode entry is delayed until the APB
access is finished.
In Stop 0 mode, the following features can be selected by programming individual control
bits:
Independent watchdog (IWDG): the IWDG is started by writing to its Key register or by
hardware option. Once started, it cannot be stopped except upon a reset. See
Section 28.3: IWDG functional description.
real-time clock (RTC): this is configured by the RTCEN bit in the RTC domain control
register (RCC_BDCR).
Internal RC oscillator (LSI): this is configured by the LSION bit in the Control/status
register (RCC_CSR).
External 32.768 kHz oscillator (LSE): this is configured by the LSEON bit in the RTC
domain control register (RCC_BDCR).
Several peripherals can be used in Stop 0 mode and can add consumption if they are
enabled and clocked by LSI or LSE, or when they request the HSI16 clock: LPTIM1,
LPTIM2, USART1, USART2, LPUART, and I2C1.
The DAC, the comparators, and the PVD can be used in Stop 0 mode.
The ADC, the VREFBUF buffer, and the temperature sensor can consume power during the
Stop 0 mode, unless they are disabled before entering this mode.
Exiting Stop 0 mode
The device exits Stop 0 mode according to section Entering low-power modes.
Refer to Table 31: Stop 0 mode summary for details on how to exit Stop 0 mode.
When exiting Stop 0 mode by issuing an interrupt or a wake-up event, the HSISYS oscillator
is selected as system clock. If the device is configured to wake up in Low-power run mode,
the HSIDIV bits in RCC_CR register must be configured prior to entering Stop 0 mode to
provide a frequency not greater than 2 MHz.

| Mode entry | WFI (Wait for Interrupt) or WFE (Wait for Event) while: – SLEEPDEEP bit is set in Cortex®-M0+ System Control register – No interrupt (for WFI) or event (for WFE) is pending – LPMS = “000” in PWR_CR1 |
|  | On Return from ISR while: – SLEEPDEEP bit is set in Cortex®-M0+ System Control register – SLEEPONEXIT = 1 – No interrupt is pending – LPMS = “000” in PWR_CR1 |
|  | Note: To enter Stop 0 mode, all EXTI Line pending bits (in EXTI rising edge pending register 1 (EXTI_RPR1) and EXTI falling edge pending register 1 (EXTI_FPR1)), and the peripheral flags generating wake-up interrupts must be cleared. Otherwise, the Stop 0 mode entry procedure is ignored and program execution continues. |
| Mode exit | If WFI or Return from ISR was used for entry Any EXTI Line configured in Interrupt mode (the corresponding EXTI Interrupt vector must be enabled in the NVIC). The interrupt source can be external interrupts or peripherals with wake-up capability. Refer to Table 61: Vector table. If WFE was used for entry and SEVONPEND = 0: Any EXTI Line configured in event mode. Refer to Section 13.3.2: EXTI direct event input wake-up. If WFE was used for entry and SEVONPEND = 1: Any EXTI Line configured in Interrupt mode (even if the corresponding EXTI Interrupt vector is disabled in the NVIC). The interrupt source can be external interrupts or peripherals with wake-up capability. Refer to Table 61: Vector table. Wake-up event: refer to Section 13.3.2: EXTI direct event input wake-up |
| Wake-up latency | Longest wake-up time between HSI16 wake-up time and flash memory wake-up time from Stop 0 mode. |
When exiting Stop 0 mode, the device is either in Run mode (Range 1 or Range 2
depending on VOS bit in PWR_CR1) or in Low-power run mode if the bit LPR is set in the
Power control register 1 (PWR_CR1).

Table 31. Stop 0 mode summary
| Mode entry | WFI (Wait for Interrupt) or WFE (Wait for Event) while: – SLEEPDEEP bit is set in Cortex®-M0+ System Control register – No interrupt (for WFI) or event (for WFE) is pending – LPMS = “001” in PWR_CR1 |
|  | On Return from ISR while: – SLEEPDEEP bit is set in Cortex®-M0+ System Control register – SLEEPONEXIT = 1 – No interrupt is pending – LPMS = “001” in PWR_CR1 |
|  | Note: To enter Stop 1 mode, all EXTI Line pending bits (in EXTI rising edge pending register 1 (EXTI_RPR1) and EXTI falling edge pending register 1 (EXTI_FPR1)), and the peripheral flags generating wake-up interrupts must be cleared. Otherwise, the Stop 1 mode entry procedure is ignored and program execution continues. |
| Mode exit | If WFI or Return from ISR was used for entry Any EXTI Line configured in Interrupt mode (the corresponding EXTI Interrupt vector must be enabled in the NVIC). The interrupt source can be external interrupts or peripherals with wake-up capability. Refer to Table 61: Vector table. If WFE was used for entry and SEVONPEND = 0: Any EXTI Line configured in event mode. Refer to Section 13.3.2: EXTI direct event input wake-up. If WFE was used for entry and SEVONPEND = 1: Any EXTI Line configured in Interrupt mode (even if the corresponding EXTI Interrupt vector is disabled in the NVIC). The interrupt source can be external interrupts or peripherals with wake-up capability. Refer to Table 61: Vector table. Wake-up event: refer to Section 13.3.2: EXTI direct event input wake-up |
| Wake-up latency | Longest wake-up time between HSI16 wake-up time and regulator wake- up time from Low-power mode + flash memory wake-up time from Stop 1 mode. |
4.3.7
Stop 1 mode
The Stop 1 mode is the same as Stop 0 mode except that the main regulator is off, and only
the low-power regulator is on. Stop 1 mode can be entered from Run mode and from Low-
power run mode.
Refer to Table 32: Stop 1 mode summary for details on how to enter and exit Stop 1 mode.

Table 32. Stop 1 mode summary
4.3.8
Standby mode
The Standby mode allows to achieve the lowest power consumption with BOR. It is based
on the Cortex®-M0+ deepsleep mode, with the voltage regulators disabled (except when the
SRAM content is preserved). The PLL, the HSI16 and the HSE oscillators are also switched
off.
The content of the registers is lost except for the registers in the RTC domain and Standby
circuitry (see Figure 5). The SRAM content is lost except if the RRS bit is set in the
PWR_CR3 register. In this case the low-power regulator is on and provides the supply to the
SRAM only.
The BOR is available in Standby mode.
The BOR and PDR can be activated to sample periodically the supply voltage. This option
enabled by setting the ENB_ULP bit of the PWR_CR3 register allows to decrease the
current consumption in this mode, but any drop of the voltage below the operating
conditions between two active periods of the supply detector results in a non-generation of
PDR reset.
I/O states in Standby mode
In the Standby mode, the I/Os can be configured either with a pull-up (refer to PWR_PUCRx
registers (x=A, B, C, D, F), or with a pull-down (refer to PWR_PDCRx registers (x=A, B, C,
D, F)), or can be kept in analog mode.
The RTC outputs on PC13 and PA4 are functional in Standby mode. PC14 and PC15 used
for LSE are also functional. Up to six wake-up pins (WKUPx, x = 1 to 6) and the two tampers
are available.
Entering Standby mode
The device enters Standby mode according to Entering low-power modes, when the
SLEEPDEEP bit in the Cortex®-M0+ System Control register is set.
Refer to Table 33: Standby mode summary for details on how to enter Standby mode.
In Standby mode, the following features can be selected by programming individual control
bits:
Independent watchdog (IWDG): the IWDG is started by writing to its Key register or by
hardware option. Once started it cannot be stopped except by a reset. See
Section 28.3: IWDG functional description.
Real-time clock (RTC) and tamper (TAMP): this is configured by the RTCEN bit in the
RTC domain control register (RCC_BDCR)
Internal RC oscillator (LSI): this is configured by the LSION bit in the Control/status
register (RCC_CSR).
External 32.768 kHz oscillator (LSE): this is configured by the LSEON bit in the RTC
domain control register (RCC_BDCR)

| Mode entry | WFI (Wait for Interrupt) or WFE (Wait for Event) while: – SLEEPDEEP bit is set in Cortex®-M0+ System Control register – No interrupt (for WFI) or event (for WFE) is pending – LPMS = “011” in Power control register 1 (PWR_CR1) – WUFx bits are cleared in Power status register 1 (PWR_SR1) |
|  | On return from ISR while: – SLEEPDEEP bit is set in Cortex®-M0+ System Control register – SLEEPONEXIT = 1 – No interrupt is pending – LPMS = “011” in Power control register 1 (PWR_CR1) – WUFx bits are cleared in Power status register 1 (PWR_SR1) – The RTC flag corresponding to the chosen wake-up source (RTC Alarm A, RTC Alarm B, RTC wake-up, tamper or timestamp flags) is cleared |
| Mode exit | WKUPx pin edge, RTC event, TAMP event, external reset on NRST pin, IWDG reset, BOR |
| Wake-up latency | Reset phase |
Exiting Standby mode
The device exits Standby mode according to section Entering low-power modes. The SBF
status flag in the Power status register 1 (PWR_SR1) indicates that the device was in
Standby mode. All registers are reset after wake-up from Standby except for Power control
register 3 (PWR_CR3).
Refer to Table 33: Standby mode summary for more details on how to exit Standby mode.

Table 33. Standby mode summary
4.3.9
Shutdown mode
The Shutdown mode allows to achieve the lowest power consumption. It is based on the
deepsleep mode, with the voltage regulator disabled. The VCORE domain is consequently
powered off. The PLL, the HSI16, the LSI and the HSE oscillators are also switched off.
SRAM and register contents are lost except for registers in the RTC domain. The POR/PDR
and BOR are not available in Shutdown mode. No power voltage monitoring is possible in
this mode. As a result, the switch of the RTC domain to VBAT supply when VDD supply is lost
is not supported.
I/O states in Shutdown mode
In the Shutdown mode, the I/Os can be configured either with a pull-up (refer to
PWR_PUCRx registers (x=A, B, C, D, F), or with a pull-down (refer to PWR_PDCRx
registers (x=A, B, C, D, F)), or can be kept in analog state. However this configuration is lost
when exiting Shutdown mode due to the power-on reset.
The RTC outputs on PC13 are functional in Shutdown mode. PC14 and PC15 used for LSE
are also functional. Up to six wake-up pins (WKUPx, x = 1 to 6) and the two tampers are
available.
Entering Shutdown mode
The device enters Shutdown mode according to section Entering low-power modes, when
the SLEEPDEEP bit in the Cortex®-M0+ System Control register is set.
Refer to Table 34: Shutdown mode summary for details on how to enter Shutdown mode.
In Shutdown mode, the following features can be selected by programming individual
control bits:
Real-time clock (RTC) and tamper (TAMP): this is configured by the RTCEN bit in the
RTC domain control register (RCC_BDCR).
External 32.768 kHz oscillator (LSE): this is configured by the LSEON bit in the RTC
domain control register (RCC_BDCR).
Caution:
The RTC domain content is lost when VDD is powered down under Shutdown mode.

| Mode entry | WFI (Wait for Interrupt) or WFE (Wait for Event) while: – SLEEPDEEP bit is set in Cortex®-M0+ system control register – No interrupt (for WFI) or event (for WFE) is pending – LPMS[2:0] = 1XX in Power control register 1 (PWR_CR1) – WUFx bits are cleared in Power status register 1 (PWR_SR1) |
|  | On return from ISR while: – SLEEPDEEP bit is set in Cortex®-M0+ system control register – SLEEPONEXT = 1 – No interrupt is pending – LPMS[2:0] = 1XX in Power control register 1 (PWR_CR1) – WUFx bits are cleared in Power status register 1 (PWR_SR1) – The RTC flag corresponding to the chosen wake-up source (RTC Alarm A, RTC Alarm B, RTC wake-up, tamper or timestamp flags) is cleared |
| Mode exit | WKUPx pin edge, RTC event, TAMP event, external reset on NRST pin |
| Wake-up latency | Reset phase |
Exiting Shutdown mode
The device exits Shutdown mode according to section Exiting low-power modes. A power-
on reset occurs when exiting from Shutdown mode. All registers (except for the ones in the
RTC domain), the WUFx bits in PWR_SR1 register inclusive, are reset upon wake-up from
Shutdown.
Refer to Table 34: Shutdown mode summary for more details on how to exit Shutdown
mode.

Table 34. Shutdown mode summary
4.3.10
Auto-wake-up from low-power mode
The RTC can be used to wake-up the device from low-power mode without depending on
an external interrupt (Auto-wake-up mode). The RTC provides a programmable time base
for waking up from Stop (0, 1), Shutdown or Standby mode at regular intervals. For this
purpose, two of the three alternative RTC clock sources can be selected by programming
the RTCSEL[1:0] bits in the RTC domain control register (RCC_BDCR):
Low-power 32.768 kHz external crystal oscillator (LSE OSC)
This clock source provides a precise time base with very low-power consumption.
Low-power internal RC Oscillator (LSI)
This clock source has the advantage of saving the cost of the 32.768 kHz crystal. This
internal RC Oscillator is designed to add minimum power consumption.
To wake up from Stop mode with an RTC alarm or an RTC wake-up event, it is necessary to:
Configure the EXTI Line 19 to be sensitive to rising edge.
Configure the RTC to generate the wake-up event.
To wake up from Standby or Shutdown mode, there is no need to configure the EXTI line 19.
