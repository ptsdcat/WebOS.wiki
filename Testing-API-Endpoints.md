### Health check
```bash
curl http://localhost:5000/api/health
```

### Create user
```bash
curl -X POST http://localhost:5000/api/users \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","password":"password123"
```

### Get user files
```bash
curl "http://localhost:5000/api/files?userId=1"
```

### Proxy external content
```bash
curl "http://localhost:5000/api/proxy?url=https://example.com
```

### Get YouTube videos
```bash
curl "http://localhost:5000/api/youtube/popular"
```