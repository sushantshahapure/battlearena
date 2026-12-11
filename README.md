# BattleArena — Full-stack Esports Tournament Manager

React + Vite frontend, Node.js + Express REST API, MongoDB/Mongoose persistence.

## Features
- BGMI, Free Fire, Valorant tournament creation and management
- Registration/login with bcrypt-hashed passwords and JWT (player/admin roles)
- Tournament registration, team roster, duplicate registration protection
- Admin match scheduling and results entry
- Battle royale placement + elimination scoring; knockout winner scoring
- Automatic per-tournament leaderboard; round-based knockout bracket display
- Admin dashboard counts and tournament management
- Responsive dark esports UI

## Windows 11 + VS Code setup
1. Install **Node.js LTS** from https://nodejs.org and **MongoDB Community Server** from https://www.mongodb.com/try/download/community. Install VS Code.
2. Extract the ZIP, open the `battlearena` folder in VS Code.
3. Open VS Code Terminal > New Terminal (PowerShell).
4. Run `npm install` then `npm run install:all` in the project root.
5. Copy environment file: `Copy-Item backend/.env.example backend/.env`.
6. Edit `backend/.env`. Set `JWT_SECRET` to a random secret (32+ characters), and change `ADMIN_EMAIL` and `ADMIN_PASSWORD` before seeding. Ensure MongoDB is running. If using MongoDB Atlas, change `MONGO_URI` to your Atlas connection URI.
7. Run `npm run seed` to create sample tournaments and your admin account.
8. Run `npm run dev` from the root to start both frontend and backend.
9. Visit http://localhost:5173. API health check: http://localhost:4000/api/health.
10. Log in with your chosen `ADMIN_EMAIL` and `ADMIN_PASSWORD` to create tournaments, schedule matches, and submit results. Register a separate player account to register a team.

### Workflow
1. Admin creates a tournament and selects game/format.
2. Players register accounts and teams.
3. Admin opens tournament, schedules a match using registered teams.
4. Admin enters placements and eliminations and saves results.
5. Leaderboard updates automatically. For knockout, admin schedules subsequent rounds manually based on winners.

### Scoring
Battle royale: placements 1–8 score 10, 6, 5, 4, 3, 2, 1, 1 respectively; placements 9+ score 0. Each elimination adds 1 point. Knockout: winner gets 3 points, loser 0. These are customizable sample tournament rules, not official rules.

### Notes / limitations
- Knockout brackets are **round-grouped displays**, not automatic bracket generation or automatic advancement.
- JWT is held in sessionStorage for this classroom demo; production should prefer secure HttpOnly cookie sessions with CSRF protection and stronger operational controls.
- The API validates inputs and authorizes admin operations, but production deployments need additional tests, audit logging, monitoring, registration race protection, and hardened deployment configuration.
- Demo relies on a running MongoDB instance and internet for npm dependencies and optional Google fonts.
- Never commit `.env` or share secrets.
