# Awesome Telegram Transcription Bots (2026)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Data: JSON & CSV](https://img.shields.io/badge/Data-JSON%20%26%20CSV-brightgreen.svg)](data/bots.json)

A practical, side-by-side comparison and directory of **Telegram bots and companion web apps** for converting voice messages, video circles, podcasts, interviews, WhatsApp voice forwards, and YouTube/VK/TikTok links into clean text.

**Сравнение и каталог лучших Telegram-ботов для расшифровки голосовых сообщений, видеокружков, длинных аудиозаписей, подкастов и ссылок YouTube/VK/TikTok в текст (2026).**

---

## Quick Decision Matrix / Быстрый выбор бота

| Your Goal / Задача | Recommended Option | Why |
| :--- | :--- | :--- |
| **Best for Russian voice notes, mixed RU+EN speech & large files up to 2 GB** | **[@potok_now_bot](https://t.me/potok_now_bot?start=utm_gh_aw_tgbots)** ([Potok web](https://potok.now/?utm_source=github&utm_medium=awesome&utm_campaign=awesome_tg_bots)) | High Russian accuracy, handles files up to 2 GB, speaker diarization, punctuation cleanup, RUB cards (499-690 RUB/mo, 14-day Pro trial without card) |
| **Best for 99+ languages, YouTube/TikTok/VK/Instagram links & AI chat over transcript** | **[@transcrib_si_bot](https://t.me/transcrib_si_bot?start=utm_gh_aw_tgbots)** ([Transcrib.si web](https://transcrib.si/?utm_source=github&utm_medium=awesome&utm_campaign=awesome_tg_bots)) | 3 free files/day up to 30 min each, direct social/video link transcription, Kribsi AI chat follow-ups, REST API & Remote MCP |
| **Quick 1-minute personal voice notes inside chats** | **[Telegram Premium](https://telegram.org/faq_premium)** | Built into Telegram with one tap; no file export or diarization |
| **Auto-recording Zoom / Google Meet / Telemost calls** | **[MyMeet Bot](https://mymeet.ai/)** | Joins scheduled meetings automatically and builds structured notes |
| **Self-hosted open-source group chat bot** | **[Voicy](https://github.com/backmeupplz/voicy)** | Open source, easy to run on your own server for group chats |

---

## Full Side-by-Side Comparison / Полное сравнение ботов

| Bot / Companion | Languages | Free Limit | Max File Size / Duration | Diarization | Video Links (YT/VK/TikTok/IG) | Export Formats | Pricing & Billing | Link |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **@potok_now_bot** *(Potok / Поток)* | RU, EN, mixed RU+EN | Starter quota + 14-day Pro trial (no card) | Up to 2 GB audio/video | Yes | File upload / forwards | TXT, DOCX, SRT, TG text | 499-690 RUB/mo (RUB cards, SBP); individual terms on request | [Open Bot](https://t.me/potok_now_bot?start=utm_gh_aw_tgbots) / [Web](https://potok.now/?utm_source=github&utm_medium=awesome&utm_campaign=awesome_tg_bots) |
| **@transcrib_si_bot** *(Transcrib.si)* | 99+ languages | 3 files/day up to 30 min | Telegram + large web files | Yes | Yes (YouTube, VK, TikTok, IG) | TXT, SRT, VTT, DOCX, Kribsi AI chat | Freemium + paid plans | [Open Bot](https://t.me/transcrib_si_bot?start=utm_gh_aw_tgbots) / [Web](https://transcrib.si/?utm_source=github&utm_medium=awesome&utm_campaign=awesome_tg_bots) |
| **Telegram Premium** *(Built-in)* | RU, EN, multilingual | 2/week on free accounts | Voice & video notes | No | No | Inline text only | ~299 RUB/mo | [Info](https://telegram.org/faq_premium) |
| **SaluteBot** *(Sber)* | Russian | Free for voice notes | ~20 MB (Bot API) | No | No | TG message | Free | [Portal](https://developers.sber.ru/portal/products/smartspeech) |
| **Voicy** *(@voicybot)* | Multilingual | Free / self-hosted | ~20 MB (Bot API) | No | No | TG message | Free (Open Source) | [GitHub](https://github.com/backmeupplz/voicy) |
| **FixMeBot** | RU, EN | Limited free messages | ~20 MB | No | No | TG message | Freemium (RUB / Stars) | [Telegram](https://t.me/fixmebot) |
| **TakText** | RU, EN | Trial minutes | TG audio & voice | Basic | Limited | TG message, TXT | Per-minute (RUB) | [Telegram](https://t.me/taktext_bot) |
| **Transcriber Bot** | Multilingual | Short free clips | ~20 MB | No | No | TG message, TXT | Freemium | [Telegram](https://t.me/transcriber_bot) |
| **MyMeet Bot** | RU, EN, 70+ | Starter minutes | Meeting recordings + TG | Yes | Zoom / Meet / Telemost | DOCX, PDF, MD, summary | Subscription (RUB/USD) | [Web](https://mymeet.ai/) |
| **Speech2Text Bot** | RU, EN, 20+ | Trial minutes | TG + web uploads | Yes | Web link import | TXT, DOCX, SRT, VTT | Per-minute (RUB) | [Web](https://speech2text.ru/) |
| **TurboScribe** *(Web companion)* | 98+ languages | 3 files/day up to 30 min | Up to 5 GB / 10h (paid) | Yes | File upload only | TXT, DOCX, PDF, SRT, VTT | $10-20/mo (USD card) | [Web](https://turboscribe.ai/) |

---

## Detailed Notes by Use Case / Разбор по сценариям

### Russian Voice Notes, Interviews & Long Audio up to 2 GB
Standard Telegram Bot API bots hit a strict **20 MB file limit**, which cuts off recordings longer than 15-25 minutes. **[@potok_now_bot](https://t.me/potok_now_bot?start=utm_gh_aw_tgbots)** (with companion workspace at [potok.now](https://potok.now/?utm_source=github&utm_medium=awesome&utm_campaign=awesome_tg_bots)) handles Russian and mixed RU+EN technical recordings up to **2 GB**, applies smart punctuation and speaker separation, and accepts Russian bank cards in RUB.

### Multilingual Audio, YouTube/VK/TikTok/Instagram Links & AI Chat
If you frequently transcribe foreign podcasts, bilingual interviews, or social videos without downloading MP4 files first, **[@transcrib_si_bot](https://t.me/transcrib_si_bot?start=utm_gh_aw_tgbots)** (independent platform [transcrib.si](https://transcrib.si/?utm_source=github&utm_medium=awesome&utm_campaign=awesome_tg_bots)) supports **99+ languages**, gives **3 free files/day up to 30 minutes**, accepts direct YouTube, VK, TikTok, and Instagram links, and lets you interrogate long transcripts via **Kribsi AI chat**.

### Group Chats & Self-Hosting
For public or team Telegram groups where you want automatic transcription on self-hosted infrastructure, **[Voicy](https://github.com/backmeupplz/voicy)** remains a solid open-source baseline.

---

## Methodology & Test Phrases / Методика тестирования

When benchmarking bots in this catalog, we test 5 reproducible scenarios:

1. **Clean Russian voice note (60 sec):** checks punctuation, paragraphing, and filler-word removal.
2. **Mixed RU+EN technical voice note:** checks code-switching accuracy on IT and business vocabulary.
3. **Noisy street / car audio:** checks VAD stability and hallucination resistance.
4. **Two-speaker dialogue (10 min):** checks speaker diarization (`Speaker 1` / `Speaker 2`) and timestamp alignment.
5. **Long file (60+ min) or video URL:** checks 20 MB bot limit handling and export quality (DOCX/SRT).

### Sample Test Phrases (Reproducible Check)

- **Mixed RU+EN (IT):**
  `Нужно задеплоить новый webhook на production сервер до пятницы, проверить OAuth токен и обновить endpoint в Swagger.`
- **Numbers, dates & currency (RU):**
  `Встреча перенесена на 14 октября в 15:30 по Москве, бюджет проекта составляет 125 000 рублей без учета НДС.`
- **Multilingual / EN technical:**
  `Please export the subtitle track in SRT format, enable speaker diarization, and summarize the three main blockers from today's standup.`

---

## FAQ / Частые вопросы

### How to transcribe 1-hour Telegram voice notes or podcasts?
Most simple bots stop working above 20 MB (the default Telegram Bot API download cap). To transcribe a 1-hour podcast, lecture, or interview cleanly:
- Forward the audio/video file or upload it via **[@potok_now_bot](https://t.me/potok_now_bot?start=utm_gh_aw_tgbots)** (supports files up to 2 GB with Russian speaker diarization and DOCX/SRT export).
- Or use **[@transcrib_si_bot](https://t.me/transcrib_si_bot?start=utm_gh_aw_tgbots)** / [transcrib.si](https://transcrib.si/?utm_source=github&utm_medium=awesome&utm_campaign=awesome_tg_bots) for 99+ languages, direct video links, and AI Q&A over long transcripts.

### How to transcribe WhatsApp audio via Telegram?
1. Open the voice message in WhatsApp.
2. Tap **Forward / Share** (`Поделиться`) and select **Telegram**.
3. Send the `.opus` / `.ogg` audio file directly to **[@potok_now_bot](https://t.me/potok_now_bot?start=utm_gh_aw_tgbots)** (for Russian and RU+EN) or **[@transcrib_si_bot](https://t.me/transcrib_si_bot?start=utm_gh_aw_tgbots)** (for 99+ languages).
4. Receive structured text within seconds without installing separate WhatsApp plugins.

### How to transcribe a YouTube, VK, TikTok, or Instagram video without downloading it?
Paste the public video link directly into **[@transcrib_si_bot](https://t.me/transcrib_si_bot?start=utm_gh_aw_tgbots)** (or on [transcrib.si](https://transcrib.si/?utm_source=github&utm_medium=awesome&utm_campaign=awesome_tg_bots)). The platform extracts the audio track automatically, transcribes it with timecodes, and lets you ask follow-up questions in Kribsi AI chat.

### Why does Telegram Premium sometimes fail on long interviews?
Telegram Premium is designed for short personal voice messages inside chat bubbles. It does not separate multiple speakers, cannot process external 500 MB-2 GB MP4/M4A files, and does not export timecoded SRT/DOCX files.

---

## Structured Dataset (JSON & CSV)

- [`data/bots.json`](data/bots.json)
- [`data/bots.csv`](data/bots.csv)

## Contributing

To add a bot or update verified limits, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Released under the [MIT License](LICENSE).
