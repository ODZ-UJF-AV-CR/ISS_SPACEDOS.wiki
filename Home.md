# SPACEDOS data format
This description of data format is for format version **S01**.

Example of output:
```
$AIRDOS,S01,260,808689c,1290c00806a20091d856a000a00000ce
$TIME,15
$TIME,7509117
$CANDY,0,7509128,24782,259,0,13171,8008,38,0,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
$CANDY,1,7509139,24741,260,0,13478,7742,37,1,0,0,0,0,0,0,0,1,0,0,0,0,0,0,0,0,0,0

```
### $DOS - power-on initial message

`$AIRDOS,<FW version>,<ADC offset>,<FW hash>,<s.n.>`

There is a message with initial protocol information. 

Value | Length | Type |Note
--- | --- | --- | ---
$DOS | 4 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Header
data format version |  1 - 10 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Version of data format
power on time | 10 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | UNIX timestamp
ADC offset | 0..511 | Dec | Offset of ADC
s.n. | 16 B | [Hex](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Hex) | Serial number of this specific piece of hardware

### $HIST - dosimeter data

`$HIST, <measurement No.> , <uptime>, <filter suppressions>,  <1-st ch.>, <2-nd ch.>, <3-rd ch.>,...` 

There is a message with measured data.  

Value | Range | type |Note
--- | --- | --- | ---
$HIST | 6 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Header
measurement No. | 0..65535 | Dec | Sequential number
uptime | 0..4294967295 | Dec | Time in seconds from power-on
filter suppressions | 0..65535 | Dec | Number of ussage of digital filter for double peak suppression
1-st ch. | 0..65535 | Dec | Number of events in 1-st ch.
2-nd ch. | 0..65535 |  Dec |Number of events in 2-nd ch.
... | ... |
256-th ch. | 0..65535 |  Dec |Number of events in 256-th ch.
flux | 0..65535 | Dec | Flux calculated for channels above noise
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
$DOS | 4 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Header
data format version |  1 - 10 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Version of data format
power on time | 10 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | UNIX timestamp
ADC offset | 0..511 | Dec | Offset of ADC
s.n. | 16 B | [Hex](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Hex) | Serial number of this specific piece of hardware

### $HIST - dosimeter data

`$HIST, <measurement No.> , <uptime>, <filter suppressions>,  <1-st ch.>, <2-nd ch.>, <3-rd ch.>,...` 

There is a message with measured data.  

Value | Range | type |Note
--- | --- | --- | ---
$HIST | 6 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Header
measurement No. | 0..65535 | Dec | Sequential number
uptime | 0..4294967295 | Dec | Time in seconds from power-on
filter suppressions | 0..65535 | Dec | Number of ussage of digital filter for double peak suppression
1-st ch. | 0..65535 | Dec | Number of events in 1-st ch.
2-nd ch. | 0..65535 |  Dec |Number of events in 2-nd ch.
... | ... |
256-th ch. | 0..65535 |  Dec |Number of events in 256-th ch.
flux | 0..65535 | Dec | Flux calculated for channels above noise
# SPACEDOS data format
This description of data format is for format version **S01**.

Example of output:
```
$AIRDOS,S01,260,808689c,1290c00806a20091d856a000a00000ce
$TIME,15
$TIME,7509117
$CANDY,0,7509128,24782,259,0,13171,8008,38,0,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
$CANDY,1,7509139,24741,260,0,13478,7742,37,1,0,0,0,0,0,0,0,1,0,0,0,0,0,0,0,0,0,0

```
### $DOS - power-on initial message

`$AIRDOS,<FW version>,<ADC offset>,<FW hash>,<s.n.>`

There is a message with initial protocol information. 

Value | Length | Type |Note
--- | --- | --- | ---
$DOS | 4 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Header
data format version |  1 - 10 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Version of data format
power on time | 10 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | UNIX timestamp
ADC offset | 0..511 | Dec | Offset of ADC
s.n. | 16 B | [Hex](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Hex) | Serial number of this specific piece of hardware

### $HIST - dosimeter data

`$HIST, <measurement No.> , <uptime>, <filter suppressions>,  <1-st ch.>, <2-nd ch.>, <3-rd ch.>,...` 

There is a message with measured data.  

Value | Range | type |Note
--- | --- | --- | ---
$HIST | 6 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Header
measurement No. | 0..65535 | Dec | Sequential number
uptime | 0..4294967295 | Dec | Time in seconds from power-on
filter suppressions | 0..65535 | Dec | Number of ussage of digital filter for double peak suppression
1-st ch. | 0..65535 | Dec | Number of events in 1-st ch.
2-nd ch. | 0..65535 |  Dec |Number of events in 2-nd ch.
... | ... |
256-th ch. | 0..65535 |  Dec |Number of events in 256-th ch.
flux | 0..65535 | Dec | Flux calculated for channels above noise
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
$DOS | 4 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Header
data format version |  1 - 10 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Version of data format
power on time | 10 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | UNIX timestamp
ADC offset | 0..511 | Dec | Offset of ADC
s.n. | 16 B | [Hex](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Hex) | Serial number of this specific piece of hardware

### $HIST - dosimeter data

`$HIST, <measurement No.> , <uptime>, <filter suppressions>,  <1-st ch.>, <2-nd ch.>, <3-rd ch.>,...` 

There is a message with measured data.  

Value | Range | type |Note
--- | --- | --- | ---
$HIST | 6 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Header
measurement No. | 0..65535 | Dec | Sequential number
uptime | 0..4294967295 | Dec | Time in seconds from power-on
filter suppressions | 0..65535 | Dec | Number of ussage of digital filter for double peak suppression
1-st ch. | 0..65535 | Dec | Number of events in 1-st ch.
2-nd ch. | 0..65535 |  Dec |Number of events in 2-nd ch.
... | ... |
256-th ch. | 0..65535 |  Dec |Number of events in 256-th ch.
flux | 0..65535 | Dec | Flux calculated for channels above noise
