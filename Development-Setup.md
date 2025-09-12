### Environment Configuration

### Install dependencies
```bash
npm install
```

### Set up environment variables
```bash
echo "DATABASE_URL=your_postgres_url" > .env
echo "NODE_ENV=development" >> .env
```

### Initialize database
```bash
npm run db:push
```

### Start development server
```bash
npm run dev
```

### Database Migrations

### Push schema changes to database
```bash
npm run db:push
```

### Force push if conflicts arise
```bash
npm run db:push --force
```

### Generate migration files (if using migrations)
```bash
npm run db:generate
```

### Apply migrations
```bash
npm run db:migrate
```