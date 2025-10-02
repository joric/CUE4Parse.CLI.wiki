Welcome to the CUE4Parse.CLI wiki! Also see my [Stalker 2](https://github.com/joric/maps/wiki/Stalker-2) and [Supraworld](https://github.com/joric/supraworld/wiki/) wikis.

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

## References

* https://github.com/joric/stalker/blob/main/scripts/export_assets.cmd CUE4Parse.CLI usage example
* https://github.com/joric/maps/wiki/Stalker-2#development Stalker 2 Interactive Map wiki
* https://github.com/FabianFG/CUE4Parse Original CUE4Parse
* https://github.com/cnnrduncan/CUE4Parse CUE4Parse CLI tool for Rust integration
* https://github.com/CrystalFerrai/Ue4Export CUE4Parse-based asset explorer
* https://github.com/luk-gg/UnrealExporter CUE4Parse-based Batch file exporter