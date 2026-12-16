[![License](https://img.shields.io/github/license/SkyCD/SkyCD.Resource.Icons.LlmBackends?style=flat-square&label=license&color=blue&logo=opensourceinitiative&logoColor=white)](https://github.com/SkyCD/SkyCD.Resource.Icons.LlmBackends/blob/main/LICENSE)
[![Release](https://img.shields.io/github/v/release/SkyCD/SkyCD.Resource.Icons.LlmBackends?style=flat-square&sort=semver&logo=github&logoColor=white&label=release&color=brightgreen)](https://github.com/SkyCD/SkyCD.Resource.Icons.LlmBackends/releases)
[![Build](https://img.shields.io/github/actions/workflow/status/SkyCD/SkyCD.Resource.Icons.LlmBackends/ci.yml?style=flat-square&branch=main&logo=github&logoColor=white&label=build)](https://github.com/SkyCD/SkyCD.Resource.Icons.LlmBackends/actions/workflows/ci.yml?branch=main)
[![NuGet downloads](https://img.shields.io/nuget/dt/SkyCD.Resource.Icons.LlmBackends?style=flat-square&logo=nuget&logoColor=white&label=NuGet%20downloads)](https://www.nuget.org/packages/SkyCD.Resource.Icons.LlmBackends)
[![.NET](https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fraw.githubusercontent.com%2FSkyCD%2FSkyCD.Resource.Icons.LlmBackends%2Fmain%2FSkyCD.Resource.Icons.LlmBackends.csproj&query=%2F%2FTargetFramework%5B1%5D&label=.NET&color=512BD4&logo=dotnet&logoColor=white)](https://learn.microsoft.com/en-us/dotnet/core/versions/)

# SkyCD.Resource.Icons.LlmBackends

This library hands a program the logo of a model runner installed on the user's own computer, so a list of backends
can show each project's own mark instead of a generic placeholder. `BackendIcons.OpenIcon` returns the packaged
multi-size ICO for a backend id and `BackendIcons.OpenPng` one PNG frame at an exact size, each as a stream. The
artwork is compiled into the assembly, taken once from each product's own repository at a fixed revision, so nothing
is fetched while a program runs and the icons work offline.

## Why this library?

The logos are compiled into one managed DLL, taken once from each project's own repository at a pinned submodule
revision, so a program shows a real backend icon offline and never picks an OS-specific package. Nothing is installed
alongside it: the library declares no NuGet dependencies, and [SkiaSharp](https://github.com/mono/SkiaSharp), which
builds the ICO frames, stays in `tools/IconBuild` and never reaches the package. Each upstream license file is packed
under `licenses/<id>/`.

## Installation

### From the SkyCD NuGet feed

Published versions are in GitHub Packages at `https://nuget.pkg.github.com/SkyCD/index.json`, which needs
package-read credentials even for public packages: a classic PAT with `read:packages`, or `GITHUB_TOKEN`
with `packages: read` in a workflow.

```powershell
dotnet nuget add source https://nuget.pkg.github.com/SkyCD/index.json --name skycd
dotnet add package SkyCD.Resource.Icons.LlmBackends --version 0.2.0
```

Map the exact package ID to the `skycd` source with NuGet source mapping. The later `v0.2.1` tag packaged
the separate `SkyCD.Resource.Icons.Lobe` project, so `0.2.0` is the newest package under this ID.

### From source

You need the current .NET SDK and the submodules, because the icon generator reads the source images during
the build and reports `Cannot decode '<path>'. Initialize the upstream Git submodules.` without them.

```sh
git clone https://github.com/SkyCD/SkyCD.Resource.Icons.LlmBackends.git
cd SkyCD.Resource.Icons.LlmBackends
git submodule update --init --depth 1
dotnet restore SkyCD.Resource.Icons.LlmBackends.csproj --locked-mode
dotnet pack SkyCD.Resource.Icons.LlmBackends.csproj -c Release --no-restore -p:PackageVersion=0.2.0 -o artifacts
```

Then add `artifacts` as a local NuGet feed.

## Usage

Resolve an icon by backend id and read a stream.

```csharp
using SkyCD.Resource.Icons.LlmBackends;

using Stream? icon = BackendIcons.OpenIcon("ollama");      // the whole seven-frame ICO
using Stream? logo = BackendIcons.OpenPng("ollama", 16);   // one PNG frame at 16 px
using Stream? none = BackendIcons.OpenPng("ollama", 17);   // null: no 17 px frame exists
```

`OpenIcon` returns the whole multi-resolution ICO for a toolkit that picks its own size, and `OpenPng` one
PNG frame at an exact size. Both return `null` rather than throwing for an unknown id, a size below 1 or
above 256, or a size the ICO lacks, such as 17. The five ids compiled into the package are `colibri`, `jan`,
`ollama`, `llamacpp`, and `vllm`, each with frames at 16, 24, 32, 48, 64, 128, and 256 px, where 256 is the
zero dimension byte. `OpenPng` closes the ICO stream and returns read-only memory; callers dispose each stream.

### Backend icon previews

| Backend | Upstream artwork, linked to the pinned source file |
| --- | --- |
| Colibrì | <a href="https://github.com/JustVugg/colibri/blob/e479104ae01bdc40ce81e675299b1d230891b321/desktop/src-tauri/icons/128x128.png"><img src="https://raw.githubusercontent.com/JustVugg/colibri/e479104ae01bdc40ce81e675299b1d230891b321/desktop/src-tauri/icons/128x128.png" width="32" height="32" alt="Colibrì desktop application icon"></a> |
| Jan | <a href="https://github.com/janhq/jan/blob/49a84bdeaebdfc0f36c00f252eb638f516a48432/src-tauri/icons/icon.png"><img src="https://raw.githubusercontent.com/janhq/jan/49a84bdeaebdfc0f36c00f252eb638f516a48432/src-tauri/icons/icon.png" width="32" height="32" alt="Jan desktop application icon"></a> |
| Ollama | <a href="https://github.com/ollama/ollama/blob/8ae8acb81afba9c3c67adf08190964eb7d1207ef/docs/images/favicon.png"><img src="https://raw.githubusercontent.com/ollama/ollama/8ae8acb81afba9c3c67adf08190964eb7d1207ef/docs/images/favicon.png" width="32" height="32" alt="Ollama documentation favicon"></a> |
| llama.cpp | <a href="https://github.com/ggml-org/llama.cpp/blob/296901983700f3c37449bcb555d85d27150a679d/examples/server/public_legacy/favicon.ico"><img src="https://raw.githubusercontent.com/ggml-org/llama.cpp/296901983700f3c37449bcb555d85d27150a679d/examples/server/public_legacy/favicon.ico" width="32" height="32" alt="llama.cpp earlier server favicon"></a> |
| vLLM | <a href="https://github.com/vllm-project/vllm/blob/f9d1824a770f01e681fef8adb4b4bbe506e080aa/docs/assets/logos/vllm-logo-only-light.png"><img src="https://raw.githubusercontent.com/vllm-project/vllm/f9d1824a770f01e681fef8adb4b4bbe506e080aa/docs/assets/logos/vllm-logo-only-light.png" width="32" height="32" alt="vLLM documentation logo"></a> |

## Testing & Quality

There is no test project; the packaged artwork is verified instead. The "Build and publish" workflow
(`.github/workflows/ci.yml`) runs, in order:

```sh
git submodule update --init --depth 1
dotnet restore SkyCD.Resource.Icons.LlmBackends.csproj --locked-mode
dotnet format SkyCD.Resource.Icons.LlmBackends.csproj --verify-no-changes --no-restore
dotnet format tools/IconBuild/IconBuild.csproj --verify-no-changes --no-restore
dotnet pack SkyCD.Resource.Icons.LlmBackends.csproj -c Release --no-restore -p:PackageVersion=0.2.0 -o artifacts
dotnet run --project tools/IconBuild -c Release --no-build -- verify artifacts/SkyCD.Resource.Icons.LlmBackends.0.2.0.nupkg
```

The same tool has a `generate` half, called by the `GenerateBackendIcons` target: it decodes the five image paths
in `tools/IconBuild/Program.cs` from the submodule checkout, resizes each proportionally, centers it on a
transparent square canvas, and writes one ICO per backend to embed. Its `verify` half is the artwork gate: it
opens the nupkg, fails on a `<dependency>` in the nuspec or an asset under `lib/` or `runtimes/` besides
`lib/netstandard2.0/SkyCD.Resource.Icons.LlmBackends.dll`, loads the assembly by reflection, confirms each ICO
reports seven entries and that every listed size decodes to a square PNG of that exact size, and requires a
missing resource to return `null`.

Jobs run on `ubuntu-latest`, `windows-latest`, and `macos-latest` with `fail-fast: false`, and a `Required
checks` job fails unless every platform passed; `actions/setup-dotnet@v5` installs the .NET SDK version the
workflow pins, because there is no `global.json`. Both project files set `Nullable` and `RestorePackagesWithLockFile`,
commit a `packages.lock.json`, and the tool sets `IsPackable=false`, while the library marks its `ProjectReference`
`ReferenceOutputAssembly="false"` with `PrivateAssets="all"`, which keeps `SkiaSharp` 3.119.4 out of the package. Pull
requests and `main` pushes pack `0.0.0-ci`; a tag such as `v0.2.0` that is an ancestor of `origin/main` publishes the
nupkg with `--skip-duplicate` and creates the matching release.

## Contributing

- Report a bug at `https://github.com/SkyCD/SkyCD.Resource.Icons.LlmBackends/issues/new` with the package version, your OS, and a minimal reproduction; for symptoms inside the host application, use `SkyCD/SkyCD`.
- Open an issue first when none covers your change, then branch from `main` as `<issue>-<short-slug>`. Commit messages begin with the issue number, e.g. `[12] Fix relative UNC path handling`.
- PRs target `main`, start with `Fixes #<issue-number>: <issue title>`, and list the commands you ran from `## Testing & Quality`; run both `dotnet format` checks shown above before committing.
- Changing artwork means moving the `upstream/<id>` gitlink, then the ids, source paths, and sizes in `tools/IconBuild/Program.cs`, the row in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), the `licenses/` items in the csproj, and the preview URLs above, all of which embed the pinned commit.
- New NuGet dependencies must pass the SkyCD license gate, which rejects GPL, LGPL, AGPL, SSPL-1.0, and CC-BY-NC: `https://github.com/SkyCD/SkyCD/blob/main/docs/legal/dependency-policy.md`.

The library code is [MIT](LICENSE), and the package expression `MIT AND Apache-2.0` also covers the artwork below.

## Third-party licenses

| Component | Role here | License | Upstream |
| --- | --- | --- | --- |
| [Colibrì](https://github.com/JustVugg/colibri) | the `colibri` icon artwork | Apache-2.0 with a `NOTICE` file | JustVugg/colibri |
| [Jan](https://github.com/janhq/jan) | the `jan` icon artwork | Apache-2.0, attribution requested | janhq/jan |
| [Ollama](https://github.com/ollama/ollama) | the `ollama` icon artwork | MIT | ollama/ollama |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | the `llamacpp` icon artwork | MIT | ggml-org/llama.cpp |
| [vLLM](https://github.com/vllm-project/vllm) | the `vllm` icon artwork | Apache-2.0, media kit guidelines | vllm-project/vllm |
| [SkiaSharp](https://github.com/mono/SkiaSharp) | icon generation in the build tool, with `SkiaSharp.NativeAssets.Linux.NoDependencies`; never packaged | MIT | mono/SkiaSharp |

The license column is the text of each `LICENSE` at the pinned gitlink under `upstream/`, read at those commits; the
build packs each one, plus the Colibrì `NOTICE`, under `licenses/<id>/` in the nupkg, and
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) names the source file and commit behind every icon. The product
marks remain the property of their owners, so an icon identifies a backend rather than implying endorsement.
