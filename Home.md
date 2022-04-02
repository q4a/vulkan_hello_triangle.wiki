# Current status (2022.04.02)
## panfrost on rk3288 with Mali-T760 MP4
vulkaninfo - https://pastebin.ubuntu.com/p/Vvcgffy2DY/
```
Package: mesa-vulkan-drivers
Version: 22.1~git2204010600.be1b30~oibaf~f
```

### VulkanTest
Run with llvmpipe:
```
01-VulkanTest$ ./VulkanTest.bin
18 extensions supported
```
Run with panvk:
```
01-VulkanTest$ PAN_I_WANT_A_BROKEN_VULKAN_DRIVER=1 ./VulkanTest.bin
18 extensions supported
```

### VulkanTutorialTriangle
Run with llvmpipe:
```
02-VulkanTutorialTriangle$ ./VulkanTutorialTriangle.bin
validation layers requested, but not available!
```
Run with panvk:
```
02-VulkanTutorialTriangle$ PAN_I_WANT_A_BROKEN_VULKAN_DRIVER=1 ./VulkanTutorialTriangle.bin
validation layers requested, but not available!
```

### HelloTriangle
Run with llvmpipe:
```
03-HelloTriangle$ ./HelloTriangle.bin
supported extensions:
        VK_KHR_get_physical_device_properties2
        VK_KHR_surface
        VK_KHR_wayland_surface
        VK_KHR_device_group_creation
        VK_KHR_external_fence_capabilities
        VK_KHR_external_memory_capabilities
        VK_KHR_external_semaphore_capabilities
        VK_KHR_get_surface_capabilities2
        VK_KHR_surface_protected_capabilities
        VK_KHR_xcb_surface
        VK_KHR_xlib_surface
        VK_EXT_debug_report
        VK_KHR_display
        VK_KHR_get_display_properties2
        VK_EXT_acquire_xlib_display
        VK_EXT_direct_mode_display
        VK_EXT_display_surface_counter
        VK_EXT_debug_utils
created vulkan instance
skipped creating debug callback
created window surface
physical device with vulkan support found
physical device supports version 1.3.210
physical device supports swap chains
physical device has 1 queue families
queue family #0 supports graphics
queue family #0 supports presentation
WARNING: lavapipe is not a conformant vulkan implementation, testing use only.
created logical device
acquired graphics and presentation queues
created semaphores
created command pool for graphics queue family
set up vertex and index buffers
using 4 images for swap chain
created swap chain
acquired swap chain images
created render pass
created image views for swap chain images
created framebuffers for swap chain image views
terminate called after throwing an instance of 'std::length_error'
  what():  cannot create std::vector larger than max_size()
Aborted
```
Run with panvk:
```
03-HelloTriangle$ PAN_I_WANT_A_BROKEN_VULKAN_DRIVER=1 ./HelloTriangle.bin
supported extensions:
        VK_KHR_get_physical_device_properties2
        VK_KHR_surface
        VK_KHR_wayland_surface
        VK_KHR_device_group_creation
        VK_KHR_external_fence_capabilities
        VK_KHR_external_memory_capabilities
        VK_KHR_external_semaphore_capabilities
        VK_KHR_get_surface_capabilities2
        VK_KHR_surface_protected_capabilities
        VK_KHR_xcb_surface
        VK_KHR_xlib_surface
        VK_EXT_debug_report
        VK_KHR_display
        VK_KHR_get_display_properties2
        VK_EXT_acquire_xlib_display
        VK_EXT_direct_mode_display
        VK_EXT_display_surface_counter
        VK_EXT_debug_utils
created vulkan instance
skipped creating debug callback
created window surface
WARNING: panvk is not a conformant vulkan implementation, testing use only.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
physical device with vulkan support found
physical device supports version 1.0.210
physical device supports swap chains
physical device has 1 queue families
queue family #0 supports graphics
queue family #0 supports presentation
failed to create logical device
```

### vktri
Run with llvmpipe:
```
04-vktri/build$ ./vkcube
failed to initialize wayland, falling back to xcb
3 physical devices
vendor id 10005, device name llvmpipe (LLVM 13.0.1, 128 bits)
WARNING: lavapipe is not a conformant vulkan implementation, testing use only.
```
Run with panvk:
```
04-vktri/build$ PAN_I_WANT_A_BROKEN_VULKAN_DRIVER=1 ./vkcube
failed to initialize wayland, falling back to xcb
WARNING: panvk is not a conformant vulkan implementation, testing use only.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
6 physical devices
vendor id 0000, device name Mali-T760 (Panfrost)
Segmentation fault
```
### vkcubepp from vulkan-tools
Run with llvmpipe:
```
$ vkcubepp
WARNING: lavapipe is not a conformant vulkan implementation, testing use only.
```
Run with panvk:
```
$ PAN_I_WANT_A_BROKEN_VULKAN_DRIVER=1 vkcubepp
WARNING: panvk is not a conformant vulkan implementation, testing use only.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
```
### vkcube from vulkan-tools
Run with llvmpipe:
```
$ vkcube
WARNING: lavapipe is not a conformant vulkan implementation, testing use only.
Segmentation fault
```
Run with panvk:
```
$ PAN_I_WANT_A_BROKEN_VULKAN_DRIVER=1 vkcube
WARNING: panvk is not a conformant vulkan implementation, testing use only.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
```

---


## nvidia blob on i5-3450 with GT 730
vulkaninfo - https://pastebin.ubuntu.com/p/GBXwSHKTWW/
```
Package: mesa-vulkan-drivers
Version: 22.0.1~kisak1~f
```
```
Package: nvidia-driver-470
Version: 470.103.01-0ubuntu0.20.04.1
```

### VulkanTest
```
01-VulkanTest$ ./VulkanTest.bin
18 extensions supported
```

### VulkanTutorialTriangle
```
02-VulkanTutorialTriangle$ ./VulkanTutorialTriangle.bin
validation layers requested, but not available!
```

### HelloTriangle
```
03-HelloTriangle$ ./HelloTriangle.bin 
supported extensions:
        VK_KHR_device_group_creation
        VK_KHR_display
        VK_KHR_external_fence_capabilities
        VK_KHR_external_memory_capabilities
        VK_KHR_external_semaphore_capabilities
        VK_KHR_get_display_properties2
        VK_KHR_get_physical_device_properties2
        VK_KHR_get_surface_capabilities2
        VK_KHR_surface
        VK_KHR_surface_protected_capabilities
        VK_KHR_wayland_surface
        VK_KHR_xcb_surface
        VK_KHR_xlib_surface
        VK_EXT_acquire_xlib_display
        VK_EXT_debug_report
        VK_EXT_debug_utils
        VK_EXT_direct_mode_display
        VK_EXT_display_surface_counter
created vulkan instance
skipped creating debug callback
created window surface
physical device with vulkan support found
physical device supports version 1.2.175
physical device supports swap chains
physical device has 2 queue families
queue family #0 supports graphics
queue family #0 supports presentation
created logical device
acquired graphics and presentation queues
created semaphores
created command pool for graphics queue family
set up vertex and index buffers
using 3 images for swap chain
created swap chain
acquired swap chain images
created render pass
created image views for swap chain images
created framebuffers for swap chain image views
terminate called after throwing an instance of 'std::length_error'
  what():  cannot create std::vector larger than max_size()
Aborted (core dumped)
```

### vktri
```
04-vktri/build$ ./vkcube
failed to initialize wayland, falling back to xcb
4 physical devices
vendor id 10de, device name NVIDIA GeForce GT 730
```

### vkcubepp and vkcube from vulkan-tools
Just works. No messages in console.


