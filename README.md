# Memory Map - Legal Documents Website

This folder contains the hosted legal documents for Memory Map's App Store submission.

## Files

- **index.html** - Landing page with links to all legal documents
- **privacy.html** - Privacy Policy (required for App Store Connect)
- **terms.html** - Terms of Service (required for App Store Connect)
- **support.html** - Support and contact information

## Enabling GitHub Pages

### Step 1: Commit and Push

```bash
git add docs/
git commit -m "docs: add hosted legal documents for App Store compliance"
git push origin main
```

### Step 2: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top navigation)
3. Scroll down to **Pages** (left sidebar under "Code and automation")
4. Under "Build and deployment":
   - **Source:** Deploy from a branch
   - **Branch:** main
   - **Folder:** /docs
5. Click **Save**

### Step 3: Wait for Deployment

- GitHub Pages will build your site (usually takes 1-2 minutes)
- You'll see a message: "Your site is live at https://yourusername.github.io/memory-map-ios/"

### Step 4: Get Your URLs

Once deployed, your legal documents will be accessible at:

- **Landing Page:** `https://yourusername.github.io/memory-map-ios/`
- **Privacy Policy:** `https://yourusername.github.io/memory-map-ios/privacy.html`
- **Terms of Service:** `https://yourusername.github.io/memory-map-ios/terms.html`
- **Support:** `https://yourusername.github.io/memory-map-ios/support.html`

Replace `yourusername` with your actual GitHub username.

## Using in App Store Connect

When submitting to App Store Connect:

1. **App Privacy** section:
   - Privacy Policy URL: `https://yourusername.github.io/memory-map-ios/privacy.html`

2. **App Review Information** section:
   - Support URL: `https://yourusername.github.io/memory-map-ios/support.html`

3. **Marketing URL** (optional):
   - `https://yourusername.github.io/memory-map-ios/`

## Custom Domain (Optional)

If you want professional URLs like `memorymap.app`:

1. Register domain (Namecheap, Google Domains, etc.)
2. Add `CNAME` file to docs folder with your domain
3. Configure DNS settings in your domain registrar
4. Update GitHub Pages custom domain setting

## Email Setup

The legal documents reference these email addresses:
- `support@memorymap.app`
- `privacy@memorymap.app`
- `legal@memorymap.app`

**Options:**
1. **Gmail with custom reply-to** (free, temporary)
2. **Email forwarding** from custom domain (if purchased)
3. **Google Workspace** ($6/month, professional)

For now, you can use Gmail and note that these addresses are monitored.

## Testing Your Pages

After GitHub Pages is enabled, test all URLs:

```bash
# Test that all pages load
curl -I https://yourusername.github.io/memory-map-ios/privacy.html
curl -I https://yourusername.github.io/memory-map-ios/terms.html
curl -I https://yourusername.github.io/memory-map-ios/support.html
```

All should return `200 OK`.

## Troubleshooting

**Pages not showing after 5 minutes?**
- Check GitHub Actions tab for build status
- Ensure docs folder is in main branch
- Verify HTML files have no syntax errors

**404 errors?**
- Check file names are lowercase
- Ensure branch and folder settings are correct
- Wait 1-2 minutes after first enabling

**Need to update content?**
- Edit HTML files
- Commit and push changes
- GitHub Pages auto-updates within 1-2 minutes

## Maintenance

- Review legal documents quarterly
- Update "Last Updated" dates when making changes
- Monitor support email addresses regularly
- Keep GitHub Pages enabled for app lifetime
