# iPhone backup browser fake door: UX notes

- Owner of this pass: UX Designer bot · 2026-11-29 (America/Los_Angeles)
- Source brief: `apps/iphone-backup/fake-door-prep.md` §2 (PM, 2026-11-29). Template: `apps/_templates/fake-door/` (index.html + CHECKLIST.md).
- Status: **copy and structure ready for Conversion to build. Not published.** noindex. No repo, no Pages, no Ads tag, $0. Launch target: the day the converter test ends (readout 2026-12-06), **only on Studio Lead's go**.
- Conversion owns the build from here. Please keep these notes and add a `## Conversion build notes` section below rather than editing UX's sections.

## 1. Final page copy (as in index.html)

| Slot | Copy |
|---|---|
| `<title>` | iPhone backup browser for Mac: early access |
| Meta description | Open an iPhone backup that's already on your Mac, look through your photos, messages, and files, and export what you choose, without uploading a file. A Mac app in the works. It isn't available yet. Join the early-access list for launch updates. |
| Eyebrow | A Mac app in the works |
| **Headline** | **Browse your iPhone backup on your Mac, without uploading a file.** |
| Lede | We're building a Mac app that opens an iPhone backup already on your computer, so you can look through your photos, messages, and files and export the ones you choose, all on your Mac. Planned as a one-time purchase. It isn't available yet. Join the list and we'll email you when it's ready to try. |
| Card 1 | **Your backup stays on your Mac.** Browsing and exporting are planned to happen on your computer. Your backup isn't uploaded to us or to anyone else. It's a Mac app, not a website you upload to. |
| Card 2 | **Look through and export photos, messages, and files.** Planned for a backup that's already on your Mac. You choose what to export and where it goes. You'll see what's in the backup itself, nothing more. |
| Card 3 | **Made for your own backups.** Planned for backups you made of your own iPhone. It isn't designed to recover deleted messages, and it isn't a way into someone else's phone. |
| Card 4 | **Pay once, not a subscription.** Planned as a one-time purchase. Nothing to pay now: this is a list for launch news. |
| CTA | Join the early-access list |
| Signup hint | The app isn't available yet, so there's nothing to download or buy. Leave your email and we'll write when it's ready to try. |
| Privacy line | We'll only email you about this app's launch, and you can ask to be removed anytime. Your email is collected with Google Forms. |
| Success | Thanks, you're on the list / We'll email you when it's ready to try. |
| Invalid email | Enter a valid email address. |
| Footer | This page is an early-access list, not a store. The app isn't available yet. / iPhone and Mac are trademarks of Apple Inc., registered in the U.S. and other countries and regions. This app isn't made by, affiliated with, or endorsed by Apple. |

States: the default form, invalid email (native validity message), and success (form hidden, success focused and announced). These are unchanged from the template. There's no error state, because the hidden-iframe POST can't detect failure (count signups in the Google Form, not from success views).

## 2. Copy decisions (vs PM's brief)

1. **Headline:** kept PM's line, with a comma instead of the em dash so it matches the template style. Privacy is the payoff ("without uploading a file"), as required.
2. **Lede:** "opens an iPhone backup already on your computer" makes it clear the app works on an existing backup on the Mac. It doesn't make a backup or connect to the phone, so it doesn't imply a phone-transfer tool we haven't scoped. "Export the ones you choose" carries "you stay in charge."
3. **Card 1:** PM's privacy card, merged with PM's card 4 ("A Mac app, not a website"), which repeated the same idea. The commitment sentence (no cloud fallback, no crash or usage data containing backup contents) stays **off the page** as an internal product commitment (§5), so the page doesn't carry a long legal-sounding line.
4. **Card 2:** "You'll see what's in the backup itself, nothing more" replaces any completeness promise. The brief notes that messages kept only in the cloud may be missing from a computer backup, and that isn't source-confirmed yet. This line covers it without making an unconfirmed claim or naming iCloud.
5. **Card 3 (new, UX-sensitive framing):** this category attracts two risky intents: **recovering deleted texts** and **reading someone else's phone** (partner or family monitoring). The card sets the scope as your own backups, not deleted-message recovery, and not a way into someone else's phone. It's worded as a scope limit, not an accusation. This keeps signups honest (people who want deleted-message recovery shouldn't count as demand) and keeps the product away from stalkerware framing.
6. **Card 4:** "Pay once, not a subscription" is kept, with no number. "Nothing to pay now" reinforces "not a store." This is allowed by the brief's price rule (license model only).
7. **Hint:** template "isn't out yet" became "isn't available yet", so the exact phrase appears in the lede, hint, footer and meta.
8. **Footer:** added an Apple trademark and non-affiliation line, because the page uses "iPhone" and "Mac" descriptively.
9. **Form:** the brief specifies the backend, so `action` and `entry.187264596` are filled in (shared "Early access list" Google Form). The hidden source field is a commented-out slot named `ENTRY_ID_FROM_STUDIO_LEAD`. Its id doesn't exist yet and isn't invented here.
10. **Template placeholders inside comments** (Ads tag, send_to, provider) were renamed without `{{ }}`, so `grep "{{" index.html` is clean. The source HTML comment doesn't list the pending-spike topics, because page source is public once published.

