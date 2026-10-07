---
name: freenove-camera-display
description: Work with camera and TFT display on the Freenove Media Kit. Includes camera initialization (OV2640/OV3660), photo capture, video streaming web server, TFT graphics, and real-time camera preview on display. Use this skill for photography projects, video streaming, display graphics, and camera-based applications.
---

# Freenove Camera & Display

Master the camera and display capabilities of the Freenove Media Kit. Capture photos, stream video, and create graphical interfaces on the TFT LCD.

## What You'll Learn

- **Camera Module**: Configure OV2640/OV3660 sensors
- **Photo Capture**: Save images to SD card
- **Video Streaming**: Create web server for live video
- **TFT Display**: Graphics, text, and images
- **Camera Preview**: Real-time display on TFT

## Hardware Overview

### Camera Module (OV2640 / OV3660)
- **Resolution**: Up to 2MP (OV2640) or 3MP (OV3660)
- **Interface**: 8-bit DVP parallel
- **Focus**: Fixed focus
- **Field of View**: 68° (standard) or 120° (wide)
- **Frame Rates**: Up to 30fps at VGA resolution

### TFT LCD Display
Two display options available:

**1.14 inch (135x240 pixels)**
- Driver: ST7789
- Interface: SPI
- Colors: 16-bit (RGB565)
- Touch: None

**3.5 inch (320x480 pixels)**
- Driver: ST7796
- Interface: SPI
- Colors: 16-bit (RGB565)
- Touch: Capacitive touch (optional)

## Pin Assignments

