# Ivy Ng — Interactive CV

A public, single-page CV with keyboard-accessible experience tabs and a search field that becomes available after a password prompt. Phone number and email address are omitted; the LinkedIn profile is retained.

## Set the password

Before sharing, edit `index.html` and replace the `ACCESS_PASSWORD` value (`REPLACE_WITH_YOUR_PASSWORD`) with your chosen password. Do not use a password you rely on to protect sensitive information: the site is public, and this client-side prompt can be bypassed by viewing or modifying the page source. The password is also visible in the public repository after you set it. This is only a casual browsing barrier, not authentication or confidentiality.

The page includes `noindex` metadata to discourage search engines from listing it, but that is not a guarantee. A truly protected CV requires server-side authentication and should not be hosted as a public static page.

## Publish with GitHub Pages

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. GitHub Pages will publish `index.html` at the repository’s Pages URL. Configure the password before enabling publication if you want the prompt to function.
