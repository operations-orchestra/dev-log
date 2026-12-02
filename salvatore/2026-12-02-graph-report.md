# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 54 files · ~54,140 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 21 file(s) not represented in the graph (top: (none) 18, .lock 1, .css 1)
- WARNING: 21 of 75 files seen (28%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 989 nodes · 2244 edges · 46 communities (32 shown, 14 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 204 edges (avg confidence: 0.89)
- Token cost: 450,718 input · 0 output

## Community Hubs (Navigation)
- Record Read and Write API
- agent.py
- Viewer HTTP API
- Viewer App Script
- Synthetic Event Generator
- RecordStore
- ._eid
- typing
- confidence.py
- test_viewer.py
- readings.py
- LLM Profile Config
- RawRecord
- plot_element
- generator.py
- RecordTools
- test_types.py
- ModelBrain
- test_conftest.py
- example
- DQM Archive Adapter
- Viewer Rendering Helpers
- people.py
- StoredEntry
- store.py
- Static Demo Export
- Viewer Navigation
- YamlPeopleDirectory
- quality.py
- source_path
- PeopleDirectory
- Anonymizer Test Fixtures
- make_server
- test_store.py
- Viewer Page Mounting
- Viewer Charts
- Direct Link Builder
- test_people.py
- As-of Store Tests
- _fake_model
- Indico Downloader
- handle_api
- Viewer Entry Rendering

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `_Gen` - 34 edges
3. `generate()` - 29 edges
4. `YamlPeopleDirectory` - 22 edges
5. `ControlArchive` - 22 edges
6. `call()` - 20 edges
7. `esc()` - 20 edges
8. `RecordTools` - 20 edges
9. `plot_element()` - 19 edges
10. `_as_of()` - 19 edges

## Surprising Connections (you probably didn't know these)
- `meta()` --references--> `RecordStore`  [EXTRACTED]
  example-device/viewer/api.py → aggregator/aggregator/store.py
- `info()` --calls--> `to_iso()`  [INFERRED]
  aggregator/aggregator/view.py → utils/utils/timeutil.py
- `_info()` --calls--> `info()`  [INFERRED]
  example-device/orchestra_cli.py → aggregator/aggregator/view.py
- `test_show_incident_respects_as_of()` --calls--> `show_incident()`  [EXTRACTED]
  example-device/tests/test_view.py → aggregator/aggregator/view.py
- `plot_element()` --calls--> `to_iso()`  [INFERRED]
  aggregator/aggregator/view.py → utils/utils/timeutil.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (46 total, 14 thin omitted)

### Community 0 - "Record Read and Write API"
Cohesion: 0.06
Nodes (32): show_incident(), ControlArchive, _as_of(), _ask(), _brain(), _demo(), _export_static(), _info() (+24 more)

### Community 1 - "agent.py"
Cohesion: 0.19
Nodes (8): test_confidence_learns_from_reviews_and_evidence(), agent_report(), Brain, diagnose(), ScriptedBrain, score(), Settings, verdict()

### Community 2 - "Viewer HTTP API"
Cohesion: 0.06
Nodes (41): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), _describe_module() (+33 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 7 - "typing"
Cohesion: 0.16
Nodes (3): check(), Call, QueryLog

### Community 8 - "confidence.py"
Cohesion: 0.31
Nodes (6): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature()

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (20): call(), _call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known() (+12 more)

### Community 10 - "readings.py"
Cohesion: 0.20
Nodes (3): status_changes(), StatusRule, write_archive()

### Community 11 - "LLM Profile Config"
Cohesion: 0.11
Nodes (10): test_git_holds_only_an_example_without_keys(), test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles() (+2 more)

### Community 12 - "RawRecord"
Cohesion: 0.08
Nodes (8): Anonymizer, CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter, SourceAdapter

### Community 13 - "plot_element"
Cohesion: 0.10
Nodes (10): describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick(), test_info_lists_incidents() (+2 more)

### Community 15 - "generator.py"
Cohesion: 0.05
Nodes (31): DeviceConfig, preset(), estimate_bytes(), estimate_rows(), fit_to_budget(), generate(), SizeBudgetError, build_model() (+23 more)

### Community 17 - "test_types.py"
Cohesion: 0.06
Nodes (32): Anonymized, Pass1Result, Span, _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens() (+24 more)

### Community 18 - "ModelBrain"
Cohesion: 0.23
Nodes (4): Citation, ModelBrain, Proposal, Trigger

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 28 - "people.py"
Cohesion: 0.14
Nodes (6): _apply_overlay(), _build(), _File, _names(), _person(), _read_directory()

### Community 30 - "StoredEntry"
Cohesion: 0.15
Nodes (3): _entry(), StoredEntry, symptom_kind()

### Community 32 - "store.py"
Cohesion: 0.13
Nodes (3): IncidentView, LinkView, PartRef

### Community 33 - "Static Demo Export"
Cohesion: 0.26
Nodes (6): test_static_demo_holds_the_finished_record_and_every_replay_step(), handle_api(), build_bundle(), put(), export(), key()

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 38 - "YamlPeopleDirectory"
Cohesion: 0.18
Nodes (17): PeopleFileError, YamlPeopleDirectory, test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field(), test_emails_and_logins_are_optional(), test_empty_directory_stops_start_up() (+9 more)

### Community 45 - "source_path"
Cohesion: 0.32
Nodes (3): package_dir(), source_path(), source_page()

### Community 46 - "PeopleDirectory"
Cohesion: 0.12
Nodes (4): PeopleDirectory, _ListDirectory, test_any_class_with_get_ids_refresh_is_a_directory(), test_yaml_directory_is_a_people_directory()

### Community 47 - "Anonymizer Test Fixtures"
Cohesion: 0.31
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 49 - "make_server"
Cohesion: 0.20
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 51 - "test_store.py"
Cohesion: 0.08
Nodes (13): _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once(), test_opened_record_is_read_only() (+5 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 57 - "test_people.py"
Cohesion: 0.17
Nodes (15): Person, test_empty_overlay_is_allowed(), test_examples_are_not_git_ignored(), test_loads_the_example_directory(), test_overlay_adds_nicknames_spellings_aliases(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged() (+7 more)

### Community 63 - "_fake_model"
Cohesion: 0.20
Nodes (6): seen(), _fake_model(), do_POST(), test_model_brain_citations_are_checked(), test_model_brain_speaks_the_tool_calling_protocol(), trigger_for()

### Community 74 - "handle_api"
Cohesion: 0.60
Nodes (4): make_handler(), do_GET(), do_POST(), _send()

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

## Knowledge Gaps
- **14 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `store.py`, `Static Demo Export`, `Record Read and Write API`, `Viewer HTTP API`, `agent.py`, `._eid`, `typing`, `confidence.py`, `LLM Profile Config`, `plot_element`, `As-of Calendar Reads`, `generator.py`, `test_store.py`, `Direct Link Builder`, `StoredEntry`, `_fake_model`?**
  _High betweenness centrality (0.205) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `Record Read and Write API` be split into smaller, more focused modules?**
  _Cohesion score 0.05583972719522592 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `Synthetic Event Generator` to `generator.py`?**
  _High betweenness centrality (0.047) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `_Gen` (e.g. with `DeviceConfig` and `DeviceModel`) actually correct?**
  _`_Gen` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.057511737089201875 - nodes in this community are weakly interconnected._
- **Why does `generate()` connect `generator.py` to `Record Read and Write API`, `Static Demo Export`, `Synthetic Event Generator`, `test_viewer.py`, `test_store.py`?**
  _High betweenness centrality (0.038) - this node is a cross-community bridge._