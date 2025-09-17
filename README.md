# Flipflop-using-Blocking-and-Non-blocking-Assignments
Exp 3 -Write and simulate D, SR, JK, T Flipflops using Blocking and Non blocking Assignments
   Aim: To design and simulate D, SR, JK, T Flipflops using Blocking and Non blocking Assignments in Verilog HDL and verify its functionality through a testbench using the Vivado 2023.1 simulation environment.
   
  Apparatus Required:
  Vivado 2023.1
Procedure:

Launch Vivado Open Vivado 2023.1 by double-clicking the Vivado icon or searching for it in the Start menu. 
Create a New Project Click on "Create Project" from the Vivado Quick Start window. In the New Project Wizard: Project Name: Enter a name for the project (e.g., Mux4_to_1). 
Project Location: Select the folder where the project will be saved. Click Next. 
Project Type: Select RTL Project, then click Next. Add Sources: Click on "Add Files" to add the Verilog files (e.g., mux4_to_1_gate.v, mux4_to_1_dataflow.v, etc.). 
Make sure to check the box "Copy sources into project" to avoid any external file dependencies. 
Click Next.
Add Constraints: Skip this step by clicking Next (since no constraints are needed for simulation). 
Default Part Selection: You can choose a part based on the FPGA board you are using (if any). 
If no board is used, you can choose any part, for example, xc7a35ticsg324-1L (Artix-7). 
Click Next, then Finish.
Add Verilog Source Files In the "Sources" window, right-click on "Design Sources" and select Add Sources if you didn't add all files earlier.
Add the Verilog files and the testbench. 
Check Syntax Expand the "Flow Navigator" on the left side of the Vivado interface. 
Simulate the Design In the Flow Navigator, under "Simulation", click on "Run Simulation" → "Run Behavioral Simulation". 
Vivado will open the Simulations Window, and the waveform window will show the signals defined in the testbench. 
View and Analyze Simulation Results Adjust Simulation Time To run a longer simulation or adjust timing, go to the Simulation Settings by clicking "Simulation" → "Simulation Settings". Under "Simulation", modify the Run Time (e.g., set to 1000ns).
Generate Simulation Report Once the simulation is complete, you can generate a simulation report by right-clicking on the simulation results window and selecting "Export Simulation Results".
Save the report for reference in your lab records. Save and Document Results Save your project by clicking File → Save Project.
Take screenshots of the waveform window and include them in your lab report to document your results. 
You can include the timing diagram from the simulation window showing the correct functionality of the Seven Segment across different select inputs and data inputs. 
Close the Simulation Once done, by going to Simulation → "Close Simulation

Input/Output Signal Diagram:

