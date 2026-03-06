# Tabaxi Character Generator

A web application to generate Tabaxi characters for Dungeons & Dragons 5th Edition.

## Project Structure

This project is organized as a monorepo with two main parts:
- **`frontend/`**: A React application built with Vite and Tailwind CSS.
- **`backend/`**: A Node.js Express server to handle API requests and asset serving.

## Local Development

To run the application locally, you'll need [Node.js](https://nodejs.org/) installed.

1. Install dependencies in the root directory:
   ```bash
   npm install
   ```

2. Install dependencies in the frontend and backend directories (if applicable, currently only frontend has a separate package.json):
   ```bash
   cd frontend
   npm install
   cd ..
   ```

3. Start the development servers (runs both frontend and backend concurrently):
   ```bash
   npm run dev
   ```

The application will be available at:
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:3001

## Deployment Instructions

To deploy this application to production, you have a few hosting options. Below are two common approaches.

### Approach 1: Separate Hosting (e.g., Vercel/Netlify for Frontend, Render/Heroku for Backend)

This is the recommended approach for this architecture.

**1. Deploy Backend (Node.js/Express):**
- Push your code to a GitHub repository.
- Create a new Web Service on a platform like [Render](https://render.com/) or [Heroku](https://www.heroku.com/).
- Set the Root Directory to `backend/`.
- Set the Build Command to `npm install` (if there's a package.json in backend) or ensure the root dependencies cover it.
- Set the Start Command to `node server.js`.
- Once deployed, note your backend URL (e.g., `https://tabaxi-api.onrender.com`).

**2. Deploy Frontend (React/Vite):**
- On a platform like [Vercel](https://vercel.com/) or [Netlify](https://www.netlify.com/), create a new project from your GitHub repository.
- Set the Root Directory to `frontend`.
- Set the Build Command to `npm run build`.
- Set the Output Directory to `dist`.
- **Environment Variable:** Ensure the frontend knows where the backend is. Create an environment variable (e.g., `VITE_API_URL`) set to your backend URL from step 1. Update your frontend API calls to use this variable.

### Approach 2: Monolithic Hosting (Hosting Frontend and Backend together)

If you prefer to host both from the same Node.js server, you must build the frontend and serve it using Express.

1. **Build the frontend:**
   ```bash
   npm run build
   ```
   *(This builds the React app into `frontend/dist`)*

2. **Update `backend/server.js`:**
   Add logic to serve the static frontend files.
   ```javascript
   const express = require('express');
   const path = require('path');
   const app = express();

   // Serve static assets from frontned/dist
   app.use(express.static(path.join(__dirname, '../frontend/dist')));

   // Provide API routes
   app.get('/api/health', (req, res) => {
     res.json({ status: 'ok' });
   });

   // Catch-all route to serve the React app
   app.get('*', (req, res) => {
     res.sendFile(path.join(__dirname, '../frontend/dist', 'index.html'));
   });

   app.listen(process.env.PORT || 3001, () => {
     console.log('Server running');
   });
   ```

3. **Deploy the root directory:**
   Deploy the repository to a Node.js host (like Render or Heroku) with:
   - **Build Command**: `npm run build` (make sure it builds the frontend too)
   - **Start Command**: `npm start` (pointing to `node backend/server.js`)
