# Plan page

Read this file only at `start`, for the plan question (`instructions/before_run.md`, section 1), when the AI app has its own browser. The plan page is a web page where the user picks today's sites, numbers and their order with buttons, and gives the one password for company sites when none is saved yet. You write one line of facts; the page does the rest. When the page cannot open, ask the plan question in the chat instead (`instructions/before_run.md`, section 1).

Page address: `https://northlist.site/apply/plan`. Open it in the AI app's own browser as `AGENTS.md` section 9 says ("One tab for a NorthList page"), and keep that tab open for the user (section 9, "Pages for the user"). Right after a first setup the setup page has already opened it, with the setup answers (`instructions/setup_page.md`, step 4): then do not open it again.

## 1. Write the facts

Write the facts as one line of JSON, from `profile.md` and the start search (`instructions/before_run.md`, section 1); never re-read the whole record. Leave a key out when it has nothing.

| Key | What | Example |
| --- | --- | --- |
| `last` | the last plan, as the chat question would show it after "Last time:" | `"linkedin 10, naukri 2"` |
| `today` | only when today's record exists: applied so far per plan item | `"linkedin 4"` |
| `limits` | only the lower daily limits in `profile.md` | `"linkedin 15"` |
| `careerPages` | `false` when `profile.md` has no career page URLs | `false` |
| `hours` | the session limit in hours (`AGENTS.md` section 6) | `4` |
| `passwordNeeded` | `true` when `personal_data/credentials.md` still has a placeholder | `true` |

Open the page address with `#` and the JSON right after it:

`https://northlist.site/apply/plan#{"last":"linkedin 10, naukri 2","hours":4}`

Then say in one short message, with the long-chat line of `instructions/before_run.md` section 1 above it when it applies: "**▶ Your turn:** Pick today's sites on the plan page and press Start. Then type `done` here."

## 2. Wait

Wait for the user's reply. While the user picks, do not check the tab: in many AI apps each check takes over the user's screen.
- The user replies `done`: check the tab title once. When it starts with `Done`, go to section 3. When it does not, say "**▶ Your turn:** Press Start on the plan page, then type `done` here."
- The user replies `same` or a plan: that reply is the answer (`instructions/before_run.md`, section 2).
- Anything else: answer it, and end with "Press Start on the plan page, then type `done` here."
- If the page is closed, open the same address again (the page keeps the picks).

## 3. Read the plan

Read the page text between `BEGIN NORTHLIST PLAN` and `END NORTHLIST PLAN`: one line, like `workday 2, linkedin 10`, in the order the user set. That is the user's answer to the plan question, and pressing Start was the user's `ready`: the page showed the check above its Start button. Go on with `instructions/before_run.md`, section 2, "With the plan page". Do not ask the user to confirm it, and never change it. The page keeps every number inside the limits.

**Password.** When the page text also has `BEGIN NORTHLIST PASSWORD` and `END NORTHLIST PASSWORD`, the line between them is the portal password. Save it as `Standard Application Password`, and the profile's `Email` as `Standard Application Email`, in `personal_data/credentials.md`, with small edits, before the check. Never repeat it in a message and never write it anywhere else.

## 4. A changed plan

While the run waits for a sign-in (`instructions/before_run.md`, section 2), the user may press Change plan on the page and start a new plan there. So keep the tab, and when the user types `done` after signing in, first check its title once:
- It starts with `Done` with the plan you read: go on.
- It starts with `Done` with another plan: read the page again (section 3) and go on with that plan.
- It does not start with `Done`: say "**▶ Your turn:** Press Start on the plan page, then type `done` here." and wait as in section 2.
