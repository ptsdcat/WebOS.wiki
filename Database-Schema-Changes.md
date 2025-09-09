### Database Schema Changes

1. **Update Schema**
   ```typescript
   // shared/schema.ts
   export const newTable = pgTable("new_table", {
     id: serial("id").primaryKey(),
     // Add your columns
   });
   ```

2. **Update Storage Interface**
   ```typescript
   // server/storage.ts
   export interface IStorage {
     // Add new methods
   }
   ```

3. **Push Changes**
   ```bash
   npm run db:push
   ```

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run check` - TypeScript type checking
- `npm run db:push` - Push database schema changes

### Environment Variables

Create a `.env` file for development:
```env
DATABASE_URL=your_postgresql_connection_string
```