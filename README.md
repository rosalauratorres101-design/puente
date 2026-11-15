# Puente — Spanish & English practice for adults

**Puente** ("bridge" in Spanish) is a free web app that helps adults practice **English** (with explanations in Spanish) or **Spanish** (with explanations in English) through real-life situations: a doctor's visit, a job interview, a parent–teacher conference, renting an apartment and more.

It uses **Firebase AI Logic hybrid inference**: prompts run **on the learner's own device** with Gemini Nano when it is available (desktop Chrome), and fall back to the **Gemini cloud** when it isn't.

Live app: https://rosalauratorres101-design.github.io/puente/

## Why
Many adults in the United States, including immigrant parents, workers and heritage speakers, need to practice everyday conversations, but they:
- feel embarrassed making mistakes in front of other people,
- are worried about typing personal situations (health, money, school letters) into online tools, and
- often have no reliable internet connection.

Puente gives them a patient practice partner. When their device can run the model locally, nothing they write leaves their computer.

## Features
| Feature | What the AI does |
|---|---|
| 💬 **Talk** | Role-plays 8 real-life scenarios at CEFR level A1, A2 or B1. Each reply comes with a correction and a short tip in the learner's native language. Supports voice input and read-aloud. |
| ✍️ **Write** | Corrects a text, gives a more natural version, a 1–5 score, encouraging feedback and up to 5 explained mistakes. |
| 📚 **Lesson** | Creates a 5-word lesson on a topic (work, health, school…) with examples, translations and a 3-question quiz. Offline lessons are built in if AI is unavailable. |
| 📄 **Explain** | Translates a text the learner received (a school notice, a message), explains what it asks and suggests a reply. It removes personal data from its output. |
| 📈 **Progress** | Shows streak, activity, saved words and **how many AI requests ran on-device vs. in the cloud**. |

Every AI answer shows a badge: **🔒 On this device** or **☁️ Cloud**, with the response time.

## How hybrid inference is used
- All AI calls go through `firebase/ai` (`getAI`, `getGenerativeModel`, `generateContent`), with **App Check** enabled.
- Default mode is `InferenceMode.PREFER_ON_DEVICE`, with expected input and output languages `en` and `es`.
- **Privacy-aware routing:** scenarios marked as personal (doctor, bank) automatically switch to `ONLY_ON_DEVICE` when Gemini Nano is available. Their text is never sent to the cloud.
- The learner can choose **Hybrid**, **Device only** or **Cloud only** in Settings.
- Every prompt is a **single-turn** prompt (the conversation history is included in the prompt), so it works with the on-device model, which doesn't support multi-turn chat.
- **Structured output:** on-device requests use a JSON Schema `responseConstraint`; cloud requests use `responseMimeType: application/json`.
- `initializeDeviceModel()` is called on a user gesture to download Gemini Nano, and its progress is shown in the header.
- `response.inferenceSource` (`on_device` / `in_cloud`) drives the badges and the statistics.

## Privacy & safety
- No accounts, no ads, no tracking. Progress is stored only in the browser (`localStorage`).
- The prompts tell the model to stay respectful, never ask for or invent real personal data, and treat everything as language practice, not medical, legal or financial advice.
- Voice input uses the browser's built-in speech recognition, and read-aloud uses the device's speech synthesis.

## Run it yourself
1. Create a Firebase project. In **AI Services › AI Logic**, click **Get started** and choose the **Gemini Developer API**.
2. Register a **Web app** and copy its config object.
3. In **App Check**, register the web app. Either create a **reCAPTCHA Enterprise** key, or add a **debug token** (*Apps › ⋮ › Manage debug tokens*).
4. In `index.html`, fill in `FIREBASE_CONFIG`, plus `RECAPTCHA_ENTERPRISE_SITE_KEY` or `APPCHECK_DEBUG_TOKEN`.
5. Serve the folder over HTTPS (for example with GitHub Pages) and open it in Chrome.
6. Optional, for on-device AI: use desktop Chrome 139 or newer, enable `chrome://flags/#prompt-api-for-gemini-nano-multimodal-input`, restart Chrome, then click **Prepare local model** in *Progress › AI mode*.

The Firebase JS SDK (v13.3.0: `firebase/app`, `firebase/app-check`, `firebase/ai`) is bundled inside `index.html`, so the app is a single file.

## Tech
Plain HTML, CSS and JavaScript (single file) · Firebase AI Logic (hybrid inference) · Firebase App Check · Web Speech API · Gemini Nano (Chrome Prompt API) · Gemini 3.5 Flash-Lite (cloud).

## License
[Apache License 2.0](LICENSE) © 2026 Rosa Laura Torres
