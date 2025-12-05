[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/MRTkOfPD)
![Vector art of 200 in hex, subtitle of course: Bare Metal in pale green and printer's black](https://raw.githubusercontent.com/allegheny-college-cmpsc-200-fall-2024/course-materials/media/images/CMPSC%20-%200xC8%20Banner.png)

# ROM-Based 6502 Assembly

| Date              |           |
|:------------------|:----------|
| 5 December 2025   | Assigned  |
| 11 December 2025  | Due       |
| Project requirements            | [![Assignment Progress](../../actions/workflows/main.yml/badge.svg?branch=main)](../../actions/workflows/main.yml) |

# CMPSC 200 Final Course Project

The final course project for CMPSC 200: Computer Organization asks you to extend the [PaperPC](https://github.com/Paperdyne/PaperPC) using your knowledge 
of lower-level hardware and software interaction by creating some additional hardware (a "peripheral") for the platform.

## Requirements

### Device

This assignment defines "extension" as a project which features:

* an additional paper "hardware" device that performs a specific function using PaperPC syntax, binary gates, or text description and memory structure
* functionality created by the device which may _update_ or _replace_ a single PaperPC ISA command (i.e. replace the `SFT` instruction with a new instruction)
* functionality created by the device which may require writing values to a specific cell that then triggers the device's functionality
* functionality or programmatic function that takes up only the cells occupied by the "footprint" of the device

### Writing

Your device must be accompanied by a full and thorough [`docs/report.md`](docs/report.md) which responds to all questions, features adequate description of
the functionality of the device (likely using diagrams) and discusses the opportunities/tradeoffs that installing such a device presents to a PaperPC user.
Given the amount of explanation, exposition, and other writing you'll need to do to complete this work, the _minimum_ required word count is `1000` words.

As part of your writing, you must include an image (stored in the `docs` folder) of your peripheral. It's probably best to design this in a graphics software
using measurements taken from your `PaperPC`. This image _must_ be named `peripheral.png`.

## Limitations

This device _must_ have a "footprint" using up some portion of the PaperPC's RAM (memory) space. It cannot:

* add extra memory
* extend off of the PaperPC's physical board
* incorporate assumed functionality that the PaperPC does not already have
  * e.g. (but not limited to): wireless network capability, bluetooth, et al.
* use any any typeface other than [Pixeboy](https://www.dafont.com/pixeboy.font) smaller than 12 pt.

## Example

For example, the following outline shows a device taking up a "footprint" of cells around memory cell `35`. The space taken up by the device limits the 
amount of instructions or additional parts that may fit. More complex devices/programs/explanations require more space, thus reducing the device's available
memory dedicated to writing other programs.

<img width="988" height="763" alt="Screenshot 2025-12-04 213756" src="https://github.com/user-attachments/assets/ff7c44e0-0d6b-4256-9f66-f15ca84a399c" />

### Some ideas

* functionality which allows the PaperPC to return or represent negative numbers
* a device that allows users to print ASCII text characters
* a device which computes the `modulo`
* ...and many more!
