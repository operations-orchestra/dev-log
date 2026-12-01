# Graph Report - operations-orchestra  (2026-12-01)

## Corpus Check
- 82 files · ~82,031 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 18, .lock 1, .toml 1)
- WARNING: 22 of 105 files seen (21%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1167 nodes · 2317 edges · 88 communities (57 shown, 31 thin omitted)
- Extraction: 90% EXTRACTED · 10% INFERRED · 0% AMBIGUOUS · INFERRED: 239 edges (avg confidence: 0.88)
- Token cost: 332,459 input · 0 output

## Community Hubs (Navigation)
- Record Store and Write API
- Control Archive and Incident Text
- Anonymizer Interface
- Viewer API Endpoints
- aggregator (owner of the Operations Record)
- Viewer App Script
- json
- Anonymizer Design Decisions
- Synthetic Event Generator
- GUI Plan and Pages
- LLM Profile Config
- generate
- ._eid
- test_viewer.py
- _entry
- As-of Calendar Reads
- generator.py
- RecordTools
- test_store.py
- Repo Split Consolidation
- orchestra
- Operations Record
- Viewer Rendering Helpers
- agent.py
- Summarizer: design decisions
- typing
- precedents.py
- Steps
- Martin session 2026-11-16: Orchestra prototype and GUI
- DqmArchive
- Viewer Navigation and Replay
- Anonymized
- Anonymizer: design decisions
- LLM Example YAML
- Operations Orchestra Prototype Design and Hand-off
- Martin session 2026-11-17: Slimming the Record, parts, and the agent
- control_archive.py
- make_server
- example-device README
- test_boundaries.py
- Operation Policy Config
- Viewer Page Mounting
- Viewer Charts
- server.py
- Diagnosis agent
- DeviceModel
- As-of Store Tests
- conftest.py
- readings.py
- Operations Record
- SourceAdapter
- Viewer Entry Rendering
- Entry Type Catalogue
- Aggregator Repo README
- Anonymizer Repo README
- Data-Quality Plots
- Detector Map Page
- Incident Page
- Read API Page
- Tables Page
- Orchestrator Repo README
- Example Package
- Sparsifier Repo README
- Summarizer Repo README
- Utils Repo README
- test_view.py
- Sibling repository layout via PYTHONPATH
- Synthetic HCAL-like Example Device Generator
- As-of Reads (event time vs known-at)
- Diagnosis Agent (structured proposal: known/new/uncertain)
- cmscoord
- _describe_module
- make_handler
- RoleDirectory
- test_agent.py
- ModelBrain
- Orchestra dev session
- quality.py
- LinkRule
- AI decisions
- install-tools.sh
- write_archive
- setup-workspace.sh

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 130 edges
2. `_Gen` - 34 edges
3. `generate()` - 29 edges
4. `RawRecord` - 23 edges
5. `ControlArchive` - 21 edges
6. `RecordTools` - 20 edges
7. `call()` - 20 edges
8. `esc()` - 20 edges
9. `plot_element()` - 19 edges
10. `_as_of()` - 19 edges

## Surprising Connections (you probably didn't know these)
- `Anonymizer` --references--> `RawRecord`  [INFERRED]
  dev-log/feature-debt.md → example-device/adapters/base.py
- `Decisions (round 1, 2026-12-01)` --references--> `RoleDirectory`  [INFERRED]
  dev-log/anonymizer/dev-plan.md → anonymizer/anonymizer/__init__.py
- `Decisions (round 1, 2026-12-01)` --references--> `RawRecord`  [INFERRED]
  dev-log/anonymizer/dev-plan.md → example-device/adapters/base.py
- `1. Types (`anonymizer/__init__.py`, `anonymizer/types.py`)` --references--> `RoleDirectory`  [INFERRED]
  dev-log/anonymizer/dev-plan.md → anonymizer/anonymizer/__init__.py
- `Record as one SQLite file, SQL confined to one module` --references--> `RecordStore`  [INFERRED]
  dev-log/martin/2026-11-16-orchestra-prototype-gui.md → aggregator/aggregator/store.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Hyperedges (group relationships)
- **Agent diagnosis flow: tools, confidence, citation check** — example_device_docs_design_diagnosis_agent, example_device_docs_design_query_tools, example_device_docs_design_confidence_model, example_device_docs_design_citation_check, example_device_docs_design_precedent_table [EXTRACTED 1.00]
- **Anonymizer two-pass pipeline** — dev_log_design_docs_2026_11_20_anonymizer_design_pass_1_deterministic_matching, dev_log_design_docs_2026_11_20_anonymizer_design_pass_2_model_contract, dev_log_design_docs_2026_11_20_anonymizer_design_replacement_tokens, dev_log_design_docs_2026_11_20_anonymizer_design_shift_list [EXTRACTED 1.00]
- **Detector model migration to cmscoord** — example_device_docs_detector_plan_detector_interface, example_device_docs_detector_plan_toy_detector_model, example_device_docs_detector_plan_cmscoord_adapter, example_device_docs_detector_plan_lv_overlay, aggregator_aggregator_readme_part_ref [EXTRACTED 1.00]
- **Adaptations that keep example-device working after the repository split** — dev_log_salvatore_2026_11_19_consolidation_package_folder_layout, dev_log_salvatore_2026_11_19_consolidation_pythonpath_sibling_discovery, dev_log_salvatore_2026_11_19_consolidation_viewer_importlib_lookup, dev_log_salvatore_2026_11_19_consolidation_boundary_test_per_package, dev_log_salvatore_2026_11_19_consolidation_llm_profiles_location [EXTRACTED 1.00]
- **GUI remake: ordered pages (detector, how built, what is in it, scenarios, replay)** — example_device_docs_gui_plan_gui_remake, example_device_docs_gui_plan_detector_map_page, example_device_docs_gui_plan_how_the_record_is_built_page, example_device_docs_gui_plan_tables_page, example_device_docs_gui_plan_scenarios_page, example_device_docs_gui_plan_replay_mode [EXTRACTED 1.00]
- **Pass-2 local model options** — dev_log_design_docs_2026_11_20_anonymizer_design_option_a_llama_cpp_server_sidecar, dev_log_design_docs_2026_11_20_anonymizer_design_option_b_ollama_sidecar, dev_log_design_docs_2026_11_20_anonymizer_design_option_c_in_process_llama_cpp_python, dev_log_design_docs_2026_11_20_anonymizer_design_option_d_ner_model [EXTRACTED 1.00]
- **Operations Orchestra component repos** — aggregator_readme_aggregator, anonymizer_readme_anonymizer, orchestrator_readme_orchestrator, sparsifier_readme_sparsifier, summarizer_readme_summarizer, utils_readme_utils [INFERRED 0.85]
- **Personal-data hard rule enforcement** — dev_log_design_docs_2026_11_20_anonymizer_design_hard_rules, dev_log_salvatore_2026_11_20_anonymizer_design_private_endpoint_check, dev_log_design_docs_2026_11_20_anonymizer_design_utils_docker_packaging, dev_log_salvatore_2026_11_20_anonymizer_design_project_claude_md [INFERRED 0.85]
- **Precedent matching: rules, confidence, expert reviews, agent page** — dev_log_martin_2026_11_16_orchestra_prototype_gui_precedent_rules, dev_log_martin_2026_11_17_record_and_agent_precedent_confidence, dev_log_martin_2026_11_17_record_and_agent_precedent_reviews, dev_log_martin_2026_11_17_record_and_agent_agent_page [INFERRED 0.85]
- **Evolution of Record content design (sparsification to status-change readings and part references)** — dev_log_martin_2026_11_16_orchestra_prototype_gui_sparsification, dev_log_martin_2026_11_17_record_and_agent_status_change_readings, dev_log_martin_2026_11_16_orchestra_prototype_gui_multi_element_cause, dev_log_martin_2026_11_17_record_and_agent_part_references, dev_log_martin_2026_11_17_record_and_agent_calendar_tables [INFERRED 0.85]
- **Record time-integrity properties** — example_device_docs_design_as_of_reads, example_device_docs_design_append_only, example_device_docs_design_state_lookback, aggregator_aggregator_readme_three_incident_labels [INFERRED 0.85]

## Communities (88 total, 31 thin omitted)

### Community 0 - "Record Store and Write API"
Cohesion: 0.06
Nodes (4): Replay helpers (incident_frame, became_known, ...), Write API (add_entry, supersede, open_incident, label_incident, ...), RecordStore, meta()

### Community 1 - "Control Archive and Incident Text"
Cohesion: 0.07
Nodes (22): show_incident(), ControlArchive, _as_of(), _ask(), _brain(), _demo(), _export_static(), _info() (+14 more)

### Community 2 - "Anonymizer Interface"
Cohesion: 0.12
Nodes (6): CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter

### Community 3 - "Viewer API Endpoints"
Cohesion: 0.09
Nodes (31): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+23 more)

