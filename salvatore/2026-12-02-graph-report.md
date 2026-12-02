# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 82 files · ~83,860 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 104 files seen (21%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1814 nodes · 4489 edges · 91 communities (62 shown, 29 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 349 edges (avg confidence: 0.89)
- Token cost: 450,718 input · 0 output

## Community Hubs (Navigation)
- test_shiftlist.py
- _Gen
- Viewer HTTP API
- Viewer App Script
- generate
- RecordStore
- llm_config.py
- orchestra_cli.py
- json
- test_viewer.py
- linker.py
- json
- RawRecord
- plot_element
- generator.py
- Settings
- test_types.py
- normalise
- test_phones.py
- test_audit.py
- test_variants.py
- precedents.py
- Viewer Rendering Helpers
- DqmArchive
- shiftlist.py
- install-tools.sh
- setup-workspace.sh
- RecordTools
- StoredEntry
- anonymizer.py
- run_pass2
- matcher.py
- plan.py
- test_spacy_model.py
- Viewer Navigation
- variants.py
- test_people.py
- .get
- diagnose
- test_replace.py
- ModelBrain
- test_matcher.py
- variants
- .open
- replace.py
- store.py
- test_anonymizer.py
- pytest
- test_agent.py
- quality.py
- Viewer Page Mounting
- Viewer Charts
- _describe_module
- Span
- re
- anonymizer/tests/conftest.py
- status_changes
- test_model.py
- test_boundaries.py
- summarizer/__init__.py
- Settings
- raw_text.py
- ModelBrain
- json
- server.py
- _Person
- test_as_of.py
- ModelLoadError
- check_endpoint
- ._rewrite
- Viewer Entry Rendering
- test_conftest.py
- _ListDirectory
- .ids
- make_handler
- directory
- write_archive
- directory

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `match()` - 71 edges
3. `Span` - 49 edges
4. `ShiftList` - 46 edges
5. `Person` - 40 edges
6. `YamlPeopleDirectory` - 38 edges
7. `variants()` - 38 edges
8. `Pass1Anonymizer` - 35 edges
9. `_Gen` - 34 edges
10. `pass2()` - 32 edges

