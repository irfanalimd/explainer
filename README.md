<h1 align="center">Explainer</h1>

<p align="center"><b>See a computer-science idea run. Then rewind it, break it, and try it yourself.</b></p>

<p align="center">A Claude Code skill. <code>/explainer &lt;concept&gt;</code> writes a small, real simulation of the idea,<br>has a team of agents teach it and test the teaching, and hands you one HTML page.</p>

<p align="center">
  <a href="https://sites.irfanali.me/p/learning/linked-list.html"><b>Live demo</b></a>
  &nbsp;·&nbsp;
  <a href="#install"><b>Install</b></a>
  &nbsp;·&nbsp;
  <a href="#gallery"><b>Gallery</b></a>
  &nbsp;·&nbsp;
  <a href="#how-it-works"><b>How it works</b></a>
</p>

<p align="center">
  <a href="https://sites.irfanali.me/p/learning/mapreduce-cluster.html">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.jpg">
      <img src=".github/assets/hero-light.jpg" width="880" alt="MapReduce in its 'One word is very common' scenario. Three reading machines and three counting machines sit on glass plinths. A slip for the status code 500 glides along a lit trace towards reduce 2, tagged hash(500) % 3 = 2. Reduce 0 already holds eight slips, almost all of them 200. The panel on the right explains that one code fills most of the log, so one machine receives most of the slips; the dock reads 14 words read, 56 B sent between machines, and a busiest-counter load of 3.0×.">
    </picture>
  </a>
</p>

<p align="center"><sub>MapReduce, "One word is very common." Every slip, byte, and count on screen comes from the run.</sub></p>

<br>

## Why this exists

Imagine explaining how a post office sorts mail by sketching boxes and arrows on a napkin. You can draw an arrow to the wrong bin, or drop a sack of letters, and the napkin will never complain. Most diagrams of distributed systems, operating systems, and algorithms work like that napkin. They are static pictures, so a quiet mistake can sit on the page without anyone catching it.

Explainer builds the machine instead, at small scale. MapReduce really counts the words. Raft really holds an election and picks a leader. The memory management unit really walks the page tables. Each event in that live run becomes one step on screen, and every number you see comes directly from what the code just did. We call this **run it, don't draw it**.

Then a lesson turns that run into a story a newcomer can follow. It starts with an everyday picture you already know, runs the simple approach first so you see why it breaks, and adds one new idea per chapter. At the turning point, it pauses and asks what you think happens next.

<br>

## What a page does