### Community 4 - "aggregator (owner of the Operations Record)"
Cohesion: 0.22
Nodes (8): aggregator (owner of the Operations Record), aggregator README, Calendar tables (fill, run, beam_mode) and certification, part_ref table (parts with roles and times), view.py (orchestra info/show/plot), Several elements per entry (part_ref), Plan: realistic detector model by integrating cmscoord, Detector integration stages A-E

### Community 5 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 6 - "json"
Cohesion: 0.25
Nodes (6): test_static_demo_holds_the_finished_record_and_every_replay_step(), handle_api(), build_bundle(), put(), export(), key()

### Community 7 - "Anonymizer Design Decisions"
Cohesion: 0.07
Nodes (23): Anonymizer, anonymizer repo modules (shiftlist.py, people.py, variants.py, matcher.py, model.py), audit() recall target, Option A: llama.cpp server sidecar, Option B: Ollama sidecar, Option C: in-process llama-cpp-python, Option D: NER model (GLiNER / spaCy / Presidio), Pass-2 model choice (team vote) (+15 more)

### Community 8 - "Synthetic Event Generator"
Cohesion: 0.12
Nodes (11): _Gen, _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fault (+3 more)

### Community 9 - "GUI Plan and Pages"
Cohesion: 0.06
Nodes (26): Agent panel in Replay and Agent page, Build-a-Record control (not built, open decision), Device page (detector map, calendar, fault catalogue), GUI Plan (understand and check what has been built), Hand-written SVG charts (buildChart, knowledgeChart) instead of uPlot, How the Record is built page, Interfaces of unbuilt parts page, LLM content marks and 'Who writes what' page (removed in remake) (+18 more)

