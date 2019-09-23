More pixel throughput
* elide reads of temps that were immediately previously spilled
* figure out long poles in FPU and pipeline those
* use the RISC-V ABI - save temps in callers and not callees
* pipeline the main shader core (fetch, decode, execute)
* multiple cores
* SIMD operation
  * vector extension?
  * custom instructions?
  * Use gcc or llvm RISC-V to get vectorization?
* Use llvm as backend to get optimization
* instructions to replace long instruction sequences
  * table lookup
  * taylor / newton series iteration
  * texture lookup
* 16-bit floating point
* hyperthreading (if instruction stalls in long FPU op or texture lookup, bring in other thread of execution) - Yikes!

Better area usage (more cores)
* round-robin high-area components (FPU, integer divider)
* shrink instruction "RAM" size
* shared multiport memory for constants (may increase length of paths from core to constant memory?)
* set all dials in Quartus to maximum (and run on a Linode or high-clock system)