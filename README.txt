MONEY MARKET FUND — LANDING SITE
================================

Content version : 30 Nov 2026 (last change: FAQ replaced with the 16 client questions)
Packaged        : 4 Dec 2026


WHAT THIS IS
------------
A static website: plain HTML, CSS and JavaScript.
No database, no server code, no build step.


HOW TO PUT IT ONLINE
--------------------
1. Unzip.
2. Upload EVERYTHING in this folder, keeping the subfolders, to the
   hosting's web root (usually "public_html" or "www").
3. Turn on HTTPS (SSL) for the domain.

index.html is the home page.


FILES
-----
index.html          Home page
about.html          About us
benchmark.html      Repo benchmark
privacy.html        Privacy policy (MN / EN switch)
colors_and_type.css Brand colors and typography
app-first.css       Page styles
app-first-phone.css Phone mock-up styles (home page)
app-first.js        Scroll effects, animations, FAQ, live rates ticker
assets/             Logos, partner logos, application form PDFs
team/               Team photos


OUTSIDE SERVICES THE SITE USES
------------------------------
- Google Fonts (Manrope, JetBrains Mono)
- App Store and Google Play download links
- Web app sign-in: https://mmf.moneymarket.mn/sign-in
- Live rates ticker on the home page reads:
  https://mmf.moneymarket.mn/api/public/order_initial/active

  IMPORTANT: that API currently accepts requests only from
  https://mmf.moneymarket.mn. If the landing site runs on a different
  domain, ask the API team to add that domain to the API's
  "Access-Control-Allow-Origin" (CORS) setting. Until then the ticker
  shows the fixed rates written in index.html instead of live ones.


EDITING TEXT
------------
All text is directly in the .html files. Open them in any code editor,
change the text, save, and upload the changed file again.

The "Вэбээр бүртгүүлэх" button (index.html and about.html) points to the
web app sign-in page. If a direct sign-up link exists, put it there.


CHANGES 4 Dec 2026
------------------
- Favicon (favicon.ico, assets/favicon.svg, apple-touch-icon, icon-512)
- Open Graph / Twitter share tags on all pages + assets/og-image.png
  (share URLs assume the site lives at https://moneymarket.mn/ —
   change BASE in the <head> tags if the domain is different)
- Facebook and Instagram links in the footer of every page
