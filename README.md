# Land Grow Realty – 3BHK Villas, Kharar (website)

A single-page, mobile-friendly website. No build step: just `index.html` and the `images/` folder.

## Put it on GitHub Pages

1. Create a new **public** repository on GitHub (for example `landgrow-website`).
2. Upload **everything in this folder** (`index.html`, `README.md` and the whole `images` folder) to the repository's main branch. Keep `index.html` at the top level, not inside a subfolder.
3. In the repository go to **Settings → Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute the site is live at `https://<your-github-username>.github.io/landgrow-website/`.

## Use your own domain

1. In **Settings → Pages → Custom domain**, type your domain (for example `www.yourdomain.com`) and click **Save**. GitHub creates a `CNAME` file for you.
2. At your domain registrar (GoDaddy, Hostinger, etc.), add DNS records:
   - For `www.yourdomain.com`: a **CNAME** record, host `www`, pointing to `<your-github-username>.github.io`
   - For the bare domain `yourdomain.com`: four **A** records pointing to
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. Wait for DNS to update (from a few minutes up to 24 hours), then tick **Enforce HTTPS** in Settings → Pages.

## After your domain is live

In `index.html`, change the share-image line so WhatsApp and Facebook previews show the photo:

```html
<meta property="og:image" content="images/share.jpg">
```
to
```html
<meta property="og:image" content="https://www.yourdomain.com/images/share.jpg">
```

## Where to edit things

- **WhatsApp number**: search `917009447110` in `index.html` (3 places: header button, floating button, and `var NUMBER` in the script at the bottom).
- **Price, booking, registry**: search `69.9`, `9 Lakh`, `April 2027`.
- **Photos**: replace files in `images/` with the same names.

The enquiry form does not store anything. When a visitor taps **Send on WhatsApp**, WhatsApp opens with their details already written in a message to your number.
