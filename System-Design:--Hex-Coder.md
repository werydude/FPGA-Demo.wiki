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
While we don't have to write the constraint, we _do_ have to uncomment out the parts we want to use. While its temping to uncomment everything, unused variables will give annoying warnings. 
<details>
<summary> I used the following: <i>(click to expand)</i> </summary>
<pre><code>
# Clock signal
set_property PACKAGE_PIN W5 [get_ports clk]							
	set_property IOSTANDARD LVCMOS33 [get_ports clk]
	create_clock -add -name sys_clk_pin -period 10.00 -waveform {0 5} [get_ports clk]
# Switches
set_property PACKAGE_PIN V17 [get_ports {sw[0]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {sw[0]}]
set_property PACKAGE_PIN V16 [get_ports {sw[1]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {sw[1]}]
set_property PACKAGE_PIN W16 [get_ports {sw[2]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {sw[2]}]
set_property PACKAGE_PIN W17 [get_ports {sw[3]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {sw[3]}]
.
.
.
# LEDs
set_property PACKAGE_PIN U16 [get_ports {led[0]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {led[0]}]
set_property PACKAGE_PIN E19 [get_ports {led[1]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {led[1]}]
set_property PACKAGE_PIN U19 [get_ports {led[2]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {led[2]}]
set_property PACKAGE_PIN V19 [get_ports {led[3]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {led[3]}]
set_property PACKAGE_PIN W18 [get_ports {led[4]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {led[4]}]
.
.
.
# 7 segment display
#set_property PACKAGE_PIN W7 [get_ports {seg[0]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {seg[0]}]
set_property PACKAGE_PIN W6 [get_ports {seg[1]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {seg[1]}]
set_property PACKAGE_PIN U8 [get_ports {seg[2]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {seg[2]}]
set_property PACKAGE_PIN V8 [get_ports {seg[3]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {seg[3]}]
set_property PACKAGE_PIN U5 [get_ports {seg[4]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {seg[4]}]
set_property PACKAGE_PIN V5 [get_ports {seg[5]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {seg[5]}]
set_property PACKAGE_PIN U7 [get_ports {seg[6]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {seg[6]}]
<br>
set_property PACKAGE_PIN V7 [get_ports dp]							
	set_property IOSTANDARD LVCMOS33 [get_ports dp]
<br>
set_property PACKAGE_PIN U2 [get_ports {an[0]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {an[0]}]
set_property PACKAGE_PIN U4 [get_ports {an[1]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {an[1]}]
set_property PACKAGE_PIN V4 [get_ports {an[2]}]					
	set_property IOSTANDARBtn_MoveSelectD LVCMOS33 [get_ports {an[2]}]
set_property PACKAGE_PIN W4 [get_ports {an[3]}]					
	set_property IOSTANDARD LVCMOS33 [get_ports {an[3]}]
.
.
.
# Buttons
set_property PACKAGE_PIN U18 [get_ports btnC]						
	set_property IOSTANDARD LVCMOS33 [get_ports btnC]
set_property PACKAGE_PIN T18 [get_ports btnU]						
	set_property IOSTANDARD LVCMOS33 [get_ports btnU]
set_property PACKAGE_PIN W19 [get_ports btnL]						
	set_property IOSTANDARD LVCMOS33 [get_ports btnL]
set_property PACKAGE_PIN T17 [get_ports btnR]						
	set_property IOSTANDARD LVCMOS33 [get_ports btnR]
set_property PACKAGE_PIN U17 [get_ports btnD]						
	set_property IOSTANDARD LVCMOS33 [get_ports btnD]
</code></pre>
</details>

### Project Structure
While I started with a single file, I eventually chose to split the design into three components and a ["main"](7Segment_Hex.srcs/sources_1/new/main.v) file:
- The [binary to hex encoder](7Segment_Hex.srcs/sources_1/new/sw_EncodeHex.v)
- The [display segment selector](7Segment_Hex.srcs/sources_1/new/Btn_MoveSelect.v)
- And the [7-segement display driver](7Segment_Hex.srcs/sources_1/new/Btn_MoveSelect.v)

# Component Designs
## [TODO]

