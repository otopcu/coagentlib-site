---
Modified: 2026-12-14
description: Choose the CoAgentLib packages and run the local SDK and CoMeta Editor.
---

# Install CoAgentLib

The SDK and editor are available for local testing. Public NuGet distribution is pending. To try a decision in your browser, open the [online test editor](https://cometa-editor.onrender.com/) and choose **Samples → WaterSampling → Run DeCo**. Use only non-sensitive test data.

## Choose what to install

| Goal | Package |
| --- | --- |
| Combine all seven coherence types and execute plans | **CoAgentLib** |
| Work with the agent cycle and conversations | CoAgentLib.Runtime |
| Implement plan contracts and a world model | CoAgentLib.Agent |
| Read and save networks | CoAgentLib.CoMeta.Models |
| Evaluate goals, actions and weighted links | CoAgentLib.DeCo |
| Use the CoLib constraint solver | CoAgentLib.Solver |
| Compose models, replay decisions and learn from outcomes | CoAgentLib.Cognition |
| Exchange FIPA ACL messages via [Fora RTI](https://otopcu.github.io/fora-site/) | CoAgentLib.HLA |
| Import C-BML Light orders | CoAgentLib.CBML |
| Author and replay models locally | CoAgentLib.CoMeta.Editor |

Start with **CoAgentLib**. NuGet restores Runtime and Cognition along with their dependencies. Add HLA or CBML when your application needs them. Install the editor separately as a .NET tool.

### Upgrade an earlier local build

The root namespace now matches the package name. Replace `using CogAgentLib;` with `using CoAgentLib;` and update any qualified names such as `CoAgentLib.Helpers.CRelayCommand`. Recompile your application and any dependent assemblies. The CoMeta namespace remains `CoherenceFramework.CoMeta`.

## Run the local SDK

Applications can target .NET 10 or 11. The examples below use Windows PowerShell and the .NET 11 SDK. For the editor, check that ASP.NET Core 11 is installed.

If you have a local SDK ZIP, extract it into an empty directory. Open PowerShell there. Keep the supplied NuGet.Config beside its packages folder. Read the version from README.txt and use it for every package.

```powershell
dotnet build Consumer.csproj -c Release --configfile NuGet.Config
dotnet bin/Release/net11.0/Consumer.dll
```

The agent first monitors the room. Look for `Execute inspect` and then `Execute boost` as evidence changes. To use the library in your own project, run the following from the extracted directory.

```powershell
$version = Read-Host "SDK version from README.txt"
dotnet new console -o MyAgent --framework net11.0 --no-restore
dotnet add MyAgent/MyAgent.csproj package CoAgentLib --version $version --no-restore
dotnet restore MyAgent/MyAgent.csproj --configfile NuGet.Config
```

Replace MyAgent/Program.cs with the following and run `dotnet run --project MyAgent --no-restore`. The solver has an independent assembly version.

```csharp
using CoAgentLib;

Console.WriteLine($"CoAgentLib {CoAgentVersion.Version}");
Console.WriteLine($"Assembly {CoAgentVersion.AssemblyVersion}");
Console.WriteLine($"Development {CoAgentVersion.IsDevelopment}");
Console.WriteLine($"CoLib {SolverInfo.Version}");
```

## Run CoMeta Editor

In the same session, install the editor into the tools directory and start it.

```powershell
dotnet tool install CoAgentLib.CoMeta.Editor --version $version --tool-path ./tools --configfile NuGet.Config
./tools/cometa.exe
```

Open the printed address. The [editor guide](manuals/cometa-editor.md) explains how to change the acceptance threshold and save a model. The local tool includes composition replay. The USV research comparisons require the source build.

## License and resources

CoAgentLib, CoLib and CoMeta Editor use [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) for original code. See LICENSE and THIRD-PARTY-NOTICES.txt in each package for scope and attributions.

[Project overview](https://sites.google.com/view/okantopcu/coagent) · [Manuals](manuals/index.md) · [Water sampling](examples/water-sampling.md) · [Support](support.md) · [Disclaimer](disclaimer.md)
