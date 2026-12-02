# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 67 files · ~66,229 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 89 files seen (25%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1315 nodes · 3106 edges · 64 communities (47 shown, 17 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 286 edges (avg confidence: 0.89)
- Token cost: 450,718 input · 0 output

## Community Hubs (Navigation)
- test_shiftlist.py
- agent.py
- Viewer HTTP API
- Viewer App Script
- Synthetic Event Generator
- RecordStore
- test_store.py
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
- Anonymized
- test_lv_trip_is_preceded_by_a_falling_voltage
- handle_api
- test_wordlists.py
- server.py
- _field_notes
- normalise.py
- test_conftest.py
- make_server
- DeviceConfig
- _ListDirectory
- Viewer Page Mounting
- Viewer Charts
- _exact
- Normalised
- fixture
- As-of Store Tests
- test_agent.py
- json
- Viewer Entry Rendering

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `match()` - 59 edges
3. `Person` - 36 edges
4. `_Gen` - 34 edges
5. `normalise()` - 30 edges
6. `person_variants()` - 30 edges
7. `generate()` - 29 edges
8. `YamlPeopleDirectory` - 28 edges
9. `ShiftList` - 25 edges
10. `variants()` - 24 edges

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

## Communities (64 total, 17 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.10
Nodes (38): ShiftFileError, ShiftList, crew(), example(), handover(), one(), shift(), test_a_local_time_that_does_not_exist_stops_start_up() (+30 more)

### Community 1 - "agent.py"
Cohesion: 0.21
Nodes (8): test_confidence_learns_from_reviews_and_evidence(), Brain, diagnose(), ScriptedBrain, Trigger, score(), Settings, verdict()

### Community 2 - "Viewer HTTP API"
Cohesion: 0.09
Nodes (31): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+23 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "Synthetic Event Generator"
Cohesion: 0.16
Nodes (3): _Gen, Fault, to_iso()

### Community 5 - "RecordStore"
Cohesion: 0.05
Nodes (4): RecordStore, scope(), meta(), profiles()

### Community 6 - "test_store.py"
Cohesion: 0.09
Nodes (13): _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once(), test_opened_record_is_read_only() (+5 more)

### Community 7 - "QueryLog"
Cohesion: 0.24
Nodes (4): test_check_rejects_a_citation_no_tool_returned(), check(), Proposal, QueryLog

