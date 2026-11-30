# STM32G0 Option Bytes
> Источник: Flasher32G0 v1.1 (IgerOK) + RM0444 ch.3.4/3.7 (G0x1) + RM0454 ch.3.4/3.7 (G0x0)
> Ссылка: sources/rm0444-stm32g0x1-*.pdf, sources/rm0454-stm32g0x0-*.pdf

## BOR (Brown-Out Reset)
| Уровень | Порог |
|---|---|
| OFF | - |
| 0 | ~1.7 В |
| 1 | ~2.1 В |
| 2 | ~2.5 В (рекомендуемый) |
| 3 | ~2.8 В |

Примечание: при медленном нарастании питания BOR не срабатывает. Ставится внешний
супервизор на ВХОД стабилизатора 3.3 В (LDO - уровень ~4.5 В; при open-drain выходе
стабилизатора - диод Шоттки).

## IWDG
- Авто-запуск после любого сброса; требует периодического <кормления> кодом.
- Отключается ТОЛЬКО перезаписью option bytes (не из пользовательского кода).

## RDP
- Ставятся Level 0/1; Level 2 в Flasher32G0 запрещён (чип не разблокируется).
- Снятие RDP L1 = массовое стирание флэш-памяти.

## nBOOT_SEL / CLKSWD (G0/G4, legacy-режим BOOT0)
- nBOOT_SEL = 0 (включено): выбор загрузки (user code / UART bootloader) определяется
  уровнем пина CLKSWD - джампер + резистор 10 кОм к GND.
- nBOOT_SEL = 1: загрузка только по SWD, CLKSWD не является селектором.
- UART-прошивка - через System Memory Bootloader.

## NRST MODE (G0/G4)
- NRST: push-pull или open-drain. Конденсатор 1000 пФ на NRST - опционален.

## FLASH option bytes — из RM

### RM0444 (G0x1): FLASH option byte description (ch.3.4, pp.82-95)
> ST RM0444 Rev 6

| 63-56 | 55-48 | 47-40 | 39-32 | 31-24 | 23-16 | 15 -8 | 7-0 |
|---|---|---|---|---|---|---|---|
| Complemented option byte 3 | Complemented option byte 2 | Complemented option byte 1 | Complemented option byte 0 | Option byte 3 | Option byte 2 | Option byte 1 | Option byte 0 |
If an error occurs during a program or erase operation, one of the following error flags of the
FLASH status register (FLASH_SR) is set:
PROGERR, SIZERR, PGAERR, PGSERR, MISSERR (program error flags)
WRPERR (protection error flag)
In this case, if the error interrupt enable bit ERRIE of the FLASH control register
(FLASH_CR) is set, an interrupt is generated and the operation error flag OPERR of the
FLASH status register (FLASH_SR) is set.
If several successive errors are detected (for example, in case of DMA transfer to the flash
memory), the error flags cannot be cleared until the end of the successive write request.
Programming and cache
If an erase operation in flash memory also concerns data in the instruction cache, the user
has to ensure that these data are rewritten before they are accessed during code execution.
The cache should be flushed only when it is disabled (ICEN = 0).
3.3.9
Read-while-write (RWW) function
Dual-bank devices support read-while-write function that allows reading from one bank
while erasing or programming within the other bank.
Write-while-write operation, such as erasing within one bank while programming the other,
is not allowed.
3.4
FLASH option bytes
3.4.1
FLASH option byte description
The option bytes are configured by the end user depending on the application requirements.
As a configuration example, the watchdog may be selected in hardware or software mode
(refer to Section 3.4.2: FLASH option byte programming).
A double word is split up in option bytes as indicated in Table 16.

Table 16. Option byte format
Table 17 shows the organization of the option bytes (the lower word only) in the flash
memory information block, as a superset for single-bank and dual-bank devices. The
software can read the option bytes from these flash memory locations or from their
corresponding option registers referenced in the table. The option bytes can be read from
the flash memory locations listed in the table. Refer to sections 3.7.8 to 3.7.21 for the
description of the option register bitfields, also applicable to the option byte bitfields.
| Address(1) | Corresponding option register (section) | 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0x1FFF7800 | FLASH_OPTR (3.7.8) | Res. |  | IRHEN | NRST_MODE |  | nBOOT0 | nBOOT1 | nBOOT_SEL | Res. | RAM_PARITY_CHECK | DUAL_BANK | nSWAP_BANK | WWDG_SW | IWDG_STBY | IWDG_STOP | IWDG_SW | nRST_SHDW | nRST_STDBY | nRST_STOP | BORF_LEV |  | BORR_LEV |  | BOR_EN | RDP |  |  |  |  |  |  |  |
|  | Factory value | X | X | 1 | 1 | 1 | 1 | 1 | 1 | X | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| 0x1FFF7808 | FLASH_ PCROP1ASR (3.7.9) | Res. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | PCROP1A_STRT |  |  |  |  |  |  |  |
|  | Factory value | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 0x1FFF7810 | FLASH_ PCROP1AER (3.7.10) | PCROP_RDP | Res. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | PCROP1A_END |  |  |  |  |  |  |  |
|  | Factory value | 0 | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x1FFF7818 | FLASH_ WRP1AR (3.7.11) | Res. |  |  |  |  |  |  |  |  |  | WRP1A_END |  |  |  |  |  | Res. |  |  |  |  |  |  |  |  |  | WRP1A_STRT |  |  |  |  |  |
|  | Factory value | X | X | X | X | X | X | X | X | X | X | 0 | 0 | 0 | 0 | 0 | 0 | X | X | X | X | X | X | X | X | X | X | 1 | 1 | 1 | 1 | 1 | 1 |
| 0x1FFF7820 | FLASH_ WRP1BR (3.7.12) | Res. |  |  |  |  |  |  |  |  |  | WRP1B_END |  |  |  |  |  | Res. |  |  |  |  |  |  |  |  |  | WRP1B_STRT |  |  |  |  |  |
|  | Factory value | X | X | X | X | X | X | X | X | X | X | 0 | 0 | 0 | 0 | 0 | 0 | X | X | X | X | X | X | X | X | X | X | 1 | 1 | 1 | 1 | 1 | 1 |
| 0x1FFF7828 | FLASH_ PCROP1BSR (3.7.13) | Res. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | PCROP1B_STRT |  |  |  |  |  |  |  |
|  | Factory value | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 0x1FFF7830 | FLASH_ PCROP1BER (3.7.14) | Res. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | PCROP1B_END |  |  |  |  |  |  |  |
|  | Factory value | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x1FFF7838 | FLASH_ PCROP1ASR (3.7.15) | Res. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | PCROP2A_STRT |  |  |  |  |  |  |  |
|  | Factory value | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 0x1FFF7840 | FLASH_ PCROP2AER (3.7.16) | Res. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | PCROP2A_END |  |  |  |  |  |  |  |
|  | Factory value | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x1FFF7848 | FLASH_ WRP2AR (3.7.17) | Res. |  |  |  |  |  |  |  |  |  | WRP2A_END |  |  |  |  |  | Res. |  |  |  |  |  |  |  |  |  | WRP2A_STRT |  |  |  |  |  |
|  | Factory value | X | X | X | X | X | X | X | X | X | X | 0 | 0 | 0 | 0 | 0 | 0 | X | X | X | X | X | X | X | X | X | X | 1 | 1 | 1 | 1 | 1 | 1 |
| 0x1FFF7850 | FLASH_ WRP2BR (3.7.18) | Res. |  |  |  |  |  |  |  |  |  | WRP2B_END |  |  |  |  |  | Res. |  |  |  |  |  |  |  |  |  | WRP2B_STRT |  |  |  |  |  |
|  | Factory value | X | X | X | X | X | X | X | X | X | X | 0 | 0 | 0 | 0 | 0 | 0 | X | X | X | X | X | X | X | X | X | X | 1 | 1 | 1 | 1 | 1 | 1 |
| 0x1FFF7858 | FLASH_ PCROP2BSR (3.7.19) | Res. |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | PCROP2B_STRT |  |  |  |  |  |  |  |
|  | Factory value | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |

