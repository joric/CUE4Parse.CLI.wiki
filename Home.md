Welcome to the CUE4Parse.CLI wiki! Also see my [Stalker 2](https://github.com/joric/maps/wiki/Stalker-2#development) and [Supraworld](https://github.com/joric/supraworld/wiki/) wikis.

Command Line interface for CUE4Parse

* Binary releases: https://github.com/joric/CUE4Parse.CLI/releases

## Options

```txt
Description:
  CUE4Parse CLI tool

Usage:
  CUE4Parse.CLI [options]

Options:
  -d, --directory <directory> (REQUIRED)        Path to the game files directory
  -g, --game-version <game-version> (REQUIRED)  Game version (e.g., GAME_UE5_3) [default: GAME_UE5_LATEST]
  -m, --mappings <mappings>                     Path to mappings file (.usmap)
  -k, --aes-key <aes-key>                       AES key in hex format (can be specified multiple times)
  -l, --list-packages                           List all available packages
  -p, --object, --package <package>             Package (.asset) path to export (can use wildcards)
  --package-info                                Get package information
  -e, --export                                  Export object(s)
  -o, --output <output>                         Output file path for exports [default: Exports]
  -f, --output-format <output-format>           Output format (json, png, fbx, etc.) [default: auto]
  -i, --input <input>                           File with package paths to export (can use wildcards)
  -w, --overwrite                               Overwrite existing files
  --version                                     Show version information
  -?, -h, --help                                Show help and usage information
```

## Examples

Export Stalker 2 assets:

```cmd
set exe=CUE4Parse.CLI.exe
set out=C:\Temp\Exports
set gamePath=E:\Games\S.T.A.L.K.E.R. 2.Heart.of.Chornobyl.Ultimate.Editon-InsaneRamZes\
set mappings="%gamePath%\Stalker2.usmap"
set paks="%gamePath%\Stalker2\Content\Paks"
set options=-d %paks% -m %mappings% -g GAME_UE5_1 -o %out% -e

%exe% %options% -i %~dp0\assetlist.txt
```

`assetlist.txt` (ini headers are left from [Ue4Export](https://github.com/CrystalFerrai/Ue4Export), they are unused for now):
```ini
# game data is packed to bin since 1.6, use https://www.nexusmods.com/stalker2heartofchornobyl/mods/1653

[Text]
Stalker2/Content/_Stalker_2/maps/_Stalker2_WorldMap/WorldMap_WP.umap

[Texture]
Stalker2/Content/GameLite/FPS_Game/UI/UIIcons/Markers/*
Stalker2/Content/GameLite/FPS_Game/UIRemaster/UITextures/Inventory/*

[Raw]
Stalker2/Content/GameLite/*GameData*/*.cfg
```

Export Supraworld assets:

```ini
set exe=CUE4Parse.CLI.exe
set gamePath=E:\Games\Supraworld\Supraworld.7925\Supraworld
set mappings="%gamePath%\Binaries\Win64\ue4ss\Mappings.usmap"
set paks="%gamePath%\Content\Paks"
set out=C:\Temp\Exports
set options=-d %paks% -m %mappings% -g GAME_UE5_6 -o %out%

%exe% %options% -e -i %~dp0\assetlist.txt
```

`assetlist.txt` (You can use * and ? wildcards. Package extensions, i.e. `.umap` and `.uasset` are optional.)
```ini
[Text]
Supraworld/Plugins/GameFeatures/Supraworld/Supraworld/Content/Maps/Supraworld.umap

[Texture]
Supraworld/Plugins/Supra/PlayerMap/Content/Textures/T_SupraworldMapV?Q?.uasset
```

Files without wildcards are processed much faster (especially for large games with many files).

CUEParse.CLI supports .hdr images and (small) virtual textures (use [vt_simple.py](https://github.com/joric/stalker/blob/main/scripts/vt_simple.py) for large VT.

## References

* https://github.com/joric/stalker/blob/main/scripts/export_assets.cmd CUE4Parse.CLI usage example
* https://github.com/FabianFG/CUE4Parse Original CUE4Parse
* https://github.com/cnnrduncan/CUE4Parse CUE4Parse CLI tool for Rust integration
* https://github.com/CrystalFerrai/Ue4Export CUE4Parse-based asset explorer
* https://github.com/luk-gg/UnrealExporter CUE4Parse-based Batch file exporter