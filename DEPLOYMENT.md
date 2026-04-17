# HEALTHBOX Deployment Guide

This guide covers deploying HEALTHBOX to various hosting platforms.

## Prerequisites

Before deploying:

1. ✅ Test the production build locally:
   ```bash
   npm run build
   npm run preview
   ```

2. ✅ Ensure all features work correctly
3. ✅ Review security considerations
4. ✅ Update environment variables if needed

## Build for Production

```bash
# Create optimized production build
npm run build

# Output will be in the 'dist' folder
```

The build process:
- Minifies JavaScript and CSS
- Optimizes images and assets
- Generates source maps
- Creates a production-ready bundle

## Deployment Options

### Option 1: Netlify (Recommended)

**Method A: Drag & Drop**
1. Run `npm run build`
2. Go to [netlify.com](https://netlify.com)
3. Drag the `dist` folder to the deploy area
4. Your site is live!

**Method B: Git Integration**
1. Push your code to GitHub
2. Sign in to [Netlify](https://netlify.com)
3. Click "Add new site" → "Import from Git"
4. Select your repository
5. Build settings:
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`
6. Click "Deploy site"

**Custom Domain:**
1. Go to Site Settings → Domain Management
2. Add your custom domain
3. Configure DNS records as instructed

### Option 2: Vercel

1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. Deploy:
   ```bash
   vercel
   ```

**Or use Git Integration:**
1. Push code to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Import your repository
4. Framework preset: Vite
5. Deploy

### Option 3: GitHub Pages

1. Install gh-pages:
   ```bash
   npm install --save-dev gh-pages
   ```

2. Update `package.json`:
   ```json
   {
     "homepage": "https://yourusername.github.io/healthbox",
     "scripts": {
       "predeploy": "npm run build",
       "deploy": "gh-pages -d dist"
     }
   }
   ```

3. Update `vite.config.ts`:
   ```typescript
   export default defineConfig({
     base: '/healthbox/', // Your repo name
     // ... rest of config
   })
   ```

4. Deploy:
   ```bash
   npm run deploy
   ```

5. Enable GitHub Pages:
   - Go to Settings → Pages
   - Source: gh-pages branch
   - Save

### Option 4: Firebase Hosting

1. Install Firebase CLI:
   ```bash
   npm install -g firebase-tools
   ```

2. Login:
   ```bash
   firebase login
   ```

3. Initialize:
   ```bash
   firebase init hosting
   ```
   - Select "Use an existing project" or create new
   - Public directory: `dist`
   - Single-page app: `Yes`
   - Automatic builds: `No`

4. Deploy:
   ```bash
   npm run build
   firebase deploy
   ```

### Option 5: AWS S3 + CloudFront

1. Build the app:
   ```bash
   npm run build
   ```

2. Create S3 bucket:
   - Go to AWS S3 Console
   - Create bucket with unique name
   - Enable static website hosting

3. Upload files:
   - Upload contents of `dist` folder
   - Set permissions to public read

4. Configure CloudFront (optional):
   - Create CloudFront distribution
   - Point to S3 bucket
   - Configure SSL certificate
   - Set up custom domain

### Option 6: Docker

1. Create `Dockerfile`:
   ```dockerfile
   # Build stage
   FROM node:18-alpine AS build
   WORKDIR /app
   COPY package*.json ./
   RUN npm ci
   COPY . .
   RUN npm run build

   # Production stage
   FROM nginx:alpine
   COPY --from=build /app/dist /usr/share/nginx/html
   COPY nginx.conf /etc/nginx/conf.d/default.conf
   EXPOSE 80
   CMD ["nginx", "-g", "daemon off;"]
   ```

2. Create `nginx.conf`:
   ```nginx
   server {
     listen 80;
     server_name localhost;
     root /usr/share/nginx/html;
     index index.html;

     location / {
       try_files $uri $uri/ /index.html;
     }

     # Enable gzip compression
     gzip on;
     gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
   }
   ```

3. Build and run:
   ```bash
   docker build -t healthbox .
   docker run -p 80:80 healthbox
   ```

### Option 7: Traditional Web Server

1. Build the app:
   ```bash
   npm run build
   ```

2. Upload `dist` folder contents to your server

3. Configure web server:

   **Apache (.htaccess):**
   ```apache
   <IfModule mod_rewrite.c>
     RewriteEngine On
     RewriteBase /
     RewriteRule ^index\.html$ - [L]
     RewriteCond %{REQUEST_FILENAME} !-f
     RewriteCond %{REQUEST_FILENAME} !-d
     RewriteRule . /index.html [L]
   </IfModule>
   ```

   **Nginx:**
   ```nginx
   server {
     listen 80;
     server_name yourdomain.com;
     root /var/www/healthbox;
     index index.html;

     location / {
       try_files $uri $uri/ /index.html;
     }
   }
   ```

## Environment Variables

For production deployment with custom configuration:

1. Create `.env.production`:
   ```env
   VITE_APP_NAME=HEALTHBOX
   VITE_APP_VERSION=1.0.0
   ```

2. Variables are embedded at build time
3. Never commit sensitive data to `.env` files

## Post-Deployment Checklist

After deployment:

- [ ] Test all major features
- [ ] Verify routing works (all pages load)
- [ ] Check mobile responsiveness
- [ ] Test on different browsers
- [ ] Verify camera access (requires HTTPS)
- [ ] Check console for errors
- [ ] Test localStorage persistence
- [ ] Verify assets load correctly
- [ ] Test authentication flow
- [ ] Check accessibility features

## Security Considerations

### For Production Healthcare Apps

⚠️ **IMPORTANT:** This demo app uses localStorage and is NOT suitable for production healthcare use without significant modifications.

For production deployment:

1. **Authentication:**
   - Implement proper backend authentication
   - Use JWT tokens or session-based auth
   - Add OAuth/SSO support

2. **Data Storage:**
   - Use encrypted backend database
   - Implement data backup strategies
   - Add audit logging

3. **HIPAA Compliance:**
   - Encrypt data at rest and in transit
   - Implement access controls
   - Add audit trails
   - Sign Business Associate Agreements (BAA)
   - Use HIPAA-compliant hosting

4. **Security Headers:**
   Add to your web server config:
   ```nginx
   add_header X-Frame-Options "SAMEORIGIN";
   add_header X-Content-Type-Options "nosniff";
   add_header X-XSS-Protection "1; mode=block";
   add_header Strict-Transport-Security "max-age=31536000";
   ```

5. **SSL/TLS:**
   - Always use HTTPS
   - Get free SSL from Let's Encrypt
   - Use strong cipher suites

6. **Rate Limiting:**
   - Implement API rate limiting
   - Add CAPTCHA for login forms
   - Monitor for abuse

## Performance Optimization

### Before Deployment

1. **Analyze Bundle Size:**
   ```bash
   npm run build
   # Check dist folder size
   ```

2. **Enable Compression:**
   - Gzip compression (server-side)
   - Brotli compression for modern browsers

3. **CDN Setup:**
   - Use CDN for static assets
   - Enable caching headers

4. **Image Optimization:**
   - Compress images
   - Use modern formats (WebP, AVIF)
   - Implement lazy loading

### Monitoring

Set up monitoring for:
- Uptime monitoring
- Performance metrics
- Error tracking (e.g., Sentry)
- User analytics (optional)

## Continuous Deployment

### GitHub Actions Example

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Production

on:
  push:
    branches: [ main ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        
    - name: Install dependencies
      run: npm ci
      
    - name: Build
      run: npm run build
      
    - name: Deploy to Netlify
      uses: nwtgck/actions-netlify@v2.0
      with:
        publish-dir: './dist'
        production-deploy: true
      env:
        NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}
        NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }}
```

## Rollback Strategy

If issues occur after deployment:

1. **Quick Rollback:**
   - Most platforms (Netlify, Vercel) offer instant rollback
   - Click on previous deployment and promote it

2. **Git Rollback:**
   ```bash
   git revert HEAD
   git push
   # CI/CD will auto-deploy previous version
   ```

3. **Manual Rollback:**
   - Keep backup of previous `dist` folder
   - Re-upload if needed

## Custom Domain Setup

1. **Buy domain** from registrar (Namecheap, GoDaddy, etc.)

2. **Configure DNS:**
   - Add A record or CNAME as instructed by host
   - Wait for DNS propagation (up to 48 hours)

3. **SSL Certificate:**
   - Most platforms auto-provision SSL
   - Or use Let's Encrypt for custom servers

## Support & Troubleshooting

### Common Issues

**Build Fails:**
- Check Node.js version (18+)
- Clear node_modules and reinstall
- Check for TypeScript errors

**Routes Don't Work:**
- Configure server for SPA routing
- Add fallback to index.html

**Assets Not Loading:**
- Check base URL in vite.config.ts
- Verify asset paths are correct
- Check CORS settings

**Performance Issues:**
- Enable compression
- Use CDN for assets
- Implement caching strategy

---

**Need Help?** Check platform-specific documentation or create an issue on GitHub.

**Ready to Deploy?** Choose your platform and follow the steps above! 🚀
