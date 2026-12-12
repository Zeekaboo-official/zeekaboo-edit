# Zeekaboo – static website for Cloudflare Pages (Direct Upload)

This folder is the complete Zeekaboo shop as a **plain HTML, CSS and JavaScript website**.
No build step, no `npm`, no Wrangler, no server. Upload it in the Cloudflare dashboard and it works.

---

## 1. Before you upload: add your WhatsApp number (required)

Orders are sent to the shop on **WhatsApp**. Checkout stays closed ("Online ordering is paused") until the
shop's WhatsApp number is filled in.

1. Open `assets/data/store-data.js` in Notepad or any text editor.
2. Near the top, find `"whatsapp": ""` and put your number in **international format, digits only**:
   `"whatsapp": "923001234567"` (that is 0300 123 4567 in Pakistan).
3. Fill in `"phone"` and `"email"` the same way (these are shown in the footer and contact page).
4. Save the file.

## 2. Upload to Cloudflare Pages

1. Put this folder into a ZIP **so that `index.html` is at the top of the ZIP** (not inside another folder),
   or use the ready-made `zeekaboo-shop-pages-upload.zip`, which is already zipped this way. Do not add `wrangler.jsonc`, `wrangler.toml` or `package.json`: Pages Direct Upload refuses projects that contain them.
2. Cloudflare dashboard → **Workers & Pages** → **Create application** → **Pages** → **Upload assets**
   (also called "Use direct upload" / "Drag and drop your files").
3. Enter a project name, e.g. `zeekaboo` → **Create project**.
4. Drag in the ZIP file (or the folder) → **Deploy site**.
5. Open `https://zeekaboo.pages.dev` (your project name + `.pages.dev`).

No build settings are needed, and there is nothing to choose for framework or build command.

Good to know:
- Drag-and-drop upload allows up to 1,000 files and 25 MB per file. This website has about 116 files, all small.
- A project created with Direct Upload cannot be switched to GitHub later. That is fine for this website.
- `_headers` and `_redirects` must stay at the top level next to `index.html` (they already are).

**Check on `https://<project>.pages.dev` before connecting your domain:** home page, a category, a product,
add to cart, checkout, the short address `/shop`, and a wrong address (should show "Peekaboo… nothing here").

## 3. Your own domain and SSL (HTTPS)

Do these steps **in this order**. Do **not** create any DNS record by hand before step 2: a CNAME pointing to
`…pages.dev` that was made before the domain is added in Pages gives a "522" error.

### Step 1 – Decide which case you are in

| Your situation | What you can connect |
|---|---|
| **A.** The domain already uses Cloudflare nameservers (it is listed in your Cloudflare account under **Websites / Domains**, status *Active*) | Both `yourdomain.com` and `www.yourdomain.com`. Cloudflare creates the DNS records itself |
| **B.** The domain uses another company's nameservers (Hostinger, GoDaddy, Namecheap, PKNIC, …) | `www.yourdomain.com` (or any subdomain) with one CNAME record at that company. The bare `yourdomain.com` **only** works after moving the nameservers to Cloudflare (then you are in case A) |

To check: Cloudflare dashboard → your domain → **Overview**. "Active" = case A. Not listed, or "Pending" = case B.
The domain must be in the **same Cloudflare account** as the Pages project.

### Step 2 – Add the domain to the Pages project

1. Cloudflare dashboard → **Workers & Pages** → your project (`zeekaboo`) → **Custom domains** tab.
2. **Set up a custom domain** → type `yourdomain.com` → **Continue**.
3. **Case A:** Cloudflare shows the DNS record it will create → **Activate domain**. Done – go to step 3.
   **Case B:** Cloudflare shows a CNAME record to add at your DNS provider. Go to step 2B.
4. Repeat for `www.yourdomain.com`.

### Step 2B – Only for case B (domain at another DNS provider)

At your domain company's DNS panel, add:

| Type | Name / Host | Value / Target | TTL |
|---|---|---|---|
| CNAME | `www` | `zeekaboo.pages.dev` (your project name + `.pages.dev`) | Auto / 3600 |

- If a `www` record already exists (A or CNAME, often pointing to old hosting), **edit it** to the value above
  instead of adding a second one. Two records for the same name conflict. Write down the old value first so you
  can undo it.