## Surprising Connections (you probably didn't know these)
- `test_git_holds_only_an_example_without_keys()` --calls--> `load_profiles()`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/llm_config.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_anonymizer.py → example-device/adapters/base.py
- `traced()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_audit.py → example-device/adapters/base.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_phones.py → example-device/adapters/base.py
- `_entry()` --calls--> `Entry`  [INFERRED]
  example-device/tests/test_store.py → utils/utils/entry.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (91 total, 29 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.06
Nodes (62): ShiftFileError, ShiftList, _yaml_files(), crew(), example(), folders(), handover(), oncall_files() (+54 more)

### Community 2 - "Viewer HTTP API"
Cohesion: 0.09
Nodes (31): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+23 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "generate"
Cohesion: 0.13
Nodes (13): preset(), generate(), end(), store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused(), test_different_seed_gives_different_record() (+5 more)

### Community 6 - "llm_config.py"
Cohesion: 0.14
Nodes (9): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile (+1 more)

### Community 7 - "orchestra_cli.py"
Cohesion: 0.06
Nodes (25): ControlArchive, _as_of(), _ask(), _demo(), _export_static(), _info(), main(), _open() (+17 more)

### Community 8 - "json"
Cohesion: 0.09
Nodes (22): _anonymizer(), _check_example(), load_records(), main(), Pass1Report, report(), run(), _files() (+14 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "json"
Cohesion: 0.16
Nodes (15): write_raw(), _marks(), _names(), people_files(), raw(), test_authors_and_names_come_from_the_people_file(), test_every_mark_occurs_as_a_whole_word_in_the_raw_text(), test_no_name_is_left_unmarked() (+7 more)

### Community 12 - "RawRecord"
Cohesion: 0.06
Nodes (9): Anonymizer, test_strip_author(), CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter (+1 more)

### Community 13 - "plot_element"
Cohesion: 0.09
Nodes (13): describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick(), scope() (+5 more)

### Community 15 - "generator.py"
Cohesion: 0.14
Nodes (8): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), SizeBudgetError, build_model(), DeviceModel, write_model()

### Community 16 - "Settings"
Cohesion: 0.21
Nodes (7): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), symptom_kind()

### Community 17 - "test_types.py"
Cohesion: 0.13
Nodes (19): test_the_anonymized_notes_name_the_phone_token(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name(), test_example_counts_match_its_tokens() (+11 more)

### Community 18 - "normalise"
Cohesion: 0.06
Nodes (38): _exact(), _wordy(), _clusters(), _combines(), family_parts(), _fold(), _is_accent(), normalise() (+30 more)

### Community 19 - "test_phones.py"
Cohesion: 0.11
Nodes (23): StubModel, phone_pattern(), PhoneModel, phones(), record(), test_a_bare_extension_is_left_alone(), test_a_country_not_set_keeps_its_national_numbers(), test_a_national_number_with_separators_is_a_phone_span() (+15 more)

### Community 20 - "test_audit.py"
Cohesion: 0.07
Nodes (34): AuditScore, _entry(), export(), _key(), _quotas(), sample(), score(), Traced (+26 more)

### Community 21 - "test_variants.py"
Cohesion: 0.12
Nodes (30): _names(), Person, forms(), fuzzy_forms(), short_forms(), test_a_capitalised_nickname_is_a_name(), test_aliases(), test_both_name_orders() (+22 more)

### Community 22 - "precedents.py"
Cohesion: 0.22
Nodes (8): precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms()

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "shiftlist.py"
Cohesion: 0.07
Nodes (18): _apply_overlay(), _build(), _File, PeopleDirectory, PeopleFileError, _person(), _read_directory(), _epoch() (+10 more)

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "RecordTools"
Cohesion: 0.19
Nodes (3): test_the_agent_sees_nothing_after_the_moment(), RecordTools, ToolResult

### Community 31 - "anonymizer.py"
Cohesion: 0.08
Nodes (6): _covered(), _occurrences(), Anonymized, apply_marks(), _marks(), _wrong()

### Community 32 - "run_pass2"
Cohesion: 0.11
Nodes (12): Pass2Unavailable, run_pass2(), Fails, Returns, test_a_failing_model_raises_pass2_unavailable(), test_loopback_and_rfc1918_endpoints_are_accepted(), test_output_that_breaks_the_contract_raises_pass2_unavailable(), test_pass2_unavailable_is_exported_by_the_package() (+4 more)

### Community 33 - "matcher.py"
Cohesion: 0.15
Nodes (11): _covers(), _email(), _fuzzy(), _limit(), _merge(), outside(), _overlap(), _resolve() (+3 more)

### Community 34 - "plan.py"
Cohesion: 0.18
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "test_spacy_model.py"
Cohesion: 0.09
Nodes (18): SpacyModel, directory(), _FailsOn, record(), shifts(), sm(), test_a_jargon_term_tagged_as_a_person_is_dropped(), test_a_person_becomes_a_model_name_span() (+10 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "variants.py"
Cohesion: 0.11
Nodes (13): variant_forms(), _directory_spellings(), _given_forms(), _given_initials(), _initial_forms(), _is_initials(), _is_short(), person_variants() (+5 more)

### Community 38 - "test_people.py"
Cohesion: 0.11
Nodes (28): YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field(), test_emails_and_logins_are_optional() (+20 more)

### Community 39 - ".get"
Cohesion: 0.15
Nodes (16): mark_hint(), on_shift(), test_a_common_word_author_is_still_the_person(), test_a_shared_name_author_gets_the_shared_roles(), by_form(), common_forms(), table(), test_a_form_in_a_script_without_case_is_not_short() (+8 more)

### Community 40 - "diagnose"
Cohesion: 0.14
Nodes (9): seen(), _fake_model(), do_POST(), test_model_brain_citations_are_checked(), test_model_brain_speaks_the_tool_calling_protocol(), Brain, diagnose(), Trigger (+1 more)

### Community 41 - "test_replace.py"
Cohesion: 0.11
Nodes (39): pass2(), rewrite_fields(), token_stretches(), alone(), model_span(), run(), run_with_tokens(), test_a_capitalised_common_word_used_as_a_product_name_is_replaced() (+31 more)

### Community 42 - "ModelBrain"
Cohesion: 0.19
Nodes (5): test_check_rejects_a_citation_no_tool_returned(), check(), Proposal, Call, QueryLog

### Community 43 - "test_matcher.py"
Cohesion: 0.07
Nodes (50): match(), _position(), role_token(), found(), test_a_common_word_at_a_sentence_or_line_start_is_a_hint(), test_a_common_word_capitalised_mid_sentence_is_replaced(), test_a_common_word_in_all_caps_is_a_hint(), test_a_common_word_in_lower_case_mid_sentence_is_an_ordinary_word() (+42 more)

### Community 44 - "variants"
Cohesion: 0.17
Nodes (15): variants(), directory(), mark_on_shift(), on_shift(), spans(), test_a_form_of_two_people_on_shift_is_a_shared_name(), test_a_loser_keeps_only_the_part_nothing_replaced(), test_a_match_within_the_winner_is_not_a_hint() (+7 more)

### Community 45 - ".open"
Cohesion: 0.23
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 46 - "replace.py"
Cohesion: 0.10
Nodes (16): Matches, possessive(), shared_roles(), author_role(), clip(), _edit(), pass1(), pass1_edits() (+8 more)

### Community 47 - "store.py"
Cohesion: 0.13
Nodes (3): IncidentView, LinkView, PartRef

### Community 48 - "test_anonymizer.py"
Cohesion: 0.10
Nodes (36): Pass1Anonymizer, anon(), BrokenModel, builds(), directory(), FakeModel, record(), shifts() (+28 more)

### Community 49 - "pytest"
Cohesion: 0.13
Nodes (14): test_missing_file_is_an_error(), test_person_is_frozen_and_hashable(), test_unknown_id_raises_key_error(), test_pass1_rejects_a_hint_that_does_not_fit_the_rewritten_text(), test_pass1_result_rejects_non_spans(), _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry() (+6 more)

### Community 50 - "test_agent.py"
Cohesion: 0.24
Nodes (9): call(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known(), test_git_holds_only_an_example_without_keys() (+1 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 56 - "Span"
Cohesion: 0.12
Nodes (10): _fitting(), _merged(), resolve_hints(), Pass1Result, Span, test_pass2_writes_phone_as_a_token(), test_phone_is_a_span_kind(), test_pass1_result_fields_in_q8_order() (+2 more)

### Community 57 - "re"
Cohesion: 0.15
Nodes (4): _short(), _digits(), find_phones(), safe()

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 60 - "test_model.py"
Cohesion: 0.15
Nodes (11): SpanModel, FindsMark, span_model(), test_a_class_with_find_is_a_span_model(), test_a_class_without_find_is_not_a_span_model(), test_find_takes_the_rewritten_text_and_the_hints(), test_model_spans_are_returned_as_a_tuple(), test_spans_index_the_text_the_model_read() (+3 more)

### Community 61 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 64 - "Settings"
Cohesion: 0.27
Nodes (6): test_confidence_learns_from_reviews_and_evidence(), agent_report(), ScriptedBrain, score(), Settings, verdict()

### Community 66 - "raw_text.py"
Cohesion: 0.20
Nodes (7): check_example(), _entries(), _form(), _mention(), _people(), raw_records(), _typo()

### Community 67 - "ModelBrain"
Cohesion: 0.24
Nodes (3): _brain(), Citation, ModelBrain

### Community 68 - "json"
Cohesion: 0.25
Nodes (7): test_static_demo_holds_the_finished_record_and_every_replay_step(), _call(), handle_api(), build_bundle(), put(), export(), key()

### Community 69 - "server.py"
Cohesion: 0.22
Nodes (3): package_dir(), source_path(), source_page()

### Community 70 - "_Person"
Cohesion: 0.35
Nodes (3): _iso(), _Person, _Rota

### Community 72 - "ModelLoadError"
Cohesion: 0.29
Nodes (3): ModelLoadError, jargon_terms(), test_a_pipeline_that_does_not_load_stops_start_up()

### Community 73 - "check_endpoint"
Cohesion: 0.16
Nodes (11): _allowlist(), check_endpoint(), EndpointRefused, _is_local_ip(), test_an_allowlist_cannot_admit_a_hosted_api(), test_an_allowlisted_internal_domain_is_accepted_with_its_subdomains(), test_an_allowlisted_network_is_accepted(), test_anything_but_an_http_url_with_a_host_is_refused() (+3 more)

### Community 74 - "._rewrite"
Cohesion: 0.15
Nodes (5): _Counts, _union(), to_original(), test_to_original_maps_around_and_over_tokens(), back()

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 82 - ".ids"
Cohesion: 0.33
Nodes (5): test_loads_the_example_directory(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_one_person_is_on_call_but_never_on_shift(), test_the_example_lists_only_synthetic_people()

### Community 83 - "make_handler"
Cohesion: 0.60
Nodes (4): make_handler(), do_GET(), do_POST(), _send()

## Knowledge Gaps
- **29 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `Settings`, `Viewer HTTP API`, `llm_config.py`, `diagnose`, `linker.py`, `ModelBrain`, `plot_element`, `As-of Calendar Reads`, `store.py`, `.open`, `pytest`, `generator.py`, `Settings`, `precedents.py`, `StoredEntry`?**
  _High betweenness centrality (0.093) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06373626373626373 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `_Gen` to `.review_precedents`, `plan.py`, `generate`, `generator.py`, `.finish_planted`?**
  _High betweenness centrality (0.030) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Span` (e.g. with `test_span_fields_in_q8_order()` and `test_types_are_exported_from_the_package()`) actually correct?**
  _`Span` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08816326530612245 - nodes in this community are weakly interconnected._
- **Why does `YamlPeopleDirectory` connect `test_people.py` to `test_shiftlist.py`, `test_spacy_model.py`, `.get`, `json`, `test_replace.py`, `test_matcher.py`, `variants`, `test_anonymizer.py`, `pytest`, `.ids`, `test_phones.py`, `directory`, `test_variants.py`, `directory`, `anonymizer.py`?**
  _High betweenness centrality (0.029) - this node is a cross-community bridge._