# Blog Reading Paywall — UI Prototype Plan

## Context
A clickable UI prototype for an interview, meant to show product thinking. Scope is **reading only**; there's no authoring and no real backend. A reader sees a teaser (title, thumbnail, opening lines). To read the rest, they unlock it in one of two ways:
1. **Pay**, which has two choices: **One-time read** or **Lifetime access**
2. **Watch an ad**: the reader waits for it to finish, then gets **one read**

The repo (`zzazz-blogs`) is empty, so this starts from nothing.

## Format
A **single standalone `index.html`** with Tailwind from a CDN and vanilla JS. There's no build step: you double-click it to open it, and it's easy to share or host. All data is mocked inline, and unlock state is kept in `localStorage` so it stays the same across refreshes during the demo.

## Screens & Flow

### 1. Home / Feed
- Header with a logo placeholder (a made-up name, e.g. "Inkwell"), Search, and Sign in.
- A grid of about 6 blog cards. Each card has a **thumbnail, title, author avatar and name, read time, and tag**.
- Each card shows a status badge: `🔒 Premium`, `✓ Owned` (lifetime), or `1 read left` (one-time or ad unlock not yet used).

### 2. Article teaser (modeled on screenshot 1)
- A "Premium story" pill, tags, a large title, a subtitle, an author row (Follow button, read time, date), and an action bar (claps, comments, save, share).
- A hero image, then the **first 2 paragraphs**. The text fades into a blurred block, like the faded line in screenshot 2.

### 3. Unlock prompt (replaces the "Create an account" block in screenshot 2)
- Heading: **"Keep reading this story"**, with a line underneath: *"Pick how you'd like to unlock it."*
- **Two main option cards, side by side** (stacked on mobile):
  - **👛 Pay from wallet**. The card's header shows the wallet balance, e.g. "Wallet balance ₹250". Both plans are always visible inside the card (nothing to expand), and each has its own button:
    - **One-time read**, *read it once, now*, with a **[Pay ₹19]** button
    - **Lifetime access**, marked **"Best value"**, *yours forever, re-read any time*, with a **[Pay ₹79]** button
  - **▶ Watch a short ad**, labeled "Free · ~15 sec · unlocks one read", with a **[Watch Ad]** button
- At the bottom, a line: "Paid instantly from your wallet · Supports the author directly"

### 4. One-click wallet payment (Pay path)
- There's **no checkout screen and no card, UPI or method picker**. Clicking a Pay button is the whole purchase.
- The button keeps its label ("Paying ₹79…") while a shimmer sweeps across it, for about 800ms. The other buttons are disabled during this time.
- The balance counts down to its new value (₹250 → ₹171), and a toast saying "₹79 paid from wallet" appears. Its `aria-live` setting means screen readers announce it.
- The paywall fades out and the rest of the article fades in where it was, without a page change.
- **Edge case, low balance:** if the price is more than the balance, the button reads "Add ₹X to wallet", and a mock top-up (one click, a fixed amount) brings the balance back up. This avoids a dead end. "Reset demo" also refills the wallet to ₹250.

### 5. Ad player (Ad path)
- A full-screen dark overlay with a mock video ad: a gradient sponsor card with a looping animation.
- A **countdown ring** ("Story unlocks in 15s") and a progress bar. There's **no skip button**.
- If the reader closes it early, a confirm prompt says *"Leave now and you won't unlock the story."* with the options Keep watching / Leave.
- When the ad finishes, a 🎉 **"Story unlocked"** button appears and opens the article.

### 6. Unlocked article
- The full body is shown. An access banner at the top tells the reader what they have:
  - Lifetime: "✓ You own this story"
  - One-time or ad: "This is your one-time read. Once you leave, it locks again." This sets expectations and is the natural point to upsell lifetime.
- At the end of a one-time or ad read there's a soft upsell card: *"Loved it? Own it forever for ₹60 more."* This credits what they've already paid toward lifetime, which is a small PM touch.

### 7. Re-visit states
- If the one-time or ad read is used up, the reader sees the unlock prompt again, with a note: "You've already read this once."
- If they have lifetime access, the article opens straight away.

## PM showcase details (cheap to build, good talking points)
- Price anchoring: the "Best value" tag on lifetime, with one-time shown next to it.
- The ad path is the free option, which serves users who won't pay.
- The paywall comes after the reader is hooked: hero image plus 2 paragraphs.
- The upsell credits money already spent.
- A small **"Reset demo"** link in the footer clears `localStorage`, so you can run the flow again live.

