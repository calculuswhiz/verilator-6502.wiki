Verilator is strongly tied to the usage of C++ for testing. In order to integrate with alternative languages, it is not always obvious what to do even after defining the interface file. Hopefully this guide will make that process easier.

It's somewhat of a work in progress as I get more familiar with the build system.

## Making the bindings file

- You want to use the `extern "C"` block to define the C interface.
- You need to include the header for your Verilated testbench `.h` file.
- Define the handles for the class.

E.g., for the ALU module, this is the skeleton for the bindings file. Note that you pass the pointers to the methods as arguments. They are then `reinterpret_cast`ed to the opaque handle. The full file can be found in the repo.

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

This setup is very simple and just wraps the default heap allocator in C++.

### Commonly used Verilator bindings

#### Static functions

There are a lot of these, so add whichever ones you need from the header.

```cpp
#include "verilated.h"

extern "C" {
void Verilated_commandArgs(int argc, char **argv) {
  Verilated::commandArgs(argc, argv);
}

void Verilated_traceEverOn(bool flag) { Verilated::traceEverOn(flag); }
}
```

#### VerilatedContext

If you want to run many test functions at once, it's best to initialize a new context before running.

```cpp
#include "verilated.h"

extern "C" {
struct VerilatedContext_Handle;

VerilatedContext_Handle *VerilatedContext_create() {
  return reinterpret_cast<VerilatedContext_Handle *>(new VerilatedContext());
}

void VerilatedContext_destroy(VerilatedContext_Handle *handle) {
  delete reinterpret_cast<VerilatedContext *>(handle);
}
}
```

#### VerilatedVcdC

If you want to dump to a vcd file. You don't need a `close` function because `destroy` will do that for you.

```cpp
#include "verilated_vcd_c.h"

extern "C" {
struct VerilatedVcdC_Handle;

VerilatedVcdC_Handle *VerilatedVcd_create() {
  return reinterpret_cast<VerilatedVcdC_Handle *>(new VerilatedVcdC());
}

void VerilatedVcd_destroy(VerilatedVcdC_Handle *handle) {
  delete reinterpret_cast<VerilatedVcdC *>(handle);
}

void VerilatedVcd_open(VerilatedVcdC_Handle *handle, const char *fileName) {
  reinterpret_cast<VerilatedVcdC *>(handle)->open(fileName);
}

void VerilatedVcd_dump(VerilatedVcdC_Handle *handle, int timestamp) {
  reinterpret_cast<VerilatedVcdC *>(handle)->dump(timestamp);
}
}
```

### Makefile rules

```make
./obj_dir/VerilatedContext.binding.a:
	clang++ -fPIC -c ./tests/bindings/VerilatedContext.binding.cpp \
		-I/opt/homebrew/Cellar/verilator/5.054/share/verilator/include \
		-I./obj_dir \
		-o ./obj_dir/VerilatedContext.binding.o
	ar rcs ./obj_dir/VerilatedContext.binding.a ./obj_dir/VerilatedContext.binding.o
./obj_dir/VerilatedVcdC.binding.a:
	clang++ -fPIC -c ./tests/bindings/VerilatedVcdC.binding.cpp \
		-I/opt/homebrew/Cellar/verilator/5.054/share/verilator/include \
		-I./obj_dir \
		-o ./obj_dir/VerilatedVcdC.binding.o
	ar rcs ./obj_dir/VerilatedVcdC.binding.a ./obj_dir/VerilatedVcdC.binding.o
./obj_dir/VerilatorStatic.binding.a:
	clang++ -fPIC -c ./tests/bindings/VerilatorStatic.binding.cpp \
		-I/opt/homebrew/Cellar/verilator/5.054/share/verilator/include \
		-I./obj_dir \
		-o ./obj_dir/VerilatorStatic.binding.o
	ar rcs ./obj_dir/VerilatorStatic.binding.a ./obj_dir/VerilatorStatic.binding.o
```

## Compilation

The verilator command looks something like this. Note the inclusion of the verilator library directory. The `--build` option will run the generated makefile for you.
```make
./obj_dir/libALU.a:
	verilator --cc -Wall --trace --build -I"./verilog" \
		-I/opt/homebrew/Cellar/verilator/5.054/share/verilator/include \
		./verilog/ALU.sv
```

