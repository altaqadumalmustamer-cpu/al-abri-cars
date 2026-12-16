# Al Abri Cars Showroom

Arabic RTL responsive website for معرض العبري للسيارات – سلطنة عُمان.

## Website pages
- Home and featured vehicles
- Vehicle catalog with search, category filtering and sorting
- Vehicle details
- Sell-your-car enquiry form
- About and contact

## Update before launch
- Replace sample vehicle titles, photos, prices, years and mileage with approved showroom inventory.
- Set the correct WhatsApp number in `CONFIG.whatsapp` in `index.html`.
- Connect the sell-your-car form to Zoho Forms or Zoho CRM. The current form is a front-end demo and does not store submissions.
- Confirm showroom address and business contact details.

## GitHub Pages
The repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`.
In GitHub, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source. Future pushes to `main` will trigger deployment.
