# Umrah Budget Planning – Netlify Site

A responsive, single-page UK Umrah planning article with embedded CSS, a left-side table of contents, and the supplied Kaaba photograph.

## Files
- `index.html` — complete article, responsive styling, metadata and navigation
- `kaaba-umrah-planning.webp` — supplied image used below the article title
- `netlify.toml` — static-site publishing configuration

## Deploy to Netlify
### Option A: Manual deploy
1. Extract this ZIP.
2. Open Netlify and choose **Add new site → Deploy manually** (or open Netlify Drop).
3. Drag the extracted project folder, containing `index.html` and the image, into the deploy area.
4. Open the generated `*.netlify.app` address to test the page.

### Option B: Connect a Git repository
1. Create a repository named `umrah-budget-planning-uk`.
2. Upload all project files to the repository root.
3. In Netlify, choose **Add new site → Import an existing project** and connect the repository.
4. Use the default build settings: no build command; publish directory `.`.
5. Deploy the site.

Keep `index.html` and `kaaba-umrah-planning.webp` together in the same root folder. The image path is relative, so the image will load when both files are deployed.

## Link placement
- One contextual link to the Umrah packages page with the unique five-word anchor: **Umrah packages for budget travellers**.
- One homepage link using the brand anchor **Safa Travel**, placed immediately below the fourth H2.
- No other links to those two Safa Travel URLs are included.