D FF
![WhatsApp Image 2025-09-17 at 21 17 57_f374a0ab](https://github.com/user-attachments/assets/64629cb5-1bdf-47df-a01f-260a27739b9e)


SR FF
![WhatsApp Image 2025-09-17 at 21 18 07_78b35138](https://github.com/user-attachments/assets/62a235b4-8a45-4a00-a37e-cbca22e3a013)


JK FF
![WhatsApp Image 2025-09-17 at 21 18 20_0fb8765d](https://github.com/user-attachments/assets/1bbc6635-6b4a-4709-856c-0be92e14427d)


T FF
![WhatsApp Image 2025-09-17 at 21 18 31_c8095371](https://github.com/user-attachments/assets/de42214d-dd82-4443-bc7d-a29624c42ccd)



RTL Code:
D Flip Flop

module dff(clk,rst,d,dout);
input clk, rst, d;
output reg dout;
always @(posedge clk)
begin
   if (rst)
       dout <= 1'b0;
   else
       dout <= d;
   end
endmodule

T Flip Flop

module tff(clk,rst,t,t_out);
input clk,rst,t;
output reg t_out;
always @(posedge clk)
begin   
   if (rst)
       t_out <= 1'b0;
   else if (t)
       t_out <= ~t_out;
   else
       t_out <= t_out;
   end
endmodule

SR Flip Flop

module srff (s,r,clk,rst,out);
input s, r, clk, rst;
output reg out ;
always @ (posedge clk)
begin 
   if (rst)
       out <= 1'b0;
   else if (s & ~r)
       out <= 1'b1;
   else if (~s & r)
       out <= 1'b0;
   else 
       out <= 1'bx;
end
endmodule

JK Flip Flop

input clk, rst, j,k;
output reg out;
always @(posedge clk)
begin
    if (rst)
        out <= 1'b0;
    else if (j & ~k)
        out <= 1'b1;
    else if (~j & k)
        out <= 1'b0;
    else
        out <= ~out;
end
endmodule
TestBench:

D Flip Flop

module dff_tb;
reg clk_t,rst_t,d_t;
wire dout_t;
d_flip dut (.clk(clk_t),.rst(rst_t),.d(d_t),.dout(dout_t));
initial
begin
    d_t = 1'b0;
    clk_t = 1'b0;
    rst_t = 1'b1;
    #20
    rst_t = 0;
    d_t = 1'b0;
    #20
    d_t = 1'b1;
end
always
    #20 
    clk_t = ~clk_t;
endmodule
T Flip Flop

module tff_tb;
reg clk_t, rst_t, t_t;
wire tout_t;
t_flip dut(.clk(clk_t),.rst(rst_t),.t(t_t),.t_out(tout_t));
initial
begin
    clk_t = 1'b0;
    rst_t = 1'b1;
    #20
    rst_t = 1'b0;
    t_t = 1'b0;
    #20
    t_t = 1'b1;
    end
    always 
    #10
clk_t = ~clk_t;
endmodule
SR Flip Flop

module srff_tb;
reg clk_t,rst_t,s_t,r_t;
wire out_t;

sr_flip dut(.clk(clk_t),.rst(rst_t),.s(s_t),.r(r_t),.out(out_t));

initial
begin
    clk_t=1'b0;
    rst_t = 1'b1;
    s_t=1'b0;
    r_t= 1'b0;
    #20
    rst_t = 1'b0;
    s_t = 1'b1;
    r_t = 1'b0;
    #20
    s_t=1'b0;
    r_t= 1'b1 ;
    #20
    s_t = 1'b0;
    r_t = 1'b0;
    #20
    s_t = 1'b1 ;
    r_t = 1'b1 ;
end
always #10
clk_t = ~clk_t;

endmodule

JK Flip Flop

module jkff_tb;
reg clk_t,rst_t,j_t,k_t;
wire out_t;
jkFlipFlop dut(.clk(clk_t),.rst(rst_t),.j(j_t),.k(k_t),.out(out_t));

initial 
begin
    clk_t = 1'b0;
    rst_t = 1'b1;
    j_t = 1'b0;
    k_t = 1'b0;
    #20
    rst_t = 1'b0;
    j_t= 1'b1;
    k_t=1'b0;
    #20
    j_t= 1'b0;
    k_t = 1'b1;
    #20
    j_t=1'b0;
    k_t=1'b0;
    #20
    j_t = 1'b1;
    k_t = 1'b1;
end
always #10
clk_t = ~clk_t;

endmodule



Output waveform:
D Flip flop BLOCK
![WhatsApp Image 2025-09-17 at 21 18 48_4a0d2f31](https://github.com/user-attachments/assets/4e5d466d-b602-4ff2-9104-aed61ffcccce)
T Flip Flop BLOCK
![WhatsApp Image 2025-09-17 at 21 18 57_52491245](https://github.com/user-attachments/assets/3ae8e676-849a-46d4-bd08-b7c2fe5c4be2)
JK Flip Flop BLOCK
![WhatsApp Image 2025-09-17 at 21 19 08_4a0137c7](https://github.com/user-attachments/assets/bb4c1879-5c63-4091-b88e-1b263b2af757)
SR Flip Flop
![WhatsApp Image 2025-09-17 at 21 19 19_756eebab](https://github.com/user-attachments/assets/f358f069-20fc-46b1-b24e-13eb40d87c50)
D Flip Flop NON BLOCK
![WhatsApp Image 2025-09-17 at 21 20 03_c299959b](https://github.com/user-attachments/assets/ab5525b4-6423-46f6-ac39-a99353e556f5)
T Flip Flop NON BLOCK 
![WhatsApp Image 2025-09-17 at 21 20 03_c299959b](https://github.com/user-attachments/assets/9fbe87e3-1a46-41db-8a35-67eedf90dc83)
JK Flip Flop NON BLOCK
![WhatsApp Image 2025-09-17 at 21 20 32_cb662d48](https://github.com/user-attachments/assets/f8828152-0306-4e1f-9d9e-fa76e62442cf)
SR Flip Flop NON BLOCK
![WhatsApp Image 2025-09-17 at 21 20 48_2271e27c](https://github.com/user-attachments/assets/79136fd7-54dc-4777-9dd1-4e135c70d84a)


Conclusion:
In this experiment, JK, SR, D, and T flip-flops were designed and simulated using Verilog HDL. Each flip-flop functioned correctly by performing set, reset, toggle, and hold operations as expected. The simulation results confirmed the proper working of flip-flops in sequential circuit design. This provided practical insight into designing memory elements using Verilog.


