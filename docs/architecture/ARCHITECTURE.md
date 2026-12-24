# Architecture

This document describes every component in the repository, what it does, how
the pieces fit together, and which parts are runnable today. It is grounded in
the source code; where a script is unfinished or relies on files that are not
in the repository, that is stated explicitly.

## Overview

The repository is a loose collection of experimental tools around **Iris** and
the **FourThought dialectic**, not an end-to-end trained-model pipeline.

| Component | Actual input → output | Consumer / boundary |
| --- | --- | --- |
| `twitter_archive.py` | Twitter JS archive → six-column Twitter CSV | `hindsight.py`, alongside an independently supplied FourThought export |
| `parse_fourthought.py` | Web/PDF text → printed thought/type pairs | Does not create the FourThought export consumed by hindsight |
| `hindsight.py` | Authorized archives → bound summaries and `Prompt,Completion` pairs | These pairs are not the sketch's required training schema |
| `iris_apparently.py` | Separate `text,source_id,timestamp` dataset → private sketch bundle | No trained-weight consumer in the Discord bot; current component proof remains required |
| `discord_bot.py` | Discord messages, chat CSV and tarot inputs → remote-model interactions | Does not load the sketch's weights |
| `text_process.py` | Independent text input → sentence-pair CSV | Separate data utility |