### Community 10 - "LLM Profile Config"
Cohesion: 0.11
Nodes (9): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile (+1 more)

### Community 11 - "generate"
Cohesion: 0.15
Nodes (9): preset(), generate(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused(), test_different_seed_gives_different_record(), test_same_seed_gives_identical_record(), test_small_preset_is_scaled_down_to_fit_a_tight_budget(), test_opened_record_is_read_only() (+1 more)

### Community 13 - "test_viewer.py"
Cohesion: 0.12
Nodes (20): call(), _call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known() (+12 more)

### Community 15 - "As-of Calendar Reads"
Cohesion: 0.11
Nodes (8): IncidentView, seen(), info(), plot_element(), bar(), dt(), tick(), do_POST()

### Community 16 - "generator.py"
Cohesion: 0.18
Nodes (6): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), SizeBudgetError, build_model()

### Community 17 - "RecordTools"
Cohesion: 0.11
Nodes (11): test_confidence_learns_from_reviews_and_evidence(), agent_report(), Brain, diagnose(), ScriptedBrain, Trigger, score(), Settings (+3 more)

### Community 19 - "test_store.py"
Cohesion: 0.17
Nodes (9): test_existing_record_is_not_overwritten_without_force(), _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once() (+1 more)

### Community 20 - "Repo Split Consolidation"
Cohesion: 0.14
Nodes (12): Component repositories (utils, aggregator, anonymizer, summarizer, sparsifier, orchestrator), Open question: DESIGN.md still describes folders of one repository, example-device repository, 2026-11-19 graph report, graphify knowledge graph of the seven repositories (H6, M6), Open question: add pyproject.toml to component repositories, Branch prototype/synthetic-record, README Quick start fails in zsh (comments as arguments, glob) (H5, Q1) (+4 more)

### Community 21 - "orchestra"
Cohesion: 0.13
Nodes (14): context, dockerfile, internal, name, networks, internal, build, image (+6 more)

### Community 22 - "Operations Record"
Cohesion: 0.25
Nodes (3): Incident (recovery action, confirmed cause, certification labels), Operations Orchestra, Operations Record

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 24 - "agent.py"
Cohesion: 0.17
Nodes (9): StoredEntry, learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), symptom_kind() (+1 more)

### Community 25 - "Summarizer: design decisions"
Cohesion: 0.06
Nodes (22): Failure, Hard rules, Interfaces (protocols only), Model and deployment, Model contract, Open, Prompts, Review by a shifter (+14 more)

### Community 26 - "typing"
Cohesion: 0.09
Nodes (3): LinkView, PartRef, describe()

### Community 27 - "precedents.py"
Cohesion: 0.22
Nodes (8): precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms()

