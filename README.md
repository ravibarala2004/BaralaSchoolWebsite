# Barala Central Public School & Hostel — Official Website & Admin Backend

Official responsive website and staff admin portal for **Barala Central Public School & Hostel, Uniara (Tonk, Rajasthan)** — built for direct GitHub upload and one-click deployment on **Vercel**.

## Project Structure

```text
barala-school-website/
├── api/                     # Vercel Serverless Functions (Backend API)
│   ├── auth.js              # Admin login / logout / session check
│   ├── enquiries.js         # Save & manage Admission & Contact enquiries
│   ├── gallery.js           # Manage Photo Gallery items
│   ├── health.js            # Health & storage mode check
│   ├── news.js              # Manage News & Announcements
│   └── public-data.js       # Public feed for news & gallery
├── data/
│   └── seed.json            # Initial news, gallery categories & default photos
├── lib/
│   ├── auth.js              # Password verification & HMAC cookie sessions
│   ├── http.js              # Request parsing, validation & JSON helpers
│   └── storage.js           # Upstash Redis / Vercel KV + local JSON fallback
├── public/                  # Static frontend served at /
│   ├── assets/
│   │   ├── images/          # Extracted & cleanly named school photos & logo
│   │   ├── posters/         # Video thumbnail posters
│   │   └── videos/          # Campus videos (.mp4)
│   ├── admin.html           # Staff Admin Portal (/admin)
│   ├── admin.css
│   ├── admin.js
│   ├── app.js
│   ├── index.html           # Main school website (/)
│   ├── robots.txt
│   ├── sitemap.xml
│   └── styles.css
├── .env.example
├── .gitignore
├── package.json
├── server.js                # Zero-dependency local Node.js server
└── vercel.json              # Clean URLs & security headers for Vercel
```

---

## How to Upload to GitHub

### Option A: Using GitHub Desktop (Installed on your PC)
1. Open **GitHub Desktop** and sign in to your GitHub account.
2. Click **File → Add Local Repository...** and choose the `barala-school-website` folder.
3. Click **"create a repository"** if prompted, enter commit message `Initial website with backend and admin panel`, and click **Commit to main**.
4. Click **Publish repository**, uncheck *Keep this code private* if you want it public (or keep it private — Vercel supports both!), and click **Publish Repository**.

### Option B: Direct Upload on GitHub.com (No Git needed)
1. Go to [github.com/new](https://github.com/new), name the repository `barala-school-website`, and click **Create repository**.
2. Click **"uploading an existing file"**.
3. Open the `barala-school-website` folder on your computer, select all files and folders inside it (`api`, `data`, `lib`, `public`, `package.json`, `server.js`, `vercel.json`, `.gitignore`, `.env.example`, `README.md`), and drag them into the GitHub upload area.
4. Wait for the files (including `public/assets/videos/*.mp4`) to finish uploading, then click **Commit changes**.

---

## How to Deploy on Vercel (with Database & Admin Login)

1. Go to [vercel.com](https://vercel.com) and sign in with **Continue with GitHub**.
2. Click **Add New → Project**, select your `barala-school-website` repository, and click **Import**.
3. Leave Framework Preset as **Other** and Build Command empty, then click **Deploy**.
4. **Set your Admin Password (Important!):**
   - In your Vercel project, go to **Settings → Environment Variables**.
   - Add `ADMIN_PASSWORD` = your chosen strong password (default is `BaralaAdmin@2026` until you set this).
   - Redeploy once from the **Deployments** tab for the new password to take effect.
5. **Connect Permanent Storage (Free Upstash Redis):**
   - In your Vercel project, open the **Storage** tab → **Create Database** (or **Browse Marketplace**) → choose **Upstash Redis** (free tier).
   - Connect it to your project so `KV_REST_API_URL` and `KV_REST_API_TOKEN` (or `UPSTASH_REDIS_REST_URL` / `UPSTASH_REDIS_REST_TOKEN`) are added automatically.
   - Redeploy once. Enquiries, news posts, and uploaded gallery photos will now persist permanently.

---

## Admin Portal

- Visit **`https://your-site.vercel.app/admin`** (or click **Staff Admin Login** in the website footer).
- Features:
  - View, search, filter, call, WhatsApp-reply, update status (`New`, `Contacted`, `Admitted`, `Archived`), and add staff notes on **Admission Enquiries** and **Contact Messages**.
  - Publish, edit, or delete **News & Announcements** (with optional photo upload).
  - Upload or remove **Photo Gallery** images across all 10 categories (photos are automatically compressed in-browser).

---

## Running Locally (Optional)

If Node.js 18+ is installed:

```bash
node server.js
```

Then open:
- Website: `http://localhost:3000`
- Admin Portal: `http://localhost:3000/admin`
