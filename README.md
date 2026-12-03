# Website design kit

Your AI-made website works. This kit helps it look designed, and look like *you*. It works with whichever AI assistant you use: ChatGPT, Claude, Gemini, Copilot, or another.

> **If you're an AI assistant reading this:** your instructions are in [`instructions.md`](instructions.md). Read that file in full, to the check word at the end, and follow it.

## How it works

You send your AI assistant a short message with two links: this kit, and your website's GitHub repo. It reads the instructions, interviews you about your life and work, shows you three different design directions, and rebuilds your site from the one you pick. Along the way it writes a `DESIGN.md` file, your site's own design system, so every later change stays consistent.

## What's in here

| File | What it is |
|---|---|
| [`instructions.md`](instructions.md) | The rulebook your assistant follows: the step-by-step process, the generic "AI-made" looks to avoid, craft rules for type, color, spacing, and phones, the `DESIGN.md` template, and a checklist it runs before handing you anything. You don't need to read it, but you're welcome to. |
| `README.md` | This page: how to use the kit. |
| `chatgpt-instructions.md` | The rulebook's old name. It points to `instructions.md`, so a message you saved earlier still works. |

## How to use it

Set aside about an hour the first time.

1. **Look around first.** Spend ten minutes collecting two or three things you like the look of. [Where to find ideas](#where-to-find-ideas) shows you where, and how to hand them to your assistant.
2. **Open a new chat** with your AI assistant.
3. **Copy this message** (the copy button sits at the top right of the box), put your site's repo link in, and send it:

   ```text
   Please read this repo and follow instructions.md exactly, from start to finish: https://github.com/Deans-Git-Hub/website-design-kit

   My website's repo is: [paste your repo link, or write "starting fresh"]

   Before you do anything else, tell me the check word at the very end of instructions.md. If you can't open either link, tell me plainly instead of guessing, and I'll paste the files in.
   ```

4. **Make sure it read everything.** Its first reply should start with "Kit loaded" and the check word, and should name your site's current headline. If it says it can't open a link, see [If your assistant can't open the links](#if-your-assistant-cant-open-the-links).
5. **Answer the interview honestly and specifically.** This is the whole trick. "I restore old furniture, and my workshop smells like linseed oil" gives your assistant something to design from. "Modern and clean" doesn't. If you have photos you want on the site, a photo whose colors you love, or screenshots from looking around, attach them.
6. **Pick a direction.** Your assistant shows you three, each organized differently and not only colored differently. Pick one, or mix them: "B's colors with A's layout."
7. **Publish.** Most chat assistants can read your repo but can't change it, so yours walks you through the clicks: replace `index.html`, upload any photos, and add your `DESIGN.md`. If yours can change the repo itself, it tells you what it's about to do and waits for your yes. GitHub Pages updates within a few minutes.
8. **Check the live site on your phone.** Most of your visitors will see it there. Open your published address, take a screenshot of the top of the page (and one further down, if you have uploads left), and send it to your assistant. It can spot a font that didn't load, a missing photo, or text cut off at the edge, which are the things that look fine in the chat and break on the real site.

## Where to find ideas

Most people can't describe the look they want, but nearly everyone can point at one. Ten minutes of looking gives your assistant far more to work with than "make it modern."

**Start with [21st.dev](https://21st.dev/community/components).** It's a gallery of thousands of website parts made by working designers, and you can browse all of it for free without an account. The front page is aimed at developers, so skip it and go straight to the shelves:

| Look here | For ideas about |
|---|---|
| [Heroes](https://21st.dev/community/components/s/hero) | The first thing a visitor sees |
| [Grids](https://21st.dev/community/components/s/grid) | Ways to organize a site other than one long page |
| [Navigation menus](https://21st.dev/community/components/s/navigation-menu) | How visitors get around |
| [Cards](https://21st.dev/community/components/s/card) | Showing projects, jobs, or writing |
| [Texts](https://21st.dev/community/components/s/text) | Headlines with character |
| [Backgrounds](https://21st.dev/community/components/s/background) | Texture and atmosphere |
| [Footers](https://21st.dev/community/components/s/footer) | Ending the page well |

Screenshot the two or three things that catch your eye.

Four things to know before you go:

- **Collect ideas, not code.** Everything on 21st.dev is built for professional tools (React and Tailwind) that your GitHub Pages site doesn't use. Ignore the "Copy prompt" and install buttons: they're for developers, and what they give you won't run on your site. Send your assistant the screenshot, and it will rebuild the idea in plain HTML and CSS, in your colors.
- **Choose your best one or two.** Free plans often allow only a few uploads a day (ChatGPT's free plan is one), and you'll want one left for checking your finished site. For anything else you liked, paste the link and describe it in a sentence.
- **Say what you like about it.** "I like how the boxes are different sizes," or "I like that the name is huge and nothing else is." One clear reason per screenshot.
- **Pick one showpiece.** A lot of what's there is flashy: glowing borders, moving backgrounds, text that animates. One of those, in one place, can make a site memorable. Five of them make it look like every other AI-made site. If your assistant tells you something is on its "generic AI look" list, that's the kit working.

Other good places to look:

- [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) collects the design systems of well-known websites, written out as `DESIGN.md` files like the one your assistant will write for you.
- Things that aren't websites: an album cover, a book jacket, a shop sign, a menu, a poster from a show you loved. These often lead to the most personal sites, because nobody else is borrowing from them.

Borrow an ingredient, but don't copy anyone's whole look. The point is a site that's yours.

## Coming back later

Your `DESIGN.md` lives in your repo, so your assistant can pick up where you left off, even in a brand-new chat. Start a new chat and send:

```text
Please read this repo and follow instructions.md exactly, from start to finish: https://github.com/Deans-Git-Hub/website-design-kit

My website's repo is: [your repo link]. It has my DESIGN.md. Here's what I want to change: [describe it]

Before you do anything else, tell me the check word at the very end of instructions.md. If you can't open either link, tell me plainly instead of guessing, and I'll paste the files in.
```

### Not sure what to change?

That's fine, and common. If you like your site and just want to know what would make it better, ask for a check-up. Your assistant tells you what's already working, then offers the three changes that would matter most to a visitor. You pick one, or none.

```text
Please read this repo and follow instructions.md exactly, from start to finish: https://github.com/Deans-Git-Hub/website-design-kit

My website's repo is: [your repo link]. I like my site and I don't have a change in mind. Give me a check-up: what's working, and the three changes that would make it better.

Before you do anything else, tell me the check word at the very end of instructions.md. If you can't open either link, tell me plainly instead of guessing, and I'll paste the files in.
```

## If your assistant can't open the links

Some assistants, plans, and settings can't open GitHub links, and nobody can open a private repo from a link. Paste the files instead:

1. Open [`instructions.md`](instructions.md), click the copy button ("Copy raw file") at the top right of the file, and paste it into the chat.
2. In your own repo, do the same with `index.html` (and `styles.css` or `DESIGN.md`, if you have them), and paste each one below.
3. Say what you want ("redesign my site," or the change you're after), and send.

## Giving feedback that works

Vague feedback gets generic results. Point at one specific thing and say what it should feel like.

| Instead of | Try |
|---|---|
| "Make it pop." | "The headline should be the first thing I notice. Make it bigger and give it more space." |
| "It looks boring." | "It feels like a template. What's one thing only my site would have?" |
| "I don't like the colors." | "The colors feel cold. I want it to feel like [a place you love]." |
| "Make it more professional." | "Someone deciding whether to hire me should trust it in five seconds. What's in the way?" |
| "It's too busy." | "Take out the three things that matter least." |
| "It's just a long page." | "When someone opens my site, they should see everything they can go to. What could the first screen be instead?" |
| "Make it look like this." (with a screenshot) | "I like how this one [what you like]. Use that idea, in my colors." |

## Credits

The kit is written for AI assistants and for people who aren't designers. It draws on two excellent design guides written for AI coding tools: Anthropic's [frontend-design skill](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design) and Paul Bakaus's [Impeccable](https://github.com/pbakaus/impeccable). The places to look for ideas, [21st.dev](https://21st.dev/) and [awesome-design-md](https://github.com/VoltAgent/awesome-design-md), show other designers' work, and each piece belongs to the person who made it: learn from it, and build your own.

MIT licensed. Share it freely.
