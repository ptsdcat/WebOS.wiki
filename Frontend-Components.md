### Application Framework
```typescript
// Example application component
interface AppProps {
  windowId: string;
  onClose: () => void;
}
const TextEditor: React.FC<AppProps> = ({ windowId, onClose }) => {
  const [content, setContent] = useState('');
  const { mutate: saveFile } = useMutation({
    mutationFn: (data: any) => apiRequest('/api/files', 'POST', data),
    onSuccess: () => {
      toast({ title: 'File saved successfully' });
    }
  });
  const handleSave = () => {
    saveFile({
      name: 'document.txt',
      path: '/Documents/document.txt',
      type: 'file',
      content,
      userId: 1
    });
  };
  return (
    <div className="app-container">
      <div className="app-toolbar">
        <button onClick={handleSave} className="btn-primary">
          Save
        </button>
      </div>
      <textarea
        value={content}
        onChange={(e) => setContent(e.target.value)}
        className="editor-content"
      />
    </div>
  );
};
```

### Data Fetching with TanStack Query
```typescript
// Fetch user files
const { data: files, isLoading, error } = useQuery({
  queryKey: ['files', userId, parentId],
  queryFn: () => fetch(`/api/files?userId=${userId}&parentId=${parentId}`).then(res => res.json())
});
// Create file mutation
const { mutate: createFile, isPending } = useMutation({
  mutationFn: (fileData: any) => apiRequest('/api/files', 'POST', fileData),
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['files', userId] });
    toast({ title: 'File created successfully' });
  }
});
// Usage in component
const FileManager = () => {
  const handleCreateFile = (name: string) => {
    createFile({
      name,
      path: `/Documents/${name}`,
      type: 'file',
      userId: 1,
      parentId: currentFolderId
    });
  };
  if (isLoading) return <Skeleton className="h-32" />;
  if (error) return <div>Error loading files</div>;
  return (
    <div className="file-grid">
      {files?.map(file => (
        <FileItem key={file.id} file={file} onClick={() => openFile(file)} />
      ))}
    </div>
  );
};
```