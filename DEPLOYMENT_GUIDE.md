# Deploying Market-Lens Online

Your website is now ready to go live! Here's how to deploy it to Market-Lens.com:

## Quick Start: Deploy to Vercel (Recommended - Free & Easy)

Vercel is the easiest way to deploy Node.js apps. It's free, fast, and handles everything automatically.

### Step 1: Prepare Your Project
1. Initialize git if you haven't already:
   ```
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. Push to GitHub:
   - Create a GitHub account (if you don't have one)
   - Create a new repository called "market-lens"
   - Push your code to GitHub

### Step 2: Deploy to Vercel
1. Go to https://vercel.com
2. Click "Sign Up" and choose "Continue with GitHub"
3. Click "Import Project"
4. Select your "market-lens" repository
5. Click "Deploy"
6. Wait for deployment to complete (usually 1-2 minutes)

### Step 3: Connect Your Domain
1. Buy the domain "Market-Lens.com":
   - Go to https://namecheap.com or https://godaddy.com
   - Search for "market-lens.com"
   - Purchase it (~$9-12/year)

2. Point domain to Vercel:
   - In Vercel dashboard, go to your project settings
   - Click "Domains"
   - Add "market-lens.com"
   - Vercel will give you nameserver instructions
   - Go back to your domain registrar and update nameservers

3. Wait 24-48 hours for DNS to propagate
4. Your site will be live at https://market-lens.com

---

## Alternative: Deploy to Railway (Also Easy)

### Step 1: Push to GitHub (same as above)

### Step 2: Connect to Railway
1. Go to https://railway.app
2. Sign up with GitHub
3. Click "New Project"
4. Select "Deploy from GitHub repo"
5. Choose your "market-lens" repository
6. Railway auto-detects Node.js and deploys

### Step 3: Connect Domain
1. In Railway dashboard, click "Settings"
2. Add custom domain in "Domain" section
3. Buy market-lens.com (same as above)
4. Update nameservers on domain registrar to point to Railway

---

## Alternative: Deploy to Render (Free & Simple)

1. Go to https://render.com
2. Click "New Web Service"
3. Connect GitHub repo
4. Set Name: "market-lens"
5. Click "Create Web Service"
6. Add custom domain (after buying market-lens.com)

---

## Alternative: Deploy to Heroku (Paid, But Reliable)

1. Go to https://www.heroku.com
2. Sign up and create new app
3. Connect GitHub
4. Enable auto-deploy
5. Add domain in app settings

---

## Important Files for Deployment

✅ Your project has everything needed:
- `server.js` - Web server (supports environment variables)
- `package.json` - Dependencies
- `index.html`, `app.js`, `styles.css` - Frontend files
- `.gitignore` - Ignores unnecessary files

---

## Quick Checklist

- [ ] Initialize Git and create GitHub account
- [ ] Push code to GitHub repository
- [ ] Create Vercel/Railway/Render account (pick one)
- [ ] Deploy project (usually one-click)
- [ ] Buy market-lens.com domain
- [ ] Update domain nameservers or DNS records
- [ ] Wait for DNS propagation (24-48 hours)
- [ ] Visit https://market-lens.com ✨

---

## Environment Variables for Production

If you need environment variables, create a `.env` file:
```
PORT=3000
NODE_ENV=production
```

For deployments, set these in your hosting dashboard instead of `.env`.

---

## Questions?

Most hosting platforms have excellent documentation. Start with **Vercel** - it's the easiest and free tier is generous!
