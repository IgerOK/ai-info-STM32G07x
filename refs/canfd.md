# FDCAN — FD controller area network (только STM32G0x1, RM0444), функционал
> Источник: ST RM0444 Rev 6, ch.36 FDCAN, 36.1-36.3, pp.1182-1214. Регистры — refs/canfd-regs.md. В G070 (G0x0) FDCAN отсутствует
> Ссылка: sources/rm0444-stm32g0x1-advanced-armbased-32bit-mcus-stmicroelectronics.pdf

36
36.1
Introduction
The controller area network (CAN) subsystem (see Figure 392) consists of two CAN
modules, a shared message RAM, and a configuration block. Refer to the memory map for
the base address of each of these parts.
The modules (FDCAN) are compliant with ISO 11898-1: 2015 (CAN protocol specification
version 2.0 part A, B) and CAN FD protocol specification version 1.0.
A 0.8-Kbyte message RAM per FDCAN instance is used for filtering, transmitting event
FIFOs, and receiving and transmitting FIFOs.

Figure 392. CAN subsystem.

MSv54068V5
CANFDL
FDCAN1_TX
FDCAN1_RX
Interrupts
interface
CANFDL
RAM
Controller / Arbiter
Message RAM
interface
CAN core
fdcan1_intr0_it
fdcan1_intr1_it
TX Handler
TX prioritization
Frame Synchro
Tx Req
Tx State
Rx
State
fdcan_pclk
RX Handler
Acceptance filter
fdcan_ts[0:15]
CFG_APB
RAM_APB
Ctrl_APB
/ 1..30
CKDIV
Subsystem
configuration
register
fdcan_tq_ck
32-bit APB bus
fdcan_ker_ck
Message RAM
Buffers
FIFOs
Filters
Configuration
Kernel clock
domain
APB clock domain
FDCAN2_TX
FDCAN2_RX
Control and
Configuration
registers
PDIV[3:0]
fdcan2_intr0_it
fdcan2_intr1_it

36.2
FDCAN main features
Conform with CAN protocol version 2.0 part A, B, and ISO 11898-1: 2015
CAN FD with maximum 64 data bytes supported
CAN error logging
AUTOSAR and J1939 support
Improved acceptance filtering
Two receive FIFOs of three payloads each (up to 64 bytes per payload)
Separate signaling on reception of high priority messages
Configurable transmit FIFO/queue of three payloads (up to 64 bytes per payload)
Transmit event FIFO
Programmable loop-back test mode
Maskable module interrupts
Two clock domains: APB bus interface and CAN core kernel clock
Power-down support

36.3
FDCAN functional description
36.3.1
FDCAN block diagram
Figure 393. FDCAN block diagram
Dual interrupt lines
The FDCAN peripheral provides two interrupt lines, fdcan_intr0_it and fdcan_intr1_it.
By programming the EINT0 and EINT1 bits of the FDCAN_ILE register, the interrupt lines
can be independently enabled or disabled.
CAN core
The CAN core contains the protocol controller and receive/transmit shift registers. It handles
all ISO 11898-1: 2015 protocol functions and supports both 11-bit and 29-bit identifiers.
This block synchronizes signals from the APB clock domain to the CAN kernel clock domain
and vice versa.
MSv51819V2
FDCAN_TX
FDCAN_RX
Interrupts
interface
CANFDL
Message RAM
interface
CAN core
fdcan_intr0_it
fdcan_intr1_it
TX Handler
TX prioritization
Frame Synchro
Tx Req
Tx State Rx State
fdcan_pclk
Control and
Configuration
registers
RX Handler
Acceptance filter
fdcan_ts[0:15]
Ctrl_APB
fdcan_tq_ck
Kernel clock domain
APB clock domain

| Name | Type | Description |
|---|---|---|
| fdcan_ker_ck | Digital input | CAN subsystem kernel clock input |
| fdcan_pclk |  | CAN subsystem APB interface clock input |
| fdcann_intr0_it | Digital output | FDCAN interrupt0 |
| fdcann_intr1_it |  | FDCAN interrupt1 |
| fdcan_ts[0:15] | - | External timestamp vector |
| APB interface | Digital input/output | Single APP with multiple psel for configuration, control and RAM access |
| Name | Type | Description |
|---|---|---|
| FDCANn_RX | Digital input | FDCAN receive pin |
| FDCANn_TX | Digital output | FDCAN transmit pin |
Tx handler
The Tx handler controls the message transfer from the message RAM to the CAN core. A
maximum of three Tx buffers is available for transmission. The Tx buffer can be used as Tx
FIFO or as a Tx queue. Tx event FIFO stores Tx timestamps together with the
corresponding message ID. Transmit cancellation is also supported.
Rx handler
The Rx handler controls the transfer of received messages from the CAN core to the
external message RAM. The Rx handler supports two receive FIFOs, for storage of all
messages that have passed acceptance filtering. An Rx timestamp is stored together with
each message. Up to 28 filters can be defined for 11-bit IDs; up to eight filters for 29-bit IDs.
APB interface
The APB interface connects the FDCAN to the APB bus for configuration registers,
controller configuration, and RAM access.
Message RAM interface
The message RAM interface connects the FDCAN access to an external 1-Kbyte message
RAM through a RAM controller/arbiter.
36.3.2
FDCAN pins and internal signals
The CAN subsystem I/O signals and pins are detailed, respectively, in Table 210, Table 211,
and Figure 392.

Table 210. CAN subsystem I/O signals

Table 211. CAN subsystem I/O pins
36.3.3
Bit timing
The bit timing logic monitors the serial bus-line and performs sampling and adjustment of
the sample point by synchronizing on the start-bit edge and resynchronizing on the following
edges.
As shown in Figure 394, this operation can be explained simply by splitting the bit time in
three segments, as follows:
Synchronization segment (SYNC_SEG): a bit change is expected to occur within this
time segment, having a fixed length of one time quantum (1 × tq).
Bit segment 1 (BS1): defines the location of the sample point. It includes the
PROP_SEG and PHASE_SEG1 of the CAN standard. Its duration is programmable
from 1 to 16 time quanta, but can be automatically lengthened to compensate for
positive phase drifts due to differences in the frequency of various nodes of the
network.
Bit segment 2 (BS2): defines the location of the transmit point. It represents the
PHASE_SEG2 of the CAN standard, its duration is programmable between one and
eight time quanta, but can also be automatically shortened to compensate for negative
phase drifts.
Figure 394. Bit timing
The baud rate is the inverse of the bit time (baud rate = 1 / bit time), which, in turn, is the
sum of three components (see Figure 394):
bit time = tSyncSeg + tBS1 + tBS2
Where:
For the nominal bit time
tq = (NBRP[8:0] + 1) × tfdcan_tq_clk
tSyncSeg = 1 × tq
tBS1 = tq × (NTSEG1[7:0] + 1)
tBS2 = tq × (NTSEG2[6:0] + 1)
Where NBRP[8:0], NTSEG1[7:0], and NTSEG2[6:0] bitfields belong to the
FDCAN_NBTP register.
For the data bit time
tq = (DBRP[4:0] + 1) × tfdcan_tq_clk
tSyncSeg = 1 × tq
tBS1 = tq × (DTSEG1[4:0] + 1)
tBS2 = tq × (DTSEG2[3:0] + 1)
MS47283V1
SyncSeg
Bit segment 1 (BS1)
Bit segment 2 (BS2)
tSyncSeg
tBS2
tBS1
Sample
point
Transmit
point

