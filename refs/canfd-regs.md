# FDCAN — FDCAN registers (только STM32G0x1, RM0444)
> Источник: ST RM0444 Rev 6, ch.36, 36.4 FDCAN registers, pp.1215-1247. Функционал — refs/canfd.md. Только G0x1
> Ссылка: sources/rm0444-stm32g0x1-advanced-armbased-32bit-mcus-stmicroelectronics.pdf

36.4
FDCAN registers
36.4.1
FDCAN core release register (FDCAN_CREL)
Address offset: 0x0000
Reset value: 0x3214 1218

36.4.2
FDCAN endian register (FDCAN_ENDN)
Address offset: 0x0004
Reset value: 0x8765 4321

The register read must give the reset value to ensure no endianness issue.
36.4.3
FDCAN data bit timing and prescaler register (FDCAN_DBTP)
Address offset: 0x000C
Reset value: 0x0000 0A33
This register is only writable if the CCE and INIT bits of the FDCAN_CCCR are set. The
CAN time quantum can be programmed in the range of 1 to 32 FDCAN clock periods:
tq = (DBRP[4:0] + 1) FDCAN clock periods.
REL[3:0]
STEP[3:0]
SUBSTEP[3:0]
YEAR[3:0]
MON[7:0]
DAY[7:0]
Bits 31:28 REL[3:0]: 3
Bits 27:24 STEP[3:0]: 2
Bits 23:20 SUBSTEP[3:0]: 1
Bits 19:16 YEAR[3:0]: 4
Bits 15:8 MON[7:0]: 12
Bits 7:0 DAY[7:0]: 18
ETV[31:16]
ETV[15:0]
Bits 31:0 ETV[31:0]: Endianness test value
The endianness test value is 0x8765 4321.

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 |  | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | TDC | Res. | Res. |  |  | DBRP[4:0] |  |  |  |
|  |  |  |  |  |  |  |  | rw |  |  | rw | rw |  | rw | rw | rw |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 |  | 2 | 1 | 0 |
| Res. | Res. | Res. |  | DTSEG1[4:0] |  |  |  |  | DTSEG2[3:0] |  |  |  |  | DSJW[3:0] |  |  |
|  |  |  | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw |  | rw | rw | rw |
DTSEG1[4:0] is the sum of PROP_SEG and PHASE_SEG1. DTSEG2[3:0] is
PHASE_SEG2. Therefore, the length of the bit time is
(programmed values) × [DTSEG1[4:0] + DTSEG2[3:0] + 3] × tq or
(functional values) × [SYNC_SEG + PROP_SEG + PHASE_SEG1 + PHASE_SEG2] × tq.
The information processing time (IPT) is 0, meaning the data for the next bit is available at
the first clock edge after the sample point.

Bits 31:24 Reserved, must be kept at reset value.
Bit 23 TDC: Transceiver delay compensation
0: Transceiver delay compensation disabled
1: Transceiver delay compensation enabled
Bits 22:21 Reserved, must be kept at reset value.
Bits 20:16 DBRP[4:0]: Data bit rate prescaler
The value by which the oscillator frequency is divided to generate the bit time quanta. The bit
time is built up from a multiple of this quantum. Valid values for the baud rate prescaler are 0
to 31. The hardware interpreters this value as the value programmed plus 1.
Bits 15:13 Reserved, must be kept at reset value.
Bits 12:8 DTSEG1[4:0]: Data time segment before sample point
Valid values are 0 to 31. The value used by the hardware is the one programmed,
incremented by 1, that is tBS1 = (DTSEG1[4:0] + 1) × tq.
Bits 7:4 DTSEG2[3:0]: Data time segment after sample point
Valid values are 0 to 15. The value used by the hardware is the one programmed,
incremented by 1, i.e. tBS2 = (DTSEG2[3:0] + 1) × tq.
Bits 3:0 DSJW[3:0]: Synchronization jump width
Valid values are 0 to 15. The value used by the hardware is the one programmed,
incremented by 1: tSJW = (DSJW[3:0] + 1) × tq.
With an FDCAN clock of 8 MHz, the reset value 0x0000 0A33 configures the FDCAN for a
fast bit rate of 500 kbit/s.
The data phase bit rate must be higher than or equal to the nominal bit rate.
36.4.4
FDCAN test register (FDCAN_TEST)
Write access to this register is enabled by setting the TEST bit of the FDCAN_CCCR
register. All register functions are set to their reset values when this bit is cleared.
Loop-back mode and software control of Tx pin FDCANx_TX are hardware test modes.
Programming TX[1:0] differently from 00 can disturb the message transfer on the CAN bus.
Address offset: 0x0010

36.4.5
FDCAN RAM watchdog register (FDCAN_RWD)
The RAM watchdog monitors the READY output of the message RAM. A message RAM
access starts the message RAM watchdog counter with the value configured through the
WDC[7:0] bitfield of the FDCAN_RWD register.
The counter is reloaded with WDC[7:0] when the message RAM signals successful
completion by activating its READY output. In case there is no response from the message
RAM until the counter has counted down to 0, the counter stops, and the interrupt flag WDI
is set in the FDCAN_IR register. The RAM watchdog counter is clocked by the fdcan_pclk
clock.
Address offset: 0x0014

RX
TX[1:0]
LBCK
Bits 31:8 Reserved, must be kept at reset value.
Bit 7 RX: Receive pin
This bit is used to monitor the actual value of FDCANx_RX. It is synchronized with the
FDCANx_RX pin, so it is set after reset if the FDCAN is connected to a network.
0: The CAN bus is dominant (FDCANx_RX = 0)
1: The CAN bus is recessive (FDCANx_RX = 1)
Bits 6:5 TX[1:0]: Control of transmit pin
00: Reset value, FDCANx_TX TX is controlled by the CAN core, updated at the end of the
CAN bit time
01: Sample point can be monitored at pin FDCANx_TX
10: Dominant (0) level at pin FDCANx_TX
11: Recessive (1) at pin FDCANx_TX
Bit 4 LBCK: Loop-back mode
0: Reset value, loop-back mode is disabled
1: Loop-back mode is enabled (see Power-down (Sleep mode))
Bits 3:0 Reserved, must be kept at reset value.
WDV[7:0]
WDC[7:0]

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| NISO | TXP | EFBI | PXHD | Res. | Res. | BRSE | FDOE | TEST | DAR | MON | CSR | CSA | ASM | CCE | INIT |
| rw | rw | rw | rw |  |  | rw | rw | rw | rw | rw | rw | r | rw | rw | rw |
Bits 15:8 WDV[7:0]: Watchdog value
Actual message RAM watchdog counter value.
Bits 7:0 WDC[7:0]: Watchdog configuration
Start value of the message RAM watchdog counter. With the reset value of 00, the counter is
disabled.
This bitfield is write-protected (P): write access is possible only when the CCE and INIT bits
of the FDCAN_CCCR register are both set.
36.4.6
FDCAN CC control register (FDCAN_CCCR)
Address offset: 0x0018
Reset value: 0x0000 0001
For details about setting and clearing single bits, see Software initialization.

