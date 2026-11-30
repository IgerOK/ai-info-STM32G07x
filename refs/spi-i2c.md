# I2C — Inter-integrated circuit (STM32G0x1, RM0444), функционал
> Источник: ST RM0444 Rev 6, ch.32 I2C, 32.1-32.8, pp.919-968. Регистры — refs/spi-i2c-regs.md. SPI — refs/spi.md. Для G070 — refs/spi-i2c-g070.md
> Ссылка: sources/rm0444-stm32g0x1-advanced-armbased-32bit-mcus-stmicroelectronics.pdf

32
32.1
Introduction
The I2C peripheral handles the interface between the device and the serial I²C (inter-
integrated circuit) bus. It provides multicontroller capability, and controls all I²C-bus-specific
sequencing, protocol, arbitration and timing. It supports Standard-mode (Sm), Fast-mode
(Fm) and Fast-mode Plus (Fm+).
The I2C peripheral is also SMBus (system management bus) and PMBus® (power
management bus) compatible.
It can use DMA to reduce the CPU load.
32.2
I2C main features
I²C-bus specification rev03 compatibility:
Target and controller modes
Multicontroller capability
Standard-mode (up to 100 kHz)
Fast-mode (up to 400 kHz)
Fast-mode Plus (up to 1 MHz)
7-bit and 10-bit addressing mode
Multiple 7-bit target addresses (2 addresses, 1 with configurable mask)
All 7-bit-addresses acknowledge mode
General call
Programmable setup and hold times
Easy-to-use event management
Clock stretching (optional)
1-byte buffer with DMA capability
Programmable analog and digital noise filters
SMBus specification rev 3.0 compatibility(a):
Hardware PEC (packet error checking) generation and verification with ACK
control
Command and data acknowledge control
Address resolution protocol (ARP) support
Host and device support
SMBus alert
Timeouts and idle condition detection
PMBus rev 1.3 standard compatibility
Independent clock
a.
To check the compliance of the GPIOs selected for SMBus with the specified logical levels, refer to the
product datasheet.

| I2C features(1) | I2C1 | I2C2 | I2C3(2) |
|---|---|---|---|
| 7-bit addressing mode | X | X | X |
| 10-bit addressing mode | X | X | X |
| Standard-mode (up to 100 kbit/s) | X | X | X |
| Fast-mode (up to 400 kbit/s) | X | X | X |
| Fast-mode Plus with 20 mA output drive I/Os (up to 1 Mbit/s) | X | X | X |
| Independent clock | X | X(2) / - | - |
| Wake-up from Stop mode | X | X(2) / - | - |
| SMBus/PMBus | X | X(2) / - | - |
Wake-up from Stop mode on address match
For information on I2C instantiation, refer to Section 32.3: I2C implementation.
32.3
I2C implementation
This section provides an implementation overview with respect to the I2C instantiation.

Table 165. I2C implementation
X = supported.
Available on / applies to STM32G0B1xx and STM32G0C1xx devices only.
32.4
I2C functional description
In addition to receiving and transmitting data, the peripheral converts them from serial to
parallel format and vice versa. The interrupts are enabled or disabled by software. The
peripheral is connected to the I²C-bus through a data pin (SDA) and a clock pin (SCL). It
supports Standard-mode (up to 100 kHz), Fast-mode (up to 400 kHz), and Fast-mode Plus
(up to 1 MHz) I²C-bus.
The peripheral can also be connected to an SMBus, through the data pin (SDA), the clock
pin (SCL), and an optional SMBus alert pin (SMBA). Refer to Section 32.3: I2C
implementation for the relevant I2C instances.
The independent clock function allows the I2C communication speed to be independent of
the PCLK frequency.
For I2C I/Os supporting 20 mA output current drive for Fast-mode Plus operation, the driving
capability is enabled through control bits in the system configuration block(SYSCFG).
32.4.1
I2C block diagram
Figure 284. Block diagram
The block diagram shows a functional superset. Refer to Section 32.3: I2C implementation
for information relative to different instances of the I2C peripheral. The instances not
supporting features such as SMBus and wake-up from Stop mode do not include the
corresponding blocks. The instances not supporting the independent clock function use
PCLK for clocking both the kernel and the registers.
MSv46198V4
I2CCLK
Wake-up
on
address
match
SMBUS
generation/
check
Shift register
Data control
SMBus
timeout
check
Clock control
Controller clock
generation
Target clock
stretching
SMBus alert
control/status
Digital
noise
filter
I2C_SCL
I2C_SMBA
Registers
APB bus
GPIO
logic
Analog
noise
filter
Digital
noise
filter
I2C_SDA
GPIO
logic
Analog
noise
filter
i2c_pclk
i2c_ker_ck
PCLK

| Pin name | Signal type | Description |
|---|---|---|
| I2C_SDA | Bidirectional | I²C-bus data |
| I2C_SCL | Bidirectional | I²C-bus clock |
| I2C_SMBA | Bidirectional | SMBus alert |
| Internal signal name | Signal type | Description |
|---|---|---|
| i2c_ker_ck | Input | I2C kernel clock, also named I2CCLK in this document |
| i2c_pclk | Input | I2C APB clock |
| i2c_it | Output | I2C interrupts, refer to Table 181 for the list of interrupt sources |
| i2c_rx_dma | Output | I2C receive data DMA request (I2C_RX) |
| i2c_tx_dma | Output | I2C transmit data DMA request (I2C_TX) |
32.4.2
I2C pins and internal signals
Table 166. I2C input/output pins
Table 167. I2C internal input/output signals
32.4.3
I2C clock requirements
The I2C kernel is clocked by I2CCLK.
The I2CCLK period tI2CCLK must respect the following conditions:
tI2CCLK < (tLOW - tfilters) / 4
tI2CCLK < tHIGH
where tLOW is the SCL low time, tHIGH is the SCL high time, and tfilters is the sum of the
analog and digital filter delays (when enabled).
The digital filter delay is DNF[3:0] x tI2CCLK.
The PCLK clock period tPCLK must respect the condition tPCLK < 4/3 tSCL, where tSCL is the
SCL period.
When the I2C kernel is clocked by PCLK, this clock must respect the conditions for tI2CCLK.
32.4.4
I2C mode selection
The peripheral can operate as:
Target transmitter
Target receiver
Controller transmitter
Controller receiver
By default, the peripheral operates in target mode. It automatically switches from target to
controller mode upon generating START condition, and from controller to target mode upon
arbitration loss or upon generating STOP condition. This allows the use of the I2C
peripheral in a multicontroller I²C-bus environment.
Communication flow
In controller mode, the I2C peripheral initiates a data transfer and generates the clock
signal. Serial data transfers always begin with a START condition and end with a STOP
condition. Both START and STOP conditions are generated in controller mode by software.
In target mode, the peripheral recognizes its own 7-bit or 10-bit address, and the general
call address. The general call address detection can be enabled or disabled by software.
The reserved SMBus addresses can also be enabled by software.
Data and addresses are transferred as 8-bit bytes, MSB first. The address is contained in
the first byte (7-bit addressing) or in the first two bytes (10-bit addressing) following the
START condition. The address is always transmitted in controller mode.
The following figure shows the transmission of a single byte. The controller generates nine
SCL pulses. The transmitter sends the eight data bits to the receiver with the SCL pulses 1
to 8. Then the receiver sends the acknowledge bit to the transmitter with the ninth SCL
pulse.
Figure 285. I²C-bus protocol
The acknowledge can be enabled or disabled by software. The own addresses of the I2C
peripheral can be selected by software.
32.4.5
I2C initialization
Enabling and disabling the peripheral
Before enabling the I2C peripheral, configure and enable its clock through the RCC, and
initialize its control registers.
The I2C peripheral can then be enabled by setting the PE bit of the I2C_CR1 register.
Disabling the I2C peripheral by clearing the PE bit resets the I2C peripheral. Refer to
Section 32.4.6 for more details.
Noise filters
Before enabling the I2C peripheral by setting the PE bit of the I2C_CR1 register, the user
must configure the analog and/or digital noise filters, as required.
MS19854V1
SDA
Start
condition
Stop
condition
MSB
ACK
8
9

| Item | Analog filter | Digital filter |
|---|---|---|
| Filtering capacity(1) | ≥ 50 ns | One to fifteen I2CCLK periods |
| Benefits | Available in Stop mode | – Programmable filtering capacity – Extra filtering capability versus I²C-bus specification requirements – Stable filtering capacity |
| Drawbacks | Filtering capacity variation with temperature, voltage, and silicon process | Wake-up from Stop mode on address match not supported when the digital filter is enabled |
The analog noise filter on the SDA and SCL inputs complies with the I²C-bus specification
which requires, in Fast-mode and Fast-mode Plus, the suppression of spikes shorter than
50 ns. Enabled by default, it can be disabled by setting the ANFOFF bit.
The digital filter is controlled through the DNF[3:0] bitfield of the I2C_CR1 register. When it is
enabled, the internal SCL and SDA signals only take the level of their corresponding I²C-bus
line when remaining stable for more than DNF[3:0] periods of I2CCLK. This allows
suppressing spikes shorter than the filtering capacity period programmable from one to
fifteen I2CCLK periods.
The following table compares the two filters.

Table 168. Comparison of analog and digital filters
Maximum duration of spikes that the filter can suppress
The filter configuration cannot be changed when the I2C peripheral is enabled.
I2C timings
To ensure correct data hold and setup times, the corresponding timings must be configured
through the PRESC[3:0], SCLDEL[3:0], and SDADEL[3:0] bitfields of the I2C_TIMINGR
The STM32CubeMX tool calculates and provides the I2C_TIMINGR content in the I2C
configuration window.
Figure 286. Setup and hold timings
When the SCL falling edge is internally detected, the delay tSDADEL (impacting the hold time
tHD;DAT) is inserted before sending SDA output:
tSDADEL = SDADEL x tPRESC + tI2CCLK, where tPRESC = (PRESC + 1) x tI2CCLK.
The total SDA output delay is:
tSYNC1 + {[SDADEL x (PRESC + 1) + 1] x tI2CCLK}
The tSYNC1 duration depends upon:
SCL falling slope
input delay tAF(min) < tAF < tAF(max) introduced by the analog filter (if enabled)
input delay tDNF = DNF x tI2CCLK introduced by the digital filter (if enabled)
delay due to SCL synchronization to I2CCLK clock (two to three I2CCLK periods)
To bridge the undefined region of the SCL falling edge, the user must set SDADEL[3:0] so
as to fulfill the following condition:
{tf(max) + tHD;DAT(min) - tAF(min) - [(DNF + 3) x tI2CCLK]} / {(PRESC + 1) x tI2CCLK} ≤SDADEL
SDADEL ≤ {tHD;DAT (max) - tAF(max) - [(DNF + 4) x tI2CCLK]} / {(PRESC + 1) x tI2CCLK}
MSv40108V1
tSYNC1
SCL falling edge internal
detection
SDADEL: SCL stretched low by the I2C
SDA output delay
SDA
DATA HOLD TIME
tHD;DAT
SCLDEL
SCL stretched low by the I2C
SDA
DATA SETUP TIME
tSU;STA
Data hold time: in case of transmission, the data is sent on SDA output after
the SDADEL delay, if it is already available in I2C_TXDR.
Data setup time: in case of transmission, the SCLDEL counter starts
when the data  is sent on SDA output.

