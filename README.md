# NanoStat ESP32 Wi-Fi Potentiostat with Printed Case

![NanoStat potentiostat in its printed case with the WE, RE and CE test leads](images/cover.jpg)

A pocket-size potentiostat for electrochemistry teaching and lab work. An ESP32 drives a Texas Instruments LMP91000 analog front end, and the instrument serves its own web page over Wi-Fi: you set up a cyclic voltammetry or other sweep in a browser, run it, and download the data. You order the fully assembled circuit board from the open design files, print a small two-part case, add three test leads for the working, reference and counter electrodes, and flash the firmware. It runs from USB power, with an optional small LiPo cell.

Remix of [NanoStat](https://github.com/PeterJBurke/Nanostat) by Peter J. Burke (BurkeLab), updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The firmware is the PlatformIO project in `source/upstream/` (open the folder with `platformio.ini`; the web pages are in `source/upstream/data/`), the board order files for version 3.5.4 are in `source/upstream/GerberFiles/Version3dot5dot4/`, and the four print files are in `print-files/`.

NanoStat is a small three-electrode potentiostat. An ESP32-PICO-D4 sets the cell voltage through a Texas Instruments LMP91000 analog front end and reads the current back, and it serves its own web page over Wi-Fi, so any phone, tablet or computer with a browser runs the experiments and downloads the data. It is described in the paper "NanoStat: An open source, fully wireless potentiostat" (S. C.-H. Lee and P. J. Burke, Electrochimica Acta, 2022).

NanoStat is a lab and education instrument. It is not a medical or diagnostic device, and its readings must not be used to make health decisions.

### What you need

- **The assembled NanoStat board, version 3.5.4.** The board is almost entirely tiny surface-mount parts (ESP32-PICO-D4, LMP91000, CP2104 USB bridge, TP4057 charger), so order it assembled. The GitHub repo holds everything a board house needs in `GerberFiles/Version3dot5dot4/`: the Gerber zip, `BOM_ESP32StatRev3_5_4_2024-11-27.csv` and `PickAndPlace_1-PCB_ESP32StatRev3_5_4_2024-11-27.csv`, plus the EasyEDA schematic and PCB files. Upload the three files to a PCB assembly service (the author used JLCPCB; any service that assembles from Gerber + BOM + pick-and-place works). The LMP91000 has had stock problems in the past; check that the service has it before you pay. The 2-pin battery header and the 3-pin electrode header are in the BOM, so the board arrives ready to use.
- The parts in the Bill of Material: a Micro-USB data cable, dupont-to-alligator test leads, a resistor kit for the dummy cell, and filament for the case.
- Your own electrodes and electrochemical cell. NanoStat connects to any three-electrode cell (working, reference and counter electrode) through the 3-pin header; which electrodes and chemicals you use is up to your experiment.

### 1. Flash the firmware and the web files

Do this first, before the board goes into the case, so you can still reach the BOOT and RESET buttons.

1. Install Visual Studio Code and the PlatformIO extension. On Linux, install git as well, and run `sudo apt-get install python3-venv` if PlatformIO asks for it.
2. Download or clone the source from the GitHub repo (the `source/upstream` folder holds the pinned NanoStat code). Open the folder in VS Code; PlatformIO reads `platformio.ini`, which builds for the `pico32` board with the Arduino framework and pulls in the LMP91000, AsyncTCP, ESPAsyncWebServer, ArduinoJson, WebSockets and DNSServer libraries.
3. Plug the board into the computer with the Micro-USB data cable. It shows up as a serial port (on Linux usually `/dev/ttyUSB0`; give yourself access with `sudo chmod a+rw /dev/ttyUSB0`). The CP2104 USB bridge needs no extra driver on Linux; Windows and macOS may ask for the Silicon Labs CP210x driver.
4. Optional but recommended for a new board: erase the flash (PlatformIO: Platform > Erase Flash).
5. Build and upload the firmware (PlatformIO: Upload).
6. Upload the web files: PlatformIO: Platform > Build Filesystem Image, then Upload Filesystem Image. This copies the `data/` folder (the HTML and JavaScript pages) into the ESP32's SPIFFS storage. Without this step the board has no user interface.
7. Open the serial monitor at 115200 baud to watch the boot messages.

If an upload will not start, hold BOOT, tap RESET, release BOOT and try again.

### 2. Connect it to your Wi-Fi

1. Power the board from any USB charger or computer port and wait a few seconds.
2. On your phone or laptop, join the Wi-Fi network **NanoStatAP**. It is an open network with no password, so do the setup somewhere you trust and finish it promptly.
3. Browse to `http://192.168.4.1`. The setup page lists nearby networks. Enter the name and password of your own Wi-Fi network and save, then reboot the board from the page.
4. Rejoin your normal Wi-Fi and browse to `http://nanostat.local`. If your device does not resolve `.local` names, find the NanoStat's address in your router's list of connected devices and type the IP address instead.

The board remembers the Wi-Fi settings. Firmware updates can later be done over Wi-Fi from the board's own pages.

### 3. Print and fit the case

The case comes in two versions. Print the one that matches your power choice:

- `Case-no-battery.stl` + `Lid-no-battery.stl` (43.7 x 25.2 x 12 mm) for the USB-powered build. This is the build this guide recommends.
- `Case-with-battery.stl` + `Lid-with-battery.stl` (43.7 x 23.2 x 18 mm) with a lower compartment for a small flat LiPo cell (see section 6 first).

(In the GitHub source these are `case/nobattery/` and `case/withbattery/`, each with a `Case.stl` and a `Lid.stl`.)

PLA is fine. Use 0.2 mm layers and 15-20 % infill; print the case on its bottom and the lid flat. The lid has several rectangular cut-outs that sit over the board's headers, buttons and LEDs. Slide the finished board into the case with the USB jack at the opening in the end wall, check that the cut-outs line up with the parts on the board, and press the lid on. It is held by friction; if it is loose, add a small strip of tape on the inside edge rather than forcing it.

### 4. Check it with a dummy cell

Before you connect real electrodes, prove the instrument with a plain resistor:

1. Take one 10 kOhm resistor from the resistor kit.
2. Clip the WE (working electrode) lead to one end of the resistor.
3. Clip the RE (reference) and CE (counter) leads together to the other end.
4. In the web interface, run a cyclic voltammetry sweep over a modest range (for example -0.5 V to +0.5 V).

A resistor behaves like Ohm's law says: the plot should be a straight line through zero, about 0.1 mA per volt for 10 kOhm. If the slope is right but offset, use the calibration page in the web interface. If the plot is flat, check the lead order and that the leads sit firmly on the pins.

Label the leads (WE, RE, CE) with tape as shown in the upstream photo so they never get swapped.

### 5. First measurement

1. Connect WE, RE and CE to your cell. Keep the leads short and away from mains cables; the currents are small and pick up noise easily.
2. Open `http://nanostat.local`, choose the technique (cyclic voltammetry, square wave, normal pulse or differential pulse voltammetry, or chronoamperometry), set the potential range, scan rate and gain, and start.
3. When the run ends, download the data file from the web page and analyse it in a spreadsheet or your own scripts.

The full help for every page is built into the web interface (Help). The paper linked above shows worked examples.

### 6. Battery option (read before you order)

The board has a LiPo charger (TP4057) and a 2-pin battery header (2.54 mm pitch), so NanoStat can run without a cable. Two things to know first:

- **Charge current.** On the published board the charger's program resistor R7 is 2.15 kOhm, which sets roughly 0.47 A of charge current. The flat 402040 cell (about 280 mAh) that fits the battery case should be charged at no more than about 1C, that is under 0.3 A. If you want the battery build, change R7 to **4.7 kOhm** (0402, 1 %) in the BOM before you order the board; that gives about 0.21 A. Do not charge a small cell at the stock setting.
- **Connector and polarity.** Flat LiPo cells usually come with a small JST connector or bare leads, and the board has a 2.54 mm pin header. Fit a matching 2-pin 2.54 mm housing to the cell, and check the polarity against the VBAT/GND marking on the board before you plug it in. A reversed cell can destroy the board.

Use only a cell with a built-in protection circuit, and print the battery version of the case. Without a battery the board simply runs from USB.

### Troubleshooting

- **No NanoStatAP network:** the filesystem image may be missing or the firmware failed to start. Check the serial monitor at 115200 baud; re-upload the filesystem image.
- **`nanostat.local` does not open:** use the IP address from your router, and make sure the phone/computer is on the same Wi-Fi as the NanoStat.
- **Upload fails:** use a data cable (not charge-only), try another USB port, and use the BOOT/RESET sequence from section 1.
- **Flat line during a measurement:** check the lead order (WE, RE, CE), check the gain setting, and repeat the dummy-cell test.
- **Noisy data:** shorten the leads, keep the cell away from motors and chargers, and run the NanoStat from a battery or a clean USB supply.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-nanostat-esp32-potentiostat/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=nanostat-esp32-potentiostat)
- [Bill of Material (PDF)](docs/NanoStat%20ESP32%20Wi-Fi%20Potentiostat%20with%20Printed%20Case%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/NanoStat%20ESP32%20Wi-Fi%20Potentiostat%20with%20Printed%20Case%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 4 print files (STL): case and lid for the USB-powered build and for the battery build, unchanged from the original (`case/nobattery/` and `case/withbattery/` upstream).
- `source/upstream/` - the original NanoStat repository at commit `da3e52d8c82da95579ceaed8b8f02be1973c5ff5`: PlatformIO firmware (`platformio.ini`, `src/`, `include/`, `lib/`, `test/`), the web interface (`data/`), Gerber, BOM and pick-and-place files for each board version, the case STL and Fusion 360 files, README and the MIT `LICENSE`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Peter J. Burke (BurkeLab), NanoStat - https://github.com/PeterJBurke/Nanostat (commit `da3e52d8c82da95579ceaed8b8f02be1973c5ff5`).

MIT License - see `LICENSE` (the upstream licence text, also kept at `source/upstream/LICENSE`).

Changes in this repository: a new build guide (ordering the assembled board, flashing the firmware and web files first, then Wi-Fi setup, case, dummy-cell check, first measurement, battery option and troubleshooting) and Bill of Material, and the print files collected in `print-files/`. Firmware, board and print files are unchanged.
