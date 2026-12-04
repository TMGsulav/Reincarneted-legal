# Reincarnated legal site

Static privacy policy, terms, and account-deletion pages for the Google Play listing.

This repository contains only public legal text. Keep the app repository private.

## Expected public URLs

After GitHub Pages deploys from this repository's `main` branch at the root:

- `https://tmgsulav.github.io/reincarnated-legal/privacy.html`
- `https://tmgsulav.github.io/reincarnated-legal/terms.html`
- `https://tmgsulav.github.io/reincarnated-legal/delete-account.html`

Use the privacy and account-deletion URLs in Play Console. If the repository is renamed,
or a custom domain is added, replace these URLs in the Play Console listing and data-safety
form.

## Deployment

1. Create this repository on GitHub as **Public** on `main`. A free GitHub account can only
   publish Pages sites from public repositories.
2. Upload all files in this directory to the repository root. Do not upload a GitHub
   Actions workflow; this site has no build step.
3. In the GitHub repository, open **Settings > Pages**.
4. Set **Build and deployment > Source** to **Deploy from a branch**.
5. Select branch **`main`** and folder **`/ (root)`**, then save.
6. Wait a minute or two, then open each public URL and confirm it loads without
   authentication (use an incognito window).

All links in the HTML are relative, so the site works from the `/reincarnated-legal/`
subpath without any configuration.

## Content changes

`privacy.html` and the in-app policy at `app/privacy-policy.tsx` in the app repository must
stay in sync. The shared app copy lives in `src/lib/legal.ts`. Update the last-updated date
in all three places, and copy the changed `privacy.html` into this repository, when the
policy changes.
