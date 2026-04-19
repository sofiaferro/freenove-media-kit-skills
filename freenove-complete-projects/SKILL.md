---
name: freenove-complete-projects
description: Build complete, production-ready projects with the Freenove Media Kit by integrating all components - camera, audio, display, AI, and hardware control. Learn architecture patterns, state machines, power management, and deployment strategies. Use this skill for building final products, complex integrations, and real-world applications combining multiple Media Kit features.
---

# Freenove Complete Projects

Transform your skills into complete, production-ready products. Learn to architect complex applications, optimize performance, and deploy robust solutions with the Freenove Media Kit.

## What You'll Learn

- **System Architecture**: Organize complex multi-feature projects
- **State Machines**: Manage application states and transitions
- **Task Management**: FreeRTOS for concurrent operations
- **Power Optimization**: Battery life and efficiency
- **Error Handling**: Robust error recovery and logging
- **Deployment**: From prototype to production

## Project Architecture

### Component Integration

A complete project typically integrates multiple subsystems:

```
┌─────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                     │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────┐ │
│  │    GUI      │  │    Audio     │  │    AI/Logic     │ │
│  │   (LVGL)    │  │  Input/Output│  │  Voice/Camera   │ │
│  └──────┬──────┘  └──────┬───────┘  └────────┬────────┘ │
│         │                │                      │          │
│  ┌──────┴──────┐  ┌──────┴───────┐  ┌──────────┴────────┐ │
│  │   Display   │  │  I2S Audio   │  │  WebSocket/HTTP   │ │
│  │   Driver    │  │   Driver     │  │   Networking    │ │
│  └─────────────┘  └──────────────┘  └───────────────────┘ │
│                                                          │
├─────────────────────────────────────────────────────────┤
│                    HARDWARE LAYER                        │
│  ┌──────────┐  ┌──────────┐  ┌────────┐  ┌──────────┐  │
│  │   TFT    │  │  Audio   │  │Camera  │  │  SD/IO   │  │
│  │  Display │  │ I/O I2S  │  │ Module │  │  Periphs │  │
│  └──────────┘  └──────────┘  └────────┘  └──────────┘  │
└─────────────────────────────────────────────────────────┘
```

### State Machine Pattern

Use state machines for clear application flow:

```cpp
// Define states
enum AppState {
  STATE_IDLE,
  STATE_CAMERA_PREVIEW,
  STATE_RECORDING,
  STATE_PLAYING_AUDIO,
  STATE_AI_LISTENING,
  STATE_AI_RESPONDING,
  STATE_ERROR
};

AppState currentState = STATE_IDLE;
AppState previousState = STATE_IDLE;

// State handler function type
typedef void (*StateHandler)();

// State handlers
void handleIdle() {
  // Update display
  updateStatusDisplay("Ready");
  
  // Check for user input
  if (digitalRead(BUTTON_PIN) == LOW) {
    transitionTo(STATE_CAMERA_PREVIEW);
  }
  
  // Check voice wake word
  if (wakeWordDetected()) {
    transitionTo(STATE_AI_LISTENING);
  }
}

void handleCameraPreview() {
  // Capture and display frame
  camera_fb_t *fb = esp_camera_fb_get();
  if (fb) {
    displayFrame(fb);
    esp_camera_fb_return(fb);
  }
  
  // Check for photo trigger
  if (digitalRead(BUTTON_PIN) == LOW) {
    capturePhoto();
  }
  
  // Check for back button
  if (digitalRead(BACK_BUTTON) == LOW) {
    transitionTo(STATE_IDLE);
  }
}

void handleAIListening() {
  updateStatusDisplay("Listening...");
  
  // Capture audio and send to AI
  sendAudioToAI();
  
  // Check for response
  if (aiResponseReceived()) {
    transitionTo(STATE_AI_RESPONDING);
  }
}

void transitionTo(AppState newState) {
  // Exit current state
  onStateExit(currentState);
  
  // Update states
  previousState = currentState;
  currentState = newState;
  
  // Enter new state
  onStateEnter(newState);
  
  Serial.printf("State: %d → %d\n", previousState, currentState);
}

void onStateEnter(AppState state) {
  switch(state) {
    case STATE_CAMERA_PREVIEW:
      initCamera();
      break;
    case STATE_AI_LISTENING:
      initAI();
      break;
    case STATE_ERROR:
      showErrorScreen();
      break;
  }
}

void onStateExit(AppState state) {
  switch(state) {
    case STATE_CAMERA_PREVIEW:
      deinitCamera();
      break;
    case STATE_AI_LISTENING:
      stopAudioCapture();
      break;
  }
}

// Main loop
void loop() {
  switch(currentState) {
    case STATE_IDLE:           handleIdle(); break;
    case STATE_CAMERA_PREVIEW: handleCameraPreview(); break;
    case STATE_RECORDING:      handleRecording(); break;
    case STATE_AI_LISTENING:   handleAIListening(); break;
    case STATE_AI_RESPONDING:  handleAIResponding(); break;
    case STATE_ERROR:          handleError(); break;
  }
  
  // Always update display
  lv_timer_handler();
  delay(5);
}
```

