# Graph Report - operations-orchestra  (2026-12-04)

## Corpus Check
- 103 files · ~109,580 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 24 file(s) not represented in the graph (top: (none) 21, .lock 1, .css 1)

## Summary
- 2493 nodes · 6623 edges · 117 communities (89 shown, 28 thin omitted)
- Extraction: 90% EXTRACTED · 10% INFERRED · 0% AMBIGUOUS · INFERRED: 651 edges (avg confidence: 0.91)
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
- test_toy.py
- test_viewer.py
- StoredEntry
- test_probe_set.py
- RawRecord
- plot_element
- json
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
- test_bench.py
- test_finder.py
- test_probe_set.py
- anonymizer/model.py
- llama.py
- anonymizer.py
- ._eid
- test_spacy_model.py
- Viewer Navigation
- normalise
- test_people.py
- shiftlist.py
- ControlArchive
- .ids
- RefereeError
- match
- make_server
- role_token
- store.py
- Pass1Anonymizer
- pytest
- test_agent.py
- matcher.py
- test_wordlists.py
- Viewer Page Mounting
- Viewer Charts
- test_span_probe_set.py
- Pass2Unavailable
- RecordTools
- anonymizer/tests/conftest.py
- readings.py
- bench_capture.py
- json
- score
- ._rewrite
- bench.py
- static_export.py
- test_raw_text.py
- test_replace.py
- YamlPeopleDirectory
- bench_slides.py
- _ListDirectory
- test_boundaries.py
- test_llama_span_model.py
- test_model.py
- agent.py
- Viewer Entry Rendering
- span_probe.py
- confidence.py
- server.py
- Entry
- linker.py
- test_setups.py
- toy.py
- threading
- CountingReferee
- Pass1Anonymizer
- _describe_module
- SentenceReferee
- StubLlama
- ModelBrain
- tools.py
- hint_inputs
- Shift
- FakeDoc
- ModelLoadError
- test_conftest.py
- test_as_of.py
- pathlib
- ToyReport
- _fake_model
- author_role
- LlamaClient
- anon
- handle_api
- test_pixi_tasks.py
- on_shift
- test_view.py
- _exact
- FakeSpacy
- FindsWord
- span_model
- write_archive
- _position

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `Span` - 118 edges
3. `match()` - 80 edges
4. `Pass1Anonymizer` - 73 edges
5. `ShiftList` - 63 edges
6. `Person` - 56 edges
7. `StubModel` - 55 edges
8. `variants()` - 45 edges
9. `LlamaSpanModel` - 44 edges
10. `YamlPeopleDirectory` - 44 edges

## Surprising Connections (you probably didn't know these)
- `test_git_holds_only_an_example_without_keys()` --calls--> `load_profiles()`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/llm_config.py
- `meta()` --references--> `RecordStore`  [EXTRACTED]
  example-device/viewer/api.py → aggregator/aggregator/store.py
- `info()` --calls--> `to_iso()`  [INFERRED]
  aggregator/aggregator/view.py → utils/utils/timeutil.py
- `_info()` --calls--> `info()`  [INFERRED]
  example-device/orchestra_cli.py → aggregator/aggregator/view.py
