# XIAO ESP32-S3 Camera Streamer

This project turns the tiny **XIAO ESP32-S3 (Sense)** into a high-performance IP camera. It streams live MJPEG video to a web browser using the onboard camera and PSRAM for smooth buffering.

## What it does
- **MJPEG Streaming:** Serves a real-time video feed at 480x320 resolution (HVGA).
- **Memory Optimized:** Leverages the XIAO's OPI PSRAM to buffer frames, preventing stuttering during WiFi transmission.
- **Web Interface:** Simply navigate to the device's IP address in any browser to see the live feed.

## How I work with it
I use a `Makefile` to handle the remote build and local flash cycle:
- `make all`: One command to Sync -> Build -> Pull -> Flash -> Monitor.
- `make flash`: Specifically handles the local firmware burn.
- `make monitor`: Opens the serial port to see the device IP and status.

## The Hardware
- **Board:** Seeed Studio XIAO ESP32-S3 Sense.
- **Camera:** DVP Interface camera module.
- **Speed:** WiFi sleep is disabled to ensure the highest possible frame rate.

## Structure
- `src/main.cpp`: The MJPEG server and camera driver logic.
- `platformio.ini`: PSRAM and XIAO-specific build settings.