| Symbol | Parameter | Standard-mode (Sm) |  | Fast-mode (Fm) |  | Fast-mode Plus (Fm+) |  | SMBus |  | Unit |
|---|---|---|---|---|---|---|---|---|---|---|
|  |  | Min | Max | Min | Max | Min | Max | Min | Max |  |
| t HD;DAT | Data hold time | 0 | - | 0 | - | 0 | - | 0.3 | - | µs |
| t VD;DAT | Data valid time | - | 3.45 | - | 0.9 | - | 0.45 | - | - |  |
| t SU;DAT | Data setup time | 250 | - | 100 | - | 50 | - | 250 | - | ns |
| t r | Rise time of both SDA and SCL signals | - | 1000 | - | 300 | - | 120 | - | 1000 |  |
| t f | Fall time of both SDA and SCL signals | - | 300 | - | 300 | - | 120 | - | 300 |  |
tAF(min) and tAF(max) are only part of the condition when the analog filter is enabled. Refer to
the device datasheet for tAF values.
The tHD;DAT time can at maximum be 3.45 µs for Standard-mode, 0.9 µs for Fast-mode, and
0.45 µs for Fast-mode Plus. It must be lower than the maximum of tVD;DAT by a transition
time. This maximum must only be met if the device does not stretch the LOW period (tLOW)
of the SCL signal. When it stretches SCL, the data must be valid by the set-up time before it
releases the clock.
The SDA rising edge is usually the worst case. The previous condition then becomes:
SDADEL ≤ {tVD;DAT (max) - tr (max) - tAF (max) - [(DNF + 4) x tI2CCLK]} / {(PRESC + 1) x tI2CCLK}
This condition can be violated when NOSTRETCH = 0, because the device stretches SCL
low to guarantee the set-up time, according to the SCLDEL[3:0] value.
After tSDADEL, or after sending SDA output when the target had to stretch the clock because
the data was not yet written in I2C_TXDR register, the SCL line is kept at low level during
the setup time. This setup time is tSCLDEL = (SCLDEL + 1) x tPRESC, where
tPRESC = (PRESC + 1) x tI2CCLK. tSCLDEL impacts the setup time tSU;DAT.
To bridge the undefined region of the SDA transition (rising edge usually worst case), the
user must program SCLDEL[3:0] so as to fulfill the following condition:
{[tr (max) + tSU;DAT (min)] / [(PRESC + 1) x tI2CCLK]} - 1 ≤ SCLDEL
Refer to the following table for tf, tr, tHD;DAT, tVD;DAT , and tSU;DAT standard values.
Use the SDA and SCL real transition time values measured in the application to widen the
scope of allowed SDADEL[3:0] and SCLDEL[3:0] values. Use the maximum SDA and SCL
transition time values defined in the standard to make the device work reliably regardless of
the application.
At every clock pulse, after SCL falling edge detection, I2C operating as controller or target
stretches SCL low during at least [(SDADEL + SCLDEL + 1) x (PRESC + 1) + 1] x tI2CCLK, in both
transmission and reception modes. In transmission mode, if the data is not yet written in
I2C_TXDR when SDA delay elapses, the I2C peripheral keeps stretching SCL low until the
next data is written. Then new data MSB is sent on SDA output, and SCLDEL counter starts,
continuing stretching SCL low to guarantee the data setup time.
When the NOSTRETCH bit is set in target mode, the SCL is not stretched. The
SDADEL[3:0] must then be programmed so that it ensures a sufficient setup time.
         Table 169. I²C-bus and SMBus specification data setup and hold times
Additionally, in controller mode, the SCL clock high and low levels must be configured by
programming the PRESC[3:0], SCLH[7:0], and SCLL[7:0] bitfields of the I2C_TIMINGR
When the SCL falling edge is internally detected, the I2C peripheral releasing the SCL
output after the delay tSCLL = (SCLL + 1) x tPRESC, where tPRESC = (PRESC + 1) x tI2CCLK. The
tSCLL delay impacts the SCL low time tLOW.
When the SCL rising edge is internally detected, the I2C peripheral forces the SCL output to
low level after the delay tSCLH = (SCLH + 1) x tPRESC, where tPRESC = (PRESC + 1) x tI2CCLK. The
tSCLH impacts the SCL high time tHIGH.
Refer to I2C controller initialization for more details.
Changing the timing configuration and the NOSTRETCH configuration is not allowed when
the I2C peripheral is enabled. Like the timing settings, the target NOSTRETCH settings
must also be done before enabling the peripheral. Refer to I2C target initialization for more
details.
Figure 287. I2C initialization flow
32.4.6
I2C reset
The reset of the I2C peripheral is performed by clearing the PE bit of the I2C_CR1 register.
It has the effect of releasing the SCL and SDA lines. Internal state machines are reset and
the communication control bits and the status bits revert to their reset values. This reset
does not impact the configuration registers.
The impacted register bits are:
I2C_CR2 register: START, STOP, PECBYTE, and NACK
I2C_ISR register: BUSY, TXE, TXIS, RXNE, ADDR, NACKF, TCR, TC, STOPF, BERR,
ARLO, PECERR, TIMEOUT, ALERT, and OVR
MS19847V3
Clear PE bit in I2C_CR1
Initial settings
Configure ANFOFF and DNF[3:0] in I2C_CR1
Configure PRESC[3:0], SDADEL[3:0], SCLDEL[3:0],
SCLH[7:0], and SCLL[7:0]  in I2C_TIMINGR
Configure NOSTRETCH in I2C_CR1
Set PE bit in I2C_CR1

The PECBYTE, PECERR, TIMOUT, and ALERT bits only apply to I2C instances supporting
SMBus.
PE must be kept low during at least three APB clock cycles to perform the I2C reset. To
ensure this, perform the following software sequence:
Write PE = 0
Check PE = 0
3.
Write PE = 1
32.4.7
I2C data transfer
The data transfer is managed through transmit and receive data registers and a shift
Reception
The SDA input fills the shift register. After the eighth SCL pulse (when the complete data
byte is received), the shift register is copied into the I2C_RXDR register if it is empty
(RXNE = 0). If RXNE = 1, which means that the previous received data byte has not yet
been read, the SCL line is stretched low until I2C_RXDR is read. The stretch occurs
between the eighth and the ninth SCL pulse (before the acknowledge pulse).
Figure 288. Data reception
Shift register
ACK pulse
data0
ACK pulse
I2C_RXDR
rd data1
rd data0
stretch
MS19848V1

Transmission
If the I2C_TXDR register is not empty (TXE = 0), its content is copied into the shift register
after the ninth SCL pulse (the acknowledge pulse). Then the shift register content is shifted
out on the SDA line. If TXE = 1, which means that no data is written yet in I2C_TXDR, the
SCL line is stretched low until I2C_TXDR is written. The stretch starts after the ninth SCL
pulse.
Figure 289. Data transmission
Hardware transfer management
The I2C features an embedded byte counter to manage byte transfer and to close the
communication in various modes, such as:
NACK, STOP and ReSTART generation in controller mode
ACK control in target receiver mode
PEC generation/checking, on I2C instances supporting SMBus
In controller mode, the byte counter is always used. By default, it is disabled in target mode.
It can be enabled by software, by setting the SBC (target byte control) bit of the I2C_CR1
The number of bytes to transfer is programmed in the NBYTES[7:0] bitfield of the I2C_CR2
register. If this number is greater than 255, or if a receiver wants to control the acknowledge
value of a received data byte, the reload mode must be selected, by setting the RELOAD bit
of the I2C_CR2 register. In this mode, the TCR flag is set when the number of bytes
programmed in NBYTES[7:0] is transferred (when the associated counter reaches zero),
and an interrupt is generated if TCIE is set. SCL is stretched as long as the TCR flag is set.
TCR is cleared by software when NBYTES[7:0] is written to a non-zero value.
When NBYTES[7:0] is reloaded with the last number of bytes to transfer, the RELOAD bit
must be cleared.
MS19849V1
Shift register
ACK pulse
data0
ACK pulse
I2C_TXDR
wr data1
wr data2
stretch

| Function | SBC bit | RELOAD bit | AUTOEND bit |
|---|---|---|---|
| Controller Tx/Rx NBYTES + STOP | X | 0 | 1 |
| Controller Tx/Rx + NBYTES + RESTART | X | 0 | 0 |
| Target Tx/Rx, all received bytes ACKed | 0 | X | X |
| Target Rx with ACK control | 1 | 1 | X |
When RELOAD = 0 in controller mode, the counter can be used in two modes:
Automatic end (AUTOEND = 1 in the I2C_CR2 register). In this mode, the controller
automatically sends a STOP condition once the number of bytes programmed in the
NBYTES[7:0] bitfield is transferred.
Software end (AUTOEND = 0 in the I2C_CR2 register). In this mode, a software action
is expected once the number of bytes programmed in the NBYTES[7:0] bitfield is
transferred; the TC flag is set and an interrupt is generated if the TCIE bit is set. The
SCL signal is stretched as long as the TC flag is set. The TC flag is cleared by software
when the START or STOP bit of the I2C_CR2 register is set. This mode must be used
when the controller wants to send a RESTART condition.
The AUTOEND bit has no effect when the RELOAD bit is set.

