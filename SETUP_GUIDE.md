# Quick Setup Guide

## ✅ What Has Been Done

Your application has been successfully restructured to use MongoDB for all data storage:

### 1. **Backend Structure** (src/)
- ✅ Database configuration (`src/config/db.js`)
- ✅ User model with password hashing (`src/models/userModel.js`)
- ✅ Image model for file metadata (`src/models/imageModel.js`)
- ✅ Activity log model (`src/models/logModel.js`)
- ✅ Authentication middleware with JWT (`src/middleware/auth.js`)
- ✅ User controller (register, login, profile) (`src/controllers/userController.js`)
- ✅ Image controller (upload, list, delete, search) (`src/controllers/imageController.js`)
- ✅ API routes (`src/routes/`)
- ✅ Main server file (`src/server.js`)

### 2. **Frontend Integration** (public/js/)
- ✅ API client for backend communication (`public/js/api-client.js`)
- ✅ Authentication UI logic (`public/js/auth.js`)
- ✅ Main page logic (`public/js/main.js`)

### 3. **Configuration**
- ✅ Updated `.env` with MongoDB URI and JWT secret
- ✅ Updated `package.json` with all required dependencies
- ✅ Dependencies installed (cors, dotenv, jsonwebtoken, morgan)

### 4. **Documentation**
- ✅ Complete API documentation (`API_DOCUMENTATION.md`)
- ✅ Comprehensive README (`README.md`)
- ✅ This setup guide

---

## 🚀 Current Status

**Server is running successfully!**
```
✓ MongoDB Connected: ac-7eljx3w-shard-00-01.8fhjddf.mongodb.net
✓ Server running on port 3000/8000
✓ Static files being served
```

---

## 📋 Next Steps to Complete Integration

### Step 1: Update HTML Files to Use New API

You need to add the JavaScript files to your HTML pages:

#### **userlog.html** - Add before closing `</body>` tag:
```html
<!-- Add API Client -->
<script src="/public/js/api-client.js"></script>
<!-- Add Authentication Logic -->
<script src="/public/js/auth.js"></script>
```

#### **index.html** - Add before closing `</body>` tag:
```html
<!-- Add API Client -->
<script src="/public/js/api-client.js"></script>
<!-- Add Main Page Logic -->
<script src="/public/js/main.js"></script>
```

### Step 2: Add Upload Form to index.html (if not present)

Add this section where you want the upload form:

```html
<!-- Image Upload Section (Only visible when logged in) -->
<section id="uploadSection" style="display: none;">
    <div class="upload-container">
        <h2>Upload Image</h2>
        <form id="uploadForm">
            <input type="file" id="fileInput" accept="image/*" required>
            <input type="text" id="imageDescription" placeholder="Description (optional)">
            <input type="text" id="imageTags" placeholder="Tags (comma-separated, optional)">
            <button type="submit" class="btn-primary">Upload</button>
        </form>
    </div>
</section>

<!-- Image Gallery -->
<section id="gallerySection">
    <div class="gallery-header">
        <h2>My Images</h2>
        <input type="text" id="searchInput" placeholder="Search images...">
    </div>
    <div id="galleryContainer" class="gallery-grid">
        <!-- Images will be loaded here -->
    </div>
</section>
```

### Step 3: Test the Application

1. **Test User Registration:**
   - Go to http://localhost:3000/userlog.html
   - Click "Sign Up"
   - Fill in username, email, password
   - Submit and verify redirect to home page

2. **Test User Login:**
   - Go to http://localhost:3000/userlog.html
   - Enter email and password
   - Submit and verify login

3. **Test Image Upload:**
   - Login first
   - Select an image file
   - Add description and tags (optional)
   - Upload and verify it appears in gallery

4. **Test Image Management:**
   - View uploaded images
   - Search images
   - Download images
   - Delete images

---

## 🔧 How Data is Now Stored

### Before (File-based):
- ❌ `user_log.json` - User data in JSON file
- ❌ `image_metadata.json` - Image metadata in JSON file
- ✅ `uploads/` - Image files (still used)

