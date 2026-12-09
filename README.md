Portrait Portal

A full-stack web application for managing custom portrait commissions. Clients browse a public portfolio, create an account, submit commission requests with reference photos, and follow their commission's progress in real time.

Former live site: https://startup.portraitportal.me

Built for BYU CS 260 (Web Programming), Fall 2025.

Features
Public portfolio gallery that anyone can browse without logging in
Account system with registration, login, and logout; passwords hashed with bcrypt and sessions tracked with secure token cookies
Commission requests with a detailed specification form and reference photo attachments
Client dashboard listing each user's commissions and their status
Real-time updates over WebSockets when a commission's progress changes or a new message arrives
Color palette suggestions from the Colormind API to help clients choose a color scheme
Tech stack
Layer	Tools
Front end	React 19, React Router, React Bootstrap, Vite
Back end	Node.js, Express 5
Database	MongoDB (users and commissions)
Real-time	WebSockets (ws)
Auth	bcryptjs, cookie-based session tokens
Deployment	AWS server, Caddy for HTTPS, custom domain
Architecture
React (Vite) client  ──HTTP──>  Express REST API  ──>  MongoDB
        ^                            |
        └──────── WebSocket ─────────┘   (live progress and message updates)
REST API
Method	Endpoint	Description
POST	/api/auth/create	Register a new user
POST	/api/auth/login	Log in and receive a session cookie
DELETE	/api/auth/logout	Log out and clear the session
GET	/api/me	Get the current user
POST	/api/commissions	Submit a commission request
GET	/api/commissions	List the current user's commissions
POST	/api/commissions/:id/messages	Add a message to a commission
PATCH	/api/commissions/:id/progress	Update a commission's progress
GET	/api/palette	Get a suggested color palette

All commission endpoints require authentication.

Running locally

Requirements: Node.js 18+ and a MongoDB connection string (for example, a free MongoDB Atlas cluster).

Create service/dbConfig.json (this file is gitignored and never committed):
json
{
  "hostname": "your-cluster.mongodb.net",
  "userName": "your-username",
  "password": "your-password"
}
Start the back end:
sh
cd service
npm install
node index.js        # runs on port 4000
In a second terminal, start the front end:
sh
npm install
npm run dev          # Vite proxies /api and /ws to port 4000
Open the local URL Vite prints (usually http://localhost:5173).
Project structure
src/            React components (home, gallery, login, commission, dashboard, about)
service/        Express server, MongoDB data access, WebSocket server
public/         Static images for the portfolio gallery
deployService.sh  Build and deploy script for the AWS server

Development notes from the course are in notes.md.
