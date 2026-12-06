_Example output of the **user-mind** skill reviewing a design (fitness-app onboarding, described screen by screen). The product, people and numbers are fictional. Generated unedited from the prompt below._

_Evidence key: 🟢 strong · 🟡 mixed or conditional · 🔴 failed replication, hypothesis only · ⚪ framework or heuristic_

**Prompt**

> Here's the onboarding for our fitness app, FitStreak. 60% of people who install it drop off before the paywall and only 4% start the trial. Can you review it from the user's point of view and tell me what to change?
>
> 1. Splash: full-screen video of a gym, "Become unstoppable." Button: "Get started".
> 2. Sign up: email, password (min 10 chars, 1 symbol), full name, date of birth, gender, height, weight — all required, one screen. Button: "Create account".
> 3. System prompt: "FitStreak would like to send you notifications" (shown immediately after signup).
> 4. System prompt: "Allow FitStreak to use your location?" (we use it to suggest nearby gyms, a minor feature).
> 5. Pick your goals: 12 tiles (lose weight, build muscle, run 5K, flexibility, etc.) — "Pick at least 3".
> 6. Paywall: "Unlock your plan". Two plans: Annual ₹3,999 (pre-selected, shown as "₹333/mo") and Monthly ₹499. Banner: "Offer ends in 09:59" (the timer restarts every time the screen opens). Big button: "Start 7-day free trial". Small grey link at the bottom: "No thanks, I don't care about my health".
> 7. Home: empty dashboard, "No workouts yet".

---

# User Mind Review: FitStreak onboarding (install → paywall → home)

**In one line:** Before seeing a single workout, the user is asked for their weight, two permissions, three goals and ₹3,999, and is then shamed for saying no. Show them their plan first, ask for everything else at the moment it has a reason, and make the paywall honest.

## Frame
- **Behaviour we want:** A new installer sees their personalised plan, starts the 7-day trial knowing exactly what it will cost, and completes a first workout within 24 hours. (Trial starts alone are the wrong target. A trial with no workout in it is a cancellation waiting to happen.)
- **Primary user & arriving state of mind:** A 24–35-year-old in an Indian city, on the sofa on a Sunday night after an Instagram reel or a friend's nudge. They're hopeful ("this time I'll actually do it"), a bit guilty about their fitness or body, and have started and quit before (a gym membership, another app). They have about three minutes of attention and aren't in workout clothes. Anything that makes them feel judged lands on a sore spot.
- **Minds walked:** The First-Timer (a hopeful restarter), primary, plus spot checks as The Sceptic and The Rusher.
- **Stakes:** For the user: ₹3,999, personal body data, and one more "I failed again" story. For FitStreak: the 40% who reach the paywall are the whole revenue pipe. Trialists who never work out will cancel.
- **Assumptions:**
  - FitStreak's core value is a personalised workout plan (home and gym) with daily guided workouts and a streak.
  - "4% start the trial" means 4% of installs, which is about 1 in 10 of the 40% who reach the paywall. If it's 4% of paywall viewers, the paywall problem is even bigger.
  - No step-level funnel was shared. I assume most of the 60% is lost at the signup screen. Instrument each step to confirm this (see Experiments).
  - "No thanks" leads to Home with some free content. The trial auto-converts to the selected plan (annual by default), and today there's no stated charge date and no reminder.
  - The users are mostly on Android and comfortable with English.

## Walkthrough

### Step 1: Splash with a gym video, "Become unstoppable." and "Get started"
💭 "Nice video. Very fit people, very big gym… I don't have a gym. 'Become unstoppable', okay, but what *is* this? Workouts? Diet? Tracking? Fine, Get started."

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Do I notice it? | ✅ | One full-screen moment, one button. Clean. Protect this. | — |
| Do I get it? | ⚠️ | It's a slogan, not a promise. Nothing says what the app does, how long it takes, or that it's for beginners too. | **Jobs to be done** (⚪): people hire a product for progress ("lose 5 kg without a gym"), not for an adjective. |
| Do I want it? | ⚠️ | An elite-gym video tells a beginner "this is for people who are already fit". | **Social proof** (🟡) works best when it comes from people *like me*. |

