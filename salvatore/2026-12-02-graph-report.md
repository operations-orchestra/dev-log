# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 65 files · ~62,454 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 87 files seen (25%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1218 nodes · 2834 edges · 61 communities (43 shown, 18 thin omitted)
- Extraction: 90% EXTRACTED · 10% INFERRED · 0% AMBIGUOUS · INFERRED: 272 edges (avg confidence: 0.89)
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
- readings.py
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
- Static Demo Export
- plan.py
- orchestra_cli.py
- Viewer Navigation
- person_variants
- pytest
- .get
- quality.py
- Plan
- example-device/tests/conftest.py
- _describe_module
- test_wordlists.py
- source_path
- diagnose
- normalise.py
- test_conftest.py
- make_server
- DeviceConfig
- _ListDirectory
- Viewer Page Mounting
- Viewer Charts
- As-of Store Tests
- test_agent.py
- Indico Downloader
- Viewer Entry Rendering

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `_Gen` - 34 edges
3. `Person` - 31 edges
4. `person_variants()` - 30 edges
5. `generate()` - 29 edges
6. `normalise()` - 28 edges
7. `YamlPeopleDirectory` - 26 edges
8. `ShiftList` - 25 edges
9. `ControlArchive` - 22 edges
10. `forms()` - 20 edges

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

## Communities (61 total, 18 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.09
Nodes (39): ShiftFileError, ShiftList, crew(), example(), handover(), one(), people(), shift() (+31 more)

### Community 1 - "agent.py"
Cohesion: 0.27
Nodes (6): test_confidence_learns_from_reviews_and_evidence(), agent_report(), ScriptedBrain, score(), Settings, verdict()

### Community 2 - "Viewer HTTP API"
Cohesion: 0.09
Nodes (32): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+24 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 5 - "RecordStore"
Cohesion: 0.06
Nodes (3): RecordStore, scope(), meta()

### Community 6 - "test_store.py"
Cohesion: 0.08
Nodes (13): _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once(), test_opened_record_is_read_only() (+5 more)

### Community 7 - "QueryLog"
Cohesion: 0.19
Nodes (5): test_check_rejects_a_citation_no_tool_returned(), check(), Proposal, Call, QueryLog

### Community 8 - "confidence.py"
Cohesion: 0.21
Nodes (7): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), symptom_kind()

### Community 9 - "test_viewer.py"
Cohesion: 0.12
Nodes (20): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+12 more)

### Community 11 - "LLM Profile Config"
Cohesion: 0.12
Nodes (9): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile (+1 more)

### Community 12 - "RawRecord"
Cohesion: 0.08
Nodes (8): Anonymizer, CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter, SourceAdapter

### Community 13 - "plot_element"
Cohesion: 0.10
Nodes (10): describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick(), test_info_lists_incidents() (+2 more)

### Community 15 - "generator.py"
Cohesion: 0.17
Nodes (3): build_model(), DeviceModel, write_model()

### Community 16 - "RecordTools"
Cohesion: 0.19
Nodes (3): test_the_agent_sees_nothing_after_the_moment(), RecordTools, ToolResult

