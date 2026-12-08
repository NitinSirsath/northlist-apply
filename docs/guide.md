# NorthList Apply guide

Your own AI app applies to jobs for you, one at a time. To start, see the [README](../README.md).

NorthList Apply is a set of written instructions, not a program. Open this folder in an AI app that can use a browser, such as Codex, Claude Code or Antigravity, and type `start`. It uses the app's own built-in browser when the app has one, and a browser extension otherwise. It finds jobs that fit on the sites you choose, fills in the forms from your profile, saved answers and resume, and keeps a daily record in this folder. Connect [NorthList](https://northlist.site/automation) if you like, and every application sits next to the mails that follow.

In beta. Tried most on LinkedIn Easy Apply, Naukri and Indeed, and with one to three applications each on six more kinds of site (see "Sites and limits"). Like any AI, it can make mistakes, so watch its first runs.

## What you need

- An AI app that can read files and has its own built-in browser, for example Antigravity, or Claude Code in the Claude desktop app. An app without one, such as Claude Code in a terminal, uses a browser extension instead (for example Claude in Chrome); that is only the backup.
- Your resume as a PDF.
- Your accounts on the job sites you want, signed in in your AI app's own browser. It keeps its own sign-ins, apart from your usual browser, so sign in to each site there once. The first time a site is in your plan, the check asks you to: reply `sign in` and it opens the site for you.

## Get started

1. Download this repository (**Code › Download ZIP**, then unzip it) or clone it.
2. Open the folder in your AI app.
3. Type `start`.

The first time, your AI looks for your resume in Downloads, Desktop and Documents and opens the setup page in its browser, filled in from it (no resume found: drop it on the page, then type `done`). Check what your AI read and answer the rest with a few taps, about 4 minutes, then pick today's plan on the same page and press Start. Your AI leaves the page alone while you use it: the page shows **Your turn** with what to do, and at the end you type `done` in the chat once. Its last step offers to connect NorthList; "Not now" skips it. What your resume already says, such as your notice period or salary, is filled in for you, and every way of working and suggested city is picked from the start, so you only take away what does not fit. One step asks the details company sites often require (date of birth, gender, nationality, postal code, marks, and two yes or no questions); skip any you like, and a form that needs a skipped one waits for you. ID numbers such as PAN, Aadhaar or passport are never saved. Rather answer in the chat? Say "just ask me here". Your profile, saved answers, portal login and resume stay in `personal_data/` on your computer, and Git ignores them, so they are never committed.

**It keeps itself up to date.** At every `start` it checks this repository for a newer version. If there is one, it updates its own instruction files (with `git pull` in a cloned folder, by downloading them in a ZIP folder), shows you what is new, and goes on. It never changes your files in `personal_data/`, `applied/` or `tracking/`, and never updates in the middle of a run.

## A normal run

1. **`start`**: it checks your setup and asks what to apply to today. In an AI app with its own browser it opens **Today's plan**, a page that starts from last time's plan: tap the sites you want, set how many jobs with + and −, put them in the order you want, and press Start, then type `done` in the chat: the run starts. The first time you pick company sites, the same page asks for the one password your AI uses to make their accounts. Want another plan? Press Change plan there before you type `done`. It never goes above a site's daily limit. Without a browser, or if you prefer, answer in the chat: it lists every site with its daily limit and last time's plan, for example "Last time: linkedin 10, naukri 10". Reply `same` to keep it, or write sites and numbers, like `linkedin 10, workday 2`. Nothing starts before you answer. In the chat, it then shows a short check (see "Before a run") and waits for `ready`; the plan page shows that check above its Start button instead.
2. **Sign-ins** (first run, or a new site in your plan): it opens each job site that is new in your plan and needs your account (LinkedIn, Indeed, Naukri, Wellfound, Instahyre) in the AI app's own browser, and your email (Gmail, Outlook or Yahoo Mail) the first time your plan has Workday or company sites, so it can click their verification links itself. Signed in already: it goes straight on. Not yet: sign in there, then type `done`.
3. **The run**: it applies on its own, one job at a time.

