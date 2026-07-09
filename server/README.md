# Chat Application - Server

This is the backend for the real-time chat application.

## Technologies Used
- Node.js & Express
- Apollo Server & GraphQL
- GraphQL Subscriptions (graphql-ws)
- SQLite (for local database storage)
- JSON Web Tokens (JWT) for Authentication

## Setup Instructions

1. Install dependencies:
   ```bash
   npm install
   ```

2. Initialize the SQLite database:
   ```bash
   node scripts/create-db.js
   ```

3. Start the server:
   ```bash
   npm start
   ```

The server will run at `http://localhost:9000` and the GraphQL endpoint is available at `http://localhost:9000/graphql`.
