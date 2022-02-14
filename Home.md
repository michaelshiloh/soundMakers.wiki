Welcome to the soundMakers wiki!

To control these instruments from a MIDI keyboard or sequencer, use Teensy 4.1 in USB Host mode:

Prepare software:

1. Install Arduino in the usual way
2. Download and install TeensyDuino by following Paul's instructions
3. Download the USBHost_t36 library and unzip it in the Arduino Libraries folder

Prepare hardware:

1. Solder wires or pins to the Host USB position, including two grounds, but not including 5V
1. One of the grounds goes to a USB A plug. This gets plugged into any USB power supply and needs no data.
1. The other ground and the D+ and D- goes to a USB A socket. This gets connected to the MIDI keyboard.
1. Finally connect a red wire from 5V on the USB A socket to 5V on the USB A plug. This delivers power from the USB power supply to the MIDI keyboard.