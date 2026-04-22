# InnerTune - InnerTube Powered Music App

A modern music streaming application powered by the YouTube InnerTube API (`youtubei.js`).

## Features
- Search for songs and music videos
- Recommended home feed
- Integrated music player with playback controls
- Clean, responsive UI with Tailwind CSS

## Tech Stack
- **Backend**: Node.js, Express, `youtubei.js`
- **Frontend**: React, TypeScript, Vite, Tailwind CSS, Lucide React

## Setup

### Prerequisites
- Node.js (v18+)
- npm

### Installation
1. Clone the repository
2. Install server dependencies:
   ```bash
   cd server
   npm install
   ```
3. Install client dependencies:
   ```bash
   cd client
   npm install
   ```

### Running the App
1. Start the backend server:
   ```bash
   cd server
   npm start
   ```
2. Start the frontend development server:
   ```bash
   cd client
   npm run dev
   ```
3. Open your browser to the URL shown in the terminal (usually `http://localhost:5173`).

## Project Structure
- `server/`: Express backend handling InnerTube API requests.
- `client/`: React frontend providing the user interface.
