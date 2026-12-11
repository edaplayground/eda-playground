#################################################
How to display circuit diagrams in EDA Playground
#################################################

You can display circuit diagrams of Synthesizable SystemVerilog or VHDL code. This only works with Siemens Precision RTL using Xilinx part number 7A100TCSG324 .

*****
TL;DR 
*****

1. Go to your playground. 
1. Select "Siemens Precision" from th Tools&Simulators menu. 
1. Select the "Show diagram after run" checkbox.

"RTL" Schematic
===============

With no `run.do` script
-----------------------

If your design is in the `design.vhd` (eg `https://www.edaplayground.com/x/3Zs <https://www.edaplayground.com/x/3Zs>`_) or `design.sv` (eg `https://www.edaplayground.com/x/B <https://www.edaplayground.com/x/B>`_) tab, you don't need an Tcl script. Just click run. 

With a `run.do` script
-----------------------

Write a short Tcl script to compile your design (call it `run.do`) and output a file called `precsion.v` (eg `https://www.edaplayground.com/x/dHb8<https://www.edaplayground.com/x/dHb8>`_). 

"Technology" Schematic
======================

You need a `run.do` script. Arrange it so your design outputs a file called `precsion.v` (eg `https://www.edaplayground.com/x/Gm_T <https://www.edaplayground.com/x/Gm_T>`_).
