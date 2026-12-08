# Nabeh

[![CI](https://github.com/fukubie/Nabeh/actions/workflows/ci.yml/badge.svg)](https://github.com/fukubie/Nabeh/actions/workflows/ci.yml)

A quiet helper for your meetings. Keep it open on a second screen during any call (Zoom, Meet, Teams, Slack…). It listens, whispers short tips on what to say next, and takes notes for you.

## Start

```bash
npm install
npm run dev
```

Open **http://localhost:3000** in **Chrome or Edge** and allow the microphone.

You also need an AI model, either:
- **Ollama** running on your computer (free, local), or
- an **OpenAI**, **Anthropic** or **OpenRouter** API key.

## Use

- **Settings:** the gear icon (top-right) or **Ctrl/⌘ + .**. Pick your model, paste a key, and add notes you don't want to forget before the meeting.
- **Tips** fade in on the screen and fade out after ~20 seconds.
- **Dot (bottom-left):** green = listening, gray = paused, amber = problem (hover to see why). Click it to pause.
- **Notes** save automatically to `notes/current-meeting.md`. Download them or start a new meeting from Settings.
- **No meeting?** Turn on **Simulate transcript** in Settings to try it out.

## Using headphones

In microphone mode, Nabeh only hears what your microphone hears. With headphones, that is usually just you, so it misses the other side of the call.

- **Use speakers.** This is the simplest option: the microphone picks up both sides.
- **Use Screenpipe as the audio source.** It also records your system audio, so Nabeh hears the other side too. Screenpipe even labels speakers as `[You]` and `[Other]`. See [Screenpipe](https://github.com/mediar-ai/screenpipe).

## Using a Phone or Tablet as a Second Screen

- Connect your phone or tablet and computer to the same Wi-Fi network.
- Start the development server with `npm run dev -- --hostname 0.0.0.0`.
- Find your computer's local IPv4 address: Windows `ipconfig`, macOS `ipconfig getifaddr en0`, Linux `hostname -I`.
- HTTPS is required for microphone access when connecting through a local network IP address.
- Install [mkcert](https://github.com/FiloSottile/mkcert), run `mkcert -install`, and generate a certificate for your computer's IP using `mkcert -cert-file phone.pem -key-file phone-key.pem <your-computer-ip>`.
- Start Next.js with `--experimental-https --experimental-https-key phone-key.pem --experimental-https-cert phone.pem --experimental-https-ca rootCA.pem`.
- Install the mkcert root CA certificate (`rootCA.pem`) on your phone or tablet, then open `https://<your-computer-ip>:3000` in Chrome or Edge. If prompted, accept the certificate warning to continue, then allow microphone access.
- Model selection, API keys and other settings are stored per browser; configure them separately on your phone or tablet.

## Troubleshooting

- **Amber dot / microphone blocked:** Click the lock icon in the browser address bar, allow microphone access, and reload the page.
- **Couldn't reach model:** Make sure Ollama is running and the model is downloaded. For the default model, run `ollama pull llama3.1`.
- **Missing API key:** Paste your key in Settings, or add it to `.env.local` using the variable names in `.env.local.example`.
- **Nothing heard with headphones:** See [Using headphones](#using-headphones) for audio source options.
- **Firefox or Safari:** Microphone mode requires Chrome or Edge.

# Screenshot
<img width="1912" height="1082" alt="Screenshot 2026-11-26 145425" src="https://github.com/user-attachments/assets/3912bc6d-c681-4841-9fbf-e0a9a412626a" />


## Privacy

Nabeh runs on your computer. Transcripts go only to the AI provider you pick (with Ollama, nothing leaves your machine). In Chrome, microphone mode uses Google's speech service. Details are in [SECURITY.md](SECURITY.md). Accessibility commitment and known limits: [ACCESSIBILITY.md](ACCESSIBILITY.md).

## Contributing

New contributors are welcome. Start with a [good first issue](https://github.com/fukubie/Nabeh/labels/good%20first%20issue) and read [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE): free to use, change and share.
