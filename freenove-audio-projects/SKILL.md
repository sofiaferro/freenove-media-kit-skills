---
name: freenove-audio-projects
description: Build audio projects with the Freenove Media Kit including I2S audio output, MP3 playback from SD card, WAV recording from microphone, and ESP32 speech recognition (ESP32-SR). Use this skill when working with audio I2S, playing music, recording sound, implementing voice commands, or building voice-controlled projects.
---

# Freenove Audio Projects

Build audio applications with the ESP32-S3 I2S interface: generate tones, play MP3 files, record WAV audio, and implement speech recognition.

## What You'll Learn

- **I2S Audio Basics**: Understanding I2S protocol and ESP32-S3 audio capabilities
- **Audio Output**: Generate tones and play MP3 files from SD card
- **Audio Input**: Record WAV files from the microphone
- **Speech Recognition**: Implement voice commands with ESP32-SR library
- **Audio Processing**: Loop playback, audio events, and file management

## Hardware Overview

The Freenove Media Kit includes a complete audio system:

### Audio Output (Speaker)
- **I2S BCLK** (Bit Clock): GPIO 42
- **I2S LRC** (Left/Right Clock): GPIO 41
- **I2S DOUT** (Data Out): GPIO 1
- Amplified speaker output (3.5W max)

### Audio Input (Microphone)
- **I2S BCLK**: GPIO 3
- **I2S WS** (Word Select): GPIO 14
- **I2S DIN** (Data In): GPIO 46
- Stereo MEMS microphone

**Important**: Input and output use separate I2S pins. You can use both simultaneously for full-duplex audio.

## Quick Start Decision Tree

