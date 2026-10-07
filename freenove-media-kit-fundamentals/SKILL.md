---
name: freenove-media-kit-fundamentals
description: Learn the basics of the Freenove Media Kit for ESP32-S3 including hardware setup, LED control, button input, battery monitoring, SD card operations, and Arduino IDE configuration. Use this skill when starting with the Freenove Media Kit, setting up the development environment, controlling the RGBW LED, reading button states, monitoring battery voltage, or accessing SD card storage.
---

# Freenove Media Kit Fundamentals

Master the essential hardware and software foundations of the Freenove Media Kit for ESP32-S3. This skill covers setup, basic I/O operations, and core peripherals.

## What is the Freenove Media Kit?

The **Freenove Media Kit for ESP32-S3** is a comprehensive learning platform featuring:
- **ESP32-S3 WROOM-1** module (240MHz dual-core, WiFi/Bluetooth 5, 8MB PSRAM)
- **RGBW LED** (WS2812B addressable LED)
- **TFT LCD Display** (FNK0102A: 1.14" 135x240 ST7789, FNK0102B: 3.5" 320x480 ST7796)
- **Camera Module** (OV2640 or OV3660)
- **Audio System** (I2S speaker and microphone)
- **SD Card** (SDMMC interface)
- **User Input** (Button and potential touch)
- **Battery Management** (Voltage monitoring)

## Hardware Overview

### ESP32-S3 Key Features
- **Processor**: Xtensa LX7 dual-core up to 240MHz
- **Memory**: 512KB SRAM + 8MB PSRAM (external)
- **Storage**: 16MB Flash (external QSPI)
- **Connectivity**: 2.4GHz WiFi (802.11 b/g/n), Bluetooth 5 (LE)
- **Security**: Support for digital signatures, HMAC, secure boot

### Critical Pin Assignments

| Component | Pin(s) | Notes |
|-----------|--------|-------|
| RGBW LED | GPIO 48 | WS2812B data line |
| Buttons | GPIO 19 | Analog resistor ladder (several keys on one ADC pin) |
| Battery ADC | GPIO 20 | 12-bit ADC with voltage divider (also LCD reset/power) |
| SD Card CLK | GPIO 39 | SDMMC clock (fixed) |
| SD Card CMD | GPIO 38 | SDMMC command (fixed) |
| SD Card D0 | GPIO 40 | SDMMC data (fixed) |
| I2S BCLK | GPIO 42 | Audio bit clock |
| I2S DOUT | GPIO 1 | Audio data output |
| I2S LRC | GPIO 41 | Audio left/right clock |
| Mic I2S SCK | GPIO 3 | Microphone bit clock |
| Mic I2S WS | GPIO 14 | Microphone word select |
| Mic I2S DIN | GPIO 46 | Microphone data input |
| TFT SCLK | GPIO 47 | Display SPI clock |
| TFT MOSI | GPIO 21 | Display SPI data |
| TFT CS | -1 | Not wired (always selected) |
| TFT DC | GPIO 45 | Display data/command |
| TFT RST | -1 (1.14") / GPIO 20 (3.5") | 1.14" sketches pulse GPIO 20 low/high before `tft.init()` |
| TFT BL | GPIO 2 | Display backlight |
| Camera | 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 15, 16, 17, 18 | See freenove-camera-display (`CAMERA_MODEL_ESP32S3_EYE`) |

