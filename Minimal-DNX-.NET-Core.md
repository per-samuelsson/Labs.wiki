
### Minimal DNX .NET Core application
Exploring the minimal .NET Core DNX application, as part of [Minimal DNX](Minimal-DNX).

The new Core .NET. Cool. A different beast for sure, but lets start of as in the previous section.

First, do

`dnvm upgrade -runtime coreclr -arch x64 -U`

and then see where we are at:

```
dnvm list

Active Version           Runtime Architecture Location                   Alias 
------ -------           ------- ------------ --------                   ----- 
       1.0.0-beta7-12321 clr     x64          C:\Users\Per\.dnx\runtimes       
  *    1.0.0-beta7-12330 coreclr x64          C:\Users\Per\.dnx\runtimes default
```

Now whats this? We have successfully brought down the Core CLR. Its also the active one for the process and the "default" alias have been moved to reference this latest runtime we've now "upgraded" to.

So let's just run our project then!

```
dnx . run

System.InvalidOperationException: Unable to load application or execute command '.'.
   at Microsoft.Dnx.ApplicationHost.Program.ThrowEntryPointNotfoundException(DefaultHost host, String applicationName, Exception innerException)
   at Microsoft.Dnx.ApplicationHost.Program.ExecuteMain(DefaultHost host, String applicationName, String[] args)
   at Microsoft.Dnx.ApplicationHost.Program.Main(String[] args)
--- End of stack trace from previous location where exception was thrown ---
   at System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw()
   at Microsoft.Dnx.Runtime.Common.EntryPointExecutor.Execute(Assembly assembly, String[] args, IServiceProvider serviceProvider)
   at Microsoft.Dnx.Host.Bootstrapper.RunAsync(List`1 args, IRuntimeEnvironment env, FrameworkName targetFramework)
   at Microsoft.Dnx.Host.RuntimeBootstrapper.ExecuteAsync(String[] args, FrameworkName targetFramework)
   at Microsoft.Dnx.Host.RuntimeBootstrapper.Execute(String[] args, FrameworkName targetFramework)
```

Oh. Not world war 3. But not a full moon party either. Let's see if we can TRACE any clues.

```
set DNX_TRACE=1
dnx . run

The servicing index file at: C:\Program Files (x86)\Microsoft DNX\Servicing\index.txt does not exist or could not be opened.
Loaded module: dnx.win32.coreclr.dll
Found export: CallApplicationMain
Information: [DomainManager] Using CoreCLR
Information: [LoaderContainer]: Load name=Microsoft.Dnx.ApplicationHost, Culture=neutral, PublicKeyToken=null
Information: [PathBasedAssemblyLoader]: Loaded name=Microsoft.Dnx.ApplicationHost, Culture=neutral, PublicKeyToken=null in 1ms
Information: [Bootstrapper] Runtime Framework: DNXCore,Version=v5.0
Information: [LoaderContainer]: Load name=Microsoft.Dnx.Runtime, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null
Information: [PathBasedAssemblyLoader]: Loaded name=Microsoft.Dnx.Runtime, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null in 0ms
Information: [LoaderContainer]: Load name=Microsoft.Dnx.Compilation.Abstractions, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null
Information: [PathBasedAssemblyLoader]: Loaded name=Microsoft.Dnx.Compilation.Abstractions, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null in 0ms
Information: [LoaderContainer]: Load name=Microsoft.Dnx.Compilation, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null
Information: [PathBasedAssemblyLoader]: Loaded name=Microsoft.Dnx.Compilation, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null in 0ms
Information: [DefaultHost]: Project path: C:\Users\Per\Git\per-samuelsson\Labs\mindnx\coreclr
Information: [DefaultHost]: Project root: C:\Users\Per\Git\per-samuelsson\Labs\mindnx\coreclr
Information: [DefaultHost]: Project configuration: Debug
Information: [DefaultHost]: Packages path: C:\Users\Per\.dnx\packages
Information: [Breadcrumbs] Breadcrumbs for servicing will not be written because the breadcrumbs folder (C:\ProgramData\Microsoft DNX\BreadcrumbStore) does not exist.
Information: [DependencyWalker]: Walking dependency graph for 'coreclr DNXCore,Version=v5.0'.
Information: [WalkContext]: Graph walk stage 1 took in 0ms
Information: [DependencyWalker]: Graph walk took 0ms.
Information: [WalkContext]: Populate took 9ms
Information: [DependencyWalker]: Resolved dependencies for coreclr in 10ms
Information: [LoaderContainer]: Load name=., Culture=neutral, PublicKeyToken=null

System.InvalidOperationException: Unable to load application or execute command '.'.
  [...]
```

Without having no real knowledge about the (rather customizable) bootstrapping of DNX, it looks like `coreclr` will consider `.` as the application name. This is just a guess, but I'll try a different approach:

```
dnx run