Table 17. Organization of option bytes
3.4.2
FLASH option byte programming
After reset, the bits of the FLASH control register (FLASH_CR) related with the option bytes
are write-protected as long as its OPTLOCK bit remains high.
To clear OPTLOCK and allow altering the option bytes, proceed as follows:
Unlock the FLASH_CR with the LOCK clearing sequence (refer to Unlocking the flash
memory)
2.
Write OPTKEY1=0x08192A3B of the FLASH option key register (FLASH_OPTKEYR)
3.
Write OPTKEY2=0x4C5D6E7F of the FLASH option key register (FLASH_OPTKEYR)
Any wrong sequence sets and locks the option lock bit OPTLOCK until the next system
reset. A wrong key sequence causes a bus error and generates a HardFault interrupt.
The user options can be protected against unwanted erase/program operations by setting
the OPTLOCK bit by software.
Setting the LOCK bit by software automatically sets OPTLOCK, too.
Modifying user options
The option bytes are stored in the system memory, which cannot be directly programmed by
the user application. They can be accessed through the option registers, the flash memory
controller handling the memory erase and program.
To modify the value of user option bytes, proceed as follows:
Clear OPTLOCK option lock bit with the clearing sequence described above
2.
Write the desired values in the FLASH option registers.
3.
Check that no flash memory operation is ongoing, by checking the BSY1 bit of the
FLASH status register (FLASH_SR).
4.
Set the options start bit OPTSTRT of the FLASH control register (FLASH_CR).
5.
Wait for the BSY1 bit to be cleared.
When the BSY1 bit is cleared, the option bytes in the flash memory are updated, but they
are not yet applied to the system. They only become effective when loaded by the option
byte loader (OBL).
Caution:
When the option registers are read, they return the content which was loaded at last OBL.
Writing them does not alter their read values. Therefore, avoid using read-modify-write
instructions when composing new option byte values to program.
0x1FFF7860
FLASH_
PCROP2BER
(3.7.20)
PCROP2B_END
Factory value
0x1FFF7870
FLASH_SECR
(3.7.21)
SEC_SIZE2
BOOT_LOCK
SEC_SIZE
Factory value
The upper 32-bits of the double-word address contain the inverted data from the lower 32 bits.
Table 17. Organization of option bytes (continued)
Address(1)
Corresponding
option register
(section)
31
30
29
28
27
26
25
24
23
22
21
20
19
18
17
16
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
3
2
1

Any modification of the value of one option is automatically performed by erasing user
option byte pages first, and then programming all the option bytes with the values contained
in the flash memory option registers.
The complementary values are automatically computed and written into the complemented
option bytes upon setting the OPTSTRT bit.
Caution:
Upon an option byte programming failure (for any reason, such as loss of power or a reset
during the option byte change sequence), the mismatch values of the option bytes are
loaded after reset. Those mismatch values force a secure configuration that might
permanently lock the device. To prevent this, only program option bytes in a safe
environment – safe supply, no pending watchdog, and clean reset line.
Option byte loading (OBL)
The loading of option bytes into the option registers is performed under system reset upon:
power-on reset (POR)
exiting from Standby and Shutdown low-power modes
setting the OBL_LAUNCH bit of the FLASH control register (FLASH_CR) by
software
The values loaded into the option registers upon reset are immediately effective for
configuring the device.
In the flash memory, each word of four option bytes has a complementary word containing
inverse information. For a given set of four option bytes, the two words are at adjacent
addresses, thus forming a double word.
The option byte loader loads the values of option bytes (flash memory locations) to the
option registers. The option registers configure the device. They can be read and written by
software. These are:
FLASH_OPTR
FLASH_PCROPyxSR (x = A or B, y = 1 or 2)
FLASH_PCROPyxER (x = A or B, y = 1 or 2)
FLASH_WRPyxR (x = A or B, y = 1 or 2)
FLASH_SECR
The option registers also allow modifying the option bytes, see Modifying user options.
The option byte loader reads the option bytes by double words. ECC on option words during
the option byte load operation is not effective. It is only effective when reading the option
bytes by software.
If the option byte loader detects a mismatch between the word and its complement, it does
not load the option register with the values of the corresponding option byte. Instead, it
loads it with a mismatch values and sets the OPTVERR bit. The mismatch values of the
option registers disable BOR, set the WRP to no protection, the RDP to level 1, PCROP to
all memory protected, and BOOT_LOCK to boot from main flash memory. They are 1 for the
remaining option bits.
3.5
FLASH memory protection
The main flash memory can be protected against external accesses with the read protection
(RDP). The pages can also be protected against unwanted write (WRP) due to loss of

| RDP byte value | RDP complement byte value | Read protection level |
|---|---|---|
| 0xAA | 0x55 | Level 0 |
| Any values except the combinations [0xAA, 0x55] and [0xCC, 0x33] |  | Level 1 (default) |
| 0xCC | 0x33 | Level 2 |
program counter context. The write-protection WRP granularity is 2 Kbytes. Apart from the
RDP and WRP, the flash memory can also be protected against read and write by third
party (PCROP). The PCROP granularity (subpage size) is 512 bytes.
3.5.1
FLASH read protection (RDP)
The read protection is activated by programming the RDP option byte and performing an
OBL to reload the new RDP option byte. The read protection protects the main flash
memory, the option bytes, and the backup registers (TAMP_BKPxR in TAMP).
There are three levels of read protection from no protection (Level 0) to maximum protection
or no debug (Level 2).
The flash memory is protected when the RDP option byte and its complement contain the
pair of values shown in Table 18.

Table 18. Flash memory read protection status
The system memory area is read-accessible whatever the protection level. It is never
accessible for program/erase operation.
Level 0: no protection
Read, program and erase operations within the main flash memory area are possible. The
option bytes and the backup registers are also accessible by all operations.
Level 1: Read protection
Level 1 read protection is set when the RDP byte and the RDP complemented byte contain
any value combinations other than [0xAA, 0x55] and [0xCC, 0x33]. Level 1 is the default
protection level when RDP option byte is erased.
User mode: Code executing in user mode (boot from user flash memory) can access
main flash memory, option bytes and backup registers with all operations.
Debug, boot from SRAM, and boot from system memory modes: In debug mode
or when code boots from SRAM or system memory, the main flash memory and the
backup registers (TAMP_BKPxR in TAMP) are totally inaccessible. In these modes, a
read or write access to the flash memory generates a bus error and a Hard Fault
interrupt.
Caution:
In Level 1 with a PCROP area defined, user code to protect by RDP but not by PCROP
must be placed outside pages containing a PCROP-protected subpage.
Level 2: No debug
In this level, the protection Level 1 is guaranteed. In addition, the CPU debug port, the boot
from RAM (boot RAM mode) and the boot from system memory (bootloader mode) are no
more available. In user execution mode (boot FLASH mode), all operations are allowed on
the main flash memory.
| PCROP area | PCROP_RDP | Mass erase |
|---|---|---|
| None | x | Full (flash memory and backup register) |
| Part of flash memory | 1 |  |
|  | 0 | Partial (flash memory pages not overlapping with PCROP area, and backup registers) |
| Full flash memory |  | None |
The CPU debug port is also disabled under reset.
STMicroelectronics is not able to perform analysis on defective parts on which the Level 2
protection has been set.
Changing the read protection level
The read protection level can change:
from Level 0 to Level 1, upon changing the value of the RDP byte to any value except
0xCC
from Level 0 or Level 1 to Level 2, upon changing the value of the RDP byte to 0xCC
from Level 1 to Level 0, upon changing the value of the RDP byte to 0xAA
Once in Level 2, it is no more possible to modify the read protection level.
When the read protection is set during or after (since last power on) the debugger is
connected or the MCU boot from the system memory/SRAM, apply a POR (power-on reset)
instead of a system reset. Otherwise, any data read triggers a hard fault.
If the read protection is programmed through software, do not set the OBL_LAUNCH bit
(FLASH control register (FLASH_CR) register) to reload the option byte. Instead, perform a
POR. This can be done by entering Standby or Shutdown mode then waking up the device.
With the PCROP_RDP bit of the FLASH PCROP area A end address register
(FLASH_PCROP1AER) set, the change from Level 1 to Level 0 triggers full mass erase of
the main flash memory. The backup registers (TAMP_BKPxR) are also erased. The user
options except PCROP protection are set to their previous values copied from
FLASH_OPTR and FLASH_WRPyxR (x = A or B, y = 1 or 2). PCROP is disabled. The OTP
area is not affected by mass erase and remains unchanged.
With the PCROP_RDP bit cleared, a partial mass erase occurs, only erasing flash memory
pages that do not overlap with PCROP area (do not contain any PCROP-protected
subpage). The option bytes are re-programmed with their previous values. This is also true
for FLASH_PCROP1xSR and FLASH_PCROP1xER registers (x = A or B).

Table 19: Mass erase upon RDP regression from Level 1 to Level 0
Mass erase (full or partial) is only triggered by the RDP regression from Level 1 to Level 0.
RDP level increase (Level 0 to Level 1, 1 to 2, or 0 to 2) does not cause any mass erase.
To validate the protection level change, the option bytes must be reloaded by setting the
OBL_LAUNCH bit of the FLASH control register (FLASH_CR).
| Area | Protection level | User execution (BootFromFlash) |  |  | Debug/ BootFromRam/ BootFromLoader |  |  |
|---|---|---|---|---|---|---|---|
|  |  | Read | Write | Erase | Read | Write | Erase |
| Main flash memory | 1 | Yes | Yes | Yes | No | No | No(3) |
|  | 2 | Yes | Yes | Yes | N/A(1) | N/A(1) | N/A(1) |
| System memory(2) | 1 | Yes | No | No | Yes | No | No |
|  | 2 | Yes | No | No | N/A(1) | N/A(1) | N/A(1) |
| Option bytes | 1 | Yes | Yes(3) | Yes | Yes | Yes(3) | Yes |
|  | 2 | Yes | No | No | N/A(1) | N/A(1) | N/A(1) |
| Backup registers | 1 | Yes | Yes | N/A(4) | No | No | N/A(4) |
|  | 2 | Yes | Yes | N/A | N/A(1) | N/A(1) | N/A(1) |
| OTP | 1 | Yes | Yes | N/A | Yes | No | N/A |
|  | 2 | Yes | Yes | N/A | N/A(1) | N/A(1) | N/A(1) |
Figure 3. Changing read protection (RDP) level
Level 1
5'30xAA 0xCC
RDP = 0xAA
RDP = 0xCC
5'3[&&[$$
Level 2
RDP = 0xCC
Level 0
RDP = 0xAA
RDP = 0xCC
Read-protection level increase
Read-protection level decrease (with full or partial mass erase)
Erase/program option bytes without changing read-protection level (RDP kept unchanged)
MSv33468V3

