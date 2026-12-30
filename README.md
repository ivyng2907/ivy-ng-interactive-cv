# Ivy Ng — Interactive CV

A public, single-page CV with keyboard-accessible experience tabs and a search field that becomes available after a password prompt. Phone number and email address are omitted; the LinkedIn profile is retained.

## Set the password

The password is checked against a SHA-256 digest in the page. The current convenience-only password is provided in the handoff; to change it, replace `ACCESS_PASSWORD_SHA256` in `index.html` with the SHA-256 digest of your new password. Do not use a password you rely on to protect sensitive information: this public client-side prompt can be bypassed by viewing or modifying the page source. It is only a casual browsing barrier, not authentication or confidentiality.

The page includes `noindex` metadata to discourage search engines from listing it, but that is not a guarantee. A truly protected CV requires server-side authentication and should not be hosted as a public static page.

## Publish with GitHub Pages

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. GitHub Pages will publish `index.html` at the repository’s Pages URL. Configure the password before enabling publication if you want the prompt to function.
