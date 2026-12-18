# Surge — Vercel deployment

Static website; no framework or build step required.

## Deploy to Vercel

1. Extract this ZIP.
2. Upload the contents to a GitHub repository.
3. In Vercel, choose **Add New → Project** and import the repository.
4. Select **Other** as the framework preset. Leave Build Command and Output Directory empty.
5. Deploy.

## Connect the real Windows installer

The main download button and every product download button now point to:

`/downloads/Surge-Setup.exe`

Copy your genuine Windows installer into this folder with this exact filename:

`downloads/Surge-Setup.exe`

Commit and push the file, then redeploy. Vercel will serve it as a download.

**The actual installer is not included in this ZIP.** The uploaded HTML did not contain a Windows `.exe`, so a real installer must be supplied separately. If it is too large for your Git host, use a permanent direct-download URL from file/object storage and the links can be pointed there instead.
