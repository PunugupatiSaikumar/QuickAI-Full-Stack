# QuickAI - Full Stack AI Application

A modern, full-stack AI-powered web application that provides various AI tools including article writing, blog title generation, image generation, background removal, object removal, and resume review. Built with React, Express.js, and integrated with Google Gemini API.

## 🚀 Features

- **Write Articles**: Generate well-structured articles on any topic with customizable length
- **Blog Titles**: Generate creative and engaging blog titles
- **Image Generation**: Create AI-generated images from text prompts (Premium)
- **Background Removal**: Remove backgrounds from images automatically (Premium)
- **Object Removal**: Remove specific objects from images (Premium)
- **Resume Review**: Get AI-powered feedback on your resume (Premium)
- **Community**: Browse and interact with published creations from other users
- **User Dashboard**: Track your creations and manage your account
- **Subscription Plans**: Free tier (10 requests) and Premium tier (unlimited)

## 🛠️ Tech Stack

### Frontend
- **React 19** - UI library
- **Vite** - Build tool and dev server
- **TailwindCSS** - Styling framework
- **React Router** - Client-side routing
- **Clerk** - Authentication and user management
- **Axios** - HTTP client
- **React Hot Toast** - Toast notifications
- **React Markdown** - Markdown rendering
- **Lucide React** - Icon library