Where DBRP[4:0], DTSEG1[4:0], and DTSEG2[3:0] belong to the FDCAN_DBTP
register.
The (re)synchronization jump width (SJW) defines an upper bound for the amount of
lengthening or shortening of the bit segments. It is programmable between one and four
time quanta.
A valid edge is defined as the first transition in a bit time from dominant to recessive bus
level, provided the controller itself does not send a recessive bit.
If a valid edge is detected in BS1 instead of SYNC_SEG, BS1 is extended by up to SJW, so
that the sample point is delayed.
Conversely, if a valid edge is detected in BS2 instead of SYNC_SEG, BS2 is shortened by
up to SJW, so that the transmit point is moved earlier.
As a safeguard against programming errors, the configuration of the bit timing register is
only possible while the device is in Standby mode. The FDCAN_DBTP and FDCAN_NBTP
registers (dedicated, respectively, to data and nominal bit timing) are only accessible when
the CCE and INIT of the FDCA_CCCR register are set.
The FDCAN requires that the CAN time quanta clock is always below or equal to the APB
clock (fdcan_tq_ck < fdcan_pclk).
For a detailed description of the CAN bit timing and resynchronization mechanism, refer to
the ISO 11898-1 standard.
36.3.4
Operating modes
Configuration
Access to peripheral version, hardware, and input clock divider configuration. When the
clock divider is set to 0, the primary input clock is used as it is.
Software initialization
Software initialization is started by setting the INIT bit of the FDCAN_CCCR register, by
software, by a hardware reset, or by entering bus-off state. While the INIT bit is set,
message transfers from and to the CAN bus are stopped, and the status of the CAN bus
output FDCAN_TX is recessive (high). The EML (error management logic) counters are
unchanged. Setting the INIT bit does not change any configuration register. Clearing INIT bit
of FDCAN_CCCR finishes the software initialization. Afterwards the bit stream processor
(BSP) synchronizes itself to the data transfer on the CAN bus by waiting for the occurrence
of a sequence of 11 consecutive recessive bits (bus-idle) before it can take part in bus
activities and start the message transfer.
Access to the FDCAN configuration registers is only enabled when the INIT bit and the CCE
bit of the FDCAN_CCCR register are both set.
The CCE bit of the FDCAN_CCCR register can only be set/cleared while the INIT bit of
FDCAN_CCCR is set. The CCE bit is automatically cleared when the INIT bit is cleared.

The following registers are reset when the CCE bit of the FDCAN_CCCR register is set:
FDCAN_HPMS: High priority message status
FDCAN_RXF0S: Rx FIFO 0 status
FDCAN_RXF1S: Rx FIFO 1 status
FDCAN_TXFQS: Tx FIFO/queue status
FDCAN_TXBRP: Tx buffer request pending
FDCAN_TXBTO: Tx buffer transmission occurred
FDCAN_TXBCF: Tx buffer cancellation finished
FDCAN_TXEFS: Tx event FIFO status
The timeout counter value (TOC[15:0] bit of the FDCAN_TOCV register) is preset to the
value configured by the TOP[15:0] of the FDCAN_TOCC register when the CCE bit of the
FDCAN_CCCR is set.
In addition, the state machines of the Tx handler and Rx handler are held in idle state while
the CCE bit is set.
The following registers can be written only when the CCE bit is cleared:
FDCAN_TXBAR: Tx buffer add request
FDCAN_TXBCR: Tx buffer cancellation request
The TEST and the MON bits of the FDCAN_CCCR register can be set only by software
while the INIT and the CCE bits of the FDCAN_CCCR register are both set. Both bits can be
reset at any time. The DAR bit of FDCAN_CCCR can only be set/cleared while the INIT and
CCE bits are both set.
Normal operation
The FDCAN default operating mode after hardware reset is event-driven CAN
communication. TT operation mode is not supported.
Once the FDCAN is initialized and the INIT bit of the FDCAN_CCCR register is cleared, the
FDCAN synchronizes itself to the CAN bus and is ready for communication.
After passing the acceptance filtering, received messages including message ID and DLC
are stored into the Rx FIFO 0 or Rx FIFO 1.
For messages to be transmitted, the Tx FIFO or the Tx queue can be initialized or updated.
Automated transmission on reception of remote frames is not supported.
CAN FD operation
There are two variants in the FDCAN protocol:
Long frame mode (LFM), where the data field of a CAN frame may be longer than eight
bytes.
Fast frame mode (FFM), where the control field, data field, and CRC field of a CAN
frame are transmitted with a higher bit rate compared to the beginning and to the end of
the frame.
The fast frame mode can be used in combination with the long frame mode.
The previously reserved bit in CAN frames with 11-bit identifiers and the first previously
reserved bit in CAN frames with 29-bit identifiers are decoded as FDF bit: FDF recessive
signifies a CAN FD frame, while FDF dominant signifies a classic CAN frame.

| DLC | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|
| Number of data bytes | 12 | 16 | 20 | 24 | 32 | 48 | 64 |
In a CAN FD frame, the two bits following FDF (res and BRS) decide whether the bit rate
inside this CAN FD frame is switched. A CAN FD bit rate switch is signified by res dominant
and BRS recessive. The coding of res recessive is reserved for future expansion of the
protocol. In case the FDCAN receives a frame with FDF recessive and res recessive, it
signals a protocol exception event by setting the PXE bit of the FDCAN_PSR register. When
protocol exception handling is enabled (PXHD = 0 in FDCAN_CCCR), this causes the
operation state to change from receiver (ACT[1:0] = 10 in FDCAN_PSR) to integrating
(ACT[1:0] = 00 in FDCAN_PSR) at the next sample point. If protocol exception handling is
disabled (PXHD = 1 in FDCAN_CCCR), the FDCAN treats a recessive res bit as a form
error and responds with an error frame.
CAN FD operation is enabled by programming the FDOE bit of the FDCAN_CCCR register.
In case FDOE = 1, transmission and reception of CAN FD frames are enabled.
Transmission and reception of classic CAN frames are always possible. Whether a CAN FD
frame or a classic CAN frame is transmitted can be configured via the FDF bit in the
respective Tx buffer element. With FDOE = 0, received frames are interpreted as classic
CAN frames, which leads to the transmission of an error frame when receiving a CAN FD
frame. When CAN FD operation is disabled, no CAN FD frames are transmitted even if the
FDF bit of a Tx buffer element is set. The FDOE and BRSE bits of the FDCAN_CCCR
register can only be changed while the INIT and CCE bits are both set.
With FDOE = 0, the setting of the FDF and BRS bits is ignored, and frames are transmitted
in classic CAN format. With FDOE = 1 and BRSE = 0, only the FDF bit of a Tx buffer
element is evaluated. With FDOE = 1 and BRSE = 1, transmission of CAN FD frames with
bit rate switching is enabled. All Tx buffer elements with FDF and BRS bits set are
transmitted in CAN FD format with bit rate switching.
A mode change during CAN operation is recommended only under the following conditions:
The failure rate in the CAN FD data phase is significant higher than in the CAN FD
arbitration phase. In this case, disable the CAN FD bit rate switching option for
transmissions.
During system startup, all nodes transmit classic CAN messages until it is verified that
they are able to communicate in CAN FD format. If this is true, all nodes switch to CAN
FD operation.
Wake-up messages in CAN partial networking have to be transmitted in classic CAN
format.
End-of-line programming in case not all nodes are CAN FD capable. Non-CAN FD
nodes are held in silent mode until programming is complete. Then all nodes switch
back to classic CAN communication.
In the FDCAN format, the coding of the DLC differs from that of the standard CAN format.
The DLC codes 0 to 8 have the same coding as in standard CAN, the codes 9 to 15 (that in
standard CAN all code a data field of 8 bytes) are coded according to Table 212.
         :
