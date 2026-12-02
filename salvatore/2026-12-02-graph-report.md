# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 69 files · ~68,505 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 91 files seen (24%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1374 nodes · 3283 edges · 64 communities (50 shown, 14 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 287 edges (avg confidence: 0.89)
- Token cost: 450,718 input · 0 output

## Community Hubs (Navigation)
- test_shiftlist.py
- agent.py
- Viewer HTTP API
- Viewer App Script
- Synthetic Event Generator
- RecordStore
- Entry
- QueryLog
- confidence.py
- test_viewer.py
- linker.py
- LLM Profile Config
- RawRecord
- plot_element
- generator.py
- RecordTools
- test_types.py
- normalise
- test_matcher.py
- ModelBrain
- test_variants.py
- precedents.py
- Viewer Rendering Helpers
- DqmArchive
- shiftlist.py
- install-tools.sh
- setup-workspace.sh
- generate
- StoredEntry
- store.py
- matcher.py
- plan.py
- orchestra_cli.py
- Viewer Navigation
- person_variants
- pytest
- .get
- dataclasses
- test_replace.py
- ControlArchive
- match
- test_wordlists.py
- server.py
- replace.py
- normalise.py
- variants
- make_server
- role_token
- quality.py
- Viewer Page Mounting
- Viewer Charts
- _describe_module
- trigger_for
- mark_on_shift
- As-of Store Tests
- test_agent.py
- json
- Viewer Entry Rendering

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `match()` - 64 edges
3. `Person` - 39 edges
4. `_Gen` - 34 edges
5. `normalise()` - 32 edges
6. `variants()` - 31 edges
7. `YamlPeopleDirectory` - 30 edges
8. `person_variants()` - 30 edges
9. `generate()` - 29 edges
10. `ShiftList` - 25 edges

## Surprising Connections (you probably didn't know these)
- `test_git_holds_only_an_example_without_keys()` --calls--> `load_profiles()`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/llm_config.py
- `_brain()` --uses--> `ScriptedBrain`  [INFERRED]
  example-device/orchestra_cli.py → orchestrator/orchestrator/agent.py
- `_demo()` --uses--> `ScriptedBrain`  [INFERRED]
  example-device/orchestra_cli.py → orchestrator/orchestrator/agent.py
- `run()` --uses--> `ScriptedBrain`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/agent.py
- `agent()` --uses--> `ScriptedBrain`  [INFERRED]
  example-device/viewer/api.py → orchestrator/orchestrator/agent.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (64 total, 14 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.09
Nodes (39): ShiftFileError, ShiftList, crew(), example(), handover(), one(), people(), shift() (+31 more)

### Community 1 - "agent.py"
Cohesion: 0.27
Nodes (6): test_confidence_learns_from_reviews_and_evidence(), Citation, ScriptedBrain, score(), Settings, verdict()

### Community 2 - "Viewer HTTP API"
Cohesion: 0.09
Nodes (30): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+22 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "Synthetic Event Generator"
Cohesion: 0.12
Nodes (5): _Gen, Fault, status_changes(), StatusRule, write_archive()

### Community 6 - "Entry"
Cohesion: 0.13
Nodes (5): Series, Sparsifier, StatusRule, Entry, overlaps()

### Community 7 - "QueryLog"
Cohesion: 0.19
Nodes (5): test_check_rejects_a_citation_no_tool_returned(), check(), Proposal, Call, QueryLog

### Community 8 - "confidence.py"
Cohesion: 0.26
Nodes (6): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature()

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "LLM Profile Config"
Cohesion: 0.12
Nodes (9): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile (+1 more)

### Community 12 - "RawRecord"
Cohesion: 0.07
Nodes (10): Anonymizer, strip_author(), test_strip_author(), CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord (+2 more)

### Community 13 - "plot_element"
Cohesion: 0.09
Nodes (12): describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick(), show_incident() (+4 more)

### Community 15 - "generator.py"
Cohesion: 0.14
Nodes (7): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), build_model(), DeviceModel, write_model()

### Community 16 - "RecordTools"
Cohesion: 0.12
Nodes (6): test_the_agent_sees_nothing_after_the_moment(), Brain, diagnose(), Trigger, RecordTools, ToolResult

