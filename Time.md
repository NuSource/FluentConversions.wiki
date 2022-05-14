Usage:
```csharp
// Basic idea is:
FluentConvert.FromTime(input, TimeType.<UNIT>).To(TimeType.<UNIT>);

// Working example:
double weeks = 4;
double days = FluentConvert.FromTime(weeks, TimeType.Weeks).To(TimeType.Days);
Console.WriteLine($"{days} days."); // 28 days
```

Supported units:
- Years
- Months
- Weeks
- Days
- Hours
- Minutes
- Seconds
- Milliseconds