### Modular Code Structure

Organize code into modules:

```
project/
├── project.ino           # Main sketch
├── config.h            # Configuration constants
├── hardware/
│   ├── display_manager.cpp
│   ├── display_manager.h
│   ├── camera_manager.cpp
│   ├── camera_manager.h
│   ├── audio_manager.cpp
│   └── audio_manager.h
├── app/
│   ├── state_machine.cpp
│   ├── state_machine.h
│   ├── gui_screens.cpp
│   └── gui_screens.h
├── services/
│   ├── ai_service.cpp
│   ├── ai_service.h
│   ├── storage_service.cpp
│   └── storage_service.h
└── utils/
    ├── logger.cpp
    └── helpers.h
```

## FreeRTOS Task Management

### Multi-Tasking Architecture

Run concurrent tasks using FreeRTOS:

```cpp
// Task handles
TaskHandle_t audioTaskHandle = NULL;
TaskHandle_t networkTaskHandle = NULL;
TaskHandle_t guiTaskHandle = NULL;

void setup() {
  // ... initialize hardware ...
  
  // Create tasks
  xTaskCreatePinnedToCore(
    audioTask,      // Function
    "AudioTask",    // Name
    4096,           // Stack size
    NULL,           // Parameters
    2,              // Priority (higher = more important)
    &audioTaskHandle,
    1               // Core (0 or 1)
  );
  
  xTaskCreatePinnedToCore(
    networkTask,
    "NetworkTask",
    8192,           // Larger stack for networking
    NULL,
    1,
    &networkTaskHandle,
    0
  );
  
  xTaskCreatePinnedToCore(
    guiTask,
    "GUITask",
    4096,
    NULL,
    3,              // High priority for UI
    &guiTaskHandle,
    1
  );
}

// Audio task - handles I2S audio continuously
void audioTask(void* parameter) {
  while (true) {
    // Read from microphone
    int16_t micBuffer[320];
    size_t bytesRead = i2s_input.readBytes(
      (uint8_t*)micBuffer, sizeof(micBuffer));
    
    if (bytesRead > 0) {
      // Process audio (e.g., send to AI)
      processAudio(micBuffer, bytesRead / 2);
    }
    
    // Play audio if available
    if (audioOutputAvailable()) {
      int16_t speakerBuffer[320];
      getAudioToPlay(speakerBuffer, 320);
      i2s_output.write(speakerBuffer, 320);
    }
    
    vTaskDelay(1);  // Yield to other tasks
  }
}

// Network task - handles WebSocket communication
void networkTask(void* parameter) {
  while (true) {
    if (WiFi.status() == WL_CONNECTED) {
      webSocket.loop();
    } else {
      reconnectWiFi();
    }
    
    vTaskDelay(10);
  }
}

// GUI task - handles LVGL
void guiTask(void* parameter) {
  while (true) {
    lv_timer_handler();
    vTaskDelay(5);
  }
}
```

### Inter-Task Communication

Use queues for safe data passing:

```cpp
// Create queues
QueueHandle_t audioQueue;
QueueHandle_t commandQueue;

void setup() {
  audioQueue = xQueueCreate(10, sizeof(AudioPacket));
  commandQueue = xQueueCreate(5, sizeof(Command));
}

// Producer (audio task)
void audioTask(void* parameter) {
  while (true) {
    AudioPacket packet;
    // ... fill packet with audio data ...
    
    // Send to queue (non-blocking)
    xQueueSend(audioQueue, &packet, 0);
    
    vTaskDelay(1);
  }
}

// Consumer (network task)
void networkTask(void* parameter) {
  AudioPacket packet;
  
  while (true) {
    // Receive from queue (wait up to 100ms)
    if (xQueueReceive(audioQueue, &packet, pdMS_TO_TICKS(100))) {
      // Send to AI service
      sendAudioToAI(packet.data, packet.size);
    }
    
    vTaskDelay(1);
  }
}

// Command from GUI to audio
void onButtonClick() {
  Command cmd = {CMD_PLAY_AUDIO, "/music/song.mp3"};
  xQueueSend(commandQueue, &cmd, portMAX_DELAY);
}
```

