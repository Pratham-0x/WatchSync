# 🎬 WatchSync

### Watch together. Stay in sync.

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge](https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge)" alt="Project Status"/>
&#x20; \<img src="[https://img.shields.io/badge/Node.js-Runtime-339933?style=for-the-badge&logo=node.js&logoColor=white](https://img.shields.io/badge/Node.js-Runtime-339933?style=for-the-badge\&logo=node.js\&logoColor=white)" alt="Node.js"/>
&#x20; \<img src="[https://img.shields.io/badge/Socket.IO-Real--time-black?style=for-the-badge&logo=socket.io](https://img.shields.io/badge/Socket.IO-Real--time-black?style=for-the-badge\&logo=socket.io)" alt="Socket.IO"/>
&#x20; \<img src="[https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)" alt="JavaScript"/>
\</p>

\<p align="center">   \<b>A real-time synchronized video-watching experience with integrated chat.\</b>   \<br/>   Watch the same video with others, stay synchronized, and communicate in real time. \</p>

\<p align="center">   \<a href="[https://watchsync.onrender.com](https://watchsync.onrender.com)">\<strong>🚀 Live Demo\</strong>\</a>   \&nbsp; • \&nbsp;   \<a href="#-getting-started">Get Started\</a>   \&nbsp; • \&nbsp;   \<a href="#-contributing">Contribute\</a> \</p>

---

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

## 🖥️ Preview

\<p align="center">   \<i>Screenshots and gameplay-style demonstrations coming soon.\</i> \</p>

\<!-- Replace these placeholders with actual screenshots.  \<p align="center">   \<img src="docs/images/watchsync-preview\.png" width="85%" alt="WatchSync interface"/> \</p>  -->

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

\<p>   \<img src="[https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white](https://img.shields.io/badge/Node.js-339933?style=flat-square\&logo=node.js\&logoColor=white)"/>   \<img src="[https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white](https://img.shields.io/badge/Express.js-000000?style=flat-square\&logo=express\&logoColor=white)"/>   \<img src="[https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socket.io&logoColor=white](https://img.shields.io/badge/Socket.IO-010101?style=flat-square\&logo=socket.io\&logoColor=white)"/>   \<img src="[https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white](https://img.shields.io/badge/HTML5-E34F26?style=flat-square\&logo=html5\&logoColor=white)"/>   \<img src="[https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white](https://img.shields.io/badge/CSS3-1572B6?style=flat-square\&logo=css3\&logoColor=white)"/>   \<img src="[https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square\&logo=javascript\&logoColor=black)"/> \</p>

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

\<p align="center">
&#x20; \<a href="[https://watchsync.onrender.com](https://watchsync.onrender.com)">
&#x20;   \<img src="[https://img.shields.io/badge/TRY%20WATCHSYNC-Live%20Demo-46A758?style=for-the-badge](https://img.shields.io/badge/TRY%20WATCHSYNC-Live%20Demo-46A758?style=for-the-badge)" alt="Try WatchSync"/>
&#x20; \</a>
\</p>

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

\<p>
&#x20; \<a href="[https://github.com/Pratham-0x](https://github.com/Pratham-0x)">
&#x20;   \<img src="[https://img.shields.io/badge/GitHub-Pratham--0x-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-Pratham--0x-181717?style=for-the-badge\&logo=github)" alt="GitHub Profile"/>
&#x20; \</a>
\</p>

---

## 📄 License

See the [LICENSE](LICENSE) file for licensing information.

---

\<p align="center">
&#x20; \<b>Made with ❤️ by Pratham\</b>
&#x20; \<br/>
&#x20; \<sub>Watch together. Stay in sync.\</sub>
\</p>
