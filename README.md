# Rasai Design — portfolio site

One page, no build step: `index.html`, the logo at `assets/fr-logo.svg`, and the projects in `assets/work/`.

## Edit
- **Projects:** the `projects` list near the bottom of `index.html`. Each entry has a `cover` (what the card shows) and `media` (what opens when you click it; several items get thumbnails).
- **Websites:** `assets/work/pages/` holds one long screenshot per site (`<name>.jpg`) and its thumbnail (`<name>-thumb.jpg`).
- **Print:** `assets/work/print/`.
- **Footer film:** save a film as `assets/footer.mp4` and uncomment the `<video class="closing-video">` line in `index.html`.

## Preview on your computer
```bash
python3 -m http.server 4400
```
Then open http://localhost:4400

## Hosting
The site is served by GitHub Pages from the `main` branch of this repository. Every push to `main` updates the live site within a minute or two.

The custom domain is set in the repository's **Settings → Pages**, and in the `CNAME` file once it is added.

## Contact buttons
The two "WhatsApp" buttons open a chat with +971 58 154 5973, with "Hi Rasai Design, I saw your work." already typed.
To change the number, edit `wa.me/971581545973` in the two buttons in `index.html` (digits only, no + or spaces).
