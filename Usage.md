Connect your DS18B20 and just use it in your solutions like 
```csharp
    class Reader {
        internal async void ReadTempFromAll() {
            using (ComPort com1 = new ComPort("COM1")) {
                await FindAndReadTemp(com1);
            }
        }

        private async Task FindAndReadTemp(ComPort comPort) {
            List<Ds18B20> devices = await FindDevices(comPort);
            while (true) {
                foreach (var ds18B20 in devices) {
                    float temper = await ds18B20.ReadTemperature();
                    Console.WriteLine(ds18B20.IdString + " " + temper);
                    Thread.Sleep(200 + ds18B20.Id.Sum(b => (int)b));
                }
            }
        }

        private async Task<List<Ds18B20>> FindDevices(ComPort comPort) {
            List<Ds18B20> devices = new List<Ds18B20>();
            SearchSlaves ss = new SearchSlaves();

            bool result = await ss.Search(comPort);

            if (result) {
                foreach (byte[] id in ss.IdList) {
                    // it sets a temperature readings resoluution when creating these objects also
                    devices.Add(new Ds18B20(id, comPort));
                }
            }
            return devices;
        }
    }
```