Bit 15 NISO: Non-ISO operation
If this bit is set, the FDCAN uses the CAN FD frame format as specified by the Bosch CAN
FD Specification V1.0.
0: CAN FD frame format according to ISO11898-1
1: CAN FD frame format according to Bosch CAN FD Specification V1.0
Bit 14 TXP: Transmit pause enable
If this bit is set, the FDCAN pauses for two CAN bit times before starting the next
transmission after successfully transmitting a frame.
0: Disabled
1: Enabled
Bit 13 EFBI: Edge filtering during bus integration
0: Edge filtering disabled
1: Two consecutive dominant tq required to detect an edge for hard synchronization
Bit 12 PXHD: Protocol exception handling disable
0: Protocol exception handling enabled
1: Protocol exception handling disabled
Bits 11:10 Reserved, must be kept at reset value.
Bit 9 BRSE: FDCAN bit rate switching
0: Bit rate switching for transmissions disabled
1: Bit rate switching for transmissions enabled
Bit 8 FDOE: FD operation enable
0: FD operation disabled
1: FD operation enabled
Due to the synchronization mechanism between the two clock domains, there can be a
delay until the value written to INIT can be read back. Therefore, the programmer has to
assure that the previous value written to INIT has been accepted by reading INIT before
setting INIT to a new value.
36.4.7
FDCAN nominal bit timing and prescaler register (FDCAN_NBTP)
Address offset: 0x001C
Reset value: 0x0600 0A03
Bit 7 TEST: Test mode enable
0: Normal operation, FDCAN_TEST holds reset values
1: Test mode, write access to FDCAN_TEST enabled
Bit 6 DAR: Disable automatic retransmission
0: Automatic retransmission of messages not transmitted successfully enabled
1: Automatic retransmission disabled
Bit 5 MON: Bus monitoring mode
This bit can only be set by software when both CCE and INIT are set. The bit can be cleared
by the host at any time.
0: Bus monitoring mode disabled
1: Bus monitoring mode enabled
Bit 4 CSR: Clock stop request
0: No clock stop requested
1: Clock stop requested. When clock stop is requested, first INIT and then CSA is set after all
pending transfer requests have been completed and the CAN bus is idle.
Bit 3 CSA: Clock stop acknowledge
0: No clock stop acknowledged
1: FDCAN can be set in power-down by stopping APB clock and kernel clock.
Bit 2 ASM: ASM restricted operation mode
The restricted operation mode is intended for applications that adapt themselves to different
CAN bit rates. The application tests different bit rates and leaves the restricted operation
mode after it has received a valid frame. In the optional restricted operation mode the node is
able to transmit and receive data and remote frames and it gives acknowledge to valid
frames, but it does not send active error frames or over.load frames. In case of an error
condition or overload condition, it does not send dominant bits, instead it waits for the
occurrence of bus-idle condition to resynchronize itself to the CAN communication. The error
counters are not incremented. Bit ASM can only be set by software when both CCE and INIT
are set. The bit can be cleared by the software at any time.
0: Normal CAN operation
1: Restricted operation mode active
Bit 1 CCE: Configuration change enable
0: The CPU has no write access to the protected configuration registers.
1: The CPU has write access to the protected configuration registers (while INIT set in
FDCAN_CCCR).
Bit 0 INIT: Initialization
0: Normal operation
1: Initialization started

| 31 | 30 | 29 |  | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 |  | 20 | 19 |  | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  |  | NSJW[6:0] |  |  |  |  |  |  |  |  | NBRP[8:0] |  |  |  |  |  |  |
| rw | rw | rw |  | rw | rw | rw | rw | rw | rw | rw | rw |  | rw | rw |  | rw | rw | rw |
| 15 | 14 | 13 |  | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 |  | 4 | 3 |  | 2 | 1 | 0 |
|  |  |  |  | NTSEG1[7:0] |  |  |  |  | Res. |  |  |  | NTSEG2[6:0] |  |  |  |  |  |
| rw | rw | rw |  | rw | rw | rw | rw | rw |  | rw | rw |  | rw | rw |  | rw | rw | rw |
This register is only writable if the CCE and INIT bits of the FDCAN_CCCR register are both
set. The CAN bit time can be programed in the range of 4 to 81 × tq. The CAN time quantum
can be programmed in the range of 1 to 1024 FDCAN kernel clock periods:
tq = (BRP + 1) × FDCAN clock period fdcan_ker_ck.
NTSEG1[7:0] is the sum of PROP_SEG and PHASE_SEG1. NTSEG2[6:0] is
PHASE_SEG2. Therefore, the length of the bit time is
(programmed values) × [NTSEG1[7:0] + NTSEG2[6:0] + 3] × tq or
(functional values) × [SYNC_SEG + PROP_SEG + PHASE_SEG1 + PHASE_SEG2] × tq.
The information processing time (IPT) is 0, meaning the data for the next bit is available at
the first clock edge after the sample point.

Bits 31:25 NSJW[6:0]: Nominal (re)synchronization jump width
Valid values are 0 to 127. The actual interpretation by the hardware of this value is such that
the used value is the one programmed incremented by one.
This bitfield is write-protected (P): write access is possible only when the CCE and INIT bits of
the FDCAN_CCCR register are both set.
Bits 24:16 NBRP[8:0]: Bit rate prescaler
Value by which the oscillator frequency is divided for generating the bit time quanta. The bit
time is built up from a multiple of this quantum. Valid values are 0 to 511. The actual
interpretation by the hardware of this value is such that one more than the value programmed
here is used.
This bitfield is write-protected (P): write access is possible only when the CCE and INIT bits of
the FDCAN_CCCR register are both set.
Bits 15:8 NTSEG1[7:0]: Nominal time segment before sample point
Valid values are 0 to 255. The actual interpretation by the hardware of this value is such that
one more than the programmed value is used.
This bitfield is write-protected write (P): write access is possible only when the CCE and INIT
bits of the FDCAN_CCCR register are both set.
Bit 7 Reserved, must be kept at reset value.
Bits 6:0 NTSEG2[6:0]: Nominal time segment after sample point
Valid values are 0 to 127. The actual interpretation by the hardware of this value is such that
one more than the programmed value is used.
With a CAN kernel clock of 48 MHz, the reset value of 0x0600 0A03 configures the FDCAN
for a bit rate of 3 Mbit/s.
36.4.8
FDCAN timestamp counter configuration register (FDCAN_TSCC)
Address offset: 0x0020

36.4.9
FDCAN timestamp counter value register (FDCAN_TSCV)
Address offset: 0x0024

TCP[3:0]
TSS[1:0]
Bits 31:20 Reserved, must be kept at reset value.
Bits 19:16 TCP[3:0]: Timestamp counter prescaler
Configures the timestamp and timeout counters time unit in multiples of CAN bit times
[1…16].
The actual interpretation by the hardware of this value is such that one more than the value
programmed here is used.
In CAN FD mode, the internal timestamp counter TCP does not provide a constant time base
due to the different CAN bit times between arbitration phase and data phase. Thus CAN FD
requires an external counter for timestamp generation (TSS[1:0] = 10).
This bitfield is write-protected (P): write access is possible only when the CCE and INIT bits
of the FDCAN_CCCR register are both set.
Bits 15:2 Reserved, must be kept at reset value.
Bits 1:0 TSS[1:0]: Timestamp select
00: Timestamp counter value always 0x0000
01: Timestamp counter value incremented according to TCP
10: External timestamp counter from TIM3 value (tim3_cnt[0:15])
11: Same as 00.
These bits are write-protected write (P): write access is possible only when the CCE and INIT
bits of the FDCAN_CCCR register are both set.
TSC[15:0]

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  | TOP[15:0] |  |  |  |  |  |  |  |  |
| rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | TOS[1:0] |  | ETOC |
|  |  |  |  |  |  |  |  |  |  |  |  |  | rw | rw | rw |
Bits 15:0 TSC[15:0]: Timestamp counter
The internal/external timestamp counter value is captured on start of frame (both Rx and Tx).
When TSS[1:0] = 01 in FDCAN_TSCC, the timestamp counter is incremented in multiples of
CAN bit times [1 … 16] depending on the configuration of TCP[3:0] in FDCAN_TSCC. A wrap
around sets the TSW interrupt flag in FDCAN_IR. Write access resets the counter to 0.
When TSS[1:0] = 10, TSC[15:0] reflects the external timestamp counter value. A write
access has no impact.
A “wrap around” is a change of the timestamp counter value from non-0 to 0 that is not
caused by write access to FDCAN_TSCV.
36.4.10
FDCAN timeout counter configuration register (FDCAN_TOCC)
Address offset: 0x0028
Reset value: 0xFFFF 0000

