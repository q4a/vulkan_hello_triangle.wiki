### Asus Tinker Board (rk3288, Mali-T760 MP4, 2 gb ram) + Armbian 22.02:
- Perimeter has very low fps with lavapipe.
- Perimeter does not start with panvk.

### Raspberry Pi 3 B (BCM2837A0/B0, VideoCore IV 250 MHz, 1 gb ram) + Raspbian 32-bit:
- https://github.com/q4a/rpi-vk-driver builds fine, but fail 6 tests:

![vk-rpi3](https://user-images.githubusercontent.com/1950719/166432821-2352b59c-2062-44b0-97f9-0d5ffd68e0fb.jpg)
- Perimeter (DXVK Native) build fail:
```
FAILED: src/util/libutil.a.p/sync_sync_recursive.cpp.o
c++ -Isrc/util/libutil.a.p -Isrc/util -I../dxvk-native/src/util -I../dxvk-native/include -I../dxvk-native/include/native -I../dxvk-native/include/native/windows -I../dxvk-native/include/native/directx -fdiagnostics-color=always -pipe -D_FILE_OFFSET_BITS=64 -Wall -Winvalid-pch -Wnon-virtual-dtor -std=c++17 -O3 -DNOMINMAX -D_WIN32_WINNT=0xa00 -DCPU_ARCH_ARM -DDXVK_NATIVE -DDXVK_WSI_SDL2 -DDXVK_PLATFORM_LINUX -fPIC -MD -MQ src/util/libutil.a.p/sync_sync_recursive.cpp.o -MF src/util/libutil.a.p/sync_sync_recursive.cpp.o.d -o src/util/libutil.a.p/sync_sync_recursive.cpp.o -c ../dxvk-native/src/util/sync/sync_recursive.cpp
{standard input}: Assembler messages:
{standard input}:101: Error: selected processor does not support `yield' in ARM mode
```

### Raspberry Pi 3 B (BCM2837A0/B0, VideoCore IV 250 MHz, 1 gb ram) + Raspbian 64-bit:
- https://github.com/q4a/rpi-vk-driver builds fine, but all tests fail + vulkaninfo fail. Original developer `never tested the driver on 64bit`: https://github.com/Yours3lf/rpi-vk-driver/issues/6#issuecomment-649058944
- Perimeter builds fine, but crashes on startup.
- Is it possible to fix 64-bt version or merge with v3dv https://gitlab.freedesktop.org/mesa/mesa/-/tree/main/src/broadcom/vulkan ?