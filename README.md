# Spark

A desktop AI assistant for Arch Linux (KDE Plasma), powered by your own Gemini API key. Built from an idea and a lot of imagination, with Claude.

## Download

**[spark-ai-x86_64.pkg.tar.zst](https://github.com/hossainsufian/spark-ai/releases/latest/download/spark-ai-x86_64.pkg.tar.zst)** (about 150 MB)

```sh
sudo pacman -U ~/Downloads/spark-ai-x86_64.pkg.tar.zst
```

Open **Spark** from the app menu and paste a Gemini key from <https://aistudio.google.com/apikey>.

## What it does

- Voice and text chat with a character (a robot by default)
- Finds your folders and projects and opens your apps
- Coding agent: writes, runs and debugs code, and builds and flashes ESP32 and Arduino boards
- Agent Town: four agents that work in the background
- Hand gesture control, with your webcam or your phone's camera
- Your World: a globe with earthquakes and events, daily picks and weather
- Permanent memory, notes, to-dos, reminders and your own shortcut commands

## Optional packages

`python-gobject` (hand control), `qt6-tools` (window actions), `spectacle` (screen viewing), `arduino-cli` (boards).

## Privacy

Your key, memory and chats stay in `~/.config/spark` on your computer. What you ask, and the snippets needed to answer it, go to Google's Gemini.

Windows is not available yet.
