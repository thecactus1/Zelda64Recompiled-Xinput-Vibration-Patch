# XInput Vibration Patch

Proxy DLL that intercepts `XInputSetState` and forces:

```cpp
wLeftMotorSpeed = max(wLeftMotorSpeed, wRightMotorSpeed);
```

This makes the left (heavy/low-frequency) motor always receive the stronger of the two motor values requested by the game. All other XInput functions are passed through unchanged. This was developed for use with the Zelda64Recompiled port of Majora's Mask, but I'm too lazy to compile it into something to put onto Thunderstore atm. If anyone wants to do that, feel free. I imagine the other DLLs it generates could be used for any game where left motor rumble is unsupported.

## Supported DLL names

- `xinput1_3.dll`  (XInput 1.3)
- `XInput1_4.dll`  (XInput 1.4)
- `XInput9_1_0.dll` (XInput 9.1.0)

## How to use

1. Build the project with CMake + MSVC (see Building below).
2. Copy the resulting DLL that matches the version your game loads into the same folder as the game executable.
3. Windows will load the proxy instead of the system XInput DLL. Only `XInputSetState` is modified.

## Building

Requires CMake and a Visual Studio (MSVC) toolchain. MinGW/GCC will not work because of the way the exports are defined.

```bash
mkdir build && cd build
cmake .. -G "Visual Studio 18 2026" -A x64   # or Win32 if needed
cmake --build . --config Release
```

The three DLLs will appear in the build output directory.

##Installation

Drag and drop the Xinput1_4.DLL from "\build\Release" to the root of your Zelda64Recompiled folder. Delete to uninstall.

## Notes

- The modification is applied in-place to the `XINPUT_VIBRATION` structure before it is forwarded to the real XInput DLL.
- Right motor value is left unchanged.
- No other vibration or input behaviour is altered.

Credit to IceDude907 for his XinputControllerPatch: https://github.com/Icedude907/XInputWrapper
