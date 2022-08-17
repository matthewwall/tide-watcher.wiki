# LoRa Radio and LoRaWAN

## Introduction
LoRa (for Long Range) is a proprietary radio modulation technique that achieves relatively long range, 2 - 10km, at a relatively low transmit power level of 20mW.  The LoRa protocol defines the physical and packet structure.  LoRaWAN is a higher level protocol built on top of LoRa that defines addressing, quality of service levels, provisioning, etc.  LoRaWAN is designed around hundreds to thousands of devices that are each transmitting short packets (10 - 50 bytes) at a rate of of tens to hundreds of packets per hour. [Reference](https://arxiv.org/pdf/1607.08011.pdf#:~:text=LoRaWAN%20is%20a%20network%20stack,of%20nodes%20deployed%20kilometers%20away)

## LoRa Physical Layer Protocol
The LoRa Modulation method is a form of spread-spectrum where symbols are transmitted using a series of *chirps*.  As the name implies, a chirp is a tone that ramps up or down in frequency.  Here's a graph of a single chirp:

![LoRa Up-Chirp or a signal with an increasing frequency](https://3.bp.blogspot.com/-sbxiznl087c/WGTxuswYYwI/AAAAAAAAGXQ/W1prxu4XN1w0zAgG_USLgQDtq4FKd2dcACLcB/s1600/520px-Linear-chirp.svg.png)

A LoRa physical layer packet consists of eight preamble symbols, two synchronization symbols, the physical payload, and an optional Cyclic Redundancy Check (CRC) that used to identify corrupted packets.  Here is a LoRa packet, comprised of a series of symbols encoded with chirps, plotted as a spectrogram with time on the horizontal axis and frequency on the vertical axis.  It has eight up-chirps as the preamble, two down-chirps as the synchronization symbols, followed by five modulated symbols which make up the payload.
![A series of LoRa chirps or frequency ramps](https://2.bp.blogspot.com/-6EaWfBhldww/WGTyLsaqeNI/AAAAAAAAGXY/pqA4r6zTq90gCZuMONuVF2oVdJCw2e8QQCLcB/s640/LoRa_Symbols_01.png)

## Parameters: Spreading factor and Bandwidth

## Airtime Calculator
[Airtime Calculator](https://www.thethingsnetwork.org/airtime-calculator)

## Requirements and Limitations in United States

## Devices


