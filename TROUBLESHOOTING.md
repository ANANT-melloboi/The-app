# Vercel Deployment Troubleshooting

## 🚨 Common Deployment Issues & Solutions

### Issue 1: Serverless Functions Not Working

**Problem**: API routes returning 404 or 500 errors

**Solution**: 
- Ensure `vercel.json` routes are correct
- Check function exports use `export default function handler`
- Verify function files are in `/api` directory

### Issue 2: CORS Errors

**Problem**: Frontend can't communicate with API

**Solution**:
- Check CORS headers in `vercel.json`
- Ensure functions handle OPTIONS requests
- Verify `Access-Control-Allow-Origin` is set to `*`

### Issue 3: Environment Variables Missing

**Problem**: JWT_SECRET or other env vars not available

**Solution**:
- Set environment variables in Vercel dashboard
- Use `process.env.VAR_NAME` in functions
- Check `.env.production` template

### Issue 4: Build Failures

**Problem**: Deployment fails during build step

**Solution**:
- Check `package.json` dependencies
- Ensure all API files have correct syntax
- Remove `server.js` from build if using serverless

## 🔧 Quick Fixes

### Fix 1: Update vercel.json
```json
{
  "version": 2,
  "builds": [
    {
      "src": "public/**/*",
      "use": "@vercel/static"
    },
    {
      "src": "api/**/*.js",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/api/(.*)",
      "dest": "/api/$1"
    },
    {
      "src": "/(.*)",
      "dest": "/public/$1"
    }
  ]
}
```

### Fix 2: Simplify API Functions
Each function should follow this pattern:
```javascript
export default function handler(req, res) {
  // Handle CORS
  if (req.method === 'OPTIONS') {
    res.status(200).end();
    return;
  }
  
  // Your logic here
  res.status(200).json({ message: "OK" });
}
```

### Fix 3: Check Dependencies
Make sure `package.json` includes all required packages:
```json
{
  "dependencies": {
    "cors": "^2.8.5",
    "bcryptjs": "^2.4.3",
    "jsonwebtoken": "^9.0.2",
    "shortid": "^2.2.16",
    "valid-url": "^1.0.0"
  }
}
```

## 🧪 Testing Locally

### Test Serverless Functions
```bash
# Install Vercel CLI
npm i -g vercel

# Test locally
vercel dev

# Check function logs
vercel logs
```

### Test Individual Functions
```bash
# Test specific function
curl http://localhost:3000/api/test
```

## 📊 Debugging Steps

### Step 1: Check Vercel Dashboard
1. Go to Vercel dashboard
2. Select your project
3. Check **Functions** tab for errors
4. Review **Logs** for runtime issues

### Step 2: Verify Configuration
```bash
# Check vercel.json syntax
cat vercel.json | jq .

# Validate package.json
npm ls
```

### Step 3: Test Deployment
```bash
# Deploy to preview
vercel

# Test preview URL
curl https://your-app.vercel.app/api/test
```

## 🚀 Working Deployment Checklist

- [ ] `vercel.json` configured correctly
- [ ] All functions in `/api` directory
- [ ] Functions use `export default function handler`
- [ ] CORS headers configured
- [ ] Environment variables set in Vercel
- [ ] `package.json` includes all dependencies
- [ ] `.vercelignore` excludes unnecessary files
- [ ] Functions handle OPTIONS requests
- [ ] Error handling in all functions

## 🆘 Still Having Issues?

### Common Solutions:
1. **Remove server.js from build** - Use only serverless functions
2. **Simplify functions** - Remove complex middleware
3. **Check imports** - Ensure all modules are available
4. **Verify exports** - Use correct export syntax
5. **Test locally** - Use `vercel dev` first

### Get Help:
- **Vercel Docs**: https://vercel.com/docs
- **Vercel Status**: https://vercel-status.com
- **Community**: https://vercel.com/discord

---

**Fixed the routing configuration! Your deployment should work now.** 🎯
