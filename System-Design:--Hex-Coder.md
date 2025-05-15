While my ultimate goal is to create a variant on the 6502, I started with the simple requirements:
> **"Use four of the sixteen switches on the Basys 3 to as binary encoder, and display the their converted Hex Values on the built in 7-Segment display."**

I later expanded this to allow each segment to be individually encoded.

# Language Choice
In traditional programming, languages are compiled to machine code. But wait, we don't have a machine yet; the point is make one. Instead, **H**ardware **D**esign **L**anguages (**HDL**) are compiled to a _design_. There are several choices for writing HDL:
- **Verilog**: the "basic" choice. 
- **VHDL**: Designed for use in the defense industry, it orients itself towards preemptive design verification through the use of types.
- **SystemVerilog**: A modern superset of Verilog that supports ideas similar to OOP. It's been compared to Java.

Because this project is for a C Class (Weird right? Somehow this professor trusts me), I chose **Verilog 2001**. Like C, its a minimal language, and has C-like ideas, including how easy to shoot yourself in the foot. (Or maybe EE is hard, who knows?) In a similar sense, I chose against using VHDL and SystemVerilog because they:
1. Provide ideas that come from software engineering in a way that doesn't make sense (at least to me) for hardware engineering.
2. Added unneeded complexity (especially for a beginner like myself).

# References
While working this project, I used the following as references:
- [AMD official university training guides (2015 Verilog)](https://www.amd.com/en/corporate/university-program/vivado/vivado-teaching-material/hdl-design.html)
- [Verilog Reference by ChipVerify](https://www.chipverify.com/tutorials/verilog)

# Basic Setup
When designing for a particular piece of hardware, access to the hardware is defined using a **hardware constraint file** (`.xdc`), which maps the pins and ports of the board to variables for use as `inputs` and `outputs`. Thankfully, a [master file](https://www.amd.com/content/dam/amd/en/documents/university/vivado-teaching/hdl-design/2015x/Basys3/supporting-material/Basys3_Master.xdc) is provided by AMD and Digilent

## Hardware Constraints
While we don't have to write the constraint, we _do_ have to uncomment out the parts we want to use. While its temping to uncomment everything, unused variables will give annoying warnings. See this repo's [xdc file](https://github.com/werydude/FPGA-Demo/blob/main/7Segment_Hex.xpr).

### Project Structure
While I started with a single file, I eventually chose to split the design into four components and a ["main"](7Segment_Hex.srcs/sources_1/new/main.v) file:
- Four [binary to hex encoders](https://github.com/werydude/FPGA-Demo/blob/main/7Segment_Hex.srcs/sources_1/new/sw_EncodeHex.v)
- A [display segment selector](https://github.com/werydude/FPGA-Demo/blob/main/7Segment_Hex.srcs/sources_1/new/Btn_MoveSelect.v)
- A [data state manager](https://github.com/werydude/FPGA-Demo/blob/main/7Segment_Hex.srcs/sources_1/new/btn_inc.v)
- And the [driver for the 7-segement display](https://github.com/werydude/FPGA-Demo/blob/main/7Segment_Hex.srcs/sources_1/new/SevenSegment_Hex.v)

# Component Designs
![Full Design Schematic](https://github.com/werydude/FPGA-Demo/blob/main/report_data/RTL_Design.png)
## Binary to Hex Encoder
![Binary to Hex Encoder Schematic](https://github.com/werydude/FPGA-Demo/blob/main/report_data/sw_EncodeHex.png)
## Display Segment Selector
![Display Segment Selector Schematic](https://github.com/werydude/FPGA-Demo/blob/main/report_data/mv_sel.png)
## Data State Manager
![Data State Manager Schematic](https://github.com/werydude/FPGA-Demo/blob/main/report_data/btn_inc.png)
## 7-Segement Display Driver
![7-Segement Display Driver Schematic](https://github.com/werydude/FPGA-Demo/blob/main/report_data/SevenSegment_hex.png)

