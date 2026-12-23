# Hiba Siraj — Researcher Website

A responsive academic portfolio made with plain HTML, CSS, and JavaScript. No build tools, hosting fees, or third-party JavaScript libraries are needed. Works with GitHub Pages.

## Preview locally

Open `index.html` in your browser. Or, for a local development server, run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish to GitHub Pages

1. Sign into GitHub and create a **public** repository named `YOUR-USERNAME.github.io` (replace `YOUR-USERNAME` with your actual GitHub username). This creates a site at `https://YOUR-USERNAME.github.io/`.
2. Upload **the files and `assets` folder inside** this package to the repository root. (Do not upload the enclosing `researcher-website` directory as an extra layer.)
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**. Choose `main` and `/ (root)`, then save.
5. When GitHub reports that the site is published, follow the live URL shown in Settings → Pages. Deployment may take a few minutes.

For a project repository with another name, the URL is generally `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`. All included asset links are relative so this works too.

## Personalize before publishing

- **Identity:** Confirm the researcher name, degree status, and biography in `index.html`.
- **Affiliation:** Add your institution, department, and research group if you want them shown.
- **Contact:** Replace the placeholder note in the `#contact` section with real links. Example:

  ```html
  <a href="mailto:your.name@university.edu">Email me ↗</a>
  <a href="https://scholar.google.com/citations?user=YOUR_ID">Google Scholar ↗</a>
  <a href="https://github.com/YOUR-USERNAME">GitHub ↗</a>
  <a href="https://www.linkedin.com/in/YOUR-PROFILE/">LinkedIn ↗</a>
  ```

- **Publications:** Verify bibliographic metadata, author lists, manuscript status, and add verified DOI / PDF links. The 2026 manuscript is listed as *in review* based on the information available when the starter website was generated; update that before posting. The shortened 2025 author list should be expanded as desired.
- **Research:** Update project descriptions to reflect current status and approved public descriptions of fieldwork.
- **Teaching:** Replace the topics and placeholder note with confirmed courses, roles, dates, and teaching experience.
- **Headshot:** No headshot is included; the hero uses an original inline SVG instead. You can add a photo later with your consent.
- **Search metadata:** Update the `<title>`, description, and Open Graph metadata in the page `<head>` if you change your site branding.

## Customize the appearance

Colors are CSS variables at the start of `styles.css`. The CSS uses Google Fonts (`DM Sans` and `Manrope`) with system-font fallbacks, so the website remains readable if fonts cannot load. The website uses a permanent dark color palette; there is no light mode or theme toggle.

## File layout

```
index.html          Website content and semantic structure
styles.css          Layout, colors, responsive breakpoints, permanent dark palette
script.js           Mobile menu and footer year
assets/favicon.svg  Small icon for browser tabs
README.md           Setup and editing instructions
```

## Notes

This starter uses no analytics or tracking. Contact and social links intentionally aren't invented. Please review all biographical and citation content before making the repository public.

## Edit all visible text

**Every visible word on the website is real, selectable HTML text.** Open `index.html` in any text editor (including GitHub's pencil editor or VS Code) and change headings, paragraphs, labels, publication entries, navigation, and diagrams directly. The hero's diagram uses SVG for decorative lines and dots, but its four labels are standard HTML `<div class="network-label">` elements. No rasterized text, flattened text images, or canvas-based lettering are used.

To change the diagram labels, search `index.html` for `network-label-local`, `network-label-data`, `network-label-ready`, and `network-label-coord`. Appearance and positioning are controlled by the corresponding CSS classes in `styles.css`. The dark-only colors remain in the `:root` CSS variables, and there is no theme toggle.