Table 170. I2C configuration
32.4.8
I2C target mode
I2C target initialization
To work in target mode, the user must enable at least one target address. The I2C_OAR1
and I2C_OAR2 registers are available to program the target own addresses OA1 and OA2,
respectively.
OA1 can be configured either in 7-bit (default) or in 10-bit addressing mode, by setting the
OA1MODE bit of the I2C_OAR1 register.
OA1 is enabled by setting the OA1EN bit of the I2C_OAR1 register.
If an additional target addresses are required, the second target address OA2 can be
configured. Up to seven OA2 LSBs can be masked, by configuring the OA2MSK[2:0] bitfield
of the I2C_OAR2 register. Therefore, for OA2MSK[2:0] configured from 1 to 6, only
OA2[7:2], OA2[7:3], OA2[7:4], OA2[7:5], OA2[7:6], or OA2[7] are compared with the
received address. When OA2MSK[2:0] is other than 0, the address comparator for OA2
excludes the I2C reserved addresses (0000 XXX and 1111 XXX) and they are not
acknowledged. If OA2MSK[2:0] = 7, all received 7-bit addresses are acknowledged (except
reserved addresses). OA2 is always a 7-bit address.
When enabled through the specific bit, the reserved addresses can be acknowledged if they
are programmed in the I2C_OAR1 or I2C_OAR2 register with OA2MSK[2:0] = 0.
OA2 is enabled by setting the OA2EN bit of the I2C_OAR2 register.
The general call address is enabled by setting the GCEN bit of the I2C_CR1 register.
When the I2C peripheral is selected by one of its enabled addresses, the ADDR interrupt
status flag is set, and an interrupt is generated if the ADDRIE bit is set.
By default, the target uses its clock stretching capability, which means that it stretches the
SCL signal at low level when required, to perform software actions. If the controller does not
support clock stretching, I2C must be configured with NOSTRETCH = 1 in the I2C_CR1
After receiving an ADDR interrupt, if several addresses are enabled, the user must read the
ADDCODE[6:0] bitfield of the I2C_ISR register to check which address matched. The DIR
flag must also be checked to know the transfer direction.
Target with clock stretching
As long as the NOSTRETCH bit of the I2C_CR1 register is zero (default), the I2C peripheral
operating as an I²C-bus target stretches the SCL signal in the following situations:
The ADDR flag is set and the received address matches with one of the enabled target
addresses.
The stretch is released when the software clears the ADDR flag by setting the
ADDRCF bit.
In transmission, the previous data transmission is completed and no new data is written
in I2C_TXDR register, or the first data byte is not written when the ADDR flag is cleared
(TXE = 1).
The stretch is released when the data is written to the I2C_TXDR register.
In reception, the I2C_RXDR register is not read yet and a new data reception is
completed.
The stretch is released when I2C_RXDR is read.
In target byte control mode (SBC bit set) with reload (RELOAD bit set), the last data
byte transfer is finished (TCR bit set).
The stretch is released when then TCR is cleared by writing a non-zero value in the
NBYTES[7:0] bitfield.
After SCL falling edge detection.
The stretch is released after [(SDADEL + SCLDEL + 1) x (PRESC+ 1) + 1] x tI2CCLK
period.
Target without clock stretching
As long as the NOSTRETCH bit of the I2C_CR1 register is set, the I2C peripheral operating
as an I²C-bus target does not stretch the SCL signal.
The SCL clock is not stretched while the ADDR flag is set.
In transmission, the data must be written in the I2C_TXDR register before the first SCL
pulse corresponding to its transfer occurs. If not, an underrun occurs, the OVR flag is set in
the I2C_ISR register and an interrupt is generated if the ERRIE bit of the I2C_CR1 register
is set. The OVR flag is also set when the first data transmission starts and the STOPF bit is
still set (has not been cleared). Therefore, if the user clears the STOPF flag of the previous
transfer only after writing the first data to be transmitted in the next transfer, it ensures that
the OVR status is provided, even for the first data to be transmitted.
In reception, the data must be read from the I2C_RXDR register before the ninth SCL pulse
(ACK pulse) of the next data byte occurs. If not, an overrun occurs, the OVR flag is set in the
I2C_ISR register, and an interrupt is generated if the ERRIE bit of the I2C_CR1 register is
set.

Target byte control mode
To allow byte ACK control in target reception mode, the target byte control mode must be
enabled, by setting the SBC bit of the I2C_CR1 register. This is required to comply with
SMBus standards.
The reload mode must be selected to allow byte ACK control in target reception mode
(RELOAD = 1). To get control of each byte, NBYTES[7:0] must be initialized to 0x1 in the
ADDR interrupt subroutine, and reloaded to 0x1 after each received byte. When the byte is
received, the TCR bit is set, stretching the SCL signal low between the eighth and the ninth
SCL pulse. The user can read the data from the I2C_RXDR register, and then decide to
acknowledge it or not by configuring the ACK bit of the I2C_CR2 register. The SCL stretch is
released by programming NBYTES to a non-zero value: the acknowledge or
not-acknowledge is sent and the next byte can be received.
NBYTES[7:0] can be loaded with a value greater than 0x1. Receiving then continues until
the corresponding number of bytes are received.
The SBC bit must be configured when the I2C peripheral is disabled, when the target is not
addressed, or when ADDR = 1.
The RELOAD bit value can be changed when ADDR = 1, or when TCR = 1.
The target byte control mode is not compatible with NOSTRETCH mode. Setting SBC when
NOSTRETCH = 1 is not allowed.
Figure 290. Target initialization flow
SBC must be set to support SMBus features.

MSv19850V4
Initial settings
Target
initialization
Clear OA1EN and OA2EN in I2C_OAR1/I2C_OAR2
Configure OA1[9:0], OA1MODE, OA1EN, OA2[6:0],
OA2MSK[2:0], OA2EN, and GCEN
Optional: Configure SBC in I2C_CR1(1)
Enable interrupts and/or DMA in I2C_CR1

Target transmitter
A transmit interrupt status (TXIS) flag is generated when the I2C_TXDR register becomes
empty. An interrupt is generated if the TXIE bit of the I2C_CR1 register is set.
The TXIS flag is cleared when the I2C_TXDR register is written with the next data byte to
transmit.
When NACK is received, the NACKF flag is set in the I2C_ISR register and an interrupt is
generated if the NACKIE bit of the I2C_CR1 register is set. The target automatically
releases the SCL and SDA lines to let the controller perform a STOP or a RESTART
condition. The TXIS bit is not set when a NACK is received.
When STOP is received and the STOPIE bit of the I2C_CR1 register is set, the STOPF flag
of the I2C_ISR register is set and an interrupt is generated. In most applications, the SBC bit
is usually programmed to 0. In this case, if TXE = 0 when the target address is received
(ADDR = 1), the user can choose either to send the content of the I2C_TXDR register as the
first data byte, or to flush the I2C_TXDR register, by setting the TXE bit in order to program
a new data byte.
In target byte control mode (SBC = 1), the number of bytes to transmit must be programmed
in NBYTES[7:0] in the address match interrupt subroutine (ADDR = 1). In this case, the
number of TXIS events during the transfer corresponds to the value programmed in
NBYTES[7:0].
When NOSTRETCH = 1, the SCL clock is not stretched while the ADDR flag is set, so the
user cannot flush the I2C_TXDR register content in the ADDR subroutine to program the
first data byte. The first data byte to send must be previously programmed in the I2C_TXDR
register:
This data can be the one written in the last TXIS event of the previous transmission
message.
If this data byte is not the one to send, the I2C_TXDR register can be flushed, by
setting the TXE bit, to program a new data byte. The STOPF bit must be cleared only
after these actions. This guarantees that they are executed before the first data
transmission starts, following the address acknowledge.
If STOPF is still set when the first data transmission starts, an underrun error is
generated (the OVR flag is set).
If a TXIS event (transmit interrupt or transmit DMA request) is required, the user must
set the TXIS bit in addition to the TXE bit, to generate the event.

Figure 291. Transfer sequence flow for I2C target transmitter, NOSTRETCH = 0
MSv19851V3
Target
Read ADDCODE and DIR in I2C_ISR
Optional: Set I2C_ISR.TXE = 1
Set I2C_ICR.ADDRCF
Write I2C_TXDR.TXDATA
I2C_ISR.ADDR
stretched

Figure 292. Transfer sequence flow for I2C target transmitter, NOSTRETCH = 1
MSv19852V3
Target
Optional: Set I2C_ISR.TXE = 1
and I2C_ISR.TXIS=1
Write I2C_TXDR.TXDATA
I2C_ISR.STOPF
Set I2C_ICR.STOPCF

Figure 293. Transfer bus diagrams for I2C target transmitter (mandatory events only)
MSv19853V3
transmitter 3 bytes with 1st data flushed,
NOSTRETCH=0:
EV1: ADDR ISR: check ADDCODE and DIR, set TXE, set ADDRCF
EV2:  TXIS ISR:  wr data1
EV3: TXIS ISR: wr data2
EV4: TXIS ISR: wr data3
EV5: TXIS ISR:  wr data4 (not sent)
EV4 EV5
transmitter 3 bytes, NOSTRETCH=1:
EV1: wr data1
EV2:  TXIS ISR: wr data2
EV3: TXIS ISR: wr data3
EV4: TXIS ISR:  wr data4 (not sent)
EV5: STOPF ISR: (optional: set  TXE and TXIS),  set STOPCF
STOPF
EV5
transmitter 3 bytes without  1st data flush,
NOSTRETCH=0:
EV1: ADDR ISR: check ADDCODE and DIR, set ADDRCF
EV2:  TXIS ISR: wr data2
EV3:  TXIS ISR: wr data3
EV4: TXIS ISR: wr data4 (not sent)
legend :
data3
data3
data3

Target receiver
The RXNE bit of the I2C_ISR register is set when the I2C_RXDR is full, which generates an
interrupt if the RXIE bit of the I2C_CR1 register is set. RXNE is cleared when I2C_RXDR is
read.
When STOP condition is received and the STOPIE bit of the I2C_CR1 register is set, the
STOPF flag in the I2C_ISR register is set and an interrupt is generated.
Figure 294. Transfer sequence flow for I2C target receiver, NOSTRETCH = 0
MSv19855V3
Target reception
Read ADDCODE and DIR in I2C_ISR
Set I2C_ICR.ADDRCF
Write I2C_RXDR.RXDATA
I2C_ISR.ADDR
stretched

