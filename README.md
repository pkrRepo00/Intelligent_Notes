# Intelligent Notes

Import a document, follow backlinks and inspect how notes connect on a graph. The React workspace uses Firebase for sign-in and data storage. An Express server handles document parsing and AI requests.

```mermaid
flowchart TD
  UI[React workspace] --> F[Google sign-in and Firestore]
  UI --> API[Express API]
  API --> P[Document parser]
  API --> Q[AI request queue]
  Q --> M[Configured provider]
```

## Run on your machine

1. Install Node.js 22 and run `npm ci` from this directory.
2. Use a Firebase development project you control. Enable Google sign-in, authorize your local hostname and configure the database in `firebase-applet-config.json`. Review and apply [Firestore rules](firestore.rules) to that database.
3. Copy `.env.example` to `.env`. Set `GEMINI_API_KEY` if using the server’s Gemini integration. Keep provider credentials out of browser bundles.
4. Run `npm run dev` and open <http://127.0.0.1:3000>. Sign in and try importing a short, fictional document. Open the graph and inspect its links.

## Trust boundaries

The API defaults to loopback. Setting `HOST=0.0.0.0` exposes it to other machines. Keep it local until server-side authorization, provider destination restrictions and request limits are in place. Firestore rules do not protect Express routes. Imported content may be sent to a provider and the browser uses persistent caching.

## Development

Run `npm run lint` for TypeScript checks and `npm run build` to bundle the client and server. CI runs the build without live credentials. Inspect the [graph engine](src/lib/graphEngine.ts), [document parser](server/documentParser.ts) and [AI engine](server/aiEngine.ts) independently when debugging.
