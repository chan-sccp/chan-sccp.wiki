When you perform a factory reset of a Cisco Unified IP Phone, the following information is erased or reset to its default value:

* User configuration settings reset to default value
* Network configuration settings reset to default values
* Call history is erased
* Locale information resets to default (North America) values
* Phone applications are erased


____________________________________

**Pre-Factory Reset Considerations**
Before you perform a factory reset, ensure that the following conditions are met:

* The phone must be on a DHCP-enabled network.
* A TFTP server is running and is accessible by the phone and provides a compatible version of the firmware files.

**Note:** In case of upgrading, please make sure the target firmware is included in the upgrade matrix for your specific phone model. This implies the correct model, the version of the installed firmware, and the target version you want to install.

**Warning: _Performing a factory reset without having a working DHCP/TFTP combination and loaded with the right firmware files will brick the phone until the moment where you have all this in place. Checking if everything works before performing the reset is crucial. Debugging after the reset is much more difficult._**


**You can perform a factory reset by following these steps:**

1. Unplug the power cable from the phone and then plug it back in.
2. During the phone's start-up process, press and hold the **#** key.
3. If your phone has a color display and BLF, you will see line buttons blinking the ones after the others. You have one minute to do the step 4. If your phone's line buttons are not light capable, you will see a message on the screen such as *"Factory reset key sequence detected"*. Go to step 4.
4. Release the **#** key and dial 1 2 3 4 5 6 7 8 9 * 0 # .

**Note:** If you double a key press, just continue the process. If you press the keys out of sequence, the factory reset will not take place and you will need to restart this procedure.

Do not power down the phone until it completes the factory reset process and the main screen appears of the phone could become unusable.