### Semaphores for Resource Sharing

Protect shared resources:

```cpp
SemaphoreHandle_t i2sMutex;

void setup() {
  i2sMutex = xSemaphoreCreateMutex();
}

void audioTask(void* parameter) {
  while (true) {
    // Acquire mutex
    if (xSemaphoreTake(i2sMutex, portMAX_DELAY)) {
      // Access I2S safely
      i2s_input.read(...);
      
      // Release mutex
      xSemaphoreGive(i2sMutex);
    }
    
    vTaskDelay(1);
  }
}
```

## Power Optimization

### Sleep Modes

Reduce power consumption when idle:

```cpp
// Light sleep (maintains WiFi)
void enterLightSleep(uint32_t sleepMs) {
  // Save state
  saveAppState();
  
  // Configure wake sources
  esp_sleep_enable_timer_wakeup(sleepMs * 1000);
  esp_sleep_enable_gpio_wakeup();
  
  // Enter light sleep
  esp_light_sleep_start();
  
  // Resume after wake
  restoreAppState();
}

// Deep sleep (resets on wake)
void enterDeepSleep(uint32_t sleepMs) {
  // Save critical data to RTC memory
  saveToRTCMemory();
  
  // Configure wake
  esp_sleep_enable_timer_wakeup(sleepMs * 1000);
  esp_sleep_enable_ext0_wakeup(GPIO_NUM_19, 0);  // Wake on button
  
  // Enter deep sleep
  esp_deep_sleep_start();
}

// Auto-sleep after inactivity
unsigned long lastActivity = 0;
const unsigned long SLEEP_TIMEOUT = 60000;  // 1 minute

void loop() {
  // Check for activity
  if (userActivityDetected()) {
    lastActivity = millis();
  }
  
  // Enter sleep if idle
  if (millis() - lastActivity > SLEEP_TIMEOUT) {
    Serial.println("Entering sleep mode...");
    enterLightSleep(5000);  // Sleep 5 seconds, then check again
  }
  
  // Normal operation
  // ...
}
```

### Dynamic Frequency Scaling

Adjust CPU frequency based on workload:

```cpp
// Set frequency
void setCPUFrequency(uint32_t freqMHz) {
  // Options: 80, 160, 240 MHz
  setCpuFrequencyMhz(freqMHz);
  
  Serial.printf("CPU frequency: %d MHz\n", getCpuFrequencyMhz());
}

// Auto-scaling based on activity
void adjustPerformance() {
  if (highPerformanceNeeded()) {
    setCPUFrequency(240);
  } else {
    setCPUFrequency(80);  // Save power
  }
}
```

### Peripheral Power Management

Turn off unused peripherals:

```cpp
// Power management structure
struct PowerState {
  bool cameraEnabled;
  bool displayEnabled;
  bool audioEnabled;
  bool wifiEnabled;
};

void setCameraPower(bool on) {
  if (on && !powerState.cameraEnabled) {
    esp_camera_init(&cameraConfig);
    powerState.cameraEnabled = true;
  } else if (!on && powerState.cameraEnabled) {
    esp_camera_deinit();
    powerState.cameraEnabled = false;
  }
}

void setDisplayPower(bool on) {
  if (on) {
    digitalWrite(TFT_BL, HIGH);  // Turn on backlight
  } else {
    digitalWrite(TFT_BL, LOW);   // Turn off backlight
  }
  powerState.displayEnabled = on;
}

void setWiFiPower(bool on) {
  if (on && !powerState.wifiEnabled) {
    WiFi.mode(WIFI_STA);
    WiFi.begin(ssid, password);
    powerState.wifiEnabled = true;
  } else if (!on && powerState.wifiEnabled) {
    WiFi.disconnect(true);
    WiFi.mode(WIFI_OFF);
    powerState.wifiEnabled = false;
  }
}
```

### Battery Monitoring with Low Power Alert

