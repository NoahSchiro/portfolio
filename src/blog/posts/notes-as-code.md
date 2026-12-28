---
title: Notes as Code
date: 2026-12-28
---

*I am a developer and very computer literate. This note-taking system assumes a
similar reader.*

Note-taking is effectively an information storage and retrieval problem. Any given
note should have one obvious "home," and I should be able to access that note very
quickly without having to hunt around. This has been a problem for humans since
we began writing; however, in recent years we have gotten closer to an ideal system:
the internet.

The internet has been (reasonably) successful in organizing virtually all human
knowledge. I want my notes to copy these ideas and exhibit the same level of
extensibility and flexibility that the internet does.

## What makes the internet work?

The internet solves the information retrieval problem through four methods:
1. **Arbitrary data**: The internet allows any data type: text, images, audio,
video. Crucially, it allows arbitrary **code** to manipulate and combine this
data in interesting ways.
1. **Search**: An excellent search engine is the beating heart of the internet.
There is no feasible way to sift through all human knowledge. This is only
tractable through a search engine.
1. **Loose taxonomy**: Hierarchy is not the primary organizing principle[^internet_has_hierarchy].
Ideas and concepts are multi-dimensional and can relate to each other in many
different ways. Because of this, it's essentially [impossible](https://en.wikipedia.org/wiki/Everything_Is_Miscellaneous)
to organize these ideas in any explicit hierarchy or taxonomy (though humans
have tried... See the [Dewey Decimal System](https://en.wikipedia.org/wiki/Dewey_Decimal_Classification)).
Taxonomies enforce relationships between concepts that may not be useful for your
particular set of notes, and more importantly, sever the possibility of a
clear connection between ideas which are far apart on the hierarchical tree.
1. **Linking**: Hyperlinks are largely the solution to the taxonomy problem.
Hierarchies (inappropriately) treat information like a [tree](https://en.wikipedia.org/wiki/Tree_(abstract_data_type));
linking (appropriately) treats it like a [directed graph](https://en.wikipedia.org/wiki/Directed_graph)[^trees_are_graphs].
Embedding links *within* the context of a sentence tells you much more
information about how two concepts are related.

![Notes as a 'tree' vs notes as a 'graph'](/blog/notes_as_code/tree_graph.png)

We want all four of these qualities in our notes system: good search, loose
hierarchy, linking, and flexible data.

## Why existing tools fall short

Many modern note-taking apps incorporate some of these ideas, but virtually all
solutions I've seen fall down when you try to include esoteric data. Some common
pitfalls I see in note-taking apps:

1. Anything that *forces* my data to be on someone's cloud infrastructure fails
to meet my standards immediately.
    1. The cloud exists for a reason: It's nice to be able to sync your notes
    across devices, back up your data, and work with a team. So *optional* cloud
    is fine. Letting me host my own data is even better.
1. Any form of vendor lock-in is an immediate fail.
    1. Proprietary data formats are vendor lock-in (`.docx`, `.xlsx`, etc.) 
    1. Just because an app has an export button, that doesn't make it *good* or
    useful.
1. I always run into some kind of limitation which forces me to use another
tool. I don't know of any app that lets me keep a research paper, my comments on it,
and a presentation on that paper side by side with the ability to view and edit.
Because no one app can handle all that, you need to split them across different
apps. What is the point of a note-taking app if it doesn't let me work with
*all* my notes and scatters information? I want this system to be the central hub
of information for my life, and there are many benefits to it all existing within
the same ecosystem.

## My solution for notes

### Arbitrary data

Your notes should just be thought of as directories and files on a hard drive[^always_true].
No app. Importantly, though, we want **plain-text, non-proprietary data formats**,
because it has so many benefits:

- Open formats mean there is an ocean of tools, renderers, and editors that you
can pick from. You can swap between them whenever you want.
- Plain text is trackable in git.
- Plain text is easily read, manipulated, and written by machines.
- Plain text isn't a panacea; there are some data types that legitimately need to
be binary data (images, databases, PDFs, etc.) Plain text is a *preference* and not
a rule. 

### Search

Good search is absolutely crucial, but I don't think we often reflect on what makes
search *good*.

1. It needs to be fast. The point is to reduce latency in information retrieval.
With a small corpus of notes, this is fairly easy to achieve, but prepare for
this to scale well.
1. It needs to be forgiving. People will rarely type in an exact phrase that also
exists in the document they want.
1. It needs to cover everything, searching file paths and contents. This is the
hardest part because we want to include arbitrary data in our notes system.
Realistically, decide what is worth it and what isn't. If you are primarily working
with plain-text notes, your solution can be pretty simple. If there is need for lots
of videos or audio, your search engine should match that.

See the appendix for tool suggestions.

### Loose taxonomy

The internet has a hierarchy called the [domain name hierarchy](https://en.wikipedia.org/wiki/Domain_Name_System).
With [>1.3 billion](https://www.hostinger.com/ng/tutorials/?p=138519) websites,
it's just not very practical to keep them all in one list, so we need some way to
organize them. Most of the top-level domains (~1100 of the ~1400; `.com`, `.org`,
`.net`) are so-called 'generic' categories. So the taxonomy is very loose when the
majority of your categories are just catch-all buckets.

Rejecting hierarchy as the organizing principle doesn't mean rejecting it altogether.
A hierarchy is a poor way to express how ideas *relate*, but it's a perfectly good
way to give each note a single, predictable address. This is what the internet
does: DNS gives every site a stable name, but almost no one finds anything by navigating
through DNS servers. **Search and links** do the finding. Our notes use the same
split: we will use a taxonomy (in the form of a folder structure) to tell you where
a note lives, and search and links tell you what it means and what it connects to.
If the taxonomy is shallow, coarse, and lightweight, we can get away with using it.

To emulate DNS, we are going to use something like a "brew your own" decimal
system. My favorite one is the [Johnny Decimal System](https://web.archive.org/web/20250731010329/https://johnnydecimal.com/).
In short, it is the Dewey Decimal System except you pick what categories
you want. This lets users customize their notes to their specific domain.
For example, a university student presumably wants a different structure compared
to a law firm or a small business. A nice feature of this system is that it has
a shallow hierarchy by design. You can't nest folders much more than 2-3 levels.
This is by design: do not rely on folders to declare the category of content.

While you can't rely on a file path to find your files, try to name your folders
and files sensibly. A reader should have a good hunch about the contents just from
the file path. Good folder and file names can also help your search engine.

### Linking

It is easy to overlink and underlink. Some rules of thumb:

- Typically it makes sense to first write the note out *and then* add the links.
- Link to *concepts* instead of anything that keyword-matches.
- Only link on the first mention of the concept.
- Use links in the context of a sentence instead of a bare link with no
surrounding context.
- Do your best to have 1-2 **meaningful** incoming and outgoing links to
every non-trivial note, otherwise the new note is not connected to your broader
base of knowledge. Consider how the new note relates to existing concepts and how
old notes might benefit from referring to the new note.

### Syncing

Those are the four internet attributes covered, but one practical consideration
remains for notes in particular: how do we back up our data, share with others,
and keep snapshots / history?

I solve these problems with [git](https://git-scm.com/learn). At first, the idea
of tracking notes in git seems a little strange, but consider that code and notes
are both just data. As such, all of the reasons why we might want git to track
software also apply here.

Git is the best collaboration methodology in the world. It can scale to [20k+
contributors](https://github.com/torvalds/linux) working on a project in parallel.
Can Docs or Word[^live_editing]? Can Confluence or OneNote?

Besides just collaboration, git will give you a backup of your data, easy rollbacks,
versioning, cross-device access, seamless offline access, and it will tell you who
wrote what and when.

#### Extensions to git

If you need to have some large binary data in your notes (audio, video, databases,
etc.), consider pairing git with [dvc](https://dvc.org/).

Suppose you are in an organization with many different teams handling sensitive
information and you want to silo information in some way. You can use
[submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) to segment who
can read and write what areas of the notes. Give the appropriate teams access to
the appropriate submodules and then they can only see that section while all the
notes still live under the same overarching notes directory.

While [people](https://github.com/) will host your notes for *free*, it is also
possible to [host them yourself](https://about.gitea.com/products/gitea/) if you
want maximum privacy.

## What my system enables

This is a wonderfully expressive and flexible system. I can arbitrarily add tools
and data formats on top of this. I can actually *build my own tools* to work with
this. A good example of this is the search engine I use, which I built
myself[^search_engine_build]. We can make even cleverer tools, though. Here is a
brief exploration of some weird and wonderful things you can do in this system:

1. I use SQLite to track restaurants I've been to and ones I want to go to.
Is it overpowered? Yup. But it makes it really easy to search for a place to eat
when you have a particular craving, budget, etc.
1. Want voice dictation? You can use [a transcription engine](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)
to run on a keybinding and dump text into whatever file you want. Voice dictation
is such a commonly sought-after input medium that someone probably already built
a plugin for your editor.
1. Do you like RSS feeds? You could write a program to download the content into
your notes folder automatically.
1. Set up a program to give you daily texts/emails of what has changed recently
in your notes, or set alerts on files that you care about.
1. Because we are using git, you could tack on continuous integration that does
[spell checking](https://github.com/crate-ci/typos), checking that your markdown is
[formatted correctly](https://github.com/DavidAnson/markdownlint-cli2), your typst
[documents compile](https://github.com/marketplace/actions/setup-typst), and so on.
1. Suppose that your notes system is an employee handbook or a professor's course
notes, or serves any scenario where many people will need to read your content.
Using [mdbook](https://rust-lang.github.io/mdBook/) as your markdown renderer,
you could set up continuous deployment that publishes your notes to your users on
every update!

## Worked example

You're a developer, and a paper on a new approach to rate limiting has caught your
eye. You think it might be applicable to your company's API gateway. You make a
folder for it in the company notes repo, next to the other gateway notes:

```text
notes/
├── book.toml
└── src/
    ├── SUMMARY.md
    └── 20-29-engineering/
        └── 21-api-gateway/
            ├── 21.03-current-rate-limiter.md
            └── 21.07-adaptive-rate-limiting/
                ├── notes.md             # your notes on the paper
                ├── paper.pdf            # the paper itself
                ├── request-flow.canvas  # your sketch of the design
                └── slides.md            # your talk for the team
```

The paper, your notes, your diagram and your presentation live side by side. You
can use whatever tools you want to edit and view these files. There's no exporting,
uploading or switching between apps.

Before getting too far, you wonder whether anyone has looked into this before, so
you run a search:

```console
$ rg -i "rate limit" src/
src/20-29-engineering/21-api-gateway/21.03-current-rate-limiter.md
3:Our rate limiter counts requests in fixed windows.
9:A rate limit can be exceeded by bursts at a window boundary.
```

`git blame` and `git log` can tell you that a teammate wrote this last year. A client
can use its full allowance at the end of one window and again at the start of the
next, which is the problem the paper addresses. So you link to your current
design:

```markdown
This approach could fix the [bursts our current limiter lets through](../21.03-current-rate-limiter.md),
at the cost of tracking more state per client.
```

You also add a link from the old note back to yours. The next person who reads
about the problem will find a possible solution.

When you're ready to share, you write `slides.md` with Marp. You present and your
colleagues agree it's a good idea, but not a current priority. It sits in the
backlog.

You open a pull request and CI spins up to check:

- [typos](https://github.com/crate-ci/typos) catches spelling mistakes.
- [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) catches formatting problems.
- [lychee](https://github.com/lycheeverse/lychee-action) catches broken links.

A colleague then reviews the pull request and points out that your summary
overstates one of the paper's results. You correct it, they approve, and you
merge.

Merging triggers a deployment. [mdbook](https://rust-lang.github.io/mdBook/) builds
the notes into an internal website, Marp turns your slides into a web page, and
it's published so everyone can read them. Since mdbook is also searchable, no one
needs to clone the repo or touch an editor to look around.

A few months later, a new engineer you've never worked with is investigating complaints
about traffic spikes. They search the internal site for "burst" and land on your
write-up. From there they can read the paper, look through your slides and follow
the link to the current limiter.

They create an issue with a link to your page. They add a link from your notes to
the issue, so future readers can see what happened next. The new engineer codes
up a solution and it gets merged. Using your old notes, your presentation, and the
paper, they update the notes to reflect the new way the API gateway works.

This scenario sounds utopian. The proper documentation of a system is so important
for engineers to be able to hack on it. Personally, I have *never* had anything
like this happen in my professional career. Information is often hopelessly
scattered, siloed, unsearchable, and not compatible with other areas where information
is held. It doesn't need to be this way.

## Concluding thoughts

There are limitations to this idea. The biggest one is that there aren't any
great solutions for git on mobile. There are [some solutions](https://play.google.com/store/apps/details?id=com.viscouspot.gitsync&hl=en_US),
but nothing that feels clean.

This is also a DIY system that requires discipline to maintain and assumes high
computer literacy. But if you actually deeply care about organizing knowledge
in a way that is useful and accessible to you, the investment is worth it.

This system is free to run but not free in terms of your time; no note system is
free in your time. My experience (from seeing the documentation of projects,
employee handbooks, and other notes) is that the quality and usefulness of a set
of notes are strongly correlated with how much thought and effort go into
writing things that are useful and organizing them thoughtfully.

In exchange for your time and effort, you get notes that belong to you, a flexible
and extensible structure, and native integration with some of the best software
tools in the world.

## Appendix A: Implementation guidance

### Core principles

- Your notes are just files on a hard drive. You can use any open format, but make
sure it is the right tool for the job.
- Organize these files with some lightweight taxonomy; my preference is the
[Johnny Decimal System](https://web.archive.org/web/20250731010329/https://johnnydecimal.com/).
    - Directory and file names should be sensible enough that you know
    what is in the file from the file path, but don't rely on that as a means of
    finding your files.
- Track your notes in git to handle collaboration, backups, rollbacks, and
cross-device access.
- Use links extensively, but don't go [overboard](#linking).
- Find a search engine that works for you.

### File format suggestions

- **Default text**: markdown.
  - Suggested renderer: [mdbook](https://rust-lang.github.io/mdBook/) and a
  [neovim extension](https://github.com/iamcco/markdown-preview.nvim).
  - Editor: same editor as your code.
- **Serious formatting jobs (research papers, forms, etc.)**: [typst](https://typst.app/)
  - Historically, people used [LaTeX](https://en.wikipedia.org/wiki/LaTeX), but
  it's pretty outdated in 2026. I would use this basically only if it is a
  submission requirement (e.g. submitting a [NeurIPS
  paper](https://neurips.cc/Conferences/2015/PaperInformation/AuthorSubmissionInstructions)).
  - Renderer: built in.
  - Editor: same editor as your code.
- **Default image**: PNG (good compression and lossless).
  - SVG is great for vector graphics and tracks better in git.
- **Presentations**: Surprisingly, also [typst](https://typst.app/) or even markdown
if you combine it with the right tools.
  - Renderer: built in for typst. For markdown, use [marp](https://marp.app/).
- **Visual Canvas & Whiteboarding**: [JSON Canvas](https://jsoncanvas.org/).
  - Editors and renderers include [charkoal](https://charkoal.dev/) and
  [Canvim](https://github.com/pothos-dev/canvim/).
  - [Mermaid](https://mermaid.js.org/) is a different tool if you don't want to work
  with JSON Canvas. If you are using `mdbook` to render, then Mermaid graphics will
  render with a [plugin](https://github.com/badboy/mdbook-mermaid).
- More complex datasets depends on the complexity and use case. These are just ideas,
but as long as you are following the principle of using plain-text, open formats
and it makes sense for your particular use case, you'll be fine.
  - Default tabular: CSV
  - More complex than CSV but not relational: Parquet
  - Relational data: SQLite
  - Key-value store: LMDB
  - 3D modeling: STL
  - Geographic data: GeoJSON

### Search engine suggestions

**CLI**:
- [ripgrep](https://github.com/burntsushi/ripgrep) and [ripgrep-all](https://github.com/phiresky/ripgrep-all).
- [ugrep](https://github.com/Genivia/ugrep) is like `ripgrep` with a TUI.
- [zk](https://github.com/zk-org/zk) does many note-taking related things but
includes search.
- [fzf](https://github.com/junegunn/fzf) for fuzzy finding the search results of
the above tools.
- [television](https://github.com/alexpasmantier/television) basically combines
`ripgrep` and fuzzy finding in a TUI.
- Build a custom alias with combining these tools `fzf` / `awk` (I use this).
- For images, you can look at [rclip](https://github.com/yurijmikhalevich/rclip).
- You can also transcribe audio and video and keep the text side by side with the
file. If you take this approach you'll probably want timestamps in the transcription
as well so you can easily relate the search result to the exact location in the
audio file.
- [srxy](https://pypi.org/project/srxy/) aims to cover everything: text, images,
video, audio.

**Editor**:
- `neovim` + [Telescope](https://github.com/nvim-telescope/telescope.nvim)
(I use this)
- VS Code + [Foam](https://foam.md/).
- Emacs + `consult-ripgrep` or `deadgrep`

**Graphical**:
- I don't generally recommend this route.
- If you must, [recoll](https://www.recoll.org/).


[^internet_has_hierarchy]: The internet does have a hierarchy; we will return to
this in a moment...
[^trees_are_graphs]: Yeah, I know a tree is a directed graph, but the difference
is that trees are definitionally weakly connected and have no cycles. That is
exactly the point I am making: trees weakly connect ideas.
[^search_engine_build]: 'Built' is a bit of a strong word. It's a bash alias that
pipes together some existing tools. It's a pretty nifty trick, crazy fast,
and works pretty well as a search engine.
[^always_true]: This is universally the case, but apps try to obfuscate this.
[^live_editing]: You might object that git can't do live editing, which seems
useful during incidents and meetings. I'd rather coordinate in a group chat and
have people keep their own notes. After the event, we merge people's versions of
events into the record, resolving conflicts and redundancy as we go. The chat
history is always there if anyone needs to check it.
