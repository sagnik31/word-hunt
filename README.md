# Word Hunt

A daily word-guessing game where the only clue is meaning. Each guess is ranked against one secret noun by GloVe embedding similarity, out of 31,472 words, and stuck players can buy written clues that two small local LLMs generated offline, grounded in WordNet and checked by an automatic solver.

**Play it:** [sagnik31.github.io/word-hunt](https://sagnik31.github.io/word-hunt/) (a new puzzle every day at midnight UTC). The server runs on a free tier and sleeps when idle, so the first load can take up to a minute.

<p align="center">
  <img src="design/images/gameplay.png" width="420" alt="A game in progress: a guess box, Clue and Hint buttons, one clue shown, and recent guesses with ranks such as #8 of 31,472 and temperature labels from Hot to Boiling">
</p>
<p align="center"><sub>A local practice puzzle on a made-up schedule, not a real day's answer.</sub></p>

## What it shows

- **LLM generation with automatic verification (a generator–verifier loop).** A writer model (Qwen3.5 4B) drafts three graded clues; a second model (Gemma) checks the facts as an LLM judge, then plays the game from the clues alone, ranked like a player. The strongest clue must get it into the top 10 and the vaguest must not give the word away. Failed sets go back to the writer with what failed. [ADR 0006](design/adr/0006-clues-from-local-models-grounded-in-wordnet.md), [`generate_clues.py`](backend/scripts/generate_clues.py)
- **Grounding instead of recall.** The writer gets the WordNet sense closest to the word's 25 nearest neighbours in the game's embeddings, so clues and ranks describe the same meaning. Replies are structured outputs: JSON constrained by a schema. [Data pipeline](design/data-pipeline.md#clues)
- **Evaluation-driven prompt tuning** on 50 held-out dev words with hand-labelled clues, one change at a time (results below).
- **Vector search on a free tier.** One matrix product of 31,472 unit-length 300-d vectors against the answer, then a sort, cached behind a lock. [`game.py`](backend/game.py)
- **A secret schedule in a public repo,** stored as HMACs, with separate codes for the clues so nothing links a clue set to its day. [ADR 0003](design/adr/0003-hmac-hashed-schedule-in-a-public-repo.md)
- **Invariants enforced by tests:** a quit never outscores a solve (over a grid of 13,068 quit inputs), no proper noun in any word list, and the costs in the page and this README match the scoring module. [`backend/tests/`](backend/tests/)
- **A stateless API that degrades gracefully:** no player state on the server, an optional lazily connected results database, and a `/health` that fails the deploy on a bad key instead of a puzzle on its day. [Architecture](design/architecture.md)

## Results

- **Clue generation (run finished 2026-11-23):** 187 of 200 answers' clue sets passed all checks, at about 45 s per word on a CPU. The other 13 ship anyway, a trade-off recorded in [ADR 0006](design/adr/0006-clues-from-local-models-grounded-in-wordnet.md).
- **Prompt tuning (2026-11-21):** grounding the medium clue in the dictionary meaning moved passes from 43 to 45 of 50 (within noise) and wrong or doubtful medium clues from 9/20 to 5/20. A stricter fact checker caught 6 of 8 wrong clues but rejected 22 of 35 correct ones, so it was dropped. [Details](design/adr/0006-clues-from-local-models-grounded-in-wordnet.md#tuning-results-2026-11-21)
- **Footprint (measured 2026-11-29):** the server process uses about 110 MB, against the free tier's 512 MB. [ADR 0001](design/adr/0001-glove-embeddings-ranked-on-the-fly.md#consequences)

## How it works

```mermaid
flowchart LR
  subgraph offline["Offline pipeline (backend/scripts)"]
    R["Concreteness ratings<br/>+ WordNet"] --> L["Word lists<br/>(no proper nouns)"]
    G["GloVe 6B 300d"] --> E["embeddings.npz"]
    A["Hand-picked answers<br/>+ secret key"] --> S["Hashed schedule"]
    A --> C["Clue writer + checker + solver<br/>(local models via Ollama)"]
    C --> J["clues.json"]
  end
  subgraph runtime["Runtime"]
    B["FastAPI on Render<br/>ranks guesses, scores"]
    F["Static page on GitHub Pages<br/>progress in localStorage"]
    D[("Results<br/>Neon Postgres, optional")]
  end
  L & E & S & J --> B
  F <-->|REST| B
  B --> D
```

The offline scripts build and commit everything the server reads. At startup the server decodes the schedule with the key. A guess is mapped to its base word if it's a plural, verb form, comparative or British spelling that isn't a guess word of its own, then ranked: the answer is #1, its nearest neighbour #2, and fixed rank bands give the temperature labels. The browser keeps all progress and sends its stats, and the server scores them. More in [Architecture](design/architecture.md) and the [API reference](design/api.md).

## How to play

Press **Play** to start the clock and guess any common word; each guess shows its rank and a temperature, from Freezing to Boiling. When stuck, unlock three **Clues** and then two **Hints** (real words near the answer), or **Quit** for partial credit. A solve is worth 100 points minus a time penalty, 5, 10 and 15 points for the clues, 20 and 25 points for the hints, and a little for many guesses. A solve never scores below 25 and a quit at most 20; the exact rules are in [`backend/scoring.py`](backend/scoring.py). Solve on the day to build a streak, or play past puzzles. The full rules are under **How to play** on the page.

**Privacy.** Progress stays in your browser; the server stores one result per browser per puzzle under a random ID, with no accounts.

## Design trade-offs

| Decision | Why | Cost |
| -------- | --- | ---- |
| Static GloVe vectors ranked on the fly ([0001](design/adr/0001-glove-embeddings-ranked-on-the-fly.md)) | Deterministic and cheap: an 18 MB file, no GPU | Web-text neighbours: brands or films sometimes beat the everyday sense |
| Small local models plus checks ([0006](design/adr/0006-clues-from-local-models-grounded-in-wordnet.md)) | Early failures came from the prompt and pipeline, not model size; no API cost | Slow on a CPU, and the fact check misses subtle errors, so a human skims |
| Clues made offline, not per request ([0006](design/adr/0006-clues-from-local-models-grounded-in-wordnet.md)) | Reviewable, and the same for everyone | New answers need a new run |
| HMAC-hashed schedule ([0003](design/adr/0003-hmac-hashed-schedule-in-a-public-repo.md)) | A public repo that doesn't spoil future days | One key to keep safe |
| Stateless server, progress in the browser ([0004](design/adr/0004-stateless-server-progress-in-the-browser.md)) | No accounts, fits a free tier | No cross-device sync; scores trust the browser |
| Hand-picked answers ([0009](design/adr/0009-hand-picked-answer-list.md)) | Filters can't tell whether an answer's neighbours make sense | 200 answers last 200 days |

## Status and limits

- Live since the relaunch at puzzle #1 on 2026-11-23; with 200 answers the schedule runs to 2027-06-10.
- The free-tier backend sleeps when idle, so the first visit can take up to a minute.
- Progress doesn't sync between devices, and a play counts towards its day only if it finishes before midnight UTC.
- Faked browser stats could skew the "you beat X%" comparison, and nothing else.
- The 13 clue sets that failed a check are weaker or flawed.

## How this was built

I built Word Hunt with Claude Code as a pair programmer. I set the architecture and recorded each decision in an [ADR](design/adr/), designed the clue pipeline's checks and the tests that guard the scoring and word-list rules, and reviewed the changes. [CLAUDE.md](CLAUDE.md) holds the rules every change must keep, whoever writes it, and CI runs the tests and lint on every push.

## Quick start

Requires Python 3.11+ (pinned on 3.13). The generated data is committed, so no large downloads are needed.

```bash
git clone https://github.com/sagnik31/word-hunt.git
cd word-hunt
python -m venv .venv
source .venv/bin/activate          # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt

# The real schedule needs the project's secret key, so make your own:
export WORDHUNT_SCHEDULE_PATH=data/my_schedule.txt   # PowerShell: $env:WORDHUNT_SCHEDULE_PATH = "data/my_schedule.txt"
python backend/scripts/build_schedule.py --new-key

uvicorn backend.api:app --reload --port 8000   # API docs at http://localhost:8000/docs
python -m pytest                               # tests
```

With your own key there are no clues, so the game goes straight to Hints. To play locally, serve a copy of `docs/` (the website, not documentation) pointed at your backend; see [Development and deployment](design/development.md).

## Documentation

- [Architecture](design/architecture.md), [API reference](design/api.md), [Data pipeline](design/data-pipeline.md), [Development and deployment](design/development.md)
- [Decision records](design/adr/): why it's built this way, one record per decision
- [CLAUDE.md](CLAUDE.md): working notes for coding agents and contributors

## Data sources and licences

Built from GloVe (Stanford, PDDL), the Brysbaert et al. concreteness ratings and Princeton WordNet, with clues written by local Qwen and Gemma models. Full credits, citations and terms are in [Data sources and licences](design/data-sources.md); WordNet's notice is in [data/WORDNET_LICENSE.txt](data/WORDNET_LICENSE.txt).

## License

The code is released under the MIT License. See [LICENSE](LICENSE). The data sources above keep their own terms.