Table 212. DLC coding in FDCAN
In CAN FD fast frames, the bit timing is switched inside the frame, after the BRS (bit rate
switch) bit, if this bit is recessive. Before the BRS bit, in the FDCAN arbitration phase, the
standard CAN bit timing is used as defined by the FDCAN_DBTP register. In the following
FDCAN data phase, the fast CAN bit timing is used as defined by the FDCAN_DBTP
register. The bit timing is switched back from the fast timing at the CRC delimiter or when an
error is detected, whichever occurs first.
The maximum configurable bit rate in the CAN FD data phase depends on the FDCAN
kernel clock frequency. For example, with an FDCAN kernel clock frequency of 20 MHz and
the shortest configurable bit time of four time quanta (tq), the bit rate in the data phase is
5 Mbit/s.
In both data frame formats (CAN FD long frames and CAN FD fast frames), the value of bit
ESI (error status indicator) is determined by the transmitter error state at the start of the
transmission. If the transmitter is error passive, ESI is transmitted recessive, else it is
transmitted dominant. In CAN FD remote frames, the ESI bit is always transmitted
dominant, independent of the transmitter error state. The data length code of CAN FD
remote frames is transmitted as 0.
In case an FDCAN Tx buffer is configured for FDCAN transmission with DLC > 8, the first
eight bytes are transmitted as configured in the Tx buffer while the remaining part of the
data field is padded with 0xCC. When the FDCAN receives a FDCAN frame with DLC > 8,
the first eight bytes of that frame are stored into the matching Rx FIFO. The remaining bytes
are discarded.
Transceiver delay compensation
During the data phase of an FDCAN transmission, only one node is transmitting, all others
are receivers. The length of the bus line has no impact. When transmitting via pin
FDCAN_TX, the protocol controller receives the transmitted data from its local CAN
transceiver via pin FDCAN_RX. The received data is delayed by the CAN transceiver loop
delay. If this delay is greater than TSEG1 (time segment before sample point), and a bit
error is detected. Without transceiver delay compensation, the bit rate in the data phase of
an FDCAN frame is limited by the transceiver loop delay.
The FDCAN implements a delay compensation mechanism to compensate the CAN
transceiver loop delay, thereby enabling transmission with higher bit rates during the
FDCAN data phase independent of the delay of a specific CAN transceiver.
To check for bit errors during the data phase of transmitting nodes, the delayed transmit
data is compared against the received data at the secondary sample point (SSP). If a bit
error is detected, the transmitter reacts on this bit error at the next following regular sample
point. During the arbitration phase, the delay compensation is always disabled.
The transmitter delay compensation enables configurations where the data bit time is
shorter than the transmitter delay. This is enabled by setting the TDC bit of the
FDCAN_DBTP register, and described in detail in the ISO11898-1 specification.
The received bit is compared against the transmitted bit at the SSP. The SSP position is
defined as the sum of the measured delay from the FDCAN transmit output pin FDCAN_TX
through the transceiver to the receive input pin FDCAN_RX plus the transmitter delay
compensation offset as configured by TDCO[6:0] of FDCAN_TDCR. The transmitter delay
compensation offset is used to adjust the position of the SSP inside the received bit (for
example, half of the bit time in the data phase). The position of the secondary sample point
is rounded down to the next integer number of mtq (minimum time quantum, one period of
fdcan_tq_ck clock).
The TDCV[6:0] bitfield of the FDCAN_PSR register shows the actual transmitter delay
compensation value. TDCV[6:0] is cleared when the INIT is set in the FDCAN_CCCR. It is

updated at each transmission of an FD frame while the TDC bit of the FDCAN_DBTP
register is set.
The following boundary conditions have to be considered for the transmitter delay
compensation implemented in the FDCAN:
The sum of the measured delay from FDCAN_Tx to FDCAN_Rx and the configured
transmitter delay compensation offset TDCO[6:0] has to be lower than 6-bit times in the
data phase.
The sum of the measured delay from FDCAN_TX to FDCAN_RX and the configured
transmitter delay compensation offset TDCO[6:0] has to be lower than or equal to
127 × mtq. If the sum exceeds this value, the maximum value (127 × mtq) is used for
transmitter delay compensation.
The data phase ends at the sample point of the CRC delimiter, which stops checking
received bits at the SSPs.
If transmitter delay compensation is enabled by setting the TDC bit of the FDCAN_DBTP;
the measurement is started within each transmitted CAN FD frame at the falling edge of bit
FDF to bit res. The measurement is stopped when this edge is seen at the receive input pin
FDCAN_TX of the transmitter. The resolution of this measurement is one mtq.
Figure 395. Transceiver delay measurement
To avoid that a dominant glitch inside the received FDF bit ends the delay compensation
measurement before the falling edge of the received res bit (resulting in a too early SSP
position), the use of a transmitter delay compensation filter window can be enabled by
programming the TDCF[6:0] bitfield of the FDCAN_TDCR register. This defines a minimum
value for the SSP position. Dominant edges on FDCAN_RX that would result in an earlier
SSP position are ignored for transmitter delay measurement. The measurement is stopped
when the SSP position is at least TDCF[6:0] and FDCAN_RX is low.
MSv41483V2
Arbitration phase
Arbitration phase
Data phase
Data phase
FDCAN_TX
FDCAN_RX
fdcan_tq_ck
Delay counter
+
TDCR.TDCO
Transmitter delay
Res.
ESI
BRS
DLC
Delay
Delay compensation offset
SSP position
Start
Stop
FDF

Restricted operation mode
In restricted operation mode, the node is able to receive data and remote frames, and to
give acknowledge to valid frames, but it does not send data frames, remote frames, active
error frames, or overload frames. In case of an error condition or overload condition, it does
not send dominant bits. Instead, it waits for the occurrence of a bus-idle condition to
resynchronize itself to the CAN communication. The error counters (REC[6:0] and TEC[7:0]
in FDCAN_ECR) are frozen while the error logging (CEL[7:0]) is active. The software can
set the FDCAN into restricted operation mode by setting the ASM bit of FDCAN_CCCR. The
bit can only be set by software when both CCE and INIT bits are set in FDCAN_CCCR. The
bit can be cleared by software at any time.
Restricted operation mode is automatically entered when the Tx handler is not able to read
data from the message RAM in time. To leave restricted operation mode, the software has to
clear the ASM bit of FDCAN_CCCR.
The restricted operation mode can be used in applications that adapt themselves to different
CAN bit rates. In this case, the application tests different bit rates and leaves the restricted
operation mode after it has received a valid frame.
The restricted operation mode must not be combined with the loop-back mode (internal or
external).
Bus monitoring mode
The FDCAN is set in bus monitoring mode by setting the MON bit of the FDCAN_CCCR
register. In bus monitoring mode (for more details refer to ISO11898-1, 10.12 bus
monitoring), the FDCAN is able to receive valid data frames and valid remote frames, but
cannot start a transmission. In this mode, it sends only recessive bits on the CAN bus. If the
FDCAN is required to send a dominant bit (ACK bit, overload flag, active error flag), the bit is
rerouted internally so that the FDCAN can monitor it, even if the CAN bus remains in
recessive state. In bus monitoring mode, the FDCAN_TXBRP register is held in reset state.
The bus monitoring mode can be used to analyze the traffic on a CAN bus without affecting
it by the transmission of dominant bits. Figure 396 shows the connection of FDCAN_TX and
FDCAN_RX signals to the FDCAN in bus monitoring mode.
Figure 396. Pin control in bus monitoring mode
FDCAN
MS41462V1
=1
FDCAN_TX
FDCAN_RX
Tx
Rx

Disabled automatic retransmission mode (DAR)
According to the CAN specification (see ISO11898-1, 6.3.3 Recovery Management), the
FDCAN provides means for automatic retransmission of frames that have lost arbitration or
have been disturbed by errors during transmission. By default, automatic retransmission is
enabled. The DAR mode can be disabled through the DAR bit of the FDCAN_CCCR
register.
Frame transmission in DAR mode
In DAR mode, all transmissions are automatically canceled after they have been started on
the CAN bus. A Tx buffer Tx request pending bit (TRPx in FDCAN_TXBRP) is reset after
successful transmission, when a transmission has not yet been started at the point of
cancellation, when it has been aborted due to lost arbitration, or when an error has occurred
during frame transmission.
Successful transmission
The corresponding Tx buffer transmission occurred bit TOx is set in
FDCAN_TXBTO register.
The corresponding Tx buffer cancellation finished bit CFx is cleared in the
FDCAN_TXBCF register.
Successful transmission in spite of cancellation
The corresponding Tx buffer transmission occurred bit TOx is set in the
FDCAN_TXBTO register.
The corresponding Tx buffer cancellation finished bit CFx is set in the
FDCAN_TXBCF register.
Arbitration loss or frame transmission disturbed
The corresponding Tx buffer transmission occurred bit TOx is cleared in the
FDCAN_TXBTO register.
The corresponding Tx buffer cancellation finished bit CFx is set in the
FDCAN_TXBCF register.
In case of a successful frame transmission, and if the storage of Tx events is enabled, a Tx
event FIFO element is written with event type ET = 10 (transmission in spite of cancellation).
Power-down (Sleep mode)
Power-down entry
The FDCAN can be set into power-down mode controlled by setting the CSR bit of the
FDCAN_CCCR register. As long as the clock stop request is active, CSR is read as 1.
When all pending transmission requests have completed, the FDCAN waits until the bus-
idle state is detected. The FDCAN then sets the INIT bit of the FDCAN_CCCR register to
prevent any further CAN transfers. Now, the FDCAN acknowledges that it is ready for
power-down by setting the CSA bit of the FDCAN_CCCR register. In this state, before the
clocks are switched off, further register accesses can be made. A write access to the INIT
bit has no effect. Now, the module clock inputs can be switched off.
Power-down exit
To leave power-down mode, the application has to turn on the module clocks before clearing
the CSR bit. The FDCAN acknowledges this by clearing the CSA bit. Afterwards, the
application can restart CAN communication by clearing the INIT bit.