- `test_info_lists_incidents()` --calls--> `info()`  [EXTRACTED]
  example-device/tests/test_view.py → aggregator/aggregator/view.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (117 total, 28 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.06
Nodes (67): ShiftFileError, ShiftList, _yaml_files(), shifts(), shifts(), shifts(), shifts(), crew() (+59 more)

### Community 2 - "Viewer HTTP API"
Cohesion: 0.09
Nodes (32): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+24 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "generate"
Cohesion: 0.10
Nodes (15): preset(), generate(), SizeBudgetError, end(), store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused() (+7 more)

### Community 5 - "RecordStore"
Cohesion: 0.06
Nodes (3): RecordStore, info(), profiles()

### Community 6 - "llm_config.py"
Cohesion: 0.15
Nodes (8): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile, read_keys_file()

### Community 7 - "orchestra_cli.py"
Cohesion: 0.13
Nodes (19): describe(), show_incident(), _as_of(), _ask(), _brain(), _demo(), _export_static(), _info() (+11 more)

### Community 8 - "test_toy.py"
Cohesion: 0.08
Nodes (36): _label(), load_model(), load_referee(), main(), report(), run(), _add_field_record(), _files() (+28 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "test_probe_set.py"
Cohesion: 0.13
Nodes (19): main(), Outcome, parse_referee(), run_probe(), _score(), summarise(), test_a_hosted_llm_is_refused(), test_a_misses_line_names_the_half() (+11 more)

### Community 12 - "RawRecord"
Cohesion: 0.07
Nodes (8): Anonymizer, CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter, SourceAdapter

### Community 13 - "plot_element"
Cohesion: 0.24
Nodes (5): marks_detector(), plot_element(), bar(), dt(), tick()

### Community 14 - "json"
Cohesion: 0.13
Nodes (12): collect_tests(), _literal(), load_setups(), main(), _person_from(), suite_inputs(), toy_inputs(), test_a_toy_set_becomes_one_record_input_per_record_with_its_marks() (+4 more)

### Community 15 - "generator.py"
Cohesion: 0.10
Nodes (16): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), build_model(), DeviceModel, write_model(), _build_fills() (+8 more)

### Community 16 - "test_span_probe.py"
Cohesion: 0.12
Nodes (15): _main_finder(), parse_finder(), run_span_probe(), SpanProbeItem, summarise_spans(), Fixed, test_a_person_inside_a_word_stretch_is_not_a_target(), test_a_failing_record_is_counted_not_scored() (+7 more)

### Community 17 - "test_types.py"
Cohesion: 0.10
Nodes (25): Pass1Result, test_the_anonymized_notes_name_the_phone_token(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name() (+17 more)

### Community 18 - "test_referee_wiring.py"
Cohesion: 0.12
Nodes (18): FailingReferee, _Finds, FindsMark, record(), SlowReferee, SpyReferee, test_a_broken_answer_holds_the_record_back(), test_a_failing_referee_holds_the_record_back() (+10 more)

### Community 19 - "test_referee.py"
Cohesion: 0.15
Nodes (24): LlamaReferee, mark_hint(), hint(), llama(), test_a_failed_call_is_retried_once(), test_a_fixed_policy_always_gives_its_verdict(), test_a_fixed_policy_takes_only_person_or_word(), test_a_server_error_raises() (+16 more)

### Community 20 - "test_phones.py"
Cohesion: 0.12
Nodes (21): _digits(), find_phones(), phone_pattern(), keep(), phones(), test_a_bare_extension_is_left_alone(), test_a_country_not_set_keeps_its_national_numbers(), test_a_national_number_with_separators_is_a_phone_span() (+13 more)

### Community 21 - "test_variants.py"
Cohesion: 0.07
Nodes (52): _Directory, Person, person_variants(), test_person_collections_become_tuples(), test_person_collections_default_to_empty_tuples(), on_shift(), test_a_common_word_author_is_still_the_person(), test_a_shared_name_author_gets_the_shared_roles() (+44 more)

### Community 22 - "precedents.py"
Cohesion: 0.22
Nodes (8): precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms()

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "pathlib"
Cohesion: 0.18
Nodes (6): _apply_overlay(), _build(), _File, _names(), _person(), _read_directory()

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "test_bench.py"
Cohesion: 0.12
Nodes (25): bench_setup(), BenchText, matches_expected(), run_text(), Setup, p1(), Raising, test_a_failing_finder_holds_the_text_back() (+17 more)

### Community 29 - "test_finder.py"
Cohesion: 0.15
Nodes (16): FinderError, locate_names(), stub(), make(), test_a_name_inside_a_longer_returned_name_is_one_span(), test_a_name_inside_a_longer_word_is_not_found(), test_a_name_the_text_does_not_hold_is_dropped_and_reported(), test_a_server_that_does_not_answer_raises() (+8 more)

### Community 30 - "test_probe_set.py"
Cohesion: 0.11
Nodes (14): _find(), load_probe_set(), ProbeItem, ProbeSetError, items(), items(), test_a_missing_or_unknown_split_is_refused(), test_a_word_missing_from_its_sentence_is_refused() (+6 more)

### Community 31 - "anonymizer/model.py"
Cohesion: 0.12
Nodes (6): call_with_deadline(), DeadlineExceeded, not_a_name(), Pass2Unavailable, HintReferee, run_referee()

### Community 32 - "llama.py"
Cohesion: 0.14
Nodes (16): test_an_allowlist_cannot_admit_a_hosted_api(), test_an_allowlisted_internal_domain_is_accepted_with_its_subdomains(), test_an_allowlisted_network_is_accepted(), test_anything_but_an_http_url_with_a_host_is_refused(), test_host_names_are_compared_without_case_or_trailing_dot(), test_hosted_endpoints_are_refused(), test_loopback_and_rfc1918_endpoints_are_accepted(), test_the_client_and_its_errors_are_in_utils() (+8 more)

### Community 33 - "anonymizer.py"
Cohesion: 0.06
Nodes (14): Anonymized, format_report(), _pair(), _edit(), pass1(), pass1_edits(), _rewrite(), _shift() (+6 more)

### Community 35 - "test_spacy_model.py"
Cohesion: 0.08
Nodes (20): SpacyModel, directory(), _FailsOn, record(), sm(), test_a_jargon_term_tagged_as_a_person_is_dropped(), test_a_person_becomes_a_model_name_span(), test_a_pipeline_that_does_not_load_stops_start_up() (+12 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "normalise"
Cohesion: 0.07
Nodes (32): _clusters(), _combines(), family_parts(), _fold(), _is_accent(), normalise(), Normalised, particle_forms() (+24 more)

### Community 38 - "test_people.py"
Cohesion: 0.13
Nodes (17): example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_empty_directory_stops_start_up(), test_example_addresses_are_on_reserved_domains(), test_examples_are_documented_in_the_fixtures_readme() (+9 more)

### Community 39 - "shiftlist.py"
Cohesion: 0.24
Nodes (9): _epoch(), _fields(), _list(), _local_time(), _posting(), _read_shift(), _timezone(), _names() (+1 more)

### Community 40 - "ControlArchive"
Cohesion: 0.14
Nodes (4): ControlArchive, test_archive_reads_respect_as_of(), test_lv_trip_is_preceded_by_a_falling_voltage(), test_the_record_holds_no_time_series()

### Community 41 - ".ids"
Cohesion: 0.29
Nodes (6): test_loads_the_example_directory(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_one_person_is_on_call_but_never_on_shift(), test_the_example_lists_only_synthetic_people(), test_short_forms_are_never_fuzzy()

### Community 42 - "RefereeError"
Cohesion: 0.17
Nodes (4): RefereeError, test_a_failing_call_is_counted_not_scored(), judge(), test_the_tag_backend_loads_a_real_pipeline()

### Community 43 - "match"
Cohesion: 0.08
Nodes (62): match(), variants(), found(), mark(), spans(), test_a_capitalised_common_word_name_followed_by_a_number_is_a_word(), test_a_common_word_at_a_sentence_or_line_start_is_a_hint(), test_a_common_word_capitalised_mid_sentence_is_replaced() (+54 more)

### Community 45 - "make_server"
Cohesion: 0.24
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 46 - "role_token"
Cohesion: 0.29
Nodes (6): role_token(), test_no_one_on_shift_or_no_owner_gives_person(), test_no_shared_role_gives_person(), test_one_person_with_several_roles(), test_shared_roles_keep_the_first_persons_order(), test_the_roles_two_people_share()

### Community 47 - "store.py"
Cohesion: 0.13
Nodes (3): IncidentView, LinkView, PartRef

### Community 48 - "Pass1Anonymizer"
Cohesion: 0.11
Nodes (29): BrokenModel, FakeModel, record(), test_a_hint_no_span_overlaps_is_left_and_counted(), test_a_hint_pass2_covers_is_resolved(), test_a_hint_resolved_to_a_role_counts_as_replaced(), test_a_name_beside_a_token_is_replaced_and_the_token_kept(), test_a_pass2_span_over_a_token_is_clipped_before_it_is_mapped_back() (+21 more)

### Community 49 - "pytest"
Cohesion: 0.18
Nodes (9): _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once(), test_opened_record_is_read_only() (+1 more)

### Community 50 - "test_agent.py"
Cohesion: 0.24
Nodes (9): call(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known(), test_git_holds_only_an_example_without_keys() (+1 more)

### Community 51 - "matcher.py"
Cohesion: 0.07
Nodes (26): _covers(), _email(), _fuzzy(), _gap(), _join(), _limit(), Matches, _merge() (+18 more)

### Community 52 - "test_wordlists.py"
Cohesion: 0.10
Nodes (17): common_words(), load_word_lists(), person(), test_each_lower_case_entry_is_an_ambiguous_word_hint_of_pass_1(), test_each_next_to_name_entry_stays_a_hint_beside_another_persons_name(), test_the_name_words_come_from_name_words_txt(), _entries(), test_common_en_has_the_words_that_are_also_given_names() (+9 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 55 - "test_span_probe_set.py"
Cohesion: 0.17
Nodes (7): load_span_set(), items(), test_a_record_with_no_name_and_no_labelled_word_is_allowed(), test_an_invalid_entry_names_its_line(), test_every_group_is_in_both_halves_and_the_halves_are_about_even(), test_every_item_is_labelled(), write()

### Community 56 - "Pass2Unavailable"
Cohesion: 0.20
Nodes (7): HangingModel, HangingReferee, test_a_hanging_finder_holds_the_record_back(), test_a_hanging_referee_holds_the_record_back(), test_a_slow_llama_referee_holds_the_record_back(), test_run_pass2_holds_back_a_hanging_finder(), test_run_referee_holds_back_a_hanging_referee()

### Community 57 - "RecordTools"
Cohesion: 0.19
Nodes (3): test_the_agent_sees_nothing_after_the_moment(), RecordTools, ToolResult

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 60 - "bench_capture.py"
Cohesion: 0.18
Nodes (10): _Config, match(), pass1(), _person(), pytest_runtest_logreport(), pytest_sessionstart(), _rewrite(), _roles() (+2 more)

### Community 61 - "json"
Cohesion: 0.06
Nodes (42): AuditScore, _entry(), export(), _key(), _quotas(), sample(), score(), Traced (+34 more)

### Community 62 - "score"
Cohesion: 0.25
Nodes (13): score(), summarise(), Target, result(), T(), test_a_held_back_input_is_counted_and_never_right(), test_hints_referee_calls_and_time_per_text(), test_misses_name_marks_only_for_inputs_that_have_marks() (+5 more)

### Community 63 - "._rewrite"
Cohesion: 0.10
Nodes (8): _Counts, field(), _union(), _pointer_token(), rewrite_paths(), to_original(), test_to_original_maps_around_and_over_tokens(), back()

### Community 64 - "bench.py"
Cohesion: 0.13
Nodes (15): _covered(), _occurrences(), format_set(), _inputs(), misses(), _pair(), _paths(), _ratio() (+7 more)

### Community 65 - "static_export.py"
Cohesion: 0.32
Nodes (5): test_static_demo_holds_the_finished_record_and_every_replay_step(), build_bundle(), put(), export(), key()

### Community 66 - "test_raw_text.py"
Cohesion: 0.05
Nodes (40): check_example(), _d(), _entries(), _fields(), _form(), _iso(), _mention(), _paths() (+32 more)

### Community 67 - "test_replace.py"
Cohesion: 0.08
Nodes (51): pass2(), rewrite_fields(), alone(), both_passes(), _by_article(), judge(), directory(), Judge (+43 more)

### Community 68 - "YamlPeopleDirectory"
Cohesion: 0.15
Nodes (15): PeopleFileError, YamlPeopleDirectory, test_bad_value_names_the_line_of_its_field(), test_emails_and_logins_are_optional(), test_empty_overlay_is_allowed(), test_failed_refresh_keeps_the_old_snapshot(), test_invalid_yaml_names_file_and_line(), test_missing_file_is_an_error() (+7 more)

### Community 69 - "bench_slides.py"
Cohesion: 0.18
Nodes (6): _fields(), _slide(), slide_inputs(), directory(), slides(), toy_set()

### Community 70 - "_ListDirectory"
Cohesion: 0.18
Nodes (3): PeopleDirectory, _ListDirectory, test_any_class_with_get_ids_refresh_is_a_directory()

### Community 71 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 72 - "test_llama_span_model.py"
Cohesion: 0.11
Nodes (24): LlamaSpanModel, test_a_hosted_endpoint_is_refused(), test_names_and_missing_are_both_kept(), test_the_llm_finder_is_a_span_model(), llama(), test_a_dead_server_holds_the_record_back(), test_a_failed_call_is_retried_once(), test_a_hosted_endpoint_is_refused() (+16 more)

### Community 73 - "test_model.py"
Cohesion: 0.09
Nodes (24): run_pass2(), SpanModel, Fails, FindsMark, _found(), Returns, test_a_class_with_find_is_a_span_model(), test_a_class_without_find_is_not_a_span_model() (+16 more)

### Community 74 - "agent.py"
Cohesion: 0.16
Nodes (11): test_confidence_learns_from_reviews_and_evidence(), test_model_brain_citations_are_checked(), agent_report(), Brain, diagnose(), ScriptedBrain, Trigger, trigger_for() (+3 more)

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 77 - "span_probe.py"
Cohesion: 0.10
Nodes (12): _occurrences(), format_span_report(), misses(), outcome_json(), _pair(), _score(), SpanOutcome, SpanProbeSetError (+4 more)

### Community 78 - "confidence.py"
Cohesion: 0.26
Nodes (7): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), symptom_kind()

### Community 79 - "server.py"
Cohesion: 0.22
Nodes (3): package_dir(), source_path(), source_page()

### Community 82 - "Entry"
Cohesion: 0.19
Nodes (4): Series, Sparsifier, StatusRule, Entry

### Community 84 - "test_setups.py"
Cohesion: 0.12
Nodes (16): CombinedModel, TagReferee, load_setup(), test_a_hosted_llm_is_refused(), test_an_allowlisted_host_is_accepted(), test_an_unknown_setup_is_refused(), test_combined_model_raises_if_a_part_raises(), find() (+8 more)

### Community 85 - "toy.py"
Cohesion: 0.20
Nodes (8): _anonymizer(), apply_marks(), _check_example(), load_context(), load_records(), _marks(), _Pass, test_records_load_as_raw_records()

### Community 86 - "threading"
Cohesion: 0.29
Nodes (3): directory(), release(), silent_server()

### Community 88 - "Pass1Anonymizer"
Cohesion: 0.14
Nodes (19): Pass1Anonymizer, StubModel, FixedReferee, test_a_field_key_is_escaped_in_its_path(), test_synthetic_records_end_to_end(), test_the_cache_is_bounded(), test_trace_counts_unresolved_hints(), record() (+11 more)

### Community 92 - "StubLlama"
Cohesion: 0.16
Nodes (7): make(), test_main_against_a_stub_llm_writes_json(), make(), StubLlama, answer(), server(), test_main_against_a_stub_llm_writes_json()

### Community 93 - "ModelBrain"
Cohesion: 0.24
Nodes (5): test_check_rejects_a_citation_no_tool_returned(), check(), Citation, ModelBrain, Proposal

### Community 95 - "hint_inputs"
Cohesion: 0.20
Nodes (6): hint_inputs(), _put_back(), span_inputs(), test_a_hint_that_is_not_a_name_form_is_the_candidates_nickname(), test_the_hint_probe_set_becomes_one_input_per_entry(), test_the_span_probe_set_has_only_its_role_tokens_people_on_shift()

### Community 96 - "Shift"
Cohesion: 0.18
Nodes (4): Posting, Shift, hugo_on_shift(), OnePerson

### Community 97 - "FakeDoc"
Cohesion: 0.29
Nodes (3): fake_nlp(), nlp(), FakeDoc

### Community 103 - "_fake_model"
Cohesion: 0.25
Nodes (4): seen(), _fake_model(), do_POST(), test_model_brain_speaks_the_tool_calling_protocol()

### Community 104 - "author_role"
Cohesion: 0.29
Nodes (5): shared_roles(), author_role(), test_an_author_not_on_shift_has_no_role(), test_an_author_that_is_no_one_on_shift_has_no_role(), test_the_author_role()

### Community 106 - "anon"
Cohesion: 0.40
Nodes (3): anon(), builds(), directory()

### Community 107 - "handle_api"
Cohesion: 0.32
Nodes (6): _call(), handle_api(), make_handler(), do_GET(), do_POST(), _send()

### Community 108 - "test_pixi_tasks.py"
Cohesion: 0.48
Nodes (3): _paths(), test_every_path_a_test_task_names_exists(), test_test_summarizer_runs_the_utils_tests()

### Community 109 - "on_shift"
Cohesion: 0.33
Nodes (4): directory(), mark_ellis(), mark_on_shift(), on_shift()

### Community 110 - "test_view.py"
Cohesion: 0.33
Nodes (3): test_info_lists_incidents(), test_plot_writes_a_png(), test_show_incident_respects_as_of()

## Knowledge Gaps
- **28 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `anonymizer.py`, `._eid`, `Viewer HTTP API`, `generate`, `orchestra_cli.py`, `StoredEntry`, `agent.py`, `Any`, `plot_element`, `confidence.py`, `store.py`, `generator.py`, `pytest`, `linker.py`, `precedents.py`, `tools.py`?**
  _High betweenness centrality (0.079) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.059429824561403506 - nodes in this community are weakly interconnected._
- **Why does `Span` connect `matcher.py` to `test_toy.py`, `test_types.py`, `test_referee_wiring.py`, `test_referee.py`, `test_phones.py`, `test_bench.py`, `test_finder.py`, `test_probe_set.py`, `anonymizer/model.py`, `anonymizer.py`, `test_spacy_model.py`, `RefereeError`, `Pass1Anonymizer`, `Pass2Unavailable`, `._rewrite`, `bench.py`, `test_replace.py`, `test_llama_span_model.py`, `test_model.py`, `span_probe.py`, `test_setups.py`, `CountingReferee`, `Pass1Anonymizer`, `FindsWord`?**
  _High betweenness centrality (0.061) - this node is a cross-community bridge._
- **Are the 42 inferred relationships involving `Span` (e.g. with `_Counts` and `Pass1Anonymizer`) actually correct?**
  _`Span` has 42 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08549019607843138 - nodes in this community are weakly interconnected._
- **Why does `YamlPeopleDirectory` connect `YamlPeopleDirectory` to `test_shiftlist.py`, `json`, `test_referee_wiring.py`, `test_phones.py`, `test_variants.py`, `pathlib`, `test_bench.py`, `test_spacy_model.py`, `test_people.py`, `.ids`, `match`, `Pass1Anonymizer`, `bench.py`, `test_replace.py`, `bench_slides.py`, `toy.py`, `threading`, `anon`, `on_shift`?**
  _High betweenness centrality (0.025) - this node is a cross-community bridge._