In order to make mods using alpha1, you require the following.

* An IL2CPP game that you wish to mod.
* A Unity installation of the same version as the game you are modding.
* LLVM MinGW
* Xmake (for building alpha1, you do not have to use it)

# Building alpha1
If a build of alpha1 does not exist for your targeted Unity version, it is highly recommended that you build alpha1 yourself.

1. Download the Unity version of your target game, this can be found in the contents of the `globalgamemanagers` file in the game's Data folder.
2. Download the repository and extract to a location of your choice.
3. Navigate to the Unity installation and copy the libil2cpp folder (not its contents, the whole folder) to where you extracted the alpha1 repository, in the same folder as the `xmake.lua` file. libil2cpp can be found in your Unity installation at `Editor/data/il2cpp`.
4. Open the terminal in the downloaded repository and run `xmake f -p mingw --sdk=<YOUR LLVM MINGW INSTALLATION>/x86_64-w64-mingw32 -a amd64`
5. Run `xmake build`

# Installing your alpha1 build
1. After running `make build`, You can find the compilation results in `build/mingw/`.
2. Copy `winhttp.dll` to your game's installation folder.
3. In the game's installation folder, create a folder called `alpha1`
4. Copy `alpha1.dll` from the build output to this folder.
5. In your LLVM MinGW installation, copy `libc++.dll` and `libpunwind.dll` from the `bin` folder to the same folder you coppied `alpha1.dll` to.
6. Run the game to confirm everything is working, and to allow alpha1 to create the required directories.