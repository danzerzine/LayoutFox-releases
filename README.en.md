<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="LayoutFox — Russian/English keyboard layout switcher">
</p>

<h1 align="center">LayoutFox</h1>

<p align="center">
  An automatic Russian/English keyboard layout switcher for macOS and Windows, an alternative to Punto Switcher and Caramba.<br>
  You type <code>ghbdtn</code>, the screen shows <code>привет</code>. Usually before you finish the word.
</p>

<p align="center">
  <a href="https://github.com/danzerzine/LayoutFox-releases/releases/latest/download/LayoutFox-mac.zip"><b>Download for macOS</b></a> (<a href="https://github.com/danzerzine/LayoutFox-releases/releases/latest/download/LayoutFox-mac-intel.zip">Intel</a>)
  &nbsp;·&nbsp;
  <a href="https://github.com/danzerzine/LayoutFox-releases/releases/latest/download/LayoutFox.exe"><b>Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="CHANGELOG.md">What's new</a> (in Russian)
  &nbsp;·&nbsp;
  <a href="README.md">Русский</a>
</p>

---

Behind a tiny menu-bar utility sits a full local machine-learning and systems-engineering stack. Every keystroke runs through **two cascaded gradient-boosted decision tree (GBDT) ensembles** packed into cache-aligned 8-byte nodes (a two-sided 48-feature Space model with veto power plus a short-word pair model), a **zero-copy `LFX4` binary lexicon** pinned in physical RAM (`mlock` / `VirtualLock`) with collision-free Robin Hood hash tables, a cache-line blocked `SymDelete` Bloom filter for $O(L)$ typo pruning, and an **embedded morphological automaton** covering 33,000+ Russian and English inflectional stems. Finger slips are scored against **physical 2D staggered keyboard geometry**, multi-word ambiguities are resolved by a **3-word sliding-window Mini-Viterbi decoder**, and thresholds adapt via a **per-app Bayesian language prior** — with zero heap allocations (`0 GC`) on the hot path, zero network traffic for your text, and tear-free replacement even inside Chromium's renderer.

## The numbers

| What | Result |
|---|---|
| Breaks a correctly typed word | **0 times in 2,975 words** on the frozen bench (and 0 in live chat phrases) |
| Misses a word typed in the wrong layout | 44 of 2,181 (**2.0%**) |
| Fixes the word while you are still typing it | ~84% of fixes, starting from the 2nd–3rd letter |
| Wrong-layout words with a motor slip | fixes 591 of 600 (**98.5%**), leaving right-layout typos untouched |
| The word disappears during a fix | 1.7 ms, against 18.5 ms for a switcher that erases and retypes |
| Torn frames in Chrome, Telegram, VS Code | 0 in 63 fixes |
| Time spent in the core per check | ~0.01 ms median (0.1–0.2 ms p99), 0 GC pauses |
| Sends what you type to the internet | never |

The numbers come from the frozen 5,156-word benchmark (plus 1,200 motor-slip words and 1,343 trap tokens) in version 1.3.0 and frame-by-frame macOS text-field captures. How they were measured is below.

## Fixes that don't flicker

Most switchers fix a word in three steps: erase it with Backspace one letter at a time, pause, type it again. The screen catches the moments in between and shows an empty spot or half a word, and the line visibly jumps.

LayoutFox sends the erase and the new word as one batch of key events. We logged every change of the text in a macOS text field over 26–27 fixes in a row:

<p align="center">
  <img src="assets/smooth-en.svg" width="800" alt="Between the old word and the new one: a typical switcher leaves the word erased for 18.5 ms, LayoutFox for 1.7 ms">
</p>

| | A typical switcher | LayoutFox |
|---|---|---|
| Longest in-between state (median) | 18.5 ms, up to 32.5 ms | 1.7 ms |
| An in-between state lasting over one 120 Hz frame | in 25 of 26 fixes | in 2 of 27 |
| The whole fix | 11–32 ms of pause alone | about 5 ms |

