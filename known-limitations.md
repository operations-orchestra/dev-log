# Known limitations

Things the code does not do, **on purpose or for now**, that a user of its output should know. One section per component. Each entry says what is limited, why, and where it was decided.

## Anonymizer

- **Pass 1 only matches people on shift** at `t_event` or `t_recorded`. Anyone else named in a record is left to Pass 2. *(design 2026-11-20)*
- **"On shift" means listed in a shift file, for the whole window.** Someone who came early, stayed late, or swapped shifts without the file being changed is matched at the wrong times or not at all, and catching them depends on Pass 2. Pass 1's recall is only as good as the shift list. *(anonymizer dev-plan step 3)*
- **Shift times are local, never UTC with an offset.** A shift file gives `start` and `end` as local times with no offset, in the zone named by its required `timezone` field. A file written in UTC says `timezone: UTC`. A time such as `07:00Z` or `07:00+01:00` stops start-up, so a file cannot name two zones that disagree. *(anonymizer dev-plan step 3)*
- **Around a daylight-saving change, shift windows err on the wide side.** A local time that happens twice (the clock falls back) takes the earlier instant for `start` and the later for `end`, so for that hour more people count as on shift. A local time that never happens (the clock springs forward) stops start-up. *(anonymizer dev-plan step 3)*
- **Accent stripping covers the combining diacritics only** (Latin, Greek and Cyrillic accents, the U+0300 blocks). Other combining marks are kept, since they are part of the letter in Indic scripts; so Arabic or Hebrew vowel marks (a shadda in محمّد) are not stripped, and such a name written with and without them does not match exactly. Catching it depends on fuzzy matching or Pass 2. *(anonymizer dev-plan step 4)*
- **Conjoining Hangul jamo are not composed across characters.** Text is folded one character (with its combining marks) at a time, so a Korean name typed as separate jamo does not fold to the same form as the precomposed name in the directory. Precomposed Hangul, the normal form, is unaffected. *(anonymizer dev-plan step 4)*
- **Hyphens, dashes and white space all fold to one space**, so Li-Hua, Li Hua and "Li – Hua" compare equal, and so do "HB01–HB04" and "HB01 HB04". A name split across two lines still matches. *(anonymizer dev-plan step 4)*
- **Each part of a compound family name is matched on its own.** Espinoza García is found as "Espinoza" or "García" too, because a log usually writes only one. A part that is also someone else's family name, or a common word (Santos, Cruz), can therefore be replaced or held as a hint where it names no one on shift. *(anonymizer dev-plan step 4)*
- **Initials are never generated.** They match only when listed as a nickname in the overlay, because HB, HE, HF and HO are detector names. *(design 2026-11-20)*
- **There is no built-in nickname table** (Bill = William). Nicknames come only from the overlay, since such tables are English-centric. *(design 2026-11-20)*
- **The word lists are English and HEP jargon.** The ambiguous-word check does not know ordinary words in other languages. *(dev-plan Q3)*
- **The people directory is YAML only**, read once at start-up, with no daily refresh. It is suited to toy experiments, not production. *(dev-plan Q13)*
- **Every person needs a family name and a given name, and an integer id.** A person known by a single name cannot be listed in the YAML directory, so Pass 1 never matches them and catching them depends on Pass 2. A collaboration with string ids needs its own `PeopleDirectory`. *(anonymizer dev-plan step 2)*
- **Keys in `fields` are not scanned**, only values. *(dev-plan Q12)*
- **Common-word single names use a position rule, tentatively.** A name that is also a word (Mark, Will, Rose) is replaced only when it is capitalised mid-sentence. At the start of a sentence or line, or in all caps, it becomes a hint, so catching it depends on Pass 2. Expect to retune this after the toy experiments. *(dev-plan Q15)*
- **The audit sample is kept as raw text in a local, git-ignored folder.** That is fine for toy experiments, but production needs another approach: access control, retention and deletion, and where reviewers work. *(dev-plan Q19)*
