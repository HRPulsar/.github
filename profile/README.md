# HRPulsar

**People own the work. Even when agents do it.**

HRPulsar is where a company decides which work goes to AI agents and who answers for it.
Describe a process and see which steps an agent can take, which stay with people,
and who checks the agent's work.

The HR in HRPulsar is not Human Resources. It is Human Responsibility: an agent can take
a step of the work, and a person still answers for it.

**[hrpulsar/hrpulsar](https://github.com/hrpulsar/hrpulsar)** — the platform.
Python (FastAPI) + Next.js + PostgreSQL. AGPLv3, with a commercial cloud edition.

Try it:

```bash
git clone https://github.com/hrpulsar/hrpulsar.git
cd hrpulsar
cp .env.example .env   # set JWT_SECRET, POSTGRES_PASSWORD, an email provider
docker compose -f docker-compose.self-hosted.yml up -d --build
```

- Live demo: [hrpulsar.com/demo](https://hrpulsar.com/demo)
- Docs: [hrpulsar.com/docs/features](https://hrpulsar.com/docs/features)
- Cloud: [hrpulsar.com](https://hrpulsar.com)
- Security: security@hrpulsar.com