Test modes
To enable write access to FDCAN test register (FDCAN_TEST), the TEST bit of the
FDCAN_CCCR register must be set, thus enabling the configuration of test modes and
functions.
Four output functions are available for the CAN transmit pin FDCAN_TX by programming
the TX[1:0] bitfield of the FDCAN_TEST register. In addition to its default function (the serial
data output), it can drive the CAN sample point signal to monitor the FDCAN bit timing as
well as drive constant dominant or recessive values. The actual value at pin FDCAN_RX
can be read from the RX bit of FDCAN_TEST. Both functions can be used to check the CAN
bus physical layer.
Due to the synchronization mechanism between CAN kernel clock and APB clock domain,
there can be a delay of several APB clock periods between writing to TX[1:0] until the new
configuration is visible at FDCAN_TX output pin. This applies also when reading
FDCAN_RX input pin via RX.
Test modes must be used for production tests or self-test only. The software control for
FDCAN_TX pin interferes with all CAN protocol functions. It is not recommended to use test
modes for application.
External loop-back mode
The FDCAN can be set in external loop-back mode by setting the LBCK bit of the
FDCAN_TEST register. In loop-back mode, the FDCAN treats its own transmitted
messages as received messages and stores them (if they pass acceptance filtering) into Rx
FIFOs. Figure 397 shows the connection of transmit and receive signals FDCAN_TX and
FDCAN_RX to the FDCAN in external loop-back mode.
This mode is provided for hardware self-test. To be independent from external stimulation,
the FDCAN ignores acknowledge errors (recessive bit sampled in the acknowledge slot of a
data/remote frame) in loop-back mode. In this mode, the FDCAN performs an internal
feedback from its transmit output to its receive input. The actual value of the FDCAN_RX
input pin is disregarded by the FDCAN. The transmitted messages can be monitored at the
FDCAN_TX transmit pin.
Internal loop-back mode
Internal loop-back mode is entered by setting both the LBCK bit of FDCAN_TEST and the
MON bit of FDCAN_CCR. This mode can be used for a “hot self-test”, meaning the FDCAN
can be tested without affecting a running CAN system connected to the FDCAN_TX and
FDCAN_RX pins. In this mode, FDCAN_RX pin is disconnected from the FDCAN and
FDCAN_TX pin is held recessive. Figure 397 shows the connection of FDCAN_TX and
FDCAN_RX pins to the FDCAN in case of internal loop-back mode.

Figure 397. Pin control in loop-back mode
Timestamp generation
For timestamp generation, the FDCAN supplies a 16-bit wrap-around counter. A prescaler
(TCP[3:0] of FDCAN_TSCC) can be configured to clock the counter in multiples of CAN bit
times (1 to 16). The counter is readable via the TCV[15:0] bitfield of the FDCAN_TSCV
register. A write access to TSCV15:0] resets the counter to 0. When the timestamp counter
wraps around, the interrupt flag (TSW bit of FDCAN_ISR) is set.
On start of frame reception/transmission, the counter value is captured and stored into the
timestamp section of an Rx FIFO (RXTS[15:0]) or Tx event FIFO (TXTS[15:0]) element.
By programming TSS[1:0] of FDCAN_TSCC, a 16-bit timestamp can be used.
Debug mode behavior
In debug mode, the set/reset on read feature is automatically disabled during the debugger
register access, and enabled during normal MCU operation
Timeout counter
To signal timeout conditions for Rx FIFO 0, Rx FIFO 1, and the Tx event FIFO the FDCAN
supplies a 16-bit timeout counter. It operates as a down-counter and uses the same
prescaler controlled by TCP[3:0] of FDCAN_TSCC as the timestamp counter. The timeout
counter is configured via the FDCAN_TOCC register. The actual counter value can be read
from the TOC[15:0] bitfield of FDCAN_TOCV. The timeout counter can only be started while
the INIT bit of FDCAN_CCCR is cleared. It is stopped when INIT is set, for example, when
the FDCAN enters bus-off state.
The operation mode is selected by TOS[1:0] of FDCAN_TOCC. When operating in
continuous mode, the counter starts when INIT is cleared. A write to FDCAN_TOCV presets
the counter to the value configured by TOP[15:0] in FDCAN_TOCC and continues down-
counting.
When the timeout counter is controlled by one of the FIFOs, an empty FIFO presets the
counter to the value configured by TOP[15:0]. Down-counting is started when the first FIFO
element is stored. Writing to FDCAN_TOCV has no effect.
FDCAN
MS41463V2
= 1
FDCANx_Tx
FDCAN_Rx
Tx
Rx
Internal loop-back mode
FDCAN
FDCANx_Tx
FDCAN_Rx
Tx
Rx
External loop-back mode

When the counter reaches 0, the TOO interrupt flag is set in the FDCAN_IR register. In
continuous mode, the counter is immediately restarted at TOP[15:0].
The clock signal for the timeout counter is derived from the CAN core sample point signal.
Therefore, the point in time where the timeout counter is decremented may vary due to the
synchronization/resynchronization mechanism of the CAN core. If the baud rate switch
feature in FDCAN is used, the timeout counter is clocked differently in the arbitration and
data fields.
36.3.5
Error management
As described in the CAN protocol, the error management is handled entirely by hardware
using the transmit error counter (the TEC[7:0] bitfield of the FDCAN error counter register
(FDCAN_ECR)) and the receive error counter (the REC[6:0] bitfield of the FDCAN error
counter register (FDCAN_ECR)). These values are incremented or decremented according
to the error condition. For detailed information on TEC[7:0] and REC[6:0] management,
refer to the CAN standard. Both values can be read by software to determine the stability of
the network.
The bus-off state is reached when TEC[7:0] is greater than 255. This state is also indicated
by the BO flag of the FDCAN protocol status register (FDCAN_PSR). In bus-off state, the
CAN is no longer able to transmit and receive messages. It has to wait at least for the
duration of the recovery sequence specified in the CAN standard (128 occurrences of 11
consecutive recessive bits monitored on FDCAN_RX input).
Figure 398. CAN error state diagram
In initialization mode, the CAN does not monitor the FDCAN_RX signal, and therefore
cannot complete the recovery sequence. To recover from an error state, the CAN must
operate in normal mode.
ai15903
ERROR ACTIVE
ERROR PASSIVE
BUS OFF
When TEC and REC < 128
When TEC or REC > 127
When TEC > 255
When 128x11 recessive bits occur:

36.3.6
Message RAM
The message RAM is 32-bit wide, and the FDCAN module is configured to allocate up to
212 words in it. It is not necessary to configure each of the sections shown in Figure 399.
Figure 399. Message RAM configuration
When the FDCAN addresses the message RAM, it addresses 32-bit words (aligned), not a
single byte. The RAM addresses are 32-bit words, that is, only bits 15 to 2 are evaluated,
the two least significant bits are ignored.
In case of multiple instances, the RAM start address for the FDCANn is computed by end
address + 4 of FDCANn - 1, and the FDCANn end address is computed by FDCANn start
address + 0x0350 - 4.
As an example, for two instances:
FDCAN1:
Start address 0x0000
End address 0x034C (as in Figure 399)
FDCAN2:
Start address = 0x034C (FDCAN1 end address) + 4 = 0x0350
End address = 0x0350 (FDCAN2 start address) + 0x0350 - 4 = 0x069C.
Rx handling
The Rx handler controls the acceptance filtering, the transfer of received messages to one
of the two Rx FIFOs, as well as the Rx FIFO put and get indices.
Acceptance filter
The FDCAN offers the possibility to configure two sets of acceptance filters, one for
standard identifiers and another for extended identifiers. These filters can be assigned to Rx
FIFO 0 or Rx FIFO 1. For acceptance filtering, each list of filters is executed from element
#0 until the first matching element. Acceptance filtering stops at the first matching element,
and the following filter elements are not evaluated for this message.
MS47278V5
32 bits
Tx buffers
Tx event FIFO
Rx FIFO 1
Rx FIFO 0
29-bit filter
11-bit filter
TBSA
EFSA
FLESA
FLSSA
3 elements / 54 words
3 elements / 6 words
3 elements / 54 words
3 elements / 54 words
8 elements / 16 words
28 elements / 28 words
0x0000
0x0070
0x00B0
0x0188
0x0260
0x0278

