
## 🚀 **1. Install Docker on Windows**
1. Install [[Docker Desktop](https://www.docker.com/products/docker-desktop)](https://www.docker.com/products/docker-desktop).
2. Enable **WSL 2 Backend** in Docker settings for better performance.

---

## 🔧 **2. Setup Docker for Laravel on Windows**
### **✅ Update `.env`**
For Windows, change `DB_HOST` to:
```env
DB_HOST=host.docker.internal
```
Once Docker is up and running, replace it with:
```env
DB_HOST=127.0.0.1
```

---
` docker compose up --build -d`