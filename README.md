# Smart and Secure Media Portal
A secure, full-stack web application that allows photographers to upload and manage client-specific photo and video galleries. Clients can access their personalized media using login credentials or QR code-based links.
---
## Features
- Photographer dashboard for uploading and managing media
- Client-specific media galleries
- Secure login with Spring Security
- QR code/link-based access for clients
- Role-based access control (Photographer / Client) 14
- Responsive UI using React and Bootstrap
- Media file storage and download tracking
---
## 🛠️ Tech Stack
### Frontend:
- React.js
- HTML5, CSS3, Bootstrap
- JavaScript
### Backend:
- Java
- Spring Boot
- Spring Security
### Database:
- MySQL *(or MongoDB – configurable)*
### Server:
- Apache Tomcat
### Tools:
- Git & GitHub for version control
- QR Code Generator (e.g., ZXing or similar)
---
## Project Architecture
- `frontend/` – React app with components for upload, login, client views
- `backend/` – Spring Boot API for authentication, file handling, and client management
- `database/` – MySQL schema for users, media, and metadata
- `storage/` – Local or cloud storage for uploaded photos/videos
15
---
## System Overview
Photographer → Upload Media → Backend API → DB + File Storage ↓ Generate QR / Link ↓ Client → Login / Scan QR → View / Download Media
---
## ⚙️ Setup Instructions
1. **Clone the repository**
```bash
git clone
https://github.com/yourusername/smart-media-portal.git
2. Backend (Spring Boot)
○ Configure application.properties with DB credentials.
Run using your IDE or: ./mvnw spring-boot:run
○
3. Frontend (React)
Navigate to frontend/: cd frontend
npm install
npm start 16
4. Database
○ Import schema from /database/schema.sql
○ (Optionally) Use Docker for MySQL containers.
S