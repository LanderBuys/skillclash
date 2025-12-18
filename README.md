# Skill Clash

A skill-based 1v1 gun game platform where players compete in matches for cash prizes.

## Features

- User authentication (register/login)
- Wallet system with deposits and withdrawals
- Matchmaking system
- 1v1 skill-based duels (best of 3 rounds)
- Match history and statistics
- Dark esports-themed UI

## Tech Stack

- **Frontend**: React + Vite
- **Backend**: Node.js + Express
- **Database**: SQLite (better-sqlite3)
- **3D Game**: Three.js

## Setup

1. Install dependencies:
```bash
npm install
```

2. Start development servers (backend + frontend):
```bash
npm run dev
```

The frontend will be available at http://localhost:3000
The backend API will be available at http://localhost:5000

## Project Structure

```
├── backend/
│   ├── server.js          # Express server
│   ├── database.js        # Database setup
│   ├── middleware/
│   │   └── auth.js        # JWT authentication
│   └── routes/
│       ├── auth.js         # Authentication routes
│       ├── wallet.js       # Wallet routes
│       ├── matches.js      # Match routes
│       └── user.js         # User routes
├── src/
│   ├── pages/             # React pages
│   ├── components/        # React components
│   ├── contexts/          # React contexts (Auth)
│   └── utils/             # Utilities (API client)
└── data/                  # SQLite database (created automatically)
```

## Important Notes

- All games are **skill-based competitions**, not gambling
- Use "entry fee", "prize", "skill duel" terminology (never "bet", "wager", "gambling")
- Platform takes a commission from entry fees
- Winners receive cash prizes funded by the platform

## Environment Variables

Create a `.env` file in the root directory:

```
JWT_SECRET=your-secret-key-change-in-production
PORT=5000
```

