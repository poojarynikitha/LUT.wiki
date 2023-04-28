
# FPGA Slice Resources

##  It consist of :
* Four six- input Look Up Tables (LUT)
* Wide Multiplexers
* Carry Chain
* Four Flip-flop/latches
* Four additional Flip-flops
* The implementation tools (MAP) are responsible for packing slice resources into the slice.

![image](https://user-images.githubusercontent.com/126642704/235062241-f448d532-22be-4ae8-a3b8-247927530e20.png)

## Look Up Tables (LUT)

![image](https://user-images.githubusercontent.com/126642704/235066226-ca646c75-acaf-4db1-a9d2-f15a9461f124.png)

Inside a 6 input LUT we have two 5 input LUT.

1st LUT has 5 input and  2 LUT has 5 input named as **A1,A2,A3,A4,A5**  and they are shorted and 6th input is connected to the select line of 2*1 mux.

If you want to use it in **6*1 mode** which means that  you implement all this 6 variables in a single function.

In **6*1 mode** A6 is a variable and user control.

For example, when it is 0 1st LUT is selected and when it is 1,2nd LUT is selected and routed to** O6**.

In **5*2 mode** which means we implement 2 functions on the LUT each function has 5 input **A1-A5** and 2 output.

In this case **A6** is permanently constant and it is held to one(i.e not user control).

It is controlled through the configuration bit stream.

Both** O6** and **O5** outputs are active.

Output of 1st LUT is achieved through ** O6 **and other by **O5**.





