# The Higher Place website

Three files, no folders:

| File | What it is |
|---|---|
| `worker.js` | The whole website: pages, forms, admin dashboard and backend. You never edit it. |
| `wrangler.jsonc` | One small settings file. You paste your database ID into it once. |
| `README.md` | This guide (setup, content audit, picture list, launch checklist). |

It runs free on Cloudflare (a Worker plus a D1 database) with **no credit card**, deployed from GitHub. All content is managed in the dashboard at `/admin`.

---

## Set up (about 15 minutes, no secrets or extra services to configure)

Your database is already connected: the Database ID is filled in inside `wrangler.jsonc`, and the admin login is built in, so nothing needs setting up in Cloudflare except deploying.

### 1. GitHub
1. Sign in at github.com → **New repository** → name it **`hpcweb12`** → choose **Private** → **Create repository**.
2. Click **uploading an existing file**, drag in the three files (`worker.js`, `wrangler.jsonc`, `README.md`) and click **Commit changes**.

### 2. Deploy on Cloudflare
1. Sign in at dash.cloudflare.com → **Workers & Pages → Create → Import a repository**.
2. Connect GitHub and choose `hpcweb12`.
3. Name the Worker exactly **`hpcweb12`** (it must match `wrangler.jsonc`). Keep the other defaults and click **Deploy**.
4. When the build finishes you get an address like `hpcweb12.yourname.workers.dev`.

### 3. Sign in and secure the login
1. Open your address once so the site loads its content, then go to **`/admin`**.
2. Sign in with **Login ID `higherplaceuk`** and **password `thp2000`** (built in, nothing to create). The eye icon on the password box shows what you type.
3. **Immediately** open **Account & admins** and replace the default password with your own (10+ characters). Until you do, a yellow warning shows on every dashboard page.
4. Optional: add more admins in **Account & admins**.

> **Important:** `thp2000` is a short, shared default that is written in the site code. Anyone who knows it, and who finds your `/admin` page, could sign in until you change it. Change it on day one. Sign-in attempts are rate-limited, but a strong password is your real protection.

### 4. Your own domain (optional)
Worker → **Settings → Domains & routes → Add → Custom domain**. The domain must use Cloudflare's free DNS. The free `workers.dev` address costs nothing. Read the launch checklist first.

## Latest update: surveys with QR codes, faster images
* **Surveys & forms** (dashboard > Surveys & forms): build a form with multiple choice, checkboxes, dropdown, short or long answer boxes, Yes/No, rating scale, email, number and date questions. Each form gets its own page at `/survey/your-title` with a QR code, a big-screen mode and "How to respond" steps.
* **Live responses** in the dashboard (refreshes every few seconds), with summary charts, individual responses and **Download Excel** / **Download Word**.
* **Faster images:** built-in photos recompressed, longer browser caching, and new dashboard uploads are compressed harder.

* **Public Surveys page** at `/surveys` (menu: Get involved > Surveys and feedback, and the footer). It lists every Open survey with Take the survey and Share buttons. Each survey page also has WhatsApp, Email, Facebook, X and Copy link buttons, and Google can find it. To keep one off the list (link and QR still work), untick "List this form on the public Surveys page".
* New forms now start as **Open**. In the dashboard, **Share** (in the list or inside a form) gives the link plus WhatsApp, Email and Facebook buttons.

* **QR code on every survey page** (desktop and phone). Every form gets its own unique QR code automatically; it always points to that form's page.
* **Download the QR code** (admins only) as **PNG with title**, **PNG code only**, or **SVG** (sharp at any size, for posters). Find it in the dashboard on each form's card (Share & QR code), inside the form, on the Responses tab, or on the survey page itself while signed in.
* **Easier sharing:** copy link, WhatsApp, Email, Text message, Facebook and X, in the dashboard and on every survey page. Quick Open / Close button on each card.
* **Cleaner survey pages:** question count and time estimate, a progress bar, Clear answers, and a thank-you screen with a Share button.