### Community 28 - "Steps"
Cohesion: 0.15
Nodes (12): 0. Repository setup, 10. Facade and audit (`anonymizer.py`), 11. Toy experiment, 12. Wrap-up, 2. People (`people.py`), 3. Shift list (`shiftlist.py`), 4. Normalisation (`normalise.py`), 5. Word lists (`data/`) (+4 more)

### Community 29 - "Martin session 2026-11-16: Orchestra prototype and GUI"
Cohesion: 0.18
Nodes (14): Martin session 2026-11-16: Orchestra prototype and GUI, Demo-only features vs production-like features, Schema additions: service connections, settings, window summaries, Folders named after repositories with import-boundary test, GUI jobs: understand, browse, then replay, GUI remake (five ordered pages, replay as deliberate mode), HCAL-shaped seeded generator with hidden answers, Incident-relevant plots in the Record (+6 more)

### Community 31 - "Viewer Navigation and Replay"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 32 - "Anonymized"
Cohesion: 0.22
Nodes (7): Anonymized, 1. Types (`anonymizer/__init__.py`, `anonymizer/types.py`), 9. Pass 2 interface (`model.py`), Anonymizer Pass 1: development plan, Decisions (round 1, 2026-12-01), Decisions (round 2, 2026-12-01), Open questions

### Community 33 - "Anonymizer: design decisions"
Cohesion: 0.29
Nodes (5): Anonymizer: design decisions, Anonymizer, Feature debt, Anonymizer, Known limitations

### Community 34 - "LLM Example YAML"
Cohesion: 0.20
Nodes (11): default, backend, options, backend, options, api_key_env, base_url, model (+3 more)

### Community 35 - "Operations Orchestra Prototype Design and Hand-off"
Cohesion: 0.25
Nodes (5): Operations Orchestra Prototype Design and Hand-off, Feed Interfaces (adapters, anonymizer, summarizer, sparsifier), orchestra CLI commands (synth, info, show, plot, view, ask, demo), SourceAdapter contract (adapters/base.py), Viewer GUI (Record browser)

### Community 36 - "Martin session 2026-11-17: Slimming the Record, parts, and the agent"
Cohesion: 0.21
Nodes (11): Precedent rules: same element vs same symptom, Sparsification: four numbers per 15-minute window, Martin session 2026-11-17: Slimming the Record, parts, and the agent, Agent page judged by precedent reviews, Six read-only agent tools, cmscoord detector geometry dependency, Entry class/source/type tree, Precedent reviews table (+3 more)

### Community 38 - "make_server"
Cohesion: 0.24
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 39 - "example-device README"
Cohesion: 0.23
Nodes (10): Two-part prototype: feed skeleton and orchestra code on synthetic Record, example-device README, CMS Operations Orchestra, Proposal Fig. 2 story, Known limits of the synthetic Record, Planted fault situations, Record browser (orchestra view), Seeded synthetic generator (+2 more)

### Community 40 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 41 - "Operation Policy Config"
Cohesion: 0.22
Nodes (8): default, product, product_type, exempt, rules, paths, product, product_type

### Community 42 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 43 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 44 - "server.py"
Cohesion: 0.24
Nodes (3): package_dir(), source_path(), source_page()

### Community 45 - "Diagnosis agent"
Cohesion: 0.29
Nodes (8): Agent design: typed read-only tools, structured proposal, two brains, Compare LLM brain with scripted brain, LLM profiles kept in repository, keys in ~/.config, Diagnosis agent, Key lookup: environment then ~/.config/orchestra/keys.env, LLM brain, LLM profiles (config/llm.yaml, ORCHESTRA_LLM_CONFIG), Scripted brain

### Community 48 - "conftest.py"
Cohesion: 0.24
Nodes (5): end(), store(), tiny(), test_lv_trip_is_preceded_by_a_falling_voltage(), mean_voltage()

### Community 50 - "Operations Record"
Cohesion: 0.29
Nodes (6): Several elements per root cause (to-do), Record as one SQLite file, SQL confined to one module, Runs, fills and beam modes as calendar tables, Certification tracking: not certified yet by default, store bad ranges, Part references with roles and known-at times, Operations Record

### Community 52 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 68 - "test_view.py"
Cohesion: 0.33
Nodes (3): test_info_lists_incidents(), test_plot_writes_a_png(), test_show_incident_respects_as_of()

### Community 69 - "Sibling repository layout via PYTHONPATH"
Cohesion: 0.40
Nodes (5): aggregator repository, aggregator/linker.py direct-link builder (interface only), orchestrator repository, Sibling repository layout via PYTHONPATH, utils repository

