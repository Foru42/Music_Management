# Musika — Music Management Platform

Musika is a music management application built with **Java and Spring Boot**, featuring a separate frontend and backend. The platform allows users to manage a music catalog, authenticate securely, and convert YouTube audio into MP3 files.

Beyond basic music management, Musika includes role-based access control, user administration, account protection mechanisms, and an administrative dashboard for managing songs and users.

## Technologies

- **Java** — Main programming language.
- **Spring Boot** — Backend application framework.
- **Spring MVC** — Web controllers and request handling.
- **Spring Security** — Application security and access control.
- **JWT (JSON Web Tokens)** — Token-based authentication.
- **REST API** — Communication between the frontend and backend.
- **Thymeleaf** — Server-side frontend rendering.
- **yt-dlp** — Audio extraction from YouTube.
- **FFmpeg** — Audio conversion to MP3.
- **Maven** — Dependency management and project build.
- **Apache Tomcat** — Application deployment.

## Features

### Music Management

- Add new songs to the music catalog.
- Browse and view registered songs.
- Edit existing song information.
- Delete songs from the catalog.
- Associate songs with their respective users.
- Filter songs by user, musical style, duration, and report status through the administration panel.

### User Management

- User registration and login.
- User profile information management.
- View and search for registered users.
- Update user information and roles.
- Ban and unban users.
- Prevent administrators from banning themselves or other administrators through the administration interface.

### Authentication and Security

- JWT-based authentication.
- Role-based access control.
- Different permissions for administrators and regular users.
- Protection against repeated failed login attempts.
- Automatic account blocking after three failed password attempts.
- Different access restrictions for blocked and banned accounts.
- Session management on the frontend and token-based communication with the backend.

### YouTube to MP3 Converter

- Convert supported YouTube URLs into MP3 files.
- Extract audio using `yt-dlp`.
- Process audio with FFmpeg.
- Return the generated MP3 file as a downloadable response.
- Generate temporary files and remove them after processing.

## Architecture

Musika follows a separated frontend/backend architecture.

```text
                    ┌────────────────────────┐
                    │       Frontend         │
                    │ Spring Boot + Thymeleaf│
                    └───────────┬────────────┘
                                │
                         REST API + JWT
                                │
                    ┌───────────▼────────────┐
                    │        Backend        │
                    │      Spring Boot      │
                    │                       │
                    │  Controllers          │
                    │  Services              │
                    │  Models                │
                    │  Security and JWT      │
                    └───────────┬────────────┘
                                │
                 ┌──────────────┴──────────────┐
                 │                             │
        ┌────────▼────────┐          ┌─────────▼────────┐
        │ Music Management│          │ YouTube to MP3   │
        │ Users and Songs │          │ yt-dlp + FFmpeg │
        └─────────────────┘          └──────────────────┘
```

The frontend handles the user interface and communicates with the backend through HTTP requests. The backend exposes REST endpoints, applies business logic, manages authentication, and processes music conversion requests.

## Login and Account Protection

The login system validates user credentials and generates a JWT after successful authentication.

The application distinguishes between different account states, including:

- **Administrator:** Access to administrative functionality.
- **Regular user:** Access according to the user's assigned permissions.
- **Blocked user:** Restricted access after repeated failed login attempts.
- **Banned user:** Access denied until the account is unbanned.

After three consecutive failed password attempts, the account is automatically blocked. Administrators can manage user bans and restore access through the administration panel.

## Installation and Setup

### Prerequisites

- Java Development Kit compatible with the project's configuration.
- Maven.
- An IDE such as IntelliJ IDEA or Eclipse.
- FFmpeg installed and accessible to the backend.
- `yt-dlp` installed and executable by the backend.
- A configured database, if required by the project's application configuration.

### 1. Clone the repository

```bash
git clone REPOSITORY_URL
```

### 2. Open the project

Open the frontend and backend modules in your IDE, or open the project structure defined by the repository.

### 3. Configure the backend

Update the application's configuration with the appropriate values for the database, API routes, JWT settings, and the executable paths for `yt-dlp` and FFmpeg.

Make sure that the frontend's backend URL points to the correct address and port.

### 4. Start the backend

Run the Spring Boot backend from your IDE or build it with Maven:

```bash
mvn clean package
```

### 5. Start the frontend

Configure the frontend to communicate with the running backend, then launch the frontend application.

### 6. Open Musika

Access the frontend using the configured host and port in your browser.

> **Note:** Exact database settings, ports, environment variables, and deployment instructions depend on the configuration files included in the repository.

## Project Structure

The application is divided into two main components:

### Backend

Responsible for the REST API, business logic, authentication, user and song management, and MP3 conversion.

```text
backend/
├── controller/
├── model/
├── service/
└── security/
```

### Frontend

Responsible for rendering the web interface, managing user sessions, and communicating with the backend API.

```text
front/
├── controller/
├── model/
├── service/
└── templates/
```

*The structure above is a simplified overview; actual package and directory names may differ.*

## Project Goals

Musika was developed to put several backend and full-stack development concepts into practice, including:

- Designing and consuming REST APIs.
- Separating frontend and backend responsibilities.
- Implementing JWT authentication and role-based authorization.
- Managing users, permissions, and account states.
- Building CRUD functionality for a music catalog.
- Integrating external command-line tools into a Spring Boot application.
- Processing audio files and returning them through HTTP responses.
- Deploying Java applications to an application server.

## 👨‍💻 Author

Personal full-stack development project built with Java, Spring Boot, and related technologies.
