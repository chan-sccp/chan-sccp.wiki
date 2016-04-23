Call Quality Statistics
=======================

When a call is disconnected something like this will be printed to the debug logging ('sccp debug core' required)

    SEP001234567890: Call Statistics:
    [
    Last Call        : CallID: 2 Packets sent: 0 rcvd: 0 lost: 0 jitter: 0 latency: 0
    Last Quality     : MLQK=2.0000;MLQKav=2.4597;MLQKmn=2.0000;MLQKmx=4.5000;MLQKvr=0.95|ICR=1.0000;CCR=0.7900;ICRmx=1.0000|CS=181;SCS=18
    Mean Statistics  : #Calls: 2 Packets sent: 10454 rcvd: 1696 lost: 0 jitter: 0 latency: 0
    Mean Quality     : MLQK=2.0000;MLQKav=2.4597;MLQKmn=2.0000;MLQKmx=4.5000;MLQKvr=0.95|ICR=1.0000;CCR=0.7900;ICRmx=1.0000|CS=181;SCS=18
    ]

It contains all the voice quality information about the last call and the average of all calls made using this phone.

At first glance this might look a little cryptic, but the following list should help.

Legend:
 * MOS LQK = Mean Opinion Score for listening Quality (5=Excellent -> 1=BAD)
 * Max MOS LQK = Baseline or highest MOS LQK score observed from start of the voice stream. These codecs provide the following maximum MOS LQK score under normal conditions with no frame loss: (G.711 gives 4.5, G.729 A /AB gives 3.7)
 * MOS LQK Version = Version of the Cisco proprietary algorithm used to calculate MOS LQK scores.
 * CS = Concealement seconds
 * Cumulative Conceal Ratio = Total number of concealment frames divided by total number of speech frames received from start of the voice stream.
 * Interval Conceal Ratio = Ratio of concealment frames to speech frames in preceding 3-second interval of active speech. If using voice activity detection (VAD), a longer interval might be required to accumulate 3 seconds of active speech.
 * Max Conceal Ratio = Highest interval concealment ratio from start of the voice stream.
 * Conceal Secs = Number of seconds that have concealment events (lost frames) from the start of the voice stream (includes severely concealed seconds).
 * Severely Conceal Secs = Number of seconds that have more than 5 percent concealment events (lost frames) from the start of the voice stream.
 * Latency1 = Estimate of the network latency, expressed in milliseconds. Represents a running average of the round-trip delay, measured when RTCP receiver report blocks are received.
 * Max Jitter = Maximum value of instantaneous jitter, in milliseconds.
 * Sender Size = RTP packet size, in milliseconds, for the transmitted stream.
 * Rcvr Size = RTP packet size, in milliseconds, for the received stream.
 * Rcvr Discarded = RTP packets received from network but discarded from jitter buffers.