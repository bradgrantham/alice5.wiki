Welcome to the earwig_vulkan wiki!

# Make Verilator-generated code thread-safe (so we can run `emu` with threading)

Modify the file `$PREFIX/share/verilator/include/verilated.mk` so that this line:

`CFG_CXXFLAGS_STD_NEWEST = -std=gnu++14`

instead says:

`CFG_CXXFLAGS_STD_NEWEST = -std=c++17`

Lawrence installed Verilator in `$HOME`, so for him `$PREFIX` is `$HOME`.  Brad used the default, so for him `$PREFIX` is `/usr/local/`.

Link to [foo](foo).