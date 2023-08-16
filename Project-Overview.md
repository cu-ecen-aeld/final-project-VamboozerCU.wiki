# Overview
The goal of this project is to build an embedded Linux based custom bootloader for the STM32L4+ Series microcontroller via the SPI bus by leveraging Yocto and other open source platforms. The motivation behind this project is that I have this embedded system at work where the hardware wasn't designed in a way that will easily allow me to use the embedded Linux master device to load new firmware onto a SPI connected slave MCU in a way that most open source tools and platforms support (via SWD or JTAG). This means that our product's firmware is currently not capable of being updated in the field after it is in the hands of our customers. Although this MCU has a ROM bootloader built into the device that supports the SPI protocol, we routed our PCB design such that I can't use it. 
<br>

To solve this problem, a custom bootloader application needs to be designed onto the MCU and a Linux Module needs to be designed to interface with this bootloader for flashing new updates to the main MCU application. Here is the theory of operation.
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
### d
# Previously Discussed Content
TODO
# New Content
TODO
# Shared Material
TODO
# Team Project Member(s)
I will be working this project by myself.
# Schedule Page
TODO