### Backend
- **Express.js** - Web framework
- **Node.js** - Runtime environment
- **Neon Database** - Serverless PostgreSQL database
- **Clerk** - Authentication middleware
- **Google Gemini API** - AI text generation
- **Clipdrop API** - AI image generation
- **Cloudinary** - Image storage and manipulation
- **Multer** - File upload handling
- **PDF Parse** - PDF text extraction

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18 or higher) - [Download](https://nodejs.org/)
- **npm** or **yarn** - Comes with Node.js
- **Git** - [Download](https://git-scm.com/)

### Required Accounts & API Keys

You'll need to set up accounts for the following services:

1. **Clerk** - [Sign up](https://clerk.com/) for authentication
2. **Google Gemini API** - [Get API key](https://makersuite.google.com/app/apikey)
3. **Neon Database** - [Sign up](https://neon.tech/) for PostgreSQL database
4. **Cloudinary** - [Sign up](https://cloudinary.com/) for image storage
5. **Clipdrop API** (Optional, for image generation) - [Get API key](https://clipdrop.co/api)

## 🔧 Installation & Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd QuickAI-Full-Stack
```

### 2. Install Dependencies

#### Install Server Dependencies

```bash
cd server
npm install
```

#### Install Client Dependencies

```bash
cd ../client
npm install
```

### 3. Environment Variables Setup

#### Server Environment Variables

Create a `.env` file in the `server` directory:

```bash
cd server
touch .env
```

Add the following variables to `server/.env`:

```env
# Server Port
PORT=3000

# Clerk Authentication
CLERK_SECRET_KEY=your_clerk_secret_key

# Database (Neon PostgreSQL)
DATABASE_URL=your_neon_database_connection_string

# Google Gemini API
GEMINI_API_KEY=your_gemini_api_key

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

# Clipdrop API (Optional, for image generation)
CLIPDROP_API_KEY=your_clipdrop_api_key
```

#### Client Environment Variables

Create a `.env` file in the `client` directory:

```bash
cd client
touch .env
```

Add the following variables to `client/.env`:

```env
# Clerk Publishable Key
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key

# Backend API URL
VITE_BASE_URL=http://localhost:3000
```

### 4. Database Setup

#### Create Neon Database

1. Sign up at [Neon.tech](https://neon.tech/)
2. Create a new project
3. Copy the connection string and add it to `server/.env` as `DATABASE_URL`

#### Create Database Table

Connect to your Neon database and run the following SQL to create the `creations` table:

```sql
CREATE TABLE IF NOT EXISTS creations (
    id SERIAL PRIMARY KEY,
    user_id TEXT NOT NULL,
    prompt TEXT NOT NULL,
    content TEXT NOT NULL,
    type TEXT NOT NULL,
    publish BOOLEAN DEFAULT false,
    likes TEXT[] DEFAULT '{}',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_user_id ON creations(user_id);
CREATE INDEX IF NOT EXISTS idx_publish ON creations(publish);
CREATE INDEX IF NOT EXISTS idx_created_at ON creations(created_at DESC);
```

### 5. Clerk Setup

1. Sign up at [Clerk.com](https://clerk.com/)
2. Create a new application
3. Copy your **Publishable Key** and add it to `client/.env` as `VITE_CLERK_PUBLISHABLE_KEY`
4. Copy your **Secret Key** and add it to `server/.env` as `CLERK_SECRET_KEY`
5. In Clerk Dashboard, configure:
   - **Authentication**: Enable Email/Password or Social providers
   - **Metadata**: Set up `privateMetadata` for `free_usage` tracking
   - **Organizations**: Configure subscription plans if needed

### 6. Google Gemini API Setup

1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Create a new API key
3. Add it to `server/.env` as `GEMINI_API_KEY`

### 7. Cloudinary Setup

1. Sign up at [Cloudinary.com](https://cloudinary.com/)
2. Get your credentials from the dashboard:
   - Cloud Name
   - API Key
   - API Secret
3. Add them to `server/.env`

## 🚀 Running the Application

### Development Mode

#### Start the Server

Open a terminal and run:

```bash
cd server
npm run server
```

The server will start on `http://localhost:3000` (or the port specified in your `.env`)

#### Start the Client

Open another terminal and run:

```bash
cd client
npm run dev
```

The client will start on `http://localhost:5173` (default Vite port)

### Production Build

#### Build the Client

```bash
cd client
npm run build
```

The built files will be in `client/dist/`

#### Start Production Server

```bash
cd server
npm start
```

## 📁 Project Structure

```
QuickAI-Full-Stack/
├── client/                 # Frontend React application
│   ├── public/            # Static assets
│   ├── src/
│   │   ├── components/    # Reusable React components
│   │   ├── pages/         # Page components
│   │   ├── assets/        # Images and assets
│   │   ├── App.jsx        # Main app component
│   │   └── main.jsx       # Entry point
│   ├── package.json
│   └── vite.config.js
│
├── server/                 # Backend Express application
│   ├── configs/           # Configuration files
│   │   ├── db.js          # Database connection
│   │   ├── cloudinary.js  # Cloudinary setup
│   │   └── multer.js      # File upload config
│   ├── controllers/       # Route controllers
│   │   ├── aiController.js
│   │   └── userController.js
│   ├── middlewares/       # Express middlewares
│   │   └── auth.js        # Authentication middleware
│   ├── routes/            # API routes
│   │   ├── aiRoutes.js
│   │   └── userRoutes.js
│   ├── server.js          # Server entry point
│   └── package.json
│
└── README.md
```

## 🔌 API Endpoints

### AI Routes (`/api/ai`)

- `POST /api/ai/generate-article` - Generate an article
  - Body: `{ prompt: string, length: number }`
  
- `POST /api/ai/generate-blog-title` - Generate blog titles
  - Body: `{ prompt: string }`
  
- `POST /api/ai/generate-image` - Generate AI image (Premium)
  - Body: `{ prompt: string, publish?: boolean }`
  
- `POST /api/ai/remove-image-background` - Remove image background (Premium)
  - FormData: `image: File`
  
- `POST /api/ai/remove-image-object` - Remove object from image (Premium)
  - FormData: `image: File`, Body: `{ object: string }`
  
- `POST /api/ai/resume-review` - Review resume (Premium)
  - FormData: `resume: File` (PDF, max 5MB)

### User Routes (`/api/user`)

- `GET /api/user/get-user-creations` - Get user's creations
- `GET /api/user/get-published-creations` - Get published creations
- `POST /api/user/toggle-like-creation` - Like/unlike a creation
  - Body: `{ id: number }`

**Note**: All routes require authentication via Clerk Bearer token.

## 🐛 Troubleshooting

### Common Issues

#### 1. 429 Rate Limit Error

If you encounter a 429 error when using AI features:
- **Cause**: Too many requests to the Gemini API
- **Solution**: Wait a few moments before making another request, or upgrade your Gemini API plan

#### 2. Database Connection Error

- **Check**: Ensure `DATABASE_URL` in `server/.env` is correct
- **Verify**: Your Neon database is active and accessible
- **Test**: Try connecting to the database using a PostgreSQL client

#### 3. Clerk Authentication Issues

- **Verify**: Both `VITE_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY` are correct
- **Check**: Clerk application is properly configured
- **Ensure**: CORS settings in Clerk dashboard allow your localhost URL

#### 4. Image Upload Errors

- **Check**: Cloudinary credentials are correct
- **Verify**: File size limits (resume max 5MB)
- **Ensure**: Multer is properly configured

#### 5. Port Already in Use

If port 3000 or 5173 is already in use:
- Change `PORT` in `server/.env`
- Update `VITE_BASE_URL` in `client/.env` to match

### Environment Variables Not Loading

- Ensure `.env` files are in the correct directories (`server/` and `client/`)
- Restart your development servers after adding/changing environment variables
- Check for typos in variable names

## 🔒 Security Notes

- **Never commit** `.env` files to version control
- Keep your API keys secure and don't share them
- Use environment variables for all sensitive data
- Regularly rotate your API keys
- The `.gitignore` files should already exclude `.env` files

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Support

For issues, questions, or contributions, please open an issue on the repository.

---

**Happy Coding! 🚀**
