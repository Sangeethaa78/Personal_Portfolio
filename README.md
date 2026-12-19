# Sangeetha N — Personal Portfolio
Demo link:https://personalportfolio-five-self.vercel.app

A responsive personal portfolio built with **HTML, CSS and vanilla JavaScript**.

## Included sections
- Home / introduction with profile photo
- About and education
- Technical skills
- Featured projects with demo and repository link areas
- Internship experience
- Certifications and honors
- Contact details and email CTA
- Downloadable resume

## Run locally
1. Extract the ZIP file.
2. Keep `index.html`, `style.css`, `script.js` and the `assets` folder together.
3. Open `index.html` in a browser. No build tools or dependencies are required.

## Important: update project URLs before publishing
The resume contains a GitHub profile URL but does not list direct repository URLs or the deployed AI Mock Interview URL. To avoid inventing links, project cards currently show the GitHub profile and/or a “link to be added” note.

In `index.html`, find each project's `.project-links` block and replace:
- `https://github.com/sangeethaa78` with the direct repository URL for that project.
- The “Demo link to be added” / “Live demo URL to be added” text with an `<a class="project-link" href="YOUR_DEPLOYED_URL" target="_blank" rel="noreferrer">Live demo ↗</a>` link when the deployed URL is available.

## Personal details
The email, phone, LinkedIn and GitHub profile links are taken from the supplied resume. The contact button uses `mailto:nsangeethanatarajan@gmail.com`, so it opens the visitor's default email application addressed to Sangeetha.

## Resume and image
- `assets/Sangeetha_Resume.docx` — copy of the supplied resume.
- `assets/sangeetha-profile.webp` — supplied profile photograph.

## Publish
You can deploy this static site using GitHub Pages, Netlify or Vercel. Upload the complete folder; do not upload only `index.html`, because the stylesheet, JavaScript and assets are required.
