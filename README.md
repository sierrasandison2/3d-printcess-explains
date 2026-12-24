# 3D Printcess Explains

Interactive educational tools that make 3D printing concepts easier to understand.

## Preview locally

Open `index.html` in a browser. To preview with an HTTP server, run `python3 -m http.server 8000` from the repository root and visit `http://localhost:8000/`.

## Publish with GitHub Pages

1. Commit and push the site files to `main`.
2. In the GitHub repository, open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/(root)`, then select **Save**.
4. Open the published URL shown in **Settings → Pages**. The default project URL is `https://sierrasandison2.github.io/3d-printcess-explains/`.

[GitHub Pages publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Add a lesson

1. Prototype and refine the interaction in ChatGPT, then export the approved standalone source.
2. Place the lesson at `widgets/<lesson-slug>/index.html`. Keep its behavior and illustration styles with the lesson, and reuse `../../assets/site.css` for the page layout and shared styles.
3. Add a homepage link to `widgets/<lesson-slug>/` and a lesson link back to `../../`. Use relative paths so both links work under the GitHub Pages project URL.
4. Preview the page at a narrow viewport, use its controls with the keyboard, and check that headings, control labels, and changing explanations are available as text.

The first lesson is [First-Layer Filament Squish](widgets/first-layer-filament-squish/).

## Artwork and images

- Use [assets/branding/](assets/branding/) for logos, brand artwork, and icons shared across the site.
- Keep photos and artwork for a specific lesson in that widget's `images/` folder. Put First-Layer Filament Squish print example photos and illustrations in [widgets/first-layer-filament-squish/images/](widgets/first-layer-filament-squish/images/).
