# 4. Can I do it — right now? — Ability & friction

Wanting isn't doing. Between intention and action sits every field, tap, wait, password, decision and moment of doubt. Most "motivation problems" are really ability problems in disguise.

Evidence key: 🟢 strong · 🟡 mixed / context-dependent · 🔴 failed replication · ⚪ framework / practitioner heuristic

---

## Motivation × Ability × Prompt (Fogg Behavior Model)
💭 *"I want to… but not now, it's a hassle."*
- **What it is:** A behaviour happens when motivation, ability and a prompt come together at the same moment (B = MAP). When behaviour doesn't happen, one of the three is missing. Making the behaviour easier is usually more reliable than pumping up motivation.
- **Evidence:** ⚪ BJ Fogg (2009; *Tiny Habits*, 2019) — framework, widely used, not a tested law.
- **Apply:** Diagnose each drop-off: did they not want to (M), could they not easily (A), or did nothing prompt them at the right time (P)? Fix ability first.
- **Make it click:** Fogg's advice to start tiny — floss one tooth. Design the "one tooth" version of your key behaviour.

## Friction — every step is a tax
💭 *"Another form? Ugh."*
- **What it is:** Each extra field, screen, tap or decision loses some people. Friction compounds.
- **Evidence:** ⚪ Case stories rather than controlled studies. Jared Spool (@jmspool) described ["The $300 Million Button"](https://articles.centercentre.com/three_hund_million_button/) (2009): replacing a forced "Register" step at checkout with "Continue" (account optional) raised purchases sharply — the yearly figure is an estimate. Expedia's widely reported removal of one confusing form field is a similar story.
- **Apply:** List every field and ask: do we need it now? Can we infer it, autofill it, or ask later? Let people act as guests and save the account for after value.
- **Make it click:** Saint-Exupéry's line, in its common English rendering: perfection is achieved "not when there is nothing more to add, but when there is nothing left to take away."

## Defaults & status quo bias
💭 *"I'll just go with what's selected."*
- **What it is:** Most people stick with the pre-selected option. Defaults are among the most powerful design choices you make — and you're always making one, even by leaving things blank.
- **Evidence:** 🟢 Johnson & Goldstein (2003) — organ donor consent far higher in opt-out countries; Madrian & Shea (2001) — automatic retirement enrolment; Samuelson & Zeckhauser (1988); meta-analysis by Jachimowicz et al. (2019). Note: a 2022 re-analysis (Maier et al., PNAS) found little evidence for "nudges" in general after correcting for publication bias — defaults are among the better-supported ones, but measure your own.
- **Apply:** Make the default the option most users would choose if they thought about it, and make changing it easy.
- **Dark side:** Pre-ticked add-ons, consent boxes ticked by default, auto-renew buried in settings.

## Fitts's Law & the thumb
💭 *"Can't reach that button with one hand."*
- **What it is:** Time to hit a target depends on its size and distance. On phones, the thumb's natural reach matters.
- **Evidence:** 🟢 Fitts (1954), one of the most robust findings in human–computer interaction. ⚪ Thumb-zone guidance (Steven Hoober's observations of how people hold phones, 2013).
- **Apply:** Big, reachable primary actions (bottom of screen on mobile). Keep destructive actions away from frequent ones. Minimum touch target around 44–48 px.

## Speed & response time
💭 *"Is it doing anything? Let me tap again."*
- **What it is:** About 0.1 s feels instant; about 1 s keeps the flow of thought; around 10 s is the limit of attention before people switch away.
- **Evidence:** 🟢/⚪ Miller (1968); Card, Robertson & Mackinlay (1991); summarised by Nielsen as [three response-time limits](https://www.nngroup.com/articles/response-times-3-important-limits/). 🟡 The "Doherty threshold" (~400 ms, Doherty & Thadani, 1982) is often quoted; treat as a guideline.
- **Apply:** Acknowledge every tap instantly. Show progress for anything over a second; explain anything over a few seconds. Prevent double-submits.

## Implementation intentions — when and where
💭 *"I'll do it later." (Later never comes.)*
- **What it is:** Planning *when* and *where* you'll act ("if it's 8 pm, I'll log my expenses") makes follow-through much more likely.
- **Evidence:** 🟢 Gollwitzer (1999); meta-analysis by Gollwitzer & Sheeran (2006) shows a medium-to-large effect.
- **Apply:** Instead of "Remind me later", ask "When should we remind you?" with concrete options. Let users schedule the action at the moment they intend it.

## Error prevention & forgiveness
💭 *"Oh no, did I just send it to the wrong person?"*
- **What it is:** People make slips (wrong action, right intention) and mistakes (wrong intention). Good design prevents the first and forgives both.
- **Evidence:** ⚪ Norman (1988/2013); Reason, *Human Error* (1990); poka-yoke ("mistake-proofing") from Toyota's Shigeo Shingo.
- **Apply:** Prevent: constrain inputs, show the payee's name before paying, disable impossible actions. Forgive: undo beats "Are you sure?" — offer undo for a few seconds instead of confirmation dialogs on reversible actions.

## Feedback & visibility of system status
💭 *"Did it go through? I'll tap again… wait, did I just pay twice?"*
- **What it is:** After every action, people need to see that it registered, what state things are in now, and what happens next. Without that, they repeat actions, abandon them, or panic.
- **Evidence:** ⚪ "Visibility of system status" is the first of Jakob Nielsen's ten usability heuristics (1994). Don Norman calls the problem the "gulf of evaluation": the gap between doing something and being able to tell whether it worked (*The Design of Everyday Things*). "Speed & response time" above says how quickly the feedback must arrive.
- **Apply:** Every tap visibly changes something within about 0.1 s (button state, spinner, haptic). Disable the button after submit so nobody pays twice. Confirm outcomes in plain words with the key details ("₹2,400 sent to Rohan · Ref 4821 · 9:42 PM"). Show the current state of anything ongoing (order, refund, verification) where users will look for it — not only in a notification they may have swiped away.
- **Dark side:** Fake feedback — progress bars unrelated to progress, "processing" screens that exist only to slow people down.
- **Make it click:** We press an already-lit lift button again when we're not sure it registered. Your "Pay" button is that lift button — with money attached.

## Accept messy input (Postel's Law)
💭 *"It says invalid number. I typed it correctly — with spaces!"*
- **What it is:** Be liberal in what you accept and strict in what you output.
- **Evidence:** ⚪ Jon Postel (1980), an engineering principle applied to UX.
- **Apply:** Accept phone numbers with spaces, +91 or 0; dates in any sensible format; pasted OTPs. Clean it up yourself.

## The pain of paying
💭 *"₹499 in cash? Hmm… On UPI? Done before I even thought about it."*
- **What it is:** Paying hurts a little, and how much depends on how paying feels: handing over cash usually hurts more than a card, and a card more than an invisible auto-debit. People also keep mental "accounts" — grocery money, fun money, a bonus that feels free — and spend differently from each (mental accounting).
- **Evidence:** 🟡 Prelec & Loewenstein (1998) on the pain of paying; Thaler (1985, 1999) on mental accounting. A 2024 meta-analysis of 71 papers found a small but real "cashless effect" on spending that has weakened over time (Schomburgk, Belli & Hoffmann, 2024); a mega-replication of 13 preregistered studies with over 32,000 participants confirmed that cash feels more painful than card. Among very digital users the gap may shrink or even flip, so test with your own users. Earmarking works for good too: labourers in rural India saved more when wages were split into labelled envelopes, especially envelopes with photos of their children (Soman & Cheema, 2011).
- **Apply:** Separating payment from use (prepaid passes, bundles, subscriptions) makes use feel free — good for engagement, but see the dark side. Show the total clearly at the moment of commitment. Before large or recurring debits, an honest heads-up protects trust. Use mental accounts for good: savings pots named after goals ("Goa trip", "Riya's school fees") get raided less than one general balance.
- **Dark side:** Removing every trace of pain from spending to drive spending people later regret — one-tap credit, quiet auto-debits, "only ₹99 a week" for an annual commitment.
- **Make it click:** In one study, people bid substantially more for sports tickets when they were told they'd pay by credit card rather than cash (Prelec & Simester, 2001). The ticket didn't change; the pain did.

## Break big tasks into small steps
💭 *"This looks endless."* vs *"Just 3 quick steps."*
- **What it is:** Long tasks feel easier when split into visible, manageable steps with progress shown.
- **Evidence:** ⚪/🟡 Widely seen in practice; supported indirectly by goal-gradient research (see 06-feel).
- **Apply:** Multi-step forms with a clear count, one topic per step, and the easy questions first.

## Decision fatigue — use carefully
💭 *"Too many decisions today."*
- **What it is:** The popular idea that self-control and decision quality run out like fuel ("ego depletion").
- **Evidence:** 🔴 A large multi-lab replication (Hagger et al., 2016) found almost no ego-depletion effect. The famous "hungry judges" parole study is disputed (Weinshall-Margel & Shapard, 2011).
- **Apply:** Still reduce decisions — because each one costs time and invites errors, not because willpower "runs out". Don't cite ego depletion as evidence.
