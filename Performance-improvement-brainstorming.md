[Current and extrapolated performance and required improvements](https://docs.google.com/spreadsheets/d/1aspuWF_Kz0JoPkPPy_2MGOmbow69j_fzW_CEZoR2EgA/edit?usp=sharing) - A spreadsheet with current clock counts per shader, power-of-two improvements required to reach 5fps, extrapolated performance with high-impact improvements, and power-of-two improvements required to reach 5fps for extrapolated performance.

## More pixel throughput
* ✔ multiple cores (_created 5 cores_)
* implement `fmadd` and used in compiled output etc to free up one temp register
* hyperthreading (if instruction stalls in long FPU op or texture lookup, bring in other thread of execution)
  * balance number of threads against how long instructions tend to stall
* make slow items explicitly asynchronous in code, like texture lookup
* fuse ops (e.g. pair of instructions that perform 32-bit immediate load)
  * Potentially use C extension (compressed 16-bit operations) and fuse two adjacent 16-bit instructions
    * Possibly get 2 instructions per cycle peak
  * Special operations could be decoded and issued as simplified operations, skipping ALU or FPU
    * `and xB, xA, xA` = pure move, skip ALU
    * `fsgnj.s fB, fA, fA` = pure fmove, skip sign operation
    * `fsw fA, B(x0)` = pure move to memory address B, skip EAC (effective address calculation)
    * `flw fB, A(x0)` = pure move from memory address A, skip EAC
    * `addi xB, x0, A` = pure register load from immediate, skip ALU
    * `lw xB, 0(xA)` = pure indirection load through register A
    * Skipping ALU and EAC gains a clock
    * read from a location previously written = move from previous src register to current dest register
  * https://en.wikichip.org/wiki/macro-operation_fusion#RISC-V
* Use llvm as backend to get LLVM optimizations
* pipeline (fetch, decode, execute)
* custom instructions to replace long instruction sequences
  * _This will come at the cost of some area, so could end up reducing number of cores_
  * 1D table lookup with or without interpolation
  * taylor / newton series iteration
  * texture lookup
  * Are there pairs or phrases of instructions we use frequently that can be reduced? 
  * implement math instructions with vendor IP: sqrt, inv sqrt, tan, sin, cos, atan, exp, log, pow
    * Could be a wash for clock cycles but may be able to use less area per core because some RAM used for constant tables

## Better area usage (more cores)
* set all dials in Quartus to maximum (and run on a Linode or high-clock system)
* share high-area components among groups of cores (float ops, integer divider, texture cache)
* SIMD operation
  * Convenient place to pipeline
  * vector extension or custom instructions?
    * If use vector extension, could maybe use gcc or llvm RISC-V to get vectorization, but probably better to do in our compiler
* ✔ shrink instruction "RAM" size - but wetrock and flirt both have > 16K instruction segment (_reduced instruction RAM to 32K_)
* Use C extension (compressed 16-bit operations) to reduce amount of memory used for instructions
  * But C extension provides only integer instructions and control flow.
  * Might bring in a handful of % - 5% was reported for SPECInt2006 but mostly integer...
* shared multiport memory for instruction RAM
  * may need to increase width of instruction RAM so more can be read by one core per clock to decrease contention
* ✔ shrink data RAM size (e.g. can 4K work for most shaders?) (_reduced data RAM to 8K_)
* shared multiport memory for constants (may increase length of paths from core to constant memory?)
* 16-bit floating point precision only (may use same number of LPM modules but could do a little less if some exp and mant inputs are always GND and outputs always discarded).
  * ✔ _reduced mantissa by always clearing and discarding 2 least-significant bits_
  * maybe fewer cycles of latency

## Instruction set and compiler improvement
`emu` reports that `wetrock` requires 14643293783 instructions for a 320 x 180 image.  That's 254224 instructions per pixel on average.
* `wetrock`s assembly has 5886 lines not including library.s
* 1362 are `flw` or `fsw` through `sp`
* 693 are loads from constants (`.Cnnn(x0)`)
* 434 are `jal` to a library routine
* 159 are `flw` or `fsw` to and from variable storage (`.Vnnn(x0)`)

### Possibilities
* use some kind of special notation for loading constants (every use of a constant requires a load)
  * maybe special instruction loads truncated 24-bit float immediate inside the instruction into a float register
    * would need to make sure no precision is lost by truncation
* change instruction set so more registers are available (less spilling)
* ✔ call `fsqrt.s` instead of invoking library function
* combine two instructions that amounted to a move and then an op to the same reg:  
  `fsgnj.s f24, f21, f21         ; r1532 = r10135`  
  `fsgnjn.s f24, f24, f24        ; r1533 = fsgnjn.s r1532 r1532`  
* elide reads of temps that were immediately previously spilled, example from lk.s:  
  `fsw f11, .V11434(x0)          ; (r11434) = r1123`  
  `flw f11, .V11434(x0)          ; r11435 = (r11434)`  
* combine move and store, e.g.  
  `fsgnj.s f11, f10, f10         ; r1677 = r10135`  
  `fsw f11, .V11466(x0)          ; (r11466) = r1677`  
  could be combined into `fsw f10, .V11466(x0)          ; (r11466) = r10135`
* Saw this in wetrock.s:  
  `fsw f11, .V11454(x0)          ; (r11454) = r1675   (save contents of f11)`  
  `fsgnj.s f11, f10, f10         ; r1677 = r10135     (move f10 to f11)`  
  `fsw f11, .V11466(x0)          ; (r11466) = r1677   (save contents of f11 to V11466)`  
  `flw f11, .V11454(x0)          ; r11456 = (r11454)  (restore contents of f11)`  
  could be compressed into `fsw f10, .V11466(x0)          ; (r11466) = r10135`
* Saw this in lk.s: `flw f13, gl_FragCoord+8(x0)   ; r10084 = (r1064)` followed immediately by `flw f13, gl_FragCoord+12(x0)  ; r10085 = (r1064)`
* remove `jal`s to the very next address
  * Saw this in lk.s: `jal x0, block2840` followed immediately by `block2840:`
* Saw  
  `flw f12, .C575(x0)            ; r11358 = constant r575`  
  `flw f13, .V11538(x0)          ; r11540 = (r11538)`  
  `fmul.s f12, f13, f12          ; r10137 = fmul.s r11540 r11358`  
  `flw f13, .C575(x0)            ; r11359 = constant r575`  
  `flw f14, .V11454(x0)          ; r11457 = (r11454)`  
  `fmul.s f13, f14, f13          ; r10138 = fmul.s r11457 r11359`  
  `flw f14, .C575(x0)            ; r11360 = constant r575`  
  `flw f15, .V11466(x0)          ; r11469 = (r11466)`  
  `fmul.s f14, f15, f14          ; r10139 = fmul.s r11469 r11360`  
  `flw f15, .C317(x0)            ; r11242 = constant r317`  
  which loads the float constant 4.0 into three different registers and immediately discards; could compiler swizzle to avoid this?
* Combine adjacent `sp` operations
  * Saw this in lk.s: `addi sp, sp, 8` followed immediately by `addi sp, sp, -28`
* use the RISC-V ABI - save temps in callers and not callees, Callee saves means have to save all temps whether they're being used or not
* inline library functions that have large push and pop cost relative to operation
  * skip push and pop
  * skip math on sp to make stack space

***

* use Altera modules for mult, div, add_sub, and sqrt (_notably could not be compiled with Verilator, so abandoned_)
