_Example output of the **user-mind** skill reviewing a PRD (split-the-bill in a payments app). The product, people and numbers are fictional. Generated unedited from the prompt below._

_Evidence key: 🟢 strong · 🟡 mixed or conditional · 🔴 failed replication, hypothesis only · ⚪ framework or heuristic_

**Prompt**

> Can you review this PRD from the user's point of view before we hand it to design? I want the UX to be great.
>
> ---
> PRD: Split the Bill (v1)
>
> Goal: Increase P2P transactions by 15% in Q1 by letting users split group expenses.
>
> User story: As a user who paid for a group dinner, I want to split the bill with friends so that I get my money back.
>
> Flow:
> 1. On the payment success screen, show a "Split this bill" button.
> 2. User picks friends from their phone contacts (multi-select).
> 3. Amount is split equally among the user and selected friends. Shown as "₹X each".
> 4. User taps "Send requests". Each friend receives a push notification and an in-app request: "<Name> requested ₹X for <merchant>".
> 5. Friend taps "Pay" and completes payment with their UPI PIN.
> 6. Requester sees a list: Paid / Pending per friend.
> 7. Pending friends get an automatic reminder notification every day at 9 AM until they pay.
>
> Success metrics: Number of split requests created; % of requests paid within 7 days.
> Out of scope for v1: unequal splits, splitting with people not on the app, editing a split after sending.
> ---

---

# User Mind Review: Split the Bill (v1)

**In one line:** The payer feels relief, but the friend gets a money request with no context that looks like a scam, then a reminder every morning at 9 with no "I already paid" button. The requester ends up looking petty. Fix the request card, give friends honest ways out, and replace "daily until paid" with a few reminders the requester controls.

---

## Frame

