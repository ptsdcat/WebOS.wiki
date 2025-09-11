### User Tabels
```typescript
import { pgTable, serial, text, timestamp, index } from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: serial("id").primaryKey(),

  username: text("username").notNull().unique(),

  // Stores only hashed passwords
  passwordHash: text("password_hash").notNull(),

  // Timezone-aware timestamp
  createdAt: timestamp("created_at", { withTimezone: true })
    .defaultNow()
    .notNull(),
}, (users) => ({
  usernameIdx: index("username_idx").on(users.username),
}));
});
```
### File Tables
```typescript
import { pgTable, serial, text, integer, timestamp, index, pgEnum } from "drizzle-orm/pg-core";
import { users } from "./users";

export const fileTypeEnum = pgEnum("file_type", ["file", "folder"]);

export const files = pgTable("files", {
  id: serial("id").primaryKey(),
  name: text("name").notNull(),
  path: text("path").notNull(),

 
  type: fileTypeEnum("type").notNull(),

  // nullable for folders
  content: text("content"),

  size: integer("size").default(0),

  userId: integer("user_id")
    .notNull()
    .references(() => users.id, { onDelete: "cascade" }),

  parentId: integer("parent_id").references(() => files.id, { onDelete: "cascade" }),

  createdAt: timestamp("created_at", { withTimezone: true }).defaultNow().notNull(),
  updatedAt: timestamp("updated_at", { withTimezone: true })
    .defaultNow()
    .$onUpdate(() => new Date()), // auto-update
}, (files) => ({

  userIdx: index("files_user_idx").on(files.userId),
  parentIdx: index("files_parent_idx").on(files.parentId),
}));
```
### OS Settings Table
```typescript
import { pgTable, serial, text, integer, timestamp, boolean, pgEnum, index } from "drizzle-orm/pg-core";
import { users } from "./users";

export const themeEnum = pgEnum("theme", ["dark", "light", "system"]);

export const osSettings = pgTable("os_settings", {
  id: serial("id").primaryKey(),

  userId: integer("user_id")
    .notNull()
    .references(() => users.id, { onDelete: "cascade" }),

  theme: themeEnum("theme").default("dark").notNull(),

  wallpaper: text("wallpaper").default("default").notNull(),

  showDesktopIcons: boolean("show_desktop_icons").default(true).notNull(),

  soundEffects: boolean("sound_effects").default(true).notNull(),

  updatedAt: timestamp("updated_at", { withTimezone: true })
    .defaultNow()
    .$onUpdate(() => new Date()),
}, (osSettings) => ({
  // one settings row per user
  userIdx: index("os_settings_user_idx").on(osSettings.userId),
}));
,
});
```