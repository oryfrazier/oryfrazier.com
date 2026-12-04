# oryfrazier.com — UI/UX design audit

Date: 2026-12-04
Status: read-only audit. No code was changed.

## Scope and method

- **Pages audited (live, https://www.oryfrazier.com):** `/`, `/about`, `/coaching`, `/projects`, `/podcast`, `/links`, `/contact` (viewed only; form markup and `assets/js/form.js` / `api/contact.mjs` reviewed in code, nothing submitted), a missing URL for the 404, plus a light pass on `/privacy`, `/terms` and `/thanks`.
- **Viewports:** 375×812 (mobile, touch, DPR 2) and 1440×900. A second script spot-checked 320px.
- **How:** headless Chrome harness (Playwright). For each page it took fold and full-page screenshots, ran axe-core, and checked horizontal overflow, tap targets under 44px, images without alt, heading outline, text under 12px, font loading, the focus ring over the first 6 Tab stops, console errors and transfer size. Each finding below was then traced to the HTML/CSS source in this repo. I also checked TODO.md so that known items are labelled as known.
- **Criteria sources:** pbakaus/impeccable (audit + craft floor), Leonxlnx/taste-skill (checklist + "never" list), nextlevelbuilder/ui-ux-pro-max (priority table). VoltAgent/awesome-design-md and google-labs-code/design.md have no SKILL.md, so I used them only to check whether the design system is written down in a DESIGN.md.
- **axe-core:** 0 violations on all 22 page/viewport runs. This is real, not a harness failure. But axe cannot measure text contrast over photos (the home hero), so I checked that by hand (long tail #4).

## Scorecard (impeccable, 0–4)

- **Accessibility, 3/4.** No axe violations, a working skip link, a visible 3px focus ring, real `<label>`s, one h1 per page, and good alt text. Points lost for sub-44px nav and footer targets and the unverified hero-text contrast over the photo.
- **Performance, 3/4.** 68–316 KB on mobile, 6–9 requests, WebP with `srcset`, `width`/`height` on every image, lazy loading below the fold, preloaded self-hosted fonts and no third-party scripts. Small loss for the /links avatar, which pulls a 750w full-body portrait to fill a ~150px circle.
- **Theming, 3/4.** Colour and type tokens exist, and the contrast rationale is written down in `style.css:37-73`. There are no spacing or radius tokens, `#000` is hard-coded beside `--text`, `rgba(79,79,79,…)` is repeated 6 times, and there is no DESIGN.md.
- **Responsive, 2/4.** Every page scrolls sideways at 375px (411px wide) and at 320px (407px wide). Nav targets are 24px tall on phones.
- **Implementation integrity, 3/4.** Coherent and specific to the owner, not a generic template. It is dragged down by leftover Squarespace-era copy on About and Contact, and by a stat strip whose "CAP" figure is template filler.

**Total: 14/20**

## Top 5 issues (ranked by user impact)

### 1. Every page scrolls sideways on phones: the footer doesn't wrap

**What's wrong:** `.site-footer__inner` is a flex row with no `flex-wrap`. At 375px the four uppercase footer links (LINKEDIN, INSTAGRAM, PRIVACY, TERMS) measure 23→411px, so `scrollWidth` is 411 on all 11 pages. At 320px PRIVACY and TERMS both overflow (407px). One element widens the whole page, so a sideways thumb-drag anywhere pans the layout. On iOS this shows as the page "wobbling" sideways while scrolling, and it makes the site feel broken on the device most of the traffic uses (TODO.md: /links is the top page, mostly arriving from Facebook and Instagram).

**Screenshot description:** At 375px the full-page screenshot is 411 CSS px wide. The footer line "LINKEDIN INSTAGRAM PRIVACY TERMS" runs to the right edge, and TERMS sits partly beyond the 375px viewport. Everything above it is laid out at 375 and leaves a ~36px empty strip on the right when panned.

**File/component:** `assets/css/style.css:954-960` (`.site-footer__inner`), `:962-969` (footer links at `--size-h4`, ~19px uppercase 700), `:1037-1039` (the mobile rule only changes `justify-content`). The markup is copied into all 11 HTML files (e.g. `index.html:187-194`), but the fix is CSS only.

**Concrete fix:**
```css
.site-footer__inner {
  /* existing rules … */
  flex-wrap: wrap;
  row-gap: 0.25rem;
}
.site-footer a {
  /* existing rules … */
  display: inline-flex;
  align-items: center;
  min-height: 44px;            /* also fixes the 31px targets */
}
@media (max-width: 767px) {
  .site-footer a { font-size: 1rem; }   /* 19px bold caps is oversized for a utility row */
}
```
As a backstop, add a test in `tests/` that fails if any page CSS lacks `flex-wrap` on flex rows wider than a phone. Or, more simply, run the existing harness at 320px in CI and assert `scrollWidth <= innerWidth`.

**Effort:** S

### 2. The conversion path hides its own offer: a free intro call buried at the bottom of /coaching

**What's wrong:** The site's single best offer is a free, no-pitch, 20-minute call. It appears once, in paragraph text at `coaching.html:176`, about 70% of the way down the page. The home hero button ("How I coach") and the second home button ("What we'd work on") both go to /coaching. On /coaching the first button a prospect meets is **"More about me" → /about** (`coaching.html:133`), which sends them away from the sales page before the price or the call has been mentioned. The real CTA, "Get in touch" (`:205`), is the last element on the page. It then lands on /contact, whose H1 "Let's reach new heights together!" and "Connect" button (`contact.html:70, 102`) never mention the intro call either. Home and /contact say nothing about price, format or the free call. The /links page is the only place that states the offer up front ("The first 20-minute call is free").

**Screenshot description:** On /coaching at 375px, the fold holds the header, the H1 "THE WORK BETWEEN THE EARS", the grey lede and the start of the "FOR ENDURANCE ATHLETES" list. There is no button. The first button on the page sits at ~2,400px down and reads "MORE ABOUT ME". At 1440px the "MORE ABOUT ME" pill sits under the Co-Active prose at ~1,600px. "GET IN TOUCH" is the last thing before the footer.

**File/component:** `coaching.html:81-86` (hero, no CTA), `:133`, `:173-200` ("How it works" / details), `:202-206`. `contact.html:70-72, 102`. `index.html:82, 125, 143-144`.

**Concrete fix:**
- On /coaching, add a CTA under the lede at `:84`: `<div><a class="button" href="/contact?intent=intro">Book a free 20-minute call</a></div>`, plus a one-line fact under it: "60-minute video sessions · $200 · first call free".
- Replace "More about me" (`:133`) with a ghost button, or delete it. The nav already links About.
- Change the final CTA (`:205`) to "Book a free 20-minute call".
- On /contact, change the H1 to "Book a free intro call", add the line "20 minutes, by video, no pitch. Tell me what you're working on and I'll reply with times.", and rename the button to "Send" or "Request a call".
- On home, change the hero button to "Book a free intro call" (→ /contact) and keep "How I coach" as a ghost secondary. The taste-skill rule is max two hero actions, verb + object.
- **Nuclear option:** drop the form as the primary path and link a free Cal.com / Calendly slot for the 20-minute call. That removes a full email round-trip from every lead, and the form stays for "other questions". The cost is a third-party request, which breaks the README's zero-third-party property, and you'd be exposing your calendar. Worth it if leads are the goal. TODO.md shows zero coaching clients so far, so the funnel matters more than the purity property right now.

**Effort:** S for copy and buttons, M if you add booking.

### 3. /podcast's "Three to start with" can't be played, and the site never links to the Hard Days site

**What's wrong:** The three recommended episodes (`podcast.html:105-123`) are plain `<span>`s. There is no link to the episode, the app, or harddayspodcast.com, so a visitor who reads "If you don't know where to begin, these three" has to open Apple or Spotify and search by hand. The duration ("84 min") is styled in `--accent`, the same purple used for every link and button, so it looks tappable and isn't. Separately, **no page on oryfrazier.com links to https://harddayspodcast.com** (grep finds zero references), even though that site is live and has an `/episodes` index. TODO.md still lists "Add a start-here trio" as open, citing missing URLs. The trio was added in commit 78e93b3, so that TODO is stale, but the URL half is still undone.

**Screenshot description:** At 375px, mid-page on /podcast, three stacked rows show an uppercase grey title ("JOE TALKS ABOUT VOL STATE AND JOURNEY RUNNING"), a grey note, and a purple "84 min" / "74 min" / "66 min" under each, separated by hairlines. Nothing on the rows is underlined or framed as a control.

**File/component:** `podcast.html:105-123`. `assets/css/style.css:522-568` (`.episodes`, `.episode__length` coloured `--accent`).

**Concrete fix:**
- Wrap each title in a link: `<a class="episode__title" href="https://harddayspodcast.com/episodes/s2e02-joe">…</a>`. The Hard Days repo has `site/episodes/s2e02-joe.html` locally, but it **is not deployed** (404 today), so link `https://harddayspodcast.com/episodes` until per-episode pages ship, or use Apple episode URLs.
- Add a third card to the "Listen" group: "All episodes — harddayspodcast.com" via a new `/go/hard-days-site` slug. Per TODO.md, add a slug and never rename one.
- Recolour `.episode__length` to `var(--ink)` so purple keeps meaning "tappable".

**Effort:** S

### 4. Nav and footer tap targets are under 44px on phones

**What's wrong:** At 375px the five nav links are 44–66 × **24px**, with ~16px horizontal gaps. The footer links are **31px** tall. That passes the WCAG 2.5.8 24px floor but fails the 44px guidance in all three checklists. The nav is the most-tapped control on the site. At 320px, "Contact" wraps alone to a second row 11px below the first, which makes mis-taps more likely. Inline prose links (22px) are exempt and are not counted here.

**Screenshot description:** At 375px the header shows "ORY FRAZIER" in black bold caps, with "About Coaching Podcast Projects Contact" on one line beneath it, in ~16px text with no visible padding or hit area.

**File/component:** `assets/css/style.css:211-224` (`.site-nav`, `.site-nav a`), `:1046-1048` (mobile font size), `:962-969` (footer, fixed in #1).

**Concrete fix:**
```css
.site-nav a {
  display: inline-flex;
  align-items: center;
  min-height: 44px;
  padding: 0 0.25rem;
}
@media (max-width: 767px) {
  .site-nav { gap: 0.25rem 0.9rem; }
}
```
Check the 320px wrap after the change. If "Contact" still orphans, drop the nav gap to 0.6rem below 360px, or let `justify-content: flex-start` lay the nav out as a clean left-aligned row under the title.

**Effort:** S

### 5. About and Contact still carry Squarespace-era filler copy that contradicts the rest of the site

**What's wrong:** /coaching, /podcast and /projects are specific and plain. /about and /contact read like a template:
- "I'm thrilled to share a bit about myself and my journey"
- "I am a Midwestern — born and raised…" (missing noun: "Midwesterner")
- "As a Co-Active Coach, we will take active roles…" (dangling modifier: the coach becomes "we")
- "Working together, I believe we can initiate positive change for you!"
- "Let's reach new heights together!"
- "chat about your growth journey"
- the home contact block "Are you excited about the possibility of working together? … I'm eager to connect and support you on your journey!"

/about is where a prospect decides whether to trust the coach, and it currently says less, in vaguer words, than /coaching does. The taste-skill copy rule flags stock phrases, and /about also repeats the Co-Active paragraph from /coaching in weaker form. Typographic nit in the same block: `index.html:143` "I'd Love to Hear from You!" uses a straight apostrophe and Title Case. The site uses curly quotes and sentence case everywhere else, and the straight `'` is visible in the uppercase render.

**Screenshot description:** At 1440px the /about fold shows the H1 "IT'S NEVER TOO LATE TO START!" over a four-paragraph wall of body text beside the full-height portrait. The first line reads "Howdy! I'm thrilled to share a bit about myself and my journey with you."

**File/component:** `about.html:82-85`. `contact.html:7, 11, 70, 72, 102`. `index.html:143-144`.

**Concrete fix:** Rewrite /about's first block in the /coaching voice: one paragraph of who you are (Chicagoland, classrooms → corporations, came out in your thirties, found running/ice/mountains late), one of why that makes you the coach for this, then the credential. Delete the "As a Co-Active Coach…" and "My life goal…" paragraphs, which /coaching already covers better. Contact: see #2. Home: H2 "Tell me what you're working on", with the body "A few lines is plenty. I'll reply within two days — and the first 20-minute call is free." State the reply time only if you'll keep it.

**Effort:** S–M (writing time, not code)

## Long tail

1. **[P2] Coaching body measure is too long on desktop.** `.split--text-portrait` gives the prose `1fr` beside a 20rem photo. At 1440 that is 947px of 19px Nunito, about 95–100 characters per line (target 65–75). Fix: `.split--text-portrait .prose, .split--text-portrait .split__body > p { max-width: 68ch; }` in `style.css` near `:604`. S.
2. **[P2] The "CAP" stat is template filler.** `index.html:103`: an acronym in 2.8rem purple means nothing to a visitor and repeats the label underneath. That is the craft-floor "hero-metric template" pattern. Replace it with something that answers a buyer's question ("$0 — first call") or cut the strip to 3 stats. S.
3. **[P2] No DESIGN.md.** Tokens live only in `style.css:33-74`. There are no spacing or radius tokens (radii 8px, 10px, 12px, 1.1rem, 300px, 50% across `:172-928`), `rgba(79,79,79,…)` is hard-coded 6 times, and `.site-title` and `.site-nav a` use `#000` instead of `var(--text)` (`:206, :220`). Write `docs/DESIGN.md` covering colours (with the contrast numbers already in the comments), the type scale, spacing, the radius scale, buttons (primary/ghost/disabled), link-card, form states, voice (sentence case, curly quotes, no exclamation-mark filler) and do/don'ts. Then tokenise `--line: rgba(79,79,79,.2)` and `--radius-sm/md/pill`. M.
4. **[P2] Home hero text sits on a photo; contrast not verified.** The H1 is `--ink #4f4f4f` over the photo with a 53% `#f4f4f3` wash (`style.css:282-287`). axe can't measure it. My estimate over the darker forest band is about 3.3:1, which passes the 3:1 large-text threshold narrowly. I'm not confident: it depends on crop and viewport. The black 16px lede is fine (~8:1). Fix: raise the wash to `0.62`, or set the hero H1 to `var(--text)`. S.
5. **[P2] Form success state is a bare "Thank you!"** (`assets/js/form.js:34`), shown in bold ink below the button with no next step, while the no-JS `/thanks` page says more. Change it to "Sent — I'll reply from howdy@oryfrazier.com within two days." and move focus to the status (`status.setAttribute('tabindex','-1'); status.focus()`). The loading state ("Sending…" plus a disabled button) already exists. S.
6. **[P2] Required vs optional fields aren't marked.** On /contact, Pronouns is optional and the other three are required, but nothing says so (`contact.html:86-88`). Add "(optional)" to the Pronouns label. That is enough, since the rest are required. S.
7. **[P3] Purple means "link" except when it doesn't.** `.stat__figure`, `.project__meta`, `.race__time` and `.episode__length` all use `--accent` (`style.css:436, 484, 566`) but aren't interactive. Move the non-interactive ones to `--ink`, or keep only the stat figures purple. S.
8. **[P3] Two home CTAs go to the same page with different labels** ("How I coach", `index.html:82`, and "What we'd work on", `:125`, both → /coaching). After #2, make the second one go to /contact or remove it. S.
9. **[P3] The /links avatar over-fetches.** `links.html` loads `about-portrait-750.webp` (declared 2500×3745) and scales it 2.3× inside a ~150px circle (`style.css:752-766`). Export a 320px square head crop and use it at 1×/2×. S.
10. **[P3] The 404 is a dead end.** `404.html:27-31` offers only "Back home". Add "Coaching · Podcast · Links" as text links so a broken Instagram link still converts. Same file: the inline `style="max-width: 40rem"` (also `thanks.html:27`) should become `.section__inner.narrow`. S.
11. **[P3] At 320px "Contact" wraps alone onto a second nav row** and the header grows to 132px. Accept it, or tighten the gaps (see #4). S.
12. **[P3] Home hero lede repeats itself:** "five-time 100-mile finisher, Leadville finisher" (`index.html:81`). Cut "Leadville finisher" (the stat strip shows the 28:16 directly below). S.
13. **[P3] TODO.md is out of date.** The "no-JS failure redirect goes nowhere" item looks fixed: `api/contact.mjs:67-84` now 303s to `/contact#form-error` or `/#form-error`, and `style.css:922-938` reveals it via `:target`. The "start here trio" is half done (see Top 5 #3). Update both entries. S.
14. **[P3, known] Header and footer are duplicated in 11 files** (TODO.md, "Known limitations"). Fix #1 is CSS-only, but any footer copy change still touches 11 files. Not re-ranked, because it's already tracked.
15. **[P3] Footer label "Linkedin"** (all pages, e.g. `index.html:189`) vs "LinkedIn" on /links. It's invisible under uppercase but read verbatim by screen readers. S.

## What's working

- The accessibility basics are already done: skip link, `:focus-visible` 3px accent ring confirmed on the first 6 Tab stops of every page, real labels, honeypot hidden from AT, `aria-live` status, `prefers-reduced-motion` handled, and contrast reasoning documented beside the tokens.
- Weight: 68 KB for text pages, 316 KB for the mobile home, zero console errors on real pages, self-hosted fonts and analytics.
- /coaching's "How it works" `<dl>` (sessions, cadence, price, availability) is the clearest commercial block on the site. The problem is only where it sits and what points to it (#2).

## Shared across the owner's sites

The Hard Days site (`~/PROJECTS/harddays/site`) does **not** share this stylesheet. It has its own dark theme, a `#0cb4ff` accent, and a footer that already sets `flex-wrap: wrap` and `min-height: 44px` (its `style.css:91-92, 167-168`). So #1 and #4 are oryfrazier.com-only, and the Hard Days footer is the pattern to copy. What is shared is the missing link in both directions: oryfrazier.com never links harddayspodcast.com, and the per-episode pages in the Hard Days repo aren't deployed yet, which blocks #3 from linking episodes directly.
