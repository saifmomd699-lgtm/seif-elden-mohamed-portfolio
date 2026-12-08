# Seif Elden Mohamed — Personal Portfolio

A responsive, dark-purple personal portfolio built with plain HTML, CSS, and JavaScript.

## Project structure

```text
personal-portfolio/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   ├── images/
│   │   └── profile.webp
│   └── certificates/
│       └── computer-hardware-basics.pdf
├── README.md
└── .gitignore
```

## Preview locally

1. Download and extract the ZIP file.
2. Open the `personal-portfolio` folder.
3. Open `index.html` in a modern browser.

For a local development server, you can use the VS Code **Live Server** extension and select **Open with Live Server** on `index.html`.

## Personalize your information

Open `index.html` in a code editor:

- **Email:** Find `your.email@example.com` and replace it with your email address. The email link uses `mailto:`.
- **LinkedIn:** Replace `https://www.linkedin.com/` with your full LinkedIn profile URL. Update the visible placeholder text too.
- **GitHub:** Replace `https://github.com/` with your GitHub profile URL. Update the visible placeholder text too.
- **Name:** The displayed portfolio name is currently `Seif Elden Mohamed`.
- **Profile photo:** Replace `assets/images/profile.webp` with your own image, keeping the same filename, or update the image `src` in `index.html`.
- **Certificate:** The provided certificate is stored at `assets/certificates/computer-hardware-basics.pdf`. The **View Certificate** link points to this relative path. If you replace the certificate, keep the filename or update the link in `index.html`.

The certificate itself is included exactly as supplied. Its printed recipient name is **Seifeldeen Mohamed Abdelhakeem Mohammed Atallah**, which differs from the shorter portfolio display name. Confirm that this is the intended certificate before publishing.

## Publish on GitHub

1. Sign in to GitHub and create a **new public repository** (for example, `seif-portfolio`).
2. Extract the ZIP file on your computer.
3. Open the repository and choose **Add file → Upload files**.
4. Upload the contents of the `personal-portfolio` folder (the `index.html`, `css`, `js`, `assets`, README and `.gitignore` items). Do not upload only the ZIP.
5. Commit the files to the repository's `main` branch.

## Deploy on Vercel

1. Sign in to Vercel using your GitHub account.
2. Choose **Add New → Project**.
3. Import the GitHub repository you just created.
4. For this static HTML site, leave the framework preset as **Other** (or no framework).
5. Leave the build command and output directory empty; the site is served from the repository root.
6. Click **Deploy**.
7. When deployment completes, open the Vercel URL and test the navigation, portrait, and **View Certificate** link.

When you push later changes to the connected GitHub branch, Vercel can automatically redeploy the site.

## Notes

- No build tools or JavaScript frameworks are required.
- The navigation menu adapts to smaller screens.
- The contact links currently contain placeholders. Update them before sharing the public site.
- Google Fonts are loaded from Google Fonts; the page uses fallback fonts if the service is unavailable.
- This package includes the exact portrait and certificate files uploaded for this portfolio.