Bits 31:16 TOP[15:0]: Timeout period
Start value of the timeout counter (down-counter). Configures the timeout period.
This bitfield is write-protected (P), write access is possible only when the CCE and INIT bits of
the FDCAN_CCCR register are both set.
Bits 15:3 Reserved, must be kept at reset value.
Bits 2:1 TOS[1:0]: Timeout select
When operating in continuous mode, a write to FDCAN_TOCV presets the counter to the
value configured by TOP[15:0] in FDCAN_TOCC and continues down-counting. When the
timeout counter is controlled by one of the FIFOs, an empty FIFO presets the counter to the
value configured by TOP[15:0]. Down-counting is started when the first FIFO element is
stored.
00: Continuous operation
01: Timeout controlled by Tx event FIFO
10: Timeout controlled by Rx FIFO 0
11: Timeout controlled by Rx FIFO 1
This bitfield is write-protected (P), write access is possible only when the CCE and INIT bits of
the FDCAN_CCCR register are both set.
Bit 0 ETOC: Timeout counter enable
0: Timeout counter disabled
1: Timeout counter enabled
This bit is write-protected (P), write access is possible only when the CCE and INIT bits of the
FDCAN_CCCR register are both set.
For more details, see Timeout counter.
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  |  | CEL[7:0] |  |  |  |  |
|  |  |  |  |  |  |  |  | rc_r | rc_r | rc_r | rc_r | rc_r | rc_r | rc_r | rc_r |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| RP |  |  |  | REC[6:0] |  |  |  |  |  |  | TEC[7:0] |  |  |  |  |
| r | r | r | r | r | r | r | r | r | r | r | r | r | r | r | r |
36.4.11
FDCAN timeout counter value register (FDCAN_TOCV)
Address offset: 0x002C
Reset value: 0x0000 FFFF

TOC[15:0]

Bits 15:0 TOC[15:0]: Timeout counter
The timeout counter is decremented in multiples of CAN bit times [1 … 16] depending on the
configuration of the TCP[3:0] bitfield of the FDCAN_TSCC register. When decremented to 0,
the TOO interrupt flag is set in FDCAN_IR and the timeout counter is stopped. Start and
reset/restart conditions are configured via TOS[1:0] in FDCAN_TOCC.
36.4.12
FDCAN error counter register (FDCAN_ECR)
Address offset: 0x0040

Bits 31:24 Reserved, must be kept at reset value.
Bits 23:16 CEL[7:0]: CAN error logging
The counter is incremented each time when a CAN protocol error causes the transmit error
counter or the receive error counter to be incremented. It is reset by read access to CEL[7:0].
The counter stops at 0xFF; the next increment of TEC[7:0] or REC[6:0] sets the ELO
interrupt flag in FDCAN_IR.
Access type is rc_r: cleared on read.
Bit 15 RP: Receive error passive
0: The receive error counter is below the error passive level of 128.
1: The receive error counter has reached the error passive level of 128.
Bits 14:8 REC[6:0]: Receive error counter
Actual state of the receive error counter, values between 0 and 127.
Bits 7:0 TEC[7:0]: Transmit error counter
Actual state of the transmit error counter, values between 0 and 255.
When the ASM bit of the FDCAN_CCCR is set, the CAN protocol controller does not
increment TEC and REC when a CAN protocol error is detected, but CEL[7:0] is still
incremented.
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  |  | TDCV[6:0] |  |  |  |
|  |  |  |  |  |  |  |  |  | r | r | r | r | r | r | r |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | PXE | REDL | RBRS | RESI |  | DLEC[2:0] |  | BO | EW | EP | ACT[1:0] |  |  | LEC[2:0] |  |
|  | rc_r | rc_r | rc_r | rc_r | rs | rs | rs | r | r | r | r | r | rs | rs | rs |
36.4.13
FDCAN protocol status register (FDCAN_PSR)
Address offset: 0x0044
Reset value: 0x0000 0707

Bits 31:23 Reserved, must be kept at reset value.
Bits 22:16 TDCV[6:0]: Transmitter delay compensation value
Position of the secondary sample point, defined by the sum of the measured delay from
FDCAN_TX to FDCAN_RX and TDCO[6:0] in FDCAN_TDCR. The SSP position is, in the
data phase, the number of minimum time quanta (mtq) between the start of the transmitted bit
and the secondary sample point. Valid values are 0 to 127 × mtq.
Bit 15 Reserved, must be kept at reset value.
Bit 14 PXE: Protocol exception event
0: No protocol exception event occurred since last read access
1: Protocol exception event occurred
Bit 13 REDL: Received FDCAN message
This bit is set independent of acceptance filtering.
0: Since this bit was cleared by the CPU, no FDCAN message has been received.
1: Message in FDCAN format with EDL flag set has been received.
Access type is rc_r: cleared on read.
Bit 12 RBRS: BRS flag of last received FDCAN message
This bit is set together with REDL, independent of acceptance filtering.
0: Last received FDCAN message did not have its BRS flag set.
1: Last received FDCAN message had its BRS flag set.
Access type is rc_r: cleared on read.
Bit 11 RESI: ESI flag of last received FDCAN message
This bit is set together with REDL, independent of acceptance filtering.
0: Last received FDCAN message did not have its ESI flag set.
1: Last received FDCAN message had its ESI flag set.
Access type is rc_r: cleared on read.
Bits 10:8 DLEC[2:0]: Data last error code
Type of last error that occurred in the data phase of a FDCAN format frame with its BRS flag
set. Coding is the same as for LEC[2:0]. This field is cleared when a FDCAN format frame
with its BRS flag set has been transferred (reception or transmission) without error.
Access type is rs: set on read.
Bit 7 BO: Bus-off status
0: The FDCAN is not in bus-off state.
1: The FDCAN is in bus-off state.
When a frame in FDCAN format has reached the data phase with the BRS flag set, the next
CAN event (error or valid frame) is shown in DLEC[2:0] instead of LEC[2:0]. An error in a
fixed stuff bit of an FDCAN CRC sequence is shown as a form error, not as a stuff error.
The bus-off recovery sequence (see CAN Specification Rev. 2.0 or ISO11898-1) cannot be
shortened by setting or clearing the INIT bit of the FDCAN_CCCR register. If the device
enters bus-off, it sets the INIT bit of its own, stopping all bus activities. Once INIT has been
cleared by the CPU, the device waits for 129 occurrences of bus-idle (129 × 11 consecutive
recessive bits) before resuming normal operation. At the end of the bus-off recovery
sequence, the error management counters are reset. During the waiting time after clearing
INIT, each time a sequence of 11 recessive bits has been monitored, a bit0 error code is
written to LEC[2:0] of FDCAN_PSR, enabling the CPU to check up whether the CAN bus is
Bit 6 EW: Warning status
0: Both error counters are below the error-warning limit of 96.
1: At least one of error counter has reached the error-warning limit of 96.
Bit 5 EP: Error passive
0: The FDCAN is in the error-active state. It normally takes part in bus communication and
sends an active error flag when an error has been detected.
1: The FDCAN is in the error-passive state.
Bits 4:3 ACT[1:0]: Activity
Monitors the module’s CAN communication state.
00: Synchronizing: node is synchronizing on CAN communication.
01: Idle: node is neither receiver nor transmitter.
10: Receiver: node is operating as receiver.
11: Transmitter: node is operating as transmitter.
Bits 2:0 LEC[2:0]: Last error code
LEC[2:0] indicates the type of the last error to occur on the CAN bus. This bitfield is cleared
when a message has been transferred (reception or transmission) without error.
000: No error occurred since LEC[2:0] has been cleared by successful reception or
transmission.
001: Stuff error. More than five equal bits in a sequence have occurred in a part of a received
message where this is not allowed.
010: Form error. A fixed format part of a received frame has the wrong format.
011: Ack error. The message transmitted by the FDCAN was not acknowledged by another
node.
100: Bit1 error. During the transmission of a message (with the exception of the arbitration
field), the device wanted to send a recessive level (bit of logical value 1), but the monitored
bus value was dominant.
101: Bit0 error. During the transmission of a message (or acknowledge bit, or active error
flag, or overload flag), the device wanted to send a dominant level (data or identifier bit logical
value 0), but the monitored bus value was recessive. During bus-off recovery this status is set
each time a sequence of 11 recessive bits has been monitored. This enables the CPU to
monitor the proceeding of the bus-off recovery sequence (indicating the bus is not stuck at
dominant or continuously disturbed).
110: CRC error. The CRC check sum of a received message was incorrect. The CRC of an
incoming message does not match with the CRC calculated from the received data.
111: No change. Any read access to the protocol status register reinitializes LEC[2:0] to 7.
When the LEC[2:0] shows the value 7, no CAN bus event was detected since the last CPU
read access to the protocol status register.
Access type is rs: set on read.

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | ARA | PED | PEA | WDI | BO | EW | EP | ELO |
|  |  |  |  |  |  |  |  | rc_w1 | rc_w1 | rc_w1 | rc_w1 | rc_w1 | rc_w1 | rc_w1 | rc_w1 |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| TOO | MRAF | TSW | TEFL | TEFF | TEFN | TFE | TCF | TC | HPM | RF1L | RF1F | RF1N | RF0L | RF0F | RF0N |
| rc_w1 | rc_w1 | rc_w1 | rc_w1 | rc_w1 | rc_w1 | rc_w1 | rc_w1 | rc_w1 | rc_w1 | rc_w1 | rc_w1 | rc_w1 | rc_w1 | rc_w1 | rc_w1 |
stuck at dominant or continuously disturbed, and to monitor the bus-off recovery sequence.
The REC[6:0] bitfield of the FDCAN_ECR register is used to count these sequences.
36.4.14
FDCAN transmitter delay compensation register (FDCAN_TDCR)
Address offset: 0x0048

