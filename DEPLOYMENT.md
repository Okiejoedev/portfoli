# 🚀 Vercel Deployment Guide

This guide will help you deploy your Joseph Chima Okeoma portfolio website to Vercel.

## 📋 Prerequisites

1. **GitHub Account**: Create a free account at [github.com](https://github.com)
2. **Vercel Account**: Create a free account at [vercel.com](https://vercel.com)
3. **Git Installed**: Make sure Git is installed on your system

## 🗂️ Project Structure

Your project is already structured correctly for Vercel:

```
joseph-chima-okeoma-portfolio/
├── src/app/                 # Next.js App Router pages
├── src/components/            # React components
├── public/                   # Static assets
├── next.config.ts            # Next.js configuration
├── package.json              # Dependencies and scripts
├── tailwind.config.ts        # Tailwind CSS configuration
├── tsconfig.json             # TypeScript configuration
├── vercel.json              # Vercel configuration
├── .vercelignore            # Files to ignore on Vercel
└── README.md                # Project documentation
```

## 🚀 Deployment Steps

### Method 1: Automatic Deployment (Recommended)

#### Step 1: Push to GitHub
```bash
# Initialize Git repository (if not already done)
git init
git add .
git commit -m "Initial commit: Complete portfolio website"
git branch -M main

# Add your GitHub repository
git remote add origin https://github.com/yourusername/joseph-chima-okeoma-portfolio.git
git push -u origin main
```

#### Step 2: Connect to Vercel
1. Go to [vercel.com](https://vercel.com)
2. Click "Add New..." → "Project"
3. Import your GitHub repository
4. Vercel will automatically detect it's a Next.js project
5. Click "Deploy"

#### Step 3: Configure Environment (if needed)
Vercel will automatically build and deploy your site. No additional configuration needed!

### Method 2: Manual Deployment

#### Step 1: Install Vercel CLI
```bash
npm i -g vercel
```

#### Step 2: Build and Deploy
```bash
# Build the project
npm run build

# Deploy to Vercel
vercel --prod
```

## ⚙️ Vercel Configuration

Your `vercel.json` is already configured:

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": ".next",
  "installCommand": "npm install",
  "framework": "nextjs",
  "regions": ["hkg1"]
}
```

## 🌐 Custom Domain (Optional)

### Step 1: Add Domain on Vercel
1. Go to your Vercel project dashboard
2. Click "Settings" → "Domains"
3. Add your custom domain (e.g., `josephchimaokeoma.com`)

### Step 2: Update DNS
Add the following DNS records:
```
Type: CNAME
Name: @
Value: cname.vercel-dns.com
```

## 🔄 Automatic Updates

Once connected, Vercel will automatically:
- Deploy on every push to `main` branch
- Create preview URLs for pull requests
- Roll back on deployment failures

## 📊 Performance Optimization

Your portfolio is optimized for Vercel:
- ✅ Edge Functions for API routes
- ✅ Automatic image optimization
- ✅ Built-in CDN
- ✅ Gzip compression
- ✅ HTTP/2 support

## 🐛 Troubleshooting

### Build Errors
```bash
# Check for TypeScript errors
npm run type-check

# Check for linting errors
npm run lint

# Build locally first
npm run build
```

### Common Issues
1. **Image Loading**: External images are configured in `next.config.ts`
2. **Environment Variables**: Add any needed variables in Vercel dashboard
3. **Build Timeout**: Increase build timeout in Vercel settings if needed

## 📈 Monitoring

After deployment:
- Check Vercel Analytics for performance
- Monitor Core Web Vitals
- Set up error tracking (optional)

## 🎉 Success!

Your portfolio will be live at:
- **Vercel URL**: `https://your-repo-name.vercel.app`
- **Custom Domain**: `https://your-domain.com` (if configured)

## 📞 Support

- **Vercel Docs**: [vercel.com/docs](https://vercel.com/docs)
- **Next.js Docs**: [nextjs.org/docs](https://nextjs.org/docs)
- **GitHub Issues**: Report issues in your repository

---

*Your professional portfolio is ready to impress the world! 🚀*