**Evidence note:** "Become unstoppable" is identity framing. The famous finding that identity labels change behaviour ("be a voter" vs "vote") failed large replications (🔴, Gerber et al. 2016; 2018). A concrete promise of progress will do more than an aspirational label.

### Step 2: Sign up, with 7 required fields on one screen
💭 "Seven fields. The password needs 10 characters *and* a symbol, for a workout app? … Weight. Do I have to? I don't even know it right now, and I really don't want to type it in before I've seen anything. Gender, date of birth… ugh. I'll do this later." *(Later never comes.)*

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Can I do it now? | ❌ | Seven required fields, three keyboard types, and a password rule that many people will fail on the first try. Every field is a tax, and the taxes add up. | **Friction** (⚪): in Jared Spool's [$300 Million Button](https://articles.centercentre.com/three_hund_million_button/) case, making registration optional at checkout raised purchases sharply. |
| Do I want it? | ❌ | The app asks for everything before giving anything, so the user has no reason yet to invest. | **Reciprocity** (🟡): give before you ask. |
| Do I trust it? | ⚠️ | Weight, date of birth and gender are asked with no reason given. For someone who installed because they're unhappy with their weight, typing it into a stranger's form is the emotional low point of the flow. | **Ask in context** (⚪, contextual integrity): data feels OK to share only when the reason fits the moment. |

**Evidence note:** Don't blame this drop on "decision fatigue". Ego depletion largely failed to replicate (🔴, Hagger et al. 2016). The real cost is simpler: each field takes time and invites an error. This screen is almost certainly where most of your 60% goes.

### Step 3: Notifications system prompt, right after signup
💭 "Notifications? You haven't done anything for me yet. What will you send, 'We miss you!' spam? Don't Allow."

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Do I trust it? | ❌ | An ask with no context and no stated benefit reads as "they want to spam me". | Ask in context (⚪) |
| Will I come back? | ❌ | For a streak app, the reminder *is* the prompt that brings people back. A "Don't Allow" is hard to undo. iOS shows this system prompt only once, and Android stops showing it after repeated denials, so from then on the user has to go to Settings. You're spending your most valuable permission at the moment it's least likely to be granted. | **Fogg Behavior Model** (⚪): no prompt, no behaviour. |

### Step 4: Location system prompt
💭 "Why does a *workout* app need my location? Are they tracking me? … Don't Allow. Hmm, now I'm a bit suspicious of this whole thing."

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Do I trust it? | ❌ | A minor feature (nearby gyms) comes with a major ask. Two permission prompts in a row before any value say "your data first, you second". That damages benevolence and integrity, two of the three things people judge trust on. | **Three parts of trust** (🟢, Mayer, Davis & Schoorman 1995): ability, benevolence, integrity. |

**Note:** The two prompts probably don't cause much of the 60%, because users can tap "Don't Allow" and carry on. Their cost shows up later: less trust at the paywall, fewer reminders delivered, and lower day-7 retention.

### Step 5: Pick your goals, with 12 tiles and "Pick at least 3"
💭 "Finally, a question about *me*. I want to lose weight… that's it. Why three? Fine: lose weight, flexibility… run 5K? Sure, whatever."

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Can I do it now? | ✅ | Tappable tiles, no typing, about the user. This is the best screen in the flow. | — |
| Do I get it? | ⚠️ | "At least 3" forces people to pick goals they don't have. The plan built from those answers is diluted and feels less like theirs. | **Autonomy** (🟢, self-determination theory, Deci & Ryan): being forced removes the sense that it's my choice. |
| Do I want it? | ⚠️ | This is the only personalisation before the paywall, but nothing visibly comes of it. The answers disappear into a paywall. | — |

**Evidence note:** Don't cut the 12 tiles because of "too many choices". Across 50 experiments, the jam-study effect averages about zero (🟡/🔴, Scheibehenne et al. 2010). The number of tiles isn't the problem. The forced "3" is.

