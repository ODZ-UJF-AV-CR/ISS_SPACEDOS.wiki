# SPACEDOS data format
This description of data format is for format version S04.

Example of output:
```
$DOS,SPACEDOS03,S04,4275397696,256,1290c00806a20090644aa000a0000042
$HIST,0,4275397711,1623,3,4110,55047,4733,19,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
```
### $DOS - power-on initial message

`$DOS,<HW version>,<data format version>,<power on time>,<ADC offset>,<s.n.>`

There is a message with initial protocol information. 

Value | Length | Type |Note
--- | --- | --- | ---
$AIRDOS | 7 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Header
data format version |  1 - 10 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Version of data format
git hash | 4 B | [Hex](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Hex) | Git hash tag of source file
s.n. | 16 B | [Hex](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Hex) | Serial number of this specific piece of hardware

### $HIST - dosimeter data

`$CANDY, <measurement No.> , <uptime>,  <1-st ch.>, <2-nd ch.>, <3-rd ch.>,..., <filter suppressions>, <flux>, <position of the 1-st channel>` 

There is a message with measured data.  

Value | Range | type |Note
--- | --- | --- | ---
$CANDY | 6 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Header
measurement No. | 0..65535 | Dec | Sequential number
uptime | 0..4294967295 | Dec | Time in seconds from power-on
1-st ch. | 0..65535 | Dec | Number of events in 1-st ch.
2-nd ch. | 0..65535 |  Dec |Number of events in 2-nd ch.
... | ... |
256-th ch. | 0..65535 |  Dec |Number of events in 256-th ch.
filter suppressions | 0..65535 | Dec | Number of ussage of digital filter for double peak suppression
flux | 0..65535 | Dec | Flux calculated for channels above noise
position of the 1-st channel | 0..511 | Dec | Offset of ADC

### $GPRMC, $GPGGA, $GPVTG,... - NMEA messages

Please see [NMEA documentation](http://aprs.gids.nl/nmea/).

### $TIME - time from power-on 

`$TIME,<seconds>`

There is a message with run time in seconds for purpose of time synchronisation with real time obtained from NMEA messages. 

Value | Length | Type |Note
--- | --- | --- | ---
$TIME | 5 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Header
seconds | 0..4294967295 | Dec | time in seconds from power-on

