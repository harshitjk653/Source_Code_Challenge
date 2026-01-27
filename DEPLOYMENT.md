# AWS Amplify Deployment Guide

## Problem Fixed ✅

Your Flask application was causing a 404 error on AWS Amplify because:
- **AWS Amplify** is designed for static sites (HTML, CSS, JS)
- **Flask** is a Python backend framework that requires a server
- Amplify doesn't run Python code, it only serves static files

## Solution Applied

Since your Flask app only served a single static HTML file, I've converted it to a pure static site by:

1. ✅ Created `index.html` in the root directory (instead of templates folder)
2. ✅ Fixed the image path from `../static/olypmics.jpg` to `./static/olypmics.jpg`
3. ✅ Created `amplify.yml` to configure AWS Amplify build settings
4. ✅ Added `.gitignore` to exclude unnecessary files

## How to Deploy to AWS Amplify

### Step 1: Commit and Push Changes to Git

```bash
git add index.html amplify.yml .gitignore
git commit -m "Convert to static site for AWS Amplify"
git push origin main
```

### Step 2: Configure AWS Amplify

1. Go to [AWS Amplify Console](https://console.aws.amazon.com/amplify/)
2. Select your app (or create a new one if needed)
3. Go to **App settings** → **Build settings**
4. Make sure the `amplify.yml` file is being used
5. Verify the **baseDirectory** is set to `/` (root)

### Step 3: Redeploy

- AWS Amplify will automatically detect the new commit and redeploy
- Or manually trigger a redeploy from the Amplify console

### Step 4: Verify

Once deployed, your site should be accessible at your Amplify URL:
- The homepage should show the "Olympic Legacy" page
- The background image should load correctly
- The glassmorphism effect should work

## File Structure

```
web-chall-source-code/
├── index.html          ← Main page (root level, not in templates/)
├── amplify.yml         ← AWS Amplify build configuration
├── static/
│   └── olypmics.jpg    ← Background image
├── templates/          ← Old Flask template (can be removed)
│   └── index.html
├── app.py             ← Old Flask app (can be removed)
└── .gitignore
```

## Important Notes

- The Flask files (`app.py`, `templates/`) are no longer needed for deployment
- Keep them if you want to run locally with Flask: `python app.py`
- For static serving, use: `python -m http.server 8080`
- The `static/` folder must remain in the root directory

## Testing Locally

To test the static version locally before deploying:

```bash
# Method 1: Python simple HTTP server
python -m http.server 8080

# Then open: http://localhost:8080
```

## Troubleshooting

If you still get 404 errors after deployment:

1. **Check baseDirectory in Amplify Console:**
   - Go to App Settings → Build settings
   - Ensure baseDirectory is `/` not `/templates`

2. **Check that index.html is in root:**
   - It should be `index.html` not `templates/index.html`

3. **Verify amplify.yml is committed:**
   ```bash
   git ls-files | grep amplify.yml
   ```

4. **Check build logs in Amplify Console:**
   - Look for errors during the build/deploy process

5. **Clear cache and redeploy:**
   - In Amplify Console: Actions → Clear cache and redeploy

## Alternative: Keep Using Flask

If you want to keep using Flask (not recommended for this simple site), you would need to:
- Deploy to **AWS Elastic Beanstalk** (supports Python)
- Or deploy to **AWS EC2** instance
- Or use **AWS Lambda + API Gateway**

But for this simple static site, AWS Amplify is the best choice!

---

**Summary**: Your app now works as a static site compatible with AWS Amplify. Just commit the changes and push to trigger automatic deployment! 🚀