Table 20. Access status versus protection level and execution modes
When the protection Level 2 is active, the Debug port, the boot from RAM and the boot from system
memory are disabled.
2.
The system memory is only read-accessible, whatever the protection level (0, 1 or 2) and execution mode.
3.
The main flash memory is erased when the RDP option byte is programmed with all level of protections
disabled (0xAA).
4.
The backup registers are cleared when RDP changes from Level 1 to Level 0.
3.5.2
FLASH proprietary code readout protection (PCROP)
Two areas of the flash memory (flash memory bank for dual-bank devices) can be protected
against unwanted read and/or write by a third party.
The protected area is execute-only: it can only be reached by the STM32 CPU, with an
instruction code, while all other accesses (DMA, debug and CPU data read, write and
erase) are strictly prohibited. The PCROP areas have subpage (512-byte) granularity. An
additional option bit (PCROP_RDP) allows to select if the PCROP area is erased or not
when the RDP protection is changed from Level 1 to Level 0 (refer to Changing the read
protection level).
Each PCROP area is defined by a start subpage offset and an end subpage offset into the
flash memory. These offsets are defined with the corresponding bitfields of the PCROP
address registers FLASH PCROP area A start address register (FLASH_PCROP1ASR),
FLASH PCROP area A end address register (FLASH_PCROP1AER), FLASH PCROP area
B start address register (FLASH_PCROP1BSR), and FLASH PCROP area B end address
register (FLASH_PCROP1BER) for single-bank devices or for bank 1 of dual-bank devices,
and in FLASH PCROP2 area A start address register (FLASH_PCROP2ASR), FLASH
PCROP2 area A end address register (FLASH_PCROP2AER), FLASH PCROP2 area B
start address register (FLASH_PCROP2BSR), and FLASH PCROP2 area B end address
register (FLASH_PCROP2BER) for bank 2 of dual-bank devices.
A PCROP area x (A or B) of flash memory bank y (1 or 2) is defined from the address:
Flash memory base address + [PCROPyx_STRT x 0x200] (included)
to the address:
Flash memory base address + [(PCROPyx_END + 1) x 0x200] (excluded).
The minimum PCROP area size is two PCROP subpages (2 x 512 bytes):
PCROPyx_END = PCROPyx_STRT + 1.
When
PCROPyx_END = PCROPyx_STRT,
the full flash memory (or bank y for dual-bank devices) is PCROP-protected.
For example, to PCROP-protect the address area from 0x0800 0800 to 0x0800 13FF, set
the PCROP start subpage bitfield of the FLASH_PCROP1xSR register and the PCROP end
subpage bitfield of the FLASH_PCROP1xER register (x = A or B) as follows:
PCROP1x_STRT = 0x04 (PCROP area start address 0x0800 0800)
PCROP1x_END = 0x09 (PCROP area end address 0x0800 13FF)
Data read access to a PCROP-protected address raises the RDERR flag.
PCROP-protected addresses are also write protected. Write access to a PCROP-protected
address raises the WRPERR flag.
PCROP-protected areas are also erase protected. Attempts to erase a page including at
least one PCROP-protected subpage fails. Moreover, software mass erase cannot be
performed if a PCROP-protected area is defined.
Deactivation of PCROP can only occur upon the RDP change from Level 1 to Level 0.
Modification of user options to clear PCROP or to decrease the size of a PCROP-protected
area do not have any effect to the PCROP areas. On the contrary, it is possible to increase
the size of the PCROP-protected areas.
With the option bit PCROP_RDP cleared, the change of RDP from Level 1 to Level 0
triggers a partial mass erase that preserves the contents of the flash memory pages
overlapping with PCROP-protected areas. Refer to section Changing the read protection
level for details.

| PCROP register values (x = A or B, y = 1 or 2) | PCROP-protected area |
|---|---|
| PCROPyx_STRT = PCROPyx_END | Full flash memory |
| PCROPyx_STRT > PCROPyx_END(1) | None (unprotected) |
| PCROPyx_STRT < PCROPyx_END | Subpages from PCROPyx_STRT to PCROPyx_END (read-, write-, and erase-protected); PCROP area boundary pages (erase-protected). |

Table 21: PCROP protection
The PCROPyx_STRT and PCROPyx_END addresses must not point to the same flash memory page.
With PCROP_RDP cleared, it is recommended to either define the PCROP area start and
end onto flash memory page boundaries (2-Kbyte granularity), or to keep reserved and
empty the PCROP-unprotected memory space of the PCROP area boundary pages (pages
inside which the PCROP area starts and ends).
3.5.3
FLASH write protection (WRP)
The user area in flash memory can be protected against unwanted write operations. Two
write-protected (WRP) areas can be defined, with page (2-Kbyte) granularity. Each area is
defined by a start page offset and an end page offset related to the physical flash memory
base address. These offsets are defined in the WRP address registers FLASH WRP area A
address register (FLASH_WRP1AR) and FLASH WRP area B address register
(FLASH_WRP1BR), and, for dual-bank devices, also FLASH WRP2 area A address
register (FLASH_WRP2AR) and FLASH WRP2 area B address register
(FLASH_WRP2BR).
The WRP x area (x = A, B) of bank y (y = 1 or 2) is defined from the address
Flash memory base address + [WRPyx_STRT x 0x0800] (included)
to the address
Flash memory base address + [(WRPyx_END+1) x 0x0800] (excluded).
The minimum WRP area size is one WRP page (2 Kbytes):
WRPyx_END = WRPyx_STRT.
For example, to protect the bank 1 of flash memory by WRP from the address 0x0800 1000
(included) to the address 0x0800 3FFF (included):
If boot in flash memory is selected, FLASH_WRP1AR register must be programmed
with:
WRP1A_STRT = 0x02.
WRP1A_END = 0x07.
WRP1B_STRT and WRP1B_END in FLASH_WRP1BR can be used instead (area B in
flash memory).
When WRP is active, it cannot be erased or programmed. Consequently, a software mass
erase cannot be performed if one area is write-protected.
| WRP registers values (x = A or B, y= 1 or 2) | WRP-protected area |
|---|---|
| WRPyx_STRT = WRPyx_END | Page WRPyx |
| WRPyx_STRT > WRPyx_END | None (unprotected) |
| WRPyx_STRT < WRPyx_END | Pages from WRPyx_STRT to WRPyx_END |
If an erase/program operation to a write-protected part of the flash memory is attempted, the
write protection error flag (WRPERR) of the FLASH_SR register is set. This flag is also set
for any write access to:
OTP area
part of the flash memory that can never be written like the ICP
PCROP area
When the flash memory read protection level is selected (RDP level = 1), it is not possible to
program or erase the memory if the CPU debug features are connected (single wire) or boot
code is being executed from SRAM or system flash memory, even if WRP is not activated.
Any attempt generates a hard fault (BusFault).

Table 22: WRP protection
To validate the WRP options, the option bytes must be reloaded by setting the
OBL_LAUNCH bit in flash memory control register.
3.5.4
Securable memory area
The main purpose of the securable memory area is to protect a specific part of flash
memory against undesired access. After system reset, the code in the securable memory
area can only be executed until the securable area becomes secured and never again until
the next system reset. This allows implementing software security services such as secure
key storage or safe boot.
Securable memory area is located in the main flash memory. It is dedicated to executing
trusted code. When not secured, the securable memory behaves like the rest of main flash
memory. When secured (the SEC_PROT and SEC_PROT2 bits of the FLASH_CR register
set, the latter pertaining to bank 2 in dual-bank devices), any access to securable memory
area (fetch, read, programming, erase) is rejected, generating a bus error. The securable
area can only be unsecured by a system reset.
The size of the securable memory area is defined by the SEC_SIZE[7:0] and
SEC_SIZE2[7:0] (the latter for dual-bank devices only) bitfields of the FLASH_SECR
register. For STM32G071xx and STM32G081xx, it can only be modified in RDP level 0. For
all the other devices, it can only be modified in RDP level 0 or 1, with SEC_PROT = 0 and
SEC_PROT2 = 0 specifically on STM32G0B1xx and STM32G0C1xx. Its content is erased
upon changing from RDP Level 1 to Level 0, even if it overlaps with PCROP subpages.
The securable memory area start address is 0x0800 0000. Before activating the securable
memory area, move the vector table outside the page 0 if necessary.
Upon change from RDP Level 1 to Level 0 while the PCROP_RDP bit is cleared, the
securable memory area is erased even if it overlaps with the PCROP subpages. The
PCROP subpages not overlapping with the securable memory area are not erased. See
Table 23.
| Securable memory size (SEC_SIZEx[7:0]) | PCROP_RDP | Erased pages |
|---|---|---|
| 0 | 1 | All (mass erase) |
| 0 | 0 | All but PCROP |
| > 0 | 1 | All (mass erase) |
| > 0 | 0 | All but PCROP outside the securable memory area |