The main features are:
Each filter element can be configured as
Range filter (from - to)
Filter for one or two dedicated IDs
Classic bit mask filter
Each filter element is configurable for acceptance or rejection filtering.
Each filter element can be enabled/disabled individually.
Filters are checked sequentially, execution stops with the first matching filter element
Related configuration registers are:
Global filter configuration (RXGFC)
Extended ID AND mask (XIDAM)
Depending on the configuration of the filter element (SFEC[2:0]/EFEC[2:0]), a match
triggers one of the following actions:
Store received frame in FIFO 0 or FIFO 1
Reject received frame
Set the high priority message interrupt flag HPM in FDCAN_IR
Set the high priority message interrupt flag HPM in FDCAN_IR, and store the received
frame in FIFO 0 or FIFO 1.
Acceptance filtering is started after the complete identifier has been received. After
acceptance filtering has completed, and if a matching Rx FIFO has been found, the
message handler starts writing the received message data in 32-bit portions to the matching
Rx FIFO. If the CAN protocol controller has detected an error condition (for example, CRC
error), this message is discarded with the following impact:
Rx FIFO
The put index of the matching Rx FIFO is not updated, but the related Rx FIFO element
is partly overwritten with the received data. For error type, see LEC[2:0] and DLEC[2:0]
bitfields of the FDCAN_PSR register. In case the matching Rx FIFO is operated in
overwrite mode, the boundary conditions described in Rx FIFO overwrite mode have to
be considered.
When an accepted message is written to one of the two Rx FIFOs, the unmodified received
identifier is stored independently from the used filters. The result of the acceptance filter
process strongly depends on the sequence of configured filter elements.
Range filter
The filter matches for all received frames with message IDs in the range defined by
SF1ID/SF2ID and EF1ID/EF2ID.
There are two possibilities when range filtering is used together with extended frames:
EFT[1:0] = 00: the message ID of received frames is AND-ed with the extended ID
AND mask (XIDAM) before the range filter is applied.
EFT[1:0] = 11: the extended ID AND mask (XIDAM) is not used for range filtering.

Filter for dedicated IDs
A filter element can be configured to filter for one or two specific message IDs. To filter for
one specific message ID, the filter element has to be configured with SF1ID = SF2ID and
EF1ID = EF2ID.
Classic bit mask filter
The classic bit mask filtering is intended to filter groups of message IDs by masking single
bits of a received message ID. With classic bit mask filtering SF1ID/EF1ID is used as
message ID filter, while SF2ID/EF2ID is used as filter mask.
0 bit at the filter mask masks out the corresponding bit position of the configured ID filter. For
example, the value of the received message ID at that bit position is not relevant for
acceptance filtering. Only the bits of the received message ID where the corresponding
mask bits are 1 are relevant for acceptance filtering.
In case all mask bits are 1, a match occurs only when the received message ID and the
message ID filter are identical. If all mask bits are 0, all message IDs match.
Standard message ID filtering
Figure 400 shows the flow for standard message ID (11-bit identifier) filtering. The standard
message ID filter element is described in Section 36.3.11.
The standard message filtering is controlled by the FDCAN_RXGFC register. The standard
message ID, the remote transmission request bit (RTR), and the identifier extension bit
(IDE) of the received frames are compared against the list of configured filter elements.

Figure 400. Standard message ID filter path
MS47279V1
Valid frame received
Bit identifier
Remote frame
Receive filter list enabled
Match filter
element #0
Accept
non-matching
frames
Acceptance
or Rejection
Target FIFO full
Append to target FIFO
Match filter
element #RXGFC.LSS
Reject remote frame
Discard frame
11-bit
29-bit
RXGFC[LSS[7:0]] > 0
RXGFC[LSS[7:0]] = 0
RXGFC[RRFS] = 0
RXGFC[RRFS] = 1
RXGFC[ANFS[1]] = 1
RXGFC[ANFS[1]] = 0
Reject
Accept

Extended message ID filtering
Figure 401 shows the flow for extended message ID (29-bit identifier) filtering. The extended
message ID filter element is described in Section 36.3.12.
The extended message filtering is controlled by the FDCAN_RXGFC register. The extended
message ID, the remote transmission request bit (RTR), and the identifier extension bit
(IDE) of the received frames are compared against the list of configured filter elements.
Figure 401. Extended message ID filter path
The extended ID AND mask (XIDAM) is AND-ed with the received identifier before the filter
list is executed.
MS47280V1
Valid frame received
Bit identifier
Remote frame
Receive filter list enabled
Match filter
element #0
Accept
non-matching
frames
Acceptance
or Rejection
Target FIFO full
Append to target FIFO
Match filter
element #RXGFC.LSE
Reject remote frame
Discard frame
29-bit
11-bit
RXGFC[LSE[3:0]] > 0
RXGFC[LSE[3:0]] = 0
RXGFC[RRFE] = 0
RXGFC[RRFE] = 1
RXGFC[ANFE[1]] = 1
RXGFC[ANFE[1]] = 0
Reject
Accept

Rx FIFOs
Rx FIFO 0 and Rx FIFO 1 can hold up to three elements each.
Received messages that passed acceptance filtering are transferred to the Rx FIFO as
configured by the matching filter element. For a description of the filter mechanisms
available for Rx FIFO 0 and Rx FIFO 1, see Acceptance filter. The Rx FIFO element is
described in Section 36.3.8.
When an Rx FIFO full condition is signaled by RFnF in FDCAN_IR (where n is the FIFO
number), no further messages are written to the corresponding Rx FIFO until at least one
message has been read out, and the Rx FIFO get index has been incremented. In case a
message is received while the corresponding Rx FIFO is full, this message is discarded,
and the interrupt flag RFnL is set in the FDCAN_IR register.
When reading from an Rx FIFO, the Rx FIFO get index (FnGI of FDCAN_RXFnS) + FIFO
element size has to be added to the corresponding Rx FIFO start address (FnSA).
Rx FIFO blocking mode
The Rx FIFO blocking mode is configured by clearing the FnOM bit in the FDCAN_RXGFC
register. This is the default operation mode for the Rx FIFOs.
When an Rx FIFO full condition is reached (FnPI = FnGI in FDCAN_RXFnS), no further
messages are written to the corresponding Rx FIFO until at least one message has been
read out and the Rx FIFO get index has been incremented. An Rx FIFO full condition is
signaled by FnF = 1 in FDCAN_RXFnS. In addition, the RFnF interrupt flag is set in
FDCAN_IR.
In case a message is received while the corresponding Rx FIFO is full, this message is
discarded, and the message lost condition is signaled by setting RFnL bit in
FDCAN_RXFnS. In addition, the RFnL interrupt flag is set in FDCAN_IR.
Rx FIFO overwrite mode
The Rx FIFO overwrite mode is configured by setting the FnOM bit of the FDCAN_RXGFC
register.
When an Rx FIFO full condition (FnPI = FnGI of FDCAN_RXFnS) is signaled by FnF = 1 in
FDCAN_RXFnS, the next message accepted for the FIFO overwrites the oldest FIFO
message. Put and get indices are both incremented by one.
When an Rx FIFO is operated in overwrite mode and an Rx FIFO full condition is signaled,
reading from the Rx FIFO elements must start at least at get index + 1. This is because it
may happen that a received message is written to the message RAM (put index) while the
CPU is reading from the message RAM (get index). In this case, inconsistent data can be
read from the respective Rx FIFO element. Adding an offset to the get index when reading
from the Rx FIFO avoids this problem. The offset depends on how fast the CPU accesses
the Rx FIFO.
After reading from the Rx FIFO, the number of the last element read has to be written to the
Rx FIFO acknowledge index (FnA of FDCAN_RXFnA). This increments the get index to that
element number. In case the put index has not been incremented to this Rx FIFO element,
the Rx FIFO full condition is reset (FnF = 0 in FDCAN_RXFnS).

