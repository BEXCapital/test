# EvoLink.io

Multiplayer .io game with Phaser 3 and Colyseus server.

## Description

EvoLink.io is a multiplayer .io game similar to Snake.io but with EvoLink mechanics:
- Fuse links to create super-monsters
- Temporary chain linking
- 60FPS gameplay
- Support for 100 players
- Mobile optimized

## Tech Stack

- **Client:** Phaser 3 (HTML5 Game Framework)
- **Server:** Colyseus (Real-time multiplayer game server)
- **Deployment:** Vercel (client) + Railway (server)

## Getting Started

```bash
# Install dependencies
npm install

# Run development mode (client + server)
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

## Project Structure

- `/src/client` - Phaser 3 client code
- `/src/server` - Colyseus server code
- `/src/shared` - Shared types and utilities

## License

MIT
