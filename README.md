# ft_transcendence

This project is a full-stack web application that implements a real-time multiplayer Pong game, along with a chat system and user authentication.

## Features

- **User Authentication:** Secure user registration and login.
- **Real-time Pong:** Play Pong with other users in real-time.
- **Chat:** A fully functional chat system with public and private channels.
- **Friends List:** Add and manage your friends.
- **User Profiles:** View user profiles and game history.

## Tech Stack

- **Frontend:** Vue.js, TypeScript, Vite
- **Backend:** Node.js, Fastify
- **Database:** SQLite
- **WebSockets:** Node.js, ws
- **Reverse Proxy:** Nginx

## Getting Started

### Prerequisites

- Docker
- Docker Compose

### Installation

1. **Clone the repository:**
   ```sh
   git clone https://github.com/your_username/your_project.git
   ```
2. **Navigate to the project directory:**
   ```sh
   cd your_project
   ```
3. **Build and run the Docker containers:**
   ```sh
   docker-compose up --build
   ```
4. **Access the application:**
   Open your web browser and navigate to `http://localhost:8080`.

## Project Structure

The project is organized into several services, each with its own directory:

```
.
├── backend         # Handles the application's core logic and API
├── database        # Manages the SQLite database
├── frontend        # The Vue.js user interface
├── nginx           # Nginx reverse proxy for routing traffic
├── websocket       # WebSocket server for real-time communication
├── docker-compose.yml # Orchestrates the services
└── README.md       # This file
```