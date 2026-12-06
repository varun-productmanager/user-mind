# 1. Do I notice it? — Attention

Attention is the first gate. If the user never sees the button, the message or the warning, nothing else matters. People don't read screens; they scan them for what they came for and ignore the rest.

> "A wealth of information creates a poverty of attention." — Herbert Simon, *Designing Organizations for an Information-Rich World* (1971)

Evidence key: 🟢 strong · 🟡 mixed / context-dependent · 🔴 failed replication · ⚪ framework / practitioner heuristic

---

## Selective attention & inattentional blindness
💭 *"There was a button there? I didn't even see it."*
- **What it is:** People only perceive what their attention is on. When focused on a task, they can miss things in plain sight.
- **Evidence:** 🟢 Simons & Chabris (1999) — about half of viewers counting basketball passes missed a person in a gorilla suit walking through the scene.
- **Apply:** Put what matters where the user's attention already is — next to the thing they're doing, not in a banner elsewhere. Place errors beside the field, not at the top of a long form.
- **Dark side:** Hiding fees or opt-outs where attention isn't.
- **Make it click:** The gorilla video. If people miss a gorilla, they will miss your "important update" banner.

## Visual hierarchy & salience
💭 *"OK, what am I supposed to look at first?"*
- **What it is:** Size, contrast, colour, position and whitespace tell the eye where to go. Without a clear hierarchy, everything competes and nothing wins.
- **Evidence:** 🟢 salience guiding attention is well established in vision research. 🟡 Specific scanning shapes (the "F-pattern" from Nielsen Norman Group eye-tracking) depend on layout and content — treat them as tendencies, not laws.
- **Apply:** One primary action per screen. Do the squint test: blur your eyes — the most important thing should still stand out.
- **Dark side:** Making "Accept all" bright and "Manage choices" grey and tiny.
- **Make it click:** Lao Tzu (Tao Te Ching, ch. 11) observed that a bowl is useful because of its emptiness. Whitespace is not wasted space; it is what lets the important thing be seen.

## Isolation effect (Von Restorff)
💭 *"That green one — that's the one I tap."*
- **What it is:** An item that stands out from its neighbours is noticed and remembered more.
- **Evidence:** 🟢 von Restorff (1933); replicated many times in memory research.
- **Apply:** Make the recommended plan, the primary CTA or the critical warning visually different — and only one thing per screen. If everything is highlighted, nothing is.
- **Dark side:** Highlighting the most expensive plan as "Recommended" when it isn't best for most users.

## Banner blindness
💭 *"Looks like an ad. Skip."*
- **What it is:** Users learn to ignore anything that looks like an advertisement — boxes, banners, carousels, flashy colours — even when it's useful.
- **Evidence:** 🟢 Benway & Lane (1998); confirmed in later eye-tracking studies.
- **Apply:** Put important information in the content flow, styled like content. Don't put key instructions in a hero carousel.
- **Make it click:** The more a message shouts, the more it looks like an ad, and the less it is seen.

## Serial position effect (primacy & recency)
💭 *"I remember the first option and the last one…"*
- **What it is:** People remember and choose items at the beginning and end of a list more than the middle.
- **Evidence:** 🟢 Murdock (1962) and decades of memory research.
- **Apply:** Put the most important items first (and the key action last) in lists, menus, onboarding carousels and comparison tables. Bottom navigation: key destinations at the edges or centre.
- **Dark side:** Burying the cheapest option in the middle of a long list.

## Change blindness
💭 *"Did something just change? I didn't notice the total went up."*
- **What it is:** People often fail to notice changes, especially during a screen transition, a scroll or a page reload.
- **Evidence:** 🟢 Rensink, O'Regan & Clark (1997).
- **Apply:** When something changes because of the user's action — price, cart, a validation error — mark it: animate it, highlight it briefly, or say it ("Price updated: ₹499 → ₹549").
- **Dark side:** Changing a price or adding an item silently between steps.

## Personal relevance (cocktail party effect)
💭 *"Hey, that's my name / my city / my order."*
- **What it is:** Things that are personally relevant — your name, your stuff, your situation — break through attention filters.
- **Evidence:** 🟢 Moray (1959) — people noticed their own name in an ignored audio channel.
- **Apply:** Lead notifications and headlines with what's specific to this user ("Your refund of ₹340 is on its way"), not with the brand.
- **Dark side:** Fake personalisation ("Rahul, you've been selected!") that is really a mass blast. It works once and then poisons trust.

## Habituation (warning fatigue)
💭 *"Another popup. Click OK."*
- **What it is:** Repeated signals lose their power. People stop processing warnings, confirmations and notifications they see often.
- **Evidence:** 🟢 Thompson & Spencer (1966) on habituation; Anderson et al. (2015) showed brain responses to repeated security warnings drop quickly.
- **Apply:** Save warnings and confirmations for consequential, rare actions. Vary or escalate truly critical warnings. Ration notifications — every unnecessary one weakens the next important one.
- **Make it click:** The boy who cried wolf — taught by product teams every time they confirm "Are you sure?" on trivial actions.

## Satisficing — users scan, they don't read
💭 *"Blah blah blah… there's a button. Tap."*
- **What it is:** People don't look for the best option; they take the first one that seems good enough. On screens they scan for words that match their goal, skip the rest, and muddle through rather than learn how something works.
- **Evidence:** 🟢 Herbert Simon coined "satisficing" (1956). Eye-tracking and log studies agree that people read little: one large analysis estimated users read at most about 28% of the words on an average page visit, more likely around 20% (Nielsen, 2008, using data from Weinreich et al., 2008). Carroll & Rosson (1987) named the "paradox of the active user": people skip manuals and tutorials to get going, even when learning first would save them time.
- **Apply:** Write for scanners — put the key word first in headings, buttons and list items ("Refund status", not "Click here to know the status of your refund"). One idea per paragraph. Assume tutorials, tooltips and onboarding carousels will be skipped; teach in context, at the moment of need. Make the first reasonable-looking choice the right one, because that's the one people will pick.
- **Dark side:** Burying the important part (auto-renewal, fees, data sharing) in text you know nobody reads, then calling it "disclosed".
- **Make it click:** Herbert Simon's ant on the beach: its path looks complicated, but the complexity belongs to the beach, not the ant (*The Sciences of the Artificial*, 1969, paraphrased). When users seem "irrational" on your screen, look at the screen.
