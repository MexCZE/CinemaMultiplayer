# Cinema Multiplayer

**Version:** 2.4
**Status:** Stable

A modern web application for real-time synchronized video watching. Built with PHP and WebSockets, featuring a distinct Cyberpunk/Neon user interface. This project allows users to create lobbies, chat, and watch videos together with low-latency synchronization.

## Key Features

### Player & Synchronization
* **Real-time Sync:** Play, Pause, Seek, and video source changes are instantly synchronized across all connected clients via WebSockets.
* **Visual Feedback:** Custom seek animations (±10s) visible to all viewers.
* **Auto-Sync:** New users automatically sync to the current playback time upon joining.
* **Custom UI:** Fully customized HTML5 video player with a neon timeline, volume slider, and fullscreen controls.
* **Reactor Core Loader:** Custom CSS animation for buffering states.

### Room & Admin System
* **Lobby System:** Create public or password-protected rooms.
* **Administrator Control:** The room creator has exclusive rights:
    * Grant or revoke control permissions for other users.
    * Kick users from the room.
    * Change the video URL for everyone.
* **Cinema Mode:** A toggleable feature to hide the chat/sidebar and expand the video player for an immersive experience.

### Design & Interface
* **Cyberpunk Aesthetic:** Dark mode interface with neon accents, grid backgrounds, and scanline effects.
* **System Bar Footer:** A persistent status bar styled like a terminal/OS taskbar.
* **Responsive Design:** Optimized for desktop and adaptable for mobile devices.

## Technology Stack

* **Backend:** PHP 8.0+, MySQL (PDO)
* **WebSocket Server:** Ratchet (PHP Library)
* **Frontend:** HTML5, CSS3 (CSS Variables, Flexbox/Grid), Vanilla JavaScript
* **Assets:** FontAwesome 6 (Icons)

## Using

### 1. Go to cinemamultiplayer.com
That's it.
