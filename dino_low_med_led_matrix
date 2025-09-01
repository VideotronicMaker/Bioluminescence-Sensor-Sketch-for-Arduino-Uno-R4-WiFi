/*
 * Combined Adafruit TSL2591 Sensor Sketch with LED Matrix Animation
 * * This sketch uses the Adafruit TSL2591 library to read light levels.
 * It is initially configured for high sensitivity (low light) but includes
 * commented-out options for other gain/timing settings for flexibility.
 * * It displays an animation on the Arduino Uno R4 WiFi's built-in LED matrix,
 * where the animation frame corresponds to the measured light intensity (Lux).
 * * Hardware Connections:
 * - TSL2591 Sensor:
 * - VCC: 3.3V or 5V on Arduino
 * - GND: GND on Arduino
 * - SDA: SDA on Arduino Uno R4 WiFi (or default I2C SDA pin)
 * - SCL: SCL on Arduino Uno R4 WiFi (or default I2C SCL pin)
 * - LED Matrix: Built into the Arduino Uno R4 WiFi
 *
 * Libraries Required:
 * - Adafruit TSL2591 Library
 * - Adafruit Unified Sensor Library
 * - Arduino_LED_Matrix
 * - Wire (usually included with Arduino IDE)
 * * Date: May 2, 2025
 */

#include <Wire.h>
#include <Adafruit_Sensor.h>
#include "Adafruit_TSL2591.h" // Adafruit library for the sensor
#include "Arduino_LED_Matrix.h" // For the built-in LED matrix

// --- LED Matrix Setup ---
ArduinoLEDMatrix matrix; // Create the matrix object

// Animation frames 
// (Each row is { Word0, Word1, Word2, Delay } - Delay is unused here)
const uint32_t biolumgraph[][4] = {
    {0x80080080, 0x8008008, 0x800800, 66},     // Frame 0 (Lowest Light)
    {0x800800c0, 0xc00c00c, 0x800800, 66},     // Frame 1
    {0x800800c0, 0xe00e00c, 0x800800, 66},     // Frame 2
    {0x800c00e0, 0xf00f00e, 0xc00800, 66},     // Frame 3
    {0xc00e00f0, 0xf00f00f, 0xe00c00, 66},     // Frame 4
    {0xe00f00f8, 0xfc0fc0f, 0x80f00e00, 66},   // Frame 5
    {0xf00f80fc, 0xfe0fe0f, 0xc0f80f00, 66},   // Frame 6
    {0xf80fc0fe, 0xff0ff0f, 0xe0fc0f80, 66},   // Frame 7
    {0xfc0fe0ff, 0xff8ff8f, 0xf0fe0fc0, 66},   // Frame 8
    {0xfe0ff0ff, 0x8ffcffcf, 0xf8ff0fe0, 66},   // Frame 9
    {0xff0ff8ff, 0xcffeffef, 0xfcff8ff0, 66}    // Frame 10 (Highest Light in mapped range)
};

// Calculate the number of animation frames
const int numFrames = sizeof(biolumgraph) / sizeof(biolumgraph[0]);

// --- Sensor Setup ---
// Create the sensor object, passing in a unique ID (e.g., 2591)
Adafruit_TSL2591 tsl = Adafruit_TSL2591(2591);

//==========================================================================
// SETUP FUNCTION - Runs once at startup
//==========================================================================
void setup(void)
{
    // Initialize Serial communication at 115200 baud
    // *** Make sure Serial Monitor in Arduino IDE is also set to 115200 ***
    Serial.begin(9600); 
    // Wait for Serial port to connect. Needed for native USB port boards like Uno R4.
    // Remove the 'while(!Serial);' if not needed for your board/setup, 
    // but it's generally good practice for boards with native USB.
    while (!Serial); 
    delay(500); // Small delay to ensure serial is ready

    Serial.println(F("Starting TSL2591 Sensor + LED Matrix Sketch"));
    Serial.println(F("-----------------------------------------"));

    // Initialize the LED Matrix
    matrix.begin();
    Serial.println(F("LED Matrix Initialized."));

    // Initialize the TSL2591 sensor
    if (tsl.begin())
    {
        Serial.println(F("Found a TSL2591 sensor."));
    }
    else
    {
        Serial.println(F("ERROR: No TSL2591 sensor found. Check wiring. Halting."));
        while (1); // Stop execution if sensor isn't found
    }

    /* Display some basic information about the sensor */
    displaySensorDetails();

    /* Configure the sensor gain and integration time. */
    /* Defaults to low-light settings, but all options are shown as comments */
    /* inside the function for easy modification. */
    configureSensorSettings(); 

    Serial.println(F("Setup complete. Starting measurements loop..."));
    Serial.println(F("========================================="));
}