| Goal | Start Here |
|------|------------|
| Test audio hardware | [Generate Simple Tones](#simple-tone-generation) |
| Play music files | [MP3 Playback from SD](#mp3-playback) |
| Record audio | [WAV Recording](#wav-recording) |
| Voice commands | [Speech Recognition](#speech-recognition-with-esp32-sr) |
| Voice assistant | [Next: AI Integration Skill](../freenove-ai-integration/SKILL.md) |

## Prerequisites

- Completed [Fundamentals](../freenove-media-kit-fundamentals/SKILL.md)
- Install **ESP32-audioI2S** library (from kit's Libraries folder or Library Manager)
- Understanding of I2S audio protocol basics

## Simple Tone Generation

Generate square wave tones using ESP32-S3's I2S peripheral.

### Basic Tone Player

```cpp
#include <ESP_I2S.h>

#define I2S_BCLK 42
#define I2S_DOUT 1
#define I2S_LRC 41

// Musical note frequencies
const int notes[] = {262, 294, 330, 349, 392, 440, 494};  // C4-B4
const int amplitude = 500;
const int sampleRate = 8000;

I2SClass i2s;
int currentNote = 0;
int halfWavelength;
int32_t sample = amplitude;
int count = 0;

void setup() {
  Serial.begin(115200);
  
  // Configure I2S pins
  i2s.setPins(I2S_BCLK, I2S_LRC, I2S_DOUT);
  
  // Initialize I2S in standard mode
  if (!i2s.begin(I2S_MODE_STD, sampleRate, I2S_DATA_BIT_WIDTH_16BIT, I2S_SLOT_MODE_STEREO)) {
    Serial.println("I2S init failed!");
    while (1);
  }
  
  // Calculate wavelength for first note
  halfWavelength = sampleRate / notes[0] / 2;
}

void loop() {
  // Generate square wave
  if (count % halfWavelength == 0) {
    sample = -sample;  // Flip polarity
  }
  
  // Write to both channels
  i2s.write(sample);   // Left
  i2s.write(sample);   // Right
  
  count++;
  
  // Change note every second
  if (count >= sampleRate) {
    count = 0;
    currentNote = (currentNote + 1) % 7;
    halfWavelength = sampleRate / notes[currentNote] / 2;
    Serial.printf("Playing note %d Hz\n", notes[currentNote]);
  }
}
```

### I2S Configuration Options

```cpp
// Bit width
i2s_data_bit_width_t bps = I2S_DATA_BIT_WIDTH_16BIT;  // 16-bit samples
// Options: _8BIT, _16BIT, _24BIT, _32BIT

// Mode
i2s_mode_t mode = I2S_MODE_STD;  // Standard I2S
// Options: I2S_MODE_STD, I2S_MODE_TDM, I2S_MODE_PDM

// Slot mode
i2s_slot_mode_t slot = I2S_SLOT_MODE_STEREO;  // Stereo output
// Options: I2S_SLOT_MODE_MONO, I2S_SLOT_MODE_STEREO

// Sample rates
// 8000, 16000, 22050, 32000, 44100, 48000 Hz
```

### Generating Different Waveforms

**Sine wave (smoother sound):**
```cpp
#include <math.h>

void generateSine() {
  static float phase = 0;
  float frequency = 440.0;  // A4 note
  float sampleRate = 16000;
  
  phase += 2 * PI * frequency / sampleRate;
  if (phase > 2 * PI) phase -= 2 * PI;
  
  int32_t sample = sin(phase) * 500;  // Scale amplitude
  i2s.write(sample);
  i2s.write(sample);
}
```

## MP3 Playback

Play MP3 files from SD card with the ESP32-audioI2S library.

### Basic MP3 Player

```cpp
#include "Audio.h"
#include "FS.h"
#include "SD_MMC.h"

#define I2S_BCLK 42
#define I2S_LRC 41
#define I2S_DOUT 1

#define SD_MMC_CMD 38
#define SD_MMC_CLK 39
#define SD_MMC_D0 40

Audio audio;

void setup() {
  Serial.begin(115200);
  
  // Initialize SD card
  SD_MMC.setPins(SD_MMC_CLK, SD_MMC_CMD, SD_MMC_D0);
  if (!SD_MMC.begin("/sdcard", true, true, SDMMC_FREQ_DEFAULT, 5)) {
    Serial.println("SD init failed!");
    return;
  }
  
  // Configure I2S output
  audio.setPinout(I2S_BCLK, I2S_LRC, I2S_DOUT);
  audio.setVolume(10);  // 0-21 (0=mute, 21=max)
  
  // Play MP3 file
  audio.connecttoFS(SD_MMC, "/music/song.mp3");
  Serial.println("Playing...");
}

void loop() {
  audio.loop();  // Must call this repeatedly
  
  // Change track via serial
  if (Serial.available()) {
    audio.stopSong();
    String path = Serial.readString();
    path.trim();
    if (path.length() > 0) {
      audio.connecttoFS(SD_MMC, path.c_str());
    }
  }
}

// Optional: Audio event callbacks
void audio_eof_mp3(const char *info) {
  Serial.printf("Track ended: %s\n", info);
  // Auto-play next track here
}

void audio_id3data(const char *info) {
  Serial.printf("ID3: %s\n", info);  // Title, artist, album
}
```

### Audio Library Features

```cpp
// Playback control
audio.setVolume(0-21);          // Set volume
audio.setBalance(-16 to 16);    // Left/right balance
audio.setTone(-40, 0, 6);       // Bass/mid/treble: -40 to +6 dB

// Playback status
bool isPlaying = audio.isRunning();
uint32_t totalTime = audio.getAudioFileDuration();  // Seconds
uint32_t currentTime = audio.getAudioCurrentTime();  // Seconds

// File operations
audio.connecttoFS(SD_MMC, "/path/to/file.mp3");  // From SD
audio.connecttohost("http://...");               // From URL (stream)
audio.stopSong();                                 // Stop playback

// Format support
// MP3, AAC, FLAC, WAV, OGG, MP4, M4A (depending on library version)
```

### Playlist Management

```cpp
const char* playlist[] = {
  "/music/track1.mp3",
  "/music/track2.mp3",
  "/music/track3.mp3"
};
int currentTrack = 0;
const int trackCount = 3;

void audio_eof_mp3(const char *info) {
  // Play next track automatically
  currentTrack = (currentTrack + 1) % trackCount;
  audio.connecttoFS(SD_MMC, playlist[currentTrack]);
}
```

### Streaming Internet Radio

```cpp
void setup() {
  // ... init WiFi, I2S, SD ...
  
  // Connect to internet radio stream
  audio.connecttohost("http://icecast.example.com:8000/stream.mp3");
  // Or: "http://stream.live.vc.bbcmedia.co.uk/bbc_world_service"
}

void audio_showstation(const char *info) {
  Serial.printf("Station: %s\n", info);
}

void audio_showstreamtitle(const char *info) {
  Serial.printf("Now playing: %s\n", info);
}
```

## WAV Recording

Record audio from the microphone to WAV files on SD card.

### Basic Recording

```cpp
#include "driver_audio_input.h"
#include "driver_sdmmc.h"

#define SD_MMC_CMD 38
#define SD_MMC_CLK 39
#define SD_MMC_D0 40
#define AUDIO_SCK 3
#define AUDIO_WS 14
#define AUDIO_DIN 46

void setup() {
  Serial.begin(115200);
  while (!Serial);
  
  // Initialize audio input (microphone)
  audio_input_init(AUDIO_SCK, AUDIO_WS, AUDIO_DIN);
  
  // Initialize SD card
  sdmmc_init(SD_MMC_CLK, SD_MMC_CMD, SD_MMC_D0);
  create_dir("/recordings");
  
  Serial.println("Recording 5 seconds...");
  
  // Record audio
  size_t wavSize;
  uint8_t* wavBuffer = audio_input_record_wav(5, wavSize);  // 5 seconds
  
  // Save to file
  String filename = "/recordings/recording_" + String(millis()) + ".wav";
  write_file(filename.c_str(), wavBuffer, wavSize);
  
  Serial.printf("Saved: %s (%d bytes)\n", filename.c_str(), wavSize);
}

void loop() {
  // Recording complete
}
```

### Recording with Trigger

```cpp
#define BUTTON_PIN 19

void loop() {
  // Wait for button press
  if (digitalRead(BUTTON_PIN) == LOW) {
    Serial.println("Recording started...");
    
    // Record while button held
    size_t wavSize;
    uint8_t* wavBuffer = audio_input_record_wav(0, wavSize);  // 0 = until stopped
    
    // Save recording
    String filename = "/recordings/rec_" + String(millis()) + ".wav";
    write_file(filename.c_str(), wavBuffer, wavSize);
    
    Serial.println("Recording saved!");
    delay(500);  // Debounce
  }
}
```

### Audio Input API

```cpp
// Initialize I2S input
void audio_input_init(sck_pin, ws_pin, din_pin);

// Record audio
// duration: seconds (0 = indefinite, manual stop)
// Returns: pointer to WAV buffer, size set in wav_size parameter
uint8_t* audio_input_record_wav(int duration, size_t& wav_size);

// Debug: print first N bytes of buffer
void audio_input_print_buffer(uint8_t* buffer, size_t bytes);

// WAV format details
// Sample rate: 16000 Hz (configurable)
// Channels: 1 (mono) or 2 (stereo)
// Bit depth: 16-bit
// Header: 44 bytes standard WAV header
```

### Record and Playback

```cpp
void setup() {
  // ... init audio input, output, SD ...
  
  // Record
  size_t wavSize;
  uint8_t* wavBuffer = audio_input_record_wav(5, wavSize);
  
  // Save
  write_file("/recording.wav", wavBuffer, wavSize);
  
  // Play back
  audio.connecttoFS(SD_MMC, "/recording.wav");
}

void loop() {
  audio.loop();
}
```

## Speech Recognition with ESP32-SR

Implement offline voice commands using the ESP32-SR library.

### Basic Voice Commands

```cpp
#include "ESP_I2S.h"
#include "ESP_SR.h"

#define I2S_BCK 3
#define I2S_WS 14
#define I2S_DIN 46
#define LED_PIN 2

I2SClass i2s;

// Define voice commands
// Format: {command_id, "phrase", "phonetic"}
enum {
  CMD_TURN_ON,
  CMD_TURN_OFF
};

sr_cmd_t sr_commands[] = {
  {CMD_TURN_ON, "Turn on the light", "TkN nN jc LiT"},
  {CMD_TURN_ON, "Switch on the light", "SWgp nN jc LiT"},
  {CMD_TURN_OFF, "Turn off the light", "TkN eF jc LiT"},
  {CMD_TURN_OFF, "Switch off the light", "SWgp eF jc LiT"},
  {CMD_TURN_OFF, "Go dark", "Gb DnRK"}
};

void onSrEvent(sr_event_t event, int command_id, int phrase_id) {
  switch (event) {
    case SR_EVENT_WAKEWORD:
      Serial.println("Wake word detected!");
      break;
      
    case SR_EVENT_COMMAND:
      Serial.printf("Command: %s\n", sr_commands[phrase_id].str);
      
      switch (command_id) {
        case CMD_TURN_ON:
          digitalWrite(LED_PIN, HIGH);
          Serial.println("LED ON");
          break;
        case CMD_TURN_OFF:
          digitalWrite(LED_PIN, LOW);
          Serial.println("LED OFF");
          break;
      }
      break;
      
    case SR_EVENT_TIMEOUT:
      Serial.println("Timeout - listening for wake word");
      ESP_SR.setMode(SR_MODE_WAKEWORD);
      break;
  }
}

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);
  
  // Initialize I2S for microphone
  i2s.setPins(I2S_BCK, I2S_WS, -1, I2S_DIN);
  i2s.begin(I2S_MODE_STD, 16000, I2S_DATA_BIT_WIDTH_32BIT, 
            I2S_SLOT_MODE_STEREO, I2S_STD_SLOT_BOTH);
  
  // Initialize speech recognition
  ESP_SR.onEvent(onSrEvent);
  ESP_SR.begin(i2s, sr_commands, sizeof(sr_commands) / sizeof(sr_cmd_t),
               SR_CHANNELS_STEREO, SR_MODE_WAKEWORD);
}

void loop() {
  // Recognition happens in background
}
```

### Generating Phonetic Strings

Use the provided Python tool to generate phonetic representations:

```bash
# Command format:
python3 tools/gen_sr_commands.py "command1,alias1,alias2;command2,alias3"

# Example:
python3 tools/gen_sr_commands.py \
  "Turn on the light,Switch on the light;Turn off the light,Switch off the light,Go dark"

# Output:
# { 0, "Turn on the light", "TkN nN jc LiT" },
# { 0, "Switch on the light", "SWgp nN jc LiT" },
# { 1, "Turn off the light", "TkN eF jc LiT" },
# ...
```

### SR Event Types

```cpp
SR_EVENT_WAKEWORD         // Wake word detected ("Hi Lexin")
SR_EVENT_WAKEWORD_CHANNEL // Specific wakeword channel verified
SR_EVENT_TIMEOUT          // No command after wake word
SR_EVENT_COMMAND          // Valid command recognized
```

### SR Modes

```cpp
SR_MODE_WAKEWORD    // Listen for wake word only (low power)
SR_MODE_COMMAND     // Listen for commands after wake word
SR_MODE_WAKEUP      // Continuous wake word detection
```

### Multi-Command Example

```cpp
enum {
  CMD_LIGHT_ON,
  CMD_LIGHT_OFF,
  CMD_FAN_ON,
  CMD_FAN_OFF
};

sr_cmd_t sr_commands[] = {
  {CMD_LIGHT_ON, "Turn on the light", "TkN nN jc LiT"},
  {CMD_LIGHT_OFF, "Turn off the light", "TkN eF jc LiT"},
  {CMD_FAN_ON, "Start fan", "STnT Fan"},
  {CMD_FAN_OFF, "Stop fan", "STop Fan"}
};

void onSrEvent(sr_event_t event, int command_id, int phrase_id) {
  if (event == SR_EVENT_COMMAND) {
    switch (command_id) {
      case CMD_LIGHT_ON:  digitalWrite(LIGHT_PIN, HIGH); break;
      case CMD_LIGHT_OFF: digitalWrite(LIGHT_PIN, LOW); break;
      case CMD_FAN_ON:    digitalWrite(FAN_PIN, HIGH); break;
      case CMD_FAN_OFF:   digitalWrite(FAN_PIN, LOW); break;
    }
    
    // Stay in command mode for additional commands
    ESP_SR.setMode(SR_MODE_COMMAND);
  }
}
```

## Audio File Management

### Organizing Music Files

```
sdcard/
├── music/
│   ├── song1.mp3
│   ├── song2.mp3
│   └── album/
│       └── track.mp3
├── recordings/
│   └── voice_001.wav
└── system/
    └── startup.mp3
```

### Scanning Audio Files

```cpp
void scanMusicFiles() {
  std::list<File_Entry> files = list_dir("/music", 2);
  
  Serial.println("Music library:");
  for (auto& file : files) {
    if (file.name.endsWith(".mp3") || file.name.endsWith(".wav")) {
      Serial.printf("  %s (%d bytes)\n", file.name.c_str(), file.size);
    }
  }
}
```

## Performance Tips

### Audio Quality vs. Performance

| Sample Rate | CPU Usage | Quality | Use Case |
|-------------|-----------|---------|----------|
| 8000 Hz | Low | Low | Simple tones, voice |
| 16000 Hz | Medium | Good | Speech recognition |
| 44100 Hz | High | CD Quality | Music playback |

### Buffer Sizes

```cpp
// For MP3 streaming, increase buffer if stuttering
audio.setBufferSize(1024 * 16);  // 16KB buffer

// For recording, balance quality vs. file size
// 16kHz, 16-bit, mono = 32KB per second
// 5 minute recording = ~9.6MB
```

### Memory Management

```cpp
// Check free heap
Serial.printf("Free heap: %d bytes\n", ESP.getFreeHeap());

// Audio recording uses PSRAM if available
// Configure partition scheme to enable PSRAM
// Tools → Partition Scheme → Huge APP with PSRAM
```

## Troubleshooting

### No Sound Output

**Problem**: No audio from speaker

**Solutions:**
1. Check I2S pins (42, 41, 1)
2. Verify volume > 0 (`audio.setVolume()`)
3. Check file exists on SD card
4. Verify MP3 format is supported
5. Check speaker connection

### Distorted Audio

**Problem**: Crackling or distorted sound

**Solutions:**
1. Lower sample rate
2. Increase I2S buffer size
3. Check CPU load (disable debug prints)
4. Verify SD card read speed (Class 10+ recommended)

### Recording Fails

**Problem**: Cannot save WAV file

**Solutions:**
1. Check SD card has space
2. Verify /recordings directory exists
3. Check microphone I2S pins (3, 14, 46)
4. Monitor free heap memory

### Speech Recognition Not Working

**Problem**: Commands not recognized

**Solutions:**
1. Check microphone is working (test recording first)
2. Verify phonetic strings are correct
3. Speak clearly, reduce background noise
4. Check wake word detection is active
5. Try closer microphone distance

## Next Steps

- **AI Integration**: Connect to OpenAI or Xiaozhi for advanced voice assistants
- **Complete Projects**: Build multifunctional audio products
- **LVGL GUI**: Add visual interface to audio player

## Example Projects

### Project 1: Voice-Controlled MP3 Player

Voice commands to control playback:
- "Play music" → Start playback
- "Pause" → Pause
- "Next song" → Skip track
- "Volume up" → Increase volume

### Project 2: Audio Recorder with SD Management

Record audio with metadata:
- Timestamped filenames
- Recording duration
- File size display
- Playback recorded files

### Project 3: Smart Home Voice Controller

Control multiple devices:
- "Turn on living room light"
- "Set temperature to 22"
- "Play jazz music"

## Reference Tables

### Supported Audio Formats

| Format | Playback | Recording | Notes |
|--------|----------|-----------|-------|
| MP3 | Yes | No | Most common, good compression |
| WAV | Yes | Yes | Uncompressed, large files |
| AAC | Yes | No | Better quality than MP3 |
| FLAC | Yes | No | Lossless compression |
| OGG | Yes | No | Open format |

### I2S Pin Configurations

| Function | Pins | Fixed? |
|----------|------|--------|
| Audio Output | 42(BCLK), 41(LRC), 1(DOUT) | Recommended |
| Audio Input | 3(BCLK), 14(WS), 46(DIN) | Recommended |
| SD Card | 38(CMD), 39(CLK), 40(D0) | **Fixed** |