## Visual & Interaction Design (follows the Web Interface Guidelines)

**Your aesthetic rules**
- **Shimmers instead of loaders.** The feed and the article show skeleton shimmers shaped like the final content (thumbnail, title lines, author row) for about 600ms, so nothing shifts when the real content appears. The Pay button keeps its label ("Paying ₹79…") while a shimmer sweeps across it, and it's disabled during that time. There are no spinners anywhere.
- **Cursor used deliberately.** `pointer` goes only on things that can actually be clicked (cards, option cards, CTAs, links). `not-allowed` shows on buttons that are disabled while a payment is in progress, and on the ad's close button while it's counting down. Body text and static badges keep the default cursor. Anything that looks clickable can be clicked.
- **Box-shadow highlights, not border-color changes.** On hover, cards lift with a layered shadow (one soft ambient shadow plus one sharper direct shadow) and `translateY(-2px)`. The selected option gets a ring drawn with `box-shadow: 0 0 0 2px accent` plus a glow. Borders stay a steady, faint semi-transparent line.
- **Border radius.** There's a radius scale: 20px for the sheet and modals, 16px for cards, 12px for option cards nested inside them, 10px for buttons, and fully round pills for tags and badges. Nested corners follow the rule that an inner corner's radius is never larger than the outer one.

**Rules applied from the guidelines**
- **Keyboard and focus:** visible `:focus-visible` rings, also drawn with box-shadow. Every Pay and Ad action is a real `<button>`. The ad overlay keeps focus inside while open, Esc closes them, and focus goes back to the button that opened them. There's a "Skip to content" link.
- **Semantics:** cards are real `<a>` links, so Cmd-click works; there are no `<div onclick>` handlers. Icon-only buttons (clap, save, share) have `aria-label`s. Headings go `<h1>` → `<h2>` in order.
- **URL reflects state:** `#/`, `#/story/<slug>`, and `#/story/<slug>?unlock=pay` deep-link to each screen, and the Back button works.
- **Animation:** only `transform` and `opacity` are animated, never `transition: all`. There's a reduced-motion version: the shimmer becomes a static block and the countdown is shown as plain text.
- **Content:** prices use `Intl.NumberFormat('en-IN')` with `tabular-nums`, as does the countdown. Dates use `Intl.DateTimeFormat`. Real `…` characters, curly quotes, and `text-wrap: balance` on titles. Long titles are clamped to 2 lines.
- **Status isn't shown by color alone:** badges pair an icon with text (🔒 Premium, ✓ Owned).
- **No dead ends:** the ad has a "Leave?" confirm, a used-up read leads back to the unlock prompt with a note, and every overlay can be closed.
- **Touch:** tap targets are at least 44px on mobile, `touch-action: manipulation` is set, and modals use `overscroll-behavior: contain`.
- **Theme:** warm and light, with an editorial serif for article text (Source Serif via Google Fonts with `font-display: swap`) and a sans for the UI. Shadows and borders are tinted toward the background's hue, and `theme-color` matches the background. Images have fixed dimensions so the layout doesn't jump.

**Where I depart from the guidelines:** they ask loading buttons to show a spinner. You asked for shimmers, so the button gets a shimmer sweep and keeps its label instead.

## Assumptions (I picked these defaults; easy to change)
- "Lifetime" means lifetime access to **this one story**, not a platform subscription.
- Prices are in ₹: ₹19 one-time and ₹79 lifetime.
- An ad unlock counts the same as a one-time read: it's used up once the reader leaves the article.
- The user is signed in and has a pre-loaded wallet (mock balance of ₹250). Paying never leaves the page.

## Deliverable
- `/Users/santosh_selvasundar/shan/personal/zzazz-blogs/index.html`, a single self-contained file.

## Verification
- Open `index.html` in Chrome and walk through each path: Feed → teaser → one click on Pay ₹19 → the balance drops and the article unlocks → back (it locks again); one click on Pay ₹79 → the story shows Owned; drain the wallet → the Add money path; Watch ad → countdown → unlocked; close the ad early → warning prompt.
- Check the layout at mobile width (375px) and desktop width.
- Use Reset demo to get back to the starting state.