### Community 17 - "test_types.py"
Cohesion: 0.06
Nodes (33): Anonymized, Pass1Result, Span, test_person_fields_in_plan_order(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10() (+25 more)

### Community 18 - "normalise"
Cohesion: 0.18
Nodes (17): normalise(), test_a_collapsed_run_maps_back_to_the_whole_run(), test_a_soft_hyphen_is_dropped(), test_a_span_inside_an_expanded_char_covers_the_whole_char(), test_every_word_round_trips(), test_family_parts(), test_fold_nfkc_casefold_strip_accents(), test_folding_by_character_equals_folding_the_whole_name() (+9 more)

### Community 19 - "readings.py"
Cohesion: 0.22
Nodes (3): status_changes(), StatusRule, write_archive()

### Community 21 - "test_variants.py"
Cohesion: 0.12
Nodes (31): Person, test_person_collections_become_tuples(), test_person_collections_default_to_empty_tuples(), forms(), fuzzy_forms(), short_forms(), test_a_capitalised_nickname_is_a_name(), test_aliases() (+23 more)

### Community 22 - "precedents.py"
Cohesion: 0.23
Nodes (7): ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms()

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
Cohesion: 0.17
Nodes (9): preset(), generate(), SizeBudgetError, test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused(), test_different_seed_gives_different_record(), test_existing_record_is_not_overwritten_without_force(), test_same_seed_gives_identical_record() (+1 more)

### Community 32 - "store.py"
Cohesion: 0.11
Nodes (5): IncidentView, LinkView, PartRef, seen(), do_POST()

### Community 33 - "Static Demo Export"
Cohesion: 0.32
Nodes (5): test_static_demo_holds_the_finished_record_and_every_replay_step(), build_bundle(), put(), export(), key()

### Community 34 - "plan.py"
Cohesion: 0.33
Nodes (7): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill

### Community 35 - "orchestra_cli.py"
Cohesion: 0.07
Nodes (23): show_incident(), ControlArchive, _as_of(), _ask(), _brain(), _demo(), _export_static(), _info() (+15 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "person_variants"
Cohesion: 0.10
Nodes (17): family_parts(), particle_forms(), variant_forms(), _directory_spellings(), _given_forms(), _given_initials(), _initial_forms(), _is_initials() (+9 more)

### Community 38 - "pytest"
Cohesion: 0.15
Nodes (26): PeopleFileError, YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field() (+18 more)

### Community 39 - ".get"
Cohesion: 0.13
Nodes (20): test_loads_the_example_directory(), test_overlay_adds_nicknames_spellings_aliases(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged(), test_without_overlay_the_overlay_fields_are_empty(), test_the_example_lists_only_synthetic_people(), by_form() (+12 more)

### Community 42 - "example-device/tests/conftest.py"
Cohesion: 0.32
Nodes (4): end(), store(), tiny(), mean_voltage()

### Community 44 - "test_wordlists.py"
Cohesion: 0.14
Nodes (11): common_words(), load_word_lists(), _entries(), test_common_en_has_the_words_that_are_also_given_names(), test_common_en_holds_lower_case_words_only(), test_default_lists_are_the_tracked_files(), test_jargon_has_the_cms_workbook_glossary_terms(), test_jargon_leaves_out_glossary_terms_that_are_given_names() (+3 more)

### Community 45 - "source_path"
Cohesion: 0.32
Nodes (3): package_dir(), source_path(), source_page()

### Community 46 - "diagnose"
Cohesion: 0.17
Nodes (7): _fake_model(), test_model_brain_citations_are_checked(), test_model_brain_speaks_the_tool_calling_protocol(), Brain, diagnose(), Trigger, trigger_for()

### Community 47 - "normalise.py"
Cohesion: 0.19
Nodes (5): _clusters(), _combines(), _fold(), _is_accent(), Normalised

### Community 49 - "make_server"
Cohesion: 0.15
Nodes (11): _call(), Current, find_records(), handle_api(), make_handler(), do_GET(), do_POST(), _send() (+3 more)

### Community 50 - "DeviceConfig"
Cohesion: 0.48
Nodes (4): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget()

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 63 - "test_agent.py"
Cohesion: 0.22
Nodes (9): call(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known(), test_git_holds_only_an_example_without_keys() (+1 more)

### Community 68 - "Indico Downloader"
Cohesion: 0.12
Nodes (4): fixture_path(), fixtures_dir(), _no_real_data_env(), safe()

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

## Knowledge Gaps
- **18 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `store.py`, `agent.py`, `Viewer HTTP API`, `orchestra_cli.py`, `test_store.py`, `QueryLog`, `confidence.py`, `Plan`, `linker.py`, `LLM Profile Config`, `plot_element`, `As-of Calendar Reads`, `diagnose`, `make_server`, `precedents.py`, `StoredEntry`?**
  _High betweenness centrality (0.167) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.09195402298850575 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `Synthetic Event Generator` to `Plan`, `DeviceConfig`, `generate`, `generator.py`?**
  _High betweenness centrality (0.032) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `_Gen` (e.g. with `DeviceConfig` and `DeviceModel`) actually correct?**
  _`_Gen` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08705882352941176 - nodes in this community are weakly interconnected._
- **Why does `RecordTools` connect `RecordTools` to `agent.py`, `QueryLog`, `confidence.py`, `diagnose`, `ModelBrain`?**
  _High betweenness centrality (0.025) - this node is a cross-community bridge._