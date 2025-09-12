### Component Memoization
```typescript
const FileItem = React.memo(({ file, onClick }) => (
  <div className="file-item" onClick={() => onClick(file)}>
    <FileIcon type={file.type} />
    <span>{file.name}</span>
  </div>
));
```

### Query Optimization
```typescript
const { data: files } = useQuery({
  queryKey: ['files', userId, parentId],
  queryFn: fetchFiles,
  staleTime: 5 * 60 * 1000, // 5 minutes
  cacheTime: 10 * 60 * 1000, // 10 minutes
});
```

### Lazy loading components
```typescript
const HeavyApp = React.lazy(() => 
import('./components/apps/HeavyApp'));
```