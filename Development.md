# Environment Variables
Only the backend requires environment variables.
Here is an example .env for local development
.env
```
DATABASE_URL=postgresql://user:password@localhost:5432/trofos?schema=public
POSTGRES_USER=user
POSTGRES_PASSWORD=password
POSTGRES_DB=trofos
TELEGRAM_TOKEN=6792740623:AAHzR6SqBqcaQd3kshpCJ_7qUPczTDpa1FA
```


# Setup
1. Fork the repository
2. Clone the fork
3. Install dependencies
```bash
pnpm install
```

4. Generate the prisma client
```bash
pnpm run generate
```

5. At the project root, run `pnpm run start-dev`
6. If running for the first time, populate the postgres docker volume with `pnpm run migrate:reset`

# Development Information
- Lerna: to manage our build system
## Frontend
- Vite: Frontend build tool
- Vitest: Testing library 
- Ant Design: Component library
## Backend
- Prisma: ORM 
- PostgresDB
- Casl: Access management
- Express: Server
- Grammy: Telegram integration