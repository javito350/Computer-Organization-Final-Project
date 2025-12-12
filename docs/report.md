# Final Report

> Name the device.

## ASCII Character Printer

The ASCII Character Printer is a peripheral that I have made for the PaperPC that converts numeric ASCII codes, that the user would type in the input port, into readable characters. Instead of displaying raw numbers like "65", my project will print the actual letter "A". This makes programs a lot easier to use and debug because you can actually read the output instead of having to mentally convert numbers into letters, which can be tedious and error-prone during development.

The idea behind this device came from a conversation during office hours with Professor Luman. We were discussing about the project and he gave an example of a project that prints letters A all the way to D. I thought it was a great idea and I decided to build it, but adding more characters, not just 4 (A, B, C, D). First I wanted to do a lot of characters but later I decided to limit it to 12 characters due to memory concerns.

The device takes up memory cells 30–49, which represents a significant portion of the PaperPC's available memory. Two cells stay exposed so you can interact with them:

- **Cell 35** — Input port (the ASCII value gets stored here using instruction 335)
- **Cell 39** — Output port (the character shows up here after running instruction 435)

All the other cells in the range 30–49 are covered by the paper card and work as a small ROM lookup table that stores the character mapping data.

---

> Provide an image of the device according to the `README` specifications.

## Device Image

Below is the footprint overlay for the ASCII Character Printer peripheral:

![ASCII Character Printer Footprint](peripheral.png)

The footprint is basically a paper card that covers most of the region (30–49) and only exposes:

- A **cut-out at Cell 35** for input where the ASCII value gets stored (using INP then STA 35)
- A **cut-out at Cell 39** for output where the corresponding character appears after running PRT
- A **printed lookup table** with the supported ASCII characters for quick reference during programming

The ROM area is covered so you don't accidentally overwrite the internal character data. This is important because if the lookup table gets corrupted, the device would print incorrect characters or fail entirely.

---

> Does this device replace or update a PaperPC opcode? If so, which one? How did it change?

## Instruction Replacement

The ASCII Character Printer replaces the original **SFT (Shift)** instruction with a new one I called **PRT (Print)**. I chose to replace the Shift instruction because, in my experience working with the PaperPC (not too much, but a little in previous projects), I rarely needed bit-shifting operations. However, the ability to display text would be useful in almost every program I like to write.

### Print Character

| Property | Value |
|----------|-------|
| **Opcode** | 4xx (specifically `435`) |
| **Function** | Tells the printer to display a character |

When the CPU runs instruction `435`, it performs the following sequence of operations:

1. It reads the number stored in **Cell 35** (the input port)
2. It looks up the matching character in the ROM (Cells 30–49) using the value as an index
3. It puts the character into **Cell 39** (the output display)

This is basically **memory-mapped I/O**, where certain memory addresses work as hardware ports instead of regular storage. This is the same technique used by real computer systems to communicate with peripherals like keyboards, displays, and network cards.

