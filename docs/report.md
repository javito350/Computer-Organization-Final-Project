# Final Report

> Name the device.

## ASCII Character Printer (PRT-35)

The **PRT-35** is a peripheral I made for the PaperPC that converts numeric ASCII codes into readable characters. Instead of displaying raw numbers like "65", the PRT-35 prints the actual letter "A". This makes programs a lot easier to use and debug because you can actually read the output.

The device takes up memory cells 30–49. Two cells stay exposed so you can interact with them:

- **Cell 35** — Input port (you write an ASCII value here)
- **Cell 39** — Output port (the character shows up here)

All the other cells in the range 30–49 are covered by the paper card and work as a small ROM lookup table.

---

> Provide an image of the device according to the `README` specifications.

## Device Image

See `docs/peripheral.png` for the full footprint overlay.

The footprint is basically a paper card that covers most of the region (30–49) and only exposes:

- A **cut-out at Cell 35** for input
- A **cut-out at Cell 39** for output
- A **printed lookup table** with the supported ASCII characters

The ROM area is covered so you don't accidentally overwrite the internal character data.

---

> Does this device replace or update a PaperPC opcode? If so, which one? How did it change?

## Instruction Replacement

The PRT-35 replaces the original **SFT (Shift)** instruction with a new one I called **PRT (Print)**.

### PRT — Print Character

| Property | Value |
|----------|-------|
| **Opcode** | 4xx (specifically `435`) |
| **Function** | Tells the printer to display a character |

When the CPU runs instruction `435`:

1. It reads the number stored in **Cell 35** (the input port)
2. It looks up the matching character in the ROM (Cells 30–49)
3. It puts the character into **Cell 39** (the output display)

This is basically **memory-mapped I/O**, where certain memory addresses work as hardware ports instead of regular storage.

---

> Provide a clear description of the device's function including step-by-step use.

## Device Function

### Internal Architecture

The device has three main parts:

1. **Input Buffer (Cell 35)**: You write an ASCII value here (like 72 for 'H').
2. **ROM Lookup Table (Cells 30–34, 36–49)**: These hidden cells store the character data. Because of the footprint size, I could only fit 12 characters.
3. **Output Display (Cell 39)**: After you run the `PRT` instruction, the character shows up here.

### Supported Characters (12 Total)

Because of the physical footprint size, the PRT-35's ROM only has room for 12 characters:

| Character | ASCII Value | Character | ASCII Value |
|-----------|-------------|-----------|-------------|
| H         | 72          | A         | 65          |
| E         | 69          | B         | 66          |
| L         | 76          | !         | 33          |
| O         | 79          | ?         | 63          |
| R         | 82          | 0         | 48          |
| (space)   | 32          | 1         | 49          |

With these characters you can print words like "HELLO!", "ERROR", "BORE", "ROLL", and numbers like "0" and "1".

### ROM Cell Layout

The 12 characters are stored in these ROM cells:

| Cell | Character | ASCII | Cell | Character | ASCII |
|------|-----------|-------|------|-----------|-------|
| 30   | A         | 65    | 40   | R         | 82    |
| 31   | B         | 66    | 41   | (space)   | 32    |
| 32   | E         | 69    | 42   | !         | 33    |
| 33   | H         | 72    | 43   | ?         | 63    |
| 34   | L         | 76    | 44   | 0         | 48    |
| 36   | O         | 79    | 45   | 1         | 49    |

Cells 46–49 are unused but still covered by the footprint.

---

### Step-by-Step Usage

1. **Pick a character** you want to print (example: 'H' = ASCII 72).
2. **Load the value** into the Accumulator (using `LDA` or `INP`).
3. **Store the value** into Cell 35 with instruction `335`.
4. **Run the print command** with instruction `435`.
5. **Done**: The character 'H' shows up in Cell 39.

---

## Sample Program: Continuous Typewriter

This program lets you type characters one at a time until you enter 0 to exit.

```asm
00: 901     ; INP — Read ASCII value from input
01: 706     ; BRZ 06 — If value is 0, jump to halt
02: 335     ; STA 35 — Store value in printer input port
03: 435     ; PRT — Run the print instruction
04: 600     ; BRA 00 — Loop back to start
05: 000     ; HLT — Halt program
```

### Example Run: Printing "HELLO!"

| Input | ASCII Value | Output | Notes |
|-------|-------------|--------|-------|
| 72    | 072         | H      | Uppercase letter |
| 69    | 069         | E      | Uppercase letter |
| 76    | 076         | L      | Uppercase letter |
| 76    | 076         | L      | Uppercase letter |
| 79    | 079         | O      | Uppercase letter |
| 33    | 033         | !      | Punctuation |
| 0     | 000         | —      | Program halts |

---

> How would you evaluate the opportunities versus tradeoffs of including the device? With these in mind, why is your device valuable or useful?

## Opportunities and Tradeoffs

### Opportunities

1. **Human-Readable Output**: Before this device, the PaperPC could only display numbers. Now it can print words like "HELLO!" or "ERROR", which makes programs way easier to understand.

2. **Better Debugging**: If something goes wrong in your code, you can print "ERR" instead of just seeing a weird number.

3. **Learning ASCII**: Building this helped me understand that characters are just numbers that the computer agrees to display a certain way.

### Tradeoffs

1. **Uses a Lot of Memory**: The device takes up 20 cells (30–49), so you have less RAM for your programs.

2. **Limited Characters**: Only 12 characters fit in the ROM. If you need a letter that's not in the set, you can't print it.

3. **No More Shift Instruction**: I had to replace the `SFT` opcode, so bit-shifting isn't available anymore. But you can still multiply by 2 using `ADD` (just add a number to itself).

### Is It Worth It?

I think so. The PRT-35 turns the PaperPC from just a calculator into something more like a real terminal. Being able to display text makes everything more intuitive. For learning purposes and small programs, the memory tradeoff is definitely worth it.

---

> In what ways did you leverage your knowledge/understanding of higher-level software ("code") and its relationship to lower-level structures ("hardware")?

## Software-Hardware Relationship

This project helped me understand a few things about how software and hardware work together:

### 1. Data Types Are Just Agreements

In Python, you just type `'A'` and it works. But building the PRT-35 showed me that characters aren't magic—they're just numbers (65 = 'A') that the system agrees to display as symbols. Data types are really just conventions.

### 2. How Drivers Work

Using my device requires a specific sequence: put data in the input port, then trigger the instruction. This is basically how real device drivers work—they follow protocols to move data between software and hardware.

### 3. Memory-Mapped I/O

My device uses memory-mapped I/O, where certain memory addresses (Cells 35 and 39) act as hardware ports instead of normal storage. Writing to Cell 35 doesn't just store a number; it sends input to the printer.

### 4. State Machines

The typewriter program is basically a state machine: read input, check if we should exit, print the character, repeat. This pattern is the foundation of event loops in operating systems and microcontrollers.

---

## Conclusion

The PRT-35 ASCII Character Printer successfully adds text output to the PaperPC. By replacing the Shift instruction with Print and using 20 cells for ROM storage, the device lets you display readable text. Building it taught me a lot about ASCII encoding, memory-mapped I/O, and how software interacts with hardware at a low level.
