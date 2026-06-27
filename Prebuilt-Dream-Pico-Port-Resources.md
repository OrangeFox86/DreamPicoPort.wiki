**This online shop is no longer accepting orders. It was too much responsibility for me, and I'd like to focus on software development. I'm sorry for the inconvenience.**

<img alt="image" src="https://github.com/user-attachments/assets/f4719eb2-8362-43d9-8317-87ea57a75da0" />
<img alt="image" src="https://github.com/user-attachments/assets/f75d4f3f-c770-410c-b53c-90dbe91e55a4" />
<img alt="image" src="https://github.com/user-attachments/assets/a6d56390-372c-43c2-8487-075c12e08156" />

# Updating Firmware
1. Visit https://github.com/OrangeFox86/DreamPicoPort/releases and download the latest **host.uf2** file
2. Unplug the USB cable and all connected Dreamcast controllers from the Dream Pico Port
3. Hold the program button while plugging in the USB cable of the Dream Pico Port to the PC
4. Drag and drop the host.uf2 file to the RPI-RP2 drive that should pop up; programming should take less than 10 seconds to complete

# Using with Flycast
Follow the instructions [here](https://github.com/TheArcadeStriker/flycast-wiki/wiki/DreamPicoPort-Support). You may ignore hardware setup. Note that the latest master branch of flycast should be used to get all of the proper controller bindings and use the latest DreamPicoPort-API.

# Accessing Settings & Reading/Writing VMU
Visit the settings page [here](https://orangefox86.github.io/DreamPicoPort/webusb/index.html) from a Chromium-based browser such as Chrome, Edge, Opera, or Brave. This page is able to communicate with the Dream Pico Port using WebUSB. You may need to close flycast if it's open before selecting a device on this page.

# Ribbon Variant
See [here](https://github.com/TheArcadeStriker/flycast-wiki/wiki/DreamPicoPort-with-original-Dreamcast-Controller-Board) for an example of how to use the ribbon variant. The supplied ribbon cable is more flexible and longer which may help with placement in the case. However if it's desired, the ribbon cable within the Dreamcast may be used instead of the supplied one.

# Custom Flycast Builds
DreamPicoPort is integrated with Flycast on Windows, MacOS, and Linux variants. The following download links provide custom Flycast binaries which integrates any connected controller & peripherals as well as provide hot swap capabilities. What is deployed in official Flycast releases only support controller + VMU & vibration.
- [Windows](https://github.com/OrangeFox86/DreamPicoPort/releases/download/v1.2.4/_flycast-windows.zip)
- [MacOS](https://github.com/OrangeFox86/DreamPicoPort/releases/download/v1.2.4/_flycast-macos.zip)
- [Linux](https://github.com/OrangeFox86/DreamPicoPort/releases/download/v1.2.4/_flycast-linux.zip)

This custom build is developed under branch: https://github.com/Tails86/flycast/tree/custom-dpp-build