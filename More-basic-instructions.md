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