### Community 17 - "test_types.py"
Cohesion: 0.11
Nodes (22): Pass1Result, _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name(), test_example_counts_match_its_tokens() (+14 more)

### Community 18 - "normalise"
Cohesion: 0.15
Nodes (20): family_parts(), normalise(), particle_forms(), variant_forms(), test_a_collapsed_run_maps_back_to_the_whole_run(), test_a_soft_hyphen_is_dropped(), test_a_span_inside_an_expanded_char_covers_the_whole_char(), test_every_word_round_trips() (+12 more)

### Community 19 - "test_matcher.py"
Cohesion: 0.16
Nodes (19): possessive(), test_a_common_word_at_a_sentence_or_line_start_is_a_hint(), test_a_common_word_capitalised_mid_sentence_is_replaced(), test_a_common_word_in_all_caps_is_a_hint(), test_a_common_word_in_lower_case_mid_sentence_is_an_ordinary_word(), test_a_short_name_inside_a_full_name_is_not_matched_twice(), test_adjacent_hits_of_one_person_merge(), test_an_opening_bracket_mid_sentence_is_not_a_sentence_start() (+11 more)

### Community 20 - "ModelBrain"
Cohesion: 0.15
Nodes (6): seen(), _fake_model(), do_POST(), test_model_brain_citations_are_checked(), test_model_brain_speaks_the_tool_calling_protocol(), ModelBrain

### Community 21 - "test_variants.py"
Cohesion: 0.12
Nodes (31): Person, test_person_collections_become_tuples(), test_person_collections_default_to_empty_tuples(), forms(), fuzzy_forms(), short_forms(), test_a_capitalised_nickname_is_a_name(), test_aliases() (+23 more)