Figure 295. Transfer sequence flow for I2C target receiver, NOSTRETCH = 1
Figure 296. Transfer bus diagrams for I2C target receiver
(mandatory events only)
MSv19856V3
Target reception
Read I2C_RXDR.RXDATA
I2C_ISR.STOPF
Set I2C_ICR.STOPCF
MSv19857V5
Example I2C target receiver 3 bytes, NOSTRETCH = 1:
data 1
data 2
data 3
Example I2C target receiver 3 bytes, NOSTRETCH = 0:
data3
EV2: RXNE ISR: rd data1
EV4: RXNE ISR: rd data3
EV1: ADDR ISR: check ADDCODE and DIR, set ADDRCF
EV3: RXNE ISR: rd data2
EV1: RXNE ISR: rd data1
EV3: RXNE ISR: rd data3
EV2: RXNE ISR: rd data2
Transmission
Reception
Legend
Legend
Transmission
Reception

32.4.9
I2C controller mode
I2C controller initialization
Before enabling the peripheral, the I2C controller clock must be configured, by setting the
SCLH and SCLL bits in the I2C_TIMINGR register.
The STM32CubeMX tool calculates and provides the I2C_TIMINGR content in the I2C
Configuration window.
A clock synchronization mechanism is implemented in order to support multicontroller
environment and target clock stretching.
In order to allow clock synchronization:
The low level of the clock is counted using the SCLL counter, starting from the SCL low
level internal detection.
The high level of the clock is counted using the SCLH counter, starting from the SCL
high level internal detection.
I2C detects its own SCL low level after a tSYNC1 delay depending on the SCL falling edge,
SCL input noise filters (analog and digital), and SCL synchronization to the I2CxCLK clock.
I2C releases SCL to high level once the SCLL counter reaches the value programmed in the
SCLL[7:0] bitfield of the I2C_TIMINGR register.
I2C detects its own SCL high level after a tSYNC2 delay depending on the SCL rising edge,
SCL input noise filters (analog and digital), and SCL synchronization to the I2CxCLK clock.
I2C ties SCL to low level once the SCLH counter reaches the value programmed in the
SCLH[7:0] bitfield of the I2C_TIMINGR register.
Consequently the controller clock period is:
tSCL = tSYNC1 + tSYNC2 + {[(SCLH+ 1) + (SCLL+ 1)] x (PRESC+ 1) x tI2CCLK}
The duration of tSYNC1 depends upon:
SCL falling slope
input delay induced by the analog filter (when enabled)
input delay induced by the digital filter (when enabled): DNF[3:0] x tI2CCLK
delay due to SCL synchronization with the I2CCLK clock (two to three I2CCLK periods)
The duration of tSYNC2 depends upon:
SCL rising slope
input delay induced by the analog filter (when enabled)
input delay induced by the digital filter (when enabled): DNF[3:0] x tI2CCLK
delay due to SCL synchronization with the I2CCLK clock (two to three I2CCLK periods)

Figure 297. Controller clock generation
MSv19858V2
tSYNC1
SCL high level detected
SCLH counter starts
SCLH
SCL controller clock generation
SCL released
SCL low level detected
SCLL counter starts
SCL driven low
SCLL
tSYNC2
SCL controller clock synchronization
SCLL
SCL driven low by
another device
SCL low level detected
SCLL counter starts
SCL released
SCLH
SCLH
SCL high level detected
SCLH counter starts
SCL high level detected
SCLH counter starts
SCL low level detected
SCLL counter starts
SCLL
SCL driven low by
another device
SCLH
SCL high level detected
SCLH counter starts

| Symbol | Parameter | Standard- mode (Sm) |  | Fast-mode (Fm) |  | Fast-mode Plus (Fm+) |  | SMBus |  | Unit |
|---|---|---|---|---|---|---|---|---|---|---|
|  |  | Min | Max | Min | Max | Min | Max | Min | Max |  |
| f SCL | SCL clock frequency | - | 100 | - | 400 | - | 1000 | - | 100 | kHz |
| t HD:STA | Hold time (repeated) START condition | 4.0 | - | 0.6 | - | 0.26 | - | 4.0 | - | µs |
| t SU:STA | Set-up time for a repeated START condition | 4.7 | - | 0.6 | - | 0.26 | - | 4.7 | - |  |
| t SU:STO | Set-up time for STOP condition | 4.0 | - | 0.6 | - | 0.26 | - | 4.0 | - |  |
| t BUF | Bus free time between a STOP and START condition | 4.7 | - | 1.3 | - | 0.5 | - | 4.7 | - |  |
| t LOW | Low period of the SCL clock | 4.7 | - | 1.3 | - | 0.5 | - | 4.7 | - |  |
| t HIGH | High period of the SCL clock | 4.0 | - | 0.6 | - | 0.26 | - | 4.0 | 50 |  |
| t r | Rise time of both SDA and SCL signals | - | 1000 | - | 300 | - | 120 | - | 1000 | ns |
| t f | Fall time of both SDA and SCL signals | - | 300 | - | 300 | - | 120 | - | 300 |  |
For compliance with the I²C-bus or SMBus specification, the controller clock must respect
the timings in the following table.

Table 171. I²C-bus and SMBus specification clock timings
The SCLL[7:0] bitfield also determines the tBUF and tSU:STA timings and SCLH[7:0] the
tHD:STA and tSU:STO timings.
Refer to Section 32.4.10 for examples of I2C_TIMINGR settings versus the I2CCLK
frequency.
Controller communication initialization (address phase)
To initiate the communication with a target to address, set the following bitfields of the
I2C_CR2 register:
ADD10: addressing mode (7-bit or 10-bit)
SADD[9:0]: target address to send
RD_WRN: transfer direction
HEAD10R: in case of 10-bit address read, this bit determines whether the header only
(for direction change) or the complete address sequence is sent.
NBYTES[7:0]: the number of bytes to transfer; if equal to or greater than 255 bytes, the
bitfield must initially be set to 0xFF.
Changing these bitfields is not allowed as long as the START bit is set.
Before launching the communication, make sure that the I²C-bus is idle. This can be
checked using the bus idle detection function or by verifying that the IDR bits of the GPIOs
selected as SDA and SCL are set. Any low-level incident on the I²C-bus lines that coincides
with the START condition asserted by the I2C peripheral may cause its deadlock if not
filtered out by the input filters. If such incidents cannot be prevented, design the software so
that it restores the normal operation of the I2C peripheral in case of a deadlock, by toggling
the PE bit of the I2C_CR1 register.
To launch the communication, set the START bit of the I2C_CR2 register. The controller
then automatically sends a START condition followed by the target address, either
immediately if the BUSY flag is low, or tBUF time after the BUSY flag transits from high to low
state. The BUSY flag is set upon sending the START condition.
In case of an arbitration loss, the controller automatically switches back to target mode and
can acknowledge its own address if it is addressed as a target.
The START bit is reset by hardware when the target address is sent on the bus, whatever
the received acknowledge value. The START bit is also reset by hardware upon arbitration
loss.
In 10-bit addressing mode, the controller automatically keeps resending the target address
in a loop until the first address byte (first seven address bits) is acknowledged by the target.
Setting the ADDRCF bit makes I2C quit that loop.
If the I2C peripheral is addressed as a target (ADDR = 1) while the START bit is set, the I2C
peripheral switches to target mode and the START bit is cleared when the ADDRCF bit is
set.
The same procedure is applied for a repeated START condition. In this case, BUSY = 1.
Figure 298. Controller initialization flow
Initialization of a controller receiver addressing a 10-bit address target
If the target address is in 10-bit format, the user can choose to send the complete read
sequence, by clearing the HEAD10R bit of the I2C_CR2 register. In this case, the controller
automatically sends the following complete sequence after the START bit is set:
(RE)START + Target address 10-bit header Write + Target address second byte +
(RE)START + Target address 10-bit header Read.
Figure 299. 10-bit address read access with HEAD10R = 0
MSv19859V3
Initial settings
initialization
Enable interrupts and/or DMA in I2C_CR1
MSv41066V2
2nd byte
1st 7 bits
Sr
A2
A1
R/W
R/W
1st 7 bits
A3
1 1 1 1 0 X X
1 1 1 1 0 X X
0
Write
Read

If the controller addresses a 10-bit address target, transmits data to this target and then
reads data from the same target, a controller transmission flow must be done first. Then a
repeated START is set with the 10-bit target address configured with HEAD10R = 1. In this
case, the controller sends this sequence:
RESTART + Target address 10-bit header Read.
Figure 300. 10-bit address read access with HEAD10R = 1
Controller transmitter
In the case of a write transfer, the TXIS flag is set after each byte transmission, after the
ninth SCL pulse when an ACK is received.
A TXIS event generates an interrupt if the TXIE bit of the I2C_CR1 register is set. The flag is
cleared when the I2C_TXDR register is written with the next data byte to transmit.
The number of TXIS events during the transfer corresponds to the value programmed in
NBYTES[7:0]. If the total number of data bytes to transmit is greater than 255, the reload
mode must be selected by setting the RELOAD bit in the I2C_CR2 register. In this case,
when the NBYTES[7:0] number of data bytes is transferred, the TCR flag is set and the SCL
line is stretched low until NBYTES[7:0] is written with a non-zero value.
When RELOAD = 0 and the number of data bytes defined in NBYTES[7:0] is transferred:
In automatic end mode (AUTOEND = 1), a STOP condition is automatically sent.
In software end mode (AUTOEND = 0), the TC flag is set and the SCL line is stretched
low, to perform software actions:
A RESTART condition can be requested by setting the START bit of the I2C_CR2
register with the proper target address configuration and the number of bytes to
transfer. Setting the START bit clears the TC flag and sends the START condition
on the bus.
A STOP condition can be requested by setting the STOP bit of the I2C_CR2
register. This clears the TC flag and sends a STOP condition on the bus.
When a NACK is received, the TXIS flag is not set and a STOP condition is automatically
sent. The NACKF flag of the I2C_ISR register is set. An interrupt is generated if the NACKIE
bit is set.
MSv19823V2
2nd byte
1st 7 bits
Sr
R/W
1st 7 bits
1 1 1 1 0 X X
1 1 1 1 0 X X
0
Write
Read
A/A
R/W

Figure 301. Transfer sequence flow for I2C controller transmitter, N ≤ 255 bytes
MSv19860V3
Controller initialization
Write I2C_TXDR
I2C_ISR.NACKF =
1?
NBYTES = N
AUTOEND = 0 for RESTART; 1 for STOP
Configure target address
transmitted?
I2C_ISR.TC =
1?
Set I2C_CR2.START with
target address NBYTES
...

