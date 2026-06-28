# Real-Time P2P Multiplayer Gomoku (五子棋)

A serverless, real-time P2P (Peer-to-Peer) Gomoku game designed for two players. It leverages PeerJS to connect players directly from their browsers, eliminating the need for a game server.

## Features

- **P2P Connection:** Powered by PeerJS, establishing a direct connection between the host (Black piece) and the challenger (White piece).
- **Responsive Web Design:** Beautifully optimized layout for both mobile phones and desktop computers.
- **Intuitive Status Control:** Interactive prompt notifications and real-time multiplayer states.
- **Dynamic Invitation:** Generation of a unique invite URL containing the host's room ID.
- **Interactive Gameplay:** Instant cell click responsiveness, animated drop effects, win/loss evaluation, and game restarting capability.

## Key Technologies

- **HTML5 & CSS3:** Structured layout with CSS Grid, Flexbox, custom animations, and responsive queries.
- **JavaScript (ES6):** Dynamic DOM rendering and lightweight state-management.
- **PeerJS:** WebRTC-based library for secure, serverless peer connections.

## How to Run Locally

Since this project consists of a single `index.html` file, running it is exceptionally easy:

1. **Serve the project:** You can open `index.html` directly in a browser, or run a local server to simulate hosting:
   ```bash
   npx serve .
   ```
2. **Access the game:** Open `http://localhost:3000` (or the port specified by your local server).
3. **Invite a friend:** 
   - Click **🔗 复制邀请链接** (Copy Invite Link) to copy the invitation URL with your unique room ID.
   - Send the link to a friend. Once they open it, the P2P connection will be established, and you can play together!
