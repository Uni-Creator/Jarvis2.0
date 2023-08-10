# 🤖 Jarvis 2.0

A personal AI desktop assistant built with Python — capable of voice commands, face recognition, system control, news, weather, Google Calendar integration, and much more.

---

## ✨ Features

| Category | Capabilities |
|---|---|
| 🎙️ Voice Input | Speech recognition via Google API & mic input |
| 🔊 TTS Output | Text-to-speech using `pyttsx3` |
| 😀 Face Recognition | Real-time face detection & recognition using OpenCV |
| 🌤️ Weather | Current weather info for your location |
| 📰 News | Latest news headlines from Google News |
| 📅 Google Calendar | Read & manage calendar events |
| 🔍 Search | Google search & Wikipedia summaries |
| ▶️ YouTube | Play YouTube videos by voice |
| 📧 Email | Send emails via voice command |
| 🖥️ System Control | Shutdown, restart, hibernate, lock, log off |
| 💡 Brightness & Volume | Adjust display brightness and system volume |
| 🔔 Notifications | Windows toast notifications |
| 📸 Screen Record | Record screen with optional mic audio |
| 📌 Wallpaper | Change desktop wallpaper |
| 📝 Notes | Quick note-taking by voice |
| 📊 System Stats | CPU, RAM, disk usage monitoring |
| 🗓️ Holidays | Check public holidays |
| 🗺️ Location | Open maps for any location |

---

## 🗂️ Project Structure

```
Jarvis2.0/
├── Jarvis.py               # Main entry point & core Jarvis class
├── testChatUI.py           # Experimental chat UI
├── functions/
│   ├── __init__.py
│   ├── settings.py         # System settings (power, camera, screen record)
│   ├── progress.py         # Progress tracking
│   ├── coder.py            # Code-related utilities
│   ├── gui.py              # GUI components
│   ├── rec_face.py         # Face recognition module
│   ├── weather.py          # Weather API integration
│   ├── news.py             # News fetching
│   ├── google_calendar.py  # Google Calendar API
│   ├── google_search.py    # Google search
│   ├── wikipedia.py        # Wikipedia summaries
│   ├── youtube_search.py   # YouTube search & playback
│   ├── send_email.py       # Email sending
│   ├── notification.py     # Windows notifications
│   ├── wallpaper.py        # Wallpaper changer
│   ├── note.py             # Note-taking
│   ├── loc.py              # Location/maps
│   ├── find.py             # File finder
│   ├── launch_app.py       # App launcher
│   ├── date_time.py        # Date & time utilities
│   ├── system_stats.py     # System resource stats
│   ├── check_holiday.py    # Holiday checker
│   ├── match.py            # Command matching
│   └── website_open.py     # Website opener
└── data/
    ├── faces/              # Stored face encodings
    ├── HaarCascade/        # OpenCV cascade classifiers
    ├── loginInfo/          # Login credentials (gitignored)
    ├── GUI/                # GUI assets
    └── files/              # Recordings, screenshots, etc.
```

---

## 🔧 Requirements

- Python 3.8+
- Windows OS (some features are Windows-specific)

### Install Dependencies

```bash
pip install -r requirements.txt
```

Key packages:

```
SpeechRecognition
pyttsx3
opencv-python
Pillow
winshell
pywin32
screen-brightness-control
pyautogui
sounddevice
wavio
google-api-python-client
google-auth-oauthlib
requests
wikipedia
pywhatkit
```

---

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Jarvis2.0.git
   cd Jarvis2.0
   ```

2. **Create and activate virtual environment**
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up Google Calendar API** *(optional)*
   - Get OAuth credentials from [Google Cloud Console](https://console.cloud.google.com/)
   - Place `credentials.json` in the project root

5. **Run Jarvis**
   ```bash
   # Voice mode (default)
   python Jarvis.py

   # Text/Input mode (no microphone needed)
   python Jarvis.py --mode input
   ```

---

## 🎙️ Example Voice Commands

```
"Hello"              → Greets you
"What's the time"    → Tells current time
"News"               → Opens Google News
"Where is Paris"     → Opens Google Maps
"Shutdown"           → Shuts down PC in 20s
"Cancel"             → Cancels pending power action
"Open camera"        → Opens Windows Camera
"Empty recycle bin"  → Clears the recycle bin
"Exit"               → Closes Jarvis
```

---

## ⚙️ Configuration

You can configure Jarvis by modifying the constructor parameters in `Jarvis.py`:

```python
jarvis = Jarvis(
    mode="Microphone",   # "Microphone" or "Input"
    speaker=True         # True to enable TTS, None/False to disable
)
```

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

---

## 📄 License

This project is licensed under the MIT License.

---

> Built with ❤️ by Abhay
