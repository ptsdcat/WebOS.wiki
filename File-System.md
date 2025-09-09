```typescript
// File operations
const files = await storage.getUserFiles(userId, parentId);
const newFile = await storage.createFile(fileData);
await storage.updateFile(fileId, updates);
await storage.deleteFile(fileId);
```