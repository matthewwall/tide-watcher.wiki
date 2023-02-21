# LoRa Radio and LoRaWAN

## Introduction
LoRa (for Long Range) is a proprietary radio modulation technique that achieves relatively long range, 2 - 10km, at a relatively low transmit power level of 20mW.  The LoRa protocol defines the physical and packet structure.  LoRaWAN is a higher level protocol built on top of LoRa that defines addressing, quality of service levels, provisioning, etc.  LoRaWAN is designed around hundreds to thousands of devices that are each transmitting short packets (10 - 50 bytes) at a rate of of tens to hundreds of packets per hour. [Reference](https://arxiv.org/pdf/1607.08011.pdf#:~:text=LoRaWAN%20is%20a%20network%20stack,of%20nodes%20deployed%20kilometers%20away)

In the US, LoRa is permitted in the 900MHz ISM band and is also starting to be used in the unlicensed 2.4GHz band.

## LoRa Physical Layer Protocol
The LoRa Modulation method is a form of spread-spectrum where symbols are transmitted using a series of *chirps*.  As the name implies, a chirp is a tone that ramps up or down in frequency.  Here's a graph of a single chirp:

![LoRa Up-Chirp or a signal with an increasing frequency](https://3.bp.blogspot.com/-sbxiznl087c/WGTxuswYYwI/AAAAAAAAGXQ/W1prxu4XN1w0zAgG_USLgQDtq4FKd2dcACLcB/s1600/520px-Linear-chirp.svg.png)

A LoRa physical layer packet consists of eight preamble symbols, two synchronization symbols, the physical payload, and an optional Cyclic Redundancy Check (CRC) that used to identify corrupted packets.  Here is a LoRa packet, comprised of a series of symbols encoded with chirps, plotted as a spectrogram with time on the horizontal axis and frequency on the vertical axis.  It has eight up-chirps as the preamble, two down-chirps as the synchronization symbols, followed by five modulated symbols which make up the payload.
![A series of LoRa chirps or frequency ramps](https://2.bp.blogspot.com/-6EaWfBhldww/WGTyLsaqeNI/AAAAAAAAGXY/pqA4r6zTq90gCZuMONuVF2oVdJCw2e8QQCLcB/s640/LoRa_Symbols_01.png)

## Parameters: Spreading factor and Bandwidth
The LoRa physical layer is characterized by several parameters:

- Carrier Frequency - different carrier frequencies can be used to divide the 915MHz band into channels
- Bandwidth - options are typically 125K, 250k, or 500k Hz which defines the range of frequencies that the chirps ramp over.
   - A higher bandwidth is required for higher data transmission rate but results in decreased communication range and sensitivity.
- Spreading Factor - A higher spreading rate increases by adding redundancy the communication range at the expense of energy consumption and Time-on-Air (ToA)
   - Here's an image showing the effect of changing the spreading factor:
  ![Spectrogram of chirps with Spreading Factors ranging from 7 to 12](https://4.bp.blogspot.com/-c4caXVo-zuI/WGTx7K0etbI/AAAAAAAAGXU/nyvUa81OLIoTGopjDO3gnrHyCgsIyVktgCLcB/s1600/SF_Comparasion_7_12.png)
   - Here's a video illustrating the effect of [LoRa Chirp Video 3m50s](https://www.youtube.com/watch?v=dxYY097QNs0)
- Coding Rate - options are 4/5, 4/6, 4/7, 4/8.  Large coding rates increase protection against decoding errors at the expense of longer physical packets and thus longer ToA.




## Airtime Calculator
[Airtime Calculator](https://www.thethingsnetwork.org/airtime-calculator)

## Requirements and Limitations in United States

## Devices

## Vendors

There are many manufacturers and vendors of LoRa equipment.

* [www.rakwireless.com](http://www.rakwireless.com/)
* [www.seeedstudio.com](http://www.seeedstudio.com/)
* [www.dragino.com](http://www.dragino.com/)
* [www.multitech.com](http://www.multitech.com/)
* [www.lairdconnect.com](http://www.lairdconnect.com/)
* [www.tektelic.com](http://tektelic.com)

Resellers include:

* adafruit
* digikey
* connectedthings.store

## References

https://github.com/Lora-net

https://lora-developers.semtech.com/documentation/tech-papers-and-guides/lora-and-lorawan/

https://www.thethingsnetwork.org/docs/lorawan/what-is-lorawan/

https://lora-alliance.org/

https://en.wikipedia.org/wiki/LoRa

https://www.sigfox.com/

