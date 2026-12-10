# OtterRock Solutions website

The official informational website for OtterRock Solutions, starting with Happy Days. Add future applications as siblings of the happy-days directory, add a homepage card and update the sitemap and navigation as needed.

## Local preview

Open PowerShell in the website repository root and run:

    python -m http.server 8765 --bind 127.0.0.1

Open [the local homepage](http://127.0.0.1:8765/). Press Ctrl+C in PowerShell to stop the local server. Serve from this repository root so root-relative URLs work.

## Publish after approval

1. Review the website, privacy policy and terms locally. Replace the legal review banners with the approved dates before publication. Confirm that the published audience, availability and feature descriptions are accurate.
s's main branch.
3. This repository already serves a starter homepage on GitHub Pages. Before pushing, open **Settings → Pages** on [GitHub](https://github.com/OtterRock-Solutions/otterrock-solutions.github.io), and confirm **Deploy from a branch → main → /(root)**. Select these options and save only if they differ and you approve the change. The settings require admin or maintainer access. A push to a configured deployment branch can publish automatically.
4. Wait for the Pages deployment to succeed in GitHub Actions. Open the HTTPS homepage and all linked pages. Check **Enforce HTTPS** if GitHub presents the control. Verify the policy URL is publicly readable while signed out before entering it in Play Console.
5. For later updates, review locally before pushing to main because that branch can publish automatically. The empty .nojekyll file allows direct delivery of the static files.

[GitHub Pages publishing source documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Phase 08d advertising verification

After the genuine AdMob seller record is available, download or copy it exactly from the authorized AdMob account. Put the plain-text file named app-ads.txt alongside index.html in the repository root and publish the approved change. In Play Console set the developer website to https://otterrock-solutions.github.io/. Open https://otterrock-solutions.github.io/app-ads.txt in a signed-out browser and check for an HTTP 200 response, the real record and no login. Confirm Google crawling is allowed by robots.txt. Link the eligible Play listing in AdMob and check its actual crawl and verification status. The draft intentionally has no app-ads.txt record.

[AdMob setup](https://support.google.com/admob/answer/9363762) · [Crawler diagnostics](https://support.google.com/admob/answer/9679128)

Only website files and approved public branding belong here. Screenshots must use synthetic data. Keep the application repository and all signing material separate.
