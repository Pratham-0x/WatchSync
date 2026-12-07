<h1 align="center">Welcome to watchsync 👋</h1>
<p>
  <img alt="Version" src="https://img.shields.io/badge/version-0.0.0-blue.svg?cacheSeconds=2592000" />
  <a href="https://github.com/Pratham-0x/WatchSync#readme" target="_blank">
    <img alt="Documentation" src="https://img.shields.io/badge/documentation-yes-brightgreen.svg" />
  </a>
  <a href="https://github.com/Pratham-0x/WatchSync/graphs/commit-activity" target="_blank">
    <img alt="Maintenance" src="https://img.shields.io/badge/Maintained%3F-yes-green.svg" />
  </a>
  <a href="https://github.com/lifeofpratham/WatchSync/blob/master/LICENSE" target="_blank">
    <img alt="License: MIT" src="https://img.shields.io/github/license/Pratham-0x/watchsync" />
  </a>
</p>

> Real-time synchronized video watching app <h1 align=&#34;center&#34;>Welcome to WatchSync 👋</h1> <p>   <a href=&#34;https://www.npmjs.com/package/my-project&#34; target=&#34;_blank&#34;>     <img alt=&#34;Version&#34; src=&#34;https://img.shields.io/npm/v/my-project.svg&#34;>   </a> </p>

### 🏠 [Homepage](https://github.com/Pratham-0x/WatchSync#readme)

### ✨ [Demo](https://watchsync.onrender.com)

## Install

```sh
npm install
```

## Usage

```sh
npm start
```

## Author

👤 **Pratham**

* Github: [@Pratham-0x](https://github.com/Pratham-0x)

## 🤝 Contributing

Contributions, issues and feature requests are welcome!<br />Feel free to check [issues page](https://github.com/Pratham-0x/WatchSync/issues). You can also take a look at the [contributing guide](https://github.com/Pratham-0x/WatchSync/blob/master/CONTRIBUTING.md).

## Show your support

Give a ⭐️ if this project helped you!

## 📝 License

Copyright © 2025 [Pratham](https://github.com/Pratham-0x).<br />
This project is [MIT](https://github.com/Pratham-0x/WatchSync/blob/master/LICENSE) licensed.

***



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
- **Real-time Communication** — Socket.IO handles communication between connected clients.
- **Full-stack Architecture** — Separate frontend and backend applications.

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

Install dependencies for the frontend and backend separately.

```bash
cd frontend
npm install

cd ../backend
npm install
```

### 3. Configure environment variables

Create the required `.env` files for your frontend and backend.

Refer to the environment configuration in the respective project directories.

### 4. Start the application

Run the frontend and backend development servers in separate terminals using their respective development scripts.

```bash
npm run dev
```

> Note: The exact directory names, environment variables, and startup commands should be verified against the current repository configuration.

---

## How It Works

WatchSync uses a client-server architecture.

```text
                 ┌──────────────────┐
                 │      Users       │
                 └────────┬─────────┘
                          │
                 ┌────────▼─────────┐
                 │     Frontend     │
                 │   Vite + UI      │
                 └────────┬─────────┘
                          │
                    Socket.IO
                          │
                 ┌────────▼─────────┐
                 │     Backend     │
                 │  Node.js        │
                 │  Express        │
                 └────────┬─────────┘
                          │
                 Real-time events
                          │
                 ┌────────▼─────────┐
                 │ Connected Users  │
                 └──────────────────┘
```

The backend coordinates real-time communication between participants, allowing shared watching sessions and chat interactions.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vue / Vite |
| Backend | Node.js |
| Server framework | Express.js |
| Real-time communication | Socket.IO |
| Deployment | Vercel / Render |

---

## Project Structure

```text
WatchSync/
├── frontend/
│   └── ...
│
├── backend/
│   └── ...
│
└── README.md
```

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

WatchSync has been deployed using:

- **Frontend:** Vercel
- **Backend:** Render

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
