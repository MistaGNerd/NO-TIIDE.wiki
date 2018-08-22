### Offset(hex)
0x00 - 0x07:    "\*\*TI83\*\*"  
0x08 - 0x0B:    0x1A, 0x0A, 0x00 (For the 85/86 - 0C instead of 0A)  
0x0C - 0x34:    Comment  
0x35 - 0x36:    File length - $39 = Size of all data in the .8xx file from byte $37 to last byte before checksum

### Variable Header
0x37 - 0x38:    Variable header length = 0B 00  
0x39 - 0x41:    Variable Header  
* 0x39 - 0x3A:    Length of data (word)  
* 0x3B       :    Program Type - 5=Unprotected, 6= Protected  
* 0x3C - 0x43:    Program Name (0-filled)  

### Data
0x44 - 0x45:    Length of data  
0x46 - 0x47:    Length of program  
0x50 - 0x??:    Program Data  
0x?? -  EOF:    Checksum (word)  


### Notes
 * All the length are one word, with Least Significant Byte first

 * Length of program = the length of all the program data (incredible !)

 * Length of data = length of program + 2 (cause it is length of the datablock,
   which contains program length(2 bytes) + program data)

 * Word at 35-36 = length of program + $11 (17)

 * The checksum is one word, the sum of all the bytes from byte 37 to
   the last byte before the checksum, modulo 2^16-1 to fit in one word


### Thanks
* Florent Dhordain <flo.dh@usa.net> for this original file.
* Sami Khawam <sKhawam@bigfoot.com> for input about general .8?? files (especially .83b), and for providing (W)tran8x(32), of course!
* Movax <movax@algonet.se> for telling me the variable header length was 0b 00.