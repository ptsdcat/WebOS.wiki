### Application Framework
```typescript
// Example application component
import React, { useState } from "react";
import { useMutation } from "@tanstack/react-query";
import { toast } from "@/components/ui/use-toast";
import { apiRequest } from "@/lib/api";

interface AppProps {
  windowId: string;
  onClose: () => void;
}

export const TextEditor: React.FC<AppProps> = ({ windowId, onClose }) => {
  const [content, setContent] = useState("");

  const { mutate: saveFile, isPending } = useMutation({
    mutationFn: (data: {
      name: string;
      path: string;
      type: "file";
      content: string;
      userId: number;
    }) => apiRequest("/api/files", "POST", data),
    onSuccess: () => {
      toast({ title: "File saved successfully" });
    },
    onError: () => {
      toast({ title: "Failed to save file", variant: "destructive" });
    }
  });

  const handleSave = () => {
    saveFile({
      name: "document.txt",
      path: "/Documents/document.txt",
      type: "file",
      content,
      userId: 1
    });
  };

  return (
    <div className="app-container">
      <div className="app-toolbar">
        <button
          onClick={handleSave}
          className="btn-primary"
          disabled={isPending}
        >
          {isPending ? "Saving..." : "Save"}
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
import React from "react";
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";
import { toast } from "@/components/ui/use-toast";
import { apiRequest } from "@/lib/api";
import { Skeleton } from "@/components/ui/skeleton";
import { FileItem } from "./FileItem";

interface File {
  id: string;
  name: string;
  path: string;
  type: "file" | "folder";
  parentId?: string;
  userId: number;
}

interface FileManagerProps {
  userId: number;
  parentId: string | null;
  currentFolderId: string;
  openFile: (file: File) => void;
}

export const FileManager: React.FC<FileManagerProps> = ({
  userId,
  parentId,
  currentFolderId,
  openFile
}) => {
  const queryClient = useQueryClient();

  const {
    data: files,
    isLoading,
    error
  } = useQuery<File[]>({
    queryKey: ["files", userId, parentId],
    queryFn: async () => {
      const res = await fetch(
        `/api/files?userId=${userId}&parentId=${parentId ?? ""}`
      );
      if (!res.ok) throw new Error("Failed to fetch files");
      return res.json();
    }
  });

  const { mutate: createFile, isPending } = useMutation({
    mutationFn: (fileData: Omit<File, "id">) =>
      apiRequest("/api/files", "POST", fileData),
    onSuccess: () => {
      queryClient.invalidateQueries({
        queryKey: ["files", userId, parentId]
      });
      toast({ title: "File created successfully" });
    },
    onError: () => {
      toast({ title: "Failed to create file", variant: "destructive" });
    }
  });

  const handleCreateFile = (name: string) => {
    createFile({
      name,
      path: `/Documents/${name}`,
      type: "file",
      userId,
      parentId: currentFolderId
    });
  };

  if (isLoading) return <Skeleton className="h-32" />;
  if (error) return <div>Error loading files</div>;

  return (
    <div className="file-grid">
      {files?.map((file) => (
        <FileItem key={file.id} file={file} onClick={() => openFile(file)} />
      ))}
      <button
        onClick={() => handleCreateFile("new-file.txt")}
        disabled={isPending}
        className="btn-primary"
      >
        {isPending ? "Creating..." : "Create File"}
      </button>
    </div>
  );
};
```