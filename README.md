# PetConnect

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux-Toolkit-764ABC?logo=redux&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Express](https://img.shields.io/badge/Express-API-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)

A social network for pet owners and animal lovers. Members create profiles for themselves and their pets, share posts, browse and message other owners, and get instant advice from an AI pet-care assistant built into a floating chat button.

## Features

- **AI pet-care assistant** — ask about breeds, training, nutrition, or behaviour; answers come from OpenAI and are available from any screen via the floating chat button.
- **Pet profiles** — details, photos, and personality notes for each pet.
- **Social feed** — create posts, like, and comment on other owners' updates.
- **Messaging** — start conversations with other pet owners.
- **Authentication** — JWT-based signup and login with protected routes.
- **Responsive interface** — built with Tailwind CSS and a clean component library.
- **Seed script** — populate the database with sample pets to explore the app quickly.

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React 18, TypeScript, Redux Toolkit, Tailwind CSS, Axios |
| Backend | Node.js, Express, MongoDB with Mongoose, JWT auth |
| AI | OpenAI Chat Completions (`gpt-3.5-turbo` by default) |
| Build | Create React App + `craco` for Tailwind overrides |

## Getting started

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Use the helper script or create `.env` manually:

```bash
npm run setup-env
```

```env
# Frontend
REACT_APP_API_URL=http://localhost:5000
REACT_APP_OPENAI_API_KEY=sk-...
REACT_APP_OPENAI_MODEL=gpt-3.5-turbo
REACT_APP_MAX_TOKENS=500
REACT_APP_TEMPERATURE=0.7
REACT_APP_ENABLE_AI_FEATURES=true

# Backend
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/petconnect
JWT_SECRET=change-me
NODE_ENV=development
```

See [`ENV_SETUP.md`](./ENV_SETUP.md) for a detailed walkthrough of each value.

### 3. Run the app

```bash
# Frontend (http://localhost:3000)
npm start

# API server (http://localhost:5000)
npm run server
```

For production:

```bash
npm run build
npm run server:prod
```

### 4. Optional: seed sample pets

```bash
node seedPets.js
```

### Scripts

| Command | Description |
| --- | --- |
| `npm start` | Frontend dev server |
| `npm run server` | API with nodemon |
| `npm run server:prod` | API in production mode |
| `npm run build` | Production build of the frontend |
| `npm run setup-env` | Create a starter `.env` file |

## Project structure

```text
PetConnect/
├── backend/
│   ├── models/        # User, Pet, Post, Comment, Chat, Message, Notification
│   ├── routes/        # auth, user, pet, post, comment, chat, message, upload
│   ├── middleware/    # JWT auth
│   ├── app.js / server.js
│   └── seed*.js       # sample users, chats, and messages
├── public/
├── src/
│   ├── components/    # Navbar, feed, pet cards, AI chat widget
│   ├── pages/         # Home, login, signup, profile, messages
│   ├── store/         # Redux Toolkit state
│   └── context/, hooks/, providers/, services/, types/
├── seedPets.js
├── ENV_SETUP.md
└── package.json
```

## Notes

- The OpenAI key is read in the browser through `REACT_APP_*` variables. For a public production deployment, proxy AI requests through the Express server so the key stays private.
- Without an OpenAI key the social features still work; only the assistant needs it.