Table 23. Securable memory erase at RDP Level 1 to Level 0 change
3.5.5
Disabling core debug access
For executing sensitive code or manipulating sensitive data in securable memory area, the
debug access to the core can temporarily be disabled.
Figure 4 gives an example of managing DBG_SWEN and SEC_PROT (or SEC_PROT2, for
bank 2 in dual-bank devices) bits.
Figure 4. Example of disabling core debug access
SEC_PROT = 1
Securable memory secured
SEC_PROT = 0
Securable memory not secured
Debug
enabled
Debug
enabled
Debug
disabled
Option
Execution of code
 within securable memory
Execution of code
outside securable memory
byte
loading
timeline
Power up
DBG_SWEN = 0
DBG_SWEN = 1
SEC_PROT = 1
Software management
MSv42192V1
3.5.6
Forcing boot from main flash memory
To increase the security and establish a chain of trust, the BOOT_LOCK option bit of the
FLASH_SECR register allows forcing the system to boot from the main flash memory
regardless the other boot mode configuration bits or the empty check flag. It is always
possible to set the BOOT_LOCK bit. However, it is possible to reset it only when:
RDP is set to Level 0, or
RDP is set to Level 1, while Level 0 is requested and a full mass-erase is performed.
Caution:
If BOOT_LOCK is set in association with RDP level 1, the debug capabilities of the device
are stopped and the reset value of the DBG_SWEN bit of the FLASH access control register
(FLASH_ACR) becomes zero. If DBG_SWEN bit is not set by the application code after
reset, there is no way to recover from this situation.
| Interrupt event | Event flag | Event flag/interrupt clearing method | Interrupt enable control bit |
|---|---|---|---|
| End of operation | EOP(1) | Write EOP=1 | EOPIE |
| Operation error | OPERR(2) | Write OPERR=1 | ERRIE |
| Read protection error | RDERR | Write RDERR=1 | RDERRIE |
| Write protection error | WRPERR | Write WRPERR=1 | N/A |
| Size error | SIZERR | Write SIZERR=1 | N/A |
| Programming sequential error | PROGERR | Write PROGERR=1 | N/A |
| Programming alignment error | PGAERR | Write PGAERR=1 | N/A |
| Programming sequence error | PGSERR | Write PGSERR=1 | N/A |
| Data miss during fast programming error | MISSERR | Write MISSERR=1 | N/A |
| Fast programming error | FASTERR | Write FASTERR=1 | N/A |
| ECC error correction | ECCC | Write ECCC=1 | ECCCIE |
| ECC double error (NMI) | ECCD | Write ECCD=1 | N/A |
3.6
FLASH interrupts

Table 24. FLASH interrupt requests
EOP is set only if EOPIE is set.
2.
OPERR is set only if ERRIE is set.
3.7
FLASH registers
3.7.1
FLASH access control register (FLASH_ACR)
Address offset: 0x000
Reset value: 0b0000 0000 0000 010X 0000 0110 0000 0000 (EMPTY bit is updated only by
OBL, it is not affected by a system reset)
          s
31
30
29
28
27
26
25
24
23
22
21
20
19
18
17
16
DBG
_SWEN
EMPTY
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
3
2
1
ICRST
ICEN
PRFTEN
LATENCY[2:0]
Bits 31:19 Reserved, must be kept at reset value.
Bit 18 DBG_SWEN: Debug access software enable
Software may use this bit to enable/disable the debugger read access.
0: Debugger disabled
1: Debugger enabled
Bit 17 Reserved, must be kept at reset value.
Bit 16 EMPTY: Main flash memory area empty
This bit indicates whether the first location of the main flash memory area was read as
erased or as programmed during OBL. It is not affected by a system reset.
Software may need to change this bit value after a flash memory program or erase
operation.
0: Main flash memory area programmed
1: Main flash memory area empty
The bit can be set and reset by software.
Bits 15:12 Reserved, must be kept at reset value.
Bit 11 ICRST: CPU Instruction cache reset
0: CPU Instruction cache is not reset
1: CPU Instruction cache is reset
This bit can be written only when the instruction cache is disabled.
Bit 10 Reserved, must be kept at reset value.
Bit 9 ICEN: CPU Instruction cache enable
0: CPU Instruction cache is disabled
1: CPU Instruction cache is enabled

| 31 | 30 | s | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  | KEY[31:16] |  |  |  |  |  |  |  |  |
| w | w |  | w | w | w | w | w | w | w | w | w | w | w | w | w | w |
| 15 | 14 |  | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|  |  |  |  |  |  |  |  | KEY[15:0] |  |  |  |  |  |  |  |  |
| w | w |  | w | w | w | w | w | w | w | w | w | w | w | w | w | w |
| 31 | 30 | s | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  | OPTKEY[31:16] |  |  |  |  |  |  |  |  |
| w | w |  | w | w | w | w | w | w | w | w | w | w | w | w | w | w |
| 15 | 14 |  | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|  |  |  |  |  |  |  |  | OPTKEY[15:0] |  |  |  |  |  |  |  |  |
| w | w |  | w | w | w | w | w | w | w | w | w | w | w | w | w | w |
Bit 8 PRFTEN: CPU Prefetch enable
0: CPU Prefetch disabled
1: CPU Prefetch enabled
Bits 7:3 Reserved, must be kept at reset value.
Bits 2:0 LATENCY[2:0]: Flash memory access latency
The value in this bitfield configures the number of CPU wait states inserted when accessing
the flash memory.
000: Zero wait states
001: One wait state
010: Two wait states
Others: Reserved
A new write into the bitfield becomes effective when it returns the same value upon read.
3.7.2
FLASH key register (FLASH_KEYR)
Address offset: 0x008
Reset value: 0x0000 0000

Bits 31:0 KEY[31:0]: FLASH key
The following values must be written consecutively to unlock the FLASH control register
(FLASH_CR), thus enabling programming/erasing operations:
KEY1: 0x4567 0123
KEY2: 0xCDEF 89AB
3.7.3
FLASH option key register (FLASH_OPTKEYR)
Address offset: 0x00C
Reset value: 0x0000 0000

Bits 31:0 OPTKEY[31:0]: Option byte key
The following values must be written consecutively to unlock the flash memory option
registers, enabling option byte programming/erasing operations:
KEY1: 0x0819 2A3B
KEY2: 0x4C5D 6E7F

### RM0444 (G0x1): FLASH option key + OPTR registers (ch.3.7, pp.102-108)
> ST RM0444 Rev 6

3.7.8
FLASH option register (FLASH_OPTR)
Address offset: 0x020
Reset value: 0b11XX XXXX 1XXX XXXX XXXX XXXX XXXX XXXX
The option bits are loaded with values from flash memory at power-on reset release.
Access: no wait state when no flash memory operation is on going, word, half-word and byte
access

31
30
29
28
27
26
25
24
23
22
21
20
19
18
17
16
IRHEN
NRST_MODE
[1:0]
n
BOOT0
n
BOOT1
nBOOT
_SEL
RAM
_
PARITY
_
CHECK
DUAL_
BANK
nSWAP
_BANK
WWDG
_SW
IWDG
_
STDBY
IWDG
_STOP
IWDG
_SW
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
3
2
1
0
nRST_
SHDW
nRST_
STDBY
nRST_
STOP
BORF_LEV[1:0]
BORR_LEV[1:0]
BOR_
EN
RDP[7:0]
Bits 31:30 Reserved, must be kept at reset value.
Bit 29 IRHEN: Internal reset holder enable bit
0: Internal resets are propagated as simple pulse on the reset pin
1: Internal resets drives the reset pin low until it is seen as low level
Bits 28:27 NRST_MODE[1:0]: PF2-NRST mode
00: Reserved
01: Reset Input only: a low level on the PF2-NRST pin generates system reset, internal
resets not propagated to the PF2-NRST pin
10: GPIO: GPIO pad functionality, only internal resets possible
11: Bidirectional reset: PF2-NRST pin configured in reset input/output mode (legacy mode)
Note: For GPIO mode, refer to Section 7.3.17: Reset pin (PF2-NRST) in GPIO mode for
additional considerations.
Bit 26 nBOOT0: nBOOT0 option bit
0: nBOOT0=0
1: nBOOT0=1
Bit 25 nBOOT1: Boot configuration
Together with the BOOT0 pin or option bit nBOOT0 (depending on nBOOT_SEL option bit
configuration), this bit selects boot mode from the main flash memory, SRAM or the system
memory. Refer to Section 2.5: Boot configuration
Bit 24 nBOOT_SEL
0: BOOT0 signal is defined by BOOT0 pin value (legacy mode)
1: BOOT0 signal is defined by nBOOT0 option bit
Bit 23 Reserved, must be kept at reset value.
Bit 22 RAM_PARITY_CHECK: SRAM parity check  control
0: SRAM parity check enable
1: SRAM parity check disable

