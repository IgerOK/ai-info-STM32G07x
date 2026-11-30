# PWR — Power control (STM32G0x1, RM0444), ч.2/2, регистры
> Источник: ST RM0444 Rev 6, ch.4, 4.4 PWR registers, pp.137-154
> Ссылка: sources/rm0444-stm32g0x1-advanced-armbased-32bit-mcus-stmicroelectronics.pdf

4.4
PWR registers
The peripheral registers can be accessed by half-words (16-bit) or words (32-bit).
4.4.1
Power control register 1 (PWR_CR1)
Address offset: 0x00
Reset value: 0x0000 0208
This register is reset after wake-up from Standby mode.

LPR
VOS[1:0]
DBP
FPD_
LPSLP
FPD_
LPRUN
FPD_
STOP
LPMS[2:0]
Bits 31:15 Reserved, must be kept at reset value.
Bit 14 LPR: Low-power run
When this bit is set, the regulator is switched from main mode (MR) to low-power mode
(LPR).
Bits 13:11 Reserved, must be kept at reset value.
Bits 10:9 VOS: Voltage scaling range selection
00: Cannot be written (forbidden by hardware)
01: Range 1
10: Range 2
11: Cannot be written (forbidden by hardware)
Bit 8 DBP: Disable RTC domain write protection
In reset state, the RTC and backup registers are protected against parasitic write access.
This bit must be set to enable write access to these registers.
0: Access to RTC and backup registers disabled
1: Access to RTC and backup registers enabled
Bit 5 FPD_LPSLP: Flash memory powered down during Low-power sleep mode
This bit determines whether the flash memory is put in power-down mode or remains in idle
mode when the device enters Low-power sleep mode.
0: Flash memory idle
1: Flash memory powered down

4.4.2
Power control register 2 (PWR_CR2)
Address offset: 0x04
Reset value: 0x0000 0100
This register is reset when exiting Standby mode.

Bit 4 FPD_LPRUN: Flash memory powered down during Low-power run mode
This bit determines whether the flash memory is put in power-down mode or remains in idle
mode when the device enters Low-power run mode. The flash memory can be put in power-
down mode only when the user code is executed from SRAM.
0: Flash memory idle
1: Flash memory powered down
Bit 3 FPD_STOP: Flash memory powered down during Stop mode
This bit determines whether the flash memory is put in power-down mode or remains in idle
mode when the device enters Stop mode.
0: Flash memory idle
1: Flash memory powered down
Bits 2:0 LPMS[2:0]: Low-power mode selection
These bits select the low-power mode entered when CPU enters deepsleep mode.
000: Stop 0 mode
001: Stop 1 mode
010: Reserved
011: Standby mode
1xx: Shutdown mode
Note:
In Standby mode, SRAM contents are retained or not, depending on
RRS bit setting in PWR_CR3.
PVM_VDDIO2[2:0]
PVMEN
DAC
PVDRT[2:0]
PVDFT[2:0]
PVDE

