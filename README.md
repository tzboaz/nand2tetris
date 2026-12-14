# nand2tetris

My solutions to [Nand to Tetris](https://www.nand2tetris.org/) (*The Elements of Computing Systems*, Nisan & Schocken). The course builds a general-purpose computer from first principles, starting from a single NAND gate.

All chips are written in the course HDL and use only the chips built in earlier projects.

## Progress

| Project | Topic | Chips | Status |
|---|---|---|---|
| [01](projects/01/) | Boolean logic | Not, And, Or, Xor, Mux, DMux, 16-bit and multi-way variants | ✅ |
| [02](projects/02/) | Boolean arithmetic | HalfAdder, FullAdder, Add16, Inc16, **ALU** | ✅ |
| [03](projects/03/) | Sequential logic | Bit, Register, RAM8 → RAM16K, PC | ✅ |
| 04 | Machine language | Hack assembly programs | ⏳ |
| 05 | Computer architecture | Memory, CPU, Computer | ⏳ |

## Highlights

- **[ALU](projects/02/ALU.hdl):** the Hack ALU, which computes 18 functions from 6 control bits and also produces the `zr`/`ng` status flags. It is built only from chips implemented in earlier projects.
- **[RAM16K](projects/03/RAM16K.hdl):** memory built hierarchically from 1-bit DFF cells through `Bit → Register → RAM8 → RAM64 → RAM512 → RAM4K → RAM16K`, with address decoding by `DMux`/`Mux` trees.
- **[PC](projects/03/PC.hdl):** program counter with priority logic for reset, load and increment.

## Structure

```
projects/
├── 01/   combinational gates
├── 02/   adders and ALU
└── 03/   registers, RAM and program counter
```
