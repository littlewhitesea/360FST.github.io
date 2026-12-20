# 360FST

Static project page for *360FST: Fusing Spherical and Style LoRAs for Stylized 360-Degree Panoramic Image Generation*.

Keep `index.html` and `static/` together at the root of the GitHub Pages publishing directory. No installation or build step is required.

## Publication updates

- Place the full paper at `static/pdfs/paper.pdf`. The page checks the PDF over HTTP or HTTPS and reveals the Paper link when the server responds with a PDF. The local file preview skips this check.
- Once the repository is public, remove the `hidden` attribute from the anchor with `id="code"` in `index.html`. Its URL comes from the manuscript.
- Replace the manuscript citation in `#bibtex-code` with the official entry once available. Update the citation metadata in the page head at the same time.
- For social sharing, change the relative Open Graph image URL to the final absolute URL after choosing the GitHub Pages repository name.

## Figures

The four scenes come from the trigger order example, the street comparison and the feature injection study. The framework and four-style comparison are shown separately. The five source PDFs are under `static/pdfs/`.

The images in `static/images/` are extracted from those figures. For higher-resolution viewing, replace the four `*-result.webp` files with the original equirectangular outputs, keeping their names and aspect ratio. The web viewer reads these files directly. The optional `static/js/file-textures.js` contains preview copies only for local file URLs.

Layout adapted from the [Academic Project Page Template](https://github.com/eliahuhorwitz/Academic-project-page-template) and [Nerfies](https://nerfies.github.io/) under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Inter is provided under the SIL Open Font License in `static/fonts/OFL.txt`.
