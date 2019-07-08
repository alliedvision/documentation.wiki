# Introduction
The Linux kernel automatically allocates a part of its main memory reserved for CMA (Contiguous Memory Allocator). Increasing the memory size reserved for CMA automatically decreases the available user space RAM and vice versa. CMA is used by the DMA API.
Change the default value of memory size reserved for CMA to:
* Reach a higher frame rate by using more buffers (if the current value limits it)
* Increase performance when capturing images with more than 5 megapixels
* Increase available user space RAM for image processing applications (if the memory size reserved for CMA can be reduced for your use case)

When you change the CMA value, be aware that it is also used by other modules than the camera driver, for example, the GPU driver. 
# Modifying the devicetree file
As a first step, modify the devicetree file, for example, arch/arm/boot/dts/imx6q.dtsi. 

```
// .dtsi file modification to increase CMA reserved memory to approx. 800 MB

--- a/arch/arm/boot/dts/imx6q.dtsi
+++ b/arch/arm/boot/dts/imx6q.dtsi
@@ -93,7 +93,7 @@
         linux,cma {
             compatible = "shared-dma-pool";
             reusable;
-            size = <0x14000000>;
+            size = <0x30000000>;
             linux,cma-default;
         };
```
Additionally, modify the value of CONFIG_CMA_SIZE_MBYTES to, for example, 800:
1. Go to the arch/arm/configs/<boardname>_alliedvision_defconfig file. By default, the CMA size value is 320 MBytes:
`CONFIG_CMA_SIZE_MBYTES=320`
2. Change the value.
3. Rebuild the kernel. To do this, use our install and build scripts.

To apply temporary changes, if you want to try a value:
You can change the kernel behavior with menuconfig (the kernel configuration menu). For temporary changes, rebooting is sufficient. Applying changes permanently requires you to recompile the kernel. 

```console
# If not already present on your system, install libncurses-dev
sudo apt-get libncurses-dev

# Make menuconfig
make menuconfig    
```
In the kernel configuration menu:
1. Select Device Drivers > Generic Driver Options and set * for DMA Contiguous Memory Allocator.
2. Select Size in Mega Bytes, press the Return key, and enter the desired value. 
3. Save.
4. Select Exit until the kernel configuration menu closes.
5. Reboot.

Now the new CMA value is applied temporarily.
To apply the new CMA value permanently, rebuild the kernel.
## Tested values
### Wandboard and Nitrogen6_MAX
We have tested these values for the CMA size:

CMA value | Resolution | Maximum buffers
------------ | ------------- | -------------
1200 | 5632×4096 | 14
1000 | 5632×4096 | 10
800 | 5632×4096 | 8
640 | 5632×4096 | 5