```cpp
void monitorBattery() {
  float voltage = readBatteryVoltage();
  int percent = calculateBatteryPercent(voltage);
  
  // Update display
  updateBatteryIcon(percent);
  
  // Low battery warning
  if (percent < 10) {
    showLowBatteryWarning();
    
    // Enter power-saving mode
    enterLowPowerMode();
  }
  
  // Critical - shutdown
  if (percent < 5) {
    safeShutdown();
  }
}

void enterLowPowerMode() {
  // Disable non-essential features
  setCameraPower(false);
  setWiFiPower(false);
  setCPUFrequency(80);
  
  // Reduce display brightness
  setDisplayBrightness(50);
  
  // Log state
  Serial.println("Low power mode activated");
}

void safeShutdown() {
  // Save data
  saveAllData();
  
  // Notify user
  displayShutdownMessage();
  delay(2000);
  
  // Deep sleep until charged
  enterDeepSleep(0);  // Sleep until button press
}
```

## Error Handling

### Error Recovery System

```cpp
// Error types
enum ErrorType {
  ERR_NONE = 0,
  ERR_CAMERA_INIT,
  ERR_CAMERA_CAPTURE,
  ERR_SD_MOUNT,
  ERR_FILE_WRITE,
  ERR_WIFI_CONNECT,
  ERR_WEBSOCKET_DISCONNECT,
  ERR_AUDIO_INIT,
  ERR_OUT_OF_MEMORY,
  ERR_UNKNOWN
};

// Error handler
void handleError(ErrorType error, const char* context) {
  // Log error
  Serial.printf("ERROR [%d]: %s - %s\n", error, getErrorString(error), context);
  
  // Show error on display
  showErrorScreen(error, context);
  
  // Attempt recovery based on error type
  switch(error) {
    case ERR_CAMERA_INIT:
      if (retryOperation(initCamera, 3)) {
        return;  // Recovery successful
      }
      break;
      
    case ERR_WIFI_CONNECT:
      if (retryOperation(reconnectWiFi, 5)) {
        return;
      }
      break;
      
    case ERR_SD_MOUNT:
      // Try remounting
      sdmmc_init(...);
      break;
      
    case ERR_OUT_OF_MEMORY:
      // Free memory and restart
      freeUnusedResources();
      break;
  }
  
  // If recovery failed, enter error state
  transitionTo(STATE_ERROR);
}

// Retry helper
bool retryOperation(bool (*operation)(), int maxRetries) {
  for (int i = 0; i < maxRetries; i++) {
    Serial.printf("Retry attempt %d/%d...\n", i + 1, maxRetries);
    delay(1000 * (i + 1));  // Exponential backoff
    
    if (operation()) {
      Serial.println("Retry successful!");
      return true;
    }
  }
  return false;
}

const char* getErrorString(ErrorType error) {
  switch(error) {
    case ERR_CAMERA_INIT: return "Camera initialization failed";
    case ERR_WIFI_CONNECT: return "WiFi connection failed";
    // ... etc
    default: return "Unknown error";
  }
}
```

### Watchdog Timer

Prevent system hangs:

```cpp
#include <esp_task_wdt.h>

void setup() {
  // Enable watchdog with 10 second timeout
  ESP_ERROR_CHECK(esp_task_wdt_init(10, true));
  ESP_ERROR_CHECK(esp_task_wdt_add(NULL));  // Add current task
}

void loop() {
  // Reset watchdog
  esp_task_wdt_reset();
  
  // Main loop code
  // ...
}
```

### Logging System

```cpp
// Log levels
enum LogLevel {
  LOG_DEBUG = 0,
  LOG_INFO,
  LOG_WARN,
  LOG_ERROR
};

LogLevel currentLogLevel = LOG_INFO;

void log(LogLevel level, const char* format, ...) {
  if (level < currentLogLevel) return;
  
  const char* levelStr[] = {"[DEBUG]", "[INFO]", "[WARN]", "[ERROR]"};
  
  Serial.print(levelStr[level]);
  Serial.print(" ");
  
  va_list args;
  va_start(args, format);
  Serial.printf(format, args);
  va_end(args);
  
  Serial.println();
  
  // Also log to SD card if available
  if (sdAvailable()) {
    logToSD(levelStr[level], format, args);
  }
}

// Usage
log(LOG_INFO, "System started, battery: %.2fV", batteryVoltage);
log(LOG_ERROR, "Camera init failed: %d", errorCode);
```

