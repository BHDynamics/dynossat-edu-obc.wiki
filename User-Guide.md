# User Guide

Having already seen an overview of the device, this section aims to provide you with a more detailed guide of how to get started with DynOSSAT-EDU.

## Kit Contents

If you’ve purchased the full DynOSSAT-EDU kit, you will get the following:

* 120x80 mm Safety box with foam padding to carry the device
* 1 x On-Board Computer board
* 1 x Electric Power System board
* 1 x Communications board
* 1 x Adapter Breakout board
* 2 x 3V/120 mA solar cells
* 1 x 868/915 MHz monopole antenna

Since the device boards are standalone, we also offer the possibility of getting only the pieces you want.

## Quick Start

This guide is intended for the OBC and the EPS, since they are the UF2 compatible boards.

### CircuitPython

* Plug the board to a PC through an USB-C cable. The Power LED should turn on.
* A disk drive unit called CIRCUITPY should appear. In addition, the RGB LED should begin to emit a slow pulsating green light.
* Open the CIRCUITPY drive and you will see a file called code.py. Just open it with your favourite code editor and start coding!
* If you want to use libraries, just put them in the lib folder inside the CIRCUITPY drive. Although you can use libraries in raw .py format, in order to save memory we recommend you use them cross compiled to the .mpy format using mpy-cross.

We recommend that you use Mu, a simple but functional IDE for CircuitPython with official support for DynOSSAT-EDU. It integrates the serial console to check logs and access the REPL, and it also automatically recognizes the boards.

### Arduino

Open the latest version of the Arduino IDE. You will have to download the DynOSSAT-EDU boards definitions. Don’t worry, it’s really easy!
Open the File -> Preferences window. In the Additional Boards Manager URLs field, add the URL to the JSON containing DynOSSAT-EDU boards:

`https://bhdynamics.github.io/arduino-board-index/package_bhdyn_index.json`

* Plug the board (OBC or EPS) to the computer through USB. If you’ve not used the Arduino Framework before or if the CircuitPython firmware is active, a CIRCUITPY disk drive will appear. You can safely ignore it, since you’re not going to use CircuitPython for now.
* Press the Reset button twice to enter the UF2 bootloader.
* Then, you just have to select the board on Tools -> Board menu. Be sure you also select the right COM port (if you don’t have any other serial device plugged in your computer, it will be the only one on the list).
* Done! You can start sketching right away.

Please note that if you upload an Arduino sketch, the CircuitPython image will be erased and you will have to put it again.

## The PQBH40 bus

Currently, the most commonly used PocketQube bus is the so-called PQ60 bus, introduced by the Libre Space Foundation. It’s kind of a de-facto standard, but a lot of PocketQubes are launched using their own, proprietary buses and connectors.

Since the 60-pin connector used in the PQ60 specification is a bit pricey and hard to use (it is rated to resist space conditions!), we decided to replace it with a lower cost and easier to find 2x20 1.27 mm pitch pin header, similar to the 2.54 mm pitch pin headers commonly used in the maker community, while respecting the PQ60 board form factor. We named the result **PQBH40**.

In order to support commonly used maker devices, we have designed a PQBH40 Adapter board that breaks out the bus to two 2x10 2.54 mm pin headers, fully compatible with standard Dupont cables.

Here is the PQBH40 pin definition:


