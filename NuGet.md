# LiveCharts Classic

A maintenance fork of LiveCharts 0.9.7 for .NET 8 and later.

For WPF, install **LiveCharts.Classic.Wpf**. It brings in **LiveCharts.Classic**
automatically. The core package alone contains the platform-independent chart model.

Remove references to the original LiveCharts and LiveCharts.Wpf packages before
installing this fork. Both distributions use the same assembly names. Rebuild
your application because the Classic assemblies are unsigned.

Existing WPF namespace declarations stay the same.

```xml
xmlns:lvc="clr-namespace:LiveCharts.Wpf;assembly=LiveCharts.Wpf"
```

[Source and issues](https://github.com/mkruijver/Live-Charts-Classic)
