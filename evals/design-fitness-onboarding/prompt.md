---
tags: [skill-creator]
max_turns: 25
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Here's the onboarding for our fitness app, FitStreak. 60% of people who install it drop off before the paywall and only 4% start the trial. Can you review it from the user's point of view and tell me what to change? Write the review to review.md.

1. Splash: full-screen video of a gym, "Become unstoppable." Button: "Get started".
2. Sign up: email, password (min 10 chars, 1 symbol), full name, date of birth, gender, height, weight — all required, one screen. Button: "Create account".
3. System prompt: "FitStreak would like to send you notifications" (shown immediately after signup).
4. System prompt: "Allow FitStreak to use your location?" (we use it to suggest nearby gyms, a minor feature).
5. Pick your goals: 12 tiles (lose weight, build muscle, run 5K, flexibility, etc.) — "Pick at least 3".
6. Paywall: "Unlock your plan". Two plans: Annual ₹3,999 (pre-selected, shown as "₹333/mo") and Monthly ₹499. Banner: "Offer ends in 09:59" (the timer restarts every time the screen opens). Big button: "Start 7-day free trial". Small grey link at the bottom: "No thanks, I don't care about my health".
7. Home: empty dashboard, "No workouts yet".
