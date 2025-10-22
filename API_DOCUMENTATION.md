# API Documentation

## Base URL
```
http://localhost:3000/api
```

## Authentication
All protected routes require a JWT token in the Authorization header:
```
Authorization: Bearer <your_jwt_token>
```

---

## User Endpoints

### 1. Register User
**POST** `/api/users/register`

**Request Body:**
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "username": "john_doe",
  "email": "john@example.com",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

### 2. Login User
**POST** `/api/users/login`

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "username": "john_doe",
  "email": "john@example.com",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

### 3. Get User Profile
**GET** `/api/users/profile`

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "username": "john_doe",
  "email": "john@example.com",
  "createdAt": "2025-10-11T17:00:00.000Z",
  "updatedAt": "2025-10-11T17:00:00.000Z"
}
```

---

## Image Endpoints

### 4. Upload Image
**POST** `/api/images/upload`

**Headers:**
```
Authorization: Bearer <token>
Content-Type: multipart/form-data
```

**Request Body (Form Data):**
- `image`: File (required)
- `description`: String (optional)
- `tags`: String (optional, comma-separated)

**Response:**
```json
{
  "message": "Image uploaded successfully",
  "image": {
    "id": "507f1f77bcf86cd799439011",
    "filename": "img-1234567890-123456789.jpg",
    "originalName": "photo.jpg",
    "url": "/uploads/img-1234567890-123456789.jpg",
    "metadata": {
      "description": "My photo",
      "tags": ["nature", "landscape"]
    },
    "uploadedAt": "2025-10-11T17:00:00.000Z"
  }
}
```

---

### 5. Get User Images
**GET** `/api/images`

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
[
  {
    "id": "507f1f77bcf86cd799439011",
    "filename": "img-1234567890-123456789.jpg",
    "originalName": "photo.jpg",
    "url": "/uploads/img-1234567890-123456789.jpg",
    "metadata": {
      "description": "My photo",
      "tags": ["nature", "landscape"]
    },
    "uploadedAt": "2025-10-11T17:00:00.000Z"
  }
]
```

---

### 6. Delete Image
**DELETE** `/api/images/:id`

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "message": "Image deleted successfully"
}
```

---

### 7. Search Images
**GET** `/api/images/search?q=nature`

**Headers:**
```
Authorization: Bearer <token>
```

**Query Parameters:**
- `q`: Search query (required)

**Response:**
```json
[
  {
    "id": "507f1f77bcf86cd799439011",
    "filename": "img-1234567890-123456789.jpg",
    "originalName": "nature_photo.jpg",
    "url": "/uploads/img-1234567890-123456789.jpg",
    "metadata": {
      "description": "Beautiful nature",
      "tags": ["nature", "landscape"]
    },
    "uploadedAt": "2025-10-11T17:00:00.000Z"
  }
]
```

---

## Error Responses

All endpoints may return the following error responses:

**400 Bad Request:**
```json
{
  "message": "Error description"
}
```

**401 Unauthorized:**
```json
{
  "message": "Not authorized, token failed"
}
```

**404 Not Found:**
```json
{
  "message": "Resource not found"
}
```

**500 Server Error:**
```json
{
  "message": "Server error"
}
```

---

## Database Collections

### Users Collection
```javascript
{
  _id: ObjectId,
  username: String,
  email: String,
  password: String (hashed),
  createdAt: Date,
  updatedAt: Date
}
```

### Images Collection
```javascript
{
  _id: ObjectId,
  user: ObjectId (ref: User),
  filename: String,
  originalName: String,
  mimeType: String,
  size: Number,
  path: String,
  metadata: {
    description: String,
    tags: [String]
  },
  uploadedAt: Date
}
```

### Logs Collection
```javascript
{
  _id: ObjectId,
  user: ObjectId (ref: User),
  action: String (enum: ['LOGIN', 'LOGOUT', 'UPLOAD', 'DELETE', 'SIGNUP']),
  details: String,
  ipAddress: String,
  userAgent: String,
  timestamp: Date
}
```

---

## Notes

1. **File Size Limit**: Maximum upload size is 10MB
2. **Allowed File Types**: JPG, JPEG, PNG, GIF
3. **Token Expiration**: JWT tokens expire after 30 days
4. **Password Requirements**: Minimum 6 characters
5. **Username Requirements**: 3-30 characters