The servicing index file at: C:\Program Files (x86)\Microsoft DNX\Servicing\index.txt does not exist or could not be opened.
Loaded module: dnx.win32.coreclr.dll
Found export: CallApplicationMain
Information: [DomainManager] Using CoreCLR
Information: [LoaderContainer]: Load name=Microsoft.Dnx.ApplicationHost, Culture=neutral, PublicKeyToken=null
Information: [PathBasedAssemblyLoader]: Loaded name=Microsoft.Dnx.ApplicationHost, Culture=neutral, PublicKeyToken=null in 1ms
Information: [Bootstrapper] Runtime Framework: DNXCore,Version=v5.0
Information: [LoaderContainer]: Load name=Microsoft.Dnx.Runtime, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null
Information: [PathBasedAssemblyLoader]: Loaded name=Microsoft.Dnx.Runtime, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null in 0ms
Information: [LoaderContainer]: Load name=Microsoft.Dnx.Compilation.Abstractions, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null
Information: [PathBasedAssemblyLoader]: Loaded name=Microsoft.Dnx.Compilation.Abstractions, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null in 0ms
Information: [LoaderContainer]: Load name=Microsoft.Dnx.Compilation, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null
Information: [PathBasedAssemblyLoader]: Loaded name=Microsoft.Dnx.Compilation, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null in 0ms
Information: [DefaultHost]: Project path: C:\Users\Per\Git\per-samuelsson\Labs\mindnx\coreclr
Information: [DefaultHost]: Project root: C:\Users\Per\Git\per-samuelsson\Labs\mindnx\coreclr
Information: [DefaultHost]: Project configuration: Debug
Information: [DefaultHost]: Packages path: C:\Users\Per\.dnx\packages
Information: [Breadcrumbs] Breadcrumbs for servicing will not be written because the breadcrumbs folder (C:\ProgramData\Microsoft DNX\BreadcrumbStore) does not exist.
Information: [DependencyWalker]: Walking dependency graph for 'coreclr DNXCore,Version=v5.0'.
Information: [WalkContext]: Graph walk stage 1 took in 0ms
Information: [DependencyWalker]: Graph walk took 1ms.
Information: [WalkContext]: Populate took 10ms
Information: [DependencyWalker]: Resolved dependencies for coreclr in 11ms
Information: [LoaderContainer]: Load name=coreclr, Culture=neutral, PublicKeyToken=null

System.BadImageFormatException: Bad IL format.
   at System.Runtime.Loader.AssemblyLoadContext.LoadFromPath(IntPtr ptrNativeAssemblyLoadContext, String ilPath, String niPath, ObjectHandleOnStack retAssembly)
   at System.Runtime.Loader.AssemblyLoadContext.LoadFromAssemblyPath(String assemblyPath)
   at Microsoft.Dnx.Host.PathBasedAssemblyLoader.Load(AssemblyName assemblyName)
   at Microsoft.Dnx.Host.LoaderContainer.Load(AssemblyName assemblyName)
   at Microsoft.Dnx.Runtime.Loader.AssemblyLoaderCache.GetOrAdd(AssemblyName name, Func`2 factory)
   at System.Runtime.Loader.AssemblyLoadContext.LoadFromAssemblyName(AssemblyName assemblyName)
   at Microsoft.Dnx.Runtime.DefaultHost.GetEntryPoint(String applicationName)
   at Microsoft.Dnx.ApplicationHost.Program.ExecuteMain(DefaultHost host, String applicationName, String[] args)
   at Microsoft.Dnx.ApplicationHost.Program.Main(String[] args)
--- End of stack trace from previous location where exception was thrown ---
   at System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw()
   at Microsoft.Dnx.Runtime.Common.EntryPointExecutor.Execute(Assembly assembly, String[] args, IServiceProvider serviceProvider)
   at Microsoft.Dnx.Host.Bootstrapper.RunAsync(List`1 args, IRuntimeEnvironment env, FrameworkName targetFramework)
   at Microsoft.Dnx.Host.RuntimeBootstrapper.ExecuteAsync(String[] args, FrameworkName targetFramework)
   at Microsoft.Dnx.Host.RuntimeBootstrapper.Execute(String[] args, FrameworkName targetFramework)
```

Aiiihgt. Still not knowing for sure, but I might have been right in my guess. I remember having read somewhere that `dnx . run` was just sugaring, so maybe the same kind of thing is not all in place in Core CLR.

After some reading on the world wide web, I found quite a few things. First, `dnx run` rather than `dnx . run` seems to be the new deal. So I´ll adapt to that. And then - about the Bad IL format error - I finally arrived [at this](https://github.com/aspnet/dnx/issues/2355). And its no joke either. Just by chance, I happend to pick that name for my folder, and that blew it all up. How unlucky can one be?

Anyway, to the rescue: `move coreclr core_clr`. Lets recap the spot we're in:

```
\per-samuelsson\Labs\mindnx\core_clr
  Program.cs
  project.json
```

The content of the files are still at the [initial setup](https://github.com/per-samuelsson/Labs/wiki/Minimal-DNX); the source code just print a string to the console, and the project file is empty.

With the naming issue out of the way, time to run again.