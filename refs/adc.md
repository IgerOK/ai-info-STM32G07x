# ADC — Analog-to-digital converter (STM32G0x1, RM0444), ч.1/2, функционал
> Источник: ST RM0444 Rev 6, ch.15 ADC, 15.1-15.11, pp.341-378. Ч.2 (регистры) — refs/adc-2.md. Для STM32G070 — refs/adc-g070.md
> Ссылка: sources/rm0444-stm32g0x1-advanced-armbased-32bit-mcus-stmicroelectronics.pdf

15
15.1
Introduction
The 12-bit ADC is a successive approximation analog-to-digital converter. It has up to 19
multiplexed channels allowing it to measure signals from 16 external and 3 internal sources.
A/D conversion of the various channels can be performed in single, continuous, scan or
discontinuous mode. The result of the ADC is stored in a left-aligned or right-aligned 16-bit
data register.
The analog watchdog feature allows the application to detect if the input voltage goes
outside the user-defined higher or lower thresholds.
An efficient low-power mode is implemented to allow very low consumption at low
frequency.
A built-in hardware oversampler allows analog performances to be improved while off-
loading the related computational burden from the CPU.

15.2
ADC main features
High performance
12-bit, 10-bit, 8-bit or 6-bit configurable resolution
ADC conversion time: 0.4 µs for 12-bit resolution (2.5Msps), faster conversion
times can be obtained by lowering resolution.
Self-calibration
Programmable sampling time
Data alignment with built-in data coherency
DMA support
Low-power
The application can reduce PCLK frequency for low-power operation while still
keeping optimum ADC performance. For example, 0.4 µs conversion time is kept,
whatever the PCLK frequency
Wait mode: prevents ADC overrun in applications with low PCLK frequency
Auto off mode: ADC is automatically powered off except during the active
conversion phase. This dramatically reduces the power consumption of the ADC.
Analog input channels
16 external analog inputs
1 channel for internal temperature sensor (VSENSE)
1 channel for internal reference voltage (VREFINT)
1 channel for monitoring external VBAT power supply pin
Start-of-conversion can be initiated:
By software
By hardware triggers with configurable polarity (timer events or GPIO input
events)
Conversion modes
Can convert a single channel or can scan a sequence of channels.
Single mode converts selected inputs once per trigger
Continuous mode converts selected inputs continuously
Discontinuous mode
Interrupt generation at the end of sampling, end of conversion, end of sequence
conversion, and in case of analog watchdog or overrun events
Analog watchdog
Oversampler
16-bit data register
Oversampling ratio adjustable from 2 to 256x
Programmable data shift up to 8-bits
ADC input range: VSSA ≤ VIN ≤ VREF+

| Name | Signal type | Remarks |
| VDDA | Input, analog power supply | Analog power supply and positive reference voltage for the ADC |
| VSSA | Input, analog supply ground | Ground for analog power supply |
| VREF+ | Input, analog reference positive | The higher/positive reference voltage for the ADC. |
| ADC_INx | Analog input signals | 16 external analog input channels |
15.3
ADC functional description
Figure 31 shows the ADC block diagram and Table 71 gives the ADC pin description.
Figure 31. ADC block diagram
VREF+
VDD/VDDA
AREADY
ADC interrupt IRQ
EOSMP
EOSEQ
SCANDIR
CPU
up/down
AUTOFF
Auto-off mode
Master
ADEN/ADDIS
OVR
AWD
DATA[15:0]
AHB
CH_SEL[18:0]
AHB
slave
LFTRIG
Master
Supply &
reference
CONT
single/cont.
to
APB
APB
interface
ADCAL self
DMA
calibration
VBAT
VREFINT
Input
selection
DMA request
VSENSE
SAR ADC
VIN
& scan
control
VIN[x]
SMP[2:0]
sampling
CONVERTED
ADC_IN
[18:15, 11:0]
DMAEN
DMACFG
Oversa
time
start
DATA
mpler
Start & stop
control
AUTDLY
Auto-delayed
ADC_AWDx_OUT
To analog watchdog
ADSTART
SW trigger
conversion
AWDxEN
AWDxSGL
AWDCHx[4:0]
OVRMODE
(overrun mode)
ALIGN (left/right)
RES[1:0]
(12, 10, 8 bits)
stop conversion
TOVS
LTx[11:0]
HTx[11:0]
OVSS[3:0]
TIM1_TRGO2
OVSR[3:0]
TIM1_CC4
OVSE
TIM2_TRGO
HW
trigger
EXTEND[1:0]
Trigger enable
and edge
TIM3_TRGO
TIM15_TRGO
DISCEN
Discontinuous
mode
selection
TIM6_TRGO
EXTSEL[1:0]
Trigger selection
MSv47996V4
15.3.1
ADC pins and internal signals

Table 71. ADC input/output pins
| Internal signal name | Signal type | Description |
| V [x] IN | Analog input channels | Connected either to internal channels or to ADC_INi external channels |
| TRGx | Input | ADC conversion triggers |
| V SENSE | Input | Internal temperature sensor output voltage |
| V REFINT | Input | Internal voltage reference output voltage |
| V BAT/3 | Input | VBAT pin input voltage divided by 3 |
| ADC_AWDx_OUT | Output | Internal analog watchdog output signal connected to on- chip timers (x = Analog watchdog number = 1,2,3) |
| Name | Source | EXTSEL[2:0] |
| TRG0 | TIM1_TRGO2 | 000 |
| TRG1 | TIM1_CC4 | 001 |
| TRG2 | TIM2_TRGO | 010 |
| TRG3 | TIM3_TRGO | 011 |
| TRG4 | TIM15_TRGO | 100 |
| TRG5 | TIM6_TRGO | 101 |
| TRG6 | TIM4_TRGO | 110 |
| TRG7 | EXTI11 | 111 |

Table 72. ADC internal input/output signals

Table 73. External triggers
15.3.2
ADC voltage regulator (ADVREGEN)
The ADC has a specific internal voltage regulator which must be enabled and stable before
using the ADC.
The ADC internal voltage regulator can be enabled by setting ADVREGEN bit to 1 in the
ADC_CR register. The software must wait for the ADC voltage regulator startup time
(tADCVREG_STUP) before launching a calibration or enabling the ADC. This delay must be
managed by software (for details on tADCVREG_STUP, refer to the device datasheet).
After ADC operations are complete, the ADC is disabled (ADEN = 0). To keep power
consumption low, it is important to disable the ADC voltage regulator before entering low-
power mode (LPRun, LPSleep or Stop mode). Refer to Section : ADC voltage regulator
disable sequence).
When the internal voltage regulator is disabled, the internal analog calibration is kept.
Analog reference from the power control unit
The internal ADC voltage regulator internally uses an analog reference delivered by the
power control unit through a buffer. This buffer is always enabled when the main voltage
regulator of the power control unit operates in normal Run mode (refer to Reset and clock
control and power control sections).
If the main voltage regulator enters low-power mode (such as Low-power run mode), this
buffer is disabled and the ADC cannot be used.
ADC Voltage regulator enable sequence
To enable the ADC voltage regulator, set ADVREGEN bit to 1 in ADC_CR register.
ADC voltage regulator disable sequence
To disable the ADC voltage regulator, follow the sequence below:
Make sure that the ADC is disabled (ADEN = 0).
Clear ADVREGEN bit in ADC_CR register.
15.3.3
Calibration (ADCAL)
The ADC has a calibration feature. During the procedure, the ADC calculates a calibration
factor which is internally applied to the ADC until the next ADC power-off. The application
must not use the ADC during calibration and must wait until it is complete.
Calibration should be performed before starting A/D conversion. It removes the offset error
which may vary from chip to chip due to process variation.
The calibration is initiated by software by setting bit ADCAL to 1. It can be initiated only
when all the following conditions are met:
the ADC voltage regulator is enabled (ADVREGEN = 1),
the ADC is disabled (ADEN = 0), and
the Auto-off mode is disabled (AUTOFF = 0).
ADCAL bit stays at 1 during all the calibration sequence. It is then cleared by hardware as
soon the calibration completes. After this, the calibration factor can be read from the
ADC_DR register (from bits 6 to 0).
The internal analog calibration is kept if the ADC is disabled (ADEN = 0). When the ADC
operating conditions change (VREF+ changes are the main contributor to ADC offset
variations and temperature change to a lesser extend), it is recommended to re-run a
calibration cycle.
The calibration factor is lost in the following cases:
The power supply is removed from the ADC (for example when the product enters
Standby or VBAT mode)
The ADC peripheral is reset.
The calibration factor is lost each time power is removed from the ADC (for example when
the product enters Standby or VBAT mode). Still, it is possible to save and restore the
calibration factor by software to save time when re-starting the ADC (as long as temperature
and voltage are stable during the ADC power-down).
The calibration factor can be written if the ADC is enabled but not converting (ADEN = 1 and
ADSTART = 0). Then, at the next start of conversion, the calibration factor is automatically
injected into the analog ADC. This loading is transparent and does not add any cycle
latency to the start of the conversion.

