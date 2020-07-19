This page contains information I've learned about ARMv7-M and the STM32F407
board. It's mostly a brain dump and is not intended to be used as documentation,
but more as "fun facts about ARM". Some of the information may be inaccurate,
or even flat out wrong.

# Instruction set

ARMv7-M only supports the Thumb instruction set. Do not compile your code as
AArch32, it will not work. Normally you can switch the instruction sets by
changing bit 0 of the target PC value in BX/BLX instructions: 0 = AArch32,
1 = Thumb. Note that this value is not actually part of the PC register, it's
just how to encode this information in branches.

Interestingly, when you reference function addresses in GCC on ARMv7-M, it
will give you an address with the bottom bit automatically set to 1 so it can
be used for jumps.

# Registers

- R0-R3 are caller-save registers (used for args + return value)
- R4-R8 are callee-save registers
- R9 is a special register, but is usally considered callee-save
- R10-R11 are callee-save registers
- R12-R15 are special registers (IP, SP, LR, PC)

PSR (program status register) is a single 32-bit register similar to EFLAGS on
x86. In docs, sometimes APSR, IPSR, EPSR is used - these are not separate
registers; they are "views" into the PSR register. APSR = PSR[27:31],
IPSR = PSR[0:8], EPSR = PSR[10:15] + PSR[24:26].

- APSR holds the conditional flags (NZCVQ).
- IPSR holds the exception number when an exception occurs.
- EPSR holds the Thumb state (always 1 on ARMv7-M) and exception resume state
(e.g. if a STM instruction is interrupted in the middle of execution, it can
be resumed using state from this register)

PRIMASK, BASEPRI, FAULTMASK, and CONTROL are "global" configuration registers.
The first 3 control exception priority. CONTROL.nPRIV controls execution
privilege (kind of like rings in x86), CONTROL.SPSEL controls which stack
is used.

There are two stacks in ARMv7-M, SP_main and SP_process. These are "banked"
registers, meaning that when you refer to the SP register, it chooses one
of SP_main or SP_process depending on the processor state. The processor
begins execution on SP_main. Exception handlers ("handler mode") always
execute on SP_main. Outside of exception handlers ("thread mode"), the
processor can choose to either execute on SP_main or SP_process by setting
the SPSEL bit in the CONTROL register to 1 (process) or 0 (main). Writes
to this register must be followed by ISB instruction.

# Interrupts/exceptions

With ARM, "interrupts" as you would call them on x86 are known as exceptions.
When you see "interrupt" in ARM documentation, it's more like an IRQ on x86.
On ARMv7-M, there are 512 possible exceptions. The first 16 are "system"
exceptions, i.e. errors, syscalls, etc. The remaining 496 are for external
hardware IRQs.

On ARMv7-M, the exception vector table contains **addresses** of the handlers.
This is different from ARMv7-A, where the exception vector table contains
**instructions** to execute (which are usually branches to the actual handlers).
In other words, on ARMv7-M when you get an exception, `PC = VT[exception]`,
whereas on ARMv7-A, `PC = &VT[exception]`.

When an exception occurs, the processor pushes R0-R3, R12 (IP), R14 (LR), the
current PC, and PSR. Next, it jumps to the exception handler, changes to the
SP_main stack (if not already on it), and updates status registers. IPSR is set
to the exception number. LR is set to a magic value (see below) that can be used
to return to the state before the exception. Note that since R0-R3 and IP are
automatically saved, generally no assembly linkage is required to write exception
handlers; you can point exception handlers directly to C functions.

In AAPCS (the calling convention of ARM), the stack should be 8 byte aligned
upon function entry. Since exceptions can happen at any time, there is a
STKALIGN bit in the CCR register that will make the processor automatically
push a dummy value if the stack is not 8 byte aligned. It remembers whether
it pushed this dummy value by setting bit 9 of the PSR value it saved on
the stack if it pushed the dummy value.

To return from an exception handler, you set PC to a value with the pattern
0xFFFFFFFN. Note that ARM reserves addresses above 0xE0000000, so this
can't be a valid normal program address. In this context, N is 4 bits that
control whether the processor returns to handler/thread mode and main/process
stack. 0b0001 = handler+main, 0b1001 = thread+main, 0b1101 = thread+process.

This is very different from x86, where the original state of the
processor is saved on the handler's stack. On ARMv7-M, the original state of
the processor is saved on the interrupted code's stack.