Source of truth: Freenove's official repo for this kit,
[Freenove_Media_Kit_for_ESP32-S3](https://github.com/Freenove/Freenove_Media_Kit_for_ESP32-S3).
Camera pins are the `CAMERA_MODEL_ESP32S3_EYE` block of `Sketches/Sketch_09_1_Camera_TFT_Show/camera_pins.h`;
display pins come from `Libraries/TFT_eSPI_Setups.zip`. Verified on a FNK0102A (1.14", OV2640).

### Camera Pins (Fixed)
| Signal | GPIO | Description |
|--------|------|-------------|
| D0 (Y2) | 11 | Data bit 0 |
| D1 (Y3) | 9 | Data bit 1 |
| D2 (Y4) | 8 | Data bit 2 |
| D3 (Y5) | 10 | Data bit 3 |
| D4 (Y6) | 12 | Data bit 4 |
| D5 (Y7) | 18 | Data bit 5 |
| D6 (Y8) | 17 | Data bit 6 |
| D7 (Y9) | 16 | Data bit 7 |
| XCLK | 15 | Pixel clock output |
| PCLK | 13 | Pixel clock input |
| VSYNC | 6 | Vertical sync |
| HREF | 7 | Horizontal sync |
| SDA | 4 | SCCB data |
| SCL | 5 | SCCB clock |
| PWDN | -1 | Power down |
| RESET | -1 | Reset |

### Display Pins (TFT_eSPI)
| Signal | 1.14" (FNK0102A) | 3.5" (FNK0102B) | Description |
|--------|------------------|-----------------|-------------|
| SCLK | 47 | 47 | SPI clock |
| MOSI | 21 | 21 | SPI data out |
| MISO | -1 | -1 | Not used |
| CS | -1 | -1 | Not wired |
| DC | 45 | 45 | Data/command |
| RST | -1 | 20 | Reset |
| BL | 2 | 2 | Backlight |

On the 1.14" board, Freenove's sketches also pulse GPIO 20 low then high before `tft.init()` (`tftRst()`).

## Quick Start Decision Tree

| Goal | Start Here |
|------|------------|
| Test camera works | [Camera Initialization](#camera-initialization) |
| Take photos | [Photo Capture](#photo-capture) |
| Stream video | [Video Streaming Server](#video-streaming) |
| Draw graphics | [TFT Graphics](#tft-graphics-basics) |
| Camera preview on screen | [Camera to Display](#camera-preview-on-tft) |

## Prerequisites

- Completed [Fundamentals](../freenove-media-kit-fundamentals/SKILL.md)
- Install libraries:
  - **TFT_eSPI** by Bodmer
  - **esp32-camera** (included with ESP32 board package)

## Camera Initialization

### Basic Camera Setup

```cpp
#include "esp_camera.h"

// Pin definitions (camera_pins.h, CAMERA_MODEL_ESP32S3_EYE)
#define PWDN_GPIO_NUM     -1
#define RESET_GPIO_NUM    -1
#define XCLK_GPIO_NUM     15
#define SIOD_GPIO_NUM     4
#define SIOC_GPIO_NUM     5
#define Y9_GPIO_NUM       16
#define Y8_GPIO_NUM       17
#define Y7_GPIO_NUM       18
#define Y6_GPIO_NUM       12
#define Y5_GPIO_NUM       10
#define Y4_GPIO_NUM       8
#define Y3_GPIO_NUM       9
#define Y2_GPIO_NUM       11
#define VSYNC_GPIO_NUM    6
#define HREF_GPIO_NUM     7
#define PCLK_GPIO_NUM     13

void setup() {
  Serial.begin(115200);
  
  // Camera configuration
  camera_config_t config;
  config.ledc_channel = LEDC_CHANNEL_0;
  config.ledc_timer = LEDC_TIMER_0;
  config.pin_d0 = Y2_GPIO_NUM;
  config.pin_d1 = Y3_GPIO_NUM;
  config.pin_d2 = Y4_GPIO_NUM;
  config.pin_d3 = Y5_GPIO_NUM;
  config.pin_d4 = Y6_GPIO_NUM;
  config.pin_d5 = Y7_GPIO_NUM;
  config.pin_d6 = Y8_GPIO_NUM;
  config.pin_d7 = Y9_GPIO_NUM;
  config.pin_xclk = XCLK_GPIO_NUM;
  config.pin_pclk = PCLK_GPIO_NUM;
  config.pin_vsync = VSYNC_GPIO_NUM;
  config.pin_href = HREF_GPIO_NUM;
  config.pin_sccb_sda = SIOD_GPIO_NUM;
  config.pin_sccb_scl = SIOC_GPIO_NUM;
  config.pin_pwdn = PWDN_GPIO_NUM;
  config.pin_reset = RESET_GPIO_NUM;
  config.xclk_freq_hz = 10000000;  // 10MHz
  config.frame_size = FRAMESIZE_VGA;  // 640x480
  config.pixel_format = PIXFORMAT_JPEG;
  config.grab_mode = CAMERA_GRAB_WHEN_EMPTY;
  config.fb_location = CAMERA_FB_IN_PSRAM;
  config.jpeg_quality = 12;
  config.fb_count = 1;
  
  // Initialize camera
  esp_err_t err = esp_camera_init(&config);
  if (err != ESP_OK) {
    Serial.printf("Camera init failed: 0x%x\n", err);
    return;
  }
  
  Serial.println("Camera initialized!");
}
```

### Camera Sensor PID Detection

Different sensors need different flip settings:

```cpp
void configureCameraOrientation() {
  sensor_t* s = esp_camera_sensor_get();
  uint8_t pid = s->id.PID;
  
  Serial.printf("Camera PID: 0x%x\n", pid);
  
  // OV3660 (0x45)
  if (pid == 0x45) {
    s->set_hmirror(s, 1);
    s->set_vflip(s, 1);
  }
  // OV2640 (0x26)
  else if (pid == 0x26) {
    s->set_hmirror(s, 0);
    s->set_vflip(s, 0);
  }
  // OV5640 (0x9B)
  else if (pid == 0x9B) {
    s->set_hmirror(s, 0);
    s->set_vflip(s, 0);
  }
  // Default
  else {
    s->set_hmirror(s, 0);
    s->set_vflip(s, 1);
  }
}
```

### Frame Size Options

```cpp
// Available frame sizes (higher = more memory, slower)
FRAMESIZE_96X96      // 96x96
FRAMESIZE_QQVGA      // 160x120
FRAMESIZE_QCIF       // 176x144
FRAMESIZE_HQVGA      // 240x176
FRAMESIZE_240X240    // 240x240
FRAMESIZE_QVGA       // 320x240
FRAMESIZE_CIF        // 400x296
FRAMESIZE_HVGA       // 480x320
FRAMESIZE_VGA        // 640x480
FRAMESIZE_SVGA       // 800x600
FRAMESIZE_XGA        // 1024x768
FRAMESIZE_HD         // 1280x720
FRAMESIZE_SXGA       // 1280x1024
FRAMESIZE_UXGA       // 1600x1200
FRAMESIZE_QXGA       // 2048x1536
FRAMESIZE_96X96
```

### Pixel Formats

```cpp
PIXFORMAT_RGB565    // 16-bit color (for TFT display)
PIXFORMAT_YUV422    // YUV format
PIXFORMAT_YUV420    // YUV format
PIXFORMAT_GRAYSCALE // 8-bit grayscale
PIXFORMAT_JPEG      // Compressed JPEG
PIXFORMAT_RGB888    // 24-bit color
PIXFORMAT_RAW       // RAW sensor data
PIXFORMAT_RGB444    // 12-bit color
PIXFORMAT_RGB555    // 15-bit color
```

## Photo Capture

### Taking Photos

```cpp
#include "esp_camera.h"
#include "driver_sdmmc.h"

#define SD_MMC_CMD 38
#define SD_MMC_CLK 39
#define SD_MMC_D0 40

void capturePhoto() {
  // Capture frame
  camera_fb_t *fb = esp_camera_fb_get();
  if (!fb) {
    Serial.println("Capture failed!");
    return;
  }
  
  // Create filename with timestamp
  String filename = "/photos/photo_" + String(millis()) + ".jpg";
  
  // Save to SD card
  write_file(filename.c_str(), fb->buf, fb->len);
  
  Serial.printf("Saved: %s (%d bytes)\n", filename.c_str(), fb->len);
  
  // Return frame buffer
  esp_camera_fb_return(fb);
}
```

### Photo with Button Trigger

```cpp
#define BUTTON_PIN 19

void loop() {
  if (digitalRead(BUTTON_PIN) == LOW) {
    capturePhoto();
    delay(500);  // Debounce
  }
}
```

### Timelapse Photography

```cpp
void captureTimelapse(int intervalSeconds, int count) {
  for (int i = 0; i < count; i++) {
    capturePhoto();
    Serial.printf("Photo %d/%d captured\n", i + 1, count);
    delay(intervalSeconds * 1000);
  }
}
```

## Video Streaming

### Web Server for Live Video

```cpp
#include "esp_camera.h"
#include <WiFi.h>
#include "driver_sdmmc.h"

const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

WiFiServer server(80);

void setup() {
  Serial.begin(115200);
  
  // Initialize camera
  camera_init();
  
  // Initialize SD card
  sdmmc_init(39, 38, 40);
  
  // Connect WiFi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  
  Serial.printf("\nWiFi connected! IP: %s\n", WiFi.localIP().toString().c_str());
  server.begin();
}

void loop() {
  WiFiClient client = server.available();
  if (client) {
    String request = client.readStringUntil('\r');
    Serial.println(request);
    
    if (request.indexOf("GET /stream") != -1) {
      streamVideo(client);
    } else {
      sendHomePage(client);
    }
  }
}

void streamVideo(WiFiClient& client) {
  // Send HTTP header for MJPEG stream
  client.println("HTTP/1.1 200 OK");
  client.println("Content-Type: multipart/x-mixed-replace; boundary=frame");
  client.println();
  
  while (client.connected()) {
    camera_fb_t *fb = esp_camera_fb_get();
    if (!fb) continue;
    
    // Send frame
    client.println("--frame");
    client.println("Content-Type: image/jpeg");
    client.printf("Content-Length: %d\n\n", fb->len);
    client.write(fb->buf, fb->len);
    client.println();
    
    esp_camera_fb_return(fb);
    
    // Limit frame rate
    delay(33);  // ~30fps
  }
}

void sendHomePage(WiFiClient& client) {
  String page = "HTTP/1.1 200 OK\r\nContent-Type: text/html\r\n\r\n";
  page += "<html><body>";
  page += "<h1>ESP32-S3 Camera</h1>";
  page += "<img src='/stream' width='640' height='480'>";
  page += "</body></html>";
  client.print(page);
}
```

### Access the Stream

1. Connect ESP32-S3 to WiFi
2. Note the IP address from Serial Monitor
3. Open browser: `http://<ESP32_IP>/stream`
4. Or view home page: `http://<ESP32_IP>/`

## TFT Graphics Basics

### Display Setup

**Important**: Configure TFT_eSPI before use!

Use Freenove's setup files from `Libraries/TFT_eSPI_Setups.zip` (`FNK0102A_1.14_135x240_ST7789.h`
or `FNK0102B_3.5_320x480_ST7796.h`) with TFT_eSPI 2.5.43. Either select one in `User_Setup_Select.h`,
or leave the library untouched and inject it at build time:
`-DUSER_SETUP_LOADED=1 -include /path/to/FNK0102A_1.14_135x240_ST7789.h`
(with arduino-cli: `--build-property "compiler.cpp.extra_flags=..."` and the same for `compiler.c.extra_flags`).

Key lines of the 1.14" setup:
```cpp
#define ST7789_DRIVER
#define TFT_RGB_ORDER TFT_BGR
#define TFT_WIDTH  135
#define TFT_HEIGHT 240
#define TFT_INVERSION_ON
#define TFT_BL   2
#define TFT_BACKLIGHT_ON HIGH
#define TFT_MOSI 21
#define TFT_SCLK 47
#define TFT_CS   -1
#define TFT_DC   45
#define TFT_RST  -1
#define USE_HSPI_PORT
#define LOAD_GLCD
#define LOAD_FONT2
#define LOAD_FONT4
#define LOAD_FONT6
#define LOAD_FONT7
#define LOAD_FONT8
#define LOAD_GFXFF
#define SMOOTH_FONT
#define SPI_FREQUENCY  80000000
```

### Basic Graphics

```cpp
#include <TFT_eSPI.h>

TFT_eSPI tft = TFT_eSPI();

void setup() {
  // LCD reset pulse on GPIO 20, as in Freenove's tftRst()
  pinMode(20, OUTPUT);
  digitalWrite(20, LOW);
  delay(50);
  digitalWrite(20, HIGH);
  delay(50);
  
  // Initialize display
  tft.init();
  tft.setRotation(1);  // 0-3
  tft.fillScreen(TFT_BLACK);
}

void loop() {
  // Clear screen
  tft.fillScreen(TFT_BLACK);
  
  // Draw pixel
  tft.drawPixel(50, 50, TFT_RED);
  
  // Draw line
  tft.drawLine(0, 0, 100, 100, TFT_GREEN);
  
  // Draw rectangle
  tft.drawRect(10, 10, 50, 30, TFT_BLUE);
  tft.fillRect(70, 10, 50, 30, TFT_YELLOW);
  
  // Draw circle
  tft.drawCircle(60, 80, 20, TFT_WHITE);
  tft.fillCircle(60, 80, 15, TFT_PURPLE);
  
  // Draw triangle
  tft.drawTriangle(10, 100, 50, 100, 30, 60, TFT_CYAN);
  
  // Draw rounded rectangle
  tft.drawRoundRect(80, 100, 40, 30, 5, TFT_ORANGE);
  
  delay(2000);
}
```

### Colors (RGB565)

```cpp
TFT_BLACK       // 0x0000
TFT_NAVY        // 0x000F
TFT_DARKGREEN   // 0x03E0
TFT_DARKCYAN    // 0x03EF
TFT_MAROON      // 0x7800
TFT_PURPLE      // 0x780F
TFT_OLIVE       // 0x7BE0
TFT_LIGHTGREY   // 0xC618
TFT_DARKGREY    // 0x7BEF
TFT_BLUE        // 0x001F
TFT_GREEN       // 0x07E0
TFT_CYAN        // 0x07FF
TFT_RED         // 0xF800
TFT_MAGENTA     // 0xF81F
TFT_YELLOW      // 0xFFE0
TFT_WHITE       // 0xFFFF
TFT_ORANGE      // 0xFDA0
TFT_GREENYELLOW // 0xB7E0
TFT_PINK        // 0xFC9F

// Custom colors
uint16_t myColor = tft.color565(red, green, blue);  // 0-255 each
```

### Text Display

```cpp
// Set text color and background
void setTextColor(uint16_t fgcolor, uint16_t bgcolor);

// Draw string
void drawString(const char *string, int x, int y, int font);
void drawCentreString(const char *string, int x, int y, int font);
void drawRightString(const char *string, int x, int y, int font);

// Set text datum (alignment)
void setTextDatum(uint8_t datum);
// TL_DATUM, TC_DATUM, TR_DATUM (Top Left/Center/Right)
// ML_DATUM, MC_DATUM, MR_DATUM (Middle)
// BL_DATUM, BC_DATUM, BR_DATUM (Bottom)

// Set text size
void setTextSize(uint8_t size);  // 1, 2, 3, etc.

// Set text font
void setTextFont(uint8_t font);  // 1-8
```

### Images

```cpp
// Display RGB565 image from buffer
tft.pushImage(x, y, width, height, (uint16_t*)buffer);

// Display from PROGMEM
tft.pushImage(x, y, width, height, image_data);

// With transparent color
tft.pushImage(x, y, width, height, buffer, transparent_color);
```

## Camera Preview on TFT

### Real-Time Preview

```cpp
#include <TFT_eSPI.h>
#include "esp_camera.h"

TFT_eSPI tft = TFT_eSPI();

void setup() {
  Serial.begin(115200);
  
  // Init display (LCD reset pulse on GPIO 20, then init)
  pinMode(20, OUTPUT);
  digitalWrite(20, LOW);
  delay(50);
  digitalWrite(20, HIGH);
  delay(50);
  tft.init();
  tft.setRotation(1);
  
  // Init camera with RGB565 format
  camera_config_t config;
  // ... pin configuration ...
  config.frame_size = FRAMESIZE_240X240;
  config.pixel_format = PIXFORMAT_RGB565;  // For direct display
  config.fb_location = CAMERA_FB_IN_PSRAM;
  
  esp_camera_init(&config);
  
  // Configure camera orientation
  sensor_t* s = esp_camera_sensor_get();
  s->set_vflip(s, 1);
  s->set_hmirror(s, 0);
}

void loop() {
  // Capture frame
  camera_fb_t *fb = esp_camera_fb_get();
  if (fb) {
    // Display on TFT
    tft.startWrite();
    tft.pushImage(0, 0, fb->width, fb->height, (uint16_t*)fb->buf);
    tft.endWrite();
    
    esp_camera_fb_return(fb);
  }
  
  delay(33);  // ~30fps
}
```

### Cropping for Different Screen Sizes

```cpp
void displayCropped(camera_fb_t *fb, int screenW, int screenH) {
  int camW = fb->width;
  int camH = fb->height;
  
  if (camW > screenW || camH > screenH) {
    // Calculate crop area
    int cropW = screenW;
    int cropH = screenH;
    int startX = (camW - cropW) / 2;
    int startY = (camH - cropH) / 2;
    
    // Allocate cropped buffer
    uint16_t *cropped = (uint16_t*)malloc(cropW * cropH * 2);
    
    // Crop image
    for (int y = 0; y < cropH; y++) {
      for (int x = 0; x < cropW; x++) {
        cropped[y * cropW + x] = ((uint16_t*)fb->buf)[(startY + y) * camW + (startX + x)];
      }
    }
    
    // Display cropped image
    tft.pushImage(0, 0, cropW, cropH, cropped);
    
    free(cropped);
  } else {
    // Display directly
    tft.pushImage(0, 0, camW, camH, (uint16_t*)fb->buf);
  }
}
```

## Display Backlight Control

```cpp
#define TFT_BL 2

void setBacklight(bool on) {
  pinMode(TFT_BL, OUTPUT);
  digitalWrite(TFT_BL, on ? HIGH : LOW);
}

void setBacklightPWM(uint8_t brightness) {
  // brightness: 0-255
  pinMode(TFT_BL, OUTPUT);
  analogWrite(TFT_BL, brightness);
}
```

## Performance Optimization

### Frame Buffer Memory

```cpp
// Use PSRAM for large frame buffers
config.fb_location = CAMERA_FB_IN_PSRAM;
config.fb_count = 2;  // Double buffering for smoother video

// Or use DRAM if PSRAM not available
config.fb_location = CAMERA_FB_IN_DRAM;
config.frame_size = FRAMESIZE_VGA;  // Smaller for DRAM
```

### Display Speed

```cpp
// Use startWrite/endWrite for batch operations
tft.startWrite();
// ... multiple draw operations ...
tft.endWrite();

// Disable cursor during updates
tft.setTextDatum(TL_DATUM);
```

### Camera Settings

```cpp
sensor_t* s = esp_camera_sensor_get();

// Adjust for better performance
s->set_brightness(s, 0);      // -2 to 2
s->set_contrast(s, 0);        // -2 to 2
s->set_saturation(s, 0);      // -2 to 2
s->set_quality(s, 10);        // 0-63 (lower = better quality, larger file)
s->set_gainceiling(s, GAINCEILING_2X);
```

## Troubleshooting

### Camera Init Failed

**Problem**: Camera won't initialize

**Solutions:**
1. Check all pins are correct (use provided camera_pins.h)
2. Verify PSRAM is enabled (Tools → PSRAM → OPI PSRAM)
3. Try lower XCLK frequency (5000000)
4. Check camera module is properly connected
5. Try smaller frame size first

### Display Shows Nothing

**Problem**: TFT stays black

**Solutions:**
1. Check backlight is on (GPIO 2 HIGH) and GPIO 20 was pulsed before `tft.init()`
2. Verify the Freenove setup file for your screen is the one being compiled
3. Check SPI frequency not too high
4. Try different rotation
5. Verify library recompiled after User_Setup.h changes

### Low Frame Rate

**Problem**: Video preview is choppy

**Solutions:**
1. Reduce camera resolution
2. Use RGB565 format instead of JPEG
3. Enable PSRAM and double buffering
4. Lower SPI frequency for display
5. Optimize display code (use startWrite/endWrite)

### Image Colors Wrong

**Problem**: Colors appear incorrect

**Solutions:**
1. Check pixel format matches display
2. RGB565 for TFT display
3. JPEG for web streaming
4. Adjust saturation and white balance

## Next Steps

- **LVGL GUI**: Create interactive touch interfaces
- **AI Integration**: Add computer vision or voice control
- **Complete Projects**: Build surveillance systems, photo booths, or smart displays

## Example Projects

### Project 1: Digital Photo Frame

Display photos from SD card:
```cpp
// Load image from SD
// Display with transition effects
// Auto-advance every 5 seconds
```

### Project 2: Security Camera

Motion detection with recording:
```cpp
// Compare frames for motion
// Save video to SD card
// Stream to web interface
```

### Project 3: Video Doorbell

Camera + display + audio:
```cpp
// Show camera feed on TFT
// Stream to phone
// Two-way audio communication
```

## Reference Tables

### Camera Frame Buffer

| Format | Bytes/Pixel | VGA Frame | Memory |
|--------|-------------|-----------|--------|
| RGB565 | 2 | 640x480 | 614KB |
| RGB888 | 3 | 640x480 | 921KB |
| JPEG | Variable | 640x480 | ~30KB |
| Grayscale | 1 | 640x480 | 307KB |

### Display Specifications

| Display | Resolution | Colors | Driver | SPI Speed |
|---------|------------|--------|--------|-----------|
| 1.14 inch | 135x240 | 16-bit | ST7789 | 80MHz |
| 3.5 inch | 320x480 | 16-bit | ST7796 | 80MHz |

### Camera Sensors

| Sensor | PID | Max Resolution | Notes |
|--------|-----|----------------|-------|
| OV2640 | 0x26 | 1600x1200 | 2MP, common |
| OV3660 | 0x45 | 2048x1536 | 3MP, wide angle |
| OV5640 | 0x9B | 2592x1944 | 5MP |
