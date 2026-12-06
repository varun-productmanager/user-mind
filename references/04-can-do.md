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

## Accept messy input (Postel's Law)
💭 *"It says invalid number. I typed it correctly — with spaces!"*
- **What it is:** Be liberal in what you accept and strict in what you output.
- **Evidence:** ⚪ Jon Postel (1980), an engineering principle applied to UX.
- **Apply:** Accept phone numbers with spaces, +91 or 0; dates in any sensible format; pasted OTPs. Clean it up yourself.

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