TDCO[6:0]
TDCF[6:0]

Bits 31:15 Reserved, must be kept at reset value.
Bits 14:8 TDCO[6:0]: Transmitter delay compensation offset
Offset value defining the distance between the measured delay from FDCAN_TX to
FDCAN_RX and the secondary sample point. Valid values are 0 to 127 × mtq.
This bitfield is write-protected (P), which means that write access is possible only when the
Bit 7 Reserved, must be kept at reset value.
Bits 6:0 TDCF[6:0]: Transmitter delay compensation filter window length
Defines the minimum value for the SSP position, dominant edges on FDCAN_RX that would
result in an earlier SSP position are ignored for transmitter delay measurements.
This bitfield is write-protected (P), which means that write access is possible only when the
36.4.15
FDCAN interrupt register (FDCAN_IR)
The flags are set when one of the listed conditions is detected (edge-sensitive). The flags
remain set until the host clears them. A flag is cleared by writing 1 to the corresponding bit
position.
Writing 0 has no effect. A hard reset clears the register. The configuration of FDCAN_IE
controls whether an interrupt is generated. The configuration of FDCAN_ILS controls on
which interrupt line an interrupt is signaled.
Address offset: 0x0050

Bits 31:24 Reserved, must be kept at reset value.
Bit 23 ARA: Access to reserved address
0: No access to reserved address occurred
1: Access to reserved address occurred
Bit 22 PED: Protocol error in data phase (data bit time is used)
0: No protocol error in data phase
1: Protocol error in data phase detected (DLEC[2:0] different from 0 and 7 in FDCAN_PSR)
Bit 21 PEA: Protocol error in arbitration phase (nominal bit time is used)
0: No protocol error in arbitration phase
1: Protocol error in arbitration phase detected (LEC[2:0] different from 0 and 7 in
FDCAN_PSR)
Bit 20 WDI: Watchdog interrupt
0: No message RAM watchdog event occurred
1: Message RAM watchdog event due to missing READY
Bit 19 BO: Bus-off status
0: Bus-off status unchanged
1: Bus-off status changed
Bit 18 EW: Warning status
0: Error-warning status unchanged
1: Error-warning status changed
Bit 17 EP: Error passive
0: Error-passive status unchanged
1: Error-passive status changed
Bit 16 ELO: Error logging overflow
0: CAN error logging counter did not overflow.
1: Overflow of CAN error logging counter occurred.
Bit 15 TOO: Timeout occurred
0: No timeout
1: Timeout reached
Bit 14 MRAF: Message RAM access failure
The flag is set when the Rx handler:
-
has not completed acceptance filtering or storage of an accepted message until the
arbitration field of the following message has been received. In this case acceptance
filtering or message storage is aborted and the Rx handler starts processing of the
following message.
-
was unable to write a message to the message RAM. In this case message storage is
aborted.
In both cases the FIFO put index is not updated. The partly stored message is overwritten
when the next message is stored to this location.
The flag is also set when the Tx handler was not able to read a message from the message
RAM in time. In this case message transmission is aborted. In case of a Tx handler access
failure, the FDCAN is switched into restricted operation mode (see Restricted operation
mode). To leave restricted operation mode, the host CPU has to clear the ASM of the
FDCAN_CCCR register.
0: No message RAM access failure occurred
1: Message RAM access failure occurred

Bit 13 TSW: Timestamp wraparound
0: No timestamp counter wrap-around
1: Timestamp counter wrapped around
Bit 12 TEFL: Tx event FIFO element lost
0: No Tx event FIFO element lost
1: Tx event FIFO element lost
Bit 11 TEFF: Tx event FIFO full
0: Tx event FIFO Not full
1: Tx event FIFO full
Bit 10 TEFN: Tx event FIFO new entry
0: Tx event FIFO unchanged
1: Tx handler wrote Tx event FIFO element.
Bit 9 TFE: Tx FIFO empty
0: Tx FIFO non-empty
1: Tx FIFO empty
Bit 8 TCF: Transmission cancellation finished
0: No transmission cancellation finished
1: Transmission cancellation finished
Bit 7 TC: Transmission completed
0: No transmission completed
1: Transmission completed
Bit 6 HPM: High-priority message
0: No high-priority message received
1: High-priority message received
Bit 5 RF1L: Rx FIFO 1 message lost
0: No Rx FIFO 1 message lost
1: Rx FIFO 1 message lost
Bit 4 RF1F: Rx FIFO 1 full
0: Rx FIFO 1 not full
1: Rx FIFO 1 full
Bit 3 RF1N: Rx FIFO 1 new message
0: No new message written to Rx FIFO 1
1: New message written to Rx FIFO 1
Bit 2 RF0L: Rx FIFO 0 message lost
0: No Rx FIFO 0 message lost
1: Rx FIFO 0 message lost
Bit 1 RF0F: Rx FIFO 0 full
0: Rx FIFO 0 not full
1: Rx FIFO 0 full
Bit 0 RF0N: Rx FIFO 0 new message
0: No new message written to Rx FIFO 0
1: New message written to Rx FIFO 0

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | ARAE | PEDE | PEAE | WDIE | BOE | EWE | EPE | ELOE |
|  |  |  |  |  |  |  |  | rw | rw | rw | rw | rw | rw | rw | rw |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| TOOE | MRAFE | TSWE | TEFLE | TEFFE | TEFNE | TFEE | TCFE | TCE | HPME | RF1LE | RF1FE | RF1NE | RF0LE | RF0FE | RF0NE |
| rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw | rw |
36.4.16
FDCAN interrupt enable register (FDCAN_IE)
The settings in the interrupt enable register determine which status changes in the interrupt
register are signaled on an interrupt line.
Address offset: 0x0054