### How to run a survey (admin)
1. `/admin` > **Surveys & forms** > **Create a form**.
2. Add a title and your questions. Set **Status** to **Open** and press **Save**.
3. Press **Open QR page**, then **Show on big screen**.
4. Watch answers arrive under **Responses**, and download them as Excel or Word.
5. Set **Status** to **Closed** when you have finished.

### How to respond (members)
1. Scan the QR code with your phone camera, or open the link.
2. Tap your answers, or type them in the boxes.
3. Press **Submit** and wait for the thank-you message.

### Updating a site that is already live on hpcweb12
Replace `worker.js` in your GitHub repo with the new one (**Add file > Upload files > Commit changes**). Cloudflare redeploys by itself. The new database tables are created automatically and nothing existing is changed.

## What's new in this version (hpcweb12)
* **Our team:** email addresses are centred and stay inside each card. The Trustees sentence is one line on laptop and desktop (it wraps on tablets and phones).
* **New here > What to expect:** photo added to the Kids & Family-Friendly Environment box.
* **Cookie pop-up** at the bottom on first visit (Accept / Cancel / Ignore), with a **Cookie settings** link in the footer to change the choice later. The cookie policy page explains it.
* **Moving verse banner** is at the very top of every page and stays pinned while scrolling.
* **Photos:** the offset "second page" edge behind header images, photos and video thumbnails is replaced with a soft shadow.

## Previous version (hpcweb10)
* **Built-in master login** (`higherplaceuk` / `thp2000`) that works the moment the site is deployed, with no Cloudflare secrets to create. It sits on top of the normal login system (your own admins, password reset by another admin, and so on). Change its password under **Account & admins**; after that the default stops working.
* **Show / hide (eye) button on every password box** in the dashboard.
* **Page header photos:** every main page now has a suitable photo at the top (About, Beliefs, Our story, Our team, New here, FAQs, What's on, Give, Prayer, Get involved, Contact, Young Adults, Students, THP Kids, Young at Heart, Internships, Sermon library, Pastor Paul's blog, plus event pages and blog posts). Change any of them in the dashboard: Pages → edit → **Header picture**.
* **New here → Your journey at The Higher Place:** each step (Come, Connect, Grow, Serve) now has a photo.
* 13 more of your photos are built in and placed.
* Everything from before is kept (photos across the site, pop-ups, quotes banner, language bar, YouTube feed, newsletter sign-ups and so on).

* **Feedback update (brand and layout)**
  * Colours now follow the THP white and blue brand throughout: buttons, page headers, illustrations, calendar and the footer (a brighter royal blue with a white edge so it stands apart from the page).
  * Home page: wide photo of different backgrounds in the header (change it under **Settings > Pictures on pages > Home page header photo**), more spacing, shorter text, and a picture beside the welcome text. More space between headings, text and buttons on every page.
  * **Messages and Stories** is now its own page (Church life menu). Pastor Paul's blog keeps the updates and links to it. The Sermon library is unchanged.
  * **Building Project** page (About us menu), with a video slot: paste the YouTube link under **Settings > Links > Building project page: YouTube video link**. The photos are editable under Settings > Pictures on pages.
* **Languages:** Portuguese (Português) added to the language bar. It works on every page, including the home page and footer, in the same way as French, Spanish and Chinese.
* **Version 10 (third update)**
  * **Church bulletin calendar** on the What's on page (just above the footer): a month grid with every day and week, a Week view, month and year pickers, hover previews, a day panel and 3D motion. Add items in the dashboard under **Bulletin and announcements** (date, optional last day, time, place, colour/type, caption, summary, picture, button). Events from **Events** appear on it automatically. You can edit, remove or add anything. The heading, introduction and the Sunday service marker are under **Settings > What's on page**.
  * Each announcement has its own page at `/bulletin/your-title` with picture, caption, details, add to calendar and share buttons.
  * **Prayer page:** YouTube video added just above the footer. Change or clear the link under **Settings > Links > Prayer page: YouTube video link**.
