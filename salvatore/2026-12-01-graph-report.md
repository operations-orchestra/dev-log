# Graph Report - operations-orchestra  (2026-12-01)

## Corpus Check
- 73 files · ~76,076 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 21 file(s) not represented in the graph (top: (none) 17, .lock 1, .toml 1)
- WARNING: 21 of 95 files seen (22%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1118 nodes · 2248 edges · 62 communities (38 shown, 24 thin omitted)
- Extraction: 90% EXTRACTED · 10% INFERRED · 0% AMBIGUOUS · INFERRED: 223 edges (avg confidence: 0.88)
- Token cost: 332,459 input · 0 output

## Community Hubs (Navigation)
- Record Store and Write API
- Control Archive and Incident Text
- Anonymizer Interface
- Viewer API Endpoints
- aggregator (owner of the Operations Record)
- Viewer App Script
- server.py
- Anonymizer Design Decisions
- Synthetic Event Generator
- GUI Plan and Pages
- LLM Profile Config
- generator.py
- test_viewer.py
- _entry
- As-of Calendar Reads
- ModelBrain
- Incident Reads and Proposals
- pytest
- Repo Split Consolidation
- orchestra
- Operations Record
- Viewer Rendering Helpers
- Diagnosis Agent Core
- Summarizer: design decisions
- precedents.py
- show_incident
- Martin session 2026-11-16: Orchestra prototype and GUI
- test_agent.py
- Viewer Navigation and Replay
- LLM Example YAML
- Operations Orchestra Prototype Design and Hand-off
- tools.py
- Direct-Link Builder
- Operation Policy Config
- Viewer Page Mounting
- Viewer Charts
- agent.py
- As-of Store Tests
- typing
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
- Synthetic HCAL-like Example Device Generator
- As-of Reads (event time vs known-at)
- Diagnosis Agent (structured proposal: known/new/uncertain)
- cmscoord

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 130 edges
2. `_Gen` - 34 edges
3. `generate()` - 29 edges
4. `ControlArchive` - 21 edges
5. `RecordTools` - 20 edges
6. `call()` - 20 edges
7. `esc()` - 20 edges
8. `RawRecord` - 19 edges
9. `plot_element()` - 19 edges
10. `_as_of()` - 19 edges

## Surprising Connections (you probably didn't know these)
- `Record as one SQLite file, SQL confined to one module` --references--> `RecordStore`  [INFERRED]
  dev-log/martin/2026-11-16-orchestra-prototype-gui.md → aggregator/aggregator/store.py
- `Interfaces (protocols only)` --references--> `Entry`  [INFERRED]
  dev-log/design-docs/2026-11-30-summarizer-design.md → utils/utils/entry.py
- `AI decisions` --references--> `Entry`  [INFERRED]
  dev-log/salvatore/2026-11-30-summarizer-design.md → utils/utils/entry.py
- `AI decisions` --references--> `Anonymized`  [INFERRED]
  dev-log/salvatore/2026-12-01-anonymizer-pass1-plan-and-docker.md → anonymizer/anonymizer/__init__.py
- `AI decisions` --references--> `RoleDirectory`  [INFERRED]
  dev-log/salvatore/2026-12-01-anonymizer-pass1-plan-and-docker.md → anonymizer/anonymizer/__init__.py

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

## Communities (62 total, 24 thin omitted)

### Community 0 - "Record Store and Write API"
Cohesion: 0.06
Nodes (4): Replay helpers (incident_frame, became_known, ...), Write API (add_entry, supersede, open_incident, label_incident, ...), RecordStore, meta()

### Community 1 - "Control Archive and Incident Text"
Cohesion: 0.05
Nodes (23): ControlArchive, DqmArchive, _as_of(), _ask(), _brain(), _demo(), _export_static(), _info() (+15 more)

### Community 2 - "Anonymizer Interface"
Cohesion: 0.06
Nodes (12): Anonymized, Anonymizer, RoleDirectory, AI decisions, CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter (+4 more)

### Community 3 - "Viewer API Endpoints"
Cohesion: 0.09
Nodes (31): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+23 more)

### Community 4 - "aggregator (owner of the Operations Record)"
Cohesion: 0.22
Nodes (8): aggregator (owner of the Operations Record), aggregator README, Calendar tables (fill, run, beam_mode) and certification, part_ref table (parts with roles and times), view.py (orchestra info/show/plot), Several elements per entry (part_ref), Plan: realistic detector model by integrating cmscoord, Detector integration stages A-E

### Community 5 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 6 - "server.py"
Cohesion: 0.05
Nodes (20): test_static_demo_holds_the_finished_record_and_every_replay_step(), _describe_module(), package_dir(), source_path(), Current, find_records(), handle_api(), make_handler() (+12 more)

### Community 7 - "Anonymizer Design Decisions"
Cohesion: 0.07
Nodes (23): Anonymizer, anonymizer repo modules (shiftlist.py, people.py, variants.py, matcher.py, model.py), audit() recall target, Option A: llama.cpp server sidecar, Option B: Ollama sidecar, Option C: in-process llama-cpp-python, Option D: NER model (GLiNER / spaCy / Presidio), Pass-2 model choice (team vote) (+15 more)

### Community 8 - "Synthetic Event Generator"
Cohesion: 0.13
Nodes (6): _Gen, Fault, status_of(), write_archive(), write_archive(), to_iso()

