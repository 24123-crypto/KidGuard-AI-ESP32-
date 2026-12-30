# KidGuard-AI-ESP32

An ESP32-S3 powered AI companion robot for kids — autonomous patrol, live video, two-way voice, and cloud AI homework assistant with Home Assistant integration.

基于 ESP32-S3 的儿童 AI 陪伴巡逻机器人：自动巡逻避障、实时视频监控、双向语音通话、云端 AI 视觉辅导作业，并接入 Home Assistant。

> 🚧 Work in progress — hardware assembly and firmware development ongoing.

## ✨ Features / 功能

- 🤖 **Autonomous patrol** — random roaming with 5× VL53L0X ToF sensors for obstacle avoidance and cliff detection, plus bumper collision switches
- 📹 **Live video** — OV5640 camera MJPEG streaming to phone / Home Assistant
- 🎙️ **Two-way voice** — onboard MEMS microphone + speaker, talk to your kid from anywhere
- 🧠 **Cloud AI vision** — homework checking, object recognition and Q&A powered by GLM-4V-Flash (free tier)
- 🖥️ **3.5" touch display** — clock, weather, battery status, AI answers and a friendly face
- 🌡️ **Environment sensing** — SHT31 temperature & humidity, reported to Home Assistant via MQTT
- 🔋 **2–3 h runtime** — 12V battery pack with regulated 5V output
- 🏠 **Home Assistant** — patrol switch, battery level, cliff alarm and climate data via MQTT discovery

## 🛠️ Hardware / 硬件清单

| Part | Notes |
|---|---|
| Waveshare ESP32-S3-Touch-LCD-3.5B-C | 3.5" IPS touch, OV5640 camera, audio codec, IMU, RTC |
| Encoder TT motor chassis kit | Differential drive, raised double-layer deck |
| TB6612 motor driver | With onboard 5V regulator |
| 5× VL53L0X (GY-530) | 3× forward obstacle avoidance, 2× downward cliff detection |
| TCA9548A | I²C multiplexer for the ToF sensor array |
| PCF8574 | GPIO expander (motor direction, buttons, bumpers) |
| INA219 | Battery voltage / current monitoring |
| SHT31 | Temperature & humidity |
| Collision switches ×2 | Front bumper |
| WS2812 LED strip | Ambient light ring |
| 12V battery pack | Powers motors directly, board via regulator |

## 🧩 Architecture / 系统架构

```
                 ┌──────────────────────────────┐
   Phone / HA ◄──┤  ESP32-S3 (dual-core)        │
   MQTT + MJPEG  │  Core 0: WiFi · camera · AI  │
                 │  Core 1: motors · sensors    │
                 └──────┬───────────────┬───────┘
              I²C bus   │               │  PWM / GPIO
        ┌───────────────┴──┐     ┌──────┴──────┐
        │ TCA9548A mux     │     │ TB6612      │
        │ 5× VL53L0X       │     │ 2× TT motor │
        │ SHT31 · INA219   │     │ encoders    │
        │ PCF8574 expander │     └─────────────┘
        └──────────────────┘
   Cloud AI: Zhipu GLM-4V-Flash (vision) · GLM-4.7-Flash (chat)
```

## 📦 Firmware / 固件

Built with **PlatformIO + Arduino framework**. Source code will be published once the first version runs on hardware.

## 📄 License

MIT
