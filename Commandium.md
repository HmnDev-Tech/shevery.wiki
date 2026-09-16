# Commandium AI

**Commandium** turns plain words into shell commands: type *"list apps using the most battery"*, get back a ready `cmd`/`dumpsys` line for [[Comput]]. It also powers failure explanations.

## Providers
AI providers are managed in **Settings → AI provider** (list / set active / add / delete). Each provider stores:
- base URL (OpenAI-compatible `/chat/completions` + `/models`),
- model name, API key.

Keys are encrypted with AES/GCM in the AndroidKeyStore (alias `SheveryGeminiKey`) — never stored in plain text.

### Built-in presets (11)
OpenRouter, OpenAI, DeepSeek, Groq, Mistral, Google Gemini (via the OpenAI-compatible `.../v1beta/openai` endpoint), Together, NVIDIA NIM, Cerebras, xAI, DeepInfra — plus fully Custom. Invalid URLs are rejected by validation.

### Models
- The model list is fetched from the provider (`GET /models`), cached 24 h (max 5000 entries), filtered to text models (image/audio/embedding/realtime models hidden), Google GA models sorted first.
- Timeouts: 15 s connect / 120 s read (long generations need it). HTTP errors surface actionable hints (401/403/429/5xx).

## Safety rails
- `CommandSanitizer`: strips `<thinking>` blocks and code fences, keeps only the first non-empty line.
- System prompt constrains the model to on-device toybox tools (`pm`, `am`, `dumpsys`, `settings`, `cmd`, `getprop`) and forbids desktop-Linux-isms (`apt`, `systemctl`, `iptables`).
- With *recommand* on, generated commands require your tap before execution.
