For the TAIKO VR mode, I am using a slightly modified PPSSPP.
The base code is taken from the PPSSPP repository :+1: 
[PPSSPP Repository](https://github.com/hrydgard/ppsspp/)

Revision: 8dceaedf9127d6cc2ba662ab496f2234be06e3b6
Author: Henrik Rydgård <hrydgard@gmail.com>
Date: 6/10/2016 4:37:07 PM
Message:
Merge pull request #8808 from unknownbrackets/reporting

I am including the RawInput.cpp code I used to deal with the WM_CHAR message to propagate it properly.
It enables me to simulate key stroke from the other application.