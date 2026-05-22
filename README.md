# The Flag Game

> _What does "alignment" even mean, when it's collective? We study the ecology of bounded minds that together try to know a whole no single mind can ever see._

A playable, in-browser laboratory for one question: when a population of bounded agents only sees fragments of a hidden flag, how — and when — does a shared belief form?

**Live demo:** https://hidetana18.github.io/the-flag-game/

This is the minimal, single-game site for the original Flag Game. The broader research program (which adds market, coordination, and map-style variants) lives at https://hidetana18.github.io/flag_game/ as **Bounded Collective Games**.

## What you can do here

- **Sandbox** — drop agents onto a hidden flag, watch their guesses propagate through pairwise gossip, and read the convergence (or fragmentation) in the trajectory chart and the post-run *Mechanistic Trace*.
- **Play as Agent** — step inside the simulation. You see your own crop and nothing else; five AI agents see theirs. Five rounds of gossip later, lock in your answer and see why you were right or fooled.
- **Adversarial Flip** — add adversaries who always claim a target country, and watch whether the honest majority holds.

Without an OpenAI key, the agents use a scripted color-matching heuristic. Paste a personal key into the bar at the top and the agents call GPT-4o / GPT-4o-mini directly from the browser — no proxy, key only ever lives in your local storage.

## Local development

```bash
npm install
npm run dev     # http://localhost:5173/the-flag-game/
npm run build
npm run deploy  # publishes to gh-pages
```

## Research context

The Flag Game is a *model social organism* in the sense Hayek and Bateson would recognise: it isolates the smallest interesting instance of distributed knowledge — one truth, many partial views, pairwise communication — so that the resulting collective dynamics can be inspected the way a clinician inspects symptoms. The Mechanistic Trace view is an early attempt to do *multi-agent mechanistic interpretability* in the same spirit as Anthropic's circuit work, but on a society rather than a single network.

Acknowledgements: the game engine is inspired by and built on the original Flag Game experiment by [lizardp1](https://github.com/lizardp1/flag_game); flag SVGs are from the [flag-icons](https://github.com/lipis/flag-icons) project.