Software calibration procedure
Ensure that ADEN = 0, AUTOFF = 0, ADVREGEN = 1, and DMAEN = 0.
Set ADCAL = 1.
Wait until ADCAL = 0 (or until EOCAL = 1). This can be handled by interrupt if the
interrupt is enabled by setting the EOCALIE bit in the ADC_IER register.
4.
The calibration factor minus one can then be read from bits 6:0 of the ADC_DR or
ADC_CALFACT registers. The resulting calibration factor must be incremented by one
and written back to the ADC_CALFACT register.
5.
To reduce the noise effect of the calibration factor extraction, the software can make
the average of eight calibration factor values. This step is optional but recommended
for better accuracy.
The averaging procedure is as follows
a)
Obtain eight incremented calibration factor values (perform eight times step 2 to
step 4).
b)
Calculate the average of these eight values and round it up to the nearest integer.
c)
Write the result to the ADC_CALFACT register.
If the resulting calibration factor is higher than 0x7F, write 0x7F to the ADC_CALFACT
register to avoid overflow.
Figure 32. ADC calibration
MSv33703V2
tCAB
ADCAL
ADC State
ADC_DR[6:0]
CALIBRATE
by HW
CALIBRATION
FACTOR
ADC_CALFACT[6:0]

Calibration factor forcing software procedure
Ensure that ADEN = 1 and ADSTART = 0 (ADC started with no conversion ongoing)
Write ADC_CALFACT with the saved calibration factor
The calibration factor is used as soon as a new conversion is launched.
Figure 33. Calibration factor forcing
15.3.4
ADC on-off control (ADEN, ADDIS, ADRDY)
At power-up, the ADC is disabled and put in power-down mode (ADEN = 0).
As shown in Figure 34, the ADC needs a stabilization time of tSTAB before it starts
converting accurately.
Two control bits are used to enable or disable the ADC:
Set ADEN = 1 to enable the ADC. The ADRDY flag is set as soon as the ADC is ready
for operation.
Set ADDIS = 1 to disable the ADC and put the ADC in power down mode. The ADEN
and ADDIS bits are then automatically cleared by hardware as soon as the ADC is fully
disabled.
Conversion can then start either by setting ADSTART to 1 (refer to Section 15.4: Conversion
on external trigger and trigger polarity (EXTSEL, EXTEN)) or when an external trigger event
occurs if triggers are enabled.
Follow this procedure to enable the ADC:
Clear the ADRDY bit in ADC_ISR register by programming this bit to 1.
Set ADEN = 1 in the ADC_CR register.
Wait until ADRDY = 1 in the ADC_ISR register (ADRDY is set after the ADC startup
time). This can be handled by interrupt if the interrupt is enabled by setting the
ADRDYIE bit in the ADC_IER register.
MSv31925V2
F2
F1
F2
Ready (not converting)
Converting channel
Ready
Converting channel
(Single ended)
(Single ended)
Updating
caibration
Internal calibration
factor[6:0]
Start conversion
(hardware or software)
WRITE ADC_CALFACT
CALFACT[6:0]

Follow this procedure to disable the ADC:
Check that ADSTART = 0 in the ADC_CR register to ensure that no conversion is
ongoing. If required, stop any ongoing conversion by writing 1 to the ADSTP bit in the
ADC_CR register and waiting until this bit is read at 0.
Set ADDIS = 1 in the ADC_CR register.
If required by the application, wait until ADEN = 0 in the ADC_CR register, indicating
that the ADC is fully disabled (ADDIS is automatically reset once ADEN = 0).
4.
Clear the ADRDY bit in ADC_ISR register by programming this bit to 1 (optional).
Figure 34. Enabling/disabling the ADC
In Auto-off mode (AUTOFF = 1) the power-on/off phases are performed automatically, by
hardware and the ADRDY flag is not set.
When the bus clock is much faster than the analog ADC clock (fADC), a minimum delay of
ten fADC clock cycles must be respected between ADEN and ADDIS bit settings.
MSv62472V1
tSTAB
ADEN
ADRDY
ADDIS
state
Converting CH
REQ
-OF

15.3.5
ADC clock (CKMODE, PRESC[3:0])
The ADC has a dual clock-domain architecture, so that the ADC can be fed with a clock
(ADC asynchronous clock) independent from the APB clock (PCLK).
Figure 35. ADC clock scheme
Refer to Section Reset and clock control (RCC) for how the PCLK clock and ADC asynchronous clock are
enabled.
The input clock of the analog ADC can be selected between two different clock sources (see
Figure 35: ADC clock scheme to see how the PCLK clock and the ADC asynchronous clock
are enabled):
a)
The ADC clock can be a specific clock source, named “ADC asynchronous clock“
which is independent and asynchronous with the APB clock.
Refer to RCC Section for more information on generating this clock source.
To select this scheme, bits CKMODE[1:0] of the ADC_CFGR2 register must be
reset.
b)
The ADC clock can be derived from the APB clock of the ADC bus interface,
divided by a programmable factor (1, 2 or 4) according to bits CKMODE[1:0].
To select this scheme, bits CKMODE[1:0] of the ADC_CFGR2 register must be
different from “00”.
In option a), the generated ADC clock can eventually be divided by a prescaler (1, 2, 4, 6, 8,
10, 12, 16, 32, 64, 128, 256) when programming the bits PRESC[3:0] in the ADC_CCR
register).
Option a) has the advantage of reaching the maximum ADC clock frequency whatever the
APB clock scheme selected.
Option b) has the advantage of bypassing the clock domain resynchronizations. This can be
useful when the ADC is triggered by a timer and if the application requires that the ADC is
precisely triggered without any uncertainty (otherwise, an uncertainty of the trigger instant is
added by the resynchronizations between the two clock domains).
MSv31926V5
ADITF
Analog
RCC
 (Reset & Clock Controller)
PCLK
asynchronous
clock
APB interface
Analog ADC
clock (fADC)
/1 or /2 or /4
Others
00
Bits CKMODE[1:0]
of ADC_CFGR2
Bits CKMODE[1:0]
of ADC_CFGR2
/1,2,4,6,8,10,12
16,32,64,128,256
Bits PRESC[3:0]
of ADC_CCR