//==========================================================================
// LOOP FUNCTION - Runs repeatedly after setup
//==========================================================================
void loop(void)
{
    // Read sensor data, calculate Lux, and update the LED matrix
    readSensorAndUpdateMatrix();

    // Calculate delay based on the sensor's current integration time
    // Add ~100ms buffer to ensure reading is complete before next cycle
    unsigned long integrationTimeMillis = (tsl.getTiming() + 1) * 100;
    unsigned long delayTime = integrationTimeMillis + 100; 
    
    // Ensure minimum delay to prevent busy-looping if integration time is short
    if (delayTime < 200) {
        delayTime = 200; 
    }
    
    delay(delayTime); 
}

//==========================================================================
// SENSOR CONFIGURATION FUNCTION
// Call this from setup() to initialize settings.
// Call this again anytime if you want to change settings dynamically (advanced).
// Includes options via comments - Defaults to Low Light settings.
//==========================================================================
void configureSensorSettings(void) 
{
    Serial.println(F("Configuring Sensor Settings..."));
    
    //-----------------------------------------------------
    // Set GAIN
    //-----------------------------------------------------
    // Higher gain increases sensitivity (for low light).
    // Lower gain reduces sensitivity but increases range (for bright light).
    // *** Ensure only ONE of the following tsl.setGain() lines is uncommented ***
    
    // tsl.setGain(TSL2591_GAIN_LOW);    // 1x gain (Range: ~1 - 88,000 Lux) - Use for bright light
    // tsl.setGain(TSL2591_GAIN_MED);    // 25x gain (Range: ~0.04 - 3,500 Lux) - Use for medium light
    tsl.setGain(TSL2591_GAIN_HIGH);      // 428x gain (Range: ~0.002 - 200 Lux) - Use for low light (**DEFAULT**)
    // tsl.setGain(TSL2591_GAIN_MAX);    // 9876x gain (Range: ~0.0001 - 10 Lux) - Use for extremely low light (most sensitive, saturates easily)

    //-----------------------------------------------------
    // Set TIMING (Integration Time)
    //-----------------------------------------------------
    // Longer integration time increases sensitivity (gathers light for longer).
    // Shorter integration time allows faster readings but reduces sensitivity.
    // *** Ensure only ONE of the following tsl.setTiming() lines is uncommented ***

    // tsl.setTiming(TSL2591_INTEGRATIONTIME_100MS); // 100 ms (Fastest, least sensitive)
    // tsl.setTiming(TSL2591_INTEGRATIONTIME_200MS); // 200 ms
     tsl.setTiming(TSL2591_INTEGRATIONTIME_300MS); // 300 ms
    // tsl.setTiming(TSL2591_INTEGRATIONTIME_400MS); // 400 ms
    // tsl.setTiming(TSL2591_INTEGRATIONTIME_500MS); // 500 ms
    // tsl.setTiming(TSL2591_INTEGRATIONTIME_600MS);   // 600 ms (Slowest, most sensitive - **DEFAULT**)

    //-----------------------------------------------------
    // Display the currently ACTIVE settings for confirmation
    //-----------------------------------------------------
    Serial.println(F("------------------------------------"));
    Serial.println(F("Active Sensor Configuration:"));
    Serial.print (F("Gain:         "));
    tsl2591Gain_t currentGain = tsl.getGain(); // Get the actual current gain
    switch(currentGain)
    {
        case TSL2591_GAIN_LOW: Serial.println(F("1x (Low)")); break;
        case TSL2591_GAIN_MED: Serial.println(F("25x (Medium)")); break;
        case TSL2591_GAIN_HIGH: Serial.println(F("428x (High)")); break;
        case TSL2591_GAIN_MAX: Serial.println(F("9876x (Max)")); break;
        default: Serial.println(F("Unknown")); break;
    }
    Serial.print (F("Timing:       "));
    // Get the actual current timing and convert to milliseconds
    Serial.print((tsl.getTiming() + 1) * 100, DEC); 
    Serial.println(F(" ms"));
    Serial.println(F("------------------------------------"));
}

