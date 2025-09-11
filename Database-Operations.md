### Create user with validation
```typescript
const newUser = await storage.createUser({
  username: "john_doe",
  password: "hashedPassword"
});
```

### File Operations
```typescript
const files = await storage.getFiles(userId, parentId);
const newFile = await storage.createFile({
  name: "document.txt",
  path: "/Documents/document.txt",
  type: "file",
  content: "File content",
  userId: 1
});
```

### Settings Management
```typescript
const settings = await storage.getSettings(userId);
await storage.updateSettings(userId, {
  theme: "light",
  soundEffects: true
});
```