Bits 31:24 Reserved, must be kept at reset value.
Bit 23 ARAE: Access to reserved address enable
Bit 22 PEDE: Protocol error in data phase enable
Bit 21 PEAE: Protocol error in arbitration phase enable
Bit 20 WDIE: Watchdog interrupt enable
Bit 19 BOE: Bus-off status
Bit 18 EWE: Warning status interrupt enable
Bit 17 EPE: Error passive interrupt enable
Bit 16 ELOE: Error logging overflow interrupt enable
Bit 15 TOOE: Timeout occurred interrupt enable
Bit 14 MRAFE: Message RAM access failure interrupt enable
Bit 13 TSWE: Timestamp wraparound interrupt enable
Bit 12 TEFLE: Tx event FIFO element lost interrupt enable
Bit 11 TEFFE: Tx event FIFO full interrupt enable
Bit 10 TEFNE: Tx event FIFO new entry interrupt enable
Bit 9 TFEE: Tx FIFO empty interrupt enable
Bit 8 TCFE: Transmission cancellation finished interrupt enable
Bit 7 TCE: Transmission completed interrupt enable
Bit 6 HPME: High-priority message interrupt enable
Bit 5 RF1LE: Rx FIFO 1 message lost interrupt enable
Bit 4 RF1FE: Rx FIFO 1 full interrupt enable
Bit 3 RF1NE: Rx FIFO 1 new message interrupt enable
Bit 2 RF0LE: Rx FIFO 0 message lost interrupt enable
Bit 1 RF0FE: Rx FIFO 0 full interrupt enable
Bit 0 RF0NE: Rx FIFO 0 new message interrupt enable

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | PERR | BERR | MISC | TFERR | SMSG | RXFIF O1 | RXFIF O0 |
|  |  |  |  |  |  |  |  |  | rw | rw | rw | rw | rw | rw | rw |
36.4.17
FDCAN interrupt line select register (FDCAN_ILS)
This register assigns an interrupt generated by a specific group of interrupt flags from the
interrupt register to one of the two module interrupt lines. For interrupt generation, the
respective interrupt line has to be enabled via the EINT0 and EINT1 bit of the FDCAN_ILE
register.
Address offset: 0x0058

Bits 31:7 Reserved, must be kept at reset value.
Bit 6 PERR: Protocol error grouping the following interruption
ARAL: Access to reserved address line
PEDL: Protocol error in data phase line
PEAL: Protocol error in arbitration phase line
WDIL: Watchdog interrupt line
BOL: Bus-off status
EWL: Warning status interrupt line
Bit 5 BERR: Bit and line error grouping the following interruption
EPL Error passive interrupt line
ELOL: Error logging overflow interrupt line
Bit 4 MISC: Interrupt regrouping the following interruption
TOOL: Timeout occurred interrupt line
MRAFL: Message RAM access failure interrupt line
TSWL: Timestamp wraparound interrupt line
Bit 3 TFERR: Tx FIFO ERROR grouping the following interruption
TEFLL: Tx event FIFO element lost interrupt line
TEFFL: Tx event FIFO full interrupt line
TEFNL: Tx event FIFO new entry interrupt line
TFEL: Tx FIFO empty interrupt line
Bit 2 SMSG: Status message bit grouping the following interruption
TCFL: Transmission cancellation finished interrupt line
TCL: Transmission completed interrupt line
HPML: High-priority message interrupt line
Bit 1 RXFIFO1: RX FIFO bit grouping the following interruption
RF1LL: Rx FIFO 1 message lost interrupt line
RF1FL: Rx FIFO 1 full interrupt line
RF1NL: Rx FIFO 1 new message interrupt line
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. |  | LSE[3:0] |  |  | Res. | Res. | Res. |  |  | LSS[4:0] |  |  |
|  |  |  |  | rw | rw | rw | rw |  |  |  | rw | rw | rw | rw | rw |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | F0OM | F1OM | Res. | Res. | ANFS[1:0] |  | ANFE[1:0] |  | RRFS | RRFE |
|  |  |  |  |  |  | rw | rw |  |  | rw | rw | rw | rw | rw | rw |
Bit 0 RXFIFO0: RX FIFO bit grouping the following interruption
RF0LL: Rx FIFO 0 message lost interrupt line
RF0FL: Rx FIFO 0 full interrupt line
RF0NL: Rx FIFO 0 new message interrupt line
36.4.18
FDCAN interrupt line enable register (FDCAN_ILE)
Each of the two interrupt lines to the CPU can be enabled/disabled separately by
programming the EINT0 and EINT1 bits.
Address offset: 0x005C

EINT1
EINT0

Bits 31:2 Reserved, must be kept at reset value.
Bit 1 EINT1: Enable interrupt line 1
0: Interrupt line fdcan_intr0_it disabled
1: Interrupt line fdcan_intr0_it enabled
Bit 0 EINT0: Enable interrupt line 0
0: Interrupt line fdcan_intr1_it disabled
1: Interrupt line fdcan_intr1_it enabled
36.4.19
FDCAN global filter configuration register (FDCAN_RXGFC)
Global settings for message ID filtering. The global filter configuration controls the filter path
for standard and extended messages as described in Figure 400 and Figure 401.
Address offset: 0x0080

Bits 31:28 Reserved, must be kept at reset value.
Bits 27:24 LSE[3:0]: Number of extended filter elements in the list
0: No extended message ID filter
1 to 8: Number of extended message ID filter elements
> 8: Values greater than 8 are interpreted as 8.
This bitfield is write-protected (P), which means that write access is possible only when the
Bits 23:21 Reserved, must be kept at reset value.
Bits 20:16 LSS[4:0]: Number of standard filter elements in the list
0: No standard message ID filter
1 to 28: Number of standard message ID filter elements
> 28: Values greater than 28 are interpreted as 28.
This bitfield is write protected (P), which means that write access by the bits is possible only
when the CCE and INIT bits of the FDCAN_CCCR register are both set.
Bit 9 F0OM: FIFO 0 operation mode (overwrite or blocking)
This bit is write-protected (P), which means that write access is possible only when the CCE
Bit 8 F1OM: FIFO 1 operation mode (overwrite or blocking)
This bit is write-protected (P), which means that write access is possible only when the CCE
Bits 7:6 Reserved, must be kept at reset value.
Bits 5:4 ANFS[1:0]: Accept Non-matching frames standard
Defines how received messages with 11-bit IDs that do not match any element of the filter list
are treated.
00: Accept in Rx FIFO 0
01: Accept in Rx FIFO 1
10: Reject
11: Reject
This bitfield is write-protected (P), which means write access is possible only when the CCE
Bits 3:2 ANFE[1:0]: Accept non-matching frames extended
Defines how received messages with 29-bit IDs that do not match any element of the filter list
are treated.
00: Accept in Rx FIFO 0
01: Accept in Rx FIFO 1
10: Reject
11: Reject
This bitfield is write-protected (P), which means that write access is possible only when the
Bit 1 RRFS: Reject remote frames standard
0: Filter remote frames with 11-bit standard IDs
1: Reject all remote frames with 11-bit standard IDs
This bit is write-protected (P), which means that write access is possible only when the CCE

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 |  | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. |  |  |  |  |  |  | EIDM[28:16] |  |  |  |  |  |  |  |
|  |  |  | rw | rw | rw | rw | rw | rw |  | rw | rw | rw | rw | rw | rw | rw |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 |  | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|  |  |  |  |  |  |  | EIDM[15:0] |  |  |  |  |  |  |  |  |  |
| rw | rw | rw | rw | rw | rw | rw | rw | rw |  | rw | rw | rw | rw | rw | rw | rw |
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| FLST | Res. | Res. |  |  | FIDX[4:0] |  |  | MSI[1:0] |  | Res. | Res. | Res. |  | BIDX[2:0] |  |
| r |  |  | r | r | r | r | r | r | r |  |  |  | r | r | r |
Bit 0 RRFE: Reject remote frames extended
0: Filter remote frames with 29-bit standard IDs
1: Reject all remote frames with 29-bit standard IDs
This bit is write-protected (P), which means that write access is possible only when the CCE
36.4.20
FDCAN extended ID and mask register (FDCAN_XIDAM)
Address offset: 0x0084
Reset value: 0x1FFF FFFF

