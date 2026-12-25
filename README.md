# Mustafa Yusuf Aksoy

Software developer in Istanbul. I build the ERP of a textile manufacturer (Node.js, MSSQL, Oracle) and the AI pipelines behind [Codewander](https://www.instagram.com/codewander), my content project. When something breaks in real work I measure it, fix it, and open-source the part others can use.

[X](https://x.com/codewandertech) · [Instagram](https://www.instagram.com/codewander) · [LinkedIn](https://www.linkedin.com/in/mustafayusufaksoy) · [Medium](https://medium.com/@mustafayusufaksoy) · [Portfolio](https://mustafayusufaksoyportfolio.vercel.app)

## Apps

- **[Vokaly](https://apps.apple.com/app/id6843450078)** (iPhone) turns articles, X posts and PDFs into audio. Share a link, pick Vokaly, and it reads the text to you while each word is highlighted. Swift and Node.js.
- **[KaizenAI](https://apps.apple.com/app/id6746869467)** (iPhone) logs your sets and meals, tracks estimated 1RM, and has a chat coach that can build and edit your workouts.

## Open source

| Project | What it is | Stars | Downloads |
|---|---|---|---|
| **[imzali-yilbasi-karti](https://github.com/mustafayusufaksoy/imzali-yilbasi-karti)** | A pop-up 3D New Year card a group signs together on their phones. Notes stay sealed on the server until midnight, each signature drops a gift under the tree. Zero-dependency Node.js server. | [![stars](https://img.shields.io/github/stars/mustafayusufaksoy/imzali-yilbasi-karti?style=flat-square&label=%E2%98%85&color=8da2fb)](https://github.com/mustafayusufaksoy/imzali-yilbasi-karti) | — |
| **[iphone-hat-koprusu](https://github.com/mustafayusufaksoy/iphone-hat-koprusu)** | Calls to the SIM in an Android phone ring on a SIM-less iPhone, and the iPhone can call out through that SIM. Voice SIP Agent + Shizuku + free Linphone accounts: no root, no cable, no paid service. | [![stars](https://img.shields.io/github/stars/mustafayusufaksoy/iphone-hat-koprusu?style=flat-square&label=%E2%98%85&color=8da2fb)](https://github.com/mustafayusufaksoy/iphone-hat-koprusu) | — |
| **[colab-nb-runner](https://github.com/mustafayusufaksoy/colab-nb-runner)** | Run a Jupyter notebook cell by cell in a Google Colab session from your terminal. Survives dropped connections, never starts a cell twice, shows output live. `pip install colab-nb-runner` | [![stars](https://img.shields.io/github/stars/mustafayusufaksoy/colab-nb-runner?style=flat-square&label=%E2%98%85&color=8da2fb)](https://github.com/mustafayusufaksoy/colab-nb-runner) | [![downloads](https://static.pepy.tech/badge/colab-nb-runner)](https://pepy.tech/projects/colab-nb-runner) |
| **[turkce-asr-ozel-isim](https://github.com/mustafayusufaksoy/turkce-asr-ozel-isim)** | Fixes misheard Turkish people and company names in Whisper and WhisperX transcripts. The model only picks a candidate number, so it cannot invent a name. `pip install turkce-asr-ozel-isim` | [![stars](https://img.shields.io/github/stars/mustafayusufaksoy/turkce-asr-ozel-isim?style=flat-square&label=%E2%98%85&color=8da2fb)](https://github.com/mustafayusufaksoy/turkce-asr-ozel-isim) | [![downloads](https://static.pepy.tech/badge/turkce-asr-ozel-isim)](https://pepy.tech/projects/turkce-asr-ozel-isim) |

## How these came about

- **Vokaly** came from saving posts on X and never reading them. Now I listen to them in traffic on the way to work.
- **imzali-yilbasi-karti** started as a card I made with Claude for New Year. To let everyone sign it from their phones without spoiling the surprise, I moved it to my own server and kept the notes sealed until midnight.
- **colab-nb-runner** started as a script in a podcast clipping pipeline. Long GPU cells kept dying with the connection, and a failed notebook could exit with code 0.
- **turkce-asr-ozel-isim** came from the same pipeline: Whisper wrote "ikaz" for the company ikas and "Ulan Moğlu" for Namoğlu, and asking an LLM to fix names it did not know only made new ones up.
- **iphone-hat-koprusu** came from carrying two phones: my iPhone's IMEI isn't registered in Turkey, so the SIM stays in an Android at home and its calls now reach the iPhone over the internet.