### Community 70 - "Synthetic HCAL-like Example Device Generator"
Cohesion: 0.29
Nodes (7): Planted Case (planted.json), Planted Fault Modes (configure_failure, fed_comm_loss, lv_drift_trip, hot_channels, box_sync_loss, planned_change), What counts as a precedent (open question 2), Synthetic HCAL-like Example Device Generator, cmscoord adapter implementation, detector/ package interface (at, layers, part, units, translate, layout), Toy Detector Model (example_device/model.py)

### Community 71 - "As-of Reads (event time vs known-at)"
Cohesion: 0.33
Nodes (4): query_log table, As-of Read API (entries, state_at, incidents, ...), Orchestrator Query Tools (state, events, co_occurring, search_incidents, get_incident, series), Time-to-run lookup (lumisection clock)

### Community 72 - "Diagnosis Agent (structured proposal: known/new/uncertain)"
Cohesion: 0.33
Nodes (4): Diagnosis Agent (structured proposal: known/new/uncertain), Model Brain (OpenAI-compatible tool calling), precedent table (precedent reviews), Scripted Brain

### Community 73 - "cmscoord"
Cohesion: 0.40
Nodes (3): cmscoord, cmscoord layers (logical, frontend, backend, trigger, physical), cmscoord tables (units, components, membership)

### Community 76 - "make_handler"
Cohesion: 0.60
Nodes (4): make_handler(), do_GET(), do_POST(), _send()

### Community 77 - "RoleDirectory"
Cohesion: 0.22
Nodes (6): Anonymizer, RoleDirectory, AI decisions, Open questions, Salvatore: grilling the anonymizer Pass 1 plan into a checklist, What Salvatore did

### Community 78 - "test_agent.py"
Cohesion: 0.14
Nodes (13): call(), _fake_model(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known() (+5 more)

### Community 79 - "ModelBrain"
Cohesion: 0.15
Nodes (6): test_check_rejects_a_citation_no_tool_returned(), check(), Citation, ModelBrain, Proposal, QueryLog

### Community 80 - "Orchestra dev session"
Cohesion: 0.18
Nodes (10): 1. Start, 2. Pick the step, 3. Branch, 4. Implement, red → green, 5. Gate, 6. Push, PR, graph, 7. Session record, 8. dev-log commit (+2 more)

### Community 84 - "AI decisions"
Cohesion: 0.40
Nodes (5): AI decisions, Open questions, Salvatore: Pass 1 plan for the anonymizer, and the Orchestra Docker image, What Salvatore did, test_git_holds_only_an_example_without_keys()

### Community 85 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

## Knowledge Gaps
- **61 isolated node(s):** `operations-orchestra-example`, `Replay helpers (incident_frame, became_known, ...)`, `Write API (add_entry, supersede, open_incident, label_incident, ...)`, `Branch prototype/synthetic-record`, `RecordStore as main bridge between communities` (+56 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 446 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **31 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `Record Store and Write API` to `Control Archive and Incident Text`, `Viewer API Endpoints`, `aggregator (owner of the Operations Record)`, `LLM Profile Config`, `generate`, `._eid`, `_entry`, `As-of Calendar Reads`, `RecordTools`, `Record Info and Summary`, `test_store.py`, `Operations Record`, `agent.py`, `typing`, `precedents.py`, `DeviceModel`, `Operations Record`, `As-of Reads (event time vs known-at)`, `test_agent.py`, `ModelBrain`, `.entries`, `LinkRule`?**
  _High betweenness centrality (0.247) - this node is a cross-community bridge._
- **Are the 8 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 8 INFERRED edges - model-reasoned connections that need verification._
- **What connects `operations-orchestra-example`, `Replay helpers (incident_frame, became_known, ...)`, `Write API (add_entry, supersede, open_incident, label_incident, ...)` to the rest of the system?**
  _61 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Record Store and Write API` be split into smaller, more focused modules?**
  _Cohesion score 0.06218487394957983 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `Synthetic Event Generator` to `generator.py`, `generate`, `DeviceModel`?**
  _High betweenness centrality (0.055) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `_Gen` (e.g. with `DeviceConfig` and `DeviceModel`) actually correct?**
  _`_Gen` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Should `Control Archive and Incident Text` be split into smaller, more focused modules?**
  _Cohesion score 0.07402031930333818 - nodes in this community are weakly interconnected._