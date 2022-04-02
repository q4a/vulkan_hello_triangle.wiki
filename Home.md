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

### vulkan-tutorial
All examples worked as expected. Examples 18 and 22 are intermediate and show warnings.

**18_vertex_input**
```
01-vulkan-tutorial/18_vertex_input$ ./18_vertex_input.bin 
validation layer: VkPipeline 0xe000000000e[] expects that this Command Buffer's vertex binding Index 0 should be set via vkCmdBindVertexBuffers. This is because VkVertexInputBindingDescription struct at index 0 of pVertexBindingDescriptions has a binding value of 0. The Vulkan spec states: All vertex input bindings accessed via vertex input variables declared in the vertex shader entry point's interface must have valid buffers bound (https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html#VUID-vkCmdDraw-None-02720)
validation layer: VkPipeline 0xe000000000e[] expects that this Command Buffer's vertex binding Index 0 should be set via vkCmdBindVertexBuffers. This is because VkVertexInputBindingDescription struct at index 0 of pVertexBindingDescriptions has a binding value of 0. The Vulkan spec states: All vertex input bindings accessed via vertex input variables declared in the vertex shader entry point's interface must have valid buffers bound (https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html#VUID-vkCmdDraw-None-02720)
validation layer: VkFence 0x150000000015[] is in use. The Vulkan spec states: Each element of pFences must not be currently associated with any queue command that has not yet completed execution on that queue (https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html#VUID-vkResetFences-pFences-01123)
validation layer: Attempt to reset VkCommandBuffer 0x5630d40b8e18[] which is in use. The Vulkan spec states: commandBuffer must not be in the pending state (https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html#VUID-vkResetCommandBuffer-commandBuffer-00045)
validation layer: VkPipeline 0xe000000000e[] expects that this Command Buffer's vertex binding Index 0 should be set via vkCmdBindVertexBuffers. This is because VkVertexInputBindingDescription struct at index 0 of pVertexBindingDescriptions has a binding value of 0. The Vulkan spec states: All vertex input bindings accessed via vertex input variables declared in the vertex shader entry point's interface must have valid buffers bound (https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html#VUID-vkCmdDraw-None-02720)
failed to submit draw command buffer!
```
**22_descriptor_layout**
```
01-vulkan-tutorial/22_descriptor_layout$ ./22_descriptor_layout.bin 
validation layer: vkCmdDrawIndexed(): VkPipeline 0xf000000000f[] defined with VkPipelineLayout 0xe000000000e[] is not compatible for maximum set statically used 0 with bound descriptor sets, last bound with VkPipelineLayout 0x0[] The Vulkan spec states: For each set n that is statically used by the VkPipeline bound to the pipeline bind point used by this command, a descriptor set must have been bound to n at the same pipeline bind point, with a VkPipelineLayout that is compatible for set n, with the VkPipelineLayout used to create the current VkPipeline, as described in Pipeline Layout Compatibility (https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html#VUID-vkCmdDrawIndexed-None-02697)
validation layer: VkPipeline 0xf000000000f[] uses set #0 but that set is not bound.
validation layer: vkCmdDrawIndexed(): VkPipeline 0xf000000000f[] defined with VkPipelineLayout 0xe000000000e[] is not compatible for maximum set statically used 0 with bound descriptor sets, last bound with VkPipelineLayout 0x0[] The Vulkan spec states: For each set n that is statically used by the VkPipeline bound to the pipeline bind point used by this command, a descriptor set must have been bound to n at the same pipeline bind point, with a VkPipelineLayout that is compatible for set n, with the VkPipelineLayout used to create the current VkPipeline, as described in Pipeline Layout Compatibility (https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html#VUID-vkCmdDrawIndexed-None-02697)
validation layer: VkPipeline 0xf000000000f[] uses set #0 but that set is not bound.
```

### vktri
```
02-vktri/build$ ./vkcube
failed to initialize wayland, falling back to xcb
4 physical devices
vendor id 10de, device name NVIDIA GeForce GT 730
```

### vkcubepp and vkcube from vulkan-tools
Just works. No messages in console.


