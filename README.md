# jarvis-ai-agent
Voice-enabled personal AI agent built with Base44 for command routing, focus tracking, and 2027 goals.
# J.A.R.V.I.S. — Personal AI Agent

A voice-enabled personal AI assistant built with **Base44** for task execution, focus tracking, and 2027 goal management.

🔗 **Live Demo:** https://jarvis-core-sly-link.base44.app

## Features
- **Command & Search Routing:** Opens YouTube, Spotify, Google Search, GitHub, Gmail, Drive, LinkedIn, Instagram, and more from typed or spoken commands.
- **Voice Interaction:** Hands-free Voice Loop and Voice Reply (text-to-speech).
- **Action Execution Log:** Tracks every command step in real time.
- **Focus Timer & 2027 Goals:** Built-in Pomodoro timer and goal tracker.

## Recent Updates
- **Jan 2, 2027 — Voice Loop Echo Fix:** Paused `SpeechRecognition` during `SpeechSynthesis` playback and added echo filtering so J.A.R.V.I.S. no longer triggers commands on its own spoken replies.

- **Jan 2, 2027 — Multi-User Personalization & Data Isolation:** Removed hardcoded developer names so J.A.R.V.I.S. dynamically greets each signed-in Google account by their own name, and scoped goals, chat history, and action logs strictly per user.
