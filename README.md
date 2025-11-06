# VisionWebStudio - KYC Emulator

Play any video → OBS Virtual Camera → WebView2 (works on **any** site)

## Features
- Load MP4 videos
- Play in WPF using LibVLC
- Mirror video to OBS Virtual Camera
- WebView2 browser with getUserMedia override
- Works on webcamtests.com and any other site

## Requirements
- .NET 8
- OBS Studio with Virtual Camera plugin
- Windows 10/11

## Installation

### 1. Install OBS Studio
1. Download OBS Studio from https://obsproject.com/
2. Install with default settings

### 2. Install OBS Virtual Camera Plugin
1. Open OBS Studio
2. Go to Tools → Virtual Camera
3. Click "Start" to initialize the virtual camera

### 3. Build VisionWebStudio
1. Clone this repository
2. Open in Visual Studio or VS Code
3. Build with `dotnet build` or F5 in Visual Studio

## Usage
1. Run the application
2. Load an MP4 video using "Load Video" button
3. Click "Play" to start video playback
4. OBS Virtual Camera will automatically receive the video feed
5. WebView2 browser will open webcamtests.com
6. The site will automatically use OBS Virtual Camera as the webcam

## How It Works
1. **VideoPlayerCore**: LibVLC plays the video and extracts frames at 30 FPS
2. **FrameCaptureService**: Buffers frames and sends them to OBS Virtual Camera
3. **OBSController**: Injects frames into OBS Virtual Camera via shared memory
4. **BrowserCore**: WebView2 browser overrides getUserMedia to select OBS Virtual Camera
5. **End-to-End Flow**: Video File → LibVLC → Frame Extraction → OBS Virtual Cam → WebView2

## Architecture
- **Player Layer**: LibVLCSharp integration for video playback and frame extraction
- **Camera Layer**: OBS Virtual Camera control and frame injection
- **Browser Layer**: WebView2 integration with JavaScript camera selection override
- **UI Layer**: WPF interface with video player, camera preview, and browser panels

## Troubleshooting
- If OBS Virtual Camera is not detected, ensure OBS is running and the virtual camera is started
- If the browser doesn't detect the camera, try refreshing the page
- Make sure no other applications are using the virtual camera

## License
MIT