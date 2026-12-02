# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 75 files · ~74,245 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 97 files seen (23%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1565 nodes · 3805 edges · 84 communities (56 shown, 28 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 318 edges (avg confidence: 0.89)
- Token cost: 450,718 input · 0 output

## Community Hubs (Navigation)
- test_shiftlist.py
- .propose
- Viewer HTTP API
- Viewer App Script
- Synthetic Event Generator
- RecordStore
- Entry
- QueryLog
- confidence.py
- test_viewer.py
- linker.py
- llm_config.py
- RawRecord
- plot_element
- generator.py
- RecordTools
- test_types.py
- normalise
- role_token
- test_audit.py
- test_variants.py
- precedents.py
- Viewer Rendering Helpers
- DqmArchive
- shiftlist.py
- install-tools.sh
- setup-workspace.sh
- generate
- StoredEntry
- test_model.py
- matcher.py
- plan.py
- orchestra_cli.py
- Viewer Navigation
- anonymizer.py
- test_people.py
- .get
- Anonymized
- test_replace.py
- control_archive.py
- test_matcher.py
- ControlArchive
- handle_api
- Span
- store.py
- test_anonymizer.py
- pytest
- agent.py
- quality.py
- Viewer Page Mounting
- Viewer Charts
- _describe_module
- run_pass2
- .trace
- anonymizer/tests/conftest.py
- readings.py
- test_boundaries.py
- test_conftest.py
- As-of Store Tests
- test_agent.py
- Profile
- _ListDirectory
- Pass1Anonymizer
- server.py
- json
- SpanModel
- anonymizer/model.py
- .audit
- Viewer Entry Rendering
- SourceAdapter
- fixture
- make_handler

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `match()` - 66 edges
3. `Person` - 39 edges
4. `Span` - 35 edges
5. `_Gen` - 34 edges
6. `variants()` - 33 edges
7. `YamlPeopleDirectory` - 32 edges
8. `normalise()` - 32 edges
9. `person_variants()` - 30 edges
10. `generate()` - 29 edges

## Surprising Connections (you probably didn't know these)
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_anonymizer.py → example-device/adapters/base.py
- `traced()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_audit.py → example-device/adapters/base.py
- `test_strip_author()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_replace.py → example-device/adapters/base.py
- `_brain()` --uses--> `ScriptedBrain`  [INFERRED]
  example-device/orchestra_cli.py → orchestrator/orchestrator/agent.py
