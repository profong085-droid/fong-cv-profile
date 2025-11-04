# Deployment Guide for sabysmm.com

## Files to Upload

Your website consists of the following files that need to be uploaded:

### Main File:
- `index.html` - The main HTML file (homepage)

### Image Files:
- `1.png.png` - Logo
- `IMG_7456.JPG` - Profile picture
- `unnamed.png` - ABA Bank logo
- `download-logo-icon.png` - ACLEDA Bank logo
- `photo_2025-09-09_06-39-18.jpg` - KHQR code
- `2021_Facebook_icon.svg.png` - Facebook icon
- `Tiktok_icon.svg.png` - TikTok icon
- `Google__G__logo.svg.webp` - Google/Email icon
- `Flag_of_Cambodia.svg.png` - Cambodia flag
- `phone-call-icon-answer-accept-call-icon-with-green-button-contact-us-telephone-sign-yes-button-incoming-call-icon-vector.jpg` - Phone icon

## Deployment Methods

### Method 1: Using cPanel File Manager (Most Common)

1. **Login to your hosting cPanel**
   - Go to your hosting provider's website
   - Login to cPanel (usually at https://sabysmm.com:2083 or https://cpanel.sabysmm.com)

2. **Navigate to File Manager**
   - Find and click "File Manager" in cPanel
   - Navigate to `public_html` folder (or `www` folder depending on your host)

3. **Upload Files**
   - Click "Upload" button
   - Select and upload all files listed above
   - Make sure `index.html` is in the root of `public_html`

4. **Set Permissions**
   - Right-click on `index.html` and set permissions to 644
   - Set all image files to 644 as well

5. **Test**
   - Visit https://sabysmm.com in your browser

### Method 2: Using FTP Client (FileZilla)

1. **Download FileZilla**
   - Download from https://filezilla-project.org/

2. **Connect to Your Server**
   - Host: ftp.sabysmm.com (or your server IP)
   - Username: Your FTP username
   - Password: Your FTP password
   - Port: 21

3. **Upload Files**
   - Navigate to `public_html` or `www` folder on the remote side
   - Drag and drop all files from your local computer to the server

4. **Test**
   - Visit https://sabysmm.com

### Method 3: Using SSH/SFTP (Advanced)

```bash
# Connect via SSH
ssh username@sabysmm.com

# Navigate to web directory
cd public_html

# Upload files using scp from your local machine
scp index.html username@sabysmm.com:~/public_html/
scp *.png username@sabysmm.com:~/public_html/
scp *.jpg username@sabysmm.com:~/public_html/
scp *.webp username@sabysmm.com:~/public_html/
```

## Important Notes

1. **Backup First**: Before uploading, backup any existing files on your server

2. **File Names**: Keep all file names exactly as they are (case-sensitive)

3. **Dependencies**: This website uses:
   - Google Fonts (loaded via CDN - no installation needed)
   - Font Awesome icons (you may need to add the CDN link)

4. **Add Font Awesome**: If icons don't show, add this to the `<head>` section of index.html:
   ```html
   <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
   ```

5. **SSL Certificate**: Make sure your website has an SSL certificate for HTTPS

6. **Test After Upload**: 
   - Check all images load correctly
   - Test the AI chatbot functionality
   - Verify all links work
   - Test on mobile devices

## Troubleshooting

- **Images not showing**: Check file names match exactly (case-sensitive)
- **Page not loading**: Make sure `index.html` is in the root of `public_html`
- **Icons not showing**: Add Font Awesome CDN link to the HTML
- **404 Error**: Verify files are in the correct directory

## Next Steps After Deployment

1. Test all functionality on the live site
2. Submit your site to Google Search Console
3. Set up analytics (Google Analytics)
4. Test page loading speed
5. Optimize images if needed for faster loading

## Contact Information in the Site

The website currently displays:
- Name: Pho ChaiFong
- Phone: 0979450831
- Email: profong085@gmail.com
- ABA Bank: 004378149
- ACLEDA Bank: 0979450831

If you need to update any of this information, edit the `index.html` file before uploading.