Bits 31:11 Reserved, must be kept at reset value.
Bits 10:8 PVM_VDDIO2[2:0]: VDDIO2 supply voltage monitoring
This bitfield controls the voltage monitoring of VDDIO2 with respect to 1.2 V threshold and the
IOs in the VDDIO2 domain.
000: Monitoring disabled; IOs in isolation mode
001: Monitoring enabled; IOs enabled or in isolation mode, according to VDDIO2 level
110: Monitoring bypassed; IOs enabled
Other: Reserved
Note: This bitfield is only applicable on STM32G0B1xx and STM32G0C1xx. It is reserved on
the other products.
Bit 7 PVMENDAC: DAC supply voltage monitoring enable
This bit enables the monitoring of the DAC supply with respect to 1.8 V threshold.
0: Disable
1: Enable
Bits 6:4 PVDRT[2:0]: Programmable voltage detector rising threshold selection.
These bits select the PVD rising threshold:
000: VPVDR0 (around 2.1 V)
001: VPVDR1 (around 2.2 V)
010: VPVDR2 (around 2.5 V)
011: VPVDR3 (around 2.6 V)
100: VPVDR4 (around 2.7 V)
101: VPVDR5 (around 2.9 V)
110: VPVDR6 (around 3.0 V)
111: PVD_IN pin voltage
Note: If this bitfield is set to 111, the voltage on PVD_IN pin is internally compared with
VREFINT for both rising and falling threshold and the PVDFT[2:0] bitfield has no effect.
Note: These bits are write-protected when the PVD_LOCK bit is set in the SYSCFG_CFGR2
register. The protection can be reset only by a system reset.
Bits 3:1 PVDFT[2:0]: Programmable voltage detector falling threshold selection.
These bits select the PVD falling threshold:
000: VPVDF0 (around 2.0 V)
001: VPVDF1 (around 2.2 V)
010: VPVDF2 (around 2.4 V)
011: VPVDF3 (around 2.5 V)
100: VPVDF4 (around 2.6 V)
101: VPVDF5 (around 2.8 V)
110: VPVDF6 (around 2.9 V)
111: Not used
Note: The setting of this bitfield is ignored as long as the bitfield PVDRT[2:0] is set to 111.
Note: These bits are write-protected when the PVD_LOCK bit is set in the SYSCFG_CFGR2
register. The protection can be reset only by a system reset.
Bit 0 PVDE: Programmable voltage detector enable
0: Programmable voltage detector disable.
1: Programmable voltage detector enable.
Note: This bit is write-protected when the PVD_LOCK bit is set in the SYSCFG_CFGR2
register. The protection can be reset only by a system reset.

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| EIWUL | Res. | Res. | Res. | Res. | APC | ENB_ ULP | RRS | Res. | Res. | EWUP 6 | EWUP 5 | EWUP 4 | EWUP 3 | EWUP 2 | EWUP 1 |
| rw |  |  |  |  | rw | rw | rw |  |  | rw | rw | rw | rw | rw | rw |
4.4.3
Power control register 3 (PWR_CR3)
Address offset: 0x08
Reset value: 0x0000 8000
Access: Additional APB cycles are needed to access this register vs. a standard APB
This register is neither reset upon exiting Standby mode nor with the PWRRST bit of the

Bit 15 EIWUL: Enable internal wake-up line
0: Disable
1: Enable
Bits 14:11 Reserved, must be kept at reset value.
Bit 10 APC: Apply pull-up and pull-down configuration
This bit determines whether the I/O pull-up and pull-down configurations defined in the
PWR_PUCRx and PWR_PDCRx registers are applied.
0: Not applied
1: Applied
Bit 9 ENB_ULP: Ultra-low-power enable
Enable/disable periodical sampling of supply voltage in Stop and Standby modes for
detecting condition of PDR and BOR reset.
0: Disable (the supply voltage is monitored continuously)
1: Enable
When set, the supply voltage is sampled for PDR/BOR reset condition only periodically and
not continuously, in order to save power.
Caution:
When enabled, and if the supply voltage drops below the minimum
operating condition between two supply voltage samples, the reset
condition is missed and no reset is generated.
Bit 8 RRS: SRAM retention in Standby mode
The bit determines whether the SRAM is powered (from low-power regulator) and retains its
contents, or unpowered and loses its contents.
0: Unpowered - contents lost
1: Powered - contents retained
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | VBRS | VBE | Res. | Res. | WP6 | WP5 | WP4 | WP3 | WP2 | WP1 |
|  |  |  |  |  |  | rw | rw |  |  | rw | rw | rw | rw | rw | rw |
Bit 5 EWUP6: Enable WKUP6 wake-up pin
When this bit is set, the WKUP6 external wake-up pin is enabled and triggers a wake-up from
Standby or Shutdown mode when a rising or a falling edge occurs. The active edge is
configured through WP6 bit in the PWR_CR4 register.
Bit 4 EWUP5: Enable WKUP5 wake-up pin
When this bit is set, the WKUP5 external wake-up pin is enabled and triggers a wake-up from
Standby or Shutdown mode when a rising or a falling edge occurs.The active edge is
configured via the WP5 bit in the PWR_CR4 register.
Bit 3 EWUP4: Enable WKUP4 wake-up pin
When this bit is set, the WKUP4 external wake-up pin is enabled and triggers a wake-up from
Standby or Shutdown mode when a rising or a falling edge occurs. The active edge is
configured via the WP4 bit in the PWR_CR4 register.
Bit 2 EWUP3: Enable WKUP3 wake-up pin
When this bit is set, the WKUP3 external wake-up pin is enabled and triggers a wake-up from
Standby or Shutdown mode when a rising or a falling edge occurs. The active edge is
configured via the WP3 bit of the PWR_CR4 register.
Bit 1 EWUP2: Enable WKUP2 wake-up pin
When this bit is set, the WKUP2 external wake-up pin is enabled and triggers a wake-up from
Standby or Shutdown mode when a rising or a falling edge occurs. The active edge is
configured via the WP2 bit of the PWR_CR4 register.
Bit 0 EWUP1: Enable WKUP1 wake-up pin
When this bit is set, the WKUP1 external wake-up pin is enabled and triggers a wake-up from
Standby or Shutdown mode when a rising or a falling edge occurs. The active edge is
configured via the WP1 bit of the PWR_CR4 register.
4.4.4
Power control register 4 (PWR_CR4)
Address offset: 0x0C
Access: Additional APB cycles are needed to access this register vs. a standard APB
This register is neither reset upon exiting Standby mode nor with the PWRRST bit of the

