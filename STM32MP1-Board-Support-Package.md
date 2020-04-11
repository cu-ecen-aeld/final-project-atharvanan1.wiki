# Board Support Information for STM32MP1 boards

## Why this board?

This board features interesting processor stack up. It has a dual core ARM Cortex-A7 and ARM Cortex-M4 in a single package. I choose this board for development, because it interests me how Linux would be built for such a complicated configuration. 

## Setting up host system for development

1. [STM32 CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html)

This will be used to configure the hardware and generate device tree files for Linux distribution.

2. [STM32 Cube Programmer](https://www.st.com/en/development-tools/stm32cubeprog.html)

This can be used to flash the STM32MP157A-DK1 board through USB from the host PC. I have made a choice to pack the binaries for x86_64 system into the repository. ```flash.sh``` script uses this program to flash through USB.

3. [STM32 Developer Package](https://wiki.st.com/stm32mpu/wiki/STM32MP1_Developer_Package)

Use this to verify applications.

4. [STM32 Distribution Package](https://wiki.st.com/stm32mpu/wiki/STM32MP1_Distribution_Package)

This will be used to build target distribution and layer our custom application, or custom distribution, or custom machine setup.

## Building from Distribution Package

1. Follow the instructions on the link to initialize the Distribution Package.

2. Execute command ```DISTRO=openstlinux MACHINE=stm32mp1 source layers/meta-st/scripts/envsetup.sh``` to load the symbols that are essential for building.

3. Execute command ```bitbake st-image-weston``` to build for default distribution setup in the Distribution Package.

4. Use ```STM32_Programmer_CLI``` to flash the image into the development kit.

## Adding a custom application

1. Add a custom layer - [link](https://wiki.st.com/stm32mpu/wiki/How_to_create_a_new_open_embedded_layer)

2. Add the recipe through devtool

    a. ```devtool add <recipe-name> <url>``` to add the recipe to workspace

    b. ```devtool finish <recipe-name> <layer-name>``` to add the recipe to your layer

3. Add ```CORE_IMAGE_EXTRA_INSTALL += " <recipe-name>"``` to layers/meta-st/meta-openstlinux/recipes-st/images/st-image-weston.bb

4. Build the image ```st-image-weston```

## Customizing device tree and peripheral assignment

1. Set the device up in STM32CubeMX and generate device tree files - [link](https://wiki.st.com/stm32mpu/wiki/How_to_assign_an_internal_peripheral_to_a_runtime_context)

2. Add the device tree files into the distribution - [link](https://wiki.st.com/stm32mpu/wiki/How_to_compile_the_device_tree_with_the_Distribution_Package) [alternate](https://wiki.st.com/stm32mpu/wiki/How_to_create_your_own_machine)

3. Verify the device tree settings - [link](https://wiki.st.com/stm32mpu/wiki/How_to_check_that_a_device_tree_resource_is_correctly_set)