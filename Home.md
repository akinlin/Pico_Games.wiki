Welcome to the Pico Games wiki.

This is where the games are documented — what each one is, how it is designed, and how it
is built. Every game gets a section on this page and, once there is settled design to put
on it, a page of its own.

Two things deliberately live elsewhere:

- **The repository itself** — its layout, the branch-per-cart working model, shared code
  and repo-wide documentation — is in the
  [README](https://github.com/akinlin/Pico_Games/blob/main/README.md).
- **Work and status** — build progress, open questions, ideas not yet taken — is in
  [issues](https://github.com/akinlin/Pico_Games/issues). This wiki records settled
  decisions and shipped implementation only.

Where a game's page and its code disagree, the page wins and the code is a bug.

---

## Meta Pong

A Pong clone that adds a narrative AI. The player boots into what looks like a faithful
1972 arcade Pong replica and finds the second paddle unmanned; after two points the machine
introduces itself. Across five acts COM works through the five stages of grief, and the
gameplay rules change with him.

| | |
|---|---|
| **Cart** | [`meta_pong/meta_pong.p8`](https://github.com/akinlin/Pico_Games/blob/main/meta_pong/meta_pong.p8) |
| **Design & implementation** | **[Meta Pong](https://github.com/akinlin/Pico_Games/wiki/Meta-Pong)** — Game Design, Tech Design, Reference Materials |
| **Work & status** | [issues](https://github.com/akinlin/Pico_Games/issues) |
| **How it got built** | [`DEVLOG.md`](https://github.com/akinlin/Pico_Games/blob/main/meta_pong/DEVLOG.md) |

---

## Possessor

*Description to be written.*

An early prototype rather than a game in progress — the cart holds an actor system with
sprite animation and a tilemap, and no gameplay on top of it yet. It has no design page;
it gets one when there is settled design to record.

| | |
|---|---|
| **Cart** | [`possessor/possessor.p8`](https://github.com/akinlin/Pico_Games/blob/main/possessor/possessor.p8) |
| **Design & implementation** | — |
| **Work & status** | [issues](https://github.com/akinlin/Pico_Games/issues) |

---

## Adding a game

A new cart gets a section here in the same shape: a short description of what the game is,
then the table of links. Create its own wiki page when there is settled design to put on
it — not before, since a page of "TBD" is worse than no page. The repository-side checklist
is in [`docs/NEW-CART.md`](https://github.com/akinlin/Pico_Games/blob/main/docs/NEW-CART.md).
