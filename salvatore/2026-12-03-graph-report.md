# Graph Report - operations-orchestra  (2026-12-03)

## Corpus Check
- 101 files · ~109,199 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)

## Summary
- 2478 nodes · 6609 edges · 103 communities (81 shown, 22 thin omitted)
- Extraction: 90% EXTRACTED · 10% INFERRED · 0% AMBIGUOUS · INFERRED: 644 edges (avg confidence: 0.91)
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
- bench.py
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
- pass2
- EndpointRefused
- pass1
- plan.py
- test_spacy_model.py
- Viewer Navigation
- normalise
- test_people.py
- shiftlist.py
- ControlArchive
- .get
- Span
- match
- server.py
- anonymizer.py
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
- agent.py
- anonymizer/tests/conftest.py
- readings.py
- bench_capture.py
- json
- score
- ._rewrite
- misses
- static_export.py
- test_raw_text.py
- test_replace.py
- Person
- bench_slides.py
- _ListDirectory
- test_boundaries.py
- test_llama_span_model.py
- test_model.py
- DataFileError
- Viewer Entry Rendering
- PeopleDirectory
- re
- Judge
- summarizer/__init__.py
- Entry
- linker.py
- test_setups.py
- toy.py
- threading
- CountingReferee
- record
- _describe_module
- SentenceReferee
- StubLlama
- _fitting
- Shift
- FakeDoc
- rewrite_paths
- pathlib
- ToyReport
- anon
- to_original

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `Span` - 118 edges
3. `match()` - 80 edges
4. `Pass1Anonymizer` - 73 edges
5. `ShiftList` - 63 edges
6. `Person` - 56 edges
7. `StubModel` - 55 edges
8. `variants()` - 45 edges
9. `YamlPeopleDirectory` - 44 edges
10. `LlamaSpanModel` - 43 edges

## Surprising Connections (you probably didn't know these)
- `test_git_holds_only_an_example_without_keys()` --calls--> `load_profiles()`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/llm_config.py
- `info()` --calls--> `to_iso()`  [INFERRED]
  aggregator/aggregator/view.py → utils/utils/timeutil.py
- `_info()` --calls--> `info()`  [INFERRED]
  example-device/orchestra_cli.py → aggregator/aggregator/view.py
- `test_show_incident_respects_as_of()` --calls--> `show_incident()`  [EXTRACTED]
  example-device/tests/test_view.py → aggregator/aggregator/view.py