## 3. What was cut and why

| Cut | Why |
|---|---|
| Any mention of encrypted backups, WhatsApp, iOS/macOS versions | `[pending spike]`. They're off the page entirely, including HTML comments. |
| "Finder" / "iTunes" as the way the backup was made | More Apple trademarks, and it would imply a compatibility promise. "A backup that's already on your Mac" does the job. |
| iCloud wording ("messages only in iCloud may be missing", "alternative to iCloud") | Unconfirmed claim + trademark + reads as a comparison. |
| "Recover", "deleted", "restore", "extract everything", "all your messages" | Recovery and completeness promises the product doesn't plan, and they invite the wrong intent. |
| PM card 4 "A Mac app, not a website" as a separate card | Merged into card 1. Card 4's slot went to the own-backups scope card. |
| iPad mention | Brief: don't lead with it. Omitted to keep scope tight. |
| Competitor names, "alternative to", "better than", review counts | Hard rule: no competitors and no comparisons. Competitor names may appear only as Ads keywords (Acquisition). |
| Price, $39/$59, "founding", "pre-order", "buy now" | No-price rule. |
| Speed, "one click", "every backup", "safe/secure" claims | No reliability or capability promises for unbuilt features. |

## 4. Checklist pass (apps/_templates/fake-door/CHECKLIST.md)

