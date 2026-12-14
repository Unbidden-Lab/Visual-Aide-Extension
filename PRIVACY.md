# Privacy Policy for Visual Aide

**Effective Date:** December 15, 2026

Visual Aide ("the Extension") is a client-side reading accessibility extension for Google Chrome designed to assist users with dyslexia, Irlen Syndrome, and visual reading fatigue across web pages and local PDF documents. Your privacy is fundamental to how Visual Aide is built: **Visual Aide does not collect, track, sell, or transmit your personal information, browsing history, or reading content.**

---

## 1. Information We Do Not Collect

Visual Aide does **not** collect, store externally, or transmit:
- Personal identifiers (name, email address, account IDs, or IP tracking logs)
- Browsing history, visited URLs, or tab titles
- Webpage text, form inputs, or passwords
- PDF documents or extracted PDF text
- Analytics, telemetry, crash reports, or advertising identifiers

---

## 2. Local Data Stored on Your Device

Visual Aide stores only your accessibility preferences and optional offline assets locally in your browser:

- **Accessibility Settings (`chrome.storage.local` and `localStorage`)**:
  - Webpage intervention preferences (`va_settings`), including typeface, font size, letter/word/line/paragraph spacing, Irlen color contrast presets, custom color pairs, glare tint overlay settings, reading guide settings, and bionic reading state.
  - Accessible PDF Reader preferences (`va_reader_settings`), stored separately from webpage settings, including paper size presets and reader layout options.
  - Local model cache status flags (`kokoro_model_cached`, `kokoro_model_cached_wasm`, `kokoro_model_cached_webgpu`).
- **Profile-Synced Speech Preferences (`chrome.storage.sync`)**:
  - Selected Read Aloud voice (`ttsVoice`, `ttsVoiceGender`), playback speed (`ttsSpeed`, `ttsRate`), and neural engine tier (`ttsEngineTier`) are synced across your signed-in Chrome profile using Chrome's built-in sync storage.
- **Offline AI Voice Weights (Browser Cache Storage)**:
  - If you choose to download Kokoro Studio HD voices, the `Kokoro-82M-ONNX` model files are cached locally in your browser so text-to-speech runs 100% offline on your device.

You can clear all stored preferences at any time using the **Reset** button in the extension popup, clearing Chrome extension storage, or uninstalling Visual Aide.

---

## 3. Client-Side Processing of Webpages and PDFs

- **Webpages**: Visual Aide injects its content script (`content.js`) onto web pages solely to apply your chosen typographic, spacing, color contrast, bionic reading, glare tint, and reading guide accommodations locally in the browser DOM. It does not read or send page contents to external servers.
- **Accessible PDF Reader**: Any PDF file you open in the Accessible PDF Reader (`reader.html`) is parsed locally on your device using bundled `pdf.js` scripts. Your PDF files never leave your computer.
- **Offline Speech Synthesis**: When using Kokoro Studio HD voices, audio synthesis runs completely locally in your browser via WebAssembly (CPU) or WebGPU (dedicated GPU), using an offscreen audio document (`offscreen.html`) for webpage playback.

---

## 4. Network Requests and Third-Party Services

Visual Aide only makes outbound network requests in three specific, transparent situations:

1. **Simplified Dictionary Lookups (`api.datamuse.com`, `api.dictionaryapi.dev`)**:
   - Visual Aide includes a built-in offline word database (`dictionary.js`).
   - Only when you explicitly look up a word that is not available offline does the extension send that single queried word over HTTPS to the Datamuse API (`https://api.datamuse.com`) and/or Free Dictionary API (`https://api.dictionaryapi.dev`) to retrieve plain-language definitions, synonyms, antonyms, and example sentences. No user identifiers or surrounding page text are sent.
2. **Optional Offline AI Voice Downloads (`huggingface.co`, `*.huggingface.co`, `*.hf.co`)**:
   - Only when you explicitly confirm downloading a Kokoro Studio HD voice tier (~85 MB for Lightweight CPU mode or ~330 MB for Turbo GPU mode) does the extension download model weights from Hugging Face and its CDN mirrors for local caching.
3. **Internet Connectivity Detection (`connectivitycheck.gstatic.com`, `www.google.com`)**:
   - Lightweight `HEAD` requests (`/generate_204`) are used strictly to verify whether an active internet connection is available so online-only native browser voices can be enabled or disabled accurately. No personal data or payloads are transmitted in these requests.

When you choose to use **Standard** (online) system voices instead of offline Kokoro voices, speech synthesis is handled by Chrome's built-in `speechSynthesis` engine and your operating system's speech provider.

---

## 5. Extension Permissions

Visual Aide requests only the minimum permissions necessary to function:
- **`storage`**: Saves your reading preferences and local voice cache flags.
- **`activeTab`**: Communicates live style updates to your active tab when interacting with the popup or toggling Visual Aide (`Alt+Shift+V`).
- **`offscreen`**: Plays local Kokoro neural text-to-speech audio reliably in the background while reading web pages.
- **`host_permissions` (`api.datamuse.com`, `api.dictionaryapi.dev`, `huggingface.co`, `*.huggingface.co`, `*.hf.co`)**: Scoped strictly to external dictionary lookups and user-initiated offline AI voice downloads.
- **`content_scripts` (`<all_urls>`)**: Applies your visual reading accommodations locally on the websites you choose to read.

---

## 6. Data Sharing, Sale, and Advertising

Visual Aide does **not** sell, rent, trade, or transfer user data to third parties, data brokers, or advertisers. We do not use user data for targeted advertising, creditworthiness, or profiling.

---

## 7. Children's Privacy

Visual Aide does not knowingly collect any personal information from anyone, including children under 13 (or the applicable age in your jurisdiction), because it collects no personal data at all.

---

## 8. Changes to This Privacy Policy

If Visual Aide updates its data practices or adds features that affect network communication, this `PRIVACY.md` file will be updated with a revised effective date.

---

## 9. Contact

If you have questions or concerns about this Privacy Policy or Visual Aide's privacy practices, please open an issue or contact the maintainers via the official repository:
- **GitHub Repository**: https://github.com/Unbidden-Lab/Visual-Aide-Extension
