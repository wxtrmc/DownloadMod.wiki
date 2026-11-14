# Building from Source

## Requirements
- JDK 21
- Git

## Steps
git clone https://github.com/wxtrmc/DownloadMod.git
cd DownloadMod
./gradlew build          # Windows: gradlew.bat build

To build every supported version, use `buildAll.sh` (Linux/macOS)
or `buildAll.bat` (Windows).

Built jars are in `build/libs`.

See `Project-Sturctare.md` for an overview of the code layout.