<table>
  <tr>
    <td width="50%" valign="top">
      <img src=".github/assets/feature-teacher.jpg" alt="Two explain panels in the Shuffle chapter. Left, 'New to this': the goal, the chapter's about in full, the step 'the goes to reduce 0 too: the same word always gives the same hash', and a Look chip. Right, 'Expert': the about cut to one sentence with More, the step, a Why? chip, and the Go deeper well open on Cost: 'Here 85 bytes cross the network: each slip's word plus a 4-byte count.'">
      <h3>A teacher in the panel</h3>
      <p>Each step unfolds in layers: a plain sentence, why it matters, <b>Look</b> chips that light up the moving parts on stage, and <b>Go deeper</b> with the cost, edge cases, and a cited source. Pick <i>New to this</i>, <i>I know the basics</i>, or <i>Expert</i>. The facts stay the same at every level, and only the depth changes.</p>
    </td>
    <td width="50%" valign="top">
      <img src=".github/assets/feature-your-turn.jpg" alt="A wrong pick, played out. The reader sent the second 'the' to reduce 1 instead of reduce 0, so reduce 0 is tagged 'the = 2' and reduce 1 'the = 1'. The panel reads 'Your turn · Not quite: reduce 0 counts the = 2, reduce 1 counts the = 1. The text has 3.' Under 'If you thought: Spreading the slips evenly over the counters is best', it explains why neither counter can give the full count.">
      <h3>Your turn</h3>
      <p>At the key moment you make the call directly in the world, such as clicking the machine that should receive a word. A wrong pick plays out for real instead of turning red, splitting a word count in two here, while the panel names the idea that led there. Rewind and try again, then finish with a short end check.</p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <img src=".github/assets/feature-light.jpg" alt="The dark theme, close in on the shuffle: map and reduce machines stand on glass plinths, and a violet slip labelled 500 rides a glowing trace from the map side to the reduce side, leaving a trail of light and a stream of particles along the wire.">
      <h3>Data you can see</h3>
      <p>WebGPU renders machines on glass plinths, a trail of light behind each moving message, and particle streams with one particle per byte that crossed the wire. Live temporal anti-aliasing keeps edges crisp while the camera moves. Browsers without WebGPU fall back to a WebGL 2 renderer and show the same page.</p>
    </td>
    <td width="50%" valign="top">
      <img src=".github/assets/feature-scale.jpg" alt="The scale reveal: the camera has pulled back from the three-machine run into a field of 2,000 machine tiles. The label reads '2,000 machines. The paper's typical job: M = 200,000 map tasks, R = 5,000 reduce tasks. Dean & Ghemawat, OSDI 2004, §3.5. Shown at scale, simplified.'">
      <h3>The real size</h3>
      <p>When size is the point, the run ends with a powers-of-ten pull-back from the small simulation into the real system, such as the 2,000 machines from the MapReduce paper. The engine labels it as a simplified picture, and every number comes from the run or a cited source.</p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <img src=".github/assets/feature-presenter.jpg" alt="Presenter mode. Behind: the projector page with big type, a large caption ('the goes to reduce 0 too: the same word always gives the same hash') and a large dock. In front: the presenter view window with 'On screen now', 'Next step', the chapter's about, a clock and the transport.">
      <h3>Presenter mode</h3>
      <p>Press <kbd>P</kbd> to teach from a projector with big type, high contrast, and clicker keys. The presenter view opens in a second window on your laptop and shows the words for the step on screen, the next step, the answer to any open question, and a clock.</p>
    </td>
    <td width="50%" valign="top">
      <img src=".github/assets/feature-phone.jpg" alt="Three phones. MapReduce in the light theme with the chapter's 'Now' line and Look and Why? chips; the linked list inserting 42 after 12, with 42's next copying 12's; MapReduce in the dark theme with a slip in flight to reduce 2.">
      <h3>Made for every screen</h3>
      <p>Phones get their own layout with the step text under the world, an Explain sheet, and a compact dock. Pages open in the light theme and switch to dark when you press <kbd>T</kbd>. Each export is a single file that works offline from <code>file://</code>, with no server.</p>
    </td>
  </tr>
</table>

Also on every page:

- **Scenarios.** You get the normal run first, then what breaks: a machine crashes, the network splits, one word appears everywhere, or the input arrives already sorted. Switching scenarios jumps straight to the step where the stories split.
- **Directed camera.** Each chapter gets its own shots: establish the whole board, push in, show a close detail on the key step, then pull back. Drag to orbit whenever you like.
- **Exact rewind.** Drag the timeline anywhere, forward or back. The engine jumps straight to that moment instead of replaying from the start.
- **Parameters.** Change the number of machines, the input, or the seed. The simulation reruns at once.
- **Words you can look up.** The page underlines every new term. Hover or tap it to see what it means.

<br>

## Gallery

