# JioHotstar Ad Intelligence Portal
## Deploy in 10 minutes — no coding needed

---

## STEP 1 — Create a free GitHub account
(Skip if you already have one)

1. Go to github.com
2. Click "Sign up"
3. Enter email, password, username
4. Verify your email

---

## STEP 2 — Create a free Vercel account

1. Go to vercel.com
2. Click "Sign Up"
3. Choose "Continue with GitHub" — this connects the two accounts

---

## STEP 3 — Upload this project to GitHub

1. Go to github.com (make sure you're logged in)
2. Click the green "New" button (top left)
3. Repository name: jhs-portal
4. Make sure "Public" is selected
5. Click "Create repository"

Now you'll see a page with your empty repo.

6. Click "uploading an existing file" link
7. Drag and drop ALL the files from this zip into the browser
   (the files are: package.json, vercel.json, api/news.js, public/index.html)
8. Click "Commit changes"

---

## STEP 4 — Deploy on Vercel

1. Go to vercel.com/dashboard
2. Click "Add New Project"
3. Find "jhs-portal" in the list → click "Import"
4. Leave all settings as default
5. Click "Deploy"

Vercel will build and deploy in about 60 seconds.

You'll get a URL like: https://jhs-portal.vercel.app

---

## STEP 5 — (Optional but recommended) Add NewsAPI key for more results

The portal works without a key using Google News RSS.
For more results, add a free NewsAPI key:

1. Go to newsapi.org → Register (free)
2. Copy your API key
3. In Vercel dashboard → your project → Settings → Environment Variables
4. Add: NEWS_API_KEY = your-key-here
5. Click "Redeploy" in Vercel

---

## DONE — Share the URL with your team

Send everyone the Vercel URL.
They open it in any browser — search any client name — see news instantly.
No login, no app, no setup needed on their end.

---

## Your URL will look like:
https://jhs-portal.vercel.app

or if you add a custom name:
https://jhs-intelligence.vercel.app
