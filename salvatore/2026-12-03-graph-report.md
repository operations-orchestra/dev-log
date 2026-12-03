# Graph Report - operations-orchestra  (2026-12-03)

## Corpus Check
- 96 files · ~97,378 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)

## Summary
- 2218 nodes · 5706 edges · 110 communities (76 shown, 34 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 452 edges (avg confidence: 0.89)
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
- test_span_probe.py
- test_types.py
- test_referee_wiring.py
- test_referee.py
- test_phones.py
- test_variants.py
- precedents.py
- Viewer Rendering Helpers
- DqmArchive
- people.py
- install-tools.sh
- setup-workspace.sh
- RecordTools
- load_probe_set
- pass2
- matcher.py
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
- normalise.py
- Viewer Page Mounting
- Viewer Charts
- test_span_probe_set.py
- fixture
- diagnose
- anonymizer/tests/conftest.py
- readings.py
- store.py
- json
- span_probe.py
- ._rewrite
- rescore_examples.py
- static_export.py
- test_raw_text.py
- finder.py
- role_token
- _describe_module
- variant_forms
- test_boundaries.py
- test_finder.py
- test_model.py
- anonymizer/model.py
- Viewer Entry Rendering
- DataFileError
- toy.py
- test_setups.py
- StubLlama
- make_server
- anon
- test_an_exception_on_one_record_holds_that_record_back
- Pass1Anonymizer
- Entry
- Shift
- FakeDoc
- tools.py
- PeopleDirectory
- sm
- quality.py
- handle_api
- Normalised
- _directory_spellings
- span_model
- family_parts
- _position

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `Span` - 80 edges
3. `match()` - 71 edges
4. `Pass1Anonymizer` - 64 edges
5. `StubModel` - 50 edges
6. `ShiftList` - 49 edges
7. `Person` - 42 edges
8. `YamlPeopleDirectory` - 42 edges
9. `variants()` - 40 edges
10. `pass2()` - 39 edges

## Surprising Connections (you probably didn't know these)
- `run_case()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/docs/rescore_examples.py → example-device/adapters/base.py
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

## Communities (110 total, 34 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.06
Nodes (62): ShiftFileError, ShiftList, _yaml_files(), crew(), example(), folders(), handover(), oncall_files() (+54 more)

### Community 1 - "_Gen"
Cohesion: 0.25
Nodes (3): _Gen, Fault, to_iso()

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
Cohesion: 0.05
Nodes (4): RecordStore, marks_detector(), scope(), meta()

### Community 6 - "llm_config.py"
Cohesion: 0.13
Nodes (10): test_git_holds_only_an_example_without_keys(), test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles() (+2 more)

### Community 7 - "orchestra_cli.py"
Cohesion: 0.19
Nodes (16): _as_of(), _ask(), _brain(), _demo(), _export_static(), _info(), main(), _open() (+8 more)

### Community 8 - "toy.py"
Cohesion: 0.06
Nodes (35): _anonymizer(), _check_example(), load_model(), load_records(), main(), _minus(), report(), run() (+27 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.14
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "probe.py"
Cohesion: 0.14
Nodes (18): main(), Outcome, parse_referee(), run_probe(), _score(), summarise(), test_a_failing_call_is_counted_not_scored(), test_a_hosted_llm_is_refused() (+10 more)

### Community 12 - "RawRecord"
Cohesion: 0.06
Nodes (9): Anonymizer, test_strip_author(), CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter (+1 more)

### Community 13 - "plot_element"
Cohesion: 0.10
Nodes (10): describe(), info(), plot_element(), bar(), dt(), tick(), show_incident(), test_info_lists_incidents() (+2 more)

### Community 14 - "test_wordlists.py"
Cohesion: 0.19
Nodes (10): load_word_lists(), _entries(), test_common_en_has_the_words_that_are_also_given_names(), test_common_en_holds_lower_case_words_only(), test_default_lists_are_the_tracked_files(), test_jargon_has_the_cms_workbook_glossary_terms(), test_jargon_leaves_out_glossary_terms_that_are_given_names(), test_jargon_lists_the_detector_terms_from_the_plan() (+2 more)

### Community 15 - "generator.py"
Cohesion: 0.14
Nodes (8): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), SizeBudgetError, build_model(), DeviceModel, write_model()

### Community 16 - "test_span_probe.py"
Cohesion: 0.16
Nodes (11): parse_finder(), summarise_spans(), Fixed, test_a_failing_record_is_counted_not_scored(), test_a_finder_that_finds_nothing_keeps_every_word_and_catches_no_one(), test_bad_or_hosted_finder_specs_are_refused(), test_finder_specs(), test_people_caught_words_kept_and_other_spans() (+3 more)

### Community 17 - "test_types.py"
Cohesion: 0.10
Nodes (24): test_the_anonymized_notes_name_the_phone_token(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name(), test_example_counts_match_its_tokens() (+16 more)

### Community 18 - "test_referee_wiring.py"
Cohesion: 0.09
Nodes (23): FixedReferee, _Finds, FindsMark, HangingModel, HangingReferee, record(), SpyReferee, test_a_broken_answer_holds_the_record_back() (+15 more)

### Community 19 - "test_referee.py"
Cohesion: 0.09
Nodes (30): ModelLoadError, LlamaReferee, mark_hint(), RefereeError, TagReferee, judge(), fake_nlp(), hint() (+22 more)

### Community 20 - "test_phones.py"
Cohesion: 0.13
Nodes (20): _digits(), find_phones(), phone_pattern(), keep(), phones(), test_a_bare_extension_is_left_alone(), test_a_country_not_set_keeps_its_national_numbers(), test_a_national_number_with_separators_is_a_phone_span() (+12 more)

### Community 21 - "test_variants.py"
Cohesion: 0.08
Nodes (42): Person, _is_initials(), _is_short(), person_variants(), by_form(), forms(), fuzzy_forms(), short_forms() (+34 more)

### Community 22 - "precedents.py"
Cohesion: 0.15
Nodes (10): agent_report(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms() (+2 more)

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "people.py"
Cohesion: 0.15
Nodes (6): _apply_overlay(), _build(), _File, _names(), _person(), _read_directory()

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "RecordTools"
Cohesion: 0.19
Nodes (3): test_the_agent_sees_nothing_after_the_moment(), RecordTools, ToolResult

### Community 30 - "load_probe_set"
Cohesion: 0.12
Nodes (12): _find(), load_probe_set(), ProbeItem, ProbeSetError, items(), items(), test_a_word_missing_from_its_sentence_is_refused(), test_an_invalid_label_names_file_and_line() (+4 more)

### Community 31 - "pass2"
Cohesion: 0.07
Nodes (54): pass2(), rewrite_fields(), to_original(), token_stretches(), alone(), directory(), Judge, keep() (+46 more)

### Community 33 - "matcher.py"
Cohesion: 0.06
Nodes (28): _covers(), _email(), _fuzzy(), _limit(), Matches, _merge(), outside(), _overlap() (+20 more)

### Community 34 - "plan.py"
Cohesion: 0.19
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "test_spacy_model.py"
Cohesion: 0.13
Nodes (13): SpacyModel, test_a_jargon_term_tagged_as_a_person_is_dropped(), test_a_person_becomes_a_model_name_span(), test_a_pipeline_that_does_not_load_stops_start_up(), test_jargon_is_compared_as_written(), test_names_mid_sentence_and_at_a_sentence_start(), test_only_people_are_returned(), test_spacy_model_is_a_span_model() (+5 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "normalise"
Cohesion: 0.23
Nodes (12): normalise(), test_a_collapsed_run_maps_back_to_the_whole_run(), test_a_soft_hyphen_is_dropped(), test_a_span_inside_an_expanded_char_covers_the_whole_char(), test_every_word_round_trips(), test_fold_nfkc_casefold_strip_accents(), test_half_width_katakana_matches_the_full_width_name(), test_hyphens_and_spaces_fold_to_one_space() (+4 more)

### Community 38 - "test_people.py"
Cohesion: 0.08
Nodes (31): YamlPeopleDirectory, example(), _ListDirectory, merged(), test_a_class_missing_a_method_is_not_a_directory(), test_any_class_with_get_ids_refresh_is_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line() (+23 more)

### Community 39 - "shiftlist.py"
Cohesion: 0.20
Nodes (10): _epoch(), _fields(), _list(), _local_time(), _posting(), _read_shift(), _timezone(), load_span_set() (+2 more)

### Community 40 - "ControlArchive"
Cohesion: 0.13
Nodes (3): ControlArchive, test_archive_reads_respect_as_of(), test_the_record_holds_no_time_series()

### Community 41 - ".get"
Cohesion: 0.10
Nodes (21): directory(), mark_on_shift(), on_shift(), test_loads_the_example_directory(), test_overlay_adds_nicknames_spellings_aliases(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged() (+13 more)

### Community 42 - "agent.py"
Cohesion: 0.23
Nodes (7): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), Call

### Community 43 - "test_matcher.py"
Cohesion: 0.08
Nodes (55): match(), variants(), found(), spans(), test_a_common_word_at_a_sentence_or_line_start_is_a_hint(), test_a_common_word_capitalised_mid_sentence_is_replaced(), test_a_common_word_in_all_caps_is_a_hint(), test_a_common_word_in_lower_case_mid_sentence_is_an_ordinary_word() (+47 more)

### Community 45 - "server.py"
Cohesion: 0.22
Nodes (3): package_dir(), source_path(), source_page()

### Community 46 - "Span"
Cohesion: 0.12
Nodes (6): _fitting(), _merged(), resolve_hints(), Span, PhoneModel, test_phone_is_a_span_kind()

### Community 48 - "Pass1Anonymizer"
Cohesion: 0.11
Nodes (31): BrokenModel, FakeModel, record(), test_a_hint_no_span_overlaps_is_left_and_counted(), test_a_hint_pass2_covers_is_resolved(), test_a_hint_resolved_to_a_role_counts_as_replaced(), test_a_name_beside_a_token_is_replaced_and_the_token_kept(), test_a_pass2_span_over_a_token_is_clipped_before_it_is_mapped_back() (+23 more)

### Community 49 - "pytest"
Cohesion: 0.11
Nodes (12): test_fixture_path_refuses_real_file_names(), test_fixture_path_refuses_to_leave_fixtures(), test_the_model_is_a_spacy_pipeline_by_name(), _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened() (+4 more)

### Community 50 - "test_agent.py"
Cohesion: 0.14
Nodes (13): seen(), call(), _fake_model(), do_POST(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs() (+5 more)

### Community 51 - "normalise.py"
Cohesion: 0.17
Nodes (7): _exact(), _wordy(), _clusters(), _combines(), _fold(), _is_accent(), test_folding_by_character_equals_folding_the_whole_name()

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 55 - "test_span_probe_set.py"
Cohesion: 0.15
Nodes (8): SpanProbeItem, SpanProbeSetError, items(), test_a_person_inside_a_word_stretch_is_not_a_target(), test_a_record_with_no_name_and_no_labelled_word_is_allowed(), test_an_invalid_entry_names_its_line(), test_every_item_is_labelled(), write()

### Community 56 - "fixture"
Cohesion: 0.22
Nodes (4): directory(), release(), shifts(), silent_server()

### Community 57 - "diagnose"
Cohesion: 0.13
Nodes (13): test_check_rejects_a_citation_no_tool_returned(), test_confidence_learns_from_reviews_and_evidence(), Brain, check(), Citation, diagnose(), ModelBrain, Proposal (+5 more)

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

### Community 62 - "span_probe.py"
Cohesion: 0.14
Nodes (11): not_a_name(), _main_finder(), format_span_report(), misses(), outcome_json(), _pair(), run_span_probe(), _score() (+3 more)

### Community 64 - "rescore_examples.py"
Cohesion: 0.18
Nodes (6): Both, Case, cases(), Directory, main(), run_case()

### Community 65 - "static_export.py"
Cohesion: 0.32
Nodes (5): test_static_demo_holds_the_finished_record_and_every_replay_step(), build_bundle(), put(), export(), key()

### Community 66 - "test_raw_text.py"
Cohesion: 0.06
Nodes (33): check_example(), _d(), _entries(), _form(), _iso(), _mention(), _people(), _Person (+25 more)

### Community 68 - "role_token"
Cohesion: 0.29
Nodes (6): role_token(), test_no_one_on_shift_or_no_owner_gives_person(), test_no_shared_role_gives_person(), test_one_person_with_several_roles(), test_shared_roles_keep_the_first_persons_order(), test_the_roles_two_people_share()

### Community 70 - "variant_forms"
Cohesion: 0.14
Nodes (9): particle_forms(), variant_forms(), _given_forms(), _given_initials(), _initial_forms(), test_particle_forms(), test_text_written_with_ue_matches_a_variant_of_the_directory_name(), test_variant_forms() (+1 more)

### Community 71 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 72 - "test_finder.py"
Cohesion: 0.12
Nodes (20): FinderError, LlamaFinder, locate_names(), stub(), make(), test_a_hosted_endpoint_is_refused(), test_a_name_inside_a_longer_returned_name_is_one_span(), test_a_name_inside_a_longer_word_is_not_found() (+12 more)

### Community 73 - "test_model.py"
Cohesion: 0.07
Nodes (36): check_endpoint(), EndpointRefused, run_pass2(), SpanModel, _label(), Pass1Result, Fails, FindsMark (+28 more)

### Community 74 - "anonymizer/model.py"
Cohesion: 0.10
Nodes (9): _allowlist(), call_with_deadline(), DeadlineExceeded, _is_local_ip(), Pass2Unavailable, HintReferee, run_referee(), load_referee() (+1 more)

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 82 - "toy.py"
Cohesion: 0.08
Nodes (12): _covered(), _occurrences(), Anonymized, format_report(), _pair(), apply_marks(), _marks(), _measure() (+4 more)

### Community 84 - "test_setups.py"
Cohesion: 0.20
Nodes (8): load_setup(), Setup, _trf(), test_an_unknown_setup_is_refused(), test_the_finder_and_the_referee_share_one_loaded_pipeline(), test_the_trf_setup_finds_and_referees(), test_trf_is_the_transformer_pipeline_with_the_tag_referee(), trf()

### Community 85 - "StubLlama"
Cohesion: 0.24
Nodes (4): test_main_against_a_stub_llm_writes_json(), make(), StubLlama, test_main_against_a_stub_llm_writes_json()

### Community 86 - "make_server"
Cohesion: 0.24
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 88 - "anon"
Cohesion: 0.33
Nodes (4): anon(), builds(), directory(), shifts()

### Community 92 - "test_an_exception_on_one_record_holds_that_record_back"
Cohesion: 0.29
Nodes (4): _FailsOn, record(), test_an_exception_on_one_record_holds_that_record_back(), test_the_anonymizer_uses_the_model_it_is_given()

### Community 94 - "Pass1Anonymizer"
Cohesion: 0.10
Nodes (19): Pass1Anonymizer, StubModel, test_the_stub_finds_nothing(), record(), test_a_phone_number_inside_fields(), test_a_phone_number_next_to_an_address_and_a_possessive(), test_a_phone_token_is_counted_as_removed(), test_the_anonymizer_takes_the_countries_as_a_setting() (+11 more)

### Community 95 - "Entry"
Cohesion: 0.13
Nodes (5): Series, Sparsifier, StatusRule, Entry, overlaps()

### Community 96 - "Shift"
Cohesion: 0.18
Nodes (4): Posting, Shift, hugo_on_shift(), OnePerson

### Community 100 - "sm"
Cohesion: 0.40
Nodes (3): directory(), shifts(), sm()

### Community 102 - "handle_api"
Cohesion: 0.32
Nodes (6): _call(), handle_api(), make_handler(), do_GET(), do_POST(), _send()

## Knowledge Gaps
- **34 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `Viewer HTTP API`, `tools.py`, `generate`, `llm_config.py`, `linker.py`, `agent.py`, `Any`, `plot_element`, `StoredEntry`, `generator.py`, `pytest`, `precedents.py`, `diagnose`, `store.py`?**
  _High betweenness centrality (0.115) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06373626373626373 - nodes in this community are weakly interconnected._
- **Why does `Span` connect `Span` to `toy.py`, `test_types.py`, `test_referee_wiring.py`, `test_referee.py`, `test_phones.py`, `load_probe_set`, `pass2`, `matcher.py`, `test_spacy_model.py`, `Pass1Anonymizer`, `span_probe.py`, `._rewrite`, `finder.py`, `test_finder.py`, `test_model.py`, `anonymizer/model.py`, `toy.py`, `test_setups.py`, `Pass1Anonymizer`?**
  _High betweenness centrality (0.059) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Span` (e.g. with `test_span_fields_in_q8_order()` and `test_types_are_exported_from_the_package()`) actually correct?**
  _`Span` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08705882352941176 - nodes in this community are weakly interconnected._
- **Why does `ControlArchive` connect `ControlArchive` to `generate`, `handle_api`, `orchestra_cli.py`, `server.py`, `test_agent.py`?**
  _High betweenness centrality (0.035) - this node is a cross-community bridge._