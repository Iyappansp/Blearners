# Book CMS with Page-Level Versioning

A production-grade Book Content Management System with immutable page-level versioning, built with Node.js, Express, and LowDB.

## 🎯 Features

- **Book Management**: Create, read, update, and delete books
- **Chapter Organization**: Organize content into ordered chapters
- **Page-Level Versioning**: Every page save creates a new immutable version
- **Index Pages**: Special versioned index page for each book
- **Version Restoration**: Restore old versions (creates new version, never overwrites)
- **Clean REST APIs**: Well-structured, interview-quality code
- **File-Based Storage**: Page content stored as individual version files
- **Metadata Database**: LowDB for fast metadata queries

## 🏗️ Architecture

### Tech Stack
- **Node.js** + **Express**: Backend framework
- **LowDB**: JSON-based database for metadata
- **File System**: Version content storage
- **UUID**: Unique ID generation

### Design Principles
1. **Immutable Versions**: Version files are never modified after creation
2. **Restore Creates New**: Restoring v1 creates v3 with v1's content (v1 and v2 remain unchanged)
3. **Separation of Concerns**: Metadata in DB, content in files
4. **Clean Architecture**: Services → Controllers → Routes pattern

### Storage Structure
```
backend/
├── data/
│   └── db.json                    # LowDB metadata
├── storage/
│   └── books/
│       └── {bookId}/
│           ├── index/
│           │   └── {indexPageId}/
│           │       ├── v1.json
│           │       ├── v2.json
│           │       └── v3.json
│           └── chapters/
│               └── {chapterId}/
│                   └── pages/
│                       └── {pageId}/
│                           ├── v1.json
│                           ├── v2.json
│                           └── v3.json
```

Each version file contains:
```json
{
  "content": "Page content here...",
  "version": 1,
  "editorName": "John Doe",
  "timestamp": "2026-01-14T10:00:00Z"
}
```

## 🚀 Getting Started

### Prerequisites
- Node.js 16+ installed
- npm or yarn package manager

### Installation

1. **Clone/Navigate to backend directory**
```bash
cd backend
```

2. **Install dependencies**
```bash
npm install
```

3. **Configure environment**
```bash
# Copy example env file
cp .env.example .env

# Edit .env if needed (default PORT=3000)
```

4. **Start the server**
```bash
# Development mode (with auto-reload)
npm run dev

# Production mode
npm start
```

5. **Verify server is running**
```bash
# Should return { status: 'ok' }
curl http://localhost:3000/health
```

## 📡 API Documentation

Base URL: `http://localhost:3000/api/v1`

### Books

#### Create Book
```http
POST /api/v1/books
Content-Type: application/json

{
  "title": "My Book",
  "description": "A great book",
  "initialPageCount": 10
}
```

**Response**: Book with auto-created index page and chapters/pages

#### Get All Books
```http
GET /api/v1/books
```

#### Get Book by ID
```http
GET /api/v1/books/:bookId
```

**Response**: Book with complete structure (chapters and pages)

#### Update Book
```http
PUT /api/v1/books/:bookId
Content-Type: application/json

{
  "title": "Updated Title",
  "description": "Updated description"
}
```

#### Delete Book
```http
DELETE /api/v1/books/:bookId
```

### Chapters

#### Create Chapter
```http
POST /api/v1/books/:bookId/chapters
Content-Type: application/json

{
  "title": "Chapter 1",
  "order": 1
}
```

#### Get All Chapters for Book
```http
GET /api/v1/books/:bookId/chapters
```

#### Update Chapter
```http
PUT /api/v1/chapters/:chapterId
Content-Type: application/json

{
  "title": "New Title",
  "order": 2
}
```

#### Reorder Chapters
```http
POST /api/v1/books/:bookId/chapters/reorder
Content-Type: application/json

{
  "chapterOrders": [
    { "chapterId": "uuid-1", "order": 1 },
    { "chapterId": "uuid-2", "order": 2 }
  ]
}
```

#### Delete Chapter
```http
DELETE /api/v1/chapters/:chapterId
```

### Pages

#### Create Page
```http
POST /api/v1/chapters/:chapterId/pages
Content-Type: application/json

{
  "title": "Introduction"
}
```

#### Get All Pages in Chapter
```http
GET /api/v1/chapters/:chapterId/pages
```

#### Get Page by ID
```http
GET /api/v1/pages/:pageId
```

**Response**: Page metadata + current version content

#### Update Page Title
```http
PUT /api/v1/pages/:pageId
Content-Type: application/json

{
  "title": "New Page Title"
}
```

#### Delete Page
```http
DELETE /api/v1/pages/:pageId
```

### Page Versioning

#### Save New Page Version
```http
POST /api/v1/pages/:pageId/versions
Content-Type: application/json

{
  "content": "This is the page content...",
  "editorName": "John Doe"
}
```

**Creates**: New immutable version file

#### Get Version History
```http
GET /api/v1/pages/:pageId/versions
```

**Response**: Array of all versions with metadata

#### Get Specific Version Content
```http
GET /api/v1/pages/:pageId/versions/:versionNumber
```

