# **Faulty Cat**

<a href="https://github.com/ElectronicCats/faultycat/wiki">
 <p align="center">
  <img width=45% src="https://github.com/user-attachments/assets/027a2034-6195-478a-a693-c20ff7a99a9b" />
  <img width=45% src="https://github.com/user-attachments/assets/e65f7628-68a2-4953-bfd7-85314cc7bad0" /> 
 </p>
</a>

<p align="center">
  <a href="https://electroniccats.com/store/faulty-cat/">
    <img src="https://github.com/user-attachments/assets/f3bfdcab-50ac-4802-ac70-c5de9ebafb7c" height="104" />
  </a>
</p>

## Features

The Faulty Cat is a high-end electromagnetic fault injection (EMFI) tool. EMFI is a well-known method used to alter a chip's behavior in order to compromise its security. Most of these attacks are conducted against basic microcontrollers.

Its design optimization is centered on, roughly speaking: safe operation, cost, usability, and performance. Despite the emphasis on safety and affordability, it functions surprisingly well.

Faulty Cat is powered by a Raspberry RP2040 MCU, running two ARM Cortex M0+ cores at 133MHz; energized, and re-programmed via USB. Out of the box, the board can use 3 external AA alkaline batteries (1.5V) as a power supply and is ready for glitching by just using two buttons: **ARMING** (to charge energy, up to 240V) and **PULSE** (to discharge and execute the glitch).

Moreover, glitching sequences can be customized by the end user according to their needs. An external trigger using the designated GPIO pins can execute the discharge instead of the PULSE button. This board is compatible with MicroPython and can run Python scripts.

For advanced testing, two tools are available: [**FaultyCMD**](https://github.com/ElectronicCats/faultycat/tree/main/tools/faultycmd) and the Serial interface. Both help change operation parameters such as pulse time, pulse power, and pulse count.

>[!Warning]
> _**Electronic Cats holds no responsibility for any unauthorized use of the tool or any resulting damages.**_
_**You are in charge of developing it and making sure it complies with any necessary safety standards or certifications. We assume no responsibility for what happens after that. Please only use Faulty Cat if you are creating and managing it yourself, and you completely understand all the hazards. It is not intended for use in settings like work or school, where equipment is required to adhere to safety regulations.**_

### 🎯 Features exclusive of Faulty Cat V2.1

- Voltage glitching.
- Trigger using dedicated pins, available in the new pinout.
- Trigger voltage reference, for more accurate response every time a voltage glitch is attempted to be sent.
- Analog input to monitor the target device’s status during the glitching process.
- JTAG/SWD Scanner.

## Technical Specs

>[!Caution]
> This board has a **HIGH VOLTAGE** section. The plastic shield is critical for safe operation. While the output itself is isolated from the input connections, you will still easily shock yourself on the exposed high-voltage capacitor and circuitry. **NEVER** operate the device without the shield. 

>[!IMPORTANT]
>The microcontroller on this board runs at 3.3V, which means that you must never apply more than 3.3V to its Digital I/O pins.

<table><thead>
  <tr>
    <th colspan="4">Board</th>
  </tr></thead>
<tbody>
  <tr>
    <td>Name</td>
    <td colspan="3">Faulty Cat</td>
  </tr>
  <tr>
    <td colspan="4"><b>Microcontroller</b></td>
  </tr>
  <tr>
    <td colspan="4"><a href="https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf">RP2040</td>
  </tr>
  <tr>
    <td colspan="4"><b>USB connector</b></td>
  </tr>
  <tr>
    <td colspan="4">USB-C</td>
  </tr>
  <tr>
    <td colspan="4"><b>Pins</b></td>
  </tr>
  <tr>
    <td>High Voltage LED Pin</td>
    <td colspan="3">9</td>
  </tr>
  <tr>
    <td>Status LED Pin</td>
    <td colspan="3">10</td>
  </tr>
  <tr>
    <td>Charged LED Pin</td>
    <td colspan="3">27</td>
  </tr>
  <tr>
    <td>JTAG/SWD pins</td>
    <td colspan="3">8 (GP0 - GP7)</td>
  </tr>
  <tr>
    <td>Trigger Input</td>
    <td colspan="3">2 pins, same channel</td>
  </tr>
  <tr>
    <td>Trigger Voltage Reference</td>
    <td colspan="3">2 pins, same channel</td>
  </tr>
  <tr>
    <td>Voltage Glitch Output</td>
    <td colspan="3">2 pins, same channel</td>
  </tr>
  <tr>
    <td>Analog Input</td>
    <td colspan="3">2 pins, same channel</td>
  </tr>
  <tr>
    <td colspan="4"><b>Power</b></td>
  </tr>
  <tr>
    <td>High Voltage</td>
    <td colspan="3">~240V</td>
  </tr>
  <tr>
    <td>I/O Voltage</td>
    <td colspan="3">3.3V</td>
  </tr>
  <tr>
    <td>Supported battery</td>
    <td colspan="3">Alkaline, 1.5V, 3 pieces</td>
  </tr>
  <tr>
    <td>Battery connector</td>
    <td colspan="3">J6 pin connector</td>
  </tr>
  <tr>
   <td colspan="4"><b>Clock speed</b></td>
</tr>
<tr>
    <td>Main Processor</td>
    <td colspan="3">RP2040 dual-core ARM Cortex M0+, 133 MHz</td>
  </tr>
  <tr>
    <td colspan="4"><b>Memory</b></td>
  </tr>
  <tr>
    <td>RP2040</td>
    <td colspan="3">264kB on-chip SRAM</td>
  </tr>
  <tr>
    <td>W25Q16JV</td>
    <td colspan="3">16M-bit Flash </td>
  </tr>
  <tr>
    <td colspan="4"><b>Dimensions</b></td>
  </tr>
  <tr>
    <td>Width</td>
    <td colspan="3">51.32 mm</td>
  </tr>
  <tr>
    <td>Length</td>
    <td colspan="3">134.62 mm</td>
  </tr>
</tbody></table>

## Downloadable resources

<table><thead>
  <tr>
    <td><a href="https://github.com/ElectronicCats/faultycat/tree/main/Hardware">Schematics</a></td>
  </tr></thead>
</table>