* **Version 10 (second update)**
  * **Vision 2030 page** (About us menu, `/vision-2030`): shows the booklet on the page and lets visitors download it, plus highlights from the booklet. Upload the PDF in the dashboard: **Settings > Links > Vision 2030 booklet > Upload PDF**, then press **Save settings**. (You can also paste a Google Drive share link instead.) The cover picture is under Settings > Pictures on pages.
  * **What's on > Featured events grid:** in the dashboard open **Events**, tick **Feature this event in the grid**, and choose the grid size under **Settings > What's on page** (2 x 3, 3 x 3 or 4 x 3). Only events you add appear. No empty boxes are ever shown. Events not marked as featured still appear in the list below the grid.
  * **Event pages** redesigned: bigger header picture, key details card, add to calendar (file and Google Calendar), directions, share buttons, more events, and an enquiry form. New event fields: end time, cost, hosted by.
* **Version 10 update**
  * Page headers: the picture beside each page title is larger and always shows the whole photo (wide or tall). Change it per page in the dashboard under **Pages > Header picture**.
  * Home page "Find your community" tiles, the footer "Stay in the loop" picture, the home header photo and every other picture can be uploaded, replaced or removed under **Settings > Pictures on pages** (or **Look and branding**).
  * Our Team: the 12 core team members now live under **Team** in the dashboard (photo, role and email are all editable; add or remove people there).
  * Our story: YouTube video added above "Key dates in our journey". Change or clear the link under **Settings > Links > Our story page: YouTube video link**.
  * New motion and pop-ups: back-to-top button, animated "Join us this Sunday" slide-in, header photo float and shapes, animated headings, hover lifts, plus pop-ups on the sermon library and blog posts.
