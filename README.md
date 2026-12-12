# Vegetation for Nane

Computes wind parameters and animation phase for the Vulkan grass, depth, shadow and temporal passes.

Exports nane.vegetation version 1 for Windows x64. No other project plugin is required.

## Install

Download the [1.0.0 package](https://github.com/nan-engine/nane-plugin-vegetation/releases/tag/1.0.0) and extract it.
In Nane 0.1.8 or Launcher 0.1.5, open **Project plugins → + Add plugin** and paste the extracted directory
under **Prebuilt DLLs**. Click **Import package**, review the binaries, enable **vegetation** and restart.
The package includes its dependencies. Only enable trusted native code.

## Build from source

Use the registry or Git URL in the same panel, then build and enable.
For a manual build with Visual Studio 2022 and CMake 3.22 or newer, run

~~~bat
cmake -S . -B build/windows-release -G "Visual Studio 17 2022" -A x64 -DNANE_PLUGIN_SDK=C:/nane/bin
cmake --build build/windows-release --config Release --target nane_plugin
~~~
