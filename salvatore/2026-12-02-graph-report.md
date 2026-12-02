# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 56 files · ~55,142 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 78 files seen (28%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 997 nodes · 2253 edges · 50 communities (38 shown, 12 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 204 edges (avg confidence: 0.89)
- Token cost: 450,718 input · 0 output

## Community Hubs (Navigation)
- orchestra_cli.py
- agent.py
- Viewer HTTP API
- Viewer App Script
- Synthetic Event Generator
- RecordStore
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
- YamlPeopleDirectory
- DQM Archive Adapter
- precedents.py
- Viewer Rendering Helpers
- ControlArchive
- _demo
- install-tools.sh
- setup-workspace.sh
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
- test_people.py
- As-of Store Tests
- test_agent.py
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
- `info()` --calls--> `to_iso()`  [INFERRED]
  aggregator/aggregator/view.py → utils/utils/timeutil.py
- `_info()` --calls--> `info()`  [INFERRED]
  example-device/orchestra_cli.py → aggregator/aggregator/view.py
- `show_incident()` --calls--> `to_iso()`  [INFERRED]
  aggregator/aggregator/view.py → utils/utils/timeutil.py
- `_show()` --calls--> `show_incident()`  [INFERRED]
  example-device/orchestra_cli.py → aggregator/aggregator/view.py
- `plot_element()` --calls--> `to_iso()`  [INFERRED]
  aggregator/aggregator/view.py → utils/utils/timeutil.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (50 total, 12 thin omitted)

### Community 0 - "orchestra_cli.py"
Cohesion: 0.31
Nodes (12): _as_of(), _ask(), _brain(), _export_static(), _info(), main(), _open(), _plot() (+4 more)

### Community 1 - "agent.py"
Cohesion: 0.29
Nodes (6): test_confidence_learns_from_reviews_and_evidence(), agent_report(), ScriptedBrain, score(), Settings, verdict()

### Community 2 - "Viewer HTTP API"
Cohesion: 0.10
Nodes (29): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+21 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 5 - "RecordStore"
Cohesion: 0.05
Nodes (4): RecordStore, scope(), incidents(), meta()

### Community 7 - "typing"
Cohesion: 0.19
Nodes (5): test_check_rejects_a_citation_no_tool_returned(), check(), Proposal, Call, QueryLog

### Community 8 - "confidence.py"
Cohesion: 0.24
Nodes (6): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature()

### Community 9 - "test_viewer.py"
Cohesion: 0.12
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
Cohesion: 0.11
Nodes (11): describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick(), show_incident() (+3 more)

### Community 15 - "generator.py"
Cohesion: 0.05
Nodes (31): DeviceConfig, preset(), estimate_bytes(), estimate_rows(), fit_to_budget(), generate(), SizeBudgetError, build_model() (+23 more)

### Community 16 - "RecordTools"
Cohesion: 0.12
Nodes (6): test_the_agent_sees_nothing_after_the_moment(), Brain, diagnose(), Trigger, RecordTools, ToolResult

### Community 17 - "test_types.py"
Cohesion: 0.06
Nodes (32): Anonymized, Pass1Result, Span, _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens() (+24 more)

### Community 20 - "YamlPeopleDirectory"
Cohesion: 0.18
Nodes (13): YamlPeopleDirectory, test_emails_and_logins_are_optional(), test_empty_overlay_is_allowed(), test_failed_refresh_keeps_the_old_snapshot(), test_loads_the_example_directory(), test_overlay_adds_nicknames_spellings_aliases(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields() (+5 more)

### Community 22 - "precedents.py"
Cohesion: 0.19
Nodes (9): precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms() (+1 more)

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 24 - "ControlArchive"
Cohesion: 0.15
Nodes (3): ControlArchive, test_archive_reads_respect_as_of(), test_the_record_holds_no_time_series()

### Community 25 - "_demo"
Cohesion: 0.16
Nodes (6): _demo(), _print_answer(), test_no_real_events_guard(), from_iso(), overlaps(), to_iso()

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "people.py"
Cohesion: 0.14
Nodes (6): _apply_overlay(), _build(), _File, _names(), _person(), _read_directory()

### Community 30 - "StoredEntry"
Cohesion: 0.15
Nodes (3): _entry(), StoredEntry, short_text()

### Community 32 - "store.py"
Cohesion: 0.08
Nodes (7): build_direct_links(), LinkRule, IncidentView, LinkView, PartRef, seen(), do_POST()

### Community 33 - "Static Demo Export"
Cohesion: 0.28
Nodes (6): test_static_demo_holds_the_finished_record_and_every_replay_step(), handle_api(), build_bundle(), put(), export(), key()

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 38 - "YamlPeopleDirectory"
Cohesion: 0.21
Nodes (13): PeopleFileError, test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field(), test_empty_directory_stops_start_up(), test_example_addresses_are_on_reserved_domains(), test_examples_are_documented_in_the_fixtures_readme() (+5 more)

### Community 45 - "source_path"
Cohesion: 0.18
Nodes (4): _describe_module(), package_dir(), source_path(), source_page()

### Community 46 - "PeopleDirectory"
Cohesion: 0.13
Nodes (3): PeopleDirectory, _ListDirectory, test_any_class_with_get_ids_refresh_is_a_directory()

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
Cohesion: 0.20
Nodes (10): Person, example(), merged(), test_examples_are_not_git_ignored(), test_person_collections_become_tuples(), test_person_collections_default_to_empty_tuples(), test_person_fields_in_plan_order(), test_person_is_frozen_and_hashable() (+2 more)

### Community 63 - "test_agent.py"
Cohesion: 0.15
Nodes (12): call(), _fake_model(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known() (+4 more)

### Community 74 - "handle_api"
Cohesion: 0.60
Nodes (4): make_handler(), do_GET(), do_POST(), _send()

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

## Knowledge Gaps
- **12 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `store.py`, `agent.py`, `Viewer HTTP API`, `.entries`, `typing`, `confidence.py`, `LLM Profile Config`, `plot_element`, `As-of Calendar Reads`, `generator.py`, `RecordTools`, `test_store.py`, `precedents.py`, `StoredEntry`, `test_agent.py`?**
  _High betweenness centrality (0.202) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.09758454106280193 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `Synthetic Event Generator` to `generator.py`?**
  _High betweenness centrality (0.046) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `_Gen` (e.g. with `DeviceConfig` and `DeviceModel`) actually correct?**
  _`_Gen` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer App Script` be split into smaller, more focused modules?**
  _Cohesion score 0.05855855855855856 - nodes in this community are weakly interconnected._
- **Why does `generate()` connect `generator.py` to `orchestra_cli.py`, `Static Demo Export`, `Synthetic Event Generator`, `test_viewer.py`, `test_store.py`, `_demo`?**
  _High betweenness centrality (0.037) - this node is a cross-community bridge._