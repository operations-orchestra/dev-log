# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 63 files · ~60,229 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 85 files seen (26%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1144 nodes · 2628 edges · 56 communities (39 shown, 17 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 249 edges (avg confidence: 0.89)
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
- dataclasses
- ModelBrain
- make_handler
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
- ControlArchive
- pytest
- _demo
- quality.py
- DeviceModel
- example-device/tests/conftest.py
- _describe_module
- test_no_real_events_guard
- source_path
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
6. `normalise()` - 23 edges
7. `ControlArchive` - 22 edges
8. `RecordTools` - 20 edges
9. `call()` - 20 edges
10. `esc()` - 20 edges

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

## Communities (56 total, 17 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.09
Nodes (39): ShiftFileError, ShiftList, crew(), example(), handover(), one(), people(), shift() (+31 more)

### Community 1 - "agent.py"
Cohesion: 0.19
Nodes (9): test_confidence_learns_from_reviews_and_evidence(), agent_report(), Brain, diagnose(), ScriptedBrain, Trigger, score(), Settings (+1 more)

### Community 2 - "Viewer HTTP API"
Cohesion: 0.09
Nodes (31): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+23 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "Synthetic Event Generator"
Cohesion: 0.19
Nodes (3): _Gen, Fault, write_archive()

### Community 5 - "RecordStore"
Cohesion: 0.06
Nodes (3): RecordStore, scope(), meta()

### Community 6 - "Entry"
Cohesion: 0.19
Nodes (4): Series, Sparsifier, StatusRule, Entry

### Community 7 - "QueryLog"
Cohesion: 0.19
Nodes (5): test_check_rejects_a_citation_no_tool_returned(), check(), Proposal, Call, QueryLog

### Community 8 - "confidence.py"
Cohesion: 0.26
Nodes (6): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature()

### Community 9 - "test_viewer.py"
Cohesion: 0.12
Nodes (20): call(), _call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known() (+12 more)

### Community 11 - "LLM Profile Config"
Cohesion: 0.13
Nodes (9): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile (+1 more)

### Community 12 - "RawRecord"
Cohesion: 0.06
Nodes (11): Anonymized, Anonymizer, CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter (+3 more)

### Community 13 - "plot_element"
Cohesion: 0.11
Nodes (11): describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick(), show_incident() (+3 more)

### Community 15 - "generator.py"
Cohesion: 0.18
Nodes (6): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), SizeBudgetError, build_model()

### Community 16 - "RecordTools"
Cohesion: 0.19
Nodes (3): test_the_agent_sees_nothing_after_the_moment(), RecordTools, ToolResult

### Community 17 - "test_types.py"
Cohesion: 0.08
Nodes (29): Pass1Result, Span, _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name() (+21 more)

### Community 18 - "test_normalise.py"
Cohesion: 0.06
Nodes (34): _clusters(), _combines(), family_parts(), _fold(), _is_accent(), normalise(), Normalised, particle_forms() (+26 more)

### Community 21 - "make_handler"
Cohesion: 0.60
Nodes (4): make_handler(), do_GET(), do_POST(), _send()

### Community 22 - "precedents.py"
Cohesion: 0.19
Nodes (9): precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms() (+1 more)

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
Cohesion: 0.16
Nodes (9): preset(), generate(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused(), test_different_seed_gives_different_record(), test_existing_record_is_not_overwritten_without_force(), test_same_seed_gives_identical_record(), test_small_preset_is_scaled_down_to_fit_a_tight_budget() (+1 more)

### Community 32 - "store.py"
Cohesion: 0.11
Nodes (5): IncidentView, LinkView, PartRef, seen(), do_POST()

### Community 33 - "Static Demo Export"
Cohesion: 0.28
Nodes (6): test_static_demo_holds_the_finished_record_and_every_replay_step(), handle_api(), build_bundle(), put(), export(), key()

### Community 34 - "plan.py"
Cohesion: 0.18
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "orchestra_cli.py"
Cohesion: 0.27
Nodes (13): _as_of(), _ask(), _brain(), _export_static(), _info(), main(), _open(), _plot() (+5 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "ControlArchive"
Cohesion: 0.14
Nodes (4): ControlArchive, test_archive_reads_respect_as_of(), test_lv_trip_is_preceded_by_a_falling_voltage(), test_the_record_holds_no_time_series()

### Community 38 - "pytest"
Cohesion: 0.05
Nodes (49): PeopleFileError, Person, YamlPeopleDirectory, test_fixture_path_refuses_real_file_names(), test_fixture_path_refuses_to_leave_fixtures(), example(), _ListDirectory, merged() (+41 more)

### Community 39 - "_demo"
Cohesion: 0.24
Nodes (4): _demo(), _print_answer(), overlaps(), to_iso()

### Community 42 - "example-device/tests/conftest.py"
Cohesion: 0.32
Nodes (4): end(), store(), tiny(), mean_voltage()

### Community 45 - "source_path"
Cohesion: 0.32
Nodes (3): package_dir(), source_path(), source_page()

### Community 47 - "Anonymizer Test Fixtures"
Cohesion: 0.31
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 49 - "make_server"
Cohesion: 0.22
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 63 - "test_agent.py"
Cohesion: 0.13
Nodes (13): call(), _fake_model(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known() (+5 more)

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

## Knowledge Gaps
- **17 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `store.py`, `agent.py`, `Viewer HTTP API`, `pytest`, `QueryLog`, `confidence.py`, `DeviceModel`, `linker.py`, `LLM Profile Config`, `plot_element`, `As-of Calendar Reads`, `precedents.py`, `generate`, `StoredEntry`, `test_agent.py`?**
  _High betweenness centrality (0.137) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.09195402298850575 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `Synthetic Event Generator` to `DeviceModel`, `plan.py`, `generate`, `generator.py`?**
  _High betweenness centrality (0.039) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `_Gen` (e.g. with `DeviceConfig` and `DeviceModel`) actually correct?**
  _`_Gen` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08816326530612245 - nodes in this community are weakly interconnected._
- **Why does `handle_api()` connect `Static Demo Export` to `Viewer HTTP API`, `ControlArchive`, `test_viewer.py`, `make_server`, `make_handler`, `DqmArchive`, `generate`, `test_agent.py`?**
  _High betweenness centrality (0.027) - this node is a cross-community bridge._