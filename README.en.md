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

Behind a small menu-bar utility sits a full local machine-learning and systems-engineering stack. Every word runs through a **zero-copy `LFX5` binary dictionary** (~8.5 MB, pinned in RAM via `mlock` / `VirtualLock`, holding 6-byte `Dec16` frequency tables, **185,000** cross-layout `BigramPmi` word pairs, a cache-line blocked `SymDelete1` Bloom filter, and an **embedded morphological automaton covering 35,000+ stems**), a **compact 2-layer SIMD `Int8` character neural network (`CharNet`, 256 KB)**, **two gradient-boosted decision tree (GBDT) ensembles** (a 56-feature two-sided Space model with veto power and a 23-feature pair model), and a **bounded `K=4` 3-state (`Ru` / `En` / `Tech`) Viterbi decoder** with **`Lag-1` deferred retro-smoothing** — all on-device, with zero network traffic for your text and tear-free replacement.

## The numbers

| What | Result |
|---|---|
| Breaks a correctly typed word | **0 times in 2,973 words** on the frozen bench (and 0 on `live`, `slips`, and `traps`) |
| Misses a word typed in the wrong layout | **35 of 2,183 (1.6%)** with models on (`40` with models off) |
| Fixes the word while you are still typing it | **~88%** of fixes, starting from the 2nd–3rd letter |
| Wrong-layout words with a motor slip | fixes **594 of 600 (99.0%)**, leaving right-layout typos untouched |
| The word disappears during a fix | **1.7 ms**, against 18.5 ms for a switcher that erases and retypes |
| Torn frames in Chrome, Telegram, VS Code | **0 in 63 fixes** |
| Time spent in the core per keystroke | **0.03 ms** avg (0.8 ms p99 across 63,253 keystrokes) |
| Sends what you type to the internet | **never** |

The numbers come from the frozen 5,156-word benchmark (plus 1,200 motor-slip words, 1,510 trap tokens, and 283 live regressions) in version **1.6.0** and frame-by-frame macOS text-field captures. How they were measured is below.

## Fixes that don't flicker

Most switchers fix a word in three steps: erase it with Backspace one letter at a time, pause, type it again. The screen catches the moments in between and shows an empty spot or half a word, and the line visibly jumps.

LayoutFox sends the erase and the new word as one batch of key events. Every change of the text in a macOS text field was logged across 26–27 fixes in a row:

<p align="center">
  <img src="assets/smooth-en.svg" width="800" alt="Between the old word and the new one: a typical switcher leaves the word erased for 18.5 ms, LayoutFox for 1.7 ms">
</p>

| | A typical switcher | LayoutFox |
|---|---|---|
| Longest in-between state (median) | 18.5 ms, up to 32.5 ms | 1.7 ms |
| An in-between state lasting over one 120 Hz frame | in 25 of 26 fixes | in 2 of 27 |
| The whole fix | 11–32 ms of pause alone | about 5 ms |

On macOS, erasures and replacement text are sent as one unified keystroke stream guarded by `CaretGuard` instead of racing parallel Accessibility selection edits, keeping the cursor from jumping mid-word during fast typing. While macOS applies an asynchronous input-source change, a monotonic `LayoutEpoch` translates in-flight physical keys to the target layout and cancels stale queued switches immediately if the user or Parsec intervenes.

On Windows, the whole fix also reaches the system as one atomic `SendInput` batch.

## How it tells a word is in the wrong layout

LayoutFox stores each letter as the physical key that was pressed, so every word has two readings, Russian and English. Decisions run through a fast cascade from in-memory tables to the character neural network and boosted tree ensembles.