- **Behaviour we want:** A user who has just paid a group bill in the app sends split requests before leaving the table. Each friend settles within a few days, in the app or by marking that they paid another way. The requester is willing to split again next time. That last part is what moves P2P volume by 15% in a quarter, because a split that costs a friendship never happens twice.
- **Primary user and arriving state of mind:** *The Payer.* They just covered ₹3,360 for five people at a restaurant. Everyone is standing up, and the phone is in one hand. They feel relieved and quietly uneasy: *"I want my money back without being the friend who asks for money."*
- **The second user the PRD barely describes:** *The Friend.* They get the request hours later, away from the table. They have heard "never enter your PIN to receive money" for years, so any request that ends in a PIN screen puts them on guard.
- **Stakes:** The requester risks money and face. The friend risks money (if it's a scam) and attention. The business risks its notification channel and the trust users place in requests, and both feed every other P2P flow.
- **Minds walked:** Rusher (the payer, at the table) + Sceptic (the friend receiving the request). Spot-check: Bharat Mind.
- **Assumptions:** (1) An Indian UPI payments app; split works only for merchant payments made in this app. (2) Contacts are matched against registered users, and being on the app doesn't mean a bank is linked. (3) The app sends reminders under the requester's name, and nobody tells the requester. (4) The PRD doesn't mention cancelling or declining, so I assume neither exists. (5) A typical group is 3–6 people and ₹500–₹5,000, and often one person isn't on the app or pays cash at the table. (6) There's no user research yet.

---

## Walkthrough

Running example: a ₹3,360 dinner at "The Hop House" on Sat 5 Dec. Rohan paid. Priya, Arjun and Ankit are on the app. Meera isn't.

### Step 1: Payment success screen → "Split this bill"
💭 *"₹3,360, done. Everyone's grabbing jackets. Oh, 'Split this bill', nice, let me do it now. …Actually, in the cab. Wait, if I tap Done, can I ever get back to this?"*

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Do I notice it? | ✅ | Right moment, right place. The bill is fresh, the friends are right there, and the job is top of mind. Protect this. | Cues and context 🟢 |
| Do I notice it? | ⚠️ | If the button shows after *every* payment (rent, electricity, a ₹20 chai), users learn to tap past it. Then they miss it on the night it matters. | Habituation 🟢 |
| Can I do it now? | ⚠️ | People dismiss success screens by reflex. The PRD gives no way back (for example, from transaction history), so "I'll do it in the cab" turns into never. | Error prevention & forgiveness ⚪ |

### Step 2: Pick friends from contacts
💭 *"Allow access to contacts? …Why? Fine. 'Ankit'. I have four Ankits. Which one was at dinner? And Meera's greyed out, she's not on the app. So… what about Meera?"*

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Can I do it now? | ❌ | Scrolling 800 contacts one-handed at a table. No "Recent" list, no "on the app" marker, and a dead end for friends who aren't on the app. | Recognition over recall 🟢 |
| Do I trust it? | ⚠️ | A contacts permission with no reason given, at a rushed moment, gets denied, and then the feature is dead. | Ask in context ⚪ |

### Step 3: "₹X each"
💭 *"₹840 each. Hang on, five of us ate. It divided by four because Meera isn't on here. So my friends pay more, or I do maths at the table?"*

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Do I get it? | ❌ | The app splits by people *on the app*. The user thinks in people *at the table*. With PRD maths, Priya, Arjun and Ankit each overpay ₹168 (₹840 instead of ₹672), and Meera's share falls through the cracks. | Mental models ⚪ |
| Do I want it? | ✅ | An equal split as the default matches what most groups do and keeps it to one tap. The right v1 call. | Defaults 🟢 |
| Can I do it now? | ⚠️ | No "Include me" toggle (say, you treated your parents and only want to split the cab), and no rounding rule (₹3,359 ÷ 4 = ₹839.75). | Error prevention ⚪ |

### Step 4: "Send requests"
💭 *"What will they actually see? I don't want it to look like an invoice. …Sent. Wait, was that Ankit from college or 'Ankit Plumber'? There's no undo."*

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| How did it feel? | ⚠️ | Asking friends for money has a social cost. The real job here is emotional: *get my money back without being that friend.* The PRD sends a bare demand with no note and no preview. | Jobs to be done ⚪ |
| Can I do it now? | ❌ | No preview, no undo, no cancel. Picking the wrong Ankit can't be fixed. | Error prevention & forgiveness ⚪ |

### Step 5: The friend gets the request (Sceptic)
💭 *(Priya, next morning) "'Rohan requested ₹840 for SVR HOSPITALITY PVT LTD.' What is that? Saturday? I thought it was around ₹650. And 'someone requests money, you enter your PIN', isn't that literally the scam everyone forwards on WhatsApp?"*

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Do I notice it? | ✅ | A friend's name plus an amount breaks through the noise. | Personal relevance 🟢 |
| Do I get it? | ❌ | Payment records often show the company's legal name, not the name on the restaurant sign. There's no date, total or headcount, so Priya can't recognise the bill or check the maths. | Plain language 🟢 |
| Do I trust it? | ❌ | Request + PIN is the shape of the most widely warned-about payment scam. Nothing on screen shows that the app can be relied on, is on her side, or is being straight with her. | Three parts of trust 🟢 |
| Do I want it? | ✅ | Most friends *want* to be square, because Rohan covered them. This isn't a motivation problem. It's a clarity and trust problem. | Reciprocity 🟡 |

### Step 6: The friend pays with UPI PIN
💭 *(Priya) "OK, it's really Rohan. Pay → PIN → 'Processing'… did it go? Should I pay again?"*
💭 *(Arjun) "I gave him ₹700 cash at the table. There's only a Pay button."*

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Can I do it now? | ⚠️ | One tap + PIN is great for the happy path. But there's no "Paid another way", no "Not mine", no "Decline". And a friend who installed the app but never linked a bank has to go through full setup just to repay ₹840. | Fogg: Ability before Motivation ⚪ |
| Do I trust it? | ⚠️ | The PIN screen must make clear that money is *leaving* her account, and to whom. | Deliberate friction ⚪ |
| How did it feel? | ⚠️ | There's no ending. Priya never sees "You're square with Rohan." | Peak–end rule 🟢 |

### Step 7: Requester checks Paid / Pending
💭 *"Priya ✓. Arjun 'Pending', but he says he paid?" …three days later… "Where was that list again?"*

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Do I get it? | ⚠️ | There are only two states. A payment stuck at a bank shows as "Pending", so Rohan chases someone who has already paid. | Uncertainty is worse than waiting ⚪ |
| Will I come back? | ⚠️ | The PRD doesn't say where this list lives after the session ends. | Recognition over recall 🟢 |
| How did it feel? | ✅ | Watching the money come back is the payoff. Protect it and make the ending land (Fix 8). | Goal-gradient 🟢 |

### Step 8: Daily 9 AM reminders "until they pay"
💭 *(Arjun, day 4, 9:00 AM, walking into standup) "AGAIN? I paid cash on Saturday. Is Rohan seriously pinging me every morning for ₹840? …Settings → Notifications → Off."*
💭 *(Rohan, after Arjun's "bro chill" on WhatsApp) "I didn't send anything! The app did. Great, now I look stingy."*

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Do I notice it? | ❌ | By the third identical reminder it's noise. Worse, muting turns off *every* notification from the app, including the payment alerts that drive the P2P target. | Habituation 🟢 |
| How did it feel? | ❌ | A daily order with no way to answer makes people push back. They delay or resent paying. This is the worst moment of the whole flow, and it lands on both people. | Reactance 🟢 · Peak–end 🟢 |
| Do I trust it? | ❌ | The app speaks in Rohan's name without Rohan choosing it. He has lost control of how he comes across to his friends. | Autonomy (self-determination) 🟢 |
| Will I come back? | ❌ | Rohan's lesson: "this feature makes me look petty." He won't split next time, and the 15% target depends on him splitting again. | |

**A note on evidence:** The PRD bets that more reminders bring more payments. But once publication bias is corrected, nudges as a class have weaker evidence than people assume (Maier et al., 2022), and nothing suggests "daily until paid" beats one or two well-timed reminders. The costs (muted notifications, uninstalls, an embarrassed requester) won't show up in "% paid within 7 days". And most friends already want to pay (Step 5), so the reminders target a motivation problem that mostly isn't there. Treat reminder frequency as a hypothesis (Experiment 1).

### Step 9: Moments the PRD didn't write

| Moment | What the user thinks | The spec needs |
|---|---|---|
| Same bill split twice | *"Did it send? Let me tap again."* | Once a bill is split, show "Split with 3 · 1 paid" in place of the button |
| Friend is on the app but has no bank linked | *"Why is it asking for my debit card to pay ₹672?"* | Tell the requester up front; give the friend "Pay another way" |
| Payment processing or failed | *"Money's gone from my account but Rohan says pending."* | A "Processing" status; no reminders while a payment is in flight |
| A stranger sends a "split" | *"Who is 'Rahul S' and why does he want ₹1,999?"* | An unknown-sender warning, block & report, rate limits |
| Request never paid or cancelled | *"Is this still open from October? Did he cancel or did I pay?"* | Auto-expire after 30 days; a quiet in-app "Rohan cancelled this request", no push |
| Everyone has paid | *"…is that it?"* | An "All settled" moment (Fix 8) |

---

## Other minds

**Bharat Mind** (the friend is in a Tier-2 town, on a shared family phone, with the app set to Hindi):
- An English legal name inside an English sentence is doubly opaque. Send request and reminder copy in the *recipient's* language, with a category icon (🍽️) and the date, which carry meaning in any language.
- "On the app" often means *installed once*. Linking a bank to repay ₹672 can be a 10-minute detour on a patchy network, so "Paid another way" is the honest exit.
- On a shared phone, the lock screen shows the amount and a daily reminder tells the whole family someone owes money. Offer a setting that hides the amount ("Rohan sent you a split request"). It's one more reason to cap reminders.

---

## What's already good (protect it)

- **The entry point.** Offering the split at the moment of payment, with friends present, is the strongest idea in the PRD.
- **Equal split by default.** A sensible default; unequal splits are rightly out of scope for v1.
- **One-tap pay with PIN** for the friend: short and familiar.
- **The Paid / Pending tracker.** It removes "who still owes me?" from the requester's head.

---

## Fixes (ranked)

| # | Fix (specific) | Why it works — the science | Make it click — the art | Impact | Effort |
|---|---|---|---|---|---|
| 1 | **Cap reminders and hand control to the requester.** Replace "daily 9 AM until paid" with one automatic reminder at 48 h, labelled as from the app. After that, a **Remind** button for the requester (once per 48 h). Max 3 reminders, then silence; the request expires at 30 days. Every reminder offers **Snooze 3 days · Paid another way · Not mine**. No reminder while a payment is processing. At send time: "We'll send 1 friendly reminder after 2 days. *Change*". *Small version:* cap at 3 (days 2, 5, 9) and add "Paid another way". | Reactance 🟢: pushing harder makes people push back. Habituation 🟢: each extra ping weakens the next. Autonomy 🟢: the requester decides how they come across. | Mirror test: would Rohan text Arjun "pay me" every morning at 9? If not, the app shouldn't do it in his name. | High | Low–Med |
| 2 | **Give friends honest exits.** Request card: **[Pay ₹672]** (primary), **Paid another way**, **Not mine**. "Paid another way" sends Rohan: "Arjun says he paid you another way. [Yes, settled] [Not yet]". Rohan gets **Mark as settled** and **Cancel request** for each friend. | Error forgiveness ⚪. Negativity bias 🟢: one wrong "you owe" outweighs many smooth payments. | Epictetus, *Enchiridion* ch. 1: some things are within our power, some aren't. Arjun paid cash; give him the button that puts the record within his power. | High | Med |
| 3 | **Split by people at the table, not people on the app.** "₹3,360 ÷ 5 people = ₹672 each" above a people row: [You ✓] [Priya] [Arjun] [Ankit S.] [**+ Someone not on the app**]. People not on the app count in the split and show in the tracker as "Settle outside app". "Include me" is on by default. Round friends' shares *down*; the requester absorbs the paise. | Mental models ⚪: match the user's picture ("five of us ate"). | Don Norman: when people make errors, the design is usually at fault. The table counted five; the app counted four. | High | Low–Med |
| 4 | **Make the request a receipt, not a demand.** Show Rohan's photo, verified name and "In your contacts"; the restaurant's brand name (fall back to legal name + category icon + city); date and time; "₹3,360 ÷ 5 people"; others in the split under *their own* profile names (never Rohan's labels like "Ankit Plumber"); Rohan's note. Don't show who else has paid. *Small version:* date, time, total, headcount. | Personal relevance & plain language 🟢. Uncertainty ⚪: answer "is this real, is it right?" before she asks. | A ride-hailing map doesn't make the car come sooner. It removes the question. | High | Med (brand names need data work) |
| 5 | **Make paying feel safe, and fake splits hard.** PIN screen: "You're paying ₹672 to Rohan Kumar. This money leaves your account." Requests from someone not in your contacts *and* never paid before get a label ("Not in your contacts: only pay if you know this person"), a separate list, and **Block & report**. Limit requests to people the sender has never paid. | Three parts of trust 🟢. Credibility signals at the moment of doubt 🟡. Deliberate friction ⚪ on a money-out screen. | Aristotle's *Rhetoric*: character (ethos) persuades first. A split feature is a request-money feature; scammers will find it in week one. | High | Med |
| 6 | **Preview, undo, cancel.** Before sending: "Priya, Arjun and Ankit S. (…4321) will each get a request for ₹672" (last 4 digits when two contacts share a name). Then a 5-second "Sending… **Undo**", then a per-friend **Cancel request**. | Error prevention & forgiveness ⚪: undo beats "Are you sure?" | Toyota's poka-yoke: build the jig so the wrong part can't fit. | Med–High | Low |
| 7 | **A contact picker built for a dinner table.** Ask for permission in context: "Pick friends from your contacts. We only check who's on the app and never message anyone unless you tap Send." **Recent** first (people you've paid or split with), then search, with an "on the app" badge. People not on the app can be picked as "outside the app" (counted, not requested). If permission is denied: search by number or UPI ID. | Recognition over recall 🟢. Ask in context ⚪. | You're not hunting for a name among 800. You're looking for the four faces across the table. | Med | Med |
| 8 | **Design the endings and the waiting.** Statuses: Paid · Processing · Pending · Settled outside app · Declined · Expired. "Priya paid you ₹672 · 2 of 4 settled." Then "All settled" for Rohan and "You're square" for the friend (see copy below). | Peak–end 🟢. Goal-gradient 🟢: "2 of 4" pulls toward done. Uncertainty ⚪. | In the colonoscopy studies, patients whose procedure ended more gently remembered it as less unpleasant, even though it lasted longer. | Med | Low |
| 9 | **Entry points beyond one screen.** Prominent "Split this bill" only for shareable categories (restaurants, cabs, travel, movies, groceries) above about ₹300. A quiet link on other merchant payments, nothing on rent, bills or P2P. **Split** on merchant transactions in history for 7 days. Once split, show "Split with 3 · 2 paid" in place of the button. | Cues and context 🟢. Habituation 🟢: don't wear the button out on chai. | Kabir: *"Kaal kare so aaj kar, aaj kare so ab."* The table is the best moment; history catches the "I'll do it in the cab" people. | Med–High | Low |
| 10 | **Let the requester sound like themselves.** Optional note, prefilled by category ("Thanks for coming tonight!") and editable, with **Preview what Priya sees**. Reminders say they come from the app. | Jobs to be done ⚪: the social job is asking without being *that* friend. | Christensen's milkshake: the real competitor isn't another split app. It's *"chhod na yaar"*, people quietly eating the cost rather than asking. | Med | Low |
| 11 | **Measure what users would want measured.** Headline: "% of split amount recovered in 7 days (incl. settled outside the app)" and "requesters who split again within 30 days". Guardrails: recipients turning off notifications, "Not mine" and report rate, uninstalls within 7 days of a request, cancels within 1 hour. | ⚪ heuristic: a metric that nagging can push up will be pushed up. | Goodhart's law, paraphrased: once a number becomes the target, it stops telling you what you wanted to know. | High | Low |

### Copy: before → after

| Where | Before (PRD) | After |
|---|---|---|
| Amount screen | ₹840 each | **₹3,360 ÷ 5 people = ₹672 each.** You'll get back ₹2,688 (₹2,016 in the app, ₹672 from Meera directly) |
| Send button | Send requests | **Send 3 requests · ₹672 each** |
| Push to friend | Rohan requested ₹840 for SVR HOSPITALITY PVT LTD | **Rohan · your share for The Hop House**: ₹672 · Sat 5 Dec dinner, split 5 ways. Tap to see the bill. |
| Reminder | *(daily, 9 AM)* Rohan requested ₹840 for SVR HOSPITALITY PVT LTD | **Friendly reminder from the app:** your ₹672 share for The Hop House (Sat 5 Dec) is still open. *Pay · Paid another way · Snooze* |
| PIN screen | *(PIN pad only)* | **Paying ₹672 to Rohan Kumar.** This money leaves your account. |
| Friend, after paying | *(nothing specified)* | **You're square with Rohan** for Saturday's dinner ✓ |
| Requester, all paid | *(nothing specified)* | **All settled.** ₹2,688 back with you for The Hop House. |

"Your share" is a *framing* choice (framing 🟢 as a general effect). It sounds fair and mutual where "requested" sounds like a bill. But nobody has tested this exact wording, so A/B test it (Experiment 5).

---

## Ethics check

- **Dark patterns already in the PRD:**
  - **Nagging (daily, no end, no opt-out).** The 9 AM reminder fails four of the five tests. *Exit:* the friend can't decline, snooze or say they paid. *Sunlight:* would we put "we remind your friends every morning, in your name, until they pay" in the release notes? *Goal:* it serves the 7-day metric more than either user. *Mirror:* would we want our parents getting this every morning about ₹150 they already paid in cash? Fixes 1 and 2 address it.
  - **Speaking for the requester without consent.** Rohan never chose the reminders but pays their social cost. Fix 1 shows the schedule at send time and lets him change it. Fix 10 labels reminders as coming from the app.
  - **Contacts use.** Matching the address book is fine if it's explained. Reusing it for invites or marketing without asking moves toward "privacy zuckering". Say exactly what's done (Fix 7). Worth a check with your legal team on how contacts are stored.
- **Checking my own recommendations:**
  - *One auto reminder on by default (Fix 1):* passes. It's visible, changeable, capped and honestly labelled.
  - *Showing the pending friend who else has paid:* **rejected.** It's true, but it shames in public and fails the mirror test. "2 of 4 settled" is shown **only to the requester**.
  - *"Paid another way" could be misused* by someone who hasn't paid, so the requester confirms it rather than it closing on its own (Fix 2).
  - *Unknown-sender warning (Fix 5):* passes. It protects users, is honest, and doesn't block real payments.

---

## 7-Question Scorecard

| Question | Now (0–5) | After fixes (0–5) | Why |
|---|---|---|---|
| Do I notice it? | 3 | 4 | Great moment, but only one screen, and it can wear out. Fixed by the history entry + category targeting. |
| Do I get it? | 2 | 4 | Cryptic merchant name; wrong maths when someone's off the app. Fixed by headcount-first + receipt card. |
| Do I want it? | 3 | 4 | Both sides want to settle; the social cost of asking holds them back. A note + app-labelled reminders lower it. |
| Can I do it now? | 2 | 4 | Contact hunting, off-app dead end, no undo or cancel, no "paid another way", a bank-setup detour. |
| Do I trust it? | 2 | 4 | Request + PIN looks like a scam, and nothing stops fake splits. Receipt card, clear PIN copy, unknown-sender handling. |
| How did it feel? | 2 | 4 | The worst moment is a daily nag that embarrasses both people, and there's no ending. |
| Will I come back? | 2 | 3–4 | Today the lesson is "this makes me look stingy". After: "got my money back, nobody got annoyed". Saved groups (v1.1) would add more. |

_Structured judgment, not measurement. The experiments below are how you find out._

---

## Experiments

| # | Hypothesis | Metric | Expected direction | How to run |
|---|---|---|---|---|
| 1 | Because of **reactance** and **habituation**, we believe "1 auto reminder at 48 h + requester-triggered reminders, max 3, with Snooze / Paid another way / Not mine" will protect notification opt-in and repeat use without hurting recovery, for Sceptic recipients and Rusher requesters. | Primary: % of amount recovered in 7 days (incl. settled outside app). Guardrails: recipient notification opt-out, 7-day uninstall, requester repeat split in 30 days | Recovery ≈ flat (non-inferiority; set the margin in advance); opt-out ↓; repeat ↑ | A/B randomised by split, ≥ 4 weeks (the harm shows up late) |
| 2 | Because **uncertainty** and an unrecognised name trigger scam caution (**three parts of trust**), we believe a receipt-style card will make the request feel legitimate to the Sceptic recipient. | Pay rate within 48 h; "Not mine" / report rate | Pay ↑; Not mine ↓ | 5-second test with 8–10 people (include Tier-2 users): old vs new, "what would you do?" Then A/B. |
| 3 | Because of **mental models**, we believe a headcount-first split with "+ Someone not on the app" will cut wrong-amount splits for the requester. | Cancels within 1 h; support tickets about wrong amounts | Both ↓ | Usability test (6–8 people, scripted 5-person dinner, one off-app), then A/B |
| 4 | Because of **cues and context** and **habituation**, we believe category-targeted prominence + Split in history will increase splits for Rusher requesters. | Splits per 100 eligible payments; share of splits created >10 min after payment | Both ↑ | A/B on entry point |
| 5 | Because of **framing**, we believe "Your share for The Hop House: ₹672" + app-labelled reminders will raise pay rate and lower requester embarrassment vs "Rohan requested ₹840". | 24 h pay rate; one-question survey after the split closes: "How did splitting feel?" | Both ↑ | A/B copy test |

---

## Principles used

- **Reactance** — 🟢 — Brehm (1966); pushiness causes pushback.
- **Habituation** — 🟢 — Thompson & Spencer (1966); Anderson et al. (2015) on warning fatigue.
- **Self-determination: autonomy** — 🟢 — Deci & Ryan (1985, 2000).
- **Jobs to be done** — ⚪ — Christensen et al., *Competing Against Luck* (2016).
- **Mental models** — ⚪ — Norman, *The Design of Everyday Things* (2013).
- **Error prevention & forgiveness** — ⚪ — Norman (2013); Reason, *Human Error* (1990).
- **Uncertainty is worse than waiting** — ⚪ — Maister, "The Psychology of Waiting Lines" (1985).
- **Three parts of trust** (+ credibility signals 🟡, deliberate friction ⚪) — 🟢 — Mayer, Davis & Schoorman (1995); Fogg et al. (2001, 2003).
- **Personal relevance & plain language** — 🟢 — Moray (1959); plain-language comprehension research.
- **Recognition over recall** (+ ask in context ⚪, Nissenbaum 2004) — 🟢 — memory research; Nielsen's heuristics (1994).
- **Peak–end rule & goal-gradient** — 🟢 — Kahneman et al. (1993); Redelmeier & Kahneman (1996); Kivetz, Urminsky & Zheng (2006).
- **Cues and context** — 🟢 — Wood & Neal (2007).
- *Evidence caveat used:* nudges in general show little effect once publication bias is corrected (Maier et al., PNAS, 2022). The daily-reminder cadence is a hypothesis, not a known win.
