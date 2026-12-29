# oraclenew

## Status

This repository is documentation only. It holds a design and prompt suite for a planned application called **ORACLE — The Swarm Intelligence Broker**. There is no source code, build setup, test suite, or CI yet.

## Contents

- `oraclenewlovabledesigndoc.md` — a Lovable-style prompt suite. It has a master build order and nine prompts (0 through 8) that describe the intended design system, screens, data, and features.

## Planned architecture (from the design document)

- React 18 with TypeScript, Vite, Tailwind CSS, React Router v6.
- Framer Motion for animation, Recharts for financial charts, lucide-react icons, shadcn/ui components.
- An Alpaca API layer for broker connection and market data.
- A multi-agent "swarm" simulation, strategy builder, memory and learning layer, and an autopilot/agentic mode.
- Dark, institutional visual style.

The prompts describe the UI and mock data flow. A real backend and data model are not specified.

## Security notes

- The design document mentions Alpaca broker API access. Real API keys must never be placed in frontend code or committed to Git. Use a server-side proxy or edge function, keep keys in environment variables, and use paper-trading keys during development.
- No authentication, authorization, rate limiting, or audit logging design exists yet. Add these before any real trading or account data is connected.
- The prompts currently assume mock data. Do not move to live trading without explicit confirmation steps, order limits, and logging.

## Next steps

1. Create the application from the prompts, or split them into issue-sized tasks.
2. Design the backend boundary for Alpaca API calls and secrets.
3. Add authentication, tests, and CI once code exists.
4. Add a license file if the project will be shared.
