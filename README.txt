OUR 4TH ANNIVERSARY WEBSITE
===========================
Open index.html in a browser to view it. To put it online, upload this folder to any
static host (Netlify Drop, GitHub Pages, Vercel, Cloudflare Pages).

EDIT YOUR CONTENT
-----------------
Open index.html in a text editor and find the CONFIG block near the bottom
("EDIT EVERYTHING HERE"). Change names, dates, letters, captions, etc.

PHOTOS / SONGS / VIDEO
----------------------
Put your files in the media/ folder and reference them in CONFIG, for example:
  photo:"media/tl1-first-met.jpg"
  gallery: {src:"media/g1.jpg", caption:"..."}
  photos:  11 entries (Memory Wall)
  songs:   {src:"media/song1.mp3", tag:"...", title:"...", artist:"...", art:"media/cover.jpg", duration:"4:45", dedication:"..."}
  videoSrc:"media/our-video.mp4"
  heroPhoto:"media/hero.jpg"
Keep images under about 300 KB each so the site loads fast on phones.

CHANGE THE PIN
--------------
The PIN is stored as a SHA-256 hash (CONFIG.pinHash). Demo PIN is 1234.
To make a hash for your own PIN, open your browser console (F12) on any page and run:
  crypto.subtle.digest('SHA-256',new TextEncoder().encode('YOURPIN')).then(b=>console.log([...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,'0')).join('')))
Paste the result into pinHash and update pinHint.

NOTE: This check runs in the browser, so it keeps casual visitors out but is not truly secure.
A real server-side check needs a small backend.

START DATE
----------
CONFIG.startDate controls the live counter and "next anniversary" message.