## Memory Management

### PSRAM Utilization

Use external RAM for large buffers:

```cpp
// Allocate in PSRAM
uint8_t* largeBuffer = (uint8_t*)heap_caps_malloc(
  1024 * 1024,  // 1MB
  MALLOC_CAP_SPIRAM | MALLOC_CAP_8BIT
);

// Check allocation
if (largeBuffer == NULL) {
  log(LOG_ERROR, "PSRAM allocation failed");
  // Fallback to smaller buffer in main RAM
  largeBuffer = (uint8_t*)malloc(64 * 1024);
}

// Camera frame buffer in PSRAM
camera_config_t config;
config.fb_location = CAMERA_FB_IN_PSRAM;
config.fb_count = 2;  // Double buffering
```

### Memory Monitoring

```cpp
void printMemoryStatus() {
  // Internal RAM
  Serial.printf("Free heap: %d bytes\n", ESP.getFreeHeap());
  Serial.printf("Min free heap: %d bytes\n", ESP.getMinFreeHeap());
  
  // PSRAM
  Serial.printf("Free PSRAM: %d bytes\n", ESP.getFreePsram());
  
  // Largest available block
  size_t largestBlock = heap_caps_get_largest_free_block(
    MALLOC_CAP_DEFAULT
  );
  Serial.printf("Largest free block: %d bytes\n", largestBlock);
}

// Memory warning
if (ESP.getFreeHeap() < 10000) {
  log(LOG_WARN, "Low memory warning!");
  // Free caches, close files, etc.
}
```

## Deployment Checklist

### Pre-Deployment Testing

```cpp
// Comprehensive test suite
void runSystemTests() {
  Serial.println("Running system tests...");
  
  bool allPassed = true;
  
  // Test 1: Hardware initialization
  if (!testHardware()) {
    log(LOG_ERROR, "Hardware test FAILED");
    allPassed = false;
  }
  
  // Test 2: SD card
  if (!testSDCard()) {
    log(LOG_ERROR, "SD card test FAILED");
    allPassed = false;
  }
  
  // Test 3: Camera
  if (!testCamera()) {
    log(LOG_ERROR, "Camera test FAILED");
    allPassed = false;
  }
  
  // Test 4: Audio
  if (!testAudio()) {
    log(LOG_ERROR, "Audio test FAILED");
    allPassed = false;
  }
  
  // Test 5: Network
  if (!testNetwork()) {
    log(LOG_ERROR, "Network test FAILED");
    allPassed = false;
  }
  
  // Test 6: AI service
  if (!testAIService()) {
    log(LOG_ERROR, "AI service test FAILED");
    allPassed = false;
  }
  
  if (allPassed) {
    Serial.println("All tests PASSED!");
    readyForDeployment = true;
  } else {
    Serial.println("Some tests FAILED - check logs");
    readyForDeployment = false;
  }
}
```

### Production Configuration

```cpp
// config.h - Production settings
#ifndef CONFIG_H
#define CONFIG_H

// Debug settings (disable in production)
#define ENABLE_DEBUG_LOGS 0
#define ENABLE_SERIAL_MONITOR 0
#define ENABLE_ERROR_RECOVERY 1

// Feature toggles
#define ENABLE_CAMERA 1
#define ENABLE_AI 1
#define ENABLE_AUDIO_RECORDING 0  // Disable to save space

// Performance
#define CPU_FREQUENCY_MHZ 240
#define GUI_REFRESH_RATE 30

// Power
#define AUTO_SLEEP_ENABLED 1
#define SLEEP_TIMEOUT_MS 300000  // 5 minutes
#define LOW_BATTERY_THRESHOLD 10  // Percent

// Network
#define WIFI_RECONNECT_ATTEMPTS 5
#define WEBSOCKET_KEEPALIVE_SEC 30

#endif
```

### OTA Updates

```cpp
#include <ArduinoOTA.h>

void setupOTA() {
  ArduinoOTA.setHostname("freenove-media-kit");
  ArduinoOTA.setPassword("secure_password");
  
  ArduinoOTA.onStart([]() {
    Serial.println("OTA Start");
    // Stop any ongoing operations
    stopAllOperations();
  });
  
  ArduinoOTA.onEnd([]() {
    Serial.println("OTA End");
    ESP.restart();
  });
  
  ArduinoOTA.onError([](ota_error_t error) {
    Serial.printf("OTA Error[%u]\n", error);
  });
  
  ArduinoOTA.begin();
}

void loop() {
  ArduinoOTA.handle();
  // ... rest of loop
}
```