![pqbh40-definition](https://i.postimg.cc/NGCHyVw0/OBC-Pinout.png)

**Please keep in mind that the PQBH40 specification refers to the On-Board Computer. For example, the BUS_SDO signal is the SDO line of the OBC.**

## On-Board Computer

In this section we will detail the connections on the On-Board Computer (OBC). It integrates an ATSAMD51 MCU working at an impressive 120 MHz, a set of sensors and a microSD card reader. You can read more about it on the Overview section of this document.

### Pin connection table

<table>
  <tr>
   <td><strong>Number</strong>
   </td>
   <td><strong>Pin name</strong>
   </td>
   <td><strong>ATSAMD Pin</strong>
   </td>
   <td><strong>Comments</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Digital</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>0
   </td>
   <td>D0
   </td>
   <td>PB15
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>D1
   </td>
   <td>PB14
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>D2
   </td>
   <td>PB11
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>D3
   </td>
   <td>PB10
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>D4
   </td>
   <td>PA11
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>D5
   </td>
   <td>PA10
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>6
   </td>
   <td>D6
   </td>
   <td>PA09
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>7
   </td>
   <td>D7
   </td>
   <td>PB07
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>8
   </td>
   <td>D8
   </td>
   <td>PB06
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>9
   </td>
   <td>D9
   </td>
   <td>PB30
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Analog</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>14
   </td>
   <td>A0
   </td>
   <td>PA07
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>15
   </td>
   <td>A1
   </td>
   <td>PA06
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>16
   </td>
   <td>A2
   </td>
   <td>PA05
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>17
   </td>
   <td>A3
   </td>
   <td>PA04
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>18
   </td>
   <td>A4
   </td>
   <td>PB09
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>19
   </td>
   <td>A5
   </td>
   <td>PB08
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><strong>Wire</strong>
   </td>
   <td><strong>PQBH40 I2C</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>20
   </td>
   <td>SDA
   </td>
   <td>PB12
   </td>
   <td>SERCOM4.0
   </td>
  </tr>
  <tr>
   <td>21
   </td>
   <td>SCL
   </td>
   <td>PB13
   </td>
   <td>SERCOM4.1
   </td>
  </tr>
  <tr>
   <td><strong>SPI</strong>
   </td>
   <td><strong>PQBH40 SPI</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>23
   </td>
   <td>SDI/MISO
   </td>
   <td>PB01
   </td>
   <td>SERCOM5.3
   </td>
  </tr>
  <tr>
   <td>24
   </td>
   <td>SDO/MOSI
   </td>
   <td>PB02
   </td>
   <td>SERCOM5.0
   </td>
  </tr>
  <tr>
   <td>25
   </td>
   <td>SCK
   </td>
   <td>PB03
   </td>
   <td>SERCOM5.1
   </td>
  </tr>
  <tr>
   <td><strong>Serial1</strong>
   </td>
   <td><strong>PQBH40 UART</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>30
   </td>
   <td>TX/D30
   </td>
   <td>PA22
   </td>
   <td>SERCOM3.0
   </td>
  </tr>
  <tr>
   <td>31
   </td>
   <td>RX/D31
   </td>
   <td>PA23
   </td>
   <td>SERCOM3.1
   </td>
  </tr>
  <tr>
   <td><strong>SPI1</strong>
   </td>
   <td><strong>Flash SPI</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>34
   </td>
   <td>FLASH_SDI/SDI1
   </td>
   <td>PA18
   </td>
   <td>SERCOM1.2
   </td>
  </tr>
  <tr>
   <td>35
   </td>
   <td>FLASH_SDO/SDO1
   </td>
   <td>PA16
   </td>
   <td>SERCOM1.0
   </td>
  </tr>
  <tr>
   <td>36
   </td>
   <td>FLASH_SCK/SCK1
   </td>
   <td>PA17
   </td>
   <td>SERCOM1.1
   </td>
  </tr>
  <tr>
   <td>37
   </td>
   <td>FLASH_CS/SS1
   </td>
   <td>PA19
   </td>
   <td>Digital IO, active low
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Miscellaneous</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>38
   </td>
   <td>SD_CS/D38
   </td>
   <td>PB22
   </td>
   <td>Chip select for SD card, active low
   </td>
  </tr>
  <tr>
   <td>10
   </td>
   <td>INT_IMU/D10
   </td>
   <td>PA12
   </td>
   <td>IMU interrupt input, active high
   </td>
  </tr>
  <tr>
   <td>11
   </td>
   <td>SAT_PWR_EN/D11
   </td>
   <td>PA15
   </td>
   <td>Power enable signal from EPS, active high
   </td>
  </tr>
  <tr>
   <td>13
   </td>
   <td>LED/D13
   </td>
   <td>PA08
   </td>
   <td>NeoPixel RGB LED
   </td>
  </tr>
  <tr>
   <td>12
   </td>
   <td>OVTEMP/D12
   </td>
   <td>PB00
   </td>
   <td>Overtemperature alert signal from EPS, active high
   </td>
  </tr>
  <tr>
   <td>32
   </td>
   <td>SWCLK/D32
   </td>
   <td>PA30
   </td>
   <td>SWD clock for programming and debugging. Can be used as digital IO
   </td>
  </tr>
  <tr>
   <td>33
   </td>
   <td>SWDIO/D33
   </td>
   <td>PA31
   </td>
   <td>SWD data for programming and debugging. Can be used as digital IO
   </td>
  </tr>
</table>