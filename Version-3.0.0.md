# New commands

- `F#: Change Workspace or Solution` will show the list to change sln or use the directory

# Changelog

- [Go-to for #load](#go-to-for-load-directive)
- [LineLenses, inlined CodeLenses replacement](#linelens)
- [Sln support](#sln)
- [Forge 2.0 support](#forge2)
- [Projects status enhancements](#projs-status)

<a name="go-to-for-load-directive"></a>
## Go-to for #load

ref [PR #517](https://github.com/ionide/ionide-vscode-fsharp/pull/517)

Implement "Go to Definition" for `#load`, `#r`, `#I` directives

[[images/gotoload.gif]]

<a name="linelens"></a>
## LineLenses, inlined CodeLenses replacement

ref [PR #510](https://github.com/ionide/ionide-vscode-fsharp/pull/510)

[[images/linelens.gif]]

For now it's disabled by default when code lenses is enabled.  
Fast way to enable it in setting:

```json
    "editor.codeLens": false,
    "FSharp.lineLens.enabled": "replaceCodeLens"
```

other settings can be configured with settings `FSharp.lineLens.*`


<a name="sln"></a>
## Sln support

ref [PR #480](https://github.com/ionide/ionide-vscode-fsharp/pull/480)

At start, peek in the workspace directory searching for sln and fsproj projects.
Based on mode setting (see below), the projects are loaded.

Modes using setting `FSharp.workspaceMode`

- `sln`  (**default**) -> prefer sln, if any. Use the sln if only one exists, ask user with list if multiple exists. load the directory if noone
- `directory` -> search starting from root directory (ignoring directories in `FSharp.excludeProjectDirectories` setting) for fspropj projects, up to `FSharp.workspaceModePeekDeepLevel` nested level of directories
- `ionideSearch`-> previous behaviour (legacy), search of fsproj in ionide side (the mode `directory` search using FSAC)

additional configurations:

- `FSharp.workspaceModePeekDeepLevel`: The deep level of directory hierarchy when searching for sln/projects. Default 2 ( so search up to `./src/SomeprojectDir/` )

<a name="forge2"></a>
## Forge 2.0 support


<a name="projs-status"></a>
## Projects status enhancements

Quality of life enhancement for projects loading

- Added project loading state progress to `F# Project Explorer` during initialization ( not yet loaded ->  loading -> failed -> loaded)
- Right click on failed loaded project in solution explorer (suffix `(load failed)`) -> `Show info about failed project loading`  -> see error info about loading.
- Right click on successfully loaded project in solution explorer -> `Show Project status` -> see info.