Bits 31:29 Reserved, must be kept at reset value.
Bits 28:0 EIDM[28:0]: Extended ID mask
For acceptance filtering of extended frames the extended ID AND mask is AND-ed with the
message ID of a received frame. Intended for masking of 29-bit IDs in SAE J1939. With the
reset value of all bits set, the mask is not active.
This bitfield is write-protected (P), which means that write access is possible only when the
36.4.21
FDCAN high-priority message status register (FDCAN_HPMS)
This register is updated every time a message ID filter element configured to generate a
priority event match. This can be used to monitor the status of incoming high priority
messages and to enable fast access to these messages.
Address offset: 0x0088

Bit 15 FLST: Filter list
Indicates the filter list of the matching filter element:
0: Standard filter list
1: Extended filter list
Bits 14:13 Reserved, must be kept at reset value.
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | RF0L | F0F | Res. | Res. | Res. | Res. | Res. | Res. | F0PI[1:0] |  |
|  |  |  |  |  |  | r | r |  |  |  |  |  |  | r | r |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | F0GI[1:0] |  | Res. | Res. | Res. | Res. |  | F0FL[3:0] |  |  |
|  |  |  |  |  |  | r | r |  |  |  |  | r | r | r | r |
Bits 12:8 FIDX[4:0]: Filter index
Index of matching filter element.
Range: 0 to LSS[4:0] - 1 or LSE[3:0] - 1 in FDCAN_RXGFC.
Bits 7:6 MSI[1:0]: Message storage indicator
00: No FIFO selected
01: FIFO overrun
10: Message stored in FIFO 0
11: Message stored in FIFO 1
Bits 5:3 Reserved, must be kept at reset value.
Bits 2:0 BIDX[2:0]: Buffer index
Index of Rx FIFO element to which the message was stored. Only valid when MSI[1] = 1.
36.4.22
FDCAN Rx FIFO 0 status register (FDCAN_RXF0S)
Address offset: 0x0090

Bits 31:26 Reserved, must be kept at reset value.
Bit 25 RF0L: Rx FIFO 0 message lost
This bit is a copy of the RF0L interrupt flag of the FDCAN_IR register. When RF0L is cleared,
this bit is also cleared.
0: No Rx FIFO 0 message lost
1: Rx FIFO 0 message lost, also set after write attempt to Rx FIFO 0 of size 0
Bit 24 F0F: Rx FIFO 0 full
0: Rx FIFO 0 not full
1: Rx FIFO 0 full
Bits 23:18 Reserved, must be kept at reset value.
Bits 17:16 F0PI[1:0]: Rx FIFO 0 put index
Rx FIFO 0 write index pointer.
Range: 0 to 2.
Bits 9:8 F0GI[1:0]: Rx FIFO 0 get index
Rx FIFO 0 read index pointer.
Range: 0 to 2.
Bits 7:4 Reserved, must be kept at reset value.
Bits 3:0 F0FL[3:0]: Rx FIFO 0 fill level
Number of elements stored in Rx FIFO 0.
36.4.23
CAN Rx FIFO 0 acknowledge register (FDCAN_RXF0A)
Address offset: 0x0094

36.4.24
FDCAN Rx FIFO 1 status register (FDCAN_RXF1S)
Address offset: 0x0098

F0AI[2:0]
Bits 2:0 F0AI[2:0]: Rx FIFO 0 acknowledge index
After the host has read a message or a sequence of messages from Rx FIFO 0, it has to
write the buffer index of the last element read from Rx FIFO 0 to F0AI[2:0]. This sets the Rx
FIFO 0 get index (F0GI[1:0] of FDCAN_RXF0S) to F0AI[2:0] + 1 and updates the FIFO 0 fill
level (F0FL[3:0] FDCAN_RXF0S).
RF1L
F1F
F1PI[1:0]
F1GI[1:0]
F1FL[3:0]
Bits 31:26 Reserved, must be kept at reset value.
Bit 25 RF1L: Rx FIFO 1 message lost
This bit is a copy of the RF1L interrupt flag of the FDCAN_IR register. When RF1L is cleared,
this bit is also cleared.
0: No Rx FIFO 1 message lost
1: Rx FIFO 1 message lost, also set after write attempt to Rx FIFO 1 of size 0
Bit 24 F1F: Rx FIFO 1 full
0: Rx FIFO 1 not full
1: Rx FIFO 1 full
Bits 23:18 Reserved, must be kept at reset value.
Bits 17:16 F1PI[1:0]: Rx FIFO 1 put index
Rx FIFO 1 write index pointer.
Range: 0 to 2.

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  | F1AI[2:0] |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | rw | rw | rw |
Bits 9:8 F1GI[1:0]: Rx FIFO 1 get index
Rx FIFO 1 read index pointer.
Range: 0 to 2.
Bits 7:4 Reserved, must be kept at reset value.
Bits 3:0 F1FL[3:0]: Rx FIFO 1 fill level
Number of elements stored in Rx FIFO 1.
36.4.25
FDCAN Rx FIFO 1 acknowledge register (FDCAN_RXF1A)
Address offset: 0x009C

Bits 2:0 F1AI[2:0]: Rx FIFO 1 acknowledge index
After the host has read a message or a sequence of messages from Rx FIFO 1, it has to
write the buffer index of the last element read from Rx FIFO 1 to F1AI[2:0]. This sets the Rx
FIFO 1 get index (F1GI[1:0] of FDCAN_RXF1S) to F1AI[2:0] + 1 and updates the FIFO 1 fill
level (F1FL[3:0] FDCAN_RXF1S).
36.4.26
FDCAN Tx buffer configuration register (FDCAN_TXBC)
Address offset: 0x00C0

TFQM

Bits 31:25 Reserved, must be kept at reset value.
Bit 24 TFQM: Tx FIFO/queue mode
0: Tx FIFO operation
1: Tx queue operation.
This bit is write-protected (P), which means that write access is possible only when the CCE
Bits 23:0 Reserved, must be kept at reset value.
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  | TRP[2:0] |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | r | r | r |
36.4.27
FDCAN Tx FIFO/queue status register (FDCAN_TXFQS)
The Tx FIFO/queue status is related to the pending Tx requests listed in the
FDCAN_TXBRP register. Therefore, the effect of add/cancellation requests can be delayed
due to a running Tx scan (FDCAN_TXBRP not yet updated).
Address offset: 0x00C4
Reset value: 0x0000 0003

TFQF
TFQPI[1:0]
TFGI[1:0]
TFFL[2:0]

Bits 31:22 Reserved, must be kept at reset value.
Bit 21 TFQF: Tx FIFO/queue full
0: Tx FIFO/queue not full
1: Tx FIFO/queue full
Bits 20:18 Reserved, must be kept at reset value.
Bits 17:16 TFQPI[1:0]: Tx FIFO/queue put index
Tx FIFO/queue write index pointer, range 0 to 3
Bits 9:8 TFGI[1:0]: Tx FIFO get index
Tx FIFO read index pointer, range 0 to 3. Read as 0 when Tx queue operation is configured
(TFQM = 1 in FDCAN_TXBC)
Bits 7:3 Reserved, must be kept at reset value.
Bits 2:0 TFFL[2:0]: Tx FIFO free level
Number of consecutive free Tx FIFO elements starting from TFGI, range 0 to 3. Read as 0
when Tx queue operation is configured (TFQM = 1 in FDCAN_TXBC).
36.4.28
FDCAN Tx buffer request pending register (FDCAN_TXBRP)
Address offset: 0x00C8

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  | AR[2:0] |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | rw | rw | rw |
Bits 2:0 TRP[2:0]: Transmission request pending
Each Tx buffer has its own transmission request pending bit. The bits are set via the
FDCAN_TXBAR register. The bits are cleared after a requested transmission has completed
or has been canceled via the FDCAN_TXBCR register.
After the FDCAN_TXBRP bit has been set, a Tx scan is started to check for the pending Tx
request with the highest priority (Tx buffer with lowest message ID).
A cancellation request resets the corresponding transmission request pending bit of the
FDCAN_TXBRP register. In case a transmission has already been started when a
cancellation is requested, this is done at the end of the transmission, regardless whether the
transmission was successful or not. The cancellation request bits are directly cleared after the
corresponding FDCAN_TXBRP bit has been cleared.
After a cancellation has been requested, a finished cancellation is signaled via the
FDCAN_TXBCF in the following cases:
–
after successful transmission together with the corresponding TXBTO bit
–
when the transmission has not yet been started at the point of cancellation
–
when the transmission has been aborted due to lost arbitration
–
when an error occurred during frame transmission
In DAR mode, all transmissions are automatically canceled if they are not successful. The
corresponding FDCAN_TXBCF bit is set for all unsuccessful transmissions.
0: No transmission request pending
1: Transmission request pending
FDCAN_TXBRP bits set while a Tx scan is in progress are not considered during this
particular Tx scan. In case a cancellation is requested for such a Tx buffer, this add request
is canceled immediately. The corresponding FDCAN_TXBRP bit is cleared.
36.4.29
FDCAN Tx buffer add request register (FDCAN_TXBAR)
Address offset: 0x00CC

