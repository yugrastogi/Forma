# Forma

### One canvas. Many minds.

Forma is a collaborative whiteboard for sketching ideas, mapping workflows, and drawing diagrams together. Teams organize boards into workspaces, invite collaborators, and see edits and cursors move in real time.

## Working together

1. **Create a workspace.** Group related boards by project or team. Open a recent board from the dashboard or start a new one.
2. **Sketch on a board.** Use the [Excalidraw](https://excalidraw.com/) editor to draw freehand, add text, and connect shapes into diagrams. Saved boards can be reopened.
3. **Invite collaborators.** Give each person editor or viewer access. Manage roles, remove collaborators, or cancel pending invitations.
4. **Work live.** See who is on the board and follow their cursors. Editors can change the canvas while viewers follow along.

## How it works

The React client uses the Express API for account sessions, workspace and board management, sharing, and canvas storage. Socket.IO carries live updates between people on the same board.

| API route | Responsibility |
| --- | --- |
| `/api/auth` | Registration, login, session restoration, and logout |
| `/api/workspaces` | Create, list, rename, and delete workspaces and list or create their boards |
| `/api/boards` | Manage boards, recent activity, collaborators, and invitations |
| `/api/boards/:id/canvas` | Load and save the canvas with GET and PUT |

### Real-time collaboration

When a client sends `join-board`, the server checks access before adding the connection to the board's Socket.IO room. Participants receive presence updates as people join, leave, or disconnect.

- **Cursors** — The server relays `cursor-move` events to other participants as `cursor-update`.
- **Edits** — The server broadcasts an editor's `canvas-change` to other participants as `canvas-update`. It rejects canvas changes from viewers.
- **Persistence** — The canvas API stores board content in PostgreSQL through Prisma so it remains available after the live session ends.

## Repository guide

| Path | Contents |
| --- | --- |
| [frontend/src/features](frontend/src/features) | Authentication screens, dashboard, and board view |
| [frontend/src/App.jsx](frontend/src/App.jsx) | Client routes and session restoration |
| [backend/src/routes](backend/src/routes) | Express routes for accounts, workspaces, and boards |
| [backend/src/socket.js](backend/src/socket.js) | Board rooms, presence, cursors, and canvas events |
| [backend/prisma/schema.prisma](backend/prisma/schema.prisma) | Users, workspaces, boards, collaborators, and invitations |

## Technology Stack

Forma follows a JavaScript-based full-stack architecture.

### Frontend

| Technology       | Purpose                              |
| ---------------- | ------------------------------------ |
| React 19         | Component-based user interface       |
| JavaScript (JSX) | Frontend application logic           |
| Vite             | Development server and build tooling |
| Tailwind CSS 4   | Utility-first styling                |
| React Router 7   | Client-side routing                  |
| Zustand 5        | Client-side state management         |
| Axios            | HTTP communication with backend APIs |

### Backend

| Technology            | Purpose                    |
| --------------------- | -------------------------- |
| Node.js               | JavaScript runtime         |
| Express 5             | Backend HTTP framework     |
| JavaScript (CommonJS) | Backend application logic  |
| PostgreSQL            | Relational database        |
| Prisma 7              | ORM and database access    |
| Zod 4                 | Runtime request validation |
| pg                    | PostgreSQL driver          |

### Authentication & Security

| Technology      | Purpose                                     |
| --------------- | ------------------------------------------- |
| JSON Web Tokens | Authentication and session verification     |
| bcrypt          | Password hashing                            |
| Cookie Parser   | Reading and managing authentication cookies |
| Helmet          | HTTP security headers                       |
| CORS            | Cross-origin request configuration          |
| dotenv          | Environment configuration                   |

### Canvas and collaboration

| Technology | Purpose |
| --- | --- |
| Excalidraw React | Interactive drawing and diagramming |
| Socket.IO | Board rooms, presence, cursor movement, and canvas updates |

---

## Authentication Architecture

Authentication provides the foundation for user identity and access within Forma.

The application uses JWT-based authentication with HttpOnly cookies.

### Registration Flow

```text
Signup Form
     |
     v
Frontend Request
     |
     v
Express Route
     |
     v
Zod Validation
     |
     v
Existing User Check
     |
     v
Password Hashing (bcrypt)
     |
     v
Prisma User Creation
     |
     v
PostgreSQL
     |
     v
JWT Generation
     |
     v
HttpOnly Cookie
     |
     v
Authenticated User
```

### Login Flow

1. The user submits their email and password.
2. Axios sends the credentials to the backend.
3. Express receives and validates the request.
4. Prisma retrieves the matching user.
5. bcrypt verifies the submitted password against the stored hash.
6. The backend generates a JWT.
7. The token is stored in an HttpOnly cookie.
8. The authenticated user is returned to the frontend.

### Session Restoration

When the frontend application starts, Zustand triggers a request to the `/api/auth/me` endpoint.

The backend verifies the authentication cookie and retrieves the current user.

If the session is valid, the frontend restores the user into its application state.

### Logout

The backend clears the authentication cookie, and the frontend resets the authenticated user state.

---

## Team

Forma is developed by a team of four, with responsibilities divided across the major application modules.

| Team Member | Responsibility                  | Primary Focus                                        |
| ----------- | ------------------------------- | ---------------------------------------------------- |
| Person 1    | Authentication & Account Pages  | User identity, authentication, and protected access  |
| Person 2    | Dashboard, Workspaces & Backend | Dashboard experience, workspace management, and APIs |
| Person 3    | Canvas Editor                   | Canvas integration and visual editing                |
| Person 4    | Collaboration & Sharing         | Real-time communication, presence, and sharing       |

### Shared Responsibilities

All team members coordinate on:

- Application architecture and integration.
- API contract definitions.
- Database schema design.
- Authentication and authorization requirements.
- Feature testing.
- Code reviews.
- Error handling and reliability.
- Maintaining consistency across the application.

The division of responsibilities allows each member to focus on a specific product area while contributing to one integrated application.

---

## Design Philosophy

Forma is designed around the idea that the interface should support creativity rather than distract from it.

The design direction focuses on:

- **Simplicity** — Keep the interface clear and easy to navigate.
- **Clarity** — Make tools and actions understandable.
- **Consistency** — Maintain a coherent visual language.
- **Collaboration** — Make shared work feel natural.
- **Organization** — Keep workspaces and boards structured.
- **Reliability** — Preserve user work and provide predictable interactions.

The visual identity uses a monochromatic foundation with subtle coral accents, restrained styling, clean typography, and an uncluttered layout.
