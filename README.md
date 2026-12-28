# LiveCharts Classic

A maintenance fork of [LiveCharts 0.9.7](https://github.com/Live-Charts/Live-Charts)
for existing WPF and Windows Forms applications on .NET 8 and later.
Changes are limited to compatibility and a few bug fixes.

## Installation

Install the package for your UI framework. Both include the core library
as a dependency.

| Framework | NuGet package |
| --- | --- |
| WPF | `LiveCharts.Classic.Wpf` |
| Windows Forms | `LiveCharts.Classic.WinForms` |

To migrate, remove the original LiveCharts package references, install
the Classic package and rebuild. Assembly names and namespaces are
unchanged. The Classic assemblies are unsigned.

## Examples

Open `LiveCharts.Classic.slnx` in Visual Studio and run the WPF or WinForms project
under `Examples`.

## License

[MIT](LICENSE.TXT). Original work by Alberto Rodriguez and the
LiveCharts contributors.