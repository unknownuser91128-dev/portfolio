# Penetration Tester Portfolio (Astro)

## Run locally
    npm install
    npm run dev        # http://localhost:4321
    npm run build      # outputs to dist/

## Edit your details
`src/data/profile.ts` (name, role, about, skills, certs, socials, email).

## Add a write-up
1. Copy `src/content/writeups/_TEMPLATE.md.txt` to `src/content/writeups/your-lab-name.md`
2. Fill in the front matter and write the content in Markdown
3. Put screenshots in `public/images/` and reference as `/images/name.png`
4. `git add . && git commit -m "Add write-up" && git push`

Set `draft: true` to hide a write-up. Delete the file to remove it.

## Hosting
Netlify / Cloudflare Pages / Vercel: build command `npm run build`, output directory `dist`.