Bits 2:0 AR[2:0]: Add request
Each Tx buffer has its own add request bit. Writing a 1 sets the corresponding add request
bit; writing a 0 has no impact. This enables the host to set transmission requests for multiple
Tx buffers with one write to FDCAN_TXBAR. When no Tx scan is running, the bits are
cleared immediately, else the bits remain set until the Tx scan process has completed.
0: No transmission request added
1: Transmission requested added.
If an add request is applied for a Tx buffer with pending transmission request
(corresponding FDCAN_TXBRP bit already set), the request is ignored.
36.4.30
FDCAN Tx buffer cancellation request register (FDCAN_TXBCR)
Address offset: 0x00D0

36.4.31
FDCAN Tx buffer transmission occurred register (FDCAN_TXBTO)
Address offset: 0x00D4

CR[2:0]
Bits 2:0 CR[2:0]: Cancellation request
Each Tx buffer has its own cancellation request bit. Writing a 1 sets the corresponding CR bit;
writing a 0 has no impact.
This enables the host to set cancellation requests for multiple Tx buffers with one write to
FDCAN_TXBCR. The bits remain set until the corresponding FDCAN_TXBRP bit is cleared.
0: No cancellation pending
1: Cancellation pending
TO[2:0]
Bits 2:0 TO[2:0]: Transmission occurred.
Each Tx buffer has its own TO bit. The bits are set when the corresponding FDCAN_TXBRP
bit is cleared after a successful transmission. The bits are cleared when a new transmission
is requested by writing a 1 to the corresponding bit of register FDCAN_TXBAR.
0: No transmission occurred
1: Transmission occurred

36.4.32
FDCAN Tx buffer cancellation finished register (FDCAN_TXBCF)
Address offset: 0x00D8

36.4.33
FDCAN Tx buffer transmission interrupt enable register
(FDCAN_TXBTIE)
Address offset: 0x00DC

CF[2:0]
Bits 2:0 CF[2:0]: Cancellation finished
Each Tx buffer has its own CF bit. The bits are set when the corresponding FDCAN_TXBRP
bit is cleared after a cancellation was requested via FDCAN_TXBCR. In case the
corresponding FDCAN_TXBRP bit was not set at the point of cancellation, CF is set
immediately. The bits are cleared when a new transmission is requested by writing a 1 to the
corresponding bit of the FDCAN_TXBAR register.
0: No transmit buffer cancellation
1: Transmit buffer cancellation finished
TIE[2:0]
Bits 2:0 TIE[2:0]: Transmission interrupt enable
Each Tx buffer has its own TIE bit.
0: Transmission interrupt disabled
1: Transmission interrupt enable

36.4.34
FDCAN Tx buffer cancellation finished interrupt enable register
(FDCAN_TXBCIE)
Address offset: 0x00E0

36.4.35
FDCAN Tx event FIFO status register (FDCAN_TXEFS)
Address offset: 0x00E4

CFIE[2:0]
Bits 2:0 CFIE[2:0]: Cancellation finished interrupt enable.
Each Tx buffer has its own CFIE bit.
0: Cancellation finished interrupt disabled
1: Cancellation finished interrupt enabled
TEFL
EFF
EFPI[1:0]
EFGI[1:0]
EFFL[2:0]
Bits 31:26 Reserved, must be kept at reset value.
Bit 25 TEFL: Tx event FIFO element lost
This bit is a copy of the TEFL interrupt flag of the FDCAN_IR. When TEFL is cleared, this bit
is also cleared.
0 No Tx event FIFO element lost
1 Tx event FIFO element lost, also set after write attempt to Tx event FIFO of size 0.
Bit 24 EFF: Event FIFO full
0: Tx event FIFO not full
1: Tx event FIFO full
Bits 23:18 Reserved, must be kept at reset value.
Bits 17:16 EFPI[1:0]: Event FIFO put index
Tx event FIFO write index pointer.

36.4.36
FDCAN Tx event FIFO acknowledge register (FDCAN_TXEFA)
Address offset: 0x00E8

36.4.37
FDCAN CFG clock divider register (FDCAN_CKDIV)
Address offset: 0x0100

Bits 9:8 EFGI[1:0]: Event FIFO get index
Tx event FIFO read index pointer.
Bits 7:3 Reserved, must be kept at reset value.
Bits 2:0 EFFL[2:0]: Event FIFO fill level
Number of elements stored in Tx event FIFO.
EFAI[1:0]
Bits 31:2 Reserved, must be kept at reset value.
Bits 1:0 EFAI[1:0]: Event FIFO acknowledge index
After the host has read an element or a sequence of elements from the Tx event FIFO, it has
to write the index of the last element read from Tx event FIFO to EFAI[1:0]. This sets the Tx
event FIFO get index (EFGI[1:0] of FDCAN_TXEFS) to EFAI[1:0] + 1 and updates the FIFO 0
fill level (EFFL[2:0] of FDCAN_TXEFS).
PDIV[3:0]
Bits 31:4 Reserved, must be kept at reset value.

| Offset | Register name | 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0x0000 | FDCAN_CREL | REL[3:0] |  |  |  | STEP[3:0] |  |  |  | SUBSTEP [3:0] |  |  |  | YEAR[3:0] |  |  |  | MON[7:0] |  |  |  |  |  |  |  | DAY[7:0] |  |  |  |  |  |  |  |
|  | Reset value | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| 0x0004 | FDCAN_ENDN | ETV[31:0] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Reset value | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 |
| 0x0008 | Reserved | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0x000C | FDCAN_DBTP | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | TDC | Res. | Res. | DBRP[4:0] |  |  |  |  | Res. | Res | Res. | DTSEG1[4:0] |  |  |  |  | DTSEG2[3:0] |  |  |  | DSJW[3:0] |  |  |  |
|  | Reset value |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  |  |  | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 0x0010 | FDCAN_TEST | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | RX | TX[1:0] |  | LBCK | Res. | Res. | Res. | Res. |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 |  |  |  |  |
Bits 3:0 PDIV[3:0]: input clock divider
The CAN kernel clock can be divided prior to be used by the CAN subsystem. The rate must
be computed using the divider output clock.
0000: Divide by 1
0001: Divide by 2
0010: Divide by 4
0011: Divide by 6
0100: Divide by 8
0101: Divide by 10
0110: Divide by 12
0111: Divide by 14
1000: Divide by 16
1001: Divide by 18
1010: Divide by 20
1011: Divide by 22
1100: Divide by 24
1101: Divide by 26
1110: Divide by 28
1111: Divide by 30
This bitfield is write-protected (P): which means that write access is possible only when the
CCE bit of the FDCAN_CCCR register is set.
Note: The clock divider is common to all FDCAN instances. Only FDCAN1 instance has
FDCAN_CKDIV register, which changes clock divider for all instances.
If several FDCAN instances are present, the input clock divider must be modified before
configuring the other FDCAN instances.

36.4.38
FDCAN register map