| CCCR |  | Tx buffer element |  | Frame transmission |
|---|---|---|---|---|
| BRSE | FDOE | FDF | BRS |  |
| Ignored | 0 | Ignored | Ignored | Classic CAN |
| 0 | 1 | 0 | Ignored | Classic CAN |
| 0 | 1 | 1 | Ignored | FD without bit rate switching |
| 1 | 1 | 0 | Ignored | Classic CAN |
| 1 | 1 | 1 | 0 | FD without bit rate switching |
| 1 | 1 | 1 | 1 | FD with bit rate switching |
Tx handling
The Tx handler handles transmission requests for the Tx FIFO and the Tx queue. It controls
the transfer of transmit messages to the CAN core, the put and get indices, and the Tx event
FIFO. Up to three Tx buffers can be set up for message transmission. The CAN message
data field is configured to 64 bytes. the Tx FIFO allocates eighteen 32-bit words for storage
of a Tx element.

Table 213. Possible configurations for frame transmission
AUTOSAR requires at least three Tx queue buffers and support of transmit cancellation.
The Tx handler starts a Tx scan to check for the highest priority pending Tx request (Tx
buffer with lowest message ID) when the Tx buffer request pending register
(FDCAN_TXBRP) is updated, or when a transmission has been started.
Transmit pause
The transmit pause feature is intended for use in CAN systems where the CAN message
identifiers are permanently specified to specific values and cannot easily be changed.
These message identifiers can have a higher CAN arbitration priority than other defined
messages, while in a specific application their relative arbitration priority must be inverse.
This may lead to a case where one ECU sends a burst of CAN messages that cause
another ECU CAN messages to be delayed because that other messages have a lower
CAN arbitration priority.
As an example, if CAN ECU-1 has the feature enabled and is requested by its application
software to transmit four messages, it waits, after the first successful message transmission,
for two CAN bit times of bus-idle before it is allowed to start the next requested message. If
there are other ECUs with pending messages, these messages are started in the idle time,
and they would not need to arbitrate with the next message of ECU-1. After having received
a message, ECU-1 is allowed to start its next transmission as soon as the received
message releases the CAN bus.
The feature is controlled by the TXP bit of the CCCR register. If the bit is set, the FDCAN,
each time it has successfully transmitted a message, pauses for two CAN bit times before
starting the next transmission. This enables other CAN nodes in the network to transmit
messages even if their messages have lower prior identifiers. By default, this feature is
disabled (TXP = 0 in FDCAN_CCCR).
This feature looses up burst transmissions coming from a single node and it protects against
"babbling idiot" scenarios where the application program erroneously requests too many
transmissions.
Tx FIFO
Tx FIFO operation is configured by clearing the TFQM bit of the FDCAN_TXBC register.
Messages stored in the Tx FIFO are transmitted starting with the message referenced by
the get index (TFGI[1:0] bitfield of FDCAN_TXFQS). After each transmission, the get index
is incremented cyclically until the Tx FIFO is empty. The Tx FIFO enables transmission of
messages with the same message ID from different Tx buffers in the order that these
messages have been written to the Tx FIFO. The FDCAN calculates the Tx FIFO free level
(TFFL[2:0] bitfield of FDCAN_TXFQS) as the difference between the get and put index. It
indicates the number of available (free) Tx FIFO elements.
New transmit messages have to be written to the Tx FIFO starting with the Tx buffer
referenced by the put index (TFQPI[1:0] bitfield of FDCAN_TXFQS). An add request
increments the put index to the next free Tx FIFO element. When the put index reaches the
get index, Tx FIFO full (TFQF = 1 in FDCAN_TXFQS) is signaled. In this case, no further
messages must be written to the Tx FIFO until the next message has been transmitted and
the get index has been incremented.
When a single message is added to the Tx FIFO, the transmission is requested by setting
the FDCAN_TXBAR bit related to the Tx buffer referenced by the Tx FIFO put index.
When multiple (n) messages are added to the Tx FIFO, they are written to n consecutive Tx
buffers starting with the put index. The transmissions are then requested via the
FDCA_TXBAR register. The put index is then cyclically incremented by n. The number of
requested Tx buffers must not exceed the number of free Tx buffers as indicated by the Tx
FIFO free level.
When a transmission request for the Tx buffer referenced by the get index is canceled, the
get index is incremented to the next Tx buffer with a transmission request is pending and the
Tx FIFO free level is recalculated. When transmission cancellation is applied to any other Tx
buffer, the get index and the FIFO Free Level remain unchanged.
A Tx FIFO element allocates eighteen 32-bit words in the message RAM. The Therefore,
the start address of the next available (free) Tx FIFO buffer, is calculated by adding 18 times
the put index TFQPI[1:0] (0 … 2) to the Tx buffer start address TBSA.
Tx queue
Tx queue operation is configured by setting the TFQM of the FDCAN_TXBC register.
Messages stored in the Tx queue are transmitted starting with the message with the lowest
message ID (highest priority).
In case of mixing of standard and extended message IDs, the standard message IDs are
compared to bits [28:18] of extended message IDs.
In case multiple queue buffers are configured with the same message ID, the queue buffer
with the lowest buffer number is transmitted first.
New messages have to be written to the Tx buffer referenced by the put index (TFQPI[1:0]
in FDCAN_TXFQS). An add request cyclically increments the put index to the next free Tx
buffer. In case the Tx queue is full (TFQF = 1 in FDCAN_TXFQS), the put index is not valid
and no further message must be written to the Tx queue until at least one of the requested
messages has been sent out or a pending transmission request has been canceled.

The application can use the FDCAN_TXBRP register instead of the put index and can place
messages to any Tx buffer without pending transmission request.
A Tx queue buffer allocates eighteen 32-bit words in the message RAM. The start address
of Therefore, the next available (free) Tx queue buffer is calculated by adding 18 times the
Tx queue put index TFQPI[1:0] (0 ... 2) to the Tx buffer start address TBSA.
Transmit cancellation
The FDCAN supports transmit cancellation. To cancel a requested transmission from a Tx
queue buffer, the host has to write 1 to the corresponding bit position (= number of Tx buffer)
of the FDCAN_TXBCR register. Transmit cancellation is not intended for Tx FIFO operation.
Successful cancellation is signaled by setting the corresponding bit of the FDCAN_TXBCF
register.
In case a transmit cancellation is requested while a transmission from a Tx buffer is already
ongoing, the corresponding FDCAN _TXBRP bit remains set as long as the transmission is
in progress. If the transmission is successful, the corresponding FDCAN_TXBTO and
FDCAN_TXBCF bits are set. If the transmission is not successful, it is not repeated and only
the corresponding FDCAN_TXBCF bit is set.
In case a pending transmission is canceled immediately before it has been started, there is
a short time window where no transmission is started even if another message is pending in
the node. This can enable another node to transmit a message that can have a priority lower
than that of the second message in the node.
Tx event handling
To support Tx event handling the FDCAN has implemented a Tx event FIFO. After the
FDCAN has transmitted a message on the CAN bus, message ID and timestamp are stored
in a Tx event FIFO element. To link a Tx event to a Tx event FIFO element, the message
marker from the transmitted Tx buffer is copied into the Tx event FIFO element.
The Tx event FIFO is configured to three elements. The Tx event FIFO element is described
in Tx FIFO.
The purpose of the Tx event FIFO is to decouple handling transmit status information from
transmit message handling that is, a Tx buffer holds only the message to be transmitted,
while the transmit status is stored separately in the Tx event FIFO. This has the advantage,
especially when operating a dynamically managed transmit queue, that a Tx buffer can be
used for a new message immediately after successful transmission. There is no need to
save transmit status information from a Tx buffer before overwriting that Tx buffer.
When a Tx event FIFO full condition is signaled by the TEFF bit of the FDCAN_IR, no
further elements are written to the Tx event FIFO until at least one element has been read
out and the Tx event FIFO get index has been incremented. In case a Tx event occurs while
the Tx event FIFO is full, this event is discarded and the TEFL interrupt flag is set in the
FDCAN_IR register.
When reading from the Tx event FIFO, the Tx event FIFO get index (EFGI[1:0] of
FDCAN_TXEFS) has to be added twice to the Tx event FIFO start address EFSA.

