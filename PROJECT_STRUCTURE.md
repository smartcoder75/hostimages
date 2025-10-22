# Project Structure Overview

## 📁 Complete File Organization

```
Post image - Copy/
│
├── 📂 src/                          # Backend source code
│   ├── 📂 config/
│   │   └── db.js                    # MongoDB connection setup
│   │
│   ├── 📂 controllers/
│   │   ├── userController.js        # User authentication logic
│   │   └── imageController.js       # Image management logic
│   │
│   ├── 📂 middleware/
│   │   └── auth.js                  # JWT authentication & logging
│   │
│   ├── 📂 models/
│   │   ├── userModel.js             # User schema & methods
│   │   ├── imageModel.js            # Image schema
│   │   └── logModel.js              # Activity log schema
│   │
│   ├── 📂 routes/
│   │   ├── userRoutes.js            # User API endpoints
│   │   └── imageRoutes.js           # Image API endpoints
│   │
│   └── server.js                    # Main application entry point
│
├── 📂 public/                       # Frontend JavaScript
│   └── 📂 js/
│       ├── api-client.js            # API communication layer
│       ├── auth.js                  # Login/Signup UI logic
│       └── main.js                  # Main page functionality
│
├── 📂 uploads/                      # Uploaded image files
│   └── img-*.jpg/png/gif            # User uploaded images
│
├── 📂 image/                        # Static assets
│   ├── logo.png
│   ├── about.png
│   └── ...
│
├── 📂 node_modules/                 # Dependencies (auto-generated)
│
├── 📄 index.html                    # Main application page
├── 📄 userlog.html                  # Login/Signup page
├── 📄 style.css                     # Application styles
│
├── 📄 .env                          # Environment variables (sensitive)
├── 📄 package.json                  # Project dependencies
├── 📄 package-lock.json             # Dependency lock file
│
├── 📄 README.md                     # Main documentation
├── 📄 API_DOCUMENTATION.md          # API reference
├── 📄 SETUP_GUIDE.md                # Quick setup instructions
├── 📄 PROJECT_STRUCTURE.md          # This file
│
├── 📄 test-server.js                # MongoDB connection test
├── 📄 server.js                     # Old server (can be removed)
├── 📄 db.js                         # Old db file (can be removed)
├── 📄 log.js                        # Old log file (can be removed)
├── 📄 user_log.json                 # Old user data (deprecated)
└── 📄 image_metadata.json           # Old metadata (deprecated)
```

---

## 🔄 Application Flow

### 1. User Registration Flow
```
User fills form (userlog.html)
        ↓
Frontend (auth.js) → apiClient.register()
        ↓
API Client (api-client.js) → POST /api/users/register
        ↓
Backend Route (userRoutes.js)
        ↓
User Controller (userController.js)
        ↓
User Model (userModel.js) → Hash password → Save to MongoDB
        ↓
Log Model (logModel.js) → Record SIGNUP action
        ↓
Return JWT token + user data
        ↓
Frontend stores token → Redirect to index.html
```

### 2. User Login Flow
```
User enters credentials (userlog.html)
        ↓
Frontend (auth.js) → apiClient.login()
        ↓
API Client (api-client.js) → POST /api/users/login
        ↓
Backend Route (userRoutes.js)
        ↓
User Controller (userController.js)
        ↓
User Model (userModel.js) → Compare password
        ↓
Log Model (logModel.js) → Record LOGIN action
        ↓
Return JWT token + user data
        ↓
Frontend stores token → Redirect to index.html
```

### 3. Image Upload Flow
```
User selects image (index.html)
        ↓
Frontend (main.js) → apiClient.uploadImage()
        ↓
API Client (api-client.js) → POST /api/images/upload (with token)
        ↓
Backend Route (imageRoutes.js)
        ↓
Auth Middleware (auth.js) → Verify JWT token
        ↓
Image Controller (imageController.js)
        ↓
Multer → Save file to uploads/
        ↓
Image Model (imageModel.js) → Save metadata to MongoDB
        ↓
Log Model (logModel.js) → Record UPLOAD action
        ↓
Return image data
        ↓
Frontend updates gallery
```

### 4. Image Retrieval Flow
```
Page loads (index.html)
        ↓
Frontend (main.js) → apiClient.getUserImages()
        ↓
API Client (api-client.js) → GET /api/images (with token)
        ↓
Backend Route (imageRoutes.js)
        ↓
Auth Middleware (auth.js) → Verify JWT token
        ↓
Image Controller (imageController.js)
        ↓
Image Model (imageModel.js) → Query MongoDB for user's images
        ↓
Return array of images
        ↓
Frontend renders gallery
```

### 5. Image Delete Flow
```
User clicks delete (index.html)
        ↓
Frontend (main.js) → apiClient.deleteImage(id)
        ↓
API Client (api-client.js) → DELETE /api/images/:id (with token)
        ↓
Backend Route (imageRoutes.js)
        ↓
Auth Middleware (auth.js) → Verify JWT token
        ↓
Image Controller (imageController.js)
        ↓
Image Model (imageModel.js) → Delete from MongoDB
        ↓
File System → Delete physical file
        ↓
Log Model (logModel.js) → Record DELETE action
        ↓
Return success message
        ↓
Frontend refreshes gallery
```

