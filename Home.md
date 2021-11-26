# INTRODUCTION
This gate driver performs four operating processes: 
* turn-on process
* turn-off process 
* over-current protection 
* active Vce clamping
## turn-on process :
transistors Q1 and Q2 were closed when photo-coupler U3 is turned on by input signal, let the voltage of Q8,Q9 base to increased to 24V; 
therefore, Q8 and Q11 is ON while Q9 and Q12 are OFF, consequently, IGBT turned on immediately, and collector voltage dropped to (1.8->3.2)V for SKM200GB12E4.

## turn-off process :
Q1 and Q4 turned on when U3 is OFF, which led Q8 and Q11 turned off while Q9 and Q12 turned on. The voltage of Gate pin dropped to OV rapidly, 8V 
lower than of the Emitter pin which is biased to 8v by D10 , and caused IGBT turned off reliably.

## over-current protection :
when IGBT was ON, the voltage of D16 cathode kept around 10.5V (Vd15 + Ve + Vce), and V c38 kept around 
24V. If short-circuit or over-current occurred, IGBT would withstand high current and goes to desaturation state, then Vce 
increased rapidly, led  D15 turned off. The voltage of D16 cathode increases to 13V until d16 breaks down, and then Q3 turned on. C38 
discharged through R23 and Q3, which causes the voltage of on label drop gradually, and turn the IGBT off slowly. 

## active Vce clamping:


# Features tuning in detail
## 1.Short pulse suppression
Short pulse suppression realized by a RC filter which you can see in the picture below
* for more information about short pulse you can read Fuji [REH984e](https://www.fujielectric.com/products/semiconductor/model/igbt/application/box/doc/pdf/REH984e/REH984e.pdf) section 3.4 
* you can find RC circuit tutorials [HERE](https://www.electronics-tutorials.ws/filter/filter_2.html) 
![RC filter](https://github.com/hidengach/open-source-IGBT-gate-driver/blob/master/WikiPics/short%20pulse%20suppresion.png)

## 2.Under voltage protection
When voltage is less than (D19 breakdown voltage + Q5 Vbe) Q5 will be off and Q3 base will be driven by R27 and R26 and soft shutdown will be initiated
![under voltage protection](https://github.com/hidengach/open-source-IGBT-gate-driver/blob/master/WikiPics/Undervoltage.png)
## 3. Fault soft turn off
### Why you need soft shut down
If you turn off IGBT fast after short circuit voltage over shoot due to di/dt may lead to IGBT destruction so you should turn off IGBT slowly but you have a limited time which is defined in IGBT datasheet as Tpsc if you don't turn IGBT off in this time your IGBT may fail 
![IGBT short circuit time](https://github.com/hidengach/open-source-IGBT-gate-driver/blob/master/WikiPics/TPSC.png)
### how soft Shutdown works
As you van see in the circuit when VCE saturation is more than a threshold Q3 base will be biased and it starts to decrease Q8 & Q9 voltage by R23,C38 RC filter this will bias Q8,Q9 in linear mode so gate voltage will decrease slowly if input pulse lowered at this time IGBT will turn off fast so D12 is used to hold input on


![soft shutdown circuit](https://github.com/hidengach/open-source-IGBT-gate-driver/blob/master/WikiPics/Soft%20shut%20down.png)
## Active auto reset dynamic VCE clamp
## Separate Ron and Roff
## VCE monitoring
## High side-Low side shoot thought protection (not tested yet)
## Adjustable VCE protection
## Mosfet gate clam
