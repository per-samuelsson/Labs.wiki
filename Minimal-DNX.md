### Overview

Getting simple as possible DNX console application up and running, with minimal config, on different frameworks.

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

I also want to be able to grab the very latest bits of packages available, and hence I'll [configure NuGet to be up for that task](https://github.com/aspnet/Home/wiki/Configuring-the-feed-used-by-dnu-to-restore-packages).

Starting with an empty `project.json`. Just two braces, making it JSON-compatible.

### Using .NET Framework
The .NET framework CLR, 4.5|6. As with packages, I want the latest one there is, without building it myself. The -U switch to dnvm will do it.

`dnvm upgrade -U -arch x64`

List frameworks, and the active one: 'dnvm list'. This shows what I've got, and the active one.

### Using .NET Core
.NET Core 5.0 (dnxcore50) and coreclr.

`dnvm upgrade -U -arch x64 -runtime coreclr`