//==========================================================================
// READ SENSOR AND UPDATE MATRIX FUNCTION
// Called repeatedly from loop()
//==========================================================================
void readSensorAndUpdateMatrix(void)
{
    // Read IR and Full Spectrum raw counts from the sensor
    // Returns a 32-bit value: top 16 bits are IR, bottom 16 bits are Full Spectrum
    uint32_t lum = tsl.getFullLuminosity();
    uint16_t ir, full;
    ir = lum >> 16;       // Extract IR component (top 16 bits)
    full = lum & 0xFFFF;  // Extract Full Spectrum component (bottom 16 bits)

    // Calculate Lux using the Adafruit library function.
    // This function automatically uses the sensor's current gain and integration time settings.
    float lux = tsl.calculateLux(full, ir);

    // --- Print detailed sensor readings to Serial Monitor ---
    Serial.print(F("[ ")); Serial.print(millis()); Serial.print(F(" ms ] "));
    Serial.print(F("IR: ")); Serial.print(ir); Serial.print(F("  "));
    Serial.print(F("Full: ")); Serial.print(full); Serial.print(F("  "));
    Serial.print(F("Visible: ")); Serial.print(full - ir); Serial.print(F("  "));
    Serial.print(F("Lux: ")); 
    
    // Check for sensor saturation (raw counts maxed out)
    // TSL2591 saturates at 65535 for full spectrum, but IR can saturate earlier depending on gain.
    // A simpler check is if calculated Lux is very high or raw counts are maxed.
    // The library's calculateLux function handles saturation to some extent.
    // We will primarily check if raw `full` is maxed, as that's a definite saturation sign.
    if (full == 65535) { 
         Serial.println("Saturated! (Reduce Gain or Integration Time)");
    } 
    // Check if the calculated Lux is Not-a-Number (can happen in extreme darkness/error)
    else if (isnan(lux)) {
        Serial.println("0.000000 (Darkness/NaN)"); // Treat NaN as zero lux
        lux = 0.0; // Set lux to 0 for mapping
    } 
    // Check if Lux is negative (can happen due to noise at very low light)
    else if (lux < 0) {
         Serial.print(lux, 6); Serial.println(" (Negative Lux, treating as 0)");
         lux = 0.0; // Treat negative as zero for mapping
    }
    // Otherwise, print the calculated Lux value
    else {
        Serial.println(lux, 6); // Print lux with 6 decimal places
    }

    // --- LED Matrix Update Logic ---
    
    // ** IMPORTANT TUNING PARAMETER **
    // Adjust 'maxExpectedLux' based on the light source you are measuring.
    // Set this value slightly higher than the brightest Lux reading you expect
    // or want to map across the full range of the LED animation frames.
    // For very dim sources like dinoflagellates, start with a low value (e.g., 1.0 or 0.5).
    float maxExpectedLux = 1.0; // *** ADJUST THIS VALUE based on testing ***
    
    // Map the valid lux value (0 to maxExpectedLux) to an animation frame index
    int frameIndex;
    
    // Ensure lux is not negative before mapping
    if (lux <= 0) { 
        frameIndex = 0; // Map darkness or negative noise to the first frame
    } 
    // If lux exceeds the defined mapping range, clamp it to the last frame
    else if (lux >= maxExpectedLux) { 
        frameIndex = numFrames - 1; 
    } 
    // Otherwise, map the lux value proportionally within the range
    else {
        // Use floating point math for mapping proportion then cast to int
        frameIndex = (int)( (lux / maxExpectedLux) * (numFrames - 1) );
        // Alternative using map() with integers after scaling:
        // frameIndex = map(long(lux * 1000), 0, long(maxExpectedLux * 1000), 0, numFrames - 1); 
    }
    
    // Ensure frameIndex is within the valid array bounds (safety check)
    frameIndex = constrain(frameIndex, 0, numFrames - 1);

    // Load the selected frame data onto the LED matrix buffer
    matrix.loadFrame(biolumgraph[frameIndex]);
    // The matrix display updates automatically in the background by its library

    // Optional: Print the mapping details
    Serial.print(F("Mapped Lux Range: 0.00 to ")); Serial.print(maxExpectedLux, 2); 
    Serial.print(F(" -> Frame Index: ")); Serial.println(frameIndex);
    Serial.println(F("---")); // Print separator line for readability
}


