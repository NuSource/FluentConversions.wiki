Usage:
```csharp
// Basic idea is:
FluentConvert.FromTemperature(input, TemperatureType.<UNIT>).To(TemperatureType.<UNIT>);

// Working example:
double fahrenheit = 50.0;
double kelvin = FluentConvert.FromTemperature(fahrenheit, TemperatureType.Fahrenheit).To(TemperatureType.Kelvin);
Console.WriteLine($"{kelvin} K."); // 283.15 K.
```

Supported units:
- Celsius
- Fahrenheit,
- Kelvin