| Bit | 31 24 |  |  |  | 23 16 |  |  |  | 15 8 | 7 0 |
|---|---|---|---|---|---|---|---|---|---|---|
| R0 | ESI | XTD | RTR | ID[28:0] |  |  |  |  |  |  |
| R1 | ANMF | FIDX[6:0] |  |  | Res. | FDF | BRS | DLC[3:0] | RXTS[15:0] |  |
| R2 | DB3[7:0] |  |  |  | DB2[7:0] |  |  |  | DB1[7:0] | D[7:0] |
| R3 | DB7[7:0] |  |  |  | DB6[7:0] |  |  |  | DB5[7:0] | DB4[7:0] |
| ... | ... |  |  |  | ... |  |  |  | ... |  |
| Rn | DBm[7:0] |  |  |  | DBm-1[7:0] |  |  |  | DBm-2[7:0] | DBm-3[7:0] |
| R0 Bit 31 ESI | Error state indicator – 0: Transmitting node is error active – 1: Transmitting node is error passive |
| R0 Bit 30 XTD | Extended identifier Signals to the host whether the received frame has a standard or extended identifier. – 0: 11-bit standard identifier – 1: 29-bit extended identifier |
36.3.7
FIFO acknowledge handling
The get indices of Rx FIFO 0, Rx FIFO 1, and the Tx event FIFO are controlled by writing to
the corresponding FIFO acknowledge index (see Section 36.4.23 and Section 36.4.25).
Writing to the FIFO acknowledge index sets the FIFO get index to the FIFO acknowledge
index plus one and thereby updates the FIFO fill level. There are two use cases:
When only a single element has been read from the FIFO (the one being pointed to by
the get index), this get index value is written to the FIFO acknowledge index.
When a sequence of elements has been read from the FIFO, it is sufficient to write the
FIFO acknowledge index only once at the end of that read sequence (value = index of
the last element read), to update the FIFO get index.
Because the CPU has free access to the FDCAN message RAM, special care has to be
taken when reading FIFO elements in an arbitrary order (get index not considered). This
might be useful when reading a high priority message from one of the two Rx FIFOs. In this
case, the FIFO acknowledge index must not be written because this would set the get index
to a wrong position and alter the FIFO fill level. In this case, some of the older FIFO
elements would be lost.
The application has to ensure that a valid value is written to the FIFO acknowledge index.
The FDCAN does not check for erroneous values.
36.3.8
FDCAN Rx FIFO element
Two Rx FIFOs are configured in the message RAM. Each Rx FIFO section can be
configured to store up to three received messages. The structure of an Rx FIFO element is
described in Table 214. The description is provided in Table 215.

Table 214. Rx FIFO element
The element size configured for storage of CAN FD messages is set to 64-byte data field.

Table 215. Rx FIFO element description
| R0 Bit 29 RTR | Remote transmission request Signals to the host whether the received frame is a data frame or a remote frame. – 0: Received frame is a data frame – 1: Received frame is a remote frame |
| R0 Bits 28:0 ID[28:0] | Identifier Standard or extended identifier depending on bit XTD. A standard identifier is stored into ID[28:18]. |
| R1 Bit 31 ANMF | Accepted non-matching frame Acceptance of non-matching frames can be enabled via ANFS[1:0] and ANFE[1:0] bitfield of FDCAN_RXGFC. – 0: Received frame matching filter index FIDX – 1: Received frame did not match any Rx filter element |
| R1 Bits 30:24 FIDX[6:0] | Filter index 0-27=Index of matching Rx acceptance filter element (invalid if ANMF = 1). Range: 0 to LSS[4:0] - 1 or LSE[3:0] - 1 in FDCAN_RXGFC. |
| R1 Bit 21 FDF | FD format – 0: Standard frame format – 1: FDCAN frame format (new DLC-coding and CRC) |
| R1 Bit 20 BRS | Bit rate switch – 0: Frame received without bit rate switching – 1: Frame received with bit rate switching |
| R1 Bits 19:16 DLC[3:0] | Data length code – 0-8: Classic CAN + CAN FD: received frame has 0-8 data bytes – 9-15: Classic CAN: received frame has 8 data bytes – 9-15: CAN FD: received frame has 12/16/20/24/32/48/64 data bytes |
| R1 Bits 15:0 RXTS[15:0] | Rx timestamp Timestamp Counter value captured on start of frame reception. Resolution depending on configuration of the timestamp counter prescaler TCP[3:0] of FDCAN_TSCC. |
| R2 Bits 31:24 DB3[7:0] | Data byte 3 |
| R2 Bits 23:16 DB2[7:0] | Data byte 2 |
| R2 Bits 15:8 DB1[7:0] | Data byte 1 |
| R2 Bits 7:0 D[7:0] | Data byte 0 |
| R3 Bits 31:24 DB7[7:0] | Data byte 7 |
| R3 Bits 23:16 DB6[7:0] | Data byte 6 |
Table 215. Rx FIFO element description (continued)
| Bit | 31 24 |  |  |  | 23 16 |  |  |  |  | 15 8 | 7 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| T0 | ESI | XTD | RTR | ID[28:0] |  |  |  |  |  |  |  |
| T1 | MM[7:0] |  |  |  | EFC | Res. | FDF | BRS | DLC[3:0] | Res. |  |
| T2 | DB3[7:0] |  |  |  | DB2[7:0] |  |  |  |  | DB1[7:0] | D[7:0] |
| T3 | DB7[7:0] |  |  |  | DB6[7:0] |  |  |  |  | DB5[7:0] | DB4[7:0] |
| ... | ... |  |  |  | ... |  |  |  |  | ... |  |
| Tn | DBm[7:0] |  |  |  | DBm-1[7:0] |  |  |  |  | DBm-2[7:0] | DBm-3[7:0] |
| T0 Bit 31 ESI(1) | Error state indicator – 0: ESI bit in CAN FD format depends only on error passive flag – 1: ESI bit in CAN FD format transmitted recessive |
| T0 Bit 30 XTD | Extended identifier – 0: 11-bit standard identifier – 1: 29-bit extended identifier |
| Field |  | Description |
|---|---|---|
| R3 Bits 15:8 DB5[7:0] | Data byte 5 |  |
| R3 Bits 7:0 DB4[7:0] | Data byte 4 |  |
| ... |  | ... |
| Rn Bits 31:24 DBm[7:0] | Data byte m |  |
| Rn Bits 23:16 DBm-1[7:0] | Data byte m-1 |  |
| Rn Bits 15:8 DBm-2[7:0] | Data byte m-2 |  |
| Rn Bits 7:0 DBm-3[7:0] | Data byte m-3 |  |
Table 215. Rx FIFO element description (continued)
36.3.9
FDCAN Tx buffer element
The Tx buffers section (three elements) can be configured to hold Tx FIFO or Tx queue. The
Tx handler distinguishes between Tx FIFO and Tx queue using the Tx buffer configuration
TFQM bit of the FDCAN_TXBC register. The element size is configured for storage of CAN
FD messages with up to 64-byte data.

Table 216. Tx buffer and FIFO element