1. Price and offer
   - [x] No price or checkout. "Buy" appears only in "nothing to download or buy" (template's own honesty wording).
   - [x] CTA is "Join the early-access list", with no download button.
2. Not available yet
   - [x] Lede · [x] hint · [x] footer · [x] meta description · [x] intent verbs ("we're building", "planned").
3. No unbuilt promises
   - [x] No capability, accuracy or reliability claims.
   - [x] No compatibility claims (no iOS/macOS versions, no Finder/iTunes).
   - [x] No testimonials or stats.
   - [x] Scope limits stated (own backups, no deleted-message recovery, only what's in the backup).
   - [ ] Commitments copied into the idea file. Listed in §5 below; **PM or Conversion to copy them into the idea notes** (UX didn't edit the idea file).
4. Indexing and hosting
   - [x] noindex, nofollow present.
   - [ ] Hosting private / Pages off: for Conversion at build (nothing created).
   - [x] No other studio product and no maker credit.
   - [x] `grep "{{"` is clean.
5. Form wiring
   - [x] Action and field name match the brief's shared form.
   - [x] Hidden-iframe target.
   - [x] Trim and validate (template JS unchanged).
   - [x] Success state unchanged.
   - [x] No test submission made (none allowed without Studio Lead).
6. Privacy wording
   - [x] Names Google Forms.
   - [x] No "Unsubscribe anytime".
   - [x] Launch-only emails.
   - [ ] **Removal-request owner: not named in the brief.** Open item C3.
   - [x] Product privacy claim is plain and recorded (§5).
7. Trademarks
   - [~] "iPhone" and "Mac" are in the title and headline as descriptive product words (PM's brief allows this). There's no product-name claim and no competitor. The footer non-affiliation line was added. **Flagged to Studio Lead (T1).** No comparison sentence exists to make deletable.
8. Measurement
   - [x] Count from Google Form responses (source-filtered if the forms overlap, excluding QA addresses).
   - [x] Ads slot left commented.
   - [x] No other analytics.
   - [x] Bars are in the prep pack, not on the page.
9. Quality
   - [x] Template CSS and markup unchanged (375 px and keyboard behavior as in the reviewed pages).
   - [ ] Mobile and VoiceOver check in a browser: for Conversion after the build (UX didn't render it).
   - [x] Curly apostrophes used throughout.

## 5. Product commitments from the fake-door copy (copy into the idea notes if the test passes)

1. Browsing and export happen on the Mac. The backup is never uploaded to us or anyone, and there's no cloud fallback. No crash reports or usage data contain backup contents (from PM's brief).
2. It's a native Mac app, not a website.
3. It opens an existing local iPhone backup and lets the user look through **photos, messages, and files** and export what they choose.
4. It shows what's in the backup, with no promise of messages that aren't in it.
5. It's scoped to the user's own backups. No deleted-message recovery feature. Not marketed for accessing someone else's device.
6. One-time purchase (no amount promised).

## 6. Open items

**For Studio Lead (Nick-ask route per INVARIANTS 2026-11-29; batch in decisions/nick-asks.md only if Studio Lead can't settle it):**
- **T1. Apple trademarks.** The page uses "iPhone" and "Mac" descriptively in the `<title>`, headline and meta, with no product name. The footer says: "iPhone and Mac are trademarks of Apple Inc., registered in the U.S. and other countries and regions. This app isn't made by, affiliated with, or endorsed by Apple." Exact question: *"May the iPhone-backup fake door use 'iPhone' and 'Mac' descriptively in its title and headline, with that footer disclaimer, or should the title avoid 'iPhone'?"* Fallback title if declined: "Phone backup browser for Mac: early access". The headline would then need rework, since the job is iPhone-specific. Note that "Mac" is also an Apple mark. INVARIANTS line 41 lists trademarks as legal exposure, which is why this goes to Studio Lead.

**For Conversion (build):**
- **C1.** Copy `index.html` as is into the private hosting repo when Studio Lead says so. Don't publish. Keep noindex.
- **C2.** Source field: if the converter page can still submit to the shared form on launch day, get the hidden source field's `entry.*` id from Studio Lead and uncomment the slot (value `iphone-backup`). Never guess the id.
- **C3.** Name the removal-request owner in this file (checklist §6).
- **C4.** Render check at 375 px and desktop, keyboard and VoiceOver. Tick checklist §4 hosting and §9 quality.
- **C5.** No test submission unless Studio Lead allows one, and delete the row afterward.

**For PM / Acquisition:**
- **P1.** Copy the §5 commitments into the idea notes.
- **P2. Ads framing to match card 3** (suggestion for Acquisition via PM): consider negatives for wrong-intent queries: `recover`, `deleted`, `restore deleted`, `spy`, `monitor`, `track`, `someone else's`, `husband`, `wife`, `girlfriend`, `boyfriend`, `partner`, `without them knowing`, `hack`. These should be checked against the search-terms report, not invented as volumes. Ads shouldn't use "recover" or "all your messages".
- **P3. Encrypted-backup disappointment risk** (unverified, for the spike): many users may have encrypted local backups. If the spike says encrypted backups won't be supported at launch, the MVP has to tell people that clearly. The page stays silent on it per the rules.
- **P4.** The page doesn't mention iPad. If PM wants iPad named lightly, add "or iPad" only to card 2's body, not the headline.

## Studio Lead trademark ruling (2026-11-29), final UX pass
- YES: descriptive "iPhone" / "Mac" in title and headline, footer disclaimer exactly as written. Current title/headline stand.
- Product name must not contain "iPhone" or "Apple": use a neutral working name or "X for Mac" style at most. (Page currently has no product name; keep it that way unless one is chosen under this rule.)
- No Apple logos, Apple-style icons, or device renders suggesting endorsement. Page currently has no images; any visuals Conversion adds must follow this.
- No claims about Apple's own tools (Finder, iTunes, iCloud) beyond what's factual; page currently names none.

## Conversion build

Conversion (2026-11-29, America/Los_Angeles). Built from UX's `index.html` and `NOTES.md` as they stood after the final trademark pass. UX copy was not rewritten or replaced. No product name was added. No repo was created, and nothing was published.

### Changes in this build
- Confirmed the form `action` and email field `entry.187264596` match the live converter page (same shared Early access list Google Form).
- Removed the commented-out hidden source field. Studio Lead (2026-11-29) said no Form change is needed: signups will be split by timestamp. The converter campaign ends 2026-12-05 11:59 PM PT, and this page cannot go live until after that. A converter closed-state page (no form) is being prepared to swap in on 2026-12-06 before this page publishes, so the shared form does not keep collecting converter signups.
- Linked a new `favicon.svg`. It is an abstract archive-box glyph on the page accent color `#1f4d3a`, distinct from the converter's document icon. No phone or device shape, no Apple logo, apple shape, or Apple-style icon. No other images were added.
- Left the title, headline, card 3 ("Made for your own backups"), visible footer disclaimer, and `noindex, nofollow` exactly as UX wrote them. The only footer edit was an HTML comment, updated to note that the Studio Lead trademark ruling of 2026-11-29 stands.
- Ads conversion tag and hook remain commented placeholders for Acquisition later. No Google Ads snippet was added.

### Static accessibility and mobile check
Checked in markup and CSS only (no browser, keyboard, or VoiceOver session in this pass).

- Viewport meta is present: `width=device-width, initial-scale=1`.
- Email field has a visible `<label for="email">`.
- Focus styles: email input and submit button use a 2px `#0b6e4f` outline with 2px offset.
- Heading order is sound: one `h1`, then card `h2`s, then the signup `h2`. The success state reuses `id="signup-heading"` via the existing template script.
- Layout width is `min(40rem, calc(100% - 2rem))` with no fixed `width`/`min-width` above 375px. At 375px the content column is 343px. Inputs and the button are 100% of that column.
- No content images, so no alt-text gaps. The favicon is a `rel="icon"` link, not a page image.
- Success state has `aria-live="polite"`, `tabindex="-1"`, and is focused on submit, matching the template.
- Submit and email controls inherit the template padding; computed height is above the 44px tap-target guideline (no CSS change).
- No obvious markup bugs found, so none were fixed.

Issues reported, not changed: this was a static check only, so C4's in-browser 375px, keyboard, and VoiceOver pass is still open. The hidden-iframe POST still cannot detect a failed submission (known template limitation; count Google Form responses, not thank-you views).

### Rules check
- No dollar amount, currency symbol, discount, checkout, or pre-order on the page. "Buy" appears only in the approved honesty line "nothing to download or buy." "Pay once, not a subscription" and "one-time purchase" are license-model wording with no number, as UX wrote them. The only `$` in the HTML is the end-of-string anchor in the email-validation regex, not a price.
- No competitor names and no comparisons.
- No claims about Apple's own tools (Finder, iTunes, iCloud). No product name.

### Open items
- **C1.** Private hosting repo and Pages stay uncreated until Studio Lead's go. Keep noindex.
- **C2.** Closed. No source field. Signups will be split by date window; converter form comes down first on Dec 6.
- **C3.** Removal-request owner is still unnamed.
- **C4.** In-browser 375px / keyboard / VoiceOver check still needed.
- **C5.** No test submission was made.
- **Ads tag** still needed from Acquisition after Studio Lead's go.
- **T1** is settled (descriptive "iPhone"/"Mac" in title and headline, footer disclaimer unchanged). Title/headline/footer were left as written.
- Converter closed-state file is a draft only; it must not be swapped in until Dec 6, immediately before this page goes live, and after Acquisition pauses the converter campaign.

## C3 resolved (2026-11-29)
Studio Lead owns removal requests (holds Form edit access and deletes rows). The privacy line matches the live converter page word for word, so both route requests the same way.

## PM copy change (2026-11-29)
- Card 2 adds "Planned to work with encrypted backups, using your backup password." (PM: spike confirms; worded "planned" per fake-door intent rule) and its own line "Messages already synced to iCloud may not be in a computer backup, so exports show only what's in the backup." iPad stays off. Pre-change copy: index.pre-pm-copy.html. No publish until Studio Lead's go.
