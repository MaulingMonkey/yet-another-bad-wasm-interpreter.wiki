### Dev Notes: Implementation nonsense

Operation order footguns.  Note x/y order is inconsistent e.g. here:

> ```text
> instr ::= ...
>        | 0xFC 12:u32 y:elemidx x:tableidx  => table.init x y
>        | 0xFC 14:u32 x:tableidx y:tableidx => table.copy x y
> ```
> 
> <https://webassembly.github.io/spec/core/binary/instructions.html#table-instructions>

LEB is vaguely annoying.

BrTable / Select are vaguely annoying (Vecs in my Instr)

`s33`is *not* a typo.

### Dev Notes:  Cost of implementation

* Decoding: ~6 hours to implement ~2 KLOC
