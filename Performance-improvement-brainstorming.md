More pixel throughput
* what compiler optimizations are likely and possible?
  * elide reads of temps that were immediately previously spilled (is it any quicker to `mov`?)
    * Saw this in lk.s: `flw f13, gl_FragCoord+8(x0)   ; r10084 = (r1064)` followed immediately by `flw f13, gl_FragCoord+12(x0)  ; r10085 = (r1064)`
  * remove `jal`s to the very next address
    * Saw this in lk.s: `jal x0, block2840` followed immediately by `block2840:`
  * use the RISC-V ABI - save temps in callers and not callees, Callee saves means have to save all temps whether they're being used or not
  * inline library functions that
    * are frequently called 
    * have large push and pop cost relative to operation
* hyperthreading (if instruction stalls in long FPU op or texture lookup, bring in other thread of execution)
  * balance number of threads against how long instructions tend to stall
* make slow items explicitly asynchronous
* fuse ops (e.g. pair of instructions that perform 32-bit immediate load)
  * Potentially use C extension (compressed 16-bit operations) and fuse two adjacent 16-bit instructions
  * special operations could be decoded and issued as simplified operations, skipping ALU or FPU
    * `and xB, xA, xA` = pure move
    * `fsgnj.s fB, fA, fA` = pure fmove
    * `fsw fA, B(x0)` = pure move to memory address B
    * `flw fB, A(x0)` = pure move from memory address A
  * https://en.wikichip.org/wiki/macro-operation_fusion#RISC-V
* multiple cores
* Use llvm as backend to get optimization
* figure out long poles in FPU and pipeline those
* pipeline the main shader core (fetch, decode, execute)
* SIMD operation
  * vector extension?
  * custom instructions?
  * Use gcc or llvm RISC-V to get vectorization
  * _I dunno - if decode and int ALU is already a small percentage of area, this won't help much
* custom instructions to replace long instruction sequences
  * _But this will come at the cost of some area, so could reduce number of cores._
  * 1D table lookup
  * taylor / newton series iteration
  * texture lookup
  * Are there pairs or phrases of instructions we use frequently that can be reduced? 
  * implement sophisticated instructions with vendor library: sqrt, inv sqrt, tan, sin, cos, atan, exp, log, pow

Better area usage (more cores)
* set all dials in Quartus to maximum (and run on a Linode or high-clock system)
* share high-area components among cores (FPU, integer divider, texture cache)
* shrink instruction "RAM" size (e.g. can 8K work for most shaders?)
  * Use C extension (compressed 16-bit operations) to reduce amount of memory used for instructions
    * C provides only integer instructions and control flow.
    * Might bring in a handful of % - 5% was reported for SPECInt2006 but mostly integer...
* shrink data RAM size (e.g. can 1K work for most shaders?)
* shared multiport memory for constants (may increase length of paths from core to constant memory?)
* 16-bit floating point precision only (may use same number of LPM modules but could do a little less if some exp and mant inputs are always GND and outputs always discarded.

***

Done
* use Altera modules for mult, div, add_sub, and sqrt
