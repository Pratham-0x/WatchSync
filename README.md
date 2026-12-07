# 🎬 WatchSync

### Watch together. Stay in sync.

WatchSync is a real-time video-watching application that lets people watch videos together and communicate through an integrated chat experience.

Create a room, invite your friends, and enjoy synchronized video playback without having to coordinate playback manually.

<p align="center">
  <a href="https://watchsync.onrender.com">Live Demo</a> ·
  <a href="https://github.com/Pratham-0x/WatchSync/issues">Report a Bug</a> ·
  <a href="https://github.com/Pratham-0x/WatchSync">Source Code</a>
</p>

## ✨ Overview

WatchSync is a real-time video-watching application built around synchronized playback and live communication.

It allows multiple connected users to watch a shared video while keeping playback coordinated through real-time events. An integrated chat interface makes it possible to communicate without leaving the watching experience.

The application currently serves a single static video, `video.mp4`, from its public directory.

## ⚡ Features

| Feature                  | Description                                         |
| ------------------------ | --------------------------------------------------- |
| 🎥 Synchronized Playback | Coordinate video playback across connected clients. |
| 💬 Real-time Chat        | Exchange messages while watching.                   |
| 👤 Name Registration     | Register a display name before interacting.         |
| ⚡ Live Communication     | Socket.IO handles real-time client-server events.   |
| 📺 Shared Video          | Watch a common video served by the application.     |

---

## 🏗️ Architecture

WatchSync follows a centralized client-server architecture.

A single Node.js application serves the browser interface and handles real-time communication through Socket.IO.

```mermaid
flowchart TD
    A[Browser] --> B[public/index.html]

    B --> C[main.js - Name Registration]
    B --> D[controls.js - Playback Controls]
    B --> E[script.js - Sync and Chat]

    C --> F[Socket.IO Client]
    D --> F
    E --> F

    F <--> G[index.js - Node.js Server]

    G --> H[Static Asset Serving]
    G --> I[Socket Event Coordination]
    G --> J[Playback State]

    I <--> K[Connected Clients]
    J --> I

    K --> L[Synchronized Playback]
    K --> M[Real-time Chat]
```

### How it works

1. A user opens the WatchSync interface.
2. The client registers the user's display name.
3. The browser establishes a Socket.IO connection with the server.
4. Users interact with the shared video through playback controls.
5. Playback-related events are communicated through the server.
6. Connected clients receive updates to coordinate their playback.
7. Chat messages are exchanged through real-time events.

---

## 🛠️ Tech Stack


| Technology | Purpose                               |
| ---------- | ------------------------------------- |
| Node.js    | Server-side JavaScript runtime        |
| Express.js | HTTP server and static asset serving  |
| Socket.IO  | Real-time bidirectional communication |
| HTML       | Application structure                 |
| CSS        | Interface styling                     |
| JavaScript | Client-side functionality             |

---

## 🚀 Getting Started

Want to run WatchSync locally? Follow these steps.

### Prerequisites

- [Node.js](https://nodejs.org/)
- npm
- [Git](https://git-scm.com/)

### 1. Clone the repository

```bash
git clone https://github.com/Pratham-0x/WatchSync.git

cd WatchSync
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the application

```bash
npm start
```

Open the local address configured by the server in your browser.

> **Development tip:** Check `package.json` for the available npm scripts if your local setup uses a different startup command.

---

## 📁 Project Structure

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
│   └── video.mp4
│
├── index.js
├── package.json
├── package-lock.json
└── README.md
```

### Important files

| File                         | Responsibility                                                                                |
| ---------------------------- | --------------------------------------------------------------------------------------------- |
| `index.js`                   | Server initialization, static asset serving, Socket.IO event coordination and playback state. |
| `public/index.html`          | Main application interface.                                                                   |
| `public/scripts/main.js`     | User name registration.                                                                       |
| `public/scripts/controls.js` | Video playback controls.                                                                      |
| `public/scripts/script.js`   | Synchronization and chat client.                                                              |
| `public/video.mp4`           | Shared video served to connected users.                                                       |

---

## 📌 Current Limitations

WatchSync is actively evolving. Its current implementation focuses on the fundamentals of synchronized playback and real-time communication.

- Only one static video (`video.mp4`) is currently available.
- Dynamic video selection is not implemented.
- Room creation and room management are not implemented.
- The application currently focuses on a shared watching experience rather than independent watch sessions.

---

## 🗺️ Roadmap

Potential future improvements:

- [ ] Dynamic video selection.
- [ ] Room creation and management.
- [ ] Private watch sessions.
- [ ] Improved synchronization and reconnection handling.
- [ ] Enhanced chat experience.
- [ ] Better mobile responsiveness.

---

## 🌐 Deployment

WatchSync is deployed on [Render](https://render.com/).

[**Open WatchSync →**](https://watchsync.onrender.com)

---

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome!

1. Fork the repository.
2. Create a new branch for your changes.
3. Implement and test your changes.
4. Commit your work.
5. Open a pull request.

For major changes, please open an issue first to discuss your ideas.

---

## 👨‍💻 Author

**Pratham**

Developer and creator of WatchSync.

---

## 📄 License

See the [LICENSE](LICENSE) file for licensing information.

---

<p align="center">
&#x20; <b>Made with ❤️ by Pratham</b>
&#x20; <br/>
&#x20; <sub>Watch together. Stay in sync.</sub>
</p>
