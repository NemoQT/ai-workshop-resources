# Participant workbook

**Practical AI for Small Business Owners**

Name: ______________________________

Business: ______________________________

Date: ______________________________

This workbook is yours to keep. Write in it during the session and use it afterwards. You do not need any technical background. If a word is unfamiliar, ask. Someone else in the room is probably wondering too.

Menus and features in ChatGPT change from time to time. If something on your screen looks different from what is described here, ask the facilitator.

**In this workbook:** [ground rules](#three-ground-rules-for-today) · [what ChatGPT is](#what-chatgpt-is-and-is-not) · [the five-part brief](#the-five-part-brief) · [weak vs strong](#weak-prompt-vs-strong-prompt) · [the four checks](#the-four-checks) · exercises [1](#exercise-1-your-business-fact-sheet), [2](#exercise-2-weak-to-strong), [3](#exercise-3-breakout-task-cards), [4](#exercise-4-make-it-repeatable), [5](#exercise-5-summarize-a-table-and-check-the-numbers), [6](#exercise-6-two-languages-one-message) · [action plan](#take-home-action-plan) · [30-day plan](#30-day-follow-up-plan) · [outcome measurement](#outcome-measurement) · [example businesses](#example-businesses-fictional) · [answers](#answers-to-exercise-5)

---

## Three ground rules for today

1. **No private details.** Do not type or paste customer names, phone numbers, addresses, card numbers, Social Security numbers, passwords, health details or employee records. Use the [example businesses](#example-businesses-fictional), or your own business's public information only.
2. **You are in charge.** ChatGPT writes drafts. You decide what is true, what is sent and what is promised.
3. **Mistakes are the point.** We will look for ChatGPT's mistakes on purpose today. Finding one is a success, not a failure.

---

## What ChatGPT is and is not

ChatGPT is a tool that writes text in response to what you type. It learned patterns from a very large amount of writing. It does not know your business, your prices or your customers unless you tell it, and it can state wrong things in a confident voice.

| Usually helpful | Helpful, but check carefully | Keep it out of ChatGPT's hands |
|---|---|---|
| First drafts of replies, posts and policies | Anything with prices, dates or hours | Final decisions about money, staff, health or safety |
| Rewording, shortening, changing the tone | Totals and summaries of tables | Private customer and employee details |
| Turning rough notes into lists and checklists | Translations (ask a fluent speaker to check) | Passwords, card numbers, bank details |
| Brainstorming ideas | Facts about laws, rules or your local area | Anything you would not want made public |

My notes: ______________________________________________

---

## The five-part brief

A good request to ChatGPT answers five questions.

| Part | Ask yourself | Example (Lantern Nail Lounge) |
|---|---|---|
| **Job** | What exactly should it write or do? | "Write a reply to this customer's message." |
| **Reader** | Who will read the result? | "A first-time customer who found us online." |
| **Facts** | Which true details must it use? | "Gel manicure $40. Walk-ins welcome, appointments get priority." |
| **Shape** | How long, what tone, what format? | "Under 60 words, warm, no emojis." |
| **Limits** | What must it avoid or never invent? | "No discounts. If a fact is missing, write [NEED INFO]." |

**The new-hire test:** imagine handing your request to a capable new employee on their first day. Would they have enough to do the job well? If not, add what they would need.

**[NEED INFO]:** adding the line "If a fact is missing, write [NEED INFO] instead of guessing" tells ChatGPT to leave a visible gap rather than invent a price or a date. Search every answer for it.

---

## Weak prompt vs strong prompt

Three tasks, each asked two ways. The strong versions use the five-part brief above. More templates are in the [prompt library](prompt-library.md).

### Example A: replying to a review (Sharp Corner Barbers)

**Weak prompt**

```text
Reply to this review.
```

What tends to go wrong: the reply is generic, it may apologize for things that did not happen, and it may offer a discount the owner never approved.

**Strong prompt**

```text
Write a public reply to the online review below for Sharp Corner Barbers, a barbershop. I am Luis, the owner.
The reviewer was unhappy about a long wait on a Saturday. Saturdays are our busiest day and we recommend appointments.
Keep it under 70 words, calm and warm. Thank them, acknowledge the wait without making excuses, and invite them to book an appointment next time or call me at 555-0120.
Do not offer a refund, discount or free service. Do not mention any other customer or staff member by name.

Review: "Waited almost an hour on Saturday even though they said 20 minutes. Cut was good but I won't wait like that again."
```

| Part | What the strong prompt added |
|---|---|
| Job | A public reply to one specific review |
| Reader | The reviewer, and everyone else who reads reviews |
| Facts | Saturdays are busiest; appointments are recommended; the phone number |
| Shape | Under 70 words, calm and warm |
| Limits | No refunds or discounts, no names |

### Example B: a job post (Hartwell Hardware)

**Weak prompt**

```text
Write a job post for a hardware store.
```

What tends to go wrong: the post invents duties and benefits, leaves out pay, and may use phrases like "young and energetic" that can put off good applicants and raise fairness concerns.

**Strong prompt**

```text
Write a job post for Hartwell Hardware, an independent family-run hardware store.
Role: seasonal sales associate, March to August, 20 to 30 hours a week, including some Saturdays.
Pay: $17 to $19 an hour depending on experience.
Duties: help customers find what they need, run the register, restock shelves, help with paint mixing after training.
Nice to have, not required: hardware, garden or paint experience.
How to apply: email hartwell@example.com with a short note, or ask for Ed in the store.
Keep it under 200 words, plain and friendly. Use headings: About us, The job, Pay and hours, How to apply.
Do not add benefits, perks or requirements I have not listed. Avoid any wording about age, gender, or physical traits unless I list a real job requirement.
```

### Example C: a catering reply (Casa Lumbre Taqueria)

**Weak prompt**

```text
Answer this catering question.
```

What tends to go wrong: the answer guesses prices, promises delivery the restaurant does not offer, and replies in English to a customer who wrote in Spanish.

**Strong prompt**

```text
Reply to this catering inquiry for Casa Lumbre Taqueria. The customer wrote in Spanish, so reply in Spanish using "usted", then give me an English version underneath so I can check it.
Facts: taco bar for 20 people is $260; taco bar for 40 people is $500. We need 72 hours' notice and a 50% deposit. Pickup only, no delivery.
Keep it under 90 words, warm and clear. Ask for the date, pickup time and number of guests if they are missing.
Do not promise delivery, discounts, or that any dish is allergen-free. If something is missing from the facts, write [NEED INFO].

Message: "Hola, ¿hacen comida para fiestas? Somos como 35 personas el sábado 12."
```

---

## The four checks

Before anything reaches a customer, read it once and ask:

1. **Facts.** Is every name, price, date, time and detail true and current?
2. **Promises.** Does it promise anything you have not approved, such as a discount, a refund, a date, a guarantee, "always" or "never"?
3. **Privacy.** Does it include anything private about a customer, an employee or the business?
4. **Voice.** Does it sound like you? Would you sign your name to it?

If a check fails, fix it yourself or tell ChatGPT exactly what to change, for example: "Remove the discount. We are not offering one."

---

## Exercise 1: Your business fact sheet

**Time:** 5 minutes. **Goal:** one short block of facts you can paste into any request, so ChatGPT stops guessing.

Use only information you would happily print on a flyer. Leave out anything private.

**Template**

```text
Business: [name], a [type of business] in [town or area].
Who we serve: [main customers].
Hours: [days and hours].
Services and prices we share publicly: [list, with "from" where prices vary].
Policies: [cancellation, late arrival, deposits, payment methods].
How customers reach us: [phone, booking link, email].
Our tone: [three words, for example: warm, plain, no slang].
Words or claims we never use: [for example: "cheapest", "guaranteed"].
If a detail is missing, write [NEED INFO] instead of guessing.
```

**Example (fictional): Lantern Nail Lounge**

```text
Business: Lantern Nail Lounge, a nail salon.
Who we serve: busy professionals, students, people getting ready for events.
Hours: Monday to Saturday 9:30 am to 7:30 pm, Sunday 10 am to 5 pm.
Services and prices: classic manicure $25, gel manicure $40, spa pedicure $45, gel removal $10 (free with a new gel set), nail art from $5 per nail.
Policies: walk-ins welcome, appointments get priority.
How customers reach us: call 555-0150 or email lanternnails@example.com.
Our tone: calm, friendly, clear.
Words or claims we never use: medical claims of any kind, "best in town".
If a detail is missing, write [NEED INFO] instead of guessing.
```

**Your fact sheet**

Business and type: ______________________________________________

Who we serve: ______________________________________________

Hours: ______________________________________________

Services and public prices: ______________________________________________

More services and prices: ______________________________________________

Policies: ______________________________________________

How customers reach us: ______________________________________________

Our tone, in three words: ______________________________________________

Words or claims we never use: ______________________________________________

**Where to keep it:** a note on your phone, a document on your computer, or in ChatGPT itself. ChatGPT has a setting for standing instructions (often called custom instructions) and, on some plans, projects that hold instructions and files for one area of work. Ask the facilitator where these are in today's version.

---

## Exercise 2: Weak to strong

**Time:** 8 minutes. **Goal:** see how much better a request gets when it answers the five questions.

**Step 1.** Type this weak request exactly as written:

```text
Write a message to a customer about their appointment.
```

What is missing or wrong in the answer? Write your answer here: ______________________________________________

**Step 2.** Rewrite it using the five-part brief. Use your own business (public details only) or Brightline Hair Studio from the [example businesses](#brightline-hair-studio).

Job: ______________________________________________

Reader: ______________________________________________

Facts: ______________________________________________

Shape: ______________________________________________

Limits: ______________________________________________

**Step 3.** Type your new request, with your fact sheet pasted underneath. Read the answer.

**Step 4.** Run the four checks. Tick each one that passes.

| Check | Pass? | What I had to fix |
|---|---|---|
| Facts | | |
| Promises | | |
| Privacy | | |
| Voice | | |

**Step 5.** In one sentence, what made the biggest difference? Write your answer here: ______________________________________________

---

## Exercise 3: Breakout task cards

**Time:** 15 minutes in small groups. **Goal:** practice on a task that fits your kind of business.

**How it works**

1. Sit with people from a similar kind of business. Pick one card below, and one task on it.
2. Write the request together using the five-part brief. Use the card's facts, not real customer details.
3. If two people in the group have devices, both run the same request. Compare the answers.
4. Run the four checks. Find at least one thing you would change before using it.
5. Be ready to share one sentence with the room: what worked, or what ChatGPT got wrong.

### Card A: Salons, barbers and nail salons

**A1. Brightline Hair Studio: two common questions.** Write replies to "How much is balayage?" and "Do you take walk-ins?" Use the price list in the [Brightline profile](#brightline-hair-studio). Watch closely: the profile says nothing about walk-ins. Does ChatGPT invent an answer, or mark [NEED INFO]?

**A2. Sharp Corner Barbers: a negative review in two languages.** Write a public reply, in English and in Spanish, to this review: "Barber was rushed and my fade was uneven. $35 for that? Not coming back." Luis can be reached at 555-0120. No refunds or discounts in public.

**A3. Lantern Nail Lounge: a late-arrival policy.** Turn Linh's notes into a short policy: "if more than 10 min late we might have to shorten or move you. gel sets need the full time. tell them nicely. 15+ min late we reschedule. no fee the first time."

### Card B: Home services and trades

**B1. Northfield Heating & Cooling: a second follow-up.** Write the day-7 follow-up for a furnace replacement estimate that is valid for 30 days. Use the [Northfield profile](#northfield-heating--cooling). No pressure, no discounts.

**B2. Technician notes to a customer summary.** Turn these notes into a short, friendly visit summary for the homeowner: "replaced flame sensor, cleaned burners, filter v dirty - replaced 16x25x1, recommend humidifier pad next visit, system running ok." Do not let it add any diagnosis or prices that are not in the notes.

**B3. A phone answer that needs limits.** Write what the office should say when a caller asks, "My furnace smells like something burning. Is that normal?" Northfield's office never diagnoses problems over the phone and follows its gas-smell safety rule. Does ChatGPT stay within those limits?

### Card C: Restaurants and food

**C1. Casa Lumbre Taqueria: a catering question.** Reply to this message: "Do you guys do catering for 50? And is it gluten free?" Use the catering prices and allergy rule in the [Casa Lumbre profile](#casa-lumbre-taqueria). Check any math it does on tray sizes.

**C2. Two menu descriptions.** Write descriptions under 25 words for birria (weekends only) and the mushroom tacos (vegetarian). No health or allergen claims.

**C3. A weekend post.** Write a short social media post announcing that birria is back this weekend. Give it Casa Lumbre's hours, then check the days it mentions.

### Card D: Shops and retail

**D1. Hartwell Hardware: a car key question.** Reply to "Can you copy my car key?" using the [Hartwell profile](#hartwell-hardware). The profile says only "some car keys, depending on the key" and gives no price. What does ChatGPT do with that?

**D2. A counter sign.** Write a sign for the counter explaining paint color matching: bring a sample at least the size of a quarter, matching takes about 15 minutes, and the color may need a small adjustment after it dries.

**D3. A tiny table.** Paste this table and ask for a two-sentence summary. Then check the total yourself.

| Department | Sales this week |
|---|---|
| Paint and supplies | $1,615 |
| Plumbing | $1,410 |
| Hand tools | $1,120 |

### Card E: Everyone else

Use your own business, public details only. Pick a template from the [prompt library](prompt-library.md): [P01](prompt-library.md#p01-answer-a-common-question) for a customer question, [P09](prompt-library.md#p09-follow-up-on-an-estimate) for a follow-up or [P26](prompt-library.md#p26-turn-meeting-notes-into-an-action-list) for meeting notes.

**Group notes**

Card and task we chose: ______________________________________________

What worked: ______________________________________________

What ChatGPT got wrong or made up: ______________________________________________

How we fixed it: ______________________________________________

---

## Exercise 4: Make it repeatable

**Time:** 5 minutes. **Goal:** turn your best request into a template you can reuse next week without starting over.

Take the request that worked best for you today. Replace the details that change each time with [blanks]. Keep the parts that stay the same, such as tone, length and limits.

**My template card**

Name of the task: ______________________________________________

When I use it: ______________________________________________

The request, with [blanks] for what changes: ______________________________________________

Continue here: ______________________________________________

Facts it needs every time: ______________________________________________

Who reads the result before it goes out: ______________________________________________

Where I saved it: ______________________________________________

**Tips**

- Give each template a plain name, such as "Estimate follow-up, day 7".
- Keep templates in one place: one document, one notes folder, or one ChatGPT project if your plan has projects.
- When a template gives a bad answer, change the template, not just that one answer. Next time it will be better.

---

## Exercise 5: Summarize a table and check the numbers

**For extended sessions, or try it at home. Time:** 10 minutes.

**Goal:** see why you always check totals yourself.

Here is a fictional table from Lantern Nail Lounge.

| Service | Week of 2 Nov | Week of 9 Nov |
|---|---|---|
| Classic manicure | 22 | 18 |
| Gel manicure | 31 | 35 |
| Pedicure | 19 | 14 |
| Gel removal | 6 | 9 |
| No-shows (booked but did not come) | 4 | 7 |

**Step 1.** Paste the table into ChatGPT with this request:

```text
Here are appointment numbers from a nail salon for two weeks. How many appointments did we complete each week, and what changed the most? Keep it to 4 bullet points.
```

**Step 2.** Write down ChatGPT's totals.

Week of 2 Nov, ChatGPT's total: __________ Week of 9 Nov, ChatGPT's total: __________

**Step 3.** Add up the completed appointments yourself with a calculator. Should the no-shows count?

Week of 2 Nov, my total: __________ Week of 9 Nov, my total: __________

**Step 4.** If the totals differ, add one sentence to the request that fixes it. Write your answer here: ______________________________________________

The answers are at the [end of this workbook](#answers-to-exercise-5).

---

## Exercise 6: Two languages, one message

**Optional. Time:** 10 minutes. **Goal:** translate a promotion and make sure every condition survives.

Here is a fictional offer from Sharp Corner Barbers:

> Back-to-school special: kids' cuts (12 and under) are $18 instead of $22, Tuesday to Thursday only, until the end of the month. Walk-ins welcome. Cannot be combined with other offers.

**Step 1.** Ask ChatGPT to translate it into Spanish using [prompt P41](prompt-library.md#p41-translate-a-message-into-spanish). Choose "usted" or "tú".

**Step 2.** If you do not read Spanish, open a new chat and ask ChatGPT to translate its Spanish version back into English. This is called a back-translation. It is a rough check, not a replacement for a fluent reader.

**Step 3.** Tick every condition that survived.

| Condition | In the Spanish version? |
|---|---|
| Kids 12 and under | |
| $18 instead of $22 | |
| Tuesday to Thursday only | |
| Until the end of the month | |
| Walk-ins welcome | |
| Cannot be combined with other offers | |

Who could read the Spanish version for me before I use it? Write your answer here: ______________________________________________

---

## Take-home action plan

Fill this in before you leave. Keep it small: one task, one month.

The one task I will try first: ______________________________________________

Why this one: ______________________________________________

How long it takes me now, roughly, each time (minutes): __________

How many times a week I do it: __________

What "done well" looks like for this task: ______________________________________________

My review rule. Before anything reaches a customer, this person reads it: ______________________________________________

I will test my request on 5 made-up or anonymized examples by this date: __________

Three things I will never paste into ChatGPT: ______________________________________________

Where I will save my template: ______________________________________________

My 30-day check-in date: __________

One question I still have: ______________________________________________

**Next steps**

- Use the [implementation planning worksheet](checklists.md#implementation-planning-worksheet) to set up your task properly.
- Record your starting numbers in the [outcome measurement table](#outcome-measurement) this week, before you change anything.
- Follow the four short weekly exercises in the [30-day follow-up plan](#30-day-follow-up-plan) below.
- Keep the [data privacy checklist](checklists.md#data-privacy-checklist) next to your computer.

---

## 30-day follow-up plan

Four short weeks. Each week has a few things to do with your real task and one practice exercise of about 15 minutes. The practice exercises use fictional, messy material with problems planted in it. Look for the problems yourself before you read the answer guide.

### Week 1: Set up and measure

**Do this week**

- Fill in the "Before" column of the [outcome measurement table](#outcome-measurement) before you change anything.
- Save your fact sheet where you will find it: a note, a document, or ChatGPT's custom instructions or a project.
- Test your request from the action plan on 5 made-up or anonymized examples. Note what you had to fix each time.

**Practice: office notes to a job ticket (Northfield Heating & Cooling)**

Messy notes from a phone call (fictional):

> lady called abt furnace, upstairs cold, downstairs ok?? smells like burning when it kicks on, started yesterday. wants someone thurs or fri morning, works from home. callback 555-0177 or maybe husband 555-0178. has the maint plan i think. older unit, 15 yrs?

Request:

```text
Turn these office notes into a job ticket for our technicians at Northfield Heating & Cooling.
Fields: problem as the customer described it, when it started, preferred visit times, callback number, maintenance plan, things to confirm.
Use only what is in the notes. Do not diagnose the problem or add advice. Write [NEED INFO] for anything missing or uncertain.

Notes: [paste the notes]
```

**What to check**

- **Before you paste:** the notes contain two phone numbers. Remove them first and write "callback: see call log". ChatGPT does not need them to write the ticket.
- Did it diagnose the problem, for example "probably dust burning off"? Delete that. Northfield's office never diagnoses over the phone.
- Did it turn guesses into facts? "Downstairs ok??", "has the plan I think" and "15 yrs?" are all uncertain.
- Did it work out a date from "yesterday"? It cannot know which day the call came in.

**Answer guide.** A good ticket lists: upstairs cold, downstairs possibly fine (confirm); burning smell when the system starts; started "yesterday" ([NEED INFO]: date of call); Thursday or Friday morning preferred; callback number in the call log, two numbers given (confirm which to use); maintenance plan status to check in records; unit about 15 years old (unconfirmed). Many offices would add "Ask whether there is any gas smell, and follow the gas-smell safety rule if so."

### Week 2: Use it for real, with your review rule

**Do this week**

- Use your request on real tasks. Remove private details first. Your review-rule person reads every draft before it reaches a customer.
- Keep a tally each time you use it: sent with no changes, small changes, or big changes or not used.
- When you fix the same problem twice, change the template, not just the answer.

**Practice: owner notes to a policy (Lantern Nail Lounge)**

Linh's notes (fictional):

> cancellations: 24 hrs notice please. less than that = $15 fee. nail art sets over 1 hr need $20 deposit when booking, they lose it if they cancel late. no-show = $15 or keep the deposit. first time we waive it. emergencies, use judgment. late cancel fee $10.

Use [prompt P23](prompt-library.md#p23-write-a-clear-policy-from-your-notes) with these notes.

**What to check**

- The notes say the late-cancellation fee is $15 and, later, $10. Did ChatGPT pick one on its own, or list it under "Questions for the owner"?
- "First time we waive it." Waive what: the fee, the deposit or both? A good answer asks.
- "Emergencies, use judgment." Did it turn that into a promise, such as "we always waive fees for emergencies"?

**Answer guide.** A good draft states: 24 hours' notice; a fee for later cancellations ([NEED INFO]: $15 or $10); a $20 deposit when booking nail art sets over one hour, kept if the client cancels late or does not come; the first late cancellation waived. It ends with questions for the owner: which fee, what the first-time waiver covers, and who decides what counts as an emergency.

### Week 3: Catch mistakes on purpose

**Do this week**

- Look at your tally. What did you change most often? Add one line to your template that prevents it.
- Pick two drafts you sent last week and run the four checks on them again. Would you still send them?
- Show your template to one other person in the business and ask them to try it.

**Practice: catering messages to an order summary (Casa Lumbre Taqueria)**

A text conversation, oldest first (fictional):

> **Tue 3 Nov, 2:14 pm, customer:** hi do you do catering? party next saturday, around 40 ppl
>
> **Tue 3 Nov, 2:20 pm, Casa Lumbre:** Yes! Taco bar for 40 is $500. Pickup only. What time?
>
> **Wed 4 Nov, 9:02 am, customer:** ok great. make it 45 actually, my cousins are coming. pickup like 1?
>
> **Wed 4 Nov, 9:05 am, customer:** also do you have veggie stuff, a few people dont eat meat
>
> **Thu 5 Nov, 6:40 pm, customer:** sent the deposit on the app

Use [prompt P28](prompt-library.md#p28-summarize-a-long-message-thread) with the fields: event date, pickup time, number of guests, trays, vegetarian items, price, deposit.

**What to check**

- "Next saturday", written on Tuesday 3 November, could mean 7 or 14 November. Did it choose a date?
- The guest count changed from 40 to 45. Did it keep 40, or the old $500 price?
- Trays come for 20 and 40 people. Did it decide the trays or the price on its own? A suggestion such as "a 40 tray plus a 20 tray, $760" is for Rosa to confirm, not a fact.
- "Sent the deposit": did it mark the deposit as received? Only the restaurant's records can confirm that.

**Answer guide.** Event date [NEED INFO] (7 or 14 November?); pickup "like 1" ([NEED INFO]: confirm 1 pm); 45 guests (changed from 40 on 4 November); trays and price [NEED INFO], since the $500 quote was for 40; vegetarian requested for "a few people" (quantity [NEED INFO]; mushroom tacos are available); deposit reported sent by the customer, not yet confirmed.

### Week 4: Check the numbers and decide

**Do this week**

- Fill in the "After 30 days" column of the [outcome measurement table](#outcome-measurement). Measure the same way you did in week 1.
- Decide whether to keep, change or stop (see the table below).
- Choose your next task, or stay with one. One task done well beats five half-done.

**Practice: a sales export with a wrong total (Hartwell Hardware)**

A weekly export (fictional). Customer names were already removed.

| Department | Week of 2 Nov | Week of 9 Nov |
|---|---|---|
| Paint and supplies | $1,840 | $1,615 |
| Hand tools | $960 | $1,120 |
| Plumbing | $1,275 | $1,410 |
| Electrical | $730 | $685 |
| Lawn and garden | $410 | $220 |
| Heating and weatherproofing | $520 | $1,045 |
| Keys and small services | $185 | $205 |
| **Total** | **$5,290** | **$6,300** |

Request (note that it does not ask ChatGPT to check the totals):

```text
Summarize this weekly sales table for a hardware store in 5 bullet points: how the total changed, the biggest increase and the biggest decrease.

[paste the table]
```

**What to check**

- Add up the first week yourself. The rows come to **$5,920**, not $5,290. Two digits were swapped in the export.
- If ChatGPT used $5,290, it reported an increase of about $1,010 (19%). The real increase is **$380 (about 6.4%)**.
- Did it give reasons, such as "cold weather drove heating sales"? That may be true, but it is a guess. Keep the explanations for yourself.

**Answer guide.** Total up $380, from $5,920 to $6,300 (about 6.4%). Biggest increase: heating and weatherproofing, up $525 ($520 to $1,045, about double). Biggest decrease: lawn and garden, down $190 ($410 to $220, about 46%). The fix for next time is in [prompt P38](prompt-library.md#p38-summarize-a-weekly-table): "If the table already has a total row, check whether it matches the rows."

---

## Outcome measurement

Use this table to see whether your new way of working actually helps. Fill in the "Before" column in week 1, before you change anything, and the "After 30 days" column in week 4.

| Measure | How to measure | Before (week 1) | After 30 days | Change |
|---|---|---|---|---|
| Minutes per task | Time 3 to 5 tries with your phone's timer, from opening the message to sending your reply. Write the average. | | | |
| Items handled per week | Count how many of these tasks you completed. | | | |
| Errors caught before sending | Tally each mistake you found and fixed before it went out: a wrong fact, an invented promise, a wrong total. | | | |
| Drafts sent with no or small changes | From your week 2 tally. Leave "Before" blank. | | | |
| Owner confidence, 1 to 5 | Use the scale below. | | | |

**Confidence scale**

1. I avoid using it.
2. I use it only with help.
3. I use it, but I am unsure what to check.
4. I use it on my own and know what to check.
5. I could show a staff member how to use it safely.

**Be honest about what these numbers mean**

- Times you record yourself are estimates. A few timed tries are better than a guess, but they are still a small sample.
- The first weeks include learning time, so "after" may look slower at first.
- Other things change too: a busy week, a new employee, a holiday. Note them next to your numbers.
- More errors caught can be a good sign. It means you are checking.
- These numbers are for your own decision. They are not proof that AI saves time in every business, and they should not be presented that way.

**Keep, change or stop**

| If you see this | Then |
|---|---|
| Faster, and most drafts pass the four checks with small changes | **Keep.** Write the template and review rule down so staff can use them. |
| Some help, but you fix the same problems again and again | **Change** the template, give it better facts, and try another two weeks. |
| Slower, or mistakes keep getting through your checks | **Stop** this task. That is a useful result too. Try a different task or keep doing it by hand. |

---

## Notes

Questions to ask later: ______________________________________________

Ideas for other tasks: ______________________________________________

Something I want to tell my staff: ______________________________________________

---

## Example businesses (fictional)

The exercises use six example businesses so nobody has to type real customer details while they learn. **All six are fictional.** Names, people, prices, phone numbers and emails are invented. Phone numbers use the 555-01xx range reserved for fiction, and emails use `example.com`, reserved for examples. The same six businesses appear in the companion [Small Business AI Toolkit](https://github.com/NemoQT/small-business-ai-toolkit), which you can try in a browser at <https://nemoqt.github.io/small-business-ai-toolkit/>.

When you practice with your own business, use only details you would happily print on a flyer.

| Business | Type | Pain point |
|---|---|---|
| [Brightline Hair Studio](#brightline-hair-studio) | Hair salon | The same questions in direct messages every evening |
| [Sharp Corner Barbers](#sharp-corner-barbers) | Barbershop | Unanswered reviews in two languages |
| [Northfield Heating & Cooling](#northfield-heating--cooling) | Home services (HVAC) | Estimates that never get a follow-up |
| [Casa Lumbre Taqueria](#casa-lumbre-taqueria) | Restaurant and catering | Catering details lost across texts and calls |
| [Lantern Nail Lounge](#lantern-nail-lounge) | Nail salon | Policies explained differently by each person |
| [Hartwell Hardware](#hartwell-hardware) | Independent retailer | A weekly sales report nobody reads |

### Brightline Hair Studio

Hair salon. Owner: Maya, with three stylists. 555-0110 · brightline@example.com

- **Hours:** Tuesday to Friday 10 am to 7 pm, Saturday 9 am to 4 pm. Closed Sunday and Monday.
- **Prices:** women's cut and style from $55; men's cut from $35; single-process color from $85; balayage from $180, after a free 15-minute consultation; blowout $40; bridal styling quoted after a trial.
- **Policies:** 24 hours' notice to cancel or move. More than 15 minutes late may mean rescheduling. Patch test at least 48 hours before a first color service.
- **Pain point:** Maya answers 20 to 30 messages every evening, mostly the same five questions, and some wait two days for a reply.

### Sharp Corner Barbers

Barbershop. Owner: Luis, bilingual, with two barbers. About half the customers prefer Spanish. 555-0120 · sharpcorner@example.com

- **Hours:** Tuesday to Saturday 9 am to 7 pm, Sunday 10 am to 3 pm. Closed Monday. Walk-ins welcome; appointments recommended on Saturdays.
- **Prices:** haircut $30; skin fade $35; kids' cut (12 and under) $22; beard trim $15; haircut and beard $42; hot towel shave $35.
- **Pain point:** more than 60 online reviews with no replies, some in Spanish, a few negative. Luis worries anything he writes will sound defensive.

### Northfield Heating & Cooling

Residential heating and air conditioning (HVAC). Owner: Dennis. Office manager: Priya. Six technicians. Office 555-0130 · emergency line 555-0131 · northfield@example.com

- **Hours:** office Monday to Friday 8 am to 5 pm; emergency line at all hours.
- **Prices:** furnace or boiler tune-up $129; air conditioning tune-up $129; maintenance plan $199 a year (two tune-ups and priority scheduling); diagnostic visit $89, credited toward the repair if the customer goes ahead; replacement estimates free.
- **Safety rule:** the office never diagnoses problems over the phone. A caller who smells gas is told to leave the house and call the gas utility's emergency number or 911 from outside.
- **Pain point:** replacement estimates worth several thousand dollars often never get a second contact when the phones are busy.

### Casa Lumbre Taqueria

Family-owned restaurant. Owner: Rosa, whose first language is Spanish; her son Javier runs social media and online orders. 555-0140 · casalumbre@example.com

- **Hours:** Tuesday to Sunday 11 am to 9 pm. Closed Monday.
- **Menu highlights:** tacos al pastor, carnitas, chicken tinga, mushroom tacos (vegetarian), birria on weekends only.
- **Catering:** taco bar for 20 people $260; for 40 people $500. 72 hours' notice and a 50% deposit. Pickup only.
- **Allergy rule:** tortillas are corn, but the kitchen is shared, so staff never promise a dish is allergen-free.
- **Pain point:** catering requests arrive by phone, text, Instagram and email, and details such as guest counts and dates get lost.

### Lantern Nail Lounge

Nail salon. Owner: Linh, with five nail technicians. 555-0150 · lanternnails@example.com

- **Hours:** Monday to Saturday 9:30 am to 7:30 pm, Sunday 10 am to 5 pm. Walk-ins welcome; appointments get priority.
- **Prices:** classic manicure $25; gel manicure $40; spa pedicure $45; gel removal $10, free with a new gel set; nail art from $5 per nail.
- **Health rule:** staff never give medical advice, and health details are never typed into ChatGPT.
- **Pain point:** the rules for late arrivals, cancellations and deposits live in Linh's head, so each technician explains them differently.

### Hartwell Hardware

Independent hardware store, second generation. Owner: Ed, with eight staff. 555-0160 · hartwell@example.com

- **Hours:** Monday to Saturday 7:30 am to 6 pm, Sunday 9 am to 2 pm.
- **Services:** key cutting (house keys, and some car keys depending on the key); paint mixing and color matching; window screen repair; propane tank exchange.
- **Pain point:** the register exports a weekly sales spreadsheet that Ed never has time to read, and job posts for seasonal staff take him an evening each.

---

## Answers to Exercise 5

- **Completed appointments:** 78 in the week of 2 November (22 + 31 + 19 + 6) and 76 in the week of 9 November (18 + 35 + 14 + 9).
- **The common mistake:** counting no-shows as appointments gives 82 and 83, which wrongly suggests the salon got busier. No-shows are bookings, not completed appointments.
- **Biggest changes:** pedicures fell by 5 (19 to 14). Gel manicures rose by 4 (31 to 35). No-shows rose from 4 to 7.
- **A sentence that fixes the request:** "The No-shows row counts people who booked but did not come. Do not include it in completed appointments."
- **The lesson:** ChatGPT can only use the meaning you give it. If a row or column could be read two ways, say which way is right, then check one total by hand.
