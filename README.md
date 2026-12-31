# Plot Twist Studio

A small, mobile-friendly website for requesting custom prank videos.

## How orders work

Customers fill in the order form and review a prefilled WhatsApp message before sending it to the business. The site does not collect or store form submissions and does not process payments. Agree on the price first, then share bank-transfer instructions privately through WhatsApp.

The WhatsApp contact number is configured in `index.html` in two places: the `whatsappNumber` JavaScript constant and the footer chat link.

## Publish with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose the `main` branch and `/ (root)` folder, then save.
4. Wait for the Pages deployment to finish. The public site URL will appear in the Pages settings.

The website is a static page and needs no build step or dependencies.
