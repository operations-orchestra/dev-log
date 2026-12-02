# Known limitations

Things the code does not do, **on purpose or for now**, that a user of its output should know. One section per component. Each entry says what is limited, why, and where it was decided.

## Anonymizer

- **Pass 1 only matches people on shift** at `t_event` or `t_recorded`. Anyone else named in a record is left to Pass 2. *(design 2026-11-20)*
- **Initials are never generated.** They match only when listed as a nickname in the overlay, because HB, HE, HF and HO are detector names. *(design 2026-11-20)*
- **There is no built-in nickname table** (Bill = William). Nicknames come only from the overlay, since such tables are English-centric. *(design 2026-11-20)*
- **The word lists are English and HEP jargon.** The ambiguous-word check does not know ordinary words in other languages. *(dev-plan Q3)*
- **The people directory is YAML only**, read once at start-up, with no daily refresh. It is suited to toy experiments, not production. *(dev-plan Q13)*
- **Every person needs a family name and a given name, and an integer id.** A person known by a single name cannot be listed in the YAML directory, so Pass 1 never matches them and catching them depends on Pass 2. A collaboration with string ids needs its own `PeopleDirectory`. *(anonymizer dev-plan step 2)*
- **Keys in `fields` are not scanned**, only values. *(dev-plan Q12)*
- **Common-word single names use a position rule, tentatively.** A name that is also a word (Mark, Will, Rose) is replaced only when it is capitalised mid-sentence. At the start of a sentence or line, or in all caps, it becomes a hint, so catching it depends on Pass 2. Expect to retune this after the toy experiments. *(dev-plan Q15)*
- **The audit sample is kept as raw text in a local, git-ignored folder.** That is fine for toy experiments, but production needs another approach: access control, retention and deletion, and where reviewers work. *(dev-plan Q19)*
