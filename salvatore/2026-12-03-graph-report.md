# Graph Report - operations-orchestra  (2026-12-03)

## Corpus Check
- 95 files · ~95,739 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)

## Summary
- 2203 nodes · 5646 edges · 109 communities (76 shown, 33 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 449 edges (avg confidence: 0.89)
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
- raw_text.py
- matcher.py
- plan.py
- test_spacy_model.py
- Viewer Navigation
- normalise
- test_people.py
- shiftlist.py
- ControlArchive
- Pass2Unavailable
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
- anonymizer/model.py
- ._rewrite
- ModelBrain
- static_export.py
- test_raw_text.py
- _Person
- test_as_of.py
- _describe_module
- variants.py
- test_boundaries.py
- LlamaFinder
- test_model.py
- probe.py
- Viewer Entry Rendering
- test_finder.py
- toy.py
- test_setups.py
- StubLlama
- make_server
- anon
- _ListDirectory
- Pass1Anonymizer
- Entry
- Shift
- SentenceReferee
- tools.py
- PeopleDirectory
- summarizer/__init__.py
- quality.py
- handle_api
- _allowlist
- utils/__init__.py
- SpanProbeItem

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `Span` - 80 edges
3. `match()` - 71 edges
4. `Pass1Anonymizer` - 63 edges
5. `ShiftList` - 48 edges
6. `StubModel` - 48 edges
7. `Person` - 41 edges
8. `YamlPeopleDirectory` - 40 edges
9. `pass2()` - 39 edges
10. `variants()` - 38 edges

## Surprising Connections (you probably didn't know these)
- `test_git_holds_only_an_example_without_keys()` --calls--> `load_profiles()`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/llm_config.py
- `_entry()` --calls--> `Entry`  [INFERRED]
  example-device/tests/test_store.py → utils/utils/entry.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_anonymizer.py → example-device/adapters/base.py
- `traced()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_audit.py → example-device/adapters/base.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_phones.py → example-device/adapters/base.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (109 total, 33 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.06
Nodes (62): ShiftFileError, ShiftList, _yaml_files(), crew(), example(), folders(), handover(), oncall_files() (+54 more)

### Community 1 - "_Gen"
Cohesion: 0.25
Nodes (3): _Gen, Fault, to_iso()

### Community 2 - "Viewer HTTP API"
Cohesion: 0.09
Nodes (31): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+23 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "generate"
Cohesion: 0.12
Nodes (12): preset(), generate(), SizeBudgetError, store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused(), test_different_seed_gives_different_record() (+4 more)

### Community 5 - "RecordStore"
Cohesion: 0.05
Nodes (4): RecordStore, scope(), meta(), profiles()

### Community 6 - "llm_config.py"
Cohesion: 0.14
Nodes (8): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile, read_keys_file()

### Community 7 - "orchestra_cli.py"
Cohesion: 0.18
Nodes (17): _as_of(), _ask(), _brain(), _demo(), _export_static(), _info(), main(), _open() (+9 more)

### Community 8 - "toy.py"
Cohesion: 0.06
Nodes (37): _anonymizer(), _check_example(), load_model(), load_records(), load_referee(), main(), _minus(), report() (+29 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.14
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "probe.py"
Cohesion: 0.14
Nodes (16): main(), parse_referee(), summarise(), test_a_failing_call_is_counted_not_scored(), judge(), test_a_hosted_llm_is_refused(), test_always_person_catches_every_person_and_keeps_no_word(), test_always_word_keeps_every_word() (+8 more)

### Community 12 - "RawRecord"
Cohesion: 0.07
Nodes (9): strip_author(), test_strip_author(), CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter (+1 more)

### Community 13 - "plot_element"
Cohesion: 0.12
Nodes (9): info(), marks_detector(), plot_element(), bar(), dt(), tick(), test_info_lists_incidents(), test_plot_writes_a_png() (+1 more)

### Community 14 - "test_wordlists.py"
Cohesion: 0.19
Nodes (10): load_word_lists(), _entries(), test_common_en_has_the_words_that_are_also_given_names(), test_common_en_holds_lower_case_words_only(), test_default_lists_are_the_tracked_files(), test_jargon_has_the_cms_workbook_glossary_terms(), test_jargon_leaves_out_glossary_terms_that_are_given_names(), test_jargon_lists_the_detector_terms_from_the_plan() (+2 more)

### Community 15 - "generator.py"
Cohesion: 0.18
Nodes (7): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), build_model(), DeviceModel, write_model()

### Community 16 - "test_span_probe.py"
Cohesion: 0.14
Nodes (13): _main_finder(), parse_finder(), run_span_probe(), summarise_spans(), Fixed, test_a_failing_record_is_counted_not_scored(), test_a_finder_that_finds_nothing_keeps_every_word_and_catches_no_one(), test_bad_or_hosted_finder_specs_are_refused() (+5 more)

### Community 17 - "test_types.py"
Cohesion: 0.09
Nodes (26): Pass1Result, test_find_takes_the_rewritten_text_and_the_hints(), test_the_model_finds_a_name_pass1_missed(), test_the_anonymized_notes_name_the_phone_token(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10() (+18 more)

### Community 18 - "test_referee_wiring.py"
Cohesion: 0.11
Nodes (21): FixedReferee, _Finds, FindsMark, record(), SlowReferee, SpyReferee, test_a_broken_answer_holds_the_record_back(), test_a_hint_the_referee_calls_a_person_is_replaced() (+13 more)

### Community 19 - "test_referee.py"
Cohesion: 0.09
Nodes (29): LlamaReferee, mark_hint(), RefereeError, fake_nlp(), nlp(), FakeDoc, hint(), llama() (+21 more)

### Community 20 - "test_phones.py"
Cohesion: 0.11
Nodes (22): phone_pattern(), directory(), keep(), PhoneModel, phones(), shifts(), test_a_bare_extension_is_left_alone(), test_a_country_not_set_keeps_its_national_numbers() (+14 more)

### Community 21 - "test_variants.py"
Cohesion: 0.08
Nodes (43): Person, test_person_collections_become_tuples(), test_person_collections_default_to_empty_tuples(), by_form(), common_forms(), directory(), forms(), fuzzy_forms() (+35 more)

### Community 22 - "precedents.py"
Cohesion: 0.16
Nodes (10): agent_report(), precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary() (+2 more)

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "people.py"
Cohesion: 0.13
Nodes (8): _apply_overlay(), _build(), _File, _names(), PeopleFileError, _person(), _read_directory(), DataFileError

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
Nodes (58): author_role(), pass2(), rewrite_fields(), to_original(), token_stretches(), alone(), directory(), Judge (+50 more)

### Community 32 - "raw_text.py"
Cohesion: 0.15
Nodes (11): check_example(), _d(), _entries(), _form(), _mention(), _people(), _phone(), raw_records() (+3 more)

### Community 33 - "matcher.py"
Cohesion: 0.09
Nodes (15): _covers(), _email(), _fuzzy(), _limit(), _merge(), outside(), _overlap(), _resolve() (+7 more)

### Community 34 - "plan.py"
Cohesion: 0.19
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "test_spacy_model.py"
Cohesion: 0.09
Nodes (20): SpacyModel, _trf(), directory(), _FailsOn, record(), shifts(), sm(), test_a_jargon_term_tagged_as_a_person_is_dropped() (+12 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "normalise"
Cohesion: 0.18
Nodes (17): normalise(), test_a_collapsed_run_maps_back_to_the_whole_run(), test_a_soft_hyphen_is_dropped(), test_a_span_inside_an_expanded_char_covers_the_whole_char(), test_every_word_round_trips(), test_family_parts(), test_fold_nfkc_casefold_strip_accents(), test_folding_by_character_equals_folding_the_whole_name() (+9 more)

### Community 38 - "test_people.py"
Cohesion: 0.10
Nodes (33): YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field(), test_emails_and_logins_are_optional() (+25 more)

### Community 39 - "shiftlist.py"
Cohesion: 0.20
Nodes (10): _epoch(), _fields(), _list(), _local_time(), _posting(), _read_shift(), _timezone(), load_span_set() (+2 more)

### Community 40 - "ControlArchive"
Cohesion: 0.12
Nodes (6): ControlArchive, end(), test_archive_reads_respect_as_of(), test_lv_trip_is_preceded_by_a_falling_voltage(), mean_voltage(), test_the_record_holds_no_time_series()

### Community 41 - "Pass2Unavailable"
Cohesion: 0.21
Nodes (8): Pass2Unavailable, HangingModel, HangingReferee, test_a_hanging_finder_holds_the_record_back(), test_a_hanging_referee_holds_the_record_back(), test_a_slow_llama_referee_holds_the_record_back(), test_run_pass2_holds_back_a_hanging_finder(), test_run_referee_holds_back_a_hanging_referee()

### Community 42 - "agent.py"
Cohesion: 0.26
Nodes (7): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), symptom_kind()

### Community 43 - "test_matcher.py"
Cohesion: 0.05
Nodes (70): _exact(), match(), Matches, _position(), possessive(), role_token(), _wordy(), variants() (+62 more)

### Community 45 - "server.py"
Cohesion: 0.22
Nodes (3): package_dir(), source_path(), source_page()

### Community 46 - "Span"
Cohesion: 0.09
Nodes (16): not_a_name(), run_pass2(), clip(), _edit(), _fitting(), _merged(), pass1(), pass1_edits() (+8 more)

### Community 48 - "Pass1Anonymizer"
Cohesion: 0.11
Nodes (31): BrokenModel, FakeModel, record(), test_a_hint_no_span_overlaps_is_left_and_counted(), test_a_hint_pass2_covers_is_resolved(), test_a_hint_resolved_to_a_role_counts_as_replaced(), test_a_name_beside_a_token_is_replaced_and_the_token_kept(), test_a_pass2_span_over_a_token_is_clipped_before_it_is_mapped_back() (+23 more)

### Community 49 - "pytest"
Cohesion: 0.11
Nodes (12): test_fixture_path_refuses_real_file_names(), test_fixture_path_refuses_to_leave_fixtures(), test_person_is_frozen_and_hashable(), _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened() (+4 more)

### Community 50 - "test_agent.py"
Cohesion: 0.24
Nodes (9): call(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known(), test_git_holds_only_an_example_without_keys() (+1 more)

### Community 51 - "normalise.py"
Cohesion: 0.19
Nodes (5): _clusters(), _combines(), _fold(), _is_accent(), Normalised

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 55 - "test_span_probe_set.py"
Cohesion: 0.18
Nodes (6): SpanProbeSetError, items(), test_a_record_with_no_name_and_no_labelled_word_is_allowed(), test_an_invalid_entry_names_its_line(), test_every_item_is_labelled(), write()

### Community 56 - "fixture"
Cohesion: 0.22
Nodes (4): directory(), release(), shifts(), silent_server()

### Community 57 - "diagnose"
Cohesion: 0.18
Nodes (11): test_check_rejects_a_citation_no_tool_returned(), test_confidence_learns_from_reviews_and_evidence(), Brain, check(), Citation, diagnose(), Proposal, Trigger (+3 more)

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 59 - "readings.py"
Cohesion: 0.15
Nodes (3): status_changes(), StatusRule, write_archive()

### Community 60 - "store.py"
Cohesion: 0.11
Nodes (5): IncidentView, LinkView, PartRef, describe(), show_incident()

### Community 61 - "json"
Cohesion: 0.08
Nodes (34): AuditScore, _entry(), export(), _key(), _quotas(), sample(), score(), Traced (+26 more)

### Community 62 - "anonymizer/model.py"
Cohesion: 0.07
Nodes (15): _occurrences(), call_with_deadline(), DeadlineExceeded, ModelLoadError, _digits(), find_phones(), TagReferee, format_span_report() (+7 more)

### Community 64 - "ModelBrain"
Cohesion: 0.15
Nodes (6): seen(), _fake_model(), do_POST(), test_model_brain_citations_are_checked(), test_model_brain_speaks_the_tool_calling_protocol(), ModelBrain

### Community 65 - "static_export.py"
Cohesion: 0.32
Nodes (5): test_static_demo_holds_the_finished_record_and_every_replay_step(), build_bundle(), put(), export(), key()

### Community 66 - "test_raw_text.py"
Cohesion: 0.13
Nodes (18): _marks(), _names(), people_files(), _phones(), raw(), test_authors_and_names_come_from_the_people_file(), test_every_mark_occurs_as_a_whole_word_in_the_raw_text(), test_no_name_is_left_unmarked() (+10 more)

### Community 67 - "_Person"
Cohesion: 0.35
Nodes (3): _iso(), _Person, _Rota

### Community 70 - "variants.py"
Cohesion: 0.09
Nodes (16): family_parts(), particle_forms(), variant_forms(), _directory_spellings(), _given_forms(), _given_initials(), _initial_forms(), _is_initials() (+8 more)

### Community 71 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 72 - "LlamaFinder"
Cohesion: 0.17
Nodes (7): FinderError, LlamaFinder, test_a_hosted_endpoint_is_refused(), test_a_server_that_does_not_answer_raises(), test_an_answer_outside_the_contract_raises(), test_names_and_missing_are_both_kept(), test_the_llm_finder_is_a_span_model()

### Community 73 - "test_model.py"
Cohesion: 0.07
Nodes (30): check_endpoint(), EndpointRefused, Fails, FindsMark, _found(), Returns, span_model(), test_a_class_with_find_is_a_span_model() (+22 more)

### Community 74 - "probe.py"
Cohesion: 0.16
Nodes (7): format_report(), Outcome, _pair(), run_probe(), _score(), HintReferee, run_referee()

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 76 - "test_finder.py"
Cohesion: 0.32
Nodes (10): locate_names(), test_a_name_inside_a_longer_returned_name_is_one_span(), test_a_name_inside_a_longer_word_is_not_found(), test_a_name_the_text_does_not_hold_is_dropped_and_reported(), test_duplicates_and_blank_names_are_ignored(), test_each_name_is_found_whole_word_at_every_occurrence(), test_non_ascii_names_are_whole_words(), test_the_grammar_allows_only_a_list_of_strings() (+2 more)

### Community 82 - "toy.py"
Cohesion: 0.09
Nodes (13): _covered(), _occurrences(), Anonymized, Anonymizer, SpanModel, apply_marks(), _label(), _marks() (+5 more)

### Community 84 - "test_setups.py"
Cohesion: 0.22
Nodes (7): load_setup(), Setup, test_an_unknown_setup_is_refused(), test_the_finder_and_the_referee_share_one_loaded_pipeline(), test_the_trf_setup_finds_and_referees(), test_trf_is_the_transformer_pipeline_with_the_tag_referee(), trf()

### Community 85 - "StubLlama"
Cohesion: 0.18
Nodes (7): stub(), make(), test_an_empty_answer_finds_nothing(), test_main_against_a_stub_llm_writes_json(), make(), StubLlama, test_main_against_a_stub_llm_writes_json()

### Community 86 - "make_server"
Cohesion: 0.24
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 88 - "anon"
Cohesion: 0.33
Nodes (4): anon(), builds(), directory(), shifts()

### Community 94 - "Pass1Anonymizer"
Cohesion: 0.16
Nodes (14): Pass1Anonymizer, StubModel, record(), test_a_phone_number_inside_fields(), test_a_phone_number_next_to_an_address_and_a_possessive(), test_a_phone_token_is_counted_as_removed(), test_the_anonymizer_takes_the_countries_as_a_setting(), FailingReferee (+6 more)

### Community 95 - "Entry"
Cohesion: 0.19
Nodes (4): Series, Sparsifier, StatusRule, Entry

### Community 96 - "Shift"
Cohesion: 0.18
Nodes (4): Posting, Shift, hugo_on_shift(), OnePerson

### Community 102 - "handle_api"
Cohesion: 0.32
Nodes (6): _call(), handle_api(), make_handler(), do_GET(), do_POST(), _send()

## Knowledge Gaps
- **33 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `Viewer HTTP API`, `tools.py`, `generate`, `linker.py`, `agent.py`, `Any`, `plot_element`, `StoredEntry`, `generator.py`, `pytest`, `precedents.py`, `diagnose`, `store.py`?**
  _High betweenness centrality (0.086) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06373626373626373 - nodes in this community are weakly interconnected._
- **Why does `Span` connect `Span` to `toy.py`, `test_types.py`, `test_referee_wiring.py`, `test_referee.py`, `test_phones.py`, `load_probe_set`, `pass2`, `matcher.py`, `test_spacy_model.py`, `Pass2Unavailable`, `test_matcher.py`, `Pass1Anonymizer`, `anonymizer/model.py`, `._rewrite`, `LlamaFinder`, `test_model.py`, `probe.py`, `test_finder.py`, `toy.py`, `test_setups.py`, `Pass1Anonymizer`?**
  _High betweenness centrality (0.046) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Span` (e.g. with `test_span_fields_in_q8_order()` and `test_types_are_exported_from_the_package()`) actually correct?**
  _`Span` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08816326530612245 - nodes in this community are weakly interconnected._
- **Why does `YamlPeopleDirectory` connect `test_people.py` to `test_shiftlist.py`, `test_spacy_model.py`, `toy.py`, `test_matcher.py`, `Pass1Anonymizer`, `toy.py`, `test_referee_wiring.py`, `test_phones.py`, `test_variants.py`, `anon`, `people.py`, `fixture`, `pass2`?**
  _High betweenness centrality (0.044) - this node is a cross-community bridge._