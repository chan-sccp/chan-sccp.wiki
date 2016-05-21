# Visual Parking Lot

The visual parking lot feature allows a feature button to be assigned which opens a visual representation of the calls in a parking lot (if there are any). When one or more parking slots are occupied the button lamp (BLF) will light up to alert the user and indicate the parkinglot is in-use.

<center>![Parking Lot Screenshot](images/visualParkingLot.png)</center>

### Basic Configuration
In sccp_hardware.conf, define a button:

    button=feature,Parking Lot, ParkingLot, default

This defines a parking lot button to display "Parking Lot" and assigns the default lot.

When pressed, a menu with a list of all parked calls will appear.

### Automatically Retrieve a Single Parked Call
When there is only one parked call, you can have the parking lot button retrieve that call immediately, bypassing the menu:

    button=feature,Parking Lot, ParkingLot, default, RetrieveSingle

