| Content       | Start Sequence | Message Type | Length of Payload | Payload | CRC
| :------------- | :----------: | :-----------: | :-----------: | :-----------: | :-----------: |
| Size in Bytes | 4 | 1 | 2 or 0 | 0 - (2^16-1) | 8

(Initial structure)



| Content       | Escape Sequence (Flag) | Message Type | Length of Payload | Payload | CRC | Escape Sequence (Flag)
| :------------- | :----------: | :-----------: | :-----------: | :-----------: | :-----------: | :-----------: |
| Size in Bytes | 4 | 1 | 2 or 0 | 0 - (2^16-1) | 8 | 4

(Updated: 02.03)


| Content       | Escape Sequence (Flag) | Message Type | Message Sequence| Length of Payload | Payload | CRC | Escape Sequence (Flag)
| :------------- | :----------: | :-----------: | :-----------: | :-----------: | :-----------: | :-----------: | :-----------: |
| Size in Bytes | 4 | 1 | 2 | 2 or 0 | 0 - (2^16-1) | 8 | 4

(Updated: 05.03)

Current implementation of message structure in [Communication Protocol](https://github.com/DavidRisch/crossing_consoles/blob/master/src/communication/ProtocolDefinition.h).