| ADC clock source | CKMODE[1:0] | Latency between the trigger event and the start of conversion |
| HSI16, SYSCLK, or PLLPCLK(3) | 00 | Latency is not deterministic (jitter) |
| PCLK divided by 2 | 01 | Latency is deterministic (no jitter) and equal to 3.25 f cycles ADC |
| PCLK divided by 4 | 10 | Latency is deterministic (no jitter) and equal to 3.125 f cycles ADC |
| PCLK divided by 1 | 11 | Latency is deterministic (no jitter) and equal to 3.5 f cycles ADC |
Table 74. Latency between trigger and start of conversion(1)(2)
Refer to the device datasheet for the maximum fADC frequency.
If the trigger is generated by TIM1 or TIM15 clocked at twice the CPU clock frequency, then the latency is
not deterministic and can be increased by one TIM1 or TIM15 clock cycle.
Selected with ADCSEL bitfield of the RCC_CCIPR register.
Caution:
For correct operation of the ADC analog block, the analog ADC clock (fADC) must have a
duty cycle ranging from 45% to 55%. This is granted when the incoming clock (PCLK or
ADC asynchronous clock) is divided by a factor of two or higher, using one of the scaler
blocks inside the ADC. If it is not the case, some additional rules must be followed:
When CKMODE[1:0] = 11 (PCLK divided by one), the AHB and APB prescalers in the
RCC must be configured in bypass mode.
When the analog ADC clock is derived from the HSE or LSE bypass clock, this bypass
clock must have a 45-to-55% duty cycle unless this clock is routed to the ADC through
the PLL.
15.3.6
ADC connectivity
ADC inputs are connected to the external channels as well as internal sources as described
in Figure 36.
Figure 36. ADC connectivity
MSv45361V3
SAR
ADC1
ADC_IN1
ADC_IN2
ADC_IN3
ADC_IN4
ADC_IN5
ADC_IN6
VIN[1]
VIN[2]
STM32G0xx
VIN[0]
VIN[3]
VIN[4]
VIN[5]
VIN[6]
VIN[8]
VIN[9]
VIN[7]
VIN[10]
VIN[11]
VIN[12]
VIN[13]
VIN[14]
VIN[15]
VIN[16]
VIN[17]
VIN[18]
VREF+
ADC_IN7
ADC_IN8
ADC_IN9
ADC_IN16
VIN
VREF-
Channel selection
ADC_IN0
ADC_IN17
ADC_IN10
ADC_IN11
ADC_IN15
ADC_IN18
VSENSE
VREFINT
VBAT/3

15.3.7
Configuring the ADC
The software must write the ADCAL and ADEN bits in the ADC_CR register and configure
the ADC_CFGR1 and ADC_CFGR2 registers only when the ADC is disabled (ADEN must
be cleared).
The software must only write to the ADSTART and ADDIS bits in the ADC_CR register only
if the ADC is enabled and there is no pending request to disable the ADC (ADEN = 1 and
ADDIS = 0).
For all the other control bits in the ADC_IER, ADC_SMPR, ADC_CHSELR and ADC_CCR
registers, refer to the description of the corresponding control bit in Section 15.12: ADC
registers.
ADC_AWDTRx registers can be modified when conversion is ongoing.
The software must only write to the ADSTP bit in the ADC_CR register if the ADC is enabled
(and possibly converting) and there is no pending request to disable the ADC (ADSTART =
1 and ADDIS = 0).
There is no hardware protection preventing software from making write operations forbidden
by the above rules. If such a forbidden write access occurs, the ADC may enter an
undefined state. To recover correct operation in this case, the ADC must be disabled (clear
ADEN = 0 and all the bits in the ADC_CR register).
15.3.8
Channel selection (CHSEL, SCANDIR, CHSELRMOD)
There are up to 19 multiplexed channels:
16 analog inputs from GPIO pins (ADC_INx)
3 internal analog inputs (temperature sensor, internal reference voltage, VBAT channel)
It is possible to convert a single channel or a sequence of channels.
The sequence of the channels to be converted can be programmed in the ADC_CHSELR
channel selection register: each analog input channel has a dedicated selection bit
(CHSELx).
The ADC scan sequencer can be used in two different modes:
Sequencer not fully configurable:
The order in which the channels are scanned is defined by the channel number
(CHSELRMOD bit must be cleared in ADC_CFGR1 register):
Sequence length configured through CHSELx bits in ADC_CHSELR register
Sequence direction: the channels are scanned in a forward direction (from the
lowest to the highest channel number) or backward direction (from the highest to
the lowest channel number) depending on the value of SCANDIR bit
(SCANDIR = 0: forward scan, SCANDIR = 1: backward scan)

Any channel can belong to in these sequences
Sequencer fully configurable
The CHSELRMOD bit is set in ADC_CFGR1 register.
Sequencer length is up to 8 channels
The order in which the channels are scanned is independent from the channel
number. Any order can be configured through SQ1[3:0] to SQ8[3:0] bits in
ADC_CHSELR register.
Only channel 0 to channel 14 can be selected in this sequence
If the sequencer detects SQx[3:0] = 0b1111, the following SQx[3:0] registers are
ignored.
If no 0b1111 is programmed in SQx[3:0], the sequencer scans full eight channels.
After programming ADC CHSELR, SCANDIR and CHSELRMOD bits, it is mandatory to wait
for CCRDY flag before starting conversions. It indicates that the new channel setting has
been applied. If a new configuration is required, the CCRDY flag must be cleared prior to
starting the conversion.
The software is allowed to program the CHSEL, SCANDIR, CHSELRMOD bits only when
ADSTART bit is cleared (which ensures that no conversion is ongoing).
Temperature sensor, VREFINT and VBAT internal channels
The temperature sensor is connected to channel ADC VIN[12].
The internal voltage reference VREFINT is connected to channel ADC VIN[13].
VBAT channel is connected to ADC VIN[14] channel.
When VREF+ is lower than VDDA, this channel is not converted.
15.3.9
Programmable sampling time (SMPx[2:0])
Before starting a conversion, the ADC needs to establish a direct connection between the
voltage source to be measured and the embedded sampling capacitor of the ADC. This
sampling time must be enough for the input voltage source to charge the sample and hold
capacitor to the input voltage level.
Having a programmable sampling time allows the conversion speed to be trimmed
according to the input resistance of the input voltage source.
The ADC samples the input voltage for a number of ADC clock cycles that can be modified
using the SMP1[2:0] and SMP2[2:0] bits in the ADC_SMPR register.
Each channel can choose one out of two sampling times configured in SMP1[2:0] and
SMP2[2:0] bitfields, through SMPSELx bits in ADC_SMPR register.
The total conversion time is calculated as follows:
tCONV = Sampling time + 12.5 x ADC clock cycles
Example:
With fADC = 16 MHz and a sampling time of 1.5 ADC clock cycles:
tCONV = 1.5 + 12.5 = 14 ADC clock cycles = 0.875 µs
The ADC indicates the end of the sampling phase by setting the EOSMP flag.

15.3.10
Single conversion mode (CONT = 0)
In Single conversion mode, the ADC performs a single sequence of conversions, converting
all the channels once. This mode is selected when CONT = 0 in the ADC_CFGR1 register.
Conversion is started by either:
Setting the ADSTART bit in the ADC_CR register
Hardware trigger event
Inside the sequence, after each conversion is complete:
The converted data are stored in the 16-bit ADC_DR register
The EOC (end of conversion) flag is set
An interrupt is generated if the EOCIE bit is set
After the sequence of conversions is complete:
The EOS (end of sequence) flag is set
An interrupt is generated if the EOSIE bit is set
Then the ADC stops until a new external trigger event occurs or the ADSTART bit is set
again.
To convert a single channel, program a sequence with a length of 1.
15.3.11
Continuous conversion mode (CONT = 1)
In continuous conversion mode, when a software or hardware trigger event occurs, the ADC
performs a sequence of conversions, converting all the channels once and then
automatically re-starts and continuously performs the same sequence of conversions. This
mode is selected when CONT = 1 in the ADC_CFGR1 register. Conversion is started by
either:
Setting the ADSTART bit in the ADC_CR register
Hardware trigger event
Inside the sequence, after each conversion is complete:
The converted data are stored in the 16-bit ADC_DR register
The EOC (end of conversion) flag is set
An interrupt is generated if the EOCIE bit is set
After the sequence of conversions is complete:
The EOS (end of sequence) flag is set
An interrupt is generated if the EOSIE bit is set
Then, a new sequence restarts immediately and the ADC continuously repeats the
conversion sequence.
To convert a single channel, program a sequence with a length of 1.
It is not possible to have both discontinuous mode and continuous mode enabled: it is
forbidden to set both bits DISCEN = 1 and CONT = 1.

