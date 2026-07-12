# Voice Assistant Architecture

## Overview

This project implements a browser-based voice assistant that communicates with a backend using secure authentication and real-time audio streaming.

## Architecture

```text
                   +----------------+
                   |      LLM       |
                   | Finds result   |
                   +-------+--------+
                           |
                           |
+-------------+     +------+------+
|  Browser UI |<--->|   Backend    |<----> Database
+-------------+     +------+------+
      |                    ^
      |                    |
      |                    | WebSocket sideband connection
      | WebRTC             |
      v                    |
+-------------+------------+
|   OpenAI Realtime API    |
+--------------------------+

      |
      v
+----------------+
| STT Deepgram   |
+----------------+
```

## Components

### Browser UI
- User interface for voice interactions.
- Authenticates with the backend using a **JWT Token**.
- Establishes:
  - **WebSocket (WS)** connection with the backend.
  - **WebRTC** connection for real-time audio.
- Can also send audio to **Deepgram STT**.

### Backend
- Handles authentication and business logic.
- Communicates with:
  - Browser UI
  - OpenAI API (via WebSocket)
  - Database
  - LLM service

### OpenAI API
- Receives real-time audio via WebSocket/WebRTC.
- Processes user speech and generates responses.

### LLM
- Performs search and result generation.
- Sends processed results back to the backend.

### Database
- Stores backend data such as:
  - Search results
  - Scores
  - User/session information

### Deepgram STT
- Converts user audio into text.
- The transcribed text is forwarded to the backend for processing.

## Communication Flow

1. User opens the Browser UI.
2. Browser establishes:
   - WebSocket connection.
   - WebRTC connection.
3. User speaks into the browser.
4. Audio is:
   - Streamed to OpenAI for real-time processing.
   - Optionally transcribed by Deepgram STT.
5. Backend communicates with the LLM to retrieve search results.
6. Backend stores relevant information in the Database.
7. Processed response is returned to the Browser UI.

