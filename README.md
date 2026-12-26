# Rajal Ladies Wear

A static website for Rajal Ladies Wear. It is made with HTML, CSS, and
JavaScript and does not require a build step or server-side runtime.

## Deploy to Netlify from GitHub

1. Push this folder to a GitHub repository. Keep all image files in the same
   directory as `index.html` (the repository root for this setup). If GitHub's
   upload page will not select a folder, upload the image files themselves.
2. In Netlify, choose **Add new site** → **Import an existing project**, connect
   GitHub, and select the repository.
3. Set the build and publish options:

   | Setting | Value |
   | --- | --- |
   | Build command | Leave blank |
   | Publish directory | `.` |

   If this folder is the repository root, leave the base directory blank. If it
   is inside a larger repository, set the base directory to the path of this
   folder (for example, `static`) and keep the publish directory as `.`.
4. Choose the production branch (usually `main`) and deploy.

Netlify will publish the site whenever new commits are pushed to the selected
branch. The home page is `index.html`. Preserve the exact image filenames and
capitalization used by the HTML; Netlify's Linux hosting treats uppercase and
lowercase letters as different.

## Local preview

Open `index.html` in a browser, or serve this folder with any local static file
server. No package installation or build command is required.
