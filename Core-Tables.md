## Core Tables

### User Tabels
```typescript
export const users = pgTable("users", {
  id: serial("id").primaryKey(),
  username: text("username").notNull().unique(),
  password: text("password").notNull(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
});
```
### File Tables
```typescript
export const files = pgTable("files", {
  id: serial("id").primaryKey(),
  name: text("name").notNull(),
  path: text("path").notNull(),
  type: text("type").notNull(), // 'file' or 'folder'
  content: text("content"),
  size: integer("size").default(0),
  userId: integer("user_id").notNull(),
  parentId: integer("parent_id"),
  createdAt: timestamp("created_at").defaultNow().notNull(),
  updatedAt: timestamp("updated_at").defaultNow().notNull(),
});
```
### OS Settings Table
```typescript
export const osSettings = pgTable("os_settings", {
  id: serial("id").primaryKey(),
  userId: integer("user_id").references(() => users.id).notNull(),
  theme: text("theme").default("dark").notNull(),
  wallpaper: text("wallpaper").default("default").notNull(),
  showDesktopIcons: boolean("show_desktop_icons").default(true).notNull(),
  soundEffects: boolean("sound_effects").default(true).notNull(),
  updatedAt: timestamp("updated_at").defaultNow().notNull(),
});
```