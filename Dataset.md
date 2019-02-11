The data was taken from the Microsoft Malware Classification Challenge. The uncompressed data is nearly about half terabyte. 

#### The data files are in two formats:
1. hexadecimal format  
2. asm format 

Data can be found from following Google Storage Path: gs://uga-dsp/project1/files

#### Each of the BinaryHex file looks something like as follows:
![](https://github.com/dsp-uga/Team-Zentyal-P1/raw/master/images/Byte_File_Example.jpg)

The first hexadecimal token of each line, looking something like 00401000, is just the line pointer and can be safely ignored (as these will appear throughout many of the files, not unlike articles in natural language). The other hexadecimal pairs, however, are the code of the malware instance itself and should be used to predict the malware’s family.

#### Each of the asm file looks something like as follows:
![](https://github.com/dsp-uga/Team-Zentyal-P1/raw/master/images/Asm_File_Example.jpg)