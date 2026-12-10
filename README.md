# Streamio IPTV Player — GitHub Pages legal package

Version 1.1 · Last updated December 10, 2026

This package contains English Terms of Use and a Privacy Policy for Streamio IPTV Player. Support: **studiolabss0@gmail.com**.

## Files

- `index.html` — the Terms of Use at the site root.
- `terms-of-use.html` — the permanent Terms of Use page.
- `privacy-policy.html` — the permanent Privacy Policy page.
- `terms.txt` and `privacy.txt` — matching plain-text copies.
- `styles.css` — responsive and print styles, with system fonts.
- `.nojekyll` — serves the static files without a Jekyll build.
- `README.md` — this upload guide and publisher notes.

There are no scripts, analytics tags, advertising, web forms or external fonts in the legal pages. GitHub Pages itself processes hosting connection information as explained in the policy.

## Update the existing site

1. Extract the ZIP on your computer.
2. Open the existing **kaanylmm0/Streamio-legal** repository on GitHub.
3. Upload the extracted files to the same publishing folder as the existing `index.html`, replacing the corresponding old files. Upload the files, not the ZIP itself. Do not move the HTML files into another subfolder.
4. Commit the changes and keep the existing working Pages configuration. If branch publishing is used, the expected configuration is **Settings → Pages → Deploy from a branch → main → /(root)**, provided those are the actual branch and folder in this repository.
5. Wait for the Pages deployment to finish, then open both live URLs below and check the page’s update date/version and page content. Refresh the browser if it shows cached content.

The existing URLs remain unchanged:

- [Terms of Use](https://kaanylmm0.github.io/Streamio-legal/terms-of-use.html)
- [Privacy Policy](https://kaanylmm0.github.io/Streamio-legal/privacy-policy.html)
- [Site root](https://kaanylmm0.github.io/Streamio-legal/)

Official deployment guidance: [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

The app already points to these URLs from its purchase screen and About section. App Store Connect's Privacy Policy URL should use the live `privacy-policy.html` address.

## Included revisions

- Personal name removed from the public document bodies, headers and footers.
- Country-specific references requested for removal are absent.
- Terms section 19 uses the approved short wording on applicable law and user rights.
- Terms section 22 uses **Support:** followed by the email address.
- The requested recipient bullet was removed from Privacy section 10.
- All 22 Terms sections were reviewed and approved in the chat.
- Privacy sections 1–15 were reviewed and approved in the chat. Sections 16–20 retain the previous English wording, with the requested removals, following the request to create the package now. Those five sections have not received individual review in the chat.

## Publisher notes

**Controller identity remains unresolved.** The personal name was removed at the publisher's request, and no company or legal entity has been invented in its place. The legal identity and necessary contact details of the responsible controller still need to be established where applicable. A product name and support email alone should not be treated as proof that all disclosure duties have been satisfied. See the [Data Protection Commission's explanation of controller identification](https://www.dataprotection.ie/en/individuals/know-your-rights/right-be-informed-transparency-article-13-14-gdpr).

The package preserves the requested edits; those edits do not change legal obligations that apply to the operator. This is a technically prepared static-site package, not a legal-compliance or store-submission clearance.

The pages use Apple’s Standard EULA as the software-license framework and provide supplementary App-specific terms. They do not register a custom EULA in App Store Connect. Relevant sources: [Apple Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/) and [Apple custom EULA minimum terms](https://www.apple.com/legal/internet-services/itunes/dev/minterms/).

Confirm that actual Provider connections, Pro purchases, advertising settings, consent choices, retention/deletion practices and store privacy disclosures match the policy. Operational AdMob and App Store Connect settings were not inspected during packaging. If the app's data flows change, update the policy and store declarations together.

## Local preview

Open `index.html` directly in a browser, or run the following command from the extracted folder:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:8000/`. Printing the HTML pages uses the included print stylesheet.
