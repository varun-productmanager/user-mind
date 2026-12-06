_Example output of the **user-mind** skill reviewing a rough idea (an app to stop late-night doomscrolling). The product, people and numbers are fictional. Generated unedited from the prompt below._

_Evidence key: 🟢 strong · 🟡 mixed or conditional · 🔴 failed replication, hypothesis only · ⚪ framework or heuristic_

**Prompt**

> Rough idea I'm toying with: an app that helps people stop doomscrolling at night. After 11 PM it locks Instagram, YouTube and X, and to unlock them you have to write a 2-minute journal entry first. The idea is that by 11 PM your willpower is used up, so the app does the work for you. Before I build anything — how will users actually feel about this, and what could make or break it?

---

# User Mind Review: Night Scroll Lock (idea stage)

**In one line:** At 11 PM your user isn't out of willpower. They're tired, the feed never ends, and a 2-minute writing toll will feel like a punishment they escape by switching the app off. Keep the lock, but let daytime-them set the rules in their own words, shrink the gate to one honest sentence plus a timed unlock, and show them the win the next morning.

## Frame
- **Behaviour we want:** On lock nights, the user stops using Instagram, YouTube and X by about 11:30 PM, and still has the lock switched on in week 4. The second half matters more than it looks: a lock that's been switched off protects nobody.
- **Primary user & arriving state of mind:** "The Tired Scroller", 20–35, phone in bed, has tried Screen Time and tapped "Ignore Limit" more often than they'd admit. They arrive in **two different states**, and the product has to serve both:
  - *At install (daytime, or the morning after a bad night):* motivated, a bit ashamed, hopeful. A First-Timer to this kind of app.
  - *At 11:40 PM:* lying down, one thumb, ten seconds of patience, often wanting company or a reward after a day with little control. Effectively the Rusher.
