# 1.Short pulse suppression
Short pulse suppression realized by a RC filter which you can see in the picture below
* for more information about short pulse you can read Fuji [REH984e](https://www.fujielectric.com/products/semiconductor/model/igbt/application/box/doc/pdf/REH984e/REH984e.pdf) section 3.4 
* you can find RC circuit tutorials [HERE](https://www.electronics-tutorials.ws/filter/filter_2.html) 
![RC filter](https://github.com/hidengach/open-source-IGBT-gate-driver/blob/master/WikiPics/short%20pulse%20suppresion.png)

# 2.Under voltage protection
When voltage is less than (D19 breakdown voltage + Q5 Vbe) Q5 will be off and Q3 base will be driven by R27 and R26 and soft shutdown will be initiated
![under voltage protection](https://github.com/hidengach/open-source-IGBT-gate-driver/blob/master/WikiPics/Undervoltage.png)
# Fault soft turn off
If you turn off IGBT fast after short circuit voltage over shoot due to di/dt may lead to IGBT destruction so you should turn off IGBT slowly
# Active auto reset dynamic VCE clamp
# Separate Ron and Roff
# VCE monitoring
# High side-Low side shoot thought protection (not tested yet)
# Adjustable VCE protection
# Mosfet gate clam