Our emulator do not support (currently) some features which make sense only in specific hardware setup - e.g. if we do not have keyboard attached to I/O ports it is no use in `KBD` and ports dealing instructions.

On the other hand to make it more useful it allows to extend it with custom code callable with `JMS`
instruction followed by addresses above or equal to `$300`.