# skills

A collection of [Claude Code](https://claude.com/claude-code)/[codex](https://github.com/openai/codex) skills by [koh11235813](https://github.com/koh11235813).

[日本語版はこちら](README_ja.md)

## Installation

```bash
npx skills add koh11235813/skills
```

### Optional companion skills

`explore-grill-build` works on its own, but its interview and TDD phases are built around three separately installed skills: `grilling` (the interview), `domain-modeling` (glossary/ADR upkeep, only when the repo has or wants that structure), and `tdd` (the test loop). When one is missing the workflow says so once and falls back to an inline version. Recommended source is [mattpocock/skills](https://github.com/mattpocock/skills):

```bash
npx skills add mattpocock/skills --skill grilling domain-modeling tdd
```

### External dependencies

`explore-grill-build` optionally uses [pi](https://github.com/earendil-works/pi) or [codex](https://github.com/openai/codex) for its implementer path, plus `tmux` when a run is driven in a pane. Its reviewer path uses `claude` with Opus or Fable under Claude Code, and `pi` with glm-5.3-flash through OpenRouter under Codex. The codex `--profile openrouter` path also needs `~/.codex/openrouter.config.toml`. Without the implementer dependencies, the workflow falls back to native delegates or inline implementation. When the required reviewer cannot run, it reports the review as not run and asks for an explicit human exception.

Most skills here are markdown only. The exceptions are `jev-recommendation-rate` and `rustxng`.

`jev-recommendation-rate` calls the [TypeSafe](https://typesafe.ai) API from a shell script, so it needs `curl`, `jq`, and a `TYPESAFE_API_KEY` in the environment.

`jq` is not part of a base install on most Linux distributions (recent macOS ships it):

```bash
brew install jq        # macOS, if missing
sudo apt install jq    # Debian/Ubuntu
sudo dnf install jq    # Fedora
export TYPESAFE_API_KEY=... # key from https://typesafe.ai
```

When any of them is missing, `jev-recommendation-rate` says so and the question goes out without recommendation rates. Every other skill in this repository is unaffected.

`rustxng` drives a local [RustXNG](https://github.com/sahenjp/RustXNG) server, so it needs the `rustxng` binary on `PATH` plus `curl` and `jq`. The prebuilt binaries on the [releases page](https://github.com/sahenjp/RustXNG/releases/latest) contain only the server. Installing with cargo also gives you `rustxng-index`, which the skill's local index section uses:

```bash
cargo install --git https://github.com/sahenjp/RustXNG.git --tag v0.26.0
```

`tut-slide` builds with `latexmk`/`lualatex` (TeX Live with luatexja) or the Marp CLI (`npx @marp-team/marp-cli`), and its review step renders the PDF to images, e.g. with poppler's `pdftoppm` (`brew install poppler` / `sudo apt install poppler-utils`).

## Available skills

- **explore-grill-build** — End-to-end workflow for implementing a nontrivial feature or fix, from first look to committed code. Explores the codebase, interviews to turn vague requirements into a written plan, gets that plan reviewed, implements it test-first, and gates on review before anything is committed.

- **jev-recommendation-rate** — Attaches a recommendation rate to every option of a multiple-choice question, computed by TypeSafe's Jev model, so a question shows how the probability mass splits across its options rather than only which one was picked. Applies to `AskUserQuestion` calls and to grill rounds from `grilling`/`explore-grill-build`. Ships `score-options.sh`, which scores a whole round in one request against a cached context brief and reports its token cost. Requires `curl`, `jq` and `TYPESAFE_API_KEY`.

- **codex-harness-behavior** - Operational model of how the codex (codex-rs) agent harness constrains, gates, and corrects agent behavior

- **rustxng** — Web search and page-text grounding through a local RustXNG server with `curl` and `jq`: starting a server that exits on its own when idle, keeping responses small, fetching page text, and the behaviours measured against the real binary (latency, domain filters, single-engine blocking, the settings file trap). Also covers crawling a local index with `rustxng-index`. Requires `rustxng`, `curl` and `jq`.

- **tmux-control** — Driving interactive terminal sessions with tmux: spawning another agent's CLI in a pane and waiting for its prompt before sending anything, sending keys and reading output safely, and sharing a live session over ssh with a human or a peer agent. Ships `wait-for-text.sh` and `find-sessions.sh`, plus a record of per-CLI quirks observed when driving codex, hermes and opencode through tmux.

- **tone-control** — Speak in a chosen character voice (tsundere ojousama, little sister, Osaka auntie, gyaru in three flavours, Zundamon, DIO, Sakura Saber, Ereshkigal, Ishtar, downer genius). One file per voice under `references/`, each defining pronouns, sentence endings, stock phrases and example lines. The Interaction contract shared by every voice (confirm ambiguous requirements, confirm irreversible changes, restate Goal/Non-goals/Constraints/Success criteria) lives in `SKILL.md` and is never repeated per voice.

- **tut-slide** — Academic presentation slides in the Toyohashi University of Technology style (white background, red/black double rule, centered bold titles), as LaTeX Beamer (recommended) or Marp Markdown. Ships a Beamer theme, a Marp theme, and templates covering title / bullet+highlight / two-column / figure placement / math / tikz / algorithm / code / summary / backup-slide layouts. Before writing frames, it sizes the deck from the talk length and plans its structure (part ratios, one key message per slide), following Akimasa Morihata's memo on giving good research talks. See the logo note below.

## Note on the tut-slide logos

The Toyohashi University of Technology logos are **not** included in this repository. Their copyright belongs to the university ([site policy](https://www.tut.ac.jp/site-policy.html)), so they cannot be redistributed here.

To get the full branded look, obtain the logos yourself and place them as `images/tut-logo.png` (top-right university name logo) and `images/tut-logo2.png` (bottom-left T mark) next to your slide source. Use them within the scope permitted by the university. Without the images the templates still build — they simply render unbranded. Details are in `skills/tut-slide/SKILL.md`.

## License

[MIT](LICENSE)
