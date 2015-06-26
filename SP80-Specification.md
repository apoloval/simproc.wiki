## SP80 Registers

SP80 processor comprises the following registers.

* **PC**, or Program Counter. A 16-bits register that points to the next instruction to be executed. 
* **ST**, or Status register. A 8-bits register comprised by flags that describe the status of the execution. 
* **SP**, or Stack Pointer register. A 16-bits register that points to the top of the runtime stack. 
* **R0** to **R7**. Eight general purpose 8-bits registers. 
* **A0** to **A3**. Four general purpose 16-bits registers specially useful to manage memory addresses. Each A register is backed by a pair of R registers with the following combination.
  * A0 is R0+R1. Leftmost byte of A0 is R0, rightmost byte of A0 is R1.
  * A1 is R2+R3. Leftmost byte of A1 is R2, rightmost byte of A1 is R3.
  * A2 is R4+R5. Leftmost byte of A2 is R4, rightmost byte of A2 is R5.
  * A3 is R6+R7. Leftmost byte of A3 is R6, rightmost byte of A3 is R7.

### Status Register

The status register is comprised by the following flags.

* Bit 0, **flag C**. Carry flag. This is a borrow flag on subtracts.
* Bit 1, **flag Z**. Zero flag. Set to 1 when an arithmetic result is zero.
* Bit 2, **flag N**. Negative flag. Set to a copy of the most significant bit of an arithmetic result.
* Bit 3, **flag V**. Overflow flag. Set in case of two's complement overflow.
* Bit 4.Reserved
* Bit 5.Reserved
* Bit 6.Reserved
* Bit 7, **flag	I**. Interrupt flag. Set when interrupts are enabled.

## SP-80 Instruction Set

### Arithmetic & logic operations

#### ADD

**add Rd, Rs**

| 15| 14| 13| 12| 11| 10|  9|  8|  7|  6|  5|  4|  3|  2|  1|  0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  1|  1|  1|  1|  1|  0|  0|  0|  0|  0|     Rd   ||       Rs ||


Performs an arithmetic addition of the two values stored in Rs and Rd registers and saves the results in Rd. 
