# SmartToolsHub website

## Included
- `index.html` — homepage and browser-based tools.
- `contact.html` — responsive contact page matching the homepage branding.
- `README.md` — setup and publishing notes.

## Contact form setup
The contact page currently uses a `mailto:` handoff because GitHub Pages is static hosting and does not run server-side form processing.

Before publishing:
1. Open `contact.html`.
2. Find `const CONTACT_EMAIL = "YOUR_EMAIL_HERE";`.
3. Replace `YOUR_EMAIL_HERE` with the email address where you want to receive messages.
4. Commit and push the updated file.
5. Test the form on desktop and mobile. The visitor's default email application must be configured.

For a form that submits directly without opening the visitor's email app, connect a form service such as Formspree or build a backend. That requires choosing a provider and configuring its endpoint.

## Publish on GitHub Pages
1. Upload the files in this folder to the root of your `smarttoolshub` repository.
2. In repository Settings → Pages, select Deploy from a branch, choose `main` and `/ (root)`, then Save.
3. Wait for GitHub Pages to deploy, then open your site and test the Contact link.

## Before public launch
- Add/verify the About, Privacy Policy and Terms pages.
- Test all tools and links on desktop and mobile.
- Add analytics only with an appropriate privacy notice/consent where required.
- Do not collect sensitive information through the contact form.