**Source**: these pins come from Freenove's official repo for this kit
([Freenove_Media_Kit_for_ESP32-S3](https://github.com/Freenove/Freenove_Media_Kit_for_ESP32-S3), FNK0102):
the `Sketches/` folder and `Libraries/TFT_eSPI_Setups.zip`. Camera and display pins were verified on
real hardware (FNK0102A, OV2640). When in doubt, trust those files over this table.

**Note**: Some pins are fixed and must not be changed (SD card, certain I2S). Others can be remapped in software if needed.
The ESP32-S3 has no GPIO 22-25, and GPIO 26-37 are taken by flash and octal PSRAM on this module, so never assign them.

## Quick Start Decision Tree

| Goal | Start Here |
|------|------------|
| First time setup | [Development Environment Setup](#development-environment-setup) |
| Test hardware works | [Blink the LED](#hello-world-led-control) |
| Read user input | [Button Handling](#button-input) |
| Monitor power | [Battery Voltage](#battery-monitoring) |
| Store data/files | [SD Card Operations](#sd-card-operations) |

## Development Environment Setup

### 1. Install Arduino IDE

**Windows/macOS/Linux:**
1. Download Arduino IDE 2.x from [arduino.cc](https://www.arduino.cc/en/software)
2. Install and launch

### 2. Add ESP32 Board Support

**In Arduino IDE:**
1. Go to **File** → **Preferences**
2. Add to **Additional Board Manager URLs**:
   ```
   https://espressif.github.io/arduino-esp32/package_esp32_index.json
   ```
3. Click **OK**
4. Go to **Tools** → **Board** → **Board Manager**
5. Search for "ESP32" and install "ESP32 by Espressif Systems"

### 3. Select Board Configuration

**Required settings for Freenove Media Kit:**
- **Board**: "ESP32S3 Dev Module"
- **Port**: Select your COM port (Windows), /dev/cu.usbmodem* or /dev/cu.wchusbserial* (macOS, CH343 bridge), /dev/ttyACM* or /dev/ttyUSB* (Linux)
- **USB CDC On Boot**: Disabled when you connect through the CH343 port (Serial goes to UART0); Enabled only when using the native USB port
- **CPU Frequency**: 240MHz (WiFi/BT)
- **Core Debug Level**: None (or Verbose for troubleshooting)
- **Erase All Flash Before Sketch Upload**: Disabled (or Enabled for clean slate)
- **Flash Mode**: QIO 80MHz
- **Flash Size**: 16MB (128MBit)
- **Partition Scheme**: Huge APP (3MB No OTA/1MB SPIFFS)
- **PSRAM**: OPI PSRAM (verified on FNK0102A)
- **Upload Mode**: UART0 / Hardware CDC and JTAG

### 4. Install Required Libraries

**Libraries to install via Arduino Library Manager:**
1. Go to **Sketch** → **Include Library** → **Manage Libraries**
2. Install each:
   - **Freenove_WS2812_Lib_for_ESP32** - For LED control
   - **TFT_eSPI** by Bodmer - For display
   - **lvgl** - For advanced GUI (optional for now)
   - **ESP32-audioI2S** - For audio playback/recording (optional for now)

**Or install from ZIP files** provided in the kit's `Libraries/` folder.

### 5. First Upload Test

Connect your ESP32-S3 board via USB and upload a simple sketch:

```cpp
void setup() {
  Serial.begin(115200);
  Serial.println("ESP32-S3 ready!");
}

void loop() {
  Serial.println("Running...");
  delay(1000);
}
```

Open Serial Monitor (Tools → Serial Monitor) at 115200 baud to verify output.

## Hello World: LED Control

The RGBW LED is your first "Hello World" for hardware control.

### Basic LED Control

```cpp
#include "Freenove_WS2812_Lib_for_ESP32.h"

#define LEDS_COUNT 1
#define LEDS_PIN 48
#define CHANNEL 0

Freenove_ESP32_WS2812 strip = Freenove_ESP32_WS2812(
  LEDS_COUNT, LEDS_PIN, CHANNEL, TYPE_GRB
);

// Colors: Red, Green, Blue, White, Off
uint8_t colors[5][3] = {
  {255, 0, 0},    // Red
  {0, 255, 0},    // Green
  {0, 0, 255},    // Blue
  {255, 255, 255},// White
  {0, 0, 0}       // Off
};

void setup() {
  strip.begin();
  strip.setBrightness(10);  // 0-100
}

void loop() {
  for (int i = 0; i < 5; i++) {
    strip.setLedColorData(0, colors[i][0], colors[i][1], colors[i][2]);
    strip.show();
    delay(500);
  }
}
```

### LED Library API Reference

```cpp
// Initialize
strip.begin();
strip.setBrightness(0-100);

// Set color (0-255 for each channel)
strip.setLedColorData(led_index, red, green, blue);

// Update the LED
strip.show();

// Set all LEDs
strip.setLedColorDatas(red, green, blue);
```

### Common LED Patterns

**Fade effect:**
```cpp
for (int brightness = 0; brightness <= 255; brightness++) {
  strip.setLedColorData(0, brightness, 0, 0);  // Fade red
  strip.show();
  delay(10);
}
```

**Rainbow cycle:**
```cpp
for (int i = 0; i < 255; i++) {
  strip.setLedColorData(0, 255 - i, i, 0);  // Red to green
  strip.show();
  delay(10);
}
```

## Button Input

The kit's buttons share GPIO 19 through a resistor ladder: each key pulls the pin to a different
voltage. Freenove's `driver_button.cpp` (in `Sketch_14_LVGL_Camera`) uses these thresholds in mV:
`{2800 (idle), 0, 700, 2000, 1350, 2600}` with a +/-100 mV window. A plain `digitalRead() == LOW`
only catches the key that pulls to 0 V, so prefer the analog method.

### Reading Button State

**Analog method (detects button with filtering):**
```cpp
#define BUTTON_PIN 19

void setup() {
  Serial.begin(115200);
  analogReadResolution(12);
  analogSetAttenuation(ADC_11db);
}

void loop() {
  int buttonValue = analogReadMilliVolts(BUTTON_PIN);
  Serial.printf("Button ADC: %d mV\n", buttonValue);
  
  // Typical values: ~3300mV (not pressed), ~0mV (pressed)
  if (buttonValue < 100) {
    Serial.println("Button PRESSED!");
  }
  delay(100);
}
```

**Digital method (simpler):**
```cpp
#define BUTTON_PIN 19

void setup() {
  Serial.begin(115200);
  pinMode(BUTTON_PIN, INPUT_PULLUP);
}

void loop() {
  if (digitalRead(BUTTON_PIN) == LOW) {
    Serial.println("Button pressed!");
    delay(200);  // Simple debounce
  }
}
```

### Button Debouncing

For reliable button detection:

```cpp
#define BUTTON_PIN 19

unsigned long lastDebounceTime = 0;
unsigned long debounceDelay = 50;
int buttonState = HIGH;
int lastButtonState = HIGH;

void setup() {
  Serial.begin(115200);
  pinMode(BUTTON_PIN, INPUT_PULLUP);
}

void loop() {
  int reading = digitalRead(BUTTON_PIN);
  
  if (reading != lastButtonState) {
    lastDebounceTime = millis();
  }
  
  if ((millis() - lastDebounceTime) > debounceDelay) {
    if (reading != buttonState) {
      buttonState = reading;
      if (buttonState == LOW) {
        Serial.println("Button pressed!");
      }
    }
  }
  
  lastButtonState = reading;
}
```

## Battery Monitoring

The kit can monitor battery voltage through a voltage divider on GPIO 20.

### Reading Battery Voltage

```cpp
#define BATTERY_PIN 20
#define BATTERY_MIN 3200  // mV
#define BATTERY_MAX 4200  // mV

void setup() {
  Serial.begin(115200);
  pinMode(BATTERY_PIN, INPUT);
  analogReadResolution(12);
  analogSetAttenuation(ADC_11db);
}

void loop() {
  float voltage = readBatteryVoltage();
  Serial.printf("Battery: %.2fV\n", voltage / 1000.0);
  delay(1000);
}

float readBatteryVoltage() {
  int total = 0, valid = 0;
  
  // Sample 20 times for accuracy
  for (int i = 0; i < 20; i++) {
    int adcValue = analogReadMilliVolts(BATTERY_PIN);
    // Calculate actual voltage (voltage divider factor: 2.5, offset: -3300)
    int voltage = (adcValue * 2.5) - 3300;
    
    // Filter valid readings
    if (voltage > BATTERY_MIN && voltage < BATTERY_MAX) {
      total += voltage;
      valid++;
    }
    delay(50);
  }
  
  return (valid > 0) ? (total / valid) : 0;
}
```

### Battery Percentage Calculation

```cpp
int calculateBatteryPercent(float voltageMv) {
  if (voltageMv <= BATTERY_MIN) return 0;
  if (voltageMv >= BATTERY_MAX) return 100;
  return (int)((voltageMv - BATTERY_MIN) / (BATTERY_MAX - BATTERY_MIN) * 100);
}
```

**Typical Li-ion battery voltages:**
- 4.20V = 100% (fully charged)
- 3.70V = ~50% (nominal)
- 3.20V = ~0% (cutoff, recharge needed)

## SD Card Operations

The kit uses SDMMC (1-bit mode) for SD card access. Pins are fixed.

### SD Card Setup

```cpp
#include "driver_sdmmc.h"

#define SD_MMC_CMD 38  // Fixed - do not modify
#define SD_MMC_CLK 39  // Fixed - do not modify
#define SD_MMC_D0 40   // Fixed - do not modify

void setup() {
  Serial.begin(115200);
  
  // Initialize SDMMC
  sdmmc_init(SD_MMC_CLK, SD_MMC_CMD, SD_MMC_D0);
  
  // Print SD info
  Serial.printf("Total: %lluMB\n", SD_MMC.totalBytes() / (1024 * 1024));
  Serial.printf("Used: %lluMB\n", SD_MMC.usedBytes() / (1024 * 1024));
}
```

### File Operations

**List directory contents:**
```cpp
std::list<File_Entry> files = list_dir("/", 0);
for (auto& file : files) {
  Serial.printf("%s: %s, %d bytes\n", 
    file.type == File_Entry::File ? "FILE" : "DIR",
    file.name.c_str(), file.size);
}
```

**Create and write to file:**
```cpp
const char* text = "Hello, ESP32-S3!";
write_file("/test.txt", (const uint8_t*)text, strlen(text));
```

**Append to file:**
```cpp
const char* moreText = "\nAdditional line";
append_file("/test.txt", (const uint8_t*)moreText, strlen(moreText));
```

**Read from file:**
```cpp
uint8_t buffer[256];
size_t bytesRead = read_file("/test.txt", buffer, sizeof(buffer));
buffer[bytesRead] = '\0';  // Null terminate
Serial.printf("Content: %s\n", (char*)buffer);
```

**Create/remove directories:**
```cpp
create_dir("/mydata");
remove_dir("/mydata");  // Must be empty
```

**Rename/delete files:**
```cpp
rename_file("/old.txt", "/new.txt");
delete_file("/unwanted.txt");
```

### SD Card Library API

```cpp
// Initialize
void sdmmc_init(clk_pin, cmd_pin, d0_pin);

// Directory operations
std::list<File_Entry> list_dir(path, levels);
void create_dir(path);
void remove_dir(path);

// File operations
void write_file(path, data, length);
void append_file(path, data, length);
size_t read_file(path, buffer, buffer_size);
void rename_file(old_path, new_path);
void delete_file(path);

// SD info (via SD_MMC object)
uint64_t SD_MMC.totalBytes();
uint64_t SD_MMC.usedBytes();
```

## Serial Communication

The ESP32-S3 uses USB CDC for Serial communication.

### Serial Setup

```cpp
void setup() {
  // Initialize at 115200 baud (standard for ESP32)
  Serial.begin(115200);
  
  // Wait for serial connection (optional, mainly for native USB)
  while (!Serial) {
    ; // Wait for serial port to connect
  }
  
  Serial.println("Serial ready!");
}
```

### Serial Output

```cpp
// Basic print
Serial.print("Hello");
Serial.println(" World!");

// Formatted output (printf-style)
Serial.printf("Value: %d, Float: %.2f\n", 42, 3.14159);

// Write raw bytes
uint8_t data[] = {0x01, 0x02, 0x03};
Serial.write(data, sizeof(data));
```

### Serial Input

```cpp
void loop() {
  if (Serial.available()) {
    String input = Serial.readString();
    input.trim();
    Serial.printf("Received: %s\n", input.c_str());
    
    // Or read character by character
    // char c = Serial.read();
  }
}
```

## Troubleshooting

### Board Not Detected

**Problem**: Port not showing in Arduino IDE

**Solutions:**
1. Install CH343 USB-to-UART drivers:
   - Windows/macOS: Check kit's `CH343/` folder for drivers
   - Linux: See `CH343/Linux/ch343ser_linux/`
2. Try different USB cable (must be data cable, not charge-only)
3. Press and hold BOOT button, then press RESET, release BOOT
4. Check Device Manager (Windows) or `lsusb` (Linux) for device

### Upload Fails

**Problem**: "Failed to connect to ESP32"

**Solutions:**
1. Hold BOOT button during entire upload
2. Lower upload speed: Tools → Upload Speed → 115200
3. Check correct board selected (ESP32S3 Dev Module)
4. Try different USB port

### Serial Monitor Shows Garbage

**Problem**: Wrong baud rate

**Solution**: Set Serial Monitor to 115200 baud (must match `Serial.begin(115200)`)

### Library Not Found

**Problem**: Compilation error about missing library

**Solutions:**
1. Install via Library Manager (Sketch → Include Library → Manage Libraries)
2. Or install from ZIP: Sketch → Include Library → Add .ZIP Library
3. Check library is in correct location: Documents/Arduino/libraries/

### SD Card Not Working

**Problem**: Card mount fails

**Solutions:**
1. Ensure SD card is formatted FAT32 (not exFAT or NTFS)
2. Try different SD card (some incompatible cards exist)
3. Check card is properly inserted
4. Verify pins are correct (38, 39, 40)

### LED Not Lighting

**Problem**: RGBW LED stays off

**Solutions:**
1. Check `strip.show()` is called after setting color
2. Verify brightness > 0 (`strip.setBrightness()`)
3. Check GPIO 48 is correct
4. Ensure library installed: Freenove_WS2812_Lib_for_ESP32

## Next Steps

Once comfortable with fundamentals, proceed to:
- **Audio Projects**: Learn I2S audio, MP3 playback, recording
- **Camera & Display**: Camera capture, TFT display, video streaming
- **LVGL GUI**: Build interactive graphical interfaces
- **AI Integration**: Connect to OpenAI or Xiaozhi voice assistants

## Reference Tables

### ESP32-S3 GPIO Capabilities

| GPIO | Input | Output | ADC | Notes |
|------|-------|--------|-----|-------|
| 0-21 | Yes | Yes | 1-20 | General purpose (ADC1 on 1-10, ADC2 on 11-20) |
| 22-25 | - | - | - | Do not exist on ESP32-S3 |
| 26-37 | - | - | - | Flash and octal PSRAM, do not use |
| 38-48 | Yes | Yes | No | General purpose |
| 19-20 | Yes | Yes | ADC2 | Button ladder / battery |
| 38-40 | Yes | Yes | No | SDMMC (fixed) |
| 41-42 | Yes | Yes | No | I2S (commonly used) |
| 1, 3, 46 | Yes | Yes | No | I2S audio pins |

### Voltage Divider Calculation

Battery voltage formula used in kit:
```
V_batt = (ADC_reading * 2.5) - 3300
```

Where:
- 2.5 = voltage divider ratio
- 3300 = offset calibration (mV)

### Memory Map

| Region | Size | Usage |
|--------|------|-------|
| SRAM | 512KB | General purpose RAM |
| PSRAM | 8MB | Camera buffer, large allocations |
| Flash | 16MB | Program storage, filesystem |

## Example Projects

### Project 1: LED Status Indicator

Use LED to show system status:
- Green = System OK
- Red = Error
- Blue = Processing
- Flashing = Warning

### Project 2: Battery Logger

Log battery voltage to SD card every minute:
```cpp
// Log format: timestamp,voltage,percentage
// 2025-04-19 14:30:00,3.85V,75%
```

### Project 3: Button-Activated Actions

Cycle through LED colors with each button press:
```cpp
// Press 1: Red
// Press 2: Green
// Press 3: Blue
// Press 4: White
// Press 5: Off (repeat)
```

## Additional Resources

- **Main Tutorial**: `Main_Tutorial_EN.pdf` (comprehensive guide)
- **ESP32-S3 Datasheet**: `Datasheet/ESP32_S3/`
- **Library Documentation**: Each library has examples in Arduino IDE
- **Freenove Support**: support@freenove.com