#### Restore Old Version
```http
POST /api/v1/pages/:pageId/versions/:versionNumber/restore
Content-Type: application/json

{
  "editorName": "John Doe"
}
```

**Creates**: New version with content from specified old version

### Index Pages

#### Get Index Page
```http
GET /api/v1/books/:bookId/index
```

#### Update Index Page Title
```http
PUT /api/v1/index-pages/:indexPageId
Content-Type: application/json

{
  "title": "Table of Contents"
}
```

#### Save Index Page Version
```http
POST /api/v1/index-pages/:indexPageId/versions
Content-Type: application/json

{
  "content": "Index page content...",
  "editorName": "John Doe"
}
```

#### Get Index Page Version History
```http
GET /api/v1/index-pages/:indexPageId/versions
```

#### Restore Index Page Version
```http
POST /api/v1/index-pages/:indexPageId/versions/:versionNumber/restore
Content-Type: application/json

{
  "editorName": "John Doe"
}
```

## 🧪 Testing the System

### Complete Workflow Example

```bash
# 1. Create a book with 10 pages
curl -X POST http://localhost:3000/api/v1/books \
  -H "Content-Type: application/json" \
  -d '{
    "title": "My First Book",
    "description": "Testing the CMS",
    "initialPageCount": 10
  }'

# Save the bookId from response

# 2. Get book details (will show index page and chapters with pages)
curl http://localhost:3000/api/v1/books/{bookId}

# 3. Save index page content (v1)
curl -X POST http://localhost:3000/api/v1/index-pages/{indexPageId}/versions \
  -H "Content-Type: application/json" \
  -d '{
    "content": "Welcome to my book!",
    "editorName": "Author"
  }'

# 4. Edit index page (v2)
curl -X POST http://localhost:3000/api/v1/index-pages/{indexPageId}/versions \
  -H "Content-Type: application/json" \
  -d '{
    "content": "Updated welcome message",
    "editorName": "Author"
  }'

# 5. View version history
curl http://localhost:3000/api/v1/index-pages/{indexPageId}/versions

# 6. Restore v1 (creates v3 with v1 content)
curl -X POST http://localhost:3000/api/v1/index-pages/{indexPageId}/versions/1/restore \
  -H "Content-Type: application/json" \
  -d '{
    "editorName": "Author"
  }'

# 7. Verify: Version history should now show v1, v2, v3 (where v3.content === v1.content)
curl http://localhost:3000/api/v1/index-pages/{indexPageId}/versions
```

## 📁 Project Structure

```
backend/
├── src/
│   ├── config/
│   │   ├── database.js         # LowDB initialization
│   │   └── storage.js          # File path configuration
│   ├── controllers/
│   │   ├── bookController.js
│   │   ├── chapterController.js
│   │   ├── pageController.js
│   │   ├── indexPageController.js
│   │   └── versionController.js
│   ├── services/
│   │   ├── bookService.js      # Book business logic
│   │   ├── chapterService.js   # Chapter business logic
│   │   ├── pageService.js      # Page business logic
│   │   ├── indexPageService.js # Index page logic
│   │   └── versionService.js   # Version management (CORE)
│   ├── routes/
│   │   └── index.js            # API route definitions
│   ├── middleware/
│   │   ├── errorHandler.js     # Global error handling
│   │   └── requestLogger.js    # Request logging
│   ├── utils/
│   │   ├── fileSystem.js       # File operations
│   │   └── validators.js       # Input validation
│   └── app.js                  # Express app setup
├── data/
│   └── db.json                 # LowDB database (auto-created)
├── storage/                    # Version files (auto-created)
├── server.js                   # Server entry point
├── package.json
└── .env                        # Environment config
```

## 🔑 Key Implementation Details

### Version Service Core Logic

The `versionService.js` is the most critical component:

1. **saveVersion**: 
   - Increments version number
   - Writes immutable file to filesystem
   - Creates metadata entry in DB
   - Updates current version pointer

2. **restoreVersion**:
   - Reads old version content
   - Calls `saveVersion` with old content
   - **Never modifies** the old version file

### Initial Page Distribution

When creating a book with `initialPageCount`:
- If pages < 5: Creates 1 chapter with all pages
- If pages ≥ 5: Creates ~5 pages per chapter

Example: `initialPageCount: 12` → 3 chapters (5, 5, 2 pages)

## 🎓 Interview Talking Points

This project demonstrates:

1. **Clean Architecture**: Separation of concerns (services, controllers, routes)
2. **Immutability**: Version files are never modified (functional programming principle)
3. **REST API Design**: Proper HTTP methods and status codes
4. **Error Handling**: Consistent error responses
5. **Database Design**: Metadata vs. content storage separation
6. **File System Management**: Organized directory structure
7. **Scalability**: Easy to add authentication, caching, etc.

## 🐛 Troubleshooting

### Port already in use
```bash
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Change port in .env
PORT=3001
```

### Database not initializing
- Ensure `data` directory exists (auto-created by server)
- Check file permissions

### Version files not saving
- Ensure `storage` directory is writable (auto-created by server)
- Check disk space

## 📝 License

MIT

---

**Built for technical interviews and portfolio demonstration**
#   B l e a r n e r s  
 