15.3.12
Starting conversions (ADSTART)
Software starts ADC conversions by setting ADSTART = 1.
When ADSTART is set, the conversion:
Starts immediately if EXTEN  =  00 (software trigger)
At the next active edge of the selected hardware trigger if EXTEN ≠ 00
The ADSTART bit is also used to indicate whether an ADC operation is currently ongoing. It
is possible to re-configure the ADC while ADSTART = 0, indicating that the ADC is idle.
The ADSTART bit is cleared by hardware:
In single mode with software trigger (CONT = 0, EXTEN = 00)
At any end of conversion sequence (EOS = 1)
In discontinuous mode with software trigger (CONT = 0, DISCEN = 1, EXTEN = 00)
At end of conversion (EOC = 1)
In all cases (CONT = x, EXTEN = XX)
After execution of the ADSTP procedure invoked by software (see
Section 15.3.14: Stopping an ongoing conversion (ADSTP) on page 357)
In continuous mode (CONT = 1), the ADSTART bit is not cleared by hardware when the
EOS flag is set because the sequence is automatically relaunched.
When hardware trigger is selected in single mode (CONT = 0 and EXTEN =  01), ADSTART
is not cleared by hardware when the EOS flag is set (except if DMAEN = 1 and
DMACFG = 0 in which case ADSTART is cleared at end of the DMA transfer). This avoids
the need for software having to set the ADSTART bit again and ensures the next trigger
event is not missed.
After changing channel selection configuration (by programming ADC_CHSELR register or
changing CHSELRMOD or SCANDIR), it is mandatory to wait until CCRDY flag is asserted
before asserting ADSTART, otherwise the value written to ADSTART is ignored.

15.3.13
Timings
The elapsed time between the start of a conversion and the end of conversion is the sum of
the configured sampling time plus the successive approximation time depending on data
resolution:
Figure 37. Analog-to-digital conversion time
tSMPL depends on SMP[2:0].
tSAR depends on RES[2:0].
The synchronization between the analog clock and the digital clock domains is not described in the above
figure.
Figure 38. ADC conversion timings
EXTEN  = 00 or EXTEN ≠ 00.
Trigger latency (refer to datasheet for more details).
ADC_DR register write latency (refer to datasheet for more details).
tCONV = tSMPL + tSAR = [1.5 |min + 12.5 |12bit] x 1/fADC
tCONV = tSMPL + tSAR = 42.9 ns |min + 357.1 ns |12bit = 0.400 µs |min (for fADC = 35 MHz)
MSv30532V5
Sampling Ch(N+1)
Sample AIN(N+1)
Data N-1
Data N
ADSTART
Analog channel
Internal S/H
EOSMP
Set by
SW
Sampling Ch(N)
Converting Ch(N)
Ch(N+1)
Hold AIN(N)
Sample AIN(N)
Indicative timings
tSMPL
(1)
tSAR
(2)
Set by
HW
Set by
HW
Cleared by
HW/SW
MSv33174V2
Ready
S0
Conversion 0
tLATR
 (2)
S1
Conversion 1
S2
Conversion 2
S3
Conversion 3
WLATENCY
 (3)
WLATENCY
 (3)
WLATENCY
 (3)
Data 1
Data 0
Data 2

| Source | EXTEN[1:0] |
|---|---|
| Trigger detection disabled | 00 |
| Detection on rising edge | 01 |
| Detection on falling edge | 10 |
| Detection on both rising and falling edges | 11 |
15.3.14
Stopping an ongoing conversion (ADSTP)
The software can decide to stop any ongoing conversions by setting ADSTP = 1 in the
ADC_CR register.
This resets the ADC operation and the ADC is idle, ready for a new operation.
When the ADSTP bit is set by software, any ongoing conversion is aborted and the result is
discarded (ADC_DR register is not updated with the current conversion).
The scan sequence is also aborted and reset (meaning that restarting the ADC would re-
start a new sequence).
Once this procedure is complete, the ADSTP and ADSTART bits are both cleared by
hardware and the software must wait until ADSTART=0 before starting new conversions.
Figure 39. Stopping an ongoing conversion
SAMPLING CH(N)
CONVERTING CH(N)
set by
cleared by HW
ADSTART
SW
ADSTOP
cleared by HW
set by SW
DATA N-1
MSv30337V2
15.4
Conversion on external trigger and trigger polarity (EXTSEL,
EXTEN)
A conversion or a sequence of conversion can be triggered either by software or by an
external event (for example timer capture). If the EXTEN[1:0] control bits are not equal to
“0b00”, then external events are able to trigger a conversion with the selected polarity. The
trigger selection is effective once software has set bit ADSTART = 1.
Any hardware triggers which occur while a conversion is ongoing are ignored.
If bit ADSTART = 0, any hardware triggers which occur are ignored.
Table 75 provides the correspondence between the EXTEN[1:0] values and the trigger
polarity.

Table 75. Configuring the trigger polarity
The polarity of the external trigger can be changed only when the ADC is not converting
(ADSTART =  0).
The EXTSEL[2:0] control bits are used to select which of 8 possible events can trigger
conversions.
Refer to Table 73: External triggers in Section 15.3.1: ADC pins and internal signals for the
list of all the external triggers that can be used for regular conversion.
The software source trigger events can be generated by setting the ADSTART bit in the
ADC_CR register.
The trigger selection can be changed only when the ADC is not converting (ADSTART =  0).
15.4.1
Discontinuous mode (DISCEN)
This mode is enabled by setting the DISCEN bit in the ADC_CFGR1 register.
In this mode (DISCEN = 1), a hardware or software trigger event is required to start each
conversion defined in the sequence. On the contrary, if DISCEN = 0, a single hardware or
software trigger event successively starts all the conversions defined in the sequence.
Example:
DISCEN = 1, channels to be converted = 0, 3, 7, 10
1st trigger: channel 0 is converted and an EOC event is generated
2nd trigger: channel 3 is converted and an EOC event is generated
3rd trigger: channel 7 is converted and an EOC event is generated
4th trigger: channel 10 is converted and both EOC and EOS events are
generated.
5th trigger: channel 0 is converted an EOC event is generated
6th trigger: channel 3 is converted and an EOC event is generated
...
DISCEN = 0, channels to be converted = 0, 3, 7, 10
1st trigger: the complete sequence is converted: channel 0, then 3, 7 and 10. Each
conversion generates an EOC event and the last one also generates an EOS
event.
Any subsequent trigger events restarts the complete sequence.
It is not possible to have both discontinuous mode and continuous mode enabled: it is
forbidden to set both bits DISCEN = 1 and CONT = 1.
15.4.2
Programmable resolution (RES) - Fast conversion mode
It is possible to obtain faster conversion times (tSAR) by reducing the ADC resolution.
The resolution can be configured to be either 12, 10, 8, or 6 bits by programming the
RES[1:0] bits in the ADC_CFGR1 register. Lower resolution allows faster conversion times
for applications where high data precision is not required.
The RES[1:0] bit must only be changed when the ADEN bit is reset.
The result of the conversion is always 12 bits wide and any unused LSB bits are read as
zeros.

| RES[1:0] (bits) | t SAR (f cycles) ADC | t at SAR f = 35 MHz ADC (ns) | t SMPL(min) (f cycles) ADC | t with min. t CONV SMPL (f cycles) ADC | t at CONV(min) f = 35 MHz ADC (ns) |
|---|---|---|---|---|---|
| 12 | 12.5 | 357 | 1.5 | 14 | 400 |
| 10 | 10.5 | 300 | 1.5 | 12 | 343 |
| 8 | 8.5 | 243 | 1.5 | 10 | 286 |
| 6 | 6.5 | 186 | 1.5 | 8 | 229 |
Lower resolution reduces the conversion time needed for the successive approximation
steps as shown in Table 76.

