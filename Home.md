# DS18B20, RS232 PC and .NET

There is a lot of libraries for reading a temperature from DS18B20 sensor, but... 
unfortunately none of them (or I havent found any) targets plain .NET without any native dll's or microcontroller related things. Most of them uses calls to native TMEX driver (IBFS32.dll). 

This library uses plain [System.IO.Ports.SerialPort](https://msdn.microsoft.com/pl-pl/library/system.io.ports.serialport(v=vs.110).aspx) to communicate with a ds18B20.