### Community 22 - "precedents.py"
Cohesion: 0.17
Nodes (10): precedents(), replay(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary() (+2 more)

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 24 - "DqmArchive"
Cohesion: 0.11
Nodes (4): DqmArchive, test_quality_numbers_stay_in_the_source_only_changes_are_entries(), _call(), handle_api()

### Community 25 - "shiftlist.py"
Cohesion: 0.06
Nodes (18): _apply_overlay(), _build(), _File, _names(), PeopleDirectory, _person(), _read_directory(), _epoch() (+10 more)

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "generate"
Cohesion: 0.13
Nodes (12): preset(), generate(), SizeBudgetError, store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused(), test_different_seed_gives_different_record() (+4 more)

### Community 30 - "StoredEntry"
Cohesion: 0.14
Nodes (3): _entry(), StoredEntry, short_text()

### Community 32 - "store.py"
Cohesion: 0.13
Nodes (3): IncidentView, LinkView, PartRef

### Community 33 - "matcher.py"
Cohesion: 0.10
Nodes (15): _covers(), _email(), _exact(), _fuzzy(), _limit(), _merge(), _outside(), _overlap() (+7 more)

### Community 34 - "plan.py"
Cohesion: 0.23
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "orchestra_cli.py"
Cohesion: 0.20
Nodes (16): _as_of(), _ask(), _brain(), _demo(), _export_static(), _info(), main(), _open() (+8 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "person_variants"
Cohesion: 0.12
Nodes (12): _directory_spellings(), _given_forms(), _given_initials(), _initial_forms(), _is_initials(), _is_short(), person_variants(), Variant (+4 more)

### Community 38 - "pytest"
Cohesion: 0.05
Nodes (41): PeopleFileError, YamlPeopleDirectory, test_fixture_path_refuses_real_file_names(), test_fixture_path_refuses_to_leave_fixtures(), example(), _ListDirectory, merged(), test_a_class_missing_a_method_is_not_a_directory() (+33 more)

### Community 39 - ".get"
Cohesion: 0.11
Nodes (22): on_shift(), test_loads_the_example_directory(), test_overlay_adds_nicknames_spellings_aliases(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged(), test_without_overlay_the_overlay_fields_are_empty(), test_the_example_lists_only_synthetic_people() (+14 more)

### Community 40 - "dataclasses"
Cohesion: 0.12
Nodes (5): Anonymized, test_pass1_result_fields_in_q8_order(), test_span_fields_in_q8_order(), Summarizer, Summary

### Community 41 - "test_replace.py"
Cohesion: 0.12
Nodes (27): author_role(), pass2(), rewrite_fields(), directory(), model_span(), on_shift(), run(), test_a_common_word_author_is_still_the_person() (+19 more)

### Community 42 - "ControlArchive"
Cohesion: 0.10
Nodes (6): ControlArchive, end(), test_archive_reads_respect_as_of(), test_lv_trip_is_preceded_by_a_falling_voltage(), mean_voltage(), test_the_record_holds_no_time_series()

### Community 43 - "match"
Cohesion: 0.12
Nodes (19): match(), found(), test_a_known_address_is_an_email_span_of_its_owner(), test_an_address_is_compared_folded(), test_an_alias_in_another_script(), test_an_exact_spelling_is_not_reported_as_fuzzy(), test_any_other_address_is_an_email_span_with_no_owner(), test_full_names_in_both_orders() (+11 more)

### Community 44 - "test_wordlists.py"
Cohesion: 0.08
Nodes (19): common_words(), load_word_lists(), fixture_path(), fixtures_dir(), _no_real_data_env(), _entries(), test_common_en_has_the_words_that_are_also_given_names(), test_common_en_holds_lower_case_words_only() (+11 more)

### Community 45 - "server.py"
Cohesion: 0.18
Nodes (7): package_dir(), source_path(), make_handler(), do_GET(), do_POST(), _send(), source_page()

### Community 46 - "replace.py"
Cohesion: 0.16
Nodes (8): Matches, _edit(), _merged(), pass1(), _rewrite(), _shift(), Span, test_offsets_after_several_replacements_of_different_lengths()

### Community 47 - "normalise.py"
Cohesion: 0.19
Nodes (5): _clusters(), _combines(), _fold(), _is_accent(), Normalised

### Community 48 - "variants"
Cohesion: 0.16
Nodes (17): variants(), spans(), test_a_form_of_two_people_on_shift_is_a_shared_name(), test_a_fuzzy_hit_on_a_common_word_is_a_hint(), test_a_fuzzy_hit_on_a_name_that_is_itself_a_word_is_a_hint(), test_a_loser_keeps_only_the_part_nothing_replaced(), test_a_match_within_the_winner_is_not_a_hint(), test_a_shared_name_next_to_one_persons_name_merges_to_that_person() (+9 more)

### Community 49 - "make_server"
Cohesion: 0.24
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 50 - "role_token"
Cohesion: 0.22
Nodes (7): role_token(), shared_roles(), test_no_one_on_shift_or_no_owner_gives_person(), test_no_shared_role_gives_person(), test_one_person_with_several_roles(), test_shared_roles_keep_the_first_persons_order(), test_the_roles_two_people_share()

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 63 - "test_agent.py"
Cohesion: 0.24
Nodes (9): call(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known(), test_git_holds_only_an_example_without_keys() (+1 more)

### Community 68 - "json"
Cohesion: 0.32
Nodes (5): test_static_demo_holds_the_finished_record_and_every_replay_step(), build_bundle(), put(), export(), key()

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

## Knowledge Gaps
- **14 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `store.py`, `Viewer HTTP API`, `pytest`, `QueryLog`, `confidence.py`, `linker.py`, `LLM Profile Config`, `plot_element`, `As-of Calendar Reads`, `generator.py`, `RecordTools`, `precedents.py`, `trigger_for`, `generate`, `StoredEntry`?**
  _High betweenness centrality (0.133) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.09195402298850575 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `Synthetic Event Generator` to `plan.py`, `generate`, `generator.py`?**
  _High betweenness centrality (0.037) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `_Gen` (e.g. with `DeviceConfig` and `DeviceModel`) actually correct?**
  _`_Gen` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.09468599033816426 - nodes in this community are weakly interconnected._
- **Why does `ControlArchive` connect `ControlArchive` to `orchestra_cli.py`, `server.py`, `DqmArchive`, `generate`, `test_agent.py`?**
  _High betweenness centrality (0.031) - this node is a cross-community bridge._