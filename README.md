# GiftKeeper

A calm, private gift-tracking app for the people you care about. Remember birthdays, track gift ideas from spark to given, and never miss a special moment — all without an account, cloud, or tracking.

---

## What it does

- **People** — Save the people in your life with birthdays, relationships, interests, hobbies, and gift hints.
- **Occasions** — Birthdays, anniversaries, festivals, weddings, and custom events, with optional yearly repetition.
- **Gifts** — Track gift ideas through *Idea → Planning → Purchased → Given*, with prices, images, priorities, and purchase dates.
- **Calendar** — A colour-coded month view of everything coming up, with per-type filters.
- **Reminders** — Automatic in-app notifications at 7, 3, 1, and 0 days before each occasion (customisable per occasion).
- **Budget** — Set a total gift-spending budget and watch a live progress bar.
- **Dashboard** — A home screen with your next moment, upcoming occasions, and active gift reminders.

Everything is stored **locally on your device** using IndexedDB. Nothing is uploaded anywhere.

---

## Using it

1. **Add your first person** — Home → *Add person* (or the People tab → **+**). Fill in their name, relationship, and birthday. A birthday occasion is created automatically.
2. **Add gift ideas** — From a person's profile or the Gifts tab. Mark them as *Idea* first, promote to *Planning* once you're serious, and update to *Purchased* when you buy.
3. **Set a budget** (optional) — Settings → *Gift budget* → Edit → enter an amount → Update. The Gifts tab now shows a live progress bar.
4. **Mark gifts as given** — Once you hand a gift over, switch its status to *Given* and add the date. It moves into the person's gift history.

That's it — no onboarding, no account, no email.

---

## Features in detail

### People
- Photo upload (compressed and stored locally)
- Family member types (Father, Mother, Sister…) when relationship is *Family*
- Interests, hobbies, favourite colour and brands to inform gift ideas
- Favourite flag with a filled star
- Search across name, relationship, family type, interests, hobbies
- Sort by name (A–Z, grouped by letter), recency, or upcoming occasion
- Auto-computed age from date of birth

### Gifts
- Rich form with image, product URL, category, priority
- **Mandatory validation** for essential fields
- Purchase details only appear for *Purchased* or *Given* status
- "Given on" date only for *Given*
- Priority stripe on every card (High / Medium / Low)
- Filter by status, person, or free-text search
- Sort by status flow, recency, priority, or price
- Grouped view: *Ready to give → Planning → Ideas → Given*

### Calendar
- Colour-coded underline per occasion type
- Legend showing only types present this month
- Weekend column tinting and today's column highlight
- Per-day occasion detail with quick edit
- "Coming up this month" preview with countdown
- Jump-to-today shortcut

### Reminders
- Default timings: 7 days, 3 days, 1 day, on the day (adjustable per occasion)
- In-app inbox with **grouping by time** (Today / Yesterday / This week / Earlier)
- Filter chips: All, Unread, Reminders, Gift alerts
- Quick actions: open the person, or add a gift straight from the notification
- Mark-all-read and clear-read bulk controls
- Optional browser notifications (appear only while the tab is open)

### Data
- **Export everything** to JSON
- **Import a backup** from JSON
- **Export gift history** to CSV
- **Clear all data** (with confirmation)
- Backup format is human-readable and portable

### Design
- **Dark and light themes** with smooth crossfade transitions
- Playfair Display for headings, Inter for body
- Fully responsive from 320 px phone to desktop
- Respects `prefers-reduced-motion`
- Accessible: ARIA roles, keyboard navigation, focus rings

---

## Privacy

- **No accounts.** There's nothing to sign up for.
- **No servers.** The app makes no network requests after initial load.
- **No analytics.** No third-party scripts, cookies, or trackers.
- **No cloud.** Everything lives in your browser's IndexedDB on this device.

If you clear your browser data or use a private window, your GiftKeeper data goes with it. Use **Settings → Export all data** for a backup.

---

## License

Personal project. Use it, modify it, learn from it. No warranty — back up your data.

---

Made with care. Every gift tells a story.
