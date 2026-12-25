# Robotic-Car

An Arduino car driven over Bluetooth, using a serial Bluetooth module (an HC-05 or similar).

## Wiring

| Arduino Uno pin | Goes to |
|---|---|
| 7 | Bluetooth TX (SoftwareSerial RX) |
| 8 | Bluetooth RX (SoftwareSerial TX) |
| 2, 3 | left motor, forward and back (through a motor driver) |
| 4, 5 | right motor, forward and back |

## Setup

Upload [Bluetooth Robot.ino](Bluetooth%20Robot.ino) (Arduino may ask to move it into a folder of the same name). Both serial ports run at 9600. Pair your phone with the module and send commands from a Bluetooth terminal app.

| Byte | Action |
|---|---|
| 0x01 | forward |
| 0x02 | right |
| 0x03 | left |
| 0x04 | back |
| 0x05 | stop |

Send the raw byte values, not the characters "1" to "5". The sketch turns the incoming byte into its number as text, so the character "1" arrives as "49" and matches nothing.

Other cars of mine: [CED](https://github.com/desmonub/CED) (WiFi) and [Obstacle-Avoiding-Car](https://github.com/desmonub/Obstacle-Avoiding-Car).

## Licence

GPL-3.0, see [LICENSE](LICENSE).