Table 76. tSAR timings depending on resolution
15.4.3
End of conversion, end of sampling phase (EOC, EOSMP flags)
The ADC indicates each end of conversion (EOC) event.
The ADC sets the EOC flag in the ADC_ISR register as soon as a new conversion data
result is available in the ADC_DR register. An interrupt can be generated if the EOCIE bit is
set in the ADC_IER register. The EOC flag is cleared by software either by writing 1 to it, or
by reading the ADC_DR register.
The ADC also indicates the end of sampling phase by setting the EOSMP flag in the
ADC_ISR register. The EOSMP flag is cleared by software by writing1 to it. An interrupt can
be generated if the EOSMPIE bit is set in the ADC_IER register.
The aim of this interrupt is to allow the processing to be synchronized with the conversions.
Typically, an analog multiplexer can be accessed in hidden time during the conversion
phase, so that the multiplexer is positioned when the next sampling starts.
As there is only a very short time left between the end of the sampling and the end of the
conversion, it is recommenced to use polling or a WFE instruction rather than an interrupt
and a WFI instruction.
15.4.4
End of conversion sequence (EOS flag)
The ADC notifies the application of each end of sequence (EOS) event.
The ADC sets the EOS flag in the ADC_ISR register as soon as the last data result of a
conversion sequence is available in the ADC_DR register. An interrupt can be generated if
the EOSIE bit is set in the ADC_IER register. The EOS flag is cleared by software by writing
1 to it.
15.4.5
Example timing diagrams (single/continuous modes
hardware/software triggers)
Figure 40. Single conversions of a sequence, software trigger
EXTEN = 00, CONT = 0
CHSEL = 0x20601, WAIT = 0, AUTOFF = 0
Figure 41. Continuous conversion of a sequence, software trigger
EXTEN = 00, CONT = 1,
CHSEL = 0x20601, WAIT = 0, AUTOFF = 0
MSv30338V3
SCANDIR
CH9
CH17
CH9
D10
D17
D10
D9
D9
D17
CH17
MSv30339V2
CH9
CH17
STP
D10
CH9
D9
D17
SCANDIR
CH17
D9
D17

Figure 42. Single conversions of a sequence, hardware trigger
EXTSEL = TRGx (over-frequency), EXTEN = 01 (rising edge), CONT = 0
CHSEL = 0xF, SCANDIR = 0, WAIT = 0, AUTOFF = 0
Figure 43. Continuous conversions of a sequence, hardware trigger
EXTSEL = TRGx, EXTEN = 10 (falling edge), CONT = 1
CHSEL = 0xF, SCANDIR = 0, WAIT = 0, AUTOFF = 0
MSv30340V2
TRGx(1)
ignored
MSv30341V2
STOP
ignored
TRGx(1)

15.4.6
Low frequency trigger mode
Once the ADC is enabled or the last ADC conversion is complete, the ADC is ready to start
a new conversion. The ADC needs to be started at a predefined time (tidle) otherwise ADC
converted data might be corrupted due to the transistor leakage (refer to the device
datasheet for the maximum value of tidle).
If the application has to support a time longer than the maximum tidle value (between one
trigger to another for single conversion mode or between the ADC enable and the first ADC
conversion), then the ADC internal state needs to be rearmed. This mechanism can be
enabled by setting LFTRIG bit to 1 in ADC_CFGR2 register. By setting this bit, any trigger
(software or hardware) sends a rearm command to ADC. The conversion starts after a one
ADC clock cycle delay compared to LFTRIG cleared.
It is not necessary to use this mode when AUTOFF bit is set. For Wait mode, only the first
trigger generates an internal rearm command.
15.5
Data management
15.5.1
Data register and data alignment (ADC_DR, ALIGN)
At the end of each conversion (when an EOC event occurs), the result of the converted data
is stored in the ADC_DR data register which is 16-bit wide.
The format of the ADC_DR depends on the configured data alignment and resolution.
The ALIGN bit in the ADC_CFGR1 register selects the alignment of the data stored after
conversion. Data can be right-aligned (ALIGN = 0) or left-aligned (ALIGN = 1) as shown in
Figure 44.
Figure 44. Data alignment and resolution (oversampling disabled: OVSE = 0)
15.5.2
ADC overrun (OVR, OVRMOD)
The overrun flag (OVR) indicates a data overrun event, when the converted data was not
read in time by the CPU or the DMA, before the data from a new conversion is available.
The OVR flag is set in the ADC_ISR register if the EOC flag is still at ‘1’ at the time when a
new conversion completes. An interrupt can be generated if the OVRIE bit is set in the
ADC_IER register.
DR[11:0]
DR[9:0]
DR[7:0]
DR[11:0]
DR[9:0]
DR[7:0]
DR[5:0]
DR[5:0]
ALIGN RES
0x1
0x2
0x3
0x1
0x2
0x3
15
14
13
12
11
10
9
8
7
6
5
4
MS30342V1

When an overrun condition occurs, the ADC keeps operating and can continue to convert
unless the software decides to stop and reset the sequence by setting the ADSTP bit in the
ADC_CR register.
The OVR flag is cleared by software by writing 1 to it.
It is possible to configure if the data is preserved or overwritten when an overrun event
occurs by programming the OVRMOD bit in the ADC_CFGR1 register:
OVRMOD = 0
An overrun event preserves the data register from being overwritten: the old data
is maintained and the new conversion is discarded. If OVR remains at 1, further
conversions can be performed but the resulting data is discarded.
OVRMOD = 1
The data register is overwritten with the last conversion result and the previous
unread data is lost. If OVR remains at 1, further conversions can be performed
and the ADC_DR register always contains the data from the latest conversion.
Figure 45. Example of overrun (OVR)
MSv30343V3
STOP
OVR
ADC_DR read
access
OVERRUN
(OVRMOD=0)
TRGx(1)
(OVRMOD=1)

15.5.3
Managing a sequence of data converted without using the DMA
If the conversions are slow enough, the conversion sequence can be handled by software.
In this case the software must use the EOC flag and its associated interrupt to handle each
data result. Each time a conversion is complete, the EOC bit is set in the ADC_ISR register
and the ADC_DR register can be read. The OVRMOD bit in the ADC_CFGR1 register
should be configured to 0 to manage overrun events as an error.
15.5.4
Managing converted data without using the DMA without overrun
It may be useful to let the ADC convert one or more channels without reading the data after
each conversion. In this case, the OVRMOD bit must be configured at 1 and the OVR flag
should be ignored by the software. When OVRMOD = 1, an overrun event does not prevent
the ADC from continuing to convert and the ADC_DR register always contains the latest
conversion data.
15.5.5
Managing converted data using the DMA
Since all converted channel values are stored in a single data register, it is efficient to use
DMA when converting more than one channel. This avoids losing the conversion data
results stored in the ADC_DR register.
When DMA mode is enabled (DMAEN bit set in the ADC_CFGR1 register), a DMA request
is generated after the conversion of each channel. This allows the transfer of the converted
data from the ADC_DR register to the destination location selected by the software.
The DMAEN bit in the ADC_CFGR1 register must be set after the ADC calibration phase.
Despite this, if an overrun occurs (OVR = 1) because the DMA could not serve the DMA
transfer request in time, the ADC stops generating DMA requests and the data
corresponding to the new conversion is not transferred by the DMA. Which means that all
the data transferred to the RAM can be considered as valid.
Depending on the configuration of OVRMOD bit, the data is either preserved or overwritten
(refer to Section 15.5.2: ADC overrun (OVR, OVRMOD) on page 362).
The DMA transfer requests are blocked until the software clears the OVR bit.
Two different DMA modes are proposed depending on the application use and are
configured with bit DMACFG in the ADC_CFGR1 register:
DMA one shot mode (DMACFG = 0).
This mode should be selected when the DMA is programmed to transfer a fixed
number of data words.
DMA circular mode (DMACFG = 1)
This mode should be selected when programming the DMA in circular mode or double
buffer mode.
DMA one shot mode (DMACFG = 0)
In this mode, the ADC generates a DMA transfer request each time a new conversion data
word is available and stops generating DMA requests once the DMA has reached the last
DMA transfer (when a transfer complete interrupt occurs, see Section 10: Direct memory
access controller (DMA) on page 275) even if a conversion has been started again.

When the DMA transfer is complete (all the transfers configured in the DMA controller have
been done):
The content of the ADC data register is frozen.
Any ongoing conversion is aborted and its partial result discarded
No new DMA request is issued to the DMA controller. This avoids generating an
overrun error if there are still conversions which are started.
The scan sequence is stopped and reset
The DMA is stopped
DMA circular mode (DMACFG = 1)
In this mode, the ADC generates a DMA transfer request each time a new conversion data
word is available in the data register, even if the DMA has reached the last DMA transfer.
This allows the DMA to be configured in circular mode to handle a continuous analog input
data stream.
15.6
Low-power features
15.6.1
Wait mode conversion
Wait mode conversion can be used to simplify the software as well as optimizing the
performance of applications clocked at low frequency where there might be a risk of ADC
overrun occurring.
When the WAIT bit is set in the ADC_CFGR1 register, a new conversion can start only if the
previous data has been treated, once the ADC_DR register has been read or if the EOC bit
has been cleared.
This is a way to automatically adapt the speed of the ADC to the speed of the system that
reads the data.
Any hardware triggers which occur while a conversion is ongoing or during the wait time
preceding the read access are ignored.

