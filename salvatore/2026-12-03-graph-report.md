# Graph Report - operations-orchestra  (2026-12-03)

## Corpus Check
- 90 files · ~92,312 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)

## Summary
- 2106 nodes · 5361 edges · 96 communities (68 shown, 28 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 441 edges (avg confidence: 0.89)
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
- test_wordlists.py
- generator.py
- .get
- test_types.py
- test_referee_wiring.py
- test_referee.py
- test_phones.py
- test_variants.py
- precedents.py
- Viewer Rendering Helpers
- DqmArchive
- shiftlist.py
- install-tools.sh
- setup-workspace.sh
- RecordTools
- load_probe_set
- pass2
- raw_text.py
- matcher.py
- plan.py
- test_spacy_model.py
- Viewer Navigation
- normalise
- test_people.py
- author_role
- ControlArchive
- alone
- agent.py
- test_matcher.py
- server.py
- replace.py
- StoredEntry
- Pass1Anonymizer
- pytest
- test_agent.py
- record
- Viewer Page Mounting
- Viewer Charts
- Span
- fixture
- diagnose
- anonymizer/tests/conftest.py
- readings.py
- aggregator/__init__.py
- json
- anonymizer.py
- sample
- agent.py
- static_export.py
- test_raw_text.py
- _Person
- test_as_of.py
- _describe_module
- variants.py
- test_boundaries.py
- referee.py
- test_model.py
- HintReferee
- Viewer Entry Rendering
- test_conftest.py
- .audit
- referee.py
- StubLlama
- FakeDoc
- anon
- _ListDirectory
- Pass1Anonymizer
- SentenceReferee

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `Span` - 75 edges
3. `match()` - 71 edges
4. `Pass1Anonymizer` - 63 edges
5. `ShiftList` - 48 edges
6. `StubModel` - 43 edges
7. `Person` - 41 edges
8. `YamlPeopleDirectory` - 40 edges
9. `pass2()` - 39 edges
10. `variants()` - 38 edges

## Surprising Connections (you probably didn't know these)
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_referee_wiring.py → example-device/adapters/base.py
- `test_the_audit_leaves_out_records_the_referee_held_back()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_referee_wiring.py → example-device/adapters/base.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_anonymizer.py → example-device/adapters/base.py
- `traced()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_audit.py → example-device/adapters/base.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_phones.py → example-device/adapters/base.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (96 total, 28 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.06
Nodes (62): ShiftFileError, ShiftList, _yaml_files(), crew(), example(), folders(), handover(), oncall_files() (+54 more)

### Community 1 - "_Gen"
Cohesion: 0.07
Nodes (11): _Gen, Fault, status_of(), write_archive(), write_archive(), Series, Sparsifier, StatusRule (+3 more)

### Community 2 - "Viewer HTTP API"
Cohesion: 0.09
Nodes (31): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+23 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "generate"
Cohesion: 0.12
Nodes (14): toy_set(), preset(), generate(), end(), store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused() (+6 more)

### Community 5 - "RecordStore"
Cohesion: 0.05
Nodes (3): RecordStore, meta(), profiles()

### Community 6 - "llm_config.py"
Cohesion: 0.13
Nodes (9): test_git_holds_only_an_example_without_keys(), test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile (+1 more)

### Community 7 - "orchestra_cli.py"
Cohesion: 0.18
Nodes (18): _as_of(), _ask(), _brain(), _demo(), _export_static(), _info(), main(), _open() (+10 more)

### Community 8 - "toy.py"
Cohesion: 0.05
Nodes (43): _covered(), _occurrences(), _anonymizer(), apply_marks(), _check_example(), _label(), load_model(), load_records() (+35 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "probe.py"
Cohesion: 0.12
Nodes (20): format_report(), main(), Outcome, _pair(), parse_referee(), run_probe(), _score(), summarise() (+12 more)

### Community 12 - "RawRecord"
Cohesion: 0.06
Nodes (10): _Counts, strip_author(), test_strip_author(), CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord (+2 more)

### Community 13 - "plot_element"
Cohesion: 0.07
Nodes (13): IncidentView, describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick() (+5 more)

### Community 14 - "test_wordlists.py"
Cohesion: 0.13
Nodes (12): common_words(), jargon_terms(), load_word_lists(), _entries(), test_common_en_has_the_words_that_are_also_given_names(), test_common_en_holds_lower_case_words_only(), test_default_lists_are_the_tracked_files(), test_jargon_has_the_cms_workbook_glossary_terms() (+4 more)

### Community 15 - "generator.py"
Cohesion: 0.14
Nodes (8): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), SizeBudgetError, build_model(), DeviceModel, write_model()

### Community 16 - ".get"
Cohesion: 0.12
Nodes (22): test_loads_the_example_directory(), test_overlay_adds_nicknames_spellings_aliases(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged(), test_without_overlay_the_overlay_fields_are_empty(), test_one_person_is_on_call_but_never_on_shift(), test_the_example_lists_only_synthetic_people() (+14 more)

### Community 17 - "test_types.py"
Cohesion: 0.10
Nodes (25): Pass1Result, test_the_anonymized_notes_name_the_phone_token(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name() (+17 more)

### Community 18 - "test_referee_wiring.py"
Cohesion: 0.11
Nodes (18): Pass2Unavailable, FixedReferee, run_referee(), _Finds, HangingModel, HangingReferee, test_a_hanging_finder_holds_the_record_back(), test_a_hanging_referee_holds_the_record_back() (+10 more)

### Community 19 - "test_referee.py"
Cohesion: 0.17
Nodes (23): LlamaReferee, RefereeError, hint(), llama(), test_a_failed_call_is_retried_once(), test_a_fixed_policy_always_gives_its_verdict(), test_a_fixed_policy_takes_only_person_or_word(), test_a_server_error_raises() (+15 more)

### Community 20 - "test_phones.py"
Cohesion: 0.14
Nodes (20): phone_pattern(), directory(), keep(), phones(), shifts(), test_a_bare_extension_is_left_alone(), test_a_country_not_set_keeps_its_national_numbers(), test_a_national_number_with_separators_is_a_phone_span() (+12 more)

### Community 21 - "test_variants.py"
Cohesion: 0.11
Nodes (32): Person, test_person_collections_become_tuples(), test_person_collections_default_to_empty_tuples(), directory(), forms(), fuzzy_forms(), short_forms(), test_a_capitalised_nickname_is_a_name() (+24 more)

### Community 22 - "precedents.py"
Cohesion: 0.25
Nodes (7): precedents(), ask_time(), at_moment(), compare(), _parts(), summary(), _symptoms()

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "shiftlist.py"
Cohesion: 0.06
Nodes (21): _apply_overlay(), _build(), _File, _names(), PeopleDirectory, PeopleFileError, _person(), _read_directory() (+13 more)

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "RecordTools"
Cohesion: 0.19
Nodes (3): test_the_agent_sees_nothing_after_the_moment(), RecordTools, ToolResult

### Community 30 - "load_probe_set"
Cohesion: 0.15
Nodes (10): _find(), load_probe_set(), ProbeItem, ProbeSetError, items(), test_a_word_missing_from_its_sentence_is_refused(), test_an_invalid_label_names_file_and_line(), test_every_item_is_a_probe_item_with_a_known_label() (+2 more)

### Community 31 - "pass2"
Cohesion: 0.13
Nodes (36): pass2(), directory(), Judge, keep(), mark_hint(), model_span(), on_shift(), run() (+28 more)

### Community 32 - "raw_text.py"
Cohesion: 0.17
Nodes (10): check_example(), _d(), _entries(), _form(), _iso(), _mention(), _people(), _phone() (+2 more)

### Community 33 - "matcher.py"
Cohesion: 0.11
Nodes (8): _exact(), _fuzzy(), _limit(), _short(), _wordy(), _digits(), find_phones(), safe()

### Community 34 - "plan.py"
Cohesion: 0.19
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "test_spacy_model.py"
Cohesion: 0.06
Nodes (25): SpacyModel, load_setup(), Setup, _trf(), test_an_unknown_setup_is_refused(), test_the_finder_and_the_referee_share_one_loaded_pipeline(), test_the_trf_setup_finds_and_referees(), test_trf_is_the_transformer_pipeline_with_the_tag_referee() (+17 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "normalise"
Cohesion: 0.14
Nodes (18): normalise(), Normalised, test_a_collapsed_run_maps_back_to_the_whole_run(), test_a_soft_hyphen_is_dropped(), test_a_span_inside_an_expanded_char_covers_the_whole_char(), test_every_word_round_trips(), test_family_parts(), test_fold_nfkc_casefold_strip_accents() (+10 more)

### Community 38 - "test_people.py"
Cohesion: 0.14
Nodes (25): YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field(), test_emails_and_logins_are_optional() (+17 more)

### Community 39 - "author_role"
Cohesion: 0.20
Nodes (8): shared_roles(), author_role(), test_a_common_word_author_is_still_the_person(), test_a_shared_name_author_gets_the_shared_roles(), test_an_author_not_on_shift_has_no_role(), test_an_author_that_is_no_one_on_shift_has_no_role(), test_the_author_role(), test_tokens()

### Community 40 - "ControlArchive"
Cohesion: 0.12
Nodes (6): ControlArchive, test_archive_reads_respect_as_of(), test_lv_trip_is_preceded_by_a_falling_voltage(), test_the_record_holds_no_time_series(), _call(), handle_api()

### Community 41 - "alone"
Cohesion: 0.29
Nodes (6): alone(), test_a_capitalised_common_word_used_as_a_product_name_is_replaced(), test_a_common_word_name_at_every_sentence_start_is_left_to_pass_2(), test_a_given_name_missing_from_the_word_list_is_replaced_at_a_sentence_start(), test_a_given_name_missing_from_the_word_list_is_replaced_in_lower_case(), test_listing_the_word_turns_the_sentence_start_into_hints_and_spares_the_noun()

### Community 42 - "agent.py"
Cohesion: 0.19
Nodes (8): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), symptom_kind(), Call

### Community 43 - "test_matcher.py"
Cohesion: 0.05
Nodes (74): _covers(), _email(), match(), _merge(), _overlap(), _position(), possessive(), _resolve() (+66 more)

### Community 45 - "server.py"
Cohesion: 0.11
Nodes (12): package_dir(), source_path(), Current, find_records(), make_handler(), do_GET(), do_POST(), _send() (+4 more)

### Community 46 - "replace.py"
Cohesion: 0.07
Nodes (19): Matches, outside(), clip(), _edit(), pass1(), pass1_edits(), _rewrite(), rewrite_fields() (+11 more)

### Community 48 - "Pass1Anonymizer"
Cohesion: 0.12
Nodes (27): BrokenModel, FakeModel, record(), test_a_hint_no_span_overlaps_is_left_and_counted(), test_a_hint_pass2_covers_is_resolved(), test_a_hint_resolved_to_a_role_counts_as_replaced(), test_a_name_beside_a_token_is_replaced_and_the_token_kept(), test_a_pass2_span_over_a_token_is_clipped_before_it_is_mapped_back() (+19 more)

### Community 49 - "pytest"
Cohesion: 0.15
Nodes (9): _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once(), test_opened_record_is_read_only() (+1 more)

### Community 50 - "test_agent.py"
Cohesion: 0.13
Nodes (13): seen(), call(), _fake_model(), do_POST(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_every_scripted_answer_on_the_planted_cases_passes_the_check() (+5 more)

### Community 51 - "record"
Cohesion: 0.14
Nodes (13): FailingReferee, FindsMark, record(), SpyReferee, test_a_broken_answer_holds_the_record_back(), test_a_failing_referee_holds_the_record_back(), test_a_hint_the_referee_calls_a_person_is_replaced(), test_a_hint_the_referee_calls_a_word_is_left() (+5 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 55 - "Span"
Cohesion: 0.12
Nodes (7): _fitting(), _merged(), resolve_hints(), Span, PhoneModel, test_phone_is_a_span_kind(), test_each_of_several_hints_is_asked_once()

### Community 56 - "fixture"
Cohesion: 0.25
Nodes (4): directory(), release(), shifts(), silent_server()

### Community 57 - "diagnose"
Cohesion: 0.18
Nodes (9): test_confidence_learns_from_reviews_and_evidence(), agent_report(), Brain, diagnose(), ScriptedBrain, Trigger, score(), Settings (+1 more)

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 61 - "json"
Cohesion: 0.12
Nodes (19): AuditScore, export(), score(), reviewed(), test_a_mark_missing_from_the_raw_text_stops_scoring_without_showing_it(), test_a_partly_covered_occurrence_is_missed(), test_a_wrong_replacement_matching_no_span_stops_scoring(), test_an_occurrence_split_over_two_spans_counts_as_covered() (+11 more)

### Community 62 - "anonymizer.py"
Cohesion: 0.08
Nodes (7): _union(), _entry(), _key(), Traced, Anonymized, Summarizer, Summary

### Community 63 - "sample"
Cohesion: 0.26
Nodes (12): _quotas(), sample(), ids(), population(), test_a_sample_larger_than_the_population_takes_everything(), test_another_seed_gives_another_sample(), test_n_must_not_be_negative(), test_records_with_unresolved_hints_are_added_up_to_the_cap() (+4 more)

### Community 64 - "agent.py"
Cohesion: 0.15
Nodes (6): test_check_rejects_a_citation_no_tool_returned(), check(), Citation, ModelBrain, Proposal, QueryLog

### Community 65 - "static_export.py"
Cohesion: 0.32
Nodes (5): test_static_demo_holds_the_finished_record_and_every_replay_step(), build_bundle(), put(), export(), key()

### Community 66 - "test_raw_text.py"
Cohesion: 0.12
Nodes (20): write_raw(), _marks(), _names(), people_files(), _phones(), raw(), test_authors_and_names_come_from_the_people_file(), test_every_mark_occurs_as_a_whole_word_in_the_raw_text() (+12 more)

### Community 70 - "variants.py"
Cohesion: 0.08
Nodes (19): _clusters(), _combines(), family_parts(), _fold(), _is_accent(), particle_forms(), variant_forms(), _directory_spellings() (+11 more)

### Community 71 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 72 - "referee.py"
Cohesion: 0.15
Nodes (4): ModelLoadError, TagReferee, test_the_tag_backend_loads_a_real_pipeline(), test_the_tag_rules()

### Community 73 - "test_model.py"
Cohesion: 0.06
Nodes (39): _allowlist(), check_endpoint(), EndpointRefused, _is_local_ip(), not_a_name(), run_pass2(), SpanModel, Fails (+31 more)

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 84 - "referee.py"
Cohesion: 0.20
Nodes (3): call_with_deadline(), DeadlineExceeded, mark_hint()

### Community 85 - "StubLlama"
Cohesion: 0.25
Nodes (3): test_main_against_a_stub_llm_writes_json(), make(), StubLlama

### Community 86 - "FakeDoc"
Cohesion: 0.29
Nodes (3): fake_nlp(), nlp(), FakeDoc

### Community 88 - "anon"
Cohesion: 0.33
Nodes (4): anon(), builds(), directory(), shifts()

### Community 94 - "Pass1Anonymizer"
Cohesion: 0.14
Nodes (19): Pass1Anonymizer, StubModel, test_on_shift_and_on_call_at_once_gets_the_union(), test_synthetic_records_end_to_end(), test_the_cache_is_bounded(), test_trace_counts_unresolved_hints(), record(), test_a_phone_number_inside_fields() (+11 more)

## Knowledge Gaps
- **28 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `agent.py`, `Viewer HTTP API`, `generate`, `orchestra_cli.py`, `linker.py`, `agent.py`, `Any`, `plot_element`, `StoredEntry`, `generator.py`, `pytest`, `test_agent.py`, `precedents.py`, `diagnose`, `aggregator/__init__.py`, `anonymizer.py`?**
  _High betweenness centrality (0.066) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06373626373626373 - nodes in this community are weakly interconnected._
- **Why does `Span` connect `Span` to `toy.py`, `probe.py`, `test_types.py`, `test_referee_wiring.py`, `test_referee.py`, `test_phones.py`, `load_probe_set`, `pass2`, `matcher.py`, `test_spacy_model.py`, `test_matcher.py`, `replace.py`, `Pass1Anonymizer`, `record`, `anonymizer.py`, `referee.py`, `test_model.py`, `HintReferee`, `referee.py`, `Pass1Anonymizer`?**
  _High betweenness centrality (0.061) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Span` (e.g. with `test_span_fields_in_q8_order()` and `test_types_are_exported_from_the_package()`) actually correct?**
  _`Span` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `_Gen` be split into smaller, more focused modules?**
  _Cohesion score 0.07412587412587412 - nodes in this community are weakly interconnected._
- **Why does `YamlPeopleDirectory` connect `test_people.py` to `test_shiftlist.py`, `test_spacy_model.py`, `toy.py`, `test_matcher.py`, `.get`, `Pass1Anonymizer`, `test_referee_wiring.py`, `test_phones.py`, `test_variants.py`, `anon`, `shiftlist.py`, `fixture`, `pass2`?**
  _High betweenness centrality (0.024) - this node is a cross-community bridge._