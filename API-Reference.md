## API Reference
### Window Management
```typescript
// Create new window
const windowId = createWindow('app-id', 'Window Title', 'icon-name');

// Window operations
minimizeWindow(windowId);
maximizeWindow(windowId);
closeWindow(windowId);
focusWindow(windowId);
```

### File System
```typescript
// File operations
const files = await storage.getUserFiles(userId, parentId);
const newFile = await storage.createFile(fileData);
await storage.updateFile(fileId, updates);
await storage.deleteFile(fileId);
```

### User Management
```typescript
// User operations
const user = await storage.createUser(userData);
const settings = await storage.getUserSettings(userId);
await storage.updateUserSettings(userId, settingsData);
```