Chromium apps (Chrome, Telegram Desktop, VS Code) are harder. Chromium paints a frame right after the first event of a burst, however quickly the rest follow, so even a fast letter-by-letter erase tears a frame in 5–20 of 21 fixes. There the Mac app selects the old word through Accessibility (bounded by a strict 100 ms timeout so a busy tab never stalls typing), checks that the selection holds exactly that word, and types the new one over it in a single event. The result is 0 torn frames in 63 fixes, about 0.9 ms each. In terminals, erasures and retyped text are coalesced into UTF-16 chunks, and while macOS applies `TISSelectInputSource` asynchronously, the event tap translates in-flight keystrokes on the fly.

On Windows the whole fix also reaches the system as one atomic `SendInput` batch.

## How it tells a word is in the wrong layout

LayoutFox stores each letter as the physical key that was pressed, so every word has two readings, Russian and English. Decisions run through a fast cascade from in-memory statistics to boosted tree ensembles.

**Mid-word (letters 2–8).** From the third letter on (and from the second letter right after a single-letter preposition like `d lj` → `в до`), LayoutFox compares ghost-purged prefix weights from [wordfreq](https://github.com/rspeer/wordfreq) in nanoseconds, calibrated by a per-app Bayesian language prior. It switches only when the other start is 1000 times more common and not explained by a 1-key slip in the current layout. When in doubt, it waits for the end of the word.

**At the end of the word** (Space, Enter, Tab) the full recognition pipeline decides:

- **Embedded `LFX4` morphological automaton + system spell checker**: 33,000+ Russian and English inflectional stems are recognized directly in L1/L2 cache in ~12 ns, cutting OS spell-checker IPC calls by over a third.
- **Two gradient-boosted tree ensembles (GBDT)**: a two-sided 48-feature Space model (word and prefix frequencies, per-language character trigrams and quadgrams, morphology, line language ratio) resolves borderline cases and vetoes risky rare-word switches, while a dedicated pair model resolves short prepositions and conjunctions alongside the next word.
- **Physical 2D keyboard geometry & `SymDelete` Bloom filter**: Euclidean staggered keycap adjacency separates genuine finger slips (adjacent keycap, finger swap, omitted key, or double bounce: `скууи` → `скуки`, `узщр` → `epoh`) from distant accidental dictionary collisions, while leaving your right-layout typos untouched.
- **3-word sliding-window Mini-Viterbi**: a 2-state HMM evaluates multi-word coherence across word boundaries (`привет руку цу пщ` → `привет here we go`, `d ljvt` → `в доме`, `f ult` → `а где`).
- **Hyphenated compounds, slash commands, and code guards**: compound words switch only the half typed in the wrong layout (`kerberos-аутентификация`, `linux-сервер`, `ajax-ом`, `BGE-M3`), slash commands and mentions convert mid-word (`.сдуфк` → `/clear`, `"alex` → `@alex`), and `README.md`, `./build.sh`, `snake_case`, `camelCase`, `1Password`, and `x86` stay untouched.
- **The last word of a line** is fixed before Enter or Tab goes through, so chat messages are sent already corrected.

The ground rule: breaking a correct word is 5 times worse than missing a wrong one. A miss takes one double Shift to fix; a broken word is the one that annoys. Both the benchmark penalty and GBDT thresholds optimize this exact objective.

## It learns from you, carefully

- **Backspace right after a fix** puts the word back. Undo the same fix twice and LayoutFox remembers not to make it again.
- **Double Shift** undoes a fresh fix, converts the current or last word, or just switches the layout when there is no word. It converts selected text on both macOS and Windows: `Ghbdtn? rfr ltkf&` → `Привет, как дела?`.
- **Your own words.** Dictionaries don't know slang, brand names or model names like "Qwen". Type such a word correctly twice and keep writing, and it becomes known; from then on its wrong-layout version gets fixed. Personal word lists can be exported and merged across Mac and Windows.
- **Exceptions.** An app where fixing gets in the way can be excluded right from the menu, silencing all interception including double Shift.

## Privacy

- What you type never leaves your computer. The only network request is an update check on GitHub every six hours (verified against `SHA256SUMS.sig` RSA signatures on Windows and code-signing certificate pinning on macOS).
- Your own words are stored as salted 64-bit `SHA-256` hashes, never as plaintext; per-app language priors keep only two integer counters in volatile RAM.
- In password fields on both macOS and Windows, LayoutFox automatically goes silent: nothing is fixed, learned, or logged.
- The debug log is off by default, and when enabled each line is encrypted with `AES-256-GCM` (key stored in macOS Keychain or Windows DPAPI).

## How it is tested

- **Frozen 5,156-word benchmark** (SHA-256 verified on every run): real chat phrases (slang, dev talk, CLI commands, mixed Russian and English) and stratified wordfreq slices from common to rare, typed in both layouts. Alongside it run 1,200 motor-slip words (`slips`), 1,343 trap words (`traps`: brands, acronyms, paths, code), and 177 real-world misfire regressions (`live`, gated at strictly 0 penalty).
- **Stateful & fuzz tests (`shifttest` + `fuzz`)**: hundreds of timed keystroke sequences covering double Shift, selection conversion, password fields, and 500 randomized fuzz runs with zero exceptions.
- **The key test** runs the real system keyboard hook with real key presses into its own window, Chrome, and TextEdit.

| Benchmark suite (version 1.3.0, models on) | Words | Broken | Missed |
|---|---:|---:|---:|
| Core frozen corpus (chat + common, mid, and rare words) | 5,156 | **0** | 44 |
| Motor slips (`slips`: right and wrong layout) | 1,200 | **0** | 9 |
| Traps (`traps`: code, paths, brands, abbreviations) | 1,343 | **0** | 11 |
| Live regressions (`live`: 177 real-world phrases) | 177 | **0** | **0** |

## FAQ

**Is there a Punto Switcher for Mac?** LayoutFox does the same job on macOS 14 and later (Apple Silicon and Intel): it fixes a word typed in the wrong layout by itself, and double Shift converts a word or the selected text. The Mac and Windows versions share one native core and decide the same way.

**Does it work through Parsec and remote desktop?** Yes, with Parsec and with RDP (from a Mac through Windows App). LayoutFox on Windows sees the keys Parsec sends from another computer, which many switchers miss: that's why LayoutFox exists. If LayoutFox also runs on your Mac, it stays quiet in the Parsec and Windows App windows, so a word is never fixed twice. The Windows "Parsec only" mode skips RDP keys, since RDP sends them as an ordinary keyboard. We haven't tested other remote clients; for those, add the client to the exclusions on your Mac.

**How is it different from Caramba and other switchers?** Under the hood it combines an embedded morphological automaton, 2D keyboard slip geometry, Mini-Viterbi sequence decoding, and two gradient-boosted tree ensembles: it breaks **0** correct words across the 5,156-word benchmark, replaces text without tearing frames in Chromium apps, and never sends your keystrokes anywhere.

## Install

**macOS 14 or later (Apple Silicon and Intel).** Download [`LayoutFox-mac.zip`](https://github.com/danzerzine/LayoutFox-releases/releases/latest/download/LayoutFox-mac.zip) for Apple Silicon or [`LayoutFox-mac-intel.zip`](https://github.com/danzerzine/LayoutFox-releases/releases/latest/download/LayoutFox-mac-intel.zip) for Intel, unzip it and move LayoutFox.app to Applications. With Homebrew one command does the same: `brew install --cask danzerzine/tap/layoutfox` (architecture is picked automatically). The app is signed with its own certificate rather than Apple's, so macOS won't open it the first time: go to System Settings → Privacy & Security and click "Open Anyway". Then grant Accessibility access; the app shows where.

**Windows.** Needs the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) (x64). Download [`LayoutFox.exe`](https://github.com/danzerzine/LayoutFox-releases/releases/latest/download/LayoutFox.exe) and put it in any folder you can write to (not Program Files), or updates won't be able to replace it. The exe is not signed, so on the first run Windows may show a blue "Windows protected your PC" window: click "More info", then "Run anyway". It also handles keys that arrive through Parsec from another computer, which many switchers don't see.

The app updates itself: it downloads a new version, verifies the cryptographic `SHA256SUMS` signature, and asks before installing. What changed in each version is in [CHANGELOG.md](CHANGELOG.md) (in Russian).

| | Windows | macOS |
|---|---|---|
| Size | exe ~5 MB | zip ~5.5 MB |
| Memory | ~32 MB | ~45 MB |

The interface is in Russian.

---

Word frequencies: [wordfreq](https://github.com/rspeer/wordfreq), CC BY-SA 4.0. The source code is private; this repository holds the ready builds only.
