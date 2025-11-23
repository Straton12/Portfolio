==============================================================================
PORTFOLIO WEBSITE - STRATON A. AMBAKA
==============================================================================

Version: 2.0
Author: Straton A. Ambaka
Role: Data Scientist & Geospatial Developer
Date: November 2025

------------------------------------------------------------------------------
1. OVERVIEW
------------------------------------------------------------------------------
This is a professional portfolio website built to showcase data science projects, 
geospatial analytics, and machine learning expertise. It features a modern, 
responsive design with a dark theme, glassmorphism effects, and interactive 
elements like particle backgrounds and typing animations.

The project also includes a print-optimized Curriculum Vitae (CV) page.

------------------------------------------------------------------------------
2. FILE STRUCTURE
------------------------------------------------------------------------------
/portfolio-root/
│
├── index.html              # Main Portfolio Website (Home, About, Projects)
├── cv.html                 # Printable CV / Resume Page
│
├── assets/                 # Folder for external resources (optional)
│   └── img/                # (Optional) Folder for icons/favicons
│
├── image.jpeg              # Your Profile Picture
├── Kenya_project.jpg       # Project Screenshot: Kenya Projects Monitor
├── Claim.JPG               # Project Screenshot: Insurance AutoML
├── Hospital.JPG            # Project Screenshot: Maternity Access
├── Strathmore.jpg          # Education Image: Strathmore University
├── Maseno.jpg              # Education Image: Maseno University
│
└── README.txt              # This documentation file

------------------------------------------------------------------------------
3. HOW TO RUN (LOCAL)
------------------------------------------------------------------------------
This is a static website (HTML/CSS/JS). You do not need a server to view it.

1. Ensure all image files listed above are in the same folder as index.html.
2. Double-click "index.html" to open the portfolio in your web browser.
3. Double-click "cv.html" to open the CV page.

------------------------------------------------------------------------------
4. DEPLOYMENT GUIDE
------------------------------------------------------------------------------
To make this website live on the internet, you can use free hosting services like 
GitHub Pages, Vercel, or Netlify.

OPTION A: GitHub Pages (Recommended)
1. Create a new repository on GitHub (e.g., "my-portfolio").
2. Upload all files (index.html, cv.html, images) to the repository.
3. Go to Settings > Pages.
4. Under "Source", select "main" branch and save.
5. Your site will be live at: https://<your-username>.github.io/my-portfolio/

OPTION B: Netlify / Vercel
1. Create an account on Netlify or Vercel.
2. Drag and drop your project folder onto their dashboard.
3. The site will deploy instantly.

------------------------------------------------------------------------------
5. CUSTOMIZATION
------------------------------------------------------------------------------
To edit the content, open "index.html" or "cv.html" in any text editor 
(VS Code, Notepad++, Sublime Text).

> CHANGING IMAGES:
   Replace the image files in the folder with your own images, but keep the 
   file names exactly the same (e.g., "image.jpeg", "Claim.JPG"). 
   This is the easiest way to update images without touching the code.

> UPDATING TEXT:
   Search for the text you want to change (e.g., "About Me") in the HTML file 
   and replace it.

> UPDATING LINKS:
   Search for "href=" to find links. Replace the URL inside the quotes.
   Example: <a href="https://new-link.com">

------------------------------------------------------------------------------
6. CREDITS & LIBRARIES USED
------------------------------------------------------------------------------
This project uses the following open-source libraries via CDN:

- Bootstrap 5.3 (Grid & Layout)
- Bootstrap Icons (UI Icons)
- AOS (Animate On Scroll)
- Particles.js (Background Network Effect)
- Typed.js (Typewriter Effect)
- GLightbox (Image Lightbox)
- Isotope (Project Filtering)
- PureCounter (Animated Statistics)
- Google Fonts (Outfit & JetBrains Mono)

------------------------------------------------------------------------------
7. CONTACT
------------------------------------------------------------------------------
For support or inquiries regarding this codebase:
Email: amodorastraton@gmail.com
GitHub: https://github.com/Straton12