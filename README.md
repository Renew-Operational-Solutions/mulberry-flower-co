# Mulberry Flower Co. website

Static website for Mulberry Flower Co., a wedding and event florist in Wichita, Kansas.

## What's here

- `public/` – the whole website (HTML, CSS, images, PDFs). Everything in this folder is published as-is.
- `public/index.html` – the home page.
- `public/styles.css` – colors, fonts and layout.
- `public/images/` – photos and logo.
- `public/files/` – the downloadable pricing guide and DIY Bride guide.
- `wrangler.jsonc` – tells Cloudflare to publish the `public/` folder.

The inquiry form is a Jotform embedded in the page (form 263256506530050).

## Publishing on Cloudflare

1. In Cloudflare, go to **Workers & Pages → Create → Import a repository** and pick this repo.
2. Leave the build command empty. The deploy command is `npx wrangler deploy`.
3. Every change pushed to `main` republishes the site automatically.

## Editing text

Open `public/index.html` on GitHub, click the pencil icon, change the words, and commit. Cloudflare updates the live site in about a minute.

## Updating prices

Prices live only in the PDF. To change them, replace `public/files/wedding-pricing-guide.pdf` with a new PDF of the same name and commit. The website button keeps working with no other changes.
