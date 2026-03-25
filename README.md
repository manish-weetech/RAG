# AI RAG Application

This is a full-stack RAG (Retrieval-Augmented Generation) application built with FastAPI (Backend) and React/Vite (Frontend).

## Deployment Guide

We use a modern, free deployment stack: **Neon.tech** (PostgreSQL Server), **Render.com** (FastAPI Backend), and **Vercel.com** (React Frontend).

### Step 1: Database Setup (Neon)
1. Go to [Neon.tech](https://neon.tech/) and sign up for a free account.
2. Create a new project and select **PostgreSQL**.
3. From the project dashboard, copy your **Connection String** (it should look like `postgresql://USER:PASSWORD@HOST/DB_NAME`). Keep this safe!

### Step 2: Backend Setup (Render)
1. Go to your [Render Dashboard](https://dashboard.render.com/) and click **New > Blueprint**.
2. Connect your GitHub account and select this repository.
3. Render will automatically read the `render.yaml` file in the root directory and begin setting up your backend web service.
4. Go to your new Web Service settings, click on **Environment**, and add your secrets (which replace your `.env` file):
   - `DB_CONNECTION`: *(Paste your Neon connection string from Step 1)*
   - `GEMINI_API_KEY`: *(Paste your Google Gemini API key)*
5. Save changes. Render will now start building the Docker container, run your database migrations (`alembic upgrade head`), and start your API!
6. Once deployed, copy the **Render Web Service URL** (e.g., `https://rag-backend-xxx.onrender.com`) from the top of the dashboard.

### Step 3: Frontend Setup (Vercel)
1. Go to your [Vercel Dashboard](https://vercel.com/) and click **Add New > Project**.
2. Import this same GitHub repository.
3. In the "Configure Project" menu that appears:
   - Look for **Root Directory**, click **Edit**, select the `frontend` folder from the dropdown, and save.
   - Open the **Environment Variables** dropdown and add a new variable named `VITE_API_URL`. Paste the **Render URL** you copied from the end of Step 2.
4. Click **Deploy**. Vercel will build your Vite application and handle all the Single Page Application routing automatically!

---
*Note: Because we are using free tiers, your Render backend server will "spin down" after 15 minutes of inactivity. When you visit your frontend for the first time after a long break, the first API request might take 30-50 seconds while the backend wakes up.*
