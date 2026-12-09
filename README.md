# Portrait Portal

[Former live site](https://startup.portraitportal.me)

Portrait Portal is a full-stack web application for commissioning custom portraits. It includes a public gallery, account registration and login, commission requests, MongoDB-backed project data, a third-party color palette service, and real-time messaging.

## Features

- Browse a public gallery of portfolio work
- Register or log in with a secure, HTTP-only session cookie
- Submit protected commission requests with project details and reference-photo metadata
- View submitted commissions in a personal dashboard
- Exchange commission messages in real time through WebSocket connections
- Generate a color palette through the Colormind API

## Technologies

- **React 19 and React Router** - Single-page application views and client-side navigation
- **Vite** - Frontend development server and production bundling
- **Bootstrap** - Responsive layout and shared UI components
- **Node.js and Express** - REST API and static file serving
- **MongoDB Atlas** - Persistent users and commission records
- **WebSocket** - Real-time message delivery
- **Caddy, AWS, and PM2** - HTTPS hosting and process deployment

## Local development

### Prerequisites

- Node.js and npm
- A MongoDB Atlas database

### Start the frontend

```bash
npm install
npm run dev
```

Vite serves the application and proxies `/api` and `/ws` to `http://localhost:4000`.

### Start the backend

Create `service/dbConfig.json` using this ignored local configuration format:

```json
{
  "hostname": "your-cluster-host",
  "userName": "your-mongodb-user",
  "password": "your-mongodb-password"
}
```

Then start the service:

```bash
cd service
npm install
node index.js
```

The backend listens on port `4000` by default. You can select another port with `node index.js <port>`.

### Frontend scripts

```bash
npm run dev
npm run build
npm run preview
```

## Design

![Portrait Portal rough sketch](https://github.com/user-attachments/assets/c7ec9aab-a473-44ad-b9ab-fcc8919a486c)

The application uses a gallery-style interface for public browsing and protected account views for commission management. Clients submit project details and reference photos, then use the dashboard to review commissions and exchange messages.

```mermaid
sequenceDiagram
    participant C as Client
    participant PP as Portrait Portal
    participant DB as Database
    participant A as Artist
    participant WS as WebSocket

    C->>PP: Browse public portfolio gallery
    PP->>DB: Fetch portfolio images
    DB-->>PP: Return portfolio data
    PP-->>C: Display artwork gallery

    C->>PP: Register or log in
    PP->>DB: Store or verify credentials
    DB-->>PP: Authentication result
    PP-->>C: Grant access to protected features

    C->>PP: Submit commission request
    PP->>DB: Store commission details
    DB-->>PP: Commission saved
    PP->>WS: Notify artist of new request
    WS-->>A: New commission notification

    A->>PP: Update commission progress
    PP->>DB: Store progress update
    PP->>WS: Broadcast progress update
    WS-->>C: Real-time progress notification

    C->>PP: Send message to artist
    PP->>DB: Persist message
    PP->>WS: Broadcast message
    WS-->>A: New message notification
```

## Project structure

- `src/` - React application components and styles
- `public/` - Static assets and production frontend files
- `service/index.js` - Express API and WebSocket host
- `service/database.js` - MongoDB collections and query functions
- `service/peerProxy.js` - WebSocket server
- `deployService.sh` - AWS deployment script

## Assignment deliverables

The sections below document implementation work for the course rubric.

### AWS

- [x] **Server deployment** - Deployed to [startup.portraitportal.me](https://startup.portraitportal.me).
- [x] **Custom domain and HTTPS** - Configured DNS and Caddy for secure HTTPS access.

### HTML

- [x] **HTML pages** - Home, gallery, about, login, commission, and dashboard views
- [x] **HTML elements** - Semantic structure and application navigation
- [x] **Links** - Internal application routing and external GitHub link
- [x] **Text and images** - Portfolio content, gallery assets, and form labels
- [x] **Login** - Registration and login UI backed by the authentication API
- [x] **Database data** - Persistent commission records displayed in the dashboard
- [x] **WebSocket data** - Real-time conversation messages displayed in the dashboard

### CSS

- [x] **Header, footer, and main layout** - Consistent page structure and responsive styling
- [x] **Navigation** - React Router navigation with hover and active states
- [x] **Responsive layout** - Desktop and mobile presentation
- [x] **Application components** - Forms, buttons, dashboard elements, and gallery layout

### React

- [x] **Vite bundling** - Frontend configured with Vite
- [x] **Components** - `Home`, `Login`, `Gallery`, `Commission`, and `Dashboard`
- [x] **Routing** - React Router routes, protected views, navigation, and 404 handling
- [x] **Reactivity** - React state and effects manage authentication, forms, and live updates

### Service

- [x] **Node.js and Express** - REST API and static file hosting
- [x] **Static middleware** - Serves the built React application from `public`
- [x] **Third-party API** - Colormind palette integration through `GET /api/palette`
- [x] **Backend endpoints** - Authentication, commission, message, progress, and palette endpoints
- [x] **Frontend integration** - React views call the REST API with credentials
- [x] **Protected functionality** - Authentication and restricted commission and dashboard routes

### Database

- [x] **Persistent commissions** - MongoDB stores commission details, photo metadata, status, progress, and messages
- [x] **Persistent credentials** - MongoDB stores users, bcrypt password hashes, names, and session tokens

### WebSocket

- [x] **Backend server** - `peerProxy.js` attaches a WebSocket server to the HTTP service
- [x] **Frontend connection** - The dashboard opens `/ws` through the Vite or deployed proxy
- [x] **Message delivery** - REST persists messages, then WebSocket broadcasts the result
- [x] **Live interface updates** - Incoming messages appear in the commission conversation
- [x] **No demo mocks** - Authentication, commissions, and messages use MongoDB and live service endpoints