The only tracked training data in the repository are
[`data/semantic-iris.csv`](DATA.md#datasemantic-iriscsv) and
[`data/chat-iris.csv`](DATA.md#datachat-iriscsv); the inputs consumed by
`hindsight.py` and `twitter_archive.py` are personal archives that are
deliberately **not** committed.

## The FourThought dialectic

FourThought classifies every thought by temporal focus and certainty, and is
referenced throughout `hindsight.py`, `parse_fourthought.py`, and
`discord_bot.py`:

- **Predictions** — claims about the future. They cannot be verified
  immediately; time must pass.
- **Reflections** — claims about the past. They can be verified against a
  record.
- **Statements** — claims about the present. They can be verified through a
  democratic process of asking the community.
- **Questions** — queries born of uncertainty, not declarations of truth.

Each thought also carries two voting dimensions in the FourThought data:
*truth* (certainty, 0–100) and *good* (valence/sentiment).

## Components

### iris_llm.py — OpenRouter model client

Every model call in the repository goes through this module. It builds the
current OpenAI SDK client (`openai >= 3.45.0`) with
`base_url=https://openrouter.ai/api/v1`, resolves the API key from
`OPENROUTER_API_KEY` (falling back to `OPENAI_API_KEY`), and sets the
OpenRouter attribution headers (`HTTP-Referer`, `X-OpenRouter-Title`).

| Helper | Use |
| --- | --- |
| `chat(messages, model, **params)` | Returns stripped, validated text from the first choice; a bad first choice is refused even if later choices are usable |
| `complete(prompt, model, **params)` | Sends one user message and applies the same first-choice contract |
| `chat_completion(messages, model, **params)` | Returns the raw SDK response |
| `response_texts(response)` | Validates every requested choice rather than silently dropping invalid ones |

`RateLimitError` and `APITimeoutError` are re-exported for retry handling.
There is no legacy pre-1.0 shim: the scripts use this surface directly.
`ModelOutputError` rejects absent choices, null/non-string/blank content and refusal
responses. It neither fabricates an answer nor prints private response details.

### `discord_bot.py` — the Iris Discord bot

A Discord bot (`commands.Bot`, prefix `/`) named Iris that acts as an "oracle
and time compass": it summarizes community threads, answers questions, pulls
tarot cards, and relays fine-tuned-model responses. Requires
`DISCORD_BOT_KEY`, `OPENROUTER_API_KEY` (fallback `OPENAI_API_KEY`), and
`AIRTABLE_API_KEY`.

**Channel pools.** Three channels are monitored in `on_message`; any new
non-command message triggers an automatic summary of the recent thread from
the default OpenRouter chat model (`openai/gpt-4o-mini`):

| Pool | Channel ID | Behavior |
| --- | --- | --- |
| `fourthought_pool` | `1090373822454182090` | Weaves the FourThought thread into a narrative ("time compass"), ≤ 250 words |
| `question_pool` | `1086437563654475846` | Summarizes what the community is uncertain about; never answers |
| `prophecy_pool` | `1083409321754378290` | Integrates the "arrow of time" of predictions, ≤ 300 words |

Each pool reads up to 50 messages of history, ignores slash commands, builds a
chat conversation, and sends the response (chunked at 2000 characters).

**DM relay (`frankeniris`).** Private messages are answered by a
"Frankeniris" relay: a one-shot response from the `chat-iris` model slot is
folded into a chat conversation along with recent channel history, truncated
to a 20,000-character budget.

**Prefix commands.** These use `commands.Bot(command_prefix='/')`, not registered
Discord slash/app commands. The current Discord source changes still need a prepared
real-component runtime and, separately, approved live client/portal qualification.

| Command | Aliases | What it does |
| --- | --- | --- |
| `/channel` | `/c` | Channels wisdom: feeds a random question from `data/chat-iris.csv` into Frankeniris |
| `/faq` | — | Answers a random question from `data/chat-iris.csv` with its stored completion |
| `/infuse` | `/in`, `/inject` | Scrapes a URL (headless Selenium), chunks the text, and summarizes each chunk with the default OpenRouter chat model into the stream |
| `/iris` | `/ask` | Queries the `chat-iris` model slot directly |
| `/davinci` | — | Queries the `davinci` model slot (tester-gated) |
| `/claim` | — | Logs an attestation into `iris_training-data.csv` |
| `/pullcard` | — | Draws a card from the Iris tarot deck (Airtable, falling back to `tarot_text.csv`); interprets it with the default OpenRouter chat model when an intention is given |
| `/ask_group` | — | DMs the "Birdies" role a question, collects answers via modals, and pools them into a consensus |

**Training-data collection.** `load_training_data()` reads
`iris_training-data.csv` (columns `prompt,completion,speaker`), creating it on
first run. `/ask` saves clarification feedback and `/claim` saves attestations
as new rows.

### `hindsight.py` — hindsight summarization pipeline

Turns a personal archive of tagged thoughts (FourThought data + Twitter) into
period summaries and fine-tuning data. Requires `OPENROUTER_API_KEY` (fallback
`OPENAI_API_KEY`).

**Inputs** (not committed to the repository):

- `prophet_thought_dump_ALL_THOUGHTS_2023.csv` — FourThought export. Columns
  consumed: `Post date` (format `%m/%d/%y %I:%M %p`, timezone US/Pacific),
  `Good` (a two-line cell of the form `+N` / `-M`, split into `Positive` /
  `Negative`), `Thought`, `Privacy`, `Truth`, `Type`. See
  [DATA.md](DATA.md#prophet_thought_dump_all_thoughts_2023csv-schema).
- `twitter_archive.csv` — produced by `twitter_archive.py`. Columns
  `created_at`, `full_text`, `retweet_count`, `favorite_count` (the `lang`
  column is dropped).

`load_merged_data(fourthought_path, twitter_path)` loads both sources, tags
them `Platform` = `fourthought` / `twitter`, concatenates, and sorts by
`Post date` (the FourThought dump is loaded once, not twice). The pipeline is
driven by a command-line entry point:

```bash
python hindsight.py --daily        # write daily_summaries.csv
python hindsight.py --weekly       # needs daily_summaries.csv
python hindsight.py --monthly      # needs weekly_summaries.csv
python hindsight.py --seasonal     # needs monthly_summaries.csv
python hindsight.py --train-daily  # temporal_iris.csv from daily summaries
python hindsight.py --train-weekly # weekly_iris.csv from weekly summaries
python hindsight.py --train-monthly# monthly_iris.csv from monthly summaries
python hindsight.py --all          # full pipeline in order
```

Importing the module has no side effects; with no flags, `main()` prints
usage.

**Summarization functions** (all via the default OpenRouter chat model
`openai/gpt-4o-mini` in `create_summary`, with rate-limit retry and caching):

| Function | Output file | Granularity |
| --- | --- | --- |
| `create_daily_summaries` | `daily_summaries.csv` (`Date`, `Summary`, `Binding`, `Context`) | Per day |
| `create_weekly_summaries` | `weekly_summaries.csv` (`Week_Start_Date`, `Summary`, `Binding`, `Context`) | Resampled Monday weeks |
| `create_monthly_summaries` | `monthly_summaries.csv` (`Month_Year`, `Summary`, `Binding`, `Context`) | Per month |
| `create_seasonal_summaries` | prints only | Winter/Spring/Summer/Fall |

Long inputs are chunked (`split_text_into_chunks`, ~4000 chars) and
recursively summarized before stitching.

Caches use `iris-summary/v1`: bindings include source/upstream/program/model/policy,
actual prompt time, request/output and summary digests. A hit reuses the recorded output
and time; it is not a fresh deterministic inference. Legacy, incomplete or tampered
caches are refused rather than silently rewritten. Active periods reconcile atomically;
empty stages make no model request.

The application defaults are `max_attempts=3`, `retry_delay=5`, `timeout=60`, composed
with finite SDK retries; this is not an overall latency guarantee. Monday-week, month,
season and privacy semantics remain owner decisions. `--all` includes the unresolved
seasonal path and is not a qualified archive sweep.

**Training-data construction** uses a local seeded generator (default `0`) for
question/date templates and records `iris-training-pairs/v1` provenance:

| Function | Output file | Columns |
| --- | --- | --- |
| `construct_daily_training_data` | `temporal_iris.csv` | `Prompt`, `Completion` |
| `construct_weekly_training_data` | `weekly_iris.csv` | `Prompt`, `Completion` |
| `construct_monthly_training_data` | `monthly_iris.csv` | `Prompt`, `Completion` |

**Stubs.** The following functions are declared with `pass` bodies and
describe planned work: `create_yearly_summaries`, `create_certainty_summaries`,
`create_sentiment_summaries`, `create_temporal_focus_summaries`,
`create_trend_analysis`, `create_periodic_reflections`,
`create_predictions_review`, `create_trackable_summaries`.

### `parse_fourthought.py` — FourThought parser CLI

Command-line tool that parses noisy scraped text into the four thought types:

```bash
python parse_fourthought.py http://example.com      # URL (headless Selenium)
python parse_fourthought.py /path/to/paper.pdf      # PDF (pypdf)
```

The module is import-safe (no work happens until `main()`); the URL and PDF
readers, the text cleaner, the chunker, the model loop, and the
`THOUGHT_TEXT, THOUGHT_TYPE` line classifier are separate functions so they
can be tested without a browser, a PDF, or network access.

The text is cleaned (newlines to spaces, sentence re-casing), split into
3000-character chunks, and sent to the default OpenRouter chat model with a
system prompt describing the FourThought dialectic and the exact output format
`THOUGHT_TEXT, THOUGHT_TYPE`. Matches are printed as thought text and type
separately. Requires `OPENROUTER_API_KEY` (fallback `OPENAI_API_KEY`). The
module also defines a `models` dict mapping the `semantic`, `davinci`, and
`thought_type` slots to OpenRouter chat models (the original fine-tuned
davinci IDs are retired); the slots are referenced by the dialectic prompts
but not used in the main flow.

For synthetic examples, `offline_parse_report(text, responses)` takes one
group of pre-supplied reply choices for each 3000-character segment of cleaned
text without fetching input or calling OpenRouter. Before checking replies,
the report identifies sentence endings at `.`, `!`, or `?` followed by
whitespace or the end of the text, and assigns each full sentence (including any
unterminated final sentence) to the segment containing its last character.
A reply must match the full sentence, ignoring case and an optional final
period. Fragments that do not match a full sentence are marked `source_mismatch`;
a full sentence submitted to another segment before acceptance is marked
`wrong_segment`. Only the first valid sentence/tag pair is accepted; later
copies are marked as duplicates. The report keeps counts and one-based reply
segment, choice, and line positions with known tags and rejection reasons,
but no source or reply text. Blank, malformed, and unrecognized lines
remain visible. This does not change CLI output.

### `twitter_archive.py` — Twitter archive converter

Reads `data/tweets.js` (a Twitter archive export; the JSON array is located
between the first `[` and last `]`), extracts
`id, created_at, full_text, retweet_count, favorite_count, lang`, and writes
`twitter_archive.csv`. Depends on `pandas`. Import-safe (`main()` does the
work; paths can be passed as arguments, defaulting to `data/tweets.js` and
`twitter_archive.csv`). The `data/tweets.js` input is a personal archive and
is **not** committed.
An empty archive still writes the complete header. Ordinary converter stdout does
not print selected or extra record text; output CSV content remains private.

### `text_process.py` — sentence-pair builder

Reads a local text file (default name `ceresonepage`), sentence-tokenizes it
with NLTK, and pairs each sentence with its successor to produce a CSV with
columns `prompt,completion` (default output `ceresonepage.csv`) — a simple
fine-tuning-data construction for "next sentence" generation. Import-safe;
input and output paths can be passed as arguments.

### DemocraticLLM sketch in iris_apparently.py (repaired, unverified)

An unfinished TensorFlow/Keras attempt at an Iris architecture: a Transformer
encoder–decoder (`DemocraticLLM`) whose encoder and decoder layers add extra
attention blocks over *source embeddings* (one learned embedding per
contributing source), plus sinusoidal *temporal embeddings* computed from
timestamps (seconds→year components). The intended training CSV schema is
`text, source_id, timestamp`, and the training flow lives in `main()`:

```bash
python iris_apparently.py path/to/authorized.csv --output-dir path/to/private-bundle
```

**Repair (2026-08-02).** The file was previously non-runnable: `layers` was
never imported, the module-level training block referenced functions and
classes before definition, and the `model.fit` call did not match
`DemocraticLLM.call`. The repair:

- added the missing `tensorflow.keras.layers` import;
- moved the training block into `main()` under an `if __name__ == "__main__"`
  guard, so importing the module has no side effects;
- reconciled `DemocraticLLM` with the documented training call: the model
  unpacks `(token_ids, source_ids, timestamp_ids)` from `fit`'s `x` list,
  builds padding and look-ahead masks internally, looks up source embeddings
  and sinusoidal temporal embeddings per row, and returns a single logits
  tensor for Keras;
- fixed sub-layer calls to use keyword arguments (Keras only accepts tensors
  positionally), oriented source/cross attention so the sequence is the query
  (key/value = source embedding / encoder output), summed the six time
  components in `create_sinusoidal_embeddings`, and split train/validation on
  numpy arrays (sklearn cannot index TensorFlow tensors);
- removed dead helpers (`create_source_embeddings`, `create_temporal_embeddings`)
  and unused imports.

**Historical smoke, not current acceptance.** The earlier TensorFlow/Python smoke
covered the then-current import, forward/fit and preprocessing paths. It does not
qualify the later loss, masking, split/preprocessing or bundle changes. Those require
an already-prepared real TensorFlow/sklearn runtime and the authored component tests.
The retained objective is same-sequence reconstruction with full encoder visibility,
not a qualified causal next-token model. Dataset/objective approval and a full training
run remain research-owner work; no training result or generalization claim is implied.

## Environment variables

| Variable | Required by | Purpose |
| --- | --- | --- |
| `OPENROUTER_API_KEY` | `discord_bot.py`, `hindsight.py`, `parse_fourthought.py` | OpenRouter API access (primary) |
| `OPENAI_API_KEY` | fallback for the above | Used only when `OPENROUTER_API_KEY` is unset |
| `DISCORD_BOT_KEY` | `discord_bot.py` | Discord bot token |
| `AIRTABLE_API_KEY` | `discord_bot.py` | Airtable tarot-deck lookup |

A template is provided in [.env.example](../../.env.example). All model calls are
routed through OpenRouter (`https://openrouter.ai/api/v1`) by `iris_llm.py`,
which also sets OpenRouter attribution headers.

## Tests and CI

`tests/` holds the pytest suite (`python scripts/gate.py tests`). The gate
entry point is `scripts/gate.py`; each arm is one command shared with
`.github/workflows/ci.yml`: `syntax`, `docs`, `fast`, `tests`, `models`, and
`gnn`. The `checks` job runs `syntax`, `docs`, `tests`, and `models`; the
`gnn conformance (pinned)` job runs `gnn`, whose reviewed-input/source/installed
contracts are in `.github/GNN.md`. The `admission` arm runs the `gnn_resources`
tests (`tests/test_gnn_conformance.py`) under `--gnn-admission` and needs the
reviewed `GNN_*` inputs; `fast` and `tests` deselect those tests, and CI does not
run `admission` until hosted delivery of those inputs exists. Model-transport unit substitutions need no API key;
GNN controls use actual parser/checker processes. Optional component prerequisites
and live-service acceptance remain separate.
Arm runtimes and the test inventory are recorded in
[`_generated/GATES.md`](../_generated/GATES.md); see [RUN_GUIDE.md](../RUN_GUIDE.md).

## Caveats

- Model calls use the current OpenAI SDK surface (`openai >= 3.45.0`) through
  `iris_llm.py`; there is no legacy pre-1.0 shim. OpenRouter's chat-completions
  endpoint is the only endpoint used.
- The original fine-tuned `davinci` model IDs are retired; the model slots in
  `discord_bot.py` and `parse_fourthought.py` map to catalog-verified
  OpenRouter chat models (`openai/gpt-4o-mini`, `openai/gpt-4o`), checked by
  `scripts/check_openrouter_models.py` against the live catalog.
- Discord channel IDs are hardcoded; the bot only behaves as documented when
  run in the original server layout.
- Garden-of-Iris specifies no Active Inference generative model, so it carries
  no GNN model file. See the "Related projects" section of the
  [README](../../README.md) for where GNN applies in the fleet.