## Example: Complete Multifunctional Product

```cpp
/**
 * Complete multifunctional product
 * Features: Camera, Audio, AI Voice, GUI
 */

#include "config.h"
#include <lvgl.h>
#include "display.h"
#include "app_state_machine.h"
#include "audio_service.h"
#include "camera_service.h"
#include "ai_service.h"

Display screen;

void setup() {
  Serial.begin(115200);
  while (!Serial);
  
  log(LOG_INFO, "System booting...");
  printMemoryStatus();
  
  // Initialize core systems
  if (!initHardware()) {
    handleError(ERR_UNKNOWN, "Hardware init failed");
    return;
  }
  
  // Initialize display and GUI
  screen.init(TFT_DIRECTION);
  initGUI();
  
  // Initialize services
  initCameraService();
  initAudioService();
  initAIService();
  
  // Create tasks
  xTaskCreatePinnedToCore(guiTask, "GUI", 4096, NULL, 3, NULL, 1);
  xTaskCreatePinnedToCore(networkTask, "Network", 8192, NULL, 1, NULL, 0);
  xTaskCreatePinnedToCore(audioTask, "Audio", 4096, NULL, 2, NULL, 1);
  
  // Start in idle state
  transitionTo(STATE_IDLE);
  
  log(LOG_INFO, "System ready!");
  printMemoryStatus();
}

void loop() {
  // State machine (runs on main task)
  runStateMachine();
  
  // Power management
  managePower();
  
  // Error monitoring
  checkSystemHealth();
  
  delay(1);
}

// Tasks
void guiTask(void* parameter) {
  while (true) {
    lv_timer_handler();
    vTaskDelay(pdMS_TO_TICKS(5));
  }
}

void networkTask(void* parameter) {
  while (true) {
    maintainNetworkConnection();
    processNetworkIO();
    vTaskDelay(pdMS_TO_TICKS(10));
  }
}

void audioTask(void* parameter) {
  while (true) {
    processAudioIO();
    vTaskDelay(pdMS_TO_TICKS(1));
  }
}
```

## Performance Benchmarks

### Typical Performance Metrics

| Feature | CPU Usage | Memory | Power | Latency |
|---------|-----------|--------|-------|---------|
| Idle GUI | 5% | 50KB | 80mA | N/A |
| Camera Preview | 30% | 2MB (PSRAM) | 200mA | 33ms |
| Audio I/O | 15% | 32KB | 120mA | 20ms |
| MP3 Playback | 25% | 64KB | 150mA | 10ms |
| AI WebSocket | 20% | 128KB | 180mA | 500ms-2s |
| Full System | 70% | 4MB+ | 300mA | Variable |

### Optimization Targets

- **Frame Rate**: Maintain 30fps for smooth GUI
- **Audio Latency**: <50ms for real-time interaction
- **AI Response**: <1s for acceptable UX
- **Battery Life**: 2-4 hours continuous use
- **Boot Time**: <3 seconds from power-on

## Next Steps

- **Custom Enclosures**: 3D print or design cases
- **PCB Integration**: Design custom boards
- **Certification**: FCC/CE compliance
- **Manufacturing**: Scale to production

## Reference

### Key Documentation
- **ESP32-S3 TRM**: Datasheet/ESP32_S3/esp32-s3_technical_reference_manual_en.pdf
- **FreeRTOS Docs**: https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/system/freertos.html
- **LVGL Docs**: https://docs.lvgl.io/
- **ESP32 Camera**: https://github.com/espressif/esp32-camera

### Debugging Tools
- **ESP32 Exception Decoder**: Decode crash dumps
- **Core Debug Level**: Enable verbose logging
- **GDB Stub**: Remote debugging
- **Logic Analyzer**: Analyze I2S timing

## Project Templates

### Template 1: Voice Assistant Product
- AI integration (OpenAI/Xiaozhi)
- Audio I/O with noise cancellation
- Wake word detection
- Status GUI
- Power management

### Template 2: Smart Camera
- Camera with motion detection
- Photo/video recording
- WiFi streaming
- SD card storage
- Mobile app integration

### Template 3: Portable Media Player
- MP3 playback from SD
- Playlist management
- GUI with album art
- Audio recording
- Long battery life

Build something amazing! 🚀
