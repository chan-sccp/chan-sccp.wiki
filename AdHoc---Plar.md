How to use the AdHoc Dial feature, aka (PLAR)
----------------------------------
Adhoc Number or Private-line automatic ringdown (PLAR): Adhoc/PLAR circuits have statically configured endpoints and do not require the user dialing to connect calls.

* The adhocNumber is dialed as soon as the Phone is taken off-hook or when the new-call button is pressed
* The adhocNumber will not be dialed when choosing a line; so when you choose a line you can enter a number manually.

For example by adding this to the line configuration:
adhocNumber = 818

Will automatically dial 818 as soon as the Receiver is picked up or the new call button is pressed.