- **Stakes:** For the user: sleep, mood, tomorrow, and privacy (the app sees app usage and holds late-night writing). For the business: retention, but here retention means *the lock stays on*, not *people open our app a lot*.
- **Minds walked:** The Tired Scroller (primary) + The Anxious + The Sceptic.
- **Assumptions** (the idea doesn't specify these):
  - Mobile app, iOS and Android, installed by an adult for themselves (not parental control).
  - Lock runs 11 PM–6 AM every night by default. Once the journal is written, the three apps stay open for the rest of the night.
  - The journal is free text with a 2-minute timer; entries are stored by the app. Paid subscription later, no ads.
  - **Platform reality (verify against the current SDK):** on iOS, the system "shield" over a blocked app is, as far as I know, a template (text and two buttons) that can't hold a text box or reliably open your app. So "write to unlock" really means: leave Instagram, open your app, write, go back. Android allows your own full-screen gate, but needs permissions with alarming system warnings.

## The make-or-break moments
1. **The gate on an ordinary tired night (night 3–5):** the first time they want "just one thing" and are asked for two minutes of writing.
2. **The 90 minutes after the unlock:** whether one toll buys the whole night.
3. **The first time it feels unfair (week 2–3):** a Saturday out, a friend's DM, a night they can't sleep. This is where either the off switch wins or the app does.

And one moment the idea is missing entirely: **the morning after**, which is when the benefit is actually felt.

## Walkthrough

### Step 1: The promise (store page / first screen)
💭 "2:10 AM again last night. 'By 11 PM your willpower is used up.' That is literally me. Downloading."

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Do I want it? | ✅ | The pain is real and recent; people often install right after a bad night or on a Sunday | Present bias 🟢; fresh starts 🟡 |
| Do I get it? | ✅ | One sentence, easy to picture | — |
| Do I trust it? | ⚠️ | The willpower line resonates, but rests on a finding that didn't replicate, and quietly tells users they're broken | Ego depletion 🔴 |

**The premise needs replacing, not polishing.** "Willpower runs out like fuel" is ego depletion, and a large multi-lab replication found almost no effect (Hagger et al., 2016). Don't build the pitch on it; informed users and reviewers will poke it. The truer story is a *better* pitch:
- **Present bias** 🟢 (Laibson, 1997; O'Donoghue & Rabin, 1999): at 11 PM the feed is *now* and the tiredness is *tomorrow*. Nothing has run out; that's how everyone weighs time.
- **Bedtime procrastination** 🟡 (Kroese et al., 2014; correlational): people go to bed later than intended for no external reason. The popular "revenge bedtime procrastination" idea adds that late night is often the only time that feels like *theirs*. This drives Step 7.
- **Commitment devices** 🟢/🟡: decide in advance, while calm, and bind your later self. A field experiment titled "Tying Odysseus to the Mast" (Ashraf, Karlan & Yin, 2006) found a self-chosen savings lock raised savings. The catch: people often pick commitments stricter than they can keep, fail, and end up worse off (John, 2020).
- **Demand is real:** a large field experiment estimated self-control problems drive roughly a third of social media use, and people valued a limit tool when offered one (Allcott, Gentzkow & Song, 2022) 🟡.

So the honest pitch is **"decide once, in daylight; we'll hold you to it at night."** It keeps the user as the author of the rule, which is what saves you at Step 7.

### Step 2: Setup (apps, permission, time)
💭 "Instagram, YouTube, X… what about TikTok? Reddit? Whatever. 'Allow access to Screen Time… may see your activity data'?? It's a sleep app. …Fine. 11 PM. Wait, I'm out on Saturday."

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Can I do it? | ✅ | Picking a time is a classic "when X, then Y" plan, one of the best-supported tools in behaviour change | Implementation intentions 🟢 (Gollwitzer & Sheeran, 2006) |
| Do I want it? | ⚠️ | Three fixed apps; the user's real leak (TikTok, Reddit, Safari) is exactly where they'll go next | Plain observation |
| Do I trust it? | ⚠️ | Shown cold, the system permission text reads like surveillance; Android's accessibility warning is worse | Ask in context ⚪ (Nissenbaum, 2004) |
| Will I come back? | ⚠️ | One time for every night ignores weekends, travel, night shifts | Plain observation |

This is the moment to capture the most valuable thing the product will ever hold: **the user's own reason, in their own words, while they're clear-headed.** The idea currently asks for none.

### Step 3: Night 1, 11:00 PM (the first lock)
💭 "Oh! It actually locked. Ha, okay, respect. …I was halfway through a video though. And now I go to another app and write? Fine. Day one, I'll do it properly."

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Do I notice it? | ✅ | Impossible to miss | — |
| How did that feel? | ⚠️ | Cut off mid-video or mid-chat with no warning feels like something taken, not something kept | Loss aversion 🟢/🟡 |
| Do I get it? | ⚠️ | On iOS, "write to unlock" is an app-switching puzzle at bedtime | Plain observation |

Night 1 will look great in your data: novelty and motivation are at their peak. Don't judge the idea on week 1.

### Step 4: Night 4, 11:47 PM (the gate when tired) — make-or-break #1
💭 "Riya replied to my story. I just want to read ONE message. Two minutes of writing for a DM?? …'i want to read my dm i want to read my dm i want to'… is it two minutes yet?"

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Can I do it? | ❌ | Two minutes of composing on a phone, lying down, in the dark, is a big task. And it's the same size whether they want a 30-second DM or a two-hour binge | Motivation × Ability × Prompt ⚪ (Fogg) |
| Do I want it? | ❌ | The journal has become the *price* of Instagram, so it fills with junk, and journaling itself starts to feel like punishment | Crowding out 🟡 (Deci, Koestner & Ryan, 1999) |
| Do I trust it? | ⚠️ | You can't tell a real entry from "asdf" without policing it (word counts, AI checks), and policing turns the app into a hall monitor | Trust: benevolence 🟢 (Mayer, Davis & Schoorman, 1995) |

Two insights:
- **You need far less friction than two minutes.** A field study of "one sec", which adds a few seconds' breathing pause before social apps open, found people abandoned a meaningful share of opens and attempted fewer over the following weeks (Grüning et al., 2023, PNAS) 🟡. One study, and one author built the app: promising, not settled. The active ingredient looks like *the pause and the question*, not the length.
- **The gate is the product.** Scheduled blocking is a commodity; phones and several apps already do it. What's new here is the 20 seconds at the gate. Design that moment as if it were the whole app.

### Step 5: 11:52 PM → 1:40 AM (after the unlock) — make-or-break #2
💭 "Okay. Paid my toll." … "How is it 1:40."

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Can I do it? (stop) | ❌ | One unlock opens the whole night, and an endless feed has no natural place to stop. There's a "when" but no "until when" | Implementation intentions 🟢 |
| How did that feel? | ❌ | The night ends in the same shame as before, now with a receipt | Peak–end rule 🟢 (Kahneman et al., 1993) |

The 2-minute toll is the worst of both worlds: too much for someone who wants one DM, and nothing at all for someone who's already decided to binge.

### Step 6: 7:30 AM (the morning after — the forgotten moment)
💭 "Did that app do anything last night? …No idea. Still feel wrecked."

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Do I notice it? | ❌ | The benefit is silent; only the cost was loud | Present bias 🟢 |
| How did that feel? | ❌ | The story has no ending, so memory files the app under "annoying lock" | Peak–end rule 🟢 |
| Will I come back? | ⚠️ | No evidence of progress to hold onto | — |

Right now the product only exists when it's taking something away. The morning is when it can give something back.

### Step 7: Week 2–3, Saturday 11:15 PM (the off switch) — make-or-break #3
💭 "I'm at Dev's, we're sending each other reels, and my phone wants me to *journal*. No. Settings → off. I'll turn it back on Monday." (Monday comes. They don't.)

| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
| Do I want it? | ❌ | When a rule feels imposed rather than chosen, people push back, often by doing the opposite | Reactance 🟢 (Brehm, 1966) |
| Will I come back? | ❌ | No graceful pause, no path back after a lapse. Habits take weeks to months and survive a missed day, but only if the product lets them | Habits 🟡 (Lally et al., 2010); fresh starts 🟡 (Dai, Milkman & Riis, 2014) |

**The real competitor to your journal is the off switch:** three taps in Settings, no writing. Whenever the gate costs more than turning the app off, the gate loses. You can't stop them (and shouldn't try); you can make staying cheaper than leaving.

## Other minds
**The Anxious** (scrolls because they can't sleep, or to avoid being alone with their thoughts):
- For them the feed is a sedative. A wall with nothing behind it leaves them lying awake, and an open-ended "write about your day" at 1 AM may feed rumination (plausible, untested ⚪).
- What helps is offloading, not reflecting: in a small sleep-lab study, writing a specific to-do list for the coming days before bed helped people fall asleep faster than writing about what they'd already done (Scullin et al., 2018) 🟡.
- YouTube is often their sleep aid (rain sounds, podcasts, ASMR). Locking it can break the very routine that gets them to sleep.
- A night-time journal *will* receive distressing entries. It needs a quiet, always-present "If tonight is hard" link to real help, and no analysis of what they write.

**The Sceptic** ("what's the catch?"):
- "This app sees every app I use *and* keeps my 1 AM diary. Who reads that? What are they selling?" The journal is the most intimate text they'll ever type into a phone.
- The permission prompt, shown without context, confirms the fear.
- Checks how hard it is to turn off before trusting it. An app that's easy to leave is easier to keep.

## What to protect
- **The core bet is sound.** Precommitment plus a small pause has real evidence behind it, and the user opts in. This isn't a nag app.
- **A concrete time.** "11 PM" is a when-then plan, not a vague "use your phone less".
- **Pairing the lock with writing.** Writing before bed can genuinely help, if it's the right kind and isn't the price of a DM.
- **The simplicity.** One sentence to explain, nothing to learn. Keep it that way while fixing the rest.

## Fixes (ranked)
| # | Fix (specific) | Why it works — the science | Make it click — the art | Impact | Effort |
|---|---|---|---|---|---|
| 1 | **Shrink the gate; time-box the unlock.** Replace "2-minute journal unlocks the night" with one line: "What are you opening it for?" (chips: *Reply to someone* · *Something to fall asleep to* · *Just want to scroll* · or type), then "For how long? 5 · 10 · 20 min". When time's up: **Done, goodnight** (primary) / **5 more** (one more line). Keep your 2-minute journal, but as the *third* unlock of the night, not the first. | A short pause plus a stated purpose does most of the work (one sec study 🟡). "For how long" adds the missing *until when* (implementation intentions 🟢). Friction grows with the night, not with guilt. The honest "Just want to scroll" chip removes shame and gives you real data. | Aristotle's golden mean: not zero friction, not maximum friction, but the right amount at the right moment. | High | Med |
| 2 | **Replace the willpower pitch with "daytime you decides", in the user's own words.** At setup ask: "Why do you want your nights back?" Show the answer on the lock: *"You asked me to hold this after 11. 'I want to wake up not wrecked.' (you, Sunday)"*. Remove every "your willpower is used up" line. | Ego depletion is 🔴, so don't rely on it. Commitment devices 🟢/🟡 and autonomy (self-determination theory 🟢, Deci & Ryan, 2000) work because the user authored the rule. | In the *Odyssey*, Odysseus asks to be tied to the mast himself, in daylight. The crew didn't decide he was weak; they kept *his* promise for him. | High | Low |
| 3 | **Make the journal the off-ramp, not the toll.** When they tap "Done, goodnight": an optional 60-second prompt, "Park it for tomorrow: what's on your mind?", then a dimmed screen: "It'll be here at 7. Goodnight." No timer, no minimum length. | Offloading tomorrow's to-dos helped sleep onset in a small study 🟡 (Scullin et al., 2018). Designing the ending changes how the night is remembered (peak–end 🟢). Writing that's chosen isn't crowded out 🟡. | A good host walks the guest to the door; the last minute is what they'll remember. | High | Med |
| 4 | **Add the morning after.** One quiet card at wake-up: "Phone down at 11:24, 41 min earlier than your usual. Last night you parked: 'call Mum about Sunday.'" Show running totals ("12 good nights this month"), not a fragile streak. | Present bias 🟢: make the future benefit visible *now*. Broken streaks reduce later engagement (Silverman & Barasch, 2023 🟡); totals survive a bad night. | Rory Sutherland (@rorysutherland) argues psychological fixes are often far cheaper than engineering ones ([TED](https://www.ted.com/talks/rory_sutherland_perspective_is_everything)). A morning card costs a fraction of tougher blocking and may do more for retention. | High | Low–Med |
| 5 | **Design for real life.** (a) "Messages pass": 2 minutes, no writing, 3 per week. (b) Setup question: "Do you fall asleep to anything on YouTube?"; if yes, offer to keep it open or provide built-in sleep audio. (c) Weekday/weekend schedules and a "Going out tonight" pause, set *before* 11. (d) Let users add TikTok, Reddit and browser sites. | Unfair moments are what trigger reactance 🟢. The night scroll does a job (wind-down, company, falling asleep); remove the feed without doing the job and they'll find another feed. | Odysseus's crew didn't use ropes; they put wax in their ears so there was nothing to resist. Give people something better to listen to. | High | Med |
| 6 | **A soft landing at 11.** At 10:50: "Lock at 11. Ten minutes to wrap up." | Being cut off mid-video feels like a loss 🟢/🟡; a warning turns a snatch into a handover. | A good bartender calls last orders; nobody likes the lights snapping on. | Med | Low |
| 7 | **Make leaving honest and easy, inside your app.** "Pause tonight": one tap, optional one-line reason, no guilt copy. Offer opt-in "Strict mode", chosen in daylight and described plainly ("changes to tonight's lock take effect tomorrow"). After a lapse, re-invite at a fresh start: "New week. Want the lock back on tonight?" | Reactance 🟢: felt freedom keeps people in. An easy pause catches people who would otherwise uninstall. Fresh starts 🟡. | A promise only binds if it was freely made and honestly described. | Med–High | Low |
| 8 | **Earn trust before the permission prompt and on the journal.** A priming screen before the system prompt: "Your phone will ask to let us manage these apps. We use it only to lock what you picked, at the times you picked." On the journal: "Stays on this phone. Not read by us or by any AI." Start without an account. | Trust rests on ability, benevolence and integrity 🟢; ask with a reason, at the moment of need ⚪. | Write the plain-language version of the permission before the operating system writes the scary one. | Med–High | Med |
| 9 | **Let them graduate.** After 3–4 weeks of mostly on-time nights: "You've been putting it down on your own. Want a lighter lock, a pause instead of a question?" | Competence and autonomy (self-determination theory 🟢); habits take weeks to months 🟡 (Lally et al., 2010). | Calm technology (Weiser & Brown, 1996): the best version of this app is one the user barely notices. | Med | Low |

**If the team can only do a little:** fixes 2, 4 and 6 are copy and a notification, and change how the whole product feels. Fix 1 is the one that decides whether it survives.

### Copy, before → after
| Moment | Before (as the idea implies) | After |
|---|---|---|
| Store headline | "By 11 PM your willpower is used up. We do the work for you." | "Decide your nights in daylight. We'll hold you to it, gently." |
| Lock screen | "Instagram is locked. Write a 2-minute journal entry to unlock." | "You asked me to hold this after 11. 'I want to wake up not wrecked.' (you, Sunday)" · **Done for tonight** · I need it for something |
| The gate | 2:00 timer + empty text box | "What are you opening it for?" → "For how long? 5 · 10 · 20 min" |
| Time's up | (nothing; open all night) | "That's your 10 minutes." · **Done, goodnight** · 5 more |
| Goodnight | — | "Park it for tomorrow: what's on your mind?" → "It'll be here at 7. Goodnight." |
| Morning | — | "Phone down at 11:24, 41 min earlier than your usual." |
| Pausing | Settings → Screen Time → off | "Pause tonight?" · **Pause tonight** · Keep it on |

## Ethics check
- **Existing patterns found in the idea:**
  - **Truth test fails on the pitch.** "Your willpower is used up by 11" presents a 🔴 finding as fact (Fix 2).
  - **The 2-minute toll** isn't deceptive and the user chose it, but its likely outcome (junk entries, then an all-night unlock) doesn't serve the user's goal (Fixes 1, 3).
  - **Policing entries** (word counts, AI checking the writing is "real") would fail the sunlight and mirror tests. Don't build it.
  - **Night-time journal data** is as sensitive as personal data gets; only private, on-device-by-default storage passes the sunlight test. Worth a check with your legal team on how entries are stored.
  - **Distress at night** is foreseeable. Plan the "If tonight is hard" link from day one.
- **Temptations to refuse as the business grows:**
  - **Selling skips** ("Unlock now for $0.99"). It profits from the exact moment the user is weakest and against the goal they hired you for. In Kant's terms (*Groundwork*, 1785, paraphrased), it treats the user's 11 PM self merely as a means. Fails the goal and mirror tests.
  - **Shame copy** ("Again? That's your 3rd unlock tonight") is confirmshaming.
  - **A hard-to-find off switch by default** is a roach motel. Strict mode passes only because it's opted into in daylight, disclosed in plain words, and loosens the next day.
  - **Streak anxiety** and nagging re-engagement after someone pauses.
  - **Measuring success by opens of your app.** Your best users will open it least.
- **Recommendations:** all nine pass the five tests. Watch two: Strict mode (passes only while it stays opt-in and honestly described) and the morning card (must show true numbers against an honest baseline; never inflate "minutes saved").

## 7-Question Scorecard
| Question | Now (0–5) | After fixes (0–5) | Why |
|---|---|---|---|
| Do I notice it? | 3 | 4 | The lock is unmissable; the benefit is invisible until a morning card exists |
| Do I get it? | 4 | 4 | Simple idea; the iOS app-switch at the gate stays a little clumsy even when shortened |
| Do I want it? | 3 | 4 | Strong at install, weak at 11 PM; the user's own reason and doing the night's "job" close the gap |
| Can I do it now? | 2 | 4 | Two minutes of writing in bed → one line and a time box |
| Do I trust it? | 2 | 4 | Surveillance-sounding permission + intimate diary + shaky claim → primed, private, honest |
| How did it feel? | 2 | 4 | Punishment with no ending → a warning, a handover, a goodnight, a morning win |
| Will I come back? | 1 | 3 | Today the off switch likely wins by week 2–3; pause, fresh starts, totals and graduation help, but only weeks of real use will prove it |

_Structured judgment, not measurement — the experiments below are how you find out._

## Experiments
| # | Hypothesis | Metric | Expected direction | How to run |
|---|---|---|---|---|
| 1 | Because commitments only help when sized to what people can keep, we believe a one-line gate will be kept by more Tired Scrollers than a 2-minute journal gate, with similar or fewer late-night minutes. | % still using the gate on night 14; share of junk entries; minutes in the 3 apps after 11 PM (weekly Screen Time screenshots) | One-line gate: higher keep rate, late minutes flat or down | **Before building anything.** 20 night scrollers, two groups, two weeks. Rough prototype: Screen Time downtime plus a Shortcuts "when Instagram opens" automation that asks for input. Crude, but enough to see whether people keep doing it. 3 exit interviews per group. |
| 2 | Because a "for how long" plan gives the night an end, we believe time-boxed unlocks will reduce post-unlock scrolling for the Tired Scroller. | Minutes in locked apps from unlock to last use; time of last use | Down / earlier | A/B at launch: time-boxed vs. open-for-the-night |
| 3 | Because of present bias and the peak–end rule, we believe a morning card will raise week-4 retention of the lock. | Lock still on at day 28; one-tap "How did you sleep?" (1–5) | Up | Holdout: 50% of new users get no morning card for 4 weeks |
| 4 | Because unfair moments trigger reactance, we believe a 3-per-week Messages pass will reduce pauses and uninstalls without raising late-night minutes. | Disables/uninstalls in weeks 2–4; late-night minutes | Disables down, minutes flat | A/B |
| 5 | Because a rule the user wrote feels like theirs (autonomy), we believe showing their own setup reason on the lock will cause more "Done for tonight" taps than generic lock copy. | "Done for tonight" rate at the gate | Up | A/B on lock-screen copy |

## Principles used
- **Ego depletion** — 🔴 — Hagger et al. (2016) multi-lab replication found almost no effect; drop it from the pitch.
- **Commitment devices** — 🟢/🟡 — Ashraf, Karlan & Yin (2006); John (2020) on over-strict commitments failing.
- **Present bias** — 🟢 — Laibson (1997); O'Donoghue & Rabin (1999).
- **Small friction before opening** — 🟡 — Grüning et al. (2023, PNAS), field study of the one sec app.
- **Implementation intentions** — 🟢 — Gollwitzer & Sheeran (2006) meta-analysis.
- **Reactance** — 🟢 — Brehm (1966).
- **Self-determination: autonomy and competence** — 🟢 — Deci & Ryan (1985; 2000).
- **Crowding out of intrinsic motivation** — 🟡 — Deci, Koestner & Ryan (1999) meta-analysis.
- **Peak–end rule** — 🟢 — Kahneman et al. (1993); Redelmeier, Katz & Kahneman (2003).
- **Loss aversion** — 🟢/🟡 — Kahneman & Tversky (1979); size debated (Gal & Rucker, 2018).
- **Trust: ability, benevolence, integrity** — 🟢 — Mayer, Davis & Schoorman (1995).
- **Bedtime to-do writing** — 🟡 — Scullin et al. (2018), small sleep-lab study.
- **Habits, streaks and fresh starts** — 🟡 — Lally et al. (2010); Silverman & Barasch (2023); Dai, Milkman & Riis (2014).
