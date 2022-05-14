Usage:
```csharp
// Basic idea is:
FluentConvert.FromDistance(input, DistanceType.<UNIT>).To(DistanceType.<UNIT>);

// Working example:
double inches = 100.0;
double meters = FluentConvert.FromDistance(inches, DistanceType.Inches).To(DistanceType.Meters);
Console.WriteLine($"{meters} meters."); // 2.5399999999972569 meters.
```

Supported units:
- Imperial
  - Inches
  - Feet
  - Yards
  - Miles
  - Nautical Miles
- Metric
  - Yotameters
  - Zetameters
  - Exameters
  - Petameters
  - Terameters
  - Gigameters
  - Megameters
  - Kilometers
  - Hectometers
  - Decameters
  - Meters
  - Decimeters
  - Centimeters
  - Millimeters
  - Micrometers
  - Nanometers
  - Picometers
  - Femtometers
  - Attometers
  - Zeptometers
  - Yoctometers