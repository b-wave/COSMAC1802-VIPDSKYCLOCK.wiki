# Welcome to the COSMAC1802-VIPDSKYCLOCK wiki!

This project started as a test to see if a COSMAC 1082 VIP Microcomputer I built back in 1979 - 1980 still worked.  It had been sitting on a shelf in my garage (not the cleanest environment) and was covered with dust and cobwebs.  This version was actually the 3rd version I built which was a clone of the RCA COSMAC VIP trainer.  The first two versions had 256 -bytes of RAM and 8 toggle switches and LEDs to enter programs. The 1802 video chip was a break through technology for the late 1970's and when I built this it was the first computer my friends and family had ever seen. The CDP1982 chip has some 5000 transistors and a 2MHZ clock speed and was rumored to be the first "space rated" microprocessor.  

The other fascinating technology from about that era was the Apollo Guidance Computer or (AGC). I have heard that a modern wrist watch has a much power as that machine - not true- I decided a "useful" project would be a video clock, so I combined the two to come up with this project. (at least the display part of the AGC called the Display Keyboard (DSKY).  

## History
Only a switch, power wires, and a brief cleaning the COSMAC powered up. After resurrecting the computer, it powered up and the "Q" LED flashed to the key presses.  I had somehow remembered to hold in the "C" key and cycle the momentary switch would evoke the VIP MONITOR ROM.  I had no idea if the display worked.  I found a notebook with lots of info and keyed in a quick program to flash the LED - in the blind.


0000: 7A F8 0F BF 2F 9F 3A 04
0008: 31 00 7B 30 01 00 00 00
it works!

This is a work in progress so stay tuned...  I will put up some pictures and a few documents soon.

## Some useful links: 
 If you don't happen to have a 1979 COSMAC you can still run this program using this very nice simulator.  This emulator made writing debugging this extremely easy.  [Emma02](http://emma02.hobby-site.com/)  These tools were not available  when I struggled with writing software, this along with this cross assembler [A18 Cross Assembler](http://www.retrotechnology.com/memship/a18.html)