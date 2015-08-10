### Overview

Getting the simplest possible DNX console application up and running, with minimal config, on different frameworks.

### Setup
The environment:
* Fresh box, no DNX (and no DNVM), no VS 2015.
* Win 7

First, bring down DNVM. The `dnvm` command-line tool is used to download and install different versions of the DNX runtime. [Here's](http://docs.asp.net/en/latest/getting-started/installing-on-windows.html#install-the-net-version-manager-dnvm) the approach I'll use to get it. 

I also want to be able to grab the very latest bits of packages available. Hence I'll [configure NuGet to be up for that task](https://github.com/aspnet/Home/wiki/Configuring-the-feed-used-by-dnu-to-restore-packages).

Then the source code of the minimal application.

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

Making us end up at:

```
\Users\Per\proj\[config]
  Program.cs
  project.json
```

### Using .NET Framework
Our standard .NET framework CLR.

`dnvm upgrade -runtime clr -arch x64 -U`

This bring down the latest CLR runtime, and as with packages, I want the latest build there is. The -U switch to dnvm will do it.

See what we got.

```
dnvm list

Active Version           Runtime Architecture Location                   Alias 
------ -------           ------- ------------ --------                   ----- 
  *    1.0.0-beta7-12321 clr     x64          C:\Users\Per\.dnx\runtimes default
```

Lets run it:

```
dnx . run
Hello minified
```

Works straight out the box!

So build it:

```
dnu build
```

Says it succeeded, but there is indeed an error shown in the output:

```
Microsoft .NET Development Utility CLR-x64-1.0.0-beta7-12321

Building net for DNX,Version=v4.5.1
  Using Project dependency net 1.0.0
    Source: C:\Users\Per\Git\per-samuelsson\Labs\mindnx\net\project.json

  Using Assembly dependency fx/mscorlib 4.0.0.0
    Source: C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.5.1\mscorlib.dll

  Using Assembly dependency fx/System 4.0.0.0
    Source: C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.5.1\System.dll

  Using Assembly dependency fx/System.Core 4.0.0.0
    Source: C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.5.1\System.Core.dll

  Using Assembly dependency fx/Microsoft.CSharp 4.0.0.0
    Source: C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.5.1\Microsoft.CSharp.dll

\mindnx\net\project.lock.json(1,0): error: The expected lock file doesn't exist. Please run "dnu restore" to generate a new lock file.

Total build time elapsed: 00:00:03.2204942
Total projects built: 1
```

### Using .NET Core
.NET Core 5.0 (dnxcore50) and coreclr.

`dnvm upgrade -U -arch x64 -runtime coreclr`