Table 224. FDCAN register map and reset values
| Offset | Register name | 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0x0014 | FDCAN_RWD | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | WDV[7:0] |  |  |  |  |  |  |  | WDC[7:0] |  |  |  |  |  |  |  |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x0018 | FDCAN_CCCR | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | NISO | TXP | EFBI | PXHD | Res. | Res. | BRSE | FDOE | TEST | DAR | MON | CSR | CSA | ASM | CCE | INT |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| 0x001C | FDCAN_NBTP | NSJW[6:0] |  |  |  |  |  |  | NBRP[8:0] |  |  |  |  |  |  |  |  | NTSEG1[7:0] |  |  |  |  |  |  |  | Res. | NTSEG2[6:0] |  |  |  |  |  |  |
|  | Reset value | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 |
| 0x0020 | FDCAN_TSCC | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | TCP[3:0] |  |  |  | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | TSS[1:0] |  |
|  | Reset value | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x0024 | FDCAN_TSCV | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | TSC[15:0] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Reset value | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x0028 | FDCAN_TOCC | TOP[15:0] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | TOS[1:0] |  | ETOC |
|  | Reset value | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x002C | FDCAN_TOCV | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | TOC[15:0] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 0x0030- 0x003C | Reserved | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0x0040 | FDCAN_ECR | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | CEL[7:0] |  |  |  |  |  |  |  | RP | REC[6:0] |  |  |  |  |  |  | TEC[7:0] |  |  |  |  |  |  |  |
|  | Reset value |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x0044 | FDCAN_PSR | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | TDCV[6:0] |  |  |  |  |  |  | Res. | PXE | REDL | RBRSRESI1 | RESI | DLEC[2:0] |  |  | BO | EW | EP | ACT[1:0] |  | LEC[2;0] |  |  |
|  | Reset value |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 |
| 0x0048 | FDCAN_TDCR | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | TDCO[6:0] |  |  |  |  |  |  | Res. | TDCF[6:0] |  |  |  |  |  |  |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x004C | Reserved | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0x0050 | FDCAN_IR | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | ARA | PED | PEA | WDI | BO | EW | EP | ELO | TOO | MRAF | TSW | TEFL | TEFF | TEFN | TFE | TCF | TC | HPM | RF1L | RF1F | RF1N | RF0L | RF0F | RF0N |
|  | Reset value |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x0054 | FDCAN_IE | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | ARAE | PEDE | PEAE | WDIE | BOE | EWE | EPE | ELOE | TOOE | MRAFE | TSWE | TEFLE | TEFFE | TEFNE | TFEE | TCFE | TCE | HPME | RF1LE | RF1FE | RF1NE | RF0LE | RF0FE | RF0NE |
|  | Reset value |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
Table 224. FDCAN register map and reset values (continued)
| Offset | Register name | 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0x0058 | FDCAN_ILS | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | PERR | BERR | MISC | TFERR | SMSG | RXFIFO1 | RXFIFO0 |
|  | Reset value | 0 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x005C | FDCAN_ILE | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | EINT1 | EINT0 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 |
| 0x0060- 0x007C | Reserved | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0x0080 | FDCAN _RXGFC | Res. | Res. | Res. | Res. | LSE[3:0]. |  |  |  | Res. | Res. | Res. | LSS[4:0] |  |  |  |  | Res. | Res. | Res. | Res. | Res. | Res. | F0OM | F1OM | Res. | Res. | ANFS[1:0] |  | ANFE[1:0] |  | RRFS | RRFE |
|  | Reset value |  |  |  |  | 0 | 0 | 0 | 0 |  |  |  | 0 | 0 | 0 | 0 | 0 |  |  |  |  |  |  | 0 | 0 |  |  | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x0084 | FDCAN _XIDAM | Res. | Res. | Res. | EIDM[28:0] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Reset value |  |  |  | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 0x0088 | FDCAN_HPMS | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | FLST | Res. | Res. | FIDX[4:0] |  |  |  |  | MSI[1:0] |  | Res. | Res. | Res. | BIDX[2:0] |  |  |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  |  |  | 0 | 0 | 0 |
| 0x0090 | FDCAN _RXF0S | Res. | Res. | Res. | Res. | Res. | Res. | RF0L | F0F | Res. | Res. | Res. | Res. | Res. | Res. | F0PI[1:0] |  | Res. | Res. | Res. | Res. | Res. | Res. | F0GI[1:0] |  | Res. | Res. | Res. | Res. | F0FL[3:0] |  |  |  |
|  | Reset value |  |  |  |  |  |  | 0 | 0 |  |  |  |  |  |  | 0 | 0 |  |  |  |  |  |  | 0 | 0 |  |  |  |  | 0 | 0 | 0 | 0 |
| 0x0094 | FDCAN _RXF0A | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | F0AI[2:0] |  |  |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 |
| 0x0098 | FDCAN _RXF1S | Res. | Res. | Res. | Res. | Res. | Res. | RF1L | F1F | Res. | Res. | Res. | Res. | Res. | Res. | F1PI[1:0] |  | Res. | Res. | Res. | Res. | Res. | Res. | F1GI[1:0] |  | Res. | Res. | Res. | Res. | F1FL[3:0] |  |  |  |
|  | Reset value |  |  |  |  |  |  | 0 | 0 |  |  |  |  |  |  | 0 | 0 |  |  |  |  |  |  | 0 | 0 |  |  |  |  | 0 | 0 | 0 | 0 |
| 0x009C | FDCAN _RXF1A | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | F1AI[2:0] |  |  |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 |
| 0x00A0- 0x00BC | Reserved | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0x00C0 | FDCAN _TXBC | Res. | Res. | Res. | Res. | Res. | Res. | Res. | TFQM | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
|  | Reset value |  |  |  |  |  |  |  | 0 | 0 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0x00C4 | FDCAN _TXFQS | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | TFQF | Res. | Res. | Res. | TFQPI[1:0] |  | Res. | Res. | Res. | Res. | Res. | Res. | TFGI[1:0] |  | Res. | Res. | Res. | Res. | Res. | TFFL[2:0] |  |  |
|  | Reset value |  |  |  |  |  |  |  |  |  |  | 0 |  |  |  | 0 | 0 |  |  |  |  |  |  | 0 | 0 |  |  |  |  |  | 0 | 1 | 1 |
Table 224. FDCAN register map and reset values (continued)
| Offset | Register name | 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0x00C8 | FDCAN _TXBRP | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | TRP2 | TRP1 | TRP0 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 |
| 0x00CC | FDCAN _TXBAR | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | AR2 | AR1 | AR0 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 |
| 0x00D0 | FDCAN _TXBCR | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | CR2 | CR1 | CR0 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 |
| 0x00D4 | FDCAN _TXBTO | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | TO2 | TO1 | TO0 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 |
| 0x00D8 | FDCAN _TXBCF | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | CF2 | CF1 | CF0 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 |
| 0x00DC | FDCAN _TXBTIE | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | TIE2 | TIE1 | TIE0 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 |
| 0x00E0 | FDCAN _TXBCIE | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | CFIE2 | CFIE1 | CFIE0 |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 |
| 0x00E4 | FDCAN _TXEFS | Res. | Res. | Res. | Res. | Res. | Res. | TEFL | EFF | Res. | Res. | Res. | Res. | Res. | Res. | EFPI[1:0] |  | Res. | Res. | Res. | Res. | Res. | Res. | EFG[1:0] |  | Res. | Res. | Res. | Res. | Res. | EFFL[2:0] |  |  |
|  | Reset value |  |  |  |  |  |  | 0 | 0 |  |  |  |  |  |  | 0 | 0 |  |  |  |  |  |  | 0 | 0 |  |  |  |  |  | 0 | 0 | 0 |
| 0x00E8 | FDCAN _TXEFA | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | EFAI[1:0] |  |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 |
| 0x0100 | FDCAN _CKDIV | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | PDIV[3:0] |  |  |  |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 | 0 |
Table 224. FDCAN register map and reset values (continued)
Refer to Section 2.2: Memory organization for the register boundary addresses.
