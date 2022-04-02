# Current status (2022.04.02)
## panfrost on rk3288 with Mali-T760 MP4
vulkaninfo - https://pastebin.ubuntu.com/p/Vvcgffy2DY/
```
Package: mesa-vulkan-drivers
Version: 22.1~git2204010600.be1b30~oibaf~f
```

### vulkan-tutorial
**00_a_extensions_count** - **01_instance_creation**

Just works.

**02_validation_layers** - **03_physical_device_selection**

Run with llvmpipe:
```
02_validation_layers$ ./02_validation_layers.bin 
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 1.  Skipping ICD.
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 6.  Skipping ICD.
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 11.  Skipping ICD.
```
Run with panvk:
```
02_validation_layers$ PAN_I_WANT_A_BROKEN_VULKAN_DRIVER=1 ./02_validation_layers.bin 
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 1.  Skipping ICD.
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 6.  Skipping ICD.
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 11.  Skipping ICD.
```
**04_logical_device** - **14_command_buffers**

Run with llvmpipe:
```
04_logical_device$ ./04_logical_device.bin 
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 1.  Skipping ICD.
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 6.  Skipping ICD.
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 11.  Skipping ICD.
WARNING: lavapipe is not a conformant vulkan implementation, testing use only.
```
Run with panvk:
```
04_logical_device$ PAN_I_WANT_A_BROKEN_VULKAN_DRIVER=1 ./04_logical_device.bin 
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 1.  Skipping ICD.
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 6.  Skipping ICD.
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 11.  Skipping ICD.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
```
**15_hello_triangle** - **17_swap_chain_recreation**
```
Run with llvmpipe: same output, show triangle.
Run with panvk: same output, show black screen.
```
Example **18_vertex_input** are intermediate and show warnings.

**19_vertex_buffer** - **20_staging_buffer**
```
Run with llvmpipe: same output, show triangle.
Run with panvk: same output, show triangle.
```
**21_index_buffer**

Run with llvmpipe: same output, show square.

Run with panvk: show square with output 
```
21_index_buffer$ PAN_I_WANT_A_BROKEN_VULKAN_DRIVER=1 ./21_index_buffer.bin 
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 1.  Skipping ICD.
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 6.  Skipping ICD.
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 11.  Skipping ICD.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
WARNING: Crawling index buffers from the CPU isn't valid in Vulkan
WARNING: Crawling index buffers from the CPU isn't valid in Vulkan
WARNING: Crawling index buffers from the CPU isn't valid in Vulkan
WARNING: Crawling index buffers from the CPU isn't valid in Vulkan
... endless ...
```
Example **22_descriptor_layout** are intermediate and show warnings.

**23_descriptor_sets** - **24_texture_image**
```
Run with llvmpipe: same output, show spinning square.
Run with panvk: same endless output, show spinning square. 
```
**25_sampler** - **30_multisampling**

Run with llvmpipe: same output, show spinning square/picture/model.

Run with panvk: show spinning square/picture/model with output 
```
25_sampler$ PAN_I_WANT_A_BROKEN_VULKAN_DRIVER=1 ./25_sampler.bin 
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 1.  Skipping ICD.
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 6.  Skipping ICD.
validation layer: terminator_CreateInstance: Failed to CreateInstance in ICD 11.  Skipping ICD.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
WARNING: panvk is not a conformant vulkan implementation, testing use only.
WARNING: lavapipe is not a conformant vulkan implementation, testing use only.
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
18_vertex_input$ ./18_vertex_input.bin 
validation layer: VkPipeline 0xe000000000e[] expects that this Command Buffer's vertex binding Index 0 should be set via vkCmdBindVertexBuffers. This is because VkVertexInputBindingDescription struct at index 0 of pVertexBindingDescriptions has a binding value of 0. The Vulkan spec states: All vertex input bindings accessed via vertex input variables declared in the vertex shader entry point's interface must have valid buffers bound (https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html#VUID-vkCmdDraw-None-02720)
validation layer: VkPipeline 0xe000000000e[] expects that this Command Buffer's vertex binding Index 0 should be set via vkCmdBindVertexBuffers. This is because VkVertexInputBindingDescription struct at index 0 of pVertexBindingDescriptions has a binding value of 0. The Vulkan spec states: All vertex input bindings accessed via vertex input variables declared in the vertex shader entry point's interface must have valid buffers bound (https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html#VUID-vkCmdDraw-None-02720)
validation layer: VkFence 0x150000000015[] is in use. The Vulkan spec states: Each element of pFences must not be currently associated with any queue command that has not yet completed execution on that queue (https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html#VUID-vkResetFences-pFences-01123)
validation layer: Attempt to reset VkCommandBuffer 0x5630d40b8e18[] which is in use. The Vulkan spec states: commandBuffer must not be in the pending state (https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html#VUID-vkResetCommandBuffer-commandBuffer-00045)
validation layer: VkPipeline 0xe000000000e[] expects that this Command Buffer's vertex binding Index 0 should be set via vkCmdBindVertexBuffers. This is because VkVertexInputBindingDescription struct at index 0 of pVertexBindingDescriptions has a binding value of 0. The Vulkan spec states: All vertex input bindings accessed via vertex input variables declared in the vertex shader entry point's interface must have valid buffers bound (https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html#VUID-vkCmdDraw-None-02720)
failed to submit draw command buffer!
```
**22_descriptor_layout**
```
22_descriptor_layout$ ./22_descriptor_layout.bin 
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


