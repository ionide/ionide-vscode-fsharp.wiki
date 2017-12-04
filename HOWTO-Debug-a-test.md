One way is to attach the debugger to a running `dotnet test`.

Add the following code at beginning of the test you want to debug, to wait the debugger

```fsharp
    while not(System.Diagnostics.Debugger.IsAttached) do
      System.Threading.Thread.Sleep(100)
    System.Diagnostics.Debugger.Break()
```

Now go in `Debug`, and launch configuration `.NET Core Attach`.

Select the test process, and debugger should attach go in debugging mode




