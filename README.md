# Design and Implementation of an Eight-LED Sequential Lighting System Using AT89C51 Microcontroller

## Aim

To design and implement an eight-LED sequential lighting system using the AT89C51 microcontroller in Proteus, where eight LEDs glow one after another in a continuous sequence.

## Components Required

| S. No. | Component | Specification | Quantity |
|---:|---|---|---:|
| 1 | Microcontroller | AT89C51 | 1 |
| 2 | LEDs | Red | 8 |
| 3 | Resistors | 330 Ω | 8 |
| 4 | Crystal oscillator | 11.0592 MHz | 1 |
| 5 | Crystal capacitors | 33 pF | 2 |
| 6 | Reset resistor | 10 kΩ | 1 |
| 7 | Reset capacitor | 10 µF | 1 |
| 8 | Power supply | +5 V DC | 1 |
| 9 | Connecting wires | As required | — |
| 10 | Simulation software | Proteus Design Suite | 1 |

## Pin Configuration and Circuit Connections

| AT89C51 Pin | Connection |
|---|---|
| P1.0 (pin 1) | LED 1 through 330 Ω resistor |
| P1.1 (pin 2) | LED 2 through 330 Ω resistor |
| P1.2 (pin 3) | LED 3 through 330 Ω resistor |
| P1.3 (pin 4) | LED 4 through 330 Ω resistor |
| P1.4 (pin 5) | LED 5 through 330 Ω resistor |
| P1.5 (pin 6) | LED 6 through 330 Ω resistor |
| P1.6 (pin 7) | LED 7 through 330 Ω resistor |
| P1.7 (pin 8) | LED 8 through 330 Ω resistor |
| XTAL1 (pin 19) and XTAL2 (pin 18) | 11.0592 MHz crystal oscillator |
| RST (pin 9) | Reset circuit |
| VCC (pin 40) | +5 V |
| GND (pin 20) | Ground |

**LED Connections:**

- Connect each LED anode to the corresponding Port 1 pin through a 330 Ω resistor.
- Connect all LED cathodes to GND.
- Configure the LEDs for active-HIGH operation.

**Clock Connections:**

- Connect an 11.0592 MHz crystal between XTAL1 and XTAL2.
- Connect a 33 pF capacitor from each crystal terminal to GND.

**Reset Connections:**

- Connect a 10 kΩ resistor between RST and GND.
- Connect a 10 µF capacitor between +5 V and RST.
- An optional reset push button can be connected between +5 V and RST.

## Working Principle

The AT89C51 microcontroller controls eight LEDs connected to Port 1 (P1.0–P1.7). Each LED is connected through a current-limiting resistor to protect it from excessive current.

The microcontroller sends digital HIGH and LOW signals to the output pins of Port 1. Initially, all LEDs are switched OFF.

The program activates one LED at a time by sending a HIGH signal to the corresponding output pin while keeping the remaining pins LOW. After a predefined delay, the next LED is activated and the previous LED is switched OFF.

This process continues from LED 1 to LED 8. Once the eighth LED is activated, the sequence starts again from the first LED, producing a continuous sequential lighting effect.

## Algorithm

1. Start the system.
2. Initialize the AT89C51 microcontroller.
3. Configure Port 1 as the output port.
4. Initially switch OFF all eight LEDs.
5. Turn ON the first LED connected to P1.0.
6. Introduce a small delay.
7. Turn OFF the current LED.
8. Turn ON the next LED.
9. Repeat the process for all eight LEDs.
10. After LED 8, restart the sequence from LED 1.
11. Repeat continuously.

## Embedded C Program

```c
#include <reg51.h>

void delay_ms(unsigned int ms)
{
    unsigned int i, j;

    for (i = 0; i < ms; i++)
    {
        for (j = 0; j < 112; j++)
        {
            // Approximate delay
        }
    }
}

void main(void)
{
    unsigned char i;

    // Initially switch OFF all LEDs
    P1 = 0x00;

    while (1)
    {
        // Sequentially turn ON each LED
        for (i = 0; i < 8; i++)
        {
            // Turn ON one LED at a time
            P1 = (1 << i);

            // Delay between LED transitions
            delay_ms(200);
        }

        // Switch OFF all LEDs before repeating
        P1 = 0x00;
    }
}
```

## Program Explanation

- `#include <reg51.h>` includes the register definitions for the AT89C51 microcontroller.
- `delay_ms()` generates an approximate time delay between LED transitions.
- `P1 = 0x00` initially switches OFF all eight LEDs.
- The `while(1)` loop continuously repeats the lighting sequence.
- The `for` loop iterates from 0 to 7, representing the eight LEDs.
- `(1 << i)` shifts a HIGH bit to the corresponding LED position.
- `P1 = (1 << i)` activates only one LED at a time.
- `delay_ms(200)` provides a visible delay between successive LEDs.
- After all eight LEDs have been activated, `P1 = 0x00` switches OFF all LEDs before the sequence restarts.

## Expected Output

The eight LEDs glow one after another in the following sequence:

| Step | P1 Output | LED Activated |
|---:|---|---|
| 1 | 00000001 | LED 1 |
| 2 | 00000010 | LED 2 |
| 3 | 00000100 | LED 3 |
| 4 | 00001000 | LED 4 |
| 5 | 00010000 | LED 5 |
| 6 | 00100000 | LED 6 |
| 7 | 01000000 | LED 7 |
| 8 | 10000000 | LED 8 |

After LED 8, all LEDs turn OFF briefly, and the sequence starts again from LED 1.

## Applications

1. Decorative lighting systems.
2. Running LED displays.
3. Traffic signal demonstrations.
4. Electronic advertisement displays.
5. LED-based indication systems.
6. Microcontroller programming demonstrations.

## Result

Thus, an eight-LED sequential lighting system was successfully designed and simulated using the AT89C51 microcontroller in Proteus. The eight LEDs glowed one after another in a continuous sequence as programmed.