**It never stops for you.** Once the run starts, it runs on its own. Stay for the first job or two: when your AI app asks to allow a tool, choose always allow, or the run waits at that prompt. Questions that ask for a judgment (rate your JavaScript, willing to work shifts, why this company) it answers itself from your profile and saves, so the next form gets the same answer. A fact only you know (like a PAN number or your date of birth) is never guessed: that job waits, and the run goes on. What your profile already has, such as your CTC, it fills in itself, in the unit the form asks for (11 LPA, 11 lakh, per month). When a site needs your hands (a sign-in, an upload, an email link), it brings that tab to the front, asks there and checks for 5 minutes; then it goes on with other jobs and tries that one again on another day. At the end, it opens **Today's run**, a page in your AI app's browser: how many jobs it applied to on each site, what it skipped and why, and the questions it could not answer, with buttons to answer them (written answers start as a draft from your profile). Press Save: it saves your answers for every job or only that company, and applies to those jobs again. Not now? Press Not now there (or reply `later`): the next `start` asks again before the plan. Questions added by an update open on the setup page too, never as a list in the chat.

## Before a run

A run can take up to your session limit (4 hours by default).

1. Keep the laptop on charging. It helps the run stay active.
2. Turn off sleep for the run:
   - **macOS:** System Settings › Lock Screen › "Turn display off when inactive" › Never. Also System Settings › Battery › Options (or Displays › Advanced) › "Prevent automatic sleeping on power adapter when the display is off" › On.
   - **Windows 11:** Settings › System › Power & battery › Screen and sleep: set "When plugged in, put my device to sleep after" and "When plugged in, turn off my screen after" to Never.
3. Sign in to the job sites in your plan inside your AI app's own browser. NorthList Apply recommends that browser, and it does not share sign-ins with your usual browser. Reply `sign in` at the check and it opens each site in its own tab: sign in, then reply `done`. Once per site is usually enough; the browser keeps you signed in. The check reminds you only for sites new to your plan, but you can reply `sign in` at any check to open all of today's sites. Extension backup only: open your browser with one window, signed in to those sites.
4. Stay for the first job or two. When your AI app asks to allow something (the browser, the resume upload, NorthList), choose always allow, so the run does not wait for you later.

## Sites and limits

- **Tried:** LinkedIn (Easy Apply), Naukri, Indeed.
- **Tried on 11 Nov 2026, with one to three applications each:** Wellfound, Instahyre, Workday, and company forms on Greenhouse, Lever and Ashby, found through company career pages (`company_direct`) and web search (`discovery`). Results: `docs/platform_test_results.md`.
- **Not supported yet:** We Work Remotely. Its Apply button needs a We Work Remotely job-seeker account, and the sign-up page has a security check. The agent leaves it out of the plan and does not open its jobs.
- **Written up, not tested yet:** other company form systems, and the job sources The Reliable Jobs, TEKsystems, Teksands, D4hire and Supersourcing. Job sources only find jobs; each job is applied to on the site where its form is.

Most applications per day: LinkedIn 20, Indeed 20, Naukri 25, Wellfound 10, Instahyre 10, Workday 5, company career pages and web search together 10, all sites together 50. Your plan's numbers, and an optional lower limit in your profile, can only make these smaller.

## What it always does

- Applies to one job at a time, one right after the other, with no waiting time in between.
- Applies to jobs that match your titles, places and work modes, and skips the companies you list. It skips a job for experience only when it asks for more than 3 years above yours (with 1.5 years, it applies up to "4+ years"), and for skills only when the job is built around a main skill you don't have at all.
- Never changes your profile on LinkedIn, Naukri or any other site. If a site wants its profile filled before you can apply, it tells you.
- Fills in facts only from your profile, saved answers and resume, and never guesses a fact only you know. Judgment questions (a self-rating, willingness, a short why-us) it answers itself and saves in `personal_data/form_answers.md`, where you can change them.
- Counts a job as applied only after the site confirms it.
- Stops a site for the day at a CAPTCHA, a security check or a limit message, and never tries to get around it.
- Never emails recruiters, and never turns on a site's own auto-apply.
- Keeps one record per day in `applied/YYYY-MM-DD/applications.md`, and never applies to the same job twice.
- With NorthList connected, sends each application to NorthList right after the site confirms it, before the next job.

## Which model

Once per run, it reminds you which kind of model to use; it never names one. A medium model of your AI app works best for every plan: it makes fewer mistakes than a light one, so the run needs fewer repeats. A light model can still run the quick-apply sites (LinkedIn, Indeed, Naukri, Wellfound, Instahyre). For the first setup, use your app's strongest model. If your app lets you pick a thinking level (effort), low or medium is enough and much faster than high.

