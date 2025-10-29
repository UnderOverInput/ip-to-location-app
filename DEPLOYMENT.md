# Deployment Guide - Vercel

## Quick Deployment Steps

Since CLI deployment is having issues, here's how to deploy via the Vercel Dashboard:

### 1. Go to Vercel Dashboard
Visit: https://vercel.com/new

### 2. Import Your Repository
- Click "Import Git Repository"
- Select your GitHub account
- Choose: `UnderOverInput/ip-to-location-app`
- Click "Import"

### 3. Configure Project
- **Framework Preset**: Next.js (should be auto-detected)
- **Root Directory**: `./` (leave as default)
- **Build Command**: `npm run build` (should be auto-filled)
- **Install Command**: `npm install --legacy-peer-deps`

### 4. Add Environment Variable
Before deploying, click on "Environment Variables" and add:

```
Name: IPSTACK_API_KEY
Value: c0eb490edaf9c5b712a13606902da6b7
```

Make sure to check all three environments:
- ✅ Production
- ✅ Preview
- ✅ Development

### 5. Deploy
Click "Deploy" button and wait 1-2 minutes.

### 6. Get Your Live URL
Once deployed, you'll get a URL like:
`https://ip-to-location-app-xxx.vercel.app`

## Alternative: Deploy via Git Push

Since your code is already on GitHub's main branch, Vercel can auto-deploy on every push:

1. Connect your repository once via the dashboard (steps above)
2. Every future push to `main` will automatically deploy
3. Pull requests will get preview deployments

## Troubleshooting

If build fails:
- Check that the environment variable `IPSTACK_API_KEY` is set correctly
- Ensure install command is: `npm install --legacy-peer-deps`
- Check build logs for specific errors

## Your API Key
Your IPStack API key is: `c0eb490edaf9c5b712a13606902da6b7`
