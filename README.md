# HiProgress product landing pages

Product landing pages for the HiProgress Etsy shop, hosted with GitHub Pages.

## Files
| File | What it is |
|---|---|
| `index.html` | Catalog / home page that links to every product page |
| `wedding-bouquet-holder-stand.html` | Bouquet stand, small + large |
| `acrylic-wine-bottle-holder-stand.html` | One-piece V-cut wine bottle stand |
| `tv-remote-control-wall-holder.html` | Remote holder, single / double / triple |
| `images/` | HiProgress logo + `dmitry-claymation.png` (add your claymation picture with exactly this name) |
| `sitemap.xml` | List of all pages for Google and Bing |
| `robots.txt` | Tells search engines where the sitemap is |

## Address
The site is served at `https://products.hiprogress.com/` (GoDaddy CNAME `products` → `dmkrim.github.io`). Keep the `CNAME` file in the repo.

## Publish on GitHub Pages
1. Create a repository named **hiprogress** (lowercase).
2. Upload all files and the `images` folder to the root of the repository.
3. Go to **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
4. After 1–2 minutes the site is live at `https://products.hiprogress.com/`.

## Get found faster
1. **Google Search Console** (search.google.com/search-console): add the property as a *URL prefix* using `https://products.hiprogress.com/`. Verify it with the HTML-tag method by pasting the meta tag into the `<head>` of `index.html`. Then go to **Sitemaps** and submit `sitemap.xml`.
2. **Bing Webmaster Tools** (bing.com/webmasters): you can import the site straight from Google Search Console.
3. Add links to the pages from your Etsy shop "About" section, hiprogress.com and social media. Links help search engines find the pages.

Note: search engines only read `robots.txt` at the root of a domain. On a `github.io/hiprogress/` address it is ignored, which is harmless, because submitting the sitemap in Search Console does the same job. It starts working if you later connect a custom domain such as hiprogress.com.

## Updating
- Prices are deliberately not shown. Every button links to Etsy, so price changes need no updates here.
- Photos load directly from Etsy. If you replace a listing's photos on Etsy, tell Claude so the page can be updated with the new image links.
- When you add new pages, add them to `sitemap.xml` and `index.html`.
