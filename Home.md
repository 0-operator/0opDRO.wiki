Welcome to the 0opDRO wiki!

# Documentation

### [The "blackpill" firmware programming manual](https://github.com/0-operator/0opDRO/wiki/Programming).
### [The schematic manual](https://github.com/0-operator/0opDRO/blob/main/schematic).

## Adapter Description

The adapter can be used with either ESP32 or STM32 controller, or both controllers simultaneously. 
It can be powered from a battery connector or USB port of controllers. A switch SW1 allows connecting 3.3V and 5V board buses to corresponding power supply.

### ESP32 controller
About ESP32 controller feature see [TouchDRO Adapter Feature Comparison](https://www.touchdro.com/resources/adapters/32-bit/feature-comparison.html) "DIY Adapter Kit", as well [ESP32-Based DIY Digital Readout](https://www.touchdro.com/resources/adapters/diy/esp32-diy-dro.html), you can download ESP32 firmware from [DIY DRO Downloads](https://www.touchdro.com/downloads.html)

### STM32 controller
The firmware for STM32 supports only optical and magnetic (probably) scales. <b>It was tested with an optical scale only.</b> If you want to use other scales types, use ESP32.

STM32 "blackpill" board has two LED: red one displays power supply, blue one is used by firmware:
if a blue LED is mostly on - a Bluetooth connection was established, otherwise not. Shortly switched on or off LED displays that main program loop is running.
The board has red LED "Error", it works with STM32 only:
- "Error" LED mostly on - unexpected interrupt was detected in X or Z channel.
- "Error" LED shortly switched on or off ones - low power from battery (not used in default release).
- "Error" LED shortly switched on or off three times - tachometer error, an error resets automatically. 

[![Soft Touch](https://img.youtube.com/vi/QlA7lpwJEsw/3.jpg)](https://www.youtube.com/watch?v=QlA7lpwJEsw "Soft Touch")

