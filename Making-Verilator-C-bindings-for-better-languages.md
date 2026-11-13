Verilator is strongly tied to the usage of C++ for testing. In order to integrate with alternative languages, it is not always obvious what to do even after defining the interface file. Hopefully this guide will make that process easier.

It's somewhat of a work in progress as I get more familiar with the build system.

## Making the bindings file

- You want to use the `extern "C"` block to define the C interface.
- You need to include the header for your verilated testbench `.h` file.
- Define the handles for the class.

E.g., for my ALU module, this is the skeleton for the bindings file. Note that you pass the pointers to the methods as arguments. They are then `reinterpret_cast`ed to the opaque handle. The full file can be found in the repo.

```c++
#include "../../obj_dir/VALU.h"

extern "C" {
struct VALU_Handle;

// Wraps the constructor
VALU_Handle *VALU_create() {
  return reinterpret_cast<VALU_Handle *>(new VALU());
}

// Wraps the destructor
void VALU_destroy(VALU_Handle *handle) {
  delete reinterpret_cast<VALU *>(handle);
}

// Wraps the eval method
void VALU_eval(VALU_Handle *handle) {
  reinterpret_cast<VALU *>(handle)->eval();
}
}

// Seems to be required for verilator or the runtime will error out
extern double sc_time_stamp() __attribute__((weak));
double sc_time_stamp() { return 0.0; }
```

## Compilation

The verilator command looks something like this. Note the inclusion of the verilator library directory. The `--build` option will run the generated makefile for you.
```
verilator --cc -Wall --trace --build -I"./verilog" \
		-I/opt/homebrew/Cellar/verilator/5.054/share/verilator/include \
		./verilog/ALU.sv
```

Then to compile the bindings:
```
# Makes the .o file. Note that there is no linking here
clang++ -fPIC -c ./tests/bindings/ALU.binding.cpp \
		-I/opt/homebrew/Cellar/verilator/5.054/share/verilator/include \
		-I./obj_dir \
		-o ./obj_dir/VALU.binding.o
# Makes the .a file
ar rcs ./obj_dir/VALU.binding.a ./obj_dir/VALU.binding.o
```

The files you then want to link in the final step are these. At this point, you are free to not use a makefile, if your language has a builtin linking mechanism.
```
  "system:c++",
  "../../obj_dir/verilated_threads.o",
  "../../obj_dir/verilated.o",
  "../../obj_dir/verilated_vcd_c.o",
  "../../obj_dir/VALU.binding.a",
  "../../obj_dir/VALU__ALL.o",
```

Then compile your language and link with them and that's it. You are now emancipated from C++.

## Odin

For linking to Odin specifically, you link the above in a foreign import section:

```odin
foreign import MyVALU {
  "system:c++",
  "../../obj_dir/verilated_threads.o",
  "../../obj_dir/verilated.o",
  "../../obj_dir/verilated_vcd_c.o",
  "../../obj_dir/VALU.binding.a",
  "../../obj_dir/VALU__ALL.o",
}
```

Use a raw pointer:

```odin
VALU :: distinct rawptr
```

Then call as needed:
```odin
alu_inst := VALU_create()
defer VALU_destroy(alu_inst)
VALU_eval(alu_inst)
```