Every image is a frame of an example in [`examples/`](examples). Click one to open it live.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://sites.irfanali.me/p/learning/mapreduce-cluster.html"><img src=".github/assets/mapreduce.jpg" alt="MapReduce at the start of the shuffle, at the 'New to this' level: three reading machines hold coloured word slips, and 'the' has gone to reduce 0, tagged hash(the) % 2 = 0. The panel's entry card reads 'Now: Send each slip to one of the 2 counting machines.'"></a>
      <p><b>MapReduce</b><br><sub>A team counts the words of a library. Everything works, one machine crashes, one machine is slow, and one word is everywhere.</sub></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://sites.irfanali.me/p/learning/raft-consensus.html"><img src=".github/assets/raft.jpg" alt="Raft after the leader crashes, in the Re-election chapter: S1, the old leader, is greyed out in term 1. S5 has won term 2, and the panel says S5 hears its new entry is on 3 of 5 servers, a majority, so it commits it and the older y = 7 entry too."></a>
      <p><b>Raft</b><br><sub>A group keeps one shared notebook. Everything works, the leader crashes, and the network splits in two.</sub></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://sites.irfanali.me/p/learning/virtual-memory-page-walk.html"><img src=".github/assets/virtual-memory.jpg" alt="Virtual memory in 'The page isn't in memory': the program's address split into coloured fields, the TLB's sticky notes, the four directory levels with the last entry marked P=0, and a line from the disk. The panel says copying 4 KiB from disk slot 0x712 into a free room takes 60,000 cycles."></a>
      <p><b>Virtual memory</b><br><sub>Apartment numbers and a building directory. A new address, a recent address, a page missing from memory, and two programs using the same address.</sub></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://sites.irfanali.me/p/learning/javascript-event-loop.html"><img src=".github/assets/event-loop.jpg" alt="The JavaScript event loop: Web APIs, a task queue, a microtask queue holding 'fetched', the call stack and a console that already shows script, done, then 1, micro, then 2 and timeout. The panel says the fetch promise is ready, so fetched becomes a microtask."></a>
      <p><b>Event loop</b><br><sub>One cook with an order rail. Which task runs first, code after <code>await</code>, promises that never stop, and taking turns with <code>setTimeout</code>.</sub></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://sites.irfanali.me/p/learning/consistent-hashing-ring.html"><img src=".github/assets/consistent-hashing.jpg" alt="Consistent hashing as a server joins: keys around a hash ring, coloured by the server that owns them, beside the remainder way's five servers. The panel says 3 keys stream to db05 from db04 and the other 13 stay where they are; the dock compares 0 keys moved on the ring so far with 14 moved the remainder way."></a>
      <p><b>Consistent hashing</b><br><sub>Seats around a round table. Add a server, where the remainder way moves 14 of 16 keys while the ring moves 3, remove a server, or place many seats per server.</sub></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://sites.irfanali.me/p/learning/quicksort-partitioning.html"><img src=".github/assets/quicksort.jpg" alt="Quicksort splitting around the pivot 87, which waits in orange at the right end of the tray. 29, 79 and 65 are already on the left side; the panel says 99 is bigger than 87, so it stays where it is."></a>
      <p><b>Quicksort</b><br><sub>A line of people sorted around one chosen person. Shuffled numbers, already sorted input, and lots of repeated numbers.</sub></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://sites.irfanali.me/p/learning/b-plus-tree.html"><img src=".github/assets/btree.jpg" alt="A B+ tree doing a range scan for ids 33 to 75: the root page p3 sits above four leaf pages linked left to right. The search has walked from p5, holding 51, 61, and 75, on to p2, where 80 is past 75, so it stops."></a>
      <p><b>B+ tree</b><br><sub>A library's signposts. First without an index, then ids in any order, ids that only grow, and the top page filling up.</sub></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://sites.irfanali.me/p/learning/linked-list.html"><img src=".github/assets/linked-list.jpg" alt="The linked list in 'Arrows in the wrong order': nodes at real memory addresses. The new node 42 at 0x7f3a_5a30 now holds its own address in its next field, tagged 'points at itself', with a looping arrow. The panel explains that 12's next already held 42's address, so the copy took what was there."></a>
      <p><b>Linked list</b><br><sub>A scavenger hunt in memory. Insert in the middle, find the 5th item, and point arrows in the wrong order. The model for beginner lessons.</sub></p>
    </td>
  </tr>
</table>

<br>

## How it works

A figure has three owners. **`figure.mjs`** owns the truth: a small, deterministic simulation with the real rules, the real numbers, and the invariants that must hold at every step. **`lesson.mjs`** owns the words, keyed by step id and filled in from the run's own values. **The engine** owns everything else: layout, light, motion, camera, controls, and accessibility. Separating those three roles gives every page one shared design language, and it lets you test a figure like ordinary code.

```mermaid
flowchart LR
  F["<b>figure.mjs</b><br/>the truth: a real run"] --> T["<b>Timeline</b><br/>every step, exact"]
  L["<b>lesson.mjs</b><br/>the words, by level"] --> T
  T --> E["<b>Engine</b><br/>light, camera, HUD"]
  E --> H["<b>One HTML file</b><br/>offline, embeddable"]
```

