# ◈ ZenTime — Smart Study Planner

ZenTime is a premium, adaptive study/work scheduler built on React 19 and Vite. It is designed to construct daily schedules that align with your natural biological circadian rhythm (chronotype), current mood, and energy levels.

ZenTime integrates with **Groq Cloud API** for secure, serverless AI-driven schedule planning and insights, and utilizes **Supabase** for database synchronization.

---

## ✦ Key Features

- **Circadian Rhythm (Chronotype) Alignment:** Customizes your day's schedule based on whether you are an Early Bird (Lark), Midday Owl (Neutral), or Night Owl (Owl).
- **Cognitive State Adaptation:** Tailors the order of tasks and scales break durations (ranging from 5 to 30 minutes) depending on your self-reported mood and energy level.
- **Smart Task Duration Estimation:** Uses Groq's `llama-3.3-70b-versatile` model to analyze your task names and estimate realistic study blocks.
- **Personalized AI Coaching & Insights:** Generates daily motivation and details the specific rationale behind why your schedule is ordered the way it is.
- **Emergency Rescheduling:** Skip a task during your session, and ZenTime will use AI to offer replanning advice and dynamically shift the remainder of your schedule.
- **Progress Tracking & Analytics Dashboard:** Empirically calculates your actual focus peak hour over time and tracks average focus, mood trends, and history.

---

## 🛠 Tech Stack

- **Frontend:** React 19, Vite 8, Custom Glassmorphic CSS UI
- **Database Backend:** Supabase JS SDK
- **AI Core:** Groq Cloud API (running Llama-3.3-70b-versatile with JSON Mode)
- **Deployment Proxy:** Vercel Serverless Functions

---

## 🚀 Local Development Setup

To run ZenTime locally on your machine, follow these steps:

### 1. Clone the repository
```bash
git clone <your-repository-url>
cd zentime-app
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure Environment Variables
Create or edit your local `.env` file in the root of the project:
```env
VITE_GROQ_API_KEY=gsk_...
VITE_SUPABASE_URL=https://...
VITE_SUPABASE_ANON_KEY=eyJhbGci...
```
*Note: You can get a free Groq API key from the [Groq Console](https://console.groq.com/).*

### 4. Start the development server
```bash
npm run dev
```
Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 🌐 Free Deployment on Vercel

ZenTime is pre-configured with a **Vercel Serverless Function** proxy at `/api/groq` (defined in `api/groq.js`). This enables secure proxying of API calls so that your Groq API key is never exposed to the public browser, avoiding browser CORS errors.

To deploy on Vercel for free:

1. Push your repository to **GitHub**.
2. Sign in to [Vercel](https://vercel.com) and click **Add New** $\rightarrow$ **Project**.
3. Import your ZenTime GitHub repository.
4. Add the following **Environment Variables** in Vercel's dashboard:
   - `GROQ_API_KEY`: Your Groq API key.
   - `VITE_SUPABASE_URL`: Your Supabase URL.
   - `VITE_SUPABASE_ANON_KEY`: Your Supabase anonymous key.
5. Click **Deploy**. Vercel will build the React bundle and deploy the API proxy serverless route automatically!
