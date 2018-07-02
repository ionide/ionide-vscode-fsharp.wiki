One way is to attach the debugger to a running `dotnet test`.

Add the following code at beginning of the test you want to debug, to wait the debugger

```fsharp
    if not(System.Diagnostics.Debugger.IsAttached) then
      printfn "Please attach a debugger, PID: %d" (System.Diagnostics.Process.GetCurrentProcess().Id)
    while not(System.Diagnostics.Debugger.IsAttached) do
      System.Threading.Thread.Sleep(100)
    System.Diagnostics.Debugger.Break()
```

Run the tests, usually with `dotnet test`, who will wait until the debugger is attached

Now in vscode go in `Debug`, and launch configuration `.NET Core Attach`.

Select the test process, and debugger should attach go in debugging mode


NOTE you can filter the test to run with `dotnet test --filter "TestName"`

NOTE see the complete list of tests with `dotnet test --list-tests`


