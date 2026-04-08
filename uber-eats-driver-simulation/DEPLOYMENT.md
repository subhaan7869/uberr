# Step 1: Install Node.js and Vercel CLI

## Option A: Install Node.js (Recommended)

1. **Download Node.js**: Go to https://nodejs.org and download the LTS version
2. **Install Node.js**: Run the installer with default settings
3. **Verify Installation**: Open Command Prompt and run:
   ```bash
   node --version
   npm --version
   ```

## Option B: Use Node.js from IDE Terminal

1. **Open IDE Terminal**: Use the integrated terminal in your code editor
2. **Check if Node.js is available**: Run `node --version`
3. **If not available**: You may need to restart your IDE or system

## Step 2: Install Vercel CLI

Once Node.js is available, install Vercel CLI:

```bash
npm install -g vercel
```

## Step 3: Login to Vercel

```bash
vercel login
```

This will open your browser to authenticate with Vercel.

## Step 4: Deploy the App

Navigate to your project directory and run:

```bash
cd c:/Users/subhaan/Downloads/uber-eats-driver-simulation
vercel --prod
```

## Troubleshooting

### If `node` command not found:
- Restart your computer after installing Node.js
- Add Node.js to system PATH
- Use IDE integrated terminal instead of system terminal

### If `vercel` command not found:
- Make sure Vercel CLI installed globally: `npm list -g | grep vercel`
- Try using `npx vercel` instead of `vercel`

### Alternative: GitHub Deployment

1. Push code to GitHub repository
2. Go to https://vercel.com/dashboard
3. Click "New Project"
4. Connect your GitHub account
5. Select the repository
6. Deploy with default settings

## Next Steps

After successful deployment, Vercel will provide you with:
- **Production URL**: Your live app URL
- **Dashboard**: Monitor deployment and analytics
- **Automatic deployments**: On future git pushes

Your app will be live and accessible worldwide!