Then to compile the bindings:
```make
./obj_dir/VALU.binding.a:
	clang++ -fPIC -c ./tests/bindings/ALU.binding.cpp \
		-I/opt/homebrew/Cellar/verilator/5.054/share/verilator/include \
		-I./obj_dir \
		-o ./obj_dir/VALU.binding.o
	ar rcs ./obj_dir/VALU.binding.a ./obj_dir/VALU.binding.o
```

The files you then want to link in the final step are these. At this point, you are free to not use a makefile, if your language has a builtin linking mechanism.
```
  "system:c++",
  "../../obj_dir/libverilated.a",
  "../../obj_dir/VALU.binding.a",
  "../../obj_dir/libVALU.a",
```

Then compile your language and link with them and that's it. You are now emancipated from C++.

## Odin

Odin packages get their own folders.

### Static function linking

```odin
package Verilated

foreign import VerilatedStatic {"../../../obj_dir/libverilated.a", "../../../obj_dir/VerilatorStatic.binding.a"}

@(default_calling_convention = "c")
foreign VerilatedStatic {
	@(link_name = "Verilated_traceEverOn")
	traceEverOn :: proc(flag: bool) ---
}
```

### VerilatedContext

```odin
package VerilatedContext

foreign import MyVerilatedContext "../../../obj_dir/VerilatedContext.binding.a"

VerilatedContextPtr :: distinct rawptr

@(default_calling_convention = "c")
foreign MyVerilatedContext {
  @(link_name="VerilatedContext_create")
  create :: proc() -> VerilatedContextPtr ---
  @(link_name="VerilatedContext_destroy")
	destroy :: proc(instance: VerilatedContextPtr) ---
}
```

### VerilatedVcdC

```odin
package VerilatedVcdC

ptr :: distinct rawptr

foreign import MyVerilatedVcdC {"system:c++", "../../../obj_dir/libverilated.a"}

@(default_calling_convention = "c")
foreign MyVerilatedVcdC {
	VerilatedVcd_create :: proc() -> ptr ---
	VerilatedVcd_destroy :: proc(instance: ptr) ---

	VerilatedVcd_open :: proc(instance: ptr, fileName: cstring) ---
	VerilatedVcd_dump :: proc(instance: ptr, timestamp: int) ---
}
```

### Example linking for ALU

```odin
package main

import "VerilatedContext"
import "core:c"
import "core:testing"

foreign import MyVALU {"../../obj_dir/VALU.binding.a", "../../obj_dir/libVALU.a"}

VALU :: distinct rawptr

Alu_State :: struct {
	negative: c.char,
	overflow: c.char,
	zero:     c.char,
	carry:    c.char,
	f:        c.char,
}

AluOp :: enum {
	alu_adc = 0x0,
	alu_sbc = 0x1,
	alu_eor = 0x2,
	alu_ora = 0x3,
	alu_and = 0x4,
	alu_inc = 0x5,
	alu_dec = 0x6,
	alu_ror = 0x7,
	alu_rol = 0x8,
	alu_asl = 0x9,
	alu_lsr = 0xa,
	alu_pas = 0xf,
}

@(default_calling_convention = "c")
foreign MyVALU {
	VALU_create :: proc() -> VALU ---
	VALU_eval :: proc(instance: VALU) ---
	VALU_destroy :: proc(instance: VALU) ---

	VALU_get_state :: proc(instance: VALU) -> Alu_State ---
	VALU_set_inputs :: proc(instance: VALU, a: c.int, b: c.int, carryIn: c.int = 0, overflowIn: c.int = 0) ---
	VALU_set_operation :: proc(instance: VALU, operation: AluOp) ---
}

@(test)
test_adc :: proc(t: ^testing.T) {
// New context before testing prevents errors
	verilatorContext := VerilatedContext.create()
	defer VerilatedContext.destroy(verilatorContext)
	
// This simple setup requires heap allocation in C++, so best to destroy when done
	alu_inst := VALU_create()
	defer VALU_destroy(alu_inst)
	alu_state: Alu_State
// ETC...
}
```