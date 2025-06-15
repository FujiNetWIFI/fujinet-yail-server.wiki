# YAIL Networking Protocol

This document describes the networking protocol used by the `yail.py` server in the YAIL project. The server acts as an image streaming and AI image generation service, handling multiple clients over TCP sockets.

## Overview

- **Transport:** TCP
- **Port:** Default is `5556`
- **Clients:** Multiple clients supported via threads
- **Protocol:** Simple line-based command protocol (not HTTP)
- **Purpose:** Stream images (from files, camera, online search, or generative AI) to clients in custom binary formats

---

## Connection Lifecycle

1. **Client connects via TCP** to the server on the configured port.
2. **Client sends commands** as plain text (UTF-8, line-delimited).
3. **Server responds** with:
   - Binary image data (in YAIL format)
   - Text responses (with `OK:` or `ERROR:` prefixes)
   - Custom error packets for protocol errors
4. **Connection persists** for multiple requests or until the `quit` command or timeout.

---

## Command Set

Clients interact by sending single-word or space-separated commands. The main commands are:

| Command            | Arguments            | Description                                     |
|--------------------|----------------------|-------------------------------------------------|
| `video`            |                      | Stream video/camera frames                      |
| `search`           | `<terms>`            | Search for images online using DuckDuckGo        |
| `gen`              | `<model> <prompt>`   | Generate an image using the specified AI model   |
| `gen-gemini`       | `<prompt>`           | Generate an image using Gemini                   |
| `files`            |                      | Stream a random image from the loaded files      |
| `next`             |                      | Send the next image in the current mode          |
| `gfx`              | `<mode>`             | Set graphics mode (e.g. 2=G8, 4=G9, 8=G11, 16=VBXE)|
| `openai-config`    | `[param] [value]`    | Change OpenAI generation config (model, size, etc.)|
| `quit`             |                      | Close the connection                             |

**Unrecognized commands** receive a simple ACK or error response.

---

## Example Session

```
Client connects via TCP port 5556
Client: search cats with hats
Server: [binary image data in YAIL format]
Client: next
Server: [next image]
Client: gfx 16
Server: OK: 
Client: files
Server: [random image from files]
Client: quit
Server closes connection
```

---

## Data Formats

### 1. Image Data

- **Format:** Custom binary ("YAIL") format, versioned, with graphics mode and image data or error blocks.
- **Variable:** Graphics mode (8, 9, VBXE, etc.) determines encoding and payload.
- **Palette support** for advanced modes (VBXE).

### 2. Error Packets

- Special binary error packets are sent for protocol errors, with a defined header and error message body.
- **Text errors** (with `ERROR: ` prefix) are also used for simple issues.

### 3. Text Responses

- All non-binary responses are prefixed by `OK:` or `ERROR:`, sent as UTF-8 with `\r\n` endings.

---

## Protocol Details

- **No HTTP**: If an HTTP request is detected (e.g., `GET /`), server replies with HTTP 403 Forbidden and closes the connection.
- **Timeouts**: Idle connections time out after 5 minutes.
- **Multiple commands** can be sent per connection, with persistent session state.

---

## Threading & Concurrency

- Each client handled in a separate thread.
- Shared state (such as camera feed or last prompt) protected by locks.

---

## Network Discovery & Logging

- On startup, the server logs all available network interfaces and suggested IPs for client connections.

---

## Extending the Protocol

- Additional commands and modes can be added by updating the command parsing loop in `handle_client_connection`.

---

## See Also

- `yail_camera.py` and `yail_gen.py` for camera and image generation submodules.
- The main server loop and protocol handler in `yail.py`.

