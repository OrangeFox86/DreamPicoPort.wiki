I created a [shop](https://orange-fox.square.site/s/shop) for those who don't have the skill/resources/time to build their own device. This page is a quick start guide for those products. All software and designs are open-source under the [MIT license](https://github.com/OrangeFox86/DreamPicoPort/blob/main/LICENSE.md).

<img alt="image" src="https://github.com/user-attachments/assets/f4719eb2-8362-43d9-8317-87ea57a75da0" />
<img alt="image" src="https://github.com/user-attachments/assets/f75d4f3f-c770-410c-b53c-90dbe91e55a4" />
<img alt="image" src="https://github.com/user-attachments/assets/a6d56390-372c-43c2-8487-075c12e08156" />

# Updating Firmware
1. Visit https://github.com/OrangeFox86/DreamPicoPort/releases and download the latest host.uf2 file
2. Unplug all connected Dreamcast controllers
3. If the Dream Pico Port is connected to the PC, unplug it from the PC
4. Hold the program button while plugging in the Dream Pico Port to the PC
5. Drag and drop the host.uf2 file to the RPI-RP2 drive that should pop up; programming should take less than 10 seconds to complete

# Using with Flycast
Follow the instructions [here](https://github.com/TheArcadeStriker/flycast-wiki/wiki/DreamPicoPort-Support). You may ignore hardware setup.

# Accessing Settings & Reading/Writing VMU
Visit the settings page [here](https://orangefox86.github.io/DreamPicoPort/webusb/index.html) from a Chromium-based browser such as Chrome, Edge, Opera, or Brave. This page is able to communicate with the Dream Pico Port using WebUSB. You may need to close flycast if it's open before selecting a device on this page.

# Ribbon Variant
See [here](https://github.com/TheArcadeStriker/flycast-wiki/wiki/DreamPicoPort-with-original-Dreamcast-Controller-Board) for an example of how to use the ribbon variant. The supplied ribbon cable is more flexible and longer which may help with placement in the case. However if it's desired, the ribbon cable within the Dreamcast may be used instead of the supplied one.