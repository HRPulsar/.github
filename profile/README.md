# HRPulsar

Open source talent and competency management. Competency frameworks, 360° feedback,
grade ladders, development plans, exams, and AI-assisted recruitment — one platform,
self-hosted or in the cloud.

**[hrpulsar/hrpulsar](https://github.com/hrpulsar/hrpulsar)** — the platform.
Python (FastAPI) + Next.js + PostgreSQL. AGPLv3, with a commercial cloud edition.

Try it:

```bash
git clone https://github.com/hrpulsar/hrpulsar.git
cd hrpulsar
cp .env.example .env   # set JWT_SECRET, POSTGRES_PASSWORD, an email provider
docker compose -f docker-compose.self-hosted.yml up -d --build
```

No lead forms, no "talk to sales". Clone it, run it, and if something breaks — open an issue.

- Live demo: [hrpulsar.com/demo](https://hrpulsar.com/demo)
- Docs: [hrpulsar.com/docs/features](https://hrpulsar.com/docs/features)
- Cloud: [hrpulsar.com](https://hrpulsar.com)
- Security: security@hrpulsar.com
