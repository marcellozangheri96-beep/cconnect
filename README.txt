C-CONNECT WEBSITE
=================

Files included:
- index.html  (main website file)
- logo.jpg    (company logo)

UPLOAD INSTRUCTIONS
-------------------

Option 1: Simple Hosting (Netlify, Vercel, GitHub Pages)
1. Upload both files to the same folder
2. Make sure index.html and logo.jpg are in the root directory
3. Deploy

Option 2: Traditional Web Hosting (cPanel, FTP)
1. Connect to your hosting via FTP or file manager
2. Navigate to public_html (or www folder)
3. Upload both files: index.html and logo.jpg
4. Visit your domain

Option 3: Netlify Drop (Easiest)
1. Go to https://app.netlify.com/drop
2. Drag the entire c-connect-website folder
3. Get instant live URL

FEATURES
--------
- Fully responsive (mobile, tablet, desktop)
- 4 languages: English, Chinese, Italian, Russian
- Single-page design with smooth scrolling
- Contact form (needs backend to process submissions)
- No build step required - works as-is

CUSTOMIZATION
-------------
To change contact email:
Search for "info@c-connect.trade" in index.html and replace

To add form functionality:
Replace the <form> section with your preferred form service:
- Formspree.io
- Netlify Forms
- Google Forms embed

TECHNICAL NOTES
---------------
- Uses Tailwind CSS via CDN
- Uses React via CDN (no build needed)
- Google Fonts: Inter
- All dependencies load from CDN

© 2025 C-Connect