The decision to use opcode `435` specifically was intentional. The `4` indicates it belongs to the Shift instruction family (which we're replacing), and `35` references the input port cell number, making the instruction mnemonic and easy to remember.

---

> Provide a clear description of the device's function including step-by-step use.

## Device Function

### Internal Architecture

The device has three main parts that work together to convert numbers into characters:

1. **Input Buffer (Cell 35)**: This is where the ASCII value gets stored (like 72 for 'H'). You don't write directly to this cell - instead, you use INP (901) to read user input into the Accumulator, then STA 35 (335) to store it in Cell 35. The value stored here determines which character will be printed.

2. **ROM Lookup Table (Cells 30–34, 36–49)**: These hidden cells store the character data. Because of the footprint size limitations, I could only fit 12 characters into the available ROM space. Each cell contains one character mapping.

3. **Output Display (Cell 39)**: After you run the `PRT` instruction, the character shows up here. This cell functions like a single-character display that shows the result of the most recent print operation.

### Supported Characters (12 Total)

Because of the physical footprint size, the ASCII Character Printer ROM only has room for 12 characters. I carefully selected these characters to maximize usefulness:

| Character | ASCII Value | Character | ASCII Value |
|-----------|-------------|-----------|-------------|
| H         | 72          | A         | 65          |
| E         | 69          | B         | 66          |
| L         | 76          | !         | 33          |
| O         | 79          | ?         | 63          |
| R         | 82          | 0         | 48          |
| (space)   | 32          | 1         | 49          |

With these characters you can print words like "HELLO!", "ERROR", "BORE", "ROLL", and numbers like "0" and "1". The selection was designed to allow common debugging messages and simple text output.

### ROM Cell Layout

The 12 characters are stored in these ROM cells in a specific arrangement:

| Cell | Character | ASCII | Cell | Character | ASCII |
|------|-----------|-------|------|-----------|-------|
| 30   | A         | 65    | 40   | R         | 82    |
| 31   | B         | 66    | 41   | (space)   | 32    |
| 32   | E         | 69    | 42   | !         | 33    |
| 33   | H         | 72    | 43   | ?         | 63    |
| 34   | L         | 76    | 44   | 0         | 48    |
| 36   | O         | 79    | 45   | 1         | 49    |

Cells 46–49 are unused but still covered by the footprint to prevent interference with the device operation.

---

### Step-by-Step Usage

Let me explain how to use the ASCII Character Printer to display a character:

**Step 1: Decide what character you want to print**

Look at the supported characters table and find your character. For example, if you want to print the letter 'H', you need to know that H = ASCII 72.

**Step 2: Enter the ASCII value into the PaperPC**

Type the number (72) into the PaperPC's INPUT box (the orange box at the bottom left of the board). This is where you physically enter data.

**Step 3: Run the INP instruction (901)**

Execute instruction 901. This reads the value from the INPUT box and loads it into the Accumulator. After this step, the Accumulator contains 72.

**Step 4: Store the value in Cell 35 using STA 35 (335)**

Execute instruction 335. This takes the value in the Accumulator (72) and stores it in Cell 35. Now Cell 35 contains the number 72, which represents 'H'.

**Step 5: Run the PRT instruction (435)**

Execute instruction 435. This tells the ASCII Character Printer to:
- Read the value from Cell 35 (which is 72)
- Look up what character 72 represents in the ROM
- Display the character 'H' in Cell 39

**Step 6: Check the output**

Look at Cell 39 on your PaperPC. The letter 'H' should now be displayed there!

---

## Detailed Tutorial: Printing "HELLO!"

This tutorial walks through exactly how to print the word "HELLO!" character by character.

### The Program

First, load this program into your PaperPC memory starting at Cell 00:

```asm
00: 901     ; INP — Read ASCII value from the INPUT box into Accumulator
01: 706     ; BRZ 06 — If Accumulator is 0, jump to Cell 06 (halt)
02: 335     ; STA 35 — Store Accumulator value into Cell 35 (printer input)
03: 435     ; PRT — Trigger the printer to convert and display
04: 600     ; BRA 00 — Jump back to Cell 00 (loop for next character)
05: 000     ; HLT — Halt the program
```

### Running the Program

Set the Program Counter to 00 and start execution. The program will ask for input.

### Printing Each Character

**Printing 'H':**
1. Type `72` into the INPUT box
2. The program runs INP (901) → Accumulator now holds 72
3. BRZ checks if Accumulator is 0 → It's not, so continue
4. STA 35 (335) stores 72 into Cell 35
5. PRT (435) runs → The printer reads 72, finds 'H' in ROM, displays 'H' in Cell 39
6. BRA 00 loops back for the next character

**Printing 'E':**
1. Type `69` into the INPUT box
2. Same process → 'E' appears in Cell 39

**Printing 'L':**
1. Type `76` into the INPUT box
2. Same process → 'L' appears in Cell 39

**Printing 'L' again:**
1. Type `76` into the INPUT box
2. Same process → 'L' appears in Cell 39

**Printing 'O':**
1. Type `79` into the INPUT box
2. Same process → 'O' appears in Cell 39

**Printing '!':**
1. Type `33` into the INPUT box
2. Same process → '!' appears in Cell 39

**Stopping the program:**
1. Type `0` into the INPUT box
2. BRZ detects that Accumulator is 0
3. Program jumps to Cell 06 and halts

### Summary Table

| Step | You Type | ASCII Value | What Happens   | Cell 39 Shows   |
|------|----------|-------------|----------------|-----------------|
| 1    | 72       | 072         | INP→STA 35→PRT |       H         |
| 2    | 69       | 069         | INP→STA 35→PRT |       E         |
| 3    | 76       | 076         | INP→STA 35→PRT |       L         |
| 4    | 76       | 076         | INP→STA 35→PRT |       L         |
| 5    | 79       | 079         | INP→STA 35→PRT |       O         |
| 6    | 33       | 033         | INP→STA 35→PRT |       !         |
| 7    | 0        | 000         | BRZ→HLT        | (program stops) |

After completing all steps, you have successfully printed "HELLO!" one character at a time using the ASCII Character Printer!


---

> How would you evaluate the opportunities versus tradeoffs of including the device? With these in mind, why is your device valuable or useful?

## Opportunities and Tradeoffs

### Opportunities

1. **Human-Readable Output**: Before this device, the PaperPC we were doing in class would only display numbers. Now it can print words like "HELLO!" or "ERROR", which makes programs way easier to understand for both the programmer and anyone using the program.

2. **Better Debugging**: If something goes wrong in my code, I can print "ERR" instead of just seeing a weird number, so I know when something goes wrong. This significantly speeds up the debugging process and makes error identification much more intuitive.

3. **Learning ASCII**: Building this helped me understand that characters are just numbers that the computer agrees to display a certain way. There is nothing inherently special about the letter "A" — it is simply the number 65 rendered visually.

### Tradeoffs

1. **Uses a Lot of Memory**: The device takes up 20 cells (30–49), so you have less RAM for your programs. This is a significant cost for complex applications.

2. **Limited Characters**: Only 12 characters fit in the ROM. If you need a letter that is not in the set, you cannot print it.

3. **No More Shift Instruction**: I had to replace the `SFT` opcode, so bit-shifting is not available anymore. But you can still multiply by 2 using `ADD` (just add a number to itself).

### Is It Worth It?

I think so. The ASCII Character Printer turns the PaperPC from just a calculator into something more like a real terminal. Being able to display text makes everything more intuitive. For learning purposes and small programs, the memory tradeoff is definitely worth it.

---

> In what ways did you leverage your knowledge/understanding of higher-level software ("code") and its relationship to lower-level structures ("hardware")?

## Software-Hardware Relationship

This project helped me understand a few things about how software and hardware work together:

### 1. Data Types Are Just Agreements

In Python, you just type `'A'` and it works. But building the ASCII Character Printer showed me that characters are not magic — they are just numbers (65 = 'A') that the system agrees to display as symbols. Data types are really just conventions that programmers and hardware agree upon.

### 2. How Drivers Work

Using my device requires a specific sequence: put data in the input port, then trigger the instruction. This is basically how real device drivers work, they follow protocols to move data between software and hardware.

### 3. Memory-Mapped I/O

My device uses memory-mapped I/O, where certain memory addresses (Cells 35 and 39) act as hardware ports instead of normal storage. When you store a value to Cell 35 using instruction 335, it does not just save a number; it sends input to the printer hardware. Similarly, Cell 39 is the output port where the printer displays the converted character after the PRT instruction runs.

### 4. State Machines

The typewriter program is basically a state machine: read input, check if we should exit, print the character, repeat. This pattern is the foundation of event loops in operating systems and microcontrollers.

---

## Conclusion

The ASCII Character Printer successfully adds text output to the PaperPC. By replacing the Shift instruction with Print and using 20 cells for ROM storage, the device lets you display readable text. Building it taught me a lot about ASCII encoding, memory-mapped I/O, and how software interacts with hardware at a low level. The project was challenging at the beginning, especially when I was trying to understand how the hardware worked and how the PaperPC worked, but in office hours I was able to understand it better and later I was able to finish the project.
