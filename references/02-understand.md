# 2. Do I get it? — Understanding

Once something is noticed, the user has to make sense of it — fast, with little effort, using what they already know. Confusion feels like stupidity, and people blame the product (or themselves) and leave.

> "I have made this longer than usual because I have not had time to make it shorter." — Blaise Pascal, *Provincial Letters* (1657)

Evidence key: 🟢 strong · 🟡 mixed / context-dependent · 🔴 failed replication · ⚪ framework / practitioner heuristic

---

## Cognitive load
💭 *"Too much going on. I'll come back later."* (They won't.)
- **What it is:** Working memory is small. Every extra element, word, choice or rule the user must process uses it up. Load that doesn't help the task ("extraneous load") is pure cost.
- **Evidence:** 🟢 Sweller (1988), cognitive load theory — strongest in learning research, widely applicable to interfaces.
- **Apply:** One main decision per screen. Remove anything that doesn't help the current step. Move explanations to where they're needed.
- **Make it click:** Steve Krug's book title says it all: *Don't Make Me Think*.

## Working memory limits (and the 7±2 myth)
💭 *"What was the code they sent me again?"*
- **What it is:** People can hold only a few chunks in mind at once — closer to 4 than 7.
- **Evidence:** 🟢 Cowan (2001) — about 4 chunks. ⚠️ Miller's famous "7±2" (1956) is often misused to limit menus to seven items; menus are seen, not remembered, so that rule doesn't apply there.
- **Apply:** Never make users carry information from one screen to the next (OTPs, reference numbers, prices) — show it or autofill it. Chunk long numbers (98765 43210, not 9876543210).

## Recognition over recall
💭 *"I don't remember what it was called, but I'll know it when I see it."*
- **What it is:** Recognising something is much easier than recalling it from memory.
- **Evidence:** 🟢 memory research; ⚪ one of Nielsen's 10 usability heuristics (1994).
- **Apply:** Show options instead of asking users to type them. Show recent searches, recent payees, previous answers. Use icons with labels, not icons alone.

## Hick–Hyman law
💭 *"So many options… which one is for me?"*
- **What it is:** Decision time grows with the number of choices (logarithmically, for simple equal choices).
- **Evidence:** 🟢 Hick (1952), Hyman (1953) for simple choice reaction time. ⚠️ Over-applied: for complex decisions (plans, products) the problem isn't count alone but how hard options are to compare.
- **Apply:** Reduce visible choices at decision points; group the rest; recommend a default for people who don't want to choose.

## Conventions (Jakob's Law)
💭 *"Where's the menu? It's always top-left…"*
- **What it is:** Users spend most of their time in *other* products, so they expect yours to work the same way.
- **Evidence:** ⚪ Jakob Nielsen (2000), practitioner principle with strong practical support.
- **Apply:** Use standard patterns for standard tasks (login, checkout, settings, search). Spend originality where it creates value, not on reinventing the back button.
- **Make it click:** Nobody wants a creative door handle.

## Mental models
💭 *"I thought 'Archive' meant delete…"*
- **What it is:** Users build a picture of how the system works. When your design's model differs from theirs, they make "mistakes" that are really design errors.
- **Evidence:** ⚪ Don Norman, *The Design of Everyday Things* (1988, rev. 2013) — conceptual framework, widely validated in practice.
- **Apply:** Use the user's words, not internal or regulatory jargon. Test labels with real users ("what do you think happens if you tap this?").

## Affordances & signifiers
💭 *"Is this tappable? It doesn't look like a button."*
- **What it is:** An affordance is what an object allows; a signifier is the cue that shows it. Flat design often removes signifiers.
- **Evidence:** ⚪ Gibson (1979) for affordances; Norman (2013) for signifiers.
- **Apply:** Make tappable things look tappable. Make disabled states clearly disabled and explain why ("Enter your PIN to continue").

## Gestalt grouping
💭 *"These things belong together."*
- **What it is:** The mind groups things that are close (proximity), look alike (similarity), or share a boundary (common region).
- **Evidence:** 🟢 Gestalt psychology (Wertheimer, 1923); common region shown by Palmer (1992).
- **Apply:** Put labels near their fields, related settings in one card, and leave more space between groups than within them.

## Processing fluency
💭 *"This feels easy — I like it."* / *"This is hard to read — is it legit?"*
- **What it is:** Things that are easy to process feel more true, more likeable and more trustworthy.
- **Evidence:** 🟡 Reber & Schwarz (1999); Alter & Oppenheimer (2009). 🔴 The related claim that hard-to-read fonts make people think more carefully failed to replicate (Meyer et al., 2015).
- **Apply:** Readable type, plain words, familiar layouts. Clarity is not just usability — it's credibility.

## Curse of knowledge
💭 *"What on earth is 'mandate re-registration'?"*
- **What it is:** Once you know something, it's hard to imagine not knowing it. Teams write for themselves.
- **Evidence:** 🟢 Camerer, Loewenstein & Weber (1989). Elizabeth Newton's tapping study (1990): tappers predicted listeners would recognise half of the songs; listeners got about 1 in 40.
- **Apply:** Have someone outside the team read every key screen. Replace internal and regulatory terms with what it means to the user ("KYC" → "Verify your identity — takes 2 minutes").

## Progressive disclosure & conservation of complexity
💭 *"I only need the basics right now."*
- **What it is:** Show what most people need now; reveal advanced options on demand. Complexity can't be deleted, only moved — so move it to the system or later, not onto the user (Tesler's Law).
- **Evidence:** ⚪ practitioner principles (Larry Tesler; widespread practice).
- **Apply:** Defaults for most, "More options" for the few. Let the system handle complexity (auto-detect bank from IFSC) instead of asking.
- **Make it click:** Marcus Aurelius: "Occupy thyself with few things, says the philosopher, if thou wouldst be tranquil." (*Meditations* 4.24, trans. George Long, 1862)

## Information scent
💭 *"I need my statement. 'Reports'? 'Documents'? 'More'? …I'll try 'More'."*
- **What it is:** People navigate like animals foraging for food: at every click they follow the label that "smells" most like what they want, and they give up when the scent goes cold.
- **Evidence:** 🟢 Information foraging theory (Pirolli & Card, 1999), backed by lab models and decades of usability testing; Jared Spool (@jmspool) made "scent of information" a practitioner staple.
- **Apply:** Label links and menu items in the user's words for their goal ("Download statement"), not your org chart ("Documents & Reports"). The page after a click should confirm the scent at once — repeat the words they clicked in its heading. Avoid vague catch-alls ("More", "Explore", "Resources"). When search fails, read what people typed: that's their vocabulary.
- **Dark side:** Bait labels — a "Download" button that leads to an upsell, or a "Cancel" link that leads three screens deep into retention offers.
- **Make it click:** A bee doesn't read a map of the garden; it follows the strongest smell. Your navigation menu is the garden.

## Plain language
💭 *"Just tell me what happens to my money."*
- **What it is:** Short words, short sentences, active voice, the user's vocabulary.
- **Evidence:** 🟢 large body of plain-language research shows faster comprehension and fewer errors, especially for low-literacy and second-language readers.
- **Apply:** Lead with the outcome ("Your money is safe. It will be back in your account by tomorrow."). Aim for words a 12-year-old would understand. Test in every language you ship.
