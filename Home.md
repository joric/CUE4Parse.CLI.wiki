Welcome to the CUE4Parse.CLI wiki! Also see my [Stalker 2](https://github.com/joric/maps/wiki/Stalker-2#development) and [Supraworld](https://github.com/joric/supraworld/wiki/) wikis.

* Binary releases: https://github.com/joric/CUE4Parse.CLI/releases/latest

## Disclaimer

Neither CUE4Parse nor FModel have CLI or RPC interfaces at the moment, which makes exporting tedious, awkward, and frustrating. I built this tool to fill that gap, so I don’t have to build custom tools for every game or rely solely on a GUI.

For example, in Stalker 2, exporting all 80k umap files from FModel takes around 2 hours and 70 GB, but if you have a list of a few hundred segments, it’s virtually instant. This tool supports converting files from lists and wildcard patterns.

## Options

```
Description:
  CUE4Parse Command Line Interface

Usage:
  cue4parse [options]

Options:
  -i, --input-dir <input-dir>        Input game directory
  -o, --output-dir <output-dir>      Output directory
  -p, --package <package>            Package path or wildcard pattern (repeatable)
  -c, --config <config>              Package list (repeatable)
  -g, --game-version <game-version>  Game version [default: GAME_UE5_LATEST]
  -k, --key <key>                    AES key in hex format (repeatable)
  -m, --mappings <mappings>          Mappings file
  -f, --format <format>              Output format: raw, json, csv [default: auto]
  -l, --list                         List packages (supports csv format, if specified)
  -y, --overwrite                    Overwrite existing files
  -v, --verbose                      Enable verbose output
  --version                          Show version information
  -?, -h, --help                     Show help and usage information


Examples:
  Export all package names to a text file:
    cue4parse -i MyGame -l > packages.txt

  Export a single package to stdout in json format:
    cue4parse -i MyGame -p Assets/MyAsset.uasset -f json

  Export multiple packages matching wildcard patterns to a directory:
    cue4parse -i MyGame -p */Textures* -p */Icons* -o Exports

  Export packages from list, overwrite existing files:
    cue4parse -i MyGame -c packages.txt -o Exports -y

```

## Building

Run this command in the project directory to build a single file release (the file is copied to the `publish` folder):

`dotnet publish -c Release`

The secret is in `CUE4Parse.CLI.csproj`. You do the usual single-exe binary stuff but exclude `CUE4Parse` and `Newtonsoft.Json` from Trimmer. This way you can still trim the code but you don't get import errors on json conversion.

## TODO

It would be great to have game version autodetect but it needs exe scanning as in UE4SS, and it's still unreliable.

* Pre-unpacked assets support.
* Multiplatform releases.
* Asset list sections.

## Examples

### Stalker 2

* Wiki: https://github.com/joric/maps/wiki/Stalker-2
* Scripts: https://github.com/joric/stalker/blob/main/scripts/

Asset lists support ini-like headers (unused for now, remained from [Ue4Export](https://github.com/CrystalFerrai/Ue4Export)) and wildcards (* and ?). Paths without wildcards are processed much faster (especially for large games with many files).
Section headers don't serve any function yet, they are just for clarity.

Most of proprietary Stalker 2 configs are now packed into `cfg.bin` (since 1.6), but you can download the unpacked files [here](https://www.nexusmods.com/stalker2heartofchornobyl/mods/1653).

The exporter also supports medium virtual textures (no LFS support in CUE4Parse, see [#127](https://github.com/FabianFG/CUE4Parse/pull/127), use [vt_simple.py](https://github.com/joric/stalker/blob/main/scripts/vt_simple.py) for large VT).

### Supraworld

* Wiki: https://github.com/joric/supraworld/wiki/
* Scripts: https://github.com/joric/supraworld/blob/main/scripts/

Nothing fancy, but it can export HDR images (I convert them with [imagemagick](https://github.com/joric/supraworld/blob/main/scripts/convert_hdr.cmd)) and match file version with the wildcards.

## Acknowledgements

I would like to thank Crystal Ferrai for [Ue4Export](https://github.com/CrystalFerrai/Ue4Export) it was the main source of inspiration for me. Great tool, it lacks BCD codec, a non-overwrite feature and image paths are broken (tried to post PR's to it but it seems abandoned).

Of course, I would also like to thank Fabian for the original [CUE4Parse](https://github.com/FabianFG/CUE4Parse) and Valentin for [FModel](https://github.com/4sval/FModel). It's rather weird that neither CUE4Parse nor FModel dont't have an official CLI or RPC support.

Another tool I tested is [UnrealExporter](https://github.com/luk-gg/UnrealExporter) by luk-gg. It seems pretty advanced but has an overcomplicated config. The releases don't support new games. Haven't looked at the sources just yet.

I would also thank MountainFlash for [pyUE4Parse](https://github.com/MinshuG/pyUE4Parse), I used it a lot in the past but it's getting a little bit old now when most games are made in UE5.

I also would like to say a big thank you to LongerWarrior, the author of [ZenTools](https://github.com/LongerWarrior/ZenTools) fork that works with LFS. Without him I wouldn't be able to export large virtual textures (CU4Parse [still lacks LFS support](https://github.com/FabianFG/CUE4Parse/pull/127)).

## References

* https://github.com/FabianFG/CUE4Parse Original CUE4Parse
* https://github.com/CrystalFerrai/Ue4Export CUE4Parse-based asset explorer
* https://github.com/luk-gg/UnrealExporter CUE4Parse-based Batch file exporter
* https://github.com/cnnrduncan/CUE4Parse CUE4Parse CLI tool for Rust integration
* https://github.com/MinshuG/pyUE4Parse CUE4Parse Python rewrite (very good, but a bit stale)
* https://github.com/covalschi/FoxholeModel CUE4Parse-based CLI Modding toolkit for Foxhole
* https://github.com/joric/maps/wiki/Tools Misc Tools