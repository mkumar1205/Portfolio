<div align="center">

# Manya Kumar

### Backend Engineering · Full-Stack Development · Cybersecurity

A portfolio showcasing my engineering projects, technical skills, achievements, and journey as a Computer Science undergraduate.

[![Live Portfolio](https://img.shields.io/badge/Live_Portfolio-Visit_Website-8B5CF6?style=for-the-badge&logo=vercel&logoColor=white)](https://manya-kumar.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mkumar1205/)
[![Resume](https://img.shields.io/badge/Resume-View_PDF-22C55E?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://manya-kumar.vercel.app/resume)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

</div>

---

## About Me

I'm **Manya Kumar**, a Computer Science and Engineering undergraduate specializing in Cyber Security, based in Bangalore, India.

My interests lie in backend engineering, distributed systems and real-time communication.

I enjoy exploring how systems behave under load, building applications that handle concurrent connections, and developing tools that make complex engineering problems easier to solve.

I'm also an active contributor at **Point Blank**, a student technical club where I contribute to web development and collaborative engineering initiatives.

## Live Website

**[https://manya-kumar.vercel.app](https://manya-kumar.vercel.app/)**

---

## Featured Projects

### 01. Lang2Sim

**Natural Language to Robot Simulation**

An AI-powered simulation platform that converts natural language instructions into executable Gazebo environments and autonomous robot navigation missions.

- Procedural simulation world generation.
- Zero-SLAM occupancy grid generation.
- ROS 2 and Nav2 integration.
- Dynamic obstacle injection and environmental stress testing.
- Navigation performance benchmarking.

**Tech Stack:** Python, ROS 2, Gazebo, Nav2, Docker, Shapely, NumPy, FastMCP

[Repository](https://github.com/mkumar1205/Lang2Sim)

### 02. PhishGuard

**Phishing Detection and Security Analysis Platform**

A full-stack cybersecurity application designed to identify suspicious URLs and provide understandable phishing risk assessments.

- Domain age and typosquatting detection.
- Isolated browser-based security analysis.
- AI-assisted threat explanations.
- English and Hindi risk assessments.
- Risk scoring from 0 to 100.

**Tech Stack:** Python, FastAPI, Playwright, Docker, mitmproxy, Llama

[Repository](https://github.com/mkumar1205/PhishGuard)

### 03. Load Tester

**WebSocket Load Testing and Performance Benchmarking**

A command-line tool for evaluating WebSocket server performance under concurrent connections.

- Concurrent WebSocket connection simulation.
- Real-time throughput monitoring.
- Average, p50, p95, and p99 latency measurements.
- Timeout tracking and performance analysis.

**Tech Stack:** JavaScript, Node.js, WebSockets, Streams

[Repository](https://github.com/mkumar1205/Load-Tester)

### 04. Convo

**Real-Time Messaging Application**

A full-stack instant messaging application with persistent conversations and authenticated communication.

- Real-time messaging using Socket.IO.
- JWT-based authentication and authorization.
- Password hashing using bcrypt.
- Persistent message storage.
- Room-based communication.

**Tech Stack:** JavaScript, Node.js, Express.js, Socket.IO, MongoDB, JWT

[Repository](https://github.com/mkumar1205/Convo)

---

## Portfolio Tech Stack

| Category | Technologies |
|----------|-------------|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Backend | Node.js, Express.js |
| Email Service | Nodemailer, Gmail SMTP |
| Configuration | dotenv |
| Middleware | CORS |
| Client Storage | Local Storage |
| Typography | Inter, JetBrains Mono |
| Deployment | Vercel |
| Version Control | Git, GitHub |

The portfolio uses vanilla JavaScript and a lightweight Express server, with no frontend framework or separate build step required.

---

## Project Structure

```text
Portfolio/
│
├── public/
│   ├── css/
│   │   └── style.css                 # Styling, themes and responsive layouts
│   │
│   ├── images/                       # Profile images and visual assets
│   │   └── profile.jpg
│   │
│   ├── index.html                    # Main portfolio page
│   ├── resume.html                   # Dedicated resume viewer
│   ├── script.js                     # Frontend interactions and form handling
│   ├── Manya_Kumar_Resume.pdf        # Primary downloadable resume
│   └── resume.pdf                    # Additional resume asset
│
├── data/                             # Generated during local form submissions
│   └── messages.json                 # Local contact message backup
│
├── server.js                         # Express server and API routes
├── package.json                      # Dependencies and npm scripts
├── package-lock.json                 # Locked dependency versions
├── vercel.json                       # Vercel deployment configuration
├── .env.example                      # Environment variable template
├── .gitignore                        # Ignored files and directories
├── LICENSE                           # MIT License
└── README.md                         # Project documentation
```

---

## Getting Started

Follow these steps to run the portfolio locally.

### Prerequisites

- Node.js 18 or newer
- npm
- Git
- A modern web browser

### 1. Clone the Repository

```bash
git clone https://github.com/mkumar1205/Portfolio.git
cd Portfolio
```

### 2. Install Dependencies

```bash
npm ci
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory using `.env.example` as a reference.

For Linux and macOS:

```bash
cp .env.example .env
```

For Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure the following variables:

```env
PORT=8080

EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_google_app_password
CONTACT_RECIPIENT=your_email@gmail.com
```

| Variable | Description |
|----------|-------------|
| `PORT` | Local server port |
| `EMAIL_USER` | Gmail account used to send emails |
| `EMAIL_PASS` | Google App Password for authentication |
| `CONTACT_RECIPIENT` | Email address that receives contact inquiries |

> **Note:** Email credentials are optional for local development. Leave `EMAIL_PASS` empty to use the email fallback. Never commit your `.env` file or expose credentials publicly.

### 4. Start the Development Server

```bash
npm start
```

The server should start with the following message:

```text
Server running on port 8080
```

### 5. Open the Portfolio

Navigate to:

```text
http://localhost:8080
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Serves the portfolio homepage |
| `GET` | `/resume` | Displays the dedicated resume viewer |
| `GET` | `/health` | Checks server availability |
| `POST` | `/send` | Processes contact form submissions |

### Health Check

```bash
curl http://localhost:8080/health
```

Expected response:

```text
ok
```

### Contact Form Request

```http
POST /send
Content-Type: application/json
```

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "message": "I would like to discuss a project opportunity."
}
```

The server validates the required fields, attempts to save a backup, and sends the message through Gmail SMTP when configured.

If SMTP delivery is unavailable, the frontend opens a prefilled email so the visitor can send it manually.

---

## Deployment

The portfolio is deployed using **Vercel**.

### Deploy Your Own Instance

1. Fork this repository.
2. Sign in to [Vercel](https://vercel.com/).
3. Import the repository as a new project.
4. Configure the required email environment variables.
5. Click **Deploy**.

The existing `vercel.json` configuration handles static assets and Express server routing.

> Vercel uses temporary filesystem storage for contact message backups. Use a persistent database or external storage service if permanent message retention is required.

---

## Achievements

- 🏆 **First Prize : Hackman V10**
- 🎓 **Grace Hopper Celebration India (GHCI) Scholar 2027**
- 💻 **Contributor & Web Developer : Point Blank**

---

## Connect With Me

I'm interested in collaborating on backend engineering, distributed systems, and innovative open-source projects.

| Platform | Link |
|----------|------|
| Portfolio | [manya-kumar.vercel.app](https://manya-kumar.vercel.app/) |
| GitHub | [@mkumar1205](https://github.com/mkumar1205) |
| LinkedIn | [Manya Kumar](https://www.linkedin.com/in/mkumar1205/) |
| Email | [manyakumar1205@gmail.com](mailto:manyakumar1205@gmail.com) |
| Resume | [View Resume](https://manya-kumar.vercel.app/resume) |

---

## License

This project is licensed under the [MIT License](LICENSE).

---

<div align="center">

**Designed & Developed by Manya Kumar**

*Engineering systems that scale. Building ideas that matter.*

⭐ If you find this portfolio helpful, consider starring the repository!

</div>