- Do **not** touch MX records (email), TXT records (email/verification) or other subdomains. They are unrelated
  to the website and changing them can stop your email.
- To also serve the bare `yourdomain.com`, move the domain to Cloudflare: Cloudflare dashboard → **Add a domain**
  → it copies your existing DNS records → check the list (especially MX/TXT for email) → it shows two nameservers
  → replace the nameservers at your domain company with those two. When the domain shows *Active*, do step 2 for
  `yourdomain.com` (case A).

### Step 3 – Wait for "Active" and SSL

- In **Custom domains**, each domain goes *Verifying* → *Active*. Usually minutes; DNS changes at other
  providers and nameserver moves can take up to 24–48 hours.
- The SSL certificate (https) is free and issued automatically. Nothing to buy or upload.
- If it stays stuck: check for **CAA** records in the domain's DNS. If any exist, they must allow
  `letsencrypt.org`, `pki.goog` and `ssl.com` (both `issue` and `issuewild`), or delete them.
- Case A only: domain → **SSL/TLS** → **Overview** → **Full** or **Full (strict)** is fine. Turn on
  **SSL/TLS → Edge Certificates → Always Use HTTPS**.
- This website already sends HSTS (`Strict-Transport-Security`) from `_headers`, so browsers will keep using https.

### Step 4 – Optional: send `www` to the main address (or the other way round)

Both addresses work once added. To show only one address (better for Google), in case A: domain →
**Rules** → **Redirect Rules** → *Create rule* → template **"Redirect from WWW to root"** (or root to www) →
status **301** → Deploy. (`_redirects` cannot do this, because it only matches paths, not domain names.)

### Step 5 – Web address in robots.txt and sitemap.xml

`robots.txt` and `sitemap.xml` contain `https://zeekaboo.com`. If your address is different, replace it in
both files (Notepad → Find and Replace) and upload again. The rest of the website works on any domain.

### Step 6 – Check the live site

Open `https://yourdomain.com` (and `https://www.yourdomain.com`): padlock shown, home page loads, categories,
a product, add to cart, checkout, `/shop`, and an unknown address showing "Peekaboo… nothing here".
`http://` should switch to `https://`. The old `…pages.dev` address keeps working too.

## 4. Updating the website later

1. Change the files (see section 6).
2. Pages project → **Create deployment** (or **Deployments** → **Upload**) → upload the new ZIP/folder → **Save and deploy**.
   Each upload replaces the whole site. Earlier versions stay listed under **Deployments**, and you can roll back to them.

---

## 5. What works, and what needs a server

| Works in this static website | How |
|---|---|
| Home page, banner slider, shop by age, shop by category, top picks, new arrivals, visit-our-store | Same design and code as before |
| Header, footer, menus, announcement bar, floating WhatsApp button | Same |
| Categories, product lists, product pages, related toys | From `assets/data/store-data.js` |
| Search, age filter, sale filter, sorting, "load more" | In the browser |
| Cart (cart drawer), delivery fees, free-delivery threshold, coupon codes | In the browser, kept on the customer's device |
| Checkout form with all checks (name, mobile number, city, address) | Same form |
| **Placing an order** | The customer taps **Continue to WhatsApp**. The order page then shows **Send order on WhatsApp**, which opens WhatsApp with the full order (items, prices, total, payment method, name, mobile, address). The order is confirmed when you reply |
| Order page and **Track order** | Work on the same phone/computer the order was placed on. Elsewhere, customers ask you on WhatsApp |
| Cash on Delivery, bank/wallet transfer | Bank transfer appears once you fill in `bankAccounts` in `store-data.js`. Customers send the payment screenshot on WhatsApp |
| Information pages (about, contact, shipping, returns, privacy, terms) | Text in `store-data.js` |
| Mobile, tablet and desktop layouts | Same |