### Community 8 - "confidence.py"
Cohesion: 0.18
Nodes (9): StoredEntry, learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), symptom_kind() (+1 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "LLM Profile Config"
Cohesion: 0.13
Nodes (8): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile, read_keys_file()

### Community 12 - "RawRecord"
Cohesion: 0.08
Nodes (8): Anonymizer, CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter, SourceAdapter

### Community 13 - "plot_element"
Cohesion: 0.10
Nodes (11): describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick(), show_incident() (+3 more)

### Community 15 - "generator.py"
Cohesion: 0.17
Nodes (3): build_model(), DeviceModel, write_model()

### Community 16 - "RecordTools"
Cohesion: 0.19
Nodes (3): test_the_agent_sees_nothing_after_the_moment(), RecordTools, ToolResult

### Community 17 - "test_types.py"
Cohesion: 0.14
Nodes (18): Pass1Result, _call_kwargs(), _span(), test_example_author_role_is_the_role_of_their_own_name(), test_example_counts_match_its_tokens(), test_example_output_keeps_no_address(), test_pass1_hints_index_the_rewritten_text(), test_pass1_result_is_frozen_and_holds_tuples() (+10 more)

### Community 18 - "normalise"
Cohesion: 0.19
Nodes (16): normalise(), test_a_collapsed_run_maps_back_to_the_whole_run(), test_a_soft_hyphen_is_dropped(), test_a_span_inside_an_expanded_char_covers_the_whole_char(), test_every_word_round_trips(), test_family_parts(), test_fold_nfkc_casefold_strip_accents(), test_folding_by_character_equals_folding_the_whole_name() (+8 more)

### Community 19 - "test_matcher.py"
Cohesion: 0.07
Nodes (62): match(), Matches, _position(), role_token(), variants(), found(), mark_on_shift(), on_shift() (+54 more)

### Community 21 - "test_variants.py"
Cohesion: 0.10
Nodes (38): Person, person_variants(), test_person_collections_become_tuples(), test_person_collections_default_to_empty_tuples(), by_form(), forms(), fuzzy_forms(), short_forms() (+30 more)

### Community 22 - "precedents.py"
Cohesion: 0.18
Nodes (9): agent_report(), precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary() (+1 more)

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "shiftlist.py"
Cohesion: 0.06
Nodes (18): _apply_overlay(), _build(), _File, _names(), PeopleDirectory, _person(), _read_directory(), _epoch() (+10 more)

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "generate"
Cohesion: 0.12
Nodes (13): preset(), generate(), SizeBudgetError, end(), store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused() (+5 more)

### Community 32 - "store.py"
Cohesion: 0.13
Nodes (3): IncidentView, LinkView, PartRef

### Community 33 - "matcher.py"
Cohesion: 0.13
Nodes (15): _covers(), _email(), _fuzzy(), _limit(), _merge(), _overlap(), possessive(), _resolve() (+7 more)

### Community 34 - "plan.py"
Cohesion: 0.23
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "orchestra_cli.py"
Cohesion: 0.08
Nodes (21): ControlArchive, _as_of(), _ask(), _brain(), _demo(), _export_static(), _info(), main() (+13 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "person_variants"
Cohesion: 0.11
Nodes (11): family_parts(), particle_forms(), variant_forms(), _directory_spellings(), _given_forms(), _given_initials(), _initial_forms(), _is_initials() (+3 more)

### Community 38 - "pytest"
Cohesion: 0.14
Nodes (25): PeopleFileError, YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field() (+17 more)

### Community 39 - ".get"
Cohesion: 0.15
Nodes (18): test_loads_the_example_directory(), test_overlay_adds_nicknames_spellings_aliases(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged(), test_refresh_rereads_the_file(), test_without_overlay_the_overlay_fields_are_empty(), common_forms() (+10 more)

### Community 40 - "dataclasses"
Cohesion: 0.21
Nodes (3): test_person_fields_in_plan_order(), test_pass1_result_fields_in_q8_order(), test_span_fields_in_q8_order()

### Community 41 - "Anonymized"
Cohesion: 0.22
Nodes (3): Anonymized, Summarizer, Summary

### Community 43 - "handle_api"
Cohesion: 0.32
Nodes (6): _call(), handle_api(), make_handler(), do_GET(), do_POST(), _send()

### Community 44 - "test_wordlists.py"
Cohesion: 0.14
Nodes (11): common_words(), load_word_lists(), _entries(), test_common_en_has_the_words_that_are_also_given_names(), test_common_en_holds_lower_case_words_only(), test_default_lists_are_the_tracked_files(), test_jargon_has_the_cms_workbook_glossary_terms(), test_jargon_leaves_out_glossary_terms_that_are_given_names() (+3 more)

### Community 45 - "server.py"
Cohesion: 0.15
Nodes (4): _describe_module(), package_dir(), source_path(), source_page()

### Community 46 - "_field_notes"
Cohesion: 0.40
Nodes (3): _field_notes(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens()

### Community 47 - "normalise.py"
Cohesion: 0.29
Nodes (4): _clusters(), _combines(), _fold(), _is_accent()

### Community 49 - "make_server"
Cohesion: 0.24
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 50 - "DeviceConfig"
Cohesion: 0.33
Nodes (4): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget()

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 57 - "fixture"
Cohesion: 0.50
Nodes (3): directory(), people(), directory()

### Community 63 - "test_agent.py"
Cohesion: 0.13
Nodes (14): seen(), call(), _fake_model(), do_POST(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs() (+6 more)

### Community 68 - "json"
Cohesion: 0.05
Nodes (19): fixture_path(), fixtures_dir(), _no_real_data_env(), status_of(), write_archive(), status_changes(), StatusRule, write_archive() (+11 more)

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

## Knowledge Gaps
- **17 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `store.py`, `agent.py`, `Viewer HTTP API`, `orchestra_cli.py`, `test_store.py`, `QueryLog`, `confidence.py`, `linker.py`, `plot_element`, `As-of Calendar Reads`, `DeviceConfig`, `precedents.py`, `generate`, `StoredEntry`?**
  _High betweenness centrality (0.140) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.09831649831649832 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `Synthetic Event Generator` to `DeviceConfig`, `plan.py`, `generate`, `generator.py`?**
  _High betweenness centrality (0.035) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `_Gen` (e.g. with `DeviceConfig` and `DeviceModel`) actually correct?**
  _`_Gen` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08816326530612245 - nodes in this community are weakly interconnected._
- **Why does `generate()` connect `generate` to `plan.py`, `orchestra_cli.py`, `Synthetic Event Generator`, `json`, `test_store.py`, `test_viewer.py`, `generator.py`, `DeviceConfig`?**
  _High betweenness centrality (0.026) - this node is a cross-community bridge._