# BantayBayBay 3.0 - Local prototype
React, Vite, Tailwind CSS, Leaflet and LocalStorage. No Firebase, API keys or backend required.

## Run locally
Install Node.js 22, then run `npm install`, `npm run dev`. For production run `npm run build` and `npm run preview`.

## GitHub and Vercel
Extract the ZIP. Upload all files (including src and configuration files) to a GitHub repository, with package.json at its root. Import the repository into Vercel, select Vite, root ./, install npm install, build npm run build, output dist. No environment variables. Deploy. Vercel Hobby is subject to eligibility and quotas.

## Demo workflow
Select Maria Santos (resident), submit a report with a photo and select a map location. Switch to Coastal Officer using the sidebar account selector; verify the report, set severity, assign personnel, add action notes and cleanup evidence. Switch back to see the timeline. Administrator can manage accounts, categories and moderate content. Use Switch / create account to add a local resident profile. All accounts are simulated; no passwords or secure authentication. Sample incidents are fictional.

## Storage and limitations
Reports, compressed photos, comments, likes, profiles, categories and events are saved in LocalStorage. Storage is per browser profile and origin; other devices cannot see changes. Tabs on the same origin receive storage updates. Browser clearing removes data. Photos are limited to approximately 160 KB encoded each; browser quotas vary. Map tiles require internet and compliance with OpenStreetMap tile policy. GPS requires permission and HTTPS (or localhost). Eco points reward verified reports only. Notifications are report timelines, not push alerts. Hotspots are approximate nearby-report clusters, not measured pollution. Do not use for real sensitive data or real emergency reporting. Local roles are not a security boundary. No IndexedDB is used in this version.

## Testing
Store and sample data JavaScript syntax checked. Dependency installation, production build and browser end-to-end testing must be completed locally before deployment.
