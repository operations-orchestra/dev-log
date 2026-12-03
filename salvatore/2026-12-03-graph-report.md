# Graph Report - operations-orchestra  (2026-12-03)

## Corpus Check
- 98 files · ~100,792 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)

## Summary
- 2310 nodes · 6012 edges · 103 communities (73 shown, 30 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 504 edges (avg confidence: 0.89)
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
- test_probe_set.py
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
- pass2
- trigger_for
- replace.py
- plan.py
- test_spacy_model.py
- Viewer Navigation
- normalise
- test_people.py
- shiftlist.py
- ControlArchive
- .ids
- recall.py
- test_matcher.py
- server.py
- variants.py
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
- agent.py
- anonymizer/tests/conftest.py
- readings.py
- store.py
- json
- ModelLoadError
- Span
- anonymizer/model.py
- static_export.py
- test_raw_text.py
- role_token
- test_conftest.py
- _describe_module
- _ListDirectory
- test_boundaries.py
- test_finder.py
- test_model.py
- DataFileError
- Viewer Entry Rendering
- PeopleDirectory
- test_each_lower_case_entry_is_an_ambiguous_word_hint_of_pass_1
- toy.py
- test_setups.py
- person_variants
- make_server
- re
- StubLlama
- QueryLog
- Entry
- Shift
- FakeDoc
- directory
- Normalised
- quality.py

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `Span` - 83 edges
3. `match()` - 80 edges
4. `Pass1Anonymizer` - 64 edges
5. `StubModel` - 50 edges
6. `ShiftList` - 49 edges
7. `variants()` - 47 edges
8. `Person` - 45 edges
9. `LlamaSpanModel` - 42 edges
10. `YamlPeopleDirectory` - 42 edges

## Surprising Connections (you probably didn't know these)
- `test_git_holds_only_an_example_without_keys()` --calls--> `load_profiles()`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/llm_config.py
- `run_case()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/docs/rescore_examples.py → example-device/adapters/base.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_anonymizer.py → example-device/adapters/base.py
- `traced()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_audit.py → example-device/adapters/base.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_phones.py → example-device/adapters/base.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (103 total, 30 thin omitted)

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
Cohesion: 0.11
Nodes (13): preset(), generate(), end(), store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused(), test_different_seed_gives_different_record() (+5 more)

### Community 5 - "RecordStore"
Cohesion: 0.05
Nodes (3): RecordStore, info(), meta()

### Community 6 - "llm_config.py"
Cohesion: 0.12
Nodes (10): _profiles(), test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles() (+2 more)

### Community 7 - "orchestra_cli.py"
Cohesion: 0.21
Nodes (16): _as_of(), _ask(), _brain(), _demo(), _export_static(), _info(), main(), _open() (+8 more)

### Community 8 - "toy.py"
Cohesion: 0.06
Nodes (35): _anonymizer(), _check_example(), load_model(), load_records(), main(), _minus(), report(), run() (+27 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.14
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "test_probe_set.py"
Cohesion: 0.06
Nodes (38): _find(), load_probe_set(), main(), Outcome, parse_referee(), ProbeItem, ProbeSetError, run_probe() (+30 more)

### Community 12 - "RawRecord"
Cohesion: 0.06
Nodes (8): Anonymizer, CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter, SourceAdapter

### Community 13 - "plot_element"
Cohesion: 0.10
Nodes (11): describe(), marks_detector(), plot_element(), bar(), dt(), tick(), scope(), show_incident() (+3 more)

### Community 14 - "test_llama_span_model.py"
Cohesion: 0.18
Nodes (20): LlamaSpanModel, llama(), test_a_dead_server_holds_the_record_back(), test_a_failed_call_is_retried_once(), test_a_hosted_endpoint_is_refused(), test_a_name_in_another_case_is_found_on_a_second_look(), test_a_server_or_model_that_does_not_answer_fails_start_up(), test_a_slow_server_times_out_and_is_retried() (+12 more)

### Community 15 - "generator.py"
Cohesion: 0.12
Nodes (15): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), SizeBudgetError, build_model(), DeviceModel, write_model() (+7 more)

### Community 16 - "test_span_probe.py"
Cohesion: 0.08
Nodes (23): _occurrences(), not_a_name(), _main_finder(), format_span_report(), misses(), outcome_json(), _pair(), parse_finder() (+15 more)

### Community 17 - "test_types.py"
Cohesion: 0.11
Nodes (24): Pass1Result, test_the_anonymized_notes_name_the_phone_token(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name() (+16 more)

### Community 18 - "test_referee_wiring.py"
Cohesion: 0.08
Nodes (43): Pass1Anonymizer, Pass2Unavailable, StubModel, FixedReferee, anon(), record(), test_a_phone_number_inside_fields(), test_a_phone_number_next_to_an_address_and_a_possessive() (+35 more)

### Community 19 - "test_referee.py"
Cohesion: 0.14
Nodes (26): LlamaReferee, mark_hint(), RefereeError, hint(), llama(), test_a_failed_call_is_retried_once(), test_a_fixed_policy_always_gives_its_verdict(), test_a_fixed_policy_takes_only_person_or_word() (+18 more)

### Community 20 - "test_phones.py"
Cohesion: 0.11
Nodes (22): phone_pattern(), directory(), keep(), PhoneModel, phones(), shifts(), test_a_bare_extension_is_left_alone(), test_a_country_not_set_keeps_its_national_numbers() (+14 more)

### Community 21 - "test_variants.py"
Cohesion: 0.10
Nodes (41): by_form(), common_forms(), forms(), fuzzy_forms(), short_forms(), table(), test_a_form_in_a_script_without_case_is_not_short(), test_aliases() (+33 more)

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

### Community 31 - "pass2"
Cohesion: 0.08
Nodes (51): pass2(), rewrite_fields(), alone(), both_passes(), _by_article(), judge(), directory(), Judge (+43 more)

### Community 32 - "trigger_for"
Cohesion: 0.33
Nodes (3): agent_report(), ScriptedBrain, trigger_for()

### Community 33 - "replace.py"
Cohesion: 0.08
Nodes (20): Matches, clip(), _edit(), _fitting(), _merged(), pass1(), pass1_edits(), resolve_hints() (+12 more)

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
Nodes (30): YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field(), test_emails_and_logins_are_optional() (+22 more)

### Community 39 - "shiftlist.py"
Cohesion: 0.24
Nodes (9): _epoch(), _fields(), _list(), _local_time(), _posting(), _read_shift(), _timezone(), _names() (+1 more)

### Community 40 - "ControlArchive"
Cohesion: 0.15
Nodes (3): ControlArchive, test_archive_reads_respect_as_of(), test_the_record_holds_no_time_series()

### Community 41 - ".ids"
Cohesion: 0.33
Nodes (5): test_loads_the_example_directory(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_one_person_is_on_call_but_never_on_shift(), test_the_example_lists_only_synthetic_people()

### Community 42 - "recall.py"
Cohesion: 0.26
Nodes (7): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), symptom_kind()

### Community 43 - "test_matcher.py"
Cohesion: 0.07
Nodes (67): match(), Person, variants(), directory(), found(), mark(), mark_ellis(), mark_on_shift() (+59 more)

### Community 45 - "server.py"
Cohesion: 0.16
Nodes (7): package_dir(), source_path(), make_handler(), do_GET(), do_POST(), _send(), source_page()

### Community 46 - "variants.py"
Cohesion: 0.12
Nodes (12): _clusters(), _combines(), family_parts(), _fold(), _is_accent(), particle_forms(), variant_forms(), _directory_spellings() (+4 more)

### Community 48 - "Pass1Anonymizer"
Cohesion: 0.09
Nodes (34): BrokenModel, builds(), directory(), FakeModel, record(), shifts(), test_a_hint_no_span_overlaps_is_left_and_counted(), test_a_hint_pass2_covers_is_resolved() (+26 more)

### Community 49 - "pytest"
Cohesion: 0.15
Nodes (9): _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once(), test_opened_record_is_read_only() (+1 more)

### Community 50 - "test_agent.py"
Cohesion: 0.13
Nodes (14): seen(), call(), _fake_model(), do_POST(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_every_scripted_answer_on_the_planted_cases_passes_the_check() (+6 more)

### Community 51 - "matcher.py"
Cohesion: 0.08
Nodes (19): _covers(), _email(), _exact(), _fuzzy(), _gap(), _join(), _limit(), _merge() (+11 more)

### Community 52 - "test_wordlists.py"
Cohesion: 0.13
Nodes (14): common_words(), load_word_lists(), test_the_name_words_come_from_name_words_txt(), _entries(), test_common_en_has_the_words_that_are_also_given_names(), test_common_en_holds_lower_case_words_only(), test_default_lists_are_the_tracked_files(), test_jargon_has_the_cms_workbook_glossary_terms() (+6 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 55 - "test_span_probe_set.py"
Cohesion: 0.15
Nodes (9): load_span_set(), SpanProbeItem, SpanProbeSetError, items(), test_a_person_inside_a_word_stretch_is_not_a_target(), test_a_record_with_no_name_and_no_labelled_word_is_allowed(), test_an_invalid_entry_names_its_line(), test_every_item_is_labelled() (+1 more)

### Community 56 - "json"
Cohesion: 0.17
Nodes (6): Both, Case, cases(), Directory, main(), run_case()

### Community 57 - "agent.py"
Cohesion: 0.14
Nodes (12): test_check_rejects_a_citation_no_tool_returned(), test_confidence_learns_from_reviews_and_evidence(), Brain, check(), Citation, diagnose(), ModelBrain, Proposal (+4 more)

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 59 - "readings.py"
Cohesion: 0.15
Nodes (3): status_changes(), StatusRule, write_archive()

### Community 60 - "store.py"
Cohesion: 0.13
Nodes (3): IncidentView, LinkView, PartRef

### Community 61 - "json"
Cohesion: 0.08
Nodes (34): AuditScore, _entry(), export(), _key(), _quotas(), sample(), score(), Traced (+26 more)

### Community 62 - "ModelLoadError"
Cohesion: 0.09
Nodes (4): LlamaClient, LlamaError, ModelLoadError, test_the_client_retries_once_then_raises()

### Community 63 - "Span"
Cohesion: 0.09
Nodes (6): _Counts, _union(), run_referee(), Span, _Finds, test_span_fields_in_q8_order()

### Community 64 - "anonymizer/model.py"
Cohesion: 0.10
Nodes (8): _allowlist(), call_with_deadline(), DeadlineExceeded, _is_local_ip(), directory(), release(), shifts(), silent_server()

### Community 65 - "static_export.py"
Cohesion: 0.24
Nodes (7): test_static_demo_holds_the_finished_record_and_every_replay_step(), _call(), handle_api(), build_bundle(), put(), export(), key()

### Community 66 - "test_raw_text.py"
Cohesion: 0.05
Nodes (33): check_example(), _d(), _entries(), _form(), _iso(), _mention(), _people(), _Person (+25 more)

### Community 67 - "role_token"
Cohesion: 0.12
Nodes (13): role_token(), shared_roles(), author_role(), test_no_one_on_shift_or_no_owner_gives_person(), test_no_shared_role_gives_person(), test_one_person_with_several_roles(), test_shared_roles_keep_the_first_persons_order(), test_the_roles_two_people_share() (+5 more)

### Community 71 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 72 - "test_finder.py"
Cohesion: 0.12
Nodes (20): FinderError, locate_names(), stub(), make(), test_a_hosted_endpoint_is_refused(), test_a_name_inside_a_longer_returned_name_is_one_span(), test_a_name_inside_a_longer_word_is_not_found(), test_a_name_the_text_does_not_hold_is_dropped_and_reported() (+12 more)

### Community 73 - "test_model.py"
Cohesion: 0.06
Nodes (37): check_endpoint(), EndpointRefused, run_pass2(), SpanModel, _label(), Fails, FindsMark, _found() (+29 more)

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 78 - "test_each_lower_case_entry_is_an_ambiguous_word_hint_of_pass_1"
Cohesion: 0.33
Nodes (3): person(), test_each_lower_case_entry_is_an_ambiguous_word_hint_of_pass_1(), test_each_next_to_name_entry_stays_a_hint_beside_another_persons_name()

### Community 82 - "toy.py"
Cohesion: 0.07
Nodes (15): _covered(), _occurrences(), Anonymized, format_report(), _pair(), HintReferee, apply_marks(), load_referee() (+7 more)

### Community 84 - "test_setups.py"
Cohesion: 0.10
Nodes (19): CombinedModel, TagReferee, load_setup(), Setup, answer(), server(), test_a_hosted_llm_is_refused(), test_an_allowlisted_host_is_accepted() (+11 more)

### Community 85 - "person_variants"
Cohesion: 0.17
Nodes (8): _is_initials(), _is_short(), person_variants(), Variant, test_a_capitalised_nickname_is_a_name(), test_every_form_is_a_variant_of_that_person(), test_longer_forms_are_not_short(), test_what_counts_as_initials()

### Community 86 - "make_server"
Cohesion: 0.20
Nodes (6): test_the_gui_can_switch_to_another_record(), Current, find_records(), make_server(), record_info(), serve()

### Community 91 - "re"
Cohesion: 0.21
Nodes (3): _digits(), find_phones(), safe()

### Community 92 - "StubLlama"
Cohesion: 0.25
Nodes (3): make(), make(), StubLlama

### Community 95 - "Entry"
Cohesion: 0.13
Nodes (5): Series, Sparsifier, StatusRule, Entry, overlaps()

### Community 96 - "Shift"
Cohesion: 0.18
Nodes (4): Posting, Shift, hugo_on_shift(), OnePerson

### Community 97 - "FakeDoc"
Cohesion: 0.29
Nodes (3): fake_nlp(), nlp(), FakeDoc

## Knowledge Gaps
- **30 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `trigger_for`, `static_export.py`, `Viewer HTTP API`, `llm_config.py`, `linker.py`, `recall.py`, `Any`, `plot_element`, `StoredEntry`, `generator.py`, `pytest`, `precedents.py`, `agent.py`, `store.py`, `QueryLog`?**
  _High betweenness centrality (0.087) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06373626373626373 - nodes in this community are weakly interconnected._
- **Why does `Span` connect `Span` to `toy.py`, `test_probe_set.py`, `test_span_probe.py`, `test_types.py`, `test_referee_wiring.py`, `test_referee.py`, `test_phones.py`, `pass2`, `replace.py`, `test_spacy_model.py`, `Pass1Anonymizer`, `matcher.py`, `ModelLoadError`, `anonymizer/model.py`, `test_finder.py`, `test_model.py`, `toy.py`, `test_setups.py`, `re`?**
  _High betweenness centrality (0.029) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Span` (e.g. with `test_span_fields_in_q8_order()` and `test_types_are_exported_from_the_package()`) actually correct?**
  _`Span` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08816326530612245 - nodes in this community are weakly interconnected._
- **Why does `ControlArchive` connect `ControlArchive` to `static_export.py`, `generate`, `orchestra_cli.py`, `server.py`, `test_agent.py`, `readings.py`?**
  _High betweenness centrality (0.024) - this node is a cross-community bridge._