### After (MongoDB):
- ✅ **Users Collection** - All user data with hashed passwords
- ✅ **Images Collection** - All image metadata linked to users
- ✅ **Logs Collection** - All user activity logs
- ✅ `uploads/` - Image files (still used for actual files)

---

## 📊 MongoDB Collections Structure

### Users Collection
```javascript
{
  _id: ObjectId("..."),
  username: "john_doe",
  email: "john@example.com",
  password: "$2b$10$...", // Hashed
  createdAt: ISODate("2025-10-11T..."),
  updatedAt: ISODate("2025-10-11T...")
}
```

### Images Collection
```javascript
{
  _id: ObjectId("..."),
  user: ObjectId("..."), // Reference to Users
  filename: "img-1234567890-123456789.jpg",
  originalName: "photo.jpg",
  mimeType: "image/jpeg",
  size: 1024000,
  path: "uploads/img-1234567890-123456789.jpg",
  metadata: {
    description: "My photo",
    tags: ["nature", "landscape"]
  },
  uploadedAt: ISODate("2025-10-11T...")
}
```

### Logs Collection
```javascript
{
  _id: ObjectId("..."),
  user: ObjectId("..."), // Reference to Users
  action: "UPLOAD", // LOGIN, LOGOUT, UPLOAD, DELETE, SIGNUP
  details: "Uploaded image: photo.jpg",
  ipAddress: "127.0.0.1",
  userAgent: "Mozilla/5.0...",
  timestamp: ISODate("2025-10-11T...")
}
```

---

## 🔐 Security Features Implemented

1. **Password Security**
   - Passwords hashed with bcrypt (10 salt rounds)
   - Never stored in plain text

2. **Authentication**
   - JWT tokens for secure authentication
   - Tokens expire after 30 days
   - Protected API routes

3. **File Upload Security**
   - File type validation (only images)
   - File size limit (10MB max)
   - Unique filenames to prevent conflicts

4. **Input Validation**
   - Email format validation
   - Password length requirements
   - Username length requirements

---

## 🐛 Troubleshooting

### Issue: Cannot connect to MongoDB
**Solution:** 
- Check `.env` file has correct MONGO_URI
- Verify IP is whitelisted in MongoDB Atlas
- Test connection with: `node test-server.js`

### Issue: JWT token errors
**Solution:**
- Ensure JWT_SECRET is set in `.env`
- Clear browser localStorage and login again

### Issue: Images not uploading
**Solution:**
- Check `uploads/` directory exists
- Verify file size < 10MB
- Ensure user is logged in
- Check browser console for errors

### Issue: Port already in use
**Solution:**
- Change PORT in `.env` file
- Or stop the process using the port

---

## 📝 API Testing with Postman/Thunder Client

### Register User
```
POST http://localhost:3000/api/users/register
Content-Type: application/json

{
  "username": "testuser",
  "email": "test@example.com",
  "password": "password123"
}
```

### Login User
```
POST http://localhost:3000/api/users/login
Content-Type: application/json

{
  "email": "test@example.com",
  "password": "password123"
}
```

### Upload Image (requires token)
```
POST http://localhost:3000/api/images/upload
Authorization: Bearer <your_token>
Content-Type: multipart/form-data

image: [file]
description: "Test image"
tags: "test,sample"
```

---

## 📚 Additional Resources

- **API Documentation:** See `API_DOCUMENTATION.md`
- **Full README:** See `README.md`
- **MongoDB Docs:** https://docs.mongodb.com/
- **Express.js Docs:** https://expressjs.com/
- **JWT Docs:** https://jwt.io/

---

## ✨ What's Working Now

✅ Server starts successfully  
✅ MongoDB connection established  
✅ Static files served correctly  
✅ API endpoints configured  
✅ Authentication system ready  
✅ Image upload system ready  
✅ Activity logging ready  
✅ Frontend API client ready  

## 🎯 What You Need to Do

1. Add JavaScript includes to HTML files (see Step 1 above)
2. Add upload form and gallery to index.html (see Step 2 above)
3. Test the application (see Step 3 above)
4. Customize styling as needed

---

**Your application is now fully structured and ready to use MongoDB for all data storage!** 🎉