- `plot_element()` --calls--> `to_iso()`  [INFERRED]
  aggregator/aggregator/view.py → utils/utils/timeutil.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (103 total, 22 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.06
Nodes (66): ShiftFileError, ShiftList, _yaml_files(), shifts(), shifts(), shifts(), crew(), example() (+58 more)

### Community 2 - "Viewer HTTP API"
Cohesion: 0.08
Nodes (33): agent(), agent_report(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted() (+25 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "generate"
Cohesion: 0.11
Nodes (13): preset(), generate(), end(), store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused(), test_different_seed_gives_different_record() (+5 more)

### Community 5 - "RecordStore"
Cohesion: 0.05
Nodes (3): RecordStore, scope(), meta()

### Community 6 - "llm_config.py"
Cohesion: 0.13
Nodes (10): _profiles(), test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles() (+2 more)

### Community 7 - "orchestra_cli.py"
Cohesion: 0.13
Nodes (18): show_incident(), _as_of(), _ask(), _brain(), _demo(), _export_static(), _info(), main() (+10 more)

### Community 8 - "test_toy.py"
Cohesion: 0.07
Nodes (36): _label(), load_model(), load_records(), main(), report(), run(), _add_field_record(), _files() (+28 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.09
Nodes (21): test_entries_never_come_from_the_future(), test_state_lookback_finds_a_change_made_hours_earlier(), call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between() (+13 more)

### Community 11 - "test_probe_set.py"
Cohesion: 0.08
Nodes (28): format_report(), main(), Outcome, _pair(), parse_referee(), run_probe(), _score(), summarise() (+20 more)

### Community 12 - "RawRecord"
Cohesion: 0.06
Nodes (8): Anonymizer, CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter, SourceAdapter

### Community 13 - "plot_element"
Cohesion: 0.11
Nodes (10): describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick(), test_info_lists_incidents() (+2 more)

### Community 14 - "bench.py"
Cohesion: 0.08
Nodes (22): collect_tests(), format_set(), hint_inputs(), _literal(), load_setups(), main(), _pair(), _paths() (+14 more)

### Community 15 - "generator.py"
Cohesion: 0.15
Nodes (8): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), SizeBudgetError, build_model(), DeviceModel, write_model()

### Community 16 - "test_span_probe.py"
Cohesion: 0.10
Nodes (22): _occurrences(), not_a_name(), _main_finder(), format_span_report(), misses(), outcome_json(), _pair(), parse_finder() (+14 more)

### Community 17 - "test_types.py"
Cohesion: 0.10
Nodes (25): Pass1Result, test_the_anonymized_notes_name_the_phone_token(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name() (+17 more)

### Community 18 - "test_referee_wiring.py"
Cohesion: 0.11
Nodes (29): StubModel, FailingReferee, _Finds, FindsMark, record(), SlowReferee, SpyReferee, test_a_broken_answer_holds_the_record_back() (+21 more)

### Community 19 - "test_referee.py"
Cohesion: 0.11
Nodes (25): LlamaReferee, mark_hint(), RefereeError, hint(), llama(), test_a_failed_call_is_retried_once(), test_a_fixed_policy_always_gives_its_verdict(), test_a_server_error_raises() (+17 more)

### Community 20 - "test_phones.py"
Cohesion: 0.09
Nodes (23): _digits(), find_phones(), phone_pattern(), directory(), keep(), PhoneModel, phones(), test_a_bare_extension_is_left_alone() (+15 more)

### Community 21 - "test_variants.py"
Cohesion: 0.11
Nodes (31): by_form(), directory(), forms(), fuzzy_forms(), short_forms(), test_a_form_in_a_script_without_case_is_not_short(), test_aliases(), test_both_name_orders() (+23 more)

### Community 22 - "precedents.py"
Cohesion: 0.22
Nodes (8): precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms()

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "pathlib"
Cohesion: 0.19
Nodes (6): _apply_overlay(), _build(), _File, _names(), _person(), _read_directory()

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "test_bench.py"
Cohesion: 0.09
Nodes (28): bench_setup(), BenchText, run_text(), Setup, FakeSpacy, FindsWord, p1(), Raising (+20 more)

### Community 29 - "test_finder.py"
Cohesion: 0.13
Nodes (19): FinderError, locate_names(), stub(), make(), test_a_hosted_endpoint_is_refused(), test_a_name_inside_a_longer_returned_name_is_one_span(), test_a_name_inside_a_longer_word_is_not_found(), test_a_name_the_text_does_not_hold_is_dropped_and_reported() (+11 more)

### Community 30 - "test_probe_set.py"
Cohesion: 0.13
Nodes (10): _find(), load_probe_set(), ProbeItem, ProbeSetError, items(), items(), test_a_missing_or_unknown_split_is_refused(), test_a_word_missing_from_its_sentence_is_refused() (+2 more)

### Community 31 - "pass2"
Cohesion: 0.18
Nodes (22): _merged(), pass2(), resolve_hints(), keep(), model_span(), run_with_tokens(), test_a_hint_no_span_overlaps_is_left_when_the_referee_says_word(), test_a_pass2_span_linked_to_someone_on_shift_gets_their_role() (+14 more)

### Community 32 - "EndpointRefused"
Cohesion: 0.14
Nodes (11): _allowlist(), check_endpoint(), EndpointRefused, _is_local_ip(), test_an_allowlist_cannot_admit_a_hosted_api(), test_an_allowlisted_internal_domain_is_accepted_with_its_subdomains(), test_an_allowlisted_network_is_accepted(), test_anything_but_an_http_url_with_a_host_is_refused() (+3 more)

### Community 33 - "pass1"
Cohesion: 0.20
Nodes (6): _edit(), pass1(), pass1_edits(), _rewrite(), _shift(), test_pass1_writes_phone_as_a_token()

### Community 34 - "plan.py"
Cohesion: 0.18
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "test_spacy_model.py"
Cohesion: 0.09
Nodes (16): SpacyModel, directory(), _FailsOn, sm(), test_a_jargon_term_tagged_as_a_person_is_dropped(), test_a_person_becomes_a_model_name_span(), test_a_pipeline_that_does_not_load_stops_start_up(), test_jargon_is_compared_as_written() (+8 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "normalise"
Cohesion: 0.09
Nodes (26): _clusters(), _combines(), family_parts(), _fold(), _is_accent(), normalise(), Normalised, particle_forms() (+18 more)

### Community 38 - "test_people.py"
Cohesion: 0.11
Nodes (30): PeopleFileError, YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field() (+22 more)

### Community 39 - "shiftlist.py"
Cohesion: 0.24
Nodes (9): _epoch(), _fields(), _list(), _local_time(), _posting(), _read_shift(), _timezone(), _names() (+1 more)

### Community 40 - "ControlArchive"
Cohesion: 0.14
Nodes (4): ControlArchive, test_archive_reads_respect_as_of(), test_lv_trip_is_preceded_by_a_falling_voltage(), test_the_record_holds_no_time_series()

### Community 41 - ".get"
Cohesion: 0.16
Nodes (16): test_loads_the_example_directory(), test_overlay_keeps_the_directory_fields(), test_a_common_word_author_is_still_the_person(), test_one_person_is_on_call_but_never_on_shift(), test_the_example_lists_only_synthetic_people(), common_forms(), table(), test_common_word_follows_the_word_list() (+8 more)

### Community 42 - "Span"
Cohesion: 0.13
Nodes (5): CombinedModel, Span, test_combined_model_raises_if_a_part_raises(), find(), test_the_trf_setup_finds_and_referees()

### Community 43 - "match"
Cohesion: 0.07
Nodes (67): match(), Matches, variants(), directory(), found(), mark(), mark_ellis(), mark_on_shift() (+59 more)

### Community 45 - "server.py"
Cohesion: 0.11
Nodes (12): package_dir(), source_path(), Current, find_records(), make_handler(), do_GET(), do_POST(), _send() (+4 more)

### Community 46 - "anonymizer.py"
Cohesion: 0.07
Nodes (21): role_token(), shared_roles(), author_role(), clip(), _Stretch, strip_author(), _directory_spellings(), _given_forms() (+13 more)

### Community 47 - "store.py"
Cohesion: 0.13
Nodes (3): IncidentView, LinkView, PartRef

### Community 48 - "Pass1Anonymizer"
Cohesion: 0.12
Nodes (34): Pass1Anonymizer, BrokenModel, FakeModel, record(), test_a_field_key_is_escaped_in_its_path(), test_a_hint_no_span_overlaps_is_left_and_counted(), test_a_hint_pass2_covers_is_resolved(), test_a_hint_resolved_to_a_role_counts_as_replaced() (+26 more)

### Community 49 - "pytest"
Cohesion: 0.11
Nodes (11): test_fixture_path_refuses_real_file_names(), test_fixture_path_refuses_to_leave_fixtures(), _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip() (+3 more)

### Community 50 - "test_agent.py"
Cohesion: 0.12
Nodes (15): seen(), call(), _fake_model(), do_POST(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs() (+7 more)

### Community 51 - "matcher.py"
Cohesion: 0.08
Nodes (19): _covers(), _email(), _exact(), _fuzzy(), _gap(), _join(), _limit(), _merge() (+11 more)

### Community 52 - "test_wordlists.py"
Cohesion: 0.09
Nodes (17): common_words(), load_word_lists(), person(), test_each_lower_case_entry_is_an_ambiguous_word_hint_of_pass_1(), test_each_next_to_name_entry_stays_a_hint_beside_another_persons_name(), test_the_name_words_come_from_name_words_txt(), _entries(), test_common_en_has_the_words_that_are_also_given_names() (+9 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 55 - "test_span_probe_set.py"
Cohesion: 0.11
Nodes (14): load_span_set(), SpanProbeItem, SpanProbeSetError, test_both_halves_hold_people_and_words(), test_every_group_has_both_halves_of_about_equal_size(), test_every_group_holds_people_and_words(), test_every_walkthrough_group_has_grown_to_twice_its_size(), items() (+6 more)

### Community 56 - "Pass2Unavailable"
Cohesion: 0.14
Nodes (11): Pass2Unavailable, run_referee(), HangingModel, HangingReferee, test_a_hanging_finder_holds_the_record_back(), test_run_pass2_holds_back_a_hanging_finder(), test_run_referee_holds_back_a_hanging_referee(), record() (+3 more)

### Community 57 - "agent.py"
Cohesion: 0.06
Nodes (24): test_check_rejects_a_citation_no_tool_returned(), test_confidence_learns_from_reviews_and_evidence(), test_the_agent_sees_nothing_after_the_moment(), Brain, check(), Citation, ModelBrain, Proposal (+16 more)

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 59 - "readings.py"
Cohesion: 0.20
Nodes (3): status_changes(), StatusRule, write_archive()

### Community 60 - "bench_capture.py"
Cohesion: 0.19
Nodes (10): _Config, match(), pass1(), _person(), pytest_runtest_logreport(), pytest_sessionstart(), _rewrite(), _roles() (+2 more)

### Community 61 - "json"
Cohesion: 0.07
Nodes (40): AuditScore, export(), _key(), _quotas(), sample(), score(), Traced, ids() (+32 more)

### Community 62 - "score"
Cohesion: 0.25
Nodes (13): score(), summarise(), Target, result(), T(), test_a_held_back_input_is_counted_and_never_right(), test_hints_referee_calls_and_time_per_text(), test_misses_name_marks_only_for_inputs_that_have_marks() (+5 more)

### Community 63 - "._rewrite"
Cohesion: 0.16
Nodes (5): _Counts, field(), _union(), token_stretches(), test_token_stretches_index_the_rewritten_text()

### Community 64 - "misses"
Cohesion: 0.22
Nodes (8): _covered(), _inputs(), matches_expected(), misses(), _result_json(), _row(), TextResult, _touches()

### Community 65 - "static_export.py"
Cohesion: 0.25
Nodes (7): test_static_demo_holds_the_finished_record_and_every_replay_step(), _call(), handle_api(), build_bundle(), put(), export(), key()

### Community 66 - "test_raw_text.py"
Cohesion: 0.05
Nodes (40): check_example(), _d(), _entries(), _fields(), _form(), _iso(), _mention(), _paths() (+32 more)

### Community 67 - "test_replace.py"
Cohesion: 0.10
Nodes (27): alone(), both_passes(), _by_article(), judge(), directory(), mark_hint(), on_shift(), run() (+19 more)

### Community 68 - "Person"
Cohesion: 0.18
Nodes (8): _Directory, Person, test_person_collections_become_tuples(), test_person_collections_default_to_empty_tuples(), test_person_is_frozen_and_hashable(), test_a_shared_name_author_gets_the_shared_roles(), test_a_capitalised_nickname_is_a_name(), test_what_counts_as_initials()

### Community 69 - "bench_slides.py"
Cohesion: 0.17
Nodes (7): _fields(), _slide(), slide_inputs(), directory(), shifts(), slides(), toy_set()

### Community 71 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 72 - "test_llama_span_model.py"
Cohesion: 0.10
Nodes (24): LlamaSpanModel, LlamaClient, test_names_and_missing_are_both_kept(), llama(), make(), test_a_dead_server_holds_the_record_back(), test_a_failed_call_is_retried_once(), test_a_hosted_endpoint_is_refused() (+16 more)

### Community 73 - "test_model.py"
Cohesion: 0.08
Nodes (27): run_pass2(), SpanModel, Fails, FindsMark, _found(), Returns, span_model(), test_a_class_with_find_is_a_span_model() (+19 more)

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 78 - "Judge"
Cohesion: 0.22
Nodes (6): Judge, test_a_finder_span_clipped_away_confirms_nothing(), test_a_finder_span_elsewhere_does_not_confirm_the_hint(), test_a_hint_the_referee_calls_a_person_gets_the_role(), test_a_hint_the_referee_calls_a_word_is_left(), test_a_hint_under_a_finder_span_is_never_sent_to_the_referee()

### Community 82 - "Entry"
Cohesion: 0.15
Nodes (4): Series, Sparsifier, StatusRule, Entry

### Community 84 - "test_setups.py"
Cohesion: 0.07
Nodes (17): LlamaError, call_with_deadline(), DeadlineExceeded, ModelLoadError, TagReferee, load_setup(), jargon_terms(), test_a_hosted_llm_is_refused() (+9 more)

### Community 85 - "toy.py"
Cohesion: 0.13
Nodes (12): _entry(), _occurrences(), TracedString, Anonymized, _anonymizer(), apply_marks(), _check_example(), load_context() (+4 more)

### Community 86 - "threading"
Cohesion: 0.25
Nodes (3): directory(), release(), silent_server()

### Community 88 - "record"
Cohesion: 0.40
Nodes (5): record(), test_a_phone_number_inside_fields(), test_a_phone_number_next_to_an_address_and_a_possessive(), test_a_phone_token_is_counted_as_removed(), test_the_anonymizer_takes_the_countries_as_a_setting()

### Community 92 - "StubLlama"
Cohesion: 0.18
Nodes (6): test_main_against_a_stub_llm_writes_json(), make(), StubLlama, answer(), server(), test_main_against_a_stub_llm_writes_json()

### Community 96 - "Shift"
Cohesion: 0.18
Nodes (4): Posting, Shift, hugo_on_shift(), OnePerson

### Community 97 - "FakeDoc"
Cohesion: 0.29
Nodes (3): fake_nlp(), nlp(), FakeDoc

### Community 98 - "rewrite_paths"
Cohesion: 0.32
Nodes (5): _pointer_token(), rewrite_fields(), rewrite_paths(), test_nested_string_values_are_rewritten(), test_the_fields_are_not_changed_in_place()

### Community 106 - "anon"
Cohesion: 0.40
Nodes (3): anon(), builds(), directory()

### Community 111 - "to_original"
Cohesion: 0.67
Nodes (3): to_original(), test_to_original_maps_around_and_over_tokens(), back()

## Knowledge Gaps
- **22 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `Viewer HTTP API`, `generate`, `llm_config.py`, `orchestra_cli.py`, `StoredEntry`, `Any`, `plot_element`, `store.py`, `generator.py`, `pytest`, `test_agent.py`, `linker.py`, `precedents.py`, `agent.py`?**
  _High betweenness centrality (0.076) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.060246360582306833 - nodes in this community are weakly interconnected._
- **Why does `Span` connect `Span` to `test_toy.py`, `test_probe_set.py`, `bench.py`, `test_span_probe.py`, `test_types.py`, `test_referee_wiring.py`, `test_referee.py`, `test_phones.py`, `test_bench.py`, `test_finder.py`, `test_probe_set.py`, `pass2`, `pass1`, `test_spacy_model.py`, `match`, `anonymizer.py`, `Pass1Anonymizer`, `matcher.py`, `Pass2Unavailable`, `._rewrite`, `test_replace.py`, `test_llama_span_model.py`, `test_model.py`, `Judge`, `test_setups.py`, `toy.py`, `CountingReferee`, `_fitting`?**
  _High betweenness centrality (0.056) - this node is a cross-community bridge._
- **Are the 42 inferred relationships involving `Span` (e.g. with `_Counts` and `Pass1Anonymizer`) actually correct?**
  _`Span` has 42 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.07966457023060797 - nodes in this community are weakly interconnected._
- **Why does `YamlPeopleDirectory` connect `test_people.py` to `test_shiftlist.py`, `test_replace.py`, `test_spacy_model.py`, `bench_slides.py`, `.get`, `anon`, `match`, `bench.py`, `Pass1Anonymizer`, `test_referee_wiring.py`, `test_phones.py`, `toy.py`, `threading`, `test_variants.py`, `pathlib`, `test_bench.py`?**
  _High betweenness centrality (0.028) - this node is a cross-community bridge._