# Graph Report - operations-orchestra  (2026-12-03)

## Corpus Check
- 98 files · ~100,058 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)

## Summary
- 2295 nodes · 5968 edges · 108 communities (79 shown, 29 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 503 edges (avg confidence: 0.89)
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
- toy.py
- test_viewer.py
- linker.py
- probe.py
- RawRecord
- plot_element
- test_llama_span_model.py
- generator.py
- test_span_probe.py
- test_types.py
- test_referee_wiring.py
- test_referee.py
- test_phones.py
- test_variants.py
- precedents.py
- Viewer Rendering Helpers
- DqmArchive
- pathlib
- install-tools.sh
- setup-workspace.sh
- RecordTools
- load_probe_set
- pass2
- diagnose
- replace.py
- plan.py
- test_spacy_model.py
- Viewer Navigation
- normalise
- test_people.py
- shiftlist.py
- ControlArchive
- .get
- agent.py
- test_matcher.py
- server.py
- Span
- StoredEntry
- Pass1Anonymizer
- pytest
- test_agent.py
- matcher.py
- test_wordlists.py
- Viewer Page Mounting
- Viewer Charts
- test_span_probe_set.py
- json
- ModelBrain
- anonymizer/tests/conftest.py
- readings.py
- store.py
- json
- ModelLoadError
- ._rewrite
- Pass2Unavailable
- static_export.py
- test_raw_text.py
- FixedReferee
- test_conftest.py
- _describe_module
- _ListDirectory
- test_boundaries.py
- test_finder.py
- test_model.py
- EndpointRefused
- Viewer Entry Rendering
- SentenceReferee
- toy.py
- test_setups.py
- person_variants
- make_server
- anon
- pathlib
- StubLlama
- QueryLog
- StubModel
- Entry
- Shift
- FakeDoc
- run_referee
- sm
- Normalised
- quality.py
- handle_api
- span_model
- _FailsOn

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `Span` - 83 edges
3. `match()` - 77 edges
4. `Pass1Anonymizer` - 64 edges
5. `StubModel` - 50 edges
6. `ShiftList` - 49 edges
7. `variants()` - 44 edges
8. `Person` - 43 edges
9. `LlamaSpanModel` - 42 edges
10. `YamlPeopleDirectory` - 42 edges

## Surprising Connections (you probably didn't know these)
- `test_git_holds_only_an_example_without_keys()` --calls--> `load_profiles()`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/llm_config.py
- `run_case()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/docs/rescore_examples.py → example-device/adapters/base.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_anonymizer.py → example-device/adapters/base.py
- `test_strip_author()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_replace.py → example-device/adapters/base.py
- `traced()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_audit.py → example-device/adapters/base.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (108 total, 29 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.06
Nodes (62): ShiftFileError, ShiftList, _yaml_files(), crew(), example(), folders(), handover(), oncall_files() (+54 more)

### Community 2 - "Viewer HTTP API"
Cohesion: 0.09
Nodes (32): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+24 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "generate"
Cohesion: 0.11
Nodes (14): preset(), generate(), end(), store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused(), test_different_seed_gives_different_record() (+6 more)

### Community 6 - "llm_config.py"
Cohesion: 0.14
Nodes (9): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile (+1 more)

### Community 7 - "orchestra_cli.py"
Cohesion: 0.21
Nodes (16): _as_of(), _ask(), _brain(), _demo(), _export_static(), _info(), main(), _open() (+8 more)

### Community 8 - "toy.py"
Cohesion: 0.05
Nodes (44): _covered(), _occurrences(), _anonymizer(), apply_marks(), _check_example(), _label(), load_model(), load_records() (+36 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "probe.py"
Cohesion: 0.12
Nodes (22): _find(), format_report(), main(), Outcome, _pair(), parse_referee(), run_probe(), _score() (+14 more)

### Community 12 - "RawRecord"
Cohesion: 0.06
Nodes (8): Anonymizer, CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter, SourceAdapter

### Community 13 - "plot_element"
Cohesion: 0.08
Nodes (12): describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick(), scope() (+4 more)

### Community 14 - "test_llama_span_model.py"
Cohesion: 0.13
Nodes (22): FinderError, LlamaSpanModel, test_a_server_that_does_not_answer_raises(), llama(), test_a_dead_server_holds_the_record_back(), test_a_failed_call_is_retried_once(), test_a_hosted_endpoint_is_refused(), test_a_name_in_another_case_is_found_on_a_second_look() (+14 more)

### Community 15 - "generator.py"
Cohesion: 0.15
Nodes (8): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), SizeBudgetError, build_model(), DeviceModel, write_model()

### Community 16 - "test_span_probe.py"
Cohesion: 0.10
Nodes (23): _occurrences(), _main_finder(), format_span_report(), misses(), outcome_json(), _pair(), parse_finder(), run_span_probe() (+15 more)

### Community 17 - "test_types.py"
Cohesion: 0.13
Nodes (19): test_the_anonymized_notes_name_the_phone_token(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name(), test_example_counts_match_its_tokens() (+11 more)

### Community 18 - "test_referee_wiring.py"
Cohesion: 0.14
Nodes (13): FailingReferee, FindsMark, record(), SpyReferee, test_a_broken_answer_holds_the_record_back(), test_a_failing_referee_holds_the_record_back(), test_a_hint_the_referee_calls_a_person_is_replaced(), test_a_hint_the_referee_calls_a_word_is_left() (+5 more)

### Community 19 - "test_referee.py"
Cohesion: 0.12
Nodes (26): LlamaReferee, mark_hint(), RefereeError, hint(), llama(), make(), test_a_failed_call_is_retried_once(), test_a_fixed_policy_always_gives_its_verdict() (+18 more)

### Community 20 - "test_phones.py"
Cohesion: 0.11
Nodes (22): _digits(), find_phones(), phone_pattern(), directory(), keep(), phones(), shifts(), test_a_bare_extension_is_left_alone() (+14 more)

### Community 21 - "test_variants.py"
Cohesion: 0.09
Nodes (33): _names(), Person, test_person_collections_become_tuples(), test_person_collections_default_to_empty_tuples(), directory(), forms(), fuzzy_forms(), short_forms() (+25 more)

### Community 22 - "precedents.py"
Cohesion: 0.20
Nodes (8): ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms(), symptom_kind()

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "pathlib"
Cohesion: 0.15
Nodes (7): _apply_overlay(), _build(), _File, PeopleFileError, _person(), _read_directory(), DataFileError

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "RecordTools"
Cohesion: 0.18
Nodes (3): ScriptedBrain, RecordTools, ToolResult

### Community 30 - "load_probe_set"
Cohesion: 0.13
Nodes (11): load_probe_set(), ProbeItem, ProbeSetError, items(), items(), test_a_word_missing_from_its_sentence_is_refused(), test_an_invalid_label_names_file_and_line(), test_every_item_is_a_probe_item_with_a_known_label() (+3 more)

### Community 31 - "pass2"
Cohesion: 0.08
Nodes (53): pass2(), token_stretches(), alone(), both_passes(), _by_article(), judge(), directory(), Judge (+45 more)

### Community 32 - "diagnose"
Cohesion: 0.13
Nodes (10): seen(), _fake_model(), do_POST(), test_model_brain_citations_are_checked(), test_model_brain_speaks_the_tool_calling_protocol(), agent_report(), Brain, diagnose() (+2 more)

### Community 33 - "replace.py"
Cohesion: 0.07
Nodes (23): Matches, possessive(), shared_roles(), author_role(), clip(), _edit(), pass1(), pass1_edits() (+15 more)

### Community 34 - "plan.py"
Cohesion: 0.19
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "test_spacy_model.py"
Cohesion: 0.12
Nodes (17): SpacyModel, record(), test_a_jargon_term_tagged_as_a_person_is_dropped(), test_a_person_becomes_a_model_name_span(), test_a_pipeline_that_does_not_load_stops_start_up(), test_an_exception_on_one_record_holds_that_record_back(), test_jargon_is_compared_as_written(), test_names_mid_sentence_and_at_a_sentence_start() (+9 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "normalise"
Cohesion: 0.10
Nodes (27): _clusters(), _combines(), family_parts(), _fold(), _is_accent(), normalise(), particle_forms(), variant_forms() (+19 more)

### Community 38 - "test_people.py"
Cohesion: 0.12
Nodes (25): YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field(), test_emails_and_logins_are_optional() (+17 more)

### Community 39 - "shiftlist.py"
Cohesion: 0.14
Nodes (10): PeopleDirectory, _epoch(), _fields(), _list(), _local_time(), _posting(), _read_shift(), _timezone() (+2 more)

### Community 40 - "ControlArchive"
Cohesion: 0.14
Nodes (4): ControlArchive, test_archive_reads_respect_as_of(), test_lv_trip_is_preceded_by_a_falling_voltage(), test_the_record_holds_no_time_series()

### Community 41 - ".get"
Cohesion: 0.10
Nodes (23): on_shift(), test_loads_the_example_directory(), test_overlay_adds_nicknames_spellings_aliases(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged(), test_without_overlay_the_overlay_fields_are_empty(), test_one_person_is_on_call_but_never_on_shift() (+15 more)

### Community 42 - "agent.py"
Cohesion: 0.18
Nodes (10): test_confidence_learns_from_reviews_and_evidence(), learned_counts(), score(), Settings, verdict(), candidates(), incident_parts(), incident_symptoms() (+2 more)

### Community 43 - "test_matcher.py"
Cohesion: 0.06
Nodes (74): _exact(), match(), _position(), role_token(), _wordy(), variants(), directory(), found() (+66 more)

### Community 45 - "server.py"
Cohesion: 0.22
Nodes (3): package_dir(), source_path(), source_page()

### Community 46 - "Span"
Cohesion: 0.08
Nodes (19): not_a_name(), run_pass2(), _fitting(), _merged(), resolve_hints(), Pass1Result, Span, _found() (+11 more)

### Community 48 - "Pass1Anonymizer"
Cohesion: 0.12
Nodes (32): Pass1Anonymizer, BrokenModel, FakeModel, record(), test_a_hint_no_span_overlaps_is_left_and_counted(), test_a_hint_pass2_covers_is_resolved(), test_a_hint_resolved_to_a_role_counts_as_replaced(), test_a_name_beside_a_token_is_replaced_and_the_token_kept() (+24 more)

### Community 49 - "pytest"
Cohesion: 0.16
Nodes (10): test_pass1_result_rejects_non_spans(), _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once() (+2 more)

### Community 50 - "test_agent.py"
Cohesion: 0.22
Nodes (11): call(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_check_rejects_a_citation_no_tool_returned(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known() (+3 more)

### Community 51 - "matcher.py"
Cohesion: 0.12
Nodes (15): _covers(), _email(), _fuzzy(), _gap(), _join(), _limit(), _merge(), outside() (+7 more)

### Community 52 - "test_wordlists.py"
Cohesion: 0.15
Nodes (12): load_word_lists(), _entries(), test_common_en_has_the_words_that_are_also_given_names(), test_common_en_holds_lower_case_words_only(), test_default_lists_are_the_tracked_files(), test_jargon_has_the_cms_workbook_glossary_terms(), test_jargon_leaves_out_glossary_terms_that_are_given_names(), test_jargon_lists_the_detector_terms_from_the_plan() (+4 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 55 - "test_span_probe_set.py"
Cohesion: 0.16
Nodes (7): load_span_set(), SpanProbeSetError, items(), test_a_record_with_no_name_and_no_labelled_word_is_allowed(), test_an_invalid_entry_names_its_line(), test_every_item_is_labelled(), write()

### Community 56 - "json"
Cohesion: 0.18
Nodes (6): Both, Case, cases(), Directory, main(), run_case()

### Community 57 - "ModelBrain"
Cohesion: 0.24
Nodes (3): Citation, ModelBrain, Proposal

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 59 - "readings.py"
Cohesion: 0.20
Nodes (3): status_changes(), StatusRule, write_archive()

### Community 60 - "store.py"
Cohesion: 0.13
Nodes (3): IncidentView, LinkView, PartRef

### Community 61 - "json"
Cohesion: 0.08
Nodes (34): AuditScore, _entry(), export(), _key(), _quotas(), sample(), score(), Traced (+26 more)

### Community 62 - "ModelLoadError"
Cohesion: 0.11
Nodes (5): LlamaClient, LlamaError, ModelLoadError, jargon_terms(), test_the_client_retries_once_then_raises()

### Community 63 - "._rewrite"
Cohesion: 0.13
Nodes (3): _Counts, _union(), rewrite_fields()

### Community 64 - "Pass2Unavailable"
Cohesion: 0.14
Nodes (13): Pass2Unavailable, directory(), HangingModel, HangingReferee, release(), shifts(), silent_server(), test_a_hanging_finder_holds_the_record_back() (+5 more)

### Community 65 - "static_export.py"
Cohesion: 0.25
Nodes (7): test_static_demo_holds_the_finished_record_and_every_replay_step(), _call(), handle_api(), build_bundle(), put(), export(), key()

### Community 66 - "test_raw_text.py"
Cohesion: 0.05
Nodes (33): check_example(), _d(), _entries(), _form(), _iso(), _mention(), _people(), _Person (+25 more)

### Community 67 - "FixedReferee"
Cohesion: 0.15
Nodes (8): FixedReferee, _Finds, test_a_run_number_a_finder_tags_is_left_and_not_counted(), test_no_deadline_calls_the_client_directly(), test_the_anonymizer_keeps_both_parts(), test_the_counters_when_the_referee_says_person(), test_the_counters_when_the_referee_says_word(), test_the_deadline_is_a_setting_of_the_anonymizer()

### Community 71 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 72 - "test_finder.py"
Cohesion: 0.15
Nodes (18): locate_names(), stub(), make(), test_a_hosted_endpoint_is_refused(), test_a_name_inside_a_longer_returned_name_is_one_span(), test_a_name_inside_a_longer_word_is_not_found(), test_a_name_the_text_does_not_hold_is_dropped_and_reported(), test_an_answer_outside_the_contract_raises() (+10 more)

### Community 73 - "test_model.py"
Cohesion: 0.10
Nodes (17): SpanModel, Fails, FindsMark, test_a_class_with_find_is_a_span_model(), test_a_class_without_find_is_not_a_span_model(), test_a_failing_model_raises_pass2_unavailable(), test_an_allowlist_cannot_admit_a_hosted_api(), test_find_takes_the_rewritten_text_and_the_hints() (+9 more)

### Community 74 - "EndpointRefused"
Cohesion: 0.15
Nodes (10): _allowlist(), check_endpoint(), EndpointRefused, _is_local_ip(), test_an_allowlisted_internal_domain_is_accepted_with_its_subdomains(), test_an_allowlisted_network_is_accepted(), test_anything_but_an_http_url_with_a_host_is_refused(), test_hosted_endpoints_are_refused() (+2 more)

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 82 - "toy.py"
Cohesion: 0.09
Nodes (6): Anonymized, common_words(), test_pass1_result_fields_in_q8_order(), test_span_fields_in_q8_order(), Summarizer, Summary

### Community 84 - "test_setups.py"
Cohesion: 0.08
Nodes (21): CombinedModel, HintReferee, TagReferee, load_setup(), Setup, load_referee(), test_every_backend_is_a_hint_referee(), answer() (+13 more)

### Community 85 - "person_variants"
Cohesion: 0.13
Nodes (8): _given_forms(), _given_initials(), _initial_forms(), _is_initials(), _is_short(), person_variants(), test_every_form_is_a_variant_of_that_person(), test_longer_forms_are_not_short()

### Community 86 - "make_server"
Cohesion: 0.24
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 88 - "anon"
Cohesion: 0.33
Nodes (4): anon(), builds(), directory(), shifts()

### Community 92 - "StubLlama"
Cohesion: 0.24
Nodes (5): make(), test_main_against_a_stub_llm_writes_json(), StubLlama, server(), test_main_against_a_stub_llm_writes_json()

### Community 93 - "QueryLog"
Cohesion: 0.20
Nodes (3): check(), Call, QueryLog

### Community 94 - "StubModel"
Cohesion: 0.16
Nodes (10): StubModel, record(), test_a_phone_number_inside_fields(), test_a_phone_number_next_to_an_address_and_a_possessive(), test_a_phone_token_is_counted_as_removed(), test_the_anonymizer_takes_the_countries_as_a_setting(), SlowReferee, test_a_slow_referee_within_the_deadline_is_fine() (+2 more)

### Community 95 - "Entry"
Cohesion: 0.13
Nodes (5): Series, Sparsifier, StatusRule, Entry, overlaps()

### Community 96 - "Shift"
Cohesion: 0.18
Nodes (4): Posting, Shift, hugo_on_shift(), OnePerson

### Community 97 - "FakeDoc"
Cohesion: 0.29
Nodes (3): fake_nlp(), nlp(), FakeDoc

### Community 98 - "run_referee"
Cohesion: 0.22
Nodes (3): call_with_deadline(), DeadlineExceeded, run_referee()

### Community 99 - "sm"
Cohesion: 0.40
Nodes (3): directory(), shifts(), sm()

### Community 102 - "handle_api"
Cohesion: 0.60
Nodes (4): make_handler(), do_GET(), do_POST(), _send()

## Knowledge Gaps
- **29 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `diagnose`, `Viewer HTTP API`, `generate`, `llm_config.py`, `linker.py`, `agent.py`, `Any`, `plot_element`, `StoredEntry`, `generator.py`, `pytest`, `precedents.py`, `pathlib`, `store.py`, `QueryLog`?**
  _High betweenness centrality (0.081) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06373626373626373 - nodes in this community are weakly interconnected._
- **Why does `Span` connect `Span` to `toy.py`, `probe.py`, `test_llama_span_model.py`, `test_span_probe.py`, `test_types.py`, `test_referee_wiring.py`, `test_referee.py`, `test_phones.py`, `load_probe_set`, `pass2`, `replace.py`, `test_spacy_model.py`, `Pass1Anonymizer`, `matcher.py`, `ModelLoadError`, `._rewrite`, `Pass2Unavailable`, `FixedReferee`, `test_finder.py`, `test_model.py`, `toy.py`, `test_setups.py`, `StubModel`, `run_referee`?**
  _High betweenness centrality (0.034) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Span` (e.g. with `test_span_fields_in_q8_order()` and `test_types_are_exported_from_the_package()`) actually correct?**
  _`Span` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08705882352941176 - nodes in this community are weakly interconnected._
- **Why does `YamlPeopleDirectory` connect `test_people.py` to `Pass2Unavailable`, `test_shiftlist.py`, `test_spacy_model.py`, `sm`, `toy.py`, `.get`, `test_matcher.py`, `Pass1Anonymizer`, `test_phones.py`, `test_variants.py`, `json`, `pathlib`, `anon`, `pass2`?**
  _High betweenness centrality (0.030) - this node is a cross-community bridge._