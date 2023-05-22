# MaterialBinLoader
Load .material.bin files from the resource pack for rendering.

## Usage
1. Extract libminecraftpe.so from the APK.
2. Download or manually compile the corresponding version and architecture of the .so file from [Releases](https://github.com/ddf8196/MaterialBinLoader/releases/latest).
3. Run `patchelf --add-needed libmaterialbinloader-version-architecture.so libminecraftpe.so`.
4. Package the modified libminecraftpe.so and libmaterialbinloader-version-architecture.so back into the APK.
5. Sign and install.

## File Location
Place the .material.bin file in the renderer/materials/ directory of the resource pack (same directory structure as the assets).

## Compilation
1. Install [Android NDK](https://developer.android.google.cn/ndk/downloads/index.html).
2. Run `./build.bat`.
