### Overview

Getting simples possible DNX console application up and running, with minimal config, on different frameworks.

```C#
public class Program {
  static void Main() {
    System.Console.WriteLine("Hello minified");
  }
}
```

### Setup
* Fresh box, no DNX (and no DNVM), no VS 2015.
* Win 7

### Shared approach
Here the approach I'll use to [get the DNVM](http://docs.asp.net/en/latest/getting-started/installing-on-windows.html#install-the-net-version-manager-dnvm).

### Using .NET Framework
The .NET framework CLR, 4.5|6.

### Using .NET Core
.NET Core 5.0 (dnxcore50) and coreclr.