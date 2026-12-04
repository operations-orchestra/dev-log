# Graph Report - operations-orchestra  (2026-12-04)

## Corpus Check
- 112 files · ~111,322 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 25 file(s) not represented in the graph (top: (none) 22, .lock 1, .css 1)

## Summary
- 2565 nodes · 6759 edges · 121 communities (92 shown, 29 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 626 edges (avg confidence: 0.91)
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
- replace.py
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
- bench_setup
- test_finder.py
- test_probe_set.py
- anonymizer.py
- llama.py
- test_setups.py
- probe.py
- test_spacy_model.py
- Viewer Navigation
- normalise
- summarizer/__init__.py
- shiftlist.py
- ControlArchive
- .get
- test_describe.py
- match
- plan.py
- variants.py
- toy.py
- LinkRule
- Pass1Anonymizer
- test_store.py
- test_agent.py
- matcher.py
- test_wordlists.py
- Viewer Page Mounting
- Viewer Charts
- test_span_probe_set.py
- report
- agent.py
- anonymizer/tests/conftest.py
- pathlib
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
- DataFileError
- Viewer Entry Rendering
- test_each_of_several_hints_is_asked_once
- re
- record/__init__.py
- normalise.py
- Entry
- span_probe.py
- CountingReferee
- anonymized.py
- ToyReport
- from_iso
- record/tests/test_types.py
- view.py
- SentenceReferee
- .audit
- StubLlama
- confidence.py
- _Finds
- hint_inputs
- Shift
- role_token
- ModelLoadError
- test_conftest.py
- PeopleDirectory
- pathlib
- FakeDoc
- fixture
- author_role
- test_llama.py
- inspect
- test_each_lower_case_entry_is_an_ambiguous_word_hint_of_pass_1
- test_pixi_tasks.py
- status_changes
- _describe_module
- test_bench.py
- test_the_default_referee_follows_the_model
- shutil
- load_records
- write_archive

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 123 edges
2. `Span` - 118 edges
3. `match()` - 80 edges
4. `Pass1Anonymizer` - 72 edges
5. `ShiftList` - 63 edges
6. `Person` - 56 edges
7. `StubModel` - 55 edges
8. `variants()` - 45 edges
9. `LlamaSpanModel` - 44 edges
10. `YamlPeopleDirectory` - 44 edges

## Surprising Connections (you probably didn't know these)
- `test_git_holds_only_an_example_without_keys()` --calls--> `load_profiles()`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/llm_config.py
- `_info()` --calls--> `info()`  [INFERRED]
  example-device/orchestra_cli.py → aggregator/aggregator/view.py
- `_show()` --calls--> `show_incident()`  [INFERRED]
  example-device/orchestra_cli.py → aggregator/aggregator/view.py
- `_plot()` --calls--> `plot_element()`  [INFERRED]
  example-device/orchestra_cli.py → aggregator/aggregator/view.py
- `_setup()` --indirect_call--> `verdict()`  [INFERRED]
  anonymizer/anonymizer/bench_capture.py → orchestrator/orchestrator/confidence.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (121 total, 29 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.06
Nodes (66): ShiftFileError, ShiftList, _yaml_files(), shifts(), shifts(), shifts(), crew(), example() (+58 more)

### Community 2 - "Viewer HTTP API"
Cohesion: 0.09
Nodes (31): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+23 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "generate"
Cohesion: 0.11
Nodes (15): preset(), generate(), SizeBudgetError, end(), store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused() (+7 more)

### Community 5 - "RecordStore"
Cohesion: 0.03
Nodes (6): do_POST(), meta(), profiles(), IncidentView, RecordStore, seen()

### Community 6 - "llm_config.py"
Cohesion: 0.17
Nodes (8): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile, read_keys_file()

### Community 7 - "orchestra_cli.py"
Cohesion: 0.28
Nodes (13): _as_of(), _ask(), _demo(), _export_static(), _info(), main(), _open(), _plot() (+5 more)

### Community 8 - "test_toy.py"
Cohesion: 0.17
Nodes (17): main(), run(), _add_field_record(), test_a_sampled_field_without_marks_stops_scoring(), test_a_sampled_record_without_marks_stops_scoring(), test_a_second_run_needs_force(), test_a_setup_and_a_model_are_not_both_given(), test_an_unknown_setup_is_refused_by_the_toy() (+9 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.05
Nodes (33): test_entries_never_come_from_the_future(), test_state_lookback_finds_a_change_made_hours_earlier(), call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between() (+25 more)

### Community 10 - "StoredEntry"
Cohesion: 0.16
Nodes (3): symptom_kind(), _entry(), StoredEntry

### Community 11 - "replace.py"
Cohesion: 0.09
Nodes (14): clip(), _fitting(), _merged(), pass1(), _pointer_token(), resolve_hints(), _rewrite(), rewrite_fields() (+6 more)

### Community 12 - "RawRecord"
Cohesion: 0.11
Nodes (7): test_strip_author(), CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RunControlAdapter, RawRecord

### Community 13 - "plot_element"
Cohesion: 0.15
Nodes (10): info(), plot_element(), bar(), dt(), tick(), show_incident(), test_info_lists_incidents(), test_plot_writes_a_png() (+2 more)

### Community 14 - "json"
Cohesion: 0.14
Nodes (10): collect_tests(), _literal(), main(), _person_from(), suite_inputs(), toy_inputs(), test_a_toy_set_becomes_one_record_input_per_record_with_its_marks(), test_captured_texts_become_inputs_once_each() (+2 more)

### Community 15 - "generator.py"
Cohesion: 0.14
Nodes (8): test_person_fields_in_plan_order(), DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), build_model(), DeviceModel, write_model()

### Community 16 - "test_span_probe.py"
Cohesion: 0.18
Nodes (12): parse_finder(), run_span_probe(), summarise_spans(), Fixed, test_a_failing_record_is_counted_not_scored(), test_a_finder_that_finds_nothing_keeps_every_word_and_catches_no_one(), test_bad_or_hosted_finder_specs_are_refused(), test_finder_specs() (+4 more)

### Community 17 - "test_types.py"
Cohesion: 0.13
Nodes (23): Pass1Result, test_person_is_frozen_and_hashable(), test_unknown_id_raises_key_error(), _call_kwargs(), _span(), test_example_author_role_is_the_role_of_their_own_name(), test_example_counts_match_its_tokens(), test_example_output_keeps_no_address() (+15 more)

### Community 18 - "test_referee_wiring.py"
Cohesion: 0.08
Nodes (33): StubModel, FailingReferee, _Finds, FindsMark, HangingModel, HangingReferee, record(), SlowReferee (+25 more)

### Community 19 - "test_referee.py"
Cohesion: 0.13
Nodes (24): LlamaReferee, mark_hint(), RefereeError, hint(), llama(), test_a_failed_call_is_retried_once(), test_a_fixed_policy_always_gives_its_verdict(), test_a_server_error_raises() (+16 more)

### Community 20 - "test_phones.py"
Cohesion: 0.10
Nodes (26): phone_pattern(), directory(), keep(), PhoneModel, phones(), record(), test_a_bare_extension_is_left_alone(), test_a_country_not_set_keeps_its_national_numbers() (+18 more)

### Community 21 - "test_variants.py"
Cohesion: 0.08
Nodes (41): _Directory, Person, person_variants(), test_person_collections_become_tuples(), test_person_collections_default_to_empty_tuples(), test_a_phone_number_wins_over_a_name_inside_it(), test_a_shared_name_author_gets_the_shared_roles(), by_form() (+33 more)

### Community 22 - "precedents.py"
Cohesion: 0.22
Nodes (8): precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms()

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "pathlib"
Cohesion: 0.24
Nodes (6): _apply_overlay(), _build(), _File, _names(), _person(), _read_directory()

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "bench_setup"
Cohesion: 0.13
Nodes (12): bench_setup(), load_setups(), matches_expected(), span_inputs(), test_a_put_back_name_is_neither_scored_nor_extra(), test_an_expected_output_may_accept_alternatives(), test_an_unknown_bench_setup_is_refused(), test_each_role_token_of_a_probe_sentence_is_put_back_as_a_name_pass_1_replaces() (+4 more)

### Community 29 - "test_finder.py"
Cohesion: 0.13
Nodes (17): FinderError, locate_names(), stub(), make(), test_a_name_inside_a_longer_returned_name_is_one_span(), test_a_name_inside_a_longer_word_is_not_found(), test_a_name_the_text_does_not_hold_is_dropped_and_reported(), test_a_server_that_does_not_answer_raises() (+9 more)

### Community 30 - "test_probe_set.py"
Cohesion: 0.11
Nodes (15): _find(), load_probe_set(), ProbeItem, ProbeSetError, items(), items(), test_a_missing_or_unknown_split_is_refused(), test_a_word_missing_from_its_sentence_is_refused() (+7 more)

### Community 31 - "anonymizer.py"
Cohesion: 0.13
Nodes (6): call_with_deadline(), DeadlineExceeded, not_a_name(), Pass2Unavailable, run_referee(), test_run_referee_holds_back_a_hanging_referee()

### Community 32 - "llama.py"
Cohesion: 0.12
Nodes (12): test_an_allowlist_cannot_admit_a_hosted_api(), test_an_allowlisted_internal_domain_is_accepted_with_its_subdomains(), test_an_allowlisted_network_is_accepted(), test_anything_but_an_http_url_with_a_host_is_refused(), test_host_names_are_compared_without_case_or_trailing_dot(), test_hosted_endpoints_are_refused(), test_loopback_and_rfc1918_endpoints_are_accepted(), test_the_refusal_names_the_host_but_not_the_path() (+4 more)

### Community 33 - "test_setups.py"
Cohesion: 0.10
Nodes (18): CombinedModel, TagReferee, load_setup(), answer(), server(), test_a_hosted_llm_is_refused(), test_an_allowlisted_host_is_accepted(), test_an_unknown_setup_is_refused() (+10 more)

### Community 34 - "probe.py"
Cohesion: 0.09
Nodes (28): format_report(), main(), Outcome, _pair(), parse_referee(), run_probe(), _score(), summarise() (+20 more)

### Community 35 - "test_spacy_model.py"
Cohesion: 0.08
Nodes (20): SpacyModel, directory(), _FailsOn, record(), sm(), test_a_jargon_term_tagged_as_a_person_is_dropped(), test_a_person_becomes_a_model_name_span(), test_a_pipeline_that_does_not_load_stops_start_up() (+12 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "normalise"
Cohesion: 0.18
Nodes (17): normalise(), test_a_collapsed_run_maps_back_to_the_whole_run(), test_a_soft_hyphen_is_dropped(), test_a_span_inside_an_expanded_char_covers_the_whole_char(), test_every_word_round_trips(), test_family_parts(), test_fold_nfkc_casefold_strip_accents(), test_folding_by_character_equals_folding_the_whole_name() (+9 more)

### Community 38 - "summarizer/__init__.py"
Cohesion: 0.16
Nodes (4): Anonymized, test_anonymized_wraps_a_raw_record(), Summarizer, Summary

### Community 39 - "shiftlist.py"
Cohesion: 0.20
Nodes (9): _epoch(), _fields(), _list(), _local_time(), _posting(), _read_shift(), _timezone(), _names() (+1 more)

### Community 40 - "ControlArchive"
Cohesion: 0.15
Nodes (3): ControlArchive, test_archive_reads_respect_as_of(), test_the_record_holds_no_time_series()

### Community 41 - ".get"
Cohesion: 0.09
Nodes (24): directory(), mark_on_shift(), on_shift(), test_loads_the_example_directory(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), mark_hint(), on_shift() (+16 more)

### Community 42 - "test_describe.py"
Cohesion: 0.17
Nodes (13): describe(), Describer, register(), registered(), _clean_registry(), _entry(), _Hv, test_a_stored_entry_is_described_too() (+5 more)

### Community 43 - "match"
Cohesion: 0.07
Nodes (64): match(), Matches, variants(), found(), mark(), mark_ellis(), spans(), test_a_capitalised_common_word_name_followed_by_a_number_is_a_word() (+56 more)

### Community 44 - "plan.py"
Cohesion: 0.18
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 45 - "variants.py"
Cohesion: 0.11
Nodes (11): family_parts(), particle_forms(), variant_forms(), _directory_spellings(), _given_forms(), _given_initials(), _initial_forms(), _is_initials() (+3 more)

### Community 46 - "toy.py"
Cohesion: 0.20
Nodes (9): _occurrences(), _anonymizer(), apply_marks(), _check_example(), load_context(), _marks(), _measure(), _Pass (+1 more)

### Community 48 - "Pass1Anonymizer"
Cohesion: 0.10
Nodes (37): Pass1Anonymizer, anon(), BrokenModel, builds(), directory(), FakeModel, record(), test_a_field_key_is_escaped_in_its_path() (+29 more)

### Community 49 - "test_store.py"
Cohesion: 0.15
Nodes (9): _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once(), test_opened_record_is_read_only() (+1 more)

### Community 50 - "test_agent.py"
Cohesion: 0.13
Nodes (14): call(), _fake_model(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known() (+6 more)

### Community 51 - "matcher.py"
Cohesion: 0.07
Nodes (22): _covers(), _email(), _exact(), _fuzzy(), _gap(), _join(), _limit(), _merge() (+14 more)

### Community 52 - "test_wordlists.py"
Cohesion: 0.12
Nodes (14): common_words(), load_word_lists(), test_the_name_words_come_from_name_words_txt(), _entries(), test_common_en_has_the_words_that_are_also_given_names(), test_common_en_holds_lower_case_words_only(), test_default_lists_are_the_tracked_files(), test_jargon_has_the_cms_workbook_glossary_terms() (+6 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 55 - "test_span_probe_set.py"
Cohesion: 0.14
Nodes (10): _occurrences(), load_span_set(), SpanProbeItem, SpanProbeSetError, items(), test_a_person_inside_a_word_stretch_is_not_a_target(), test_a_record_with_no_name_and_no_labelled_word_is_allowed(), test_an_invalid_entry_names_its_line() (+2 more)

### Community 56 - "report"
Cohesion: 0.15
Nodes (10): HintReferee, _label(), load_model(), load_referee(), report(), test_an_oncall_list_already_in_the_set_is_kept(), test_the_model_is_a_spacy_pipeline_by_name(), test_the_oncall_person_is_replaced_in_the_toy_set() (+2 more)

### Community 57 - "agent.py"
Cohesion: 0.08
Nodes (19): _brain(), test_check_rejects_a_citation_no_tool_returned(), test_confidence_learns_from_reviews_and_evidence(), test_the_agent_sees_nothing_after_the_moment(), agent_report(), Brain, check(), Citation (+11 more)

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 60 - "bench_capture.py"
Cohesion: 0.19
Nodes (10): _Config, match(), pass1(), _person(), pytest_runtest_logreport(), pytest_sessionstart(), _rewrite(), _roles() (+2 more)

### Community 61 - "json"
Cohesion: 0.06
Nodes (43): field(), AuditScore, _entry(), export(), _key(), _quotas(), sample(), score() (+35 more)

### Community 62 - "score"
Cohesion: 0.25
Nodes (13): score(), summarise(), Target, result(), T(), test_a_held_back_input_is_counted_and_never_right(), test_hints_referee_calls_and_time_per_text(), test_misses_name_marks_only_for_inputs_that_have_marks() (+5 more)

### Community 63 - "._rewrite"
Cohesion: 0.12
Nodes (9): _Counts, _union(), _edit(), pass1_edits(), to_original(), token_stretches(), test_to_original_maps_around_and_over_tokens(), back() (+1 more)

### Community 64 - "bench.py"
Cohesion: 0.15
Nodes (12): _covered(), format_set(), _inputs(), misses(), _pair(), _paths(), _ratio(), _result_json() (+4 more)

### Community 65 - "static_export.py"
Cohesion: 0.29
Nodes (6): test_the_capture_plugin_records_each_text_with_its_context(), test_static_demo_holds_the_finished_record_and_every_replay_step(), build_bundle(), put(), export(), key()

### Community 66 - "test_raw_text.py"
Cohesion: 0.05
Nodes (40): check_example(), _d(), _entries(), _fields(), _form(), _iso(), _mention(), _paths() (+32 more)

### Community 67 - "test_replace.py"
Cohesion: 0.11
Nodes (41): pass2(), alone(), both_passes(), _by_article(), directory(), Judge, keep(), model_span() (+33 more)

### Community 68 - "YamlPeopleDirectory"
Cohesion: 0.11
Nodes (28): PeopleFileError, YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field() (+20 more)

### Community 69 - "bench_slides.py"
Cohesion: 0.29
Nodes (3): _fields(), _slide(), slide_inputs()

### Community 71 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_record()

### Community 72 - "test_llama_span_model.py"
Cohesion: 0.12
Nodes (22): LlamaSpanModel, test_a_hosted_endpoint_is_refused(), test_names_and_missing_are_both_kept(), test_the_llm_finder_is_a_span_model(), llama(), test_a_dead_server_holds_the_record_back(), test_a_failed_call_is_retried_once(), test_a_hosted_endpoint_is_refused() (+14 more)

### Community 73 - "test_model.py"
Cohesion: 0.08
Nodes (26): run_pass2(), SpanModel, Fails, FindsMark, _found(), Returns, span_model(), test_a_class_with_find_is_a_span_model() (+18 more)

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 77 - "re"
Cohesion: 0.39
Nodes (4): _digits(), _repos(), test_every_repository_the_image_admits_is_cloned(), test_record_is_cloned()

### Community 79 - "normalise.py"
Cohesion: 0.19
Nodes (5): _clusters(), _combines(), _fold(), _is_accent(), Normalised

### Community 82 - "Entry"
Cohesion: 0.15
Nodes (4): Entry, Series, Sparsifier, StatusRule

### Community 83 - "span_probe.py"
Cohesion: 0.23
Nodes (8): _main_finder(), format_span_report(), misses(), outcome_json(), _pair(), _score(), SpanOutcome, _touches()

### Community 87 - "from_iso"
Cohesion: 0.24
Nodes (3): test_no_real_events_guard(), from_iso(), overlaps()

### Community 88 - "record/tests/test_types.py"
Cohesion: 0.24
Nodes (5): _entry(), test_entry_validates(), test_raw_record_fields(), test_record_depends_on_the_standard_library_only(), test_store_round_trip()

### Community 89 - "view.py"
Cohesion: 0.25
Nodes (3): describe(), marks_detector(), scope()

### Community 92 - "StubLlama"
Cohesion: 0.17
Nodes (4): make(), make(), make(), StubLlama

### Community 93 - "confidence.py"
Cohesion: 0.13
Nodes (8): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), Call, QueryLog

### Community 94 - "_Finds"
Cohesion: 0.25
Nodes (5): _Finds, test_the_audit_runs_with_the_model(), test_the_report_lists_what_the_model_adds(), test_the_report_shows_the_model_false_positives(), test_the_report_shows_what_the_model_catches_that_pass1_missed()

### Community 95 - "hint_inputs"
Cohesion: 0.22
Nodes (5): hint_inputs(), _put_back(), test_a_hint_that_is_not_a_name_form_is_the_candidates_nickname(), test_pass_1_makes_the_hint_of_every_hint_probe_entry_but_three_kinds(), test_the_hint_probe_set_becomes_one_input_per_entry()

### Community 96 - "Shift"
Cohesion: 0.18
Nodes (4): Posting, Shift, hugo_on_shift(), OnePerson

### Community 97 - "role_token"
Cohesion: 0.29
Nodes (6): role_token(), test_no_one_on_shift_or_no_owner_gives_person(), test_no_shared_role_gives_person(), test_one_person_with_several_roles(), test_shared_roles_keep_the_first_persons_order(), test_the_roles_two_people_share()

### Community 98 - "ModelLoadError"
Cohesion: 0.15
Nodes (4): jargon_terms(), test_no_server_fails_start_up(), test_the_client_and_the_endpoint_check_come_from_utils(), ModelLoadError

### Community 102 - "FakeDoc"
Cohesion: 0.29
Nodes (3): fake_nlp(), nlp(), FakeDoc

### Community 103 - "fixture"
Cohesion: 0.29
Nodes (3): directory(), release(), silent_server()

### Community 104 - "author_role"
Cohesion: 0.20
Nodes (7): shared_roles(), author_role(), strip_author(), test_an_author_not_on_shift_has_no_role(), test_an_author_that_is_no_one_on_shift_has_no_role(), test_the_author_role(), test_tokens()

### Community 105 - "test_llama.py"
Cohesion: 0.18
Nodes (17): server(), test_a_failed_call_is_retried_once(), test_a_server_that_is_not_ready_fails_the_health_check(), test_a_slow_server_times_out_and_is_retried(), test_answers_are_deterministic_with_thinking_off(), test_no_grammar_is_sent_unless_given(), test_no_retry_when_retries_is_zero(), test_no_server_fails_the_health_check() (+9 more)

### Community 106 - "inspect"
Cohesion: 0.33
Nodes (4): test_the_anonymized_notes_name_the_phone_token(), _field_notes(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens()

### Community 107 - "test_each_lower_case_entry_is_an_ambiguous_word_hint_of_pass_1"
Cohesion: 0.33
Nodes (3): person(), test_each_lower_case_entry_is_an_ambiguous_word_hint_of_pass_1(), test_each_next_to_name_entry_stays_a_hint_beside_another_persons_name()

### Community 108 - "test_pixi_tasks.py"
Cohesion: 0.17
Nodes (6): _paths(), test_every_path_a_test_task_names_exists(), test_test_summarizer_runs_the_record_tests(), test_test_summarizer_runs_the_utils_tests(), _sources(), test_no_moved_name_is_imported_from_its_old_home()

### Community 112 - "test_bench.py"
Cohesion: 0.12
Nodes (21): BenchText, run_text(), Setup, directory(), FakeSpacy, p1(), Raising, shifts() (+13 more)

### Community 113 - "test_the_default_referee_follows_the_model"
Cohesion: 0.50
Nodes (3): _files(), test_the_default_referee_follows_the_model(), test_the_toy_copies_the_oncall_example_into_the_set()

## Knowledge Gaps
- **29 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `Viewer HTTP API`, `generate`, `StoredEntry`, `test_describe.py`, `plot_element`, `record/__init__.py`, `generator.py`, `LinkRule`, `test_store.py`, `Entry`, `precedents.py`, `record/tests/test_types.py`, `view.py`, `confidence.py`, `agent.py`?**
  _High betweenness centrality (0.103) - this node is a cross-community bridge._
- **Are the 42 inferred relationships involving `Span` (e.g. with `_Counts` and `Pass1Anonymizer`) actually correct?**
  _`Span` has 42 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06446886446886448 - nodes in this community are weakly interconnected._
- **Why does `Span` connect `matcher.py` to `test_toy.py`, `replace.py`, `test_types.py`, `test_referee_wiring.py`, `test_referee.py`, `test_phones.py`, `test_finder.py`, `test_probe_set.py`, `anonymizer.py`, `test_setups.py`, `probe.py`, `test_spacy_model.py`, `.get`, `match`, `Pass1Anonymizer`, `report`, `._rewrite`, `bench.py`, `test_replace.py`, `test_llama_span_model.py`, `test_model.py`, `test_each_of_several_hints_is_asked_once`, `span_probe.py`, `CountingReferee`, `_Finds`, `.judge`, `test_bench.py`?**
  _High betweenness centrality (0.059) - this node is a cross-community bridge._
- **Are the 63 inferred relationships involving `Pass1Anonymizer` (e.g. with `Traced` and `TracedString`) actually correct?**
  _`Pass1Anonymizer` has 63 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08816326530612245 - nodes in this community are weakly interconnected._
- **Why does `YamlPeopleDirectory` connect `YamlPeopleDirectory` to `bench.py`, `test_shiftlist.py`, `test_replace.py`, `test_spacy_model.py`, `fixture`, `.get`, `match`, `toy.py`, `json`, `Pass1Anonymizer`, `test_bench.py`, `test_referee_wiring.py`, `test_phones.py`, `test_variants.py`, `pathlib`?**
  _High betweenness centrality (0.028) - this node is a cross-community bridge._