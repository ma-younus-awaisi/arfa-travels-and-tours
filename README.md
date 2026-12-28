# Arfa Travels & Tours

A responsive static website for Arfa Travels & Tours, a travel agency based in Korutla, Jagtial District, Telangana, India.

## Pages

- `index.html` — main homepage and GitHub Pages entry point.
- `About.html` — about the agency, its services, and leadership.

`homepage.html` is retained as the original duplicate of `index.html`.

## Built with

- HTML5
- CSS3
- Bootstrap 5.3.3 (CDN)
- Font Awesome 6.5.2 (CDN)
- Google Fonts (Poppins)
- Google Apps Script web app for the email subscription form

## Run locally

Open `index.html` in a browser, or run a local static server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Create a **public** GitHub repository.
2. Upload the contents of this folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.

GitHub Pages will publish the site at the URL shown in the Pages settings.

## Important notes

- The business contact details shown on the website are intentionally public. Confirm that the business has approved publishing them.
- The subscription feature sends email addresses to a Google Apps Script web app. Its endpoint is visible in the public source code; secure the script and linked spreadsheet independently and do not expose privileged spreadsheet operations.
- The separate travel enquiry form currently has `action="#"` and no server-side submission integration in this static project. It is a visual form only until a submission service/backend is connected.
- The footer contact email and its `mailto:` link have been updated to `arfatravels204@gmail.com`.

## License

No license is included. Unless a license is added, normal copyright restrictions apply.