* **Our team page → Our core team:** a grid of 12 team cards (portrait, name, role and a clickable email that opens the visitor's email app), followed by the line about Trustees. The portraits are built into `worker.js` (see `CORE_TEAM`). Anyone you add under **Team** in the dashboard also appears at the end of the grid.
* **Home page → Find your community:** the six tiles (THP Kids, Students, Young Adults, Young at Heart, Prayer, Get involved) now show real photos instead of the illustrated placeholders. The photos are built into `worker.js` (see `TILE_PHOTO`).

## Updating from an earlier version
Keep using the **same database** (same Database ID in `wrangler.jsonc`) and all content and messages carry over; the new version updates what it needs automatically. Create the Worker `hpcweb12` from the new repo and open the new address. No secrets need adding.

## Running costs
Everything uses Cloudflare's free plan at the time of writing: the Worker (100,000 requests/day) and D1 (5 GB storage, millions of reads/day). A church site stays far inside this. No card is asked for. You can confirm limits on Cloudflare's pricing pages.

## Using the dashboard (/admin): step by step

Sign in at `your-address/admin` with your **Login ID and password**. Everything you save appears on the website straight away. The dashboard also has a **How to…** page with these same guides.

**Change the service time, venue, address or contacts**
1. Click **Settings**. 2. Edit **Service and venue** (or **Contact and charity**). 3. Click **Save settings** at the bottom.

**Show an announcement bar:** Settings → **Announcement bar** → tick *Show*, type the message (and an optional link) → Save settings. Untick to remove.

**Add an event:** **Events → + Add event** → title, start date/time, place, description, optional picture and booking link → **Save**. It shows on Home and What's On and disappears after its date. (Two December services are saved as hidden drafts; open them, check the details and tick *Show on the website*.)

**Write a blog post:** **Blog posts → + Add blog post** → title, date, short summary, post text (blank line between paragraphs; `## ` before a line makes a heading) → **Save**.

**Add a sermon or video:** latest YouTube uploads appear automatically. To add one by hand: **Sermons & videos → + Add message** → paste the YouTube link → Save.

**Edit page wording (Our story, Young Adults, Kids…):** **Pages →** *Edit* → change text, quote, facts, picture → Save. **+ Add page** creates a new page and lets you choose its menu.

**Change pictures:** Upload on the page/event/setting itself, or use **Home photo grid** and **Settings → Pictures on pages**. Upload your logo in **Settings → Look and branding**.

**Quotes banner / pop-ups / giving links:** Settings → **Moving quotes banner**, **Pop-ups**, **Giving**.

**Messages, prayer requests, newsletter sign-ups:** **Messages** (new items have a dot) → open one → *Reply by email*, *Mark as read* or *Delete*. **Download spreadsheet (CSV)** exports them (e.g. into Mailchimp).

**Hide instead of delete:** untick *Show on the website* and Save.

**Reorder things:** items with an *Order* box (FAQs, values, team…) show smallest numbers first.

### Forgot your password? (no email service needed)
* Ask another admin to open **Account & admins** and click **Reset password** beside your name.
* If you are locked out of everything and the built-in master login was changed: in Cloudflare, Worker → **Settings → Variables and secrets**, add a secret called `ADMIN_PASSWORD` (any long code). It then works as a **recovery key** on the sign-in screen under **Forgot your password?** (enter the login ID, the recovery key and a new password).
* Until the master password is changed, the built-in login always gets you in.

### Adding or removing admins
**Account & admins** → *Add another admin* (Login ID and a temporary password; email optional). Remove others with *Remove*. Changing a password signs that account out everywhere.

### Locked out completely?
Use the recovery key described above. Or, in Cloudflare, open your D1 database and run the console command `DELETE FROM admins;`. The built-in login (`higherplaceuk` / `thp2000`) then works again, so change its password straight away.

## Honest limitations
* Pictures are stored in the database (card-free file storage isn't available), so each is limited to about 500 KB after automatic shrinking. Fine for web.
* No on-site search, no recurring-event engine (weekly gatherings are listed separately), no analytics (kept off for privacy and cost).
* The Vision 2030 PDF can't be stored here: upload it to Google Drive (or similar), copy the share link, and paste it in Settings → Links.
* Passwords are stored as salted PBKDF2 hashes (25,000 rounds, chosen to fit the free plan's processing limit). Use a long, unique password.
* On the free plan each request has a small processing limit. Pages measured about 1 ms in testing, far below it. If you ever see "Error 1102", tell me.
* I tested the single `worker.js` file with 80+ automated checks against a test database (all pages, forms, login, add/hide events, announcements, picture upload). I could not run it on a real Cloudflare account or view it in a real browser from here, so please click through every page after your first deploy and report anything odd.

---

## Content audit (old site → new site)

Old paths were kept wherever possible, so most links keep working.

| Old URL | New URL | Action |
|---|---|---|
| / | / | Rebuilt |
| /awareness (New Here?) | /awareness | Migrated + working form |
| /about | /about | Migrated |
| /beliefs | /beliefs | Migrated unchanged |
| /ourstory | /ourstory | Migrated |
| /dreamteam | /dreamteam | Migrated; other team names/photos needed |
| /s/Vision-2030-Multiplication.pdf | redirects to the link you set in Settings | **Add your link** |
| /help | /help | FAQs migrated |
| /youngadults, /youngpeople | /youngadults | Migrated; /youngpeople redirects |
| /students | /students | Migrated |
| /thp-kids | /thp-kids and /safeguarding | Migrated |
| /new-page-85 | /young-at-heart | Migrated; 301 redirect |
| /pastor-pauls-blog + 5 posts | /pastor-pauls-blog/… | Migrated in full; old post URLs redirect |
| /calendar | /calendar | Rebuilt; **events must be re-entered** (old calendar loads dynamically) |
| /sermonslibrary | /sermonslibrary | Not fully readable; 4 YouTube links from blog posts added; add the rest |
| /internships | /internships | Migrated (5 roles, 10 FAQs, quote) |
| /prayer | /prayer | Migrated + request form |
| /giving | /giving | Migrated; PayPal, bit.ly, CAF, Gift Aid links unchanged |
| (new) | /privacy /cookies /accessibility /safeguarding | **Drafts: need approval** |

Kept external services: PayPal, bit.ly giving link, CAF Donate, Gift Aid and internship Google Forms, ChurchSuite forms, Mailchimp, YouTube, Facebook, Instagram.

### Facts for the church to confirm
1. **Service time is inconsistent on the old site:** home and New Here say 10:15 AM; FAQs, Young Adults and Kids say 10:00 AM (kids check-in 9:45). The new home page uses 10:15 AM; FAQ wording is preserved as published. Confirm and edit in Settings and FAQs.
2. YouTube livestream at 10:00 AM, removed after 4 PM Sunday (from FAQs).
3. Friday prayer: no time on the FAQ; the July 2026 blog says 7:15–8:15 PM at GSU Room 025.
4. Young Adults Life Group (Tuesdays 7:30–8:30 PM, bi-weekly): the old page said "on break until early September"; that line was removed as out of date.
5. Christmas (13 Dec) and New Year's Eve (31 Dec) services come from an April 2026 forward look: saved as hidden drafts, venue/time unknown.
6. Titles, dates and speakers for the 4 seeded videos (titles taken from link text).
7. Bank details and charity number 1173023 were copied from the old site. Keep the GitHub repo **Private**.
8. Safeguarding lead (Adewale Adesanya, ade@thehigherplaceuk.com) from the Kids page.
9. Membership of Evangelical Alliance and Single Friendly Church Network.
10. Isabella's internship quote (Chief of Staff): confirm she agrees to its republication.
11. Only the pastors are named on the old team page; add other team members/trustees if wanted.
12. Privacy, cookie, accessibility and safeguarding pages are factual drafts of what this site does; please review (including how long you keep messages).
13. Old blog posts mention dated events; they're kept as history.

## Picture checklist
Until a photo is uploaded, a designed colour-circle placeholder shows, so nothing looks broken. Only upload photos you have permission to publish, especially of children.

| Where (dashboard location) | Shape / size | Subject |
|---|---|---|
| Logo (Settings → Look and branding) | Transparent PNG, ~600 px wide, must show on dark navy | Official logo (old one was white) |
| Home photo (Settings) | Portrait 900 × 1200 | Congregation / worship / welcome |
| Pastors (Team → Paul and Debi Ilo) | Portrait 600 × 800 | Pastors Paul and Debi |
| Each ministry page (Pages → Picture) | Landscape 1600 × 1200 | That group |
| What to expect cards (3) | Landscape 1600 × 1200 | Welcome, service, kids |
| Events | Landscape 1600 × 1000 | The event |

Videos: paste the YouTube link under Sermons. No background hero video is used, to keep the site fast on mobile.

## Launch checklist
Before going live
- [ ] Settings: service time, address, contacts and links confirmed
- [ ] Upload logo, home photo, pastors photo; add current events
- [ ] Work through the facts list above; approve the four legal pages
- [ ] Click every menu item, button and external link on phone and laptop
- [ ] Send a test message from each form; check it arrives in Messages
- [ ] Repo is Private; ADMIN_PASSWORD is long and unique

Going live
- [ ] Add the custom domain in Cloudflare; wait for it to turn active
- [ ] Open /sitemap.xml and /robots.txt
- [ ] Add the site to Google Search Console and submit /sitemap.xml
- [ ] Update Google Business Profile, YouTube, Facebook and Instagram links

After launch
- [ ] Check Search Console for errors in weeks 1–4; check Messages daily
- [ ] Monthly: Messages → Download CSV as a backup
