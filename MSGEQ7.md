The MSGEQ7 is a seven band graphic equalizer.

- [Datasheet](https://www.sparkfun.com/datasheets/Components/General/MSGEQ7.pdf)

# Functional Description

The MSGEQ7 receives a signal on pin 5, and breaks it down into a constant analog output voltage which represents the level detected at each band. The seven output signals are multiplexed to pin 3. Each signal can be read by taking the STROBE input (pin 6) low. Each cycle of STROBE reads one of the seven bands, starting with the lowest (63 Hz), and increasing to the highest (16kHz). Taking RESET high means that the next STROBE (taken low) will output the 63Hz band output. 

