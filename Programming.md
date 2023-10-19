# Programming

- download and install STM32 [CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html)
- start CubeProgrammer
- download firmware
- connect "blackpill" to PC
- press and hold BOOT0 button (blue arrow), click NRST button (red arrow), release BOOT0 button
!["blackpill"](https://github.com/0-operator/0opDRO/blob/main/docs/images/stm32f411.png)
- select USB and USB port, it will be available if you have made previous step correctly
- click Connect button
![programmer usb](https://github.com/0-operator/0opDRO/blob/main/docs/images/programmer_usb.png)
- select "download" page
![programmer connected](https://github.com/0-operator/0opDRO/blob/main/docs/images/programmer_connected.png)
- select firmware file and click "Start Programming" button
![programmer programming](https://github.com/0-operator/0opDRO/blob/main/docs/images/programmer_programming.png)
- if programming was successful, disconnect "blackpill" from PC
![programmer success](https://github.com/0-operator/0opDRO/blob/main/docs/images/programmer_success.png)