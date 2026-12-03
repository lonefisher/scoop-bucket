# lonefisher's Scoop Bucket

[![Tests](https://github.com/lonefisher/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/lonefisher/scoop-bucket/actions/workflows/ci.yml)
[![Excavator](https://github.com/lonefisher/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/lonefisher/scoop-bucket/actions/workflows/excavator.yml)

Personal [Scoop](https://scoop.sh) bucket for Windows applications that are not available in the buckets I use.

## Add this bucket

```powershell
scoop bucket add lonefisher https://github.com/lonefisher/scoop-bucket
```

## Available manifests

### Fishgram

[Fishgram](https://github.com/lonefisher/fishgram) is an unofficial Telegram Desktop client for Windows 11 x64 with restricted-chat global search.

```powershell
scoop install lonefisher/fishgram
```

Run `fishgram` or use the **Fishgram** shortcut. Scoop preserves accounts and settings in `FishGramData` and manages updates; the client's built-in updater is disabled. Some search and update-recovery tests remain unfinished; see the [Release notes](https://github.com/lonefisher/fishgram/releases) for known limitations.

The canonical package ID is `fishgram`, with display name **Fishgram**. New FishGram releases are normal GitHub releases: tag `v<version>` with no `-beta` suffix, not a prerelease. The manifest currently still installs 7.4.2-r13 from the historical prerelease tag. The client's built-in updater remains disabled.

The legacy `fishgram-beta` manifest has been removed from this bucket. Existing local installations and their account data are not deleted, but the old ID no longer receives updates from this bucket. Do not install both IDs side by side, because they share the command and shortcut. The new manifest refuses installation while the legacy package is installed. Renaming a Scoop ID does not migrate its persisted data: back up and verify `persist/fishgram-beta/FishGramData` before any migration. No existing account data is moved or deleted by this naming change.

The command and shortcut launch the EXE in its actual version directory. FishGram's installation lock rejects Scoop's `current` directory junction. For the canonical package, update with `scoop update fishgram`. Existing legacy installations need a separate, verified data migration before switching IDs.

### RHI

[RHI](https://github.com/RankFTW/RHI) is a ReShade HDR installer and graphics mod manager for Windows games.

```powershell
scoop install lonefisher/rhi
```

RHI requires the .NET 8 Desktop Runtime. If it is not already installed:

```powershell
scoop bucket add versions
scoop install versions/windowsdesktop-runtime-8.0
```

The RHI manifest is configured for Scoop's Inno Setup extraction and is automatically checked for upstream GitHub releases by the repository's Excavator workflow.

### Veyra (NVIDIA)

[Veyra](https://github.com/Likely7/Veyra-NRVideo) is a Windows 11 x64 video player with GPU video enhancement. This manifest installs the NVIDIA portable package (not the AMD package).

```powershell
scoop install lonefisher/veyra-nvidia
```

Scoop creates a **Veyra (NVIDIA)** Start Menu shortcut and preserves `runtime_local/user-data-2.0.0` between updates. The upstream archive includes a top-level folder, which the manifest flattens during installation. The repository's Excavator workflow checks official GitHub releases for updates.

### Jasna (NVIDIA)

[Jasna](https://github.com/Kruk2/jasna) is a GPU-accelerated video mosaic detection and restoration tool. This manifest installs the official **Windows NVIDIA** release, which is distributed as a two-part 7z archive (download both numbered archive parts).

```powershell
scoop install lonefisher/jasna
```

Scoop verifies each archive part using its SHA-256, extracts the first `.7z.001` volume, and creates a **Jasna** Start Menu shortcut pointing to the actual version directory to avoid startup checks failing through the `current` junction. The `model_weights` directory is persisted between updates so locally compiled GPU engines survive. New bundled model files are merged into the persisted directory during upgrades.

Jasna requires an NVIDIA GPU and a recent driver. Its installation path must contain only English/ASCII characters and should be on a local NTFS SSD.

## Updating

Excavator is scheduled hourly (GitHub may delay scheduled runs). Per-manifest update errors are logged without blocking successful updates to other packages. See the Excavator run log for individual errors.

Normal Scoop updates are sufficient:

```powershell
scoop update
scoop update fishgram
scoop update rhi
scoop update veyra-nvidia
scoop update jasna
```
