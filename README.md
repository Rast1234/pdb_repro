# why pdb is generated?

Run basic build:

```bash
dotnet publish -o _publish
```

Observe exe + pdb in output, even though there are `DebugType=None` and `DebugSymbols=false` flags set

What really helps is the `CopyOutputSymbolsToPublishDirectory=false` but it's impossible to find this option
