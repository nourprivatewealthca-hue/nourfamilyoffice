# Nour Private Wealth Canada — Static Website

A responsive, single-page static website prepared for the `nourfamilyoffice` GitHub repository.

## Included

- `index.html` — responsive website with supplied business content, contact information, service links, SEO metadata, social metadata and FinancialService structured data
- `favicon.svg` — browser tab icon
- `site.webmanifest` — basic web app metadata
- `robots.txt` — crawler access instructions
- `sitemap.xml` — one-page sitemap template
- `404.html` — branded not-found page
- `.nojekyll` — prevents GitHub Pages Jekyll processing
- `.github/workflows/pages.yml` — automatic GitHub Pages deployment on pushes to `main`
- `.gitignore` — common local files to exclude

## Important: set the correct public URL before SEO submission

The GitHub account username and final website URL were not provided. Therefore, `robots.txt` and `sitemap.xml` contain a clearly marked placeholder:

`https://YOUR-GITHUB-USERNAME.github.io/nourfamilyoffice/`

After the first successful deployment:

1. Find the live Pages URL in **GitHub → repository → Settings → Pages**.
2. Replace `YOUR-GITHUB-USERNAME` in `sitemap.xml` with your actual GitHub username.
3. In `robots.txt`, uncomment the Sitemap line and replace the placeholder with the real sitemap URL.
4. Commit and push those changes. Do not submit the placeholder sitemap to search engines.
5. If you later use a custom domain, update the sitemap URL to that domain and configure the domain in **Settings → Pages**.

## Deploy on GitHub Pages

1. Open the `nourfamilyoffice` repository on GitHub.
2. Upload the contents of this package to the repository root. Upload the `.github` folder too.
3. Ensure the default branch is named `main`. If it has a different name, edit `branches: ["main"]` in `.github/workflows/pages.yml`.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **GitHub Actions** as the source.
6. Go to **Actions** and confirm that “Deploy static website to GitHub Pages” completes successfully.
7. Open the Pages URL shown by GitHub.

## SEO next steps

- Add the final deployed URL to Google Search Console and verify site ownership.
- Submit the real `/sitemap.xml` URL in Search Console after replacing the placeholder.
- Inspect the homepage URL and request indexing if appropriate.
- Keep page title and description accurate; indexing and ranking are controlled by search engines and are not guaranteed.
- If adding analytics, use a privacy-compliant configuration and publish an appropriate privacy notice.

## Notes

- The site uses the supplied Nour logo hosted on `nourprivatewealth.com` and Google Fonts. Those resources are loaded from their respective hosts.
- Contact details and service links are based on the information supplied for this project.
- No analytics tracker, contact form, or cookies have been added.
- The JSON-LD structured data describes the supplied business name, address, telephone and social profiles. Review it before publishing if any details have changed.
- No canonical URL is set because the final public URL/custom domain is not yet known.
