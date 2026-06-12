# YouTube Channel Video Filters

A full-stack web application that allows users to search YouTube channels and filter videos based on date range, duration, and other criteria. Built with a Node.js/Express backend and Next.js/React frontend.

![App preview](frontend/public/preview.png)

## Features

- **Channel Search**: Find videos from any YouTube channel by URL
- **Date Range Filtering**: Filter videos by upload date (from/to)
- **Duration Filtering**: Set minimum and maximum video duration
- **Shorts Exclusion**: Option to exclude YouTube Shorts
- **Video Metadata**: View video thumbnails, titles, views, upload dates, and direct links
- **Caching**: Intelligent 30-minute caching to reduce API calls
- **Rate Limiting**: Built-in rate limiting to prevent API abuse
- **CORS Support**: Configured for secure cross-origin requests

## Tech Stack

### Backend
- **Node.js** with Express.js
- **MongoDB** for caching results
- **YouTube Data API v3** for fetching channel and video data
- **CORS** for cross-origin resource sharing
- **Rate Limiter** for API protection
- **dotenv** for environment configuration

### Frontend
- **Next.js 15** for React framework
- **TypeScript** for type safety
- **Tailwind CSS** for styling
- **React 19** with hooks

## Project Structure

```
yt_channelvideo_filters/
├── backend/
│   ├── server.js              # Express server entry point
│   ├── package.json           # Backend dependencies
│   ├── Procfile               # Heroku deployment config
│   ├── env.example            # Environment variables template
│   ├── models/
│   │   └── cache.js           # MongoDB cache schema
│   ├── routes/
│   │   ├── youtube.js         # YouTube API routes
│   │   └── cache.js           # Cache management routes
│   └── services/
│       └── youtubeService.js  # YouTube API service
├── frontend/
│   ├── package.json           # Frontend dependencies
│   ├── tsconfig.json          # TypeScript configuration
│   ├── next.config.ts         # Next.js configuration
│   ├── postcss.config.mjs     # PostCSS configuration
│   └── src/
│       └── app/
│           ├── layout.tsx     # Root layout component
│           ├── page.tsx       # Main search page
│           └── globals.css    # Global styles
└── README.md                  # This file
```

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB instance (local or cloud)
- YouTube Data API key

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd yt_channelvideo_filters
   ```

2. **Setup Backend**
   ```bash
   cd backend
   npm install
   ```

3. **Setup Frontend**
   ```bash
   cd ../frontend
   npm install
   ```

### Configuration

1. **Backend Environment Setup**
   - Copy `backend/env.example` to `backend/.env`
   - Add your environment variables:
     ```env
     PORT=5000
     MONGODB_URI=mongodb://localhost:27017/youtube-analyzer
     YOUTUBE_API_KEY=your_youtube_api_key_here
     ```

2. **Frontend Environment Setup**
   - Create `frontend/.env.local`:
     ```env
     NEXT_PUBLIC_API_URL=http://localhost:5000
     ```

### Getting a YouTube API Key

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project
3. Enable the YouTube Data API v3
4. Create an OAuth 2.0 credential (API key)
5. Copy the key to your `.env` file

## Running the Application

### Development Mode

**Terminal 1 - Backend:**
```bash
cd backend
npm start
```
Backend runs on: `http://localhost:5000`

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```
Frontend runs on: `http://localhost:3000`

### Production Mode

**Backend:**
```bash
cd backend
NODE_ENV=production npm start
```

**Frontend:**
```bash
cd frontend
npm run build
npm start
```

## License

This project is open source. Feel free to use and modify as needed.

## Author

Created as a YouTube channel analysis tool.

## Contributing

Contributions are welcome! Feel free to submit issues and pull requests.

---

**Note:** This application requires valid YouTube API credentials. Free tier quotas may apply. Check [YouTube Data API pricing](https://developers.google.com/youtube/pricing) for details.
