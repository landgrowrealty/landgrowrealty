# Land Grow Realty – 3BHK Villas, Kharar (website)

A single-page, mobile-friendly website. No build step: just `index.html` and the `images/` folder.

## Put it on GitHub Pages

1. Create a new **public** repository on GitHub (for example `landgrow-website`).
2. Upload **everything in this folder** (`index.html`, `robots.txt`, `sitemap.xml`, `README.md` and the whole `images` folder) to the repository's main branch. Keep `index.html` at the top level, not inside a subfolder.
3. In the repository go to **Settings → Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute the site is live at `https://<your-github-username>.github.io/landgrow-website/`.

## Use your own domain

1. In **Settings → Pages → Custom domain**, type your domain (for example `www.yourdomain.com`) and click **Save**. GitHub creates a `CNAME` file for you.
2. At your domain registrar (GoDaddy, Hostinger, etc.), add DNS records:
   - For `www.yourdomain.com`: a **CNAME** record, host `www`, pointing to `<your-github-username>.github.io`
   - For the bare domain `yourdomain.com`: four **A** records pointing to
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. Wait for DNS to update (from a few minutes up to 24 hours), then tick **Enforce HTTPS** in Settings → Pages.

## After your domain is live (important for SEO)

1. **Put in your domain.** `index.html`, `robots.txt` and `sitemap.xml` contain the placeholder `https://YOUR-DOMAIN.com`. Replace every copy with your real address, for example `https://www.landgrowrealty.com` (no slash at the end). Most editors have "Find and Replace All"; on GitHub, open each file, click the pencil icon and edit.
2. **Tell Google about the site.** Open Google Search Console (search.google.com/search-console), add your domain, verify it with the DNS record it gives you, then go to *Sitemaps* and submit `sitemap.xml`.
3. **Google Business Profile.** Create a free profile at business.google.com with the same name, address and phone as the website (Ground Floor, E-43, Industrial Area, Sector 72, Mohali, Punjab 160071 · +91 70094 47110) and your website link. This is what makes you appear on Google Maps and in "near me" searches.
4. **Test it.** Paste your URL into Google's Rich Results Test (search.google.com/test/rich-results) to check the business details and FAQ are read correctly, and share the link in WhatsApp to check the preview photo.

## What SEO is built in

- Page title and description targeting "3BHK villas in Kharar / Mohali", direct from builder
- Link previews for WhatsApp, Facebook, LinkedIn and X (Open Graph + Twitter card, @LandGrowRealty)
- Structured data Google reads: business (name, address, phone, social profiles), the villa listing with price, and the FAQ
- FAQ section with real buyer questions, which can appear directly in Google results
- `robots.txt` and `sitemap.xml`, a canonical link, descriptive photo text, fast-loading images

## Where to edit things

- **WhatsApp / phone number**: search `7009447110` in `index.html` (buttons, contact details, the business data at the top and `var NUMBER` in the script at the bottom).
- **Address and social links**: search `E-43` and `landgrowrealty`.
- **FAQ**: the questions appear twice, once in the FAQ section and once in the `FAQPage` data near the top. Change both together.
- **Price, booking, registry**: search `69.9`, `9 Lakh`, `April 2027`.
- **Photos**: replace files in `images/` with the same names.

The enquiry form does not store anything. When a visitor taps **Send on WhatsApp**, WhatsApp opens with their details already written in a message to your number.
