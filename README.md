# camdenadams.xyz

Static personal website for Camden Luke Adams, designed for GitHub Pages and the custom domain `camdenadams.xyz`.

## Publish with GitHub Pages

1. Create a GitHub repository and push this repository to it.
2. Open **Settings → Pages** in GitHub.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the repository root (`/`).
5. Confirm the custom domain is `camdenadams.xyz` and enable **Enforce HTTPS** when it becomes available.

GitHub's required `CNAME` file is already included.

## DNS records

At the domain registrar, add GitHub Pages' current apex-domain records from GitHub's official documentation. Also add a `www` CNAME pointing to `<github-username>.github.io` after the repository owner is known.

## Google Search setup

The site includes canonical metadata, `ProfilePage` and `Person` JSON-LD, `robots.txt`, and `sitemap.xml`. After deployment:

1. Add `camdenadams.xyz` as a Domain property in Google Search Console.
2. Verify ownership using the DNS TXT record Google provides.
3. Submit `https://camdenadams.xyz/sitemap.xml`.
4. Inspect `https://camdenadams.xyz/` and request indexing.

Do not add a fabricated Google verification value to the HTML; use the unique value provided by Search Console.

## Identity source

The file `assets/headshot.png` is a byte-for-byte copy of the approved source image and must not be modified or overwritten. Any future variants must use separate filenames.