- `_demo()` --uses--> `ScriptedBrain`  [INFERRED]
  example-device/orchestra_cli.py → orchestrator/orchestrator/agent.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (84 total, 28 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.09
Nodes (40): ShiftFileError, ShiftList, crew(), example(), handover(), one(), people(), shift() (+32 more)

### Community 1 - ".propose"
Cohesion: 0.36
Nodes (5): test_confidence_learns_from_reviews_and_evidence(), ScriptedBrain, score(), Settings, verdict()

### Community 2 - "Viewer HTTP API"
Cohesion: 0.08
Nodes (33): agent(), agent_report(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted() (+25 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "Synthetic Event Generator"
Cohesion: 0.25
Nodes (3): _Gen, Fault, to_iso()

### Community 6 - "Entry"
Cohesion: 0.11
Nodes (5): Series, Sparsifier, StatusRule, Entry, overlaps()

### Community 7 - "QueryLog"
Cohesion: 0.24
Nodes (4): test_check_rejects_a_citation_no_tool_returned(), check(), Proposal, QueryLog

### Community 8 - "confidence.py"
Cohesion: 0.22
Nodes (7): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), Call

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "llm_config.py"
Cohesion: 0.20
Nodes (9): _brain(), _profiles(), test_git_holds_only_an_example_without_keys(), test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile() (+1 more)

### Community 12 - "RawRecord"
Cohesion: 0.12
Nodes (6): CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter

### Community 13 - "plot_element"
Cohesion: 0.09
Nodes (12): describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick(), scope() (+4 more)

### Community 15 - "generator.py"
Cohesion: 0.15
Nodes (7): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), build_model(), DeviceModel, write_model()

### Community 16 - "RecordTools"
Cohesion: 0.12
Nodes (6): test_the_agent_sees_nothing_after_the_moment(), Brain, diagnose(), Trigger, RecordTools, ToolResult

### Community 17 - "test_types.py"
Cohesion: 0.11
Nodes (23): Pass1Result, test_find_takes_the_rewritten_text_and_the_hints(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name() (+15 more)

### Community 18 - "normalise"
Cohesion: 0.06
Nodes (38): _clusters(), _combines(), family_parts(), _fold(), _is_accent(), normalise(), Normalised, particle_forms() (+30 more)

### Community 19 - "role_token"
Cohesion: 0.22
Nodes (7): role_token(), shared_roles(), test_no_one_on_shift_or_no_owner_gives_person(), test_no_shared_role_gives_person(), test_one_person_with_several_roles(), test_shared_roles_keep_the_first_persons_order(), test_the_roles_two_people_share()

### Community 20 - "test_audit.py"
Cohesion: 0.07
Nodes (36): AuditScore, _covered(), _entry(), export(), _key(), _occurrences(), _quotas(), sample() (+28 more)

### Community 21 - "test_variants.py"
Cohesion: 0.10
Nodes (37): Person, _directory_spellings(), person_variants(), by_form(), forms(), fuzzy_forms(), short_forms(), test_a_capitalised_nickname_is_a_name() (+29 more)

### Community 22 - "precedents.py"
Cohesion: 0.20
Nodes (8): ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms(), symptom_kind()

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "shiftlist.py"
Cohesion: 0.07
Nodes (18): _apply_overlay(), _build(), _File, _names(), PeopleDirectory, _person(), _read_directory(), _epoch() (+10 more)

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "generate"
Cohesion: 0.11
Nodes (14): preset(), generate(), SizeBudgetError, end(), store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused() (+6 more)

### Community 32 - "test_model.py"
Cohesion: 0.14
Nodes (16): check_endpoint(), EndpointRefused, FindsMark, span_model(), test_a_class_with_find_is_a_span_model(), test_an_allowlist_cannot_admit_a_hosted_api(), test_an_allowlisted_internal_domain_is_accepted_with_its_subdomains(), test_an_allowlisted_network_is_accepted() (+8 more)

### Community 33 - "matcher.py"
Cohesion: 0.10
Nodes (16): _covers(), _email(), _exact(), _fuzzy(), _limit(), _merge(), _outside(), _overlap() (+8 more)

### Community 34 - "plan.py"
Cohesion: 0.18
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "orchestra_cli.py"
Cohesion: 0.22
Nodes (14): _as_of(), _ask(), _demo(), _export_static(), _info(), main(), _open(), _plot() (+6 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "anonymizer.py"
Cohesion: 0.10
Nodes (9): Anonymized, _given_initials(), _initial_forms(), _is_initials(), _is_short(), common_words(), test_person_fields_in_plan_order(), test_pass1_result_fields_in_q8_order() (+1 more)

### Community 38 - "test_people.py"
Cohesion: 0.12
Nodes (30): PeopleFileError, YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field() (+22 more)

### Community 39 - ".get"
Cohesion: 0.18
Nodes (14): test_loads_the_example_directory(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged(), test_without_overlay_the_overlay_fields_are_empty(), common_forms(), table(), test_common_word_follows_the_word_list(), test_multi_word_forms_are_not_common_words() (+6 more)

### Community 41 - "test_replace.py"
Cohesion: 0.11
Nodes (27): author_role(), rewrite_fields(), strip_author(), directory(), model_span(), on_shift(), run(), test_a_common_word_author_is_still_the_person() (+19 more)

### Community 43 - "test_matcher.py"
Cohesion: 0.08
Nodes (57): match(), variants(), directory(), found(), mark_on_shift(), on_shift(), spans(), test_a_common_word_at_a_sentence_or_line_start_is_a_hint() (+49 more)

### Community 44 - "ControlArchive"
Cohesion: 0.11
Nodes (4): ControlArchive, test_archive_reads_respect_as_of(), test_lv_trip_is_preceded_by_a_falling_voltage(), test_the_record_holds_no_time_series()

### Community 45 - "handle_api"
Cohesion: 0.15
Nodes (7): _call(), Current, find_records(), handle_api(), make_server(), record_info(), serve()

### Community 46 - "Span"
Cohesion: 0.12
Nodes (12): Matches, possessive(), _edit(), _merged(), pass1(), pass1_edits(), pass2(), _rewrite() (+4 more)

### Community 47 - "store.py"
Cohesion: 0.13
Nodes (3): IncidentView, LinkView, PartRef

### Community 48 - "test_anonymizer.py"
Cohesion: 0.17
Nodes (15): BrokenModel, record(), test_audit_leaves_out_records_held_back(), test_audit_with_the_same_seed_samples_the_same_records(), test_audit_writes_the_sample_for_review(), test_fields_are_rewritten_and_counted(), test_names_and_emails_become_tokens(), test_nobody_on_shift_leaves_names_but_not_emails() (+7 more)

### Community 49 - "pytest"
Cohesion: 0.20
Nodes (9): _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once(), test_opened_record_is_read_only() (+1 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 56 - "run_pass2"
Cohesion: 0.13
Nodes (10): Pass2Unavailable, run_pass2(), Fails, Returns, test_a_failing_model_raises_pass2_unavailable(), test_output_that_breaks_the_contract_raises_pass2_unavailable(), test_pass2_unavailable_is_exported_by_the_package(), test_the_error_does_not_carry_the_text_or_the_model_message() (+2 more)

### Community 57 - ".trace"
Cohesion: 0.18
Nodes (5): _Counts, _union(), to_original(), test_to_original_maps_around_and_over_tokens(), back()

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 59 - "readings.py"
Cohesion: 0.20
Nodes (3): status_changes(), StatusRule, write_archive()

### Community 60 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 63 - "test_agent.py"
Cohesion: 0.13
Nodes (14): seen(), call(), _fake_model(), do_POST(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs() (+6 more)

### Community 64 - "Profile"
Cohesion: 0.21
Nodes (3): keys_path(), Profile, read_keys_file()

### Community 66 - "Pass1Anonymizer"
Cohesion: 0.21
Nodes (7): Pass1Anonymizer, FakeModel, test_a_hint_pass2_covers_is_resolved(), test_a_pass2_span_over_a_token_maps_to_the_whole_name(), test_pass2_reads_only_the_rewritten_text_and_its_tokens_are_counted(), test_pass2_runs_on_every_field_string(), test_trace_maps_pass2_spans_back_to_the_raw_text()

### Community 67 - "server.py"
Cohesion: 0.22
Nodes (3): package_dir(), source_path(), source_page()

### Community 68 - "json"
Cohesion: 0.32
Nodes (5): test_static_demo_holds_the_finished_record_and_every_replay_step(), build_bundle(), put(), export(), key()

### Community 69 - "SpanModel"
Cohesion: 0.20
Nodes (6): SpanModel, StubModel, test_a_class_without_find_is_not_a_span_model(), test_the_stub_finds_nothing(), test_the_stub_gives_no_spans(), test_the_stub_is_a_span_model()

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 77 - "fixture"
Cohesion: 0.33
Nodes (4): anon(), builds(), directory(), shifts()

### Community 78 - "make_handler"
Cohesion: 0.60
Nodes (4): make_handler(), do_GET(), do_POST(), _send()

## Knowledge Gaps
- **28 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `Viewer HTTP API`, `QueryLog`, `confidence.py`, `linker.py`, `llm_config.py`, `plot_element`, `As-of Calendar Reads`, `store.py`, `handle_api`, `pytest`, `generator.py`, `RecordTools`, `precedents.py`, `StoredEntry`, `test_agent.py`?**
  _High betweenness centrality (0.131) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.08942139099941554 - nodes in this community are weakly interconnected._
- **Why does `generate()` connect `generate` to `plan.py`, `orchestra_cli.py`, `Synthetic Event Generator`, `test_viewer.py`, `generator.py`, `pytest`?**
  _High betweenness centrality (0.025) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Span` (e.g. with `test_span_fields_in_q8_order()` and `test_types_are_exported_from_the_package()`) actually correct?**
  _`Span` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08272859216255443 - nodes in this community are weakly interconnected._
- **Why does `RawRecord` connect `RawRecord` to `Pass1Anonymizer`, `test_replace.py`, `.audit`, `SourceAdapter`, `test_anonymizer.py`, `test_audit.py`, `.trace`?**
  _High betweenness centrality (0.020) - this node is a cross-community bridge._