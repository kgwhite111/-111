# AGENTS.md

Welcome! This document outlines the architectural decisions and layout details of the Real-Time P2P Multiplayer Gomoku project. Use this context to understand and build upon the existing codebase.

## Project Structure

This project is fully self-contained within a single entrypoint for simplicity and zero-overhead loading:
- `/index.html`: Contains all presentation structure (HTML5), styles (CSS3), and P2P logic (JS/PeerJS).
- `/README.md`: Quickstart instructions and technology stack.
- `/AGENTS.md`: Technical and architectural instructions (this file).

## Architecture Details

- **P2P Orchestration:** The WebRTC handshake is handled via PeerJS (`https://cdnjs.cloudflare.com/ajax/libs/peerjs/1.5.5/peerjs.min.js`).
- **Connection Modes:**
  - **Host (Black):** Initiated when no query param `room` exists. It generates a room ID and waits for connections.
  - **Challenger (White):** Initiated when the URL contains `?room=id`. It automatically dials the room ID.
- **State Management:**
  - `board`: A 2D array of size 15x15 initialized with `0` (empty), `1` (Black/Host), and `2` (White/Challenger).
  - `currentTurn`: Alternating variable tracking who is allowed to click next.
- **Communication Protocol:**
  - Dynamic communication uses JSON-serialized actions:
    - `{ type: 'MOVE', x: number, y: number, piece: number }` to sync piece placements.
    - `{ type: 'RESTART' }` to sync game resets.

## Styling & Board Layout

- Responsive sizing is achieved using `aspect-ratio: 1 / 1` and `max-width: 500px` on the board container.
- Cells are laid out using a 15x15 CSS Grid, utilizing absolute-positioned pseudo-elements (`::before`/`::after`) to draw grid lines while avoiding high-overhead nested elements.
- Game pieces animate on drop via standard CSS transforms.
