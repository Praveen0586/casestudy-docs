# Clust Ratio prompts for case studies and websites

Updated 20 December 2026

## How to use this document

Copy a prompt, fill in the parts in \[square brackets\], and paste it into a new Claude Code session.

1. Pick the case study prompt or the website prompt.
2. Give the real project folder. The best details come from the code and real app screens.
3. Say exactly what you did and did not do. This decides what the page credits you with.
4. When the first version is ready, use the short prompts further down to improve and publish it.

If you don’t know an answer, write “not sure, check the project”. Never guess a number.

## Prompt for a case study

Use this for one finished product. It produces a single web page with working demos, ready for GitHub Pages.

```text
Make a case study web page for my project.

PROJECT
- Name: [project name]
- Folder: [full path to the project]
- Screenshots or design files: [path, or "none"]
- Client: [client name, and whether I may name them in public]
- Store or website links: [links, or "not live yet"]
- What I did: [e.g. architecture, development, testing, cloud, store publishing]
- What I did NOT do: [e.g. the design]
- Publish to: [GitHub repo URL, or "later"]

FIRST, STUDY THE PROJECT
- Read the code, the git history and the store listings before writing anything.
- Find the one or two ideas that make this product different.
- Check every claim. If you can't prove a number, leave it out and tell me.
- Credit only the work I listed. Say who did the rest.
- Do not open or print passwords, keys or .env files.
- Do not change the project's own code. If you find a security problem or a server that is down, tell me.

DESIGN
- Give it its own look, taken from the product's brand: colours, logo and mood. It must not look like my other case studies or a template.
- Open with a large, bold first screen showing the real product.
- Use real app screens. Hide private details such as phone numbers, addresses, faces and emails.
- Big type, strong colour and clear spacing. Nothing dull, nothing cramped.

PAGE ORDER
1. Opening: one short headline about what the product does for people, and buttons.
2. Facts: client, platform, our part, status.
3. One or two working demos visitors can use, built from the app's real logic. Say where the data is a sample.
4. Product screens with short captions.
5. The details that took the most care: real problems and how they were solved.
6. How it fits together, and who did what.
7. What we delivered: the boldest section. Full colour, very large numbers, and three cards saying what the client gets.
8. Contact: a WhatsApp button to [number] and a link to my other case studies at [index page link].

WRITING
- Plain, short sentences a business owner understands. No buzzwords.
- Say what it does and why it matters, not how great it is.

BUILD AND TEST
- One HTML file with an images folder. It must work on GitHub Pages.
- Add a share image so the link looks good on WhatsApp and LinkedIn.
- Test every button, every demo choice and every link, on a computer and on a phone (375 px wide).
- Look at the finished page yourself and fix what looks weak before you show me.

AT THE END, TELL ME
- The link, what you tested, and what you could not check.
- Any claims you removed and why.
- Anything I need to fix before a client sees it.
```

## Prompt for a website

Use this for a business site, a product landing page or a portfolio.

```text
Make a website for my business or client.

ABOUT
- Business: [name, and what it sells or does in one line]
- Visitors: [who they are, and what they want when they arrive]
- Main goal: [the one thing a visitor should do, e.g. message on WhatsApp]
- Pages: [e.g. one page only, or Home, Services, Work, Contact]
- Logo, colours, photos: [paths, or "none, suggest a direction"]
- Real content: [services, prices, projects, reviews, address, contact]
- Sites I like, and why: [links]
- Languages: [e.g. English, Tamil]
- Build with: [plain HTML, or the existing project at this path]
- Publish to: [GitHub repo URL, domain, or "later"]

BEFORE BUILDING
- Look at the folders and links I gave you.
- Tell me the design idea in two or three sentences, then go ahead and build it.
- Use only real facts, reviews and numbers. If something is missing, leave it out and list it for me.

DESIGN
- Strong first impression: a bold opening with a real photo, product or screen, not an empty slogan.
- One clear look that belongs to this business. No plain grid of equal cards and no template feel.
- Large type, confident colour, and some movement on scroll or hover. Respect people who turn motion off.
- Every section has one job. Cut anything that doesn't help the visitor decide.
- Keep the main action easy to reach on every screen.

WRITING
- Headlines say what the visitor gets.
- Short, plain sentences. No buzzwords.

BUILD AND TEST
- Fast to load, with small image files.
- Works on a phone (375 px), a tablet and a computer, with no sideways scrolling.
- Readable contrast, usable by keyboard, and descriptions on images.
- Page title, description, icon and share image.
- Test every link, button and form. Then look at the page yourself and fix what looks weak.

AT THE END, TELL ME
- The link, what you tested, what is missing, and what you need from me.
```

## Short follow-up prompts

Paste these in the same session after the first version is ready.

**Make the design stronger**

```text
This looks too plain. Keep the facts, and redesign the page. Give it a bold full-colour opening with real product screens, very large type, one strong visual per section, and movement on scroll and hover. Look at it on a computer and a phone, and fix weak spots before you show me.
```

**Make one section stand out**

```text
The [section name] section looks dull. A client should understand our quality from it in five seconds. Use a full-colour background, very large numbers and clear cards. Every number must be true.
```

**Publish with GitHub Pages**

```text
Push this page to [GitHub repo URL] as index.html with its images folder, ready for GitHub Pages. Make the share image and all links work from that address. Then tell me the Pages settings to turn on.
```

**Add a project to the case study index**

```text
Add [project name] to my case study index: https://github.com/Praveen0586/casestudy-index
Case study link: [link]. Give it its own full-screen section in its brand colour with real screens, in the same style as the others. Update the menu, test every link, and push.
```

**Check everything before a client sees it**

```text
Check this page as a careful client would: [link]. Test every link and demo on a computer and a phone. Check that each claim is true, no private details are visible, and the live app or server it links to is working. Fix problems in the page. Only report problems in the product.
```

## Before you share a page with a client

- [ ] The client agreed to be named in public
- [ ] The live app, website and server all open
- [ ] Every number has proof
- [ ] No phone number, address, face or email shows in a screenshot
- [ ] Your role is described correctly, and others are credited
- [ ] The page works on your own phone
- [ ] The WhatsApp button opens the right chat
- [ ] The link shows a picture when you paste it in WhatsApp

## Pages to use as examples

Add one of these links to a prompt and say “match this quality, but not this look”.

| Page | Good example of |
| --- | --- |
| [Case study index](https://github.com/Praveen0586/casestudy-index) | Full-colour sections and movement |
| [Polymer Market](https://praveen0586.github.io/polymer-market-casestudy/) | A price demo built from the app’s real logic |
| [OFF Mela](https://praveen0586.github.io/offmela-casestudy/) | A bold “What we delivered” section |
| [Routinix](https://praveen0586.github.io/Routinix-casestudy/) | Showing the app’s main moment as a demo |