### Community 9 - "GUI Plan and Pages"
Cohesion: 0.06
Nodes (26): Agent panel in Replay and Agent page, Build-a-Record control (not built, open decision), Device page (detector map, calendar, fault catalogue), GUI Plan (understand and check what has been built), Hand-written SVG charts (buildChart, knowledgeChart) instead of uPlot, How the Record is built page, Interfaces of unbuilt parts page, LLM content marks and 'Who writes what' page (removed in remake) (+18 more)

### Community 10 - "LLM Profile Config"
Cohesion: 0.11
Nodes (9): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile (+1 more)

### Community 11 - "generator.py"
Cohesion: 0.06
Nodes (30): DeviceConfig, preset(), estimate_bytes(), estimate_rows(), fit_to_budget(), generate(), SizeBudgetError, build_model() (+22 more)

### Community 13 - "test_viewer.py"
Cohesion: 0.12
Nodes (20): call(), _call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known() (+12 more)

### Community 15 - "As-of Calendar Reads"
Cohesion: 0.10
Nodes (8): IncidentView, info(), marks_detector(), plot_element(), bar(), dt(), tick(), scope()

### Community 16 - "ModelBrain"
Cohesion: 0.24
Nodes (5): test_check_rejects_a_citation_no_tool_returned(), check(), Citation, ModelBrain, Proposal

### Community 19 - "pytest"
Cohesion: 0.07
Nodes (22): Folders named after repositories with import-boundary test, call(), pair(), test_agent_report_judges_by_later_reviews_only(), test_the_gui_endpoint_shows_only_what_was_known(), _all_imports(), _folder(), _imports() (+14 more)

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

### Community 24 - "Diagnosis Agent Core"
Cohesion: 0.23
Nodes (8): StoredEntry, learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), symptom_kind()

### Community 25 - "Summarizer: design decisions"
Cohesion: 0.06
Nodes (26): Anonymizer: design decisions, Failure, Hard rules, Interfaces (protocols only), Model and deployment, Model contract, Open, Prompts (+18 more)

### Community 27 - "precedents.py"
Cohesion: 0.22
Nodes (8): precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms()

### Community 28 - "show_incident"
Cohesion: 0.13
Nodes (4): LinkView, PartRef, describe(), show_incident()

### Community 29 - "Martin session 2026-11-16: Orchestra prototype and GUI"
Cohesion: 0.06
Nodes (53): Martin session 2026-11-16: Orchestra prototype and GUI, Agent design: typed read-only tools, structured proposal, two brains, Demo-only features vs production-like features, Schema additions: service connections, settings, window summaries, GUI jobs: understand, browse, then replay, GUI remake (five ordered pages, replay as deliberate mode), HCAL-shaped seeded generator with hidden answers, Incident-relevant plots in the Record (+45 more)

### Community 30 - "test_agent.py"
Cohesion: 0.16
Nodes (11): seen(), _fake_model(), do_POST(), run(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known(), test_model_brain_citations_are_checked() (+3 more)

### Community 31 - "Viewer Navigation and Replay"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 34 - "LLM Example YAML"
Cohesion: 0.20
Nodes (11): default, backend, options, backend, options, api_key_env, base_url, model (+3 more)

### Community 35 - "Operations Orchestra Prototype Design and Hand-off"
Cohesion: 0.25
Nodes (5): Operations Orchestra Prototype Design and Hand-off, Feed Interfaces (adapters, anonymizer, summarizer, sparsifier), orchestra CLI commands (synth, info, show, plot, view, ask, demo), SourceAdapter contract (adapters/base.py), Viewer GUI (Record browser)

### Community 41 - "Operation Policy Config"
Cohesion: 0.22
Nodes (8): default, product, product_type, exempt, rules, paths, product, product_type

### Community 42 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 43 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 46 - "agent.py"
Cohesion: 0.18
Nodes (9): test_confidence_learns_from_reviews_and_evidence(), agent_report(), Brain, diagnose(), ScriptedBrain, Trigger, score(), Settings (+1 more)

### Community 52 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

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

## Knowledge Gaps
- **61 isolated node(s):** `operations-orchestra-example`, `Replay helpers (incident_frame, became_known, ...)`, `Write API (add_entry, supersede, open_incident, label_incident, ...)`, `Branch prototype/synthetic-record`, `RecordStore as main bridge between communities` (+56 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 422 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **24 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `Record Store and Write API` to `Viewer API Endpoints`, `aggregator (owner of the Operations Record)`, `server.py`, `LLM Profile Config`, `generator.py`, `._eid`, `_entry`, `As-of Calendar Reads`, `Record Info and Summary`, `pytest`, `Operations Record`, `Diagnosis Agent Core`, `precedents.py`, `show_incident`, `Martin session 2026-11-16: Orchestra prototype and GUI`, `test_agent.py`, `tools.py`, `Direct-Link Builder`, `agent.py`, `typing`, `As-of Reads (event time vs known-at)`?**
  _High betweenness centrality (0.261) - this node is a cross-community bridge._
- **Are the 8 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 8 INFERRED edges - model-reasoned connections that need verification._
- **What connects `operations-orchestra-example`, `Replay helpers (incident_frame, became_known, ...)`, `Write API (add_entry, supersede, open_incident, label_incident, ...)` to the rest of the system?**
  _61 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Record Store and Write API` be split into smaller, more focused modules?**
  _Cohesion score 0.06218487394957983 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `Synthetic Event Generator` to `generator.py`?**
  _High betweenness centrality (0.050) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `_Gen` (e.g. with `DeviceConfig` and `DeviceModel`) actually correct?**
  _`_Gen` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Should `Control Archive and Incident Text` be split into smaller, more focused modules?**
  _Cohesion score 0.05311676909569798 - nodes in this community are weakly interconnected._