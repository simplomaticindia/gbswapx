# GBSwapX Full-Stack Deployment Instructions

## For Node.js Hosting Providers

### Requirements:
- Node.js 18+ support
- npm/yarn package manager
- Port configuration support

### Deployment Steps:

1. **Upload all files** to your hosting provider
2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Set environment variables** (if needed):
   ```
   NODE_ENV=production
   PORT=3000 (or your hosting provider's port)
   ```

4. **Start the application**:
   ```bash
   npm start
   ```

### File Structure:
```
your-app/
├── index.js (Node.js server)
├── package.json
├── public/ (static files)
│   ├── index.html
│   └── assets/
└── DEPLOYMENT_INSTRUCTIONS.md
```

### Features:
✓ Full React frontend
✓ Node.js/Express backend
✓ Live cryptocurrency price API
✓ Individual coin pages with charts
✓ All static features from the static version

### Hosting Provider Recommendations:
- **Vercel** (easiest for this type of app)
- **Netlify** (with functions)
- **Railway**
- **Render**
- **DigitalOcean App Platform**
- **Heroku**

### For Traditional Web Hosts:
If your hosting provider supports Node.js applications, follow their specific deployment guide for Node.js apps.

### Port Configuration:
The app will run on the port specified by your hosting provider's PORT environment variable or default to port 5000.

## Support:
For hosting-specific issues, consult your hosting provider's Node.js deployment documentation.