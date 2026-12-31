# Plot Twist Studio

A small, mobile-friendly website for requesting custom prank videos.

The page includes an original animated concept preview. It is clearly labeled as an illustration, not filmed customer footage.

## How orders work

Customers fill in the order form and review a prefilled WhatsApp message before sending it to the business. The site does not collect or store form submissions and does not process payments. Agree on the price first, then share bank-transfer instructions privately through WhatsApp.

The WhatsApp contact number is configured in `index.html` in two places: the `whatsappNumber` JavaScript constant and the footer chat link.

## Publish with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose the `main` branch and `/ (root)` folder, then save.
4. Wait for the Pages deployment to finish. The public site URL will appear in the Pages settings.

The website is a static page and needs no build step or dependencies.

## Google Search

Indexing is not automatic or immediate. The site includes a sitemap at `/sitemap.xml` and allows crawling in `robots.txt`. Add the site to Google Search Console, verify ownership, submit the sitemap URL, and request indexing of the homepage. Google decides when and whether to show it in results.
