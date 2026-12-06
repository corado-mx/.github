# corado-mx

A personal platform I'm building in the open to deploy and run my own apps on corado.mx.
It's a hobby project with production engineering in mind. The plan includes TypeScript services
with clear boundaries, nightly and stable releases, feature flags, error tracking and automated tests.

It's fully built with AI agents. Claude (through Claude Code) and Gemini (through Antigravity) write the
code, the tests and the docs, and they review each other's work. I set the direction and approve every change.

Work has just started. These repositories will appear here as they're set up:

| Repository | What it will hold |
|---|---|
| `atelier` | Shared instructions and conventions for the AI coding agents that help build this project |
| `platform` | The service that deploys and configures apps, its shared code libraries, and a starter app |
| `ops` | Server, DNS and backup setup, written as code |