113
Bit 21 DUAL_BANK: Flash memory bank configuration for 256 Kbyte devices
This bit is only available on STM32G0B1xx and STM32G0C1xx and only effective for
256-Kbyte devices. Regardless of this bit, the 512-Kbyte devices always operate in dual-
bank mode and the 128-Kbyte devices in single-bank mode. Refer to Table 10 and
Table 11.
0: Single-bank flash memory
1: Dual-bank flash memory
Note: This bit has no effect on the erase and write protection (WRP) operations.
Bit 20 nSWAP_BANK: Flash memory bank access swap control
This bit controls the flash memory bank swap. With no swap, the flash memory bank
accessed through the address range starting at 0x0800 0000 is the physical bank 1. With
swap, it is the bank 2.
0: Swap (bank 2 mapped from 0x0800 0000)
1: No swap (bank 1 mapped from 0x0800 0000)
This bit pertains to dual-bank devices only. In single-bank devices, it is reserved.
Note: This bit has no effect on the erase and write protection (WRP) operations.
Bit 19 WWDG_SW: Window watchdog selection
0: Hardware window watchdog
1: Software window watchdog
Bit 18 IWDG_STDBY: Independent watchdog counter freeze in Standby mode
0: Independent watchdog counter is frozen in Standby mode
1: Independent watchdog counter is running in Standby mode
Bit 17 IWDG_STOP: Independent watchdog counter freeze in Stop mode
0: Independent watchdog counter is frozen in Stop mode
1: Independent watchdog counter is running in Stop mode
Bit 16 IWDG_SW: Independent watchdog selection
0: Hardware independent watchdog
1: Software independent watchdog
Bit 15 nRST_SHDW
0: Reset generated when entering the Shutdown mode
1: No reset generated when entering the Shutdown mode
Bit 14 nRST_STDBY
0: Reset generated when entering the Standby mode
1: No reset generated when entering the Standby mode
Bit 13 nRST_STOP
0: Reset generated when entering the Stop mode
1: No reset generated when entering the Stop mode
Bits 12:11 BORF_LEV[1:0]: BOR threshold at falling VDD supply
Falling VDD crossings this threshold activates the reset signal.
00: BOR falling level 1 with threshold around 2.0 V
01: BOR falling level 2 with threshold around 2.2 V
10: BOR falling level 3 with threshold around 2.5 V
11: BOR falling level 4 with threshold around 2.8 V

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  |  | PCROP1A_STRT[8:0] |  |  |  |  |  |
|  |  |  |  |  |  |  | rw | rw | rw | rw | rw | rw | rw | rw | rw |
Bits 10:9 BORR_LEV[1:0]: BOR threshold at rising VDD supply
Rising VDD crossings this threshold releases the reset signal.
00: BOR rising level 1 with threshold around 2.1 V
01: BOR rising level 2 with threshold around 2.3 V
10: BOR rising level 3 with threshold around 2.6 V
11: BOR rising level 4 with threshold around 2.9 V
Bit 8 BOR_EN: Brown out reset enable
0: Configurable brown out reset disabled, power-on reset defined by POR/PDR levels
1: Configurable brown out reset enabled, values of BORR_LEV_RISING and
BORF_LEV_FALLING taken into account
Bits 7:0 RDP[7:0]: Read protection level
Note: 0xAA: Level 0, read protection not active
0xCC: Level 2, chip read protection active
Others: Level 1, memories read protection active
3.7.9
FLASH PCROP area A start address register
(FLASH_PCROP1ASR)
Address offset: 0x024
Reset value: 0b0000 0000 0000 0000 0000 000X XXXX XXXX (The option bits are loaded
Access: no wait state when no flash memory operation is on going, word, half-word access
This register applies to single-bank devices and to bank 1 of dual-bank devices.

Bits 8:0 PCROP1A_STRT[8:0]: PCROP1A area start offset (bank 1)
Contains the offset of the first subpage of the PCROP1A area (in bank 1 for dual-bank
Note: The number of effective bits depends on the size of flash memory in the device.
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| PCROP_RDP | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| rs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  |  | PCROP1A_END[8:0] |  |  |  |  |  |
|  |  |  |  |  |  |  | rw | rw | rw | rw | rw | rw | rw | rw | rw |
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  | WRP1A_END[6:0] |  |  |  |  |
|  |  |  |  |  |  |  |  |  | rw | rw | rw | rw | rw | rw | rw |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  | WRP1A_STRT[6:0] |  |  |  |  |
|  |  |  |  |  |  |  |  |  | rw | rw | rw | rw | rw | rw | rw |
3.7.10
FLASH PCROP area A end address register
(FLASH_PCROP1AER)
Address offset: 0x028
Reset value: 0bX000 0000 0000 0000 0000 000X XXXX XXXX (The option bits are loaded
Access: no wait state when no flash memory operation is on going, word, half-word access.
PCROP_RDP bit can be accessed with byte access

Bit 31 PCROP_RDP: PCROP area erase upon RDP level regression
This bit determines whether the PCROP area (and the totality of the PCROP area boundary
pages) is erased by the mass erase triggered by the RDP level regression from Level 1 to
Level 0:
0: Not erased
1: Erased
The software can only set this bit. It is automatically reset upon mass erase following the
RDP regression from Level 1 to Level 0.
Bits 30:9 Reserved, must be kept at reset value.
Bits 8:0 PCROP1A_END[8:0]: PCROP1A area end offset (bank 1)
Contains the offset of the last subpage of the PCROP1A area (in bank 1 for dual-bank
Note: The number of effective bits depends on the size of flash memory in the device.
3.7.11
FLASH WRP area A address register (FLASH_WRP1AR)
Address offset: 0x02C
Reset value: 0x00XX 00XX (The option bits are loaded with values from flash memory at
power-on reset release.)
Access: no wait state when no flash memory operation is on going, word, half-word and byte
access.

113

3.7.12
FLASH WRP area B address register (FLASH_WRP1BR)
Address offset: 0x030
Reset value: 0b0000 0000 0XXX XXXX 0000 0000 0XXX XXXX (The option bits are loaded
Access: no wait state when no flash memory operation is on going, word, half-word and byte
access.

Bits 31:23 Reserved, must be kept at reset value.
Bits 22:16 WRP1A_END[6:0]: WRP area A end offset (bank 1)
This bitfield contains the offset of the last page of the WRP area A (in bank 1 for dual-bank
Note: The number of effective bits depends on the size of flash memory in the device.
Bits 15:7 Reserved, must be kept at reset value.
Bits 6:0 WRP1A_STRT[6:0]: WRP area A start offset (bank 1)
This bitfield contains the offset of the first page of the WRP area A (in bank 1 for dual-bank
Note: The number of effective bits depends on the size of flash memory in the device.
31
30
29
28
27
26
25
24
23
22
21
20
19
18
17
16
WRP1B_END[6:0]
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
3
2
1
0
WRP1B_STRT[6:0]
Bits 31:23 Reserved, must be kept at reset value.
Bits 22:16 WRP1B_END[6:0]: WRP area B end offset (bank 1)
This bitfield contains the offset of the last page of the WRP area B (in bank 1 for dual-bank
Note: The number of effective bits depends on the size of flash memory in the device.
Bits 15:7 Reserved, must be kept at reset value.
Bits 6:0 WRP1B_STRT[6:0]: WRP area B start offset (bank 1)
This bitfield contains the offset of the first page of the WRP area B (in bank 1 for dual-bank
Note: The number of effective bits depends on the size of flash memory in the device.

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  |  | PCROP1B_STRT[8:0] |  |  |  |  |  |
|  |  |  |  |  |  |  | rw | rw | rw | rw | rw | rw | rw | rw | rw |
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  |  | PCROP1B_END[8:0] |  |  |  |  |  |
|  |  |  |  |  |  |  | rw | rw | rw | rw | rw | rw | rw | rw | rw |
3.7.13
FLASH PCROP area B start address register
(FLASH_PCROP1BSR)
Address offset: 0x034
Reset value: 0b0000 0000 0000 0000 0000 000X XXXX XXXX (The option bits are loaded
Access: no wait state when no flash memory operation is on going, word, half-word access

Bits 8:0 PCROP1B_STRT[8:0]: PCROP1B area start offset (bank 1)
Contains the offset of the first subpage of the PCROP1B area (in bank 1 for dual-bank
devices)
Note: The number of effective bits depends on the size of flash memory in the device.
3.7.14
FLASH PCROP area B end address register
(FLASH_PCROP1BER)
Address offset: 0x038
Reset value: 0b0000 0000 0000 0000 0000 000X XXXX XXXX (The option bits are loaded
Access: no wait state when no flash memory operation is on going, word, half-word access

Bits 8:0 PCROP1B_END[8:0]: PCROP1B area end offset (bank 1)
Contains the offset of the last subpage of the PCROP1B area (in bank 1 for dual-bank
Note: The number of effective bits depends on the size of flash memory in the device.
113
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  |  | PCROP2A_STRT[8:0] |  |  |  |  |  |
|  |  |  |  |  |  |  | rw | rw | rw | rw | rw | rw | rw | rw | rw |
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  |  | PCROP2A_END[8:0] |  |  |  |  |  |
|  |  |  |  |  |  |  | rw | rw | rw | rw | rw | rw | rw | rw | rw |
3.7.15
FLASH PCROP2 area A start address register
(FLASH_PCROP2ASR)
Address offset: 0x044
Reset value: 0b0000 0000 0000 0000 0000 000X XXXX XXXX (The option bits are loaded
Access: no wait state when no flash memory operation is on going, word, half-word access

Bits 8:0 PCROP2A_STRT[8:0]: PCROP2A area start offset, bank 2
Contains the offset of the first subpage of the PCROP2A area in bank 2.
Note: The number of effective bits depends on the size of flash memory in the device.
3.7.16
FLASH PCROP2 area A end address register
(FLASH_PCROP2AER)
Address offset: 0x048
Reset value: 0bX000 0000 0000 0000 0000 000X XXXX XXXX (The option bits are loaded
Access: no wait state when no flash memory operation is on going, word, half-word access.
PCROP_RDP bit can be accessed with byte access

Bits 8:0 PCROP2A_END[8:0]: PCROP2A area end offset, bank 2
Contains the offset of the last subpage of the PCROP2A area in bank 2.
Note: The number of effective bits depends on the size of flash memory in the device.

### RM0454 (G0x0): FLASH option byte description (ch.3.4, pp.63-68)
> ST RM0454 Rev 5

85
Check that the busy flag of the bank to erase (BSY1 or BSY2) in the FLASH status
register (FLASH_SR) is low (no erase/programming in progress).
Set up the page erase, by setting the PER, PSB, and BKER bitfileds of the FLASH
control register (FLASH_CR).
Trigger the erase operation by setting the STRT bit of the FLASH control register
(FLASH_CR). This sets the corresponding busy flag BSY1 or BSY2.
The erase operation is completed when the corresponding busy flag (BSY1 or BSY2) is
back to low. The EOP interrupt can be used to indicate that event to the application
software.
Reading while bank erasing
To erase a bank while executing the code in the other bank, proceed as follows:
Check that the busy flag of the bank to erase (BSY1 or BSY2) in the FLASH status
register (FLASH_SR) is low (no erase/programming in progress).
Set the mass-erasure bit of the bank to erase (MER1 or MER2) in the FLASH control
register (FLASH_CR).
Trigger the erase operation by setting the STRT bit of the FLASH control register
(FLASH_CR). This sets the corresponding busy flag BSY1 or BSY2.
The erase operation is completed when the corresponding busy flag (BSY1 or BSY2) is
back to low. The EOP interrupt can be used to indicate that event to the application
software.
Reading while programming
To program a bank while executing the code in the other bank, proceed as follows:
Check that the busy flag of the bank to program (BSY1 or BSY2) in the FLASH status
register (FLASH_SR) is low (no erase/programming in progress).
Set the PG bit of the FLASH control register (FLASH_CR).
Write a word at a desired address within the bank to program. This sets the
corresponding busy flag (BSY1 or BSY2).
4.
When the corresponding busy flag (BSY1 or BSY2) is back to low an there is more data
to write, go to the step 3
The word write operation is completed when the corresponding busy flag (BSY1 or BSY2) is
back to low. The EOP interrupt can be used to indicate that event to the application
software.
3.4
FLASH option bytes
3.4.1
FLASH option byte description
The option bytes are configured by the end user depending on the application requirements.
As a configuration example, the watchdog may be selected in hardware or software mode
(refer to Section 3.4.2: FLASH option byte programming).
A double word is split up in option bytes as indicated in Table 11.

| 63-56 | 55-48 | 47-40 | 39-32 | 31-24 | 23-16 | 15 -8 | 7-0 |
|---|---|---|---|---|---|---|---|
| Complemented option byte 3 | Complemented option byte 2 | Complemented option byte 1 | Complemented option byte 0 | Option byte 3 | Option byte 2 | Option byte 1 | Option byte 0 |

Table 11. Option byte format
The organization of these bytes in the information block is shown in Table 12 (superset for
single-bank and dual-bank devices). The option bytes can be read from the Flash memory
locations listed in Table 12 or from the Option byte registers:
FLASH option register (FLASH_OPTR)
FLASH WRP area A address register (FLASH_WRP1AR)
FLASH WRP area B address register (FLASH_WRP1BR)
FLASH WRP2 area A address register (FLASH_WRP2AR)
FLASH WRP2 area B address register (FLASH_WRP2BR)

Table 12. Organization of option bytes
Address(1)
31
30
29
28
27
26
25
24
23
22
21
20
19
18
17
16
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
3
2
1
0
0x1FFF7800
RDP
nBOOT0
nBOOT1
IWDG_SW
WWDG_SW
nRST_STOP
nBOOT_SEL
IWDG_STBY
DUAL_BANK
IWDG_STOP
nRST_STDBY
nSWAP_BANK
RAM_PARITY_CHECK
0x1FFF7808
-
0x1FFF7840
0x1FFF7818
WRP1A_END
WRP1A_STRT
0x1FFF7820
WRP1B_END
WRP1B_STRT
0x1FFF7848
WRP2A_END
WRP2A_STRT
0x1FFF7850
WRP2B_END
WRP2B_STRT
The upper 32-bits of the double-word address contain the inverted data from the lower 32 bits.
User and read protection option bytes
Flash memory address: 0x1FFF 7800
Reset value: 0xDFFF E1AA (ST production value)

31
30
29
28
27
26
25
24
23
22
21
20
19
18
17
16
RAM_P
nBOOT
DUAL_
nSWAP
WWDG
IWDG
IWGD
_STDB
n
BOOT0
n
BOOT1
_SEL
ARITY
_CHEC
BANK
_BANK
_SW
IWDG
_STOP
_SW
Y
K
| Res. | nRST_ STDBY | nRST_ STOP | Res. | Res. | Res. | Res. | Res. | RDP[7:0] |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  | r | r |  |  |  |  |  | r | r | r | r | r | r | r | r |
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
3
2
1
0
Bits 31:27 Reserved, must be kept at reset value.
Bit 26 nBOOT0: nBOOT0 option bit
0: nBOOT0 = 0
1: nBOOT0 = 1
Bit 25 nBOOT1: Boot configuration
Together with the BOOT0 pin or option bit nBOOT0 (depending on nBOOT_SEL option bit
configuration), this bit selects boot mode from the Main Flash memory, SRAM or the
System memory. Refer to Section 2.5: Boot configuration.
Bit 24 nBOOT_SEL: BOOT0 signal source selection
This option bit defines the source of the BOOT0 signal.
0: BOOT0 pin (legacy mode)
1: nBOOT0 option bit
Bit 23 Reserved, must be kept at reset value.
Bit 22 RAM_PARITY_CHECK: SRAM parity check control enable
0: Enable
1: Disable
Bit 21 DUAL_BANK: Dual-bank on 512 Kbytes Flash memory devices
0: 512 Kbytes single-bank Flash memory, contiguous addresses in Bank 1
1: 512 Kbytes dual-bank Flash memory, Refer to Table 9
Bit 20 nSWAP_BANK: Empty check boot configuration
This bit selects the bank that is the subject of empty check upon boot.
0: Bank 1
1: Bank 2
This bit pertains to dual-bank devices only. In single-bank devices, it is reserved.
Bit 19 WWDG_SW: Window watchdog selection
0: Hardware window watchdog
1: Software window watchdog
Bit 18 IWDG_STDBY: Independent watchdog counter freeze in Standby mode
0: Independent watchdog counter is frozen in Standby mode
1: Independent watchdog counter is running in Standby mode
Bit 17 IWDG_STOP: Independent watchdog counter freeze in Stop mode
0: Independent watchdog counter is frozen in Stop mode
1: Independent watchdog counter is running in Stop mode
Bit 16 IDWG_SW: Independent watchdog selection
0: Hardware independent watchdog
1: Software independent watchdog
Bit 15 Reserved, must be kept at reset value.
Bit 14 nRST_STDBY
0: Reset generated when entering the Standby mode
1: No reset generate when entering the Standby mode
85
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  | WRP1B_END[6:0] |  |  |  |  |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  | WRP1B_STRT[6:0] |  |  |  |  |
Bit 13 nRST_STOP
0: Reset generated when entering the Stop mode
1: No reset generated when entering the Stop mode
Bits 12:8 Reserved, must be kept at reset value.
Bits 7:0 RDP[7:0]: Read protection level
0xAA: Level 0, read protection not active
0xCC: Level 2, chip read protection active
Others: Level 1, memories read protection active
WRP1A address option bytes
Flash memory address: 0x1FFF 7818
Reset value: 0x0000 00FF (ST production value)

31
30
29
28
27
26
25
24
23
22
21
20
19
18
17
16
WRP1A_END[6:0]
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
3
2
1
0
WRP1A_STRT[6:0]

Bits 31:23 Reserved, must be kept at reset value.
Bits 22:16 WRP1A_END[6:0]: WRP area A end offset (Bank 1)
WRP1A_END contains the offset of the last page of the WRP area A (in Bank 1 for dual-
bank devices).
Note: Values corresponding to addresses outside the Main memory are not allowed.
Bits 15:7 Reserved, must be kept at reset value.
Bits 6:0 WRP1A_STRT[6:0]: WRP area A start offset (Bank 1)
WRP1A_STRT contains the offset of the first page of the WRP area A (in Bank 1 for dual-
bank devices).
Note: Values corresponding to addresses outside the Main memory are not allowed.
WRP1B address option bytes
Flash memory address: 0x1FFF 7820
Reset value: 0x0000 00FF (ST production value)

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  | WRP2A_END[6:0] |  |  |  |  |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  | WRP2A_STRT[6:0] |  |  |  |  |
| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  | WRP2B_END[6:0] |  |  |  |  |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  | WRP2B_STRT[6:0] |  |  |  |  |

Bits 31:23 Reserved, must be kept at reset value.
Bits 22:16 WRP1B_END[6:0]: WRP area B end offset (Bank 1)
WRP1B_END contains the offset of the last page of the WRP area B (in Bank 1 for dual-
bank devices).
Note: Values corresponding to addresses outside the Main memory are not allowed.
Bits 15:7 Reserved, must be kept at reset value.
Bits 6:0 WRP1B_STRT[6:0]: WRP area B start offset (Bank 1)
WRP1B_STRT contains the offset of the first page of the WRP area B (in Bank 1 for dual-
bank devices).
Note: Values corresponding to addresses outside the Main memory are not allowed.
WRP2A address option bytes
Flash memory address: 0x1FFF 7848
Reset value: 0x0000 00FF (ST production value)

Bits 31:23 Reserved, must be kept at reset value.
Bits 22:16 WRP2A_END[6:0]: WRP area A end offset, Bank 2
WRP2A_END contains the offset of the last page of the WRP area A in Bank 2 of dual-bank
devices.
Note: Values corresponding to addresses outside the Main memory are not allowed.
Bits 15:7 Reserved, must be kept at reset value.
Bits 6:0 WRP2A_STRT[6:0]: WRP area A start offset, Bank 2
WRP2A_STRT contains the offset of the first page of the WRP area A in BAnk 2 of dual-
bank devices.
Note: Values corresponding to addresses outside the Main memory are not allowed.
WRP2B address option bytes
Flash memory address: 0x1FFF 7850
Reset value: 0x0000 00FF (ST production value)

85

3.4.2
FLASH option byte programming
After reset, the options related bits of the FLASH control register (FLASH_CR) are write-
protected. To run any operation on the option bytes page, the option lock bit OPTLOCK of
the FLASH control register (FLASH_CR) must be cleared. The following sequence is used
to unlock this register:
Unlock the FLASH_CR with the LOCK clearing sequence (refer to Unlocking the Flash
memory)
Write OPTKEY1=0x08192A3B of the FLASH option key register (FLASH_OPTKEYR)
Write OPTKEY2=0x4C5D6E7F of the FLASH option key register (FLASH_OPTKEYR)
Any wrong sequence locks up the Flash memory option registers until the next system
reset. In the case of a wrong key sequence, a bus error is detected and a Hard Fault
interrupt is generated.
The user options can be protected against unwanted erase/program operations by setting
the OPTLOCK bit by software.
Note:
If LOCK is set by software, OPTLOCK is automatically set as well.
Modifying user options
The option bytes are programmed differently from a Main memory user address.
To modify the value of user options, follow the procedure below:
Clear OPTLOCK option lock bit with the clearing sequence described above
Write the desired values in the FLASH option registers.
Check that no Flash memory operation is ongoing, by checking the BSY1 bit of the
FLASH status register (FLASH_SR)..
4.
Set the Options Start bit OPTSTRT of the FLASH control register (FLASH_CR).
5.
Wait for the BSY1 bit to be cleared.
Note:
Any modification of the value of one option is automatically performed by erasing user
option byte pages first, and then programming all the option bytes with the values contained
in the Flash memory option registers.
The complementary values are automatically computed and written into the complemented
option bytes upon setting the OPTSTRT bit.
Caution:
Upon an option byte programming failure (for any reason, such as loss of power or a reset
during the option byte change sequence), the mismatch values of the option bytes are
Bits 31:23 Reserved, must be kept at reset value.
Bits 22:16 WRP2B_END[6:0]: WRP area B end offset, Bank 2
WRP2B_END contains the offset of the last page of the WRP area B in Bank 2 of dual-bank
devices.
Note: Values corresponding to addresses outside the Main memory are not allowed.
Bits 15:7 Reserved, must be kept at reset value.
Bits 6:0 WRP2B_STRT[6:0]: WRP area B start offset
WRP2B_STRT contains the offset of the first page of the WRP area B in Bank 2 of dual-
bank devices.
Note: Values corresponding to addresses outside the Main memory are not allowed.

### RM0454 (G0x0): FLASH option key + OPTR registers (ch.3.7, pp.80-85)
> ST RM0454 Rev 5

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |  | RAM |  |  |  |  |  |  |
| Res. | Res. | Res. | Res. | Res. | n BOOT0 | n BOOT1 | nBOOT _SEL | Res. | _ PARITY _ | DUAL_ BANK | SWAP _BANK | WWDG _SW | IWGD _ STDBY | IWDG _STOP | IWDG _SW |
|  |  |  |  |  |  |  |  |  | CHECK |  |  |  |  |  |  |
|  |  |  |  |  | rw | rw | rw |  | rw | rw | rw | rw | rw | rw | rw |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | nRST_ STDBY | nRST_ STOP | Res. | Res. | Res. | Res. | Res. |  |  |  | RDP[7:0] |  |  |  |  |
|  | rw | rw |  |  |  |  |  | rw | rw | rw | rw | rw | rw | rw | rw |
3.7.7
FLASH ECC register 2 (FLASH_ECCR2)
Address offset: 0x01C
Reset value: 0x0000 0000
Access: no wait state when no Flash memory operation is on going, word, half-word and
byte access
This register applies to Bank 2 of dual-bank products.

Bit 31 ECCD: ECC detection
Set by hardware when two ECC errors have been detected. When this bit is set, a NMI is
generated.
Cleared by writing 1.
Bit 30 ECCC: ECC correction
Set by hardware when one ECC error has been detected and corrected. An interrupt is
generated if ECCIE is set.
Cleared by writing 1.
Bits 29:25 Reserved, must be kept at reset value.
Bit 24 ECCCIE: ECC correction interrupt enable
0: ECCC interrupt disabled
1: ECCC interrupt enabled
Bits 23:21 Reserved, must be kept at reset value.
Bit 20 SYSF_ECC: System Flash memory ECC fail
This bit indicates that the ECC error correction or double ECC error detection is located in
the system Flash memory.
Bits 19:14 Reserved, must be kept at reset value.
Bits 13:0 ADDR_ECC[13:0]: ECC fail double-word address offset
 In case of ECC error or ECC correction detected, this bitfield contains double-word offset
(multiple of 64 bits) to Main Flash memory.
3.7.8
FLASH option register (FLASH_OPTR)
Address offset: 0x020
Reset value: 0b1101 1XXX 1X1X XXXX 1XX0 0001 XXXX XXXX (The option bits are
loaded with values from Flash memory at power-on reset release.)
Access: no wait state when no Flash memory operation is on going, word, half-word and
byte access
85
Bits 31:27 Reserved, must be kept at reset value.
Bit 26 nBOOT0: nBOOT0 option bit
0: nBOOT0=0
1: nBOOT0=1
Bit 25 nBOOT1: Boot configuration
Together with the BOOT0 pin or option bit nBOOT0 (depending on nBOOT_SEL option bit
configuration), this bit selects boot mode from the Main Flash memory, SRAM or the
System memory. Refer to Section 2.5: Boot configuration
Bit 24 nBOOT_SEL
0: BOOT0 signal is defined by BOOT0 pin value (legacy mode)
1: BOOT0 signal is defined by nBOOT0 option bit
Bit 23 Reserved, must be kept at reset value.
Bit 22 RAM_PARITY_CHECK: SRAM parity check  control
0: SRAM parity check enable
1: SRAM parity check disable
Bit 21 DUAL_BANK: Dual-bank on 512 Kbytes or 256 Kbytes Flash memory devices
0: 256 Kbytes/512 Kbytes single-bank Flash memory, contiguous addresses in Bank 1
1: 256 Kbytes/512 Kbytes dual-bank Flash memory, Refer to Table 9
Bit 20 nSWAP_BANK: Empty check boot configuration
This bit selects the bank that is the subject of empty check upon boot.
0: Bank 1
1: Bank 2
Bit 19 WWDG_SW: Window watchdog selection
0: Hardware window watchdog
1: Software window watchdog
Bit 18 IWDG_STDBY: Independent watchdog counter freeze in Standby mode
0: Independent watchdog counter is frozen in Standby mode
1: Independent watchdog counter is running in Standby mode
Bit 17 IWDG_STOP: Independent watchdog counter freeze in Stop mode
0: Independent watchdog counter is frozen in Stop mode
1: Independent watchdog counter is running in Stop mode
Bit 16 IDWG_SW: Independent watchdog selection
0: Hardware independent watchdog
1: Software independent watchdog
Bit 15 Reserved, must be kept at reset value.
Bit 14 nRST_STDBY
0: Reset generated when entering the Standby mode
1: No reset generated when entering the Standby mode
Bit 13 nRST_STOP
0: Reset generated when entering the Stop mode
1: No reset generated when entering the Stop mode

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  | WRP1B_END[6:0] |  |  |  |  |
|  |  |  |  |  |  |  |  | rw | rw | rw | rw | rw | rw | rw | rw |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  | WRP1B_STRT[6:0] |  |  |  |  |
|  |  |  |  |  |  |  |  | rw | rw | rw | rw | rw | rw | rw | rw |
Bits 12:8 Reserved, must be kept at reset value.
Bits 7:0 RDP[7:0]: Read protection level
Note: 0xAA: Level 0, read protection not active
0xCC: Level 2, chip read protection active
Others: Level 1, memories read protection active
3.7.9
FLASH WRP area A address register (FLASH_WRP1AR)
Address offset: 0x02C
Reset value: 0x00XX 00XX (The option bits are loaded with values from Flash memory at
power-on reset release.)
Access: no wait state when no Flash memory operation is on going, word, half-word and
byte access.

31
30
29
28
27
26
25
24
23
22
21
20
19
18
17
16
WRP1A_END[6:0]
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
3
2
1
0
WRP1A_STRT[6:0]
Bits 31:23 Reserved, must be kept at reset value.
Bits 22:16 WRP1A_END[6:0]: WRP area A end offset (Bank 1)
This bitfield contains the offset of the last page of the WRP area A (in Bank 1 for dual-bank
devices).(1)
Bits 15:6 Reserved, must be kept at reset value.
Bits 6:0 WRP1A_STRT[6:0]: WRP area A start offset (Bank 1)
This bitfield contains the offset of the first page of the WRP area A (in Bank 1 for dual-bank
devices).(1)
1.
The number of effective bits depends on the size of Flash memory in the device.
3.7.10
FLASH WRP area B address register (FLASH_WRP1BR)
Address offset: 0x030
Reset value: 0b0000 0000 0XXX XXXX 0000 0000 0XXX XXXX (The option bits are loaded
with values from Flash memory at power-on reset release.)
Access: no wait state when no Flash memory operation is on going, word, half-word and
byte access.

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  | WRP2A_END[6:0] |  |  |  |  |
|  |  |  |  |  |  |  |  |  | rw | rw | rw | rw | rw | rw | rw |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |  |  | WRP2A_STRT[6:0] |  |  |  |  |
|  |  |  |  |  |  |  |  |  | rw | rw | rw | rw | rw | rw | rw |

Bits 31:23 Reserved, must be kept at reset value.
Bits 22:16 WRP1B_END[6:0]: WRP area B end offset (Bank 1)
This bitfield contains the offset of the last page of the WRP area B (in Bank 1 for dual-bank
devices).(1)
Bits 15:7 Reserved, must be kept at reset value.
Bits 6:0 WRP1B_STRT[6:0]: WRP area B start offset (Bank 1)
This bitfield contains the offset of the first page of the WRP area B (in Bank 1 for dual-bank
devices).(1)
1.
The number of effective bits depends on the size of Flash memory in the device.

3.7.11
FLASH WRP2 area A address register (FLASH_WRP2AR)
Address offset: 0x04C
Reset value: 0b0000 0000 0XXX XXXX 0000 0000 0XXX XXXX (The option bits are loaded
with values from Flash memory at power-on reset release.)
Access: no wait state when no Flash memory operation is on going, word, half-word and
byte access.

Bits 31:23 Reserved, must be kept at reset value.
Bits 22:16 WRP2A_END[6:0]: WRP area A end offset, Bank 2
This bitfield contains the offset of the last page of the WRP area A in Bank 2.(1)
Bits 15:7 Reserved, must be kept at reset value.
Bits 6:0 WRP2A_STRT[6:0]: WRP area A start offset, Bank 2
This bitfield contains the offset of the first page of the WRP area A in Bank 2.(1)
1.
The number of effective bits depends on the size of Flash memory in the device.
85
3.7.12
FLASH WRP2 area B address register (FLASH_WRP2BR)
Address offset: 0x050
Reset value: 0b0000 0000 0XXX XXXX 0000 0000 0XXX XXXX (The option bits are loaded
with values from Flash memory at power-on reset release.)
Access: no wait state when no Flash memory operation is on going, word, half-word and
byte access.

31
30
29
28
27
26
25
24
23
22
21
20
19
18
17
16
WRP2B_END[6:0]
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
3
2
1
0
WRP2B_STRT[6:0]
Bits 31:23 Reserved, must be kept at reset value.
Bits 22:16 WRP2B_END[6:0]: WRP area B end offset, Bank 2
This bitfield contains the offset of the last page of the WRP area B in Bank 2.(1)
Bits 15:7 Reserved, must be kept at reset value.
Bits 6:0 WRP2B_STRT[6:0]: WRP area B start offset, Bank 2
This bitfield contains the offset of the first page of the WRP area B in Bank 2.(1)
1.
The number of effective bits depends on the size of Flash memory in the device.

| Offset | Register | 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0x000 | FLASH_ACR | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | EMPTY | Res. | Res. | Res. | Res. | ICRST | Res. | ICEN | PRFTEN | Res. | Res. | Res. | Res. | Res. | LATENCY [2:0] |  |  |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | X |  |  |  |  | 0 |  | 1 | 0 |  |  |  |  |  | 0 | 0 | 0 |
| 0x004 | Reserved | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0x008 | FLASH_KEYR | KEYR[31:0] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Reset value | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x00C | FLASH_OPT KEYR | OPTKEY[31:0] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Reset value | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x010 | FLASH_SR | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | CFGBSY | BSY2 | BSY1 | OPTVERR | Res. | Res. | Res. | Res. | Res. | FASTERR | MISERR | PGSERR | SIZERR | PGAERR | WRPERR | PROGERR | Res. | OPERR | EOP |
|  | Reset value |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 | 0 | 0 | X |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  | 0 | 0 |
| 0x014 | FLASH_CR | LOCK | OPTLOCK | Res. | Res. | OBL_LAUNCH | Res. | ERRIE | EOPIE | Res. | Res. | Res. | Res. | Res. | FSTPG | OPTSTRT | STRT | MER2 | Res. | BKER | PNB[9:0] |  |  |  |  |  |  |  |  |  | MER1 | PER | PG |
|  | Reset value | 1 | 1 |  |  | 0 |  | 0 | 0 |  |  |  |  |  | 0 | 0 | 0 | 0 |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x018 | FLASH_ECCR | ECCD | ECCC | Res. | Res. | Res. | Res. | Res. | ECCCIE | Res. | Res. | Res. | SYSF_ECC | Res. | Res. | Res. | Res. | Res. | Res. | ADDR_ECC[13:0] |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Reset value | 0 | 0 |  |  |  |  |  | 0 |  |  |  | 0 |  |  |  |  |  |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0x020 | FLASH_OPTR | Res. | Res. | Res. | Res. | Res. | .nBOOT0 | nBOOT1 | nBOOT_SEL | Res. | RAM_PARITY_CHECK | DUAL_BANK | Res. | WWDG_SW | IWDG_STBY | IWDG_STOP | IWDG_SW | Res. | nRST_STDBY | nRST_STOP | Res. | Res. | Res. | Res. | Res. | RDP[7:0] |  |  |  |  |  |  |  |
|  | Reset value |  |  |  |  |  | X | X | X |  | X | X |  | X | X | X | X | X | X | X |  |  |  |  |  | X | X | X | X | X | X | X | X |
| 0x024 - 0x02B | Reserved | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
| 0x02C | FLASH_ WRP1AR | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | WRP1A_END[6:0] |  |  |  |  |  |  | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | WRP1A_STRT[6:0] |  |  |  |  |  |  |
|  | Reset value |  |  |  |  |  |  |  |  |  | X | X | X | X | X | X | X |  |  |  |  |  |  |  |  |  | X | X | X | X | X | X | X |
| 0x030 | FLASH_ WRP1BR | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | WRP1B_END[6:0] |  |  |  |  |  |  | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | WRP1B_STRT[6:0] |  |  |  |  |  |  |
|  | Reset value |  |  |  |  |  |  |  |  |  | X | X | X | X | X | X | X |  |  |  |  |  |  |  |  |  | X | X | X | X | X | X | X |
| 0x04C | FLASH_ WRP2AR | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | WRP2A_END[6:0] |  |  |  |  |  |  | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | WRP2A_STRT[6:0] |  |  |  |  |  |  |
|  | Reset value |  |  |  |  |  |  |  |  |  | X | X | X | X | X | X | X |  |  |  |  |  |  |  |  |  | X | X | X | X | X | X | X |
| 0x050 | FLASH_ WRP2BR | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | WRP2B_END[6:0] |  |  |  |  |  |  | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | WRP2B_STRT[6:0] |  |  |  |  |  |  |
|  | Reset value |  |  |  |  |  |  |  |  |  | X | X | X | X | X | X | X |  |  |  |  |  |  |  |  |  | X | X | X | X | X | X | X |
| 0x034 - 0x07F | Reserved | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. | Res. |
3.7.13
FLASH register map
Table 17. FLASH register map and reset values
Refer to Section 2.2 on page 44 for the register boundary addresses.
85
