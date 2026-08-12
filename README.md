# Real-Time Collaborative Code Editor

A web-based real-time collaborative code editor that allows multiple users to join the same room and edit code together simultaneously.

## Project Overview

The Real-Time Collaborative Code Editor is designed to make collaborative coding easier by allowing multiple users to work on the same code editor in real time.

Users can create or join a room using a unique Room ID. Once connected, users can see other participants in the same room and changes made by one user are synchronized with the other connected users.

## Features

- Real-time collaborative code editing
- Create and join coding rooms
- Unique Room ID for collaboration
- Multiple users can join the same room
- Real-time synchronization using Socket.IO
- Display connected users
- Username-based user identification
- Multiple programming language options
- Multiple editor themes
- Copy Room ID functionality
- Leave room functionality
- Responsive and user-friendly interface

## Technology Stack

### Frontend
- React.js
- JavaScript
- HTML
- CSS
- React Router
- Recoil
- CodeMirror

### Backend
- Node.js
- Express.js
- Socket.IO

### Development Tools
- Visual Studio Code
- Git
- GitHub
- npm

## Project Architecture

The project follows a client-server architecture.

```text
User 1 ─────┐
            │
User 2 ─────┼──> React Frontend ──> Socket.IO ──> Node.js Server
            │                                      │
User 3 ─────┘                                      │
                                                   ▼
                                            Room Management
                                            & Code Synchronization
```


## How It Works

1. A user opens the application.
2. The user creates a new room or joins an existing room using a Room ID.
3. The user enters a username and joins the room.
4. The server manages users connected to each room.
5. Socket.IO provides real-time communication between users.
6. When one user edits the code, the changes are synchronized with other users in the same room.
7. Users can select different programming languages and editor themes.
8. Users can copy the Room ID and share it with other users.
9. A user can leave the room without affecting other users.

## Project Structure

```text
real-time-collaborative-code-editor/
│
├── backend/
│   ├── src/
│   ├── server.js
│   ├── package.json
│   └── package-lock.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── Actions.js
│   │   ├── socket.js
│   │   ├── index.js
│   │   └── index.css
│   ├── package.json
│   └── package-lock.json
│
└── README.md
```
## Installation and Setup
### 1. Clone the Repository
git clone https://github.com/Monisha8939/real-time-collaborative-code-editor.git
### 2. Open the Project
cd real-time-collaborative-code-editor
### 3. Install Backend Dependencies
cd backend
npm install
### 4. Start the Backend Server
node server.js
The backend server runs on:
  http://localhost:5000
### 5. Open a New Terminal
cd frontend
### 6. Install Frontend Dependencies
npm install
### 7. Start the Frontend
npm start
The application will open at:
    http://localhost:3000

## Testing the Collaboration

1. Open the application.
2. Create a new room.
3. Enter your username.
4. Copy the Room ID.
5. Open another browser window or an incognito window.
6. Join using the same Room ID.
7. Enter a different username.
8. Type code in the editor.
9. Verify that the code changes appear for the other connected user.

## My Contribution

* Developed the frontend interface using React.js.
* Implemented the collaborative code editor interface.
* Integrated Socket.IO for real-time communication.
* Implemented room creation and joining functionality.
* Added connected-user display.
* Added programming language selection.
* Added editor theme selection.
* Implemented Room ID copying.
* Tested real-time code synchronization between multiple users.
* Worked on integrating the frontend and backend components.

## Key Outcome

The project successfully demonstrates real-time collaborative coding, allowing multiple users to join the same room and edit code simultaneously with synchronized updates.

## Future Enhancements

* User authentication
* Persistent code storage
* Code execution and output
* File and folder management
* Integrated chat
* Cursor and selection sharing
* Improved conflict resolution
* Cloud deployment
* Database integration

