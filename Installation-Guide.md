THIS PAGE IS CURRENTLY UNDER DEVELOPMENT

# General Disclaimer
Proceed at your own risk! I am not liable for any damage that may occur due to the use of any provided schematics, firmware, or any other recommendations made within this project (see [LICENSE.md](https://github.com/OrangeFox86/DreamPicoPort/blob/main/LICENSE.md)). There is risk of damage to any attached hardware (ex: USB port, Dreamcast peripheral, or Dreamcast) if circuitry is improperly handled.

# For Host Mode
Host mode is used to connect Dreamcast controllers and other peripherals to a PC over USB. This is the setup to use for integration with flycast.

## Socket Reference
The host mode configuration requires a Dreamcast controller socket. You may harvest this from a Dreamcast controller extension cable or from the socket assembly from a Dreamcast.

![DC-Socket-pic-sm](https://github.com/user-attachments/assets/48a82974-ccd0-4170-a878-ebdd52ce5282)

## Simple Configuration
This simple configuration directly ties the GPIO to the connected Dreamcast controller. This makes things more accessible to DIYers, but it has some drawbacks:
- This is insufficient fault protection for faulty/invalid firmware or faulty controllers
- The RP2040/RP2350 doesn't have over-voltage tolerant inputs, so accidental shorting to the 5V line will cause damage
- Hot-swapping should be avoided

![DreamPicoPort - Host Mode drawio](https://github.com/user-attachments/assets/785db594-a36d-4093-a5d1-63d7932daf27)

## Safe Configuration
This option completely isolates the Maple Bus I/O from the RP2040 at the expense of being more complex and less accessible to DIYers. I highly recommend this or something like this for any commercial application. Select a 2-bit bus transceiver which satisfies the following.

- Must support at least 50 mA on each output
- Must NOT have latched outputs

The chip number `74LVC2T45DC` made by Texas Instruments or Nexperia satisfies these requirements (found on digikey.com or mouser.com).

![Copy of DreamPicoPort - Safe Host Mode drawio](https://github.com/user-attachments/assets/0f06c93a-5097-499a-a230-d0bfe3ff136c)

# For Client Mode
Client mode is used to connect a PS4 controller to a Dreamcast. 

**NOTE: This mode is a proof-of-concept, so it should not be considered fully-featured or completely working.**

<TODO: add details>