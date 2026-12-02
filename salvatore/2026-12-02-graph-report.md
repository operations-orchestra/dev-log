# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 59 files · ~57,885 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 81 files seen (27%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1083 nodes · 2505 edges · 50 communities (36 shown, 14 thin omitted)
- Extraction: 90% EXTRACTED · 10% INFERRED · 0% AMBIGUOUS · INFERRED: 249 edges (avg confidence: 0.89)
- Token cost: 450,718 input · 0 output

## Community Hubs (Navigation)
- test_shiftlist.py
- agent.py
- Viewer HTTP API
- Viewer App Script
- Synthetic Event Generator
- RecordStore
- Entry
- agent.py
- confidence.py
- test_viewer.py
- linker.py
- LLM Profile Config
- RawRecord
- plot_element
- generator.py
- RecordTools
- test_types.py
- _describe_module
- test_conftest.py
- YamlPeopleDirectory
- DQM Archive Adapter
- precedents.py
- Viewer Rendering Helpers
- orchestra_cli.py
- shiftlist.py
- install-tools.sh
- setup-workspace.sh
- people.py
- StoredEntry
- store.py
- Static Demo Export
- Viewer Navigation
- test_people.py
- quality.py
- server.py
- _ListDirectory
- Anonymizer Test Fixtures
- make_server
- pytest
- Viewer Page Mounting
- Viewer Charts
- As-of Store Tests
- test_agent.py
- Indico Downloader
- Viewer Entry Rendering

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `_Gen` - 34 edges
3. `generate()` - 29 edges
4. `ShiftList` - 25 edges
5. `YamlPeopleDirectory` - 24 edges
6. `ControlArchive` - 22 edges
7. `RecordTools` - 20 edges
8. `call()` - 20 edges
9. `esc()` - 20 edges
10. `plot_element()` - 19 edges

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

## Communities (50 total, 14 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.09
Nodes (39): ShiftFileError, ShiftList, crew(), example(), handover(), one(), people(), shift() (+31 more)

### Community 1 - "agent.py"
Cohesion: 0.31
Nodes (5): test_confidence_learns_from_reviews_and_evidence(), ScriptedBrain, score(), Settings, verdict()

### Community 2 - "Viewer HTTP API"
Cohesion: 0.08
Nodes (32): agent(), agent_report(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted() (+24 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "Synthetic Event Generator"
Cohesion: 0.13
Nodes (5): _Gen, Fault, status_changes(), StatusRule, write_archive()

### Community 5 - "RecordStore"
Cohesion: 0.05
Nodes (3): RecordStore, scope(), profiles()

### Community 6 - "Entry"
Cohesion: 0.15
Nodes (4): Series, Sparsifier, StatusRule, Entry

### Community 7 - "agent.py"
Cohesion: 0.14
Nodes (6): test_check_rejects_a_citation_no_tool_returned(), check(), Citation, ModelBrain, Proposal, QueryLog

### Community 8 - "confidence.py"
Cohesion: 0.21
Nodes (7): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), symptom_kind()

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "LLM Profile Config"
Cohesion: 0.12
Nodes (9): _brain(), test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile (+1 more)

### Community 12 - "RawRecord"
Cohesion: 0.08
Nodes (8): Anonymizer, CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter, SourceAdapter

### Community 13 - "plot_element"
Cohesion: 0.11
Nodes (10): describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick(), test_info_lists_incidents() (+2 more)

### Community 15 - "generator.py"
Cohesion: 0.06
Nodes (30): DeviceConfig, preset(), estimate_bytes(), estimate_rows(), fit_to_budget(), generate(), SizeBudgetError, build_model() (+22 more)

### Community 16 - "RecordTools"
Cohesion: 0.12
Nodes (6): test_the_agent_sees_nothing_after_the_moment(), Brain, diagnose(), Trigger, RecordTools, ToolResult

### Community 17 - "test_types.py"
Cohesion: 0.06
Nodes (33): Anonymized, Pass1Result, Span, test_person_fields_in_plan_order(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10() (+25 more)

### Community 20 - "YamlPeopleDirectory"
Cohesion: 0.20
Nodes (8): test_loads_the_example_directory(), test_overlay_adds_nicknames_spellings_aliases(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged(), test_refresh_rereads_the_file(), test_unknown_id_raises_key_error(), test_without_overlay_the_overlay_fields_are_empty()

### Community 22 - "precedents.py"
Cohesion: 0.19
Nodes (9): precedents(), replay(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary() (+1 more)

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 24 - "orchestra_cli.py"
Cohesion: 0.07
Nodes (22): show_incident(), ControlArchive, _as_of(), _ask(), _demo(), _export_static(), _info(), main() (+14 more)

### Community 25 - "shiftlist.py"
Cohesion: 0.08
Nodes (12): PeopleDirectory, _epoch(), _fields(), _list(), _local_time(), Posting, _posting(), _read_shift() (+4 more)

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "people.py"
Cohesion: 0.16
Nodes (11): _apply_overlay(), _build(), _File, _names(), Person, _person(), _read_directory(), test_person_collections_become_tuples() (+3 more)

### Community 30 - "StoredEntry"
Cohesion: 0.15
Nodes (3): _entry(), StoredEntry, short_text()

### Community 32 - "store.py"
Cohesion: 0.10
Nodes (6): IncidentView, LinkView, PartRef, seen(), do_POST(), Call

### Community 33 - "Static Demo Export"
Cohesion: 0.25
Nodes (7): test_static_demo_holds_the_finished_record_and_every_replay_step(), _call(), handle_api(), build_bundle(), put(), export(), key()

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 38 - "test_people.py"
Cohesion: 0.17
Nodes (22): PeopleFileError, YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field() (+14 more)

### Community 45 - "server.py"
Cohesion: 0.18
Nodes (7): package_dir(), source_path(), make_handler(), do_GET(), do_POST(), _send(), source_page()

### Community 47 - "Anonymizer Test Fixtures"
Cohesion: 0.36
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 49 - "make_server"
Cohesion: 0.24
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 51 - "pytest"
Cohesion: 0.18
Nodes (9): _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once(), test_opened_record_is_read_only() (+1 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 63 - "test_agent.py"
Cohesion: 0.15
Nodes (12): call(), _fake_model(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known() (+4 more)

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

## Knowledge Gaps
- **14 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `store.py`, `Viewer HTTP API`, `agent.py`, `confidence.py`, `linker.py`, `plot_element`, `As-of Calendar Reads`, `generator.py`, `RecordTools`, `pytest`, `precedents.py`, `orchestra_cli.py`, `StoredEntry`?**
  _High betweenness centrality (0.184) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.0925589836660617 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `Synthetic Event Generator` to `generator.py`?**
  _High betweenness centrality (0.069) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `_Gen` (e.g. with `DeviceConfig` and `DeviceModel`) actually correct?**
  _`_Gen` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08489795918367347 - nodes in this community are weakly interconnected._
- **Why does `generate()` connect `generator.py` to `Static Demo Export`, `Synthetic Event Generator`, `test_viewer.py`, `pytest`, `orchestra_cli.py`?**
  _High betweenness centrality (0.057) - this node is a cross-community bridge._