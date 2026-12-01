# Feature debt

Shortcuts we took knowingly and intend to pay back. One section per component. Each entry says what the shortcut is, what paying it back means, and where it was decided.

## Anonymizer

- **`RawRecord` is imported across repositories** (`adapters.base` in `example-device`, through the pixi `PYTHONPATH`). *Pay back:* move the shared record types into `utils` or a small shared package. *(dev-plan Q11)*
- **The anonymizer has no environment of its own.** Its tests run from a pixi task in `example-device`. *Pay back:* give it its own `pixi.toml`, or a workspace-level one. *(dev-plan Q11)*
- **There is no CMS-backed `PeopleDirectory` and no daily refresh.** *Pay back:* implement the CMS directory, a refreshed snapshot held in memory only, and the scheduler. *(dev-plan Q13)*
- **Pass 2 is a stub.** *Pay back:* the team vote on the model (design, open section), then the real client and the failure behaviour. *(design 2026-11-20)*
