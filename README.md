# MERN WebRTC Video Calling App

This project is a one-to-one video calling application built with the MERN stack, WebRTC, Socket.io, and Simple-Peer.

## Structure
- **Backend:** Node.js/Express server (port 4000)
- **Frontend:** React app in `/client`

## How to Run

### Backend
1. In the root folder, run:
   ```powershell
   npm run dev
   ```
   This starts the backend server with nodemon on port 4000.

### Frontend
2. In a new terminal, navigate to the `client` folder and run:
   ```powershell
   cd client
   npm start
   ```
   This starts the React app on port 3000.

## Features
- One-to-one video calling using WebRTC (Simple-Peer)
- Real-time signaling with Socket.io
- Simple UI for entering/calling user IDs, answering, and ending calls

## References
- Based on: https://medium.com/@dheeraj_gupta/video-calling-mern-application-webrtc-d20b36e0f2c3

---
Replace placeholder assets and environment variables as needed for production use.
