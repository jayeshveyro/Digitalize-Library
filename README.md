#  Digitalize Library 

The project makes use of rfid cards  for library cards and a barcode scanner for uploading the books into the database. The rfid library card allows hassle-free issuing and returing of book.
# Working of Project

## Issuing the Book   
The library system works by having separate buttons for issuing and returning books. I think you press issue when you want to check one out then tap the rfid card so it knows the student and shows their details. After scanning the barcode it checks if the book can be taken and if so it confirms on the display with a beep. 
## Returning the Book 
Returning follows a similar process but starts with the return button instead. The student card is scanned again and then the book barcode. It only allows it if it matches what was issued before. 


## Circuit Diagram

| ESP32-C3 Pin | Component Connection |
|---|---|
| GPIO 0 | TFT RST |
| GPIO 1 | TFT DC |
| GPIO 2 | Issue Button |
| GPIO 3 | RC522 RST |
| GPIO 4 | Shared SPI SCK |
| GPIO 5 | Shared SPI MISO |
| GPIO 6 | Shared SPI MOSI |
| GPIO 7 | RC522 SDA / SS |
| GPIO 8 | Return Button |
| GPIO 9 | Buzzer Driver Signal |
| GPIO 10 | TFT CS |
| 3V3 | RC522 VCC, TFT VCC |
| GND | All Component Grounds |

## How to Flash the Firmware
1. Install the Arduino IDE from the official website.(https://www.arduino.cc/en/software/)
2. Downlod the below mentioned libraries from Library Manager 
   A)SPI.h
   B)MFRC522.h
   C)Adafruit_GFX.h
   D)Adafruit_ILI9341.h
3. Downlod the ESP32 Boards Library by Espressif from Boards Manager
4. Downlod the Code from the Repo.
5. Open it and connect your XIAO ESP32 C3  by USB Cable.
6. Select Board and Port for Uploading the Code.
7. Click the Upload Button and you are ready to go!


## Bill Of Materials
| No. | Component | Qty. | Unit Price | Total |
|---:|---|---:|---:|---:|
| 1 | [RC522 RFID Reader](https://robu.in/product/rc522-rfid-card-reader-module-13-56mhz/) | 1 | ₹93 | ₹93 |
| 2 | [RFID Cards](https://robu.in/product/rfid-13-56mhz-card/) | 1 | ₹51 | ₹51 |
| 3 | [Tactile Switch Caps](https://robu.in/product/round-cap-for-12x12x7-3mm-square-switch-black-pack-of-10/) | 1 | ₹21 | ₹21 |
| 4 | [Tactile Push Buttons](https://robu.in/product/12x12x7-3mm-tactile-push-button-switch-10pcs/) | 1 | ₹58 | ₹58 |
| 5 | [XIAO ESP32-C3](https://robu.in/product/seeed-studio-xiao-esp32c3-tiny-mcu-board-with-wi-fi-and-ble-battery-charge-supported-power-efficiency-and-rich-interface/) | 1 | ₹739 | ₹739 |
| 6 | [TFT LCD Display](https://robu.in/product/2-2-inch-240320-lcd-color-screen-tft-spi-serial-interface-module-compatible-with-5110/) | 1 | ₹679 | ₹679 |
| 7 | [Passive Buzzer](https://robu.in/product/1-month-warranty-1248/) | 1 | ₹47 | ₹47 |
| 8 | [Helett HT410 Barcode Scanner](https://www.amazon.in/helett-HT410-Handheld-Indicator-Induction/dp/B0CBC9G7W2/) | 1 | ₹1,650 | ₹1,650 |
| 9 | [Printing Legion] | 1 | ₹602 | ₹602 |
| | | | **Grand Total** | **₹3,940** |
	
	
	
## CAD design
<img width="389" height="491" alt="Screenshot 2026-12-22 220630" src="https://github.com/user-attachments/assets/7f7c9711-620f-432e-8450-4ce9a51313c2" />
<img width="1365" height="720" alt="Screenshot 2026-12-22 220610" src="https://github.com/user-attachments/assets/11dc842f-ceda-4ad3-802d-91bc4f325433" />