## Connect NorthList (optional)

[NorthList](https://northlist.site/automation) tracks your job applications. Connected, each job this automation applies to shows up there with its links and the answers it sent, and mail from the company moves it on. Without it nothing changes: the daily record in this folder is enough.

**Set up once:**
1. In NorthList, open **Automation › Setup** and pick your AI app: Antigravity, Codex or Claude Code.
2. Press its button. Codex and Claude Code open with the setup prompt typed in (Claude Code opens in a terminal): press Enter. For Antigravity the prompt is copied: paste it into a new chat. The prompt holds a setup code that works once, for 10 minutes, never your token.
3. Your AI app finds this folder (the chat's folder, or `Documents/NorthList Apply`; without one it offers to download it there), swaps the code for your token, adds NorthList to its own settings and asks you to allow the change. Your token goes only into those settings, never into this folder.
4. When it says so, open a new chat or restart the app, then type `start`. The first time it uses NorthList, your app asks: allow it for good.

**By hand instead:** under **Set it up by hand** on the Setup tab, create a token, then add NorthList as an MCP server in your AI app's **user-level** settings (never a file inside this folder), with the server address from the Setup tab (it ends in `/mcp`) and the header `Authorization: Bearer <token>`. If your app cannot send headers, use the `mcp-remote` bridge with that same address: `npx mcp-remote <server address> --header "Authorization: Bearer <token>"`. Allow its two tools, `record_application_submission` and `record_not_submitted_job`, and set the profile line the Setup tab shows, `- NorthList server: <address>` (without `/mcp`), in `personal_data/profile.md`.

**What NorthList gets:**
- For each job it applied to: the company, job title, site, job and apply page links, the apply site's address, the job ID, where the job was found, location, work mode, time, the site's confirmation, your resume's file name and the answers it sent.
- For Workday and other company portals: the account it used (sign-in page, login email, password, whether the email was checked), so you can sign in from NorthList. NorthList stores the password encrypted and shows it only to you. Say "don't send portal passwords" in a run to leave the password out from then on (it is saved in your profile).
- For each job it tried but could not finish (a sign-in or upload you did not answer in 5 minutes, a form that failed, a site stop) or left for you with a question: the company, job title, site, job link, the reason and the time. Jobs it turned down because they do not fit are never sent.
- For each run: when it started and how many jobs you planned per site, so NorthList shows each run as a task with how long it took.
- Never: your passwords for LinkedIn, Indeed, Naukri and the other job sites you sign in to yourself, your resume file or its text, or your limits.

Sync is on whenever NorthList is connected in your AI app, with or without the profile line; the line only lets a run wake NorthList before its first send. To stop sending, tell the run, or remove NorthList from your AI app's settings to turn it off for good. Each application is sent right after the site confirms it, before the next job starts, so a stopped run keeps what was sent. A send that was missed goes before the next job, at the next `start`, or at the end of the run, and the run page says how many of today's applications NorthList has. Jobs it tried but could not finish are sent at the end of the run, and failed sends are tried again then; one that still failed is named in the chat. To send a day again later, say `sync NorthList for YYYY-MM-DD`. To add portal accounts to applications sent before this version, say `send portal accounts for YYYY-MM-DD`. If you delete an application in NorthList, what this automation sent for it goes too. Tokens expire: when it says the tools are not available, make a new setup prompt on the Setup tab and send it again.

## Files

- `AGENTS.md`: the rules for every run (`CLAUDE.md` loads it for Claude Code).
- `instructions/`: the start of a run, setup (and the setup page), updates, company accounts, connecting and syncing NorthList, and one file per site, each read only when needed.
- `VERSION` and `UPDATES.md`: this version, the files an update may change, and what is new in each version.
- `personal_data/*_template.md`: templates for your profile, saved answers and portal login.
- `docs/walkthroughs.md`: checks for anyone who changes the instructions.
- `docs/platform_test_results.md`: what was found when each site was tried.

Made while running and ignored by Git: your files in `personal_data/` (profile, saved answers, portal login, resume), `applied/` (one record per day), `tracking/` (company portal accounts) and `.update/` (only during an update).

## Troubleshooting

**The setup page does not go on after you drop your resume.** Go back to the chat and type `done`: your AI reads the resume only then. If it cannot find the file you dropped (it looks in Downloads, Desktop and Documents), it asks you to drag the resume into the chat. Nothing you answered on the page is lost, even if you close it.

**A page closes by itself.** Tell your AI "the page is gone": it opens the page again and keeps it open.

**"There is a new NorthList Apply version, but you changed some of its files."** You edited a rule file yourself, so the update did not overwrite it. Download the folder again from GitHub and copy your `personal_data/`, `applied/` and `tracking/` folders into it.

**Many browser permission prompts.** Many AI apps ask once per new website, and Workday, company career pages, web search and the job sources open a new company site for almost every job. Choose always allow (or allow for the session) when your app offers it, and stay near. The run asks your app for permission instead of asking you to do a step yourself, so each Allow keeps it hands-free. For hands-off runs, use the quick-apply sites.

**"Browser connection lost. The run is paused."** The browser closed, the computer slept, or (extension backup) the browser extension lost its connection. Make sure the AI app's browser works again (extension backup: your browser open with one window, and the extension connected), keep the computer awake and plugged in. It tries again every minute for 5 minutes (reply `ready` to try at once), then ends the run cleanly.

**Many windows or tabs, and a slow computer.** Stop the run, close the extra windows and tabs, keep one window, and type `start`. A run uses at most two more tabs than it has plan items.

**The run stopped after about 4 hours.** That is the session limit. Type `start` in a new chat to continue the same day. To change it, edit `Session time limit (hours)` in `personal_data/profile.md`.

**It forgets an answer or repeats itself in a long chat.** A very long chat gets shortened by your AI app, and older details can get lost. Open a new chat and type `start`: nothing is lost, because today's run continues from your record. The run tells you when a chat is getting long. Use a new chat for each run.

**It keeps asking me to sign in.** The site is signed out in the browser the run uses. The AI app's own browser does not share sign-ins with your usual browser: sign in once in that tab (the run checks for 5 minutes, then goes on with other sites and asks once more at the end). Next time, reply `sign in` at the check to sign in before the run starts.

**It asks to allow a tool for the resume upload.** The run uploads `personal_data/resume.pdf` itself; your AI app may ask you to allow the tool it uses. Choose always allow. On LinkedIn it uploads once and then picks that saved `resume.pdf` for the next jobs. If your app cannot upload files at all, it asks you to upload the file in that tab and checks for 5 minutes, without trying its own ways again for the rest of the run.

**A site stopped for the day after a CAPTCHA or "unusual activity".** That is a site stop. Nothing more on that site today; the other sites go on. Try it again tomorrow.

**Setup asks again, or loops.** A required field in `personal_data/profile.md` or `personal_data/form_answers.md` still has a `[bracketed placeholder]`, or `personal_data/resume.pdf` is missing. Fill it in, or write `None` for an optional field, then type `start`.

**Counts look wrong.** Only the entries in `applied/YYYY-MM-DD/applications.md` count, and there is never a second file for the same day. The table at the top of that file is brought up to date at the start and the end of each session, not after every job.

**The run is slow.** It applies to one job at a time and reads each job before it applies. A low or medium thinking level, when your app has one, is much faster than high. A Workday job takes about 5 to 10 minutes, the first one at a company longest (a new account and an email check). Choose 10 to 15 jobs per site.

**It skips many jobs.** Each skipped job and its reason is on the run page. Jobs are skipped only for a title, place or work mode that does not match, more than 3 years of experience above yours, a main skill you don't have, work permission, or a company you listed. Check `Total Years of Experience` in `personal_data/profile.md`.

**Workday found no jobs.** Workday has no single job board: the run searches the web for Workday job pages posted in the last 7 days, with your titles and close ones, at least 5 searches. Add more titles to `Target Job Titles` in `personal_data/profile.md` to find more.

**"NorthList sync is on, but its tools are not available."** If you just connected, open a new chat or restart your AI app first. Otherwise the token has probably expired: make a new setup prompt under Automation › Setup in NorthList and send it to your AI app.

**"This setup code is used or too old."** A setup code works once, for 10 minutes. Press the button on the Setup tab again for a new one.

**Applications are missing in NorthList.** Type `sync NorthList for YYYY-MM-DD` (the day of the run) in a chat in this folder: it sends that day's missing entries, and repeats are safe. If the run never said "NorthList is connected" after `ready`, your AI app did not have NorthList in that chat: connect it (Automation › Setup), open a new chat and sync the day.
