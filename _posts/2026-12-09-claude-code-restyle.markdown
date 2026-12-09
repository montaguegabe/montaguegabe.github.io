---
layout: post
title:  "Claude Code without the terminal look: rendering the CLI in a browser and restyling it with CSS"
date:   2026-12-09 03:26:24 +0000
---

I spend hours, sometimes days, staring at the Claude Code CLI, and I think it's ugly: everything is in the same monospace font at the same size, and tables are drawn out of box characters. The obvious fix is to switch to the desktop app, but I don't want to, for fear of not getting Anthropic's latest features.

So I found (well, made) a middle ground. [claude-code-restyle](https://github.com/montaguegabe/claude-code-restyle) renders the CLI's interface as HTML that you can style with CSS. It's still the CLI: it runs the Claude Code you already have installed, the terminal keeps working next to it, and you can type and click in either. Basically the Claude Code TUI already uses a variant of React, and it's possible to swap the renderer through an environment variable without modifying the binary.

<a href="/assets/claude-code-restyle/terminal-and-browser.png"><img src="/assets/claude-code-restyle/terminal-and-browser.png" alt="Two windows showing the same Claude Code session. On the left, the terminal: monospace text and a table drawn with box characters. On the right, the browser page: a message bubble, a tool call in a card, a real HTML table and a code block."></a>

*The same recorded session in the terminal (left) and in the browser (right).*

If you want to try it:

```sh
npx claude-code-restyle
```

There's also a [demo](https://claude-code-restyle.gabemontague.com/) on the project site that replays a recorded session and lets you switch between a few looks. The rest of this post is about how it works under the hood. If you'd rather watch than read, this video goes through the same thing in about three minutes:

<video controls preload="none" poster="/assets/claude-code-restyle/explainer-poster.webp" style="width: 100%; height: auto">
  <source src="https://claude-code-restyle.gabemontague.com/media/claude-code-restyle-explainer.mp4" type="video/mp4">
</video>

## How it works

Claude Code's interface is a React app. It gets drawn to the terminal by a fork of [Ink](https://github.com/vadimdemedes/ink), which is a React renderer for terminals. React doesn't really care what it's rendering to: it calls a handful of functions like "create a node" or "insert this node under that parent" on an object called the host config, and the host config does the actual drawing. So if you can listen in on those calls, you can draw the same tree somewhere else.

Getting at those calls takes some work. Claude Code ships as a Bun standalone executable, and the renderer is minified and bundled somewhere among roughly 3,000 embedded JavaScript chunks, so you can't just swap out a module by name. It works anyway because of three things:

1. The executable respects `BUN_OPTIONS`, so passing `--preload hook.js` gets my script running inside the process before the CLI starts.
2. The embedded chunks can be read from inside the process (they show up under `/$bunfs/root/`).
3. Bun's resolver plugins get to see the dynamic `import()` and `require()` calls made by the embedded code, although not the static imports between chunks.

So all the launcher has to do is this:

```sh
BUN_OPTIONS="--preload hook.js" claude
```

From there `hook.js` looks for the renderer chunk by searching for `getRootHostContext`, which is a key in the host config. Minification renames variables but not object keys, so it's still findable. Since static imports can't be intercepted (the third point above), patching only that chunk isn't enough. The hook ends up writing patched copies of the renderer chunk and of every chunk that imports it, about 340 files or 11 MB, into a cache folder, and then a resolver plugin points the CLI's dynamic imports at the copies. This only has to happen once per Claude Code version. The executable on disk is never modified, and plain `claude` still runs normally.

The actual patch is tiny. It wraps the host config so that every call still goes to the terminal renderer but also gets recorded as an "op" (create, insert, remove, props, text, hidden). There's a second small patch that reports where the text cursor is, since the app tells the renderer about the cursor separately from the tree.

The ops get sent over a local WebSocket to the page. Here's what the beginning of a prompt being typed looks like:

```js
{ "op": "create", "id": 110, "type": "#text", "text": "R " }
{ "op": "insert", "parent": 111, "child": 110, "before": null }
{ "op": "text", "id": 110, "text": "Run hello.py with python3. Then list its functions " }
```

The page then builds the same tree out of HTML elements. `ink-box` turns into a flexbox `div`, `ink-text` into a block of text, `ink-virtual-text` into a `span`, and terminal borders into CSS borders.

Input goes in the other direction. Whatever you do in the page gets converted to the bytes a terminal would have sent (Enter is `\r`, Shift+Tab is `\x1b[Z`, a paste gets wrapped in `\x1b[200~` and `\x1b[201~`) and pushed into `process.stdin`, so Claude Code's own input handling takes it from there.

## The document view

My first version mirrored the fullscreen terminal app cell for cell. That worked, but you couldn't restyle much, because the fullscreen app thinks in character cells for a lot of things: where a click landed, how far something is scrolled, how tall each message is (it only mounts the visible ones) and how tall the screen is. As soon as you add some padding to a message, all of those are off.

That mode is still available with `--ui-grid`, but the default now is a document view that avoids the grid as much as possible:

- Fullscreen is turned off by setting `CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN=1`. Without it the app keeps the whole transcript in the tree as a plain column, with no scroll boxes or virtualization, so the page can scroll like a normal web page. The prompt stays pinned at the bottom with `position: sticky`.
- Sections get labelled. The host tree is only boxes and text, but the React components above each node have props that say what they are. The hook reads those off the fiber it gets in `createInstance` and tags the element with `data-kind` (user, assistant, system), `data-part` (text, tool_use, tool_result, thinking), `data-tool` and `data-md`. It goes by prop names because those survive minification and component names don't.
- A markdown table comes through as box-drawing text padded out for a fixed number of columns, and the page parses that back into an actual `<table>`.
- Menus align their columns by padding with spaces, which only works in monospace. The page splits that kind of text at each run of spaces and sizes the gap so the next column starts where the app intended, kind of like a tab stop. That way the slash menu and `/model` can be in a proportional font and still line up.

## Theming

The theme is a CSS file at `~/.claude-restyle/theme.css`, and open pages restyle as soon as you save it. All the colours the app uses go through custom properties, so for example Claude Code's orange, `rgb(215,119,87)`, can be changed by setting `--c-215-119-87`. The "Blue serif" look in the demo is just this on top of the bundled theme:

```css
:root[data-mode] {
  --accent: #2f6db5; --bg: #f1f5fa; --fg: #17212f;
  --line: #c6d4e5; --c-240-240-240: #d9e6f6;
  --ui: "Iowan Old Style", Palatino, Georgia, serif;
}
```

The "Green screen" look is 27 lines, mostly colours, plus a few rules that use the section tags:

```css
[data-kind="user"][data-part="text"] [data-bg] {
  border: 1px dashed var(--accent); color: var(--accent);
}
.md-table th {
  text-transform: uppercase; letter-spacing: 0.1em; color: var(--accent);
}
```

<a href="/assets/claude-code-restyle/two-looks.png"><img src="/assets/claude-code-restyle/two-looks.png" alt="The same session in two looks: on the left, blue accents with serif type on a pale background; on the right, green monospace text on black with dashed borders."></a>

*Blue serif and Green screen in the demo.*

You can also ask Claude Code to edit the theme file for you, with something like "Edit ~/.claude-restyle/theme.css. Make the accent blue and set the replies in a serif." Then you get to watch it restyle the page it's running in, which is probably my favourite thing about the project.

## Security

Since the page is basically a keyboard into your Claude Code session, with whatever permissions that session has, I tried to be careful here. The server only listens on `127.0.0.1` and only talks to its own page: requests with another site's `Origin`, a different `Host`, or a proxy's forwarding headers get refused. If you want to use it from another device, you have to put a tunnel you trust in front of it and pass the host name with `--ui-host`, and then every request also needs a secret token.

## Limitations

The whole thing depends on Claude Code internals (the shape of the host config, a few node field names, the prop names behind the section tags), so a Claude Code update can break it. If an update moves what the hook patches, `claude-restyle` tells you and starts plain `claude`, and you'll have to wait for me to ship a fix. If an update only renames props, things still get drawn but lose their section tags.

I've only really used it on macOS. On Linux I checked that it starts up and draws the first screens (Debian, arm64), and Windows isn't supported yet. Also, in the document view old messages never get unmounted, so a very long session means a very large page.

This is an unofficial project and isn't affiliated with or endorsed by Anthropic.

## Links

- Code (MIT): [github.com/montaguegabe/claude-code-restyle](https://github.com/montaguegabe/claude-code-restyle)
- Demo: [claude-code-restyle.gabemontague.com](https://claude-code-restyle.gabemontague.com/)
- Docs: [claude-code-restyle.gabemontague.com/docs](https://claude-code-restyle.gabemontague.com/docs/)
- Package: [claude-code-restyle on npm](https://www.npmjs.com/package/claude-code-restyle)
- My post about it on X: [x.com/montague_gabe](https://x.com/montague_gabe/status/2130457618292367769)

Please star it on GitHub if you find it useful.
