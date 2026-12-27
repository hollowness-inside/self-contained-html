# Self-Contained HTML Tools

A small collection of single-file web tools. Each one is a standalone `.html` file: open it in a browser and it runs. No install, no build step, no server, and no external libraries.

All processing happens in your browser. The pages contain no network requests (no `fetch`, `XMLHttpRequest` or `WebSocket` calls), so your files never leave your machine.

## Tools

| File | What it does |
| :--- | :--- |
| [`har_cleaner.html`](har_cleaner.html) | Makes browser HAR (network capture) files small and readable for LLMs. It removes static assets, analytics and tracking requests, preflight requests and browser boilerplate, trims headers, decodes text bodies and replaces binary bodies with a placeholder. |
| [`wireshark-deduplicator-yaml-fixed.html`](wireshark-deduplicator-yaml-fixed.html) | Removes repeated packet records from a Wireshark JSON export. It keeps one untouched original packet per group and can export the result as JSON, a summary, CSV, or YAML for LLM context. |
| [`How text becomes speech.html`](<How text becomes speech.html>) | An educational visual guide to text-to-speech front-ends. Type or pick a sentence, see its phoneme sequence and IPA transcription, and select any sound to see how it is articulated. |

## Quick start

1. Download or clone this repository.
2. Double-click the file you want, or open it in any modern browser (Chrome, Edge, Firefox, Safari).
3. Load your input (a HAR or JSON file, or type a sentence) and follow the on-screen steps.

Nothing needs to be installed.

## Privacy and safety

- **Local processing only.** The pages make no network requests. You can verify this by searching the source for `fetch(`, `XMLHttpRequest` and `WebSocket`.
- **Captures can contain secrets.** HAR files and packet captures often include cookies, authorization headers, tokens and personal data. The tools remove or trim many of these fields, but **redaction is not guaranteed**. Review the output before sharing it.
- **Keep your originals.** The Wireshark deduplicator removes repeated observations. That can erase timing and retransmission evidence. Use the conservative mode when timing or transport behavior matters, and keep the original capture.

## Limitations

- **HAR Cleaner:** the blocked-domain field and the header allowlist are editable in the page. Check the default settings against your own traffic before relying on them.
- **Wireshark Deduplicator:** the "aggressive" mode also ignores stream counters, so it can hide differences that matter for debugging.
- **Phoneme Visualizer:** this is an educational approximation. The built-in lexicon covers only the sample sentences. Unknown words use simple spelling rules and may be wrong. The page does not run a real G2P system, Kokoro or any audio model, and its waveform is schematic only.

## Background

Each tool was written with an AI coding assistant to solve a specific problem: capture files that were too large or too noisy to hand to an LLM, and a visual way to learn how speech synthesis front-ends represent pronunciation.

## License

No license has been chosen yet. Until one is added, all rights are reserved by the author and others may not reuse the code.