4.4.5
Power status register 1 (PWR_SR1)
Address offset: 0x10
Access: 2 additional APB cycles are needed to read this register vs. a standard APB read.
This register is neither reset upon exiting Standby mode nor with the PWRRST bit of the
Bits 31:10 Reserved, must be kept at reset value.
Bit 9 VBRS: VBAT battery charging resistor selection
0: 5 kΩ
1: 1.5 kΩ
Bit 8 VBE: VBAT battery charging enable
0: Disable
1: Enable
Bit 5 WP6: WKUP6 wake-up pin polarity
WKUP6 external wake-up signal polarity (level or edge) triggering wake-up event:
Bit 4 WP5: WKUP5 wake-up pin polarity
WKUP5 external wake-up signal polarity (level or edge) triggering wake-up event:
Bit 3 WP4: WKUP4 wake-up pin polarity
WKUP4 external wake-up signal polarity (level or edge) triggering wake-up event:
Bit 2 WP3: WKUP3 wake-up pin polarity
WKUP3 external wake-up signal polarity (level or edge) triggering wake-up event:
Bit 1 WP2: WKUP2 wake-up pin polarity
WKUP2 external wake-up signal polarity (level or edge) triggering wake-up event:
Bit 0 WP1: WKUP1 wake-up pin polarity
WKUP1 external wake-up signal polarity (level or edge) triggering wake-up event:

4.4.6
Power status register 2 (PWR_SR2)
Address offset: 0x14
Reset value: 0b0000 0000 0000 0000 X00X XXXX X000 0000 (The bits in this register
reflect the actual status.)
WUFI
SBF
WUF6
WUF5
WUF4
WUF3
WUF2
WUF1
Bit 15 WUFI: Wake-up flag internal
This bit is set when a wake-up is detected on the internal wake-up line. It is cleared when all
internal wake-up sources are cleared.
Bits 14:9 Reserved, must be kept at reset value.
Bit 8 SBF: Standby flag
This bit is set by hardware when the device enters Standby mode and is cleared by setting
the CSBF bit in the PWR_SCR register, or by a power-on reset. It is not cleared by the
system reset.
0: The device did not enter Standby mode
1: The device entered Standby mode
Bit 5 WUF6: Wake-up flag 6
This bit is set when a wake-up event is detected on WKUP6 wake-up pin. It is cleared by
writing 1 in the CWUF6 bit of the PWR_SCR register.
Bit 4 WUF5: Wake-up flag 5
This bit is set when a wake-up event is detected on WKUP5 wake-up pin. It is cleared by
writing 1 in the CWUF5 bit of the PWR_SCR register.
Bit 3 WUF4: Wake-up flag 4
This bit is set when a wake-up event is detected on WKUP4 wake-up pin. It is cleared by
writing 1 in the CWUF4 bit of the PWR_SCR register.
Bit 2 WUF3: Wake-up flag 3
This bit is set when a wake-up event is detected on WKUP3 wake-up pin. It is cleared by
writing 1 in the CWUF3 bit of the PWR_SCR register.
Bit 1 WUF2: Wake-up flag 2
This bit is set when a wake-up event is detected on WKUP2 wake-up pin. It is cleared by
writing 1 in the CWUF2 bit of the PWR_SCR register.
Bit 0 WUF1: Wake-up flag 1
This bit is set when a wake-up event is detected on WKUP1 wake-up pin. It is cleared by
writing 1 in the CWUF1 bit of the PWR_SCR register.

