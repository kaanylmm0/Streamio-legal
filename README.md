# Streamio IPTV Player — GitHub Pages legal package

Package version 1.2 · Updated December 14, 2026

This package contains English Terms of Use, the iPhone/Mac Privacy Policy, and a separate Apple TV (tvOS) Privacy Policy for Streamio IPTV Player. Support: **studiolabss0@gmail.com**.

## Files

- `index.html` — the Terms of Use at the site root.
- `terms-of-use.html` — the permanent Terms of Use page.
- `privacy-policy.html` — the permanent iPhone/Mac Privacy Policy page.
- `privacy-policy-tvos.html` — the permanent Apple TV (tvOS) Privacy Policy page.
- `privacy-tvos.txt` — the matching full plain-text Apple TV policy.
- `privacy-tvos-app-store.txt` — a concise English text version for the Apple TV Privacy Policy metadata field, with a link to the full policy.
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
5. Wait for the Pages deployment to finish, then open the live URLs below and check the page’s update date/version and page content. Refresh the browser if it shows cached content.

The existing URLs remain unchanged:

- [Terms of Use](https://kaanylmm0.github.io/Streamio-legal/terms-of-use.html)
- [iPhone/Mac Privacy Policy](https://kaanylmm0.github.io/Streamio-legal/privacy-policy.html)
- [Apple TV Privacy Policy](https://kaanylmm0.github.io/Streamio-legal/privacy-policy-tvos.html)
- [Site root](https://kaanylmm0.github.io/Streamio-legal/)

Official deployment guidance: [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

The iPhone/Mac app already points to its legal URLs from the purchase screen and About section. Use the full live `privacy-policy-tvos.html` address for the Apple TV policy where a policy URL is requested. Apple also requires privacy policy text for the tvOS platform in the **Apple TV Privacy Policy** field under **App Privacy → Privacy Policy → Edit**; a website URL alone does not fill that text field. The full English text is supplied in `privacy-tvos.txt`, and a concise text version is supplied in `privacy-tvos-app-store.txt`. Review the actual metadata field and publish the full page before relying on its link. If multiple platforms share one listing and one policy URL, the existing `privacy-policy.html` page now clearly links to the Apple TV policy as well. Verify how the actual store record is configured.

Apple TV navigation is available from every legal page through the **Apple TV (tvOS)** tab. Keep all HTML files and the updated CSS together at the site root so the tab and relative links work.

The existing Terms of Use still describe iPhone/Mac. This request adds a tvOS privacy policy; it does not create or register a new custom tvOS EULA.

## Included revisions

December 14 update:

- Added a separate 18-section English policy for the Apple TV version.
- The tvOS purchase model is a one-time paid App Store download; it is distinct from the mobile in-app Pro upgrade.
- No advertising SDK or StoreKit purchase integration was found among the current tvOS target sources.
- The Apple TV policy describes local Keychain credentials, local profile settings, Provider/media connections, active playback state, support and Apple/GitHub processing.
- Added the Apple TV tab to the existing site; existing iPhone/Mac legal article text is unchanged.
- The tvOS policy was authored on direct request. The paragraph-by-paragraph approval history below applies to the previous iPhone/Mac documents.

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

Confirm that actual Provider connections, Pro purchases, advertising settings, consent choices, retention/deletion practices and store privacy disclosures match the policy. Operational AdMob and App Store Connect settings were not inspected during packaging. For tvOS, verify the paid app price and distribution model, store privacy labels and on-device behavior. The public tvOS URL becomes available only after these files are uploaded; it has not been published by this task. If the app's data flows change, update the policy and store declarations together.

## Apple TV publisher checks

The Apple TV policy was checked against `StreamioTV/StreamioTVApp.swift`, `StreamioTV/TVPlayerView.swift`, shared profile/network/catalog/playback sources and the actual StreamioTV target source/framework list. A local source-evidence record is kept outside the public package. Test the final binary on a real Apple TV, including profile removal and Provider connections.

The present tvOS UI does not include an accessible in-app privacy-policy presentation in the inspected sources. Adding a website tab does not add that UI. Before submission, provide an easily accessible policy within the app as required by [Apple Guideline 5.1.1](https://developer.apple.com/app-store/review/guidelines/#privacy), and complete the required Apple TV Privacy Policy text in App Store Connect. The controller-identity issue above remains open. Neither item is resolved by making the app a paid download.

This website work is not a pre-submission audit. Before uploading an app build, run the project's configured compliance guard and complete the manual listing/account checks in the installed app-store-compliance skill. No submission clearance is given by this package.

Official references: [Apple App Review privacy rules](https://developer.apple.com/app-store/review/guidelines/#privacy), [App privacy in App Store Connect](https://developer.apple.com/help/app-store-connect/manage-app-information/manage-app-privacy/), [Apple App Store privacy](https://www.apple.com/legal/privacy/data/en/app-store/).

## Local preview

Open `index.html` directly in a browser, or run the following command from the extracted folder:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:8000/`. Printing the HTML pages uses the included print stylesheet.
