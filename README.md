# ProstaSense website

A plain HTML website. No build step: upload these files as they are.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Home, with the "Am I due?" check and the family invitation |
| `where-to-test.html` | Free screenings with SOMI |
| `families.html` | How to talk to him, and the invitation |
| `employers.html` | Workplace health days for employers and HMOs |
| `research.html` | Evidence, SOMI outreach figures, publications, the pilot |
| `team.html` | Omoniyi Lawson and Dr. Moyinoluwa Akinwumi |
| `privacy.html` | Privacy notice |
| `assets/` | Logo, favicon and photos |

## Publish on GitHub Pages

1. Create a new public repository on GitHub, for example `prostasense`.
2. Choose **Add file > Upload files**, drag in everything in this folder (including the `assets` folder and `.nojekyll`), and commit.
3. Go to **Settings > Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main**, folder **/ (root)**, and save.
4. After a minute or two the site is live at `https://<your-username>.github.io/prostasense/`.

To use your own domain, add it under **Settings > Pages > Custom domain** and follow GitHub's DNS instructions.

## Things to change before or after launch

- **WhatsApp number.** Every button uses SOMI's line `2347078199819`. When ProstaSense has its own number, find and replace `2347078199819` in all `.html` files.
- **Yoruba, Igbo and Hausa phrases** on `families.html` are drafts. Have a native speaker check each one.
- **Privacy notice** (`privacy.html`) should be reviewed by SOMI and, ideally, someone familiar with the Nigeria Data Protection Act before launch.
- **Team bios** on `team.html`: Omoniyi and Dr. Akinwumi should each approve their own.
- **Research figures** on `research.html` are from SOMI's website (December 2026). Update them as new outreach data comes in.

## Photo credits

Photos from Unsplash: Random Institute, Leroy Skalstad, Dotun S., John Onaeko.
