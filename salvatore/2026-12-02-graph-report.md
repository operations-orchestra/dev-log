# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 88 files · ~86,617 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 18, .lock 1, .toml 1)

## Summary
- 1288 nodes · 2512 edges · 95 communities (62 shown, 33 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 236 edges (avg confidence: 0.89)
- Token cost: 450,718 input · 0 output

## Community Hubs (Navigation)
- Record Read and Write API
- test_agent.py
- Viewer HTTP API
- Viewer App Script
- Synthetic Event Generator
- Record Store Design
- Anonymizer Pass 1 Decisions
- GUI Plan and Pages
- Entry
- test_viewer.py
- readings.py
- LLM Profile Config
- base.py
- plot_element
- generator.py
- RecordTools
- test_types.py
- Steps
- 2026-12-01-dev-session-skill.md
- Repo Split Consolidation
- DQM Archive Adapter
- SKILL.md
- Viewer Rendering Helpers
- .audit
- Matcher (matcher.py)
- ._eid
- dev-plan.md
- agent.py
- Precedent Comparison
- StoredEntry
- Docker Compose Setup
- store.py
- Static Demo Export
- Martin session 2026-11-16: Orchestra prototype and GUI
- CertificationAdapter
- Viewer Navigation
- ElogAdapter
- Import Boundary Tests
- quality.py
- LLM Example YAML
- Aggregator README Concepts
- Anonymizer Interface Types
- Entry
- Dev Session Skill Phases
- dataclasses
- StoredEntry
- Anonymizer Test Fixtures
- Anonymizer Audit and Limits
- tools.py
- Salvatore: Designing the summarizer for text-only incidents
- pytest
- Operation Policy Config
- Viewer Page Mounting
- Viewer Charts
- Direct Link Builder
- Record Core Concepts
- test_conftest.py
- Span (frozen Pass 1 -> Pass 2 handoff)
- Prototype Design Hand-off
- salvatore/2026-11-30-summarizer-design.md
- Summarizer: design decisions
- As-of Store Tests
- _fake_model
- .create
- test_view.py
- Source Adapter Contract
- Planted Faults and Detector
- Indico Downloader
- As-of Read Concepts
- Agent Confidence Concepts
- Detector Geometry (cmscoord)
- Shift List and Replacement
- _field_notes
- Viewer Entry Rendering
- Real-Data Guards
- RawRecord
- Salvatore: a skill for every development session, and setup scripts
- Anonymized Result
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

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 130 edges
2. `_Gen` - 34 edges
3. `generate()` - 29 edges
4. `RawRecord` - 21 edges
5. `ControlArchive` - 20 edges
6. `call()` - 20 edges
7. `esc()` - 20 edges
8. `RecordTools` - 19 edges
9. `plot_element()` - 19 edges
10. `_as_of()` - 19 edges

## Surprising Connections (you probably didn't know these)
- `AI decisions` --references--> `Span`  [INFERRED]
  dev-log/salvatore/2026-12-02-anonymizer-step1-types.md → anonymizer/anonymizer/types.py
- `Salvatore: anonymizer step 1, types` --references--> `Span`  [INFERRED]
  dev-log/salvatore/2026-12-02-anonymizer-step1-types.md → anonymizer/anonymizer/types.py
- `Salvatore: anonymizer step 1, types` --references--> `Anonymized`  [INFERRED]
  dev-log/salvatore/2026-12-02-anonymizer-step1-types.md → anonymizer/anonymizer/__init__.py
- `AI decisions` --references--> `Anonymized`  [INFERRED]
  dev-log/salvatore/2026-12-02-anonymizer-step1-types.md → anonymizer/anonymizer/__init__.py
- `1. Types (`anonymizer/__init__.py`, `anonymizer/types.py`)` --references--> `Anonymized`  [INFERRED]
  dev-log/anonymizer/dev-plan.md → anonymizer/anonymizer/__init__.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Hyperedges (group relationships)
- **Agent diagnosis flow: tools, confidence, citation check** — example_device_docs_design_diagnosis_agent, example_device_docs_design_query_tools, example_device_docs_design_confidence_model, example_device_docs_design_citation_check, example_device_docs_design_precedent_table [EXTRACTED 1.00]
- **Anonymizer Pass 1 pipeline: shift lookup -> variants -> matcher -> Pass 2 -> replacement** — dev_log_anonymizer_dev_plan_pass1anonymizer, dev_log_anonymizer_dev_plan_shiftlist, dev_log_anonymizer_dev_plan_variants, dev_log_anonymizer_dev_plan_matcher, dev_log_anonymizer_dev_plan_spanmodel, dev_log_anonymizer_dev_plan_replace [EXTRACTED 1.00]
- **Anonymizer two-pass pipeline** — dev_log_design_docs_2026_11_20_anonymizer_design_pass_1_deterministic_matching, dev_log_design_docs_2026_11_20_anonymizer_design_pass_2_model_contract, dev_log_design_docs_2026_11_20_anonymizer_design_replacement_tokens, dev_log_design_docs_2026_11_20_anonymizer_design_shift_list [EXTRACTED 1.00]
- **Detector model migration to cmscoord** — example_device_docs_detector_plan_detector_interface, example_device_docs_detector_plan_toy_detector_model, example_device_docs_detector_plan_cmscoord_adapter, example_device_docs_detector_plan_lv_overlay, aggregator_aggregator_readme_part_ref [EXTRACTED 1.00]
- **Adaptations that keep example-device working after the repository split** — dev_log_salvatore_2026_11_19_consolidation_package_folder_layout, dev_log_salvatore_2026_11_19_consolidation_pythonpath_sibling_discovery, dev_log_salvatore_2026_11_19_consolidation_viewer_importlib_lookup, dev_log_salvatore_2026_11_19_consolidation_boundary_test_per_package, dev_log_salvatore_2026_11_19_consolidation_llm_profiles_location [EXTRACTED 1.00]
- **GUI remake: ordered pages (detector, how built, what is in it, scenarios, replay)** — example_device_docs_gui_plan_gui_remake, example_device_docs_gui_plan_detector_map_page, example_device_docs_gui_plan_how_the_record_is_built_page, example_device_docs_gui_plan_tables_page, example_device_docs_gui_plan_scenarios_page, example_device_docs_gui_plan_replay_mode [EXTRACTED 1.00]
- **Pass-2 local model options** — dev_log_design_docs_2026_11_20_anonymizer_design_option_a_llama_cpp_server_sidecar, dev_log_design_docs_2026_11_20_anonymizer_design_option_b_ollama_sidecar, dev_log_design_docs_2026_11_20_anonymizer_design_option_c_in_process_llama_cpp_python, dev_log_design_docs_2026_11_20_anonymizer_design_option_d_ner_model [EXTRACTED 1.00]
- **Summarizer draft flow: describe inputs, model contract, validate, store, human review** — dev_log_design_docs_2026_11_30_summarizer_design_describer, dev_log_design_docs_2026_11_30_summarizer_design_model_contract, dev_log_design_docs_2026_11_30_summarizer_design_summaryfailed, dev_log_design_docs_2026_11_30_summarizer_design_record_entry_storage, dev_log_design_docs_2026_11_30_summarizer_design_human_final_say [EXTRACTED 1.00]
- **Operations Orchestra component repos** — aggregator_readme_aggregator, anonymizer_readme_anonymizer, orchestrator_readme_orchestrator, sparsifier_readme_sparsifier, summarizer_readme_summarizer, utils_readme_utils [INFERRED 0.85]
- **Personal-data guardrails keeping real data out of tests, images and hosted models** — anonymizer_tests_fixtures_readme_fixture_path_guard, dev_log_skills_orchestra_dev_session_skill_staged_diff_check, dev_log_salvatore_2026_12_01_anonymizer_pass1_plan_and_docker_dockerignore_allowlist, dev_log_anonymizer_dev_plan_endpoint_check, dev_log_design_docs_2026_11_30_summarizer_design_local_models_only [INFERRED 0.85]
- **Personal-data hard rule enforcement** — dev_log_design_docs_2026_11_20_anonymizer_design_hard_rules, dev_log_salvatore_2026_11_20_anonymizer_design_private_endpoint_check, dev_log_design_docs_2026_11_20_anonymizer_design_utils_docker_packaging, dev_log_salvatore_2026_11_20_anonymizer_design_project_claude_md [INFERRED 0.85]
- **Precedent matching: rules, confidence, expert reviews, agent page** — dev_log_martin_2026_11_16_orchestra_prototype_gui_precedent_rules, dev_log_martin_2026_11_17_record_and_agent_precedent_confidence, dev_log_martin_2026_11_17_record_and_agent_precedent_reviews, dev_log_martin_2026_11_17_record_and_agent_agent_page [INFERRED 0.85]
- **Evolution of Record content design (sparsification to status-change readings and part references)** — dev_log_martin_2026_11_16_orchestra_prototype_gui_sparsification, dev_log_martin_2026_11_17_record_and_agent_status_change_readings, dev_log_martin_2026_11_16_orchestra_prototype_gui_multi_element_cause, dev_log_martin_2026_11_17_record_and_agent_part_references, dev_log_martin_2026_11_17_record_and_agent_calendar_tables [INFERRED 0.85]
- **Record time-integrity properties** — example_device_docs_design_as_of_reads, example_device_docs_design_append_only, example_device_docs_design_state_lookback, aggregator_aggregator_readme_three_incident_labels [INFERRED 0.85]

## Communities (95 total, 33 thin omitted)

### Community 0 - "Record Read and Write API"
Cohesion: 0.06
Nodes (26): show_incident(), ControlArchive, _as_of(), _ask(), _brain(), _demo(), _export_static(), _info() (+18 more)

### Community 1 - "test_agent.py"
Cohesion: 0.20
Nodes (11): call(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_check_rejects_a_citation_no_tool_returned(), test_confidence_learns_from_reviews_and_evidence(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known() (+3 more)

### Community 2 - "Viewer HTTP API"
Cohesion: 0.09
Nodes (31): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+23 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 5 - "Record Store Design"
Cohesion: 0.06
Nodes (4): Replay helpers (incident_frame, became_known, ...), Write API (add_entry, supersede, open_incident, label_incident, ...), RecordStore, meta()

### Community 6 - "Anonymizer Pass 1 Decisions"
Cohesion: 0.07
Nodes (23): Anonymizer, anonymizer repo modules (shiftlist.py, people.py, variants.py, matcher.py, model.py), audit() recall target, Option A: llama.cpp server sidecar, Option B: Ollama sidecar, Option C: in-process llama-cpp-python, Option D: NER model (GLiNER / spaCy / Presidio), Pass-2 model choice (team vote) (+15 more)

### Community 7 - "GUI Plan and Pages"
Cohesion: 0.06
Nodes (26): Agent panel in Replay and Agent page, Build-a-Record control (not built, open decision), Device page (detector map, calendar, fault catalogue), GUI Plan (understand and check what has been built), Hand-written SVG charts (buildChart, knowledgeChart) instead of uPlot, How the Record is built page, Interfaces of unbuilt parts page, LLM content marks and 'Who writes what' page (removed in remake) (+18 more)

### Community 8 - "Entry"
Cohesion: 0.29
Nodes (3): Series, Sparsifier, StatusRule

### Community 9 - "test_viewer.py"
Cohesion: 0.05
Nodes (34): call(), _call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known() (+26 more)

### Community 10 - "readings.py"
Cohesion: 0.20
Nodes (3): status_changes(), StatusRule, write_archive()

### Community 11 - "LLM Profile Config"
Cohesion: 0.13
Nodes (8): profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile, read_keys_file()

### Community 13 - "plot_element"
Cohesion: 0.14
Nodes (6): IncidentView, info(), plot_element(), bar(), dt(), tick()

### Community 15 - "generator.py"
Cohesion: 0.05
Nodes (31): DeviceConfig, preset(), estimate_bytes(), estimate_rows(), fit_to_budget(), generate(), SizeBudgetError, build_model() (+23 more)

### Community 17 - "test_types.py"
Cohesion: 0.15
Nodes (17): Span, _call_kwargs(), _span(), test_example_author_role_is_the_role_of_their_own_name(), test_example_counts_match_its_tokens(), test_example_output_keeps_no_address(), test_pass1_hints_index_the_rewritten_text(), test_pass1_rejects_a_hint_that_does_not_fit_the_rewritten_text() (+9 more)

### Community 18 - "Steps"
Cohesion: 0.20
Nodes (10): 0. Repository setup, 12. Wrap-up, 2. People (`people.py`), 3. Shift list (`shiftlist.py`), 4. Normalisation (`normalise.py`), 5. Word lists (`data/`), 6. Variants (`variants.py`), 7. Matcher (`matcher.py`) (+2 more)

### Community 19 - "2026-12-01-dev-session-skill.md"
Cohesion: 0.29
Nodes (8): dev-log README, One-time developer setup (setup-workspace.sh, install-tools.sh, orchestra.member), dev-log Claude Code plugin marketplace (orchestra plugin), Session records (dev-log/<member>/YYYY-MM-DD-topic.md), Setup scripts (setup-workspace.sh, install-tools.sh in utils), Implement red -> green, one commit per checkbox, Session record and dev-log commit with graph report (phases 7-8), Branch per step, stacked on unmerged predecessor

### Community 20 - "Repo Split Consolidation"
Cohesion: 0.14
Nodes (12): Component repositories (utils, aggregator, anonymizer, summarizer, sparsifier, orchestrator), Open question: DESIGN.md still describes folders of one repository, example-device repository, 2026-11-19 graph report, graphify knowledge graph of the seven repositories (H6, M6), Open question: add pyproject.toml to component repositories, Branch prototype/synthetic-record, README Quick start fails in zsh (comments as arguments, glob) (H5, Q1) (+4 more)

### Community 22 - "SKILL.md"
Cohesion: 0.18
Nodes (7): Gate: pixi run test && pixi run test-anon, Step 0: Repository setup, operations-orchestra Docker image (utils/Dockerfile, two-stage pixi build), Session: anonymizer step 0, repository setup (2026-12-02), Session automation options (terminal, CI gate, bundles, bootstrap, fewer stops), Tests and gate run in operations-orchestra:latest image, PR message written unasked (phase 6)

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 24 - ".audit"
Cohesion: 0.29
Nodes (6): 10. Facade and audit (`anonymizer.py`), 11. Toy experiment, Anonymizer Pass 1: development plan, Decisions (round 1, 2026-12-01), Decisions (round 2, 2026-12-01), Open questions

### Community 25 - "Matcher (matcher.py)"
Cohesion: 0.25
Nodes (6): Matcher (matcher.py), PeopleDirectory / YamlPeopleDirectory (people.py), RoleDirectory (to delete), Name variants (variants.py), No CMS-backed PeopleDirectory or daily refresh (debt), Open: matching rule for 4-character names

### Community 27 - "dev-plan.md"
Cohesion: 0.36
Nodes (6): Anonymizer: design decisions, RawRecord imported across repositories (debt), Feature debt, Anonymizer has no environment of its own (debt), utils/docker-compose.yml (internal network, read-only mounts), Original nine-step Pass 1 plan (superseded)

### Community 28 - "agent.py"
Cohesion: 0.18
Nodes (7): Citation, ModelBrain, Proposal, ScriptedBrain, score(), Settings, verdict()

### Community 29 - "Precedent Comparison"
Cohesion: 0.18
Nodes (9): agent_report(), precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary() (+1 more)

### Community 31 - "Docker Compose Setup"
Cohesion: 0.13
Nodes (14): context, dockerfile, internal, name, networks, internal, build, image (+6 more)

### Community 32 - "store.py"
Cohesion: 0.14
Nodes (3): LinkView, PartRef, describe()

### Community 33 - "Static Demo Export"
Cohesion: 0.29
Nodes (5): test_static_demo_holds_the_finished_record_and_every_replay_step(), build_bundle(), put(), export(), key()

### Community 34 - "Martin session 2026-11-16: Orchestra prototype and GUI"
Cohesion: 0.06
Nodes (51): Martin session 2026-11-16: Orchestra prototype and GUI, Agent design: typed read-only tools, structured proposal, two brains, Demo-only features vs production-like features, Schema additions: service connections, settings, window summaries, GUI jobs: understand, browse, then replay, GUI remake (five ordered pages, replay as deliberate mode), HCAL-shaped seeded generator with hidden answers, Incident-relevant plots in the Record (+43 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 38 - "Import Boundary Tests"
Cohesion: 0.29
Nodes (6): Folders named after repositories with import-boundary test, _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 40 - "LLM Example YAML"
Cohesion: 0.20
Nodes (11): default, backend, options, backend, options, api_key_env, base_url, model (+3 more)

### Community 41 - "Aggregator README Concepts"
Cohesion: 0.22
Nodes (8): aggregator (owner of the Operations Record), aggregator README, Calendar tables (fill, run, beam_mode) and certification, part_ref table (parts with roles and times), view.py (orchestra info/show/plot), Several elements per entry (part_ref), Plan: realistic detector model by integrating cmscoord, Detector integration stages A-E

### Community 42 - "Anonymizer Interface Types"
Cohesion: 0.18
Nodes (8): Anonymized, 1. Types (`anonymizer/__init__.py`, `anonymizer/types.py`), 9. Pass 2 interface (`model.py`), AI decisions, Open questions, Salvatore: Pass 1 plan for the anonymizer, and the Orchestra Docker image, What Salvatore did, test_git_holds_only_an_example_without_keys()

### Community 43 - "Entry"
Cohesion: 0.22
Nodes (3): Interfaces (protocols only), AI decisions, Entry

### Community 44 - "Dev Session Skill Phases"
Cohesion: 0.18
Nodes (11): 1. Start, 2. Pick the step, 3. Branch, 4. Implement, red → green, 5. Gate, 6. Push, PR, graph, 7. Session record, 8. dev-log commit (+3 more)

### Community 45 - "dataclasses"
Cohesion: 0.13
Nodes (11): Anonymizer, Pass1Result, test_pass1_result_fields_in_q8_order(), test_pass1_result_rejects_non_spans(), AI decisions, Feature debt added, Goal, Known limitations added (+3 more)

### Community 46 - "StoredEntry"
Cohesion: 0.23
Nodes (8): StoredEntry, learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), symptom_kind()

### Community 47 - "Anonymizer Test Fixtures"
Cohesion: 0.31
Nodes (4): fixture_path(), fixtures_dir(), _no_real_data_env(), Test fixtures: synthetic only

### Community 48 - "Anonymizer Audit and Limits"
Cohesion: 0.25
Nodes (5): audit(): seeded stratified sample, recall and over-redaction (Q17-Q20), Toy experiment with synthetic records, Word lists (jargon.txt, common_en.txt) (Q3), Anonymizer, Known limitations

### Community 49 - "tools.py"
Cohesion: 0.18
Nodes (3): check(), Call, QueryLog

### Community 50 - "Salvatore: Designing the summarizer for text-only incidents"
Cohesion: 0.21
Nodes (6): Storage as a Record entry, Open questions, Salvatore: Designing the summarizer for text-only incidents, What Salvatore did, Summarizer, Summary

### Community 51 - "pytest"
Cohesion: 0.30
Nodes (8): _entry(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once(), test_opened_record_is_read_only(), test_unknown_element_is_rejected()

### Community 52 - "Operation Policy Config"
Cohesion: 0.22
Nodes (8): default, product, product_type, exempt, rules, paths, product, product_type

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 56 - "Record Core Concepts"
Cohesion: 0.25
Nodes (3): Incident (recovery action, confirmed cause, certification labels), Operations Orchestra, Operations Record

### Community 57 - "test_conftest.py"
Cohesion: 0.20
Nodes (3): test_fixture_path_refuses_real_file_names(), test_fixture_path_refuses_to_leave_fixtures(), test_span_rejects_bad_offsets()

### Community 58 - "Span (frozen Pass 1 -> Pass 2 handoff)"
Cohesion: 0.18
Nodes (10): Pass1Result(text, replaced, hints), Span (frozen Pass 1 -> Pass 2 handoff), Describer protocol and registry (utils), Model contract, PartSpan, Versioned prompt files (summarizer/prompts/<purpose>/v<n>.md), Summary stored as HI report Record entry, Summarizer protocol (summarize, which_parts) (+2 more)

### Community 59 - "Prototype Design Hand-off"
Cohesion: 0.25
Nodes (5): Operations Orchestra Prototype Design and Hand-off, Feed Interfaces (adapters, anonymizer, summarizer, sparsifier), orchestra CLI commands (synth, info, show, plot, view, ask, demo), SourceAdapter contract (adapters/base.py), Viewer GUI (Record browser)

### Community 60 - "salvatore/2026-11-30-summarizer-design.md"
Cohesion: 0.25
Nodes (3): SpanModel protocol / StubModel (model.py, Pass 2 interface), Shared llama.cpp sidecar with anonymizer Pass 2, Pass 2 is a stub (debt)

### Community 61 - "Summarizer: design decisions"
Cohesion: 0.22
Nodes (9): Failure, Hard rules, Model and deployment, Open, Prompts, Review by a shifter, Scope of v1, Summarizer: design decisions (+1 more)

### Community 63 - "_fake_model"
Cohesion: 0.25
Nodes (3): _fake_model(), test_model_brain_citations_are_checked(), test_model_brain_speaks_the_tool_calling_protocol()

### Community 65 - "test_view.py"
Cohesion: 0.33
Nodes (3): test_info_lists_incidents(), test_plot_writes_a_png(), test_show_incident_respects_as_of()

### Community 67 - "Planted Faults and Detector"
Cohesion: 0.29
Nodes (7): Planted Case (planted.json), Planted Fault Modes (configure_failure, fed_comm_loss, lv_drift_trip, hot_channels, box_sync_loss, planned_change), What counts as a precedent (open question 2), Synthetic HCAL-like Example Device Generator, cmscoord adapter implementation, detector/ package interface (at, layers, part, units, translate, layout), Toy Detector Model (example_device/model.py)

### Community 69 - "As-of Read Concepts"
Cohesion: 0.33
Nodes (4): query_log table, As-of Read API (entries, state_at, incidents, ...), Orchestrator Query Tools (state, events, co_occurring, search_incidents, get_incident, series), Time-to-run lookup (lumisection clock)

### Community 70 - "Agent Confidence Concepts"
Cohesion: 0.33
Nodes (4): Diagnosis Agent (structured proposal: known/new/uncertain), Model Brain (OpenAI-compatible tool calling), precedent table (precedent reviews), Scripted Brain

### Community 71 - "Detector Geometry (cmscoord)"
Cohesion: 0.40
Nodes (3): cmscoord, cmscoord layers (logical, frontend, backend, trigger, physical), cmscoord tables (units, components, membership)

### Community 73 - "Shift List and Replacement"
Cohesion: 0.40
Nodes (3): Normalisation with offset map (normalise.py), Replacement and fields (replace.py), Shift list loader (shiftlist.py, on_shift, on_shift_any)

### Community 74 - "_field_notes"
Cohesion: 0.40
Nodes (3): _field_notes(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens()

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 77 - "RawRecord"
Cohesion: 0.22
Nodes (7): Anonymizer, AI decisions, Open questions, Salvatore: grilling the anonymizer Pass 1 plan into a checklist, What Salvatore did, DataQualityAdapter, RawRecord

### Community 78 - "Salvatore: a skill for every development session, and setup scripts"
Cohesion: 0.50
Nodes (4): AI decisions, Open questions, Salvatore: a skill for every development session, and setup scripts, What Salvatore did

## Knowledge Gaps
- **70 isolated node(s):** `operations-orchestra-example`, `Branch prototype/synthetic-record`, `RecordStore as main bridge between communities`, `Session automation options (terminal, CI gate, bundles, bootstrap, fewer stops)`, `Implement red -> green, one commit per checkbox` (+65 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 482 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **33 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `Record Store Design` to `store.py`, `.create`, `Record Read and Write API`, `Martin session 2026-11-16: Orchestra prototype and GUI`, `Viewer HTTP API`, `As-of Read Concepts`, `Aggregator README Concepts`, `LLM Profile Config`, `plot_element`, `As-of Calendar Reads`, `generator.py`, `StoredEntry`, `tools.py`, `Direct Link Builder`, `Record Core Concepts`, `._eid`, `Precedent Comparison`, `StoredEntry`?**
  _High betweenness centrality (0.220) - this node is a cross-community bridge._
- **Are the 8 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 8 INFERRED edges - model-reasoned connections that need verification._
- **What connects `operations-orchestra-example`, `Branch prototype/synthetic-record`, `RecordStore as main bridge between communities` to the rest of the system?**
  _70 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Record Read and Write API` be split into smaller, more focused modules?**
  _Cohesion score 0.05853174603174603 - nodes in this community are weakly interconnected._
- **Why does `Salvatore: anonymizer step 1, types` connect `dataclasses` to `test_types.py`, `Anonymizer Interface Types`, `dev-plan.md`?**
  _High betweenness centrality (0.069) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `_Gen` (e.g. with `DeviceConfig` and `DeviceModel`) actually correct?**
  _`_Gen` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08816326530612245 - nodes in this community are weakly interconnected._