PVMO
DAC
PVMO
VDDIO
PVDO
VOSF
REGLP
F
REGLP
S
FLASH
_RDY
Bit 15 PVMODAC: VDDA monitoring output flag
This flag indicates the readiness of the VDDA supply voltage (excess of PVM threshold of about
1.8 V).
0: VDDA ready
1: VDDA not ready
The flag is cleared when the PVM of the DAC is disabled (PVMENDAC = 0).
Bit 14 Reserved, must be kept at reset value.
Bit 13 PVMOVDDIO2: VDDIO2 supply voltage monitoring output flag
This flag indicates the readiness of the VDDIO2 supply voltage (excess of 1.2 V).
0: VDDIO2 ready
1: VDDIO2 not ready
The flag is cleared when the PVM of VDDIO2 is disabled (PVM_VDDIO2[0] = 0).
Note: This bitfield is only applicable on STM32G0B1xx and STM32G0C1xx. It is reserved on
the other products.
Bit 12 Reserved, must be kept at reset value.
Bit 11 PVDO: Programmable voltage detector output
0: VDD is above the selected PVD threshold
1: VDD is below the selected PVD threshold
Bit 10 VOSF: Voltage scaling flag
A delay is required for the internal regulator to be ready after the voltage scaling has been
changed. VOSF indicates that the regulator reached the voltage level defined with VOS bits
of the PWR_CR1 register.
0: The regulator is ready in the selected voltage range
1: The regulator output voltage is changing to the required voltage level
Bit 9 REGLPF: Low-power regulator flag
This flag is controlled by hardware. It indicates the regulator from which the core domain is
currently supplied. The core domain is supplied from the low-power regulator (LPR) while the
device is in Low-power run mode. Upon transiting to Run mode, it remains supplied from the
LPR until the main regulator (MR) becomes ready. Poll this flag before increasing the
product frequency.
0: The core domain is supplied from the main regulator (MR)
1: The core domain is supplied from the low-power regulator (LPR)

4.4.7
Power status clear register (PWR_SCR)
Address offset: 0x18
Access: three additional APB cycles are needed to write this register, compared to a
standard APB write.

Bit 8 REGLPS: Low-power regulator started
This bit provides the information whether the low-power regulator is ready after a power-on
reset or Standby/Shutdown. If the Standby mode is entered while REGLPS bit is still cleared,
the wake-up from Standby mode time may be increased.
0: The low-power regulator is not ready
1: The low-power regulator is ready
Bit 7 FLASH_RDY: Flash ready flag
This bit is set by hardware to indicate when the flash memory is ready to be accessed after
wake-up from power-down. To place the flash memory in power-down, set either
FPD_LPRUN, FPD_LPSLP or FPD_STOP bits.
0: Flash memory in power-down
1: Flash memory ready to be accessed
Note: If the system boots from SRAM, the user application must wait till FLASH_RDY bit is
set, prior to jumping to flash memory.
Bits 6:0 Reserved, must be kept at reset value.
CSBF
Bits 31:9 Reserved, must be kept at reset value.
Bit 8 CSBF: Clear standby flag
Setting this bit clears the SBF flag in the PWR_SR1 register.
Bit 5 CWUF6: Clear wake-up flag 6
Setting this bit clears the WUF6 flag in the PWR_SR1 register.
Bit 4 CWUF5: Clear wake-up flag 5
Setting this bit clears the WUF5 flag in the PWR_SR1 register.
Bit 3 CWUF4: Clear wake-up flag 4
Setting this bit clears the WUF4 flag in the PWR_SR1 register.

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| PU15 | PU14 | PU13 | PU12 | PU11 | PU10 | PU9 | PU8 | PU7 | PU6 | PU5 | PU4 | PU3 | PU2 | PU1 | PU0 |
| rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw |
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| PD15 | PD14 | PD13 | PD12 | PD11 | PD10 | PD9 | PD8 | PD7 | PD6 | PD5 | PD4 | PD3 | PD2 | PD1 | PD0 |
| rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw |
Bit 2 CWUF3: Clear wake-up flag 3
Setting this bit clears the WUF3 flag in the PWR_SR1 register.
Bit 1 CWUF2: Clear wake-up flag 2
Setting this bit clears the WUF2 flag in the PWR_SR1 register.
Bit 0 CWUF1: Clear wake-up flag 1
Setting this bit clears the WUF1 flag in the PWR_SR1 register.
4.4.8
Power Port A pull-up control register (PWR_PUCRA)
Address offset: 0x20
This register is neither reset upon exiting Standby mode nor with the PWRRST bit of the
Access: Additional APB cycles are needed to access this register vs. a standard APB

