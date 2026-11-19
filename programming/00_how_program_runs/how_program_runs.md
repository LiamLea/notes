# How Program Runs

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [How Program Runs](#how-program-runs)
    - [Basic](#basic)
      - [1.Memory](#1memory)
        - [(1) Stack](#1-stack)
      - [2.CPU](#2cpu)
        - [(1) Three CPU registers](#1-three-cpu-registers)
        - [(2) What the CPU does, forever](#2-what-the-cpu-does-forever)
    - [How](#how)

<!-- /code_chunk_output -->


### Basic

#### 1.Memory

Code and data never change size, so they sit at one end, while the heap and stack both grow and so start at opposite ends and grow toward each other, letting either one use the free space between them.

* Virtual Memory
```
HIGH  ┌──────────────┐
      │ STACK   ↓    │  grows down (The stack has a fixed maximum size)
      │              │
      │  free space  │  ← shared: whichever needs it takes it
      │              │
      │ HEAP    ↑    │  grows up
      │ data/bss     │  fixed
      │ CODE         │  fixed
LOW   └──────────────┘
```

* **CODE** holds the instructions. Each has an address, for example 0x401126 = first instruction of add.
* **STACK** holds data while functions run.

##### (1) Stack
The stack is a normal memory area. `push`, `pop`, `call` and `ret` use it like a stack at the top (through rsp), while `mov` reads and writes any slot in it directly (usually through rbp).
* `mov` = write
* `push` = move rsp down + write

#### 2.CPU

##### (1) Three CPU registers

| Register | Points into | Meaning |
| :--- | :--- | :--- |
| **rip** | CODE | address of the next instruction to run |
| **rsp** | STACK | the top of the stack |
| **rbp** | STACK | the base of the current function’s area on the stack |

##### (2) What the CPU does, forever

1. Read the instruction at address `rip` in CODE.
1. Move `rip` to the next instruction (next address = this address + this instruction’s size).
1. Do the instruction.

***

### How

* stack (store data)
```
Address │ Value          │ Meaning                     │ Pointer
────────┼────────────────┼─────────────────────────────┼──────────
9b08    │ 0x7ffff7c2a1ca │ return address (to startup) │            ┐
9b00    │ 9ba0           │ saved base                  │            │ main's
9afc    │ 0x11111111     │ x                           │            │ area
9af8    │ 0x22222222     │ y                           │            │
9af0    │                │ (empty)                     │            ┘
9ae8    │ 0x401165       │ return address (to main)    │            ┐
9ae0    │ 9b00           │ saved base                  │ rbp, rsp   │ add's
9adc    │ 0x33333333     │ sum                         │            │ area
9acc    │ 0x11111111     │ a                           │            │
9ac8    │ 0x22222222     │ b                           │            ┘
```

**Start:** the startup code has just called `main`, so `rsp = 9b08` and `rbp = 9ba0`. Stack addresses are shortened to their last 4 digits (`9b00` = `0x7fffffff9b00`).

* `rip` is pushed by `call`, every time
    * Why: the CPU is about to jump away, so it saves rip to know where to come back to
* `rbp` is pushed at the start of a function
    * Why: the function is about to set rbp to its own base (i.e. create the stack of the function to store local variables and etc.)

* cpu read **CODE** to process

| Step | C line | rip (CODE) | Instruction | What happens | rsp | rbp |
|---|---|---|---|---|---|---|
| 1 | `int main(void) {` | `0x401140` | `push rbp` | save the old base: STACK[9b00] ← `9ba0` | 9b00 | 9ba0 |
| 2 | 〃 | `0x401141` | `mov rbp, rsp` | main's base = 9b00 | 9b00 | **9b00** |
| 3 | 〃 | `0x401144` | `sub rsp, 0x10` | make 16 bytes of room | **9af0** | 9b00 |
| 4 | `int x = 0x11111111;` | `0x401148` | `mov [rbp-0x4], 0x11111111` | STACK[9afc] ← x | 9af0 | 9b00 |
| 5 | `int y = 0x22222222;` | `0x40114f` | `mov [rbp-0x8], 0x22222222` | STACK[9af8] ← y | 9af0 | 9b00 |
| 6 | `int r = add(x, y);` | `0x401156` | `mov edx, [rbp-0x8]` | edx ← y = `0x22222222` | 9af0 | 9b00 |
| 7 | 〃 | `0x401159` | `mov eax, [rbp-0x4]` | eax ← x = `0x11111111` | 9af0 | 9b00 |
| 8 | 〃 | `0x40115c` | `mov esi, edx` | argument 2 = `0x22222222` | 9af0 | 9b00 |
| 9 | 〃 | `0x40115e` | `mov edi, eax` | argument 1 = `0x11111111` | 9af0 | 9b00 |
| **10** | 〃 | `0x401160` | **`call 0x401126`** | STACK[9ae8] ← **`0x401165`**, rip ← **0x401126** 🔀 jump into add | **9ae8** | 9b00 |
| 11 | `int add(int a, int b) {` | `0x401126` | `push rbp` | save main's base: STACK[9ae0] ← `9b00` | **9ae0** | 9b00 |
| 12 | 〃 | `0x401127` | `mov rbp, rsp` | add's base = 9ae0 | 9ae0 | **9ae0** |
| 13 | 〃 | `0x40112a` | `mov [rbp-0x14], edi` | STACK[9acc] ← a = `0x11111111` | 9ae0 | 9ae0 |
| 14 | 〃 | `0x40112d` | `mov [rbp-0x18], esi` | STACK[9ac8] ← b = `0x22222222` | 9ae0 | 9ae0 |
| 15 | `int sum = a + b;` | `0x401130` | `mov edx, [rbp-0x14]` | edx ← a = `0x11111111` | 9ae0 | 9ae0 |
| 16 | 〃 | `0x401133` | `mov eax, [rbp-0x18]` | eax ← b = `0x22222222` | 9ae0 | 9ae0 |
| 17 | 〃 | `0x401136` | `add eax, edx` | **eax ← `0x33333333`** | 9ae0 | 9ae0 |
| 18 | 〃 | `0x401138` | `mov [rbp-0x4], eax` | STACK[9adc] ← sum = `0x33333333` | 9ae0 | 9ae0 |
| 19 | `return sum;` | `0x40113b` | `mov eax, [rbp-0x4]` | eax ← `0x33333333` (return value) | 9ae0 | 9ae0 |
| 20 | `}` (end of add) | `0x40113e` | `pop rbp` | restore main's base: rbp ← STACK[9ae0] = `9b00` | **9ae8** | **9b00** |
| **21** | 〃 | `0x40113f` | **`ret`** | rip ← STACK[9ae8] = **`0x401165`** 🔀 jump back to main | **9af0** | 9b00 |
| 22 | `int r = add(x, y);` | `0x401165` | `mov [rbp-0xc], eax` | STACK[9af4] ← r = `0x33333333` | 9af0 | 9b00 |

`〃` = same C line as the row above. 🔀 = jump (`rip` does not move to the next instruction in order).