### Step 6: Paywall, "Unlock your plan"
💭 "Unlock *what* plan? I haven't seen one. ₹333 a month… oh wait, it's ₹3,999 for the year, charged… when? 'Offer ends in 09:59', what offer? Nothing's discounted. … 'No thanks, I don't care about my health.' Wow. I installed this *because* I care about my health. Close."

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Do I get it? | ❌ | "Your plan" is something the user has never seen. The screen doesn't say which plan the trial turns into or when the charge happens. | — |
| Do I want it? | ❌ | ₹3,999 now, for a benefit that is invisible and in the future. | **Present bias** (🟢): present costs loom large and future benefits get heavily discounted. |
| Do I notice it? | ⚠️ | "₹333/mo" is more visible than the ₹3,999 total and the charge date. The decline option is a small grey link (which is also hard to read for anyone with low vision). | **Framing** (🟢): the dark side is framing that hides the real total. |
| Do I trust it? | ❌ | A timer that restarts is a lie the user can catch by reopening the screen once. Once integrity is lost, it doesn't come back cheaply. | Three parts of trust (🟢) |
| How did it feel? | ❌ | The last words of onboarding are a guilt trip, aimed at a user who arrived feeling guilty. | **Reactance** (🟢): pressure and shame produce push-back. |
| Can I do it now? | ✅ | The big "Start 7-day free trial" button is clear, and "free" lowers the barrier. Keep it. | Zero-price effect (🟡) |

Already right: pre-selecting annual and showing its monthly equivalent is a legitimate, useful comparison, *as long as the total sits next to it*.

**The Sceptic, next day:** "09:59 again. So that was fake. What else is?"

### Step 7: Home, with an empty dashboard and "No workouts yet"
💭 *Trialist:* "I just agreed to ₹3,999 in a week and I get… an empty screen? Where's my plan? What do I do now?"
💭 *Decliner:* "Nothing here for me." *Uninstalls.*

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| How did it feel? | ❌ | The journey ends on nothing. For the trialist, the moment that should confirm the decision creates doubt instead. | **Peak–end rule** (🟢): people remember the worst moment and the ending. Here both are on the last two screens. |
| Will I come back? | ❌ | There's no next action and no time set, and reminders were probably denied in step 3. Nothing says when or where the first workout happens. | **Implementation intentions** (🟢): planning when and where makes follow-through much more likely. |
| Can I do it now? | ❌ | The behaviour you actually want, a first workout, isn't on the screen at all. | — |

## Other minds
**The Sceptic** (burned by subscriptions before)
- The location prompt in step 4 confirms the suspicion: "data harvesting".
- They see ₹333/mo, then find ₹3,999 in the details: "they tried to trick me", even though the price itself is reasonable.
- They reopen the paywall and see the timer back at 09:59. Trust is gone, and a 1-star review quoting "I don't care about my health" is likely.
- Needs: the total upfront, the charge date, a reminder before the charge, and a visible way to cancel.

**The Rusher** (opens it in an auto or between meetings)
- Seven fields, a number pad, a date picker and a password rule can't be done one-handed in 30 seconds.
- One rejected password and the app is closed. If they come back, they start from zero.
- Needs: one-tap Google or phone sign-in, saved progress, and a first workout of 10 minutes or less they can do tonight.

## What's already working (protect it)
- One clear primary button on the splash and the paywall.
- Goal tiles: quick, tappable and about the user.
- A free trial, and an annual option shown with its monthly equivalent.
- The instinct to personalise. It just needs to *show* the result before asking for money.

## Fixes (ranked)

