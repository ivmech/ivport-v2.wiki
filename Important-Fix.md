# Please Consider It For Only Ivport V2 Dual which has Stackable SMD Headers

If you dont get both **0x70** address as shown like below. You need to apply this fix to your Ivport V2 Dual boards.

```shell
root@ivport:~/ivport-v2 $ i2cdetect -y 1
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
70: -- -- -- -- -- -- -- --
```
GND polygon on top layer should be connected GND polygon on bottom layer of PCB.

### Top View

![alt ivport v2 dual fix](https://raw.githubusercontent.com/ivmech/ivport/master/images/ivport_v2_fix_01.jpg)

### Bottom View

![alt ivport v2 dual fix](https://raw.githubusercontent.com/ivmech/ivport/master/images/ivport_v2_fix_02.jpg)

Note: This issue has been fixed since 01.09.2018.