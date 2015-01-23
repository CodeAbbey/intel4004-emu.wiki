Here we list instructions dealing mainly with values of Accumulator and General Registers.

###Assigning values

We already have seen `LDM` and `XCH` instructions. Besides them there are few others used to assign and move values between different registers. Let us summarize:

- `LDM` - loads this value into Accumulator (i.e. `ldm 11`);
- `LD` - loads (copies) value of this register into Accumulator (i.e. `ld r3`);
- `XCH` - exchanges values between Accumulator and register (i.e. `xch r8`);
- `CLC` - clears Carry flag (sets it to `0`);
- `STC` - sets Carry flag (raises it to `1`);
- `CLB` - clears both Carry and Accumulator;
- `FIM` - loads `8-bit` value into pair of registers (i.e. `fim r4 $57` - load `5` to `r4` and `7` to `r5`).

About the `FIM` instruction note that it does not use Accumulator. Also note that we use form `$57` to
represent hexadecimal value (so it is visually easy to split it into two half-bytes).

###Arithmetic instructions

You will see this CPU supports only few kinds of operations - additions, shifts and inversion of bits. Nevertheless we'll soon learn it is enough for any purpose. Note that addition-related instructions are affected and affect by Carry flag often, so we describe Carry-related things in separate page.

Here is the list of arithmetic operations available:

- `ADD` - adds some register (and Carry flag) to Accumulator (i.e. `add r2`);
- `SUB` - subtracts some register (and Carry) from Accumulator (i.e. `sub r3`);
- `IAC` - increments accumulator by 1;
- `DAC` - decrements accumulator by 1;
- `INC` - increments some register (i.e. `inc r12`);
- `CMC` - complements (inverts) Carry;
- `CMA` - complements (inverts) Accumulator;
- `RAL` - shifts (rotates) Accumulator left, moving its highest bit to Carry and Carry itself to lowest bit;
- `RAR` - shifts (rotates) Accumulator right, also through Carry;
- `TCC` - "transfer carry and clear" - moves Carry to Accumulator (highest bits of Acc and Carry itself are cleared).

Addition raises Carry flag if the result is greater than `15`. Increment on accumulator affects Carry in the same way (though `INC` does not change Carry at all).

Subtraction is, really just the form of Addition, but with second operand inverted. This lead to somewhat bewildering behavior - Carry flag is set to 1 after subtraction if the first operand (Accumulator) was greater or equal to second (register) - i.e. no "borrow" occurred. This could be used both for subtraction of long values and for comparing numbers between them.
