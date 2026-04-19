# Quick Start Guide

## Installation

1. **Copy the skills directory** to your agent skills location:
   ```bash
   cp -r freenove-media-kit-skills ~/.config/opencode/skills/
   ```

2. **Or use as a repository** (recommended for sharing):
   ```bash
   cd freenove-media-kit-skills
   git init
   git add .
   git commit -m "Initial skills commit"
   ```

## Learning Path

Follow this progression from zero to product:

### Phase 1: Fundamentals
**Skill**: `freenove-media-kit-fundamentals`
- Hardware overview and setup
- LED control with RGBW LED
- Button input handling
- Battery monitoring
- SD card operations
- Serial communication

### Phase 2: Media Capabilities
**Skills**: `freenove-audio-projects` + `freenove-camera-display`

**Audio Projects:**
- I2S audio output (simple tones)
- MP3 playback from SD card
- WAV recording from microphone
- Speech recognition (ESP32-SR)

**Camera & Display:**
- Camera module initialization (OV2640/OV3660)
- Photo capture and storage
- Video streaming web server
- TFT display graphics
- Real-time camera preview

### Phase 3: User Interface
**Skill**: `freenove-lvgl-gui`
- LVGL library setup
- Widgets (buttons, labels, sliders)
- Layouts and styling
- Touch and button input handling
- Animations and transitions
- Building interactive GUIs

### Phase 4: Intelligence
**Skill**: `freenove-ai-integration`
- OpenAI Realtime API integration
- Xiaozhi AI voice assistant
- Wake word detection
- Voice-to-voice conversations
- Hardware control via voice commands

### Phase 5: Production
**Skill**: `freenove-complete-projects`
- Multi-tasking with FreeRTOS
- State machine architecture
- Power management and optimization
- Error handling and recovery
- Memory management (PSRAM)
- Deployment strategies

## Quick Commands

### Find Information

**Hardware pinouts:**
```
User: "What pins does the RGBW LED use?"
Agent: Uses the freenove-media-kit-fundamentals skill...
```

**Audio configuration:**
```
User: "How do I play MP3 files?"
Agent: Uses the freenove-audio-projects skill...
```

**Camera setup:**
```
User: "Show me how to capture photos"
Agent: Uses the freenove-camera-display skill...
```

**Build a voice assistant:**
```
User: "I want to build a voice assistant with camera"
Agent: Uses multiple skills (audio + camera + ai + gui)...
```

## Skill Triggering

These keywords automatically activate the appropriate skill:

| Keywords | Skill |
|----------|-------|
| "freenove", "esp32-s3", "media kit", "setup", "hardware", "pins", "led", "button", "battery", "sd card" | **freenove-media-kit-fundamentals** |
| "audio", "sound", "music", "mp3", "wav", "recording", "microphone", "speaker", "i2s", "speech recognition", "voice commands" | **freenove-audio-projects** |
| "camera", "display", "tft", "lcd", "photo", "video", "streaming", "ov2640", "ov3660", "st7789" | **freenove-camera-display** |
| "lvgl", "gui", "interface", "ui", "button", "widget", "menu", "screen", "touch" | **freenove-lvgl-gui** |
| "openai", "xiaozhi", "ai", "voice assistant", "chatgpt", "llm", "websocket", "wake word" | **freenove-ai-integration** |
| "complete project", "production", "deployment", "freertos", "multitasking", "power management", "optimization" | **freenove-complete-projects** |

## Example Projects You Can Build

### Beginner Projects
1. **LED Controller** - RGB color picker with GUI
2. **Digital Clock** - TFT display with real-time clock
3. **Photo Booth** - Camera + button trigger + SD storage
4. **Music Player** - MP3 playback with playlist control

### Intermediate Projects
5. **Voice Recorder** - Record voice notes to SD with timestamps
6. **Security Camera** - Motion detection with video recording
7. **Smart Home Hub** - Voice control for LEDs and sensors
8. **Audio Book Reader** - Text-to-speech from SD files

### Advanced Projects
9. **AI Voice Assistant** - Full conversational interface with camera
10. **Portable Media Center** - Music + video + photos + voice
11. **Video Doorbell** - Camera + 2-way audio + web streaming
12. **AI Study Buddy** - Voice Q&A with visual aids

## Repository Structure for Sharing

```
freenove-media-kit-skills/
├── README.md                          # This file
├── LICENSE                            # MIT License
├── CONTRIBUTING.md                    # How to contribute
├── CHANGELOG.md                       # Version history
│
├── freenove-media-kit-fundamentals/
│   ├── SKILL.md                       # Main skill documentation
│   ├── references/
│   │   ├── pinout-diagram.md         # GPIO reference
│   │   └── troubleshooting.md         # Common issues
│   └── examples/
│       └── hello-led.ino             # Example code
│
├── freenove-audio-projects/
│   ├── SKILL.md
│   ├── references/
│   │   ├── i2s-reference.md          # I2S configuration
│   │   └── audio-formats.md          # Supported formats
│   └── examples/
│       ├── simple-tone.ino
│       └── mp3-player.ino
│
├── freenove-camera-display/
│   ├── SKILL.md
│   ├── references/
│   │   ├── camera-sensors.md         # OV2640/OV3660 specs
│   │   └── display-config.md         # TFT setup guide
│   └── examples/
│       ├── photo-capture.ino
│       └── video-stream.ino
│
├── freenove-lvgl-gui/
│   ├── SKILL.md
│   ├── references/
│   │   ├── widget-reference.md       # LVGL widgets
│   │   └── style-guide.md            # Styling examples
│   └── examples/
│       └── basic-ui.ino
│
├── freenove-ai-integration/
│   ├── SKILL.md
│   ├── references/
│   │   ├── openai-api.md             # OpenAI integration
│   │   ├── xiaozhi-setup.md          # Xiaozhi server setup
│   │   └── wake-word.md              # Wake word guide
│   └── examples/
│       ├── openai-voice.ino
│       └── xiaozhi-client.ino
│
└── freenove-complete-projects/
    ├── SKILL.md
    ├── references/
    │   ├── architecture-patterns.md  # Design patterns
    │   ├── freertos-guide.md         # Task management
    │   └── deployment-checklist.md   # Go-live checklist
    └── examples/
        ├── voice-assistant-product.ino
        └── smart-camera-product.ino
```

## Tips for Using These Skills

1. **Start Simple**: Master fundamentals before combining features
2. **Test Incrementally**: Verify each component works before integration
3. **Check Memory**: Monitor heap usage when adding features
4. **Power Budget**: Calculate current draw for battery projects
5. **Error Handling**: Always plan for failure modes
6. **Version Control**: Commit working states before major changes

## Getting Help

- **Skill Issues**: Check the skill's troubleshooting section
- **Hardware Support**: Freenove support@freenove.com
- **Community**: ESP32 forums and Discord
- **Examples**: Kit's Sketches/ folder has 19 working examples

## License

MIT License - Feel free to use, modify, and share these skills!

---

**Ready to build something amazing? Start with Phase 1 and work your way up!** 🚀
