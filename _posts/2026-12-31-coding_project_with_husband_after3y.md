---
title:  'Coding project with my husband: a 3-year-end reflection'
---

The last day of the year feels like a good time to look back on things. In 2023 I shared a bit about a [coding project](https://www.ieva.dev/2023/11/03/coding_project_with_husband_pt1.html) I’m doing with my [husband Vytautas](https://www.linkedin.com/in/vytautas-astasauskas/). We wanted to build an app for reading challenges and book notes, back then called BookBuddy. The idea was to use the project for learning, blogging and practising collaboration. It was going well in the beginning, and I wrote 3 posts about it. Then life kind of happened and I stopped sharing. But we kept going, and how far we got was closely linked to what AI was capable of at the time. 

## What has happened since 2023?

![Timeline from September 2023 to December 2026: the main steps of our project next to the AI models released along the way](/assets/images/lapas_po_lapo_timeline.svg){: width="900" }

The project was growing up at the same time as AI. You can pretty much follow how the models evolved by looking at what we were able to build.

When we [tested GPT Pilot](https://www.ieva.dev/2024/01/26/coding_project_with_husband_pt2.html) in January 2024, neither of us had any frontend experience, and we hoped that AI would fill that gap. After the first evening we had a working login page. The next time we had to start over, and it kept getting stuck on that same page until we gave up. Its default model was [GPT-4 Turbo](https://github.com/Pythagora-io/gpt-pilot/blob/afc4e6eef27a4c8321ad80625912cd03285ec586/pilot/.env.example). On [SWE-bench Verified](https://www.swebench.com/), a benchmark that tests AI on real GitHub issues, coding agents using that version solved only 22% of them. So it’s no wonder that we had to wait a bit for our frontend.

In the second half of 2024 AI was already good enough to help someone with minimal frontend knowledge build a simple working website. The initial version only let us track the books we were reading and type in some thoughts about them.

This is also when BookBuddy became Lapas Po Lapo. We had to let go of the working title, as [another app](https://www.bookbuddyapp.com/) was already using it. In Lithuanian “lapas” can mean a page of a book or a leaf of a plant. That makes “lapas po lapo” both “page by page” and “leaf by leaf”. I like to think that we grow with every page we read, the same way a plant grows leaf by leaf.

The new name also got a logo, designed by [Živilė Sinkevičiūtė](https://www.linkedin.com/in/zivile-sinkeviciute/). For our wedding anniversary I got Vytautas and myself sweatshirts with the logo embroidered on them, like the ones people get when they join a company. At that point it was just a simple website used by the two of us, but I wanted it to feel like a real product. Maybe I was also trying to manifest it a little.

![Two folded dark sweatshirts with the Lapas Po Lapo logo embroidered on them](/assets/images/lapas_po_lapo_sweatshirt.webp){: width="400" }

The user experience of that first version wasn’t great: we had to open the site on a phone and type long paragraphs by hand. The first big UX change came in autumn 2025, when we introduced text capture from photos (OCR). Now we could simply snap a picture of a page instead of typing it out. One issue remained, though - it was still a website used in a phone browser.

2026 was the year of the Lapas Po Lapo app. Claude Opus 4.5 was released at the end of November 2025. It solved 78% of the issues on the same benchmark where GPT-4 Turbo had managed 22% two years earlier. For us, this was the point where AI became good enough to build a lot of things on its own, with minimal human supervision. We started the Flutter project for the app one Saturday evening in February. By Monday it already had reading challenges, book comments and even the first version of recommendations. Capturing text from photos followed within a week.

The first version worked, but it looked like something made by two backend engineers. In May we started using Claude Design and gave the app a complete redesign. It got a new home screen, simpler navigation and a calm palette of paper and sage green. We wanted it to feel like a quiet companion for reading, not another app that makes you feel guilty for breaking a streak.

Getting the app onto other people’s phones was a lot harder. Google Play was the easy part. The App Store was a different story - it took us over a dozen attempts to get through the review. AI was a big help here, both with navigating the process and with filling in the forms. When we finally got the approval in July, we opened a bottle of champagne.


## Where the project is now

Lapas Po Lapo is available on both the App Store and Google Play, and there is a [landing page](https://lapaspolapo.lt/) that explains what it is about. I use the app for all my reading. I take notes there and go through them once I’m done, to reflect and prepare for book club discussions. The app can also recommend similar books, topics to talk about and places to meet. New reading challenge ideas are generated every week.

![Lapas Po Lapo in the App Store](/assets/images/lapas_po_lapo_app_store.jpeg){: width="34%" style="border: 1px solid #ddd" }
![My notes from Room to Dream by David Lynch in the app](/assets/images/lapas_po_lapo_app_notes.jpeg){: width="34%" style="border: 1px solid #ddd" }

You might notice in the App Store screenshot that the app sells credits. AI not only helps us write the code, but also powers some of the features, like capturing text from photos and recommendations. That means we pay for building the app, for hosting it on [DigitalOcean](https://www.digitalocean.com/) and for every AI call made inside it. The credits are there to help cover some of these costs.

For now that is just a theory, because we don’t really have users. Anyone can download the app, but we haven’t told many people about it, so it is mostly the two of us.

## How we work with AI

This blog is a professional one, and for me the most interesting part of Lapas Po Lapo now is how we use AI to build it. It does get a bit technical, so if you are here for the books, feel free to skip to [what’s next](#whats-next).

Since we are the only users, we can allow AI to ship changes to production with little to no supervision. It is a good place to try out things we would be more careful about at work.

### From an idea to a task

I’m used to AI helping me a lot with the coding. What really surprised me was how useful Claude Design turned out to be. We have a full design system for Lapas Po Lapo set up in it. When I’m working on a new feature, I polish the idea there first, then have it describe the work for an agent. That text becomes a task description in [Linear](https://linear.app/). In the beginning I would simply pass the link to my agent and ask it to [/implement](https://github.com/mattpocock/skills/blob/main/skills/engineering/implement/SKILL.md) the task.

### From personal notes to shared knowledge

We worked like this independently for a while, each focusing on what mattered to us the most. Over time we noticed that our agreements with the AI had started to diverge a little. Claude keeps its own notes on what it learns while working, and those stay on one person’s computer. My agent had no idea what Vytautas had already explained to his. It didn’t help that the project is split into 3 separate repositories - app, backend and website.

To fix this, we set up a fourth one: a shared workspace for the knowledge that applies to all of them. It holds product rules, infrastructure details, and the decisions we made and why. It gets updated in the background when we start a Claude session. There is also a `/promote-memory` skill, which goes through the personal notes and picks out what the other person’s agent should know too. It then opens a pull request with its selection. Claude even suggests running it once a week, if there is anything new.

### From a task to a pull request

The workspace also allowed us to improve the implementation flow. Instead of calling `/implement` directly, I now pass the link to the `/frontend-task` or `/backend-task` skill, which takes the task all the way to a pull request. `/implement` is still there, but only as one of the steps. Another one is `/ponytail-review`, which I mentioned in my [post about mentoring](/2026/10/09/mentoring_again.html). If you are curious, this is what the whole frontend skill looks like:

<details>
<summary>The /frontend-task skill</summary>
<pre>
<code>
---
name: frontend-task
description: Work a Frontend (FND) Linear ticket (web or app) from start to finish. Reads the ticket's triage label to choose between implementing it and grilling it, makes the linters pass, runs ponytail-review, tests the change in the running client, then opens a PR. Web changes are tested in a browser, app changes on the simulator through Marionette. Use when the user asks to work on, pick up, start or implement a frontend, web or app ticket (FND-123).
---

# Frontend task

For a ticket of the Frontend team (`FND-…`). A ticket is labelled `client:web`, `client:app` or both. Backend tickets (`BKD-…`) go through `backend-task`.

It leans on skills from two other plugins: `grilling`, `implement`, `tdd` and `code-review` (mattpocock-skills) and `ponytail-review` (ponytail). If one is missing, tell the user. Don't skip its step.

## 1. Read the ticket

Fetch the ticket and its comments from Linear and say its title. If the user gave no ticket, ask for one. Linear conventions: `docs/agents/issue-tracker.md` in the workspace repo.

## 2. Let the label decide

The triage labels are listed in `docs/agents/triage-labels.md`.

- **`ready-for-agent`**: implement it. Go to step 3.
- **`needs-triage`, or no triage label**: don't write code. Start a grilling session with the `grilling` skill on whatever the ticket leaves open. When it ends, post the decisions as a comment on the ticket, and ask the user whether to relabel it `ready-for-agent` and carry on.
- **`needs-info`, `ready-for-human`, `wontfix`**: stop and tell the user which label is in the way.

## 3. Implement

Work on a `ft/` or `fix/` branch cut from the repo's current default branch, in a worktree next to the repos (`&lt;repo&gt;-&lt;ticket&gt;-wt/`). The main checkout usually holds someone's unfinished work. See "Git" in the root `CLAUDE.md`.

Then run the `implement` skill on the ticket. Only the user can start `implement`, so if the Skill tool refuses it, do what it does: build test-first with the `tdd` skill, run single test files and the type checker as you go and the full suite once at the end, review the result with the `code-review` skill, and commit to the branch.

The repo's rules and test commands are in its `AGENTS.md`.

## 4. Linters

Run the repo's linter and type checker on what you changed:

- **Web**: the TypeScript compiler (`npx tsc`).
- **App**: `flutter analyze`. Never run `dart format` there (its `AGENTS.md` says why).

Your change must add no findings. If a check already fails on the default branch, compare against it. Don't fix or reformat unrelated code in this ticket.

## 5. ponytail-review

Run the `ponytail-review` skill on the branch's diff against the default branch. It only lists findings. Apply each one, or tell the user why you left it.

Then run the tests and step 4 again, and commit.

## 6. Test it in the running client

Passing tests are not enough for a client change. Use the change the way a user would and check it against what the ticket asks for.

- **Web**: start the dev server and drive the change in a real browser with the browser tools your session has. Walk through the changed flow, then read the console and the failed network requests.
- **App**: run the app on the iOS simulator or Android emulator and drive it through the Marionette MCP. Follow `.claude/skills/marionette/SKILL.md` in the app repo, and read the file if the `marionette` skill isn't listed in your session. It adds temporary scaffolding that must be reverted before you commit.
- A ticket that touches both clients gets both checks.
- If the change needs backend code that isn't merged yet, run that backend with the `local-backend` skill.

Show the user a screenshot of the result. If the test finds a bug, fix it and go back to step 4.

If part of the change can't be driven (a native sheet, a store purchase, no simulator on this machine), say exactly what was left untested. Never report a check you didn't run as passed.

## 7. Open a PR

Push the branch and open a PR against the repo's default branch. Name the ticket in the title. Say in the body what changed, which checks ran, and what you tested in the running client and what you could not.

Open it as a draft if it has to wait for another repo's release. See "Product rules" in the root `CLAUDE.md`.
</code>
</pre>
</details>
<br/>

There are two things I like the most about this skill. The first one is that it doesn’t rush into coding. If the task isn’t marked as ready for an agent, it asks me about whatever is still unclear and adds our decisions to the task as a comment.

The second one is that the agent has to verify its own work. For the app this means opening it on a simulator, tapping through the change like a user would and showing me a screenshot of the result. If something can’t be tested this way, it has to say so. This gives me a lot more confidence in code written in a language I don’t really know.

### From an error to a pull request

All of the above still starts with one of us having an idea or a complaint. In July Vytautas went one step further and built an agent that finds work for itself. Every weekday morning it would go through the unresolved errors in [Sentry](https://sentry.io/) and pick one that looked like an actual bug. It would then open a draft pull request with a fix. It was told to change nothing if it wasn’t confident about any of them. The agent fixed several bugs this way.

## What’s next?

AI has made building the app much easier. Showing it to people is still on us, and I find that a lot scarier than the technical part. We are not big fans of social media, nor are we extroverted enough to go and talk about our project somewhere. We also keep coming up with new ideas for it, so there is always one more thing to polish before it feels ready for other people.

We did take a few small steps, though. I used Claude Design to make bookmarks that advertise the app. Claude even helped me format the PDF to match the requirements of the printing website. So far I have only been brave enough to leave some in little free libraries.

![Lapas Po Lapo bookmarks fanned out, showing both sides: a stack of books on the front and a 2027 reading list on the back](/assets/images/lapas_po_lapo_bookmarks.webp){: width="600" }

Another step was showing the app to someone who knows what to look for. My [WomenGoTech mentee](https://www.ieva.dev/2026/10/09/mentoring_again.html) [Liuba Kuibida](https://www.linkedin.com/in/liuba-kuibida/) put us in touch with [Anastasiia Shkonda](https://www.linkedin.com/in/anastasiia-shkonda-4b35b72a4/), the UX designer who helped her with [Bogorm](https://bogorm.app/). We hired Anastasiia to review our app, and it was money well spent. It turned out that the concept of a challenge is not really clear. This is the very idea [the project started from](https://www.ieva.dev/2023/11/03/coding_project_with_husband_pt1.html), so it had never occurred to us that it needed explaining. There is clearly more work to do.

What I’m not sure about is how much time we will have for all of this. Our big goal for 2027 is to finally finish the construction work on our house and move to Druskininkai. Still, I don’t want the project to die. It has been fun to feel like a product owner in the domain of books: trying out other reading apps, looking for book events we could attend and discussing it all with Vytautas.