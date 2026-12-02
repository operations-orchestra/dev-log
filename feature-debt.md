# Feature debt

Shortcuts we took knowingly and intend to pay back. One section per component. Each entry says what the shortcut is, what paying it back means, and where it was decided.

## Anonymizer

- **`RawRecord` is imported across repositories** (`adapters.base` in `example-device`, through the pixi `PYTHONPATH`). *Pay back:* move the shared record types into `utils` or a small shared package. *(dev-plan Q11)*
- **The anonymizer has no environment of its own.** Its tests run from a pixi task in `example-device`. *Pay back:* give it its own `pixi.toml`, or a workspace-level one. *(dev-plan Q11)*
- **There is no CMS-backed `PeopleDirectory` and no daily refresh.** *Pay back:* implement the CMS directory, a refreshed snapshot held in memory only, and the scheduler. *(dev-plan Q13)*
- **The shift list is read once at start-up.** A shift file added or corrected afterwards is seen only after a restart, and a shift list kept up to date day by day needs one. *Pay back:* a `refresh()` like the people directory's, which swaps in the new list only when every file is valid, called on the same schedule as the directory refresh. *(anonymizer dev-plan step 3)*
- **`on_shift()` scans every shift on each lookup.** That is fine for the toy experiments, but slow for years of shift files and two lookups per record. *Pay back:* an interval index (shifts sorted by start, with a running maximum end, searched with `bisect`) behind the same `on_shift()` interface. *(anonymizer dev-plan step 3)*
- **Name-like jargon is not handed to Pass 2.** The glossary terms that are also personal names (ALICE, ANN, BRAN, BU, FU, MAO, PInG, ROB, RoI, SUSY, Victor) are kept out of `jargon.txt`, so Pass 1 matches them only as names. *Pay back:* when Pass 2 is designed, give it these terms (a tracked `ambiguous_jargon.txt`, or hints from Pass 1) so the model decides term or person from context. *(anonymizer dev-plan step 5)*
- **Pass 2 is a stub.** *Pay back:* the team vote on the model (design, open section), then the real client and the failure behaviour. *(design 2026-11-20)*
- **The matcher rebuilds its trie and regexes on every call.** `match()` takes the variants and compiles the exact-form trie and the short-name regex each time, which repeats work for every record of the same shift. *Pay back:* a compiled matcher object built once per set of people on shift, next to the variants cache of step 10. *(anonymizer dev-plan step 7)*
- **Fuzzy matching compares every token with every fuzzy variant**, one Damerau-Levenshtein call each (length-filtered). Fine for log entries and a dozen people on shift; slow for long texts or large crews. *Pay back:* `rapidfuzz.process.cdist` or a length-bucketed index, if the toy experiment (step 11) shows it matters. *(anonymizer dev-plan step 7)*
