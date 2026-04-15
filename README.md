# My API

A simple REST API built with Node.js and Express.

## Run Locally

```bash
npm install
node index.js
```
Server runs on http://localhost:3000

## Endpoints

| Endpoint | Method | Response |
|----------|--------|----------|
| `/`      | GET    | `{"message": "API is running"}` |
| `/health`| GET    | `{"message": "healthy"}` |
| `/me`    | GET    | `{"name": "...", "email": "...", "github": "..."}` |

## Live URL

http://your-server-ip
