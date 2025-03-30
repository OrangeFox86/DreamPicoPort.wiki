THIS PAGE IS CURRENTLY UNDER DEVELOPMENT

# General Disclaimer
Proceed at your own risk! I am not liable for any damage that may occur due to the use of any provided schematics, firmware, or any other recommendations made within this project (see [LICENSE.md](https://github.com/OrangeFox86/DreamPicoPort/blob/main/LICENSE.md)). There is risk of damage to any attached hardware (ex: USB port, Dreamcast peripheral, or Dreamcast) if circuitry is improperly handled.

# For Host Mode
Host mode is used to connect Dreamcast controllers and other peripherals to a PC over USB. This is the setup to use for integration with flycast.

## Socket Reference
The host mode configuration requires a Dreamcast controller socket. You may harvest this from a Dreamcast controller extension cable or from the socket assembly from a Dreamcast.

![DC-Socket2](https://github.com/user-attachments/assets/dc0180ab-42e8-4e46-bac7-eb9bb1e857b6)
| Pin Number  | Function |
| ------------- | ------------- |
| 1  | SDCK-A  |
| 2  | +5V  |
| 3  | GND  |
| 4  | GND  |
| 5  | SDCK-B  |
| 6  | GND  |

## Simple Configuration
This simple configuration directly ties the GPIO to the connected Dreamcast controller. This makes things more accessible to DIYers, but it has some drawbacks:
- This is insufficient fault protection for faulty/invalid firmware or faulty controllers
- The RP2040/RP2350 doesn't have over-voltage tolerant inputs, so accidental shorting to the 5V line will cause damage
- Hot-swapping should be avoided

![DreamPicoPort - Host Mode drawio](https://github.com/user-attachments/assets/bf51cf88-ec8c-4a6e-a2f2-96f6d58c1f5f)

## Safe Configuration
This option completely isolates the Maple Bus I/O from the RP2040 at the expense of being more complex and less accessible to DIYers. I highly recommend this or something like this for any commercial application. Select a 2-bit bus transceiver which satisfies the following.

- Must support at least 50 mA on each output
- Must NOT have latched outputs

The chip number `74LVC2T45DC` made by Texas Instruments or Nexperia satisfies these requirements (found on digikey.com or mouser.com).

<TODO: add details>

# For Client Mode
Client mode is used to connect a PS4 controller to a Dreamcast. 

**NOTE: This mode is a proof-of-concept, so it should not be considered fully-featured or completely working.**

<TODO: add details>