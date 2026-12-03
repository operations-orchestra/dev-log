# Graph Report - operations-orchestra  (2026-12-03)

## Corpus Check
- 97 files · ~97,326 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)

## Summary
- 2260 nodes · 5855 edges · 99 communities (74 shown, 25 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 497 edges (avg confidence: 0.9)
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
- Viewer Page Mounting
- Viewer Charts
- test_span_probe_set.py
- fixture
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
- make_server
- anon
- Pass1Anonymizer
- Entry
- Shift
- FakeDoc
- quality.py
- handle_api
- Person

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `Span` - 83 edges
3. `match()` - 71 edges
4. `Pass1Anonymizer` - 63 edges
5. `StubModel` - 48 edges
6. `ShiftList` - 48 edges
7. `LlamaSpanModel` - 42 edges
8. `Person` - 41 edges
9. `YamlPeopleDirectory` - 40 edges
10. `pass2()` - 39 edges

## Surprising Connections (you probably didn't know these)
- `test_git_holds_only_an_example_without_keys()` --calls--> `load_profiles()`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/llm_config.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_anonymizer.py → example-device/adapters/base.py
- `traced()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_audit.py → example-device/adapters/base.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_phones.py → example-device/adapters/base.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_referee_wiring.py → example-device/adapters/base.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (99 total, 25 thin omitted)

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

### Community 5 - "RecordStore"
Cohesion: 0.04
Nodes (5): RecordStore, marks_detector(), scope(), meta(), profiles()

### Community 6 - "llm_config.py"
Cohesion: 0.16
Nodes (8): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile, read_keys_file()

### Community 7 - "orchestra_cli.py"
Cohesion: 0.21
Nodes (16): _as_of(), _ask(), _brain(), _demo(), _export_static(), _info(), main(), _open() (+8 more)

### Community 8 - "toy.py"
Cohesion: 0.05
Nodes (45): _covered(), _occurrences(), _anonymizer(), apply_marks(), _check_example(), _label(), load_model(), load_records() (+37 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "probe.py"
Cohesion: 0.10
Nodes (24): _find(), format_report(), main(), Outcome, _pair(), parse_referee(), run_probe(), _score() (+16 more)

### Community 12 - "RawRecord"
Cohesion: 0.06
Nodes (8): Anonymizer, CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter, SourceAdapter

### Community 13 - "plot_element"
Cohesion: 0.10
Nodes (11): describe(), info(), plot_element(), bar(), dt(), tick(), show_incident(), test_info_lists_incidents() (+3 more)

### Community 14 - "test_llama_span_model.py"
Cohesion: 0.14
Nodes (20): FinderError, LlamaSpanModel, llama(), test_a_failed_call_is_retried_once(), test_a_hosted_endpoint_is_refused(), test_a_name_in_another_case_is_found_on_a_second_look(), test_a_server_or_model_that_does_not_answer_fails_start_up(), test_a_slow_server_times_out_and_is_retried() (+12 more)

### Community 15 - "generator.py"
Cohesion: 0.14
Nodes (8): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), SizeBudgetError, build_model(), DeviceModel, write_model()

### Community 16 - "test_span_probe.py"
Cohesion: 0.11
Nodes (21): not_a_name(), _main_finder(), format_span_report(), misses(), outcome_json(), _pair(), parse_finder(), run_span_probe() (+13 more)

### Community 17 - "test_types.py"
Cohesion: 0.10
Nodes (26): Pass1Result, test_a_dead_server_holds_the_record_back(), test_find_takes_the_rewritten_text_and_the_hints(), test_the_anonymized_notes_name_the_phone_token(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10() (+18 more)

### Community 18 - "test_referee_wiring.py"
Cohesion: 0.13
Nodes (22): StubModel, FailingReferee, FindsMark, record(), SlowReferee, SpyReferee, test_a_broken_answer_holds_the_record_back(), test_a_failing_referee_holds_the_record_back() (+14 more)

### Community 19 - "test_referee.py"
Cohesion: 0.13
Nodes (25): LlamaReferee, mark_hint(), RefereeError, hint(), llama(), test_a_failed_call_is_retried_once(), test_a_fixed_policy_always_gives_its_verdict(), test_a_fixed_policy_takes_only_person_or_word() (+17 more)

### Community 20 - "test_phones.py"
Cohesion: 0.15
Nodes (20): phone_pattern(), directory(), keep(), phones(), shifts(), test_a_bare_extension_is_left_alone(), test_a_country_not_set_keeps_its_national_numbers(), test_a_national_number_with_separators_is_a_phone_span() (+12 more)

### Community 21 - "test_variants.py"
Cohesion: 0.08
Nodes (41): _is_initials(), _is_short(), person_variants(), by_form(), common_forms(), forms(), fuzzy_forms(), short_forms() (+33 more)

### Community 22 - "precedents.py"
Cohesion: 0.20
Nodes (8): ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms(), symptom_kind()

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "pathlib"
Cohesion: 0.09
Nodes (9): _apply_overlay(), _build(), _File, _names(), PeopleFileError, _person(), _read_directory(), DataFileError (+1 more)

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 30 - "load_probe_set"
Cohesion: 0.13
Nodes (11): load_probe_set(), ProbeItem, ProbeSetError, items(), items(), test_a_word_missing_from_its_sentence_is_refused(), test_an_invalid_label_names_file_and_line(), test_every_item_is_a_probe_item_with_a_known_label() (+3 more)

### Community 31 - "pass2"
Cohesion: 0.11
Nodes (43): pass2(), token_stretches(), alone(), Judge, keep(), model_span(), run(), run_with_tokens() (+35 more)

### Community 32 - "diagnose"
Cohesion: 0.12
Nodes (11): seen(), _fake_model(), do_POST(), test_model_brain_citations_are_checked(), test_model_brain_speaks_the_tool_calling_protocol(), agent_report(), Brain, diagnose() (+3 more)

### Community 33 - "replace.py"
Cohesion: 0.08
Nodes (21): Matches, possessive(), shared_roles(), author_role(), clip(), _edit(), pass1(), pass1_edits() (+13 more)

### Community 34 - "plan.py"
Cohesion: 0.19
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "test_spacy_model.py"
Cohesion: 0.06
Nodes (20): call_with_deadline(), DeadlineExceeded, SpacyModel, SpanModel, directory(), _FailsOn, shifts(), sm() (+12 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "normalise"
Cohesion: 0.06
Nodes (38): _clusters(), _combines(), family_parts(), _fold(), _is_accent(), normalise(), Normalised, particle_forms() (+30 more)

### Community 38 - "test_people.py"
Cohesion: 0.11
Nodes (30): YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field(), test_emails_and_logins_are_optional() (+22 more)

### Community 39 - "shiftlist.py"
Cohesion: 0.12
Nodes (11): PeopleDirectory, _epoch(), _fields(), _list(), _local_time(), _posting(), _read_shift(), _timezone() (+3 more)

### Community 40 - "ControlArchive"
Cohesion: 0.15
Nodes (3): ControlArchive, test_archive_reads_respect_as_of(), test_the_record_holds_no_time_series()

### Community 41 - ".get"
Cohesion: 0.12
Nodes (18): directory(), mark_on_shift(), on_shift(), test_loads_the_example_directory(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), mark_hint(), on_shift() (+10 more)

### Community 42 - "agent.py"
Cohesion: 0.17
Nodes (11): test_confidence_learns_from_reviews_and_evidence(), learned_counts(), score(), Settings, verdict(), candidates(), incident_parts(), incident_symptoms() (+3 more)

### Community 43 - "test_matcher.py"
Cohesion: 0.07
Nodes (49): match(), _position(), role_token(), found(), test_a_common_word_at_a_sentence_or_line_start_is_a_hint(), test_a_common_word_capitalised_mid_sentence_is_replaced(), test_a_common_word_in_all_caps_is_a_hint(), test_a_common_word_in_lower_case_mid_sentence_is_an_ordinary_word() (+41 more)

### Community 45 - "server.py"
Cohesion: 0.22
Nodes (3): package_dir(), source_path(), source_page()

### Community 46 - "Span"
Cohesion: 0.11
Nodes (8): run_referee(), _fitting(), _merged(), resolve_hints(), Span, PhoneModel, test_phone_is_a_span_kind(), test_each_of_several_hints_is_asked_once()

### Community 48 - "Pass1Anonymizer"
Cohesion: 0.11
Nodes (31): BrokenModel, FakeModel, record(), test_a_hint_no_span_overlaps_is_left_and_counted(), test_a_hint_pass2_covers_is_resolved(), test_a_hint_resolved_to_a_role_counts_as_replaced(), test_a_name_beside_a_token_is_replaced_and_the_token_kept(), test_a_pass2_span_over_a_token_is_clipped_before_it_is_mapped_back() (+23 more)

### Community 49 - "pytest"
Cohesion: 0.15
Nodes (9): _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once(), test_opened_record_is_read_only() (+1 more)

### Community 50 - "test_agent.py"
Cohesion: 0.23
Nodes (10): call(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known(), test_git_holds_only_an_example_without_keys() (+2 more)

### Community 51 - "matcher.py"
Cohesion: 0.11
Nodes (15): _covers(), _email(), _exact(), _fuzzy(), _limit(), _merge(), outside(), _overlap() (+7 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 55 - "test_span_probe_set.py"
Cohesion: 0.14
Nodes (9): _occurrences(), SpanProbeItem, SpanProbeSetError, items(), test_a_person_inside_a_word_stretch_is_not_a_target(), test_a_record_with_no_name_and_no_labelled_word_is_allowed(), test_an_invalid_entry_names_its_line(), test_every_item_is_labelled() (+1 more)

### Community 56 - "fixture"
Cohesion: 0.22
Nodes (4): directory(), release(), shifts(), silent_server()

### Community 57 - "ModelBrain"
Cohesion: 0.13
Nodes (6): test_check_rejects_a_citation_no_tool_returned(), check(), Citation, ModelBrain, Proposal, QueryLog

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
Cohesion: 0.10
Nodes (5): LlamaClient, LlamaError, ModelLoadError, jargon_terms(), test_the_client_retries_once_then_raises()

### Community 63 - "._rewrite"
Cohesion: 0.13
Nodes (3): _Counts, _union(), rewrite_fields()

### Community 64 - "Pass2Unavailable"
Cohesion: 0.21
Nodes (8): Pass2Unavailable, HangingModel, HangingReferee, test_a_hanging_finder_holds_the_record_back(), test_a_hanging_referee_holds_the_record_back(), test_a_slow_llama_referee_holds_the_record_back(), test_run_pass2_holds_back_a_hanging_finder(), test_run_referee_holds_back_a_hanging_referee()

### Community 65 - "static_export.py"
Cohesion: 0.29
Nodes (6): test_the_grammar_allows_only_a_list_of_strings(), test_static_demo_holds_the_finished_record_and_every_replay_step(), build_bundle(), put(), export(), key()

### Community 66 - "test_raw_text.py"
Cohesion: 0.05
Nodes (33): check_example(), _d(), _entries(), _form(), _iso(), _mention(), _people(), _Person (+25 more)

### Community 67 - "FixedReferee"
Cohesion: 0.18
Nodes (6): FixedReferee, _Finds, test_a_run_number_a_finder_tags_is_left_and_not_counted(), test_no_deadline_calls_the_client_directly(), test_the_anonymizer_keeps_both_parts(), test_the_deadline_is_a_setting_of_the_anonymizer()

### Community 71 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 72 - "test_finder.py"
Cohesion: 0.10
Nodes (21): locate_names(), stub(), make(), test_a_hosted_endpoint_is_refused(), test_a_name_inside_a_longer_returned_name_is_one_span(), test_a_name_inside_a_longer_word_is_not_found(), test_a_name_the_text_does_not_hold_is_dropped_and_reported(), test_a_server_that_does_not_answer_raises() (+13 more)

### Community 73 - "test_model.py"
Cohesion: 0.08
Nodes (25): run_pass2(), Fails, FindsMark, _found(), Returns, span_model(), test_a_class_with_find_is_a_span_model(), test_a_class_without_find_is_not_a_span_model() (+17 more)

### Community 74 - "EndpointRefused"
Cohesion: 0.15
Nodes (11): _allowlist(), check_endpoint(), EndpointRefused, _is_local_ip(), test_an_allowlist_cannot_admit_a_hosted_api(), test_an_allowlisted_internal_domain_is_accepted_with_its_subdomains(), test_an_allowlisted_network_is_accepted(), test_anything_but_an_http_url_with_a_host_is_refused() (+3 more)

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 82 - "toy.py"
Cohesion: 0.07
Nodes (9): Anonymized, _digits(), find_phones(), _given_initials(), _initial_forms(), common_words(), test_span_fields_in_q8_order(), Summarizer (+1 more)

### Community 84 - "test_setups.py"
Cohesion: 0.09
Nodes (21): CombinedModel, HintReferee, TagReferee, load_setup(), Setup, test_every_backend_is_a_hint_referee(), answer(), server() (+13 more)

### Community 86 - "make_server"
Cohesion: 0.24
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 88 - "anon"
Cohesion: 0.33
Nodes (4): anon(), builds(), directory(), shifts()

### Community 94 - "Pass1Anonymizer"
Cohesion: 0.27
Nodes (10): Pass1Anonymizer, record(), test_a_phone_number_inside_fields(), test_a_phone_number_next_to_an_address_and_a_possessive(), test_a_phone_token_is_counted_as_removed(), test_the_anonymizer_takes_the_countries_as_a_setting(), record(), test_an_exception_on_one_record_holds_that_record_back() (+2 more)

### Community 95 - "Entry"
Cohesion: 0.13
Nodes (5): Series, Sparsifier, StatusRule, Entry, overlaps()

### Community 96 - "Shift"
Cohesion: 0.18
Nodes (4): Posting, Shift, hugo_on_shift(), OnePerson

### Community 97 - "FakeDoc"
Cohesion: 0.29
Nodes (3): fake_nlp(), nlp(), FakeDoc

### Community 102 - "handle_api"
Cohesion: 0.32
Nodes (6): _call(), handle_api(), make_handler(), do_GET(), do_POST(), _send()

### Community 104 - "Person"
Cohesion: 0.17
Nodes (18): Person, _directory_spellings(), variants(), spans(), test_a_form_of_two_people_on_shift_is_a_shared_name(), test_a_fuzzy_hit_on_a_name_that_is_itself_a_word_is_a_hint(), test_a_loser_keeps_only_the_part_nothing_replaced(), test_a_match_within_the_winner_is_not_a_hint() (+10 more)

## Knowledge Gaps
- **25 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `diagnose`, `Viewer HTTP API`, `generate`, `linker.py`, `agent.py`, `Any`, `plot_element`, `StoredEntry`, `generator.py`, `pytest`, `precedents.py`, `ModelBrain`, `store.py`?**
  _High betweenness centrality (0.070) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06373626373626373 - nodes in this community are weakly interconnected._
- **Why does `Span` connect `Span` to `toy.py`, `probe.py`, `test_llama_span_model.py`, `test_span_probe.py`, `test_types.py`, `test_referee_wiring.py`, `test_referee.py`, `test_phones.py`, `load_probe_set`, `pass2`, `replace.py`, `test_spacy_model.py`, `Pass1Anonymizer`, `matcher.py`, `ModelLoadError`, `._rewrite`, `Pass2Unavailable`, `FixedReferee`, `test_finder.py`, `test_model.py`, `toy.py`, `test_setups.py`?**
  _High betweenness centrality (0.041) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Span` (e.g. with `test_span_fields_in_q8_order()` and `test_types_are_exported_from_the_package()`) actually correct?**
  _`Span` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08705882352941176 - nodes in this community are weakly interconnected._
- **Why does `YamlPeopleDirectory` connect `test_people.py` to `test_shiftlist.py`, `test_spacy_model.py`, `toy.py`, `.get`, `test_matcher.py`, `Pass1Anonymizer`, `test_referee_wiring.py`, `test_phones.py`, `test_variants.py`, `anon`, `pathlib`, `fixture`, `pass2`?**
  _High betweenness centrality (0.025) - this node is a cross-community bridge._