---

## 🗄️ Database Architecture

### MongoDB Database: `imageapp`

```
┌─────────────────────────────────────────────────────────┐
│                    MongoDB Database                      │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────┐│
│  │  Users          │  │  Images         │  │  Logs    ││
│  │  Collection     │  │  Collection     │  │  Collection││
│  ├─────────────────┤  ├─────────────────┤  ├──────────┤│
│  │ _id             │  │ _id             │  │ _id      ││
│  │ username        │  │ user (ref)      │  │ user (ref)││
│  │ email           │  │ filename        │  │ action   ││
│  │ password (hash) │  │ originalName    │  │ details  ││
│  │ createdAt       │  │ mimeType        │  │ ipAddress││
│  │ updatedAt       │  │ size            │  │ userAgent││
│  └─────────────────┘  │ path            │  │ timestamp││
│                        │ metadata        │  └──────────┘│
│                        │ uploadedAt      │              │
│                        └─────────────────┘              │
│                                                           │
│  Relationships:                                          │
│  • Images.user → Users._id                              │
│  • Logs.user → Users._id                                │
└─────────────────────────────────────────────────────────┘
```

---

## 🔐 Authentication Flow

```
┌──────────────┐
│   Browser    │
│  (Frontend)  │
└──────┬───────┘
       │ 1. Login/Register
       ↓
┌──────────────────────────────────────┐
│         API Client                   │
│  • Sends credentials                 │
│  • Receives JWT token                │
│  • Stores in localStorage            │
└──────┬───────────────────────────────┘
       │ 2. API Request with token
       ↓
┌──────────────────────────────────────┐
│      Auth Middleware                 │
│  • Extracts token from header        │
│  • Verifies JWT signature            │
│  • Decodes user ID                   │
│  • Attaches user to request          │
└──────┬───────────────────────────────┘
       │ 3. Authorized request
       ↓
┌──────────────────────────────────────┐
│       Controller                     │
│  • Processes request                 │
│  • Accesses req.user                 │
│  • Returns response                  │
└──────────────────────────────────────┘
```

---

## 📦 Dependencies Overview

### Production Dependencies
```json
{
  "bcrypt": "^6.0.0",           // Password hashing
  "cors": "^2.8.5",             // Cross-origin requests
  "dotenv": "^16.4.5",          // Environment variables
  "express": "^5.1.0",          // Web framework
  "jsonwebtoken": "^9.0.2",     // JWT authentication
  "mongoose": "^8.19.1",        // MongoDB ODM
  "morgan": "^1.10.0",          // HTTP logger
  "multer": "^1.4.5-lts.1"      // File upload
}
```

---

## 🎯 Key Components Explained

### Backend Components

#### **Models** (`src/models/`)
- Define MongoDB schemas
- Handle data validation
- Provide methods for data operations
- Example: Password hashing in User model

#### **Controllers** (`src/controllers/`)
- Handle business logic
- Process requests and responses
- Interact with models
- Example: User registration logic

#### **Routes** (`src/routes/`)
- Define API endpoints
- Map URLs to controllers
- Apply middleware
- Example: `/api/users/register`

#### **Middleware** (`src/middleware/`)
- Process requests before controllers
- Handle authentication
- Log activities
- Example: JWT verification

#### **Config** (`src/config/`)
- Application configuration
- Database connection
- Environment setup

### Frontend Components

#### **API Client** (`public/js/api-client.js`)
- Centralized API communication
- Handles authentication tokens
- Manages localStorage
- Provides clean interface for API calls

#### **Auth Script** (`public/js/auth.js`)
- Login/Signup form handling
- Form validation
- User feedback (notifications)
- Redirects after authentication

#### **Main Script** (`public/js/main.js`)
- Image upload functionality
- Gallery display
- Image search
- User profile management

---

## 🚀 Deployment Considerations

### Environment Variables
```env
MONGO_URI=<production_mongodb_uri>
JWT_SECRET=<strong_random_secret>
NODE_ENV=production
PORT=3000
```

### Production Checklist
- [ ] Use strong JWT_SECRET
- [ ] Enable HTTPS
- [ ] Set up proper CORS
- [ ] Configure rate limiting
- [ ] Set up monitoring
- [ ] Configure backups
- [ ] Use environment-specific configs
- [ ] Minify frontend assets
- [ ] Enable compression
- [ ] Set up CDN for static files

---

## 📊 Data Flow Summary

```
User Action → Frontend JS → API Client → HTTP Request
                                              ↓
                                    Express Server
                                              ↓
                                    Auth Middleware
                                              ↓
                                       Controller
                                              ↓
                                         Model
                                              ↓
                                       MongoDB
                                              ↓
                                    Response Data
                                              ↓
                                    Frontend Update
```

---

This structure provides a clean separation of concerns, making the application:
- ✅ **Maintainable** - Easy to find and update code
- ✅ **Scalable** - Can add features without breaking existing code
- ✅ **Secure** - Authentication and validation at multiple layers
- ✅ **Testable** - Each component can be tested independently
