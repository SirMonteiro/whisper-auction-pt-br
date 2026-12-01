# Auction-ASR-PTBR

Auction-ASR-PTBR is a local Brazilian Portuguese voice-bidding engine that pairs OpenAI Whisper with a deterministic phonological repair and numeral-parsing pipeline.

I built it for a friend's multiplayer auction game where players call bids into their microphones in real time. The parser turns chaotic speech, currency slang, banknote animal nicknames, bingo idioms, repetitions, and arithmetic commands into exact floats and game action flags.

Read the full write-up on DEV.to: [Whisper model for Brazilian Portuguese Auction Slang & Game Bids and transcription](https://dev.to/sirmonteiro/whisper-model-for-brazilian-portuguese-auction-slang-game-bids-4mao) (submitted to the [Hacktoberfest Weekend Challenge: Build for a Friend](https://dev.to/challenges/hacktoberfest-weekend-2026-10-01)). You can also [watch the Unity POC demo in pt-BR on YouTube](https://youtu.be/58ef80LnbMU).

This repository has two branches: `main` holds the Python, PyTorch, and Flask server used for local CUDA/CPU testing and linguistic iteration, while [`csharp`](https://github.com/SirMonteiro/auction-ASR-pt-br/tree/csharp) holds the native Unity C# package (`AuctionVoiceEngine`).

## Background and DEV.to article

My friend wanted a multiplayer auction game where players bid by speaking aloud during timed rounds. That immediately raised a practical problem: how do you understand what a player wants in the middle of a noisy auction when they shout slang, regional idioms, or banknote nicknames like "duas onças" or "dois patinhos na lagoa"?

As I wrote in the [DEV.to article](https://dev.to/sirmonteiro/whisper-model-for-brazilian-portuguese-auction-slang-game-bids-4mao), the goal of Auction-ASR-PTBR is to run locally alongside the game on players' PCs with low latency and convert spoken bids into exact numeric values plus tactical flags (such as adding to the current bid or multiplying it).

Running open-weight Whisper models locally solved three constraints that hosted speech APIs run into for a live game:

1. Open weights let you drop in community Brazilian Portuguese fine-tunes, such as `brunoqgalvao/whisper-small-pt-br` on Hugging Face, and control `prompt_ids`, decoding temperature, and repetition limits directly.
2. Sending audio to a cloud ASR API adds 500ms to 1500ms of network round-trip latency before the game even gets text. Local inference keeps the bid loop responsive on the player's machine.
3. Embedding the model locally alongside Unity removes API keys, per-minute billing, and any requirement for an external speech backend during play.

## How the pipeline works

Acoustic transcription and financial bid parsing fail in completely different ways. Whisper handles regional accents, fast cadence, and imperfect microphones well, while a deterministic parser produces exact floats and repeatable action flags in microseconds without LLM latency or drift.

```mermaid
flowchart LR
    A[Browser Push-to-Talk<br/>Web Audio 16kHz WAV] --> B[Flask API<br/>POST /transcribe]
    B --> C[WhisperTranscriber<br/>Mono + Resample + RMS Gate<br/>Prompt Bias + Greedy Decode]
    C --> D[phonological_repair<br/>Accents + Dialect Regex<br/>Idiom DFA + PhoneticMatcher]
    D --> E[AuctionBidEvaluator<br/>Pass / Multiply / + Split<br/>PT-BR Scale Parser]
    E --> F[BidResult JSON<br/>value, currency, flags, action_type]
```

### Audio capture and conditioning (`web/templates.py`, `asr/whisper_transcriber.py`)

In the browser test bench, holding `SPACE` records mono microphone PCM through Web Audio (`AudioContext` at 16 kHz), packs a 16-bit PCM WAV blob client-side, and posts it to `/transcribe`.

Before calling Whisper, `WhisperTranscriber.transcribe` conditions the signal:
- Averages multi-channel audio down to mono and resamples to 16 kHz via `scipy.signal.resample_poly` when the source rate differs.
- Drops clips shorter than `0.25s` (`min_duration_sec`).
- Computes RMS energy and discards clips below `0.003` (`min_rms_energy`) so mic clicks or room noise do not produce Whisper hallucinations.

Model inference runs in `float16` on CUDA or `float32` on CPU with `temperature=0.0`, `no_repeat_ngram_size=3`, and `condition_on_prev_tokens=False`. At startup, `DEFAULT_PROMPT` (containing terms like `dobro`, `barão`, `garoupa`, `lobo guará`, `dois patinhos na lagoa`, `idade de cristo`, `duzentão`, and `quinhentão`) is encoded into `prompt_ids` to steer the decoder toward auction vocabulary.

### Phonological repair and Brazilian Portuguese G2P (`auction_engine/phonetics.py`, `phonetic_alphabet.py`, `phonetic_matcher.py`)

Fast Brazilian Portuguese speech produces predictable Whisper errors: split words, English phonetic bleed, dropped plural `s`, and literal homophones (`"SEM"` for `"cem"`, `"Mew-Zom"` for `"milzão"`, `"Cinco itinhas"` for `"cinquentinha"`, or `"Vídeo"` for `"vinte"`).

`phonological_repair` runs raw transcripts through five stages:
1. Unicode NFD normalization and accent stripping (`strip_accents`), followed by replacing hyphens with spaces.
2. Pre-compiled regex fixes for recurring acoustic errors (`sixenta` -> `sessenta`, `novem mil` -> `nove mil`, `noventenove` -> `noventa e nove`, `mas` before numbers -> `mais`, and stray English number words like `and` or `fifty`).
3. Single-pass idiom replacement (`_RE_MASTER_IDIOM`, sorted longest-first) covering Real banknote fauna (`onça` -> `50 reais`, `lobo guará` -> `200 reais`) and bingo or colloquial nicknames (`dois patinhos na lagoa` -> `22`, `idade de cristo` -> `33`, `pernas da xuxa` -> `11`).
4. Grapheme-to-phoneme matching via `encode_to_phonetic_alphabet` and `PhoneticMatcher`. The encoder maps Brazilian Portuguese phonology into canonical codes: nasal diphthongs (`ão`/`om` -> `ANW`), coda `l` vocalization (`mil` -> `miw`), Whisper `ew` bleed (`mew` -> `miw`), consonant homophones (`ç`/`c`/`ss` -> `s`), dental affrication before `i`/`e` (`ti`/`di` -> `T`), and unstressed final vowel or plural reduction. `PhoneticMatcher.repair_tokens` checks both single tokens and a 2-token sliding window (fixing splits such as `"cinco itinhas"` -> `cinquentinha`) using bounded Levenshtein distance (`<= 1` for codes up to 5 characters, `<= 2` for longer codes, minimum similarity `0.75`), while leaving protected words (`sim`, `passo`, `mais`, `vezes`) untouched.
5. Sandhi contraction splits (`vinteeum` -> `vinte e um`), colloquial augmentatives (`duza então` -> `duzentao`, `meio pau` -> `quinhentos reais`), plural erasure fixes (`dois barão` -> `2 baroes`), and operator normalization (`mais` -> `+`, `vezes` -> `*`).

### Syntactic numeral parsing and game rules (`auction_engine/parser.py`)

`AuctionBidEvaluator.evaluate` converts the cleaned text into a `BidResult`:
- Matches `PASS_PHRASES` (`passo`, `tô fora`, `desisto`, `não quero`, and similar phrases) and returns `action_type="PASS"`.
- Checks multiplier verbs (`dobro`/`duplico` = 2x, `triplico` = 3x, `quadruplico`/`quadreplico` = 4x). Spoken alone with no amount, they return `action_type="MULTIPLY_ONLY"` with `has_multiplication=True` so the game multiplies the active table bid.
- Splits on `+` and extracts numbers using a 6-level Portuguese scale hierarchy (`Units`, `Teens`, `Tens`, `Hundreds`, `Multipliers`, `Denominations`). Ungrammatical transitions like Tens + Teens (`"trinta e dez"`) or Tens + Tens force a chunk boundary so the parser does not merge them into one number.
- Resolves multi-number and operator intent:
  - One number paired with `mais` (such as `"Mais dois"`) returns `value=2.0` and `has_addition=True`, telling the game to raise the current bid by 2.
  - Multiple numbers all connected by `mais` (`"50 mais 50"` or `"Vinte mais, vinte mais vinte, mais sete"`) sum into one absolute bid (`100.0`, `67.0`) with `has_addition=False`.
  - Multiple numbers without `+` connectors between them (hesitation or chant repetition like `"50, 40, 20"` or `"Vinte-sete, vinte-se, vint-sate"`) pick the last parsed number (`20.0`, `27.0`) with `has_addition=False`.
- Handles informal magnitude and currency phrasing: `"um pau"` = `1000.0`, `"meio pau"` = `500.0`, `"duas notas de cem"` = `200.0`, `"duas onças"` = `100.0`, `"centavos"` scaling, standalone `"meia"` = `6.0`, and `"e meia"` = `+0.5` of the preceding scale.

## Parsed input examples

| Spoken / Whisper transcript | Parsed value | Formatted currency | `action_type` | `has_addition` | `has_multiplication` | Rule applied |
|---|---|---|---|---|---|---|
| `"Mais dois"` | `2.0` | `R$ 2,00` | `BID` | `True` | `False` | Single value with `mais` sets an incremental raise |
| `"50 mais 50."` | `100.0` | `R$ 100,00` | `BID` | `False` | `False` | Explicit sum of two values becomes an absolute bid |
| `"50, 40, 20."` | `20.0` | `R$ 20,00` | `BID` | `False` | `False` | Unconnected numbers pick the last spoken value |
| `"Dobro"` | `2.0` | `R$ 2,00` | `MULTIPLY_ONLY` | `False` | `True` | Standalone multiplier applied by the game to the table bid |
| `"Dobro cinquenta"` | `100.0` | `R$ 100,00` | `BID` | `False` | `True` | Multiplier applied directly to the spoken amount |
| `"Duas onças"` | `100.0` | `R$ 100,00` | `BID` | `False` | `False` | Banknote fauna (`onça` = R$ 50) multiplied by count |
| `"Dois patinhos na lagoa"` | `22.0` | `R$ 22,00` | `BID` | `False` | `False` | Brazilian bingo nickname mapped in `IDIOM_MAP` |
| `"Mew-Zom."` / `"Muzinho."` | `1000.0` | `R$ 1.000,00` | `BID` | `False` | `False` | Phonetic G2P repair resolves to `milzão` / `milzinho` |
| `"Cinco itinhas."` | `50.0` | `R$ 50,00` | `BID` | `False` | `False` | Bigram phonetic window repairs split `"cinquentinha"` |
| `"SEM"` / `"Sem unidades."` | `100.0` | `R$ 100,00` | `BID` | `False` | `False` | Homophone code `SEN` resolves to `cem` |
| `"Novem mil novecentos e noventenove."` | `9999.0` | `R$ 9.999,00` | `BID` | `False` | `False` | Dialect and sandhi repairs before scale parsing |
| `"Passo"` / `"Tô fora"` | `0.0` | `R$ 0,00` | `PASS` | `False` | `False` | Player passes the turn |
| `"Sim."` / `"E aí,"` / `"..."` | `0.0` | `R$ 0,00` | `NONE` | `False` | `False` | Protected fillers and non-bids return `is_valid=False` |

## Repository layout (`main` branch)

```text
.
├── server.py                         # CLI entrypoint wiring WhisperTranscriber, AuctionBidEvaluator, and Flask
├── pyproject.toml                    # Package metadata and Python dependencies
├── asr/
│   ├── base.py                       # ITranscriber runtime-checkable Protocol for dependency injection
│   └── whisper_transcriber.py        # Hugging Face Whisper wrapper (CUDA/CPU, 16kHz resample, RMS gate, prompt bias)
├── auction_engine/
│   ├── models.py                     # BidResult dataclass and JSON serializer
│   ├── lexicon.py                    # PT-BR fauna, bingo idioms, slang bases, multipliers, currency units, pass phrases
│   ├── phonetic_alphabet.py          # Brazilian Portuguese G2P encoder and Levenshtein distance/similarity
│   ├── phonetic_matcher.py           # Exact + fuzzy phonetic vocabulary matcher with 2-token sliding window
│   ├── phonetics.py                  # Ordered phonological_repair pipeline (pre-compiled regexes + idiom DFA + matcher)
│   ├── parser.py                     # Portuguese scale-aware numeral parser and AuctionBidEvaluator
│   └── currency.py                   # Brazilian Real formatter (R$ 1.000,00)
├── web/
│   ├── app.py                        # Flask app factory exposing GET / and POST /transcribe
│   └── templates.py                  # Embedded HTML/JS push-to-talk test bench with 16kHz WAV encoder
└── tests/
    ├── test_auction_parser.py        # 46 unit tests covering user-reported ASR bugs, fauna, bingo, slang, and math rules
    ├── test_phonetic_alphabet.py     # 17 unit tests covering G2P encoding, Levenshtein bounds, and bigram repair
    └── test_web_api.py               # 4 Flask endpoint tests using a GPU-free MockTranscriber
```

## Why there is a `csharp` branch (Unity runtime port)

Python on `main` makes acoustic experimentation, Hugging Face checkpoint swaps, phonetic rule tuning, and pytest checks fast. Shipping a Python, PyTorch, and Flask sidecar inside a desktop Unity game is a bad fit for end users, though: it bloats the install and introduces local port conflicts and process-lifecycle bugs.

The [`csharp` branch](https://github.com/SirMonteiro/auction-ASR-pt-br/tree/csharp) ports the full engine into a standalone Unity Package Manager (UPM) package (`AuctionVoiceEngine/`, package ID `com.auction.voiceengine`) so everything plugs directly into the Unity runtime. `UnityAudioRecorder` captures audio through `UnityEngine.Microphone`, `AudioPreprocessor` applies the same `0.003` RMS gate and `0.25s` minimum duration, and `AuctionVoiceController` dispatches `UnityEvent<BidResult>` callbacks straight to gameplay scripts in-process.

The Unity port also went through an inference migration. The first prototype (shown in the [YouTube POC video](https://youtu.be/58ef80LnbMU) and commit `6d2afa8`) ran through `whisper.unity`. Later commits (`5fdb6ee`, `f17c337`) removed `whisper.unity` and moved inference onto Unity's official `com.unity.inference-engine` package (formerly Unity Sentis). It runs exported ONNX Whisper encoder and decoder graphs on `GPUCompute` or `CPU`, paired with a C# `LogMelSpectrogramExtractor` (STFT with FFT size 400, hop 160, Hann window, and 80 Mel filters) and `WhisperTokenizer`.

Every core Python component has a matching C# interface and implementation on `csharp` (`ITranscriptionService`, `IPhoneticEncoder`, `BrazilianPortuguesePhoneticEncoder`, `IPhoneticMatcher`, `IPhonologyService`, `PhonologicalRepairer`, `IAuctionBidEvaluator`, `AuctionBidEvaluator`), tested with Unity Editor NUnit suites under `AuctionVoiceEngine/Tests/Editor/`.

## Applications

The primary target is low-latency push-to-talk bidding inside Unity multiplayer auction and party games. Beyond games, the `auction_engine/` module works as a standalone Brazilian Portuguese money and spoken-number normalizer for noisy ASR transcripts, and the overall architecture works anywhere you want offline voice commands on consumer GPUs or CPUs without per-minute cloud ASR billing.

## Engineering decisions

### Splitting neural and deterministic work

Speech recognition needs a neural model because accents, speaking speed, and microphone noise cannot be hand-coded. Turning `"duas onças mais cinquenta"` into `150.0f` with `has_addition=False` does not need an LLM call: a deterministic parser and phonetic matcher run locally in microseconds and return the same output on every run.

### Controlling Whisper failure modes

Whisper hallucinates on silence and loops on short bursts if you leave decoding at defaults. `WhisperTranscriber` gates audio by minimum duration (`0.25s`) and RMS energy (`0.003`) before running inference, uses greedy decoding (`temperature=0.0`), disables cross-chunk conditioning (`condition_on_prev_tokens=False`), blocks 3-gram loops (`no_repeat_ngram_size=3`), and biases the decoder toward auction vocabulary via `prompt_ids`.

### Turning live ASR errors into regression tests

The phonetic rules came straight from live voice tests. I recorded Portuguese bids through the push-to-talk web UI, collected actual Whisper misrecognitions (`"Mew-Zom"`, `"Muzinho"`, `"Cinco itinhas"`, `"Vindes aí"`, `"Novem mil novecentos e noventenove"`), modeled those patterns in `phonetic_alphabet.py` and `phonetic_matcher.py`, and locked each case into the 67 Python unit tests (`tests/`) plus the Unity Editor NUnit tests on `csharp`.

### Keeping ML models behind clean interfaces

`web/app.py` depends on the `ITranscriber` protocol (`asr/base.py`) so the Flask API tests (`tests/test_web_api.py`) run with `MockTranscriber` without downloading weights or needing CUDA, and swapping between `openai/whisper-small` and fine-tuned Hugging Face checkpoints takes a single `--model` CLI flag.

### How I use AI coding tools in practice

I developed and refactored this codebase using `antigravity-cli` with Google's Gemini Flash 3.8 High model. In my daily workflow, I use coding agents for heavy mechanical lifts: refactoring monolith scripts into modular packages, drafting regex and G2P test cases from live error logs, and porting verified Python modules to SOLID C# with matching NUnit tests. I stay responsible for architecture boundaries, domain linguistics, runtime decisions (such as dropping `whisper.unity` for native Unity ONNX inference), and verifying behavior against real microphone input and automated tests.

## Getting started (`main` branch)

### Requirements

- [uv](https://docs.astral.sh/uv/)
- Python 3.10+ (`uv` can provision this automatically)
- CUDA-capable GPU optional (PyTorch falls back to CPU automatically)

### Installation

```bash
git clone https://github.com/SirMonteiro/auction-ASR-pt-br.git
cd auction-ASR-pt-br
uv sync
```

`uv sync` creates `.venv`, resolves the dependencies in `pyproject.toml`, and installs the project in editable mode.

### Run the local push-to-talk server

Default (`openai/whisper-small`):

```bash
uv run python server.py --host 127.0.0.1 --port 5000 --language pt
```

With a Brazilian Portuguese fine-tuned Whisper checkpoint from Hugging Face:

```bash
uv run python server.py --model brunoqgalvao/whisper-small-pt-br --language pt --port 5000
```

Open `http://127.0.0.1:5000` in a browser, grant microphone permission, hold `SPACE` to speak a bid, and release to view the raw Whisper transcript, float value, formatted currency, and game flags.

### HTTP API (`POST /transcribe`)

Send a WAV file directly to the Flask endpoint:

```bash
curl -X POST http://127.0.0.1:5000/transcribe \
  -F "audio=@sample_bid.wav" \
  -F "language=pt"
```

Example response:

```json
{
  "raw_transcript": "Duas onças.",
  "cleaned_text": "duas oncas",
  "value": 100.0,
  "currency": "R$ 100,00",
  "has_addition": false,
  "has_multiplication": false,
  "is_valid": true,
  "action_type": "BID",
  "numbers_found": [100.0]
}
```

### Run the test suite

```bash
uv run pytest -v
```

All 67 unit tests run without a GPU or downloaded Whisper weights.

### Using the Unity C# package

Switch to the `csharp` branch for the `AuctionVoiceEngine/` UPM package and its setup guide (`AuctionVoiceEngine/README.md`):

```bash
git checkout csharp
```