**Mid-word (letters 2–8).** From the third letter on (and from the second letter right after a single-letter preposition like `d lj` → `в до`), LayoutFox compares ghost-purged prefix weights from [wordfreq](https://github.com/rspeer/wordfreq), calibrated by the active app's language prior. It switches only when the other start is 1000 times more common and not explained by a 1-key slip in the current layout. When in doubt, it waits for the end of the word.

**At the end of the word** (Space, Enter, Tab) the full recognition pipeline decides:

- **`LFX5` binary dictionary + morphological automaton + system spell checker**: **35,000+** Russian and English inflectional stems (`25,307` RU and `9,929` EN) plus **185,000** cross-layout `BigramPmi` word pairs are checked directly in memory without heap copies, reducing calls to `NSSpellChecker` / `ISpellChecker`.
- **`CharNet` neural scorer (`Int8`, 256 KB, `Vector128` SIMD)**: a compact 2-layer character subword (2–5-gram) and phonotactic ReLU MLP evaluates unfamiliar loanwords, technical terms, and names in sub-microsecond time with zero IPC.
- **Two gradient-boosted tree ensembles (GBDT)**: a two-sided **56-feature** Space model (word and prefix frequencies, trigrams and quadgrams, morphology, `CharNet` scores, line context) resolves borderline cases and vetoes risky rare-word switches; a dedicated **23-feature** pair model resolves short words alongside the following word.
- **Symmetric 2D keyboard slip channel & `SymDelete1` Bloom filter**: Euclidean staggered keycap adjacency protects single-key typos in the intended layout while converting wrong-layout words even with an adjacent-key slip, transposition, extra key, or omitted letter (**594 of 600**, **0** false switches).
- **Bounded `K=4` 3-state Viterbi decoder (`Ru` / `En` / `Tech`) + `Lag-1` retro-smoothing**: evaluates coherence across up to four consecutive words and retroactively resolves ambiguous 1–4-letter prepositions, conjunctions, particles, and pronouns (`в`, `с`, `к`, `и`, `у`, `о`, `а`, `не`, `на`, `по`, `за`, `из`, `от`, `до`, `но`, `же`, `ли`, `мы`, `вы`) when the next word switches — across both Space and mid-word triggers.
- **Line-regime tracker (`LineRegime`)**: separates shell commands, flags, and file paths from natural-language prose and quoted strings inside terminals.
- **Caret safety (`CaretGuard` + bounded 1.5 ms passive seeding)**: verifies cursor boundaries before erasing and runs a read-only passive context read after mouse clicks or window switches (with a 60 s cooldown after two failures per PID). Autocomplete popups and line jumps no longer splice neighboring words.
- **Hyphenated compounds, slash commands, and code guards**: compound words switch only the half typed in the wrong layout (`kerberos-аутентификация`, `linux-сервер`, `ajax-ом`, `BGE-M3`), slash commands and mentions convert mid-word (`.сдуфк` → `/clear`, `"alex` → `@alex`), and `README.md`, `./build.sh`, `snake_case`, `camelCase`, `1Password`, and `x86` stay untouched.
- **The last word of a line** is fixed before Enter or Tab goes through, so chat messages go out already corrected.

The ground rule: breaking a correct word is 5 times worse than missing a wrong one. A miss takes one double Shift to fix; a broken word breaks focus. Both the benchmark penalty and GBDT thresholds optimize this exact objective.

## It learns from you, carefully

- **Backspace and double Shift.** Backspace right after any automatic fix — whether mid-word or on Space — erases only the single last character in the switched layout instead of reverting the whole word. Double Shift still reverts the word cleanly, and undoing the same fix twice adds it to exclusions.
- **Valid-word guard on double Shift.** On valid dictionary words of 5 or more letters, the first double Shift only switches the keyboard layout; a second double Shift within 2.5 s force-converts the word. Double Shift also converts selected text on both macOS and Windows: `Ghbdtn? rfr ltkf&` → `Привет, как дела?`.
- **1-shot manual-erase learning.** If LayoutFox misses an unusual word, erasing it with Backspace, switching the OS layout (`Fn`/Globe, `Cmd+Space`, `Alt+Shift`, `Win+Space`), and retyping it teaches that preference immediately from one example.
- **Split memory and personal words.** Explicit habits (`context.tsv`, 64 KB) live separately from the ephemeral in-RAM session burst cache (16 KB, half-life ~15 min of typing), so one-off words never crowd out deliberate corrections. New words (`Qwen`, slang) are learned after two confirmations; word lists can be exported and merged across Mac and Windows. An optional local salted binary personal lexicon (`personal.lfx`) is also supported.
- **Exceptions.** An app where fixing gets in the way can be excluded right from the menu, silencing all interception including double Shift.

## Privacy

- What you type never leaves your computer. The only network request is an update check on GitHub every six hours (verified against `SHA256SUMS.sig` signatures on Windows and code-signing certificate pinning on macOS).
- Personal word lists (`mine.txt`), the optional personal lexicon (`personal.lfx`), and the persistent spell-checker cache (`spell-cache.bin`) store only salted `SHA-256` hashes — zero plaintext words on disk. Per-app language priors (`app-priors.tsv`) are grouped into five generic categories (terminal, IDE, browser, messenger, other).
- In password fields on both macOS and Windows, LayoutFox automatically goes silent: nothing is fixed, learned, or logged.
- The debug log is off by default and automatically turns off after one day. When enabled, each line is encrypted with `AES-256-GCM` using a local `log.key` file (`0600` and excluded from Time Machine on macOS; DPAPI-protected on Windows).

## How it is tested

- **Frozen 5,156-word benchmark** (SHA-256 verified on every run): real chat phrases and stratified `wordfreq` slices from common to rare, typed in both layouts. Alongside it run 1,200 motor-slip words (`slips`), 1,510 trap tokens (`traps`: brands, acronyms, paths, code, shell lines), and 283 live regressions (`live`, gated at strictly 0 penalty).
- **Stateful & fuzz tests (`shifttest` + `fuzz`)**: hundreds of timed keystroke sequences covering double Shift, selection conversion, and password fields, plus 1,000 randomized fuzz runs (400,000 operations + 200,000 mid-text operations) with 0 wrong erases and 0 errors.
- **The key test** runs the real system keyboard hook with real key presses into its own window, Chrome, and TextEdit.

| Benchmark suite (version 1.6.0, models on) | Words | Broken | Missed |
|---|---:|---:|---:|
| Core frozen corpus (chat + common, mid, and rare words) | 5,156 | **0** | 35 |
| Motor slips (`slips`: right and wrong layout) | 1,200 | **0** | 6 |
| Traps (`traps`: code, paths, shell, brands, abbreviations) | 1,510 | **0** | 4 |
| Live regressions (`live`: 283 real-world cases) | 283 | **0** | **0** |

## FAQ

**Is there a Punto Switcher for Mac?** LayoutFox does the same job on macOS 14 and later (Apple Silicon and Intel): it fixes a word typed in the wrong layout by itself, and double Shift converts a word or the selected text. The Mac and Windows versions share one native core and decide the same way.

**Does it work through Parsec and remote desktop?** Yes, with Parsec and with RDP (from a Mac through Windows App). LayoutFox on Windows sees the keys Parsec sends from another computer, which many switchers miss: that's why LayoutFox exists. If LayoutFox also runs on your Mac, it stays quiet in the Parsec and Windows App windows, so a word is never fixed twice. The Windows "Parsec only" mode skips RDP keys, since RDP sends them as an ordinary keyboard. Other remote clients have not been tested; for those, add the client to the exclusions on your Mac.

**How is it different from Caramba and other switchers?** Under the hood it combines the zero-copy `LFX5` binary dictionary, a morphological automaton, the compact `CharNet` neural scorer, 2D keyboard slip geometry, bounded `K=4` Viterbi decoding with `Lag-1` retro-smoothing, and two gradient-boosted tree ensembles: it breaks **0** correct words across the 5,156-word benchmark, replaces text without tearing frames, and never sends your keystrokes anywhere.

## Install

**macOS 14 or later (Apple Silicon and Intel).** Download [`LayoutFox-mac.zip`](https://github.com/danzerzine/LayoutFox-releases/releases/latest/download/LayoutFox-mac.zip) for Apple Silicon or [`LayoutFox-mac-intel.zip`](https://github.com/danzerzine/LayoutFox-releases/releases/latest/download/LayoutFox-mac-intel.zip) for Intel, unzip it and move LayoutFox.app to Applications. With Homebrew one command does the same: `brew install --cask danzerzine/tap/layoutfox` (architecture is picked automatically). The app is signed with its own certificate rather than Apple's, so macOS won't open it the first time: go to System Settings → Privacy & Security and click "Open Anyway". Then grant Accessibility access; the app shows where.

**Windows.** Needs the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) (x64). Download [`LayoutFox.exe`](https://github.com/danzerzine/LayoutFox-releases/releases/latest/download/LayoutFox.exe) and put it in any folder you can write to (not Program Files), or updates won't be able to replace it. The exe is not signed, so on the first run Windows may show a blue "Windows protected your PC" window: click "More info", then "Run anyway". It also handles keys that arrive through Parsec from another computer, which many switchers don't see.

The app updates itself: it downloads a new version, verifies the cryptographic `SHA256SUMS` signature, and asks before installing. What changed in each version is in [CHANGELOG.md](CHANGELOG.md) (in Russian).

| | Windows | macOS |
|---|---|---|
| Size | exe ~5 MB | zip ~5.5 MB |
| Memory | ~32 MB | ~14 MB footprint (~48 MB RSS) |

The interface is in Russian.

---

Word frequencies: [wordfreq](https://github.com/rspeer/wordfreq), CC BY-SA 4.0. The source code is private; this repository holds the ready builds only.
