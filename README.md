# The Documentation Pyramid

**Built for human-agentic engineering workflows.**

> A little structure is... not all you need, but sometimes helpful.  
> 
> "A place for everything - and everything in its place."

A simple and effective structure for the documentation necessary to implement a software system _well_.

The goal is to provide a place and just enough structure for a project's technical documentation that is both human and agent readable, succinct, and _actually helpful_ - the kind you need to develop a software project successfully over the long term.

The documentation you always wished you had for your software systems 😄

The Documentation Pyramid grows and improves with your codebase:

![A documentation pyramid growing as bricks are added](images/pyramid-growth.gif)

And provides a touchstone to iterate on and document the design of your app together with your agents.

> **EVEN MORE TO READ about the pyramid:** Why it works, how it fits into your planning and review workflow, and how it came to be. Read the article at [dornhardt.com/writing/the-documentation-pyramid](https://dornhardt.com/writing/the-documentation-pyramid).

## Quick Installation

Paste this to your coding agent:

```
Set up The Documentation Pyramid in this project: read and follow https://github.com/DanielDornhardt/the-documentation-pyramid/blob/main/INSTALL.md
```

> [!NOTE]
> **for Agents:**
> If you want to help your human or project to set this up, follow the instructions in
> [INSTALL.md](INSTALL.md).

**Contents**

- [What this is meant to help with](#what-this-is-meant-to-help-with)
- [Behold, the documentation pyramid](#behold-the-documentation-pyramid)
- [The layers and file layout](#the-layers-and-file-layout)
	- [How agents read it](#how-agents-read-it)
- [Installation Steps](#installation-steps)
	- [The short version](#the-short-version)
	- [Keeping the index current](#keeping-the-index-current)
- [Documentation viewer](#documentation-viewer)
- [FAQ](#faq)
- [Like and subscribe!](#like-and-subscribe-)
- [Licence and credits](#licence-and-credits)

## What this is meant to help with

This is in addition to, not a replacement for

- code-generated documentation, or
- documentation for anyone besides the engineering team, their agents and their friends.

We're talking _technical documentation_ for a software project.

Agents need to be able to derive the appropriate context for their tasks while working on a software product. And they need to be able to construct this fresh for every new session.

Humans need to be able to understand and review the architecture and the implementation of the software as it gets written by their agents, as well as a way to be able to review and understand changes to the system.

So this is where these two meet - as a well-kept, concise and helpful documentation, as part of the repository, and always representing the current state at the time of commit.

> [!NOTE]
> This could _probably_ also be used for other kinds of documentation too... If you try that, please feel free to reach out and drop us a note - can be a PR for example - on how it went and what could be improved, ok? Thank you! :) 

## Behold, the documentation pyramid

![The documentation pyramid as bricks: one L1 vision brick, two L2 architecture bricks, three L3 module bricks and four L4 operations bricks, a glossary column beside all four layers, and a wall of optional ADR bricks below](images/pyramid-bricks.webp)

<details>
<summary>The same pyramid as text</summary>

```
                                +-------------------+
                                |        L1         |
                                |      Vision       |
                      +-------------------+-------------------+
                      |        L2         |        L2         |
                      |    Tech stack     |     Data flow     |
            +-------------------+-------------------+-------------------+
            |        L3         |        L3         |        L3         |
            |     Module 1      |     Module 2      |     Module 3      |
  +-------------------+-------------------+-------------------+-------------------+
  |        L4         |        L4         |        L4         |        L4         |
  | Git & merge plans |   Running tests   |   i18n refresh    | New server setup  |
  +-------------------+-------------------+-------------------+-------------------+

                   ADRs: one decision per brick, laid side by side
+-------------+-------------+-------------+-------------+-------------+-------------+
|    ADR 1    |    ADR 2    |    ADR 3    |    ADR 4    |    ADR 5    |    ADR 6    |
+------+-------------+-------------+-------------+-------------+-------------+------+
|      |    ADR 7    |    ADR 8    |    ADR 9    |   ADR 10    |   ADR 11    |      |
+------+-------------+-------------+-------------+-------------+-------------+------+

```

</details>

>Egyptian pyramid seal of approval:
>
> ![Egyptian pyramid seal of approval](images/img.png)
>
> "I am Egyptian and I approve this pyramid scheme."
> (Picture used with permission of the ~~pharao~~ friend in the costume.)

## The layers and file layout

Docs follow a wavelet model — progressive refinement like image compression.

- **L1** (`L1-vision.md`) — Blurry but complete. Business context, product strategy. Read first for any product decision. Only one document. Tip of the pyramid.
- **L2** (`L2-architecture.md`) — CTO whiteboard. Tech stack, subsystems, data flow. Read, as applicable, before implementation work.
- **L3** (`L3-modules.md`) — Module deep dives. How each technical piece works. Read when working in a specific module.
- **L4** (`L4-operations.md`) — Operations. Git workflow, testing, dev setup, deployment, debugging. Read when you need process guidance.
- **Glossary** (optional) — Domain language, as a `## Glossary` section in L2. Cross-cutting: should probably be read by all agents.
- **ADRs** — Historical decision records. Read when asking "why not X?"

Each layer is one or more files, containing one or more individual "documents". Documents are the individual chapters of documentation in our Pyramid documentation structure.

> [!NOTE]
> We start each layer as a single markdown file so it's easier for humans to read instead of having to browse a bunch of individual tiny files. Once individual pieces of the documentation grow big enough to warrant their own file (> 100 lines) they move to the layer's folder as a single markdown file (`L3-modules/<name>.md`).

Each layer is independently useful. No layer requires a lower layer to make sense.

### How agents read it

The planner, or the agent itself, decides which parts of the documentation, in what detail, help with the current task.

**The basic algorithm for the agents:**
> **Choose at least one document from each layer from Layer 1 to Layer 3** before working with the code.
> Choose as many additional documents from L1 - L4 as you deem useful for the task at hand.

This way, the agents will:

- always pick the Layer 1 vision, which teaches them things like - the project name, a short description, and the general goals of the application.
- choose one or more documents from each layer below.

Each layer down the pyramid reveals additional details and practical scripts necessary to work effectively on the project.

Agents will always see the big picture and goal of the company or project, and they'll always receive a concise routing table of all the available documentation from the index.md file, with one line per module.

## Installation Steps

**The documentation pyramid works best when it is integrated into your existing agentic workflow.**

I chose a very basic instruction-based installation method on purpose.

Because I feel this is more about the idea and a good initial structure to start from. But from then on, you should make it your own for your own project.

See what works for you and change it, adapt it to your workflows as you see fit. The agents are really good at helping you with this. Ideas for extra layers (ADRs, story files) are in the [article](https://dornhardt.com/writing/the-documentation-pyramid).

So our install instructions are almost all prose and a few example files, with one or two additional helper tools and scripts for your agents to import this into your own project and make it your own.

Everything for your agent to help you set up your Documentation Pyramid is prepared in our `INSTALL.md` file.

**But** if you want to understand what will be installed into your system, you can either read the full [INSTALL.md](INSTALL.md) file yourself or read the simplified steps below for a tl;dr of what's going to happen:

### The short version

1. Create a docs directory: `docs/`, or `dev-docs/` if `docs/` is taken.
2. Copy the templates from `references/` into it, plus the refresh tool (`tools/`, next to the docs folder, not inside it) and skill, and adapt them to your project.
3. Import `docs/index.md` from your `AGENTS.md` / `CLAUDE.md`.
4. Add "read before / update after" steps to your planning and story workflow.
5. Fill it from the code and from your existing docs. Greenfield? Start small, it fills up as you go.
6. Decide whether you'd like to have a fancy viewer for your Documentation Pyramid. If so, pull from or point your agent at [the viewer](https://github.com/DanielDornhardt/the-documentation-pyramid-viewer) and let 'er rip.

The full, step-by-step instructions (written for agents, fine for humans too) are in **[INSTALL.md](INSTALL.md)**.

### Keeping the index current

The routing table in `index.md` is generated: `tools/refresh-pyramid.js` (one file, Node 20.11 or later, no dependencies) regenerates the marker blocks from the documents and reports problems with the fix for each (one home per module, no folder indexes, bylines of at most 100 characters, sections over 100 lines). It never edits a document; agents fix what it reports by hand. Agents run it once when their doc edits are finished. The skill in `skills/refresh-pyramid/` helps them when the report is long. An optional second skill, `skills/code-module-deep-dive/`, digs into the code of one module and returns findings in a file (design ideas, principles, traps, wrong claims in the docs) for a technical writer to integrate. See [INSTALL.md](INSTALL.md).

## Documentation viewer

The [Documentation Pyramid Viewer](https://github.com/DanielDornhardt/the-documentation-pyramid-viewer) is a small, dependency-free viewer for a pyramid. It shows your documents in two variants:

- A pyramid view: the layers as a picture of bricks (for the kicks!),
- As a more traditional tree-style browser.

And it can also export them as HTML and markdown.
A light and a dark style are included - apply your own project's components and style for taste!

<img src="images/viewer-pyramid-metal.png" alt="The Lua sample pyramid in the viewer, metal skin" width="335"> <img src="images/viewer-pyramid-light.png" alt="A sample pyramid in the viewer, light skin" width="346">

Two finished examples are in [`samples/`](samples/README.md) (I've run an [included brownfield analysis step](./skills/code-module-deep-dive/SKILL.md) on the Lua interpreter and a recent NetHack commit (best game ever?!)), ready to open in the viewer.

They were written in a single session from one snapshot of each project; a pyramid that grows with your project should end up richer.

**Live demos**, with a skin switcher: [NetHack](https://dornhardt.com/pyramid/nethack/) and [Lua](https://dornhardt.com/pyramid/lua/).

## FAQ

**Q: Does it measurably help? What about evals?**

A: I tried, with small runs on [SlopCodeBench](https://www.scbench.ai/). On small projects the Pyramid cost 18 to 83 percent more and made no consistent difference to correctness; the code eroded a little less with it every time. Too few runs to call it a result. Where it pays off is the long haul: bigger projects, many sessions. The full answer is in the [article](https://dornhardt.com/writing/the-documentation-pyramid#what-about-evals).

**Q: Is this cake?**

A: No.

![Pyramid Layer Cake](images/pyramid-final-4.jpg)

More background is in the [article](https://dornhardt.com/writing/the-documentation-pyramid).

## Like and subscribe! :)

If you like The Documentation Pyramid and you feel that it helps (or will help) with your projects, I'd be very happy if you would share this with other people you like and if you'd like to star this repo, that'd make me very happy too.

## Licence and credits

MIT, see [LICENSE](LICENSE). The sample pyramids in `samples/` describe Lua (MIT) and NetHack (NetHack General Public License); they hold descriptions, short quoted comments and diagrams, no copied source files. See [samples/README.md](samples/README.md).

If you use the documentation pyramid in your own project, your own docs, an article or your own shopfront material, please link back to this repository. This is a request, not a condition of the licence. A line like this is plenty: "Built with the Documentation Pyramid (https://github.com/DanielDornhardt/the-documentation-pyramid)".

Made by [Daniel Dornhardt](https://dornhardt.com). The viewer lives in [the-documentation-pyramid-viewer](https://github.com/DanielDornhardt/the-documentation-pyramid-viewer).
