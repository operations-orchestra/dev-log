# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 61 files · ~59,499 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 83 files seen (27%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1120 nodes · 2583 edges · 46 communities (35 shown, 11 thin omitted)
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
- test_normalise.py
- readings.py
- ModelBrain
- make_handler
- precedents.py
- Viewer Rendering Helpers
- orchestra_cli.py
- shiftlist.py
- install-tools.sh
- setup-workspace.sh
- StoredEntry
- store.py
- Static Demo Export
- Viewer Navigation
- pytest
- server.py
- Anonymizer Test Fixtures
- make_server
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
10. `normalise()` - 19 edges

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

## Communities (46 total, 11 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.09
Nodes (39): ShiftFileError, ShiftList, crew(), example(), handover(), one(), people(), shift() (+31 more)

### Community 1 - "agent.py"
Cohesion: 0.36
Nodes (5): test_confidence_learns_from_reviews_and_evidence(), ScriptedBrain, score(), Settings, verdict()

### Community 2 - "Viewer HTTP API"
Cohesion: 0.09
Nodes (31): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+23 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "Synthetic Event Generator"
Cohesion: 0.14
Nodes (5): _Gen, Fault, status_of(), write_archive(), to_iso()

### Community 5 - "RecordStore"
Cohesion: 0.06
Nodes (3): RecordStore, scope(), meta()

### Community 6 - "Entry"
Cohesion: 0.11
Nodes (5): Series, Sparsifier, StatusRule, Entry, overlaps()

### Community 7 - "QueryLog"
Cohesion: 0.19
Nodes (5): test_check_rejects_a_citation_no_tool_returned(), check(), Proposal, Call, QueryLog

### Community 8 - "confidence.py"
Cohesion: 0.24
Nodes (6): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature()

### Community 9 - "test_viewer.py"
Cohesion: 0.12
Nodes (20): call(), _call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known() (+12 more)

### Community 11 - "LLM Profile Config"
Cohesion: 0.12
Nodes (9): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile (+1 more)

### Community 12 - "RawRecord"
Cohesion: 0.08
Nodes (8): Anonymizer, CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter, SourceAdapter

### Community 13 - "plot_element"
Cohesion: 0.10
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

### Community 18 - "test_normalise.py"
Cohesion: 0.11
Nodes (23): _clusters(), _combines(), _fold(), _is_accent(), normalise(), Normalised, particle_forms(), variant_forms() (+15 more)

### Community 19 - "readings.py"
Cohesion: 0.20
Nodes (3): status_changes(), StatusRule, write_archive()

### Community 21 - "make_handler"
Cohesion: 0.60
Nodes (4): make_handler(), do_GET(), do_POST(), _send()

### Community 22 - "precedents.py"
Cohesion: 0.14
Nodes (11): agent_report(), precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary() (+3 more)

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 24 - "orchestra_cli.py"
Cohesion: 0.06
Nodes (21): ControlArchive, DqmArchive, _as_of(), _ask(), _brain(), _demo(), _export_static(), _info() (+13 more)

### Community 25 - "shiftlist.py"
Cohesion: 0.06
Nodes (18): _apply_overlay(), _build(), _File, _names(), PeopleDirectory, _person(), _read_directory(), _epoch() (+10 more)

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 32 - "store.py"
Cohesion: 0.13
Nodes (3): IncidentView, LinkView, PartRef

### Community 33 - "Static Demo Export"
Cohesion: 0.32
Nodes (5): test_static_demo_holds_the_finished_record_and_every_replay_step(), build_bundle(), put(), export(), key()

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 38 - "pytest"
Cohesion: 0.06
Nodes (49): PeopleFileError, Person, YamlPeopleDirectory, test_fixture_path_refuses_real_file_names(), test_fixture_path_refuses_to_leave_fixtures(), example(), _ListDirectory, merged() (+41 more)

### Community 45 - "server.py"
Cohesion: 0.15
Nodes (4): _describe_module(), package_dir(), source_path(), source_page()

### Community 47 - "Anonymizer Test Fixtures"
Cohesion: 0.36
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 49 - "make_server"
Cohesion: 0.16
Nodes (6): Current, find_records(), handle_api(), make_server(), record_info(), serve()

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 63 - "test_agent.py"
Cohesion: 0.13
Nodes (14): seen(), call(), _fake_model(), do_POST(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs() (+6 more)

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

## Knowledge Gaps
- **11 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `store.py`, `Viewer HTTP API`, `pytest`, `QueryLog`, `confidence.py`, `linker.py`, `LLM Profile Config`, `plot_element`, `As-of Calendar Reads`, `generator.py`, `RecordTools`, `make_server`, `precedents.py`, `StoredEntry`?**
  _High betweenness centrality (0.144) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.09398496240601503 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `Synthetic Event Generator` to `generator.py`?**
  _High betweenness centrality (0.056) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `_Gen` (e.g. with `DeviceConfig` and `DeviceModel`) actually correct?**
  _`_Gen` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08816326530612245 - nodes in this community are weakly interconnected._
- **Why does `generate()` connect `generator.py` to `Static Demo Export`, `Synthetic Event Generator`, `pytest`, `test_viewer.py`, `orchestra_cli.py`?**
  _High betweenness centrality (0.035) - this node is a cross-community bridge._