A step in a figure is one call that carries the values the words need:

```js
s.step("{ref:m0|map 0} emits `(fox, 1)`", {
  id: "map.read",
  vars: { map: { ref: "m0", text: "map 0" }, w: { key: "fox" } },
});
```

Before anything ships, `verify` runs every scenario and every knob at its extremes, alone and all together, checks the invariants on every step, and validates the lesson and its wording. It must end with `0 failing`.

### The teacher pipeline

With the plugin installed, a figure is not done just because it runs. A team of agents plans the lesson, writes it, and hands it cold to readers who have never seen the code. A figure ships only after those readers understand it.

```mermaid
flowchart LR
  C["<b>Curriculum</b><br/>goal, misconceptions,<br/>chapter ladder"] --> S["<b>Simulation</b><br/>figure.mjs<br/>verify: 0 failing"]
  S --> W["<b>Teacher</b><br/>writes lesson.mjs"]
  W --> P["<b>Packet</b><br/>only what a reader sees,<br/>plus planted errors"]
  P --> N["<b>Two novice readers</b><br/>where did you get lost?"]
  P --> X["<b>Expert reader</b><br/>what is imprecise or wrong?"]
  N --> R["<b>Scorer</b><br/>blind rubric per chapter"]
  X --> R
  R -- "below the bar" --> W
  R -- "passes" --> D["<b>Ship</b>"]
```

- **The readers are blind.** They see only the packet containing each chapter's words and key frames, never the source, the step ids, or the history. A hook enforces this boundary.
- **Every packet has planted errors.** The novices get an undefined jargon word and the expert gets a wrong number. A report that misses its planted error does not count, and that reader runs again.
- **The scorer never knows the round or who wrote what.** A lesson passes when every chapter scores at least 4 for both novices and leaves zero open "wrong" or "misleading" findings. There are at most three revision rounds; after that, open findings come back to you instead of shipping quietly.

<br>

## Install

Pick one installation method. Both give you `/explainer`, the `/explainer:teacher` skill, and the agents that write and review each lesson.

### Claude Code plugin

This installation updates with `claude plugin update explainer`. In Claude Code, run:

```text
/plugin install explainer --marketplace irfanalimd/explainer
```

On older versions, add the marketplace first with `/plugin marketplace add irfanalimd/explainer`, then run `/plugin install explainer@irfanalimd`.

### Skills CLI or git clone

```sh
npx skills add irfanalimd/explainer -g -a claude-code
```

Or clone the repository into your skills folder:

```sh
git clone https://github.com/irfanalimd/explainer.git ~/.claude/skills/explainer
```

Do not install it both ways. If you do, Claude Code loads the plugin copy and reports the other as not loaded. Other agents installed with flags such as `-a codex` get the skill without the subagents, so the skill runs the entire pipeline itself and marks the reviews as not blind.

### Requirements and machine check

Checks and builds require Node.js 20.10 or newer, and screenshots and video require Chrome or Chromium. There is nothing to `npm install`. Viewing a generated page requires a browser with WebGPU or WebGL 2.

Check your machine before building your first figure. From the skill folder, either `~/.claude/skills/explainer` or the plugin folder, run:

```sh
node scripts/doctor.mjs
```

The script checks Node, the skill files, a writable temp folder, the `node` binary the review fence runs, and `ffmpeg`. It also finds Chrome, starts it headless, reports whether it draws with WebGPU, WebGL 2, or neither, and times one frame of MapReduce so you know how long screenshots will take. Every problem prints the fix command for your OS, and `/explainer` runs this check before writing anything.