Bits 15:0 PUy: Port A pull-up bit y (y = 15 to 0)
Setting PUy bit while the corresponding PDy bit is zero and the APC bit of the PWR_CR3
register is set activates a pull-up device on the PA[y] I/O.
4.4.9
Power Port A pull-down control register (PWR_PDCRA)
Address offset: 0x24
Access: Additional APB cycles are needed to access this register vs. a standard APB
This register is neither reset upon exiting Standby mode nor with the PWRRST bit of the

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| PU15 | PU14 | PU13 | PU12 | PU11 | PU10 | PU9 | PU8 | PU7 | PU6 | PU5 | PU4 | PU3 | PU2 | PU1 | PU0 |
| rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw |
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| PD15 | PD14 | PD13 | PD12 | PD11 | PD10 | PD9 | PD8 | PD7 | PD6 | PD5 | PD4 | PD3 | PD2 | PD1 | PD0 |
| rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw |

Bits 15:0 PDy: Port A pull-down bit y (y = 15 to 0)
Setting PDy bit while the APC bit of the PWR_CR3 register is set activates a pull-down
device on the PA[y] I/O.
4.4.10
Power Port B pull-up control register (PWR_PUCRB)
Address offset: 0x28
Access: Additional APB cycles are needed to access this register vs. a standard APB
This register is neither reset upon exiting Standby mode nor with the PWRRST bit of the

Bits 15:0 PUy: Port B pull-up bit y (y = 15 to 0)
Setting PUy bit while the corresponding PDy bit is zero and the APC bit of the PWR_CR3
register is set activates a pull-up device on the PB[y] I/O.
4.4.11
Power Port B pull-down control register (PWR_PDCRB)
Address offset: 0x2C
Access: Additional APB cycles are needed to access this register vs. a standard APB
This register is neither reset upon exiting Standby mode nor with the PWRRST bit of the

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| PD15 | PD14 | PD13 | PD12 | PD11 | PD10 | PD9 | PD8 | PD7 | PD6 | PD5 | PD4 | PD3 | PD2 | PD1 | PD0 |
| rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw |

Bits 15:0 PDy: Port B pull-down bit y (y = 15 to 0)
Setting PDy bit while the APC bit of the PWR_CR3 register is set activates a pull-down
device on the PB[y] I/O.
4.4.12
Power Port C pull-up control register (PWR_PUCRC)
Address offset: 0x30
Access: Additional APB cycles are needed to access this register vs. a standard APB
This register is neither reset upon exiting Standby mode nor with the PWRRST bit of the

PU15
PU14

Bits 15:0 PUy: Port C pull-up bit y (y = 15 to 0)(1)
Setting PUy bit while the corresponding PDy bit is zero and the APC bit of the PWR_CR3
register is set activates a pull-up device on the PC[y] I/O.
In STM32G031xx and STM32G041xx as well as STM32G051xx and STM32G061xx devices, the
bits PD0 to PD5 and PD8 to PD12 are reserved.
4.4.13
Power Port C pull-down control register (PWR_PDCRC)
Address offset: 0x34
Access: Additional APB cycles are needed to access this register vs. a standard APB
This register is neither reset upon exiting Standby mode nor with the PWRRST bit of the

4.4.14
Power Port D pull-up control register (PWR_PUCRD)
Address offset: 0x38
Access: Additional APB cycles are needed to access this register vs. a standard APB
This register is neither reset upon exiting Standby mode nor with the PWRRST bit of the

4.4.15
Power Port D pull-down control register (PWR_PDCRD)
Address offset: 0x3C
Access: Additional APB cycles are needed to access this register vs. a standard APB
This register is neither reset upon exiting Standby mode nor with the PWRRST bit of the
Bits 15:0 PDy: Port C pull-down bit y (y = 15 to 0)(1)
Setting PDy bit while the APC bit of the PWR_CR3 register is set activates a pull-down
device on the PC[y] I/O.
In STM32G031xx and STM32G041xx as well as STM32G051xx and STM32G061xx devices, the
bits PD0 to PD5 and PD8 to PD12 are reserved.
PU15
PU14
Bits 15:0 PUy: Port D pull-up bit y (y = 15 to 0)(1)
Setting PUy bit while the corresponding PDy bit is zero and the APC bit of the PWR_CR3
register is set activates a pull-up device on the PD[y] I/O.
In STM32G071xx and STM32G081xx devices, the bits PU15 to PU10 and PU7 are reserved. In
STM32G031xx and STM32G041xx as well as in STM32G051xx and STM32G061xx devices,
PU15 to PU4 are reserved.

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| PD15 | PD14 | PD13 | PD12 | PD11 | PD10 | PD9 | PD8 | PD7 | PD6 | PD5 | PD4 | PD3 | PD2 | PD1 | PD0 |
| rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw |
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| PU15 | PU14 | PU13 | PU12 | PU11 | PU10 | PU9 | PU8 | PU7 | PU6 | PU5 | PU4 | PU3 | PU2 | PU1 | PU0 |
| rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw |

Bits 15:0 PDy: Port D pull-down bit y (y = 15 to 0)(1)
Setting PDy bit while the APC bit of the PWR_CR3 register is set activates a pull-down
device on the PD[y] I/O.
In STM32G071xx and STM32G081xx devices, the bits PD15 to PD10 and PD7 are reserved. In
STM32G031xx and STM32G041xx as well as in STM32G051xx and STM32G061xx devices,
PD15 to PD4 are reserved.
4.4.16
Power Port E pull-up control register (PWR_PUCRE)
Address offset: 0x40
Access: Additional APB cycles are needed to access this register vs. a standard APB
This register is neither reset upon exiting Standby mode nor with the PWRRST bit of the

Bits 15:0 PUy: Port E pull-up bit y (y = 15 to 0)(1)
Setting PUy bit while the corresponding PDy bit is zero and the APC bit of the PWR_CR3
register is set activates a pull-up device on the PE[y] I/O.
Only applies to STM32G0B1xx and STM32G0C1xx devices. Reserved for the other devices.
4.4.17
Power Port E pull-down control register (PWR_PDCRE)
Address offset: 0x44
Access: Additional APB cycles are needed to access this register vs. a standard APB
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| PD15 | PD14 | PD13 | PD12 | PD11 | PD10 | PD9 | PD8 | PD7 | PD6 | PD5 | PD4 | PD3 | PD2 | PD1 | PD0 |
| rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw |
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | PU13 | PU12 | PU11 | PU10 | PU9 | PU8 | PU7 | PU6 | PU5 | PU4 | PU3 | PU2 | PU1 | PU0 |
|  |  | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw |
This register is neither reset upon exiting Standby mode nor with the PWRRST bit of the

Bits 15:0 PDy: Port E pull-down bit y (y = 15 to 0)(1)
Setting PDy bit while the APC bit of the PWR_CR3 register is set activates a pull-down
device on the PE[y] I/O.
Only applies to STM32G0B1xx and STM32G0C1xx devices. Reserved for the other devices.
4.4.18
Power Port F pull-up control register (PWR_PUCRF)
Address offset: 0x48
Access: Additional APB cycles are needed to access this register vs. a standard APB
This register is neither reset upon exiting Standby mode nor with the PWRRST bit of the

Bits 31:14 Reserved, must be kept at reset value.
Bits 13:0 PUy: Port F pull-up bit y (y = 13 to 0)(1)
Setting PUy bit while the corresponding PDy bit is zero and the APC bit of the PWR_CR3
register is set activates a pull-up device on the PF[y] I/O.
Bits PU13 to PU3 only applies to STM32G0B1xx and STM32G0C1xx devices. Reserved for the
other devices.
4.4.19
Power Port F pull-down control register (PWR_PDCRF)
Address offset: 0x4C
Access: Additional APB cycles are needed to access this register vs. a standard APB
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | PD13 | PD12 | PD11 | PD10 | PD9 | PD8 | PD7 | PD6 | PD5 | PD4 | PD3 | PD2 | PD1 | PD0 |
|  |  | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw |
This register is neither reset upon exiting Standby mode nor with the PWRRST bit of the