Figure 302. Transfer sequence flow for I2C controller transmitter, N > 255 bytes
MSv19861V4
Controller initialization
Write I2C_TXDR
I2C_ISR.NACKF
=  1?
NBYTES = 0xFF; N=N-255
RELOAD = 1
Configure target address
transmitted?
I2C_ISR.TC
=  1?
with target address
NBYTES  ...
I2C_ISR.TCR
=  1?
IF N< 256
NBYTES = N; N = 0; RELOAD = 0
AUTOEND = 0 for RESTART; 1 for STOP
ELSE
NBYTES = 0xFF; N  = N-255
RELOAD = 1

Figure 303. Transfer bus diagrams for I2C controller transmitter
(mandatory events only)
MSv19862V3
Example I2C controller transmitter 2 bytes, automatic end mode (STOP)
INIT: program
address,  program NBYTES = 2,  AUTOEND = 1, set START
EV1: TXIS ISR: wr data1
EV2: TXIS ISR: wr data2
EV1 EV2
Example I2C controller transmitter 2 bytes, software end mode (RESTART)
INIT: program
address, program NBYTES = 2, AUTOEND = 0, set START
EV1: TXIS ISR: wr data1
EV2: TXIS ISR: wr data2
EV3: TC ISR: program
address, program NBYTES = N, set START
TXIS TXIS
TC
ReS

Controller receiver
In the case of a read transfer, the RXNE flag is set after each byte reception, after the eighth
SCL pulse. An RXNE event generates an interrupt if the RXIE bit of the I2C_CR1 register is
set. The flag is cleared when I2C_RXDR is read.
If the total number of data bytes to receive is greater than 255, select the reload mode, by
setting the RELOAD bit of the I2C_CR2 register. In this case, when the NBYTES[7:0]
number of data bytes is transferred, the TCR flag is set and the SCL line is stretched low
until NBYTES[7:0] is written with a non-zero value.
When RELOAD = 0 and he number of data bytes defined in NBYTES[7:0] is transferred:
In automatic end mode (AUTOEND = 1), a NACK and a STOP are automatically sent
after the last received byte.
In software end mode (AUTOEND = 0), a NACK is automatically sent after the last
received byte. The TC flag is set and the SCL line is stretched low in order to allow
software actions:
A RESTART condition can be requested by setting the START bit of the I2C_CR2
register, with the proper target address configuration and the number of bytes to
transfer. Setting the START bit clears the TC flag and sends the START condition
and the target address on the bus.
A STOP condition can be requested by setting the STOP bit of the I2C_CR2
register. This clears the TC flag and sends a STOP condition on the bus.

Figure 304. Transfer sequence flow for I2C controller receiver, N ≤ 255 bytes
MSv19863V3
Controller initialization
Read I2C_RXDR
NBYTES = N
AUTOEND = 0 for RESTART; 1 for STOP
Configure target address
received?
I2C_ISR.TC =
1?
Set I2C_CR2.START with
target addess NBYTES
 ...

Figure 305. Transfer sequence flow for I2C controller receiver, N > 255 bytes
MSv19864V3
Controller initialization
Read I2C_RXDR
NBYTES = 0xFF; N=N-255
RELOAD =1
Configure target address
received?
I2C_ISR.TC =
1?
Set I2C_CR2.START with
target address NBYTES
...
I2C_ISR.TCR
= 1?
IF N< 256
NBYTES =N; N=0;RELOAD=0
AUTOEND=0 for RESTART; 1 for STOP
ELSE
NBYTES =0xFF;N=N-255
RELOAD=1

Figure 306. Transfer bus diagrams for I2C controller receiver
(mandatory events only)
32.4.10
I2C_TIMINGR register configuration examples
The following tables provide examples of how to program the I2C_TIMINGR register to
obtain timings compliant with the I²C-bus specification. To get more accurate configuration
values, use the STM32CubeMX tool (I2C Configuration window).
MSv19865V2
receiver 2 bytes, automatic end mode (STOP)
INIT: program
address,  program NBYTES = 2,  AUTOEND=1, set START
EV1: RXNE ISR:  rd data1
EV2: RXNE ISR:  rd data2
receiver 2 bytes, software end mode (RESTART)
INIT: program
address, program NBYTES = 2, AUTOEND=0, set START
EV1: RXNE ISR: rd data1
EV2: RXNE ISR: read data2
EV3: TC ISR:  program
address, program NBYTES = N,  set START
N
TC
ReS
controller
controller

| Parameter | Standard-mode (Sm) |  | Fast-mode (Fm) | Fast-mode Plus (Fm+) |
|  | 10 kHz | 100 kHz | 400 kHz | 500 kHz |
| PRESC[3:0] | 0x1 | 0x1 | 0x0 | 0x0 |
| SCLL[7:0] | 0xC7 | 0x13 | 0x9 | 0x6 |
| t SCLL | 200 x 250 ns = 50 µs | 20 x 250 ns = 5.0 µs | 10 x 125 ns = 1250 ns | 7 x 125 ns = 875 ns |
| SCLH[7:0] | 0xC3 | 0xF | 0x3 | 0x3 |
| t SCLH | 196 x 250 ns = 49 µs | 16 x 250 ns = 4.0 µs | 4 x 125 ns = 500 ns | 4 x 125 ns = 500 ns |
| t (1) SCL | ~100 µs(2) | ~10 µs(2) | ~2.5 µs(3) | ~2.0 µs(4) |
| SDADEL[3:0] | 0x2 | 0x2 | 0x1 | 0x0 |
| t SDADEL | 2 x 250 ns = 500 ns | 2 x 250 ns = 500 ns | 1 x 125 ns = 125 ns | 0 ns |
| SCLDEL[3:0] | 0x4 | 0x4 | 0x3 | 0x1 |
| t SCLDEL | 5 x 250 ns = 1250 ns | 5 x 250 ns = 1250 ns | 4 x 125 ns = 500 ns | 2 x 125 ns = 250 ns |
| Parameter | Standard-mode (Sm) |  | Fast-mode (Fm) | Fast-mode Plus (Fm+) |
|  | 10 kHz | 100 kHz | 400 kHz | 1000 kHz |
| PRESC[3:0] | 0x3 | 0x3 | 0x1 | 0x0 |
| SCLL[7:0] | 0xC7 | 0x13 | 0x9 | 0x4 |
| t SCLL | 200 x 250 ns = 50 µs | 20 x 250 ns = 5.0 µs | 10 x 125 ns = 1250 ns | 5 x 62.5 ns = 312.5 ns |
| SCLH[7:0] | 0xC3 | 0xF | 0x3 | 0x2 |
| t SCLH | 196 x 250 ns = 49 µs | 16 x 250 ns = 4.0 µs | 4 x 125 ns = 500 ns | 3 x 62.5 ns = 187.5 ns |
| t (1) SCL | ~100 µs(2) | ~10 µs(2) | ~2.5 µs(3) | ~1.0 µs(4) |
| SDADEL[3:0] | 0x2 | 0x2 | 0x2 | 0x0 |
| t SDADEL | 2 x 250 ns = 500 ns | 2 x 250 ns = 500 ns | 2 x 125 ns = 250 ns | 0 ns |
| SCLDEL[3:0] | 0x4 | 0x4 | 0x3 | 0x2 |
| t SCLDEL | 5 x 250 ns = 1250 ns | 5 x 250 ns = 1250 ns | 4 x 125 ns = 500 ns | 3 x 62.5 ns = 187.5 ns |

Table 172. Timing settings for fI2CCLK of 8 MHz
tSCL is greater than tSCLL + tSCLH due to SCL internal detection delay. Values provided for tSCL are examples only.
tSYNC1 + tSYNC2 minimum value is 4 x tI2CCLK = 500 ns. Example with tSYNC1 + tSYNC2 = 1000 ns.
3.
 tSYNC1 + tSYNC2 minimum value is 4 x tI2CCLK = 500 ns. Example with tSYNC1 + tSYNC2 = 750 ns.
4.
 tSYNC1 + tSYNC2 minimum value is 4 x tI2CCLK = 500 ns. Example with tSYNC1 + tSYNC2 = 655 ns.

Table 173. Timing settings for fI2CCLK of 16 MHz
tSCL is greater than tSCLL + tSCLH due to SCL internal detection delay. Values provided for tSCL are examples only.
tSYNC1 + tSYNC2 minimum value is 4 x tI2CCLK = 250 ns. Example with tSYNC1 + tSYNC2 = 1000 ns.
3.
 tSYNC1 + tSYNC2 minimum value is 4 x tI2CCLK = 250 ns. Example with tSYNC1 + tSYNC2 = 750 ns.
4.
tSYNC1 + tSYNC2 minimum value is 4 x tI2CCLK = 250 ns. Example with tSYNC1 + tSYNC2 = 500 ns.
| Parameter | Standard-mode (Sm) |  | Fast-mode (Fm) | Fast-mode Plus (Fm+) |
|  | 10 kHz | 100 kHz | 400 kHz | 1000 kHz |
| PRESC[3:0] | 0xB | 0xB | 0x5 | 0x5 |
| SCLL[7:0] | 0xC7 | 0x13 | 0x9 | 0x3 |
| t SCLL | 200 x 250 ns = 50 µs | 20 x 250 ns = 5.0 µs | 10 x 125 ns = 1250 ns | 4 x 125 ns = 500 ns |
| SCLH[7:0] | 0xC3 | 0xF | 0x3 | 0x1 |
| t SCLH | 196 x 250 ns = 49 µs | 16 x 250 ns = 4.0 µs | 4 x 125 ns = 500 ns | 2 x 125 ns = 250 ns |
| t (1) SCL | ~100 µs(2) | ~10 µs(2) | ~2.5 µs(3) | ~875 ns(4) |
| SDADEL[3:0] | 0x2 | 0x2 | 0x3 | 0x0 |
| t SDADEL | 2 x 250 ns = 500 ns | 2 x 250 ns = 500 ns | 3 x 125 ns = 375 ns | 0 ns |
| SCLDEL[3:0] | 0x4 | 0x4 | 0x3 | 0x1 |
| t SCLDEL | 5 x 250 ns = 1250 ns | 5 x 250 ns = 1250 ns | 4 x 125 ns = 500 ns | 2 x 125 ns = 250 ns |