Figure 46. Wait mode conversion (continuous mode, software trigger)
EXTEN = 00, CONT = 1
CHSEL = 0x3, SCANDIR = 0, WAIT = 1, AUTOFF = 0
15.6.2
Auto-off mode (AUTOFF)
The ADC has an automatic power management feature which is called auto-off mode, and
is enabled by setting AUTOFF = 1 in the ADC_CFGR1 register.
When AUTOFF = 1, the ADC is always powered off when not converting and automatically
wakes-up when a conversion is started (by software or hardware trigger). A startup-time is
automatically inserted between the trigger event which starts the conversion and the
sampling time of the ADC. The ADC is then automatically disabled once the sequence of
conversions is complete.
Auto-off mode can cause a dramatic reduction in the power consumption of applications
which need relatively few conversions or when conversion requests are timed far enough
apart (for example with a low frequency hardware trigger) to justify the extra power and
extra time used for switching the ADC on and off.
Auto-off mode can be combined with the wait mode conversion (WAIT = 1) for applications
clocked at low frequency. This combination can provide significant power savings if the ADC
is automatically powered-off during the wait phase and restarted as soon as the ADC_DR
register is read by the application (see Figure 48: Behavior with WAIT = 1, AUTOFF = 1).
Refer to the Section  Reset and clock control (RCC) for the description of how to manage
the dedicated 14 MHz internal oscillator. The ADC interface can automatically switch
ON/OFF the 14 MHz internal oscillator to save power.
MSv30344V2
ADSTART
STOP
ADC_DR Read access

Figure 47. Behavior with WAIT = 0, AUTOFF = 1
EXTSEL = TRGx, EXTEN = 01 (rising edge), CONT = x, ADSTART = 1, CHSEL = 0xF, SCANDIR = 0, WAIT = 1,
AUTOFF = 1
Figure 48. Behavior with WAIT = 1, AUTOFF = 1
EXTSEL = TRGx, EXTEN = 01 (rising edge), CONT = x, ADSTART = 1, CHSEL = 0xF, SCANDIR = 0, WAIT = 1,
AUTOFF = 1
15.7
Analog window watchdogs
The three AWD analog watchdogs monitor whether some channels remain within a
configured voltage range (window).
MSv30345V2
TRGx
ADC_DR Read
access
D4
CH4
MSv30346V2
D4
TRGx
ADC_DR Read
access

| Resolution bits RES[1:0] | Analog Watchdog comparison between: |  | Comments |
|---|---|---|---|
|  | Raw converted data, left aligned(1) | Thresholds |  |
| 00: 12-bit | DATA[11:0] | LTx[11:0] and HTx[11:0] | - |
| 01: 10-bit | DATA[11:2],00 | LTx[11:0] and HTx[11:0] | The user must configure LTx[1:0] and HTx[1:0] to “00” |
| 10: 8-bit | DATA[11:4],0000 | LTx[11:0] and HTx[11:0] | The user must configure LTx[3:0] and HTx[3:0] to “0000” |
| 11: 6-bit | DATA[11:6],000000 | LTx[11:0] and HTx[11:0] | The user must configure LTx[5:0] and HTx[5:0] to “000000” |
| Channels guarded by the analog watchdog | AWD1SGL bit | AWD1EN bit |
| None | x | 0 |
15.7.1
Description of analog watchdog 1
AWD1 analog watchdog is enabled by setting the AWD1EN bit in the ADC_CFGR1 register.
It is used to monitor that either one selected channel or all enabled channels (see Table 78:
Analog watchdog 1 channel selection) remain within a configured voltage range (window) as
shown in Figure 49.
The AWD1 analog watchdog status bit is set if the analog voltage converted by the ADC is
below a lower threshold or above a higher threshold. These thresholds are programmed in
HT1[11:0] and LT1[11:0] bits of ADC_AWD1TR register. An interrupt can be enabled by
setting the AWD1IE bit in the ADC_IER register.
The AWD1 flag is cleared by software by programing it to 1.
When converting data with a resolution of less than 12-bit (according to bits DRES[1:0]), the
LSB of the programmed thresholds must be kept cleared because the internal comparison
is always performed on the full 12-bit raw converted data (left aligned).
Table 77 describes how the comparison is performed for all the possible resolutions.
Table 77. Analog watchdog comparison
The watchdog comparison is performed on the raw converted data before any alignment calculation.
Table 78 shows how to configure the AWD1SGL and AWD1EN bits in the ADC_CFGR1
register to enable the analog watchdog on one or more channels.
Figure 49. Analog watchdog guarded area

Analog voltage
Higher threshold
HTx
Guarded area
Lower threshold
LTx
MS45396V1

Table 78. Analog watchdog 1 channel selection
| Channels guarded by the analog watchdog | AWD1SGL bit | AWD1EN bit |
| All channels | 0 | 1 |
| Single(1) channel | 1 | 1 |
Table 78. Analog watchdog 1 channel selection (continued)
Selected by the AWD1CH[4:0] bits
15.7.2
Description of analog watchdog 2 and 3
The second and third analog watchdogs are more flexible and can guard several selected
channels by programming the AWDxCHy in ADC_AWDxCR (x = 2, 3).
The corresponding watchdog is enabled when any AWDxCHy bit (x = 2,3) is set in
ADC_AWDxCR register.
When converting data with a resolution of less than 12 bits (configured through DRES[1:0]
bits), the LSB of the programmed thresholds must be kept cleared because the internal
comparison is always performed on the full 12-bit raw converted data (left aligned).
Table 77 describes how the comparison is performed for all the possible resolutions.
The AWD2/3 analog watchdog status bit is set if the analog voltage converted by the ADC is
below a low threshold or above a high threshold. These thresholds are programmed in
HTx[11:0] and LTx[11:0] of ADC_AWDxTR registers (x = 2 or 3). An interrupt can be
enabled by setting the AWDxIE bit in the ADC_IER register.
The AWD2 and ADW3 flags are cleared by software by programming them to 1.
15.7.3
ADC_AWDx_OUT output signal generation
Each analog watchdog is associated to an internal hardware signal, ADC_AWDx_OUT (x
being the watchdog number) that is directly connected to the ETR input (external trigger) of
some on-chip timers (refer to the timers section for details on how to select the
ADC_AWDx_OUT signal as ETR).
ADC_AWDx_OUT is activated when the associated analog watchdog is enabled:
ADC_AWDx_OUT is set when a guarded conversion is outside the programmed
thresholds.
ADC_AWDx_OUT is reset after the end of the next guarded conversion which is inside
the programmed thresholds. It remains at 1 if the next guarded conversions are still
outside the programmed thresholds.
ADC_AWDx_OUT is also reset when disabling the ADC (when setting ADDIS to 1).
Note that stopping conversions (ADSTP set), might clear the ADC_AWDx_OUT state.
ADC_AWDx_OUT state does not change when the ADC converts the none-guarded
channel (see Figure 52)
AWDx flag is set by hardware and reset by software: AWDx flag has no influence on the
generation of ADC_AWDx_OUT (as an example, ADC_AWDx_OUT can toggle while AWDx
flag remains at 1 if the software has not cleared the flag).
The ADC_AWDx_OUT signal is generated by the fADC clock domain. This signal can be
generated even the APB clock is stopped.
The AWD comparison is performed at the end of each ADC conversion. The
ADC_AWDx_OUT rising edge and falling edge occurs two fADC clock cycles after the
comparison.
As ADC_AWDx_OUT is generated by the fADC clock domain and AWD flag is generated by
the APB clock domain, the rising edges of these signals are not synchronized.
Figure 50. ADC_AWDx_OUT signal generation
Figure 51. ADC_AWDx_OUT signal generation (AWDx flag not cleared by software)
MSv45362V1
EOC FLAG
ADC STATE
AWDx FLAG
ADC_AWDx_OUT
Conversion3
Conversion4
Conversion5
Conversion6
Conversion7
- Converted channels: 1,2,3,4,5,6,7
- Guarded converted channels: 1,2,3,4,5,6,7
MSv45363V1
EOC FLAG
ADC STATE
AWDx FLAG
ADC_AWDx_OUT
not cleared by SW
Conversion3
Conversion4
Conversion5
Conversion6
Conversion7
- Converted channels: 1,2,3,4,5,6,7
- Guarded converted channels: 1,2,3,4,5,6,7

