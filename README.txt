============================================================
RSVP — by ALVOR
A bilingual wedding RSVP page for couples
============================================================

Thank you for buying RSVP.

You do NOT need to know how to code to use this page.
Everything about your wedding — your names, the date, the
venue, the schedule, every word in French and in English —
lives in ONE clearly marked block inside the file, and this
guide walks you through it step by step.

If you get stuck at any step, email us — we reply within
two working days. This template includes a 14-day
money-back guarantee.

------------------------------------------------------------
WHAT YOU RECEIVED
------------------------------------------------------------

  index.html   — the whole page: design, texts and settings
                 (everything is in this single file)
  hero.jpg     — the demo photo of the couple
  README.txt   — this guide

Keep the files together, in the same folder. The page only
works if index.html and hero.jpg stay side by side.

------------------------------------------------------------
STEP 1 — SEE YOUR PAGE (2 minutes)
------------------------------------------------------------

1. Open the folder you downloaded.
2. Double-click "index.html".
3. The page opens in your browser, with the demo couple,
   Élise & Marc.

That is your RSVP page. In the next steps you will make it
yours.

------------------------------------------------------------
STEP 2 — PUT YOUR PHOTO IN (the easy way)
------------------------------------------------------------

The fastest way to change the photo is the SAME NAME trick:

1. Take YOUR photo of the two of you (a vertical photo
   works best in the golden arch).
2. Rename your photo file to exactly:  hero.jpg
3. Copy it into the template folder and say YES when the
   computer asks if you want to replace the old one.
4. Refresh the page in your browser (key F5).

Your photo is in the arch.

------------------------------------------------------------
STEP 3 — YOUR NAMES, DATE AND VENUE (in the CONFIG)
------------------------------------------------------------

All your wedding details are controlled from ONE place:
the CONFIG block, near the end of "index.html".

1. Right-click "index.html" and open it with a simple text
   editor (Notepad on Windows, TextEdit on Mac — on Mac,
   choose Format > Make Plain Text first).
2. Scroll to the bottom. You will find the word CONFIG
   inside a frame of ==== lines. Everything you may edit
   is between those lines.
3. Change, between the quotes:

   coupleNames   — your two names, e.g. "Emma & Lucas"
   monogram      — your initials, e.g. "E & L"
   weddingDate   — the date as your guests read it,
                   in French (fr) and in English (en)
   footerDate    — the date in numbers, e.g. "18 · 09 · 2027"
   venueName     — the name of your venue
   venuePlace    — venue + town, shown under your photo
   venueAddress  — the full address of the venue
   mapsUrl       — the Google Maps link to your venue
                   (search your venue on Google Maps,
                   click Share, copy the link)
   deadline      — the reply deadline, in French and English

4. THE COUNTDOWN DATE — weddingISO:
   This one line makes the countdown count to YOUR day.
   Write it like this:  "2027-09-18T16:00:00+02:00"
   — year-month-day, the letter T, then the time your
   ceremony starts. Change the numbers, keep every symbol
   exactly where it is.

5. THE SCHEDULE — the list called "schedule":
   Each line is one moment of the day: a time, the French
   label (fr) and the English label (en). Change the words
   and times to your own day. To remove a moment, delete
   its whole line, from { to }, — including the comma
   before it if it is not the first line. To add a moment,
   copy one full line and edit the copy.

RULES THAT KEEP YOU SAFE:
— Change only the words INSIDE the quotes. Always keep
  the quotes, commas and symbols exactly where they are.
— If something looks wrong after an edit, undo
  (Ctrl+Z / Cmd+Z), save, and redo the change slowly.

Save the file (Ctrl+S / Cmd+S) and refresh the browser
after every change.

------------------------------------------------------------
STEP 4 — THE WORDS OF THE PAGE (French and English)
------------------------------------------------------------

Under the CONFIG you will find the TEXTS block, with two
lists: "fr" and "en". Every sentence of the page lives
there — the titles, the form labels, the thank-you
messages.

Change any sentence by editing the words between the
quotes in the list of its language. The page switches
language with the small button at the top right.

The page opens in French. To open it in English instead,
change two things:
1. At the very top of the file, find  <html lang="fr">
   and make it  <html lang="en">
2. At the very bottom, find  setLang("fr");
   and make it  setLang("en");

------------------------------------------------------------
STEP 5 — RECEIVE THE REPLIES (connect the form)
------------------------------------------------------------

Important: a static page cannot send email by itself.
The form is ready — it only needs a free form service to
deliver the replies to your inbox. We recommend Formspree:

1. Go to formspree.io and create a free account.
2. Create a new form and copy your form endpoint.
   It looks like:  https://formspree.io/f/xxxxxxxx
3. In the CONFIG block, find the line:
      formEndpoint: "",
   and paste your endpoint between the quotes:
      formEndpoint: "https://formspree.io/f/xxxxxxxx",
4. Save, publish the page (Step 6), open it online and
   send yourself a test reply. Confirm it arrives in
   your email before sharing the link with your guests.

Until this step is done, the form still shows the
thank-you message on the page, but no reply reaches you.
Always test once.

------------------------------------------------------------
STEP 6 — PUBLISH YOUR PAGE (free, about 10 minutes)
------------------------------------------------------------

Option A — Netlify Drop (the easiest):
1. Go to app.netlify.com/drop
2. Drag your WHOLE template folder onto the page.
3. Netlify gives you a web address. Your page is live.
4. Create a free Netlify account to keep the address.

Option B — GitHub Pages:
1. Create a free account at github.com
2. Create a new repository and upload all the files.
3. In the repository: Settings > Pages > choose the
   "main" branch and Save.
4. GitHub gives you your web address in a few minutes.

Share that address with your guests — on your invitations,
by message, or as a QR code (any free QR generator works:
paste the address, print the code).

------------------------------------------------------------
QUESTIONS PEOPLE ASK
------------------------------------------------------------

Q: The countdown shows the wrong number of days.
A: Check the weddingISO line in the CONFIG (Step 3).
   It must read year-month-day with the letter T before
   the time, for example "2027-09-18T16:00:00+02:00".

Q: A reply did not reach my email.
A: The form endpoint is missing or wrong. Redo Step 5
   and send yourself a test reply from the published page
   (not from the file on your computer).

Q: My photo does not appear.
A: The file must be called exactly hero.jpg and must sit
   in the same folder as index.html. Check the spelling,
   including the end: .jpg — then refresh.

Q: Can I remove the countdown or the schedule?
A: Yes. In the CONFIG, emptying the "schedule" list
   removes the schedule. For other layout changes, email
   us — we will point you to the exact lines.

Q: Do I need to pay anything monthly?
A: No. The template is yours forever, and publishing with
   Netlify or GitHub Pages is free. Formspree's free plan
   covers a wedding comfortably.

------------------------------------------------------------
SUPPORT
------------------------------------------------------------

Questions, problems, or a page that refuses to behave?
Email ALVOR support with a screenshot of what you see
and tell us which step of this guide you were on.
We reply within two working days.

14-day guarantee: if the template is not for you, email
us within 14 days of purchase for a full refund.

— ALVOR, designed and built in Brussels.
   Swap in your words, swap in your photos, publish.

============================================================