If `node` itself is missing, install it with `brew install node@22` on macOS, `winget install OpenJS.NodeJS.LTS` on Windows, or your distribution package manager, `nvm`, or [nodejs.org](https://nodejs.org) on Linux.

<br>

## Quick start

In Claude Code, run:

```text
/explainer how Raft elects a leader, and what happens when the leader crashes
```

Claude estimates how big the figure will be and roughly how long it will take. It plans the lesson, writes and verifies the simulation, has the lesson reviewed, and hands you the HTML file. A typical figure takes 30 to 60 minutes because every check and blind review runs before you get it.

To open one of the examples right away, run this command from the skill folder:

```sh
node scripts/build.mjs examples/mapreduce/figure.mjs   # writes examples/mapreduce/mapreduce.html
```

<br>

## Making your own figure

From the skill folder, use these scripts to scaffold, check, preview, and verify a new figure:

```sh
# start from an example: figure.mjs, lesson.mjs and a README
node scripts/new.mjs my-figure --from mapreduce

# every scenario, knob extremes, invariants, the lesson and its wording
node scripts/verify.mjs my-figure/figure.mjs

# read the whole lesson as a plain script, the way a beginner would
node scripts/lesson.mjs my-figure/figure.mjs

# a live-reloading page while you work
node scripts/build.mjs my-figure/figure.mjs --serve

# the golden path: verify, build, every chapter shot (with the audit) and a report, in one command
node scripts/check.mjs my-figure/figure.mjs

# before you ship: both themes, every question, pick and end card, and the audit over every step
node scripts/check.mjs my-figure/figure.mjs --full
```

`check` prints one line per stage as it goes and exits 1 when anything fails. It writes `my-figure/check/report.html` and `report.md`, giving you one page that says whether the figure is ready. That report includes a scorecard covering correctness, teaching quality, visual checks, pacing, file size, and review scores, along with each story's chapters and watch time, every finding grouped by source, and every shot. The quick check takes a few minutes, around 5 minutes on a 4-core machine with no GPU. Running `--full` plays every teaching card live and took 75 minutes on that machine, so start it and keep working on something else.

Read the lesson before you inspect a single frame. You can find Claude's workflow in [`SKILL.md`](SKILL.md), the teaching standard in [`references/teaching.md`](references/teaching.md), the visual rules in [`DESIGN.md`](DESIGN.md), and the builder API in [`references/builder.md`](references/builder.md).

<br>

## For teachers

- **Reader levels.** *New to this*, *I know the basics*, and *Expert* change how much the panel explains and how many questions it asks, never the facts. You can pick a level on the start card, switch inside the panel, or press <kbd>L</kbd>, and the page remembers your choice.
- **Presenter mode.** Press <kbd>P</kbd>, open `?present=1`, or open Settings, then Presenting. A clicker works with <kbd>Right Arrow</kbd>, <kbd>Page Down</kbd>, and <kbd>Space</kbd>. The presenter view opens in a second window on your laptop and runs from `file://`. It warns you one step before each question so you can ask the room first, shows what each wrong answer means, displays each chapter's room prompt from `chapters[id].teach` in the lesson, and lets you jump to a chapter or switch story.
- **Share.** Open **Share** in the toolbar, or from the title card on phones, to get a link to this moment, including the story, step, optional reader level, and changed knobs. From the same menu you can choose *Save image* to download this frame and its step words as a PNG, copy an iframe snippet that opens at this step, or generate the handout. Nothing leaves the page.
- **Handout.** Open Share, then Handout to generate a printable **student worksheet** or **teacher guide** built from the lesson and the real runs. It contains a picture of each chapter, every question with room to answer, the end check, and the answers on a separate page. The teacher guide adds the plan with each story's measured play time, the wrong ideas to listen for, the talk prompts, and what each wrong option means. Press <kbd>Ctrl</kbd>+<kbd>P</kbd> on the page to print the worksheet.
- **Deep links.** URL hashes such as `#scenario-crash&step-4`, `#level-expert`, or `#p=reducers:4` open a page right where you want the class to start. The start card shows where the link opens and offers *From the start*. If a link asks for something the page cannot do, such as an unknown story or a knob out of range, the page still opens and says what it changed.
- **Embedding.** Adding `?embed=1` switches to an iframe layout built for 800×500 and up. The page speaks a versioned `postMessage` API so you can drive it with `play`, `pause`, `seek`, `step`, `scenario`, `level`, and `theme`, and it reports progress, answers, and completion as xAPI statements ready for an LMS.

```js
// host -> figure
frame.contentWindow.postMessage(
  { type: "explainer", version: 1, command: "scenario", value: "crash" },
  figureOrigin,
);

// figure -> host
// { type: "explainer", version: 1, event: "ask-answered", statement: { verb, object, result, ... } }
```

Set allowed origins with `?origin=` or `meta.embed.origins`. [`references/tooling.md`](references/tooling.md) documents the full protocol.

<br>

## Accessibility

- **A described scene.** Behind the canvas, a hidden list describes what sits on screen in words, such as "map 1, busy, 4 records". A polite live region announces what each step changed, after the caption finishes, without repeating it.
- **A keyboard path into the world.** Press <kbd>Tab</kbd> to reach the scene. The arrow keys move to the nearest item in that direction, and <kbd>Enter</kbd> opens its details or makes your pick. Every control is a real button with a visible focus ring.
- **Readable by default.** All HUD text meets 4.5:1 contrast in both themes. Keys are printed directly on their tiles so color is never the only cue. The page respects reduced motion, and you can turn off single-key shortcuts in Settings.
- **No blank pages.** Even without a GPU, the controls and captions keep working.

<br>

## Project layout

| Folder | What is in it |
|---|---|
| [`engine/`](engine) | The scene compiler and timeline, the WebGPU and WebGL 2 renderers with no external libraries, the camera director, the HUD, the described scene, and the embed API. |
| [`sim/`](sim) | Seeded randomness, instrumented arrays and queues, a message-passing network with crashes and partitions, caches, and page tables. |
| [`scripts/`](scripts) | `new`, `verify`, `lesson`, `build`, `serve`, `shoot`, `audit`, `record`, plus `review-packet` and `review-check` for blind reviews. These scripts use only Node built-ins and headless Chrome. |
| [`agents/`](agents), [`skills/teacher/`](skills/teacher), [`hooks/`](hooks) | The teacher pipeline: curriculum designer, teacher, novice and expert readers, scorer, and the hook that fences them. |
| [`examples/`](examples) | Eight complete figures, including linked list, B+ tree, quicksort, consistent hashing, and Raft. Each folder has a README with its lesson plan and sources. |

<br>

## Contributing

Clone the repository and check that your machine has Node 20.10 or newer and Chrome or Chromium:

```sh
git clone https://github.com/irfanalimd/explainer.git
cd explainer
node scripts/doctor.mjs
```

Run the unit tests alongside the modules you change, then verify and check an example figure:

```sh
node --test sim/*.test.mjs scripts/*.test.mjs scripts/lib/*.test.mjs
node scripts/verify.mjs examples/mapreduce/figure.mjs
node scripts/check.mjs examples/mapreduce/figure.mjs
```

Keep these rules from [`CONTRACTS.md`](CONTRACTS.md) and [`DESIGN.md`](DESIGN.md) in mind when opening a pull request:

- **Zero dependencies.** Use plain `.mjs` modules with Node 20+ built-ins and browser APIs only. Do not add npm dependencies, CDNs, or bundlers, and end relative imports with `.mjs`.
- **Keep simulation code DOM-free.** Everything in `engine/scene/`, `sim/`, and `engine/director/` runs headless in Node. Only `engine/gfx/`, `engine/hud/`, and `engine/runtime.mjs` touch the DOM, WebGPU, or WebGL.
- **Keep simulations deterministic.** Never call `Math.random()` or `Date.now()` inside trace-building code. Use `sim/rng.mjs` seeded from `params`.
- **Inspect generated images.** When a change affects layout, rendering, or the HUD, run `node scripts/check.mjs` or `node scripts/snap.mjs` and inspect the output PNGs before sending your PR.

<br>

## Limits

- Explainer targets computing concepts that have a mechanism you can run. It is not meant for charts or for subjects outside computing.
- Scenes stay small on purpose: a handful of servers or a dozen keys. Real-world scale appears only as a labeled, simplified picture, never as a full simulation.
- Visual effects such as glass plinths and particle streams require WebGPU. The WebGL 2 renderer draws the same world without them.

<br>

## License

[MIT](LICENSE) © 2026 Irfan Ali. The bundled Geist fonts are under the [SIL Open Font License](assets/fonts/OFL.txt).
