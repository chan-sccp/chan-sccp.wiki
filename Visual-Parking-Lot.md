# Visual Parking Lot

The visual parking lot feature allows a line button to be assigned to open a visual representation of the calls in a parking lot.

### Basic Configuration
In sccp_hardware.conf, define a button:

    button=feature,Parking Lot, ParkingLot, default

This defines a parking lot button to display "Parking Lot" and assigns the default lot.

When pressed, a menu with a list of all parked calls will appear.

### Single Parked Call
To configure the button to directly retrieve a single parked call and show a menu when there are multiple parked calls:

    button=feature,Parking Lot, ParkingLot, default, RetrieveSingle

