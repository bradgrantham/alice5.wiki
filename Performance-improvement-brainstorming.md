More pixel throughput
* what compiler optimizations are likely and possible?
  * elide reads of temps that were immediately previously spilled
  * use the RISC-V ABI - save temps in callers and not callees
* figure out long poles in FPU and pipeline those
* pipeline the main shader core (fetch, decode, execute)
* multiple cores
* SIMD operation
  * vector extension?
  * custom instructions?
  * Use gcc or llvm RISC-V to get vectorization?
* Use llvm as backend to get optimization
* custom instructions to replace long instruction sequences
  * 1D table lookup
  * taylor / newton series iteration
  * texture lookup
  * Are there pairs or phrases of instructions we use frequently that can be reduced? 
  * implement sophisticated instructions with vendor library: sqrt, inv sqrt, tan, sin, cos, atan, exp, log, pow
* hyperthreading (if instruction stalls in long FPU op or texture lookup, bring in other thread of execution)
  * balance number of threads against how long instructions tend to stall
* make slow items explicitly asynchronous
* fuse ops (e.g. pair of instructions that perform 32-bit immediate load)
  * Potentially use C extension (compressed 16-bit operations) and fuse two adjacent 16-bit instructions 
  * https://en.wikichip.org/wiki/macro-operation_fusion#RISC-V

Better area usage (more cores and may allow faster clock)
* share high-area components among cores (FPU, integer divider, texture cache)
* shrink instruction "RAM" size (e.g. can 8K work for most shaders?)
* shrink data RAM size (e.g. can 1K work for most shaders?)
* shared multiport memory for constants (may increase length of paths from core to constant memory?)
* set all dials in Quartus to maximum (and run on a Linode or high-clock system)
* omit FPU denorm operation logic
* 16-bit floating point precision only
* Use C extension (compressed 16-bit operations) to reduce amount of memory used for instructions
  * C provides only integer instructions and control flow.
  * Might bring in a handful of % - 5% was reported for SPECInt2006 but mostly integer...
