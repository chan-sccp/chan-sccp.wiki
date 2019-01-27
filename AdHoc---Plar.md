How to use the AdHoc Dial feature, aka (PLAR)
----------------------------------
Adhoc Number or Private-line automatic ringdown (PLAR): Adhoc/PLAR circuits have statically configured endpoints and do not require the user dialing to connect calls.

* The adhocNumber is dialed as soon as the Phone is taken off-hook or when the new-call button is pressed
* The adhocNumber will not be dialed when choosing a line; so when you choose a line you can enter a number manually.

For example by adding this to the line configuration:
adhocNumber = 818

Will automatically dial 818 as soon as the Receiver is picked up or the new call button is pressed.

Example of emergency phone in an elevator:
```
[SEP000006901]
type=device
...
button=line,emergency

[emergency]`
type=line`
cid_name=elevator_16
cid_number=1116`
adhocNumber=211          ; this is the extension that will be dialed when you go offhook. You can dial other extensions by entering the number (onhook) first and then go offhook.
...
```
