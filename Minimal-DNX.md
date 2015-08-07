### Overview

Getting simple as possible DNX console application up and running, with minimal config, on different frameworks.

```C#
public class Program {
  static void Main() {
    System.Console.WriteLine("Hello minified");
  }
}
```

### Setup and preparation
* Fresh box, no DNX (and no DNVM), no VS 2015.
* Win 7

#### Bring down DNVM
Here the approach I'll use to [get the DNVM](http://docs.asp.net/en/latest/getting-started/installing-on-windows.html#install-the-net-version-manager-dnvm).

#### Configure NuGet unstable feeds (optional)
I also want to be able to grab the very latest bits of packages available, and hence I'll [configure NuGet to be up for that task](https://github.com/aspnet/Home/wiki/Configuring-the-feed-used-by-dnu-to-restore-packages).

#### Creating the minimum files
The source code from above

**Program.cs**
```C#
public class Program {
  static void Main() {
    System.Console.WriteLine("Hello minified");
  }
}
```
And an empty `project.json`. Just two braces, making it JSON-compatible.

**project.json**
```
{}
```

Making us have:

```
\Users\Per\proj\dnxmin
  Program.cs
  project.json
```
### Using .NET Framework
The .NET framework CLR, 4.5|6. As with packages, I want the latest one there is, without building it myself. The -U switch to dnvm will do it.

`dnvm upgrade -U -arch x64`

List frameworks, and the active one.

```
dnvm list

Active Version           Runtime Architecture Location                   Alias 
------ -------           ------- ------------ --------                   ----- 
  *    1.0.0-beta7-12321 clr     x64          C:\Users\Per\.dnx\runtimes default
```

Lets go:

```
dnx . run
Hello minified
```

### Using .NET Core
.NET Core 5.0 (dnxcore50) and coreclr.

`dnvm upgrade -U -arch x64 -runtime coreclr`