| # | Fix (specific) | Why it works: the science | Make it click: the art | Impact | Effort |
|---|---|---|---|---|---|
| 1 | **Show the plan before asking for anything.** New order: Splash → 4 one-tap questions (main goal, level, home or gym, minutes per day) → "Your plan" preview (week 1 laid out, tomorrow's first workout named) → "Save my plan" (account) → reminders → paywall → Home. *Small version:* keep today's order but add a plan-preview screen between goals and paywall, and put that plan on the paywall. | **Reciprocity** (🟡): value first makes later asks feel fair. **Present bias** (🟢): a concrete plan *today* beats "become unstoppable" *someday*. | The shopkeeper offers chai before the sale. Or Kabir's date palm: a tall tree that gives no shade and keeps its fruit out of reach. A plan behind a lock is that fruit. | High | Med (guest state) / Low (small version) |
| 2 | **Cut signup to one tap and move body stats to where they matter.** Offer "Continue with Google" and "Continue with phone number" (OTP), plus first name. Ask height and weight inside the plan builder as optional questions, with a reason: "Helps us set your starting intensity. Only you see this. [Skip for now]". Add kg/lb and cm/ft-in toggles. Replace date of birth with year of birth. Make gender optional, with "Prefer not to say". If you keep passwords: 8+ characters, a show/hide toggle, and rules checked live as the user types. | **Friction** (⚪) and **ask in context** (⚪): every field removed or deferred stops losing people; a reason turns a demand into a trade. | *Atithi Devo Bhava*: the guest is God. You don't ask a guest their weight at the door. | High | Low–Med |
| 3 | **Make the paywall honest.** Remove the restarting timer, or show a real offer with a real end date. Show the user's plan at the top. Present annual as "₹3,999/year · ₹333/month · save 33%". Add a trial timeline. Replace the shaming link with "Not now, continue with free workouts" in readable text (copy below). | **Three parts of trust** (🟢): integrity is judged on exactly these details. **Framing and anchoring** (🟢) used honestly: the *true* 33% saving (₹3,999 vs ₹5,988 for 12 monthly payments) is a stronger anchor than a fake clock. **Reactance** (🟢): shame makes people push back. | Rory Sutherland's point that a ride-hailing map doesn't bring the car faster; it removes the uncertainty ([TED](https://www.ted.com/talks/rory_sutherland_perspective_is_everything)). A trial timeline is that map for the user's money. | High (trust, trial→paid; trial starts to be tested) | Low |
| 4 | **Ask for notifications only after the user picks a workout time.** "When will you usually work out?" with [Morning ~7 am] [Lunch ~1 pm] [Evening ~7 pm] [I'll choose each day]. Then: "We'll send one reminder at 7:00 am on your workout days. Nothing else." [Turn on reminders] [Not now]. Show the system prompt only after "Turn on reminders". | **Implementation intentions** (🟢, medium-to-large effect in meta-analysis): choosing when and where raises follow-through. Ask in context (⚪). | Kabir: *"Kaal kare so aaj kar, aaj kare so ab"*, do tomorrow's work today and today's work now. Pinning the workout to 7 am is how "tomorrow" becomes a time. | High (opt-in, day-7 workouts) | Low |
| 5 | **Replace the empty home with today's workout.** Top card: "Today · Starter Burn · 12 min · no equipment · [Start]". Below it, a week strip showing the 3 planned days. Streak copy: "Your streak starts with your first workout. Rest days in your plan count too." Free users get the same card with free starter workouts. | **Peak–end rule** (🟢): the ending is what gets remembered, so end on a clear next step. Implementation intentions (🟢). | Colonoscopy patients whose procedure ended more gently remembered the whole thing as less unpleasant (Redelmeier, Katz & Kahneman 2003). And BJ Fogg's "floss one tooth": make the first workout small enough to do tonight. | High | Low–Med |
| 6 | **Take location out of onboarding.** Ask only when someone taps "Gyms near me": "Allow location to find gyms near you, or type your area." | Ask in context (⚪); three parts of trust (🟢). | Occam's razor: don't add asks beyond what's needed. | Med | Low |
| 7 | **One main goal, not three.** "What's your main goal?" as a single choice (12 tiles is fine), then an optional "Anything else? (up to 2)". Show "1 of 4" progress on each plan question. | **Autonomy** (🟢): the user chooses; nothing is forced. Plainly, forced picks also make the plan worse. | Marcus Aurelius: *"Occupy thyself with few things, says the philosopher, if thou wouldst be tranquil."* (*Meditations* 4.24, trans. George Long) | Med | Low |
| 8 | **Make the splash a promise.** "Your workout plan, built in 60 seconds. 10–30 minutes a day, at home or in the gym." Button: "Build my plan". Show everyday people in a living room, a park and a gym, and show a still frame instantly while the video loads on slow data. | **Jobs to be done** (⚪); social proof from people like me (🟡). | Christensen's milkshake story: commuters "hired" a milkshake for a boring drive, so its competition was bagels, not other milkshakes. Your competition is the sofa and free YouTube workouts, not other gyms. | Med | Low |
| 9 | **Design the streak to forgive.** Planned rest days count toward the streak. Give one free "streak repair" a week. Celebrate totals ("12 workouts done") and never shame a break. | **Streaks** (🟡, Silverman & Barasch 2023): broken streaks reduce later engagement, but less when they can be repaired. Habits take a median of about 66 days, with a range of 18 to 254 (🟡, Lally et al. 2010), not 21. | Kabir's gardener: *"mali seenche sau ghada, ritu aaye phal hoye"*. Pour a hundred pots of water; the fruit comes in its season. | Med (day-30 retention) | Med |

### Before → after: the copy that matters most

**Paywall**
> *Before:* "Unlock your plan" · Annual ₹333/mo (pre-selected) · Monthly ₹499 · "Offer ends in 09:59" · [Start 7-day free trial] · *No thanks, I don't care about my health*
>
> *After:*
> **Your plan is ready, {first name}**
> [Week 1 preview: 3 home workouts · 15 min each · starts tomorrow 7 am]
> ● **Annual**: ₹3,999/year · ₹333/month · *Save 33%* (Best value)
> ○ **Monthly**: ₹499/month
> **How your free week works**
> Today: full access, free
> Day 5: we'll remind you before you're charged
> Day 7: ₹3,999 for the year (or ₹499 for the month), unless you cancel. Cancel anytime in 2 taps.
> **[Start my free week]**
> Not now, continue with free workouts

**Signup (after the plan preview)**
> *Before:* 7 required fields · [Create account]
> *After:* **Save your plan** · "So it's here tomorrow at 7 am." · [Continue with Google] · [Continue with phone number] · *Use email instead*

(The notification and home copy are in fixes 4 and 5.)

## Ethics check
**Dark patterns already in the flow** (flagged even though you didn't ask):
1. **Fake urgency.** "Offer ends in 09:59" restarts on every open, and no offer is visible. It fails the truth and sunlight tests. Remove it, or replace it with a real offer and a real date.
2. **Confirmshaming.** "No thanks, I don't care about my health" fails the mirror test: would you show it to your own parents? It's especially harsh for an audience that arrives feeling guilty about their health.
3. **Obstruction (mild).** The decline is a small grey link under a giant button, which fails the exit test. Make "Not now" normal size with readable contrast.
4. **A total hidden by framing.** "₹333/mo" is the headline for a ₹3,999 upfront charge. That's fine as a comparison, but not as the main number.
5. **Forced-continuity risk.** The trial converts to ₹3,999 with no stated charge date and no reminder (assumed). Add the timeline and a reminder 2 days before.
6. **Data before need.** Location for a minor feature, and required date of birth, gender and weight before any value. This isn't a classic dark pattern, but it fails the goal test: it serves you, not the user.

In Kant's terms, the current paywall uses the user's guilt against their own interest, which treats them as a means. The restarting timer and the trial auto-charge disclosure are worth a check with your legal team.

**The recommendations, tested against the same rules:**
- *Annual pre-selected* passes only if the total, the saving and the charge date sit right next to it and cancelling is easy. For an audience that often quits, also test having no default (Experiment 2).
- *"Save your plan"* is honest loss framing, because the plan is real and would genuinely be lost. Passes.
- *Any "Building your plan…" screen* should show only steps that are really happening, with no fake delays.
- *Reminders* should be one per workout day at the user's chosen time, easy to change, with no "We miss you 😢" guilt pushes. Passes.
- *The forgiving streak* passes the mirror test and is better for bodies: rest is part of training, and a streak that punishes rest days works against the user's actual goal.

## 7-Question Scorecard
| Question | Now (0–5) | After fixes (0–5) | Why |
|---|---|---|---|
| Do I notice it? | 3 | 4 | The primary buttons are clear, but the total, the charge date and the decline option are hard to see. After the fixes, everything that matters to the decision is visible. |
| Do I get it? | 2 | 4 | Now there's a slogan splash, unexplained data asks, and "Unlock your plan" with no plan. After: a promise, then questions, then a visible plan. |
| Do I want it? | 1 | 4 | Nothing of value is shown before ₹3,999 is asked. After, the plan and the first workout do the selling. |
| Can I do it now? | 1 | 4 | Now: 7 required fields, a strict password and 3 forced goals. After: one-tap sign-in, optional stats and one goal. |
| Do I trust it? | 1 | 4 | Now: two permissions with no reason, a fake timer and a hidden total. After: every ask has a reason, and the paywall is honest. |
| How did it feel? | 1 | 4 | It now ends on shame and an empty screen. After, it ends on "Today: 12 minutes. Start." |
| Will I come back? | 1 | 3 | Now reminders are probably denied and there's no next step. After: a reminder pinned to a time and a forgiving streak. Habits still take weeks, so the workouts themselves have to earn the rest. |

_Structured judgment, not measurement. The experiments below are how you find out._

## Experiments
**Before any A/B test:** log every step (splash → signup start → signup complete → each permission → goals → paywall view → trial start → first workout), so you know exactly where the 60% goes. Run a 5-person think-aloud usability test with people who have quit a fitness app before. Within a week it will tell you whether the monologues above are right.

| # | Hypothesis | Metric | Expected direction | How to run |
|---|---|---|---|---|
| 1 | Because of **reciprocity** and **present bias**, we believe moving signup after a plan preview (guest mode) will cause more installers to reach the paywall and start a trial, for the First-Timer. | Install → paywall view %; trial starts per install. Guardrail: first workout within 24 h. | ↑ reach, ↑ trials per install | A/B on new installs, 2 weeks. Ship the small version (plan preview before paywall) first if guest mode is slow to build. |
| 2 | Because of **trust (integrity)** and **reactance**, we believe removing the restarting timer and the shaming link, and adding the total price and a trial timeline, will keep trial starts about flat while raising trial → paid and cutting early cancellations, for the Sceptic. | Trial start %; trial → paid %; cancellations in the first 48 h; refund requests; reviews mentioning "trick" or "scam". Guardrail: revenue per install. | Trial starts flat (a small dip is possible); trial → paid ↑; cancellations ↓ | A/B. Optional third arm: no plan pre-selected. |
| 3 | Because of **implementation intentions** and **asking in context**, we believe asking "When will you work out?" before a pre-prompted notification request will raise opt-in and first-week workouts, for the First-Timer and the Rusher. | Notification opt-in %; % with ≥2 workouts by day 7. | ↑ both | A/B. |
| 4 | Because of the **peak–end rule**, we believe replacing the empty home with a "Today's workout" card will raise first workouts within 24 h and reduce early trial cancellations, for trialists and decliners. | % first workout ≤24 h; trial cancellations by day 3; day-7 retention for free users. | ↑ workouts, ↓ cancellations | A/B, or a 10% holdout once shipped. |
| 5 | Because of **present bias**, we believe showing the paywall *after* a first workout of 10 minutes or less (instead of after the plan preview) will raise trial → paid and day-30 retention, possibly at the cost of fewer paywall views, for the First-Timer. | Trials per install; trial → paid; revenue per install at day 30. | Trials per install flat or ↓; trial → paid ↑; net revenue: let the test decide | 3-arm A/B: current / after plan preview / after first workout. |

## Principles used
- **Reciprocity** — 🟡 — Regan (1971); Cialdini, *Influence* (1984)
- **Present bias** — 🟢 — Laibson (1997); O'Donoghue & Rabin (1999)
- **Friction** — ⚪ — Jared Spool, "The $300 Million Button" (2009)
- **Ask in context (contextual integrity)** — ⚪ — Nissenbaum (2004)
- **Three parts of trust** — 🟢 — Mayer, Davis & Schoorman (1995)
- **Framing & anchoring** — 🟢 — Tversky & Kahneman (1974; 1981); replicated in Many Labs (Klein et al., 2014)
- **Reactance** — 🟢 — Brehm (1966)
- **Implementation intentions** — 🟢 — Gollwitzer (1999); meta-analysis by Gollwitzer & Sheeran (2006)
- **Peak–end rule** — 🟢 — Kahneman et al. (1993); Redelmeier & Kahneman (1996)
- **Autonomy (self-determination theory)** — 🟢 — Deci & Ryan (1985; 2000)
- **Jobs to be done** — ⚪ — Christensen et al., *Competing Against Luck* (2016)
- **Streaks & habit timing** — 🟡 — Silverman & Barasch (2023); Lally et al. (2010)
