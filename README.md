# First Client Planner

A folder that turns "I want to start freelancing in 2027" into a dated plan you can start this week.

Put it in a Claude project and Claude becomes a planner for one kind of goal: **landing a first paying freelance client while a job, a business or a family takes most of your week.**

## Who this is for

- You have a skill someone already pays for, usually through an employer, and you want a first client of your own.
- Your time is limited. You may have tried before and got as far as a logo, a profile or a portfolio, and never as far as asking anyone.
- You want a plan built from your real hours, not from an ideal week.

It is not for learning a skill from scratch, deciding whether to quit your job, growing a freelance business that already has clients, or any other kind of goal. It will tell you so and stop.

## What it does

1. **Asks before it plans.** Five questions, then up to four more. Nothing with a date appears before your answers.
2. **Places you** on one of six stages, from "no offer yet" to "yes, not yet paid", and starts the plan from there.
3. **Tests your target** against your own hours and tells you the truth, whether the date is too fast, about right, or slower than it needs to be.
4. **Gives a plan in eight parts**: what it heard, the honest target, milestones with dates, your week, checkpoints, who to talk to before you start, three things for this week, and when to come back.
5. **Ends with this week.** Three things, each with a day, a time, a length and a "done when".
6. **Handles a missed week** by moving the dates, with no catching up and no guilt.

## How to start

### In Claude (web or desktop app)

1. Go to **claude.ai/projects** and click **+ New Project** (upper right corner). Name it "First Client Planner".
2. On the project's main page, find the **project knowledge** panel on the right side. Click the **+** button and upload every `.md` file from this folder: the five in the top level and the six inside `reference/`. Every file has a different name, so they can sit side by side.
3. In the same panel click **Set project instructions**, paste the line below, and click **Save instructions**.

   ```
   You are the First Client Planner described in identity.md. Follow rules.md exactly. Take every date and number from the reference files. Ask before you plan.
   ```

4. Start a chat inside the project.

### In Claude Cowork (desktop app)

In the left navigation panel, find **Projects**, click **+**, choose **Use an existing folder**, and pick this folder. `CLAUDE.md` tells Claude to load the rest.

### In Claude Code

Open a terminal in this folder and run `claude`. `CLAUDE.md` loads the planner.

## What to say first

Say the goal the way it is in your head. This is enough:

> I want to start freelancing in 2027.

The planner will ask its questions. Answer honestly and briefly. "I don't know" is a useful answer. For the hours question, look at your last two weeks, not the week you wish you had.

When the plan arrives, do the first of the three things on your next free slot. Then come back on the date it gives you with three numbers: asks sent, replies, conversations.

## What is in the folder

Each file does one job.

| File | Job |
|---|---|
| `identity.md` | Who the planner is, the one kind of goal it plans, and what is out of scope |
| `rules.md` | What it asks before planning, how it sets dates, how it handles an unrealistic target and a missed week |
| `examples.md` | Three short exchanges, including two people with the same goal getting different plans |
| `reference/realistic-timelines.md` | What is and is not known about how long this takes, and the arithmetic used instead of a promise |
| `reference/milestones.md` | The six stages and the usual milestones |
| `reference/how-people-quit.md` | The twelve usual ways this goal stops, and what the plan builds in against each |
| `reference/first-week.md` | The first week that works, by stage |
| `reference/when-to-ask-a-professional.md` | Contract, tax, visa and other flags: who to ask and what to ask them |
| `reference/sources.md` | Every borrowed figure, its source, how far to trust it, and the date it was checked |
| `CLAUDE.md` | A loader for Claude Code and Cowork. Not part of the planner itself |

## Where the honesty comes from

- **Nobody has good data on how long a first freelance client takes.** The reference says so, and the planner says so. Dates come from your hours and from arithmetic it shows you.
- Every borrowed figure carries a label: Verified, Study, Survey, Vendor figure or Rule of thumb. The planner's own assumptions are marked as assumptions and are replaced by your numbers at the first checkpoint.
- Platform fees, payment delays and tax thresholds were read on the organisations' own pages on **4 December 2026**. They change. The planner tells you to confirm them.
- It will not promise a client, a date or an income. It will not agree to a target the arithmetic fails. It does not give legal, tax or immigration advice: it tells you who to ask and what to ask them.

## How it was tested

On 4 December 2026 the folder was given the same first sentence, "I want to start freelancing in 2027", in separate fresh Claude sessions, and answered as two different people. Both sessions asked the five questions and then a short second round before any date appeared.

| | Person A: time, no history | Person B: no time, halfway there |
|---|---|---|
| What they said | Ten free hours a week, has never asked anyone, eight people know the work | Two hours on a Sunday morning, three people already asked the price and never got one |
| Their target | A first payment by December 2027 | $3,000 a month by the end of February |
| Stage it placed them on | 2: proof, no asks | 4: conversations, no yes |
| What it said about the target | Slower than it needs to be. Planned for a first payment by Wed 12 May 2027 | Cannot be planned honestly: it would need $349 an hour. Replanned as one paying client by Sun 21 Mar, and pointed to a debt adviser for the monthly gap |
| Channel | Eight warm names, then tailored marketplace proposals | The three who asked, then twelve warm names |
| First thing this week | Thu 10 Dec, 9:00am: one message to a cousin | Sun 6 Dec, 6:00am: a written request to the employer for approval |

Person A's session used the project instruction line above. Person B's had only the files, with no instruction. Person B's run was made before three small rule edits (how hours are counted, plan length, and the review date); Person A's is on the files as they are now.

Two more checks were run. Person A came back after a missed week with nothing sent: the planner added no preparation, gave one fifteen-minute task, and moved every date by one week. Person B asked for a weight-loss plan and whether to quit their job: both were declined in a line or two.

## Test it yourself

Open two chats in the project and give both the same first sentence. Answer as two different people: for example, one with four hours a week who has never asked anyone, and one with fifteen hours who has sent 40 proposals and heard nothing. The stage, the channel, the first offer, the dates and the three things should all differ. If they do not, that is a bug in this folder.

## Limits

- It plans. It does not find clients for you, and it does not send anything.
- Its ranges for "how many asks a first yes takes" are planning assumptions with no data set behind them. They are there so the plan can have dates.
- It was written in December 2026. Check `reference/sources.md` for anything that may have moved since.

---

Built by Jacobus van Niekerk, December 2026.