Table 217. Tx buffer element description
| T0 Bit 29 RTR(2) | Remote transmission request – 0: Transmit data frame – 1: Transmit remote frame |
| T0 Bits 28:0 ID[28:0] | Identifier Standard or extended identifier depending on bit XTD. A standard identifier has to be written to ID[28:18]. |
| T1 Bits 31:24 MM[7:0] | Message marker Written by CPU during Tx buffer configuration. Copied into Tx event FIFO element for identification of Tx message status. |
| T1 Bit 23 EFC | Event FIFO control – 0: Do not store Tx events – 1: Store Tx events |
| T1 Bit 21 FDF | FD format – 0: Frame transmitted in classic CAN format – 1: Frame transmitted in CAN FD format |
| T1 Bit 20 BRS(3) | Bit rate switching – 0: CAN FD frames transmitted without bit rate switching – 1: CAN FD frames transmitted with bit rate switching |
| T1 Bits 19:16 DLC[3:0] | Data length code – 0 - 8: Classic CAN + CAN FD: received frame has 0-8 data bytes – 9 - 15: Classic CAN: received frame has 8 data bytes – 9 - 15: CAN FD: received frame has 12/16/20/24/32/48/64 data bytes |
| T2 Bits 31:24 DB3[7:0] | Data byte 3 |
| T2 Bits 23:16 DB2[7:0] | Data byte 2 |
| T2 Bits 15:8 DB1[7:0] | Data byte 1 |
| T2 Bits 7:0 D[7:0] | Data byte 0 |
| T3 Bits 31:24 DB7[7:0] | Data byte 7 |
| T3 Bits 23:16 DB6[7:0] | Data byte 6 |
| T3 Bits 15:8 DB5[7:0] | Data byte 5 |
| T3 Bits 7:0 DB4[7:0] | Data byte 4 |
| ... | ... |
Table 217. Tx buffer element description (continued)
| Bit | 31 24 |  |  |  | 23 16 |  |  |  | 15 8 | 7 0 |
|---|---|---|---|---|---|---|---|---|---|---|
| E0 | ESI | XTD | RTR | ID[28:0] |  |  |  |  |  |  |
| E1 | MM[7:0] |  |  |  | ET[1:0] | EDL | BRS | DLC[3:0] | TXTS[15:0] |  |
| E0 Bit 31 ESI | Error state indicator – 0: Transmitting node is error active – 1: Transmitting node is error passive |
| E0 Bit 30 XTD | Extended identifier – 0: 11-bit standard identifier – 1: 29-bit extended identifier |
| E0 Bit 29 RTR | Remote transmission request – 0: Transmit data frame – 1: Transmit remote frame |
| E0 Bits 28:0 ID[28:0] | Identifier Standard or extended identifier depending on bit XTD. A standard identifier has to be written to ID[28:18]. |
| Field |  | Description |
|---|---|---|
| Tn Bits 31:24 DBm[7:0] | Data byte m |  |
| Tn Bits 23:16 DBm-1[7:0] | Data byte m-1 |  |
| Tn Bits 15:8 DBm-2[7:0] | Data byte m-2 |  |
| Tn Bits 7:0 DBm-3[7:0] | Data byte m-3 |  |
Table 217. Tx buffer element description (continued)
1.
The ESI bit of the transmit buffer is OR-ed with the error passive flag to decide the value of the ESI bit in
the transmitted FD frame. As required by the CAN FD protocol specification, an error active node can
optionally transmit the ESI bit recessive, but an error passive node always transmits the ESI bit recessive.
2.
When RTR = 1, the FDCAN transmits a remote frame according to ISO11898-1, even if the transmission in
CAN FD format is enabled by the FDOE bit of the FDCAN_CCCR.
3.
Bits ESI, FDF, and BRS are only evaluated when CAN FD operation is enabled by setting the FDOE bit of
the FDCAN_CCCR. Bit BRS is only evaluated when in addition BRSE bit is set in FDCAN_CCCR.
36.3.10
FDCAN Tx event FIFO element
Each element stores information about transmitted messages. By reading the Tx event,
FIFO the host CPU gets this information in the order that the messages were transmitted.
Status information about the Tx event FIFO can be obtained from FDCAN_TXEFS register.

Table 218. Tx event FIFO element

Table 219. Tx event FIFO element description
| E1 Bits 31:24 MM[7:0] | Message marker Copied from Tx buffer into Tx event FIFO element for identification of Tx message status. |
| E1 Bits 23:22 EFC | Event type – 00: Reserved – 01: Tx event – 10: Transmission in spite of cancellation (always set for transmissions in DAR mode) – 11: Reserved |
| E1 Bit 21 EDL | Extended data length – 0: Standard frame format – 1: FDCAN frame format (new DLC-coding and CRC) |
| E1 Bit 20 BRS | Bit rate switching – 0: Frame transmitted without bit rate switching – 1: Frame transmitted with bit rate switching |
| T1 Bits 19:16 DLC[3:0] | Data length code 0 - 8: Frame with 0-8 data bytes transmitted 9 - 15: Frame with 8 data bytes transmitted |
| E1 Bits 15:0 TXTS[15:0] | Tx Timestamp Timestamp counter value captured on start of frame transmission. Resolution depending on configuration of the timestamp counter prescaler TCP[3:0] of FDCAN_TSCC. |
| Bit | 31 24 |  |  | 23 16 | 15 8 |  | 7 0 |
|---|---|---|---|---|---|---|---|
| S0 | SFT[1:0] | SFEC[2:0] | SFID1[10:0] |  | Res. | SFID2[10:0] |  |
Table 219. Tx event FIFO element description (continued)
36.3.11
FDCAN standard message ID filter element
Up to 28 filter elements can be configured for 11-bit standard IDs. When accessing a
standard message ID filter element, its address is the filter list standard start address
FLSSA plus the index of the filter element (0 … 27).

Table 220. Standard message ID filter element
| Bit 31:30 SFT[1:0](1) | Standard filter type – 00: Range filter from SFID1 to SFID2 – 01: Dual ID filter for SFID1 or SFID2 – 10: Classic filter: SFID1 = filter, SFID2 = mask – 11: Filter element disabled |
| Bit 29:27 SFEC[2:0] | Standard filter element configuration All enabled filter elements are used for acceptance filtering of standard frames. Acceptance filtering stops at the first matching enabled filter element or when the end of the filter list is reached. If SFEC[2:0] = 100, 101 or 110 a match sets interrupt flag IR.HPM and, if enabled, an interrupt is generated. In this case register HPMS is updated with the status of the priority match. – 000: Disable filter element – 001: Store in Rx FIFO 0 if filter matches – 010: Store in Rx FIFO 1 if filter matches – 011: Reject ID if filter matches – 100: Set priority if filter matches – 101: Set priority and store in FIFO 0 if filter matches – 110: Set priority and store in FIFO 1 if filter matches – 111: Not used |
| Bits 26:16 SFID1[10:0] | Standard filter ID 1 First ID of standard ID filter element. |
| Bits 10:0 SFID2[10:0] | Standard filter ID 2 Second ID of standard ID filter element. |
| Bit | 31 |  | 24 | 23 16 | 15 8 | 7 0 |
|---|---|---|---|---|---|---|
| F0 | EFEC[2:0] |  | EFID1[28:0] |  |  |  |
| F1 | EFT[1:0] | Res. | EFID2[28:0] |  |  |  |

Table 221. Standard message ID filter element field description
1.
With SFT[1:0] = 11 the filter element is disabled and the acceptance filtering continues (same behavior as
with SFEC[2:0] = 000).
In case a reserved value is configured, the filter element is considered disabled.
36.3.12
FDCAN extended message ID filter element
Up to eight filter elements can be configured for 29-bit extended IDs. When accessing an
extended message ID filter element, its address is the filter list extended start address
FLESA plus twice the index of the filter element (0 … 7).

Table 222. Extended message ID filter element
| F0 Bits 31:29 EFEC[2:0] | Extended filter element configuration All enabled filter elements are used for acceptance filtering of extended frames. Acceptance filtering stops at the first matching enabled filter element or when the end of the filter list is reached. If EFEC[2:0] = 100, 101 or 110 a match sets interrupt flag IR[HPM] and, if enabled, an interrupt is generated. In this case register HPMS is updated with the status of the priority match. – 000: Disable filter element – 001: Store in Rx FIFO 0 if filter matches – 010: Store in Rx FIFO 1 if filter matches – 011: Reject ID if filter matches – 100: Set priority if filter matches – 101: Set priority and store in FIFO 0 if filter matches – 110: Set priority and store in FIFO 1 if filter matches – 111: Not used |
| F0 Bits 28:0 EFID1[28:0] | Extended filter ID 1 First ID of extended ID filter element. When filtering for Rx FIFO, this field defines the ID of an extended message to be stored. The received identifiers must match exactly, only XIDAM masking mechanism. |
| F1 Bits 31:30 EFT[1:0] | Extended filter type – 00: Range filter from EF1ID to EF2ID (EF2ID ≥EF1ID) – 01: Dual ID filter for EF1ID or EF2ID – 10: Classic filter: EF1ID = filter, EF2ID = mask – 11: Range filter from EF1ID to EF2ID (EF2ID ≥EF1ID), XIDAM mask not applied |
| F1 Bit 29 | Not used |
| F1 Bits 28:0 EFID2[28:0] | Extended filter ID 2 Second ID of extended ID filter element. |

Table 223. Extended message ID filter element field description
