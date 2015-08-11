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

Time to get into the real deal!

* [Minimal DNX .NET](https://github.com/per-samuelsson/Labs/wiki/Minimal-DNX-.NET)
* [Minimal DNX .NET Core](https://github.com/per-samuelsson/Labs/wiki/Minimal-DNX-.NET-Core)

### Using .NET Framework
Our standard .NET framework CLR.

`dnvm upgrade -runtime clr -arch x64 -U`

This bring down the latest CLR runtime, and as with packages, I want the latest build there is. The -U switch will do it.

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

Says it built, and there are artifacts on my drive, but there is indeed an error shown in the output:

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

C:\Users\Per\Git\per-samuelsson\Labs\mindnx\net\project.lock.json(1,0): error: The expected lock file doesn't exist. Please run "dnu restore" to generate a new lock file.

Total build time elapsed: 00:00:03.2204942
Total projects built: 1
```

OK, then lets do that restore.

```
Microsoft .NET Development Utility CLR-x64-1.0.0-beta7-12321

Restoring packages for C:\Users\Per\Git\per-samuelsson\Labs\mindnx\net\project.json
  CACHE https://www.myget.org/F/aspnetvnext/api/v2/
  CACHE https://www.nuget.org/api/v2/
Writing lock file C:\Users\Per\Git\per-samuelsson\Labs\mindnx\net\project.lock.json
Restore complete, 389ms elapsed

NuGet Config files used:
    C:\Users\Per\AppData\Roaming\NuGet\NuGet.Config

Feeds used:
    https://www.myget.org/F/aspnetvnext/api/v2/
    https://www.nuget.org/api/v2/
```

And then start over cleaning up and build again:

```
rmdir /s/q bin
dnu build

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

Build succeeded.
    0 Warning(s)
    0 Error(s)

Time elapsed 00:00:03.2048466
Total build time elapsed: 00:00:03.2587592
Total projects built: 1
```

Success building! So lets verify our artifact(s).

```
dir bin\debug\dnx451

net.dll
net.pdb
net.xml
```

Two notable things here: **(a)** without any framework configuration at all in the configuration, `dnu` will choose to build for 4.5.1 (at the time of writing obv). Thats fine I guess, although there is a version 4.6 available. And **(b)**, without any configuration - and even though it *runs* as an application - `dnu` will build us a class library, not an executable.

For **(a)**, I wont bother right now. 

For **(b)**, my first thought was that its possibly neccessary to confgirugre the compiler somehow, and I started studying the format of the `project.json` looking [here](https://github.com/aspnet/Home/wiki/Project.json-file) and [here](http://json.schemastore.org/project). I especially studied the `compilationOptions` (obv), but to no prevail. Then it stroke me that in DNX, building executables might actually make no sense, since we are now in a different kind of environment, i.e. hosted. Why do I need an `.exe` when DNX will bootstrap my code (including an entrypoint) if I just export one? I still haven't got this confirmed, but I will assume that for now, and with that, I will consider the current minimal dnx setup for the standard .NET CLR a wrap.