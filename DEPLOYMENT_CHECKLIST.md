# 🚀 Deployment Checklist for sabysmm.com

## Pre-Deployment Checklist

- [ ] Backup existing website files (if any)
- [ ] Have FTP/cPanel credentials ready
- [ ] Verify domain is pointed to correct server
- [ ] SSL certificate is active

## Files to Upload (17 files total)

### HTML File
- [ ] `index.html` (45KB)

### Image Files
- [ ] `1.png.png` (225KB) - Logo
- [ ] `IMG_7456.JPG` (276KB) - Profile picture
- [ ] `unnamed.png` (124KB) - ABA Bank logo
- [ ] `download-logo-icon.png` (19KB) - ACLEDA Bank logo
- [ ] `photo_2025-09-09_06-39-18.jpg` (44KB) - KHQR payment code
- [ ] `2021_Facebook_icon.svg.png` (72KB) - Facebook icon
- [ ] `Tiktok_icon.svg.png` (19KB) - TikTok icon
- [ ] `Google__G__logo.svg.webp` (19KB) - Email icon
- [ ] `Flag_of_Cambodia.svg.png` (118KB) - Cambodia flag
- [ ] `phone-call-icon-answer-accept-call-icon-with-green-button-contact-us-telephone-sign-yes-button-incoming-call-icon-vector.jpg` (21KB) - Phone icon

### Optional Files (not currently used in index.html)
- [ ] `15024.jpg` (107KB)
- [ ] `636354.png` (281KB)
- [ ] `Artboard 2.jpg` (1.4MB)
- [ ] `free-fire-thumbnail.png` (103KB)
- [ ] `telegram_PNG12.png` (80KB)
- [ ] `telegram_PNG12 copy.png` (80KB)

## Upload Steps

1. [ ] Connect to your hosting via cPanel or FTP
2. [ ] Navigate to `public_html` directory
3. [ ] Upload `index.html` to the root of `public_html`
4. [ ] Upload all required image files to the same directory
5. [ ] Verify all files are uploaded successfully
6. [ ] Check file permissions (644 for all files)

## Post-Deployment Testing

- [ ] Visit https://sabysmm.com and verify page loads
- [ ] Check that the logo appears correctly
- [ ] Verify profile picture displays
- [ ] Test all bank account information is visible
- [ ] Verify KHQR code image loads
- [ ] Check all social media icons display
- [ ] Test the AI chatbot functionality
- [ ] Verify all social media links work
- [ ] Test on mobile devices
- [ ] Test on different browsers (Chrome, Firefox, Safari)
- [ ] Check page loading speed
- [ ] Verify all Font Awesome icons display correctly

## Technical Checks

- [ ] HTTPS is working (green padlock in browser)
- [ ] No console errors (press F12 to check)
- [ ] All images load without 404 errors
- [ ] Responsive design works on mobile
- [ ] 3D profile card effect works on mouse movement

## SEO & Performance (Optional)

- [ ] Submit sitemap to Google Search Console
- [ ] Set up Google Analytics
- [ ] Test page speed with PageSpeed Insights
- [ ] Add meta description if needed
- [ ] Optimize images if loading is slow

## Important Notes

⚠️ **Font Awesome Icons**: The website uses Font Awesome icons but may not have the CDN link. If icons don't show, you need to add the Font Awesome CDN to the HTML.

✅ **Quick Fix**: Add this line in the `<head>` section of index.html (after line 8):
```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
```

## Support

If you encounter any issues:
1. Check the DEPLOYMENT_GUIDE.md for detailed instructions
2. Verify file names match exactly (case-sensitive)
3. Clear browser cache and reload
4. Check browser console for errors (F12)

---

**Total Size**: ~1.5MB (all required files)
**Estimated Upload Time**: 1-5 minutes (depending on connection speed)
