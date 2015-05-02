# 7segment 4bit wiring :hammer: :hammer: :hammer: 

## pins identification
[[https://github.com/oferhaviv/Arduino/blob/master/sevenSegmentLEDs/images/wiring-pin%20indentification.png]]

it is recommend to follow this wiring to make the sample working...
+ Digits pins: 2,3,4,5
+ Segment pins: 6,7,8,9,10,11,12
+ Point pin (if you have one): 13 

## wiring :1234: 
arduino pin vs. 7 segment pin 
* 2 -> 12 (resistor 1K)
* 3 -> 9 (resistor 1K)
* 4 -> 8 (resistor 1K)
* 5 -> 6 (resistor 1K)
* 6 -> 11
* 7 -> 7
* 8 -> 4
* 9 -> 2
* 10 -> 1
* 11 -> 10
* 12 -> 5
* 13 -> 3 (if you have point)