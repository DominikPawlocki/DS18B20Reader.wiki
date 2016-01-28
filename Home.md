# DS18B20, RS232 PC and .NET

There is a lot of libraries for reading a temperature from DS18B20 sensor, but... 
unfortunately none of them (or I havent found any) targets plain .NET without any native dll's or microcontroller related things. Most of them uses calls to native TMEX driver (IBFS32.dll). 

This library uses plain [System.IO.Ports.SerialPort](https://msdn.microsoft.com/pl-pl/library/system.io.ports.serialport(v=vs.110).aspx) to communicate with a ds18B20.

This is a gathered and cleared version of code which I found on Russian forum under this link 
[origin](http://www.microchip.su/showthread.php?t=4473) of  a user called vozmen.

I added:
- CRC checking
- async/await calls
- code refractor and clean.

Maybe it will be useful for somebody who want to read the temperature in own C# solution.