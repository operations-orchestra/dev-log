# Graph Report - operations-orchestra  (2026-12-03)

## Corpus Check
- 98 files · ~102,536 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)

## Summary
- 2346 nodes · 6098 edges · 120 communities (86 shown, 34 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 499 edges (avg confidence: 0.89)
- Token cost: 450,718 input · 0 output

## Community Hubs (Navigation)
- test_shiftlist.py
- _Gen
- Viewer HTTP API
- Viewer App Script
- generate
- RecordStore
- Profile
- orchestra_cli.py
- test_toy.py
- test_viewer.py
- ._eid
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
- RecordTools
- pass2
- trigger_for
- pass1
- plan.py
- test_spacy_model.py
- Viewer Navigation
- normalise
- test_people.py
- shiftlist.py
- ControlArchive
- .get
- recall.py
- match
- Any
- source_path
- variants.py
- StoredEntry
- Pass1Anonymizer
- pytest
- test_agent.py
- matcher.py
- test_probe_set.py
- Viewer Page Mounting
- Viewer Charts
- test_span_probe_set.py
- json
- agent.py
- anonymizer/tests/conftest.py
- readings.py
- test_matcher.py
- json
- variants
- ._rewrite
- span_probe.py
- static_export.py
- test_raw_text.py
- test_replace.py
- test_conftest.py
- raw_text.py
- _ListDirectory
- parametrize
- test_llama_span_model.py
- test_model.py
- DataFileError
- Viewer Entry Rendering
- PeopleDirectory
- test_each_lower_case_entry_is_an_ambiguous_word_hint_of_pass_1
- anonymizer.py
- test_setups.py
- _measure
- raw_records
- _anonymizer
- _Person
- QueryLog
- load_profiles
- to_iso
- Shift
- FakeDoc
- run
- report
- Normalised
- pathlib
- ToyReport
- _Finds
- write_raw
- test_as_of.py
- anon
- on_shift
- _phones
- to_original
- span_model
- test_the_default_referee_follows_the_model
- test_pass2_failure_holds_the_record_back
- toy_set
- _merged

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `Span` - 83 edges
3. `match()` - 80 edges
4. `Pass1Anonymizer` - 65 edges
5. `StubModel` - 50 edges
6. `ShiftList` - 49 edges
7. `variants()` - 47 edges
8. `Person` - 45 edges
9. `LlamaSpanModel` - 42 edges
10. `YamlPeopleDirectory` - 42 edges

## Surprising Connections (you probably didn't know these)
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_anonymizer.py → example-device/adapters/base.py
- `traced()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_audit.py → example-device/adapters/base.py
- `raw_records()` --calls--> `from_iso()`  [INFERRED]
  example-device/example_device/raw_text.py → utils/utils/timeutil.py
- `run_case()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/docs/rescore_examples.py → example-device/adapters/base.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_phones.py → example-device/adapters/base.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (120 total, 34 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.06
Nodes (62): ShiftFileError, ShiftList, _yaml_files(), crew(), example(), folders(), handover(), oncall_files() (+54 more)

### Community 2 - "Viewer HTTP API"
Cohesion: 0.10
Nodes (30): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+22 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "generate"
Cohesion: 0.12
Nodes (12): preset(), generate(), SizeBudgetError, store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused(), test_different_seed_gives_different_record() (+4 more)

### Community 5 - "RecordStore"
Cohesion: 0.05
Nodes (5): build_direct_links(), LinkRule, RecordStore, meta(), profiles()

### Community 6 - "Profile"
Cohesion: 0.21
Nodes (3): keys_path(), Profile, read_keys_file()

### Community 7 - "orchestra_cli.py"
Cohesion: 0.30
Nodes (13): _as_of(), _ask(), _demo(), _export_static(), _info(), main(), _open(), _plot() (+5 more)

### Community 8 - "test_toy.py"
Cohesion: 0.17
Nodes (17): main(), run(), _add_field_record(), test_a_sampled_field_without_marks_stops_scoring(), test_a_sampled_record_without_marks_stops_scoring(), test_a_second_run_needs_force(), test_a_setup_and_a_model_are_not_both_given(), test_an_unknown_setup_is_refused_by_the_toy() (+9 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.08
Nodes (28): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+20 more)

### Community 11 - "test_probe_set.py"
Cohesion: 0.08
Nodes (30): format_report(), main(), Outcome, _pair(), parse_referee(), run_probe(), _score(), summarise() (+22 more)

### Community 12 - "RawRecord"
Cohesion: 0.06
Nodes (9): Anonymizer, test_strip_author(), CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter (+1 more)

### Community 13 - "plot_element"
Cohesion: 0.12
Nodes (9): info(), plot_element(), bar(), dt(), tick(), show_incident(), test_info_lists_incidents(), test_plot_writes_a_png() (+1 more)

### Community 14 - "json"
Cohesion: 0.12
Nodes (14): _entry(), export(), _key(), _quotas(), Traced, TracedString, test_export_goes_only_into_a_folder_named_audit(), test_export_is_readable_by_its_owner_only() (+6 more)

### Community 15 - "generator.py"
Cohesion: 0.17
Nodes (7): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), build_model(), DeviceModel, write_model()

### Community 16 - "test_span_probe.py"
Cohesion: 0.16
Nodes (12): parse_finder(), run_span_probe(), summarise_spans(), Fixed, test_a_failing_record_is_counted_not_scored(), test_a_finder_that_finds_nothing_keeps_every_word_and_catches_no_one(), test_bad_or_hosted_finder_specs_are_refused(), test_finder_specs() (+4 more)

### Community 17 - "test_types.py"
Cohesion: 0.09
Nodes (25): test_find_takes_the_rewritten_text_and_the_hints(), test_the_anonymized_notes_name_the_phone_token(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name() (+17 more)

### Community 18 - "test_referee_wiring.py"
Cohesion: 0.06
Nodes (42): Pass2Unavailable, StubModel, FixedReferee, run_referee(), directory(), FailingReferee, _Finds, FindsMark (+34 more)

### Community 19 - "test_referee.py"
Cohesion: 0.11
Nodes (24): ModelLoadError, LlamaReferee, mark_hint(), RefereeError, hint(), llama(), test_a_failed_call_is_retried_once(), test_a_fixed_policy_always_gives_its_verdict() (+16 more)

### Community 20 - "test_phones.py"
Cohesion: 0.08
Nodes (29): _digits(), find_phones(), phone_pattern(), directory(), keep(), PhoneModel, phones(), record() (+21 more)

### Community 21 - "test_variants.py"
Cohesion: 0.12
Nodes (32): Person, by_form(), forms(), fuzzy_forms(), short_forms(), test_a_capitalised_nickname_is_a_name(), test_a_form_in_a_script_without_case_is_not_short(), test_aliases() (+24 more)

### Community 22 - "precedents.py"
Cohesion: 0.18
Nodes (9): agent_report(), precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary() (+1 more)

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "pathlib"
Cohesion: 0.19
Nodes (6): _apply_overlay(), _build(), _File, _names(), _person(), _read_directory()

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "RecordTools"
Cohesion: 0.17
Nodes (4): test_the_agent_sees_nothing_after_the_moment(), ScriptedBrain, RecordTools, ToolResult

### Community 31 - "pass2"
Cohesion: 0.12
Nodes (28): _fitting(), pass2(), resolve_hints(), Judge, keep(), model_span(), run_with_tokens(), test_a_finder_span_clipped_away_confirms_nothing() (+20 more)

### Community 32 - "trigger_for"
Cohesion: 0.20
Nodes (6): seen(), _fake_model(), do_POST(), test_model_brain_citations_are_checked(), test_model_brain_speaks_the_tool_calling_protocol(), trigger_for()

### Community 33 - "pass1"
Cohesion: 0.15
Nodes (8): _edit(), pass1(), pass1_edits(), _rewrite(), _shift(), token_stretches(), test_pass1_writes_phone_as_a_token(), test_token_stretches_index_the_rewritten_text()

### Community 34 - "plan.py"
Cohesion: 0.19
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "test_spacy_model.py"
Cohesion: 0.08
Nodes (21): SpacyModel, directory(), _FailsOn, record(), shifts(), sm(), test_a_jargon_term_tagged_as_a_person_is_dropped(), test_a_person_becomes_a_model_name_span() (+13 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "normalise"
Cohesion: 0.18
Nodes (17): normalise(), test_a_collapsed_run_maps_back_to_the_whole_run(), test_a_soft_hyphen_is_dropped(), test_a_span_inside_an_expanded_char_covers_the_whole_char(), test_every_word_round_trips(), test_family_parts(), test_fold_nfkc_casefold_strip_accents(), test_folding_by_character_equals_folding_the_whole_name() (+9 more)

### Community 38 - "test_people.py"
Cohesion: 0.11
Nodes (27): YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field(), test_emails_and_logins_are_optional() (+19 more)

### Community 39 - "shiftlist.py"
Cohesion: 0.20
Nodes (9): _epoch(), _fields(), _list(), _local_time(), _posting(), _read_shift(), _timezone(), _names() (+1 more)

### Community 40 - "ControlArchive"
Cohesion: 0.12
Nodes (6): ControlArchive, end(), test_archive_reads_respect_as_of(), test_lv_trip_is_preceded_by_a_falling_voltage(), mean_voltage(), test_the_record_holds_no_time_series()

### Community 41 - ".get"
Cohesion: 0.12
Nodes (21): test_loads_the_example_directory(), test_overlay_adds_nicknames_spellings_aliases(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged(), test_unknown_id_raises_key_error(), test_without_overlay_the_overlay_fields_are_empty(), test_one_person_is_on_call_but_never_on_shift() (+13 more)

### Community 42 - "recall.py"
Cohesion: 0.26
Nodes (7): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), symptom_kind()

### Community 43 - "match"
Cohesion: 0.10
Nodes (21): match(), Matches, test_a_known_address_is_an_email_span_of_its_owner(), test_a_short_name_inside_a_full_name_is_not_matched_twice(), test_an_address_is_compared_folded(), test_an_exact_spelling_is_not_reported_as_fuzzy(), test_any_other_address_is_an_email_span_with_no_owner(), test_hints_never_overlap_a_replaced_span() (+13 more)

### Community 45 - "source_path"
Cohesion: 0.16
Nodes (5): _describe_module(), package_dir(), source_path(), source_spots(), source_page()

### Community 46 - "variants.py"
Cohesion: 0.09
Nodes (18): _clusters(), _combines(), family_parts(), _fold(), _is_accent(), particle_forms(), variant_forms(), _directory_spellings() (+10 more)

### Community 47 - "StoredEntry"
Cohesion: 0.10
Nodes (5): _entry(), LinkView, PartRef, StoredEntry, describe()

### Community 48 - "Pass1Anonymizer"
Cohesion: 0.12
Nodes (32): Pass1Anonymizer, FakeModel, record(), test_a_field_key_is_escaped_in_its_path(), test_a_hint_no_span_overlaps_is_left_and_counted(), test_a_hint_pass2_covers_is_resolved(), test_a_hint_resolved_to_a_role_counts_as_replaced(), test_a_name_beside_a_token_is_replaced_and_the_token_kept() (+24 more)

### Community 49 - "pytest"
Cohesion: 0.09
Nodes (13): _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once(), test_opened_record_is_read_only() (+5 more)

### Community 50 - "test_agent.py"
Cohesion: 0.19
Nodes (10): call(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known(), test_the_gui_endpoint_shows_only_what_was_known() (+2 more)

### Community 51 - "matcher.py"
Cohesion: 0.09
Nodes (18): _covers(), _email(), _exact(), _fuzzy(), _gap(), _join(), _limit(), _merge() (+10 more)

### Community 52 - "test_probe_set.py"
Cohesion: 0.06
Nodes (29): _find(), load_probe_set(), ProbeItem, ProbeSetError, common_words(), load_word_lists(), items(), items() (+21 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 55 - "test_span_probe_set.py"
Cohesion: 0.14
Nodes (10): _occurrences(), load_span_set(), SpanProbeItem, SpanProbeSetError, items(), test_a_person_inside_a_word_stretch_is_not_a_target(), test_a_record_with_no_name_and_no_labelled_word_is_allowed(), test_an_invalid_entry_names_its_line() (+2 more)

### Community 56 - "json"
Cohesion: 0.18
Nodes (6): Both, Case, cases(), Directory, main(), run_case()

### Community 57 - "agent.py"
Cohesion: 0.14
Nodes (12): test_check_rejects_a_citation_no_tool_returned(), test_confidence_learns_from_reviews_and_evidence(), Brain, check(), Citation, diagnose(), ModelBrain, Proposal (+4 more)

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 59 - "readings.py"
Cohesion: 0.22
Nodes (3): status_changes(), StatusRule, write_archive()

### Community 60 - "test_matcher.py"
Cohesion: 0.16
Nodes (19): role_token(), found(), test_a_common_word_at_a_sentence_or_line_start_is_a_hint(), test_a_common_word_capitalised_mid_sentence_is_replaced(), test_a_common_word_in_all_caps_is_a_hint(), test_a_common_word_in_lower_case_mid_sentence_is_a_hint(), test_an_alias_in_another_script(), test_an_opening_bracket_mid_sentence_is_not_a_sentence_start() (+11 more)

### Community 61 - "json"
Cohesion: 0.12
Nodes (28): AuditScore, sample(), score(), ids(), population(), reviewed(), test_a_field_with_no_name_is_scored_and_its_wrong_replacement_counts(), test_a_mark_missing_from_the_raw_text_stops_scoring_without_showing_it() (+20 more)

### Community 62 - "variants"
Cohesion: 0.14
Nodes (20): variants(), spans(), test_a_form_of_two_people_on_shift_is_a_shared_name(), test_a_fuzzy_hit_on_a_common_word_is_a_hint(), test_a_fuzzy_hit_on_a_name_that_is_itself_a_word_is_a_hint(), test_a_hint_next_to_someone_else_is_not_joined(), test_a_loser_keeps_only_the_part_nothing_replaced(), test_a_match_within_the_winner_is_not_a_hint() (+12 more)

### Community 63 - "._rewrite"
Cohesion: 0.08
Nodes (6): _Counts, field(), _union(), Anonymized, Summarizer, Summary

### Community 64 - "span_probe.py"
Cohesion: 0.18
Nodes (9): _main_finder(), format_span_report(), misses(), outcome_json(), _pair(), _score(), SpanOutcome, _touches() (+1 more)

### Community 65 - "static_export.py"
Cohesion: 0.19
Nodes (6): test_static_demo_holds_the_finished_record_and_every_replay_step(), build_bundle(), put(), export(), key(), safe()

### Community 66 - "test_raw_text.py"
Cohesion: 0.16
Nodes (17): _by_path(), _marks(), _names(), _record_strings(), _strings(), test_authors_and_names_come_from_the_people_file(), test_every_mark_occurs_as_a_whole_word_in_its_raw_string(), test_field_values_name_people_the_ways_people_write_them() (+9 more)

### Community 67 - "test_replace.py"
Cohesion: 0.13
Nodes (21): author_role(), alone(), both_passes(), _by_article(), judge(), directory(), mark_hint(), on_shift() (+13 more)

### Community 69 - "raw_text.py"
Cohesion: 0.21
Nodes (6): _d(), _fields(), _form(), _mention(), _phone(), _typo()

### Community 71 - "parametrize"
Cohesion: 0.17
Nodes (11): possessive(), mark(), test_a_capitalised_common_word_name_followed_by_a_number_is_a_word(), test_a_hint_is_joined_only_across_white_space(), test_a_hint_next_to_a_replaced_span_of_the_same_person_is_replaced_with_it(), test_adjacent_hits_of_one_person_merge(), test_hits_that_do_not_merge(), test_misspellings_over_the_limit_or_not_fuzzy() (+3 more)

### Community 72 - "test_llama_span_model.py"
Cohesion: 0.06
Nodes (42): FinderError, LlamaSpanModel, locate_names(), LlamaClient, LlamaError, stub(), make(), test_a_name_inside_a_longer_returned_name_is_one_span() (+34 more)

### Community 73 - "test_model.py"
Cohesion: 0.05
Nodes (51): _allowlist(), check_endpoint(), EndpointRefused, _is_local_ip(), not_a_name(), run_pass2(), SpanModel, _label() (+43 more)

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 78 - "test_each_lower_case_entry_is_an_ambiguous_word_hint_of_pass_1"
Cohesion: 0.33
Nodes (3): person(), test_each_lower_case_entry_is_an_ambiguous_word_hint_of_pass_1(), test_each_next_to_name_entry_stays_a_hint_beside_another_persons_name()

### Community 82 - "anonymizer.py"
Cohesion: 0.13
Nodes (5): clip(), _pointer_token(), rewrite_paths(), _Stretch, strip_author()

### Community 84 - "test_setups.py"
Cohesion: 0.08
Nodes (19): call_with_deadline(), CombinedModel, DeadlineExceeded, HintReferee, TagReferee, load_setup(), Setup, load_referee() (+11 more)

### Community 85 - "_measure"
Cohesion: 0.20
Nodes (7): _covered(), _occurrences(), apply_marks(), _marks(), _measure(), _Pass, _wrong()

### Community 86 - "raw_records"
Cohesion: 0.23
Nodes (6): check_example(), _entries(), _paths(), _people(), raw_records(), test_names_in_fields_leave_the_names_in_the_text_unchanged()

### Community 87 - "_anonymizer"
Cohesion: 0.38
Nodes (4): _anonymizer(), _check_example(), load_records(), test_records_load_as_raw_records()

### Community 91 - "_Person"
Cohesion: 0.35
Nodes (3): _iso(), _Person, _Rota

### Community 94 - "load_profiles"
Cohesion: 0.29
Nodes (7): _brain(), test_git_holds_only_an_example_without_keys(), test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), config_path(), ConfigError, get_profile(), load_profiles()

### Community 95 - "to_iso"
Cohesion: 0.21
Nodes (4): test_no_real_events_guard(), from_iso(), overlaps(), to_iso()

### Community 96 - "Shift"
Cohesion: 0.18
Nodes (4): Posting, Shift, hugo_on_shift(), OnePerson

### Community 97 - "FakeDoc"
Cohesion: 0.29
Nodes (3): fake_nlp(), nlp(), FakeDoc

### Community 98 - "run"
Cohesion: 0.20
Nodes (10): rewrite_fields(), run(), test_a_person_with_no_role_on_shift_is_person(), test_hints_are_mapped_into_the_rewritten_text(), test_names_become_roles(), test_nested_string_values_are_rewritten(), test_no_matches_leave_the_text_unchanged(), test_overlapping_pass2_spans_merge() (+2 more)

### Community 99 - "report"
Cohesion: 0.22
Nodes (7): load_model(), report(), test_an_oncall_list_already_in_the_set_is_kept(), test_the_model_is_a_spacy_pipeline_by_name(), test_the_oncall_person_is_replaced_in_the_toy_set(), test_the_report_lists_misses_and_false_positives(), test_the_report_needs_no_audit_folder()

### Community 103 - "_Finds"
Cohesion: 0.25
Nodes (5): _Finds, test_the_audit_runs_with_the_model(), test_the_report_lists_what_the_model_adds(), test_the_report_shows_the_model_false_positives(), test_the_report_shows_what_the_model_catches_that_pass1_missed()

### Community 104 - "write_raw"
Cohesion: 0.25
Nodes (5): write_raw(), people_files(), raw(), test_only_synthetic_example_files_are_read(), test_same_seed_gives_the_same_raw_records()

### Community 106 - "anon"
Cohesion: 0.33
Nodes (4): anon(), builds(), directory(), shifts()

### Community 109 - "on_shift"
Cohesion: 0.33
Nodes (4): directory(), mark_ellis(), mark_on_shift(), on_shift()

### Community 110 - "_phones"
Cohesion: 0.40
Nodes (3): _phones(), test_phone_numbers_leave_the_inserted_names_unchanged(), test_the_phone_mix_holds_every_form_the_pattern_must_see()

### Community 111 - "to_original"
Cohesion: 0.67
Nodes (3): to_original(), test_to_original_maps_around_and_over_tokens(), back()

### Community 113 - "test_the_default_referee_follows_the_model"
Cohesion: 0.50
Nodes (3): _files(), test_the_default_referee_follows_the_model(), test_the_toy_copies_the_oncall_example_into_the_set()

## Knowledge Gaps
- **34 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `trigger_for`, `Viewer HTTP API`, `generate`, `._eid`, `recall.py`, `Any`, `plot_element`, `StoredEntry`, `generator.py`, `pytest`, `precedents.py`, `agent.py`, `QueryLog`, `._rewrite`?**
  _High betweenness centrality (0.061) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06373626373626373 - nodes in this community are weakly interconnected._
- **Why does `Span` connect `test_model.py` to `test_toy.py`, `test_probe_set.py`, `test_types.py`, `test_referee_wiring.py`, `test_referee.py`, `test_phones.py`, `pass2`, `pass1`, `test_spacy_model.py`, `match`, `Pass1Anonymizer`, `matcher.py`, `test_probe_set.py`, `._rewrite`, `span_probe.py`, `test_replace.py`, `test_llama_span_model.py`, `anonymizer.py`, `test_setups.py`, `_Finds`, `_merged`?**
  _High betweenness centrality (0.040) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Span` (e.g. with `test_span_fields_in_q8_order()` and `test_types_are_exported_from_the_package()`) actually correct?**
  _`Span` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.09620721554116558 - nodes in this community are weakly interconnected._
- **Why does `RecordTools` connect `RecordTools` to `agent.py`, `QueryLog`?**
  _High betweenness centrality (0.021) - this node is a cross-community bridge._