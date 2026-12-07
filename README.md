# WatchSync

**Watch together. Stay in sync.**

WatchSync is a real-time video-watching application that lets people watch videos together and communicate through an integrated chat experience.

Create a room, invite your friends, and enjoy synchronized video playback without having to coordinate playback manually.

<p align="center">
  <a href="https://watchsync.onrender.com">Live Demo</a> ·
  <a href="https://github.com/Pratham-0x/WatchSync/issues">Report a Bug</a> ·
  <a href="https://github.com/Pratham-0x/WatchSync">Source Code</a>
</p>

---

## Features

- **Synchronized Playback** — Keep video playback coordinated between participants.
- **Watch Rooms** — Create rooms and invite others to join.
- **Real-time Chat** — Communicate with other participants while watching.
- **Real-time Communication** — Socket.IO enables communication between connected clients.
- **Centralized Server Architecture** — A single Node.js application serves the frontend and manages real-time interactions.

---

## Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Pratham-0x/WatchSync.git

cd WatchSync
```

### 2. Install dependencies

Install the project dependencies from the root directory:

```bash
npm install
```

### 3. Configure environment variables

If your local configuration requires environment variables, create a `.env` file in the project root and configure the required values.

Refer to the server configuration for the exact environment variables.

### 4. Start the application

Start the development server:

```bash
npm run dev
```

Open the local URL printed in your terminal to access WatchSync.

> The installation and startup commands should be checked against the current `package.json` before release.

---

## How It Works

WatchSync follows a centralized client-server architecture. The Node.js server serves the static frontend and coordinates real-time communication between connected users through Socket.IO.

### Architecture

```mermaid
flowchart TD
    A[User opens WatchSync] --> B[public/index.html]

    B --> C[main.js]
    C --> D[Name Registration]

    B --> E[controls.js]
    B --> F[script.js]

    D --> G[Socket.IO Connection]
    E --> F
    F <--> G

    G <--> H[index.js - Node.js Server]

    H --> I[Static Asset Serving]
    H --> J[Socket Event Coordination]
    H --> K[Current Playback State]

    J <--> L[Connected Clients]
    K --> J
    L --> M[Playback Synchronization and Chat]
```

### Client-side

The browser handles the watch interface, user registration, playback controls, and real-time interactions.

| File | Responsibility |
|---|---|
| `public/index.html` | Main watch interface |
| `public/scripts/main.js` | User name registration |
| `public/scripts/controls.js` | Playback controls |
| `public/scripts/script.js` | Playback synchronization and chat client |

### Server-side

The root `index.js` handles the server-side responsibilities:

- Serving static frontend assets.
- Managing Socket.IO connections and events.
- Coordinating real-time communication.
- Maintaining current playback state.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| Server framework | Express.js |
| Real-time communication | Socket.IO |
| Frontend | HTML, CSS, JavaScript |
| Deployment | Render |

---

## Project Structure

```text
WatchSync/
│
├── public/
│   ├── index.html
│   │
│   ├── scripts/
│   │   ├── main.js
│   │   ├── controls.js
│   │   └── script.js
│   │
│   └── ... (static assets)
│
├── index.js
├── package.json
├── package-lock.json
├── README.md
└── ...
```

**Note:** The frontend is served directly from the `public/` directory by the Node.js server. There are no separate frontend and backend applications to install or run.

---

## Screenshots

Visual demonstrations of WatchSync will be added here.

| Interface | Preview |
|---|---|
| Landing Page | Coming soon |
| Watch Room | Coming soon |
| Real-time Chat | Coming soon |

---

## Deployment

WatchSync is deployed on Render.

Try the application:

**[Open WatchSync](https://watchsync.onrender.com)**

---

## Contributing

Contributions, suggestions, and bug reports are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Test your implementation.
5. Submit a pull request.

For significant changes, consider opening an issue first to discuss your proposal.

---

## Author

**Pratham**

Developer and creator of WatchSync.

- GitHub: [@Pratham-0x](https://github.com/Pratham-0x)

---

## License

See the [LICENSE](LICENSE) file for licensing information.