Figure 52. ADC_AWDx_OUT signal generation (on a single channel)
15.7.4
Analog watchdog threshold control
LTx[11:0] and HTx[11:0] can be changed during an analog-to-digital conversion (that is
between the start of the conversion and the end of conversion of the ADC internal state). If
HTx and LTx bits are programmed during the ADC guarded channel conversion, the
watchdog function is masked for this conversion. This mask is cleared when starting a new
conversion, and the resulting new AWD threshold is applied starting the next ADC
conversion result. AWD comparison is performed at each end of conversion. If the current
ADC data are out of the new threshold interval, this does not generated any interrupt or an
ADC_AWDx_OUT signal. The Interrupt and the ADC_AWDx_OUT generation only occurs
at the end of the ADC conversion that started after the threshold update. If
ADC_AWDx_OUT is already asserted, programming the new threshold does not deassert
the ADC_AWDx_OUT signal.
Figure 53. Analog watchdog threshold update
MSv45364V2
EOC FLAG
ADC STATE
AWDx FLAG
ADC_AWDx_OUT
EOS FLAG
- Converted channels: 1 and 2
- Only channel 1 is guarded
MSv45365V1
Conversion
Conversion
LTx, HTx
XXXX
Comparison
Active
XXXY
Masked
Threshold updated
Conversion
Active
XXXZ
Conversion

| 19 | 15 |  | 11 |  | 7 |  | 3 |  |  |
|---|---|---|---|---|---|---|---|---|---|
| Raw 20-bit data: 3 |  | B |  | 7 |  | D |  | 7 |  |
| Final result after 5-bits shift and rounding to nearest | 15 | 1 |  | D |  | B |  | F | 0 |
15.8
Oversampler
The oversampling unit performs data preprocessing to offload the CPU. It can handle
multiple conversions and average them into a single data with increased data width, up to
16-bit.
It provides a result with the following form, where N and M can be adjusted:
n
N
∑
Result
M
----
Conversion tn
(
)
n
It allows the following functions to be performed by hardware: averaging, data rate
reduction, SNR improvement, basic filtering.
The oversampling ratio N is defined using the OVSR[2:0] bits in the ADC_CFGR2 register. It
can range from 2x to 256x. The division coefficient M consists of a right bit shift up to 8 bits.
It is configured through the OVSS[3:0] bits in the ADC_CFGR2 register.
The summation unit can yield a result up to 20 bits (256 x 12-bit), which is first shifted right.
The upper bits of the result are then truncated, keeping only the 16 least significant bits
rounded to the nearest value using the least significant bits left apart by the shifting, before
being finally transferred into the ADC_DR data register.
If the intermediate result after the shifting exceeds 16 bits, the upper bits of the result are
simply truncated.
Figure 54. 20-bit to 16-bit result truncation
7
11
15
19
Raw 20-bit data
Shifting
15
Truncation
and rounding
MS31928V2
Figure 55 gives a numerical example of the processing, from a raw 20-bit accumulated data
to the final 16-bit result.
Figure 55. Numerical example with 5-bit shift and rounding
MS31929V1
| Oversa mpling ratio | Max Raw data | No-shift OVSS = 0000 | 1-bit shift OVSS = 0001 | 2-bit shift OVSS = 0010 | 3-bit shift OVSS = 0011 | 4-bit shift OVSS = 0100 | 5-bit shift OVSS = 0101 | 6-bit shift OVSS = 0110 | 7-bit shift OVSS = 0111 | 8-bit shift OVSS = 1000 |
|---|---|---|---|---|---|---|---|---|---|---|
| 2x | 0x1FFE | 0x1FFE | 0x0FFF | 0x0800 | 0x0400 | 0x0200 | 0x0100 | 0x0080 | 0x0040 | 0x0020 |
| 4x | 0x3FFC | 0x3FFC | 0x1FFE | 0x0FFF | 0x0800 | 0x0400 | 0x0200 | 0x0100 | 0x0080 | 0x0040 |
| 8x | 0x7FF8 | 0x7FF8 | 0x3FFC | 0x1FFE | 0x0FFF | 0x0800 | 0x0400 | 0x0200 | 0x0100 | 0x0080 |
| 16x | 0xFFF0 | 0xFFF0 | 0x7FF8 | 0x3FFC | 0x1FFE | 0x0FFF | 0x0800 | 0x0400 | 0x0200 | 0x0100 |
| 32x | 0x1FFE0 | 0xFFE0 | 0xFFF0 | 0x7FF8 | 0x3FFC | 0x1FFE | 0x0FFF | 0x0800 | 0x0400 | 0x0200 |
| 64x | 0x3FFC0 | 0xFFC0 | 0xFFE0 | 0xFFF0 | 0x7FF8 | 0x3FFC | 0x1FFE | 0x0FFF | 0x0800 | 0x0400 |
| 128x | 0x7FF80 | 0xFF80 | 0xFFC0 | 0xFFE0 | 0xFFF0 | 0x7FF8 | 0x3FFC | 0x1FFE | 0x0FFF | 0x0800 |
| 256x | 0xFFF00 | 0xFF00 | 0xFF80 | 0xFFC0 | 0xFFE0 | 0xFFF0 | 0x7FF8 | 0x3FFC | 0x1FFE | 0x0FFF |
Table 79 gives the data format for the various N and M combination, for a raw conversion
data equal to 0xFFF.

