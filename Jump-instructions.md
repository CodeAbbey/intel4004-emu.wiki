All instructions we have learned previously are intended for "sequential" execution - i.e. in the same order they are written in your source.

However they could not be very useful if CPU have no ability to test some conditions and perform some
choices depending on them.

###Unconditional jumps

Let us at first discuss simple jumps. They test no conditions and work as `goto` operators:

- `JUN` - jumps unconditionally to specified code address

Since it is inconvenient to calculate code addresses manually, we will use labels to mark certain places in our sources and specify them instead of addresses. Note that labels themselves are not instructions (CPU knows nothing about your source). For example:

    ldm 5
    xch r0
    jun skip_few
    ldm 6
    xch r1
    skip_few:
    ldm 7
    xch r2

[Run this](http://www.codeabbey.com/index/wiki/intel-4004-emulator#bGRtIDUKeGNoIHIwCmp1biBza2lwX2ZldwpsZG0gNgp4Y2ggcjEKc2tpcF9mZXc6CmxkbSA3CnhjaCByMg__) to see that values `5` and `7` were stored to `r0` and `r2` but the middle fragment was skipped because of `JUN` instruction. Note that label is just an arbitrary identifier ending with colon.