//==========================================================================
// Display Sensor Details Function
// Prints static information about the sensor chip.
//==========================================================================
void displaySensorDetails(void)
{
    // Get sensor details using the Adafruit Unified Sensor API
    sensor_t sensor;
    tsl.getSensor(&sensor);
    
    Serial.println(F("------------------------------------"));
    Serial.println(F("Sensor Details:"));
    Serial.print (F("  Name:         ")); Serial.println(sensor.name);
    Serial.print (F("  Driver Ver:   ")); Serial.println(sensor.version);
    Serial.print (F("  Unique ID:    ")); Serial.println(sensor.sensor_id);
    Serial.print (F("  Max Value:    ")); Serial.print(sensor.max_value); Serial.println(F(" lux")); // Theoretical max
    Serial.print (F("  Min Value:    ")); Serial.print(sensor.min_value); Serial.println(F(" lux")); // Theoretical min
    Serial.print (F("  Resolution:   ")); Serial.print(sensor.resolution, 4); Serial.println(F(" lux")); // Smallest change detectable
    Serial.println(F("------------------------------------"));
    Serial.println(F("")); // Add a blank line for spacing
    
    // Give a brief moment for user to read details if needed
    delay(500); 
}

// --- Other Reading Functions (kept commented out for reference) ---
/*
// Simple read example (less common for Lux calculation)
void simpleRead(void)
{
  // Simple data read example. Just read the infrared, fullspecrtrum diode 
  // or 'visible' (difference between the two) channels.
  // This can take 100-600 milliseconds! Uncomment whichever of the following you want to read
  // uint16_t x = tsl.getLuminosity(TSL2591_VISIBLE);
  // uint16_t x = tsl.getLuminosity(TSL2591_FULLSPECTRUM);
  // uint16_t x = tsl.getLuminosity(TSL2591_INFRARED);

  // Serial.print(F("[ ")); Serial.print(millis()); Serial.print(F(" ms ] "));
  // Serial.print(F("Luminosity: "));
  // Serial.println(x, DEC);
}

// Unified Sensor API read example (alternative way to get Lux)
void unifiedSensorAPIRead(void)
{
  // Get a new sensor event 
  sensors_event_t event;
  tsl.getEvent(&event); // Populates 'event' with light data (event.light)
 
  // Display the results (light is measured in lux) 
  // Serial.print(F("[ ")); Serial.print(event.timestamp); Serial.print(F(" ms ] "));
  // if ((event.light == 0) |
  //     (event.light > 4294967040.0) |  // Check for over/underflow
  //     (event.light < -4294967040.0))
  // {
  //    If event.light = 0 lux the sensor is probably saturated 
  //    and no reliable data could be generated! 
  //    if event.light is +/- 4294967040 there was a float over/underflow 
  //   Serial.println(F("Invalid data (adjust gain or timing)"));
  // }
  // else
  // {
  //   Serial.print(event.light); Serial.println(F(" lux"));
  // }
}
*/
