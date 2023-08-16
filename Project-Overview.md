# Overview
The goal of this project is to build an embedded Linux based custom bootloader for the STM32L4+ Series microcontroller via the SPI bus by leveraging Yocto and other open source platforms. The motivation behind this project is that I have this embedded system at work where the hardware wasn't designed in a way that will easily allow me to use the embedded Linux master device to load new firmware onto a SPI connected slave MCU in a way that most open source tools and platforms support (via SWD or JTAG). This means that our product's firmware is currently not capable of being updated in the field after it is in the hands of our customers. Although this MCU has a ROM bootloader built into the device that supports the SPI protocol, we routed our PCB design such that I can't use it. 
<br>

To solve this problem, a custom bootloader application needs to be designed onto the MCU and a Linux Module needs to be designed to interface with this bootloader for flashing new updates to the main MCU application. Note that I am doing this on the Raspberry Pi to meet the requirements of this class, but hereafter I will be porting this to the Yocto platform we already have setup at work. Here is the theory of operation.
<br>

![Custom Bootloader Theory of Operation](https://github.com/cu-ecen-aeld/final-project-VamboozerCU/blob/master/SystemDiagrams/RFuC_Bootloader.png?raw=true)
<br>

# Target Build System
Yocto (Because I'm a modern professional)

# Hardware Platform
### Embedded Linux Platform
Raspberry Pi 4B (Master)
### Target Device:
STM32L4S9AII6 ARM-M4 MCU (Slave)

# Open Source Projects Used
### OpenBootloader Middleware by ST
ST doesn't have an IAP bootloader for any STM32L4+ MCU, but they do have open source source code that I can start from. I will need to customize this to the STM32L4S9AII6 hardware platform (not a small task).
https://github.com/STMicroelectronics/stm32-mw-openbl

### STM32CubeProgrammer by ST
I'm not sure if this is going to work, but in theory I should be able to install (via Yocto/Bitbake) this utility onto my Linux platform and then be able to make system call commands from the custom module/script I'm going to write. If this doesn't work I'll have to find or write a custom script (please heaven no).
https://www.st.com/en/development-tools/stm32cubeprog.html

# Previously Discussed Content
I plan to use my Yocto distribution as an example of how to setup my build and rootfile system. Specifically I plan to use the same layer structure if I can. I will build my linux script/application as a module and either embed it into uboot or call modprobe to run it during the Linux boot process. I will have to bake recipes to access other open source utilities.

# New Content
I will try to use uboot if I can (Haven't learned about it yet to know about its features and constraints). I will also learn about MCU bootloaders. And finally, I plan to dive into device drivers and device trees to be able to work with a GPIO pin and SPI bus peripheral.

# Shared Material
The real-time systems course may come in handy.

# Team Project Member(s)
I will be working this project by myself.

# Schedule Page
[Link-To-Project-Schedule](https://github.com/users/Vamboozer/projects/3/views/1?groupedBy%5BcolumnId%5D=53979662)