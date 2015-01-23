You will see this CPU supports only few kinds of operations - additions, shifts and inversion of bits. Nevertheless we'll soon learn it is enough for any purpose. Note that addition-related instructions are affected and affect by Carry flag often, so we discuss Carry-related things later more verbosely.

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
