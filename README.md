# Agentic RAG Frontend

A React single-page application for chatting with an Agentic RAG backend and managing uploaded documents. The frontend connects to a separately hosted API, so the same build can be configured for local development, preview deployments, or production.

## Features

- Chat with the backend and revisit saved chat history.
- Sign in or create an account.
- Upload, search, preview, and delete documents.
- Responsive layout with in-app feedback for common actions.
- Protected document management for authenticated users.

## Tech stack

- React 19 and Vite
- React Router
- Tailwind CSS
- Axios
- `react-hot-toast`

## Requirements

- Node.js 22.12 or newer
- npm
- A running Agentic RAG backend

## Getting started

Clone the repository and install dependencies:

```sh
git clone https://github.com/W-lakhi-W/agentic_rag_frontend.git
cd agentic_rag_frontend
npm ci
```

Create a local environment file from the example. In PowerShell:

```powershell
Copy-Item .env.example .env.local
```

Set the backend origin in `.env.local`:

```dotenv
VITE_API_URL=http://localhost:8000
```

Use the URL where your backend is actually running. The backend must allow requests from the frontend origin through its CORS configuration.

Start the development server:

```sh
npm run dev
```

Vite prints the local URL when the server starts (normally `http://localhost:5173`).

## Configuration

| Variable | Required | Description |
| --- | --- | --- |
| `VITE_API_URL` | Yes | Base origin of the Agentic RAG API, such as `http://localhost:8000`. |

Vite embeds `VITE_*` values into the browser bundle at build time. Use this variable only for public configuration such as an API origin—never put secrets or private keys in it. Set the value separately for each deployment environment and rebuild after changing it.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Create the production bundle in `dist/`. |
| `npm run preview` | Serve the built bundle locally for a production-style check. |
| `npm run lint` | Run Oxlint. |

## Deployment

The app can be deployed as a static Vite site. For Vercel:

1. Import the GitHub repository into Vercel.
2. Set `VITE_API_URL` for the Preview and Production environments to the corresponding backend origin.
3. Ensure the backend CORS policy allows the deployed frontend domain.
4. Build with `npm run build` and publish the `dist` directory.

The included `vercel.json` rewrites application routes to `index.html`, so routes such as `/chats` continue to work when opened directly.

## Application routes

| Route | Description |
| --- | --- |
| `/chats` | Chat interface; available to signed-in and signed-out visitors. |
| `/documents` | Document management; requires authentication. |

The frontend expects a compatible Agentic RAG API for authentication, chats, and document operations. The API endpoint paths are defined in `src/api/endpoints.js`.

## Project structure

```text
src/
  api/          API client and endpoint definitions
  components/   Reusable interface components
  context/      Shared authentication state
  layout/       Application shell and navigation
  pages/        Chat, document management, and fallback pages
  utils/        Shared utilities
```