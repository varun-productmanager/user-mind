---
tags: [skill-creator]
max_turns: 25
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Can you review this PRD from the user's point of view before we hand it to design? I want the UX to be great. Write your review to review.md.

---
PRD: Split the Bill (v1)

Goal: Increase P2P transactions by 15% in Q1 by letting users split group expenses.

User story: As a user who paid for a group dinner, I want to split the bill with friends so that I get my money back.

Flow:
1. On the payment success screen, show a "Split this bill" button.
2. User picks friends from their phone contacts (multi-select).
3. Amount is split equally among the user and selected friends. Shown as "₹X each".
4. User taps "Send requests". Each friend receives a push notification and an in-app request: "<Name> requested ₹X for <merchant>".
5. Friend taps "Pay" and completes payment with their UPI PIN.
6. Requester sees a list: Paid / Pending per friend.
7. Pending friends get an automatic reminder notification every day at 9 AM until they pay.

Success metrics: Number of split requests created; % of requests paid within 7 days.
Out of scope for v1: unequal splits, splitting with people not on the app, editing a split after sending.
---
