# Deployment Configuration Notes

## Required Server-Side Configuration

### Permissions Policy Headers

To fix permissions policy violations for accelerometer and devicemotion APIs, add the following HTTP headers to your server configuration:

```
Permissions-Policy: accelerometer=(), devicemotion=(), gyroscope=()
```

**For Netlify deployment:**
Add to `netlify.toml`:

```toml
[[headers]]
  for = "/*"
  [headers.values]
    Permissions-Policy = "accelerometer=(), devicemotion=(), gyroscope=()"
```

**For Vercel deployment:**
Add to `vercel.json`:

```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "Permissions-Policy",
          "value": "accelerometer=(), devicemotion=(), gyroscope=()"
        }
      ]
    }
  ]
}
```

**For Express/Node.js server:**
Add to your express configuration:

```javascript
app.use((req, res, next) => {
  res.setHeader(
    "Permissions-Policy",
    "accelerometer=(), devicemotion=(), gyroscope=()",
  );
  next();
});
```

## TikTok SDK Updates

If TikTok embed issues persist, consider updating to the latest TikTok embed SDK version by checking the official TikTok for Developers documentation.

## Performance Optimizations Applied

- ✅ Fixed fetchPriority prop warnings (changed from camelCase to lowercase)
- ✅ Added React Router v7 future flags for smooth migration
- ✅ Fixed preload resource usage with proper `as` attributes
- ✅ Added conditional checks for TikTok embed element existence
- ✅ Removed console spam and debug logs for production readiness
- ✅ Added safety checks for TikTok embed initialization

## Manual Actions Required

1. Update server configuration with Permissions Policy headers
2. Monitor for any remaining TikTok SDK errors in production
3. Consider implementing analytics tracking for 404 errors if needed
