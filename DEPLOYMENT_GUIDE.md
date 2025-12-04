# Deployment Guide

This package is ready to deploy to Netlify using a Git-backed workflow.

## Steps (quick)
1. Create a GitHub repository (e.g., `susan-investment-site`).
2. Commit and push the contents of this folder to the repo root.
3. On Netlify: **New site from Git** → choose Git provider → select the repo → Deploy.
4. In Netlify site settings → Environment variables, add:
   - `SENDGRID_API_KEY` = <your_sendgrid_api_key>
   - `TO_EMAIL` = support@yourdomain.com
   - `FROM_EMAIL` = no-reply@yourdomain.com
5. Test the contact form (it uses `/.netlify/functions/contact`).

## Manual deploy (drag & drop)
You may drag & drop the static files into Netlify for a manual deploy, but serverless functions require Git-based deploys.
