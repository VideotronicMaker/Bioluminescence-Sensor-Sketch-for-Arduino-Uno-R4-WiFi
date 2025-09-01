# Bioluminescence-Sensor-Sketch-for-Arduino-Uno-R4-WiFi

This project combines an **Waveshare TSL25911 light sensor** with an **Arduino Uno R4 WiFi** to measure light levels and visualize the intensity on the board's built-in LED matrix. It serves as an accessible, hands-on educational tool for exploring physical computing and **bioluminescence**.

---

## Features

* **Real-time Lux Measurement:** Utilizes the TSL25911 sensor for high-sensitivity light readings.
* **Dynamic LED Matrix Visualization:** The Arduino Uno R4 WiFi's built-in LED matrix displays an animation that changes dynamically with the measured light intensity.
* **Configurable Settings:** The sketch includes options to easily adjust sensor gain and integration time to adapt to various lighting conditions, from extremely low light to bright environments.
* **Detailed Serial Output:** Provides comprehensive data to the Serial Monitor, including raw sensor counts, calculated Lux values, and current sensor settings for debugging and analysis.

---

## Hardware Requirements

* **Microcontroller Board:** Arduino Uno R4 WiFi
* **Light Sensor:** Waveshare TSL25911 High Dynamic Range Digital Light Sensor
* **Connection Wires:** Jumper wires for I2C communication or Quick Connect

---

## Software & Dependencies

* **Arduino IDE:** The development environment for compiling and uploading the sketch.
* **Required Libraries:** Install the following libraries via the Arduino Library Manager in the Arduino IDE:
    * `Adafruit TSL2591 Library`
    * `Adafruit Unified Sensor`
    * `Arduino_LED_Matrix`

---

## Connection Instructions

Connect the Adafruit TSL2591 sensor to the Arduino Uno R4 WiFi using the following I2C connections:

| **TSL2591 Pin** | **Arduino Uno R4 WiFi Pin** |
| :---: | :---: |
| VCC | 3.3V or 5V |
| GND | GND |
| SDA | SDA |
| SCL | SCL |

---

## Getting Started

1.  **Install Libraries:** Open the Arduino IDE, go to `Tools > Manage Libraries...`, search for each of the required libraries, and click `Install`.
2.  **Connect Hardware:** Wire the TSL25911 sensor to your Arduino board as shown in the table above.
3.  **Upload Sketch:** Open the `Bioluminescence_Sensor_Sketch.ino` file in the Arduino IDE. Ensure "Arduino Uno R4 WiFi" is selected under the `Tools > Board` menu. Click the `Upload` button.
4.  **Open Serial Monitor:** After a successful upload, open the Serial Monitor by going to `Tools > Serial Monitor`. Set the baud rate to **9600**.

---

## Usage and Tuning

The sketch is pre-configured for low-light scenarios, which is ideal for measuring faint light sources like bioluminescence.

* **Tuning the `maxExpectedLux` Value:** The most important tuning parameter is `maxExpectedLux` located in the `readSensorAndUpdateMatrix()` function. This value sets the upper bound of the light level that will be mapped across the LED animation frames. You will need to adjust this value based on the light source you are measuring. For dim sources, a small value (e.g., `1.0` or less) is recommended.
* **Adjusting Sensor Gain and Timing:** If you are measuring a different light source, you can change the sensor's sensitivity by adjusting the `setGain()` and `setTiming()` settings in the `configureSensorSettings()` function. Uncomment the desired lines to select a different gain or integration time.