| Needs the server version (not in this website) | What you see instead |
|---|---|
| **Admin panel** (orders, products, stock, customers, coupons, settings, staff) | The admin pages are included unchanged, but show the login screen with a note that the admin needs the server. In this static version you edit `store-data.js` instead |
| Orders saved in a database, order emails | Orders arrive on WhatsApp |
| Stock going down automatically after a sale | Update `stock` in `store-data.js` yourself |
| Customer accounts (log in, register, saved addresses, order history) | The pages are there. Submitting the form shows "Customer accounts are not available on this website yet. You can still order as a guest". To hide the Account button, delete the line with `href: '/account'` under `headerButtons` in `assets/js/site-config.js` |
| Online card / JazzCash / Easypaisa payment (PayFast), payment screenshot upload | Not shown. Customers pay on delivery or by bank transfer |

`BACKEND.md` explains how to get those features back with the full server version.

---

## 6. Where to change things

| To change… | Edit |
|---|---|
| **Products, prices, stock, photos, categories, banner slides, store name, phone, WhatsApp, address, hours, delivery fees, cities, information pages, payment options, coupons** | `assets/data/store-data.js` (each part is explained inside the file) |
| Colours, fonts, page width | `assets/css/store/theme.css` |
| Order of the home page sections, header buttons, footer links, WhatsApp texts | `assets/js/site-config.js` |
| Header / footer / cart drawer / category menu (HTML) | `assets/js/store/components/*.js` |
| One home page section (hero slider, trust strip, shop by age, …) | `assets/js/store/sections/home/*.js` |
| Product card | `assets/js/store/product-card.js` |
| Shop, product, checkout, order, track, account pages | `assets/js/store/pages/*.js` |
| Styles of each part | `assets/css/store/*.css` (header, home, products, cart, checkout, order, pages, footer, account, responsive) |
| Logo | `assets/images/logo.svg`, `assets/images/mark.svg`, `assets/js/brand.js` |
| Security headers and cache times | `_headers` |
| Short addresses (/shop, /c/…, /p/…, /page/…) | `_redirects` |

**Adding product photos:** put the photo files in `assets/images/products/` (JPEG or WebP, under ~300 KB each is
best), then in that product's entry in `store-data.js` write, for example:
`"images": [ { "small": "/assets/images/products/teddy.jpg", "large": "/assets/images/products/teddy.jpg" } ]`.
Without photos, the colourful toy drawings are shown, as now.

**Adding a product:** copy one product block in `store-data.js` (from `{` to `},`), give it a **new `id` number**
and a new `slug`, and change the details. Keep the commas between products.

**After every change:** open the site and check it loads. A missing comma or quote in `store-data.js` stops the
shop from loading ("Sorry, the shop could not load"). The browser console (F12) shows the line number.

---

## 7. Folder contents

```
index.html                 Home page
404.html                   "Nothing here" page (Cloudflare shows it for unknown addresses)
pages/                     Shop, category, product details, checkout, order, order tracking, information pages, account pages
admin/                     Admin panel pages (need the server version – see section 5)
assets/data/store-data.js  ★ All shop content: products, categories, slides, settings, pages
assets/js/                 Website scripts (store/, admin/, static/ = the no-server mode)
assets/css/                Styles (store/, admin/)
assets/fonts/              Nunito + Fredoka (self-hosted)
assets/images/  icons/     Logo, mascot, favicon (+ products/ for your photos)
_headers  _redirects       Cloudflare Pages settings (security headers, caching, short addresses)
robots.txt  sitemap.xml    For search engines
README.md  BACKEND.md      These notes (not needed by the website, safe to upload)
```

## 8. Troubleshooting

| Problem | Fix |
|---|---|
| Upload says the project needs a build / mentions a wrangler file | You uploaded the old server project. Upload this folder/ZIP. It has no `wrangler`, `package.json` or `functions` folder |
| The site shows a Cloudflare 404 for everything | `index.html` is not at the top of the ZIP. Zip the **contents** of this folder, not the folder |
| "Sorry, the shop could not load" | A typing mistake in `store-data.js` (missing comma/quote). Press F12 → Console to see the line |
| Checkout says "Online ordering is paused" | Fill in the WhatsApp number (section 1) |
| Changes don't show | Hard-refresh (Ctrl+Shift+R). Styles and scripts may be kept by browsers for up to 1 hour. The shop data is always re-checked |
| "Send order on WhatsApp" opens the wrong number | Check `"whatsapp"` in `store-data.js`: country code + number, digits only |