Table 79. Maximum output results vs N and M. Grayed values indicates truncation
The conversion timings in oversampled mode do not change compared to standard
conversion mode: the sample time is maintained equal during the whole oversampling
sequence. New data are provided every N conversion, with an equivalent delay equal to N x
tCONV = N x (tSMPL + tSAR). The flags features are raised as following:
the end of the sampling phase (EOSMP) is set after each sampling phase
the end of conversion (EOC) occurs once every N conversions, when the oversampled
result is available
the end of sequence (EOCSEQ) occurs once the sequence of oversampled data is
completed (i.e. after N x sequence length conversions total)
15.8.1
ADC operating modes supported when oversampling
In oversampling mode, most of the ADC operating modes are available:
Single or continuous mode conversions, forward or backward scanned sequences and
up to 8 channels programmed sequence
ADC conversions start either by software or with triggers
ADC stop during a conversion (abort)
Data read via CPU or DMA with overrun detection
Low-power modes (WAIT, AUTOFF)
Programmable resolution: in this case, the reduced conversion values (as per RES[1:0]
bits in ADC_CFGR1 register) are accumulated, truncated, rounded and shifted in the
same way as 12-bit conversions are
The alignment mode is not available when working with oversampled data. The ALIGN bit in
ADC_CFGR1 is ignored and the data are always provided right-aligned.
15.8.2
Analog watchdog
The analog watchdog functionality is available, with the following differences:
the RES[1:0] bits are ignored, comparison is always done on using the full 12-bits
values HTx[11:0] and LTx[11:0]
the comparison is performed on the most significant 12 bits of the 16 bits oversampled
results ADC_DR[15:4]
Care must be taken when using high shifting values. This reduces the comparison range.
For instance, if the oversampled result is shifted by 4 bits thus yielding a 12-bit data right-
aligned, the affective analog watchdog comparison can only be performed on 8 bits. The
comparison is done between ADC_DR[11:4] and HTx[7:0] / LTx[[7:0], and HTx[11:8] /
LTx[11:8] must be kept reset.
15.8.3
Triggered mode
The averager can also be used for basic filtering purposes. Although not a very efficient filter
(slow roll-off and limited stop band attenuation), it can be used as a notch filter to reject
constant parasitic frequencies (typically coming from the mains or from a switched mode
power supply). For this purpose, a specific discontinuous mode can be enabled with TOVS
bit in ADC_CFGR2, to be able to have an oversampling frequency defined by a user and
independent from the conversion time itself.
Figure 56 below shows how conversions are started in response to triggers in discontinuous
mode.
If the TOVS bit is set, the content of the DISCEN bit is ignored and considered as 1.
Figure 56. Triggered oversampling mode (TOVS bit = 1)
15.9
Temperature sensor and internal reference voltage
The temperature sensor can be used to measure the junction temperature (TJ) of the
device. The temperature sensor is internally connected to the ADC VIN[12] input channel
which is used to convert the sensor’s output voltage to a digital value. The sampling time for
the temperature sensor analog pin must be greater than the minimum TS_temp value
specified in the datasheet. When not in use, the sensor can be put in power down mode.
MS33700V1
CONT = 0
(DISCEN = 1)*
TOVS = 0
(DISCEN = 1)*: DISCEN bit is forced to 1 by software when TOVS bit is set
EOC flag set
EOC flag set
CONT = 0
(DISCEN = 1)*
TOVS = 1

The internal voltage reference (VREFINT) provides a stable (bandgap) voltage output for the
ADC and comparators. VREFINT is internally connected to the ADC VIN[13] input channel.
The precise voltage of VREFINT is individually measured for each part by ST during
production test and stored in the system memory area.
Figure 57 shows the block diagram of connections between the temperature sensor, the
internal voltage reference and the ADC.
The TSEN bit must be set to enable the conversion of ADC VIN[12] (temperature sensor)
and the VREFEN bit must be set to enable the conversion of ADC VIN[13] (VREFINT).
The temperature sensor output voltage changes linearly with temperature. The offset of this
line varies from chip to chip due to process variation (up to 45 °C from one chip to another).
The uncalibrated internal temperature sensor is more suited for applications that detect
temperature variations instead of absolute temperatures. To improve the accuracy of the
temperature sensor measurement, calibration values are stored in system memory for each
device by ST during production.
During the manufacturing process, the calibration data of the temperature sensor and the
internal voltage reference are stored in the system memory area. The user application can
then read them and use them to improve the accuracy of the temperature sensor or the
internal reference. Refer to the datasheet for additional information.
Before entering any Stop mode, the temperature sensor and the internal reference voltage
must be disabled by clearing TSEN and VREFEN, respectively.
Main features
Linearity: ±2 °C max, precision depending on calibration
Figure 57. Temperature sensor and VREFINT channel block diagram
MSv62466V1
VSENSE
TSEN control bit
Address/data bus
converted data
ADC VIN[13]
Temperature
sensor
Internal power
block
VREFEN control bit
ADC VIN[12]
-
-
VREFINT

Reading the temperature
Select the ADC VIN[12] input channel.
Select an appropriate sampling time specified in the device datasheet (TS_temp).
Set the TSEN bit in the ADC_CCR register to wake up the temperature sensor from
power down mode and wait for its stabilization time (tSTART).
4.
Start the ADC conversion by setting the ADSTART bit in the ADC_CR register (or by
external trigger).
5.
Read the resulting VSENSE data in the ADC_DR register.
6.
Calculate the temperature using the following formula
Where:
TS_CAL2 is the temperature sensor calibration value acquired at TS_CAL2_TEMP
(refer to the datasheet for TS_CAL2 value)
TS_CAL1 is the temperature sensor calibration value acquired at TS_CAL1_TEMP
(refer to the datasheet for TS_CAL1 value)
TS_DATA is the actual temperature sensor output value converted by ADC
Refer to the specific device datasheet for more information about TS_CAL1 and
TS_CAL2 calibration points.
The sensor has a startup time after waking from power down mode before it can output
VSENSE at the correct level. The ADC also has a startup time after power-on, so to minimize
the delay, the ADEN and TSEN bits should be set at the same time.
Calculating the actual VREF+ voltage using the internal reference voltage
VREF+ voltage may be subject to variation or not precisely known. The embedded internal
reference voltage (VREFINT) and its calibration data acquired by the ADC during the
manufacturing process at VREF+_charac can be used to evaluate the actual VREF+ voltage
level.
The following formula gives the actual VREF+ voltage supplying the device:
Where:
VREF+_Charac is the value of VREF+ voltage characterized at VREFINT during the
manufacturing process. It is specified in the device datasheet.
VREFINT_CAL is the VREFINT calibration value
VREFINT_DATA is the actual VREFINT output value converted by ADC
Converting a supply-relative ADC measurement to an absolute voltage value
The ADC is designed to deliver a digital value corresponding to the ratio between the analog
power supply and the voltage applied on the converted channel. For most application use
cases, it is necessary to convert this ratio into a voltage independent of VREF+. For
applications where VREF+ is known and ADC converted values are right-aligned you can
use the following formula to get this absolute value:
Temperature in °C
(
)
 TS_CAL2_TEMP
TS_CAL1_TEMP
TS_CAL2
TS_CAL1
---------------------------------------------------------------------------------------------------
TS_DATA
TS_CAL1
(
)
TS_CAL1_TEMP
VREF+
VREF
_Charac
VREFINT_CAL
VREFINT_DATA
⁄

For applications where VREF+ value is not known, you must use the internal voltage
reference and VREF+ can be replaced by the expression provided in Calculating the actual
VREF+ voltage using the internal reference voltage, resulting in the following formula:
Where:
VREF+_Charac is the value of VREF+ voltage characterized at VREFINT during the
manufacturing process. It is specified in the device datasheet.
VREFINT_CAL is the VREFINT calibration value
ADC_DATAx is the value measured by the ADC on channelx (right-aligned)
VREFINT_DATA is the actual VREFINT output value converted by the ADC
NUM_CODES is the number of ADC output codes. For example with 12-bit resolution,
it is 212 = 4096 or with 8-bit resolution, 28 = 256.
If ADC measurements are done using an output format other than 12 bit right-aligned, all the
parameters must first be converted to a compatible format before the calculation is done.
15.10
Battery voltage monitoring
The VBATEN bit in the ADC_CCR register allows the application to measure the backup
battery voltage on the VBAT pin. As the VBAT voltage can be higher than VREF+, to ensure
the correct operation of the ADC, the VBAT pin is internally connected to a bridge divider.
This bridge is automatically enabled when VBATEN is set, to connect VBAT to the ADC
VIN[14] input channel. As a consequence, the converted digital value is VBAT/3. To prevent
any unwanted consumption on the battery, it is recommended to enable the bridge divider
only when needed for ADC conversion.
Figure 58. VBAT channel block diagram
VCHANNELx
VREF+
NUM_CODES
-------------------------------------
ADC_DATAx
VCHANNELx
VREF+_Charac
VREFINT_CAL
ADC_DATAx
VREFINT_DATA
NUM_CODES
------------------------------------------------------------------------------------------------------------------------------------
MSv69533V1
VBATEN control bit
Address/data bus
ADC VIN[14]
-
VBAT
VBAT/3

| Interrupt event | Event flag | Enable control bit |
| End Of Calibration | EOCAL | EOCALIE |
| ADC ready | ADRDY | ADRDYIE |
| End of conversion | EOC | EOCIE |
| End of sequence of conversions | EOS | EOSIE |
| Analog watchdog 1 status bit is set | AWD1 | AWD1IE |
| Analog watchdog 2 status bit is set | AWD2 | AWD2IE |
| Analog watchdog 3 status bit is set | AWD3 | AWD3IE |
| Channel Configuration Ready | CCRDY | CCRDYIE |
| End of sampling phase | EOSMP | EOSMPIE |
| Overrun | OVR | OVRIE |
15.11
ADC interrupts
An interrupt can be generated by any of the following events:
End Of Calibration (EOCAL flag)
ADC power-up, when the ADC is ready (ADRDY flag)
End of any conversion (EOC flag)
End of a sequence of conversions (EOS flag)
When an analog watchdog detection occurs (AWD1, AWD2, AWD3 flags)
When the Channel configuration is ready (CCRDY flag)
When the end of sampling phase occurs (EOSMP flag)
when a data overrun occurs (OVR flag)
Separate interrupt enable bits are available for flexibility.

Table 80. ADC interrupts
