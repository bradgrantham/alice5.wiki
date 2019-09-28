# Compiling with gcc

`~/Downloads/gnu-mcu-eclipse/riscv-none-gcc/8.1.0-2-20181019-0952/bin/riscv-none-embed-gcc -O2 -mabi=ilp32f -march=rv32if -ffast-math -fno-math-errno -S refract.c`

(This will produce fused multiply-adds, which we don't currently implement...)

# Problems with gcc’s assembly output

I've spent some time looking into writing the initial library functions in C.  Here are some issues with the assembly output from gcc.  The worst are from gcc implementing the recommended calling convention.

## Directives
* Lots of directives we don't use, like ".align"
* pseudo-instructions
  * "beqz" -> "beq" with input x0
  * "fge" -> "flt" with registers reversed
  * "ret" -> "jalr x0, ra, 0"
* rounding flag
  * "fcvt.wu.s a5,fa0,rtz"
* In the RISC-V ABI, temporaries are saved by the caller
  * calling convention doesn't pass parameters on the stack
  * Parameters are passed either by value in registers or by address in registers
  * calling convention doesn't return values on the stack
  * one or two floats can be returned in registers
  * larger-sized values (e.g. "struct { float x, y, z; }") stored at passed address.
* I think the pseudo-instructions, directives, and rounding flag stuff is simple enough to handle with regex substitution.  
* We don't save temporaries or any other registers, though, so gcc's output also has to be edited to save and restore clobbered registers.  That's somewhat harder but possible, I think.
* What seems really hard is handling parameter passing and return values.
* For parameters, I could probe which "fa*" registers are used after any given "_[a-z]*" label and before "ret", and patch in some code to load from the stack.
* Return values are a problem.