# VISIONERA — Build 07

### Your Computer. Your Gestures. Your Intelligence.

VISIONERA is an AI-powered Windows desktop assistant designed to make computer interaction easier through voice commands, hand gestures, screen understanding, and AI-powered assistance.

---

## 1. Features

### AI Assistant
- Chat with an AI assistant.
- Uses OpenRouter for cloud AI responses.
- Supports questions about your screen when you explicitly request screen inspection.

### Voice Control
- Voice input through your microphone.
- Online speech recognition.
- Wake phrase support.
- Voice commands for supported computer actions.
- Spoken AI responses.

**Note:** Online speech recognition requires an internet connection. Recognition speed depends on your network and the speech-recognition service.

### Hand Gesture Control
- Move the cursor using hand movements.
- Pinch to click.
- Hold a pinch to drag.
- V gesture for double-click.
- Closed fist for right-click.
- Index finger for scrolling.
- Three fingers to minimize the active window.
- Open palm to maximize the active window.

*Gesture recognition depends on camera quality, lighting, and hand positioning.*

### Screen Understanding
- Captures the screen locally.
- Can send a screenshot to the AI when you explicitly ask it to inspect your screen.
- Helps answer questions about visible content.

### Desktop Commands
Examples of supported commands:
- Open Chrome.
- Open YouTube.
- Open Google.
- Open Notepad.
- Open Calculator.

### Privacy and Control
- API key stored using Windows DPAPI encryption.
- Camera and microphone controls.
- Gesture controls can be disabled.
- Emergency stop option.
- Screen inspection is initiated by an explicit request.

---

## 2. System Requirements

| Component | Requirement |
|---|---|
| Operating System | Windows 10 or Windows 11, 64-bit |
| Python | **Python 3.13.x, 64-bit (recommended)** |
| RAM | 8 GB recommended |
| Webcam | Required for hand gestures |
| Microphone | Required for voice commands |
| Internet | Required for online AI and speech recognition |
| Storage | Enough free space for Python, packages, and the project |

### Which Python version should I install?

**Recommended: Python 3.13.x (64-bit).**

MediaPipe's official Python setup guide lists support for Python 3.9–3.14. Python 3.13 is the recommended choice for this project.

- Python 3.13.x — Recommended.
- Python 3.14.x — Listed by MediaPipe's official guide, but use 3.13 for this project.
- Python 3.15 — Not recommended because it is outside the currently listed MediaPipe support range.

Download Python from the official website:

https://www.python.org/downloads/

During installation:
1. Run the Python installer.
2. Select **Add Python to PATH**.
3. Choose the 64-bit Windows installer.
4. Complete the installation.

To check your installation, open Command Prompt and run:

```bat
py -3.13 --version
```

It should display a Python 3.13 version.

---

## 3. Required Project Files

Make sure your project folder contains these files:

```text
VISIONERA_Build07/
│
├── visionera.py
├── requirements.txt
├── hand_landmarker.task
├── INSTALL_AND_START.bat
└── README.md
```

**Important filenames:**
- Rename `visionera(2).py` to `visionera.py`.
- Rename `hand_landmarker(1).task` to `hand_landmarker.task`.

The filenames must match because the application expects these names.

Do not delete the `.task` model file. It is required for hand gesture recognition.

---

## 4. Installation Guide

### Step 1 — Open the project folder

Open the folder containing `visionera.py`, `requirements.txt`, and `hand_landmarker.task`.

### Step 2 — Open Command Prompt

Click the folder address bar, type `cmd`, and press Enter.

### Step 3 — Create a virtual environment

Run:

```bat
py -3.13 -m venv .venv
```

### Step 4 — Activate the environment

Run:

```bat
.venv\Scripts\activate
```

You should now see `(.venv)` at the beginning of your Command Prompt line.

### Step 5 — Upgrade pip

```bat
python -m pip install --upgrade pip
```

### Step 6 — Install all dependencies

```bat
python -m pip install -r requirements.txt
```

Wait for the installation to finish. MediaPipe and OpenCV may take some time to download and install.

### Step 7 — Start VISIONERA

```bat
python visionera.py
```

---

## 5. Configure OpenRouter

VISIONERA uses OpenRouter for cloud AI responses.

1. Obtain your own API key from OpenRouter.
2. Open VISIONERA.
3. Double-click the floating orb to open its settings.
4. Enter your API key.
5. Save the key.

Keep your API key private. Do not include it in screenshots, source-code submissions, or public project folders.

---

## 6. Voice Commands

Examples:

- "Open Chrome."
- "Open YouTube."
- "Open Google."
- "Open Notepad."
- "Open Calculator."

You can also ask the AI questions about your screen using a screen-inspection request.

Voice recognition is online, so network speed and recognition-service response time can affect how quickly commands are processed.

---

## 7. Gesture Reference

| Gesture | Action |
|---|---|
| Move palm | Move cursor |
| Thumb + index pinch | Click |
| Hold pinch | Drag |
| V sign | Double-click |
| Closed fist | Right-click |
| Index finger | Scroll |
| Three fingers | Minimize |
| Open palm | Maximize |

For better recognition:
- Keep your hand visible inside the camera frame.
- Use sufficient lighting.
- Avoid placing your hand too close to the camera.
- Keep the camera stable.

---

## 8. Troubleshooting

### Python is not recognized

Try:

```bat
py -3.13 --version
```

If this does not work, check that Python 3.13 is installed correctly.

### MediaPipe installation fails

1. Check that you installed 64-bit Python 3.13.
2. Activate your `.venv` environment.
3. Upgrade pip.
4. Run the requirements installation command again.

Do not use Python 3.15 for this setup.

### Camera not working
- Check whether another application is using the camera.
- Check Windows camera permissions.
- Restart VISIONERA.

### Microphone not working
- Check Windows microphone permissions.
- Select the correct input device.
- Check your internet connection for online speech recognition.

### AI not responding
- Check your internet connection.
- Verify your OpenRouter API key.
- Check your selected model and API usage limits.

### Gesture recognition not working
- Ensure your hand is visible.
- Improve lighting.
- Keep your hand inside the camera frame.
- Check that `hand_landmarker.task` is in the project folder.

### Application does not start
Run VISIONERA from Command Prompt:

```bat
python visionera.py
```

This helps display error messages that can be used for troubleshooting.

---

## 9. Privacy

VISIONERA uses camera and microphone input for its interaction features.

Screen capture is intended for local processing, and screenshots are sent to the AI only when you explicitly request screen inspection.

Your API key should remain private. VISIONERA uses Windows DPAPI encryption to store it locally.

---

## 10. Project Vision

VISIONERA brings together:

- Artificial Intelligence
- Computer Vision
- Voice Recognition
- Gesture Recognition
- Desktop Automation
- Screen Understanding

The long-term goal is to create a smarter and more natural way to interact with computers.

---

## 11. Important Notes for the Installer

If you use `INSTALL_AND_START.bat`, make sure it:
- Creates the environment using `py -3.13 -m venv .venv`.
- Installs dependencies from `requirements.txt`.
- Launches `visionera.py`.
- Uses the same filenames listed in this README.

The installer must not target Python 3.15.

---

**VISIONERA — Build 07**

*Your Computer. Your Gestures. Your Intelligence.*