Table 174. Timing settings for fI2CCLK of 48 MHz
tSCL is greater than tSCLL + tSCLH due to the SCL internal detection delay. Values provided for tSCL are only examples.
tSYNC1 + tSYNC2 minimum value is 4x tI2CCLK = 83.3 ns. Example with tSYNC1 + tSYNC2 = 1000 ns
3.
tSYNC1 + tSYNC2 minimum value is 4x tI2CCLK = 83.3 ns. Example with tSYNC1 + tSYNC2 = 750 ns
4.
tSYNC1 + tSYNC2 minimum value is 4x tI2CCLK = 83.3 ns. Example with tSYNC1 + tSYNC2 = 250 ns
32.4.11
SMBus specific features

This section pertains to the instances of the I2C peripheral supporting SMBus. Refer to
Introduction
The system management bus (SMBus) is a two-wire interface through which various
devices can communicate with each other and with the rest of the system. It is based on
operation principles of the I²C-bus. The SMBus provides a control bus for system and power
management related tasks.
The I2C peripheral is compatible with the SMBus specification (http://smbus.org).
The system management bus specification refers to three types of devices:
Target is a device that receives or responds to a command.
Controller is a device that issues commands, generates clocks, and terminates the
transfer.
Host is a specialized controller that provides the main interface to the system CPU. A
host must be a controller-target and must support the SMBus host notify protocol. Only
one host is allowed in a system.
The I2C peripheral can be configured as a controller or a target device, and also as a host.
Bus protocols
There are eleven possible command protocols for any given device. The device can use any
or all of them to communicate. These are: Quick Command, Send Byte, Receive Byte, Write
Byte, Write Word, Read Byte, Read Word, Process Call, Block Read, Block Write, and Block
Write-Block Read Process Call. The protocols must be implemented by the user software.
For more details on these protocols, refer to the SMBus specification (http://smbus.org).
Address resolution protocol (ARP)
SMBus target address conflicts can be resolved by dynamically assigning a new unique
address to each target device. To provide a mechanism to isolate each device for the
purpose of address assignment, each device must implement a unique 128-bit device
identifier (UDID). In the I2C peripheral, it is implemented by software.
The I2C peripheral supports the Address resolution protocol (ARP). The SMBus device
default address (0b1100 001) is enabled by setting the SMBDEN bit of the I2C_CR1
register. The ARP commands must be implemented by the user software.
Arbitration is also performed in target mode for ARP support.
For more details on the SMBus address resolution protocol, refer to the SMBus specification
(http://smbus.org).
Received command and data acknowledge control
An SMBus receiver must be able to NACK each received command or data. In order to
allow the ACK control in target mode, the target byte control mode must be enabled, by
setting the SBC bit of the I2C_CR1 register. Refer to Target byte control mode for more
details.
Host notify protocol
To enable the host notify protocol, set the SMBHEN bit of the I2C_CR1 register. The I2C
peripheral then acknowledges the SMBus host address (0b0001 000).
When this protocol is used, the device acts as a controller and the host as a target.
SMBus alert
The I2C peripheral supports the SMBALERT# optional signal through the SMBA pin. With
the SMBALERT# signal, an SMBus target device can signal to the SMBus host that it wants
to talk. The host processes the interrupt and simultaneously accesses all SMBALERT#
devices through the alert response address (0b0001 100). Only the device/devices which
pulled SMBALERT# low acknowledges/acknowledge the alert response address.
When the I2C peripheral is configured as an SMBus target device (SMBHEN = 0), the
SMBA pin is pulled low by setting the ALERTEN bit of the I2C_CR1 register. The alert
response address is enabled at the same time.
When the I2C peripheral is configured as an SMBus host (SMBHEN = 1), the ALERT flag of
the I2C_ISR register is set when a falling edge is detected on the SMBA pin and ALERTEN
= 1. An interrupt is generated if the ERRIE bit of the I2C_CR1 register is set. When
ALERTEN = 0, the alert line is considered high even if the external SMBA pin is low.
If the SMBus alert pin is not required, keep the ALERTEN bit cleared. The SMBA pin can
then be used as a standard GPIO.
STM32CubeMX implements an SMBus stack thanks to X-CUBE-SMBUS, a downloadable
software pack that allows basic SMBus configuration per I2C instance supporting SMBus.

| Symbol | Parameter | Limits |  | Unit |
|  |  | Min | Max |  |
| t TIMEOUT | Detect clock low timeout | 25 | 35 | ms |
| t (1) LOW:SEXT | Cumulative clock low extend time (target device) | - | 25 |  |
| t (2) LOW:MEXT | Cumulative clock low extend time (controller device) | - | 10 |  |
Packet error checking
A packet error checking mechanism introduced in the SMBus specification improves
reliability and communication robustness. The packet error checking is implemented by
appending a packet error code (PEC) at the end of each message transfer. The PEC is
calculated by using the C(x) = x8 + x2 + x + 1 CRC-8 polynomial on all the message bytes
(including addresses and read/write bits).
The I2C peripheral embeds a hardware PEC calculator and allows a not acknowledge to be
sent automatically when the received byte does not match the hardware calculated PEC.
Timeouts
To comply with the SMBus timeout specifications, the I2C peripheral embeds hardware
timers.

Table 175. SMBus timeout specifications
tLOW:SEXT is the cumulative time a given target device is allowed to extend the clock cycles in one message
from the initial START to the STOP. It is possible that another target device or the controller also extends
the clock causing the combined clock low extend time to be greater than tLOW:SEXT. The value provided
applies to a single target device connected to a full-target controller.
tLOW:MEXT is the cumulative time a controller device is allowed to extend its clock cycles within each byte of
a message as defined from START-to-ACK, ACK-to-ACK, or ACK-to-STOP. It is possible that a target
device or another controller also extends the clock, causing the combined clock low time to be greater than
tLOW:MEXT on a given byte. The value provided applies to a single target device connected to a full-target
controller.
Figure 307. Timeout intervals for tLOW:SEXT, tLOW:MEXT
Bus idle detection
A controller can assume that the bus is free if it detects that the clock and data signals have
been high for tIDLE > tHIGH(max) (refer to the table in Section 32.4.9).
This timing parameter covers the condition where a controller is dynamically added to the
bus, and may not have detected a state transition on the SMBCLK or SMBDAT lines. In this
case, the controller must wait long enough to ensure that a transfer is not currently in
progress. The I2C peripheral supports a hardware bus idle detection.
32.4.12
SMBus initialization

In addition to the I2C initialization for the I²C-bus, the use of the peripheral for the SMBus
communication requires some extra initialization steps.
Received command and data acknowledge control (target mode)
An SMBus receiver must be able to NACK each received command or data. To allow ACK
control in target mode, the target byte control mode must be enabled, by setting the SBC bit
of the I2C_CR1 register. Refer to Target byte control mode for more details.
Specific addresses (target mode)
The specific SMBus addresses must be enabled if required. Refer to Bus idle detection for
more details.
The SMBus device default address (0b1100 001) is enabled by setting the SMBDEN bit of
the I2C_CR1 register.
The SMBus host address (0b0001 000) is enabled by setting the SMBHEN bit of the
I2C_CR1 register.
MS19866V1
Start
Stop
tLOW:SEXT
tLOW:MEXT
tLOW:MEXT
tLOW:MEXT
ClkAck
ClkAck
SMBCLK
SMBDAT
This section pertains to the instances of the I2C peripheral supporting SMBus. Refer to

| Mode | SBC bit | RELOAD bit | AUTOEND bit | PECBYTE bit |
| Controller Tx/Rx NBYTES + PEC+ STOP | X | 0 | 1 | 1 |
| Controller Tx/Rx NBYTES + PEC + ReSTART | X | 0 | 0 | 1 |
| Target Tx/Rx with PEC | 1 | 0 | X | 1 |
The alert response address (0b0001100) is enabled by setting the ALERTEN bit of the
I2C_CR1 register.
Packet error checking
PEC calculation is enabled by setting the PECEN bit of the I2C_CR1 register. Then the PEC
transfer is managed with the help of the hardware byte counter associated with the
NBYTES[7:0] bitfield of the I2C_CR2 register. The PECEN bit must be configured before
enabling the I2C.
The PEC transfer is managed with the hardware byte counter, so the SBC bit must be set
when interfacing the SMBus in target mode. The PEC is transferred after transferring
NBYTES[7:0] - 1 data bytes, if the PECBYTE bit is set and the RELOAD bit is cleared. If
RELOAD is set, PECBYTE has no effect.
Changing the PECEN configuration is not allowed when the I2C peripheral is enabled.

Table 176. SMBus with PEC configuration
Timeout detection
The timeout detection is enabled by setting the TIMOUTEN and TEXTEN bits of the
I2C_TIMEOUTR register. The timers must be programmed in such a way that they detect a
timeout before the maximum time given in the SMBus specification.
tTIMEOUT check
To check the tTIMEOUT parameter, load the 12-bit TIMEOUTA[11:0] bitfield with the timer
reload value. Keep the TIDLE bit at 0 to detect the SCL low level timeout.
Then set the TIMOUTEN bit of the I2C_TIMEOUTR register, to enable the timer.
If SCL is tied low for longer than the (TIMEOUTA + 1) x 2048 x tI2CCLK period, the TIMEOUT
flag of the I2C_ISR register is set.
Refer to Table 177.
Changing the TIMEOUTA[11:0] bitfield and the TIDLE bit values is not allowed when the
TIMEOUTEN bit is set.
tLOW:SEXT and tLOW:MEXT check
A 12-bit timer associated with the TIMEOUTB[11:0] bitfield allows checking tLOW:SEXT for the
I2C peripheral operating as a target, or tLOW:MEXT when it operates as a controller. As the
standard only specifies a maximum, the user can choose the same value for both. The timer
is then enabled by setting the TEXTEN bit in the I2C_TIMEOUTR register.
If the SMBus peripheral performs a cumulative SCL stretch for longer than the (TIMEOUTB
+ 1) x 2048 x tI2CCLK period, and within the timeout interval described in Bus idle detection
section, the TIMEOUT flag of the I2C_ISR register is set.
Refer to Table 178.
| f I2CCLK | TIMEOUTA[11:0] | TIDLE | TIMEOUTEN | t TIMEOUT |
| 8 MHz | 0x61 | 0 | 1 | 98 x 2048 x 125 ns = 25 ms |
| 16 MHz | 0xC3 | 0 | 1 | 196 x 2048 x 62.5 ns = 25 ms |
| 48 MHz | 0x249 | 0 | 1 | 586 x 2048 x 20.08 ns = 25 ms |
| f I2CCLK | TIMEOUTB[11:0] | TEXTEN | t LOW:SEXT t LOW:MEXT |
|---|---|---|---|
| 8 MHz | 0x1F | 1 | 32 x 2048 x 125 ns = 8 ms |
| 16 MHz | 0x3F | 1 | 64 x 2048 x 62.5 ns = 8 ms |
| 48 MHz | 0xBB | 1 | 188 x 2048 x 20.08 ns = 8 ms |
| f I2CCLK | TIMEOUTA[11:0] | TIDLE | TIMEOUTEN | t IDLE |
| 8 MHz | 0x63 | 1 | 1 | 100 x 4 x 125 ns = 50 µs |
| 16 MHz | 0xC7 | 1 | 1 | 200 x 4 x 62.5 ns = 50 µs |
| 48 MHz | 0x257 | 1 | 1 | 600 x 4 x 20.08 ns = 50 µs |
Changing the TIMEOUTB[11:0] bitfield value is not allowed when the TEXTEN bit is set.
Bus idle detection
To check the tIDLE period, the TIMEOUTA[11:0] bitfield associated with 12-bit timer must be
loaded with the timer reload value. Keep the TIDLE bit at 1 to detect both SCL and SDA high
level timeout. Then set the TIMOUTEN bit of the I2C_TIMEOUTR register to enable the
timer.
If both the SCL and SDA lines remain high for longer than the
(TIMEOUTA + 1) x 4 x tI2CCLK period, the TIMEOUT flag of the I2C_ISR register is set.
Refer to Table 179.
Changing the TIMEOUTA[11:0] bitfield and the TIDLE bit values is not allowed when the
TIMEOUTEN bit is set.
32.4.13
SMBus I2C_TIMEOUTR register configuration examples

This section pertains to the instances of the I2C peripheral supporting SMBus. Refer to
The following tables provide examples of settings to reach desired tTIMEOUT, tLOW:SEXT,
tLOW:MEXT, and tIDLE timings at different fI2CCLK frequencies.

Table 177. TIMEOUTA[11:0] for maximum tTIMEOUT of 25 ms

Table 178. TIMEOUTB[11:0] for maximum tLOW:SEXT and tLOW:MEXT of 8 ms

Table 179. TIMEOUTA[11:0] for maximum tIDLE of 50 µs
32.4.14
SMBus target mode

In addition to I2C target transfer management (refer to Section 32.4.8: I2C target mode), this
section provides extra software flowcharts to support SMBus.
SMBus target transmitter
When using the I2C peripheral in SMBus mode, set the SBC bit to enable the PEC
transmission at the end of the programmed number of data bytes. When the PECBYTE bit
is set, the number of bytes programmed in NBYTES[7:0] includes the PEC transmission. In
that case, the total number of TXIS interrupts is NBYTES[7:0] - 1, and the content of the
I2C_PECR register is automatically transmitted if the controller requests an extra byte after
the transfer of the NBYTES[7:0] - 1 data bytes.
The PECBYTE bit has no effect when the RELOAD bit is set.
Figure 308. Transfer sequence flow for SMBus target transmitter N bytes + PEC
This section pertains to the instances of the I2C peripheral supporting SMBus. Refer to
MSv19867V3
SMBus target
Write I2C_TXDR.TXDATA
 = 1?
I2C_ISR.ADDR
= 1?
Read ADDCODE and DIR in I2C_ISR
I2C_CR2.NBYTES = N + 1
PECBYTE = 1
Set I2C_ICR.ADDRCF
stretched

Figure 309. Transfer bus diagram for SMBus target transmitter (SBC = 1)
SMBus target receiver
When using the I2C peripheral in SMBus mode, set the SBC bit to enable the PEC checking
at the end of the programmed number of data bytes. To allow the ACK control of each byte,
the reload mode must be selected (RELOAD = 1). Refer to Target byte control mode for
more details.
To check the PEC byte, the RELOAD bit must be cleared and the PECBYTE bit must be set.
In this case, after the receipt of NBYTES[7:0] - 1 data bytes, the next received byte is
compared with the internal I2C_PECR register content. A NACK is automatically generated
if the comparison does not match, and an ACK is automatically generated if the comparison
matches, whatever the ACK bit value. Once the PEC byte is received, it is copied into the
I2C_RXDR register like any other data, and the RXNE flag is set.
Upon a PEC mismatch, the PECERR flag is set and an interrupt is generated if the ERRIE
bit of the I2C_CR1 register is set.
If no ACK software control is required, the user can set the PECBYTE bit and, in the same
write operation, load NBYTES[7:0] with the number of bytes to receive in a continuous flow.
After the receipt of NBYTES[7:0] - 1 bytes, the next received byte is checked as being the
PEC.
The PECBYTE bit has no effect when the RELOAD bit is set.
MSv19869V3
Example SMBus
transmitter 2 bytes + PEC
EV1: ADDR ISR: check ADDCODE, program NBYTES = 3, set PECBYTE, set ADDRCF
EV2: TXIS ISR: wr data1
EV3: TXIS ISR: wr data2

Figure 310. Transfer sequence flow for SMBus target receiver N bytes + PEC

MSv19868V3
SMBus target
Read I2C_RXDR.RXDATA
I2C_ISR.RXNE =1?
I2C_ISR.TCR = 1?
I2C_ISR.ADDR
= 1?
Read ADDCODE and DIR in I2C_ISR
I2C_CR2.NBYTES =  1, RELOAD = 1
PECBYTE = 1
Set I2C_ICR.ADDRCF
stretched
Read I2C_RXDR.RXDATA
Program I2C_CR2.NACK = 0
I2C_CR2.NBYTES = 1
N = N - 1
N = 1?
Read I2C_RXDR.RXDATA
Program RELOAD = 0
NACK = 0 and NBYTES = 1
= 1?

Figure 311. Bus transfer diagrams for SMBus target receiver (SBC = 1)
32.4.15
SMBus controller mode

In addition to I2C controller transfer management (refer to Section 32.4.9: I2C controller
mode), this section provides extra software flowcharts to support SMBus.
SMBus controller transmitter
When the SMBus controller wants to transmit the PEC, the PECBYTE bit must be set and
the number of bytes must be loaded in the NBYTES[7:0] bitfield, before setting the START
bit. In this case, the total number of TXIS interrupts is NBYTES[7:0] - 1. So if the PECBYTE
bit is set when NBYTES[7:0] = 0x1, the content of the I2C_PECR register is automatically
transmitted.
MSv19870V3
Example SMBus
receiver 2 bytes + PEC
EV1: ADDR ISR: check ADDCODE and DIR, program NBYTES = 3, PECBYTE =1, RELOAD = 0, set ADDRCF
EV2: RXNE ISR: rd data1
EV3: RXNE ISR: rd data2
EV4: RXNE ISR: rd PEC
Example SMBus
receiver 2 bytes + PEC, with ACK control
(RELOAD = 1/0)
EV1: ADDR ISR: check ADDCODE and DIR, program NBYTES = 1, PECBYTE = 1, RELOAD = 1, set ADDRCF
EV2: RXNE-TCR ISR: rd data1, program NACK=0 and NBYTES = 1
EV3: RXNE-TCR ISR: rd data2, program NACK=0,  NBYTES = 1 and RELOAD = 0
EV4: RXNE-TCR ISR: rd PEC
RXNE,TCR
RXNE,TCR
legend :
This section pertains to the instances of the I2C peripheral supporting SMBus. Refer to

If the SMBus controller wants to send a STOP condition after the PEC, the automatic end
mode must be selected (AUTOEND = 1). In this case, the STOP condition automatically
follows the PEC transmission.
When the SMBus controller wants to send a RESTART condition after the PEC, the
software mode must be selected (AUTOEND = 0). In this case, once NBYTES[7:0] - 1 are
transmitted, the I2C_PECR register content is transmitted. The TC flag is set after the PEC
transmission, stretching the SCL line low. The RESTART condition must be programmed in
the TC interrupt subroutine.
The PECBYTE bit has no effect when the RELOAD bit is set.
Figure 312. Bus transfer diagrams for SMBus controller transmitter
MSv19871V3
Example SMBus controller transmitter 2 bytes + PEC, automatic end mode (STOP)
INIT: program target address, program NBYTES = 3, AUTOEND=1, set PECBYTE, set START
EV1: TXIS ISR: wr data1
EV2: TXIS ISR: wr data2
TXIS TXIS
Example SMBus controller transmitter 2 bytes + PEC, software end mode (RESTART)
INIT:  program target address, program NBYTES = 3, AUTOEND=0, set  PECBYTE, set START
EV1: TXIS ISR: wr data1
EV2: TXIS ISR: wr data2
EV3: TC ISR: program target address, program NBYTES = N, set START
Rstart
N
TC

SMBus controller receiver
When the SMBus controller wants to receive, at the end of the transfer, the PEC followed by
a STOP condition, the automatic end mode can be selected (AUTOEND = 1). The
PECBYTE bit must be set and the target address programmed before setting the START bit.
In this case, after the receipt of NBYTES[7:0] - 1 data bytes, the next received byte is
automatically checked versus the I2C_PECR register content. A NACK response is given to
the PEC byte, followed by a STOP condition.
When the SMBus controller receiver wants to receive, at the end of the transfer, the PEC
byte followed by a RESTART condition, the software mode must be selected (AUTOEND =
0). The PECBYTE bit must be set and the target address programmed before setting the
START bit. In this case, after the receipt of NBYTES[7:0] - 1 data bytes, the next received
byte is automatically checked versus the I2C_PECR register content. The TC flag is set
after the PEC byte reception, stretching the SCL line low. The RESTART condition can be
programmed in the TC interrupt subroutine.
The PECBYTE bit has no effect when the RELOAD bit is set.

Figure 313. Bus transfer diagrams for SMBus controller receiver
32.4.16
Wake-up from Stop mode on address match

The I2C peripheral is able to wake up the device from Stop mode (APB clock is off), when
the device is addressed. All addressing modes are supported.
The wake-up from Stop mode is enabled by setting the WUPEN bit of the I2C_CR1 register.
The HSI16 oscillator must be selected as the clock source for I2CCLK to allow the wake-up
from Stop mode.
In Stop mode, the HSI16 oscillator is stopped. Upon detecting START condition, the I2C
interface starts the HSI16 oscillator and stretches SCL low until the oscillator wakes up.
HSI16 is then used for the address reception.
MSv19872V3
Example SMBus controller receiver 2 bytes + PEC, automatic end mode (STOP)
INIT: program target address, program NBYTES = 3, AUTOEND=1, set PECBYTE, set START
EV1: RXNE ISR:  rd data1
EV2: RXNE ISR:  rd data2
EV3:  RXNE ISR:  rd PEC
Example SMBus controller receiver 2 bytes + PEC, software end mode (RESTART)
INIT:  program target address, program NBYTES = 3, AUTOEND = 0, set  PECBYTE, set START
EV1: RXNE ISR: rd data1
EV2: RXNE ISR: rd data2
EV3: RXNE ISR: read PEC
EV4: TC ISR: program target address, program NBYTES = N, set START
Restart
N
TC
This section pertains to I2C instances supporting the wake-up from Stop mode feature (refer
to Section 32.3).

If the received address matches the device own address, I2C stretches SCL low until the
device wakes up. The stretch is released when the ADDR flag is cleared by software. Then
the transfer goes on normally.
If the address does not match, the HSI16 oscillator is stopped again and the device does not
wake up.
When the system clock is used as I2C clock, or when WUPEN = 0, the HSI16 oscillator
does not start upon receiving START condition.
Only an ADDR interrupt can wake the device up. Therefore, do not enter Stop mode when
I2C is performing a transfer, either as a controller or as an addressed target after the ADDR
flag is set. This can be managed by clearing the SLEEPDEEP bit in the ADDR interrupt
routine and setting it again only after the STOPF flag is set.
The digital filter is not compatible with the wake-up from Stop mode feature. Before entering
Stop mode with the WUPEN bit set, deactivate the digital filter, by writing zero to the
DNF[3:0] bitfield.
The feature is only available when the HSI16 oscillator is selected as the I2C clock.
Clock stretching must be enabled (NOSTRETCH = 0) to ensure proper operation of the
wake-up from Stop mode feature.
If the wake-up from Stop mode is disabled (WUPEN = 0), the I2C peripheral must be
disabled before entering Stop mode (PE = 0).
32.4.17
Error conditions
The following errors are the conditions that can cause the communication to fail.
Bus error (BERR)
A bus error is detected when a START or a STOP condition is detected and is not located
after a multiple of nine SCL clock pulses. START or STOP condition is detected when an
SDA edge occurs while SCL is high.
The bus error flag is set only if the I2C peripheral is involved in the transfer as controller or
addressed target (that is, not during the address phase in target mode).
In case of a misplaced START or RESTART detection in target mode, the I2C peripheral
enters address recognition state like for a correct START condition.
When a bus error is detected, the BERR flag of the I2C_ISR register is set, and an interrupt
is generated if the ERRIE bit of the I2C_CR1 register is set.
Arbitration loss (ARLO)
An arbitration loss is detected when a high level is sent on the SDA line, but a low level is
sampled on the SCL rising edge.
In controller mode, arbitration loss is detected during the address phase, data phase and
data acknowledge phase. In this case, the SDA and SCL lines are released, the START
control bit is cleared by hardware and the controller switches automatically to target mode.
In target mode, arbitration loss is detected during data phase and data acknowledge phase.
In this case, the transfer is stopped and the SCL and SDA lines are released.
When an arbitration loss is detected, the ARLO flag of the I2C_ISR register is set and an
interrupt is generated if the ERRIE bit of the I2C_CR1 register is set.

Overrun/underrun error (OVR)
An overrun or underrun error is detected in target mode when NOSTRETCH = 1 and:
In reception when a new byte is received and the RXDR register has not been read yet.
The new received byte is lost, and a NACK is automatically sent as a response to the
new byte.
In transmission:
When STOPF = 1 and the first data byte must be sent. The content of the
I2C_TXDR register is sent if TXE = 0, 0xFF if not.
When a new byte must be sent and the I2C_TXDR register has not been written
yet, 0xFF is sent.
When an overrun or underrun error is detected, the OVR flag of the I2C_ISR register is set
and an interrupt is generated if the ERRIE bit of the I2C_CR1 register is set.
Packet error checking error (PECERR)

A PEC error is detected when the received PEC byte does not match the I2C_PECR
register content. A NACK is automatically sent after the wrong PEC reception.
When a PEC error is detected, the PECERR flag of the I2C_ISR register is set and an
interrupt is generated if the ERRIE bit of the I2C_CR1 register is set.
Timeout error (TIMEOUT)

A timeout error occurs for any of these conditions:
TIDLE = 0 and SCL remains low for the time defined in the TIMEOUTA[11:0] bitfield:
this is used to detect an SMBus timeout.
TIDLE = 1 and both SDA and SCL remains high for the time defined in the TIMEOUTA
[11:0] bitfield: this is used to detect a bus idle condition.
Controller cumulative clock low extend time reaches the time defined in the
TIMEOUTB[11:0] bitfield (SMBus tLOW:MEXT parameter).
Target cumulative clock low extend time reaches the time defined in the
TIMEOUTB[11:0] bitfield (SMBus tLOW:SEXT parameter).
When a timeout violation is detected in controller mode, a STOP condition is automatically
sent.
When a timeout violation is detected in target mode, the SDA and SCL lines are
automatically released.
When a timeout error is detected, the TIMEOUT flag is set in the I2C_ISR register and an
interrupt is generated if the ERRIE bit of the I2C_CR1 register is set.
Alert (ALERT)

This section pertains to the instances of the I2C peripheral supporting SMBus. Refer to
This section pertains to the instances of the I2C peripheral supporting SMBus. Refer to
This section pertains to the instances of the I2C peripheral supporting SMBus. Refer to

| Mode | Description |
|---|---|
| Sleep | No effect. I2C interrupts cause the device to exit the Sleep mode. |
| Stop(1) | The contents of I2C registers are kept. – WUPEN = 1 and I2C is clocked by an internal oscillator (HSI16). The address recognition is functional. The I2C address match condition causes the device to exit the Stop mode. – WUPEN = 0: the I2C must be disabled before entering Stop mode. |
| Standby | The I2C peripheral is powered down. It must be reinitialized after exiting Standby mode. |
| Interrupt acronym | Interrupt event | Event flag | Enable control bit | Interrupt clear method | Exit Sleep mode | Exit Stop modes | Exit Standby modes |
|---|---|---|---|---|---|---|---|
| I2C_EV | Receive buffer not empty | RXNE | RXIE | Read I2C_RXDR register | Yes | No | No |
|  | Transmit buffer interrupt status | TXIS | TXIE | Write I2C_TXDR register |  |  |  |
|  | STOP detection interrupt flag | STOPF | STOPIE | Write STOPCF = 1 |  |  |  |
|  | Transfer complete reload | TCR | TCIE | Write I2C_CR2 with NBYTES[7:0] ≠ 0 |  |  |  |
|  | Transfer complete | TC |  | Write START = 1 or STOP = 1 |  |  |  |
|  | Address matched | ADDR | ADDRIE | Write ADDRCF = 1 |  | Yes(1) |  |
|  | NACK reception | NACKF | NACKIE | Write NACKCF = 1 |  | No |  |
| I2C_ERR | Bus error | BERR | ERRIE | Write BERRCF = 1 | Yes | No | No |
|  | Arbitration loss | ARLO |  | Write ARLOCF = 1 |  |  |  |
|  | Overrun/underrun | OVR |  | Write OVRCF = 1 |  |  |  |
The ALERT flag is set when the I2C peripheral is configured as a host (SMBHEN = 1), the
SMBALERT# signal detection is enabled (ALERTEN = 1), and a falling edge is detected on
the SMBA pin. An interrupt is generated if the ERRIE bit of the I2C_CR1 register is set.
32.5
I2C in low-power modes

Table 180. Effect of low-power modes to I2C
Refer to Section 32.3: I2C implementation for information about the Stop modes supported by each
instance. If the wake-up from a specific stop mode is not supported, the instance must be disabled before
entering that specific Stop mode.
32.6
I2C interrupts
The following table gives the list of I2C interrupt requests.

Table 181. I2C interrupt requests
| Interrupt acronym | Interrupt event | Event flag | Enable control bit | Interrupt clear method | Exit Sleep mode | Exit Stop modes | Exit Standby modes |
|---|---|---|---|---|---|---|---|
| I2C_ERR | PEC error | PECERR | ERRIE | Write PECERRCF = 1 | Yes | No | No |
|  | Timeout/ t error LOW | TIMEOUT |  | Write TIMEOUTCF = 1 |  |  |  |
|  | SMBus alert | ALERT |  | Write ALERTCF = 1 |  |  |  |
Table 181. I2C interrupt requests (continued)
The ADDR match event can wake up the device from Stop mode only if the I2C instance supports the wake-up from Stop
mode feature. Refer to Section 32.3: I2C implementation.
32.7
I2C DMA requests
32.7.1
Transmission using DMA
DMA (direct memory access) can be enabled for transmission by setting the TXDMAEN bit
of the I2C_CR1 register. Data is loaded from an SRAM area configured through the DMA
peripheral (see Section 10: Direct memory access controller (DMA)) to the I2C_TXDR
register whenever the TXIS bit is set.
Only the data are transferred with DMA.
In controller mode, the initialization, the target address, direction, number of bytes and
START bit are programmed by software (the transmitted target address cannot be
transferred with DMA). When all data are transferred using DMA, DMA must be initialized
before setting the START bit. The end of transfer is managed with the NBYTES counter.
Refer to Controller transmitter.
In target mode:
With NOSTRETCH = 0, when all data are transferred using DMA, DMA must be
initialized before the address match event, or in ADDR interrupt subroutine, before
clearing ADDR.
With NOSTRETCH = 1, the DMA must be initialized before the address match event.
The PEC transfer is managed with the counter associated to the NBYTES[7:0] bitfield. Refer
to SMBus target transmitter and SMBus controller transmitter. This applies to the instances
of the I2C peripheral supporting SMBus.
If DMA is used for transmission, it is not required to set the TXIE bit.
32.7.2
Reception using DMA
DMA (direct memory access) can be enabled for reception by setting the RXDMAEN bit of
the I2C_CR1 register. Data is loaded from the I2C_RXDR register to an SRAM area
configured through the DMA peripheral (refer to Section 10: Direct memory access
controller (DMA)) whenever the RXNE bit is set. Only the data (including PEC) are
transferred with DMA.
In controller mode, the initialization, the target address, direction, number of bytes and
START bit are programmed by software. When all data are transferred using DMA, DMA
must be initialized before setting the START bit. The end of transfer is managed with the
NBYTES counter.
