sinf()
* Glibc has a venerable and I assume therefore well-tested generic IEEE754 sinf()
  * sysdeps/ieee754/flt-32/s_sinf.c
  * Uses many other functions, presumably to get the precision perfect
  * k_sinf and k_cos provide “core” trig functions, but those also call other functions
* Newlib also has a sinf
  * newlib/newlib/libm/common/sinf.c
  * Calls many other functions
* ARM’s CMSIS has a sinf in their DSP library
  * https://github.com/ARM-software/CMSIS/blob/master/CMSIS/DSP_Lib/Source/FastMathFunctions/arm_cos_f32.c
  * Uses a 256-element lookup table and linear interpolation
