This last part is not for the faint of heart. For some in-depth debugging it is possible to gain direct access to debug output on the phone, using a custom RJ-11 to RJ-45 Cable.

Excerpt:
In addition to the features listed above, the EIA/TIA-232 (RS-232) port located on the back of the Cisco SIP IP phone 7960 is a console port and can be used to gather debug information.

The EIA/TIA-232 port is password-protected and requires a custom RJ-11-to-RJ-45 cable.

Note: For a PC connection, the RJ-45 connection needs a DB-9 female DTE adapter or an RJ-45 crossover cable for an octal async connection. You must enter the password "cisco", which must be entered to enable any output to be seen via the EIA/TIA-232 port. The connection baud rate, parity, start bits, and stop bits are 9600, N, 8, and 1.

EIA/TIA-232/RJ11 (Aux) port Pin-Out:

RJ11 (Back)

     ________
    | 123456 |
    |_......_|
       |__|

| Pin | Abbr | Description   |
| :---| :--- | :------------ |
| 1   | NC   | Not Connected |
| 2   | TxD  | Transmit Data |
| 3   | GND  | Ground        |
| 4   | RxD  | Receive Data  |
| 5   | GND  | Ground        |
| 6   | NC   | Not Connected |

9 Pin D-Sub (Back)

      _____________
    1 \ o o o o o / 5
    6  \ o o o o /  9
        ---------

| Pin | Abbr | Description         |
| :---| :--- | :------------------ |
| 1   | DCD  | Data Carrier Detect |
| 2   | RxD  | Receive Data        |
| 3   | TxD  | Transmit Data       |
| 4   | DTR  | Data Terminal Ready |
| 5   | GND  | Ground              |
| 6   | DSR  | Data Set Ready      |
| 7   | RTS  | Request to Send     |
| 8   | CTS  | Clear To Send       |
| 9   | RI   | RingIndicator       |


The All-in-One, ie: RJ-11-to-DB-9 (female) Cross Cable:

| RJ-11          | 9 Pin D-SUB     |
| :------------- | :-------------- |
| 2 (RxD)        | 3  (TxD)        | 
| 3 (GND)        | 5  (GND)        | 
| 4 (TxD)        | 2  (RxD)        | 


You can also use a standard Cisco Adapter, if you have one lying around. In that case you need to build the RJ-11-to-RJ-45 cross-over cable. This is also referred to as a "null modem" cable.

RJ-11-to-RJ-45:

| RJ-11 or RJ-12 | RJ-45           |
| :------------- | :-------------- |
| 2 (RxD)        | 6 (TxD)         |
| 3 (GND)        | 4 (GND)         |
| 4 (TxD)        | 3 (RxD)         |

RJ-45-to-DB-9 (female)   (You can re-use a standard Cisco Switch Console Cable/Convertor):

| RJ-45          | 9 Pin D-SUB     |
| :------------- | :-------------- |
| 3 RxD          | 2  RxD          | 
| 6 TxD          | 3  TxD          | 
| 7              | 4  DTR          | 
| 4 GND          | 5  GND          | 
| 5 GND          | 5  GND          | 
| 2              | 6  DSR          | 
| 8              | 7  RTS          | 
| 1              | 8  CTS          | 

To use the console port, use a custom cable to connect the EIA/TIA-232 port to a PC.

To connect the console port, complete the following tasks:

1. Insert the RJ-11 end of the null modem cable into the EIA/TIA-232 port on the back of the phone.
2. Use an RJ-45-to-DB-9 female DTE adapter (labeled TERMINAL) to connect the console port to a PC running terminal emulation software.
3. Insert the RJ-45 end of the null modem cable into the DTE adapter.
4. From the console terminal, start the terminal emulation program.
5. Type "cisco". A prompt is displayed. 
6. At the prompt, you can issue the following commands to assist you in troubleshooting and debugging the phone: 
    * "debug error": Displays error messages that are occurring in the call flow process
    * "debug sccp" / "debug sip": Enables you to view a text display of a call flow 
If the 'telnet' port on the phone is enabled, you can log into the phone using telnet. Remember that the telnet port automatically shuts down after five minutes of inactivity and will not restart until the phone is restarted.

Another way is to make a up cable using one end of a modular four pin cable (provided it has a wire in each of the four pins) and a DB9 connector on the other.  Thefour pin ones are narrower than a 6 0r 8 pin connector but otherwise the same, and easier to get than a six pin one, as just about all analog phones came with one (although many only had the middle two pins with a wire attached). The pins are (for the purposes of this article) the equivalent of 2,3,4,& 5.  Although they are narrower the are designed to also be able to click into the wider 6 and 8 pin (ethernet) sockets, and the contacts all align correctly.  I have built one and successfully used it to debug a 7970, using PuTTy. I didn't have to deal with a password.

Sources:
http://www.hardwarebook.info/Cisco_Console_%289%29
http://www.connectzone.com/cab-7960-cons.html