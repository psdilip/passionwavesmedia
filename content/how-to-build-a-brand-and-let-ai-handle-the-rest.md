---
title: How to Build a Brand and Let AI Handle the Rest
slug: how-to-build-a-brand-and-let-ai-handle-the-rest
category: How-To
tags: AI, Branding, Blogging, Automation, AI Agents
excerpt: Start with a name and a clean brand email, then build a small team of AI helpers that draft, proofread, and prepare your posts while you keep the final yes.
date: 2026-12-14
---

![Diagram: an idea moves from you to Chief, Writer, Critic bot, Publisher, then to your approval and publishing](assets/images/how-to-build-a-brand-and-let-ai-handle-the-rest/idea-to-published.svg)

*From idea to published post, with a human gate at the end.*

To keep this simple, I will speak as a writer who runs a made up blog called Field Vellum. It is a made up brand. The roles and steps below are based on the setup Passion Waves Media is building, kept general. Here is how it goes.

It is a made up brand, and it has nothing to do with any real blog of a similar name.

I love writing about the things that make me curious about the world. A covered market might get me thinking about how a city makes room for small shops. I use AI to help turn those questions and notes into posts I can share.

### Give the brand a name and an inbox

Field Vellum fits because I write about places and the ideas I come across while learning about them. Once I had the name, I wrote a sentence about what readers could expect. I use that sentence to decide whether a new idea belongs on the blog.

I set up a separate email account for Field Vellum. I use the brand name in the address and display name, and I keep personal details such as my full name and birth date out of both. The inbox gives me one place for reader replies and the accounts I use to run the blog. I can look for a publishing notice there without digging through my personal mail. I turn on two step verification for that email, so a password alone is not enough to sign in.

### Help readers find the posts

I ask AI to suggest clear titles, short excerpts, and tags from the ones I already use. When I provide a photo, it can draft alt text, a short description for readers who cannot see the image. I check that description against the photo before I use it.

AI can also suggest which draft is closest to ready and prepare a short social post for me to approve. I check that the social copy makes the same promise as the article. A clear title and a regular schedule make it easier for readers to find the work. AI gives me no guarantee of reach. If I want readers to know, I can say in the post that I use AI to help.

### Draft, proofread, and prepare to publish

I give AI my notes, my sources, and the question the article should answer. It can turn that into a first draft. I read it for meaning and voice, then ask for a proofreading pass to catch typos, repeated words, and awkward sentences. If a passage sounds like something I would never say, I rewrite it.

I use a publishing schedule so I can prepare posts in batches, and the workflow pauses for my approval every time. If my publishing platform supports scheduling, an approved post can go live at the time I chose. On a simple static site I merge and publish it myself.

### Give each bot one job

In an agent system like Grok Bot, I talk to a Chief of Staff bot, which I call Chief. Each bot gets one job. Chief routes the work to a Writer bot for the draft, to Critic bot for the review, and to a Publisher bot when the draft is ready. A Photo bot can help choose an image from ones I supply and draft its alt text. If the same new task keeps coming up, I ask Chief to add a bot and give that bot one clear job.

The brand email stays with me. A bot gets access only when its job needs it, and the jobs below do not need that inbox.

* Chief of Staff bot needs the tracker and my notes, so it can route the work. It does not get permission to publish.
* Writer bot needs the notes and the draft. It does not get the brand inbox, and it does not get permission to merge.
* Critic bot needs the draft, my notes, and the sources, so it can check them. It does not get permission to publish.
* Photo bot needs the images I supply. It does not get the brand inbox.
* Publisher bot needs permission to open a pull request. It does not get permission to merge.

When a bot needs a login, I sign in myself through the service. I never paste a password into chat.

### Take one idea from notes to a live post

Suppose I want to write about how a covered market makes room for small stalls. I have notes from a visit, a photo I took, and a source I want to check. I give those to Chief and follow the article in a simple shared tracker sheet. Its `Status` column tells me where the work stands.

1. Chief adds the idea to the tracker as `NEW` and sends my notes to the Writer bot. When the Writer bot saves a draft, the row becomes `WRITTEN`.
2. Critic bot reviews the draft against my notes and sources. If the draft makes a claim the source cannot support, Critic bot marks it `REVISE` and sends it back to the Writer bot. If the bots need an answer from me, `NEEDS_HUMAN` pauses the row until I respond.
3. When the draft passes review, the row becomes `READY`.
4. The Publisher bot opens a pull request and sets the row to `AWAITING_APPROVAL`.
5. I open the preview and read the article with the title, photo, and links in place. When I approve it, I merge the pull request myself. The row becomes `PUBLISHED` once the post is live. After I check the live page and finish any remaining tasks, I mark it `DONE`.

### Make time for the writing I care about

I save time on small jobs such as turning notes into an outline or preparing an excerpt, and the tracker makes it easy to pick up an article after a few days away.

When a draft makes a simple detail sound grand, I show the Writer bot how I would say it. I still read and approve every post.

### Put the rules in CLAUDE.md

I keep my standing instructions in `CLAUDE.md`, a plain text rules file. Claude Code reads a file with this name automatically from the project folder. Other tools use other file names, so check yours. It gives each bot the same description of Field Vellum, along with the rules I want it to follow every time.

The block below is code, so it keeps the hyphens that a slug and a date need.

```markdown
# CLAUDE.md for Field Vellum

## Who we are
Field Vellum is a small blog about interesting places
and ideas around the world.
The voice is warm, plain, and first person.

## Voice rules
* Write in first person, in short, simple sentences.
* Say what I saw, tasted, or learned. Never say what
  "a lot of people think".
* No hype words. At most one "amazing" in a whole article.
* Never use dashes or hyphens in prose.
* That means no em dashes, no en dashes, and no hyphens
  in compound words. Rephrase instead: "AI first",
  "step by step".
* Never invent facts, numbers, prices, or quotes. If a
  claim cannot be verified, leave it out.
* Do not name real people.

## Article format
Save each article as content/<slug>.md. Start it with
this front matter:

---
title: Title in sentence case
slug: my-first-post
category: How-To
tags: Travel, Writing, AI
excerpt: One or two sentences for the article card.
date: 2026-12-14
---

* The category must match one in site.json.
* Use ### for section headings.
* Aim for 1000 to 1500 words.
* The first image becomes the card thumbnail, so make it
  a good one.

## Hard stops
* Never publish, merge, or send anything.
* Open a pull request and stop. A human reads it and
  merges it.
* If anything is unclear, stop and ask.
```

The first part tells the bots what Field Vellum covers and how I want it to sound. The voice rules turn that into checks for the Writer bot and Critic bot: short sentences, details from my notes, and only claims I can verify.

The article format tells the Publisher bot where the file goes and what belongs at the top. The title, excerpt, and first image shape the article card. The category must match one of the choices in `site.json`.

The hard stops are where I take over. The Publisher bot stops at the pull request, and any message or social post stays with me to send. If a bot cannot answer from the material I gave it, it pauses and asks me. A rules file is guidance, not a lock. The real limit is the access I give each bot, so I keep the permission to merge.

### Start here

1. Give the blog a name and a separate email, and turn on two step verification.
2. Write a short rules file and a tracker with a Status column, and give each bot only the access its job needs.
3. Take one idea from notes to a pull request, then read the preview and merge it yourself.

What would you write about first if you had a little help getting it ready to share?
