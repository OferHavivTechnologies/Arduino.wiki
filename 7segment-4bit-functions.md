# 7segment 4bit functions list:

## Must use function
1. void begin(); 
`begin is very common and actually doing pinMode OUPUT to all related pins`

## Most common functions
1. void sendNumber(unsigned int num);
`The major function - send a number and it will show up on the 7seg 4bit`
1. void sendNumber( float num, int numbersAfterDot);
`this function is pretty similar to the previous but you can use fractions and choose how many digits after the point to show. if choose to use it, you must init the point PIN with dotSupport function`
1. void refresh();
`this function can be use in the loop to keep the lights on if need`

## Optional functions
1. void SegmentsPins (int segmentPins[]);
`i put some default wiring and its common one - you can choose different and change the segment pins`
1. void DigitsPins (int digitPins[]);
`i put some default wiring and its common one - you can choose different and change the digits pins`
1. void zeroWhenClear (bool zero);
`you can choose to have zero digits when empty - e.g. 48 will be present as 0048`
1. void dotSupport (bool dotSupport, int dotPIN);
`must use this function when try to present fractions, define the point pin`