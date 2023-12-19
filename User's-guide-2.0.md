## General Description

![image](https://github.com/SequentMicrosystems/lkit-rpi/assets/63238534/c23b73ca-7641-4771-a7c5-5a1f5215fe52)

The Learning Kit brings to Raspberry Pi all the common interfaces needed to connect to the automation
world. Digital inputs and relay outputs, 0-10V and 4-20mA analog inputs and outputs, one pushbutton
and four programmable LEDs, and one proportionally controlled motor driver. It is compatible with all
Raspberry Pi versions from Zero to 5.

Pluggable connectors make the card easy to use. Loads of up to 8 A and 2 4 V can be switched by all
relays. Status LEDs show when relays are on or off and also when the inputs are activated.

A LED also shows when power is applied to the board. A pushbutton permits the user to issue any
general command to Raspberry Pi or to shut it down.

The card has also an RS485 driver which can communicate with other industrial equipment using the
MODBUS protocol.

Mechanically, the Learning Kit card adheres to the Sequent Microsystems Modular Industrial format. It
can be installed in the free 3D printable stackable enclosure. All the cards in this format have the same
mechanical specifications.


## Features

- One RS485 serial port
- One PWM output capable of driving a 5VDC/100mA motor
- Four optically isolated contact closure inputs
- Two relays capable of driving 8A and 24V loads with LED status
- One 0 - 10V input and output
- One 4 - 20mA input and output
- On-board 10V step-up power supply for the 0 - 10V inputs
- On-board 24V step-up power supply for 4 - 20mA current loops
- On-board push-button
- Four general purpose LEDs

# PROJECT REQUIREMENTS

In addition to the I/O Learning Kit, you will need the following:

1. Raspberry Pi. The Learning Kit will work with any Raspberry Pi version 3, 4 or 5, but we recommend
    using the latest (5). Make sure you get a power supply and an SD Card. If you have never
    programmed the SD Card, you should get it pre-programmed for the Raspberry Pi of your
    choice.
2. USB keyboard and mouse.
3. Monitor or TV with an HDMI port.
4. DVM multimeter.
5. Optional IO Accessory Add-on.


# WHAT IS IN YOUR KIT

1. Learning Kit Card for Raspberry Pi

![image](https://github.com/SequentMicrosystems/lkit-rpi/assets/63238534/034b2fba-9fc3-4176-86ed-caed379fb443)

2. Mounting hardware
    - Four M2.5x18mm male-female brass standoffs
    - Four M2.5x5mm brass screws
    - Four M2.5 brass nuts

![image](https://github.com/SequentMicrosystems/lkit-rpi/assets/63238534/1a3d541b-691a-4674-bd74-21863e1956d6)


3. All the required female mating connectors.

![image](https://github.com/SequentMicrosystems/lkit-rpi/assets/63238534/3c379e1e-bc96-4ea3-b420-f609e1a1bda5)


4. Self-test loopback cable

![image](https://github.com/SequentMicrosystems/lkit-rpi/assets/63238534/d40ee8d0-9511-42f2-8596-64a2122e8c00)


## Getting Started

Connect your Raspberry Pi to the HDMI monitor, keyboard, mouse and power supply and fire it up. It
will greet you with the startup screen.

Good engineering practice is to check for shorts before plugging in new hardware. Set your multimeter
on continuity check:

![image](https://github.com/SequentMicrosystems/lkit-rpi/assets/63238534/186e55a9-9770-495c-8fb7-c0742155027f)

Place the two probes on the test points labeled GND/+5V and GND/3.3V. Make sure there is no short
between the voltage points and ground.

![image](https://github.com/SequentMicrosystems/lkit-rpi/assets/63238534/b24ddbe4-1fc0-44a6-b50a-366a49e36b9e)

#### Install The Learning Kit Software

Open a command line terminal and type the command:
```bash
sudo shutdown now
```
Unplug the power supply and plug in the Learning Kit board. Power up the Raspberry Pi again, open the
command line terminal and type the command:
```bash
sudo raspi-config
```
Select ####################

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/4b93204a-8db0-468b-a18e-b60b4f5c4a14)

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/affc465d-70b1-48da-9c72-4738f5d4d634)

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/e6b73bcf-a14a-4588-b693-0d00064c00dd)

Back to the command prompt, install the command line functions for the I/O Learning Card:

```bash
sudo apt install git
cd
git clone https://github.com/SequentMicrosystems/lkit-rpi.git
cd lkit-rpi
sudo make install
```

4. Run the software:
```bash
lkit
```
> The program will respond with a list of available commands.


## Testing The Learning Kit Card
#### Self Testing The Relays

Type the command:
```bash
lkit reltest
```

The card will turn all the relays on, in numerical order, at 150mS interval, and then will turn them off
with the same frequency. The command runs until you stop it from the keyboard with `ctrl-c`. You can hear the relays closures and can watch the corresponding LED's lighting.

All inputs, outputs and relay contacts can be tested using the loopback cable included with the kit.

#### SELF TESTING THE INPUTS AND OUTPUTS

Use the self-test loopback cable to test corresponding pairs of inputs and outputs. Insert the cable as
shown bellow and run the self-test command.

1. Test digital inputs IN1 and IN2 using RELAY-1:

![image](https://github.com/SequentMicrosystems/lkit-rpi/assets/63238534/d12b2dbd-c9d3-4e5d-8631-382647582170)

2. Test digital inputs IN2 and IN4 using RELAY-2:

![image](https://github.com/SequentMicrosystems/lkit-rpi/assets/63238534/8ec5eede-d6a1-420e-9638-1ef5b8ab2a63)

3. Test 0-10V-IN port using 0-10V-OUT:

![image](https://github.com/SequentMicrosystems/lkit-rpi/assets/63238534/48044b54-f811-4029-8b32-d1d82a409a63)

4. Test 4-20mA-IN port using 4-20mA-OUT:

![image](https://github.com/SequentMicrosystems/lkit-rpi/assets/63238534/a4630222-69a0-4245-b944-ffedc6deedf0)


## Board Layout

![image](https://github.com/SequentMicrosystems/lkit-rpi/assets/63238534/a0e8e134-b717-4b8e-81f9-021b9ae462d1)


The Learning Kit Card comes with all the appropriate mounting hardware.

Nine LEDs on the bottom edge of the board show you the status of the inputs and outputs. The leftmost
LED shows when the power is connected to the board. The next two LEDs, labeled IN1 and IN3, show the
status of the corresponding opto-isolated digital inputs.

The middle four LEDs are general purpose. They can be connected in software to show the status of any
input or output. They can also be programmed to light at a certain input or output level. For example,
you can learn how to turn on a LED when a temperature reaches a threshold. You can also blink a led
slower when a temperature is relatively low, and faster as it approaches a preset limit.

The two rightmost LEDs are routed to the corresponding relays and show when the relay coil is
activated. A LED is lit when the corresponding relay is energized. The General Purpose Pushbutton PB1 is
connected to pin 37 of the Raspberry Pi GPIO connector (GPIO26).


## RS-485 Communication

The Learning Kit Card contains a standard RS485 transceiver which can be accessed by the serial port of
the Raspberry Pi.

## Power Requirements

The board needs 5V/50mA to operate with the relays off, or 200mA with both relays on. It is powered
from the Raspberry Pi through the GPIO connector. A Raspberry Pi power supply able to provide
minimum 3A is recommended.

## Mechanical Specifications

![image](https://github.com/SequentMicrosystems/lkit-rpi/assets/63238534/e1491674-a8f7-47f0-8540-d48c21b66376)


## Analog Inputs/Outputs Calibration

All the analog inputs and outputs are calibrated at the factory, but firmware commands permit the user
to re-calibrate the board, or to calibrate it to better precision. All inputs and outputs are calibrated in
two points; select the two points as close to possible to the two ends of scale. To calibrate the inputs,
the user must provide analog signals. (Example: to calibrate 4-20mA inputs, the user must provide a
4mA and 20mA current source). To calibrate the outputs, the user must issue a command to set the
output to a desired value, measure the result and issue the calibration command to store the value.

The values are stored in flash and the input curve is assumed to be linear. If a mistake is made during
calibration by typing the wrong command, a RESET command can be used to reset all the channels in the
corresponding group to factory values. After RESET calibration can be restarted.

The board can be calibrated without a source of analog signals, by calibrating first the outputs and then
routing the calibrated outputs to corresponding inputs. The following commands are available for
calibration:

Calibrate 0-10V Inputs:
```bash
megaind <id> uincal <value>
```

Reset Calibration Of 0-10V Inputs:
```bash
megaind <id> uncalrst
```

Calibrate 4-20mA Inputs:
```bash
megaind <id> iincal <value>
```

Reset Calibration Of 4-20mA Inputs:
```bash
megaind <id> iincalrst
```

Calibrate 0-10V Outputs:
```bash
megaind <id> uoutcal <value>
```

Reset Calibration Of 0-10V Outputs:
```bash
megaind <id> uoutcalrst
```

Calibrate 4-20mA Outputs:
```bash
megaind <id> ioutcal <value>
```

Reset Calibration Of 4-20mA Inputs:
```bash
megaind <id> ioutcalrst
```


