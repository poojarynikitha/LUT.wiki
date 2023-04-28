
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

For example, when it is 0 1st LUT is selected and when it is 1,2nd LUT is selected and routed to **O6**.

In **5*2 mode** which means we implement 2 functions on the LUT each function has 5 input **A1-A5** and 2 output.

In this case **A6** is permanently constant and it is held to one(i.e not user control).

It is controlled through the configuration bit stream.

Both **O6** and **O5** outputs are active.

Output of 1st LUT is achieved through **O6** and other by **O5**.

## Wide Multiplexes
![image](https://user-images.githubusercontent.com/126642704/235067902-21d6a1e0-2e19-4de0-8390-dd69d31933b0.png)

###  Each F7MUX combines the output of two LUTs together.

* Can implement an arbitrary 7 input function.

* Can implement an 8:1 mux.

###  The F8MUX combines the output of the two F7MUXes.

* Can implement an arbitrary 8 input function.
* Can implement an 8:1 mux.

* Mux is controlled by BX/CX/Dx slice input.

* Mux output can drive out combinatorially or to the flip-flop/latch.

* Each slice contains two F7MUXes that groups the output of 2 LUTs and can create an 800 mux each slice also contains one of eight MUX that combines the output of the F7 mixes and thus can build a 16:1 mux the mux outputs can drive out of slice or connected to the available flip-flop latch associated with each slice these dedicated muxes are used to improve the speed of large Multiplexers.

## Carry Chain

![image](https://user-images.githubusercontent.com/126642704/235069210-cb5a9eeb-84b3-4ed0-8e7c-e8b92cd176b3.png)

###  Carry Chain can implement fast arithmatic addition and subtraction.
* Carry out is propogated vertically upward through the four LUT in a slice.
* because most designs use carry logic extensively and by using it LSB should be placed at the bottom of the carry chain likewise when carry logic is 
 used bit ordering should followed by the designer LSB being placed beneath the MSB.
* **Carry look a-head**
* Combinatorial carry look-ahead over the 4 LUT in a slice.
* Implements faster carry cascading from slice to slice.

## Slice Flip-Flops and Flip-Flop/Latches

![image](https://user-images.githubusercontent.com/126642704/235072825-fa7dc210-7ef2-403a-a360-d8d308d0b924.png)

### Each slice has 4 Flip-Flop/Latches(FF/L).
* Can be configured as either **Flip-Flop** or latches.
* The D input can come from the **O6** LUT output,the carry chain , wide multiplexer or the **AX/BX/CX/DX **slice input.
### Each slice also has 4 Flip-Flops(F/F).
* The D input can come from the **O5** LUT output,or the **AX/BX/CX/DX ** input
* These dont have access to the  carry chain , wide multiplexer or the slice inputs.
 If any of the **FF/L** are configured as latches,the **4 FFs **are not available.

### Slice Flip-Flop capabilities