Bits 31:14 Reserved, must be kept at reset value.
Bits 13:0 PDy: Port F pull-down bit y (y = 13 to 0)(1)
Setting PDy bit while the APC bit of the PWR_CR3 register is set activates a pull-down device
on the PF[y] I/O.
Bits PU13 to PU3 only applies to STM32G0B1xx and STM32G0C1xx devices. Reserved for the
other devices.
| Offset | Register | 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0x000 | PWR_CR1 | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | LPR | Res. | Res. | Res. | VOS [1:0] |  | DBP | Res. | Res. | FPD_LPSLP | FPD_LPRUN | FPD_STOP | LPMS [2:0] |  |  |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 |  |  |  | 0 | 1 | 0 |  |  | 0 | 0 | 1 | 0 | 0 | 0 |
| 0x004 | PWR_CR2 | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | USV | IOSV | PVMENUSB | PVMENDAC | PVDRT [2:0] |  |  | PVDFT [2:0] |  |  | PVDE |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x008 | PWR_CR3 | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | EIWUL | Res. | Res. | Res. | Res. | APC | ENB_ULP | RRS | Res. | Res. | EWUP6 | EWUP5 | EWUP4 | Res. | EWUP2 | EWUP1 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 0 | 0 | 0 |  |  | 0 | 0 | 0 |  | 0 | 0 |
| 0x00C | PWR_CR4 | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | VBRS | VBE | Res. | Res. | WP6 | WP5 | WP4 | Res. | WP2 | WP1 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 |  |  | 0 | 0 | 0 |  | 0 | 0 |
| 0x010 | PWR_SR1 | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | WUFI | Res. | Res. | Res. | Res. | Res. | Res. | SBF | Res. | Res. | WUF6 | WUF5 | WUF4 | Res. | WUF2 | WUF1 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 |  |  |  |  |  |  | 0 |  |  | 0 | 0 | 0 |  | 0 | 0 |
| 0x014 | PWR_SR2 | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | PVMODAC | Res. | Res. | PVMOUSB | PVDO | VOSF | REGLPF | REGLPS | FLASH_RDY | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 |  |  | 0 | 0 | 0 | 0 | 0 | 0 |  |  |  |  |  |  |  |
| 0x018 | PWR_SCR | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | CSBF | Res. | Res. | CWUF6 | CWUF5 | CWUF4 | Res. | CWUF2 | CWUF1 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 |  |  | 0 | 0 | 0 |  | 0 | 0 |
| 0x020 | PWR_PUCRA | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | PU15 | PU14 | PU13 | PU12 | PU11 | PU10 | PU9 | PU8 | PU7 | PU6 | PU5 | PU4 | PU3 | PU2 | PU1 | PU0 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x024 | PWR_PDCRA | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | PD15 | PD14 | PD13 | PD12 | PD11 | PD10 | PD9 | PD8 | PD7 | PD6 | PD5 | PD4 | PD3 | PD2 | PD1 | PD0 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x028 | PWR_PUCRB | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | PU15 | PU14 | PU13 | PU12 | PU11 | PU10 | PU9 | PU8 | PU7 | PU6 | PU5 | PU4 | PU3 | PU2 | PU1 | PU0 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x02C | PWR_PDCRB | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | PD15 | PD14 | PD13 | PD12 | PD11 | PD10 | PD9 | PD8 | PD7 | PD6 | PD5 | PD4 | PD3 | PD2 | PD1 | PD0 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x030 | PWR_PUCRC | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | PU15 | PU14 | PU13 | PU12 | PU11 | PU10 | PU9 | PU8 | PU7 | PU6 | PU5 | PU4 | PU3 | PU2 | PU1 | PU0 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x034 | PWR_PDCRC | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | PD15 | PD14 | PD13 | PD12 | PD11 | PD10 | PD9 | PD8 | PD7 | PD6 | PD5 | PD4 | PD3 | PD2 | PD1 | PD0 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
4.4.20
PWR register map

Table 35. PWR register map and reset values
Refer to Section 2.2 on page 60 for the register boundary addresses.
0x038
PWR_PUCRD
PU15
PU14
0x03C
PWR_PDCRD
PD15
PD14
PD13
PD12
PD11
PD10
PD9
PD8
PD7
PD6
PD5
PD4
PD3
PD2
PD1
PD0
0x040
PWR_PUCRE
PU15
PU14
0x044
PWR_PDCRE
PD15
PD14
PD13
PD12
PD11
PD10
PD9
PD8
PD7
PD6
PD5
PD4
PD3
PD2
PD1
PD0
0x048
PWR_PUCRF
0x04C
PWR_PDCRF
PD13
PD12
PD11
PD10
PD9
PD8
PD7
PD6
PD5
PD4
PD3
PD2
PD1
PD0
Table 35. PWR register map and reset values (continued)
Offset
Register
