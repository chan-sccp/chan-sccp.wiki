The Cisco IP phone utilises a DSP for all audio processing tasks, this includes call progress tone generation.  The DSP utilises sine wave coefficients to produce the defined tones.  These are entered into a tone configuration file, for example `g3-tones.xml`.

For example, the standard US dial tone is composed of two separate frequencies: one at 350 Hz and the other at 440 Hz.  

In a  Cisco tone configuration file, the frequencies must be converted to their coefficient values.  As an example, the following defines the Outside Dial Tone to be played using the aforementioned 350 Hz and 440 Hz.  You will notice that these frequencies have been converted to their respective coefficients of **30830** and **31538** (c1 and c2).

`<tone c1="30830" i1="-2500" c2="31538" i2="-2500" d="2" t="odial">`

`<part m="on" t="65535"/>`

`<repeat c="65535"/>`

`</tone>`

To calculate a given frequency's coefficient, the following formula is used:

`(2 * cosine *((frequency / sample rate) * (2 * PI))) * (4 * sample rate)`


Cisco IP phones utilise the industry-standard 8 kHz sampling rate, therefore, using the above 350 Hz as an example we can calculate its coefficient as follows:

`(2 * cosine *((350 / 8000) * (2 * PI))) * (32768)` = 31537.73 rounded up to 31538.
